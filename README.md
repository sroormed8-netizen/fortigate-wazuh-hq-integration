# FortiGate Syslog Integration with Wazuh SIEM

Technical and operational documentation for integrating a FortiGate firewall with Wazuh SIEM for centralized firewall log collection, dashboarding, reporting, and security monitoring.

## Scope

This repository documents the HQ firewall integration only.

| Component | Value |
|---|---|
| Organization | Alfa HealthCare |
| Firewall | FortiGate HQ firewall |
| FortiOS | 7.6.x |
| Wazuh Server | `192.168.88.70` |
| Wazuh Gateway | `192.168.88.1` |
| FortiGate Routing Interface | `172.16.16.254` |
| Syslog Protocol | UDP |
| Syslog Port | `514` |
| Syslog Facility | `local7` |
| Dashboard Index Pattern | `wazuh-alerts-*` |

Remote branch firewalls connected through Site-to-Site VPN are intentionally out of scope for this version. They should be documented and validated separately.

## Repository Structure

```text
.
├── docs/
│   ├── ar/                  # Arabic guides
│   └── en/                  # English guides
├── configs/                 # Reusable Wazuh and FortiGate snippets
├── dashboards/              # Wazuh Dashboard saved objects
├── examples/                # Sanitized example logs
├── SECURITY.md
├── CHANGELOG.md
└── README.md
```

## Quick Start

1. Configure Wazuh to listen for FortiGate Syslog on UDP/514.
2. Configure FortiGate to send Syslog to `192.168.88.70`.
3. Verify packet arrival with `tcpdump`.
4. Verify decoded events in Wazuh archives and Dashboard.
5. Import the FortiGate dashboard NDJSON file.

Detailed steps are available in:

- [Arabic installation guide](docs/ar/01-installation-guide.md)
- [English installation guide](docs/en/01-installation-guide.md)
- [Arabic operational guide](docs/ar/02-operational-guide.md)
- [English operational guide](docs/en/02-operational-guide.md)

## Security Notice

Do not publish real firewall backups, raw logs, credentials, VPN parameters, public IP ownership data, patient data, or internal architecture details beyond the approved scope.

All samples in this repository should be sanitized before publishing.

