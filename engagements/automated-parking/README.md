# Automated Parking Management Platform

## Engagement Overview

Independently conducted an authorized **grey-box web and API penetration test** of an automated parking management platform in **October 2026**. The assessment used application access and administrative credentials to map and test relevant workflows. It did not rely on source-code access.

This public case study omits the client's identity, production endpoints, customer information, credentials, and sensitive operational details.

## Scope

- Web application and API workflows
- WebSocket API behavior
- Administrative authorization and access controls
- Authentication and login-abuse prevention
- Sensitive operational report exports
- Parking tariff input validation and business logic

## Verified Findings

| Finding | Assessment evidence | Follow-up status |
|---|---|---|
| Administrative WebSocket access-control weakness | Administrative create, modify, and delete actions were accepted without a valid authorization token | Remediation verified by retest |
| Unauthenticated report export | Confidential operational reports were retrievable without an authenticated session | Remediation verified by retest |
| Improper tariff input validation | Negative values could be accepted and persisted in tariff configuration | Remediation verified by retest |
| Insufficient login throttling | Repeated failed authentication attempts were accepted without observed throttling in the tested scenarios | Remediation verified by retest |

The assessment **did not establish a specific downstream negative-billing outcome, account compromise, or service-exhaustion impact**. These limits are preserved in the assessment report.

## Assessment Workflow

1. Map the application, administrative workflows, and API behavior.
2. Manually test authentication, authorization, WebSocket operations, and business rules.
3. Reproduce the findings with controlled proofs of concept and assess observed business impact.
4. Prepare technical reporting and practical remediation recommendations.
5. Discuss the results directly with the client technical team.
6. Retest all four findings after corrective changes and verify remediation in the tested scenarios.

## Key Takeaways

The engagement demonstrates hands-on WebSocket authorization testing, sensitive-data exposure assessment, business-logic validation, security reporting, developer collaboration, and **end-to-end remediation verification**.

## Disclosure

The client authorized publication of a sanitized assessment portfolio. This GitHub summary intentionally contains only high-level information. No credentials, customer data, internal endpoints, or unsanitized exploit artifacts are included.
