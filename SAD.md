# NetmaskMon — Software Architecture Document

| Field | Value |
|---|---|
| Revision | 0.1.0 |
| Date | 2026-12-18 |
| Status | Initial design baseline; detailed design and implementation pending |
| Requirements | [SRS.md](SRS.md) |
| Delivery plan | [ROADMAP.md](ROADMAP.md) |

## 1. Architectural objectives

Build an original, self-contained monitoring platform with a lightweight distributed edge and a logically central source of truth. Separate collection from health evaluation, current state from history, and alerts from notification delivery. Maintain a single logical Central Server even when its components are deployed on multiple hosts. Keep dependencies modest, permit incremental upgrades and horizontal worker scaling, and provide interfaces for alternative metric stores, queues, notification providers and authentication providers. No Big Brother code, proprietary UI assets or wire protocol are used.

Requirements identifiers in this document refer to the SRS.

## 2. Deployment topology (TOP-01–06, PL-04)

```mermaid
flowchart LR
  A[Agent] -->|HTTPS reports / policy retrieval| C[Central Server]
  subgraph Site1[Firewalled network A]
    A1[Agent] -->|HTTPS| K1[Collector Agent]
    K1 -.->|service polling| A1
    K1 -.->|service polling| D1[Agentless device]
  end
  subgraph Site2[Firewalled network B]
    A2[Agent] -->|HTTPS| K2[Collector Agent]
    K2 -.->|service polling| D2[Agentless device]
  end
  K1 -->|HTTPS reports / policies| C
  K2 -->|HTTPS hierarchical relay| K1
  K2 -.->|alternate upstream HTTPS| C
  C -.->|remote polling where permitted| A
  C --> DB[(MariaDB)]
  W[Browser] -->|HTTPS| C
```

The arrows indicate illustrative permitted paths, not mandatory routing or automatic discovery. Configure a prioritized upstream list for each edge component; only authorized relationships are accepted. A Collector has standard Agent capabilities plus an inbound HTTPS receiver, relay, cache for assigned downstream policy and verification data, and shared remote poller. Local spool and durable ACK transfer responsibility one hop at a time. A Collector outage does not stop downstream local monitoring. Alternative Collectors can accept assigned children with valid policy/authentication data. No edge component has a history database or dashboard. Independent sources retain distinct monitoring perspectives; redundant routes are deduplicated, not treated as independent measurements.

## 3. Central logical components (PL-04, DB-04, TOP-04)

```mermaid
flowchart TB
  Edge[Agents and Collectors] --> Apache[Apache TLS and routing]
  Browser[Authorized browsers] --> Apache
  Apache --> API[Python API / ingestion]
  Apache --> PHP[PHP-FPM web interface]
  API --> Q[(MariaDB queues)]
  Q --> Processor[Status processor]
  Poller[Network poller] --> API
  Policy[Policy manager] --> Q
  API --> Policy
  Processor --> DB[(MariaDB authoritative data)]
  Processor --> Q
  Q --> Alert[Alert manager]
  Alert --> Q
  Q --> Notify[Notification provider workers]
  Notify --> External[SMTP / HTTPS / local notification plugins]
  PHP --> DB
  PHP --> Q
  Maintenance[Maintenance / archive / rollup / backup] --> DB
  Health[Internal health monitor] --> API
```

| Component | Design responsibility |
|---|---|
| Apache | TLS, routing, PHP-FPM, optional Apache authentication for web only; separate API authentication boundaries |
| API / report ingestion | Authorize request and target/origin, validate payload, assign receipt metadata, durable queue and duplicate handling |
| Status processor | Raw observation history, threshold evaluation, state freshness/aggregation, transactional alert-work generation |
| Network poller | Assign and execute remote check jobs, report results through standard processing pathway |
| Policy manager | Effective policy generation/versioning, configuration validation, downstream policy retrieval, authorized job dispatch |
| Alert manager | Lifecycle, confirmation/hysteresis consumption, suppression, escalation, maintenance, flapping, notification requests |
| Notification workers | Queue delivery, retries and channel adapters; store outcomes |
| Data maintenance | Rollups, retention, online archive, exports, holds, database backup coordination |
| PHP / JavaScript | Role and scope checks, queries, presentation, validated admin transactions and work submission; charting with ECharts |
| Health monitor | Component/queue/DB/replication/storage/Collector health, submitted as ordinary observations |

