# Automated Parking Management Platform

## Assessment Information

| Field | Value |
|---|---|
| Assessment period | October 2026 |
| Assessment type | Grey-box penetration testing |
| Target | Automated parking management platform (anonymized) |
| Assessor | Muhammad Khadafi |
| Publication | Client-authorized sanitized portfolio |

## Assessment Report

[View sanitized assessment report (PDF)](./Automated_Parking_Security_Assessment.pdf)

## Scope

- Web application and REST APIs
- WebSocket administrative APIs
- Authentication and authorization
- Parking reports and data access
- Tariff business logic
- Login abuse prevention

## Testing Activities

- Independent, end-to-end manual assessment using application access and administrative credentials
- Request manipulation and WebSocket authorization testing
- Business-logic, report-access and login-throttling validation
- Technical reporting, developer consultation and follow-up retesting

## Findings Summary

| ID | Finding | Business risk | CVSS 4.0 | Retest status |
|---|---|---|---|---|
| F-01 | Unauthenticated Administrative WebSocket Operations | Critical | 8.7 (High) | Verified fixed |
| F-02 | Unauthenticated Parking Report Export | Critical | 8.7 (High) | Verified fixed |
| F-03 | Negative Tariff Values Accepted and Persisted | Critical | 6.9 (Medium) | Verified fixed |
| F-04 | Insufficient Login Rate Limiting | Informational | 0.0 (None) | Verified fixed |

## Technical Findings

### F-01 - Unauthenticated Administrative WebSocket Operations

**Observed evidence**

- Administrative CRUD actions accepted with an invalid token over a WebSocket API.
- Affected functions included payment methods, members and tariffs.

**Impact**

- Unauthorized modification of administrative configuration and business records.

**Remediation**

- Enforce server-side authentication, token validation and action-level authorization on WebSocket operations.

**Retest**

- All affected test scenarios verified after remediation.

**CVSS 4.0 vector:** CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N

### F-02 - Unauthenticated Parking Report Export

**Observed evidence**

- PDF and Excel operational reports could be exported without a valid authenticated session.

**Impact**

- Unauthorized access to confidential operational reports.

**Remediation**

- Require server-side authentication and authorization for report exports and generated files.

**Retest**

- Unauthenticated export access no longer succeeded in tested scenarios.

**CVSS 4.0 vector:** CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N

### F-03 - Negative Tariff Values Accepted and Persisted

**Observed evidence**

- Negative values were accepted and persisted in multiple tariff configuration fields.

**Impact**

- Invalid tariff configuration.
- Effect on final billing was not established during the assessment.

**Remediation**

- Apply server-side range and business-rule validation to tariff inputs.

**Retest**

- Negative tariff inputs rejected in tested scenarios after remediation.

**CVSS 4.0 vector:** CVSS:4.0/AV:N/AC:L/AT:N/PR:H/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N

### F-04 - Insufficient Login Rate Limiting

**Observed evidence**

- Repeated failed login attempts, including controlled concurrency tests, received authentication failures without observed throttling.

**Impact**

- Increased exposure to automated password guessing.
- No account compromise or availability impact was demonstrated.

**Remediation**

- Implement appropriate rate limiting and progressive controls for authentication attempts.

**Retest**

- Authentication throttling remediation verified in follow-up testing.

**CVSS 4.0 vector:** CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:N/SC:N/SI:N/SA:N

## Controls Tested

- XSS, SQL injection and HTML injection scenarios: no finding in tested cases
- Resource-exhaustion scenarios: no confirmed service-impact finding
