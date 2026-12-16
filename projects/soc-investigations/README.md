# SOC Analyst Training & Practical Investigations

A collection of SOC-focused learning activities, simulated security investigations, detection concepts and technical notes completed through structured cybersecurity training on InfoSecLabs and TryHackMe.

## Training Platforms

### InfoSecLabs

**Platform:** [InfoSecLabs](https://infoseclabs.io/)  
**Public Profile:** [View my InfoSecLabs activity and achievements](https://infoseclabs.io/user/sanjith)  
**Learning Path:** SOC Analyst Level 1  
**Learning Status:** In Progress

### TryHackMe

**Platform:** [TryHackMe](https://tryhackme.com/)  
**Learning Focus:** SOC Level 1 operations, alert triage and reporting  
**Completion Status:** 3 rooms completed independently

Completed rooms:

| Room | Completion |
|---|---|
| [SOC Fundamentals](https://tryhackme.com/room/socfundamentals) | 100% |
| [SOC L1 Alert Triage](https://tryhackme.com/room/socl1alerttriage) | 100% |
| [SOC L1 Alert Reporting](https://tryhackme.com/room/socl1alertreporting) | 100% |
| [Phishing Analysis Fundamentals](https://tryhackme.com/room/phishingemails1tryoe) | 100% |
| [Phishing Emails in Action](https://tryhackme.com/room/phishingemails2rytmuv) | 100% |
| [Windows Logging for SOC](https://tryhackme.com/room/windowsloggingforsoc) | 100% |
| [Windows Threat Detection 1](https://tryhackme.com/room/windowsthreatdetection1) | 100% |

> **Note:** These are platform-based learning activities and simulated exercises. They represent practical training, not professional SOC employment or production incident-response experience.

---

## InfoSecLabs Learning Areas

The following nine areas are listed in my InfoSecLabs-generated learning record.

### 1. Introduction to Cybersecurity
Foundational cybersecurity concepts, common threats and security principles.

### 2. SIEM Fundamentals
- SIEM concepts and security monitoring
- Log sources and ingestion
- Introduction to open-source SIEM platforms
- Wazuh and the ELK Stack

### 3. SIEM Use Cases
Completed investigation scenarios visible in my activity feed:

| Investigation | Focus |
|---|---|
| Brute Force Attack | Suspicious authentication activity |
| Malware Beaconing | Potential malicious outbound communication |
| Impossible Travel | Unusual login-location activity |
| Privilege Escalation | Suspicious privilege-related behaviour |
| DNS Tunneling | Potential misuse of DNS communication |

### 4. MITRE ATT&CK Framework
- ATT&CK tactics and techniques
- Navigating the ATT&CK Matrix
- Applying ATT&CK for defensive security
- ATT&CK knowledge assessment

### 5. EDR Investigations
- Understanding EDR telemetry
- Analysing process trees
- Isolating infected hosts
- Memory injection concepts

### 6. SIEM Log Analysis
- Log sources and ingestion
- Normalization and parsing
- Event correlation
- Correlation rules
- SPL fundamentals

### 7. Email Security & Phishing
- URL analysis
- Phishing and spear-phishing concepts

### 8. Vulnerability Management
- Understanding threats and vulnerabilities
- CVSS scoring
- Patch prioritisation

### 9. Advanced SIEM & Detection Engineering
- Detection engineering fundamentals
- Sigma rules
- Detection-as-code concepts
- Correlation and detection logic

---

## TryHackMe SOC Training

Three TryHackMe rooms were completed independently to develop an understanding of SOC operations and the responsibilities of a Level 1 analyst.

### 1. SOC Fundamentals

**Status:** Completed — 100%

Topics and activities covered:

- Introduction to Security Operations Centres
- SOC purpose and components
- SOC people, roles and responsibilities
- SOC processes and workflows
- Security technologies used in SOC environments
- Practical SOC exercise

**Portfolio report:** [SOC Fundamentals — View Report](tryhackme-soc-fundamentals.html)

**Completion evidence:** `evidence/tryhackme-soc-fundamentals-completed.png`

### 2. SOC L1 Alert Triage

**Status:** Completed — 100%

Topics and activities covered:

- Understanding security events and alerts
- Reviewing alert properties
- Alert prioritisation
- Systematic alert triage
- Understanding the L1 analyst's role in reviewing and handling alerts

### 3. SOC L1 Alert Reporting

**Status:** Completed — 100%

Topics and activities covered:

- Understanding the alert funnel
- Alert reporting guidelines
- Escalation procedures
- SOC communication
- Documenting and communicating security findings

**Combined portfolio report:** [SOC L1 Alert Triage & Reporting — View Report](tryhackme-soc-l1-triage-reporting.html)

**Completion evidence:**
- `evidence/tryhackme-soc-l1-alert-triage-completed.png`
- `evidence/tryhackme-soc-l1-alert-reporting-completed.png`

---

## Selected Investigation Work

The following scenarios are being documented as individual case studies:

1. Brute Force Attack Detection
2. Malware Beaconing Detection
3. Impossible Travel Detection
4. Privilege Escalation Detection
5. DNS Tunneling Detection

Each case study will document the scenario, alert or evidence provided by the exercise, investigation approach, findings, and recommended response where supported by the original exercise.

Detailed reports will be added progressively as they are reviewed and prepared for publication.

### Published SIEM Investigation

**Multi-Event Correlation Rules & Canary Detection**

A completed InfoSecLabs SIEM Use Cases exercise covering three correlation rules:

- **CR-101:** Brute force followed by successful authentication.
- **CR-102:** Impossible travel involving VPN login activity.
- **CR-103:** Ransomware canary file tampering.

[View the SIEM Use Cases Investigation Report](siem-use-cases.html)

Supporting screenshots are available in the `evidence/` directory.

---

## Skills and Concepts Covered

- SOC fundamentals, roles and responsibilities
- Security monitoring and SIEM fundamentals
- Log ingestion, normalization and parsing
- Event correlation and SPL fundamentals
- MITRE ATT&CK framework
- Security alert investigation and prioritisation
- Brute-force and suspicious authentication detection
- Malware beaconing and DNS tunneling concepts
- EDR telemetry and process-tree analysis
- Vulnerability prioritisation and CVSS
- Sigma rules and detection engineering
- Phishing and URL analysis
- Alert documentation and reporting
- SOC escalation and communication

*This list describes topics covered in training activities. It should not be interpreted as professional proficiency in every product or tool mentioned during training.*

---

## Evidence and Learning Profiles

- [InfoSecLabs Public Profile](https://infoseclabs.io/user/sanjith)
- [TryHackMe — SOC Fundamentals](https://tryhackme.com/room/socfundamentals)
- [TryHackMe — SOC L1 Alert Triage](https://tryhackme.com/room/socl1alerttriage)
- [TryHackMe — SOC L1 Alert Reporting](https://tryhackme.com/room/socl1alertreporting)

Completion screenshots for the three TryHackMe rooms are included in the `evidence/` directory.

---

## Ongoing Development

I am continuing the SOC Analyst Level 1 learning path and will add further investigation reports, technical findings and detection exercises as I complete and review them.

**Objective:** Develop practical skills in security monitoring, alert triage, investigation, detection engineering, incident documentation and SOC communication.
