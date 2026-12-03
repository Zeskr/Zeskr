# Zeskr | Cyber Threat Intelligence & Security Operations

I am a final-year cybersecurity student exploring the intersection of cyber threat intelligence, security operations, infrastructure automation, and vulnerability analysis. My current focus is on building practical threat-hunting dossiers, isolated OSINT workflows, and custom Python tooling to better understand both adversary infrastructure and defensive mechanisms.

## 🛠️ Skills & Technologies
-   **Threat Intelligence & OSINT:** Whonix, Tor, urlscan.io, AlienVault OTX, ICANN RDAP, MITRE ATT&CK, Diamond Model, Admiralty System.
-   **Languages & Automation:** Python (AsyncIO), Bash, Ansible (IaC), Docker, GitHub Actions (CI/CD).
-   **Defensive & Infrastructure:** Linux Server Administration, Wazuh (SIEM), UFW, tcpdump, Wireshark, PCAP Analysis.
-   **Offensive & AppSec:** Burp Suite, Nmap, Metasploit, Gobuster, Netcat, John the Ripper.
-   **Security Fundamentals:** OWASP Top 10, Threat Modeling, Root Cause Analysis, Vulnerability Triage.

---

## 🚀 Lab Environments & Projects

### 🕵️ [Enterprise-CTI-Dossier](https://github.com/Zeskr/Enterprise-CTI-Dossier)
**Cyber Threat Intelligence • Dark Web OSINT • OPSEC**
An end-to-end passive threat intelligence dossier covering isolated collection workflows and adversary infrastructure pivoting.
-   Establishes a multi-layered Whonix and Tor collection SOP (`01_OPSEC_Collection_SOP.pdf`) with verified zero WebRTC and DNS leak telemetry.
-   Corroborates Blackout ransomware leak claims (Suzlon Energy) via regulatory filings and pivots across `hxxps://hdfc-bnk[.]org/` phishing infrastructure (`02_Threat_Intel_Brief.pdf`).
-   Delivers structured CSV and JSON IOC feeds mapped to MITRE ATT&CK techniques and Admiralty confidence ratings.

### 🛡️ [Ansible-Linux-Hardening](https://github.com/Zeskr/Ansible-Linux-Hardening) & [Wazuh-Automated-SOC-Lab](https://github.com/Zeskr/Wazuh-Automated-SOC-Lab)
**Infrastructure Security • SIEM • Automation**
A dual focus on deploying defensive infrastructure and monitoring it.
-   Transitions manual bash-script hardening to declarative, idempotent YAML deployments.
-   Automates kernel parameter tuning (TCP Syncookies), UFW firewall policies, and custom SSH daemon configurations.
-   Provides hands-on experience configuring and analyzing alerts within a Wazuh SIEM environment.

### ⚙️ Automated Security Operations Tooling
**Python • AsyncIO • DevSecOps**
Custom Python tooling built to automate routine security analysis and infrastructure enumeration.
-   **[Automated-IoC-Analyzer](https://github.com/Zeskr/Automated-IoC-Analyzer) & [PCAP-Traffic-Analyzer](https://github.com/Zeskr/PCAP-Traffic-Analyzer):** Scripts developed for threat hunting and rapid payload extraction, secured via automated DevSecOps pipelines utilizing Bandit (SAST) and Trivy (Container Scanning).
-   **[Async-Network-Scanner](https://github.com/Zeskr/Async-Network-Scanner):** A high-throughput, non-blocking network scanner leveraging asynchronous programming principles for rapid infrastructure enumeration.

### 🔬 [Vulnerability-Analysis-Writeups](https://github.com/Zeskr/Vulnerability-Analysis-Writeups)
**Web Security • Root Cause Analysis**
A documentation repository mapping theoretical vulnerabilities to practical exploitation and remediation.
-   Features deep-dive technical reports on High-Severity SSRF (chained with Open Redirection) and Java Insecure Deserialization (RCE).
-   Focuses on business logic impact and actionable developer fix recommendations.

---

## 📝 Security Methodology
Finding a vulnerability is only half the process. I structure my write-ups to ensure clarity for engineering teams, focusing on reproducible research and actionable fixes. My workflow includes:
-   **Security Control Mapping:** Documenting the defensive baseline before testing bypasses.
-   **Root Cause Analysis:** Deconstructing the underlying software architecture flaws that enable the exploit.
-   **Remediation & Defense:** Architecting mitigation strategies spanning application-layer code fixes and network-layer infrastructure defenses.

---

## 🏆 Certifications & Platforms
-   **Continuous Learning:** [TryHackMe](https://tryhackme.com/p/Zeskr)
-   **Certifications:** IBM Cybersecurity Analyst Professional, Certified Ethical Hacker (CEH) Theory, Certified Ethical Hacker (CEH) Practical *(In Progress)*
---
