# Penetration Testing Report

## Mediroza Security Assessment

| Assessment Information | Details |
|---|---|
| Pentester | Tashayna McIntosh |
| Programme | Networkwalks Cybersecurity Internship |
| Batch | B084 |
| Assessment Type | Web Application Penetration Testing |
| Assessment Period | November 2026 |
| Environment | Authorized Practice Laboratory |
| Report Version | 1.0 |

## 1. Executive Summary

A security assessment of the Mediroza practice environment
was undertaken as part of Week 4 of the Networkwalks
Cybersecurity Internship.

The assessment consisted of three milestones covering
web application reconnaissance, document security and
confidential information exposure.

The observations indicate areas requiring security review,
particularly authentication, document protection,
backup management and confidential information access controls.

## 2. Assessment Scope

The assessment covered:

- Publicly observable infrastructure.
- Web application technologies.
- Authentication and authorization controls.
- Protected laboratory documents.
- Historical application backups.
- Confidential organizational information.

The assessment was conducted within the provided
educational practice environment.

## 3. Assessment Methodology

The assessment followed three principal phases.

| Phase | Assessment Area |
|---|---|
| Phase 1 | Infrastructure and application reconnaissance |
| Phase 2 | Document protection assessment |
| Phase 3 | Information exposure assessment |

## 4. Milestone 1 – Reconnaissance

### Objective

To establish an understanding of the publicly observable
infrastructure, application technologies and security controls.

### Assessment Observations

Reconnaissance activities provided information concerning
the application's domain, DNS infrastructure, web technologies
and HTTP response behavior.

The information collected supported the subsequent
evaluation of application security controls.

### Supporting Evidence

#### Domain Registration

![WHOIS](../screenshots/M1/1_Whois_MH.png)

#### Application Technologies

![WhatWeb](../screenshots/M1/2_Whatweb_MH.png)

#### DNS Infrastructure

![Nslookup](../screenshots/M1/3_Nslookup_MH.png)

#### HTTP Responses

![cURL](../screenshots/M1/4_Curl_MH.png)

#### Firewall Identification

![Wafw00f](../screenshots/M1/5_Wafw00f_MH.png)

#### DNS Reconnaissance

![DNSRecon](../screenshots/M1/6_DNSrecon_MH.png)

[Additional Milestone 1 Evidence](../screenshots/M1/)

## 5. Milestone 2 – Document Security

### Objective

To assess the effectiveness of document protection
mechanisms used for laboratory reports.

### Assessment Observations

Three protected laboratory documents were included in
the assessment.

The evaluation demonstrated the importance of effective
password management, encryption and application-level
access restrictions.

Additional troubleshooting was required during the
assessment of the third document.

### Supporting Evidence

[Milestone 2 Evidence](../screenshots/M2/)

### Potential Impact

Inadequate document protection could expose confidential
medical information to unauthorized individuals.

## 6. Milestone 3 – Information Exposure

### Objective

To evaluate the protection of historical application
resources and confidential organizational information.

### Assessment Observations

The assessment identified concerns regarding the
protection of historical backups and confidential
organizational records.

These observations demonstrate the importance of
maintaining appropriate security controls throughout
the information lifecycle.

### Supporting Evidence

[Milestone 3 Evidence](../screenshots/M3/)

### Potential Impact

Inadequately protected backup resources and organizational
records could result in confidential information disclosure,
privacy violations and financial or reputational damage.

## 7. Findings and Remediation

### F-01 – Authentication and Authorization

**Potential Impact**

Unauthorized access to restricted application resources.

**Recommendation**

Implement robust authentication, enforce server-side
authorization, apply rate limiting and monitor unusual
authentication activity.

### F-02 – Document Protection

**Potential Impact**

Unauthorized disclosure of confidential laboratory documents.

**Recommendation**

Implement strong encryption, effective password management
and centralized document access controls.

### F-03 – Backup Security

**Potential Impact**

Exposure of historical application resources and
confidential information.

**Recommendation**

Restrict access to backup resources, secure backup storage
and periodically review backup configurations.

### F-04 – Confidential Information Protection

**Potential Impact**

Unauthorized disclosure of employee, financial and
organizational information.

**Recommendation**

Implement information classification, least-privilege
access controls and periodic access reviews.

## 8. Remediation Priorities

| Priority | Security Area | Recommended Action |
|---|---|---|
| 1 | Access control | Review authentication and authorization |
| 2 | Information protection | Strengthen confidential data access restrictions |
| 3 | Backup security | Review backup storage and accessibility |
| 4 | Document protection | Strengthen encryption and password management |
| 5 | Monitoring | Improve security event logging and monitoring |

Priorities are provisional and should be validated
through a formal risk assessment.

## 9. Assessment Limitations

The assessment was conducted within the scope of an
educational practice environment.

Observations are based on the available assessment
evidence. Formal severity ratings require further
validation of the affected controls and potential impact.

## 10. Conclusion

The assessment provided practical insight into the
security implications of authentication controls,
document protection and confidential information exposure.

Addressing the identified security concerns would
strengthen the application's overall security posture
and reduce the potential for unauthorized information
disclosure.

---

[Return to Project Overview](../README.md)
