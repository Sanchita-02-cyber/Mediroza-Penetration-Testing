# Mediroza Hospital – Penetration Testing & Security Assessment

**Domain:** Cybersecurity  
**Focus:** Web Application Security  
**Project Type:** Educational Case Study  
**Year:** 2026

---

## 1. Introduction

As part of my cybersecurity learning, I worked through a penetration-testing case study based on a hospital-themed web application called Mediroza.

The exercise covered different types of security weaknesses that can put an organisation's information at risk. I studied how issues in login systems, document protection, file metadata and server configuration can lead to the exposure of confidential information.

It also gave me an opportunity to understand the different stages of a penetration-testing assessment and how security findings are documented.

## 2. Project Objectives

The main objectives of this exercise were to:

- Understand the basic process of web application penetration testing.
- Learn about reconnaissance and information gathering.
- Study authentication weaknesses and SQL injection.
- Understand PDF encryption and password security.
- Examine document metadata and information disclosure.
- Identify risks caused by exposed directories and database backups.
- Understand vulnerability severity levels.
- Prepare recommendations to improve security.

## 3. Scope and Methodology

The exercise was divided into four milestones:

| Milestone | Assessment Area |
|---|---|
| Milestone 1 | Initial Access |
| Milestone 2 | Crack the Encryption |
| Milestone 3 | Deep Reconnaissance |
| Milestone 4 | Penetration Testing Report |

Each milestone covered a different part of the assessment, starting with initial access and ending with documenting the security findings.

## 4. Tools and Technologies

The supplied training exercise referenced the following tools and technologies:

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
| SQL | Understanding database-related vulnerabilities |

*This list documents tools and technologies referenced in the exercise; it does not mean that I independently executed every tool.*

## 5. What I Studied in Each Milestone

### Milestone 1 – Initial Access

This milestone introduced me to the security checks involved in accessing a web application.

The main topics I studied were:

- **Reconnaissance:** Understanding how the robots.txt file can reveal information about website directories.
- **Login page analysis:** Learning why login pages are important areas to examine during a security assessment.
- **Username enumeration:** Understanding how different login error messages can reveal whether a username exists.
- **SQL injection:** Learning how poorly handled user input can affect database queries and authentication.
- **Access control:** Understanding the risks of accessing resources without proper authorisation.

**What I learned:** Login systems should use secure input handling, consistent error messages and proper access controls.

### Milestone 2 – Crack the Encryption

This milestone focused on password-protected PDF documents.

I studied:

- How PDF encryption works.
- How hashes can be extracted from encrypted PDF files.
- How wordlists are used for password testing.
- Why weak passwords can make protected documents easier to compromise.
- The importance of strong passwords and suitable encryption.

**What I learned:** Password protection is only effective when strong passwords and appropriate security controls are used.

### Milestone 3 – Deep Reconnaissance

This milestone focused on finding information that may be unintentionally exposed through files and server settings.

The topics included:

- **Metadata analysis:** Using ExifTool to understand what information can be stored in PDF properties, such as author details and comments.
- **Information disclosure:** Learning how document metadata can reveal internal organisational information.
- **Directory listing:** Understanding why allowing visitors to view server directories can be risky.
- **Database backup exposure:** Studying how publicly accessible backups can expose confidential information.
- **Connecting findings:** Understanding how information from different sources can help identify a wider security problem.

**What I learned:** Organisations should remove unnecessary metadata, restrict directory access and keep database backups away from public access.

### Milestone 4 – Penetration Testing Report

The final milestone focused on preparing a structured report of the security findings.

I studied how to:

- List identified vulnerabilities.
- Classify findings according to severity.
- Explain the possible impact of each issue.
- Recommend suitable security fixes.
- Present findings in a clear and organised format.

**What I learned:** A good security report should explain the issue, its possible impact and the steps needed to fix it.

## 6. Vulnerability Assessment and Findings

The supplied exercise documented seven major security findings.

