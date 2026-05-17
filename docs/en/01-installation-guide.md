# FortiGate Integration with Wazuh

## 1. Purpose

This guide documents how to integrate the HQ FortiGate firewall with Wazuh SIEM using Syslog for centralized firewall log collection and analysis.

This version covers one HQ firewall only within the same infrastructure.

## 2. Approved Architecture

| Component | Value |
|---|---|
| Wazuh Server | `<WAZUH_SERVER_IP>` |
| Wazuh Network Gateway | `<WAZUH_NETWORK_GATEWAY_IP>` |
| FortiGate Network Gateway | `<FORTIGATE_NETWORK_GATEWAY_IP>` |
| Protocol | UDP Syslog |
| Port | `514` |
| Facility | `local7` |
| FortiGate Hostname | `<FORTIGATE_HOSTNAME>` |

## 3. Requirements

- Administrative access to the Wazuh Server.
- Administrative access to the FortiGate firewall.
- Network reachability from FortiGate to `<WAZUH_SERVER_IP>` on UDP/514.
- Firewall policy allowing Syslog traffic to Wazuh.

## 4. Configure Wazuh Server

Edit the Wazuh configuration file:

```bash
sudo nano /var/ossec/etc/ossec.conf
```

Add the following block inside `<ossec_config>`:

```xml
<remote>
  <connection>syslog</connection>
  <port>514</port>
  <protocol>udp</protocol>
  <allowed-ips><WAZUH_NETWORK_GATEWAY_IP>/32</allowed-ips>
</remote>
```

> Note: `allowed-ips` should match the IP address seen by Wazuh as the FortiGate Syslog source. In the verified HQ environment, packets were received from `<WAZUH_NETWORK_GATEWAY_IP>`.

> Clarification: `<WAZUH_NETWORK_GATEWAY_IP>` is the Wazuh Server network gateway, while `<FORTIGATE_NETWORK_GATEWAY_IP>` is the FortiGate network gateway responsible for routing inside the network.

## 5. Enable Archive Logging

In the same file, set:

```xml
<logall>yes</logall>
<logall_json>yes</logall_json>
```

Restart Wazuh:

```bash
sudo systemctl restart wazuh-manager
```

Verify that Wazuh is listening on UDP/514:

```bash
sudo ss -ulnp | grep 514
```

Expected output:

```text
udp  UNCONN  0  0  0.0.0.0:514  0.0.0.0:*  users:(("wazuh-remoted",pid=XXXXX))
```

## 6. Configure FortiGate

Run the following from FortiGate CLI:

```text
config log syslogd setting
    set status enable
    set server "<WAZUH_SERVER_IP>"
    set port 514
    set mode udp
    set facility local7
    set format default
end
```

FortiOS 7.6 compatible Syslog filter:

```text
config log syslogd filter
    set severity information
    set forward-traffic enable
    set local-traffic enable
    set anomaly enable
    set multicast-traffic disable
    set voip disable
    set sniffer-traffic disable
    set ztna-traffic enable
end
```

Set a clear hostname:

```text
config system global
    set hostname <FORTIGATE_HOSTNAME>
end
```

## 7. Enable Policy Logging

Verify FortiGate policies:

```text
show firewall policy | grep logtraffic
```

Important policies should show:

```text
set logtraffic all
```

To update a specific policy:

```text
config firewall policy
    edit <policy_id>
    set logtraffic all
    set logtraffic-start enable
    next
end
```

## 8. Verify Connectivity

From the Wazuh Server:

```bash
sudo tcpdump -i any port 514 -nn -c 50
```

Expected result: Syslog packets arriving at `<WAZUH_SERVER_IP>:514`.

Verify log ingestion:

```bash
sudo tail -f /var/ossec/logs/archives/archives.log
```

Expected indicators:

```text
devname="<FORTIGATE_HOSTNAME>"
type=traffic
```