Component boundaries are logical, not necessarily one process per box. Report-ingestion and API may share a service; notification delivery may scale independently of the Alert Manager. A single MariaDB instance holds both logical data stores depicted. PHP is not responsible for background check execution. Detailed Python frameworks/connectors remain selectable once compatibility, security and load are tested.

## 4. Edge and common execution architecture (CHK, CFG, COM)

Shared Python modules: transport/authentication, schema validation, policy cache/versioning, spool, scheduler, resource inventory, check registry, plugin execution, metrics normalization, health and logging. OS-specific adapters expose local resources, privilege helpers and install/service integration. Collector adds receive/relay and remote checks; Central poller shares remote check engine. No raw threshold severity imposed at edge.

Check execution emits a result for each applicable check/resource/source identity. Plugins are local authorized executables with versioned manifest and validated JSON parameters; stdout structured JSON, stderr diagnostic output; no remote shell or arbitrary executable selection. Restrict environment and apply bounded timeout, output, concurrency and privilege. Sensitive checks use authorized credential references. SNMP and other authenticated checks run in assigned pollers; do not distribute all secrets to all collectors.

Scheduler uses independent intervals, jitter, worker concurrency limits and non-overlap per source/check/resource. Central issues authorized early retries and on-demand work through an outbound-compatible control mechanism. Exact command route and delivery latency are detailed-design items (not fixed by the initial endpoint list). Discovery stores resource identity and mapping; reconcile changing interface names, device IDs, mount changes and disappearances without silent replacement of administrator configuration.

## 5. Protocol and delivery design (COM-01–04, TOP-05–06)

### Initial surface

| Method | Path |
|---|---|
| POST | /api/v1/reports |
| POST | /api/v1/heartbeat |
| GET | /api/v1/policy |
| GET | /api/v1/capabilities |
| GET | /api/v1/time |
| POST | /api/v1/inventory |

HTTPS over TCP 443 by default, JSON UTF-8, ISO 8601 UTC, UUIDs, optional gzip. Use SRS limits (500 reports, 5 MiB uncompressed, etc.). Administrative API separate. Reject oversized compressed/uncompressed input safely; structured response and per-report dispositions. TLS cert and hostname verification with local private CA support. Individual API keys per hop; a Collector is a trusted intermediary, but constrain permitted origins and verify forwarded target assignment. Do not include origin secret in relay payload. Forwarding metadata separately records path/hop count. Future origin signatures remain extensible.

Example observation (illustrative UUID values and schema, not normative API contract):

```json
{
  "report_id": "019425d0-2000-7000-8000-000000000001",
  "agent_id": "019425d0-2000-7000-8000-000000000002",
  "object_id": "019425d0-2000-7000-8000-000000000003",
  "check_id": "019425d0-2000-7000-8000-000000000004",
  "resource_id": "019425d0-2000-7000-8000-000000000005",
  "observed_at": "2026-12-18T07:00:00Z",
  "policy_version": 17,
  "execution_status": "success",
  "duration_ms": 42,
  "summary": "Filesystem measurements collected",
  "metrics": [
    {"name": "disk_used_percent", "value": 76.4, "unit": "%"},
    {"name": "disk_available_bytes", "value": 12884901888, "unit": "bytes"}
  ],
  "details": {}
}
```

Use failure/result fields to distinguish executed successfully with an unreachable target from inability to execute. Exact enum, schema, UUID version, resource reporting, timestamp skew policy and capability negotiation are open.

### Durable delivery

