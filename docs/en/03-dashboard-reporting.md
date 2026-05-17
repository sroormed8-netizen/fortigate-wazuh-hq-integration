# Dashboard and Reporting

## 1. Create Index Pattern

From Wazuh Dashboard:

```text
Dashboard Management -> Index Patterns -> Create index pattern
```

Index pattern:

```text
wazuh-alerts-*
```

Time field:

```text
@timestamp
```

## 2. Import Dashboard

Import the file:

```text
dashboards/fortigate_dashboard.ndjson
```

From:

```text
Dashboard Management -> Saved Objects -> Import
```

When conflicts appear, choose:

```text
Automatically overwrite conflicts
```

## 3. Recommended Visualizations

| Name | Type | Purpose |
|---|---|---|
| FGT - Events Over Time | Line | Event volume over time |
| FGT - Traffic by Action | Pie | pass/block/drop distribution |
| FGT - Top Source IPs | Data Table | Most active source IPs |
| FGT - Top Destination Ports | Bar | Most targeted destination ports |
| FGT - Top Applications | Data Table | Most observed applications |
| FGT - Traffic by Destination Country | Data Table | Destination countries |
| FGT - Source Countries (Inbound) | Data Table | Source countries |

## 4. Global Dashboard Filter

Recommended dashboard-level filter:

```text
data.devname: <FORTIGATE_HOSTNAME>
```

## 5. Reporting

Wazuh Dashboard Reporting can export the FortiGate dashboard as PDF or CSV depending on operational needs.

Minimum monthly report scope:

- Total FortiGate events.
- Top internal source IPs.
- Top destination ports.
- Top applications by `data.app`.
- Top destination countries.
- Blocked or high-risk events.

## 6. Screenshots

Screenshots are recommended after sanitization. Suggested path:

```text
assets/screenshots/
```

Recommended images:

| File | Purpose |
|---|---|
| `fortigate-syslog-settings.png` | FortiGate Syslog configuration screen |
| `wazuh-syslog-listener.png` | Wazuh UDP/514 listener verification |
| `wazuh-fortigate-events.png` | FortiGate events visible in Wazuh |
| `fortigate-dashboard-overview.png` | Final FortiGate dashboard overview |

Before publishing, hide IP addresses, device names, usernames, serial numbers, and any sensitive operational data.


