---
title: Technology Fingerprinting Scenario
aliases:
  - Technology Fingerprinting Lab Exercise
tags:
  - penetration-testing
  - practice-scenario
  - reconnaissance
  - fingerprinting
type: scenario
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Module 10 Practice Scenarios
difficulty: Beginner
---

# Technology Fingerprinting Scenario

This scenario teaches you to identify technologies from observable clues. You read HTTP headers, TLS certificate details, and page source from a local lab web server. You do not probe or exploit anything. The goal is a technology inventory with honest confidence levels.

> [!info]+ Key idea
>
> A technology fingerprint is a clue, not a proof. Headers and pages can be changed by administrators. Confirm a guess with at least two independent signals before you record it as likely.

Code validation label: NOT_TESTED. Commands were reviewed against official documentation but were not executed in a live lab during writing.

---

## Scenario Title

Technology Identification of a Fictional Lab Web Service From Passive Observations.

Fingerprinting means recognizing a product from its observable behaviour. A web server may reveal its name in a header. A certificate may list the organization and subject names. A page may include script file names that belong to a known framework. Each clue has a different strength.

In this lab the target is a local server at 10.10.20.40. The authorization covers reading headers, reading one page, and reading the TLS certificate. It does not cover scanning or login attempts. The fictional domain is `academy.range.example`.

---

## Difficulty Level

| Attribute | Value |
|---|---|
| Overall difficulty | Beginner |
| Prior knowledge needed | Basic HTTP idea: request and response |
| New concepts introduced | HTTP header, TLS certificate, subject alternative name, banner, fingerprint confidence |
| Technical risk in lab | Very low. Read-only requests to a local server |

The commands are short. The reasoning is careful. A student must avoid the temptation to declare a product from a single header. Professional testers treat fingerprinting as a probability exercise.

---

## Estimated Completion Time

| Activity | Time |
|---|---|
| Read the brief and check network isolation | 15 minutes |
| Collect HTTP headers | 30 minutes |
| Inspect the TLS certificate | 30 minutes |
| Read page source for clues | 40 minutes |
| Correlate clues and write the inventory | 45 minutes |
| Total | About 160 minutes |

Allow more time if Transport Layer Security (TLS) terminology is new. TLS is the protocol that encrypts web traffic. A certificate is a signed document that binds a name to a public key.

---

## Learning Objectives

After finishing this scenario you can:

1. Explain what a fingerprint is in one sentence.
2. Use `curl -I` to read response headers from a lab server.
3. Describe what the `Server` and `X-Powered-By` headers may reveal.
4. Read a TLS certificate with `openssl s_client` and identify subject names.
5. Explain what subject alternative names (SANs) are used for.
6. Find framework clues in page source without executing scripts.
7. Assign a confidence level to each technology guess.
8. Explain why some fingerprints are deliberately misleading.

---

## Background Story

Aster Range Academy runs a fictional student portal. The academy wants to know what an outside observer can learn about the portal stack. They are not asking for a vulnerability assessment. They want a short inventory of visible technologies.

Your team holds authorization AUTH-2026-11-024. It permits HTTP GET and HEAD requests to 10.10.20.40 on ports 80 and 443. It permits reading the certificate. It forbids scanning other ports, sending login forms, and contacting any public system.

The instructor has configured the server with a mix of real and misleading clues. Some headers are accurate. Some are changed on purpose. Your report must separate what is observed from what is inferred.

---

## Lab Architecture

The lab uses a student VM and a target VM on an isolated network. The target runs a local web server with a self-signed certificate. A self-signed certificate is signed by its own key rather than a trusted public authority. It is normal in a lab.

```mermaid
flowchart TD
  A["Student VM 10.10.20.10"] --> B["Isolated lab switch"]
  B["Isolated lab switch"] --> C["Target VM 10.10.20.40"]
  C["Target VM 10.10.20.40"] --> D["HTTP service port 80"]
  C["Target VM 10.10.20.40"] --> E["HTTPS service port 443"]
  E["HTTPS service port 443"] --> F["Self-signed lab certificate"]
  D["HTTP service port 80"] --> G["HTML page and headers"]
```

