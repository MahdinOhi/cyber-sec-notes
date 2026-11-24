---
title: FTP Enumeration
aliases:
  - File Transfer Protocol Enumeration
  - FTP Scanning
tags:
  - scanning
  - enumeration
  - ftp
  - file-sharing
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# FTP Enumeration

> [!info]+ Key idea
>
> FTP enumeration reads the server banner, checks whether anonymous login is allowed, lists supported features and directories, and records whether the control channel is encrypted. It finds file-sharing exposure directly, but the protocol's age means a careful, authorized approach is essential.

## Introduction and purpose

File Transfer Protocol, abbreviated FTP, is one of the oldest network protocols, standardised in RFC 959 in 1985. It uses two connections: a control connection on port 21 for commands and a data connection for file contents. Despite its age it is still deployed on web hosting, appliance management, and legacy file exchange systems.

FTP enumeration asks what the server announces, whether it permits anonymous access, what features it supports, and what is visible once a session is opened. Anonymous access is the most important finding because it allows anyone on the network to read or sometimes write files. A writable anonymous FTP root is a serious exposure even in a lab.

The purpose in testing is to map data exposure and configuration. For defenders, FTP is a protocol that should be replaced by encrypted alternatives where possible, and any remaining instance should be tightly configured. Enumeration verifies whether those controls actually hold.

## Historical background and security context

FTP was designed before modern security expectations. The original protocol sends credentials, commands, and file data in plaintext. Both active and passive connection modes exist, and active mode creates connection problems through firewalls. Extensions added TLS through FTPS and explicit `AUTH TLS`, but plain FTP remains common.

These design choices explain the attack surface. Credentials can be observed on a shared network. Anonymous access is enabled by default on some servers. Directory listings can expose sensitive files. A server that supports the `SITE EXEC` command or other vendor extensions may have dangerous features. All of this makes FTP a frequent enumeration target.

## Technical internals: control connection, features, and directory listing

FTP starts with the server sending a 220 greeting on the control connection. The client responds with user and password commands. If authentication succeeds, the server replies with code 230. The user `anonymous` with any password is a standard convention for public access; when permitted, the session is unauthenticated.

After login, the `FEAT` command asks the server to list supported extensions, such as `AUTH TLS`, `UTF8`, or `MLSD`. The `SYST` command reports the operating system type, and `PWD` prints the current directory. The `LIST` or `MLSD` command opens a data connection and returns a directory listing.

Two data modes exist. In active mode, the server connects back to a client-specified port. In passive mode, the client connects to a server-specified port. Passive mode is what most modern clients use because it works through network address translation and firewalls. Nmap's FTP scripts use passive mode where needed.

Nmap provides several FTP NSE scripts. `ftp-banner` reads the greeting. `ftp-anon` tests anonymous login and can optionally list the root. `ftp-syst` runs SYST and STAT. `ftp-vuln-cve2010-4211` checks a specific vsftpd backdoor from 2010; such version-specific scripts illustrate how enumeration can target known weaknesses, but a script name is not proof that a host is affected.

```mermaid
flowchart TD
    A["Port 21 open"] --> B["Read 220 greeting banner"]
    B --> C["Send FEAT and SYST"]
    C --> D["Attempt anonymous login"]
    D --> E{"230 success?"}
    E -->|"Yes"| F["List root directory"]
    E -->|"No"| G["Record anonymous denied"]
    F --> H["Check write permission in lab"]
    G --> I["Record banner and features only"]
    H --> J["Compile evidence"]
    I --> J
```

The diagram shows that anonymous login is the branching point. When it succeeds, the tester gains a direct view of the file system exposed by the service. Testing write permission must be done in a lab and cleaned up afterwards.

## Practical: FTP enumeration in the lab

The following uses a target at 192.168.56.10 on a private lab range, Nmap 7.9x, and the standard `ftp` client. Output is illustrative and not a recording of a specific machine.

Read the banner:

```bash
nc -nv -w 2 192.168.56.10 21
```

The 220 greeting usually names the server software and version. Close the connection with Ctrl-C.

Run Nmap's FTP script set:

```bash
sudo nmap -p 21 --script 'ftp-banner,ftp-anon,ftp-syst' 192.168.56.10
```

Illustrative output:

```text
PORT   STATE SERVICE
21/tcp open  ftp
| ftp-anon: Anonymous FTP login allowed
|_-rw-r--r--    1 0    0     1523 Nov 25 10:30 welcome.txt
|_ftp-banner: 220 Welcome to the lab FTP service
```

This is illustrative and not a recording of a specific server. The anonymous login and the file listing are the findings to verify manually.

Connect with the FTP client using anonymous credentials:

```bash
ftp 192.168.56.10
```

At the prompts, enter `anonymous` as the name and a dummy address as the password. Inside the session, useful commands are `ls`, `pwd`, `syst`, and `feat`. Type `quit` to close. Use only dummy credentials in the lab.

