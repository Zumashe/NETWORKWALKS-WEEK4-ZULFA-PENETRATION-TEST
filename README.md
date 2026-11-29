# NETWORKWALKS-WEEK4-ZULFA-PENETRATION-TEST
Black-box penetration testing report - Mediroza General Hospital
# Penetration Testing Report — Mediroza General Hospital

**Client:** Mediroza General Hospital
**Target:** https://medirozahospital.com
**Engagement Type:** Black-box Penetration Test
**Conducted by:** ZULFA MAHMOUD IDD
**Date:**25 November 2026

> ⚠️ This engagement was conducted with explicit written authorisation from the client as part of a controlled educational exercise (Networkwalks Academy). These techniques must never be applied to any system without explicit written permission from the owner.

---

## Table of Contents
1. [Executive Summary](#1-executive-summary)
2. [Scope and Methodology](#2-scope-and-methodology)
3. [Findings and Proof of Exploitation](#3-findings-and-proof-of-exploitation)
4. [Risk Rating Summary](#4-risk-rating-summary)
5. [Recommendations and Remediation](#5-recommendations-and-remediation)
6. [Conclusion](#6-conclusion)

---

## 1. Executive Summary

During this black-box penetration test of `medirozahospital.com`, three critical vulnerabilities were identified and exploited, resulting in full compromise of patient confidentiality, staff personal data, and sensitive corporate ownership information.

The assessment uncovered:
- An **authentication bypass via SQL Injection** on the Patient Portal, granting unauthorised access to confidential pathology lab reports for three patients.
- **Weak encryption passwords** on the retrieved PDF reports, which were successfully recovered via dictionary attack.
- An **exposed, unauthenticated database backup file** in a legacy `/old/` directory, containing the full staff table (names, national IDs, salaries, contact details) and the complete shareholder register of the hospital.

Overall risk to the client is assessed as **Critical**. The combination of these findings demonstrates that an unauthenticated external attacker could fully compromise patient medical records, employee PII, and confidential corporate ownership data without needing valid credentials.

---

## 2. Scope and Methodology

**Scope:** Testing was limited strictly to `https://medirozahospital.com` and its subdomains/hosted resources. No social engineering or denial-of-service techniques were used, per the agreed rules of engagement.

**Methodology:** Testing followed a standard black-box methodology:
1. Reconnaissance (DNS enumeration, WHOIS, HTTP fingerprinting, WAF detection)
2. Identification of exposed entry points (`robots.txt`, directory listings)
3. Authentication mechanism analysis
4. Input validation / injection testing
5. Post-exploitation data analysis (file metadata review)
6. Discovery of secondary exposure via metadata pivoting

**Tools Used:**
| Tool | Purpose |
|---|---|
| `nslookup`, `dnsrecon` | DNS enumeration |
| `whois` | Domain registration lookup |
| `whatweb` | Web server/technology fingerprinting |
| `wafw00f` | WAF detection |
| `curl` | HTTP header/robots.txt inspection |
| Browser (manual testing) | SQL injection, directory browsing |
| PDF metadata viewer (Edge "Document Properties") | Metadata analysis |
| Online PDF hash extraction + dictionary attack tool | PDF password recovery |

**Limitations:** As a black-box test, no internal documentation or source code was provided. All findings were derived purely from externally observable behaviour.

---

## 3. Findings and Proof of Exploitation

### Finding 1: SQL Injection — Authentication Bypass (Patient Portal)

**Location:** `https://medirozahospital.com/patient/login.php`

**Description:**
Reconnaissance of `robots.txt` revealed disallowed paths `/patient/`, `/staff/`, and `/old/`, indicating sensitive areas not meant for public indexing. The `/patient/` directory had directory listing enabled, exposing `login.php`, `portal.php`, `download.php`, and `error_log`.

Testing the login form's `username` field with a single apostrophe (`'`) triggered a raw MySQL syntax error, confirming the input was passed directly into a SQL query without sanitisation (error-based SQL Injection).

![SQL Injection Error](screenshots/01-sqli-error.png)

Using the payload `admin' -- ` in the username field, authentication was bypassed entirely, granting direct access to the patient portal without valid credentials.

![Patient Portal Access](screenshots/02-portal-access.png)

**Impact:** Full unauthorised access to the Patient Portal, exposing three confidential pathology lab PDF reports (S. Dlamini, P. Reddy, E. Thompson), including patient names, dates of birth, referring doctors, and medical test results.

---

### Finding 2: Weak PDF Encryption Passwords

**Location:** Patient lab report PDFs retrieved in Finding 1

**Description:**
The three retrieved PDF reports were encrypted (PDF Revision 3, 128-bit RC4). Hashes were extracted in `pdf2john`/hashcat-compatible format and subjected to a dictionary attack.

![PDF Hash Extraction](screenshots/03-pdf-hash.png)

All three files were successfully decrypted using common/weak passwords found in a small dictionary wordlist, demonstrating inadequate password policy for protecting confidential medical documents.

![Password Cracked](screenshots/04-password-cracked.png)

**Impact:** Full disclosure of patient pathology results, confirming that encryption alone is insufficient when weak, guessable passwords are used.

---

### Finding 3: Exposed Database Backup — Critical Data Exposure

**Location:** `https://medirozahospital.com/old/mediroza_db_backup_2019.sql`

**Description:**
PDF metadata review (via "Document Properties") of the decrypted lab reports revealed inconsistent `Author` metadata: two files listed "Mediroza Diagnostics Lab," while the third listed the individual username `j.malik`.

![PDF Metadata Finding](screenshots/05-pdf-metadata.png)

This led to testing of the `/old/` directory (previously identified via `robots.txt`), which had directory listing enabled and contained an unauthenticated, publicly downloadable SQL database backup file.

![Index of /old/](screenshots/06-old-directory-listing.png)

The backup file (`mediroza_db_backup_2019.sql`) explicitly states in its header comments:
```
-- Mediroza General Hospital - internal database backup
-- WARNING: contains confidential staff and shareholder records
```

The file contained two full database tables in plaintext SQL:

**`staff` table** — 30 employee records including full name, job title, department, email, phone, **national ID number**, and **monthly salary (ZAR)**.

![Staff Table Data](screenshots/07-staff-table.png)

**`shareholders` table** — full hospital ownership register including shareholder names, shareholding percentage, number of shares held, and share class.

![Shareholders Table Data](screenshots/08-shareholders-table.png)

**Impact:** Complete compromise of employee PII (including government-issued national ID numbers and salary data) and confidential corporate ownership/shareholding information, with no authentication required.

---

## 4. Risk Rating Summary

| # | Finding | Likelihood | Impact | Risk Rating |
|---|---|---|---|---|
| 1 | SQL Injection — Authentication Bypass | High | Critical | **Critical** |
| 2 | Weak PDF Encryption Passwords | Medium | High | **High** |
| 3 | Exposed Unauthenticated Database Backup | High | Critical | **Critical** |

**Justification:**
- **Finding 1 (Critical):** Trivially exploitable with no authentication, directly exposes patient medical data (PHI).
- **Finding 2 (High):** Requires prior access to the files, but weak passwords significantly reduce the effort needed to access medical results.
- **Finding 3 (Critical):** No authentication required at all; exposes HR salary data, national ID numbers, and shareholder/ownership records — the single most damaging finding in this engagement.

---

## 5. Recommendations and Remediation

| Finding | Recommendation |
|---|---|
| SQL Injection | Use parameterised queries / prepared statements for all database interactions. Never concatenate user input directly into SQL strings. Implement input validation and a Web Application Firewall rule set tuned to block SQLi patterns. |
| Weak PDF Passwords | Enforce a strong password policy for any password-protected document generation (minimum length, complexity, no dictionary words). Consider replacing password-based PDF protection with proper access-controlled document delivery. |
| Exposed Database Backup | Immediately remove all backup files from any web-accessible directory. Store backups outside the web root, restrict access via server configuration (deny all from `/old/`), and implement automated scanning for sensitive file exposure. Rotate/invalidate any credentials or personal data exposed in the leaked backup. |
| General | Disable directory listing (`Options -Indexes`) across all web directories. Conduct regular review of `robots.txt` — disallowed paths should not be assumed secure, as they are publicly visible and often used as a reconnaissance roadmap by attackers. |

---

## 6. Conclusion

This engagement successfully demonstrated a complete compromise chain: from a simple SQL injection on a login form, to recovery of encrypted patient PDF files, to discovery — via overlooked file metadata — of a publicly exposed legacy database backup containing the hospital's full staff payroll and shareholder register.

The findings highlight how seemingly minor oversights (a forgotten backup file, inconsistent metadata, weak passwords) can compound into a critical data breach affecting patients, staff, and company ownership alike.

---

## Appendix: Full Screenshot Index

| File | Description |
|---|---|
| `screenshots/01-sqli-error.png` | MySQL syntax error confirming SQL injection |
| `screenshots/02-portal-access.png` | Successful authentication bypass, Patient Portal access |
| `screenshots/03-pdf-hash.png` | Extracted crackable PDF hash |
| `screenshots/04-password-cracked.png` | Successful PDF password recovery |
| `screenshots/05-pdf-metadata.png` | PDF metadata showing anomalous `j.malik` author |
| `screenshots/06-old-directory-listing.png` | Exposed `/old/` directory listing |
| `screenshots/07-staff-table.png` | Leaked staff salary/PII data |
| `screenshots/08-shareholders-table.png` | Leaked shareholder register |
