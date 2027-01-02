# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

<!--
Please ADD ALL Changes to the UNRELEASED SECTION and not a specific release
-->

## [Unreleased]
### Security
- Host egress firewall (`inet sql_egress` nftables table), in observation mode until enforce is set
- Containers' cloud metadata probes (169.254.169.254) are dropped in `docker_fwd` without logging
- Ingress table (`inet sql_ingress`) limits who may connect to port 1433, observe mode until enforced
- Development VLAN (192.168.180.0/24, its /64) may reach SQL Server on 1433 through `sql_ingress`
- Tailscale clients via the OPNsense subnet router (SNAT 192.168.130.1 and its v6) may reach 1433
### Added
- mssql_restore volume at /var/opt/mssql/backup, backed by /data/restore, for backup and restore
- `migrate-logs` script to move existing user database `.ldf` files to the dedicated log volume
- `mssql.conf` bind-mounted from `/data/mssql/config/mssql.conf`, so new databases use the log volume
- `install` now creates `/data/mssql/config/mssql.conf` with the log directory configuration
- `write-mssql-conf` turns off usage and diagnostic data (CEIP) in mssql.conf, keeping hand edits

### Fixed
- Use `MSSQL_SA_PASSWORD` instead of `SA_PASSWORD` for SQL Server 2022 compatibility
- `install` and `update` give the volume directories to the mssql process (UID 10001, GID 0)
- `/data/restore` is sticky 1777 so any user can copy backups in while mssql can still read them
- `migrate-logs`: run `sqlcmd` via `docker exec`, as it is inside the container, not on the host
- `migrate-logs`: pass `-C` to sqlcmd so ODBC Driver 18 accepts the self-signed certificate
- firewall/sync and the update timer share ./update's lock, so their git pulls never race (#74)

### Changed
- SQL ingress allows the new dispatcher VM (192.168.38.10) (#68)
- watchtower removes old images and checks on a cron schedule (WATCHTOWER_SCHEDULE, default 06:30)
- Egress ranges workflow uses the shared commit action instead of git-auto-commit-action
- Replaced Watchtower with mssql-update.timer, an hourly ./update at UPDATE_MINUTE (#71)
- ./update defers a new SQL Server image while the server is busy, for up to 24 hours (#71)
### Deprecated
### Removed
### Deployment Changes
- Optional `.env` setting `MSSQL_FIREWALL_ENFORCE=true` drops unmatched outbound connections
- Run `./update`: it adds `[telemetry] customerfeedback = false` to mssql.conf and restarts SQL Server

<!--
Releases that have at least been deployed to staging, BUT NOT necessarily released to live.  Changes should be moved from [Unreleased] into here as they are merged into the appropriate release branch
-->

## [0.0.0] - Project created