| ID | Vulnerability | Severity |
|---|---|---|
| V01 | Username Enumeration | Medium |
| V02 | SQL Injection and Authentication Bypass | Critical |
| V03 | Encrypted PDFs Accessible After Login Bypass | High |
| V04 | Weak PDF Password Protection | High |
| V05 | Sensitive PDF Metadata Exposure | Medium |
| V06 | Directory Listing Misconfiguration | Critical |
| V07 | Database Backup Exposure and Information Disclosure | Critical |

*The severity levels above follow the supplied training exercise.*

### Risk Distribution

- **Critical:** 3 findings
- **High:** 2 findings
- **Medium:** 2 findings
- **Total:** 7 findings

The findings show that security problems can occur in different parts of an application. Some affect authentication, while others can expose documents or organisational information.

## 7. Understanding the Impact

Here is what the identified issues could mean for an organisation:

**1. Username Enumeration – Medium**

Different login error messages may help someone identify valid usernames.

**2. SQL Injection – Critical**

Improper input handling can allow unauthorised database interactions and may affect the authentication process.

**3. Encrypted PDFs Accessible After Login Bypass – High**

If login protection is bypassed, confidential documents may become accessible to unauthorised users.

**4. Weak PDF Password Protection – High**

Weak passwords can reduce the protection provided by encrypted documents.

**5. Sensitive PDF Metadata Exposure – Medium**

Document properties may reveal information about authors, files or internal organisational processes.

**6. Directory Listing Misconfiguration – Critical**

An exposed directory can make files and resources visible when they should be restricted.

**7. Database Backup Exposure – Critical**

An accessible database backup may reveal confidential organisational information.

## 8. Recommendations and Remediation

Based on the findings, the following measures can help reduce these security risks:

| Finding | Recommended Remediation |
|---|---|
| Username Enumeration | Display consistent login error messages. |
| SQL Injection | Use prepared statements and parameterised queries. |
| Document Access Control | Apply proper authentication and authorisation checks. |
| Weak PDF Passwords | Use strong, unique passwords and suitable encryption. |
| Metadata Exposure | Remove unnecessary sensitive metadata before sharing files. |
| Directory Listing | Disable directory indexing on web servers. |
| Backup Exposure | Store backups outside public directories and restrict access. |

### Other Security Practices

- Keep software and systems updated.
- Perform regular security assessments.
- Follow secure coding practices.
- Give users access only to the resources they need.
- Monitor application activity.
- Maintain secure backup and recovery procedures.

## 9. Key Learning Outcomes

Through this exercise, I gained a better understanding of:

1. Reconnaissance in web application security.
2. Username enumeration and authentication weaknesses.
3. SQL injection and input validation.
4. PDF encryption and password security.
5. Document metadata analysis using ExifTool.
6. Information disclosure through server misconfiguration.
7. Risks associated with exposed database backups.
8. Vulnerability severity classification.
9. Writing security findings and remediation recommendations.

One thing I found important was understanding how multiple small security weaknesses can together create a bigger risk for an organisation.

## 10. Conclusion

The Mediroza case study helped me understand several important areas of web application security.

I learned about authentication weaknesses, SQL injection, document encryption, metadata analysis and information disclosure. I also understood why identifying a vulnerability is only one part of security testing; explaining its impact and suggesting a suitable fix are equally important.

This exercise gave me a clearer understanding of the penetration-testing process and how security findings are presented in a report.

## 11. Project Information

| Detail | Information |
|---|---|
| Project | Mediroza Penetration Testing |
| Domain | Cybersecurity |
| Focus | Web Application Security |
| Project Type | Educational Case Study |
| Reference | Networkwalks Training Exercise |
| Author | Sanchita Hitesh Gandhi |
| Year | 2026 |

## 12. Disclaimer

This repository contains my learning notes and analysis based on a supplied educational penetration-testing exercise.

It is not an independently verified penetration test, and I am not claiming to have independently tested a real-world hospital.

No patient records, personal information, database backups, passwords, authentication payloads or confidential files are included in this repository.

Security testing should only be performed in authorised environments with explicit permission.

---

**LEARN • ANALYSE • IDENTIFY • SECURE**

*Building cybersecurity knowledge through learning and security analysis.*
