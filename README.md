# networks-and-cybersecurity-setup-lab-week-fout-class-B0841
Week 4 cybersecurity internship project focused on Mediroza General Hospital penetration testing, web application vulnerabilities, PDF security, deep reconnaissance and security reporting.

# Networkwalks Cybersecurity Internship – Week 4

## Mediroza General Hospital – Penetration Testing Project

**Internship:** Networkwalks Cybersecurity Internship  
**Week:** 4  
**Project:** Mediroza General Hospital Penetration Testing  
**Target:** `https://medirozahospital.com`  
**Focus Area:** Web Application Security, PDF Security, Information Disclosure and Penetration Testing  
**Environment:** Kali Linux  
**Status:** Completed – Findings documented and reviewed against the supplied solution.

---

## 1. Project Overview

During Week 4 of my Networkwalks Cybersecurity Internship, I worked on a practical penetration testing project based on the Mediroza General Hospital scenario.

The objective was to understand how security weaknesses in web applications, document protection mechanisms and exposed backup files can create risks to sensitive information.

The project was divided into four milestones:

1. Initial Access
2. Crack Encryption
3. Deep Reconnaissance
4. Penetration Testing Report

This exercise helped me understand the importance of identifying vulnerabilities, assessing their potential impact and recommending appropriate security controls.

## 2. Project Scope and Authorisation

This project was completed as part of the Networkwalks Cybersecurity Internship.

The assessment followed the instructor-provided project materials and authorised lab scope. Findings documented from the supplied solution are identified as such.

No real patient information, credentials or confidential records are included in this repository.

## 3. Project Objectives

The main objectives were to:

- Understand website reconnaissance techniques.
- Learn about username enumeration and SQL injection vulnerabilities.
- Understand PDF password protection and hash analysis.
- Explore document metadata and information disclosure.
- Understand the risks associated with exposed database backups.
- Identify security weaknesses and recommend mitigation measures.
- Prepare a structured penetration testing report.

## 4. Tools and Technologies Used

| Tool | Purpose |
|---|---|
| Kali Linux | Cybersecurity testing environment |
| Firefox | Accessing the web application interface |
| cURL | Website reconnaissance |
| Networkwalks Hash Calculator | PDF hash extraction |
| Networkwalks Password Cracker | Password-strength assessment |
| John the Ripper | Password auditing |
| qpdf | PDF inspection and processing |
| ExifTool | Extracting document metadata |
| GitHub | Project documentation and version control |

## 5. Project Milestones

### Milestone 1: Initial Access

**Objective:** Understand the website structure and identify weaknesses associated with the patient login application.

**Activities Covered:**

- Website reconnaissance using `robots.txt`.
- Identifying the patient login page.
- Understanding username enumeration.
- Studying SQL injection vulnerabilities.
- Reviewing the reported authentication bypass.
- Understanding the potential exposure of patient PDF reports.

**Key Learning Outcomes:**

- Website reconnaissance can reveal useful information about publicly accessible paths.
- Different login error messages can expose information about registered usernames.
- Improper input handling can create SQL injection vulnerabilities.
- Authentication weaknesses can put restricted information at risk.

### Milestone 2: Crack Encryption

**Objective:** Understand PDF password protection and password-strength assessment.

**Activities Covered:**

- Understanding PDF hash extraction.
- Exploring password auditing using wordlists.
- Learning about John the Ripper.
- Exploring qpdf and its role in PDF processing.
- Reviewing the importance of strong document passwords.

**Key Learning Outcomes:**

- Password-protected documents require appropriate security controls.
- Weak passwords can make confidential documents vulnerable.
- Wordlists are commonly used in password-strength assessments.
- Tools such as John the Ripper support authorised password auditing.

### Milestone 3: Deep Reconnaissance

**Objective:** Understand how document metadata and exposed backup directories can reveal sensitive information.

**Activities Covered:**

- Examining PDF metadata.
- Identifying author information and document comments.
- Understanding the risks of forgotten website directories.
- Reviewing an exposed SQL database backup in the supplied lab solution.
- Understanding how publicly accessible backups can disclose confidential information.

