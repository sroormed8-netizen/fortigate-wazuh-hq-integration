# FortiGate Wazuh HQ GitHub Project Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a GitHub-ready documentation repository for one HQ FortiGate integration with Wazuh SIEM.

**Architecture:** The repository is documentation-first. `README.md` provides the public entry point, `docs/ar` and `docs/en` contain operational guides, `configs` contains reusable configuration snippets, `dashboards` contains the Wazuh saved objects export, and `examples` contains sanitized sample logs.

**Tech Stack:** Markdown, Wazuh `ossec.conf`, FortiGate CLI, Wazuh Dashboard NDJSON, Git.

---

### Task 1: Repository Structure

**Files:**
- Create: `README.md`
- Create: `.gitignore`
- Create: `SECURITY.md`
- Create: `CHANGELOG.md`
- Create: `docs/ar/*.md`
- Create: `docs/en/*.md`
- Create: `configs/*.xml`
- Create: `configs/*.conf`
- Create: `dashboards/fortigate_dashboard.ndjson`
- Create: `examples/sanitized-fortigate-log-sample.txt`

- [x] **Step 1: Create directories**

Run:

```powershell
New-Item -ItemType Directory -Force -Path docs\ar, docs\en, configs, dashboards, examples
```

Expected: all directories exist.

- [x] **Step 2: Create GitHub entry documents**

Create `README.md`, `.gitignore`, `SECURITY.md`, and `CHANGELOG.md` with security-conscious content.

- [x] **Step 3: Create Arabic and English guides**

Create installation, operation, dashboard, and troubleshooting guides for one HQ FortiGate only.

- [x] **Step 4: Add configuration snippets**

Create Wazuh and FortiGate configuration files with only the verified HQ scope.

- [x] **Step 5: Add sanitized sample data**

Create a sanitized FortiGate log sample using internal/private addresses only and no credentials.

- [x] **Step 6: Initialize Git**

Run:

```powershell
git init
git add .
git commit -m "Initial FortiGate Wazuh HQ documentation"
```

Expected: a local Git repository with one initial commit.


