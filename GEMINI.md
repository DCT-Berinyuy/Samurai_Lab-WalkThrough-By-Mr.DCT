# Samurai Lab: Penetration Testing Context

This directory contains the documentation, exploits, and configurations for the **Samurai** challenge lab from Hack Smarter. This machine focuses on Joomla exploitation and command injection for privilege escalation.

## Project Overview

- **Target:** Samurai (Easy) - Linux (Ubuntu)
- **Objective:** Gain initial access via CVE-2023-23752 and escalate to root.
- **Key Symbols:**
  - **Miyamoto:** Admin user for Joomla.
  - **DbMaria:** Vulnerable backup script in `/opt/backup/`.

## Technical Toolkit

- **Host OS:** Omarchy (Arch Linux) with BlackArch repository.
- **Network:** OpenVPN (via `challenge_lab_samura.ovpn`).
- **Tools:** RustScan, Nmap, Feroxbuster, JoomScan, Netcat, Python3, Ruby.

## Execution Workflow

### Phase 1: Enumeration
1. **Port Scanning:** `rustscan -a samurai.hsm --top -- -sC -sV -Pn`
2. **Web Recon:** `feroxbuster` or `gobuster` to identify `/administrator` and the API endpoints.

### Phase 2: Exploitation (Foothold)
- **Vulnerability:** CVE-2023-23752 (Improper Access Check).
- **Tooling:** `joomlaXploit.rb` or `curl` to leak credentials from `/api/index.php/v1/config/application`.
- **Access:** Log in to Joomla Admin -> Template Injection in `error.php` -> PHP Reverse Shell.

### Phase 3: Privilege Escalation
- **Vector:** Sudo misconfiguration (`sudo -l`).
- **Exploit:** Command injection in `/opt/backup/DbMaria`.
- **Payload:** `sudo /opt/backup/DbMaria 'dct; /bin/bash -p #'`

## Key Files

- **`GEMINI.md`**: This instructional context.
- **`Samurai_Lab WalkThrough By Mr.DCT.md`**: Detailed step-by-step guide with screenshots.
- **`joomlaXploit.rb`**: Ruby script for CVE-2023-23752 automation.
- **`challenge_lab_samura.ovpn`**: Lab VPN configuration.
- **`screenshots/`**: Visual documentation of the exploit path.

## Flags & Validation
- **User Flag:** `flag{Tachi_794–1185}`
- **Root Flag:** `flag{Katana_1603–1868}`

## Remediation Recommendations
1. **Patching:** Update Joomla to 4.2.8 or higher.
2. **Access Control:** Remove the `NOPASSWD` entry for `/opt/backup/DbMaria` in `/etc/sudoers`.
3. **Hardening:** Sanitize inputs in custom scripts to prevent command injection characters (`;`, `&`, `|`).

---
*Context generated for Hack Smarter | Mr.DCT | Deep Code Thinking*
