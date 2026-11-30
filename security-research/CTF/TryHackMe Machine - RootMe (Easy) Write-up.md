# TryHackMe | RootMe

**Difficulty:** Easy  
**OS:** Linux  
**Category:** Web / File Upload / Remote Code Execution / Linux Privilege Escalation  
**Platform:** [TryHackMe — RootMe](https://tryhackme.com/room/rrootme)  
**Completed:** 30 November 2026  
**Completion time:** Approximately 50 minutes

## Overview

RootMe is a TryHackMe Linux machine that demonstrates how insufficient file-upload restrictions and insecure operating-system permissions can be chained into full system compromise.

The assessment began with network and web enumeration, followed by identifying an upload functionality. Several upload manipulation techniques were tested before an alternative PHP extension successfully achieved server-side code execution.

After establishing a reverse shell, local enumeration revealed a misconfigured SUID Python binary that allowed privilege escalation to root.

The main attack path was:

~~~text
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
~~~

---

## 1. Network Reconnaissance

The assessment started with Nmap to identify exposed services.

~~~bash
nmap -sC <TARGET_IP>
~~~

The scan identified SSH and HTTP services.

Based on the available attack surface, I prioritized the web application rather than immediately attempting attacks against SSH.

## 2. Web Directory Enumeration

I performed directory enumeration using Gobuster.

The relevant directories discovered were:

~~~text
/panel/
/uploads/
~~~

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

~~~text
www-data
~~~

This confirmed that the uploaded file was being interpreted as executable PHP rather than merely being served as static content.

### Finding

**Unrestricted upload of a dangerous file type leading to Remote Code Execution.**

The application accepted an alternative executable extension, and the server processed the uploaded file through a PHP execution handler.

The exact server configuration was not inspected. Therefore, the confirmed observation is that `.phtml` execution was supported in this lab environment, not that all web servers support this extension.

## 5. From Webshell to Reverse Shell

The initial HTTP-based webshell provided command execution but was inconvenient for interactive filesystem exploration.

Commands appeared to start from the upload directory on successive requests.

The behavior can be explained by the stateless nature of simple HTTP command-execution webshells: each request may launch a separate process that does not preserve the previous working directory.

This does not necessarily indicate a filesystem restriction.

To establish a more persistent command-execution session, I generated a PHP reverse-shell payload using the PentestMonkey implementation available through [RevShells](https://www.revshells.com/).

I configured the payload for the authorized lab connection, uploaded it through the previously identified file-upload weakness, and established a reverse shell.

~~~text
Initial access: www-data
~~~

The reverse connection provided direct shell access to the underlying Linux environment.

The full third-party reverse-shell source is omitted from this write-up.

## 6. User Flag Discovery

After obtaining the reverse shell, I performed filesystem enumeration to locate the user flag.

~~~bash
find / -type f -name "user.txt"
~~~

The flag was located and retrieved.

~~~text
THM{<REDACTED>}
~~~

At this stage, the assessment had progressed from web application access to operating-system command execution under a low-privileged account.

Root-level access had not yet been achieved.

## 7. Local Privilege Escalation Enumeration

I continued with manual local enumeration, focusing on executables with the SUID permission enabled.

~~~bash
find / -type f -perm -4000 2>/dev/null
~~~

The enumeration identified an unusual SUID executable:

~~~text
/usr/bin/python2.7
~~~

Python is a general-purpose interpreter, making elevated permissions on the interpreter particularly dangerous.

### Understanding SUID

When the SUID permission applies to an executable, the process may run with the effective user ID of the executable's owner.

SUID does not automatically mean root privileges. The resulting effective identity depends on the file owner and the applicable operating-system controls.

In this lab, the Python binary provided a path to elevated privileges.

## 8. Python SUID Privilege Escalation

After consulting technical references for the identified SUID Python misconfiguration, I used the interpreter to obtain a shell that preserved elevated privileges.

The resulting identity was verified using:

~~~bash
whoami
~~~

Output:

~~~text
root
~~~

The root identity confirmed that local privilege escalation had succeeded.

I subsequently used a Python PTY to improve shell interaction before accessing the root flag.

~~~text
/root/root.txt
~~~

The root flag was retrieved, completing the machine.

### Important distinction

Privilege escalation and shell stabilization are separate operations.

The SUID misconfiguration provided elevated privileges. Allocating a pseudo-terminal improved shell interaction but was not responsible for obtaining root access.

## 9. Vulnerabilities and Weaknesses

### Insufficient File Upload Validation

**Observed evidence:** Multiple upload manipulation attempts resulted in accepted files, including an executable alternative PHP extension.

**Impact:** The application permitted dangerous content to enter its upload storage.

### Server-Side Execution of Uploaded Files

**Observed evidence:** The uploaded `.phtml` file successfully executed commands under the `www-data` account.

**Impact:** Remote code execution and operating-system access with the privileges of the web server process.

### SUID Python Misconfiguration

**Observed evidence:** Local enumeration identified a SUID Python binary. Subsequent exploitation resulted in a shell with root identity.

**Impact:** Local privilege escalation from a low-privileged web server account to root.

## 10. Root Cause and Trust Boundaries

The assessment crossed three distinct security boundaries:

### File Upload Boundary

The application failed to consistently prevent dangerous executable files from being uploaded.

### Application-to-Operating-System Boundary

The web server interpreted uploaded content as executable PHP, allowing commands to run outside the application's intended functionality.

### Operating-System Privilege Boundary

An improperly privileged Python interpreter allowed a low-privileged process to obtain root access.

The complete compromise was not caused by a single weakness. It resulted from the combination of application-level and operating-system misconfigurations.

## 11. Defensive Recommendations

### Secure File Uploads

- Use a strict allowlist of permitted file formats.
- Validate file content rather than relying on client-supplied Content-Type.
- Generate server-controlled filenames.
- Store uploaded content outside executable web directories.
- Prevent script execution within upload locations.
- Apply least-privilege filesystem permissions.

### Reduce Web Server Privileges

- Run web services under restricted operating-system accounts.
- Limit filesystem access to application requirements.
- Restrict unnecessary outbound network connections.
- Monitor unexpected child processes and command execution.

### Remove Dangerous SUID Permissions

- Regularly audit SUID and SGID executables.
- Remove unnecessary SUID permissions from interpreters.
- Apply least-privilege principles to system binaries.
- Monitor unauthorized permission changes.
- Verify remediation through repeatable security tests.

## 12. Complete Attack Chain

~~~text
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
~~~

## 13. Key Takeaways

The most valuable lesson from RootMe was understanding the difference between bypassing an application's upload validation and obtaining actual server-side code execution.

~~~text
File acceptance
      ≠
File accessibility
      ≠
Server-side execution
~~~

Each stage requires separate validation.

What I practiced:

- Network and web application enumeration.
- File upload attack-surface analysis.
- Content-Type and file signature testing.
- Alternative file extension research.
- Remote code execution validation.
- Reverse-shell establishment.
- Manual Linux filesystem enumeration.
- SUID-based privilege escalation.
- Shell interaction and PTY allocation.
- End-to-end attack-chain reasoning.

### Next Steps

The main learning gaps identified were:

- Web server execution handlers.
- PHP interpreter configuration.
- Stateless command execution.
- Real versus effective user IDs.
- Interactive shell and terminal internals.

My next objective is to repeat a file-upload-to-system-compromise assessment on an unfamiliar lab with a different server configuration, while improving conceptual understanding of each exploitation stage.

---

**Tools used:** Nmap, Gobuster, Burp Suite, Netcat, RevShells, Linux CLI, Python  
**Scope:** TryHackMe challenge environment only  
**Flag disclosure:** Redacted for public publication
