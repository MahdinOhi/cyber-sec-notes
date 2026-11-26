---
title: curl for Reconnaissance
aliases:
  - curl Recon
  - curl HTTP Inspection
tags:
  - penetration-testing
  - reconnaissance
  - http
  - tools
type: tool
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Reconnaissance Tools and Techniques
difficulty: beginner
---

# curl for Reconnaissance

> [!info]+ Key idea
>
> `curl` is a command line client for transferring data with URLs. In reconnaissance it fetches headers and pages from owned or in-scope hosts so that a tester can read HTTP metadata and certificates.

> [!warning]+ Authorization boundary
>
> A `curl` request sends traffic to a server and creates a log entry. Use owned hosts or authorized targets only. Do not follow redirects into out-of-scope domains and do not submit credentials or personal data.

---

## 1. Fundamentals

`curl` is a tool for sending requests to a Uniform Resource Locator, or URL, and receiving the response. It supports many protocols, but reconnaissance uses it mainly for HyperText Transfer Protocol over TLS. A tester uses `curl` to read response headers, page content, redirects, and certificate details.

The purpose in reconnaissance is evidence collection. A tester can capture a status line, a header block, and a page body in a repeatable way. [[HTTP-Metadata-Analysis]] explains how to interpret those fields. [[Technology-Fingerprinting-Recon]] explains how the fields become clues.

`curl` is installed by default on many Linux and macOS systems. On Windows, it is included with recent versions and can also be installed through a package manager. A tester verifies the version with a version flag. No elevated privileges are needed.

The tool is active. A request reaches the server, and the server logs the address, time, path, and user agent. A tester keeps request volume low and stays inside the scope. A tester uses an owned host for practice.

Full tool documentation belongs to `05-Linux-and-Ethical-Hacking-Tools/`. This note covers the reconnaissance application, interpretation, and limits.

---

## 2. Core theory

`curl` builds a request from a URL and options. It resolves the hostname through DNS, opens a connection, negotiates TLS if needed, sends the request, and prints the response. A tester can choose which parts of the response to print.

A request has a method. The default method is `GET`, which asks for a resource. A `HEAD` request asks for headers without a body. A tester uses `HEAD` for quick metadata checks and `GET` when body content is relevant. A tester avoids methods that change server state.

A response has a status line, headers, and a body. A tester reads the status code first. A two hundred series code means success. A three hundred series code means redirection. A four hundred series code means a client error. A five hundred series code means a server error. A tester records the exact code.

Headers carry metadata. A server header may name a product. A location header states a redirect target. A set cookie header sets a cookie. A content type header states the media type. A tester records names and values.

TLS negotiation reveals certificate information. `curl` can print certificate details for a secure connection. A tester reads subject, issuer, and dates. A tester does not treat a single handshake as proof of a version configuration.

Redirects need care. By default, `curl` does not follow a redirect. A tester can enable following, but must check each target first. A redirect to a different domain is a scope boundary. A tester records the chain.

```mermaid
flowchart TD
  A["URL and options"] --> B["Resolve name"]
  B --> C["Connect and negotiate TLS"]
  C --> D["Send request"]
  D --> E["Read status and headers"]
  E --> F["Read body if needed"]
  F --> G["Store evidence"]
```

The diagram shows the request path. A tester reads status and headers before the body.

---

## 3. Technical internals

A URL has a scheme, a host, an optional port, a path, and optional query parameters. A tester reads each part. A scheme such as HTTPS indicates TLS. A path may reveal an application route. A parameter may reveal a feature. A tester stores the exact URL used.

Headers can be added or removed. A tester may set a user agent that identifies the assessment. A tester should not impersonate a browser without a reason, because transparency helps the client. A tester avoids sending credentials.

Output control matters. A tester can print only headers. A tester can print response metadata. A tester can write output to a file. A tester can show the request and response for debugging. A tester uses the simplest form that captures the needed evidence.

Certificate inspection uses a verbose mode or a dedicated flag set. A tester reads the certificate subject and issuer. A tester records the validity window. A tester does not copy a full certificate into a report.

Error handling is explicit. A connection refusal means no service accepted the connection. A timeout means no response arrived in time. A certificate verification error means the presented certificate did not validate for that name. A tester records the error text.

Rate limiting by a server may return a specific status. A tester stops rather than retrying rapidly. A tester records the response. A tester agrees request rates with the client when active testing is allowed.

