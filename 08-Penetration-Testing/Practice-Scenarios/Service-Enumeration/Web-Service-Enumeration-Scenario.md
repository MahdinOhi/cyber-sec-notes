---
title: Web Service Enumeration Scenario
aliases:
  - Web Service Enumeration Lab Exercise
tags:
  - penetration-testing
  - practice-scenario
  - service-enumeration
  - web
type: scenario
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Module 10 Practice Scenarios
difficulty: Intermediate
---

# Web Service Enumeration Scenario

This scenario teaches HTTP and HTTPS service enumeration in a local lab. You will read headers, published files, TLS certificate names, and virtual host behaviour. The goal is a service inventory. You will not test application vulnerabilities in this scenario.

> [!info]+ Key idea
>
> A web service publishes more than its front page. Headers, robots files, certificates, and host routing all reveal structure. Enumeration collects that structure. It does not judge it.

Code validation label: NOT_TESTED. Commands were reviewed against official documentation but were not executed in a live lab during writing.

---

## Scenario Title

HTTP Service Structure Mapping of a Local OWASP Juice Shop Instance.

OWASP Juice Shop is an intentionally vulnerable web application used for training. The project publishes it under the MIT licence. That licence position was verified from the project's official licence file on 2026-11-26. The application is intended for local or controlled use. The project documentation warns against exposing it to the public internet.

In this lab the application runs in a container on 10.10.40.41. Authorization AUTH-2026-11-031 covers read-only enumeration. Do not solve challenges or submit attack payloads. That belongs to a later scenario.

---

## Difficulty Level

| Attribute | Value |
|---|---|
| Overall difficulty | Intermediate |
| Prior knowledge needed | HTTP request and response basics |
| New concepts introduced | Virtual host, robots.txt, sitemap, subject alternative name, header analysis |
| Technical risk in lab | Low. Requests are ordinary reads. |

The difficulty comes from breadth. Many small sources must be combined. A careful student builds a map. A rushed student collects random output.

---

## Estimated Completion Time

| Activity | Time |
|---|---|
| Confirm container and licence details | 20 minutes |
| Read HTTP headers and status behaviour | 35 minutes |
| Read published files and metadata | 40 minutes |
| Inspect certificate names and virtual hosts | 40 minutes |
| Write the service inventory | 35 minutes |
| Total | About 170 minutes |

Allow extra time for virtual host testing. The concept is simple but the evidence is subtle. Two different responses for the same address can be important.

---

## Learning Objectives

After finishing this scenario you can:

1. Explain what a virtual host is in a web server.
2. Read response headers with `curl -I` and identify their purpose.
3. Explain what robots.txt and sitemap files are for.
4. Read subject alternative names from a TLS certificate.
5. Test a virtual host with the Host header in an authorized lab.
6. Distinguish enumeration from vulnerability testing.
7. Record observed structure without claiming a weakness.
8. State the defensive value of access logs for web enumeration.

---

## Background Story

Aster Range Academy hosts a training web application for students. The academy wants to know what structure an outside observer can map before any attack. Authorization AUTH-2026-11-031 permits GET and HEAD requests to the local application on 10.10.40.41. It forbids challenge solving, payload submission, and scanning other hosts.

Your team must produce a web service inventory. It should list the observed host names, headers, published files, and certificate names. It must not contain a vulnerability rating.

The instructor has configured two virtual hosts on the same container. One is the default application. The other exposes a small documentation page. The second host is the main lesson. A host name that is not the default can still reach a service.

---

## Lab Architecture

The lab uses a student VM and a container running the training application. The container listens on TCP port 8080 on the lab host address. A local TLS terminator listens on port 8443 with a self-signed certificate. The virtual switch has no internet gateway.

```mermaid
flowchart TD
  A["Student VM 10.10.40.10"] --> B["Isolated lab switch"]
  B["Isolated lab switch"] --> C["Lab host 10.10.40.41"]
  C["Lab host 10.10.40.41"] --> D["Container port 8080 HTTP"]
  C["Lab host 10.10.40.41"] --> E["TLS port 8443"]
  D["Container port 8080 HTTP"] --> F["Default virtual host"]
  D["Container port 8080 HTTP"] --> G["Documentation virtual host"]
  E["TLS port 8443"] --> H["Local certificate with SANs"]
```

