# NETWORKWALKS--CLARK-B084-WK4-CYBERSECURITY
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

## 🎯 Executive Summary
This project demonstrates an end-to-end web application penetration test and post-exploitation investigation against **Mediroza General Hospital**. Starting from basic public reconnaissance, a chain of seemingly minor misconfigurations and coding flaws was leveraged to achieve full unauthorized access to patient pathology reports, internal staff Personally Identifiable Information (PII), payroll records, and corporate shareholder equity data.

### Attack Chain Overview
1. **Reconnaissance (`robots.txt`)** $\rightarrow$ Discovered hidden `/patient/` and `/old/` directories.
2. **Authentication Bypass (SQLi)** $\rightarrow$ Exploited unsanitized login inputs (`admin'--`) to access the Patient Portal.
3. **Cryptographic Cracking** $\rightarrow$ Extracted `$pdf$` hashes and cracked weak PDF passwords via dictionary attacks.
4. **Metadata Forensics (`exiftool`)** $\rightarrow$ Uncovered an internal IT comment referencing an unindexed database backup in `/old/`.
5. **Data Exposure** $\rightarrow$ Accessed `mediroza_db_backup_2019.sql` via enabled directory listing and correlated the metadata author (`j.malik`) with IT Systems Administrator Jameel Malik.

---

## 🛠️ Tools & Environment
* **OS:** Kali Linux (Oracle VirtualBox)
* **Reconnaissance & Web:** `curl`, `wget`, Firefox Developer Tools
* **Password Cracking:** Networkwalks Hash Calculator, Networkwalks Password Cracker (Built-in & John the Ripper wordlists)
* **Document Forensics:** `qpdf`, `exiftool`
* **Data Parsing:** AI-assisted SQL table structuring

---

## 🔍 Methodology & Findings

### Milestone 1: Reconnaissance & Initial Access
* **Directory Discovery:** Querying `https://medirozahospital.com/robots.txt` revealed three disallowed paths: `/patient/`, `/staff/`, and `/old/`.
* **Username Enumeration:** Testing `/patient/login.php` returned `"Username not found"` for invalid users (`bob`) and `"Incorrect password"` for `admin`, confirming valid account enumeration.
* **SQL Injection Bypass:** Appending a single quote (`admin'`) triggered a raw `mysqli_query()` syntax error. Injecting `admin'--` commented out the password verification check, granting full access to `/patient/portal.php` and exposing three encrypted patient lab reports.

### Milestone 2: Encryption & Password Cracking
* Extracted `$pdf$` hashes from the three downloaded pathology reports (`patient_report_1.pdf`, `patient_report_2.pdf`, `patient_report_3.pdf`).
* Cracked `patient_report_1.pdf` (`123456`) and `patient_report_2.pdf` (`password`) using a standard top-100 wordlist.
* Cracked `patient_report_3.pdf` (`!@#$%^&`) using an expanded John the Ripper (JTR) wordlist.
* Decrypted the third report locally for metadata inspection:
  ```bash
  qpdf --password='!@#$%^&' --decrypt patient_report_3.pdf report3_open.pdf
  ```

### Milestone 3: Deep Reconnaissance & Database Exposure
* **Metadata Analysis:** Running `exiftool report3_open.pdf` revealed hidden document properties:
  * **Author:** `j.malik`
  * **Comments:** `DB backup moved to /old before site migration, do not delete`
* **Exposed Backup:** Navigating to `https://medirozahospital.com/old/` revealed enabled directory listing, allowing direct download of `mediroza_db_backup_2019.sql`.
* **Impact Correlation:** Parsing the SQL dump exposed staff salaries (ZAR), national ID numbers, contact details, and corporate shareholder percentages. Cross-referencing `j.malik` identified **Jameel Malik** (IT Systems Administrator) as the source of the PDF template note.

---

## 📊 Vulnerability & Risk Matrix

| # | Vulnerability | Location | Severity |
| :- | :--- | :--- | :--- |
| 1 | Username Enumeration | `/patient/login.php` | **Medium** |
| 2 | SQL Injection (Authentication Bypass) | `/patient/login.php` | **Critical** |
| 3 | Broken Access Control on Sensitive Documents | `/patient/portal.php` | **High** |
| 4 | Weak PDF Encryption Passwords | `patient_report_*.pdf` | **High** |
| 5 | Sensitive Internal Metadata Leakage | `patient_report_3.pdf` | **Medium** |
| 6 | Web Server Directory Listing Enabled | `/old/` | **Critical** |
| 7 | Plaintext Database Backup Exposure | `/old/mediroza_db_backup_2019.sql` | **Critical** |

---

## 🛡️ Remediation Summary
1. **Input Parameterization:** Replace raw SQL query concatenation with prepared statements (PDO/MySQLi) to eliminate SQL injection.
2. **Generic Error Handling:** Return a uniform error message (`"Invalid username or password"`) on failed logins to prevent username enumeration.
3. **Server Hardening & Cleanup:** Disable directory indexing globally (`Options -Indexes` in Apache) and immediately delete `mediroza_db_backup_2019.sql` from public web directories.
4. **Access Control & Strong Cryptography:** Store sensitive PDFs outside the web root behind strict session validation and enforce high-entropy, unique passwords.
5. **Metadata Sanitization:** Strip document metadata automatically (`exiftool -all= filename.pdf`) prior to publishing or distributing files externally.

---

## 📂 Repository Contents
* `W4-Report-Mediroza-Pentest.docx` — Full formal penetration testing report with embedded proof-of-concept screenshots.
* `README.md` — Project overview, attack chain summary, and vulnerability matrix.