Data minimization applies. A tester stores headers that support a claim. A tester does not store session values or personal data. A tester may store a small body snippet if it is evidence for a claim.

```mermaid
flowchart TD
  A["Response"] --> B["Status code"]
  B --> C["Header names and values"]
  C --> D["Redirect target if any"]
  D --> E["Certificate fields if TLS"]
  E --> F["Minimized evidence"]
```

The diagram shows evidence extraction. A tester keeps the useful fields and drops the rest.

---

## 4. Practical implementation

Purpose: read HTTP metadata from an owned host. Installation: use the preinstalled tool or install through the system package manager. Privileges: none. Syntax: `curl [options] URL`.

Important flags include a flag for headers only, a flag for silent progress, a flag to show errors, a flag to include the status in output, and a flag to write to a file. A tester reads `curl --help` and the manual page for exact spelling. A tester avoids flags that submit data.

```bash
# Read headers from an owned host.
curl -sS -I https://lab.example.test

# Include the status line with a GET request.
curl -sS -i https://lab.example.test/about -o lab_page.txt

# Inspect certificate details for the owned host.
curl -sS -Iv https://lab.example.test 2>&1 | findstr /i "subject issuer expire"

# Read an RDAP record through curl.
curl -sS https://rdap.org/domain/lab.example.test
```

The first command prints headers. The second writes a page to a file and includes the status line. The third filters certificate fields on Windows. The fourth reads a structured registration record. All target owned domains or public services used in the lab.

Expected output from the first command is a status line and header lines. The second produces a file. The third prints certificate subject, issuer, and expiry lines. The fourth prints JSON.

Interpretation follows the evidence rule. A status code is a fact. A header value is a claim by the server. A certificate field is a signed binding. A tester states which kind of evidence supports each claim. A tester does not claim a version from one cipher.

Common errors include a name resolution failure, a connection refusal, a certificate verification error, and a rate limit response. A tester records the exact text. A tester checks the URL and the resolver before concluding.

Limitations include edge servers, custom error pages, and shared hosting. A tester states that a response describes what the server returned to that request. It does not prove the origin configuration.

Defensive relevance is practical. An organisation can review its own headers and remove revealing values. It can set security headers. It can ensure certificates are correct. A tester can recommend those steps.

---

## 5. Advanced practice

Enterprise use treats `curl` as a controlled collector. A script requests a small set of paths on each in-scope host and writes structured output. A tester records the user agent and the request time. [[Reconnaissance-Automation]] describes the pipeline.

Redirect handling needs a policy. A tester records the first response before following anything. A tester checks each target against the scope. A tester stops if the chain leaves the scope. A tester records the full chain as evidence.

Certificate checks need care. A tester may request certificate details for an owned host and compare them with a certificate log entry. Agreement raises confidence. [[Certificate-Transparency]] covers the log side. A tester does not probe the provider named in the issuer field.

Correlation joins headers to other sources. A cookie name plus a job advert plus a certificate name that all point to the same product form a strong clue. [[Reconnaissance-Data-Correlation]] explains scoring. A tester records conflicts.

Trade-offs involve request count and depth. One `HEAD` request gives common headers. A `GET` request gives body evidence. Several paths give more clues. A tester keeps the count low during reconnaissance and records every request in the activity log.

> [!important]+ Request rule
>
> Every `curl` request is an active action. Record the URL, the time, and the scope status before sending it.

---

## Guided lab exercise

The objective is to collect HTTP evidence from an owned host. Prerequisites are `curl` and a lab web host. Store raw output in a lab folder.

Follow these steps. First, send a `HEAD` request and save the headers. Second, send a `GET` request and save a small body snippet. Third, inspect certificate fields. Fourth, query an RDAP record for the owned domain. Fifth, list every header name. Sixth, record cookie names without values. Seventh, state one clue with confidence and one contradiction. Eighth, write the activity log entry with the request count.

Expected observations include a success status, several headers, a session cookie, certificate fields, and a JSON record. All outcomes are normal. A missing header is an observation.

Interpretation stays at clue level. State the status code. State the signal before the product conclusion. Do not store session values. Do not claim an exact version from a cipher.

Cleanup is read-only. Delete the saved page body after the claim is stored. Keep header evidence. Restore nothing.

## Command reference table

| Aspect | Detail |
|---|---|
| Default method | GET |
| Metadata-only method | HEAD |
| Protocol focus | HTTP and HTTPS |
| Privileges | None |
| Scope impact | Active request, creates server logs |
| Evidence captured | Status, headers, body snippet, certificate fields |

