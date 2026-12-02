
# Mediroza General Hospital – Penetration Testing

## Project Overview

This project was completed as part of the Networkwalks Week 4 cybersecurity training.

The assessment involved conducting a black-box penetration test on the Mediroza General Hospital website to identify security vulnerabilities and document their potential risks.

## Objectives

- Identify exposed directories and sensitive information.
- Test website authentication mechanisms.
- Identify SQL injection vulnerabilities.
- Analyze password-protected PDF files.
- Extract document metadata.
- Investigate exposed backup files.
- Document findings and assess security risks.

## Methodology

### M1 – Reconnaissance
- Reviewed robots.txt.
- Identified exposed directories.
- Tested patient login functionality.
- Identified username enumeration and SQL injection.
- Accessed encrypted PDF reports after authentication bypass.

### M2 – Password Analysis
- Analyzed encrypted PDF files.
- Used wordlists to test PDF passwords.
- Used qpdf to decrypt PDF documents.

### M3 – Metadata Analysis
- Used ExifTool to extract PDF metadata.
- Identified sensitive information in document metadata.
- Discovered an exposed backup directory.
- Investigated an exposed database backup.

### M4 – Reporting
- Documented identified vulnerabilities.
- Classified findings according to severity.
- Assessed potential security impacts.
- Prepared the final penetration testing report.

## Identified Vulnerabilities

| No. | Vulnerability | Severity |
|---|---|---|
| 1 | Username Enumeration | Medium |
| 2 | SQL Injection Resulting in Login Bypass | Critical |
| 3 | Encrypted Patient PDFs Accessible After Authentication Bypass | High |
| 4 | Weak PDF Passwords | High |
| 5 | Sensitive PDF Metadata Exposure | Medium |
| 6 | Exposed Backup Directory with Directory Listing | Critical |
| 7 | Confidential Staff and Shareholder Information Exposure | Critical |

## Risk Summary

| Severity | Findings |
|---|---:|
| Critical | 3 |
| High | 2 |
| Medium | 2 |
| Low | 0 |
| Total | 7 |

Overall Risk: Critical

## Tools Used

- Web Browser
- cURL
- Networkwalks Hash Calculator
- Networkwalks Password Cracker
- John the Ripper (JTR) Wordlist
- qpdf
- ExifTool
- wget
- SQL
- Text Editor
- ChatGPT

## Key Learnings

- Black-box penetration testing.
- Website reconnaissance.
- Authentication and SQL injection testing.
- Password analysis and PDF decryption.
- Metadata extraction.
- Backup file investigation.
- Vulnerability assessment and reporting.

## Author

Eleni Yigrem  
Networkwalks – Batch B084

## Disclaimer

This project was conducted as an authorized educational exercise within the training scope. It is intended for learning and portfolio purposes only.
