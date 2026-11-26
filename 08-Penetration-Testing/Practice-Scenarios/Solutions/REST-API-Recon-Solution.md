---
title: REST API Reconnaissance Solution
aliases:
  - REST API Recon Walkthrough
tags:
  - penetration-testing
  - solution
  - api
  - reconnaissance
type: solution
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Solutions
difficulty: intermediate
---

# REST API Reconnaissance Solution

> [!info]+ Key idea
> This walkthrough reconstructs a REST API from documentation and responses in an authorized lab, then interprets each observation without guessing hidden endpoints.

> [!warning]+ Authorized labs only
> Perform every action in this note on personal virtual machines, isolated lab networks, CTF platforms, or systems with written permission. Technical reachability never equals authorization. Do not scan, exploit, or alter public systems or third-party infrastructure.

> [!note]+ Platform availability
> Verify availability, account rules, and licensing for every named tool or lab platform before use.

## Scenario Recap

This solution matches [[REST-API-Recon-Scenario]]. The learner had to map a REST API in the isolated lab using documentation, headers, and harmless requests. The scenario asked for endpoint discovery, parameter mapping, authentication boundary review, and a short report. It prohibited credential guessing and destructive methods.

The lab API runs at `https://192.168.56.62/api/` on a local host with a self signed lab certificate. The attacker workstation is `192.168.56.10`. Only the named host is in scope. Confirm isolation and snapshots before starting.

## Prerequisites and Lab Setup

You need `curl`, a browser, and an intercepting proxy. Configure the proxy scope to the API host. The lab certificate is self signed. In a real assessment you would verify the certificate chain. In this lab the instructor supplies the certificate fingerprint. Accept it only after checking the fingerprint. Record the check.

Read [[API-Penetration-Testing]] from this domain and use path text to `07-Web-Security/` for HTTP internals. You should understand what a status code, a header, and a JSON body mean before starting.

## Validation Approach

The method starts with documentation because a documented API gives the most reliable map. Responses then confirm the documentation. Undocumented behavior is recorded as observation, not assumed. The diagram shows the flow.

```mermaid
flowchart TD
  A["Read API documentation"] --> B["Request documented endpoints"]
  B --> C["Read headers and status codes"]
  C --> D["Map parameters and methods"]
  D --> E["Compare authenticated and anonymous views"]
  E --> F["Write the API inventory"]
```

Do not brute force endpoint names. The lab is designed so documentation plus responses is enough. Guessing endpoints creates noise and may exceed the authorization.

## Step 1: Read the API documentation

### Why this step

Documentation is a legitimate source of structure. The lab supplies an OpenAPI document, which is a machine readable description of endpoints and methods. Read it locally. This avoids sending unnecessary requests.

### Command

```bash
jq '.paths | keys' openapi-lab.json
```

### Illustrative output (NOT_TESTED)

```json
[
  "/api/health",
  "/api/items",
  "/api/items/{id}"
]
```

### Interpretation

The documented paths are health, items collection, and a single item. Record them in the endpoint table. Any endpoint not in this list is undocumented and must be treated as an observation if encountered.

### Common errors and limits

An OpenAPI document can be outdated. Confirm each path with a request before treating it as live.

## Step 2: Request the health endpoint

### Why this step

A health endpoint usually needs no authentication and confirms the API is reachable. Use `curl -k` only because the lab certificate is self signed and the fingerprint was checked. In a real assessment do not use `-k` casually.

### Command

```bash
curl -sk -D - https://192.168.56.62/api/health -o /dev/null
```

### Illustrative output (NOT_TESTED)

```http
HTTP/1.1 200 OK
Content-Type: application/json
Server: lab-api/1.0
```

### Interpretation

The 200 status confirms the endpoint is live. The server header discloses a product name. Record the header as an information exposure observation. Do not claim a compromise from a header.

### Common errors and limits

The `-o /dev/null` flag discards the body because only headers are needed. In evidence capture keep the body if it is small.

## Step 3: Map the items collection

### Why this step

A collection endpoint shows how the API returns data and whether it requires authentication. Send a harmless GET request and record the status, headers, and a small part of the body.

