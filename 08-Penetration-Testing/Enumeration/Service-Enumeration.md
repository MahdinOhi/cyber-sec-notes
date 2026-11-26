---
title: Service Enumeration
aliases:
  - Service Identification
  - Network Service Enumeration
tags:
  - penetration-testing
  - enumeration
  - services
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Enumeration Concepts
difficulty: beginner
---

# Service Enumeration

> [!info]+ Key idea
>
> Service enumeration identifies the software listening on each open port. It moves from a port number to a named service and a probable version, then records what the service reveals with and without credentials.

> [!warning]+ Authorized labs only
>
> Query only lab systems you own or systems with written permission. Service probes create application log entries. Never harvest credentials or extract real user data.

## 1. Fundamentals: What a Service Is

A service is a program that waits for network requests and answers them. On Linux, such a program is often called a daemon. On Windows, it is called a service. The program binds to a port and enters a listening state. When a request arrives, the program reads it, applies its logic, and sends a reply.

Service enumeration is the process of discovering which programs are listening and what they reveal. It follows port enumeration. Port enumeration says "port 443 is open". Service enumeration says "port 443 runs nginx 1.24 with TLS and an HTTP application". The second statement is far more useful to vulnerability analysis.

The need for service enumeration comes from a simple fact. Port numbers are conventions, not identities. Port 80 usually carries HTTP (Hypertext Transfer Protocol), but a tester can run SSH (Secure Shell) on port 80. Port 3306 usually carries MySQL (a relational database), but an administrator can move it. A scanner that trusts port numbers will mislabel the service. Probing the actual protocol avoids that error.

Services reveal different amounts of information. Some send a banner immediately. An SSH server sends a version string before any login. An FTP (File Transfer Protocol) server sends a welcome message. Other services wait for a valid request. An HTTP server returns headers after a GET request. A database may return a version only after a handshake. The tester must know which behavior to expect.

Service enumeration also exposes authentication boundaries. An FTP server that allows anonymous login is configured differently from one that requires credentials. An LDAP (Lightweight Directory Access Protocol) directory that permits anonymous binds exposes more than one that rejects them. These are configuration facts, not exploits. Recording them helps the client understand exposure.

### Service Names and Versions

A service name and a version are different kinds of fact. The name says which software family answered. The version says which release is installed. A name without a version limits analysis. A version without a name is ambiguous, because two products can share a version number. The tester aims for both.

Version strings often include a vendor prefix, a product name, a major and minor number, and sometimes a distribution suffix. OpenSSH 8.9p1 Ubuntu-3 tells the tester the product, the release, and the packaging. That level of detail helps a vulnerability check, because some advisories apply only to certain distributions. A tester records the full string rather than shortening it.

Version strings can be wrong. A web application may set a generic server header. A package may be backported with a security patch but keep an old version string. This is why a version alone never proves a vulnerability. The tester treats the version as a lead and verifies the configuration with the client or with a safe lab test. [[Enumeration-Result-Analysis]] explains this judgment.

## 2. Core Theory: How Identification Works

Service identification uses three methods, usually in this order.

First, the tester consults the port-to-service registry. The IANA (Internet Assigned Numbers Authority) registry maps well-known ports to standard services. This step produces a hypothesis. It is fast but weak.

Second, the tester reads any banner the service sends. A banner is a short text string announced at connection time. OpenSSH may announce `SSH-2.0-OpenSSH_8.9p1 Ubuntu-3`. That string names the software and version. Banners are stronger evidence than port numbers, but administrators can change them.

Third, the tester sends protocol-valid probes and matches replies to signatures. A signature describes the exact reply pattern of a known service. Version detection in Nmap uses thousands of such probes. [[Version-Detection]] explains how signatures are built. [[Banner-Grabbing]] explains banner analysis.

The identification process produces a confidence level. A result confirmed by a protocol probe is strong. A result based only on a port number is weak. The tester records the method beside each result. That habit prevents false findings later.

A related concept is service discovery at the host level. MITRE ATT&CK calls this "System Service Discovery". It includes listing running services on a compromised host. In this phase, the tester does that from the network. In later phases, the tester may do it locally. The note [[Linux-System-Enumeration]] covers local methods.

Authentication boundaries split the results into two groups:

- Unauthenticated results are available to anyone who can reach the port.
- Authenticated results require credentials supplied by the client or obtained later under a separate rule.

