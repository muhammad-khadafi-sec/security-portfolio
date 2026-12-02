# TryHackMe | SQHell

**Difficulty:** Medium  
**Category:** Web / SQL Injection / Authentication Bypass / Blind SQL Injection / UNION-Based SQL Injection

## Overview

SQHell is a TryHackMe web challenge that demonstrates how SQL injection can affect different application functionalities, including authentication, post retrieval, username availability checks, HTTP header processing, and user-detail pages.

The assessment began with application exploration and authentication testing. Subsequent objectives required distinguishing between visible query results, Boolean indicators, and response timing. The final objective involved a UNION-based injection whose result appeared to influence a subsequent database operation.

Five independent SQL injection objectives were completed (5/5 flags).

> **Lab scope:** TryHackMe SQHell challenge environment only. Flags and sensitive values are omitted or redacted where applicable.

---

## 1. Initial Web Reconnaissance

I explored the application's available functionality and examined how user-controlled inputs affected its responses. Rather than assuming that every SQL injection would produce visible database output, I treated each application feature as a separate testing context.

The relevant surfaces were:

| Application functionality | Input surface | Observed behavior |
|---|---|---|
| Login | Username | Authentication bypass |
| Post retrieval | Post-related input | Conditional content visibility |
| Registration | `/registration?username=` | Username availability indicator |
| IP analytics | `X-Forwarded-For` | Response timing differences |
| User details | `/user?id=` | Database-backed content in the response |

The presence of a user-controlled input was treated as a candidate for testing, not proof of a vulnerability.

## 2. SQL Injection Authentication Bypass — Flag 1

The initial objective focused on the login functionality. Testing the username input demonstrated that SQL syntax could influence the authentication operation.

The application allowed authentication to proceed without valid credentials, and the first flag was retrieved.

### Finding

**SQL injection affecting authentication logic.**

Authentication bypass was confirmed; the underlying query implementation was not verified.

```text
Authentication bypass confirmed
Flag 1: THM{<REDACTED>}
```

## 3. Boolean-Based Blind SQL Injection — Flag 5

The next objective involved post retrieval. I compared the application's behavior under logically true and false conditions to determine whether SQL evaluation affected the displayed content.

| SQL condition | Application response |
|---|---|
| TRUE | Posts displayed |
| FALSE | Posts not displayed |

The difference established a Boolean response indicator. Unlike an in-band injection, the relevant database value did not need to appear directly in the page for the application behavior to reveal information about it.

### Database Enumeration

Initial enumeration established that the database name was eight characters long.

The challenge already provided the relevant table and column names, so further database-name enumeration was not required.

### Target Data Length and Extraction

Further testing established that the target flag was 43 characters long. I used Burp Intruder and substring operations to retrieve the unknown characters individually. The known flag format helped distinguish predictable delimiters from the unknown value.

The fifth flag was successfully retrieved.

```text
Flag 5: THM{<REDACTED>}
```

## 4. Inverted Boolean Response Analysis — Flag 3

The registration functionality exposed a username availability check through the following endpoint:

```text
/registration?username=
```

Unlike the previous injection surface, the application returned an inverted Boolean indicator.

| SQL condition | Application response |
|---|---|
| TRUE | false |
| FALSE | true |

I adjusted my interpretation of the returned indicator and accounted for the existing username context during testing. The difference between database evaluation and application-level presentation was essential to correctly interpreting the result.

The target information was then retrieved using character-by-character extraction with Burp Intruder.

```text
Flag 3: THM{<REDACTED>}
```

### Understanding Application-Level Logic

A Boolean response returned by an application does not necessarily represent the underlying SQL condition directly. A username availability check, for example, may report that a username is unavailable when a matching record exists.

This is a possible explanation of the observed inversion, not a verified description of the backend implementation.

## 5. HTTP Header-Based Time-Based Blind SQL Injection — Flag 2

During application exploration, I reviewed the Terms and Conditions and identified a statement indicating that IP addresses were logged for analytics.

