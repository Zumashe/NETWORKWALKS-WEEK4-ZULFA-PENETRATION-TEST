# MEDIROZA GENERAL HOSPITAL
## WEEK 4 – BLACK-BOX PENETRATION TESTING REPORT

**Intern:** Zulfa Mahmoud Idd
**Program:** Networkwalks Cybersecurity Internship
**Batch:** B084
**Assessment Type:** Black-Box Penetration Testing
**Target:** medirozahospital.com
**Duration:** 5 Days
**Purpose:** Educational and Authorized Security Assessment

---

## Table of Contents
1. [Executive Summary](#1-executive-summary)
2. [Engagement Overview](#2-engagement-overview)
3. [Scope and Rules of Engagement](#3-scope-and-rules-of-engagement)
4. [My Methodology](#4-my-methodology)
5. [Tools I Used](#5-tools-i-used)
6. [Findings](#6-findings)
7. [Risk Assessment](#7-risk-assessment)
8. [Recommendations](#8-recommendations)
9. [Conclusion](#9-conclusion)
10. [Appendices](#10-appendices)

---

## 1. EXECUTIVE SUMMARY

For my Week 4 practical assignment with Networkwalks Cybersecurity Internship, I was assigned a black-box penetration test against Mediroza General Hospital's website, `medirozahospital.com`. I was given no internal information about the site beforehand — just the URL and written authorisation to test it.

Over the course of this engagement, I worked through reconnaissance, discovered hidden entry points, and chained three separate weaknesses together into what ended up being a full compromise of the hospital's patient data, staff records, and shareholder information:

1. I found a **SQL Injection vulnerability** on the Patient Portal login page that let me bypass authentication entirely without knowing any valid password.
2. The three patient PDF reports I retrieved were **password-protected with weak passwords**, which I cracked using dictionary attacks.
3. By paying close attention to **PDF metadata**, I noticed an inconsistency that led me to an **exposed database backup file** sitting unprotected on the server, containing the hospital's entire staff payroll and shareholder register.

I consider the overall risk to Mediroza General Hospital to be **Critical**. None of these steps required insider knowledge — everything was discoverable and exploitable purely from the outside, as an anonymous attacker.

---

## 2. ENGAGEMENT OVERVIEW

| Item | Description |
|---|---|
| Organization | Mediroza General Hospital |
| Target Domain | medirozahospital.com |
| Assessment Type | Black-Box Penetration Testing |
| Duration | 5 Days |
| Internship Program | Networkwalks Cybersecurity |
| Batch | B084 |
| Tester | Zulfa Mahmoud Idd |

### What I set out to do

Going into this assignment, my goals were to:

- Gather as much public information about the target as I could before touching the application itself.
- Look for weak points in how the site handled authentication and user input.
- Follow any lead to its logical conclusion, rather than stopping at the first vulnerability I found.
- Document every step with evidence, so the findings could be independently verified.

---

## 3. SCOPE AND RULES OF ENGAGEMENT

I was told to keep testing strictly to `medirozahospital.com`. No social engineering, no denial-of-service attacks, and nothing destructive — the goal was to demonstrate impact, not cause damage.

**What I did not do:**
- I did not attempt to crash or overload the server.
- I did not modify or delete anything on the live site.
- I did not touch any system outside the agreed target domain.

---

## 4. MY METHODOLOGY

### Step 1 — Reconnaissance

I started the way I'd start any black-box engagement: by gathering information before touching anything directly. I ran `whois` on the domain, used `dnsrecon` and `nslookup` to map out DNS records, and used `whatweb` and `curl` to fingerprint the web server. I also checked for a WAF using `wafw00f`, which confirmed the site was behind LiteSpeed's WAF.

The single most useful thing I did at this stage was simply checking `robots.txt`. It disclosed three paths the site owner didn't want indexed by search engines: `/patient/`, `/staff/`, and `/old/`. That one file became my roadmap for the rest of the engagement.

### Step 2 — Finding Exposed Entry Points

I manually browsed each of those three paths. `/patient/` had directory listing switched on, which immediately showed me `login.php`, `portal.php`, `download.php`, and an `error_log` file sitting in plain sight.

### Step 3 — Testing the Login Form

Instead of guessing passwords, I tested how the login form handled unexpected input. I put a single apostrophe (`'`) into the username field, and the page threw back a raw `mysqli_query()` syntax error — which told me the backend was building SQL queries directly out of my input, with no sanitisation at all.

### Step 4 — Exploiting It

Once I knew the field was injectable, I tried `admin' -- ` as the username, with any password at all. That logged me straight into the Patient Portal — no valid credentials needed.

### Step 5 — Going After the PDFs

Inside the portal were three password-protected PDF lab reports. I extracted a crackable hash from each one and ran dictionary attacks against them. Two cracked quickly; the third needed a much bigger wordlist before it gave up its password — which told me the hospital wasn't applying a consistent password policy across its documents.

### Step 6 — The Metadata Clue

Once I had all three PDFs open, I didn't stop at reading the lab results — I checked each file's "Document Properties." Two of them listed the author as "Mediroza Diagnostics Lab," which was expected. The third one, though, listed the author as `j.malik` — an actual person's username, not the generic lab name. That inconsistency is what made me go back and look harder at the `/old/` directory I'd flagged back in Step 2.

### Step 7 — The Backup File

`/old/` also had directory listing enabled, and inside it was a single file: `mediroza_db_backup_2019.sql`. No login required, no restrictions — I just downloaded it directly from the browser. Opening it, the file's own comments warned that it contained confidential staff and shareholder records, and it absolutely did: a full `staff` table with names, job titles, emails, phone numbers, national ID numbers, and monthly salaries for 30 employees — including `j.malik`, confirming the metadata lead — plus a complete `shareholders` table listing the hospital's ownership structure.

---

## 5. TOOLS I USED

| Tool | What I used it for |
|---|---|
| `whois` | Domain registration lookup |
| `dnsrecon` / `nslookup` | DNS enumeration |
| `whatweb` | Identifying the web server/technology stack |
| `wafw00f` | Checking for a WAF in front of the site |
| `curl` | Pulling HTTP headers and `robots.txt` |
| Browser (manual testing) | Directory browsing, login form testing, SQL injection |
| PDF "Document Properties" viewer | Reading file metadata |
| Online hash extraction + dictionary attack tool | Cracking PDF passwords |

---

## 6. FINDINGS

### Finding 01: SQL Injection → Authentication Bypass

**Severity:** Critical (CVSS v3.1 estimated: 9.1)
**Where:** `https://medirozahospital.com/patient/login.php`

This is the finding I'm most confident in, because the proof is unambiguous. A single apostrophe in the username field broke the query and exposed a raw MySQL error:

![SQL Injection Error](mediroza31.png)

From there, the payload `admin' -- ` in the username field (password left as anything) logged me straight into the portal:

![Patient Portal Access](mediroza32.png)

**Why it matters:** Anyone on the internet could do exactly what I did and read confidential patient lab results, without ever knowing a single valid username or password.

**What I'd recommend:** Switch to parameterised queries/prepared statements everywhere user input touches SQL. Don't rely on a WAF alone to catch this — fix it at the code level.

---

### Finding 02: Weak PDF Passwords

**Severity:** High (CVSS v3.1 estimated: 6.5 — requires the files to already be obtained, e.g. via Finding 01)
**Where:** The three patient report PDFs retrieved from the portal

**Report 1 (S. Dlamini):**
![PDF 1 Hash](mediroza35.png)
![PDF 1 Cracked](mediroza33.png)

**Report 2 (P. Reddy):**
![PDF 2 Hash](mediroza36.png)
![PDF 2 Cracked](medirozapdf2.png)

**Report 3 (E. Thompson):**
![PDF 3 Hash](mediroza37.png)
![PDF 3 Cracked](medirozapdf3.png)

**What I noticed:** The hint for this stage told me not to assume one approach would work for all three files, and that turned out to be exactly right — Report 3's password took a much bigger wordlist to crack than the other two. That inconsistency itself is worth flagging to the client: whatever process generates these PDFs isn't applying a uniform, strong password standard.

**What I'd recommend:** Enforce a real password policy for anything auto-generating protected documents, or move away from password-based protection altogether in favour of authenticated access.

---

### Finding 03: Exposed Database Backup

**Severity:** Critical (technical CVSS ~7.5, but I'm rating the overall business impact as Critical given what's inside)
**Where:** `https://medirozahospital.com/old/mediroza_db_backup_2019.sql`

This is the finding I'm proudest of, because it didn't come from a scanner — it came from paying attention to a small detail. Here's the metadata inconsistency that started it:

![PDF Metadata Finding](properties1.png)

That led me back to `/old/`, which I'd already flagged during recon but hadn't fully investigated yet:

![Index of /old/](medirozaold.png)

The backup file itself even warns about what it contains, right in its own comments:

![DB Backup Header](medirozadbbackup1.png)

And it delivers on that warning — a full staff table with salaries and national IDs:

![Staff Table Data](medirozadbbackup2.png)

...and the hospital's shareholder register:

![Shareholders Table Data](medirozadbbackup3.png)

**Why it matters:** This is, by far, the most damaging finding in the engagement. It required zero authentication, zero exploitation skill beyond knowing where to look, and it exposed sensitive personal and financial data for 30 real employees plus the hospital's ownership structure.

**What I'd recommend:** Get backup files off the web server entirely. They should never be reachable by a browser in the first place, regardless of how "hidden" the folder name is.

---

## 7. RISK ASSESSMENT

| # | Finding | Likelihood | Technical CVSS (est.) | Business Impact | Overall Risk |
|---|---|---|---|---|---|
| 1 | SQL Injection — Authentication Bypass | High | 9.1 (Critical) | Critical | **Critical** |
| 2 | Weak PDF Encryption Passwords | Medium | 6.5 (Medium) | High | **High** |
| 3 | Exposed Unauthenticated Database Backup | High | 7.5 (High) | Critical | **Critical** |

I estimated these CVSS scores myself based on what I actually observed during testing — they'd need to be confirmed by Mediroza's own security team before being used for formal risk sign-off.

---

## 8. RECOMMENDATIONS

If I were advising Mediroza directly, here's what I'd tell them to fix first:

1. **Fix the SQL injection immediately** — this is the easiest entry point and the most damaging. Move to parameterised queries.
2. **Get that backup file off the server today** — it's publicly downloadable right now and contains real employee PII.
3. **Review password policy** for any auto-generated protected documents.
4. **Turn off directory listing** across the whole site — both `/patient/` and `/old/` only became exploitable because the server was happily listing their contents.
5. **Stop treating `robots.txt` as a security control** — it's a request to search engines, not a lock. If a folder needs protecting, it needs actual authentication, not just a `Disallow` line.

---

## 9. CONCLUSION

Going into this project, I expected to maybe find one or two issues. What actually happened was that one small finding kept leading to the next — a disallowed path in `robots.txt` led me to a login form, that login form's error message led me to a full authentication bypass, the files I pulled out of that bypass were weakly encrypted, and a detail in their metadata that I almost skipped past ended up pointing me to the most serious finding of the whole engagement.

That chaining is the real lesson I'm taking from this: no single weakness here was catastrophic on its own, but together they added up to a complete compromise of patient records, staff PII, and shareholder data. I'd strongly recommend Mediroza treat all three findings as urgent, starting with removing the exposed backup file.

---

## 10. APPENDICES

### 10.1 Evidence and Screenshot Index

| Screenshot | Finding | Description |
|---|---|---|
| `mediroza31.png` | Finding 01 | Raw MySQL syntax error confirming SQL injection |
| `mediroza32.png` | Finding 01 | Successful authentication bypass — Patient Portal access |
| `mediroza35.png` | Finding 02 | Extracted crackable hash — Report 1 |
| `mediroza33.png` | Finding 02 | Password recovery success — Report 1 |
| `mediroza36.png` | Finding 02 | Extracted crackable hash — Report 2 |
| `medirozapdf2.png` | Finding 02 | Password recovery success — Report 2 |
| `mediroza37.png` | Finding 02 | Extracted crackable hash — Report 3 |
| `medirozapdf3.png` | Finding 02 | Password recovery success — Report 3 |
| `properties1.png` | Finding 03 | PDF metadata showing anomalous `j.malik` author field |
| `medirozaold.png` | Finding 03 | Directory listing of exposed `/old/` path |
| `medirozadbbackup1.png` | Finding 03 | Backup file header confirming confidential content |
| `medirozadbbackup2.png` | Finding 03 | Leaked `staff` table (PII and salary data) |
| `medirozadbbackup3.png` | Finding 03 | Leaked `shareholders` table |

### 10.2 References

- OWASP Web Security Testing Guide: https://owasp.org/www-project-web-security-testing-guide/
- OWASP Top 10: https://owasp.org/www-project-top-ten/
- NIST Technical Guide to Information Security Testing: https://csrc.nist.gov/pubs/sp/800/115/final
- FIRST CVSS: https://www.first.org/cvss/

---

**Prepared by:**
Zulfa Mahmoud Idd
Networkwalks Cybersecurity Internship – Batch B084