Mixing the two is a common reporting error. A finding that depends on authenticated access must say so. The client needs to know whether an anonymous attacker could see the same data.

The following diagram shows the identification workflow.

```mermaid
flowchart TD
  A["Open port from scan"] --> B["Look up port registry"]
  B --> C["Read service banner"]
  C --> D["Send protocol probes"]
  D --> E["Match reply to signature"]
  E --> F["Assign service name and version"]
  F --> G["Check authentication boundary"]
  G --> H["Record method and confidence"]
  H --> I["Service inventory entry"]
```

Each step can confirm or overturn the previous one. A port guess that survives banner and probe checks becomes a strong fact. A guess that fails must be discarded.

### Why Port Numbers Fail

Port numbers fail as identifiers for three reasons. First, administrators move services. A web server on port 8080 is common in development labs. Second, protocol multiplexing allows several applications on one address, and the mapping is chosen by the operator. Third, dynamic ports are assigned at runtime for client connections and for some peer-to-peer services. A registry entry is a convention, not a control.

A concrete failure is easy to build in a lab. An administrator configures SSH to listen on port 8080. A scanner that trusts the registry reports "HTTP alternate". A protocol probe reads `SSH-2.0-OpenSSH_8.9` and corrects the label. The tester records both observations and notes which one is authoritative. This exercise is worth doing because it teaches skepticism.

The reverse failure also occurs. A web server on port 22 will not speak SSH. A probe that assumes SSH from the port number produces no valid reply. The tester must be willing to try more than one probe family. Most scanners do this automatically, but the tester must understand the logic to interpret the output.

## 3. Technical Internals: Probes and Replies

Scanners use a sequence of probes. The first probe is often an empty connection that reads any initial banner. If no banner arrives, the scanner sends a generic request such as a newline or an HTTP GET. Different services react differently. A web server returns an HTTP status line. An SMTP (Simple Mail Transfer Protocol) server returns a 220 greeting. An SSH server returns its version string and then waits.

The scanner then selects protocol-specific probes. For HTTP, it sends `GET / HTTP/1.0` and reads status codes, server headers, and cookie names. For FTP, it reads the 220 greeting and may send `USER anonymous`. For SMTP, it reads the greeting and sends `EHLO` to list supported extensions. For SMB (Server Message Block), it negotiates a dialect. Each reply is compared with stored patterns.

Version strings appear in many forms. Some are explicit, such as `Apache/2.4.57`. Some are embedded in headers, such as `X-Powered-By: PHP/8.1.2`. Some are absent because the vendor removed them. The tester must not treat a missing version as proof of safety. It means only that the service hides its version.

Protocol behavior shapes the evidence. TCP services complete a three-way handshake before data flows. The scanner must finish the handshake for most probes. UDP (User Datagram Protocol) services reply to a single datagram if the request is valid. A DNS (Domain Name System) resolver returns a response to a query. An SNMP (Simple Network Management Protocol) agent returns a value for a known community string. [[UDP-Enumeration]] explains why UDP probing is less reliable.

Common ports and their usual services appear in the table below. The table is a starting hypothesis only.

| Port | Protocol | Usual service | Typical probe |
|---|---|---|---|
| 21 | TCP | FTP | Read 220 greeting |
| 22 | TCP | SSH | Read version string |
| 25 | TCP | SMTP | Read 220 greeting, send EHLO |
| 53 | UDP/TCP | DNS | Send a query |
| 80 | TCP | HTTP | Send GET request |
| 110 | TCP | POP3 | Read greeting |
| 139/445 | TCP | NetBIOS/SMB | Negotiate dialect |
| 143 | TCP | IMAP | Read greeting |
| 389 | TCP | LDAP | Send bind request |
| 443 | TCP | HTTPS | TLS handshake, then GET |
| 465/587 | TCP | SMTPS/submission | TLS handshake |
| 1433 | TCP | Microsoft SQL Server | Read pre-login response |
| 1521 | TCP | Oracle Listener | Send connection request |
| 3306 | TCP | MySQL | Read handshake packet |
| 3389 | TCP | RDP | Read connection request response |
| 5432 | TCP | PostgreSQL | Send startup message |
| 6379 | TCP | Redis | Send INFO command |
| 8080 | TCP | HTTP alternate | Send GET request |