### Command

```bash
curl -sk https://192.168.56.62/api/items | head -c 400
```

### Illustrative output (NOT_TESTED)

```json
[{"id":1,"name":"lab-item-1"},{"id":2,"name":"lab-item-2"}]
```

### Interpretation

The response returns fictional items without authentication. Record that the endpoint is anonymous and lists records. This is an exposure observation. Do not iterate through many identifiers. One request is enough to map the behavior.

### Common errors and limits

A large response should be truncated in the notebook but captured fully in evidence. Record that you truncated it for readability.

## Step 4: Compare authenticated and anonymous views

### Why this step

The two lab accounts have different roles. Compare the endpoints each can reach without guessing credentials. This maps the authorization boundary. Use the account supplied by the instructor and record it by role label only.

### Command

```bash
curl -sk -H 'Authorization: Bearer <lab-token-redacted>' https://192.168.56.62/api/items/1
```

### Illustrative output (NOT_TESTED)

```http
HTTP/1.1 200 OK
Content-Type: application/json
```

### Interpretation

The authenticated request returns a single item. Compare this with the anonymous collection response. Record which routes require a token. Redact the token value in evidence. Never write a real token into the notebook.

### Common errors and limits

If a token appears in evidence by mistake, delete the file and recapture with redaction. Treat a token like a credential.

## Step 5: Interpret unsupported methods

### Why this step

Sending an OPTIONS request can reveal which methods an endpoint advertises. This is a harmless request. Do not send state changing methods such as POST or DELETE unless the letter allows it.

### Command

```bash
curl -sk -X OPTIONS -D - https://192.168.56.62/api/items -o /dev/null
```

### Illustrative output (NOT_TESTED)

```http
HTTP/1.1 200 OK
Allow: GET, HEAD, OPTIONS
```

### Interpretation

The Allow header lists read only methods. Record this as evidence that the collection is read only in this configuration. If a method were listed that the lab did not authorize, you would record it and stop rather than testing it.

### Common errors and limits

Some servers ignore OPTIONS. An empty response is a valid observation and is not a vulnerability.

## Consolidated Command Reference

| Step | Command | Purpose | Key flags |
|---|---|---|---|
| 1 | `jq '.paths \| keys' openapi-lab.json` | Read documented paths | none |
| 2 | `curl -sk -D - ... -o /dev/null` | Headers only | `-D` dump, `-k` lab cert |
| 3 | `curl -sk .../items` | Map collection | none |
| 4 | `curl -sk -H 'Authorization: ...'` | Compare role view | `-H` header |
| 5 | `curl -sk -X OPTIONS ...` | List methods | `-X` method |

Keep this table with your evidence index. Each row should point to a captured file.

## Findings and Severity

Findings are usually exposure observations. A verbose server header is information disclosure. An anonymous collection endpoint may expose data that should be restricted. Write each finding with an asset, a precondition, an observation, an impact, an evidence reference, and a CVSS v4.0 Base vector if a concrete weakness exists.

Record the OWASP API Security Top 10 2023 category where relevant. Use the 2023 edition because it is the current API edition. Do not confuse it with the web Top 10 2025. Keep the category as context and the CVSS vector as severity.

## Evidence and Reporting

Capture each response to a named file. Redact authorization tokens. Write interpretation notes with command, target, time, and one sentence of meaning. The report contains scope, an endpoint table, a method table, findings, and limitations.

State that no state changing method was sent and no token was reused. State that the certificate fingerprint was checked before use. These details show disciplined work.

## Remediation and Verification

For a verbose server header recommend genericizing it. Verify with the same header command. For an anonymous collection endpoint recommend requiring authentication. Verify with the same GET request and confirm a 401 or 403 response. Verification must be read only.

## Cleanup

Stop tools and close sessions. The instructor restores the snapshot. Record snapshot name and time. Do not clear logs. Confirm that no token appears in evidence and that the switch is internal only. Write the cleanup note.

## Common Pitfalls

Guessing endpoints is the most common mistake. Using `-k` without checking the fingerprint is the second. Recording a token in evidence is the third. Sending a state changing method without authorization is the fourth.

