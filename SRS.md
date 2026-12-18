# NetmaskMon — Software Requirements Specification

| Field | Value |
|---|---|
| Document | SRS |
| Revision | 0.1.0 |
| Date | 2026-12-18 |
| Status | Initial requirements baseline; implementation not yet started |
| Project | NetmaskMon |
| Dedication | CC0-1.0 for original project materials; third-party components retain their licenses |

## 1. Purpose and scope

NetmaskMon is an independently designed distributed resource monitoring system for home labs through geographically distributed organizations. It monitors hosts, devices, applications, services and logical resources; evaluates health centrally; presents current and historical data; and alerts responsible personnel. It is a clean-room project based on original functional requirements, not Big Brother source, assets, interface replication or legacy protocol compatibility.

In this document, SHALL identifies baseline requirements; defaults are configurable unless stated otherwise; future features are not required for the first production release. Requirements have stable identifiers for subsequent implementation and acceptance tests. Detailed schemas, wire formats, page layouts and operational limits will be finalized before their implementation. See [SAD.md](SAD.md) for design decisions and [ROADMAP.md](ROADMAP.md) for delivery phases.

## 2. Platform and deployment

- **PL-01:** The Central Server SHALL use Python 3.11+, PHP 8.3+, PHP-FPM, Apache 2.4+, MariaDB 10.11+ (InnoDB, utf8mb4), and browser JavaScript. Use locally hosted Apache ECharts and Font Awesome.
- **PL-02:** Rocky Linux 9/10 and compatible RHEL distributions are initial targets; Debian/Ubuntu support is intended where practical. The Agent core SHALL be platform-independent with OS-specific modules. Windows 10/11 and Windows Server support is deferred; FreeBSD and macOS are future considerations.
- **PL-03:** Install natively without containers, external metrics/logging servers, or a production Node.js runtime. Standard Agents and Collectors SHALL require neither MariaDB nor Apache/PHP.
- **PL-04:** Support an all-in-one Central Server, separate database server, and deployment of Central components on multiple hosts; independently scale appropriate worker/poller instances. Design for later Central Server HA (active/passive and active/active); implementation deferred.
- **PL-05:** Use Python virtual environments, pinned dependencies, online/offline installation and locally hosted static assets. Installers SHALL support interactive and unattended modes, validate prerequisites, configure required components, securely bootstrap the administrator, and perform health checks.
- **PL-06:** Installation paths and service account base prefix SHALL be configurable. Default project identifier is netmaskmon; fixed account suffixes include _api, _worker, _poller, _web, _agent and _maintenance. Propagate the prefix into service configuration and permissions; no whole-service root execution.
- **PL-07:** Use independent systemd services and timers, restart policy, graceful shutdown, resource controls and journald. Preserve existing web/database settings unless explicitly approved for modification. Support enforcing SELinux, appropriate policies/contexts, firewalld and documented manual firewall rules (including iptables); never disable protections or open unrestricted access automatically.
- **PL-08:** Support source archives, Bash installers, RPM packages and offline dependency bundles at initial release. Use Git/GitHub, semantic versioning, automated tests, signed artifacts, SHA-256 checksums, SBOM and dependency notices. DEB packages, containers and Windows installers are deferred.
- **PL-09:** Upgrades SHALL preserve identity, credentials, configuration, cached policies and undelivered reports; preflight and backup before migrations; rolling Agent upgrades and previous protocol release compatibility where practical. Roll back where database compatibility permits; document recovery for irreversible migrations. Automatic Agent software updates are deferred.

## 3. Distributed roles and reliability

