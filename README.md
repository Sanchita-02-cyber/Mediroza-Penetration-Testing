# 🔐 Mediroza Hospital – Penetration Testing & Security Assessment

<div align="center">

**WEB APPLICATION SECURITY | VULNERABILITY ASSESSMENT | INFORMATION SECURITY**

![Domain](https://img.shields.io/badge/Domain-Cybersecurity-blue)
![Project](https://img.shields.io/badge/Project-Penetration%20Testing-green)
![Type](https://img.shields.io/badge/Type-Educational%20Case%20Study-orange)
![Year](https://img.shields.io/badge/Year-2026-lightgrey)

*Identifying Security Weaknesses. Understanding Risks. Recommending Solutions.*

</div>

---

## 1. Introduction

As part of my cybersecurity learning journey, I worked through a penetration-testing case study based on a hospital-themed web application environment named Mediroza.

The project focuses on understanding how security weaknesses in web applications can expose confidential information and affect the confidentiality, integrity and availability of systems.

During this assessment exercise, I studied different stages of penetration testing, including reconnaissance, authentication security, document encryption, metadata analysis, information disclosure and vulnerability reporting.

I also analysed the identified vulnerabilities, their potential impact and the security measures that can be implemented to prevent similar issues.

## 2. Project Objectives

The main objectives of this project were:

- Understand the practical concepts of web application penetration testing.
- Study reconnaissance and information-gathering techniques.
- Identify authentication and input-validation weaknesses.
- Understand document encryption and password security.
- Examine the importance of file metadata protection.
- Identify risks associated with exposed directories and database backups.
- Classify vulnerabilities according to their severity.
- Prepare suitable remediation recommendations.

## 3. Scope and Methodology

The exercise was organised into four major milestones.

| Milestone | Assessment Area |
|---|---|
| PM1 | Initial Access |
| PM2 | Document Encryption |
| PM3 | Deep Reconnaissance |
| PM4 | Penetration Testing Report |

The assessment followed a structured approach to understand how individual security weaknesses could contribute to broader information-security risks.

## 4. Tools and Technologies Studied

The training exercise referenced the following tools and technologies:

| Tool | Purpose |
|---|---|
| Kali Linux | Security testing environment |
| cURL | Making HTTP requests |
| WHOIS | Domain registration information |
| DNSRecon | DNS information gathering |
| WhatWeb | Website technology identification |
| Networkwalks Hash Calculator | PDF hash extraction |
| Networkwalks Password Cracker | Password security testing |
| qpdf | PDF encryption and decryption |
| ExifTool | File metadata examination |
| SQL | Understanding database structures |

*These tools are documented as part of the supplied exercise; this list does not claim independent execution of every tool.*

## 5. Assessment Methodology

### Milestone 1 – Initial Access

The first milestone focused on reconnaissance and authentication-related security weaknesses.

The areas studied included:

**1. Reconnaissance**

I examined the role of the robots.txt file in identifying website directories and understanding how publicly accessible information can reveal application structure.

**2. Login Page Analysis**

The exercise demonstrated how exposed login pages can become an important area for security assessment.

**3. Username Enumeration**

I studied how different error messages for valid and invalid usernames can reveal account information.

**4. SQL Injection**

I examined how improper handling of user input can create SQL injection vulnerabilities and potentially compromise authentication mechanisms.

**5. Access Control**

The exercise demonstrated the risks associated with unauthorised access to protected application resources.

**Key Learning:** Authentication systems should use secure input handling, generic error messages and proper access-control mechanisms.

### Milestone 2 – Document Encryption

The second milestone focused on password-protected PDF documents.

The concepts covered included:

- Understanding PDF encryption.
- Extracting hashes from encrypted documents.
- Understanding wordlist-based password testing.
- Comparing password strength.
- Understanding the importance of strong encryption and password policies.

The exercise demonstrated how weak document passwords can reduce the protection provided by encryption.

**Key Learning:** Confidential documents require strong passwords, appropriate encryption and controlled access.

### Milestone 3 – Deep Reconnaissance

The third milestone focused on identifying information that could be exposed through document properties and server misconfigurations.

**1. Metadata Analysis**

I studied how ExifTool can be used to examine PDF metadata, including author information and document comments.

**2. Information Disclosure**

The exercise demonstrated how metadata may unintentionally reveal internal information about an organisation.

**3. Directory Listing**

I examined the security risks associated with directory listing being enabled on a web server.

**4. Database Backup Exposure**

The exercise illustrated how an improperly stored database backup could expose confidential organisational information.

**5. Connecting Findings**

An important part of this milestone was understanding how information discovered through different sources can be connected to build a clearer picture of a security weakness.

**Key Learning:** Organisations must protect file metadata, restrict directory access and store database backups securely.

### Milestone 4 – Penetration Testing Report

The final milestone focused on documenting the findings in a structured security report.

The reporting process included:

- Identifying security vulnerabilities.
- Recording affected application areas.
- Classifying findings according to severity.
- Understanding potential security impacts.
- Preparing remediation recommendations.
- Organising findings into a professional assessment summary.

**Key Learning:** A penetration-testing report should explain not only what the vulnerability is, but also why it matters and how it can be fixed.

## 6. Vulnerability Assessment and Findings

The exercise identified seven major security findings.

| ID | Vulnerability | Severity |
|---|---|---|
| V01 | Username Enumeration | Medium |
| V02 | SQL Injection and Authentication Bypass | Critical |
| V03 | Inadequate Access Control for Protected Documents | High |
| V04 | Weak PDF Password Protection | High |
| V05 | Sensitive PDF Metadata Exposure | Medium |
| V06 | Directory Listing Misconfiguration | Critical |
| V07 | Database Backup Exposure and Information Disclosure | Critical |

*Severity classifications are based on the supplied training exercise.*

### Risk Distribution

- Critical: 3 findings
- High: 2 findings
- Medium: 2 findings
- Total: 7 findings

These findings demonstrate how weaknesses in different application components can contribute to unauthorised access and information disclosure.

## 7. Security Impact Analysis

**Username Enumeration – Medium**

Different authentication error messages can help an attacker identify valid accounts.

**SQL Injection – Critical**

Improper input validation can allow unauthorised database interactions and compromise authentication.

**Inadequate Document Access Control – High**

Insufficient access restrictions can expose confidential documents to unauthorised users.

**Weak PDF Password Protection – High**

Weak passwords can reduce the effectiveness of document encryption.

**PDF Metadata Exposure – Medium**

Unnecessary metadata can reveal internal information about document authorship and organisational processes.

**Directory Listing – Critical**

An exposed directory can reveal files and resources that should not be publicly accessible.

**Database Backup Exposure – Critical**

Publicly accessible backups can expose sensitive organisational information and database contents.

## 8. Recommendations and Remediation

Based on the findings, I organised the following security recommendations:

| Finding | Recommended Remediation |
|---|---|
| Username Enumeration | Use consistent authentication error messages. |
| SQL Injection | Implement prepared statements and parameterised queries. |
| Document Access Control | Apply proper authentication and authorisation checks. |
| Weak PDF Passwords | Enforce strong, unique passwords and appropriate encryption. |
| Metadata Exposure | Remove unnecessary sensitive metadata before sharing documents. |
| Directory Listing | Disable directory indexing on web servers. |
| Backup Exposure | Store backups outside publicly accessible directories and restrict access. |

### Additional Security Measures

- Perform regular security assessments.
- Follow secure software development practices.
- Apply security updates and patches.
- Restrict access according to user roles.
- Monitor application activity.
- Maintain secure backup and recovery procedures.

## 9. Key Learning Outcomes

This project helped me understand several important cybersecurity concepts:

1. The role of reconnaissance in penetration testing.
2. Authentication weaknesses and username enumeration.
3. SQL injection and secure input validation.
4. PDF encryption and password security.
5. Digital document metadata analysis.
6. Information disclosure through server misconfiguration.
7. Database backup security.
8. Vulnerability severity classification.
9. Security reporting and remediation planning.

It also helped me understand how different vulnerabilities can be connected and why a structured assessment is important.

## 10. Conclusion

Working through the Mediroza penetration-testing case study helped me develop a better understanding of web application security and vulnerability assessment.

The exercise covered several important areas, from initial reconnaissance and authentication security to document protection, metadata examination and information disclosure.

One of the most important lessons I learned is that application security cannot depend on a single security mechanism. Proper authentication, secure coding practices, access controls, document protection and server configuration must work together.

This project strengthened my understanding of penetration-testing methodology and the importance of documenting security findings with clear remediation recommendations.

## 11. Project Information

| Detail | Information |
|---|---|
| Project | Mediroza Penetration Testing |
| Domain | Cybersecurity |
| Focus | Web Application Security |
| Project Type | Educational Case Study |
| Reference | Networkwalks Training Exercise |
| Author | Sanchita Gandhi |
| Year | 2026 |

## 12. Disclaimer

This repository documents my learning and analysis of an educational penetration-testing exercise based on supplied training material.

It is not an independently verified penetration test or a claim of independently testing a real-world hospital.

No patient records, personal information, database backups, passwords, authentication payloads or confidential files are included in this repository.

All security testing must be conducted only in authorised environments with explicit written permission.

---
## 📸 Vulnerability Findings Summary

![Vulnerability Findings](screenshots/vulnerability-findings-summary.png)

*Illustrative dashboard based on the supplied educational training exercise.*

<div align="center">

**LEARN • ANALYSE • IDENTIFY • SECURE**

*Building cybersecurity knowledge through practical learning and security analysis.*

</div>
