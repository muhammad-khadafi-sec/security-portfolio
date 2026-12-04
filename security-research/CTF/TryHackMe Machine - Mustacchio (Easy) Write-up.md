# TryHackMe | Mustacchio

**Difficulty:** Easy  
**OS:** Linux  
**Category:** Web / Information Disclosure / XXE / Linux Privilege Escalation

## Overview

Mustacchio is a TryHackMe challenge involving exposed backup files, XML External Entity (XXE) injection, SSH credential recovery, and privilege escalation through PATH hijacking.

The main attack path was:

```text
Web Enumeration
      ↓
Exposed User Database
      ↓
Admin Panel Access
      ↓
XXE — Local File Disclosure
      ↓
SSH Private Key Recovery
      ↓
SSH Access
      ↓
SUID Binary — PATH Hijacking
      ↓
Root Access
```

> **Lab scope:** TryHackMe Mustacchio challenge environment only. Flags, credentials, private key material, and target IP addresses are omitted or redacted.

---

## 1. Reconnaissance

An initial Nmap scan identified SSH and Apache. A subsequent full-port scan revealed an additional web application on port `8765`.

```bash
nmap -sVC <TARGET_IP>
nmap -sVC -p- <TARGET_IP>
```

| Port | Service | Version |
|---|---|---|
| 22/tcp | SSH | OpenSSH 7.2p2 Ubuntu 4ubuntu2.10 |
| 80/tcp | HTTP | Apache httpd 2.4.18 |
| 8765/tcp | HTTP | nginx 1.10.3 |

Port `80` hosted the public website, while port `8765` exposed an administrative login panel.

## 2. Directory Enumeration and Database Disclosure

```bash
gobuster dir -u http://<TARGET_IP>/ -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt
```

Directory enumeration identified `/images/`, `/custom/`, and `/fonts/`. The `/custom/` directory exposed a directory listing containing `css/` and `js/`.

Further inspection revealed a downloadable backup named `users.bak`. The file contained a `users` table and an administrative account with a 40-character hexadecimal password hash.

```bash
cat users.bak
hash-identifier < admin_hash.txt
```

Hash identification suggested SHA-1 or MySQL5. A hash lookup using Hashes.com returned a matching plaintext password, which was used to access the admin panel at:

```text
http://<TARGET_IP>:8765/
```

## 3. XML Processing Discovery

The administrative panel exposed a comment submission feature with a preview containing `Name`, `Author`, and `Comment` fields.

Source inspection revealed two useful clues:

```html
<!-- Barry, you can now SSH in using your key! -->
```

```javascript
//document.cookie = "Example=/auth/dontforget.bak";
```

The referenced backup file contained a sample XML document with the following structure:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<comment>
    <name>Joe Hamd</name>
    <author>Barry Clad</author>
    <com>Sample comment</com>
</comment>
```

## 4. XML External Entity Injection

An initial generic XXE document did not produce visible file content. The backup provided the XML structure used by the application, allowing the entity reference to be placed within the `com` element rendered in the comment preview.

An external entity referencing `/etc/passwd` was resolved, and the file contents appeared in the preview. The output identified local accounts `joe` and `barry` and their home directories.

Using the SSH-related developer comment and the disclosed home directory, a subsequent XXE test retrieved Barry's encrypted RSA private key from `/home/barry/.ssh/id_rsa`.

The returned key material confirmed that the XML parser could access local files readable by the application process.

## 5. SSH Key Recovery and Initial Foothold

The recovered RSA private key was encrypted. I converted it into a format supported by John the Ripper and recovered its passphrase using a wordlist.

```bash
ssh2john id_rsa > hash.txt
john --wordlist=/usr/share/wordlists/rockyou.txt hash.txt
```

The initial SSH attempt failed because the local private key file had permissions `0644`. Restricting access to the file resolved the issue.

```bash
chmod 600 id_rsa
ssh -i id_rsa barry@<TARGET_IP>
```

SSH authentication succeeded using the recovered key and passphrase. The user flag was retrieved from Barry's home directory.

## 6. Linux Privilege Escalation

SUID enumeration identified the non-standard executable `/home/joe/live_log`. Inspection of the binary revealed the following strings:

```text
Live Nginx Log Reader
tail -f /var/log/nginx/access.log
```

The log file could not be read directly as Barry. The privileged executable invoked `tail` without an absolute path, allowing executable resolution to be influenced through `PATH`.

A replacement executable named `tail` was placed in a writable directory and prioritized in `PATH`. Running `live_log` then spawned a root shell instead of reading the nginx log.

Root-level access was confirmed by successfully reading `/root/root.txt`.

## 7. Vulnerabilities and Weaknesses

### Publicly Accessible Backup Files

**Observed evidence:** Directory listing and a downloadable user database exposed administrative credential material. A separate XML backup disclosed the application's expected input structure.

**Root cause:** Backup files and internal development artifacts were accessible through the web server.

**Impact:** Administrative account compromise and disclosure of application internals.

**Remediation:** Store backups outside the web root, disable directory indexing, remove development artifacts, rotate exposed credentials, and use salted adaptive password hashing.

### XML External Entity Injection (CWE-611)

**Observed evidence:** External XML entities disclosed `/etc/passwd` and an encrypted SSH private key through the comment preview.

**Root cause:** The XML parser allowed external entity resolution for user-controlled XML.

**Impact:** Local file disclosure and subsequent SSH access using recovered key material.

**Remediation:** Disable DTD processing and external entity resolution, restrict filesystem access by the application, and revoke exposed SSH keys.

### Unsafe PATH Resolution in a Privileged Executable (CWE-426)

**Observed evidence:** Modifying `PATH` before executing `live_log` resulted in a root shell.

**Root cause:** A privileged executable invoked an external command using an attacker-influenced search path.

**Impact:** Local privilege escalation from Barry to root.

**Remediation:** Remove unnecessary SUID permissions, use absolute executable paths, sanitize the execution environment, and avoid unnecessary shell invocation.

## 8. Complete Attack Chain

```text
Nmap discovers ports 22, 80, and 8765
  ↓
Directory enumeration exposes users.bak
  ↓
Password hash recovery enables admin login
  ↓
Source inspection reveals XML backup and SSH-related comment
  ↓
XXE discloses /etc/passwd and Barry's private key
  ↓
SSH key passphrase recovered with John the Ripper
  ↓
SSH access as Barry
  ↓
SUID live_log executable identified
  ↓
Unsafe PATH resolution exploited
  ↓
Root access confirmed
```

## 9. Key Takeaways

Mustacchio demonstrates how exposed credential material, insecure XML parsing, and unsafe privileged command execution can be chained into full host compromise. Full-port enumeration and identifying the application's expected XML structure were critical to progressing through the attack chain.