- **TOP-01:** Standard Agent performs local checks and reports to assigned upstream. Collector Agent is the same core with additional inbound REST API, relay and remote polling capability. It reports its own status, receives downstream reports, polls remote targets (including agentless devices) and forwards reports to Central or another Collector. Central performs its own checks and remote polling in addition to centralized functions.
- **TOP-02:** Support hierarchical Collectors, arbitrary authorized subnet arrangements, prioritized primary/secondary upstreams, automatic failover and configurable failback. Reports use outbound-initiated HTTPS where feasible; no direct Central access is required for downstream Agents. Preserve original monitored target and source and relay identities. Prevent routing loops with path checks and bounded hops.
- **TOP-03:** Multiple sources SHALL independently monitor the same target; preserve monitoring perspective. Allow local and remote monitoring of a resource. A standard Agent may be promoted to Collector without changing persistent identity.
- **TOP-04:** Only the logical Central Server retains authoritative history, evaluates health thresholds, generates alerts/notifications initially, manages policies, and presents all dashboard/history data. Agents/Collectors keep only operational cached state, spooled undelivered records and bounded error records.
- **TOP-05:** Continue checks using last valid policy during outages. Persist undelivered reports across restarts; configure spool size/retention, indicate pressure and account for any loss when limits are exhausted. Retry with exponential backoff and jitter; prioritize fresh reports while draining backlog at controlled rate.
- **TOP-06:** At-least-once delivery with idempotent report handling and durable per-hop acknowledgment. Remove a report only after the next hop accepts durable responsibility, not merely upon receipt of a network response. Original report UUID remains unchanged across retries/relays. Delayed reports SHALL NOT overwrite newer current status.

## 4. Authentication and configuration

- **SEC-01:** Unique cryptographically generated 256-bit API key per Agent, persistent UUID, server-side key hash only, independent revocation and rotation; restrict reporting to authorized objects and relaying to authorized origins. Initial Collector trust model is trusted intermediaries with independently authenticated hops. Never forward original Agent key. Future end-to-end signed reports are deferred.
- **SEC-02:** Administrative authorization required to enroll Agents/Collectors: create identity/key in PHP admin, install credentials locally, connect and retrieve policy, activate. No unrestricted auto-enrollment. Future automated provisioning API.
- **SEC-03:** HTTPS with certificate/hostname verification and support for private CAs; no legacy BB communications. Encrypt remote database and replication connections. Optional mTLS was discussed but API keys are selected for initial release.
- **SEC-04:** Support application-managed and Apache-managed web authentication, Viewer/Operator/Administrator roles; future LDAP/Active Directory. Enforce permissions on server-side operations/data access, not just navigation. Group-scoped operator permissions are future; presets may be assigned independently of permissions.
- **SEC-05:** Separate least-privilege database users per function, prepared statements, protected bootstrap files, hashed user passwords and API keys, optional at-rest DB encryption. No routine root DB access. Provide read-only access for external reporting.
- **SEC-06:** Encrypt check credentials with authenticated encryption, keep encryption keys separately, refer to secrets by identifier, distribute only to authorized pollers, protect cached secrets, redact from logs and results, support replacement/rotation. Protect credential-verification data for downstream clients. Audit authentication and privileged changes.
- **CFG-01:** Minimal local TOML startup configuration and protected credentials; MariaDB for hosts, groups, checks, intervals, thresholds, users, dashboards, policies, notifications and operational configuration; authorized scripts on filesystem. Agents cache versioned policy JSON and rollback copy; no client database.
- **CFG-02:** All database-backed configuration SHALL be manageable through PHP administration. Dynamic changes without restart where practical, versioning and rollback. Policy distribution through Collector chains; only changed policies transferred, validate before activation. Policy includes assignments, targets, schedules, plugin parameters, authorized downstream identities, upstream routing and spool/communications settings. Health threshold definitions remain on Central.
- **CFG-03:** Automatically report inventory at startup, changes and configurable periodic refresh: hostname, addresses, OS/version, architecture, Agent version, plugin versions, capabilities. Inventory discovery MUST NOT silently overwrite administrator-defined objects.

## 5. Communications

