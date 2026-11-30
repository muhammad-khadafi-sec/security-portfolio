# TryHackMe | Corridor

**Difficulty:** Easy  
**Category:** Web / Broken Access Control / IDOR / Identifier Analysis  
**Platform:** [TryHackMe — Corridor](https://tryhackme.com/room/corridor)  
**Completed:** 30 November 2026

## Overview

Corridor is a TryHackMe web challenge that demonstrates how predictable, obfuscated object identifiers can expose hidden resources when proper server-side access controls are missing.

The main objective was to analyze the identifiers used by the application and determine whether their generation pattern could be reproduced.

The main attack path was:

~~~text
Web Application Exploration
        ↓
Door Interaction
        ↓
Unique URL Identifier Discovery
        ↓
MD5 Pattern Recognition
        ↓
Numeric Input Hypothesis
        ↓
Candidate Identifier Generation
        ↓
Hidden Resource Discovery
        ↓
Challenge Completed
~~~

The main lesson was that hashing an object identifier does not replace proper authorization.

---

## 1. Initial Web Reconnaissance

The application presented a corridor containing multiple interactive doors.

Each door redirected the browser to a different URL containing a unique identifier.

The general URL structure was:

~~~text
http://<TARGET_IP>/<IDENTIFIER>
~~~

Instead of treating these identifiers as completely random values, I inspected their structure and looked for a recognizable pattern.

## 2. Identifier Analysis

The identifiers resembled MD5 digests.

MD5 produces a 128-bit digest, commonly represented as a 32-character hexadecimal string.

This observation led to the hypothesis that the application generated its door identifiers by hashing numeric values.

However, the format alone was not sufficient evidence. The hypothesis needed to be validated against the application's behavior.

## 3. Testing the Numeric Identifier Hypothesis

I generated MD5 hashes from candidate numeric values and tested the corresponding resource paths.

The tested candidates included:

| Original input | Result |
|---|---|
| `15` | Not Found |
| `0` | Hidden resource discovered |

The first candidate did not return a valid resource. Rather than abandoning the hypothesis, I tested another numeric value.

The MD5 digest generated from `0` successfully opened a previously undiscovered resource and allowed me to complete the challenge.

### Important distinction

This process did not involve decrypting MD5.

Instead, I generated hashes from known candidate inputs and tested whether the resulting identifiers corresponded to valid application resources.

The successful response supported the hypothesis that at least some resource identifiers were derived from predictable numeric values.

## 4. Vulnerability Analysis

### Predictable Object Identifier

The application used identifiers that could be reproduced from predictable input.

**Observed evidence:** A locally generated MD5 digest corresponding to a numeric value successfully referenced a hidden application resource.

**Impact:** Discovery and access to a resource that was not exposed through the normal application interface.

### Broken Access Control

Predictable identifiers become a security concern when the application fails to enforce the intended access restrictions on the corresponding resources.

Replacing MD5 with SHA-256 would not resolve an underlying authorization problem.

Similarly, randomly generated identifiers may reduce predictability but do not replace server-side permission checks.

The demonstrated result in this lab was access to a hidden challenge resource. A multi-user, cross-account authorization scenario was not separately tested.

## 5. Defensive Recommendations

- Enforce server-side authorization for every protected resource request.
- Do not rely exclusively on hashed or obfuscated identifiers as an access-control mechanism.
- Use unpredictable identifiers where appropriate as an additional defensive measure.
- Validate that the requesting user is permitted to access the referenced object.
- Include unauthorized resource-access scenarios in application security testing.

## 6. Complete Attack Chain

~~~text
Observe door URLs
        ↓
Identify possible MD5 representation
        ↓
Hypothesize numeric input
        ↓
Generate candidate hashes
        ↓
Candidate 15 → Not Found
        ↓
Candidate 0 → Valid resource
        ↓
Flag retrieved
~~~

## 7. Key Takeaways

The most valuable lesson from Corridor was recognizing that an apparently complex identifier may originate from a simple and predictable input.

What I practiced:

- Recognizing common hash representations.
- Forming hypotheses from application behavior.
- Testing candidate identifiers.
- Distinguishing hashing from encryption.
- Understanding the difference between identifier predictability and authorization.
- Adapting an initial hypothesis after a negative result.

### Next Steps

Practice identifier analysis in applications using less predictable identifiers, multiple user accounts, and more complex resource relationships.

Future assessments should also include client-side parameter tracing and explicit positive and negative authorization controls.

---

**Scope:** TryHackMe challenge environment only  
**Flag disclosure:** Redacted for public publication
