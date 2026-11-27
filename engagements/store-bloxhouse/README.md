# 🛒 Store Bloxhouse

## Overview

Performed a white-box application security assessment against **store.bloxhouse.id**, focusing on invoice generation, payment workflows, API exposure, authorization controls, and business logic implementation.

The engagement assessed risks to customer data confidentiality and transaction processing availability. The authorized sanitized assessment report documents two confirmed findings: sensitive data exposure through predictable invoice references and disruption of invoice generation following unrestricted request replay.

---

## Assessment Information

| Category | Value |
|----------|-------|
| Assessment Type | White-box |
| Target | store.bloxhouse.id |
| Assessment Period | June 2026 |
| Primary Focus | Application Security |

---

## Scope

- Invoice Generation
- Invoice Verification
- Payment Processing
- API Security
- Authorization Controls
- Business Logic
- Input Validation
- Abuse Prevention

---

## Assessment Activities

- Manual Web Application Security Testing
- API Security Assessment
- Authorization Testing
- Parameter Manipulation
- Business Logic Validation
- Replay Testing
- Input Validation Review
- Attack Surface Analysis

---

## Findings Summary

| Finding | Severity |
|---------|----------|
| Sensitive Information Exposure Through Predictable Invoice References | High (business risk); CVSS 4.0: 8.7 High | Customer PII exposure mitigated; verified by retest |
| Resource Exhaustion Through Unrestricted Invoice Request Replay | Critical (business risk); CVSS 4.0: 8.7 High | Remediation status not yet documented |

---

**Assessment evidence:** The public sanitized report documents the two findings above. Following remediation, the customer PII fields were removed from the invoice API response and masked in the user interface, as verified by follow-up testing. This does **not** establish that invoice reference enumeration was fully prevented. The replay issue's remediation status is not stated here.

**Scope of this summary:** An earlier repository version also listed a public API documentation exposure observation. It is not included in the two verified findings above because it is not documented in the available sanitized assessment report; it should be assessed separately before being presented as a confirmed finding.

---

## Security Controls Successfully Validated

The following controls were evaluated and no exploitable issues were identified during the assessment:

- Payment Bypass Protection
- Payment Amount Validation
- SQL Injection Protection
- Cross-Site Scripting (XSS) Protection
- Input Validation Controls

---

## Technologies

- Burp Suite
- Manual Security Testing
- HTTP Request Manipulation
- OWASP WSTG
- OWASP API Security Top 10

---

## Deliverables

- Executive Summary
- Technical Findings
- Risk Assessment
- Proof of Concept (PoC)
- Remediation Recommendations

---

## Key Takeaways

This engagement demonstrated practical experience in assessing confidentiality risks in public invoice lookup workflows, validating replay-related availability impact, and providing targeted remediation guidance and follow-up verification for customer-data exposure.

---

## Disclosure

The original assessment report contains confidential implementation details.

Only high-level engagement information is presented in this repository. Sensitive information, customer data, proof-of-concept details, and internal implementation specifics have been removed.