- **COM-01:** Native HTTPS REST API, TCP 443 default, URI version /api/v1/, UTF-8 JSON, ISO 8601 UTC time, UUID entity and report identifiers, persistent HTTP connections; optional gzip. Same protocol for Central and Collector receivers. Version messages, policies and capability negotiation.
- **COM-02:** Initial Agent-facing routes: POST /api/v1/reports, POST /api/v1/heartbeat, GET /api/v1/policy, GET /api/v1/capabilities, GET /api/v1/time, POST /api/v1/inventory. Collectors implement applicable downstream-facing routes; administrative APIs separate. Use structured per-report accepted/duplicate/retryable/permanent rejection outcomes, including mixed batches; rejected permanent records go to bounded error queue.
- **COM-03:** Report contains report_id, agent_id, object_id, check_id, resource identity when applicable, observed_at, policy_version, execution_status, duration_ms, summary, named metrics (value, unit), structured details and routing metadata separate from originating payload. Preserve original observation and Central receipt timestamps; support nonnumeric observations. Execution status is not health severity.
- **COM-04:** Configurable initial wire/transport defaults:

| Parameter | Default |
|---|---:|
| Reports per batch (max) | 500 |
| Uncompressed request size (max) | 5 MiB |
| Maximum batching delay | 5 s |
| Compression threshold | 16 KiB |
| Connection timeout | 10 s |
| Request timeout | 60 s |
| Heartbeat | 60 s |
| Policy refresh | 300 s |

Limits are provisional subject to testing; reject excess safely. Support replay, partial batches, deduplication, backpressure and acknowledged durable queues.

## 6. Monitoring object and status model

- **MOD-01:** Extensible object types (host, network device, appliance, service, application, logical resource), persistent UUID, display name, description, contacts, metadata, multiple hierarchical groups, location and tags. An object need not have an address. Support explicit HOSTED_ON, RUNS_ON, DEPENDS_ON, ASSOCIATED_WITH links, multiple hosts and redundant/clustered services.
- **MOD-02:** Generic resource-instance identity for individual filesystems, interfaces, storage devices, cores, processes/groups, services, sensors, SNMP ports and certificates. Each may have its own checks, thresholds, schedule, notification rules, maintenance, acknowledgment, history and graphs. Auto-discovery with inclusion/exclusion and inherited templates; explicit overrides take precedence.
- **MOD-03:** Visible status indicators: NORMAL (green), WARNING (yellow), CRITICAL (red), UNKNOWN (orange), STALE (purple), MAINTENANCE (blue), DISABLED (gray), PENDING (slate). Colors are initial suggestions only; themable. Internally separate observed health, freshness and administrative state, preserving underlying health during maintenance/acknowledgment/disablement. Never rely solely on color for interpretation.
- **MOD-04:** Central SHALL evaluate raw measurements and configured rules. Agents/plugins report observations and execution outcomes, not threshold severity. Keep execution failure separate from an observed service failure. Support numeric comparison, ranges, equality, patterns, rates, duration, consecutive observations, composite AND/OR conditions and hysteresis. Maintain warning/critical/recovery thresholds.
- **MOD-05:** Aggregate by most severe applicable state by default; allow exclusions, configurable aggregation and quorum with multiple monitoring viewpoints. Support explicit dependency relationships, prevent circular dependency definitions and suppress cascading notifications without losing observations.
- **MOD-06:** Support templates, multiple template/group membership, explicit precedence and overrides; order (lowest to highest): global, template, group, object, check/resource-specific override. Display effective configuration and provenance.

## 7. Check execution and built-ins

