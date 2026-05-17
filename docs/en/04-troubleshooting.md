# Troubleshooting

## 1. Wazuh Is Not Listening on UDP/514

Check:

```bash
sudo ss -ulnp | grep 514
```

If `wazuh-remoted` does not appear, verify the `<remote>` block in:

```bash
sudo nano /var/ossec/etc/ossec.conf
```

Then restart:

```bash
sudo systemctl restart wazuh-manager
```

## 2. Packets Do Not Reach Wazuh

Check:

```bash
sudo tcpdump -i any port 514 -nn -c 50
```

If no packets appear, review:

- FortiGate Syslog settings.
- Firewall policy allowing access to `<WAZUH_SERVER_IP>:514`.
- Network routing between FortiGate and Wazuh.

## 3. `archives.log` Does Not Exist

Enable:

```xml
<logall>yes</logall>
<logall_json>yes</logall_json>
```

Then run:

```bash
sudo systemctl restart wazuh-manager
sudo ls -la /var/ossec/logs/archives/
```

## 4. `set threat enable` Fails

Some FortiOS versions do not support `threat` as a standalone filter parameter. For FortiOS 7.6 use:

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

## 5. `show log syslogd filter` Does Not Show All Values

FortiOS may only display values that differ from defaults. If commands were accepted without errors, missing lines in `show` output do not always mean the settings failed.

## 6. Dashboard Is Empty

Verify:

- The dashboard time range is correct.
- The index pattern `wazuh-alerts-*` exists.
- The filter is correct, for example `data.devname: <FORTIGATE_HOSTNAME>`.
- Events are visible in `archives.log`.