The diagram shows two listeners on the target. Port 80 serves plain HTTP. Port 443 serves HTTPS, which is HTTP inside TLS. The certificate contains subject names. The HTML page may contain script references. You read both.

---

## Required Software

| Software | Purpose | Availability and licence status on 2026-11-26 |
|---|---|---|
| `curl` | Send HEAD and GET requests | Preinstalled on most Linux systems. Verify package version. |
| `openssl` | Inspect the TLS certificate | Free open-source toolkit. Confirm package name and version in your distribution. |
| `grep` | Search page source | Standard Unix utility. Available through WSL on Windows. |
| Text editor | Build the inventory | Any local editor. No licence concern. |

Do not install a web fingerprinting scanner for this exercise. Automated tools are useful later with broader authorization. Here they would hide the reasoning you need to learn.

---

## Network Topology

| Host | Address | Role |
|---|---|---|
| Student VM | 10.10.20.10 | Observation workstation |
| Target VM | 10.10.20.40 | Hosts lab web service |
| Isolated network | 10.10.20.0/24 | No internet gateway |
| Fictional name | `academy.range.example` | Resolves to 10.10.20.40 in the lab zone |

Confirm that the name resolves to the lab address before you connect. Use `dig @10.10.20.53 academy.range.example A`. If it resolves elsewhere, stop and fix the resolver.

The certificate in this lab is self-signed. Your client will warn about trust. That warning is expected. It is not a vulnerability finding in this scenario. It is a property of a local test certificate.

---

## Scope and Authorization

> [!warning]+ Authorization boundary
>
> Send requests only to 10.10.20.40 ports 80 and 443. Do not scan other ports. Do not submit forms. Do not follow links outside the lab. Do not contact public servers.

Authorization AUTH-2026-11-024 states:

- Authorized assets: the HTTP and HTTPS listeners on 10.10.20.40.
- Authorized actions: HEAD requests, GET requests for the front page, and certificate inspection.
- Authorized window: the practical session.
- Prohibited actions: port scanning, authentication attempts, form submission, and public network access.
- Data handling: keep output in the course folder.
- Emergency stop: instructor can pause the exercise.

Write the authorization reference on your inventory. A technology guess without a recorded source and authorization is not a finding.

---

## Initial Conditions

Check the following before you begin:

1. The student VM can reach 10.10.20.40 on TCP port 80 and TCP port 443.
2. The lab resolver maps `academy.range.example` to 10.10.20.40.
3. Your evidence folder is empty.
4. The inventory template has columns for observation, source, inference, and confidence.
5. The target VM is at the instructor's clean snapshot.

A failure to reach port 443 is common when the lab image has not finished starting. Wait and retry once. If it still fails, ask the instructor. Do not assume a firewall rule and start scanning.

---

## Starting Information

```text
Engagement: ATR-2026-024
Client: Aster Range Academy (fictional)
Target: academy.range.example / 10.10.20.40
Authorization: AUTH-2026-11-024
Permitted: HTTP HEAD, HTTP GET of front page, TLS certificate read
Deliverable: technology inventory
```

The brief gives the target and the permitted methods. It does not name the web server or framework. You must infer them from observations.

---

## Reconnaissance Tasks

Start with response headers. A HEAD request asks the server for headers without downloading the page body.

```bash
curl -I http://10.10.20.40/
```

Purpose: read HTTP response headers over plain HTTP. Privileges: none. Expected output includes a status line, a `Server` field, and several other headers. This output is illustrative, not captured from a real run. The `Server` field is a self-reported value. Administrators can change it. Treat it as a clue with medium confidence.

Repeat the request over HTTPS so you can compare.

```bash
curl -k -I https://10.10.20.40/
```

Purpose: read headers over TLS. The `-k` flag tells `curl` to accept a self-signed certificate. Use it only in this lab. In production, `-k` hides a real trust problem and should not be used. Expected output should look similar to the HTTP response.

Now inspect the certificate. The `s_client` subcommand opens a TLS connection and prints certificate data. Pipe the output to `openssl x509` to read it in text form.

```bash
echo | openssl s_client -connect 10.10.20.40:443 -servername academy.range.example 2>/dev/null | openssl x509 -noout -text | grep -A2 -i 'Subject Alternative Name'
```