Each service has a dedicated note in this module. See [[FTP-Enumeration]], [[SSH-Enumeration]], [[SMTP-Enumeration]], [[HTTP-and-HTTPS-Enumeration]], [[LDAP-Enumeration]], [[SMB-Enumeration]], and [[Database-Enumeration]].

### Typical Service Replies

Each protocol has a characteristic first reply. Reading these replies is a core skill. An FTP server sends `220` followed by a welcome string. An SMTP server sends `220` followed by its hostname. An SSH server sends `SSH-2.0-` followed by the implementation. An HTTP server returns a status line such as `HTTP/1.1 200 OK` and headers. A POP3 (Post Office Protocol version 3) server sends `+OK`. An IMAP (Internet Message Access Protocol) server sends `* OK`. A MySQL server sends a binary handshake packet containing a version string.

The status codes matter. In HTTP, 200 means success, 301 and 302 mean redirect, 403 means forbidden, and 404 means not found. A 403 on a directory may reveal that the path exists but access is denied. A redirect may reveal an internal hostname. These are configuration clues, not vulnerabilities by themselves.

Some replies are binary. A database handshake cannot be read as plain text. The tester uses a protocol-aware tool rather than a raw socket. Full tool documentation belongs in `05-Linux-and-Ethical-Hacking-Tools/`. This note explains the meaning of the result, not the command syntax.

## 4. Practical Implementation: Service Probes in a Lab

The lab uses `192.168.56.0/24` with a target VM at `192.168.56.10`. The tester has already confirmed open ports with [[Port-Enumeration]]. A snapshot exists. Written lab authorization is recorded.

The following commands show service identification. Nmap full documentation is in `05-Linux-and-Ethical-Hacking-Tools/`. Netcat behavior is documented in `05-Linux-and-Ethical-Hacking-Tools/Scanning-and-Enumeration/`. This note explains only the penetration testing use.

```bash
# Version detection on the ports found earlier.
nmap -sV -p 21,22,80,443,3306 192.168.56.10

# Read a raw banner from the SSH service.
nc -nv 192.168.56.10 22

# Fetch HTTP response headers from the lab web service.
curl -I http://192.168.56.10:80
```

Purpose: `nmap -sV` sends version probes. `nc` opens a raw TCP connection and prints the first data. `curl -I` sends a HEAD request and prints headers.

Privileges: no special privilege is needed for these commands because they use normal connections. A SYN scan would need root, but version probes work through the operating system stack.

Expected output: the Nmap step lists each probed port with a service name and a version string. The netcat step prints an SSH version banner. The curl step prints a server header and a date. All output described here is illustrative. No live execution occurred.

Interpretation rules:

- Compare Nmap's version guess with the raw banner. Agreement increases confidence.
- Note when a service hides its version. Do not guess a version from a logo or a default page.
- Record whether the probe required a complete connection.
- Keep raw output for evidence. The report summary must be traceable to it.

Common errors:

| Error | Effect | Correction |
|---|---|---|
| Trusting the port registry only | Wrong service named | Send a protocol probe |
| Reading a changed banner as truth | False version | Corroborate with another probe |
| Sending malformed probes | Service error or no reply | Use protocol-valid requests |
| Probing out-of-scope ports | Scope breach | Use the approved target list |

Troubleshooting: if a probe returns nothing, check that the port is still open. If a service returns an error, the probe may be invalid for that protocol version. If results differ between tools, prefer the tool that uses a full protocol handshake and record both.

Defensive relevance: every completed probe appears in an application log. Web servers log GET requests. SSH servers log connections that end before authentication. A defender can alert on connections that send no valid credentials. The tester should include this fact in the engagement notes so the blue team can validate detection.

### Worked Enterprise Example

An internal engagement provides an inventory of 200 hosts. The tester runs a top-port scan on all of them and finds 1,400 open ports. Version detection identifies 900 of them. The remaining 500 are marked unknown. The tester groups results by service. The largest groups are HTTP, SMB, and SSH.

The tester then applies policy. Production database hosts are excluded from deep probing by the rules of engagement. Lab hosts with anonymous FTP are probed further because the client asked for configuration review. Two hosts expose a web administration panel on port 8080. The tester records the version and the authentication boundary. One panel allows unauthenticated access to a status page. That is a configuration fact.

