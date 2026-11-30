# Penetration Testing Report
## Mediroza Security Assessment

### Document Control

| Item | Details |
|---|---|
| Assessed Organization | Mediroza |
| Pentester | Tashayna McIntosh |
| Programme | Networkwalks Cybersecurity Internship |
| Batch | B084 |
| Assessment Type | Black-Box Web Application Penetration Testing |
| Assessment Period | November 2026 |
| Report Version | 1.0 |
| Classification | Educational Practice Assessment |

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Assessment Objectives](#2-assessment-objectives)
3. [Assessment Scope](#3-assessment-scope)
4. [Assessment Methodology](#4-assessment-methodology)
5. [Risk Classification](#5-risk-classification)
6. [Summary of Findings](#6-summary-of-findings)
7. [Detailed Security Findings](#7-detailed-security-findings)
8. [Remediation Plan](#8-remediation-plan)
9. [Assessment Limitations](#9-assessment-limitations)
10. [Conclusion](#10-conclusion)
11. [Appendix – Supporting Evidence](#11-appendix--supporting-evidence)

---

## 1. Executive Summary

A black-box security assessment of the Mediroza practice environment
was conducted as part of Week 4 of the Networkwalks Cybersecurity
Internship.

The assessment evaluated the security posture of the simulated
healthcare organization across three milestones, covering
infrastructure reconnaissance, application access controls,
document protection and confidential information exposure.

The assessment evidence indicates security concerns associated
with authentication, password-protected documents, historical
backups and confidential organizational information.

In a production healthcare environment, weaknesses in these
areas could result in unauthorized access, confidential data
disclosure, privacy violations, regulatory consequences and
reputational damage.

Corrective measures should prioritize access control, secure
document management and protection of confidential information.

## 2. Assessment Objectives

The primary objectives of the assessment were to:

- Evaluate the organization's externally observable security posture.
- Identify application technologies and infrastructure characteristics.
- Assess authentication and authorization controls.
- Evaluate the effectiveness of document protection mechanisms.
- Review the security of historical backup resources.
- Assess potential exposure of confidential organizational information.
- Provide actionable remediation recommendations.

## 3. Assessment Scope

### 3.1 In-Scope Assessment Areas

| Component | Assessment Area |
|---|---|
| Web application | Application security controls |
| External infrastructure | Publicly observable information |
| Patient portal | Authentication and authorization |
| Laboratory reports | Document confidentiality and protection |
| Historical backups | Backup security |
| Organizational records | Confidential information protection |

### 3.2 Assessment Approach

The assessment followed a black-box approach, using the
information and resources available within the authorized
practice environment.

## 4. Assessment Methodology

The assessment was organized into three milestones.

### 4.1 Milestone 1 – Reconnaissance

This phase focused on understanding the application's externally
observable infrastructure, technologies and security posture.

The information collected provided context for evaluating the
application's access controls and information protection mechanisms.

Supporting evidence is available in the repository's
[Milestone 1 evidence directory](../screenshots/M1/).

### 4.2 Milestone 2 – Document Security Assessment

This phase evaluated the protection mechanisms associated with
three laboratory report documents.

The assessment demonstrated the importance of effective document
encryption, password management and supplementary access controls.

Supporting evidence is available in the
[Milestone 2 evidence directory](../screenshots/M2/).

### 4.3 Milestone 3 – Information Exposure Assessment

This phase examined security concerns associated with historical
application backups and confidential organizational information.

The assessment highlighted the importance of applying security
controls throughout the information lifecycle.

Supporting evidence is available in the
[Milestone 3 evidence directory](../screenshots/M3/).

## 5. Risk Classification

The following qualitative risk classification framework was
used to assess the potential business impact of identified
security concerns.

| Severity | Description |
|---|---|
| Critical | Potential for widespread system compromise or substantial business impact |
| High | Potential for significant unauthorized access or confidential information disclosure |
| Medium | Security weakness with moderate potential impact |
| Low | Limited security impact or a weakness requiring additional conditions |
| Informational | Security observation or improvement opportunity |

Risk ratings presented in this report are provisional qualitative
assessments based on the available evidence and potential impact.

## 6. Summary of Findings

| ID | Finding | Provisional Severity |
|---|---|---|
| F-01 | Authentication and authorization weaknesses | High |
| F-02 | Insufficient document protection | High |
| F-03 | Inadequate protection of historical backups | High |
| F-04 | Confidential organizational information exposure | High |

### Overall Risk Assessment

**Provisional Overall Risk: High**

The principal areas of concern relate to the protection
of confidential information and the effectiveness of
application access controls.

## 7. Detailed Security Findings

### F-01 – Authentication and Authorization Weaknesses

| Attribute | Details |
|---|---|
| Severity | High – Provisional |
| Affected Component | Patient portal |
| Security Category | Authentication and access control |
| Evidence Reference | Milestone 1 |

#### Description

The assessment raised concerns regarding the effectiveness
of authentication and authorization controls protecting
restricted application resources.

Effective authentication and authorization mechanisms are
essential for ensuring that users can access only the
information and functionality permitted by their assigned
privileges.

#### Potential Business Impact

- Unauthorized access to restricted application resources.
- Confidential patient information disclosure.
- Violation of privacy and confidentiality requirements.
- Reputational damage.

#### Remediation Recommendations

- Enforce server-side authentication and authorization.
- Validate user permissions for every protected resource.
- Implement appropriate authentication rate limiting.
- Apply consistent authentication error responses.
- Monitor suspicious authentication activity.
- Conduct periodic access control reviews.

---

### F-02 – Insufficient Document Protection

| Attribute | Details |
|---|---|
| Severity | High – Provisional |
| Affected Component | Laboratory report documents |
| Security Category | Data protection |
| Evidence Reference | Milestone 2 |

#### Description

The assessment of three protected laboratory reports
identified concerns regarding the effectiveness of
document-level confidentiality mechanisms.

Password-protected documents containing sensitive information
require robust encryption, effective password management and
appropriate application-level access restrictions.

#### Potential Business Impact

- Unauthorized disclosure of confidential medical information.
- Exposure of patient laboratory results.
- Privacy and confidentiality violations.
- Potential legal and reputational consequences.

#### Remediation Recommendations

- Implement strong document encryption.
- Enforce appropriate password complexity requirements.
- Use secure document management platforms.
- Restrict document access to authorized users.
- Maintain document access logs.
- Periodically review document protection configurations.

---

### F-03 – Inadequate Protection of Historical Backups

| Attribute | Details |
|---|---|
| Severity | High – Provisional |
| Affected Component | Historical application backups |
| Security Category | Security configuration and data protection |
| Evidence Reference | Milestone 3 |

#### Description

The assessment identified concerns relating to the
protection of historical application backup resources.

Historical backups may contain sensitive information,
application configurations and organizational records.

These resources require appropriate access restrictions
and secure storage throughout their retention period.

#### Potential Business Impact

- Disclosure of historical organizational information.
- Exposure of application configuration information.
- Increased confidentiality risks.
- Potential compromise of sensitive business records.

#### Remediation Recommendations

- Store backups within appropriately secured environments.
- Restrict backup access to authorized personnel.
- Encrypt sensitive backups.
- Implement backup retention and disposal policies.
- Periodically review backup accessibility.
- Monitor unauthorized backup access attempts.

---

### F-04 – Confidential Organizational Information Exposure

| Attribute | Details |
|---|---|
| Severity | High – Provisional |
| Affected Component | Confidential organizational records |
| Security Category | Sensitive information protection |
| Evidence Reference | Milestone 3 |

#### Description

The assessment identified concerns regarding the protection
of confidential organizational information, including
simulated employee and financial records.

Access to confidential business information should be
restricted according to established data classification
requirements and authorized business responsibilities.

#### Potential Business Impact

- Unauthorized disclosure of employee information.
- Exposure of confidential financial records.
- Privacy and confidentiality violations.
- Competitive disadvantage.
- Financial and reputational damage.

#### Remediation Recommendations

- Establish a formal data classification policy.
- Implement role-based access controls.
- Apply the principle of least privilege.
- Encrypt confidential information.
- Conduct regular access permission reviews.
- Monitor access to sensitive organizational records.

## 8. Remediation Plan

| Priority | Action | Recommended Timeframe |
|---|---|---|
| P1 | Review authentication and authorization controls | 0–7 days |
| P1 | Restrict access to confidential organizational information | 0–7 days |
| P1 | Secure historical backup resources | 0–7 days |
| P2 | Strengthen document encryption and password management | 8–30 days |
| P2 | Improve security logging and monitoring | 8–30 days |
| P3 | Conduct security configuration and access reviews | 31–60 days |
| P3 | Perform post-remediation security validation | 31–60 days |

The proposed timeframes are illustrative and should be
adjusted according to the organization's operational
requirements and validated risk assessment.

### 8.1 Post-Remediation Validation

Following implementation of corrective measures, a
follow-up security assessment should verify that:

- Authentication and authorization controls operate effectively.
- Confidential documents are appropriately protected.
- Historical backups are accessible only to authorized personnel.
- Sensitive organizational records have appropriate access restrictions.
- Security monitoring captures relevant access events.
- Identified security weaknesses have been addressed.

## 9. Assessment Limitations

This assessment was conducted within an authorized
educational practice environment.

The findings and risk classifications are based on the
available assessment evidence and the scope of the project.

Additional validation would be required to establish formal
technical severity scores, affected system configurations
and the full extent of potential business impact.

The assessment represents the security observations
recorded during the assessment period.

## 10. Conclusion

The Mediroza security assessment identified several areas
requiring attention, particularly application access controls,
document security, historical backup protection and
confidential information management.

Implementing the recommended corrective measures would
strengthen the organization's security posture and reduce
the likelihood of unauthorized information disclosure.

Regular security assessments, access reviews and
post-remediation validation should form part of the
organization's ongoing security management programme.

## 11. Appendix – Supporting Evidence

Supporting assessment evidence is maintained within
the repository and organized by project milestone.

| Reference | Description | Evidence |
|---|---|---|
| M1 | Infrastructure and application reconnaissance | [View evidence directory](../screenshots/M1/) |
| M2 | Document security assessment | [View evidence directory](../screenshots/M2/) |
| M3 | Historical backups and information exposure | [View evidence directory](../screenshots/M3/) |

---

## Authorization and Disclaimer

This assessment was conducted exclusively within an
authorized practice environment as part of the Networkwalks
Cybersecurity Internship.

All patient records, employee information and organizational
data associated with this project are fictitious and were
provided for cybersecurity training purposes.

---

**Prepared by:** Tashayna McIntosh  
**Programme:** Networkwalks Cybersecurity Internship  
**Batch:** B084  
**Report Version:** 1.0  

[Return to Repository Overview](../README.md)