- **CHK-01:** Common polling engine and plugin specification across applicable components. Independently schedule checks concurrently with worker limits, randomized offsets, execution timeouts, avoid same-check/source overlap; record duration, scheduling delay and misses. Support authorized on-demand check dispatch. Central schedules health-triggered early retries; Agent can retry execution and transport failures.
- **CHK-02:** Initial defaults: normal interval 300 s; check timeout 10 s; retry interval 30 s; consecutive failures 3; recovery successes 1; expiration 900 s. Override globally, by template/group/object or check/resource; coordinate early-retry delivery and freshness.
- **CHK-03:** Built-in local checks: CPU (overall/per core, load, I/O wait), memory/swap, filesystem (capacity, space, inode, mount), storage I/O/latency/SMART, network interface (state, rates, errors, drops), process presence/count/resources, service state/restarts, uptime/reboot/hostname/time synchronization, available hardware sensors, file presence/size/permissions/mtime/checksum, logs, available and security updates plus reboot need. Explicitly configure utilities/privileges where necessary.
- **CHK-04:** Built-in remote checks: ICMP reachability/latency/loss; TCP connect/time; protocol-specific UDP response; DNS record/content/latency; HTTP/S status, redirects, content/latency; TLS chain/hostname/expiry; SMTP/S STARTTLS, IMAP/POP3, SSH banner, FTP/SFTP (optional auth), MariaDB/MySQL (auth/optional query), LDAP/S (bind/optional search), NTP offset, SNMP. Distinguish port connect from application-level health. Agentless targets supported.
- **CHK-05:** SNMPv2c/v3 (v3 preferred), numeric/named OIDs, GET/GETNEXT/GETBULK, device/interface statistics, counter rollover/reset and rate handling, reusable templates, protected credentials. Trap receiver deferred.
- **CHK-06:** Locally installed and authorized custom executable plugins (Python, Bash, PHP, future PowerShell, etc.); versioned manifest/parameters, JSON input and stdout output, stderr diagnostics, execution codes, measurement arrays and details, timeout, privilege isolation, resource/concurrency controls where supported. Never allow remotely supplied arbitrary shell commands or automatic execution of downloaded plugins.
- **CHK-07:** Log monitoring: literals/regex, include/exclude filters, frequency/count, persistent offsets, rotation/truncation handling, optional matching-line excerpts, journald. Report observations and summaries, not a full log shipping system; redact secrets. Windows event logs later.
- **CHK-08:** Templates for common Linux, Apache, MariaDB, Postfix, switch, UPS and eventually Windows roles. Provide configuration inheritance and resource discovery.

## 8. Alerts and notification

- **ALT-01:** Distinguish status, alert and notification. Open after failure confirmation; one active alert per monitored condition, unique ID, update severity instead of duplicates; resolve automatically on recovery. Record all lifecycle events. Stale delayed historical events SHALL NOT send present-day notifications for already resolved conditions.
- **ALT-02:** Initial channels: SMTP, generic HTTPS webhook, in-application notifications, authorized custom notification plugins; common provider interface. Future SMS, PagerDuty, Teams/Slack/Discord integrations. Recipients may have multiple destinations, contacts/groups, preferences and on-call assignments.
- **ALT-03:** Match rules by object/group/location/tag, resource/check, severity, duration, schedule, source, recipient/group, and lifecycle event. Recurring schedules, holidays, timezone/on-call rotations. Multiple matching rules permitted; deduplicate equivalent notifications.
- **ALT-04:** Escalation stages configurable by severity/duration, recipients, repeat timing. Stop on recovery and by default acknowledgment; critical policies may override. Example stages 0/15/30/60 min. No mandatory example recipients.
- **ALT-05:** Acknowledge with user, timestamp, comment, optional expiration and ticket; temporary or indefinite. Suppress notifications by default, not health or monitoring. Severity increase may invalidate acknowledgment by policy.
- **ALT-06:** Immediate, scheduled, recurring and overlapping maintenance for check/resource/object/group/Collector subtree. Continue monitoring/history; suppress notifications; expiry and unresolved-condition reevaluation automatic. Log create, modify, cancel, activate, extend, expire and manual termination with ID, impacted objects, scheduled/actual timestamps, actor, reason and ticket. Display timelines and optional chart overlays.
- **ALT-07:** Correlate dependency-related conditions, suppress unnecessary downstream notifications (including Collector outages), preserve individual health/history, identify suppressing cause, reevaluate upon recovery, support summary notifications.
- **ALT-08:** Flapping is a separate flag, not replacement status: default 6 transitions in 30 min, clear after 15 min stability. Initial flapping notification and suppress repetitive notices until stable.
- **ALT-09:** Persistent notification queue; record alert ID, recipient/channel, contents, timestamps, attempts, provider response, status. Distinguish provider acceptance from final delivery. Defaults: 60 s first retry, 30 min max delay, 10 attempts, 60 min repeat. Configurable rate limiting, exponential retries, deduplication where supported, failed delivery monitoring.
- **ALT-10:** Viewer can view alerts/history; Operator may acknowledge/comment and initiate maintenance; Administrator configures rules, escalation, credentials, test notifications and all admin functions. Audit actions. Group-scoped authorization extensibility.

