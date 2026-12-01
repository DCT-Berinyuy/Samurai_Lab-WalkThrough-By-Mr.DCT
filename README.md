# Samurai Lab: Penetration Testing Walkthrough & Exploit

![Samurai Banner](screenshots/banner1.png)

This repository contains a professional walkthrough and the supporting tools for the **Samurai** challenge lab on Hack Smarter. The lab demonstrates a full compromise lifecycle of a Linux-based target running a vulnerable version of Joomla.

## 🎯 Target Overview
- **Name:** Samurai
- **Difficulty:** Easy
- **OS:** Linux (Ubuntu)
- **Primary CMS:** Joomla 4.2.5

## 🛠️ Exploitation Path
1.  **Reconnaissance:** Service discovery via `Nmap` and `RustScan`.
2.  **Vulnerability Research:** Identification of **CVE-2023-23752** (Unauthenticated Information Disclosure) in the Joomla Web Services API.
3.  **Credential Leaking:** Automated extraction of database and user configuration using the provided Ruby script.
4.  **Foothold:** Administrative access to the Joomla dashboard and RCE via **PHP Template Injection** (`error.php`).
5.  **Privilege Escalation:** Exploitation of a misconfigured `sudo` backup script (`/opt/backup/DbMaria`) via **Command Injection**.

## 📂 Repository Structure
```text
.
├── screenshots/               # Visual documentation of the exploit path
├── Samurai_Lab WalkThrough... # Professional step-by-step report
├── joomlaXploit.rb            # Automation tool for CVE-2023-23752
└── README.md                  # This file
```

## 🚀 Getting Started

### 1. Connect to the Lab
Download your own VPN config from the Samurai lab page on Hack Smarter. It contains a private key, so keep it out of Git. Then make sure the target IP is mapped to `samurai.hsm` in your `/etc/hosts` file.
```bash
sudo openvpn /path/to/your-lab-config.ovpn
```

### 2. Information Disclosure
Install dependencies and run the Ruby exploit to leak credentials:
```bash
gem install httpx docopt paint
ruby joomlaXploit.rb http://samurai.hsm
```

### 3. Follow the Walkthrough
For the full step-by-step methodology, refer to [Samurai_Lab WalkThrough By Mr.DCT.md](./Samurai_Lab%20WalkThrough%20By%20Mr.DCT.md).

## ⚠️ Disclaimer
This repository is for educational and authorized penetration testing purposes only. Usage of these tools for unauthorized access to systems is illegal and unethical.

---
*Created by **Mr.DCT | Deep Code Thinking***
