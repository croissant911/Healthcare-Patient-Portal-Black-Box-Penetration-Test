# Healthcare Patient Portal — Black-Box Penetration Test

A full black-box penetration testing engagement against a patient/staff healthcare portal, completed as part of the **Networkwalks** practical pentesting program (Week 4 project). Conducted in an isolated training environment under written authorisation.

> **Note:** This repo contains a sanitised, portfolio-safe version of the report. The target domain, client name, session tokens, passwords, and all patient/staff personal data have been redacted or replaced with placeholders. See [`Pentest Report PUBLIC.docx`](./Pentest%20Report%20PUBLIC.docx) for the full write-up.

---

## 🎯 Objective

Simulate a real-world black-box attacker against a hospital's public-facing web application to:
- Gain unauthorised access to a restricted patient data area
- Retrieve and decrypt confidential patient records
- Identify any critical data exposure on the server
- Document everything in a professional penetration testing report

## 📋 Scope & Rules of Engagement

- Testing limited strictly to the target domain
- No social engineering
- No denial-of-service (DoS) testing
- No testing outside the agreed scope
- Written authorisation confirmed prior to all testing activity

## 🛠️ Methodology

1. **Reconnaissance** — WHOIS, DNS resolution, Nmap port/service scanning, WhatWeb fingerprinting, WAF detection (WafW00f)
2. **Enumeration** — Directory/file discovery (Gobuster, ffuf), `robots.txt` review, manual browsing
3. **Authentication Testing** — Login form behaviour analysis, username enumeration, credential brute-forcing (Hydra), input validation testing
4. **Exploitation** — SQL injection testing against authentication logic
5. **Post-Exploitation** — Retrieval of protected files, offline password cracking (John the Ripper)
6. **Reporting** — Full documentation with reproducible proof-of-concept evidence

## 🔑 Key Findings

| # | Finding | CWE | Risk |
|---|---------|-----|------|
| 1 | SQL Injection → Authentication Bypass on patient login | CWE-89 | 🔴 Critical |
| 2 | Exposed legacy database backup (`/old/`) — full staff + shareholder data | CWE-530 | 🔴 Critical |
| 3 | Weak / predictable PDF encryption passwords on patient reports | CWE-521 | 🟠 High |
| 4 | Username enumeration via verbose login error messages | CWE-204 | 🟡 Medium |
| 5 | Directory listing / information disclosure | CWE-548 | 🟢 Low |

**Headline result:** full authentication bypass was achieved on the patient portal using a single-line SQL injection payload (`admin'-- -`) in the username field — no valid credentials required. This access was used to retrieve three encrypted patient reports, all of which were cracked in under one second each using a standard wordlist attack.

## 🧰 Tools Used

`Nmap` · `WhatWeb` · `WafW00f` · `Gobuster` · `ffuf` · `Hydra` · `curl` · `John the Ripper` (`pdf2john.py`) · `qpdf`

## 📄 Full Report

The complete report — Executive Summary, Scope & Methodology, Findings with proof-of-concept, Risk Ratings, and Remediation Recommendations — is included in this repo:

➡️ [`Pentest Report PUBLIC.docx`](./Pentest%20Report%20PUBLIC.docx)

## ⚠️ Disclaimer

This engagement was conducted in a controlled training environment with explicit written authorisation from Networkwalks for every stage of testing. The techniques documented here must never be applied to any system without prior written permission from its owner. All data shown is either synthetic or has been redacted.

## 👤 Author

**Vipin P P**
Cybersecurity enthusiast — SOC Analyst / Penetration Tester track
[LinkedIn](https://linkedin.com/in/vipin-p-p-92b440393) · [TryHackMe](https://tryhackme.com/p/vpp2859) · [GitHub](https://github.com/croissant911)