Read features with curl, which supports FTP:

```bash
curl -s ftp://192.168.56.10/
```

If anonymous access is allowed, this lists the root directory. Adding `-v` shows the control conversation, which is useful for learning the command and reply sequence.

Check whether a TLS-enabled variant is offered by looking for `AUTH TLS` in the FEAT output. A plain FTP service that transmits credentials in clear text is a finding to record, and the remediation is to move to FTPS or SFTP.

## Security analysis: exposure, detection, and mitigation

FTP enumeration reveals data exposure through anonymous access and directory listings, plus implementation details through the banner and feature list. The attack surface includes plaintext credentials, writable anonymous roots, legacy vendor commands, and outdated server software.

Detection is available because FTP is a text protocol and servers log logins and commands. Failed logins, anonymous sessions from unfamiliar sources, and a sequence of FEAT, SYST, and LIST commands from one client are observable. Nmap's FTP scripts have a recognisable pattern of connecting and issuing a small set of commands.

Mitigation follows clear rules. Disable anonymous access unless it is required, and if it is required, make the exposed directory read-only and contain no sensitive data. Replace plaintext FTP with SFTP or FTPS so credentials and data are encrypted. Restrict allowed commands where the server supports it. Remove or update outdated server software. Apply network restrictions so FTP is reachable only from authorized management ranges.

> [!warning]+ Authorized use only
>
> Enumerate FTP only on local VMs, private ranges such as 192.168.56.0/24, 10.0.0.0/24, and 172.16.0.0/16, intentionally vulnerable lab images, or systems with written permission. Never access third-party FTP servers anonymously, never upload or modify files on systems you do not own, and use dummy credentials and synthetic files only.

> [!important]+ Clean up lab changes
>
> If you test write access in the lab, record exactly what you created and delete it before finishing. A leftover test file is both a false finding in later scans and poor hygiene. See the cleanup guidance in [[Enumeration-Reporting]].

## Advanced: verification, automation, and detection engineering

Verification is important because an NSE script's listing may reflect a cached or restricted view. Confirm anonymous access with a real FTP client and attempt to read a listed file. If testing write access, create a single file with an obvious name, confirm it, and remove it immediately.

Automation parses Nmap's XML for FTP script output and flags any host where anonymous login is allowed. A Python script can read the `script` elements with `xml.etree.ElementTree` and produce a short report of host, banner, and anonymous status. Keep the raw output with the summary so the evidence is preserved.

Detection engineering uses the lab FTP server logs. Enable command logging, run the NSE scripts and the manual client session, and confirm that the log records the sequence. Write an alert for anonymous logins from sources outside an allowlist and test it against normal lab activity. Capture the control connection with tcpdump to see the plaintext commands, which illustrates why SFTP is preferable.

Failure scenarios include servers that require TLS before allowing commands, servers that silently refuse anonymous login without a clear error, and firewalls that allow the control connection but block passive data ports. Each produces a distinct result that should be recorded honestly rather than collapsed into a generic failure.

## Common mistakes and misconceptions

Believing that a banner proves the software version is wrong; banners are configurable. Believing that FTP credentials are encrypted is wrong for plain FTP; only FTPS or SFTP provide encryption. Confusing FTP with SFTP is common; SFTP is a different protocol that runs over SSH on port 22. Forgetting to clean up test files is a practical error. Treating an anonymous listing as proof that every file is readable is too strong; attempt to read a file to confirm.

## Summary

FTP enumeration reads the greeting, features, and system information, then tests whether anonymous login permits a directory listing. Nmap's FTP scripts and a standard FTP client implement the workflow, and the results expose file-sharing configuration directly. The protocol sends credentials in plaintext, so SFTP or FTPS is the recommended remediation. All testing must stay in authorized labs with dummy credentials, and any write test must be cleaned up. Continue with [[SMTP-Enumeration]].

## Worked example: interpreting an FTP session

A manual session teaches more than script output because each reply code carries meaning. Connect to the lab server with Netcat and watch the greeting:

```bash
nc -nv -w 3 192.168.56.10 21
```

The server sends `220 Welcome to the lab FTP service`. Sending `USER anonymous` produces `331 Password required`, and sending `PASS lab@example.invalid` produces `230 Login successful`. The 230 code confirms anonymous access. Sending `SYST` may return `UNIX Type: L8`, and `FEAT` lists supported extensions. Sending `PWD` shows the current directory, and `LIST` opens a data connection that carries the directory listing. Sending `QUIT` closes the control connection with a 221 reply.

The important skill is reading the numeric codes rather than the prose. A 530 reply means not logged in, so any subsequent commands are being refused. A 550 reply means the requested action failed, which may indicate a permission restriction rather than a missing file. A 200 reply means the command succeeded. A 421 reply means the service is closing the connection, often because of a timeout or a policy limit.

Illustrative replies in this paragraph are examples of the protocol, not a recording of a specific server. Record the actual codes you observe.