## Field reference

### What this note is for

curl supports one part of reconnaissance: read HTTP metadata and certificate fields from an in-scope host. The tester applies it to an owned web host or a host named in the scope document. It does not replace authorization, verification, or judgement. It produces observations that enter the evidence store with a source and a date. An observation is a record of what a source returned. A claim is an interpretation of that record. Keep the two apart.

### Sources and dependencies

The useful sources are HTTP responses, TLS handshakes, and public RDAP endpoints. Each source has an operator and a policy. Record the operator beside an observation. Where a source requires an account, use an assessment account and keep keys out of the evidence store. Where a source is derived, label it as derived. A derived source repeats data published elsewhere. It is useful for breadth but weak for confirmation. A source that requires a key should be enabled only when the engagement needs it. Record which sources were enabled during a run.

### Standard procedure

The procedure has six steps. First, confirm the host and URL are in scope. Second, send a request with a clear user agent. Third, record the status line and headers. Fourth, record cookie names without values. Fifth, inspect certificate fields when TLS is used. Sixth, store raw evidence and the request time. Keep raw responses. Write a claim after the observation, not before it. If a step fails, record the failure and continue with another source. Do not turn a failed step into a negative claim. A negative claim needs a successful query that returned an empty or negative answer. An error is not an empty answer.

### Reading the output

An observation has several layers. The first layer is the raw response, which is stored unchanged. The second layer is the parsed field, such as a status code, header names, header values, and certificate fields. The third layer is the claim, which states what the field supports. The fourth layer is the confidence level. A tester who skips a layer loses the ability to review the claim later. A claim must fit the evidence. A name in a log is an issuance claim. A name in DNS is a resolution claim. They are not the same claim. A value in a header is a claim made by a server. A value in a signed certificate is a stronger claim. State which kind supports the sentence.

### Error handling

Errors fall into groups. name resolution failure, connection refusal, certificate verification error, and a rate limit response. A rate limit response means the source asked for a slower pace. Stop the run. A timeout means no response arrived in time. Repeat once through a different resolver or endpoint and record both attempts. A refusal means the server declined the request. Record it. A parse error means the format changed. Keep the raw response and adjust the parser. None of these errors proves that a target asset is absent. A tester writes a limitation, not a negative finding.

### Limits

Every method has limits. edge servers, custom error pages, shared hosting, and the single path observed in one request. State the limit in the working note. A statement that sounds complete but is not is worse than a statement with a clear gap. A reader of the report should be able to see where the evidence ends. A limited observation is still useful. It becomes one piece of a larger picture when another source confirms it.

### Defensive application

The same method helps a defender. review your own headers, remove revealing values, and set security headers consistently. A defensive team can repeat the observation on its own assets and compare the result with the official inventory. Differences reveal shadow assets and stale records. A tester can recommend that repetition as a remediation item. The recommendation stays general. It does not depend on an unauthorised action. The defender sees the same public data an adversary sees and can act on it first.

### Self-check

A reader should be able to answer five questions. What question does curl answer? Which sources supply the evidence? Which step in the procedure produces the raw response? Which error would stop the run? Which limit must be stated in the report? A reader who can answer these is ready to use the method in an authorised lab. A reader who cannot should return to the fundamentals section before continuing.

### Cross reference

See [[HTTP-Metadata-Analysis]] and [[openssl-for-Certificate-Inspection]].

## Error walkthrough

An error is a result that needs interpretation. A tester never converts an error into a negative claim. The following four cases are common. Each one has a cause, a response, and a limit that must be recorded.

### Case 1: name resolution failure

The observed event is name resolution failure. This happens in an authorised lab when the input, the network path, or the source policy does not match the request. The tester first records the exact response text. The response text is raw evidence. It stays in the evidence store even when the case is resolved.

The likely cause is an input that does not match the source naming rules. A tester checks the simplest explanation first. The input string is compared with the scope document. The configured resolver or endpoint is confirmed. The account and any key are verified without sharing them. A tester does not increase the request rate while investigating. A slower pace gives cleaner evidence and respects the source.

The response is pause the run, correct the input, and repeat once. If a second attempt succeeds, the tester records both attempts. If it fails again, the tester writes a limitation. A limitation states which source could not be queried and when. A limitation is not a finding. It tells the reader where the evidence ends.

