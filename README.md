# Penetration Testing Report: Mediroza General Hospital Web Application Assessment

## 📌 Project Information
* **Author:** Clark Nshuti
* **Program:** Cybersecurity & Ethical Hacking Program — Networkwalks
* **Batch:** B084
* **Target:** Mediroza General Hospital (`https://medirozahospital.com`)
* **Authorization:** Authorized Educational Lab Environment (Owned by Networkwalks)
* **Date:** December 1, 2026

---

## ⚠️ Legal & Liability Disclaimer
All penetration testing activities, payloads, and findings documented in this repository were performed strictly within an authorized educational lab environment owned by Networkwalks. These techniques are documented solely for educational, defensive, and security research purposes. Unauthorized access to computer systems or networks is illegal. The author and Networkwalks bear no responsibility for any misuse of the information provided herein.

---

## 📂 Repository Structure
To keep documentation, proof-of-concept evidence, and formal reporting organized, this repository follows the structure below:

```text
mediroza-pentest-week4/
├── README.md                               # Project overview, methodology walkthrough & visual evidence
├── report/
│   └── W4-Report-Mediroza-Pentest.docx     # Full formal penetration testing report
└── screenshots/                            # Proof-of-concept visual evidence
    ├── 01-target-homepage.png
    ├── 02-patient-login.png
    ├── 03-sqli-portal-bypass.png
    ├── 04-pdf-password-cracked.png
    ├── 05-decrypted-reports.png
    ├── 06-exiftool-metadata.png
    ├── 07-exposed-sql-backup.png
    └── 08-parsed-staff-shareholders.png
```

---

## 🎯 Executive Summary
This project demonstrates an end-to-end web application penetration test and post-exploitation investigation against **Mediroza General Hospital**. Starting from basic public reconnaissance, a chain of seemingly minor misconfigurations and coding flaws was leveraged to achieve full unauthorized access to patient pathology reports, internal staff Personally Identifiable Information (PII), payroll records, and corporate shareholder equity data.

### Attack Chain Overview
1. **Reconnaissance (`robots.txt`)** $\rightarrow$ Discovered hidden `/patient/` and `/old/` directories excluded from search indexing.
2. **Authentication Bypass (SQLi)** $\rightarrow$ Exploited unsanitized login inputs (`admin'--`) to bypass password verification on the Patient Portal.
3. **Cryptographic Cracking** $\rightarrow$ Extracted `$pdf$` hashes and cracked weak PDF encryption passwords via dictionary attacks.
4. **Metadata Forensics (`exiftool`)** $\rightarrow$ Uncovered an internal IT comment referencing an unindexed database backup in `/old/`.
5. **Data Exposure & Attribution** $\rightarrow$ Accessed `mediroza_db_backup_2019.sql` via enabled directory listing and correlated the metadata author (`j.malik`) with IT Systems Administrator Jameel Malik.

---

## 🛠️ Tools & Environment
* **Operating System:** Kali Linux (Oracle VirtualBox)
* **Reconnaissance & Web:** `curl`, `wget`, Firefox Web Browser
* **Password Cracking:** Networkwalks Hash Calculator, Networkwalks Password Cracker (Built-in & John the Ripper wordlists)
* **Document Forensics:** `qpdf` (PDF decryption), `exiftool` (metadata extraction)
* **Data Parsing:** Structured SQL `INSERT` statement analysis

---

## 🔍 Detailed Methodology & Walkthrough

### Milestone 1: Reconnaissance & Initial Access (SQL Injection)
**Objective:** Map hidden application endpoints and test authentication controls for input validation flaws.

1. **Directory Enumeration via `robots.txt`:**
   A web server's `robots.txt` file instructs search engine crawlers which paths not to index, often inadvertently revealing sensitive administrative or legacy folders. Querying the target's `robots.txt` file exposed three restricted paths:
   ```bash
   curl https://medirozahospital.com/robots.txt
   # Output: Disallow: /patient/ | Disallow: /staff/ | Disallow: /old/
   ```
 <img width="960" height="418" alt="homepage" src="https://github.com/user-attachments/assets/dbd33d0e-559d-49a8-ad39-d00c01ac42b7" />

   > ![Figure 1: Mediroza General Hospital Homepage]

