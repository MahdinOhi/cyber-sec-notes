---
title: Version Detection
aliases:
  - Service Version Fingerprinting
  - Software Version Identification
tags:
  - penetration-testing
  - enumeration
  - fingerprinting
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Enumeration Concepts
difficulty: intermediate
---

# Version Detection

> [!info]+ Key idea
>
> Version detection determines the software release behind an open port by sending protocol probes and matching replies to known signatures. The result is a lead for vulnerability analysis, never proof of a vulnerability by itself.

> [!warning]+ Authorized labs only
>
> Probe only lab systems you own or systems with written permission. Some probes complete connections and appear in application logs. Do not send malformed traffic to production services.

## 1. Fundamentals: Why Versions Matter

A service name alone is a weak fact. Knowing that port 443 runs a web server does not tell a tester whether the installation is current. A version narrows the question. An Apache HTTP Server 2.4.57 installation has a different advisory history from a 2.4.49 installation. Version detection is the phase that produces that detail.

Version detection answers three questions. What product is running? Which release is installed? How confident is the observation? The third question is often forgotten. A version guessed from a banner is weaker than a version confirmed by a protocol handshake. The tester records the method with the result.

The word version covers several related ideas. The major version is the top number in a release string. The minor version is the second number. The patch level is a later number or letter. The build is a compiled identifier, often tied to a vendor. A distribution suffix such as `Ubuntu-3` tells the tester who packaged the software. All of these details can matter when checking an advisory.

Version detection differs from service identification. Service identification names the product family. Version detection resolves the exact release. The two often happen in one scan, but they are logically separate. [[Service-Enumeration]] covers identification. [[Banner-Grabbing]] covers the simplest form of version evidence.

Use cases include vulnerability research, patch verification, asset management, and lab exercises. A tester who finds an old version checks whether the client has applied the fix. A defender who inventories versions can prioritize patching. A student can build a lab with two versions of the same service and practice distinguishing them.

A critical rule comes first. A version string does not prove that a vulnerability exists. Vendors backport security fixes. A package may report an old version but contain the patched code. A banner may be changed by an administrator. The tester treats a version as a hypothesis and verifies it before reporting a finding. [[False-Positives-and-False-Negatives]] explains the error in detail.

### Historical Context and Terminology

Early scanners relied almost entirely on banners. A tester connected with telnet and read whatever text appeared. That worked when services announced themselves clearly. It failed when a service waited for a specific command or when an administrator changed the banner. Modern scanners ship a database of probes and signatures. The database is updated as new products appear. This history explains why the tester must understand both methods. A banner is still useful, but it is only one input.

Version terminology can confuse beginners. The release string names the product version chosen by the upstream developer. The package revision names the distribution's build of that release. The patch level names a specific fix set. A single string may contain all three. A tester who records only the first number loses information. The full string belongs in the evidence notes.

A signature is a pattern that identifies a reply. It may be an exact string, a regular expression, or a sequence of responses across several probes. A probe is the request that triggers the reply. The scanner pairs probes with signatures. The tester does not need to memorize the database. The tester needs to understand that a match is a comparison, not a proof.

## 2. Core Theory: Probes, Signatures, and Confidence

Scanners detect versions with a probe database. Each probe is a request that a known service will answer in a distinctive way. Each signature describes the expected reply. The scanner sends a probe, reads the reply, and compares it with signatures. A match produces a product name and version.

The process begins with a null probe. The scanner opens a connection and reads any data the service sends immediately. Many services announce themselves. SSH and FTP do this. If no data arrives, the scanner sends a generic probe such as a newline or an HTTP request. The reply narrows the candidate set. The scanner then sends protocol-specific probes to confirm.

Confidence depends on how distinctive the reply is. A generic `200 OK` matches many services, so confidence is low. A reply containing a unique product string and version has high confidence. Some scanners report a numerical confidence value. That value is a tool-specific estimate, not a universal truth. The tester records it and also applies judgment.

Version detection can be unauthenticated or authenticated. Unauthenticated detection uses only public replies. It is safe and fast but may be shallow. Authenticated detection logs in with credentials supplied by the client and reads version data from inside the service. It is deeper and more reliable but requires policy approval. The report must state which method produced each version.

