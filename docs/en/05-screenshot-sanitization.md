# Screenshot Sanitization Guide

## 1. Purpose

This guide explains how to prepare safe screenshots for GitHub without exposing operational or security-sensitive production details.

## 2. Required Project Screenshots

| Image | Purpose |
|---|---|
| `fortigate-syslog-settings.png` | Evidence of FortiGate Syslog configuration |
| `wazuh-syslog-listener.png` | Evidence that Wazuh listens on UDP/514 |
| `wazuh-fortigate-events.png` | Evidence that FortiGate events reach Wazuh |
| `fortigate-dashboard-overview.png` | Final dashboard overview |

## 3. Data to Hide

Before publishing any screenshot, hide:

- Real IP addresses.
- Device names and hostnames.
- Usernames.
- Serial numbers.
- Organization names or logos unless approved for publication.
- Internal domains or URLs.
- Alerts containing payloads or sensitive operational metadata.
- Patient or employee data.

## 4. Naming Convention

Place screenshots in:

```text
assets/screenshots/
```

Use clear filenames:

```text
assets/screenshots/fortigate-syslog-settings.png
assets/screenshots/wazuh-syslog-listener.png
assets/screenshots/wazuh-fortigate-events.png
assets/screenshots/fortigate-dashboard-overview.png
```

## 5. Publishing Rule

If a screenshot is not fully sanitized, do not publish it. Use a cropped or blurred version instead of the full original image.