The diagram shows two virtual hosts behind one listener. The Host header decides which one answers. The TLS listener exposes names through the certificate. Both are legitimate enumeration sources.

---

## Required Software

| Software | Purpose | Availability and licence status on 2026-11-26 |
|---|---|---|
| OWASP Juice Shop | Target application | MIT licence verified from official licence file on 2026-11-26. Run locally only. |
| Docker or Podman | Run the local container | Free community editions. Confirm current terms from the vendor. |
| `curl` | Send HTTP and HTTPS requests | Preinstalled on most Linux systems. Verify package version. |
| `openssl` | Read the local certificate | Free open-source toolkit. Confirm package availability. |

Verify the availability of the Juice Shop container image from the official project registry before the session. Image names and tags can change. Record the image reference you used in your evidence header. If the image is unavailable, use the instructor's supplied image instead.

The project warns that Juice Shop is deliberately vulnerable. Never bind it to a public interface. Keep the port mapping on the lab address only.

---

## Network Topology

| Host | Address | Role |
|---|---|---|
| Student VM | 10.10.40.10 | Enumeration workstation |
| Lab host | 10.10.40.41 | Runs container and TLS terminator |
| HTTP port | 8080 | Application listener |
| HTTPS port | 8443 | Local TLS listener |
| Isolated network | 10.10.40.0/24 | No internet gateway |

Confirm the port mapping before you begin. A container mapped to all interfaces could be reachable from the host machine. The instructor should map it to 10.10.40.41 only. Check with `docker ps` or the equivalent command on the lab host.

Confirm that the lab DNS maps the fictional names to 10.10.40.41. Use `dig @10.10.40.53` with the names from the brief.

---

## Scope and Authorization

> [!warning]+ Authorization boundary
>
> Send requests only to 10.10.40.41 ports 8080 and 8443. Do not submit application payloads or challenge answers. Do not scan other ports. Do not contact public web services.

Authorization AUTH-2026-11-031 states:

- Authorized assets: the local web listeners on 10.10.40.41.
- Authorized actions: GET and HEAD requests, header reads, published file reads, certificate reads, and Host header tests for the two named virtual hosts.
- Authorized window: the practical session.
- Prohibited actions: vulnerability payloads, login attempts, form submission, and public requests.
- Data handling: keep output in the course folder.
- Emergency stop: instructor can halt activity.

Reading a page is allowed. Sending a string designed to trigger an application error is not. The line is clear in this scenario. Stay on the read side of it.

---

## Initial Conditions

Confirm these before you start:

1. Your VM has address 10.10.40.10.
2. The container is running and mapped only to the lab address.
3. Ports 8080 and 8443 answer.
4. The lab resolver maps the fictional names to 10.10.40.41.
5. Your evidence folder exists.

If the container is not running, ask the instructor. Do not start it yourself with a public port mapping. A quick start command can accidentally expose a deliberately vulnerable application.

---

## Starting Information

```text
Engagement: ATR-2026-031
Client: Aster Range Academy (fictional)
Target: 10.10.40.41 ports 8080 and 8443
Virtual hosts named in brief: shop.range.example, docs.range.example
Authorization: AUTH-2026-11-031
Deliverable: web service inventory
```

The brief names the two virtual hosts. In other engagements you might discover them from certificate names. Here they are given so you can focus on reading responses.

---

## Reconnaissance Tasks

A quick review of status codes makes output easier to read. A 200 code means the request succeeded. A 301 or 302 code means the server redirected the client. A 403 code means the server understood the request but refused it. A 404 code means the resource was not found. A 500 code means the application failed while handling the request. None of these codes alone proves a vulnerability. They describe the server's response to one request at one moment.

Headers also deserve a short explanation. A content type header says what kind of data the response holds. A content length header says how large it is. A location header gives a redirect target. A server header is self-reported and can be changed. A set of security related headers may show whether the application asks browsers to apply certain protections. In this scenario you record headers. You do not grade them.

Read the response headers from the default host.

```bash
curl -I http://10.10.40.41:8080/
```

Purpose: display HTTP response headers. Expected output includes a status line, a content type, and several headers. This output is illustrative, not captured from a real run. The `Server` header may be generic. A generic value is a hardening choice, not a missing feature.

Read the robots file. A robots file tells well-behaved crawlers which paths to avoid. It is public by design.