This suggested that IP-related information could reach a backend processing operation. I examined the `X-Forwarded-For` header as a potential input surface.

Subsequent testing demonstrated time-based blind SQL injection. Unlike the preceding Boolean-based scenarios, the relevant indicator was response timing rather than visible content or a Boolean field.

I used Burp Intruder to retrieve the target value character by character, completing the second objective.

```text
Flag 2: THM{<REDACTED>}
```

### Important distinction

HTTP headers are user-controllable inputs unless a trusted intermediary establishes and enforces their provenance. Analytics and logging operations must therefore apply the same database-query safety requirements as conventional application inputs.

Response timing also requires careful interpretation: ordinary network latency and server load can affect measurements. A single slow response is not sufficient evidence of a timing-based vulnerability.

## 6. Chained UNION-Based SQL Injection — Flag 4

The final objective involved the user-detail functionality:

```text
/user?id=
```

Initial testing focused on UNION-based behavior and how database-backed values were rendered by the application. The successful response showed query-like text in the User ID field while the target flag appeared in the user's Posts section.

| Response field | Observed result |
|---|---|
| User ID | Query-like text |
| Username | Empty |
| Posts | Existing posts and the target flag |

This behavior was consistent with a chained SQL injection scenario, in which data returned by one operation may be consumed by a subsequent database query.

The flag disclosure was confirmed; the exact server-side query sequence remains unverified.

```text
Flag 4: THM{<REDACTED>}
```

### Important distinction

Data returned by a database query is not automatically safe for use in another query. Query parameterization must be applied at every database operation, including operations that consume previously retrieved values.

## 7. Vulnerabilities and Weaknesses

### Authentication SQL Injection

**Observed evidence:** Manipulation of login input bypassed authentication and retrieved the first flag.

**Root cause:** Observed behavior indicates insufficient separation between authentication input and SQL logic; source implementation was not verified.

**Impact:** Access to protected functionality without valid credentials.

**Remediation:** Parameterize account lookups and enforce secure password verification; test positive and negative authentication cases.

### Boolean-Based Blind SQL Injection

**Observed evidence:** True and false conditions changed post visibility and the registration indicator; both objectives were completed.

**Root cause:** Application responses exposed the result of attacker-influenced database evaluation.

**Impact:** Inference of database-backed information without directly displayed query results.

**Remediation:** Parameterize post and availability queries, validate input types, and apply least-privilege database permissions.

### Time-Based Blind SQL Injection

**Observed evidence:** Testing the IP analytics header exposed a timing indicator and the target flag was retrieved.

**Root cause:** Untrusted header input was able to influence database behavior; exact query construction was not verified.

**Impact:** Inference of database-backed information through response timing.

**Remediation:** Establish trusted proxy boundaries, validate IP formats, and parameterize logging and analytics database operations.

### Chained UNION-Based SQL Injection

**Observed evidence:** Query-like text appeared in the User ID field and the target flag appeared in the Posts section.

**Root cause:** The behavior was consistent with unsafe reuse of query results in a subsequent database operation; the precise sequence was not verified.

**Impact:** Disclosure of database-backed information through application output.

**Remediation:** Parameterize every database operation, including queries that consume previously stored or retrieved data, and test indirect injection scenarios.

## 8. Complete Assessment Path

```text
Application exploration
  ├─ Login → Authentication bypass → Flag 1
  ├─ Post retrieval → Boolean-based blind SQLi → Flag 5
  ├─ Registration → Inverted Boolean indicator → Flag 3
  ├─ IP analytics → Time-based blind SQLi → Flag 2
  └─ User details → UNION-based result analysis → Flag 4

Result: 5/5 independent objectives completed
```

## 9. Key Takeaways

SQHell demonstrates that SQL injection validation depends on the application's observable response channel, including content visibility, inverted Boolean indicators, timing, and database-backed output. The five objectives illustrate why query parameterization must be applied consistently across authentication, data retrieval, analytics, and subsequent database operations.