```mermaid
sequenceDiagram
  participant A as Agent
  participant K as Collector
  participant C as Central API
  participant Q as Durable queue
  A->>A: Persist report with original UUID
  A->>K: Submit batch
  K->>K: Validate and persist accepted reports
  K-->>A: Per-report durable ACK
  A->>A: Release acknowledged records
  K->>C: Relay with original identity
  C->>Q: Commit accepted reports and dedup record
  Q-->>C: Committed
  C-->>K: Per-report durable ACK
  K->>K: Release acknowledged records
```

On timeout, retry with same IDs using exponential backoff, jitter and bounded parallelism. Acknowledge only durable commitment; duplicate ACK means already accepted durably. Temporary rejection is retryable; permanent rejection logged in bounded quarantine. Capacity exhaustion must be observable, not silent; precise loss/eviction policy to be specified. Collector store can survive process/host restart but a destroyed spool disk can lose accepted data; this is not end-to-end zero-loss HA. Fresh reports and bounded backlog drains can coexist. Prevent delayed historical reports changing current status; tie-breaking, replay horizon and clock skew handling need explicit testable rules.

## 6. State processing and alerts (MOD-03–05, ALT)

Logical identity key for current status: monitored object, check, resource instance (if applicable), monitoring source. Track latest effective observation, execution state, health severity, freshness, admin state, acknowledgment and suppression separately. PENDING before first result; STALE when overdue. Maintain original timestamps and Central receipt. Each valid observation persists (unless configured unchanged-observation omission); state transitions persist. Historic observations cannot trigger stale present-day alerts or overwrite newer current state.

Central evaluates rules with versioned configuration, duration and count confirmation, hysteresis and multi-source quorum. Define deterministic ordering and historical evaluation semantics in detailed design. Alert identity follows condition identity; alert open/update/resolve independent of notification lifecycle. Suppression reasons tracked (acknowledgment, maintenance, dependency, flapping, rule scheduling); preserve underlying health.

Use transactions and idempotency keys for current state/history/alert work and subsequent notification requests; acknowledge queue work only after committed effects. External SMTP/webhooks may accept a request before the worker records the response, so a retried external notification is possible. Deduplicate where receiver supports it; record provider submission separately from confirmed end-recipient delivery.

## 7. Logical data design (DB-01–09)

These are candidate table families, not final DDL. All names lowercase snake_case. Numeric BIGINT UNSIGNED primary/relation keys with unique external UUIDs where appropriate; UTC DATETIME(6). InnoDB/utf8mb4.

| Family | Candidate entities |
|---|---|
| Identity and access | users, roles, user_roles, agents, agent_key_hashes, authorized_routes, credentials |
| Inventory and resources | objects, object_types, locations, groups, group_members, tags, object_tags, object_relationships, resource_instances, inventory_history |
| Configuration | check_templates, template_assignments, checks, check_assignments, threshold_rules, policy_versions, settings, dashboards, themes, configuration_history |
| Status | current_status, observations, status_transitions, observation_details |
| Metrics | metric_catalog, metric_samples, metric_rollups |
| Alerts and maintenance | alerts, alert_events, acknowledgments, dependencies, maintenance_windows, maintenance_events |
| Notifications | recipients, contact_groups, schedules, notification_rules, escalation_policies, notification_jobs, notification_history |
| Operational processing | report_dedup, report_queue, work_queue, failed_work, worker_lease |
| Administration | audit_events, retention_policies, retention_holds, hold_scope, archive_catalog, export_manifests, schema_migrations |

Core configuration tables with referential constraints; use compact keys, batch writes, query-driven indexes. In MariaDB, time-partitioned tables have unique-key partition-column restrictions and cannot use foreign keys; application validation and standalone deduplication records must preserve integrity. Dedup horizon must cover valid report replay/spool lifetime and not disappear merely on history purge. Monitor dedup size and define expiry policy with explicit old-report disposition. Avoid per-row heavy indexing and excessive reads on the ingest path. Design queue abstraction, initial transactional MariaDB claims/leases, timeout recovery and fencing against expired workers. Claim implementation may use row-locking with SKIP LOCKED under supported MariaDB versions after concurrency testing.