```bash
curl -s http://10.10.40.41:8080/robots.txt
```

Purpose: read the published crawler directives. Expected output lists allowed and disallowed paths. This output is illustrative. A disallowed path is not a secret. It is a public hint that an administrator wants crawlers to stay away.

Read the sitemap if one exists.

```bash
curl -s -o sitemap.txt -w '%{http_code}' http://10.10.40.41:8080/sitemap.xml
```

Purpose: request a sitemap and print the status code. The `-w` flag writes the code after the body. Expected output is a three digit code such as 200 or 404. This output is illustrative. A 404 is a valid result. Record it.

Read the TLS certificate names.

```bash
echo | openssl s_client -connect 10.10.40.41:8443 -servername shop.range.example 2>/dev/null | openssl x509 -noout -ext subjectAltName
```

Purpose: print subject alternative names from the lab certificate. Expected output lists DNS names. This output is illustrative. The `-servername` flag sends the name during the handshake. Use it only with the names in the brief.

For tool background, see [[HTTP-and-HTTPS-Enumeration]] and [[curl-for-Reconnaissance]].

---

## Enumeration Tasks

Test the two virtual hosts. A virtual host lets one server answer for several names. The Host header tells the server which name the client wants.

```bash
curl -s -H 'Host: shop.range.example' http://10.10.40.41:8080/ | grep -oiE '<title>[^<]*' | head -n 3
```

Purpose: request the default virtual host and print its page title. Expected output is a title tag. This output is illustrative.

```bash
curl -s -H 'Host: docs.range.example' http://10.10.40.41:8080/ | grep -oiE '<title>[^<]*' | head -n 3
```

Purpose: request the documentation virtual host. Expected output is a different title if the host is configured. This output is illustrative. A different response proves that host routing exists. It does not prove a weakness.

Compare status codes and content length for both hosts. Use `curl -I` with the same Host header. Record differences in a small table. Differences are the evidence of separate configuration.

A virtual host is a server configuration that maps a name to a document root or application. Many sites share one address this way. The client includes the requested name in the Host header. The server reads it and chooses a configuration block. If the name is unknown, many servers fall back to a default block. That is why sending a known alternate name can produce a different page from the same address. It is also why a certificate may list names that never appear on the front page. Both signals are legitimate enumeration sources.

Check a few published metadata paths. Keep the list short and agreed in the brief.

```bash
for path in robots.txt sitemap.xml security.txt .well-known/security.txt; do
  printf '%s ' "$path"
  curl -s -o /dev/null -w '%{http_code}' "http://10.10.40.41:8080/$path"
  printf '\n'
done
```

Purpose: check a small list of public metadata paths and print status codes. Expected output is one code per path. This output is illustrative. Do not expand the list into a brute force scan. That would leave the authorized method.

---

## Vulnerability Analysis Tasks

A structure map is not a vulnerability report. Record facts and questions.

Valid notes include:

- Two host names produce different responses.
- The certificate lists both names.
- A robots file is published.

Invalid notes include:

- The application is vulnerable because it has a debug path.
- The self-signed certificate is a critical flaw.
- The documentation host exposes secrets.

Each invalid note assumes a test you did not run. If a path looks interesting, write a question for a later scenario. Use path text `08-Penetration-Testing/Vulnerability-Analysis/` when you need version research guidance.

---

## Exploitation Validation Tasks

No exploitation is authorized or performed. GET and HEAD requests are read operations. You did not submit a form, send a payload, or attempt authentication.

Record "no exploit executed" in your notes. Juice Shop is designed for challenge solving. That activity belongs to a web assessment scenario with its own authorization. Do not carry over any assumption from this inventory exercise.

---

## Privilege Analysis Tasks

Not applicable. You connected as an anonymous web client. You stored no session cookie. You hold no account.

Write one sentence stating that no credentials were submitted. Add a sentence stating that no cookie jar was used. `curl` does not keep cookies unless you ask it to.

---

## Evidence Collection Tasks

Save raw responses and headers.

```text
evidence/
  headers-default.txt
  robots.txt
  sitemap-status.txt
  certificate-sans.txt
  host-shop.txt
  host-docs.txt
  metadata-codes.txt
  web-inventory.md
```

