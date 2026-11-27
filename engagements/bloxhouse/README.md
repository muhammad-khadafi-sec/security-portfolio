# Bloxhouse.id - Roblox Top-up Platform

## Assessment Information

| Field | Value |
|---|---|
| Assessment period | March 2026 |
| Assessment type | White-box penetration testing |
| Target | bloxhouse.id |
| Assessor | Muhammad Khadafi |
| Publication | Client-authorized sanitized portfolio |

## Assessment Report

[View sanitized assessment report (PDF)](./Bloxhouse_Roblox_Security_Assessment.pdf)

## Scope

- Web application and APIs
- Invoice generation
- Payment and checkout workflows
- Price and input validation
- Transaction business logic

## Testing Activities

- Independent manual assessment of payment and invoice workflows
- API request interception and parameter manipulation
- Controlled invoice pricing tests, including an IDR 1 value
- Main payment-flow bypass and amount-manipulation tests
- Technical reporting, developer consultation and follow-up retesting

## Findings Summary

| ID | Finding | Business risk | CVSS 4.0 | Retest status |
|---|---|---|---|---|
| F-01 | Improper Server-Side Price Validation in Invoice Generation | High | 6.9 (Medium) | Verified fixed |

## Technical Findings

### F-01 - Improper Server-Side Price Validation in Invoice Generation

**Observed evidence**

- Client-controlled invoice pricing was accepted without recalculation against trusted item prices.
- A controlled IDR 1 pricing test demonstrated manipulated invoice-value acceptance.

**Impact**

- Incorrect invoice pricing and transaction-record integrity risk.
- A completed payment bypass was not demonstrated.

**Remediation**

- Recalculate invoice totals from trusted server-side product prices and reject inconsistent client values.

**Retest**

- Manipulated invoice pricing rejected after remediation.

**CVSS 4.0 vector:** CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:L/VA:N/SC:N/SI:N/SA:N

## Controls Tested

- Direct payment bypass: not demonstrated
- Direct payment amount manipulation: not demonstrated
- XSS, SQL injection and HTML injection scenarios: no finding in tested cases
