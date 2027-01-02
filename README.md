# cs-template

C# Template

## Build Status

| Branch  | Status                                                                                                                                                                                                                      |
|---------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| main    | [![Build: Pre-Release](https://github.com/credfeto/cs-template/actions/workflows/build-and-publish-pre-release.yml/badge.svg)](https://github.com/credfeto/cs-template/actions/workflows/build-and-publish-pre-release.yml) |
| release | [![Build: Release](https://github.com/credfeto/cs-template/actions/workflows/build-and-publish-release.yml/badge.svg)](https://github.com/credfeto/cs-template/actions/workflows/build-and-publish-release.yml)             |

## Scheduled updates

`update` installs and enables `mssql-update.timer`, which runs `update` as root through `mssql-update.service` once an hour, at a fixed minute with no random delay. Nothing else updates the containers.

Each run:

1. Pulls the checkout (`git pull --ff-only`) and, when that brought new commits, re-runs the new `update` once.
2. Runs `write-mssql-conf`, pulls the images (`docker compose pull`) and runs `docker compose up -d --remove-orphans`, which recreates only the containers whose image or config changed, then removes dangling images (`docker image prune -f`). A run with nothing new recreates nothing. A new SQL Server image restarts SQL Server at that run unless SQL Server is busy (see below), and a changed `mssql.conf` restarts it too.
3. When run by hand, or when the pull brought new commits, also sets the data directory permissions and runs `firewall/configure`.
4. Exits non-zero on any failure, so a failed run shows in `systemctl --failed`.

A manual `update` and the timer both hold `/run/mssql-update.lock`, so they never overlap: a manual run while the timer's run is active stops with an error, and a timer run while a manual one is active is skipped. `firewall/sync` (`sql-firewall-sync.timer`) holds the same lock while it pulls: a sync that finds it held skips that run, and a timer `update` that finds a sync running waits up to 2 minutes for it. As root, `update` runs git as the checkout's owner, so the scheduled pull leaves no root-owned files in the checkout.

| Variable        | Required | Default                               | Description                                                          |
|-----------------|----------|---------------------------------------|----------------------------------------------------------------------|
| `UPDATE_MINUTE` | No       | minute of `WATCHTOWER_SCHEDULE`, `30` | Minute past each hour (`0`-`59`) at which `mssql-update.timer` runs. |

When `UPDATE_MINUTE` is unset, the minute comes from the minute field of an old `WATCHTOWER_SCHEDULE` still in `.env` (`0 30 6 * * *` or `30 6 * * *` gives minute `30`), so a host keeps its old Watchtower minute without an `.env` edit; with neither set, the timer runs at minute `30`, the old Watchtower default's minute. A schedule whose minute is not a single number stops `update` before it changes anything: set `UPDATE_MINUTE` instead. After changing `UPDATE_MINUTE`, run `./update` to apply it.

To update by hand and check the timer:

```bash
sudo ./update
systemctl list-timers mssql-update.timer
journalctl -u mssql-update.service --since -1d
```

### Waiting while SQL Server is busy

When the pull brings a new SQL Server image, `update` first asks SQL Server whether anything is reading or writing: a session other than the check's own that is running a request or holds an open transaction. Idle pooled connections do not count. The check runs `sqlcmd` inside the container with the container's own SA password.

* Busy: the run leaves the containers as they are, logs `deferred: N active session(s)` and exits 0. A later run tries again.
* Idle: it checks once more just before the restart, so a job that started in between is not cut off, then recreates SQL Server on the new image.
* The first run that defers writes the time to `/var/lib/credfeto-mssql/update-deferred-since`. Once the image has waited 24 hours, the next run restarts SQL Server anyway and logs that it was `forced`.
* A check that fails counts as busy, and the run exits non-zero so it shows in `systemctl --failed`.

A deferred restart also holds back a changed `mssql.conf`; the later restart applies it. To test, hold a transaction open from another client (`BEGIN TRAN; WAITFOR DELAY '00:05:00';`): a run with a new image logs `deferred`, and the first run after it ends recreates the container.

## Host firewall

`install` and a manual `update` run `firewall/configure`, which limits what the SQL Server host and its containers may connect to, the same way as the key server and the DNS servers:

| Filter                               | Traffic                     | Allowed                                                                                                                                                                                                                                                       |
|--------------------------------------|-----------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `host_out` (nftables `sql_egress`)   | host -> anywhere            | DNS to the fleet's DNS servers, NTP to the router, HTTPS to the reverse proxies (pacman cache, docker-cache, metrics, key lookups), journald uploads and syslog to monitoring, GitHub, MCR, Docker Hub, Cloudflare, chaotic-aur, pkgstats, the Arch WKD, ICMP |
| `docker_fwd` (nftables `sql_egress`) | containers -> outside world | DNS, HTTPS to the reverse proxies (docker-cache), MCR, Docker Hub and Cloudflare                                                                                                                                                                              |

Only new outbound connections are filtered by `sql_egress`. Replies to inbound connections (SQL Server's clients on 1433, SSH) are established traffic, which the table always accepts. SQL Server itself is given no outside access; its telemetry is already blocked by the fleet's DNS block list, and usage and diagnostic data collection is turned off in `mssql.conf` (see below).

SQL Server probes the cloud instance metadata endpoint (`169.254.169.254`, Azure IMDS) to see whether it runs in Azure. This host is not in a cloud, so `docker_fwd` drops that traffic before its logging rule, in observation mode too, and never logs it. The rule has a counter, so you can see whether SQL Server still probes:

```sh
sudo nft list chain inet sql_egress docker_fwd | grep 169.254.169.254
```

The whole table, address sets included, is replaced in a single `nft -f` transaction, so a refresh never makes firewalld reload, and a ruleset that fails to load leaves the previous one in place.

Two timers keep it current:

* `sql-egress-refresh.timer` (30 seconds after boot, then every 10 minutes) rebuilds the table's address sets for destinations without a stable address: names resolved from DNS (each address stays allowed for 7 days after it was last seen), plus GitHub's and Cloudflare's published ranges (`firewall/github-egress-ranges` and `firewall/cloudflare-egress-ranges`). It only loads the table when it differs from the loaded one.
* `sql-firewall-sync.timer` (every 15 minutes) pulls the checkout and re-runs `firewall/configure` when anything under `firewall/` changed since the commit it last applied. Container and compose changes are applied by `mssql-update.timer` (see [Scheduled updates](#scheduled-updates)).

The `Repo: Update egress ranges` workflow regenerates the two range files daily and commits any change to main, refusing a list that has shrunk by more than a fifth.

### Ingress: who may connect to SQL Server

A second nftables table, `inet sql_ingress`, limits who may open new connections to the published port 1433. firewalld cannot do this: Docker DNATs published ports itself and firewalld accepts all DNATed forwarded traffic, so the firewalld 1433 rules that `install` adds have no effect on the container. The table's forward chain runs before Docker's and firewalld's (priority `filter - 10`) and only looks at new DNATed connections arriving from outside the Docker bridges.

| Clients                                     | IPv4               | IPv6                                     |
|---------------------------------------------|--------------------|------------------------------------------|
| notifications VM                            | `192.168.150.15`   |                                          |
| dispatcher VM                               | `192.168.38.10`    |                                          |
| LAN                                         | `192.168.10.0/24`  |                                          |
| Main Wi-Fi                                  | `192.168.80.0/24`  | `2a02:8010:61d5:80::/64`                 |
| Work                                        | `192.168.90.0/24`  | `2a02:8010:61d5:90::/64`                 |
| Development                                 | `192.168.180.0/24` | `2a02:8010:61d5:180::/64`                |
| Tailscale                                   | `100.64.0.0/10`    | `fd7a:115c:a1e0::/48`                    |
| Tailscale via OPNsense (subnet-router SNAT) | `192.168.130.1`    | `2a02:8010:61d5:130:62be:b4ff:fe2c:495f` |

The list matches the OPNsense rules in front of the host; keep the two in step (`CLIENTS_V4` and `CLIENTS_V6` in `firewall/configure`). Container-to-container traffic and connections from the host itself (loopback or its own addresses) never pass this hook, so they are not filtered. `sql-ingress-firewall.service` loads the table at boot before Docker starts, so there is no unfiltered window.

### Enforcing

`MSSQL_FIREWALL_ENFORCE` in `.env` is the only switch, and it covers **both** tables. Unset or anything other than `true` is observation mode: every rule is in place, but traffic that matches none of them still flows and is logged with the prefix `sql-egress-unmatched:`, `sql-egress-docker-unmatched:` or `sql-ingress-unmatched:` (rate-limited to 30 a minute). A host that already enforces egress enforces ingress as soon as `firewall/configure` first runs it, so check the ingress log and counter straight after that. Run in observation mode first and check the journal for anything legitimate that is not covered:

```sh
sudo journalctl -k --since -1d | grep -E 'sql-(egress|ingress)-[a-z-]*unmatched'
sudo nft list chain inet sql_ingress published
```

then set `MSSQL_FIREWALL_ENFORCE=true` and run `./update`. Straight after enforcing, check that the dispatcher on the notifications VM still reaches SQL Server and that an image pull from MCR works. To see the live rules:

```sh
sudo nft list table inet sql_egress
sudo nft list table inet sql_ingress
```

## SQL Server configuration

`/data/mssql/config/mssql.conf` is bind-mounted to `/var/opt/mssql/mssql.conf`. `write-mssql-conf`, which `install`, `update` and `migrate-logs` run, makes sure it has these settings:

| Section          | Setting                                | Why                                                          |
|------------------|----------------------------------------|--------------------------------------------------------------|
| `[filelocation]` | `defaultlogdir = /var/opt/mssql/logs`  | new databases put their transaction logs on the log volume   |
| `[telemetry]`    | `customerfeedback = false`             | turns off usage and diagnostic data collection (CEIP)        |

It only adds a setting whose key is missing from its section, so anything added to the file by hand, including a different value for one of these keys, is kept. SQL Server reads the file only at start-up: `update` restarts SQL Server when `write-mssql-conf` changed the file.

## Changelog

View [changelog](CHANGELOG.md)

## Contributors

<!-- ALL-CONTRIBUTORS-LIST:START - Do not remove or modify this section -->
<!-- prettier-ignore-start -->
<!-- markdownlint-disable -->

<!-- markdownlint-restore -->
<!-- prettier-ignore-end -->

<!-- ALL-CONTRIBUTORS-LIST:END -->