Add a header comment with the command, target, date, and authorization reference. Do not edit raw bodies. If a request returned an error page, save it as evidence.

Mark all output as illustrative if it came from the lab dataset. Never present invented page titles as captured evidence.

---

## Reporting Tasks

Write the inventory with these parts:

1. Authorization, scope, and target.
2. Listener details and observed headers.
3. Published files and status codes.
4. Certificate names.
5. Virtual host comparison table.
6. Limitations and defensive notes.

Add a defensive note. Web access logs record the Host header, requested path, and status code. Repeated requests to metadata paths from one source can indicate enumeration. Rate limiting and careful log review help. State these as options. Do not claim they are deployed in the lab.

Peer-review by asking a classmate to match one virtual host title to its raw file. If they cannot, fix the report.

State one more limitation. A front page may be generated dynamically, so two requests can return different content without any configuration change. Content length alone is therefore a weak signal. Compare status codes and page titles first. Treat a changing length as a hint that needs a second observation, not as proof of a separate application.

---

## Expected Observations

A correct submission shows two different responses for the two Host headers. It shows certificate names that match the hosts. It shows a robots file and a status code for the sitemap.

You should see at least one 404 from the metadata path list. That is normal. A clean 200 for every path would be suspicious.

You should not see a vulnerability finding. If your inventory contains a severity score, remove it.

---

## Hints

Use `curl -I` before `curl` with a body. Headers often answer the question with less data.

The Host header is just another header. Setting it changes routing without changing the address.

Read certificate names before guessing host names. The certificate may list names the front page never mentions.

Do not expand a short path list into a scan. The brief authorizes specific reads.

Keep output files separate. A reviewer should match each observation to one command.

---

## Common Mistakes

Submitting a challenge payload to Juice Shop. That is out of scope in this exercise.

Scanning every port on the lab host. Only two ports are authorized.

Binding the container to a public interface. The application is deliberately vulnerable.

Treating a robots disallow as a secret. It is a public instruction.

Skipping the limitations section. Header values can be changed by an administrator.

Using a cookie jar without noticing. Cookies create a session context that changes later results.

---

## Cleanup Instructions

1. Save all evidence files.
2. Close browser tabs pointing to the lab host.
3. Delete any cookie jar you created.
4. Confirm the container is still bound only to the lab address.
5. Restore the student VM snapshot if requested.
6. Do not publish the inventory outside the course.

```powershell
Get-ChildItem C:\labs\atr-2026-031\evidence | Select-Object Name,Length
```

Purpose: confirm evidence files exist. Privileges: none. Expected output lists eight files. This output is illustrative.

---

## Discussion Questions

1. How does a Host header select a virtual host?
2. What can certificate subject alternative names reveal?
3. Why is a robots file a public source?
4. What is the difference between a 404 and a filtered connection?
5. Why is enumeration not vulnerability testing?
6. What log evidence would show this exercise?
7. How would you change the method if TLS used a trusted certificate?

---

## Further Learning Resources

- [[HTTP-and-HTTPS-Enumeration]] — HTTP enumeration theory.
- [[curl-for-Reconnaissance]] — command reference.
- [[openssl-for-Certificate-Inspection]] — certificate reading.
- [[Certificate-Transparency]] — public certificate records for later authorized use.
- `07-Web-Security/` — HTTP internals and application security.
- `05-Linux-and-Ethical-Hacking-Tools/` — container and command setup.

---

## References

- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) — IETF. 2022. Accessed 2026-11-26.
- [RFC 9111 — HTTP Caching](https://www.rfc-editor.org/rfc/rfc9111) — IETF. 2022. Accessed 2026-11-26.
- [RFC 5280 — Internet X.509 Public Key Infrastructure Certificate Profile](https://www.rfc-editor.org/rfc/rfc5280) — IETF. 2008. Accessed 2026-11-26.
- [OWASP Juice Shop repository and licence](https://github.com/juice-shop/juice-shop) — OWASP Juice Shop project. MIT licence verified on 2026-11-26. Accessed 2026-11-26.
- [curl Documentation](https://curl.se/docs/) — curl Project. Accessed 2026-11-26.
- [OpenSSL Documentation](https://docs.openssl.org/) — OpenSSL Project. Accessed 2026-11-26.
- [NIST SP 800-115 — Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. 2008. Accessed 2026-11-26.
