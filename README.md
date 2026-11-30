# Week 4 – Web Application Penetration Testing

## 1. Project Information

| Item | Details |
|---|---|
| Programme | Networkwalks Cybersecurity Internship |
| Batch | B084 |
| Pentester | Tashayna McIntosh |
| Assessment | Web Application Penetration Testing |
| Date | November 2026 |
| Environment | Authorized Practice Laboratory |
| Project | Mediroza Security Assessment |

## 2. Table of Contents

- [Executive Summary](#3-executive-summary)
- [Scope and Objectives](#4-scope-and-objectives)
- [Milestone 1 – Reconnaissance](#5-milestone-1--reconnaissance)
- [Milestone 2 – Document Security](#6-milestone-2--document-security)
- [Milestone 3 – Information Exposure](#7-milestone-3--information-exposure)
- [Security Findings](#8-security-findings)
- [Remediation Recommendations](#9-remediation-recommendations)
- [Challenges and Lessons Learned](#10-challenges-and-lessons-learned)
- [Conclusion](#11-conclusion)
- [Disclaimer](#12-disclaimer)

## 3. Executive Summary

This penetration testing assessment was conducted as part of
Week 4 of the Networkwalks Cybersecurity Internship.

The assessment focused on a simulated healthcare application
and evaluated its security posture across three project
milestones.

The project provided practical exposure to infrastructure
reconnaissance, application security, document protection,
information exposure and security reporting.

## 4. Scope and Objectives

The objectives of this assessment were to:

- Conduct infrastructure and application reconnaissance.
- Identify publicly observable technologies and services.
- Examine authentication and authorization controls.
- Evaluate document security mechanisms.
- Assess the protection of historical application backups.
- Examine potential exposure of confidential information.
- Document observations and recommend corrective measures.

## 5. Milestone 1 – Reconnaissance

### 5.1 Objective

To establish an understanding of the application's
infrastructure, technologies and externally observable
security posture.

### 5.2 Tools Used

| Tool | Purpose |
|---|---|
| WHOIS | Domain registration information |
| WhatWeb | Web technology identification |
| Nslookup | DNS record inspection |
| cURL | HTTP response analysis |
| Wafw00f | Web application firewall identification |
| DNSRecon | DNS infrastructure assessment |
| Nmap | Network and service reconnaissance |

### 5.3 Supporting Evidence

| Activity | Screenshot |
|---|---|
| WHOIS lookup | [Screenshot 01](screenshots/M1/1_Whois_MH.png) |
| Web technology identification | [Screenshot 02](screenshots/M1/2_Whatweb_MH.png) |
| DNS lookup | [Screenshot 03](screenshots/M1/3_Nslookup_MH.png) |
| HTTP response inspection | [Screenshot 04](screenshots/M1/4_Curl_MH.png) |
| Firewall identification | [Screenshot 05](screenshots/M1/5_Wafw00f_MH.png) |
| DNS reconnaissance | [Additional evidence](screenshots/M1/6_DNSrecon_MH.png) |

[View complete Milestone 1 evidence](screenshots/M1/)

### 5.4 Observations

The reconnaissance exercise provided insight into the
application's publicly observable infrastructure,
web technologies and security controls.

The milestone demonstrated the importance of gathering,
validating and interpreting information during a security
assessment.

## 6. Milestone 2 – Document Security

### 6.1 Objective

To evaluate the effectiveness of document protection
mechanisms within the simulated healthcare environment.

### 6.2 Assessment Overview

The assessment examined the security of three protected
laboratory documents and documented the challenges
encountered during their evaluation.

Additional troubleshooting was required during the third
document assessment.

### 6.3 Supporting Evidence

[View all 12 Milestone 2 screenshots](screenshots/M2/)

### 6.4 Observations

The assessment highlighted the importance of robust
document protection, strong password policies and
appropriate encryption configurations.

Organizations handling sensitive medical information
should implement multiple layers of protection and ensure
that access is restricted to authorized individuals.

## 7. Milestone 3 – Information Exposure

### 7.1 Objective

To evaluate the security of historical application
resources and potentially exposed organizational
information.

### 7.2 Assessment Overview

The assessment examined historical backup resources and
the protection of simulated confidential organizational
records.

### 7.3 Supporting Evidence

[View complete Milestone 3 evidence](screenshots/M3/)

### 7.4 Observations

Historical backups and confidential organizational records
require the same security protections as active
production resources.

Inadequate protection could result in unauthorized
disclosure of sensitive employee, financial and
organizational information.

## 8. Security Findings

| ID | Security Area | Potential Impact |
|---|---|---|
| F-01 | Authentication controls | Unauthorized application access |
| F-02 | Document protection | Exposure of confidential documents |
| F-03 | Backup security | Disclosure of historical information |
| F-04 | Confidential information protection | Unauthorized disclosure of organizational records |

## 9. Remediation Recommendations

| Security Area | Recommended Action |
|---|---|
| Authentication | Implement strong authentication and consistent login responses |
| Authorization | Validate user permissions for protected resources |
| Document security | Apply strong encryption and password policies |
| Backup management | Restrict access to backup resources |
| Data protection | Implement appropriate data classification and access controls |
| Monitoring | Monitor suspicious authentication and resource access events |
| Security testing | Conduct periodic assessments and remediation validation |

## 10. Challenges and Lessons Learned

Completing this project as a beginner presented several
technical challenges.

Determining which tools to use, interpreting their
results and troubleshooting unexpected outcomes required
independent research, patience and persistence.

The project strengthened my understanding of:

- Web application security.
- Infrastructure reconnaissance.
- Authentication and access controls.
- Document security.
- Information exposure risks.
- Technical troubleshooting.
- Evidence collection and security reporting.

## 11. Conclusion

The Week 4 penetration testing project provided practical
experience in evaluating different aspects of web
application security within a simulated environment.

Despite the challenges encountered, completing the
assessment strengthened my technical knowledge,
problem-solving abilities and understanding of the
importance of protecting sensitive information.

## 12. Disclaimer

This project was conducted within an authorized practice
environment for educational purposes as part of the
Networkwalks Cybersecurity Internship.

All patient records, employee information and organizational
data presented within the assessment are fictitious and
were provided for cybersecurity training purposes.