Purpose: print subject alternative names from the lab certificate. Dependency: `openssl`. The `-servername` flag sends the fictional name during the handshake. Expected output lists one or more DNS names. These names are clues about how the service is addressed. This output is illustrative.

A short note on the handshake helps here. When a client connects to a TLS service, it sends the name it wants in a field called Server Name Indication (SNI). The server can return different certificates for different names. That is why the `-servername` flag matters. If you omit it, you may see a default certificate that lists different names. In this lab both forms should work. In a real engagement the difference can reveal which names a server actually serves. Record which form you used in your evidence header so a reviewer can repeat the check.

Read the certificate validity dates and issuer as well.

```bash
echo | openssl s_client -connect 10.10.20.40:443 2>/dev/null | openssl x509 -noout -issuer -dates -subject
```

Purpose: display issuer, validity window, and subject. Expected output shows a fictional issuer and dates. A self-signed certificate usually has the same value in issuer and subject. That is a lab property, not a client-facing flaw.

Finally, read the page source without executing scripts. `curl` downloads the raw HTML.

```bash
curl -s http://10.10.20.40/ | grep -iE 'script src|generator|stylesheet'
```

Purpose: find references that suggest a framework or template. Expected output may include script file names and style sheet paths. A file named after a framework is a clue. A generic file name proves nothing.

---

## Enumeration Tasks

Enumeration here means organizing observations. Do not expand the request set beyond the authorization.

Build four observation groups:

1. Server-related headers such as `Server`.
2. Technology-related headers such as `X-Powered-By`.
3. Certificate fields such as subject and subject alternative names.
4. Page source references such as script paths.

For each group write exactly what you observed. Do not upgrade an observation into an inference in the same line. For example, write "header value is `lab-web/1.2`" as an observation. Write "web server product may be `lab-web`" as a separate inference.

Compare the HTTP and HTTPS headers. If they differ, record both. A difference may mean that two different services answer on the two ports. It may also mean that the lab instructor changed one header on purpose.

Count how many independent clues support each technology guess. One clue gives low confidence. Two different kinds of clues give medium confidence. Three or more give high confidence, but only if no clue contradicts the others.

Independence matters as much as count. Two headers that both come from the same application configuration are one source, not two. A header value and a script path from the same page are also related. Genuine independence means the clues come from different mechanisms. A header plus a certificate field plus a page reference are three mechanisms. Recording the mechanism beside each clue makes this judgement visible to a reviewer. Without it, a reader cannot tell why you assigned a confidence level.

---

## Vulnerability Analysis Tasks

Technology identification is not vulnerability identification. A product name does not prove a flaw. Write questions for the next phase.

Valid questions include:

- Does the server version in the header match a known release?
- Are any script paths tied to a component with public advisories?
- Does the certificate include names that were not part of the brief?

Invalid conclusions include:

- The server is vulnerable because it reveals its name.
- The self-signed certificate is a critical risk for the client.
- The framework is outdated.

Header disclosure is a low-impact information exposure. In a lab it is intentional. Real assessments weigh it against business context. State the observation and stop.

---

## Exploitation Validation Tasks

No exploitation is authorized or performed. You read public responses. You did not send a payload or attempt authentication.

Record "no exploit executed" in your notes. If a later exercise allows validation on this host, it will have a separate authorization and a separate scenario. Do not carry assumptions from one exercise into another.

---

## Privilege Analysis Tasks

Not applicable. You connected as an anonymous client. You hold no account and no session. There is no privilege boundary to evaluate.

Write a short note saying that no credentials were supplied and no session cookie was stored. This detail matters because browser tools often keep cookies automatically. `curl` without a cookie jar does not.

---

## Evidence Collection Tasks

Save each command output to a file before you interpret it.

```text
evidence/
  http-headers.txt
  https-headers.txt
  certificate.txt
  page-source-hits.txt
  inventory.md
```

Purpose: preserve raw observations. Add a header comment with the command, the target, the date, and the authorization reference. Do not edit the body of a raw file.

If you use a browser instead of `curl`, save a screenshot of the header view. Label the screenshot as illustrative if you created it from lab data. Remove any personal data from the screenshot before saving it.

Your inventory file holds interpretations. Keep it separate from raw evidence. A reviewer should be able to rebuild the inventory from the raw files.

