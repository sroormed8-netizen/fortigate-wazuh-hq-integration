# Security Policy

This repository may contain security operations documentation and SIEM integration guidance. It must not contain secrets or sensitive production data.

## Do Not Commit

- Passwords, API keys, tokens, or `.env` files
- Raw FortiGate logs from production
- Full firewall configuration backups
- VPN pre-shared keys or tunnel parameters
- Patient, employee, or customer data
- Internal IP mapping beyond the documented approved scope
- Screenshots showing usernames, public IP ownership, alerts with sensitive payloads, or exposed infrastructure details

## Safe Publishing Rules

- Use sanitized examples in `examples/`.
- Keep production-only details in private documentation systems.
- Review `git diff --cached` before each commit.
- Scan for secrets before pushing to GitHub.

Recommended local checks:

```bash
git diff --cached
git status
```

Optional secret scanning:

```bash
gitleaks detect --source .
```

