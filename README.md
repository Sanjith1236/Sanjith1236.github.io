# Sanjith S — Cybersecurity Portfolio

Static, terminal-inspired cybersecurity portfolio built with **HTML5, CSS3, and vanilla JavaScript**. No dependencies, build steps, framework overhead, or paid APIs. Fully responsive and ready for deployment on GitHub Pages.

## Role Title
**SOC Analyst | Security Operations | Threat Detection**

## Focus Areas
Network Intrusion Detection (Snort 3), Endpoint Protection (ClamAV), Threat Deception & Cloud Monitoring (AWS EC2), Vulnerability Assessment (OWASP Top 10), and CVE Exploit Analysis.

SOC Investigations

A dedicated section documenting completed SOC learning exercises, investigation methodologies, findings, and supporting lab evidence.

- **[SOC Investigations — View All Reports](https://sanjith1236.github.io/projects/soc-investigations/)**
- **[SIEM Use Cases — Investigation Report](https://sanjith1236.github.io/projects/soc-investigations/siem-use-cases.html)**

Published SIEM Investigation
Multi-Event Correlation Rules & Canary Detection

Completed as part of the InfoSecLabs SOC Analyst Level 1 learning path.

The investigation covers:

1. **CR-101 — Brute Force Followed by Success:** Analysis of Windows authentication events (4625 and 4624).
2. **CR-102 — Impossible Travel (VPN):** Analysis of successful VPN login records with geographic enrichment.
3. **CR-103 — Ransomware Canary File Tampering:** Analysis of Windows file-share security events (Event ID 5145).

The report includes supporting screenshots of correlation-rule definitions, log evidence, and investigation findings.

**[View InfoSecLabs Profile](https://infoseclabs.io/user/sanjith)**
---

## Directory Structure

```
sanjith-cybersecurity-portfolio/
├── index.html
├── css/
│   └── style.css
├── js/
│   └── script.js
├── projects/
│   ├── honeypot.html
│   ├── snort-ids.html
│   ├── clamav.html
│   ├── vulnerability-assessment.html
│   ├── cve-analysis.html
│   └── soc-investigations/
│       ├── index.html
│       ├── README.md
│       ├── siem-use-cases.html
│       ├── tryhackme-soc-fundamentals.html
│       ├── tryhackme-soc-l1-triage-reporting.html
│       └── evidence/
│           ├── siem-lab-correlation-rules.png
│           ├── siem-lab-log-evidence.png
│           ├── siem-lab-findings.png
│           ├── tryhackme-soc-fundamentals-completed.png
│           ├── tryhackme-soc-l1-alert-triage-completed.png
│           └── tryhackme-soc-l1-alert-reporting-completed.png
├── assets/
│   ├── screenshots/
│   └── images/
├── EVIDENCE-CHECKLIST.md
└── README.md
```

---

## Local Preview

You can preview the website locally by opening `index.html` in any modern web browser, or by running a local web server:

```bash
# Using Python
python -m http.server 8000
# Then visit http://localhost:8000
```

---

## Deploying to GitHub Pages

1. Create a repository on GitHub (e.g. `portfolio` or `Sanjith1236.github.io`).
2. Push the contents of the `sanjith-cybersecurity-portfolio` folder to your main branch.
3. In your GitHub repository, navigate to **Settings → Pages**.
4. Under **Branch**, select `main` and `/ (root)`, then click **Save**.
5. Your portfolio will be live in ~1-2 minutes!


## Public evidence handling

Screenshots containing target identifiers, account details, session material, reset tokens, source IPs or browser fingerprint identifiers have been blurred in the public portfolio copy. Keep original unredacted evidence private and do not commit it to a public repository.

---

## 🌐 Live Portfolio

Explore my cybersecurity portfolio, hands-on projects, technical skills, and professional profile.

**[Visit My Cybersecurity Portfolio](https://sanjith1236.github.io/)**