2. **Username Enumeration:**
   Navigating to `https://medirozahospital.com/patient/login.php` presented the Patient Portal login form. Submitting a non-existent username (`bob`) produced `"Username not found"`, whereas submitting `admin` returned `"Incorrect password"`. Because the application returned distinct error responses depending on whether the account existed, I confirmed `admin` as a valid username.
   <img width="953" height="374" alt="login" src="https://github.com/user-attachments/assets/336e26f6-7d5a-4de2-aef7-0ed96684363f" />

   > ![Figure 2: Patient Portal Login Interface]

3. **SQL Injection Authentication Bypass:**
   Appending a single quote (`admin'`) into the username field broke the underlying SQL query syntax and triggered an unhandled database error (`Warning: mysqli_query()`), proving user input was concatenated directly into the query string. To bypass authentication, I injected a SQL comment sequence (`--`) to terminate the query immediately after matching the `admin` username, causing the database to ignore the password verification check:
   * **Username:** `admin'--`
   * **Password:** *(any arbitrary string)*
   
   This granted immediate access to `/patient/portal.php`, exposing three encrypted patient pathology reports (`patient_report_1.pdf`, `patient_report_2.pdf`, and `patient_report_3.pdf`).
<img width="960" height="368" alt="logged inside" src="https://github.com/user-attachments/assets/66524e9c-97a7-4d3a-85c1-ac1b5f02698e" />

   > ![Figure 3: Authentication Bypass via SQL Injection]
---

### Milestone 2: Encryption & Password Cracking
**Objective:** Recover the plaintext passwords protecting the downloaded patient laboratory PDFs and generate unlocked copies for forensic inspection.

1. **Hash Extraction & Dictionary Attacks:**
   Password-protected PDFs rely on user-supplied passwords to derive decryption keys. Using the **Networkwalks Hash Calculator**, I extracted the `$pdf$` cryptographic hash for each file and loaded them into the **Networkwalks Password Cracker**:
   * `patient_report_1.pdf` (S. Dlamini) $\rightarrow$ Cracked immediately using the built-in common wordlist (`123456`).
   * `patient_report_2.pdf` (P. Reddy) $\rightarrow$ Cracked immediately using the built-in common wordlist (`password`).
   * `patient_report_3.pdf` (E. Thompson) $\rightarrow$ Exhausted the small built-in list; switching to the expanded **John the Ripper (JTR)** wordlist successfully recovered the password (`!@#$%^&`) after 3,546 attempts.
<img width="960" height="389" alt="passCravker" src="https://github.com/user-attachments/assets/b4f90695-3fc5-4577-b8be-4029909d58ec" />

   > ![Figure 4: Cracked PDF Password via JTR Wordlist]

2. **Decrypting PDFs with `qpdf`:**
   Encrypted PDFs restrict metadata extraction tools to only displaying encryption headers. To inspect the internal document properties of the third report, I used `qpdf` to write an unencrypted copy (`report3_open.pdf`):
   ```bash
   qpdf --password='!@#$%^&' --decrypt patient_report_3.pdf report3_open.pdf
   ```
 <img width="960" height="449" alt="exiftool" src="https://github.com/user-attachments/assets/21b84a99-5df0-4459-8dc8-271c4523772c" />

   > ![Figure 5: Decrypted Confidential Pathology Reports]

---

### Milestone 3: Deep Reconnaissance & Database Exposure
**Objective:** Analyze document metadata for operational leakage and trace any internal references back to the web server.

1. **Metadata Extraction via `exiftool`:**
   Running `exiftool` against the unlocked PDF uncovered hidden creation metadata left behind by the hospital's CMS reporting module:
   ```bash
   exiftool report3_open.pdf
   ```
   * **Author:** `j.malik`
   * **Comments:** `DB backup moved to /old before site migration, do not delete`
 <img width="960" height="449" alt="exiftool" src="https://github.com/user-attachments/assets/a2a62f26-13fa-4966-91e6-f9313b3dc4ff" />

   > ![Figure 6: ExifTool Metadata Revealing Author and Backup Note]