**Key Learning Outcomes:**

- Documents can contain information beyond their visible content.
- Metadata can reveal author and application information.
- Forgotten directories can introduce security risks.
- Database backups should never be left publicly accessible.

### Milestone 4: Penetration Testing Report

**Objective:** Document the identified vulnerabilities, assess their severity and recommend appropriate security improvements.

**Activities Covered:**

- Organising security findings.
- Assigning risk ratings.
- Explaining vulnerability impacts.
- Developing remediation recommendations.
- Preparing the final penetration testing report.

## 6. Summary of Security Findings

The following findings are documented in the supplied project solution.

| No. | Vulnerability | Severity |
|---|---|---|
| 1 | Username Enumeration | Medium |
| 2 | SQL Injection Authentication Bypass | Critical |
| 3 | Exposure of Encrypted PDF Reports | High |
| 4 | Weak PDF Passwords | High |
| 5 | Sensitive Information in PDF Metadata | Medium |
| 6 | Forgotten Backup Directory with Directory Listing | Critical |
| 7 | Confidential Information in an Exposed Database Backup | Critical |

## 7. Security Recommendations

### 1. Username Enumeration

- Use generic authentication error messages.
- Avoid revealing whether a username exists.

### 2. SQL Injection

- Implement prepared statements and parameterised queries.
- Validate and safely handle user input.
- Apply secure database access controls.

### 3. PDF Report Protection

- Store confidential documents outside the public web directory.
- Enforce proper access controls.
- Use strong, unique document passwords where encryption is required.

### 4. Weak PDF Passwords

- Enforce strong password policies.
- Avoid predictable passwords.
- Conduct regular password-security assessments.

### 5. PDF Metadata Exposure

- Remove unnecessary metadata before publishing documents.
- Review files for sensitive information before distribution.

### 6. Forgotten Backup Directory

- Remove obsolete directories from the public web root.
- Disable directory listing.
- Restrict access to backup resources.

### 7. Database Backup Exposure

- Store backups in secure, restricted locations.
- Encrypt sensitive backup files.
- Apply appropriate access controls and regularly review backup storage.

## 8. Skills Developed

Through this project, I strengthened my understanding of:

- Web application security.
- Website reconnaissance.
- Authentication vulnerabilities.
- SQL injection concepts.
- PDF security and password auditing.
- Document metadata analysis.
- Information disclosure.
- Vulnerability assessment.
- Risk classification.
- Security reporting and remediation.

## 9. Evidence and Screenshots

The following section contains placeholders for project evidence.

| Evidence | Screenshot |
|---|---|
| Kali Linux environment | `screenshots/kali-environment.png` |
| Website reconnaissance | `screenshots/robots-txt.png` |
| Patient login interface | `screenshots/patient-login.png` |
| PDF hash analysis | `screenshots/pdf-hash-analysis.png` |
| Password auditing | `screenshots/password-auditing.png` |
| qpdf installation/version | `screenshots/qpdf-version.png` |
| PDF metadata analysis | `screenshots/pdf-metadata.png` |
| Final report | `screenshots/final-report.png` |

**Note:** Only include screenshots of authorised lab materials. Do not upload real patient information, passwords, credentials or confidential database records.

## 10. Conclusion

Week 4 provided valuable practical exposure to different areas of cybersecurity, particularly web application security, PDF protection, information disclosure and vulnerability reporting.

The project demonstrated how weaknesses in authentication, document security, metadata handling and backup storage can create significant security risks.

It also strengthened my ability to analyse security findings, understand their impact and recommend appropriate mitigation measures.

I look forward to building on these skills through continued practical learning and hands-on cybersecurity projects.

---

## Acknowledgement

Special thanks to Networkwalks and our instructor for providing guidance, learning resources and practical cybersecurity exercises throughout the internship.

#Networkwalks #Cybersecurity #PenetrationTesting #EthicalHacking #KaliLinux #WebApplicationSecurity