The relationship to vulnerability analysis is direct but conditional. A version enables a targeted advisory lookup. The lookup still needs a configuration check. A vulnerable version may not be exploitable if the affected feature is disabled. A patched version may still be vulnerable if the fix was incomplete. The tester verifies before assigning a score. [[Introduction-to-Vulnerability-Analysis]] explains the handoff. [[CVSS-v4.0]] explains scoring after verification.

The following diagram shows the detection workflow.

```mermaid
flowchart TD
  A["Open port from scan"] --> B["Read initial banner"]
  B --> C{"Banner identifies version"}
  C -->|Yes| D["Record version with banner method"]
  C -->|No| E["Send generic probe"]
  E --> F["Send protocol-specific probes"]
  F --> G["Compare reply with signatures"]
  G --> H{"Signature match found"}
  H -->|Yes| I["Record version with probe method"]
  H -->|No| J["Record version as unknown"]
  D --> K["Verify before vulnerability claim"]
  I --> K
  J --> K
```

The diagram includes an explicit unknown branch. An unknown version is a valid result. Guessing to avoid an unknown is not.

### Confidence and Evidence Strength

Confidence has two sources. The first is the tool's signature match. A distinctive reply produces a high score. A generic reply produces a low score. The second source is corroboration. When a raw banner and a protocol probe agree, the fact is stronger than either alone. When they disagree, the tester records the conflict and investigates.

Evidence strength also depends on timing. A version observed at the start of an engagement may change during it if the client deploys a patch. A tester rechecks important versions before writing findings. The recheck is quick and prevents an embarrassing report. It also demonstrates professional care.

A low-confidence version is not useless. It is a lead. The tester can ask the client to confirm the installed package, or perform an authenticated check if policy allows. The lead is recorded with its limitation. Silence about the limitation would turn a lead into a false claim.

## 3. Technical Internals: How Replies Become Versions

Different protocols expose version data in different places. Understanding those places helps the tester interpret output.

HTTP servers often send a `Server` header with a product and version. Application frameworks may add an `X-Powered-By` header. These headers are easy to read but easy to change. A web application firewall may rewrite them.

SSH servers send a version string in the first packet, formatted as `SSH-2.0-OpenSSH_8.9p1`. The protocol requires this exchange before encryption begins. That makes SSH version detection unusually reliable without authentication. [[SSH-Enumeration]] explains the exchange in detail.

FTP servers send a 220 greeting that often includes the server name and version. Some servers deliberately omit the version. [[FTP-Enumeration]] covers this behavior.

SMTP servers send a 220 greeting and answer the `EHLO` command with a list of extensions. The greeting may include the product. The extension list may reveal the mail transfer agent. [[SMTP-Enumeration]] covers the exchange.

Database servers vary. MySQL sends a binary handshake packet containing a version string. PostgreSQL sends an error or a startup response that may reveal the release. Microsoft SQL Server returns a pre-login response with version information. [[Database-Enumeration]] explains these protocols.

TLS (Transport Layer Security) does not carry a server version in the handshake by default. The certificate may reveal an organization name. The cipher suite order may hint at a library, but this is weak evidence. HTTP over TLS requires a request after the handshake to read headers.

The table below summarizes method strength.

| Method | Evidence strength | Main limitation |
|---|---|---|
| Initial banner | Medium | Easily changed |
| HTTP headers | Medium | Can be rewritten |
| Protocol handshake | High for some protocols | Not all protocols expose version |
| Authenticated query | High | Needs credentials and approval |
| TLS certificate | Low for software version | Reveals identity, not release |

Probe mechanics matter for safety. A protocol-valid probe is a normal request. A malformed probe can crash a fragile service. Professional scanners use conservative probes by default. The tester increases intensity only in a lab and only with authorization. On a production system, the rules of engagement may prohibit aggressive probes.

Version parsing needs care. A string such as `2.4.57-1ubuntu2` contains an upstream version and a distribution revision. An advisory may apply to upstream 2.4.57 but the distribution may have backported a fix. The tester records the full string and checks the vendor advisory, not only the upstream bulletin.

### TLS and Encrypted Services

