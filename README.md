# UCPS v3 VAPT & DAST Project Completed by Maloy Roy Orko

**Universal Cloud Print System (UCPS) v3**  
Web Application & API Security Assessment

[View the three-page assessment summary (PDF)](report/UCPS-v3-VAPT-Summary-v1.3.pdf)

> [!NOTE]
> The full assessment is confidential. This summary shares vulnerability categories and aggregate counts only. Technical evidence and affected locations remain private.

---

## Overview

I conducted an authorized Vulnerability Assessment and Penetration Test (VAPT) of UCPS v3. The assessment documented **six findings** across two areas of web and API security. Five concerned object-level authorization, and one concerned sensitive data storage.

| Assessment detail | Summary |
| --- | --- |
| Project | Universal Cloud Print System v3 |
| Assessment approach | Dynamic Application Security Testing (DAST) and manual review |
| Evidence date | 22 December 2026 |
| Report version | 1.3 |
| Retest status at reporting | Pending |

---

## Objectives

* Assess whether access to protected data follows the intended permissions.
* Review how the application handles sensitive information.
* Document potential impacts and recommend corrective action.

## Scope

The assessment covered the web application and API. The desktop client, printer infrastructure and hosting environment were outside the review.

---

## Methodology

### Testing Phases

1. Reviewed application behavior and recorded supporting evidence.
2. Compared manual observations with automated alerts.
3. Grouped related observations by security control and potential impact.
4. Documented remediation priorities and criteria for closing each finding.

---

# Vulnerability Matrix

| Vulnerability type | Reported findings |
| --- | ---: |
| Broken Access Control — Insecure Direct Object Reference (IDOR), also known as Broken Object Level Authorization (BOLA) | 5 |
| Insecure Storage of Sensitive Information | 1 |
| **Total** | **6** |

### Key Vulnerability Categories

* **Broken Access Control** — The reported issues concern whether a person has permission to act on a particular record.
* **Sensitive Data Storage** — The reported issue concerns the retention of private information.

Information disclosure is a potential impact of these weaknesses. The matrix counts each finding once.

---

## Tools Used

* Burp Suite Professional
* ZAP by Checkmarx
* Web browsers for manual review

---

# Repository Structure

| File | Contents |
| --- | --- |
| [README.md](README.md) | Assessment overview, scope, methodology and vulnerability categories |
| [report/UCPS-v3-VAPT-Summary-v1.3.pdf](report/UCPS-v3-VAPT-Summary-v1.3.pdf) | Three-page PDF with the cover, executive summary and vulnerability matrix |

## Confidentiality

The full report, technical evidence and remediation records are restricted to authorized reviewers.

---

## Author

**[Maloy Roy Orko](https://github.com/Maloyroyorko)**  
Security Researcher / Penetration Tester  
Web Security Insights
