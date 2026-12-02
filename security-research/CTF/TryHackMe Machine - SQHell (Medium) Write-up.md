# TryHackMe | SQHell

**Difficulty:** Medium  
**Category:** Web / SQL Injection / Authentication Bypass / Blind SQL Injection / UNION-Based SQL Injection  
**Platform:** [TryHackMe — SQHell](https://tryhackme.com/room/sqhell)  
**Completed:** 2 December 2026  
**Completion:** 5/5 flags

## Overview

SQHell is a TryHackMe web challenge that demonstrates how SQL injection can affect different application functionalities, including authentication, post retrieval, username availability checks, HTTP header processing, and user-detail pages.

The assessment began with application exploration and authentication testing. Subsequent objectives required distinguishing between visible query results, Boolean indicators, and response timing. The final objective involved a UNION-based injection whose result appeared to influence a subsequent database operation.

The main assessment path was:

~~~text
Web Application Exploration
        ↓
Input Surface Identification
        ↓
Authentication Bypass
        ↓
Boolean-Based Response Analysis
        ↓
Inverted Boolean Response Analysis
        ↓
HTTP Header and Timing Analysis
        ↓
UNION-Based Result Analysis
        ↓
Five Flags Retrieved
~~~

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

The observed result established an authentication bypass. The precise server-side authentication query was not inspected, so its internal construction is not presented as a verified fact.

~~~text
Authentication bypass confirmed
Flag 1: THM{<REDACTED>}
~~~

## 3. Boolean-Based Blind SQL Injection — Flag 5

The next objective involved post retrieval. I compared the application's behavior under logically true and false conditions to determine whether SQL evaluation affected the displayed content.

| SQL condition | Application response |
|---|---|
| TRUE | Posts displayed |
| FALSE | Posts not displayed |

The difference established a Boolean response indicator. Unlike an in-band injection, the relevant database value did not need to appear directly in the page for the application behavior to reveal information about it.

### Database Enumeration

Initial enumeration established that the database name was eight characters long.

However, the challenge had already provided the relevant table and column names. Determining the database-name length was therefore unnecessary for this particular objective.

### Target Data Length and Extraction

Further testing established that the target flag was 43 characters long. I used Burp Intruder and substring operations to retrieve the unknown characters individually. The known flag format helped distinguish predictable delimiters from the unknown value.

The fifth flag was successfully retrieved.

~~~text
Flag 5: THM{<REDACTED>}
~~~

### Important distinction

**Database enumeration is not an objective by itself.**

The amount of enumeration required depends on the information already available and the intended assessment outcome. Unnecessary enumeration increases testing time without necessarily improving the result.

## 4. Inverted Boolean Response Analysis — Flag 3

The registration functionality exposed a username availability check through the following endpoint:

~~~text
/registration?username=
~~~

Unlike the previous injection surface, the application returned an inverted Boolean indicator.

| SQL condition | Application response |
|---|---|
| TRUE | false |
| FALSE | true |

I adjusted my interpretation of the returned indicator and accounted for the existing username context during testing. The difference between database evaluation and application-level presentation was essential to correctly interpreting the result.

The target information was then retrieved using character-by-character extraction with Burp Intruder.

~~~text
Flag 3: THM{<REDACTED>}
~~~

### Understanding Application-Level Logic

A Boolean response returned by an application does not necessarily represent the underlying SQL condition directly. A username availability check, for example, may report that a username is unavailable when a matching record exists.

This is a possible explanation of the observed inversion, not a verified description of the backend implementation.

## 5. HTTP Header-Based Time-Based Blind SQL Injection — Flag 2

During application exploration, I reviewed the Terms and Conditions and identified a statement indicating that IP addresses were logged for analytics.

This suggested that IP-related information could reach a backend processing operation. I examined the `X-Forwarded-For` header as a potential input surface.

Subsequent testing demonstrated time-based blind SQL injection. Unlike the preceding Boolean-based scenarios, the relevant indicator was response timing rather than visible content or a Boolean field.

I used Burp Intruder to retrieve the target value character by character, completing the second objective.

~~~text
Flag 2: THM{<REDACTED>}
~~~

### Important distinction

HTTP headers are user-controllable inputs unless a trusted intermediary establishes and enforces their provenance. Analytics and logging operations must therefore apply the same database-query safety requirements as conventional application inputs.

Response timing also requires careful interpretation: ordinary network latency and server load can affect measurements. A single slow response is not sufficient evidence of a timing-based vulnerability.

### Evidence — Flags 2 and 3

The assessment screenshots record the retrieved values for both blind SQL injection objectives. The actual flag values are omitted from public disclosure. The screenshots establish the recorded results rather than the complete request and response history.

## 6. Chained UNION-Based SQL Injection — Flag 4

The final objective involved the user-detail functionality:

~~~text
/user?id=
~~~

Initial testing focused on UNION-based behavior and how database-backed values were rendered by the application. The successful response showed query-like text in the User ID field while the target flag appeared in the user's Posts section.

| Response field | Observed result |
|---|---|
| User ID | Query-like text |
| Username | Empty |
| Posts | Existing posts and the target flag |

This behavior was consistent with a chained SQL injection scenario, in which data returned by one operation may be consumed by a subsequent database query.

The exact server-side query sequence was not inspected. The confirmed observation is the disclosure of the target flag in the Posts section, rather than a verified reconstruction of the application's source code.

~~~text
Flag 4: THM{<REDACTED>}
~~~

### Important distinction

Data returned by a database query is not automatically safe for use in another query. Query parameterization must be applied at every database operation, including operations that consume previously retrieved values.

## 7. Vulnerabilities and Weaknesses

### Authentication SQL Injection

**Observed evidence:** Manipulation of the login input resulted in successful authentication bypass and retrieval of the first flag.

**Impact:** Access to authentication-protected functionality without valid credentials.

### Boolean-Based Blind SQL Injection

**Observed evidence:** True and false conditions affected post visibility and the username-checking indicator. The corresponding challenge values were retrieved.

**Impact:** Database-backed information can be inferred even when query results are not directly displayed.

### Time-Based Blind SQL Injection

**Observed evidence:** Testing of the IP analytics header produced a timing-based indicator, and the corresponding challenge value was retrieved.

**Impact:** Database-backed information can be inferred through application response timing.

### Chained UNION-Based SQL Injection

**Observed evidence:** The user-detail response displayed query-like text in the User ID field and the challenge value in the Posts section.

**Impact:** Disclosure of database-backed information through application output. The observed behavior also indicates a possible unsafe reuse of data between database operations.

## 8. Root Cause and Trust Boundaries

The assessment demonstrated several distinct input boundaries that require consistent database-query protection.

### Authentication Boundary

Login inputs must remain data and must not alter the logic of authentication queries.

### Application-to-Database Boundary

Post retrieval and username availability checks should use parameterized queries regardless of whether their responses contain full records or simple Boolean indicators.

### HTTP Header Boundary

Client-controlled header values must not be treated as trusted SQL fragments when processed by analytics or logging components.

### Database Result Reuse Boundary

Values retrieved from database operations must be handled as data when used by subsequent operations. A value's presence in the database does not establish its safety.

The observed behavior is consistent with insufficient separation between SQL instructions and data. Exact implementation-level root causes would require source-code inspection.

## 9. Defensive Recommendations

### Secure Database Access

- Use prepared statements and parameterized queries across all database operations.
- Avoid building SQL statements through concatenation of user-controlled values.
- Apply explicit type validation to numeric identifiers.
- Limit database account permissions to the operations required by the application.

### Protect Authentication and Availability Checks

- Use parameterized account lookups and appropriate password verification.
- Ensure authentication decisions cannot be influenced by unintended query conditions.
- Test both positive and negative authentication scenarios.

### Secure HTTP Header Processing

- Treat client-supplied forwarding headers as untrusted data.
- Establish trusted proxy boundaries and validate IP address formats where appropriate.
- Parameterize database writes performed by logging and analytics services.

### Protect Subsequent Database Operations

- Parameterize queries that consume previously stored or retrieved data.
- Include indirect and multi-stage SQL injection scenarios in security testing.
- Verify remediation across all affected input surfaces rather than correcting only the first vulnerable endpoint.

## 10. Complete Assessment Path

~~~text
Application exploration
        ↓
Login functionality → Authentication bypass → Flag 1
        ↓
Post functionality → Boolean response analysis → Flag 5
        ↓
Registration → Inverted Boolean response analysis → Flag 3
        ↓
IP analytics → HTTP header timing analysis → Flag 2
        ↓
User details → UNION-based result analysis → Flag 4
        ↓
5/5 flags retrieved
~~~

These were distinct challenge objectives rather than a single prerequisite-dependent exploitation chain.

## 11. Key Takeaways

The most valuable lesson from SQHell was that SQL injection testing requires understanding application behavior, not simply recognizing SQL syntax.

~~~text
User-controlled input
        ≠
Confirmed SQL injection
        ≠
Completed assessment objective
~~~

Each stage requires separate validation.

What I practiced:

- Web application exploration and input-surface identification.
- Authentication bypass analysis.
- Boolean-based and time-based blind SQL injection.
- Interpretation of inverted application indicators.
- Database enumeration and character-by-character extraction.
- HTTP header security analysis.
- UNION-based response analysis and potential query chaining.
- Objective-driven testing and validation of results.

### Next Steps

Future practice will focus on reducing unnecessary enumeration, improving the reliability of response-timing measurements, and developing reusable Python-based HTTP testing utilities for authorized lab environments.

---

**Tools used:** Burp Suite Community Edition, Burp Intruder, Web Browser  
**Scope:** TryHackMe challenge environment only  
**Flag disclosure:** Redacted for public publication
