# Operational Guide

## 1. Data Flow

```text
HQ FortiGate
  -> UDP Syslog/514
  -> Wazuh Server <WAZUH_SERVER_IP>
  -> wazuh-remoted
  -> wazuh-analysisd
  -> OpenSearch index wazuh-alerts-*
  -> Wazuh Dashboard
```

## 2. Daily Verification Commands

Wazuh Manager status:

```bash
sudo systemctl status wazuh-manager
```

Verify the Syslog listener:

```bash
sudo ss -ulnp | grep 514
```

Monitor packet arrival:

```bash
sudo tcpdump -i any port 514 -nn -c 20
```

Review recent logs:

```bash
sudo tail -n 50 /var/ossec/logs/archives/archives.log
```

## 3. Note About `tail -f`

The following command is only for manual live monitoring:

```bash
sudo tail -f /var/ossec/logs/archives/archives.log
```

It does not need to stay open for the Dashboard to receive or display data. Wazuh collection, analysis, indexing, and dashboarding continue in the background as long as `wazuh-manager` and related services are running.

## 4. Important Wazuh Fields

| Field | Purpose |
|---|---|
| `data.devname` | FortiGate device name |
| `data.srcip` | Source IP address |
| `data.dstip` | Destination IP address |
| `data.dstport` | Destination port |
| `data.action` | Action such as pass or block |
| `data.app` | Application name |
| `data.apprisk` | Application risk |
| `data.srccountry` | Source country |
| `data.dstcountry` | Destination country |

## 5. Country Field Interpretation

`data.dstcountry` represents the destination country reached by users or systems. It does not indicate the physical location of the firewall.

Countries such as France, United States, or Germany may be normal for SaaS, cloud services, CDN traffic, or business applications. Unexpected countries should be reviewed after enough baseline data is collected.


