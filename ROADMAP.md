# NetmaskMon — Development roadmap

Revision 0.1.0 · 2026-12-18

This is a proposed staged implementation order, not a calendar commitment. Requirements are in [SRS.md](SRS.md); design is in [SAD.md](SAD.md). All initial-release requirements remain in scope for 1.0; intermediate releases are development/testing milestones. No features have been implemented or benchmarked yet.

## Phase 0 — Requirements baseline and repository

- [x] Conceptual requirements and architecture discussions.
- [x] Consolidate initial SRS, SAD, roadmap, README and CC0 text.
- [x] Create GitHub repository after owner approves repository/visibility; commit documentation baseline.
- [ ] Establish branch/review conventions, semantic releases, automated tests and dependency/license checks.
- [ ] Finalize detailed data model, API/plugin schemas, security threat model, implementation framework and acceptance matrix.
- [ ] Define test lab topology (Rocky Linux 9/10, MariaDB 10.11+, direct Agent, chained Collector, simulated firewalled network).

Exit: agreed detailed specifications and repository tooling; no external publishing until authorized.

## Phase 1 — Core vertical slice (0.1.x development)

SRS PL, CFG, COM, SEC, TOP, MOD, DB.

- Python common library; config validation; UUIDs and UTC timestamps; MariaDB migrations/authentication.
- Central API, report ingest queue, Agent registration, basic enrollment provision and key verification.
- Standard Agent scheduler, basic CPU/memory/filesystem checks, durable spool and policy cache.
- Central threshold processing, latest status and history, basic PHP read-only detail/dashboard.
- Minimal install/uninstall for lab use.

Exit: direct Agent submits measurements to Central; restart/outage replay is idempotent; thresholds evaluated centrally; history and current status correct.

## Phase 2 — Distributed collection and check framework (0.2.x)

SRS TOP, COM, CHK, CFG, SEC, MOD.

- Collector inbound HTTPS, relay validation, hierarchy, failover/failback, downstream policy cache and authorization, routing-loop prevention.
- Shared local/remote polling engine, target assignments, on-demand and early-retry dispatch, resource discovery and multiple monitoring perspectives.
- Standard local checks, remote protocol checks, SNMPv2c/v3, log observation and plugin contracts; resource-instance overrides and templates.
- Secure secret distribution, queue concurrency and component self-monitoring.

Exit: multi-subnet/chained Collector test, outage restart, duplicates, out-of-order replay, partial batches, denied reporting, authorization rotation and check/plugin coverage.

## Phase 3 — Alerting, retention, metrics and database operations (0.3.x)

SRS ALT, DB, NFR.

- Rules/confirmation/hysteresis, alert lifecycle, dependencies, escalation, acknowledgment, maintenance, flapping, audit.
- SMTP, generic HTTPS webhook, internal and plugin notification providers, persistent notification queues, retries/dedup/rate controls.
- Native metric store abstraction, rollups, time partitioning, searchable online archive, export and granular overlapping retention holds.
- MariaDB primary/replica GTID setup documentation, optional semisync, lag health, manual promotion/recovery, backups/PITR.

Exit: alert scenario tests, notification outage, late historical results, archive/hold/purge safety, overlapping holds, replica lag/promotion and recovery restore drills.

## Phase 4 — Complete web application (0.4.x)

SRS UI, SEC, CFG, ALT.

- Review and approve original dashboard and resource detail designs before implementation.
- Application-managed and Apache-managed login, roles, scoped operation checks, profile and admin management.
- Dashboard presets, global/location/device health, resource/check detail, history/metrics graphs, alert/maintenance/retention views, audit and reporting.
- Native ECharts, local Font Awesome Free with optional licensed local Pro, theme builder, responsive/keyboard navigation, incremental refresh and NOC mode.

Exit: role/security tests, deep-links and breadcrumbs, functional drill-downs, accessibility/responsive tests, maintenance banners, historical search/exports, representative dashboard performance.

## Phase 5 — Deployment, reliability and release qualification (0.9.x / 1.0)

SRS PL, NFR, all domains.

- Native systemd and service accounts, prefix/path options, SELinux enforcing, firewall approval and TLS, unattended and interactive installers, offline dependency bundles and RPMs.
- Document supported distributions, compatibility, upgrade/rollback, backup/restore and disaster recovery.
- Security review, testing of least privilege, secret handling, audit, protocol boundaries, failure conditions, dependency SBOM and third-party license compliance.
- Benchmark small lab and large target (10,000 devices × 10–50 checks), with realistic payloads, multiple sources, 30-day active history sizing, archive scans, replication and backlog replay. Report tested limits and hardware; remediate or clearly disclose any target gaps.
- Publish source, release notes, signed checksums/artifacts and user/administrator/developer/API/plugin documentation with owner approval.

Exit: requirements traceability and release test matrix complete; security, deployment, recovery and capacity acceptance signed off; initial public release approved.

## Future release candidates

These are deliberately outside the initial production release except where the architecture must permit them:

- Windows Agents/Server support, Windows Event Log, Windows installer; consider FreeBSD/macOS.
- Automated agent provisioning and updates; end-to-end report signing and potential mTLS option.
- LDAP/Active Directory and group-scoped authorization enhancements.
- SNMP trap receiver.
- Prometheus-compatible storage/export, Loki, Grafana adapters.
- Dedicated Teams/Slack/Discord, SMS, PagerDuty integration.
- Automated DB failover, Galera, full Central Server application HA and tested multi-primary coordination.
- Fully user-configurable widget dashboards, Help expansion, DEB packages (beyond practical initial Debian/Ubuntu install support) and containers.

## Release policy

Use version-controlled migrations, tagged releases and semantic versioning. Keep original code/docs CC0-1.0, track and preserve third-party licenses. New planned features, changes in approved defaults or scope, and design deviations must be reviewed and reflected in SRS/SAD and acceptance tests before release.
