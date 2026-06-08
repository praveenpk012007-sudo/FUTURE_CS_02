# Phishing Email Detection & Awareness System
### Future Interns — Cyber Security Internship 2026 | Task 2

---

## 📋 Overview

This repository contains the deliverables for **Cyber Security Task 2 (2026)** from the [Future Interns](https://futureinterns.com) internship programme.

The task involves acting as a real-world security analyst — analysing phishing email samples, identifying threat indicators, classifying risk, and producing a professional awareness report that organisations can use for employee training.

---

## 📁 Repository Contents

| File | Description |
|------|-------------|
| `Phishing_Detection_Awareness_Report.docx` | Full professional phishing detection & awareness report |
| `README.md` | This file — explains the project, tools, and approach |

---

## 🎯 Objective

- Analyse real phishing email samples for threat indicators
- Classify each email as: **PHISHING / SUSPICIOUS / SAFE**
- Explain attacks in clear, non-technical language
- Produce a client-ready awareness document with prevention guidelines

---

## 🛠️ Tools Used

| Tool | Purpose |
|------|---------|
| [Google Apps Message Header Analyser](https://toolbox.googleapps.com/apps/messageheader/) | Parse and analyse email headers |
| [MXToolbox Email Header Analyser](https://mxtoolbox.com/EmailHeaders.aspx) | SPF/DKIM checks and header cross-referencing |
| [VirusTotal](https://www.virustotal.com) | URL and file hash scanning |
| [PhishTank](https://www.phishtank.com) | Verified phishing URL database |
| [rf-peixoto/phishing_pot](https://github.com/rf-peixoto/phishing_pot) | Public phishing sample reference |
| [autinerd/phishing-mail-examples](https://github.com/autinerd/phishing-mail-examples) | Header + body text samples |
| [sadat1971/Phishing_Email](https://github.com/sadat1971/Phishing_Email) | Labelled dataset for pattern analysis |

---

## 🔍 Analysis Approach

### Step-by-Step Methodology

1. **Sample Collection** — Sourced phishing email samples from verified public repositories and educational datasets
2. **Header Analysis** — Examined From/Reply-To fields, SPF/DKIM alignment, and originating IP addresses
3. **Domain Inspection** — Checked sender domains against known-good domains; identified lookalike/typosquatted domains
4. **Link/Attachment Analysis** — Hovered over hyperlinks, identified suspicious URLs; checked file extensions for executables
5. **Psychological Pattern Identification** — Documented urgency, fear, authority, and reward-based manipulation tactics
6. **Risk Classification** — Applied three-level framework: PHISHING / SUSPICIOUS / SAFE
7. **Documentation** — Compiled findings into a professional awareness report

---

## 📊 Summary of Findings

| # | Subject | Risk | Classification |
|---|---------|------|----------------|
| 1 | Urgent: Your Account Will Be Locked | HIGH | PHISHING |
| 2 | Invoice #INV-2024-8821 Payment Overdue | HIGH | PHISHING (Malware) |
| 3 | IT Support: Password Reset Required | HIGH | PHISHING |
| 4 | Congratulations! You've Won a Prize | HIGH | PHISHING |
| 5 | HR: Updated Leave Policy Document | MEDIUM | SUSPICIOUS |

**4 of 5 emails were confirmed phishing. 1 was suspicious. 0 were safe.**

---

## 🔴 Key Phishing Indicators Identified

- Lookalike/spoofed sender domains
- Generic greetings (no recipient name)
- Urgency and fear-based language
- Mismatched Reply-To and From addresses
- Suspicious hyperlinks leading to credential-harvesting pages
- Malicious attachments (.exe, .docm)
- Requests for credentials, OTPs, or payment

---

## ✅ Key Prevention Guidelines

- Always verify the sender's full email domain — not just the display name
- Hover over links before clicking to check the real destination URL
- Never open .exe, .vbs, .bat, or .docm attachments from email
- Enable Multi-Factor Authentication (MFA) on all accounts
- Report suspicious emails to IT security immediately
- Call the sender via a known number to verify unexpected requests

---

## 💼 About This Task

This task simulates real-world responsibilities of a **Security Analyst**, **SOC Analyst**, or **GRC & Awareness Specialist**. Skills developed include:

- Email threat analysis
- Security awareness communication
- Risk classification and reporting
- Professional documentation for corporate training

---

## 🏢 Organisation

**Future Interns** | Cyber Security Internship 2026  
Website: [futureinterns.com](https://futureinterns.com)  
LinkedIn: [linkedin.com/company/future-interns](https://www.linkedin.com/company/future-interns)

---

*This project is for educational purposes only. All phishing samples were sourced from public educational repositories. No malicious activity was conducted.*