## Active and passive mode and why it matters

FTP uses two connections. The control connection carries commands on port 21. The data connection carries file contents and directory listings. In active mode, the client tells the server a port to connect back to using the PORT command. In passive mode, the client sends PASV and the server replies with the address and port it has opened, to which the client connects.

Passive mode is what most tools use because active mode requires an inbound connection to the client, which a client-side firewall or network address translation device usually blocks. A firewall that permits the control connection but blocks the passive data ports produces a scan where login succeeds but every LIST returns empty. This is a common troubleshooting case: the enumeration reached the service but not the data channel.

In a lab you can demonstrate both modes by connecting with the standard client and using the `passive` command to toggle behaviour. Observe which side initiates the data connection with tcpdump. The connection pattern is also a detection signal: an unusual control connection followed by a data connection to a high port is the FTP signature.

## FTPS and the difference from SFTP

FTPS means FTP with TLS. RFC 4217 defines explicit protection, where the client connects to port 21 in plaintext and sends `AUTH TLS` to upgrade the channel. Implicit FTPS uses a separate port, conventionally 990, with TLS from the first byte. The FEAT response usually advertises `AUTH TLS` when explicit protection is available.

SFTP is not FTP over TLS. It is a separate protocol that runs over SSH on port 22. Confusing the two leads to connecting with the wrong client and misreading the result. A service on port 22 is identified by its SSH banner and supports SFTP as a subsystem; a service on port 21 is FTP and may support FTPS.

From a defensive standpoint, SFTP is usually the better choice because it uses SSH authentication and a single encrypted channel. If FTPS must be used, require explicit TLS, reject plaintext commands after authentication, and restrict passive port ranges in the firewall so the data channel is controlled.

## Extended detection and remediation detail

FTP servers log logins, commands, and file transfers. A tester's enumeration leaves a trail of USER commands, FEAT requests, and LIST operations from one source. A defender can alert on repeated anonymous login attempts, on a USER command with many different names, and on a single source that issues LIST without transferring files. In a lab, enable verbose logging and confirm each of these events after a scan.

Remediation should be verified by repeating the enumeration. After disabling anonymous access, the same `ftp-anon` script should report denial. After restricting the passive port range, a scan that previously produced listings should now fail at the data stage. After upgrading to SFTP, port 21 should no longer answer at all. Each before-and-after pair is evidence that the control worked, and it is stronger than a configuration file alone.

File permissions on the server matter as much as protocol settings. An anonymous root that is read-only still exposes any file placed there, so the directory contents must be reviewed. A writable root allows anyone to place files, which can be used to distribute malicious content or to fill storage. In the lab, create only synthetic files and remove them during cleanup.

## Advanced verification and automation

A script can check FTP exposure across several lab hosts by attempting a banner read and an anonymous login with short timeouts, then recording the reply codes. Keep concurrency low because FTP servers often allow few simultaneous sessions. Store the raw replies, not just a success flag, so a reader can see why a host was classified as exposed.

Detection engineering can replay a saved session against the lab server and confirm the log entries. Because FTP is plaintext before TLS, tcpdump shows the commands directly, which makes it a good teaching example. Compare a plaintext session with an explicit FTPS session to demonstrate how TLS changes the observable traffic: the control commands disappear from the capture, but the connection timing and ports remain visible.

Integration with the wider workflow is straightforward. An anonymous share or directory discovered here becomes a target for manual review. If a configuration file is exposed, record the fact that it was readable but do not reproduce any credentials in the report. Use dummy credentials in the lab so this problem cannot arise. See [[Network-Service-Misconfiguration]].

## Common mistakes in interpretation

A 230 reply means login succeeded, not that every file is readable. An empty listing may mean the data connection was blocked rather than the directory being empty. A banner naming a product does not prove the version. Treating SFTP as FTP with TLS is a category error. Forgetting cleanup leaves synthetic files that later scans report as findings. Assuming a refused connection means the service is securely configured ignores the possibility that a firewall simply blocked the probe.

## References

- [RFC 959: File Transfer Protocol](https://www.rfc-editor.org/rfc/rfc959) — IETF, 1985. Accessed 2026-11-25.
- [RFC 4217: Securing FTP with TLS](https://www.rfc-editor.org/rfc/rfc4217) — IETF, 2005. Accessed 2026-11-25.
- [Nmap Scripting Engine documentation](https://nmap.org/book/nse.html) — Nmap Project, current. Accessed 2026-11-25.
- [MITRE ATT&CK T1083: File and Directory Discovery](https://attack.mitre.org/techniques/T1083/) — MITRE, current. Accessed 2026-11-25.
- [vsftpd documentation](https://security.appspot.com/vsftpd.html) — vsftpd project, current. Accessed 2026-11-25.
- [OpenSSH SFTP documentation](https://www.openssh.com/manual.html) — OpenSSH project, current. Accessed 2026-11-25.