Metrics abstraction supports write/query/rollup/retention/export capabilities; define consistent retention/hold semantics before future backends. Default MariaDB raw samples and aggregates, appropriate gauge/counter/rate behavior; ECharts only display. No assumption that external metrics stores are authoritative alert engines.

### History and holds

Active and online-archived data are both searchable through consistent interfaces. Archive and purge ages are in SRS DB-07 (raw 30/90 days). Physical archive storage and partition granularity depend on sizing tests; archival is not a data deletion. Historical exports include stable format, manifest, schema metadata, checksums, time range, scope, and audit trail. Choose category, object/resource scope and time range for holds; fixed captures membership, dynamic includes matching changes. Protect late-arriving covered data, preserve requisite metadata, enforce overlapping holds, check holds and verified copy before irreversible partition deletion. Serialize hold creation/updates with purge decisions; if verification fails, do not purge. Explicit release requires reason/authorization, and never removes another hold. Hold does not imply immutable external/WORM storage or legal compliance certification.

### Replication and backup

```mermaid
flowchart LR
  S[Central components] -->|writes and fresh reads| P[(Primary MariaDB)]
  P -->|GTID replication over TLS| R[(Read-only replica)]
  S -.->|optional historical reads| R
  P --> B[Independent encrypted backups and binlogs]
```

Native GTID asynchronous default, optional semisynchronous mode; may lag or fall back to asynchronous, not a zero-RPO guarantee. Read replicas serve historical queries only when appropriate for freshness; use primary for state, queues and read-after-write actions. Monitor lag, errors, read-only state, semisync and binlogs. Manual promotion initially: validate recovery point and fence old primary; prevent simultaneous writers and ensure app/queue consistency. Full automated failover and Galera deferred. Back up database with mariadb-backup, binlogs for PITR and separately protected keys/config/assets; test restoration incl. archive and holds. Replication is not independent backup.

## 8. Trust, access and secrets (SEC, PL-06–07, NFR-03)

- Trust boundary: browser vs Central, authenticated API hop, downstream Collector authorization, database users and local executable plugins. Validate input sizes, schemas, identity and ownership at every applicable boundary; no credentials in logs/reports. Preserve API/web authentication separation.
- Application-managed authentication plus trusted Apache-managed integration with server-side role mapping; do not accept spoofed identity headers from untrusted clients. Future LDAP/AD adapter. CSRF protection for browser state-changing operations, secure session handling, password hashing and rate limits; precise mechanisms/security tests to be finalized.
- Unique random 256-bit API keys; verification hashes distributed only to assigned Collectors, support rotation/revocation and offline cache tradeoffs (revocation delay requires policy). Credentials are separately encrypted at rest, verified TLS in transit, decrypted only by authorized pollers. Key storage and recovery policy to be specified.
- Service functions use separate OS accounts and least-privilege DB accounts; code/plugins read-only, private credentials, bounded capabilities for special checks rather than root. SELinux enforcing policy, systemd hardening and explicit network approvals.
- Dedicated audit records for administrative/security actions, maintenance, authentication, notifications where applicable and retention holds. Avoid secrets in audit content. Group-scoped authorization extension deferred; require server-side permissions from initial release.

## 9. Presentation architecture (UI)

Apache/PHP-FPM with JavaScript, same shell for pages; role-aware navigation and clickable breadcrumb, logo, user date/time and profile, optional Help. Original dashboard uses global/location summaries, per-device compact status glyphs, availability period and coverage, drill-down history. Admin-assigned presets instead of arbitrary widgets. Permission and dashboard assignments independent. Use shared detail layout and resource-specific cards, tabs and metrics. Banner displays maintenance start/end, reason and inherited parent. Availability formula and unknown/maintenance treatment configurable; disclose coverage. Use local ECharts, Font Awesome Free (optional locally supplied Pro); CSS theme tokens and consistent fonts/layout. Theme changes color, not spacing/geometry. Responsive, keyboard accessible, non-color status signals, async incremental 15-second refresh, pause/stale indicator, server pagination/filtering, read-only NOC mode with optional restricted account and configurable rotation. Detailed page designs are to be reviewed before implementation.

