# Bloxhouse Store - Digital Top-up Platform

## Assessment Information

| Field | Value |
|---|---|
| Assessment period | June 2026 |
| Assessment type | White-box penetration testing |
| Target | store.bloxhouse.id |
| Assessor | Muhammad Khadafi |
| Publication | Client-authorized sanitized portfolio |

## Assessment Report

[View sanitized assessment report (PDF)](./Bloxhouse_Store_Security_Assessment.pdf)

## Scope

- Web application and APIs
- Public invoice verification
- Invoice generation and payment workflows
- Sensitive customer information
- Authorization and business logic
- Replay protection and service availability

## Testing Activities

- Independent manual web and API penetration testing
- Invoice-reference manipulation and access-control validation
- Invoice-generation request replay testing
- Data-exposure and service-availability impact validation
- Technical reporting, developer consultation and PII-remediation retesting

## Findings Summary

| ID | Finding | Business risk | CVSS 4.0 | Retest status |
|---|---|---|---|---|
| F-01 | Resource Exhaustion Through Invoice Request Replay | Critical | 8.7 (High) | Retest not confirmed |
| F-02 | Sensitive Information Exposure Through Predictable Invoice References | High | 8.7 (High) | PII mitigation verified |

## Technical Findings

### F-01 - Resource Exhaustion Through Invoice Request Replay

**Observed evidence**

- Repeated invoice-generation requests were accepted and forwarded to the payment gateway.
- Gateway protection was triggered; invoice generation was then unavailable in the tested workflow.

**Impact**

- Disruption of invoice-generation availability and creation of repeated invoice records.

**Remediation**

- Apply rate limiting, transaction-state checks and idempotency or replay protection to invoice generation.

**Retest**

- No verified remediation result available.

**CVSS 4.0 vector:** CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:L/VA:H/SC:N/SI:N/SA:N

### F-02 - Sensitive Information Exposure Through Predictable Invoice References

**Observed evidence**

- Predictable invoice references could retrieve records belonging to other customers.
- The public API returned customer names, email addresses, phone numbers and transaction amounts.

**Impact**

- Unauthorized disclosure of customer PII and transaction information.

**Remediation**

- Remove unnecessary PII from public API responses and mask sensitive fields in the user interface.
- Reduce the risk of invoice enumeration with unpredictable references or appropriate verification controls.

**Retest**

- Customer PII removed from API responses; sensitive information masked in the UI.
- Enumeration prevention was not verified as fully remediated.

**CVSS 4.0 vector:** CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N

## Controls Tested

- Direct payment bypass: not demonstrated
- Direct payment amount manipulation: not demonstrated
- XSS, SQL injection and HTML injection scenarios: no finding in tested cases
