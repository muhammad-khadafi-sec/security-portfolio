# TryHackMe | MD2PDF

**Difficulty:** Easy  
**Category:** Web / Information Disclosure / HTML Injection / SSRF

## Overview

MD2PDF is a TryHackMe challenge involving Server-Side Request Forgery (SSRF) through HTML injection in a Markdown-to-PDF converter.

The main attack path was:

```text
Web Enumeration
      ↓
Internal Service Disclosure
      ↓
HTML iframe Injection
      ↓
SSRF
      ↓
Flag Disclosure
```

> **Lab scope:** TryHackMe MD2PDF challenge environment only. Flags and target IP addresses are redacted.

---

## 1. Reconnaissance and Directory Enumeration

The web application provided a Markdown-to-PDF conversion feature. I performed directory enumeration using Gobuster:

```bash
gobuster dir -u http://<TARGET_IP>/ -w /usr/share/wordlists/dirbuster/directory-list-1.0.txt -t 100 -q
```

| Path | HTTP status | Response size |
|---|---|---:|
| `/admin` | 403 Forbidden | 166 bytes |
| `/convert` | 405 Method Not Allowed | 178 bytes |

## 2. Internal Service Information Disclosure

Accessing `/admin` returned the following error message:

```text
This page can only be seen internally (localhost:5000)
```

The response disclosed an internal administrative service on port `5000`. I tested whether the PDF converter could retrieve its contents.

## 3. Markdown Hyperlink Testing

I initially submitted the internal URL as a Markdown hyperlink:

```markdown
[http://127.0.0.1:5000/admin](http://127.0.0.1:5000/admin)
```

The generated PDF contained a clickable link to the internal URL. Inspection of the PDF viewer confirmed that the URL was represented as a link annotation, rather than embedded page content.

## 4. HTML iframe Injection and SSRF

I then submitted an HTML iframe through the Markdown converter:

```html
<iframe src="http://localhost:5000/admin"></iframe>
```

The PDF renderer loaded the internal administrative page and included its contents in the generated document.

```text
flag{<REDACTED>}
```

| Input | Result |
|---|---|
| Markdown hyperlink | Clickable URL |
| HTML iframe | Internal page content and flag |

The internal response was visible in the generated PDF, confirming non-blind SSRF.

## 5. Vulnerabilities and Weaknesses

### Internal Service Information Disclosure

**Observed evidence:** The HTTP 403 response disclosed `localhost:5000`.

**Root cause:** Verbose error messages exposed internal service details.

**Impact:** Disclosure of internal addressing information.

**Remediation:** Return generic access-denied responses and restrict diagnostic details to server-side logs.

### Server-Side Request Forgery via HTML Injection (CWE-918)

**Observed evidence:** The generated PDF contained the administrative page that was inaccessible through direct external requests.

**Root cause:** The PDF renderer allowed user-controlled HTML to load internal resources.

**Impact:** Unauthorized access to an internal administrative resource and disclosure of the challenge flag.

**Remediation:** Disable unnecessary HTML embedding and remote resource loading, restrict renderer network access, enforce destination allowlists, and require authorization on administrative endpoints.

## 6. Complete Attack Chain

```text
Gobuster discovers /admin and /convert
  ↓
HTTP 403 reveals localhost:5000
  ↓
Markdown hyperlink renders as a clickable URL
  ↓
HTML iframe triggers server-side resource loading
  ↓
Internal administrative page appears in PDF
  ↓
Flag retrieved
```

## 7. Key Takeaways

MD2PDF demonstrates how server-side document rendering can bypass network-based access restrictions when embedded resources are not properly controlled. The difference between a hyperlink and an embedded resource was the key to validating SSRF.
