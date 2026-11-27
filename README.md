# Phishing Email Analysis & SIEM Detection Lab (Splunk Enterprise)

A hands-on SOC Tier 1 detection engineering and email header triage project simulating a targeted GitHub credential-harvesting phishing attack, ingesting raw `.eml` artifacts into **Splunk Enterprise** (`DESKTOP-EFI25E3`), and building a risk-scored SPL detection rule mapped to **MITRE ATT&CK `T1566.002`**.

---

## 🎯 Lab Objectives
* **Email Header Forensics:** Analyze raw SMTP headers to identify sender spoofing, typosquatting, and `SPF`, `DKIM`, and `DMARC` authentication failures.
* **SIEM Ingestion & Event Breaking:** Configure custom Splunk `sourcetype` (`email_phishing`) regex line-breaking rules (`([\r\n]+)(?=Delivered-To:)`) to parse multi-line `.eml` files as single discrete events.
* **Detection Engineering (SPL):** Develop a weighted risk-scoring Splunk SPL rule (`Risk_Score >= 50`) to flag high-confidence phishing attempts and generate automated high-severity SOC alerts.

---

## 🛡️ MITRE ATT&CK Mapping
| Tactic | Technique | Sub-Technique |
| :--- | :--- | :--- |
| **Initial Access (TA0001)** | Phishing (T1566) | **Spearphishing Link (T1566.002)** |

---

## 📁 Repository Structure
```text
Splunk-Phishing-Detection-Triage-Lab/
├── README.md
├── samples/
│   └── phishing_github_alert.eml
├── splunk_queries/
│   └── phishing_detection_rule.spl
└── screenshots/
    ├── 01-phishing-email-lure.png
    ├── 02-spoofed-header-analysis.png
    ├── 03-splunk-raw-ingestion.png
    ├── 04-splunk-detection-table.png
    └── 05-triggered-alert-evidence.png
