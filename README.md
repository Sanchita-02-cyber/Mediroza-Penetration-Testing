
<div align="center">

# 🔐 MEDIROZA
## Penetration Testing & Security Assessment

### Web Application Security | Vulnerability Assessment | Information Exposure

![Cybersecurity](https://img.shields.io/badge/Domain-Cybersecurity-blue)
![Project](https://img.shields.io/badge/Project-Penetration%20Testing-green)
![Status](https://img.shields.io/badge/Status-Case%20Study-orange)
![Year](https://img.shields.io/badge/Year-2026-lightgrey)

**An Educational Cybersecurity Case Study**

</div>

---

## 📌 Table of Contents

1. [Project Overview](#-project-overview)
2. [Project Objectives](#-project-objectives)
3. [Scope and Methodology](#-scope-and-methodology)
4. [Assessment Process](#-assessment-process)
5. [Vulnerability Assessment](#-vulnerability-assessment)
6. [Risk Analysis](#-risk-analysis)
7. [Recommendations and Remediation](#-recommendations-and-remediation)
8. [Tools and Technologies](#-tools-and-technologies)
9. [Key Learning Outcomes](#-key-learning-outcomes)
10. [Conclusion](#-conclusion)
11. [Disclaimer](#-disclaimer)

---

## 🔍 Project Overview

The Mediroza Penetration Testing project is an educational case study focused on understanding common security weaknesses in a hospital-themed web application environment.

The exercise explores how weaknesses in authentication, input validation, document protection, file metadata and server configuration can contribute to information exposure.

The assessment is organised into four milestones, covering initial access concepts, document security, deeper reconnaissance and security reporting.

**Project Type:** Educational Penetration Testing Case Study  
**Domain:** Web Application Security  
**Focus:** Vulnerability Identification and Risk Assessment  
**Reference Material:** Networkwalks training exercise

## 🎯 Project Objectives

- Understand the fundamentals of web application penetration testing.
- Identify common authentication and input validation weaknesses.
- Understand document encryption and metadata security.
- Recognise risks associated with exposed backups and directory listings.
- Evaluate vulnerabilities based on their potential impact.
- Recommend appropriate security controls and remediation measures.

## 🧭 Scope and Methodology

The educational exercise covers the following four milestones:

| Milestone | Focus Area |
|---|---|
| 1 | Initial Access and Authentication Security |
| 2 | Document Encryption and Password Security |
| 3 | Deep Reconnaissance and Information Exposure |
| 4 | Penetration Testing Report and Remediation |

## ⚙️ Assessment Process

### Milestone 1: Initial Access

This phase focuses on understanding authentication-related weaknesses.

Areas studied:

- Reconnaissance using publicly accessible website information.
- Identification of exposed application directories.
- Username enumeration.
- SQL injection vulnerability concepts.
- Authentication and access-control weaknesses.

**Key Learning:** Login mechanisms must securely handle user input and avoid revealing account information.

### Milestone 2: Document Security

This phase examines weaknesses associated with password-protected PDF documents.

Areas studied:

- Understanding PDF encryption.
- Hash extraction concepts.
- Wordlist-based password security testing.
- Differences between weak and strong passwords.
- Secure handling of protected documents.

**Key Learning:** Weak passwords and inadequate document protection can expose confidential information.

### Milestone 3: Deep Reconnaissance

This phase focuses on identifying information that may be unintentionally exposed through files and server configurations.

Areas studied:

- PDF metadata examination.
- Identifying information disclosure through document properties.
- Understanding directory listing misconfiguration.
- Database backup exposure risks.
- Connecting discovered information to potential security weaknesses.

**Key Learning:** Metadata and forgotten backup files can reveal information that organisations should protect.

### Milestone 4: Penetration Testing Report

The final phase focuses on documenting the security findings and suggesting improvements.

Activities covered:

- Vulnerability identification.
- Risk classification.
- Impact assessment.
- Security recommendations.
- Remediation planning.

## 🚨 Vulnerability Assessment

The educational case study identifies seven security findings.

| No. | Vulnerability | Risk |
|---|---|---|
| 1 | Username Enumeration | Medium |
| 2 | SQL Injection and Authentication Bypass | Critical |
| 3 | Inadequate Access Control for Protected Documents | High |
| 4 | Weak PDF Password Protection | High |
| 5 | Sensitive PDF Metadata Exposure | Medium |
| 6 | Directory Listing Misconfiguration | Critical |
| 7 | Exposed Database Backup and Information Disclosure | Critical |

**Note:** Risk classifications are reproduced from the supplied training exercise and are not independently validated ratings.

## 📊 Risk Analysis

The identified findings demonstrate how multiple security weaknesses can affect an application's confidentiality and security.

- **Critical:** Authentication bypass, exposed directories and database backup exposure.
- **High:** Inadequate document access controls and weak document passwords.
- **Medium:** Username enumeration and sensitive metadata exposure.

These findings highlight the importance of implementing security controls at multiple levels rather than relying on a single protection mechanism.

## 🛡️ Recommendations and Remediation

| Vulnerability | Recommended Security Measure |
|---|---|
| Username Enumeration | Use generic authentication error messages. |
| SQL Injection | Implement parameterised queries and prepared statements. |
| Document Access Weakness | Store confidential documents securely with proper access controls. |
| Weak PDF Passwords | Enforce strong, unique passwords and suitable encryption. |
| Metadata Exposure | Remove unnecessary sensitive metadata before sharing documents. |
| Directory Listing | Disable directory indexing on web servers. |
| Database Backup Exposure | Store backups outside publicly accessible directories and restrict access. |

## 🧰 Tools and Technologies

The supplied exercise references the following tools and technologies:

- **Kali Linux:** Security testing environment.
- **cURL:** HTTP requests and reconnaissance.
- **PDF Hash Calculator:** Understanding PDF hash extraction.
- **Password Cracker:** Learning password-strength testing concepts.
- **qpdf:** PDF document encryption and decryption operations.
- **ExifTool:** Metadata examination.
- **SQL:** Understanding database backup structures.
- **ChatGPT:** Converting technical data into readable information.

*These are tools referenced in the training solution, not a claim that every tool was independently executed by the author.*

## 📚 Key Learning Outcomes

Through this case study, the following concepts were explored:

1. Fundamentals of penetration testing methodology.
2. Authentication and access-control weaknesses.
3. SQL injection risks.
4. Password security and document encryption.
5. Digital document metadata analysis.
6. Information disclosure through server misconfiguration.
7. Database backup security.
8. Vulnerability classification and remediation.

## 📝 Conclusion

The Mediroza case study demonstrates how multiple security weaknesses can create opportunities for unauthorised information access.

It highlights the importance of secure authentication, proper input validation, document protection, metadata sanitisation and secure server configuration.

The exercise provided an opportunity to understand vulnerability identification, security risk assessment and the importance of effective remediation in web application security.

---

## ⚠️ Disclaimer

This repository documents an educational case study based on supplied cybersecurity training material.

It is not an independently verified penetration test or a claim of authorisation to test any real-world hospital or website.

No patient records, personal information, database backups, passwords, authentication payloads or confidential source files are included in this repository.

All security testing must be performed only in authorised environments with explicit written permission.

---

<div align="center">

**Created for Educational and Cybersecurity Learning Purposes**

🔐 Learn • Identify • Analyse • Secure

</div>
