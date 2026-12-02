# TryHackMe | RootMe

**Difficulty:** Easy  
**OS:** Linux  
**Category:** Web / File Upload / Remote Code Execution / Linux Privilege Escalation

## Overview

RootMe is a TryHackMe Linux machine that demonstrates how insufficient file-upload restrictions and insecure operating-system permissions can be chained into full system compromise.

The assessment began with network and web enumeration, followed by identifying an upload functionality. Several upload manipulation techniques were tested before an alternative PHP extension successfully achieved server-side code execution.

After establishing a reverse shell, local enumeration revealed a misconfigured SUID Python binary that allowed privilege escalation to root.

The main attack path was:

```text
Network Enumeration
        ↓
Web Directory Discovery
        ↓
File Upload Functionality
        ↓
Upload Validation Testing
        ↓
Alternative PHP Extension
        ↓
Remote Code Execution
        ↓
Reverse Shell as www-data
        ↓
User Flag
        ↓
SUID Enumeration
        ↓
Python SUID Misconfiguration
        ↓
Root Access
```

> **Lab scope:** TryHackMe RootMe challenge environment only. Flags and sensitive values are omitted or redacted where applicable.

---

## 1. Network Reconnaissance

The assessment started with Nmap to identify exposed services.

```bash
nmap -sC <TARGET_IP>
```

The scan identified SSH and HTTP services.

Based on the available attack surface, I prioritized the web application rather than immediately attempting attacks against SSH.

## 2. Web Directory Enumeration

I performed directory enumeration using Gobuster.

The relevant directories discovered were:

```text
/panel/
/uploads/
```

The `/panel/` directory exposed a file-upload functionality, while `/uploads/` provided access to uploaded content.

This established a potential attack surface involving:

- File extension validation.
- Content-Type validation.
- File signature validation.
- Uploaded file storage.
- Server-side execution of uploaded files.

The presence of an upload feature was treated as a candidate for testing, not proof of a vulnerability.

## 3. File Upload Validation Testing

I initially prepared a simple PHP command-execution test file and attempted to upload it using the standard `.php` extension.

The application rejected the initial upload.

I then experimented with different upload-validation bypass techniques.

| Technique | Upload result | Execution result |
|---|---|---|
| Standard `.php` extension | Rejected | Not achieved |
| Content-Type manipulation | Accepted | Not achieved |
| Magic bytes manipulation | Accepted | Not achieved |
| Alternative `.phtml` extension | Accepted | Confirmed |

### Failed Attempts

Both Content-Type and magic bytes manipulation allowed files to be accepted during testing. However, the uploaded content was not successfully executed as PHP.

This established an important distinction:

**A successful upload does not automatically demonstrate remote code execution.**

At this stage, I had evidence of upload-validation weaknesses, but not yet a working server-side execution primitive.

## 4. Alternative PHP Extension and RCE Validation

After reviewing technical references for alternative PHP extensions, I tested the `.phtml` extension.

The application accepted the uploaded file.

I then accessed the uploaded resource and tested whether the server would execute the PHP code.

A command-execution test using `whoami` returned the identity of the web server process:

```text
www-data
```

This confirmed that the uploaded file was being interpreted as executable PHP rather than merely being served as static content.

### Finding

**Unrestricted upload of a dangerous file type leading to Remote Code Execution.**

The application accepted an alternative executable extension, and the server processed the uploaded file through a PHP execution handler.

The lab server executed `.phtml` content; the underlying handler configuration was not verified.

## 5. From Webshell to Reverse Shell

The initial HTTP-based webshell provided command execution but was inconvenient for interactive filesystem exploration.

Commands appeared to start from the upload directory on successive requests.

The behavior can be explained by the stateless nature of simple HTTP command-execution webshells: each request may launch a separate process that does not preserve the previous working directory.

This does not necessarily indicate a filesystem restriction.

