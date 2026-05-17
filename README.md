# FortiGate Syslog Integration with Wazuh SIEM

Technical and operational documentation for integrating a FortiGate firewall with Wazuh SIEM for centralized firewall log collection, dashboarding, reporting, and security monitoring.

## Scope

This repository documents the HQ firewall integration only.

| Component | Value |
|---|---|
| Organization | Example Healthcare Organization |
| Firewall | FortiGate HQ firewall |
| FortiOS | 7.6.x |
| Wazuh Server | `<WAZUH_SERVER_IP>` |
| Wazuh Network Gateway | `<WAZUH_NETWORK_GATEWAY_IP>` |
| FortiGate Network Gateway | `<FORTIGATE_NETWORK_GATEWAY_IP>` |
| Syslog Protocol | UDP |
| Syslog Port | `514` |
| Syslog Facility | `local7` |
| Dashboard Index Pattern | `wazuh-alerts-*` |

This repository documents a same-infrastructure HQ deployment only.

## Repository Structure

```text
.
├── docs/
│   ├── ar/                  # Arabic guides
│   └── en/                  # English guides
├── configs/                 # Reusable Wazuh and FortiGate snippets
├── dashboards/              # Wazuh Dashboard saved objects
├── assets/screenshots/      # Sanitized screenshots for GitHub documentation
├── examples/                # Sanitized example logs
├── SECURITY.md
├── CHANGELOG.md
└── README.md
```

## Screenshots

Screenshots should be added only after sanitization. Do not publish images that expose real IP addresses, hostnames, usernames, device serial numbers, public IP ownership data, event payloads, or organization-specific identifiers.

Recommended screenshot files:

| File | Purpose |
|---|---|
| `assets/screenshots/fortigate-syslog-settings.png` | FortiGate Syslog configuration view |
| `assets/screenshots/wazuh-syslog-listener.png` | Wazuh UDP/514 listener verification |
| `assets/screenshots/wazuh-fortigate-events.png` | Wazuh Discover view showing FortiGate events |
| `assets/screenshots/fortigate-dashboard-overview.png` | Final FortiGate monitoring dashboard |

When sanitized screenshots are available, reference them in this section:

### FortiGate Syslog Settings

![FortiGate Syslog Settings](assets/screenshots/fortigate-syslog-settings.png)

### Wazuh Syslog Listener

![Wazuh Syslog Listener](assets/screenshots/wazuh-syslog-listener.png)

### Wazuh FortiGate Events

![Wazuh FortiGate Events](assets/screenshots/wazuh-fortigate-events.png)

### FortiGate Dashboard Overview

![FortiGate Dashboard Overview](assets/screenshots/fortigate-dashboard-overview.png)

## Quick Start

1. Configure Wazuh to listen for FortiGate Syslog on UDP/514.
2. Configure FortiGate to send Syslog to `<WAZUH_SERVER_IP>`.
3. Verify packet arrival with `tcpdump`.
4. Verify decoded events in Wazuh archives and Dashboard.
5. Import the FortiGate dashboard NDJSON file.

Detailed steps are available in:

- [Arabic installation guide](docs/ar/01-installation-guide.md)
- [English installation guide](docs/en/01-installation-guide.md)
- [Arabic operational guide](docs/ar/02-operational-guide.md)
- [English operational guide](docs/en/02-operational-guide.md)
- [Arabic screenshot sanitization guide](docs/ar/05-screenshot-sanitization.md)
- [English screenshot sanitization guide](docs/en/05-screenshot-sanitization.md)

## Security Notice

Do not publish real firewall backups, raw logs, credentials, public IP ownership data, patient data, or internal architecture details beyond the approved scope.

All samples in this repository should be sanitized before publishing.