## 9. Data storage, retention and replication

- **DB-01:** Single configurable MariaDB database (default netmaskmon); lowercase snake_case tables/fields/API; InnoDB, utf8mb4; BIGINT UNSIGNED internal keys, globally unique external UUIDs, UTC DATETIME(6). Separate logical configuration, inventory, relationships, current state, history, metrics, alerts, maintenance, notification, security, processing and audit domains.
- **DB-02:** Separate current status, observations and transitions; persist every accepted observation by default, configurable unchanged-observation omission; retain all status transitions. Preserve source, resource, observation/receipt time. Apply related state/history/alert work transactionally where appropriate.
- **DB-03:** Named metric catalog, numeric samples with unit/type, multiple metrics/check, configurable sampling; raw and configurable 5-minute/hourly/daily aggregates (min/max/avg/count and appropriate counter/rate semantics). Provide native charts, metrics storage abstraction; MariaDB initial backend. Optional future Prometheus-compatible storage/export, Loki logs and Grafana; no required external service or dependency.
- **DB-04:** Persistent MariaDB queue backend with replaceable abstraction, separate work types (ingestion, scheduled/on-demand checks, alerts, notification, policies, maintenance). Transactional claiming, leases, expired lease recovery, retries, priorities, failed work, idempotence.
- **DB-05:** Use compact keys, appropriate composite indexes, batch writes and time partitions for large historical data; automatically maintain partitions. Enforce configuration foreign keys; application-level integrity where partition restrictions require it. Deduplication independent of partition-drop behavior.
- **DB-06:** Support single database or optional native GTID primary/replica replication, one or more replicas, asynchronous default and optional semisynchronous, TLS, read replicas for reporting, primary for fresh state and writes. Manual promotion initially; automated failover and Galera deferred. Monitor connectivity/lag/errors/read-only/semisync health/binlog usage. Replication does not guarantee zero data loss and is not a backup.
- **DB-07:** Online archive remains searchable through web; allow separate offline export for long-term/legal holds, with manifest, schema metadata, timestamps and checksums. Retention independent per data category, optional object override; purge age measured from data/event time as applicable, not additional archive duration.

| Data category | Archive age (days) | Total retention (days) |
|---|---:|---:|
| Raw observations | 30 | 90 |
| Raw metrics | 30 | 90 |
| Aggregated metrics | 90 | 730 |
| Status transitions | 90 | 730 |
| Alert history | 90 | 730 |
| Maintenance history | 90 | 730 |
| Notification history | 30 | 365 |
| Security/audit history | 90 | 730 |

- **DB-08:** Retention holds support whole system, location, groups, tags, objects, resource instances, checks, alerts, date range and combinations. Choose any applicable categories including observations, metrics, transitions, alerts/notifications, maintenance, audit, configuration/inventory history; support fixed object membership at creation (default) and dynamic matching. Indefinite protection until explicit authorized release by default. Overlapping holds remain effective independently; audit creation/modification/release/export and require release reason. Archive/search allowed, purge prohibited. Verify held data before dropping partitions, fail safe on preservation error. Cannot recover previously purged data.
- **DB-09:** Ordered, version-controlled migrations, schema version checks at startup, authorized upgrades and pre-upgrade backups. Support mariadb-backup, binary log PITR, integrity verification, restoration documentation, backup of encryption keys/configuration/archives/custom plugins/TLS/themes/branding. Independent backups required despite replication.

## 10. Web experience

