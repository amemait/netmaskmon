# NetmaskMon

**Distributed resource monitoring for home labs, operations centers and geographically distributed organizations.**

NetmaskMon is a planned, independently designed systems, network, application and service monitoring platform. It is intended to be lightweight at the edge, self-contained on the Central Server and extensible without mandatory external observability services.

> Project status: initial requirements and architecture established (documentation revision 0.1.0, 2026-12-18). No production software, installer, verified capacity benchmark or public repository is provided by this documentation bundle.

## Planned capabilities

- Centralized health and threshold evaluation with distributed Agents and hierarchical Collector Agents.
- Agentless network/service and SNMP monitoring plus local system checks and authorized custom plugins.
- HTTPS REST reporting, durable spooling, replay deduplication, cached policies and upstream failover.
- Per-resource monitoring, flexible templates, groups, locations and dependency relationships.
- Native operations dashboards, drill-downs, historical graphs, availability reports and read-only NOC mode.
- Alerts, acknowledgments, maintenance windows, escalation, email and generic webhook notifications.
- Searchable historical archives, data exports and granular retention holds.
- Optional MariaDB primary/replica replication; independent backup and recovery.

## Technology choices

| Layer              | Selection                                              |
|--------------------|--------------------------------------------------------|
| Server and Agents  | Python 3.11+                                           |
| Web                | Apache 2.4+, PHP 8.3+, PHP-FPM, JavaScript             |
| Storage            | MariaDB 10.11+, InnoDB                                 |
| Graphics and icons | Apache ECharts and Font Awesome Free, locally hosted   |
| Agent protocol     | Versioned HTTPS REST / JSON                            |
| Configuration      | TOML bootstrap and centrally managed MariaDB policies  |
| Deployment         | Native Linux, systemd, initially Rocky Linux 9/10 and  |
|                    | compatible RHEL systems; Debian/Ubuntu where practical |

Agents and Collectors do not require MariaDB, PHP or Apache. Only the logical Central Server retains authoritative monitoring history. Prometheus, Loki and Grafana integrations are optional future work rather than requirements to run NetmaskMon.

## Documents

- [Software Requirements Specification](SRS.md): approved functional, security, operational and quality baseline.
- [Software Architecture Document](SAD.md): logical architecture, data and component design, trust boundaries, deployment.
- [Development roadmap](ROADMAP.md): proposed phased delivery and release acceptance gates.
- [CC0 1.0 Universal](LICENSE): public-domain dedication text for original project materials.

## Naming and contribution conventions

Product: NetmaskMon. Proposed repository/package/database namespace: netmaskmon. Default configuration directory: /etc/netmaskmon/. Source/database/API naming favors lowercase snake_case, service units use netmaskmon- and service account base is configurable with standardized suffixes.

Contributions should follow independent implementation, documented interfaces, least privilege, accessible design, explicit migrations and automated tests. Do not include source/assets from proprietary systems or introduce a legacy Big Brother protocol. Preserve license and attribution information for third-party code/assets.

## Dedication

Original NetmaskMon project code and documentation are intended for release under Creative Commons Zero CC0 1.0 Universal (CC0-1.0); see [LICENSE](LICENSE) and https://creativecommons.org/publicdomain/zero/1.0/. Dependencies and third-party materials are not dedicated to the public domain by this project and retain their respective licenses. Font Awesome Pro, if used, must be independently licensed and administrator-installed; do not redistribute proprietary assets in the public bundle.

Installation and contribution instructions will be added once the repository and working implementation exist.
