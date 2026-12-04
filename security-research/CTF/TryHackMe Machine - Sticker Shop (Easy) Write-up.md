# TryHackMe | Sticker Shop

**Difficulty:** Easy  
**OS:** Linux (not independently enumerated)  
**Category:** Web / Cross-Site Scripting (XSS)

## Overview

Sticker Shop is a TryHackMe challenge demonstrating how persistent user-controlled content can become a stored cross-site scripting vulnerability when rendered without appropriate output encoding.

The main attack path was:

```text
Web Application Reconnaissance
      ↓
Feedback Form Discovery
      ↓
Stored Input Analysis
      ↓
Stored XSS Validation
      ↓
Challenge Flag Recovery
```

The main lesson was to prioritize application features that persist user input and consider the security context in which that input is subsequently rendered.

> **Lab scope:** TryHackMe Sticker Shop challenge environment only. The flag, target IP, callback address, and executable payload are omitted.

---

## 1. Reconnaissance

The web application was accessible on port `8080`.

```text
http://<TARGET_IP>:8080/
```

Application exploration revealed a feedback submission feature. The feedback form was identified as a promising attack surface because submitted content was retained by the application.

## 2. Stored Input Analysis

The persistence of feedback suggested a potential stored XSS vulnerability. Unlike reflected XSS, stored XSS can execute when another browser subsequently renders previously submitted content.

Persistence alone is not proof of XSS. The relevant question was whether the application rendered the submitted content as executable markup instead of treating it as plain text.

## 3. Stored XSS Validation

A JavaScript-based proof of concept was adapted from an existing template for the authorized challenge. A local HTTP listener was used to observe the result.

The feedback submission resulted in execution within the viewing browser's context and successful recovery of the challenge flag. This confirmed that untrusted feedback could cross the application's intended content boundary.

The exact execution mechanism on the reviewing side was not independently inspected. The validation was based on the observed callback and recovered flag rather than assumptions about the underlying implementation.

The flag is intentionally omitted from this public write-up.

## 4. Vulnerabilities and Weaknesses

### Stored Cross-Site Scripting (CWE-79)

**Observed evidence:** Submitted feedback persisted, and the adapted proof of concept resulted in a callback containing the challenge flag.

**Root cause:** Untrusted feedback was rendered in an executable browser context without effective protection against script execution. The exact server-side implementation was not inspected.

**Impact:** In the lab, stored XSS enabled access to challenge data available within the viewing browser's security context. In a production application, the impact would depend on the viewing user's permissions and accessible application resources.

**Remediation:** Apply context-aware output encoding when displaying feedback. If rich HTML is required, use a maintained HTML sanitizer with a restrictive allowlist. Avoid unsafe DOM rendering sinks, enforce server-side authorization on sensitive resources, and deploy a restrictive Content Security Policy as defense in depth.

## 5. Complete Attack Chain

```text
Web application on port 8080
  ↓
Feedback submission feature discovered
  ↓
Persistence of user-controlled input identified
  ↓
Stored XSS validated in the lab
  ↓
Challenge flag recovered
```

## 6. Key Takeaways

Sticker Shop demonstrates the importance of examining where user-controlled data is stored and how it is rendered in another browser context. Identifying a persistent input surface provided a focused hypothesis, which was then validated through observable application behavior.