The limit to state is the source did not answer, so absence is not established. A reader of the report should see that limit beside any claim that depends on this source. A claim with a clear limit is more useful than a claim that sounds complete. The tester continues with another independent source where one is available. Two partial sources often give a better picture than one forced result.

### Case 2: connection refusal

The observed event is connection refusal. This happens in an authorised lab when the input, the network path, or the source policy does not match the request. The tester first records the exact response text. The response text is raw evidence. It stays in the evidence store even when the case is resolved.

The likely cause is a source that enforces a request budget. A tester checks the simplest explanation first. The input string is compared with the scope document. The configured resolver or endpoint is confirmed. The account and any key are verified without sharing them. A tester does not increase the request rate while investigating. A slower pace gives cleaner evidence and respects the source.

The response is stop the run and wait for the stated reset window. If a second attempt succeeds, the tester records both attempts. If it fails again, the tester writes a limitation. A limitation states which source could not be queried and when. A limitation is not a finding. It tells the reader where the evidence ends.

The limit to state is the observation describes one resolver view at one time. A reader of the report should see that limit beside any claim that depends on this source. A claim with a clear limit is more useful than a claim that sounds complete. The tester continues with another independent source where one is available. Two partial sources often give a better picture than one forced result.

### Case 3: certificate verification error

The observed event is certificate verification error. This happens in an authorised lab when the input, the network path, or the source policy does not match the request. The tester first records the exact response text. The response text is raw evidence. It stays in the evidence store even when the case is resolved.

The likely cause is an infrastructure setting that changes the observed value. A tester checks the simplest explanation first. The input string is compared with the scope document. The configured resolver or endpoint is confirmed. The account and any key are verified without sharing them. A tester does not increase the request rate while investigating. A slower pace gives cleaner evidence and respects the source.

The response is record both the original and the repeated observation. If a second attempt succeeds, the tester records both attempts. If it fails again, the tester writes a limitation. A limitation states which source could not be queried and when. A limitation is not a finding. It tells the reader where the evidence ends.

The limit to state is the result may be historical and needs verification. A reader of the report should see that limit beside any claim that depends on this source. A claim with a clear limit is more useful than a claim that sounds complete. The tester continues with another independent source where one is available. Two partial sources often give a better picture than one forced result.

### Case 4: a rate limit response

The observed event is a rate limit response. This happens in an authorised lab when the input, the network path, or the source policy does not match the request. The tester first records the exact response text. The response text is raw evidence. It stays in the evidence store even when the case is resolved.

The likely cause is a configuration that was copied from a different context. A tester checks the simplest explanation first. The input string is compared with the scope document. The configured resolver or endpoint is confirmed. The account and any key are verified without sharing them. A tester does not increase the request rate while investigating. A slower pace gives cleaner evidence and respects the source.

The response is refer the item to the client when it falls outside scope. If a second attempt succeeds, the tester records both attempts. If it fails again, the tester writes a limitation. A limitation states which source could not be queried and when. A limitation is not a finding. It tells the reader where the evidence ends.

The limit to state is the item is a lead and is not added to the asset inventory. A reader of the report should see that limit beside any claim that depends on this source. A claim with a clear limit is more useful than a claim that sounds complete. The tester continues with another independent source where one is available. Two partial sources often give a better picture than one forced result.

These cases share one habit. Record the error before you interpret it. A tester who records the raw response can revisit the decision later. A tester who discards the response loses the ability to explain the gap. This habit is part of the discipline described in [[Reconnaissance-Documentation]].

## Common mistakes

- Following a redirect out of scope.
- Storing session cookie values.
- Claiming a version from a generic header.
- Retrying rapidly after a rate limit.
- Forgetting to record the request time.

## Defensive perspective

Review headers on your own hosts. Remove revealing values. Set security headers consistently. Keep certificates accurate. Log and review access patterns for unusual request bursts. These steps reduce useful signals for an adversary.

## References

- [curl manual page](https://curl.se/docs/manpage.html) — curl project. Current documentation. Accessed 2026-11-26.
- [curl everything curl guide](https://everything.curl.dev/) — curl project. Current documentation. Accessed 2026-11-26.
- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) — RFC Editor. June 2022. Accessed 2026-11-26.
- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — RFC Editor. August 2018. Accessed 2026-11-26.
- [RFC 7484: Registration Data Access Protocol (RDAP)](https://www.rfc-editor.org/rfc/rfc7484) — RFC Editor. March 2015. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Current release. Accessed 2026-11-26.