2. **Directory Listing & Plaintext SQL Backup:**
   Correlating the metadata note with the `/old/` directory discovered during Milestone 1 reconnaissance, I navigated to `https://medirozahospital.com/old/`. Because the web server had directory indexing enabled without an index page, the entire directory contents were publicly browsable, exposing `mediroza_db_backup_2019.sql`.
   <img width="960" height="446" alt="old_database" src="https://github.com/user-attachments/assets/c14490ff-6af7-460f-a921-baf0081699f5" />

   > ![Figure 7: Exposed Database Backup in /old/ Directory]

3. **Data Analysis & Attack Chain Attribution:**
   Parsing the `INSERT INTO` statements from `mediroza_db_backup_2019.sql` revealed two sensitive tables:
   * **`staff` table:** Full names, job titles, departments, email addresses, phone numbers, national ID numbers, and monthly salaries (ZAR).
   * **`shareholders` table:** Shareholder names, share counts, share classes, and ownership percentages.
   
   Cross-referencing the PDF metadata author (`j.malik`) against the `staff` table confirmed that **Jameel Malik** (`j.malik@medirozahospital.com`, IT Systems Administrator) authored the report template containing the migration note—completing the investigative chain from initial web recon to full internal attribution.
  <img width="353" height="279" alt="Shareholders" src="https://github.com/user-attachments/assets/37ee9ba8-ea42-4c4e-bdf7-d8e3a057a100" />

<img width="326" height="282" alt="salaries" src="https://github.com/user-attachments/assets/29b6cee8-2765-4d93-a1c4-ab71bf1b06b8" />

   > ![Figure 8: Extracted Staff Salaries and Shareholder Records]

---

## 📊 Vulnerability & Risk Matrix

| # | Vulnerability | Location | Impact & Evidence | Severity |
| :- | :--- | :--- | :--- | :--- |
| 1 | Username Enumeration | `/patient/login.php` | Distinct login error messages confirm valid usernames (`admin`). | **Medium** |
| 2 | SQL Injection (Authentication Bypass) | `/patient/login.php` | Unsanitized input allows login bypass via `admin'--` payload. | **Critical** |
| 3 | Broken Access Control on Sensitive Documents | `/patient/portal.php` | Bypassed session grants direct download access to patient reports. | **High** |
| 4 | Weak PDF Encryption Passwords | `patient_report_*.pdf` | Passwords (`123456`, `password`, `!@#$%^&`) cracked via wordlists. | **High** |
| 5 | Sensitive Internal Metadata Leakage | `patient_report_3.pdf` | EXIF comments expose internal server paths (`/old`) and staff IDs. | **Medium** |
| 6 | Web Server Directory Listing Enabled | `/old/` | Web server indexes unlinked folders, exposing internal backup files. | **Critical** |
| 7 | Plaintext Database Backup Exposure | `/old/mediroza_db_backup_2019.sql` | Full dump exposes staff PII, salaries, and shareholder equity. | **Critical** |

---

## 🛡️ Remediation Summary
1. **Input Parameterization (Critical):** Replace raw SQL query concatenation with parameterized queries (prepared statements via PDO or MySQLi) across all authentication and database endpoints.
2. **Generic Authentication Errors (Medium):** Return a uniform error message (`"Invalid username or password"`) on failed login attempts so attackers cannot distinguish valid usernames from invalid ones.
3. **Server Hardening & Backup Removal (Critical):** Disable directory listing globally (`Options -Indexes` in Apache) and immediately remove `mediroza_db_backup_2019.sql` from all public web directories. Store backups in encrypted, offline, or access-controlled storage outside the web root.
4. **Strict Access Control & Strong Cryptography (High):** Store patient reports outside the web root, enforce server-side session authorization before serving downloads, and generate unique, high-entropy passwords per document.
5. **Automated Metadata Sanitization (Medium):** Integrate metadata stripping (`exiftool -all= filename.pdf`) into the document generation workflow prior to distributing files externally.