Learners also confuse the web Top 10 2025 with the API Top 10 2023. Keep the editions straight. Finally, some learners claim a broken authorization from a single anonymous response. A response shows exposure. A boundary claim needs comparison with a known role.

## Discussion Questions

1. Why is documentation the best starting point for API reconnaissance?
2. What does an Allow header tell you and what does it not prove?
3. Why must tokens be redacted from evidence?
4. How do you distinguish an exposure from a broken authorization finding?
5. Why should you avoid guessing undocumented endpoints in a lab exercise?

## Why the Method Works

A REST API reconnaissance assessment works because each observation narrows the next question. You start with an authorization boundary, then collect facts, then interpret those facts, and only then decide what to report. The target `192.168.56.62` is in a lab, so every fact you collect is reproducible. In a real engagement the same order protects the client from unnecessary traffic and protects you from claims you cannot support.

The first principle is that a tool output is not a conclusion. Nmap, a proxy, or a directory query returns data shaped by its own logic. A scanner may report a finding because a version string matched a rule. A proxy may show a request because the browser sent it. Your job is to state what the tool observed, compare it with a second source, and then decide whether a finding exists. This habit is the difference between a list of tool output and a professional assessment.

The second principle is that order creates evidence. Documentation supplies the candidate paths, harmless requests confirm which paths are live, and comparison of role views reveals the authorization boundary. When you follow that order, a reviewer can retrace your reasoning. When you skip a step, the report contains gaps that the reader must fill with assumptions. Assumptions are not evidence.

The third principle is that the smallest sufficient action is the best action. In the lab you can repeat a command, but in a real engagement every request creates logs and may affect service. A narrow query that answers the question is better than a broad sweep that produces noise. Prefer focused commands, record them precisely, and stop when the question is answered.

These three principles explain why this walkthrough uses native commands and read only checks. The lab is deliberately designed so you never need credential access, destructive payloads, or out of scope activity to reach a correct conclusion. If you feel that a step requires one of those, you have chosen the wrong method rather than found a necessary action.

## Command Flags in Detail

Before you run a command you should be able to explain every flag. The table below lists the flags used most often in this walkthrough. Keep a similar table in your own notebook and add a row for any new flag you use.

| Flag | Meaning and why it matters |
|---|---|
| `-k` | Accept a checked self signed lab certificate only |
| `-D -` | Dump response headers |
| `-H` | Add a request header such as a redacted token |
| `-X` | Set an explicit HTTP method |

Read the manual page for each tool before relying on its output. A flag that is harmless in one context can be intrusive in another. For example, a version probe sends extra packets and a broad port range increases scan time. In the lab these effects are small. On a production network they may matter.

An OpenAPI document may be outdated. An Allow header may ignore requested methods. A token value in a response is sensitive and must be excluded from evidence.

Another detail is output format. Tools change their output between releases. Record the tool version with every evidence set. If a reviewer runs a newer version and sees different formatting, the version record explains the difference. Never rewrite captured output to make it look cleaner. Put interpretation in a separate note instead.

Finally, remember that a command is evidence only when it is tied to a target and a time. Write the full command line, the target address, and the session time into the activity log. A command without those details cannot be reproduced by a reviewer.

## Troubleshooting and False Signals

Things will not always go as expected. The lab may be misconfigured, a service may be stopped, or a tool may return an unfamiliar error. The correct response is to record the observation and investigate within the activity list. Do not guess and do not broaden the scope.

If a documented path returns 404, record it and do not guess an alternative name. If the certificate check fails, stop. If a token appears in a capture, delete and recapture with redaction.

A false signal is a result that looks meaningful but is not. A repeated banner line is not two findings. A refused query is not an empty result. A service name from a port number is not proof of software. A default route is not proof of internet access. Each of these errors turns a careful assessment into a misleading report. When you see one of these patterns, write what actually happened instead of what you expected.

Another common source of error is state drift between sessions. If you split the assessment across two days, the lab may have been reset. Compare the current output with your earlier baseline before continuing. If they disagree, restore the documented snapshot and repeat the observation. Record that you did so.