The tester writes the service inventory with columns for host, port, service, version, method, confidence, and boundary. The inventory becomes the input for vulnerability analysis. [[Introduction-to-Vulnerability-Analysis]] explains how each row is checked against advisories. A row with low confidence is checked first, because it may hide a critical service. A row with a known version is checked against vendor bulletins.

This example shows why structured output matters. A prose list of 1,400 ports is unusable. A table with seven columns supports sorting, filtering, and review. It also supports a clean handoff when another tester takes over.

## 5. Advanced Practice: Boundaries, Misconfigurations, and Enterprise Use

Authentication boundaries are the most important advanced topic here. Consider an FTP service. With no credentials, a tester sees a greeting. With anonymous access, the tester may see a directory listing. With valid credentials, the tester sees the full file tree. Each level requires a different authorization statement. The report must state which level produced each finding.

Misconfigurations are common enumeration results. A directory listing enabled on a web server, an SNMP community string set to public, an LDAP directory allowing anonymous bind, or a database accepting connections from any address. Each is a configuration fact that the tester records. Whether it becomes a vulnerability depends on context. [[Enumeration-Result-Analysis]] explains that judgment.

Enterprise use adds scale and policy. A large engagement may involve hundreds of services. Testers store results in a structured format so they can sort by service type. They prioritize services that are exposed to untrusted networks. They avoid probing production databases with aggressive requests, because a malformed query can cause load. The rules of engagement often name protected systems.

Modern defenses include service hardening, banner suppression, and rate limiting. A hardened SSH server may still reveal its version. A web application firewall may block unusual probes. The tester adapts by using standard requests and by accepting that some services cannot be identified. An unknown service is a legitimate result. It should be recorded as unidentified, not guessed.

Container environments complicate identification. A container may expose a service on a high port that maps to a standard internal port. The external probe sees the mapped port. The registry hint fails. The protocol probe still works because the service speaks its own protocol. The tester records the vantage point and the mapping.

The handoff to vulnerability analysis is the purpose of this phase. A service name and version enable a targeted advisory check. [[Introduction-to-Vulnerability-Analysis]] explains the handoff. [[False-Positives-and-False-Negatives]] explains how a wrong version produces a wrong finding. [[CVSS-v4.0]] explains scoring after verification.

Trade-offs:

| Approach | Benefit | Limitation |
|---|---|---|
| Registry only | Instant | Unreliable |
| Banner only | Fast | Can be changed |
| Full probes | Accurate | Slower and logged |
| Authenticated probes | Deepest | Needs credentials and policy |

Research directions include protocol fingerprinting with machine learning and passive service identification from traffic mirrors. These methods reduce active traffic. They remain supplementary because the tester must confirm facts before reporting them.

## Cross-References

- Module overview: [[Introduction-to-Enumeration]]
- Lead-in: [[Port-Enumeration]], [[TCP-Enumeration]], [[UDP-Enumeration]]
- Depth: [[Version-Detection]], [[Banner-Grabbing]], [[Operating-System-Fingerprinting]]
- Protocol specifics: [[SSH-Enumeration]], [[FTP-Enumeration]], [[SMTP-Enumeration]], [[HTTP-and-HTTPS-Enumeration]], [[LDAP-Enumeration]], [[SMB-Enumeration]], [[Database-Enumeration]]
- Quality: [[False-Positives-and-False-Negatives]], [[Enumeration-Result-Analysis]]
- Automation: [[Enumeration-Automation]]

## References

- [Nmap Reference Guide: Service and Version Detection](https://nmap.org/book/version-detect.html) — Nmap Project. Accessed 2026-11-26.
- [MITRE ATT&CK T1007: System Service Discovery](https://attack.mitre.org/techniques/T1007/) — MITRE. Accessed 2026-11-26.
- [MITRE ATT&CK T1046: Network Service Discovery](https://attack.mitre.org/techniques/T1046/) — MITRE. Accessed 2026-11-26.
- [Service Name and Transport Protocol Port Number Registry](https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xhtml) — IANA. Accessed 2026-11-26.
- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793) — IETF. 1981. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/latest/) — OWASP. Accessed 2026-11-26.
- [NIST Special Publication 800-115](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. 2008. Accessed 2026-11-26.
- [Nmap Reference Guide: Version Detection Details](https://nmap.org/book/vscan-technique.html) — Nmap Project. Accessed 2026-11-26.