To establish a more persistent command-execution session, I generated a PHP reverse-shell payload using the PentestMonkey implementation available through [RevShells](https://www.revshells.com/).

I configured the payload for the authorized lab connection, uploaded it through the previously identified file-upload weakness, and established a reverse shell.

```text
Initial access: www-data
```

The reverse connection provided direct shell access to the underlying Linux environment.

The full third-party reverse-shell source is omitted from this write-up.

## 6. User Flag Discovery

After obtaining the reverse shell, I performed filesystem enumeration to locate the user flag.

```bash
find / -type f -name "user.txt"
```

The flag was located and retrieved.

```text
THM{<REDACTED>}
```

At this stage, the assessment had progressed from web application access to operating-system command execution under a low-privileged account.

Root-level access had not yet been achieved.

## 7. Local Privilege Escalation Enumeration

I continued with manual local enumeration, focusing on executables with the SUID permission enabled.

```bash
find / -type f -perm -4000 2>/dev/null
```

The enumeration identified an unusual SUID executable:

```text
/usr/bin/python2.7
```

Python is a general-purpose interpreter, making elevated permissions on the interpreter particularly dangerous.

### Understanding SUID

When the SUID permission applies to an executable, the process may run with the effective user ID of the executable's owner.

SUID does not automatically mean root privileges. The resulting effective identity depends on the file owner and the applicable operating-system controls.

In this lab, the Python binary provided a path to elevated privileges.

## 8. Python SUID Privilege Escalation

After consulting technical references for the identified SUID Python misconfiguration, I used the interpreter to obtain a shell that preserved elevated privileges.

The resulting identity was verified using:

```bash
whoami
```

Output:

```text
root
```

The root identity confirmed that local privilege escalation had succeeded.

I subsequently used a Python PTY to improve shell interaction before accessing the root flag.

```text
/root/root.txt
```

The root flag was retrieved, completing the machine.

### Important distinction

Privilege escalation and shell stabilization are separate operations.

The SUID misconfiguration provided elevated privileges. Allocating a pseudo-terminal improved shell interaction but was not responsible for obtaining root access.

## 9. Vulnerabilities and Weaknesses

### Insufficient File Upload Validation

**Observed evidence:** Multiple upload manipulation attempts resulted in accepted files, including an executable alternative PHP extension.

**Root cause:** Upload controls did not consistently exclude executable content.

**Impact:** Dangerous content could enter application storage.

**Remediation:** Allowlist permitted formats, validate content independently of client headers, generate server-controlled filenames, and apply least-privilege storage permissions.

### Server-Side Execution of Uploaded Files

**Observed evidence:** The uploaded `.phtml` file executed commands as the web server account.

**Root cause:** Uploaded content was stored in a location where the web server interpreted it as executable PHP.

**Impact:** Remote code execution under the web server identity.

**Remediation:** Store uploads outside executable web directories, disable script execution in upload locations, restrict web-service privileges and outbound access, and monitor unexpected processes.

### SUID Python Misconfiguration

**Observed evidence:** Local enumeration identified a SUID Python binary; subsequent exploitation produced a root shell.

**Root cause:** A general-purpose interpreter was configured with unnecessary elevated operating-system privileges.

**Impact:** Local privilege escalation to root.

**Remediation:** Remove unnecessary SUID permissions, audit privileged executables, monitor permission changes, and verify remediation.

## 10. Complete Attack Chain

```text
Nmap
  ↓
HTTP service discovery
  ↓
Gobuster
  ↓
/panel/ and /uploads/
  ↓
File upload testing
  ↓
.php rejected
  ↓
Content-Type manipulation → accepted, no execution
  ↓
Magic bytes manipulation → accepted, no execution
  ↓
.phtml → confirmed PHP execution
  ↓
Reverse shell as www-data
  ↓
User flag retrieved
  ↓
Manual SUID enumeration
  ↓
Python SUID misconfiguration
  ↓
Root shell
  ↓
PTY allocation
  ↓
Root flag retrieved
```

## 11. Key Takeaways

File acceptance, accessibility, and server-side execution are distinct conditions requiring independent validation. RootMe demonstrates how an unsafe upload boundary and excessive operating-system privileges can combine into full system compromise.
