# Zeskr | Security Engineering & Defensive Automation

Final-year B.Tech Computer Science & Engineering student focused on security engineering, automation, and defensive operations. Building Python security tooling, hardened Linux labs, and structured threat intelligence documentation.

## Skills & Technologies
- **Languages & Automation:** Python, Bash, SQL, Git, Ansible, Docker, GitHub Actions
- **Defensive & Infrastructure:** Linux Administration, Wazuh (SIEM), UFW, Wireshark, tcpdump
- **Threat Intelligence & OSINT:** Whonix, Tor, urlscan.io, AlienVault OTX, ICANN RDAP, MITRE ATT&CK, Diamond Model, Admiralty System
- **AppSec & Fundamentals:** Burp Suite, Nmap, OWASP Top 10, Root Cause Analysis, Vulnerability Triage

## Projects

### [Automated-IoC-Analyzer](https://github.com/Zeskr/Automated-IoC-Analyzer)
**Python • AbuseIPDB v2 • Docker • GitHub Actions**
- Parses failed SSH/PAM lines from Linux `auth.log` files and filters for unique, globally routable IPv4 addresses via `ipaddress` (skipping RFC 1918, loopback, link-local, CGNAT, and documentation ranges).
- Enriches IPs against the AbuseIPDB v2 API (`requests.Session`, 10s timeouts, explicit HTTP `401`/`403`/`429` handling, null-safe JSON parsing) and exports formula-sanitized CSV triage reports sorted by score and report count.
- Includes mocked `pytest` unit tests, a non-root `python:3.12-slim` Docker image, and SHA-pinned GitHub Actions CI (`Gitleaks`, `Bandit`, `pytest`, and `Trivy` scanning for fixable `HIGH`/`CRITICAL` CVEs).

### [Ansible-Linux-Hardening](https://github.com/Zeskr/Ansible-Linux-Hardening)
**Ansible • Linux Security • GitHub Actions**
- Replaces manual Bash steps with a single-host declarative Ansible playbook (`hardening.yaml`) using FQCNs (`ansible.builtin`, `ansible.posix`, `community.general`) for Ubuntu/Debian baseline configuration.
- Automates `apt` safe upgrades, UFW firewall rules, one-time `sshd_config` backup with `sshd -t -f %s` validation, and `sysctl` kernel tuning (`tcp_syncookies`, optional IPv6 disable).
- Validated via GitHub Actions CI (`Gitleaks`, `yamllint`, `ansible-playbook --syntax-check`, and `ansible-lint`).

### [Wazuh-Automated-SOC-Lab](https://github.com/Zeskr/Wazuh-Automated-SOC-Lab)
**Wazuh • SIEM • MITRE ATT&CK • Python**
- Home-lab walkthrough documenting containerized Wazuh Manager/Indexer/Dashboard deployment with a native Ubuntu agent streaming `/var/log/auth.log`.
- Documents custom XML detection logic (`Rule 100001`, Level 12, MITRE `T1110.001`) escalating repeated Rule `5760` SSH failures (4 in 60s) and triggering `firewall-drop` Active Response (`iptables` `DROP`).
- Includes a sequential `paramiko` lab simulation script (`mitre_t1110.py`) with GitHub Actions CI (`Gitleaks` and `py_compile`).

### [Enterprise-CTI-Dossier](https://github.com/Zeskr/Enterprise-CTI-Dossier)
**Threat Intelligence • Passive OSINT • OPSEC**
- Documents an isolated Whonix/Tor passive collection SOP (`01_OPSEC_Collection_SOP.pdf`) and threat intelligence brief (`02_Threat_Intel_Brief.pdf`).
- Reviews public ransomware leak claims (Suzlon Energy) alongside regulatory filings and pivots across defanged phishing infrastructure (`hxxps://hdfc-bnk[.]org/`).
- Delivers structured CSV and JSON IOC feeds mapped to MITRE ATT&CK techniques and Admiralty ratings.

## Certifications & Platforms
- **Certifications:** EC-Council Certified Ethical Hacker (CEH v13) — Theory | CEH Practical *(In Progress)* | IBM Cybersecurity Analyst Professional Certificate
- **Hands-On Practice:** [TryHackMe](https://tryhackme.com/p/Zeskr)