## 10. Native install and operations (PL)

Default namespace: netmaskmon. Paths configurable; proposed defaults:

| Path | Purpose |
|---|---|
| /opt/netmaskmon/ | Versioned application and venv/; web/ with public-only document root |
| /etc/netmaskmon/ | TOML, credentials/ |
| /var/lib/netmaskmon/ | State, spool/, cache/, exports/ |
| /var/log/netmaskmon/ | Optional files, with journald default |
| /run/netmaskmon/ | Runtime files, sockets |
| /usr/local/lib/netmaskmon/plugins/ | Site-authorized plugins |
| /usr/share/doc/netmaskmon/ | Docs |

Use per-role installed subset. Agent/Collector do not need web/database stack; Collector uses lightweight Python HTTPS server. Apache routes Central API to Python service and web to dedicated PHP-FPM pool. Service account prefix configurable (default netmaskmon), fixed suffix roles _api, _worker, _poller, _web, _agent, _maintenance; validate prefix and collisions before applying; never hardcode accounts. Standard public port 443; remote MariaDB 3306, polling/service and SMTP ports as configured. No inbound agent API for standard Agent. Collector requires authorized inbound HTTPS. On system with existing web listener, configure addresses/ports without disrupting services.

Systemd units: netmaskmon-api, -processor, -poller, -policy, -alert, -notify, -health, -agent, -collector (.service); netmaskmon-archive, -purge, -rollup, -backup (.timer + service). Unit names proposed consistent with approved convention. Independent service controls, restart and graceful shutdown; scalable instance units when tested. Use approved installer steps, protected secrets, offline wheels/dependencies, package/release signing, smoke tests and restore documentation. Expose component health through normal monitoring; independent external monitoring can detect a full Central outage (recommendation, not a new baseline dependency).

## 11. Capacity/testing and design decisions

Design for 10,000 devices × up to 50 checks, nominal 5-minute intervals: 500,000 check identities before multi-source/resource expansion, ~1,667 results/s, ~4.32 billion observations in 30 days if every check records each outcome. Each observation may contain several metrics; payloads, indexes, replication and archives increase capacity requirements. No claim that one MariaDB node can sustain target. Test representative payload/data cardinality, skew, partitions, batch ingestion, concurrent workers, replica lag, historical queries, dashboard freshness and backlog bursts; size compute/disk/network and retention accordingly.

Proposed implementation decisions requiring explicit design/test before commitment: Python REST framework and DB driver; exact schemas/indexes/migrations and archive physical layout; validity rules, idempotency/lease fencing and timestamp ordering; heartbeat and control-plane dispatch; resource discovery/reconciliation; availability math; authentication session/role mapping; encryption key rotation; spool exhaustion and revocation lag; notification integration failure semantics; installation support matrix and package paths; exact UI layouts and help content. No generated SQL or working services are included in this baseline.

## 12. External technical references

- MariaDB partitioning limitations: https://mariadb.com/docs/server/server-usage/partitioning-tables/partitioning-limitations
- MariaDB GTID replication: https://mariadb.com/docs/server/ha-and-performance/standard-replication/gtid
- MariaDB semisynchronous replication: https://mariadb.com/docs/server/ha-and-performance/standard-replication/semisynchronous-replication
- MariaDB point-in-time recovery: https://mariadb.com/docs/server/server-usage/backup-and-restore/mariadb-backup/point-in-time-recovery-pitr-mariadb-backup
- OWASP REST Security: https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html
- OWASP Secrets Management: https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html
- Apache ECharts: https://echarts.apache.org/
- Font Awesome Pro terms: https://fontawesome.com/license/
- RHEL 9 Python packages: https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html-single/installing_and_using_dynamic_programming_languages/installing_and_using_dynamic_programming_languages
