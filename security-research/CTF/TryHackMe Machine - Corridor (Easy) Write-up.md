# TryHackMe | Corridor

**Difficulty:** Easy  
**Category:** Web / Broken Access Control / IDOR / Identifier Analysis

## Overview

Corridor is a TryHackMe web challenge that demonstrates how predictable, obfuscated object identifiers can expose hidden resources when proper server-side access controls are missing.

The main objective was to analyze the identifiers used by the application and determine whether their generation pattern could be reproduced.

The main attack path was:

```text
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
```

The main lesson was that hashing an object identifier does not replace proper authorization.

> **Lab scope:** TryHackMe Corridor challenge environment only. Flags and sensitive values are omitted or redacted where applicable.

---

## 1. Initial Web Reconnaissance

The application presented a corridor containing multiple interactive doors.

Each door redirected the browser to a different URL containing a unique identifier.

The general URL structure was:

```text
http://<TARGET_IP>/<IDENTIFIER>
```

Instead of treating these identifiers as completely random values, I inspected their structure and looked for a recognizable pattern.

## 2. Identifier Analysis

The 32-character hexadecimal identifiers resembled MD5 digests.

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

The successful candidate supported the hypothesis that identifiers were derived from predictable numeric values. The technique was candidate hashing, not MD5 decryption.

## 4. Vulnerabilities and Weaknesses

### Predictable Object Identifiers

**Observed evidence:** A locally generated MD5 digest corresponding to a numeric input referenced a hidden resource.

**Root cause:** Resource identifiers were derived from a reproducible input space.

**Impact:** Discovery of resources not exposed through the normal interface.

**Remediation:** Use unpredictable opaque identifiers where appropriate as defense in depth.

### Broken Access Control — Resource Exposure

**Observed evidence:** A generated identifier returned the hidden challenge resource.

**Root cause:** Resource obscurity was insufficient to prevent direct access to the hidden content.

**Impact:** Access to a hidden resource; cross-account authorization was not demonstrated.

**Remediation:** Enforce object-level authorization for protected resources independently of identifier format and test direct-access requests.

## 5. Complete Attack Chain

```text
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
```

## 6. Key Takeaways

Hashing an object identifier does not establish authorization. The successful discovery came from validating a hypothesis about identifier generation against application behavior; stronger hashing alone would not correct missing access controls.