---

## Reporting Tasks

Write the inventory with four columns: technology guess, supporting observations, confidence, and alternative explanation. The last column prevents overconfidence. A header value may be changed. A script path may be copied from another project.

Add a methods paragraph. State that only HEAD and GET requests were used. State that no forms were submitted. Include the authorization reference.

Add a limitations paragraph. Say that fingerprinting from headers is unreliable because values can be modified. Say that a self-signed lab certificate is expected and is not treated as a production finding.

Peer-review by asking a classmate to find one guess that has only one clue. Lower its confidence or remove it.

---

## Expected Observations

A correct submission lists a small number of technologies. Each guess has at least one exact observation. At least one guess should be marked low confidence because the clue came from a single source.

You should see a `Server` header or a similar self-reported field. You should see certificate subject names. You may see a script path that suggests a framework. You should not see a verified product version unless two clues agree.

You should not report a vulnerability. If your inventory contains the word "critical", revisit the task. The goal is identification, not impact rating.

---

## Hints

Use HEAD before GET. It gives you the header set with less data.

Write observations in the exact words the tool returned. Paraphrasing loses detail that may matter later.

Compare HTTP and HTTPS. Differences are often intentional in this lab.

Treat `-k` as a lab-only exception. Never carry that habit into a real engagement.

A script file name is weaker evidence than a certificate subject name. Both are weaker than a version string confirmed by two sources.

---

## Common Mistakes

Declaring a product from one header. Headers are easy to change.

Using `-k` outside the lab. It disables the check that protects real users.

Treating a self-signed lab certificate as a production finding. The lab certificate is a tool, not a weakness.

Submitting the login form to "see what happens". That is outside the authorization.

Scanning extra ports. The brief names two ports. Stay on them.

Mixing observation and inference in one sentence. Keep them separate so a reviewer can follow your logic.

---

## Cleanup Instructions

1. Save all five evidence files.
2. Close browser tabs that point to the lab target.
3. Delete any cookie file you created with browser tools. `curl` without a cookie jar creates none.
4. Restore the student VM snapshot if requested.
5. Confirm that no request was sent to a public system.
6. Do not publish the inventory outside the course.

```powershell
Get-ChildItem C:\labs\atr-2026-024\evidence | Select-Object Name,Length
```

Purpose: verify evidence files on a Windows student machine. Privileges: none. Expected output lists five files. This output is illustrative.

---

## Discussion Questions

1. Why is a `Server` header only a clue and not proof?
2. What can subject alternative names tell you about a service?
3. Why did the lab use a self-signed certificate?
4. How many independent clues do you need before calling a guess likely?
5. What is the risk of using `curl -k` in a real assessment?
6. Why must observation and inference be written separately?
7. How would you confirm a framework guess with broader authorization?

---

## Further Learning Resources

- [[Technology-Fingerprinting-Recon]] — theory of fingerprint signals.
- [[HTTP-Metadata-Analysis]] — headers and metadata interpretation.
- [[curl-for-Reconnaissance]] — detailed command reference.
- [[openssl-for-Certificate-Inspection]] — certificate reading with `openssl`.
- [[Reconnaissance-Data-Correlation]] — combining weak signals.
- `07-Web-Security/` — HTTP internals and browser behaviour.

The full answer is withheld from this beginner scenario. The instructor solution set explains which clues were real and which were changed on purpose.

---

## References

- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) — IETF. 2022. Accessed 2026-11-26.
- [RFC 5280 — Internet X.509 Public Key Infrastructure Certificate Profile](https://www.rfc-editor.org/rfc/rfc5280) — IETF. 2008. Accessed 2026-11-26.
- [RFC 6125 — Representation and Verification of Domain-Based Application Service Identity](https://www.rfc-editor.org/rfc/rfc6125) — IETF. 2011. Accessed 2026-11-26.
- [curl Documentation](https://curl.se/docs/) — curl Project. Accessed 2026-11-26.
- [OpenSSL Documentation](https://docs.openssl.org/) — OpenSSL Project. Accessed 2026-11-26.
- [RFC 1918 — Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918) — IETF. 1996. Accessed 2026-11-26.
- [NIST SP 800-115 — Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. 2008. Accessed 2026-11-26.
