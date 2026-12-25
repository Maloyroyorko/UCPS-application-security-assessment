# UCPS v3 | Web Application & API Security Assessment

**Assessment and report by [Maloy Roy Orko](https://github.com/Maloyroyorko) · Web Security Insights**

The **Universal Cloud Print System (UCPS)** connects students with campus print shops. Students can submit documents remotely, while shop operators manage print queues. In a system shared by many people, the application must keep each person’s data private and limit what others can do with it.

I conducted an authorized **Vulnerability Assessment and Penetration Test (VAPT)** of the UCPS v3 web application and API. The assessment documented **six findings**. Five concerned object-level authorization, and one concerned the storage of sensitive information.

**[Read the three-page assessment summary (PDF)](report/UCPS-v3-VAPT-Summary-v1.3.pdf)** · [Scope](#scope) · [Methodology](#methodology) · [Vulnerability matrix](#vulnerability-matrix) · [Report contents](#report-contents)

---

## Assessment overview

| Item | Details |
| --- | --- |
| Application | Universal Cloud Print System v3 |
| Assessment type | Authorized web application and API VAPT |
| Approach | Dynamic Application Security Testing (DAST) and manual review |
| Evidence date | 22 December 2026 |
| Report version | 1.3 |
| Reported findings | 6 across 2 categories |
| Retest status | Pending when version 1.3 was issued |
| Disclosure | Public summary with restricted technical evidence |

## Objectives

The assessment focused on three questions.

* Does the application consistently enforce a person’s permissions for each protected record?
* Does the application retain sensitive information beyond what its features require?
* What could each reported weakness mean for the confidentiality, integrity and availability of user data?

## Scope

| In scope | Outside this assessment |
| --- | --- |
| Web application behavior | Desktop printing client |
| API access controls | Physical printers and printer nodes |
| Handling and retention of sensitive information | Hosting and network infrastructure |

The findings describe the behavior documented during the assessment. They do not establish the security of every UCPS component or the current state of later releases.

---

## Methodology

### Assessment phases

1. **Define expected behavior.** I outlined which actions each user should be permitted to perform and what information the application should retain.
2. **Review observed behavior.** I compared application responses with visible outcomes in the interface. A success message alone does not establish that a change persisted.
3. **Review automated alerts.** I compared scanner observations with the supporting records and grouped related alerts under the same finding.
4. **Assess impact.** I distinguished outcomes supported by evidence from potential consequences and recorded what remained uncertain.
5. **Document remediation.** I assigned corrective priorities and defined the evidence needed to close each finding after retesting.

### Tools used

| Tool | Role in the assessment |
| --- | --- |
| Burp Suite Professional | Manual review of HTTP requests and responses |
| ZAP by Checkmarx | Automated alerts and supporting observations |
| Web browsers | Review of visible application behavior and outcomes |

---

## Vulnerability matrix

| Vulnerability category | Reported findings | Share of findings |
| --- | ---: | ---: |
| Broken Access Control — IDOR / BOLA | 5 | 83.3% |
| Insecure Storage of Sensitive Information | 1 | 16.7% |
| **Total** | **6** | **100%** |

The percentages show how the six findings are distributed. They do not measure severity, affected users or the number of records involved.

### Broken Access Control

Five findings concerned whether a user had permission to act on a particular record. **Insecure Direct Object Reference (IDOR)** describes the reported pattern. **Broken Object Level Authorization (BOLA)** is the corresponding API security category. The matrix counts these five findings once.

The distinction between authentication and authorization matters here. Signing in establishes a user’s identity. The application must also decide whether that person may perform the requested action on the selected record.

### Insecure Storage of Sensitive Information

One finding concerned the retention of private information. The evidence established that the application stored sensitive data. It did not establish that another person obtained the data.

### Potential impact

| Security property | Potential consequence |
| --- | --- |
| Confidentiality | Private information becomes visible to someone without permission. |
| Integrity | Someone changes protected information without authorization. |
| Availability | A legitimate user loses access to information they need. |

Information disclosure is a potential consequence across both categories. It is included in the impact analysis and does not add a seventh finding.

### Risk and retesting

The confidential report records remediation priorities separately from scanner ratings. Version 1.3 leaves CVSS scores unassigned because the evidence did not establish every access prerequisite or the full extent of exposure. Retesting was pending at the time of reporting.

---

## Remediation priorities

* Apply a consistent authorization policy to every protected action and record.
* Limit retained information to what the application needs and remove sensitive data when its purpose ends.
* Require evidence that authorized use still works and that denied actions leave protected data unchanged.
* Record the reviewed release, outcome and reviewer before closing each finding.

## Report contents

The [three-page PDF summary](report/UCPS-v3-VAPT-Summary-v1.3.pdf) accompanies this README.

| Page | Section | Contents |
| ---: | --- | --- |
| 1 | Cover | Project, assessor, evidence date and report version |
| 2 | Executive summary | Key outcomes, scope, methodology and assessment limits |
| 3 | Vulnerability matrix | Categories, counts and interpretation |

## Confidentiality

This repository presents an overview of the assessment. The full report, affected locations, technical evidence and individual remediation records remain restricted to authorized reviewers.

---

## Author

**Credit to [Maloy Roy Orko](https://github.com/Maloyroyorko)**  
Security Researcher / Penetration Tester  
Web Security Insights
