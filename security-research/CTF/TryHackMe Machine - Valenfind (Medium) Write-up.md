# TryHackMe | Valenfind

**Difficulty:** Medium  
**OS:** Linux  
**Category:** Web / Path Traversal / LFI / API Security  
**Platform:** [TryHackMe — Valenfind](https://tryhackme.com/room/lafb2026e10)  
**Completed:** 29 November 2026  
**Solve status:** Completed with partial guidance (see learning notes)

## Overview

Valenfind is a TryHackMe web challenge built around a Python Flask dating application. A file-loading endpoint exposed local files through an attacker-controlled `layout` parameter. Reading the application's source code revealed a hardcoded administrative API key and an admin-only database-export route. Using the disclosed route and key, I downloaded the application's SQLite database and located the challenge flag.

The main attack path was:

~~~text
Web Application Exploration
      ↓
/api/fetch_layout?layout=...
      ↓
Path Traversal / Arbitrary File Read
      ↓
/opt/valenfind/app.py Source Disclosure
      ↓
Hardcoded Admin API Key
      ↓
Admin Route and Header Discovery in Source
      ↓
/api/admin/export_db
      ↓
SQLite Database Export
      ↓
Flag Retrieved
~~~

The important lesson is that a file-read vulnerability can have consequences beyond the initial disclosure. Exposed source code may reveal additional endpoints, credentials, and trust boundaries that can be tested and chained into a larger impact.

> **Lab scope:** This write-up covers only the authorized TryHackMe Valenfind room. Replace `<TARGET_IP>` with the address assigned to your instance. API key material and the flag are intentionally redacted.
>
> **Independence note:** I found the LFI entry point independently. I consulted a walkthrough only to learn what kind of file to look for after obtaining file-read access. Source-code inspection, identification of the admin route and required header, database export, and flag retrieval were then performed independently. This was **not** a fully blind solve.

---

## 1. Initial Web Reconnaissance

The application was accessible on TCP port `5000`:

~~~text
http://<TARGET_IP>:5000/
~~~

I used Burp Suite Repeater to inspect application requests and their responses. The important attack surface was a dynamic layout-loading API:

~~~http
GET /api/fetch_layout?layout=... HTTP/1.1
Host: <TARGET_IP>:5000
~~~

A query parameter called `layout` suggested that the backend might be using user input to select a file or template. That was a **candidate for testing**, not proof of a vulnerability on its own.

No full Nmap output from this Valenfind session is included in the retained evidence, so I am not attributing a port scan or directory-fuzzing result to this solve.

## 2. Path Traversal in the Layout Endpoint

The `layout` value could be manipulated using parent-directory sequences (`../`) to reach paths outside the intended layout directory.

A representative version of the Burp Repeater request is shown below. The number of traversal segments may differ depending on the server's working directory.

~~~http
GET /api/fetch_layout?layout=../../../../../../opt/valenfind/app.py HTTP/1.1
Host: <TARGET_IP>:5000
Accept: */*
~~~

The application returned `HTTP/1.1 200 OK` and exposed Python source code rather than an expected layout fragment.

A portion of the observed response was:

~~~python
import os
import sqlite3
import hashlib
from flask import Flask, render_template, request, redirect, url_for, session, send_file, g, flash, jsonify
from seed_db import INITIAL_USERS

app = Flask(__name__)
ADMIN_API_KEY = "<REDACTED>"
DATABASE = "cupid.db"
~~~

### Why this confirmed the issue

- The parameter was intended to fetch layout content.
- Traversal sequences caused the server to return an application file outside that purpose.
- The returned contents were actual Flask source code.
- The response therefore demonstrated **arbitrary local file disclosure through path traversal**, within the access permitted to the application process.

This evidence does **not** establish remote code execution. The observed primitive was a **file read**, not server-side execution of attacker-controlled code.

### Finding

**Path traversal / local file disclosure via `/api/fetch_layout`.**

A user-controlled path reached sensitive server files without sufficient path confinement.

## 3. Source Code Disclosure and the Next Lead

The key pivot was understanding what the exposed `app.py` could reveal.

The disclosed source included:

~~~python
ADMIN_API_KEY = "<REDACTED>"
DATABASE = "cupid.db"
~~~

A hardcoded administrative key was significant because it could potentially authorize requests to otherwise restricted application features.

However, finding a string named `ADMIN_API_KEY` was not enough by itself to claim administrative access. The next step was to identify where and how the application used that value.

This was also the point where I received limited walkthrough guidance: to investigate application source code after finding the LFI primitive. The remaining source inspection and chaining were my own work.

## 4. Discovering the Administrative API Route

Reviewing `app.py` revealed a Flask route that had not been identified as part of the initial layout request:

~~~python
@app.route('/api/admin/export_db')
def export_db():
    auth_header = request.headers.get('X-Valentine-Token')
    # ... additional code omitted ...
~~~

The route and header name were **read directly from the exposed source code**, not guessed from a walkthrough.

Two details mattered:

1. `/api/admin/export_db` identified a database-export function.
2. `X-Valentine-Token` identified the request header used by that function.

Combined with the hardcoded key, the source provided a concrete, testable hypothesis:

> If the export route accepts the key disclosed by the file-read vulnerability, the file disclosure may lead to database access.

This is a stronger basis for the next request than blindly guessing admin endpoints.

## 5. Using the Disclosed Key to Export the Database

I tested the discovered endpoint using `curl` and the administrative key from `app.py`.

The public-safe version of the command is:

~~~bash
curl -sS \
  -H 'X-Valentine-Token: <REDACTED_ADMIN_KEY>' \
  'http://<TARGET_IP>:5000/api/admin/export_db' \
  -o cupid.db
~~~

In the actual TryHackMe session, the download succeeded and the response was saved as a local SQLite database file. The terminal evidence showed a download of approximately 16 KiB.

This demonstrated that **the exposed administrative key could be used to obtain the database through the discovered export route**.

### Important distinction

The observed behavior was not an unauthenticated request to an export endpoint. I supplied a key recovered from the application's own source.

Therefore, the demonstrated chain was:

**arbitrary file read → hardcoded secret exposure → use of secret to access a sensitive export function.**

I did not retain a negative-control request showing how the endpoint responds without a token or with an invalid token, so the write-up does not claim that all authentication checks were absent.

## 6. Inspecting the SQLite Database

After saving the export to `cupid.db`, I opened the file using `sqlite3` and examined the stored records.

~~~bash
sqlite3 cupid.db
~~~

Useful SQLite commands for reproducing the inspection include:

~~~sql
.tables
.schema
SELECT * FROM <TABLE_NAME> LIMIT 5;
~~~

These are **illustrative database-inspection commands**, not a claim that every one of them was captured in the screenshots.

The database contained application data, including the CTF flag. I located the flag and completed the room.

~~~text
THM{<REDACTED>}
~~~

The exact flag and database records are omitted from this public portfolio. The demonstrated impact was **disclosure of the application's SQLite database through an API route accessed with a source-disclosed administrative key**.

## 7. Vulnerabilities and Weaknesses

### Path Traversal / Arbitrary File Read

**Observed evidence:** Manipulating `layout` in `/api/fetch_layout` returned the source of `/opt/valenfind/app.py`.

**Impact:** Unauthorized disclosure of application files readable by the Flask process.

### Hardcoded Administrative API Key

**Observed evidence:** `app.py` contained an `ADMIN_API_KEY` value in plaintext.

**Impact:** The key became available to anyone able to exploit the file-read weakness.

### Sensitive Administrative Route Disclosure

**Observed evidence:** The source exposed `/api/admin/export_db` and the `X-Valentine-Token` header used by that route.

**Impact:** The attacker could identify the exact API function and credential placement needed for further testing.

**Note:** A route name being discoverable is not necessarily a vulnerability by itself. Here, its significance came from its combination with the exposed key and reachable export behavior.

### Sensitive Database Export

**Observed evidence:** A request carrying the disclosed key downloaded `cupid.db`, which could be inspected with SQLite.

**Impact:** Exposure of stored application data and the room flag. No server shell or operating-system privilege escalation was demonstrated in this chain.

## 8. Root Cause and Trust Boundaries

The chain crossed two distinct boundaries:

1. **File access boundary:** A user-controlled layout selector could reference sensitive server files outside the intended directory.
2. **API authorization boundary:** A privileged API function relied on key material hardcoded into source code that became readable through the first weakness.

The existence of a token check was not sufficient protection once the token itself was exposed.

A key lesson is to evaluate **how a secret is stored**, **who can read it**, and **what operations it authorizes**. A hardcoded value in a source file becomes actionable when another weakness permits source disclosure.

## 9. Defensive Recommendations

### Restrict File Selection

- Do not construct sensitive filesystem paths directly from untrusted query parameters.
- Prefer a server-side allowlist that maps known layout identifiers to fixed files.
- Resolve and validate canonical paths before access; ensure the final path stays within the intended layout directory.
- Run the application process with minimal filesystem read permissions.
- Add tests for `../`, URL-encoded traversal, and path normalization edge cases.

### Remove Hardcoded Secrets

- Store privileged API credentials in a dedicated secrets-management mechanism rather than application source.
- Rotate the exposed key and invalidate any previous copies.
- Avoid embedding long-lived, shared administrative credentials into code or deployment artifacts.
- Apply least privilege to every credential and monitor use of sensitive operations.

### Protect Database Exports

- Require trusted server-side authorization for administrative export functionality.
- Do not treat possession of a static shared secret as the only barrier to downloading an entire database.
- Limit export privileges, scope, and data volume; log sensitive exports with accountable identities.
- Remove or disable export endpoints that are not required in production.
- Test valid, missing, malformed, and revoked credentials as separate authorization cases.

### Reduce Exposure

- Keep source code, database files, backups, and secrets out of user-accessible file-serving paths.
- Ensure file-serving functions and export routes cannot bypass normal authorization.
- Use code review and automated security tests to find file-read sinks and embedded secrets.

## 10. Complete Attack Chain

~~~text
Burp Suite Repeater
  ↓
Identify /api/fetch_layout?layout=
  ↓
Test traversal sequences in layout parameter
  ↓
Application returns /opt/valenfind/app.py (HTTP 200)
  ↓
Read Flask source code
  ↓
Find ADMIN_API_KEY and DATABASE setting
  ↓
Find @app.route('/api/admin/export_db')
  ↓
Find required X-Valentine-Token header
  ↓
Use disclosed key in curl request
  ↓
Export is saved locally as cupid.db
  ↓
Inspect SQLite database
  ↓
Flag retrieved and room completed
~~~

## 11. Key Takeaways

The most important part of Valenfind was learning to use an initial vulnerability as a source of **new, evidence-based leads**:

~~~text
Find a controllable file path
  ↓
Validate actual file disclosure
  ↓
Read exposed application code
  ↓
Identify secrets and privileged routes
  ↓
Understand how the route checks authorization
  ↓
Test the resulting hypothesis
  ↓
Validate the data-access impact
~~~

What I practiced:

- Recognizing a file-selection parameter as a potential path-traversal surface.
- Confirming the issue with an actual sensitive-file response instead of relying on an error message.
- Reading Flask source code to identify data flow, routes, and secret usage.
- Reusing a code-discovered authentication header for an authorized lab request.
- Downloading and inspecting an SQLite database.

### Independence and Next Steps

I found the LFI independently and needed **one walkthrough hint about where to look next**. After that, I identified the admin route and required header from `app.py` and completed the database-export chain myself.

That is a **partially guided completion**, not a fully independent machine solve. My next objective is to repeat a similar file-read-to-source-code chain on an unfamiliar lab **without hints**, while recording positive and negative authorization controls.

---

**Tools used:** Burp Suite Repeater, `curl`, `sqlite3`  
**Scope:** TryHackMe challenge environment only  
**Flag / secret disclosure:** Redacted for public publication
