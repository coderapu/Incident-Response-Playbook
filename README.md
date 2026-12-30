# 🛡️ Incident Response Playbook
### Cybersecurity Internship Project | SOC Analyst Fundamentals

![Platform](https://img.shields.io/badge/Platform-Kali%20Linux-blue)
![SIEM](https://img.shields.io/badge/SIEM-Splunk%20Enterprise-orange)
![Focus](https://img.shields.io/badge/Focus-Incident%20Response-red)
![Status](https://img.shields.io/badge/Status-Practical%20Simulation-success)

## 📌 Project Overview

This project demonstrates a practical cybersecurity incident response investigation involving simulated SSH failed login attempts on a Kali Linux system.

Kali Linux and OpenSSH were used to generate and collect authentication events, while Splunk Enterprise was used for log monitoring and security event analysis.

The project follows the incident response lifecycle, including preparation, identification, containment planning, eradication, recovery, and lessons learned.

## 🎯 Objectives

- Generate and investigate simulated SSH authentication failures.
- Collect and analyze Linux authentication logs.
- Identify invalid usernames and failed login attempts.
- Monitor security events using Splunk Enterprise.
- Extract and investigate source IP addresses.
- Prepare incident containment and recovery procedures.
- Document investigation findings and evidence.

## 🛠️ Tools and Technologies

| Tool | Purpose |
|---|---|
| Kali Linux | Investigation environment |
| OpenSSH | SSH authentication testing |
| Splunk Enterprise | SIEM and log analysis |
| journalctl | Linux log collection |
| ClamAV | Optional malware scanning |
| Linux Terminal | Command execution |

## 🔍 Incident Scenario

A simulated SSH authentication incident was generated using an invalid username.

| Parameter | Details |
|---|---|
| Incident ID | IR-2026-001 |
| Incident Type | SSH Failed Login Attempts |
| Source IP | `::1` |
| Destination Port | 22 |
| Protocol | TCP / SSH |
| Username | `fakeuser` |
| Authentication | Failed |
| Environment | Local Kali Linux |

**Investigation note:** The source IP `::1` is the IPv6 loopback address, representing the local machine. This was a controlled local simulation, not a confirmed external attack.

## 🧪 Investigation Methodology

### 1. Preparation
- Prepared the Kali Linux environment.
- Installed and configured Splunk Enterprise.
- Verified the SSH service.

### 2. Identification
Generated a simulated failed SSH login:

```bash
ssh fakeuser@localhost
```

### 3. Log Collection

Collected SSH authentication events:

```bash
sudo journalctl -u ssh --since today --no-pager
```

Saved the investigation logs:

```bash
sudo journalctl -u ssh --since "30 minutes ago" -o short-iso --no-pager > ~/Incident_Response_Project/Evidence/ssh_failed_login.log
```

### 4. Splunk Analysis

Failed login search:

```spl
index=main "Failed password"
```

Invalid username search:

```spl
index=main "Invalid user"
```

Source IP analysis:

```spl
index=main "Failed password"
| rex "from (?<source_ip>\S+)"
| stats count by source_ip
```

### 5. Incident Response
- Investigated authentication events.
- Preserved relevant log evidence.
- Prepared a containment plan.
- Documented eradication and recovery recommendations.

## 📂 Project Structure

```text
Incident-Response-Playbook/
│
├── README.md
├── .gitignore
├── containment_plan.txt
│
└── Evidence/
    ├── ssh_failed_login.log
    │
    ├── Reports/
    │   └── INCIDENT RESPONSE PLAYBOOK.pdf
    │
    └── Screenshots/
        ├── 01_kali_system_information.png
        ├── 02_ssh_service_status.png
        ├── 03_project_folder_structure.png
        ├── 04_failed_ssh_login.png
        ├── 05_ssh_authentication_logs.png
        ├── 06_splunk_log_ingestion.png
        ├── 07_splunk_failed_login_search.png
        ├── 08_splunk_source_ip_analysis.png
        ├── 09_incident_containment_plan.png
        ├── 10_ssh_security_configuration.png
        ├── 11_clamav_security_scan.png
        ├── 12_post_investigation_log_review.png
        ├── 13_ssh_recovery_status.png
        ├── 14_splunk_monitoring_verification.png
        └── 15_final_incident_response_report.png
```

## 📊 Key Findings

- An invalid SSH username (`fakeuser`) was used during testing.
- SSH authentication failure events were generated.
- Linux authentication logs were collected.
- The source address was identified as `::1` (localhost).
- Incident response and containment procedures were documented.

Actual Splunk search results and event counts are recorded in the project report and screenshots.

## 📸 Evidence and Documentation

Practical evidence is available in the `Evidence/Screenshots/` directory.

The final investigation report is available at:

`Evidence/Reports/INCIDENT RESPONSE PLAYBOOK.pdf`

## 📚 References

- [NIST – Incident Response (SP 800-61 Rev. 3)](https://csrc.nist.gov/pubs/sp/800/61/r3/final)
- [Splunk Documentation](https://help.splunk.com/)
- [ClamAV Documentation](https://docs.clamav.net/)
- [OpenSSH Manual](https://www.openssh.com/manual.html)

## 🎓 Learning Outcomes

Through this project, I developed foundational practical skills in:

- Linux security monitoring.
- SSH authentication investigation.
- Log collection and analysis.
- SIEM operations using Splunk.
- SPL search queries.
- Incident response documentation.
- Security investigation and evidence preservation.

## 👨‍💻 Author

**Apurba Kumar Saha**

Cybersecurity Intern | Aspiring SOC Analyst

**Project:** Incident Response Playbook  
**Focus:** Cybersecurity | SIEM | Linux Security | Incident Response

---

⭐ If you find this project useful, feel free to explore the repository and its investigation evidence.