- **UI-01:** Consistent header with company logo placeholder, clickable breadcrumbs, current date/time using profile format/timezone, profile link, optional help placeholder; persistent/collapsible active navigation showing permitted pages; adaptive smaller-screen menu. Display data freshness and communication errors.
- **UI-02:** Original operations dashboard with scoped global health, location health, compact per-device indicators, alert/status counts and availability cards. Click all relevant status elements to drill down. Tooltips show identity, status, affected checks and timestamp. Collapsible/filterable location sections and aggregates for large groups.
- **UI-03:** Menus: dashboards, alerts, resources/resource tree, performance, reports, logs (events/application/audit), maintenance, policies, infrastructure, administration; visible based on authorization. Presets for global, network, systems, applications, security, location, full dependency chain and internal monitoring; assign defaults/available views by role, group or user separately from access rights. Arbitrary user-created widget dashboards deferred.
- **UI-04:** Standard detail pages with relevant attributes/current health, individual checks, ECharts metric graphics, paginated observations/transition/alert events, relationships/dependencies, configuration subject to role. Resource-specific charts (e.g. available vs total filesystem capacity, thresholds). Alert detail includes target/check, condition, timestamp and history. Maintenance banner shows actual/effective start/end date/time, reason and inherited parent when applicable; optional timeline overlay.
- **UI-05:** Availability reports identify selected period (24 h, 7 d, 30 d etc.), configurable maintenance treatment and UNKNOWN/STALE treatment, aggregation/dependency policy and explicit monitoring coverage.
- **UI-06:** Profiles: display name, password (where app-managed), timezone, date/time format, theme, default dashboard, refresh/history preferences, pagination, authorized notification preferences. System defaults.
- **UI-07:** Complete theme palette via CSS variables and ECharts colors (backgrounds, navigation/header, text/borders, links/controls, status colors, charts). Themes do not change spacing, layouts or font family/style. Default light/dark/high-contrast and administrator custom themes. Font Awesome Free default, optional separately installed Pro; no CDN/proprietary assets in public distribution.
- **UI-08:** Asynchronous incremental refresh, preserve scroll/filter/selection, pause and stale indicator; dashboard/details 15 s default, min user-selectable 5 s, history manual, pagination 50 default. Server-side filtering/pagination/aggregation. Responsive desktop/tablet/mobile, keyboard access, status text/icons in addition to colors.
- **UI-09:** Full-screen read-only NOC mode, optionally dedicated scoped account, rotating dashboards, adjustable refresh, prominent stale indication and high-visibility statuses. No write privileges conferred by display mode.

## 11. Operational and quality requirements

- **NFR-01:** Design target 10,000 monitored devices, 10–50 checks per device (up to 500,000 checks); 5-minute interval at upper bound gives approximately 1,667 results/s or 144 million/day; these are sizing estimates, not benchmarks. Validate ingestion, queue recovery, polling, dashboards, archive/hold and storage capacity under representative sustained and outage-backlog workloads. Small installations avoid extra infrastructure.
- **NFR-02:** Internal health monitoring of services, queues and processing delays, DB connectivity/replication, Collectors, spool utilization, errors, historical storage; expose as ordinary statuses. Centrally store timestamps in UTC; display user timezone.
- **NFR-03:** Dedicated audit history and independent retention for security/authentication, configuration, acknowledgments, maintenance, credential and hold actions. Appropriate role checks, validation, least privilege and safe defaults throughout.
- **NFR-04:** Publish REST and plugin specifications, installation/upgrade, administrator/developer/operations documentation. Release test coverage for protocol versioning, durable delivery, failover, policy cache, threshold/alert semantics, authorization, recovery and responsive UI.
- **NFR-05:** Original code and documentation planned for CC0-1.0; preserve third-party licenses, attribution and notices; use independent implementation and document provenance. No proprietary BB material and no legacy BB protocol.

## 12. Acceptance and unresolved details

The requirements baseline is approved in principle from the design discussions; it is not a certification of implemented functionality. Before implementation, resolve exact API schemas and error semantics, policy command dispatch, entity/resource identity/reconciliation, rule DSL and precedence edge cases, queue lease/fencing semantics, storage sizing and deduplication horizon, group availability formula, notification retry behavior, retention hold race/concurrency protection, secret key-management/rotation, role permission granularity and individual UI designs. Confirm exact NOC features and installer conventions beyond the agreed defaults as part of detailed design.

Every requirement shall map to one or more test cases and an implementation phase. A provision for a future feature is not a commitment that the first release provides that feature.