Encrypted protocols hide most version detail. TLS negotiates a cipher suite and exchanges certificates before application data flows. The certificate subject may name the organization. It rarely names the software release. The cipher suite order may hint at an OpenSSL build, but that inference is weak. The tester should not present it as a version.

HTTP over TLS is a special case. The scanner completes the TLS handshake and then sends an ordinary HTTP request. If the server responds, headers may reveal the product. If the server requires client certificates or rejects the request, the tester sees only TLS metadata. The result is recorded as TLS detected, version unknown. [[HTTP-and-HTTPS-Enumeration]] explains the workflow in detail.

Other encrypted services behave similarly. SMTP over TLS, IMAP over TLS, and LDAP over TLS all hide the application layer until the handshake completes. Version detection then depends on what the service exposes before or after encryption. A tester who understands this limit avoids overclaiming.

## 4. Practical Implementation: Version Detection in a Lab

The lab uses `192.168.56.0/24` with a target VM at `192.168.56.10`. Open ports are already known from [[Port-Enumeration]]. A snapshot exists. The lab is isolated.

```bash
# Version detection on known open ports.
nmap -sV -p 22,80,443,3306 192.168.56.10

# Increase probe intensity in the lab only.
nmap -sV --version-intensity 5 -p 22,80 192.168.56.10

# Read an SSH banner directly for corroboration.
nc -nv 192.168.56.10 22
```

Purpose: `-sV` enables version detection. `--version-intensity` controls how many probes are sent. Higher values try more probes and produce more logs. The netcat command reads the raw banner for comparison. Full tool documentation is in `05-Linux-and-Ethical-Hacking-Tools/`.

Privileges: version probes use ordinary connections and do not need raw sockets. If the preceding port scan used SYN, that step needed root. The version step does not.

Expected output: the scan reports port 22 as OpenSSH with a version string, port 80 as an HTTP server with a version, port 443 as TLS with a service guess, and port 3306 as MySQL with a version. The netcat step prints the SSH version line. All output described here is illustrative. No live execution occurred.

Interpretation rules:

- Compare scanner output with the raw banner where possible.
- Record the confidence value, but do not treat it as proof.
- Mark port 443 as unidentified if only TLS is visible and no HTTP request was allowed.
- Keep the complete version string in the notes.

Common errors:

| Error | Effect | Correction |
|---|---|---|
| High intensity on a fragile service | Service error or crash | Use default intensity in labs |
| Trusting a changed banner | Wrong version recorded | Corroborate with a second method |
| Reporting a CVE from version alone | False positive | Verify advisory and configuration |
| Ignoring the distribution suffix | Wrong patch status | Check vendor advisory |

Troubleshooting: if no versions are returned, confirm the ports are open and that probes are allowed. If results conflict between tools, prefer the method that completed a protocol handshake. If a service returns an error page, note that the probe was invalid for that version and try a standard request.

Defensive relevance: version probes generate completed connections and application logs. A web server records the requests. An SSH server records connections that end before authentication. A defender can alert on repeated version-style requests from one address. In a purple-team lab, the tester provides the probe list so the blue team can tune detection.

### Worked Lab Interpretation

Imagine a lab scan that reports port 80 as `Apache httpd 2.4.57` and port 22 as `OpenSSH 8.9p1 Ubuntu-3`. A raw banner check confirms the SSH string. The tester writes two evidence entries. Each entry names the port, the version, the method, and the confidence. The tester then checks the vendor advisories for those releases. Finding a relevant advisory, the tester notes it as a candidate and records the configuration that would be required for exploitation. No finding is written yet.

The tester then checks the HTTP server more carefully. The header says Apache 2.4.57, but the lab image was built with a backported patch. The tester documents this as a caution and asks the lab owner to confirm the package revision. That step turns a potential false positive into a verified non-issue. The exercise teaches that version detection creates questions, not conclusions.

### Automation Design

A version-detection pipeline needs three inputs. The first is the open-port list from the scan. The second is a map of which probe families suit which ports. The third is the scope list. The pipeline refuses any target outside the scope. It writes every result with a timestamp and a method label. It flags unknown versions for manual review. The note [[Enumeration-Automation]] describes the wider design.

## 5. Advanced Practice: Verification, Automation, and Modern Context