When a command fails, capture the error. Do not suppress standard error in evidence files. An error message often explains the failure and becomes part of the interpretation. A clean looking evidence file that hides a failure is worse than a messy one that tells the truth.

## Defensive View and Retest

Every technique in this walkthrough has a defensive counterpart. Understanding that side helps you write recommendations that an administrator can actually apply.

Accurate documentation, authentication on sensitive routes, and generic server headers all reduce exposure. API gateways can log request paths and status codes for a defender to review.

A good recommendation names three things. It names the affected asset, the change that removes the risk, and a read only check that proves the change worked. Without the asset the owner cannot find it. Without the change the note is advice rather than a task. Without the check nobody can verify completion.

The retest is a separate authorized activity. Even in a lab you should write a short retest note that lists the checks you will repeat. A retest uses the same harmless commands as the original assessment. It does not use new access or new payloads. After authentication is enforced, the same anonymous GET should return 401 or 403. After a header change, the same header request should show the new value.

The executive summary should not contain the retest details. It should say that remediation was recommended and that verification is planned. The technical appendix carries the exact checks. This separation keeps the summary readable for a manager while preserving detail for an engineer.

Finally, report limitations honestly. State what was not tested, which accounts were not used, and which settings could not be read. A short limitations section builds more trust than an aggressive claim that everything was checked.

## Evidence Quality Checklist

Before you finish, check the evidence set against this list. A reviewer will apply the same questions.

- Does every finding cite a raw file that exists in the evidence folder?
- Does every raw file name the target, the tool, and the topic?
- Does every interpretation note state the command, the target, and the time?
- Is there exactly one measured result per evidence file?
- Are tool versions recorded somewhere in the package?
- Are session values, tokens, and credential-like strings absent from the report?
- Is the activity log complete for the REST API reconnaissance work on `192.168.56.62`?
- Does the limitations section match what the evidence actually shows?

If any answer is no, fix the package before delivering the report. A single uncited claim can cause a reviewer to doubt the whole assessment. A small, clean evidence set is stronger than a large folder of unexplained output.

Keep the original captured files unchanged. If you need to annotate, write a separate interpretation note. If you need to redact a value, create a redacted copy and keep the original inside the lab. This preserves the chain of custody for the REST API reconnaissance observations.

## Worked Severity Example

Severity is where many learners overstate results. Use a fixed routine. First state the affected asset. Second state the precondition. Third state the observation. Fourth state the impact. Only then choose a CVSS v4.0 Base vector.

An anonymous collection endpoint has a precondition that the API is reachable and an observation that data is returned without a token. The impact depends on the data. Record the OWASP API Security Top 10 2023 category as context and the CVSS vector as severity.

Remember the current CVSS v4.0 rules. Attack Requirements is a Base metric. User Interaction uses Passive or Active values. Scope is retired, and impact is split between the vulnerable system and subsequent systems. Do not reuse a vector from an older report without checking it against the current specification.

Write the justification in words next to the vector. A vector alone does not tell a reader why each metric was chosen. If a metric depends on a lab condition that would not exist in production, say so. Business context is separate from the technical score. A low severity finding on a critical business system may deserve earlier attention than a medium finding on an isolated test host.

This routine keeps the REST API reconnaissance findings proportional. It also makes them useful. An administrator can read the precondition and understand exactly when the issue matters. That is more valuable than a dramatic label with no supporting detail.

## Cross-References

- Matching scenario: [[REST-API-Recon-Scenario]]
- Method: [[API-Penetration-Testing]], [[HTTP-and-HTTPS-Enumeration]]
- Tools: [[curl-for-Reconnaissance]]
- Safety: [[Credential-Handling]], [[Data-Handling-and-Privacy]]

## References

- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) - IETF. 2022. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/latest/) - OWASP. Accessed 2026-11-26.
- [NIST Special Publication 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) - NIST. 2008. Accessed 2026-11-26.
- [CVSS v4.0 Specification](https://www.first.org/cvss/v4.0/) - FIRST. 2023. Accessed 2026-11-26.
- [curl Manual](https://curl.se/docs/manpage.html) - curl Project. Accessed 2026-11-26.
