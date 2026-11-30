# Week 4 | Web Application Penetration Testing

## Project Information

| Item | Details |
|---|---|
| Programme | Networkwalks Cybersecurity Internship |
| Batch | B084 |
| Pentester | Tashayna McIntosh |
| Project | Mediroza Security Assessment |
| Assessment Type | Web Application Penetration Testing |
| Date | November 2026 |
| Environment | Authorized Practice Laboratory |

## Official Penetration Testing Report

📄 [Read the Full Penetration Testing Report]

([Official Penetration Testing Report](documentation/Penetration_Testing.md)

## Table of Contents

- [Project Overview](#project-overview)
- [Assessment Objectives](#assessment-objectives)
- [Milestone 1 – Reconnaissance](#milestone-1--reconnaissance)
- [Milestone 2 – Document Security](#milestone-2--document-security)
- [Milestone 3 – Information Exposure](#milestone-3--information-exposure)
- [Security Findings](#security-findings)
- [Lessons Learned](#lessons-learned)
- [Repository Structure](#repository-structure)
- [Disclaimer](#disclaimer)

## Project Overview

This project was completed as part of Week 4 of the
Networkwalks Cybersecurity Internship.

The assessment evaluated the security posture of a simulated
healthcare organization across three milestones, focusing on
infrastructure reconnaissance, application security, document
protection and confidential information exposure.

## Assessment Objectives

- Identify publicly observable infrastructure and technologies.
- Evaluate application authentication and authorization controls.
- Assess document protection mechanisms.
- Evaluate the security of historical application backups.
- Document security findings and remediation recommendations.

## Milestone 1 – Reconnaissance

The first milestone focused on understanding the application's
infrastructure, technologies and publicly observable security
controls.

### Tools Used

| Tool | Purpose |
|---|---|
| WHOIS | Domain registration information |
| WhatWeb | Web technology identification |
| Nslookup | DNS record inspection |
| cURL | HTTP response analysis |
| Wafw00f | Web application firewall identification |
| DNSRecon | DNS infrastructure assessment |
| Nmap | Network and service assessment |

### Supporting Evidence

#### WHOIS Lookup

![WHOIS Results](screenshots/M1/1_Whois_MH.png)

#### Web Technology Identification

![WhatWeb Results](screenshots/M1/2_Whatweb_MH.png)

#### DNS Lookup

![Nslookup Results](screenshots/M1/3_Nslookup_MH.png)

#### HTTP Response Analysis

![cURL Results](screenshots/M1/4_Curl_MH.png)

#### Web Application Firewall Identification

![Wafw00f Results](screenshots/M1/5_Wafw00f_MH.png)

#### DNS Reconnaissance

![DNSRecon Results](screenshots/M1/6_DNSrecon_MH.png)

[View Milestone 1 Evidence](screenshots/M1/)

## Milestone 2 – Document Security

The second milestone evaluated the effectiveness of document
protection mechanisms within the simulated healthcare environment.

The assessment involved three protected laboratory documents.
Additional troubleshooting was required during the evaluation
of the third document.

The findings emphasized the importance of robust encryption,
strong password policies and appropriate document access controls.

[View Milestone 2 Evidence](screenshots/M2/)

## Milestone 3 – Information Exposure

The third milestone focused on historical application resources
and the protection of confidential organizational information.

The assessment highlighted the importance of securing backup
resources and applying appropriate access restrictions to
employee and organizational records.

[View Milestone 3 Evidence](screenshots/M3/)

## Security Findings

| Finding | Security Area | Potential Impact |
|---|---|---|
| F-01 | Authentication and authorization | Unauthorized access |
| F-02 | Document protection | Confidential document disclosure |
| F-03 | Backup security | Historical information exposure |
| F-04 | Confidential information protection | Organizational data exposure |

Detailed findings and remediation recommendations are available
in the [Official Penetration Testing Report](documentation/Penetration_Testing_Report.md).

## Lessons Learned

Completing this project as a beginner required persistence,
independent research and technical troubleshooting.

The experience strengthened my understanding of:

- Infrastructure and web application reconnaissance.
- Authentication and authorization controls.
- Document protection mechanisms.
- Information exposure risks.
- Security evidence collection.
- Technical documentation and reporting.

## Repository Structure

| Directory | Contents |
|---|---|
| [Documentation](documentation/) | Formal penetration testing report |
| [Milestone 1](screenshots/M1/) | Reconnaissance evidence |
| [Milestone 2](screenshots/M2/) | Document security evidence |
| [Milestone 3](screenshots/M3/) | Information exposure evidence |

## Disclaimer

This project was conducted within an authorized practice
environment for educational purposes as part of the
Networkwalks Cybersecurity Internship.

All patient, employee and organizational records are
fictitious and were provided for cybersecurity training.