The most important advanced skill is verification. A version becomes a finding only after three checks. First, confirm the version with a second method. Second, check the vendor advisory for the exact product and release. Third, check whether the affected feature is enabled in this configuration. Only then does the tester have a candidate finding. [[Enumeration-Result-Analysis]] describes the full judgment process.

Backporting is the classic false positive. A Linux distribution may keep an old version number while applying a security patch. A scanner that matches only the version reports a vulnerability that is not present. The tester checks the distribution changelog or asks the client for patch evidence. In a lab, the tester can simulate this by documenting a fictional patched package and noting the uncertainty.

Automation makes version detection repeatable. A pipeline reads the open-port list, selects appropriate probes, and stores results in a structured format. The note [[Enumeration-Automation]] explains the pipeline. A good pipeline records the probe method beside each result, so a later reviewer can judge confidence.

Modern context matters. Many services now hide versions by default. Cloud-managed databases may not expose a version string to unauthenticated clients. TLS hides HTTP content until a request is made. Container images may be rebuilt with different patches but the same application version. The tester accepts unknown results and asks the client for configuration data where allowed.

Prioritization uses external data. CISA KEV (Known Exploited Vulnerabilities Catalog) identifies vulnerabilities observed in active exploitation. Its entry count changes daily, so a tester never quotes a fixed number. EPSS (Exploit Prediction Scoring System) estimates the probability that a vulnerability will be exploited. Both sources help decide which version-related leads deserve verification first. The tester cites them with the access date. [[Introduction-to-Vulnerability-Analysis]] explains prioritization. [[CISA-KEV-Catalog]] and [[EPSS-and-Exploit-Prediction]] cover the sources in the vulnerability module.

Trade-offs:

| Choice | Benefit | Cost |
|---|---|---|
| Default probes | Safe and quiet | May miss version |
| High intensity | More detail | More logs and load |
| Banner only | Fast | Unreliable |
| Authenticated query | Reliable | Requires credentials and policy |

Research directions include version inference from package metadata, TLS fingerprinting, and passive traffic analysis. These methods produce leads. They do not replace direct confirmation. A professional report states how each version was obtained.

The final rule is simple. Record the string, record the method, and verify the claim. A version that is recorded and verified supports a finding. A version that is guessed and reported unsupported damages trust. The extra minutes spent on verification are the difference between a professional assessment and a scanner dump.

A final habit is to write the version string exactly as it appeared. Trimming a distribution suffix or shortening a build tag removes information that the client may need. The full string is the evidence. A shorter summary can follow it in the analysis section.

## Cross-References

- Lead-in: [[Service-Enumeration]], [[Port-Enumeration]]
- Related fingerprinting: [[Banner-Grabbing]], [[Operating-System-Fingerprinting]]
- Protocol detail: [[SSH-Enumeration]], [[FTP-Enumeration]], [[SMTP-Enumeration]], [[HTTP-and-HTTPS-Enumeration]], [[Database-Enumeration]]
- Quality: [[False-Positives-and-False-Negatives]], [[Enumeration-Result-Analysis]]
- Automation: [[Enumeration-Automation]]
- Next phase: [[Introduction-to-Vulnerability-Analysis]], [[CVSS-v4.0]], [[CISA-KEV-Catalog]], [[EPSS-and-Exploit-Prediction]]

## References

- [Nmap Reference Guide: Service and Version Detection](https://nmap.org/book/version-detect.html) — Nmap Project. Accessed 2026-11-26.
- [Nmap Reference Guide: Version Detection Techniques](https://nmap.org/book/vscan-technique.html) — Nmap Project. Accessed 2026-11-26.
- [CISA Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) — CISA. Accessed 2026-11-26.
- [FIRST EPSS](https://www.first.org/epss/) — FIRST. Accessed 2026-11-26.
- [MITRE CVE](https://www.cve.org/) — MITRE. Accessed 2026-11-26.
- [NIST Special Publication 800-115](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. 2008. Accessed 2026-11-26.
- [RFC 4253: The Secure Shell Transport Layer Protocol](https://www.rfc-editor.org/rfc/rfc4253) — IETF. 2006. Accessed 2026-11-26.
- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) — IETF. 2022. Accessed 2026-11-26.
