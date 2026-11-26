---
title: "API Traffic Inspection"
aliases:
  - Traffic Inspection
tags:
  - web-security
  - api-security
  - testing
type: tool
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# API Traffic Inspection

> [!info]+ Key idea
>
> Traffic inspection captures and replays API requests so a tester can see exactly what a client sends. A local proxy records headers, bodies, tokens, and response shapes. Capture comes first; replay and modification turn a recorded request into a security test.

## 1. Fundamentals

### Why inspect traffic

A browser or mobile application hides the details of its API calls. A proxy reveals them: the exact URL, method, headers, cookies, tokens, and JSON body. A tester uses that record as a seed for authorization tests, input tests, and fuzzing. A developer uses it to debug a mismatched contract.

Traffic inspection is also a learning tool. A beginner who watches one real request travel through a proxy learns more than from a diagram. The note keeps every example on a local mock with dummy data.

### What a proxy shows

A request entry typically shows the method, path, host, query parameters, headers, and body. A response entry shows the status, headers, and body. A proxy can decode JSON and show it as a structured tree. It can also show timing and the TLS details if it terminates the connection. In a lab, a proxy certificate is installed locally; never install a testing certificate on a production machine.

### Simple examples

1. A recorded request shows a bearer token in the `Authorization` header.
2. A response includes fields the frontend never displays.
3. Replaying a request with a different identifier tests BOLA.
4. A cookie has no `Secure` or `HttpOnly` attribute.
5. A response sets a permissive CORS header.

> [!warning]+ Handle captured data carefully
>
> Recorded requests may contain tokens and personal data. Redact them before saving evidence. Never paste a real token into a report or a chat.

### Terminology

| Term | Meaning |
|---|---|
| Intercepting proxy | A tool that sits between client and server and can view or change messages. |
| Replay | Sending a captured request again. |
| History | The list of captured requests. |
| Redaction | Removing secrets or personal data from evidence. |

## 2. Technical Internals

### Capture workflow

Configure the local client to use the proxy on `127.0.0.1`. Open the local frontend and exercise one workflow. The proxy records each request. Select a request of interest and examine its components. Save a redacted copy as evidence. Then send it to a repeater or an automated tool for modification.

```mermaid
flowchart TD
  C["Local client"] --> P["Proxy on 127.0.0.1"]
  P --> A["Mock API"]
  A --> P
  P --> H["Request history"]
  H --> R["Repeater for replay"]
  R --> A
```

The diagram shows the proxy as a two-way intermediary. Both request and response are visible, which is why the tool is useful for learning.

### Command-line capture with curl

`curl` has a verbose mode that prints request and response headers. It is not a full proxy but is enough for simple inspection.

```bash
curl -v "http://127.0.0.1:8000/api/orders/7" \
  -H "Authorization: Bearer $LAB_TOKEN"
```

The `-v` flag prints the connection steps and headers. Expected output includes a request line, the `Authorization` header, and response headers. The token value appears in the output, so redact it before saving. This is illustrative lab output, not captured output.

### Python inspection with requests

```python
import requests

r = requests.get("http://127.0.0.1:8000/api/orders/7",
                 headers={"Authorization": "Bearer <lab-token>"},
                 timeout=5)
print(r.request.method, r.request.url)
print(sorted(r.request.headers.keys()))
print(r.status_code, sorted(r.json().keys()))
```

This script prints the method, URL, header names, status, and response keys. It avoids printing header values so no token leaks. Install `requests` first. Expected output is a small set of lines describing the exchange. Printed values are illustrative.

### Replay and modification

Once a request is captured, change one value at a time: the identifier, a query parameter, a header, or a body field. Record the response difference. This is the manual version of the tests in [[BOLA-Testing]] and [[API-Input-Validation-Testing]]. A proxy makes the process fast because the whole request is editable in one view.

## 3. Security Analysis

### What inspection reveals

- Tokens and secrets in headers, URLs, or bodies.
- Sensitive response fields not shown in the UI.
- Missing security headers and permissive CORS.
- Identifiers that can be changed.
- Inconsistent error responses across endpoints.
- Cache headers on authenticated responses.

### Root causes behind these findings

Secrets in URLs leak into logs. Sensitive fields in responses come from returning storage entities. Permissive CORS comes from a broad origin list. Identifiers without ownership checks are BOLA. Each maps to a note earlier in this chapter.

### Detection and prevention

From a defensive view, run the same inspection against your own client. If a proxy reveals a secret in a URL or an undocumented field, fix it. Use responses with only declared fields. Keep secrets in headers, never in query strings. See [[API8-2023-Security-Misconfiguration]] and [[API3-2023-Broken-Object-Property-Level-Authorization]].

## 4. Practical Implementation

### Local lab setup

```bash
python -m venv .venv
.venv\Scripts\activate
pip install fastapi uvicorn requests
uvicorn mock_api:app --host 127.0.0.1 --port 8000
```

This starts a loopback mock. Expected output is a local startup line, which is illustrative.

### Using Burp Suite Community

Set the browser or `curl` proxy to `127.0.0.1:8080`, where Burp listens by default. Visit the local frontend and watch the history. Select a request and open Repeater. Change the identifier and send. Redact the token before saving a screenshot. Burp Community is sufficient for manual replay; larger automation belongs in Python or ZAP.

### Using OWASP ZAP

Start ZAP locally, set the browser proxy to its listener, and browse the local frontend. ZAP records the requests and can run an active scan against the local scope. Ensure the scope contains only loopback addresses. Review alerts rather than trusting them blindly. See [[API-Discovery]].

### Evidence handling

Store redacted request and response pairs with an evidence id. Keep raw captures inside the lab. A report should refer to the evidence id and include only the minimum fields needed to explain the finding. This protects secrets and personal data.

## 5. Advanced Topics

### TLS interception in the lab

A proxy can inspect HTTPS by presenting its own certificate. Install that certificate only in the lab browser profile. Verify that the proxy validates the upstream certificate so it does not hide a real TLS problem. Never install a testing root certificate on a machine used for production work.

### Inspecting GraphQL traffic

A GraphQL request is a JSON body containing a document. A proxy shows it as text, but the field tree is easier to read in a GraphQL-aware tool. Record the operation name, root fields, and variables separately. Remember that the client-supplied operation name is untrusted; log the executed fields. See [[GraphQL-Security-Testing]].

### Relationship to automation

Manual inspection builds understanding and produces good seeds. Automation repeats the same checks across every endpoint. Capture a request, learn its structure, then encode it in a Python or Postman test. See [[API-Security-Automation]].

> [!note]+ What was not tested
>
> The commands and script are lab illustrations written for this note. They were not executed. Proxy behaviour depends on the tool version.

### Applied context

This section applies the ideas above to API traffic inspection. In practice the difference between a secure and an insecure implementation is usually one decision made in the right place. The lab comparison uses capture and replay, because the contrast makes the decision visible. Work through the case slowly and name each value that crosses a trust boundary. The goal is not to memorise a payload but to recognise the shape of the defect when you meet it in real code.

### Worked example in the local lab

The fastest way to learn this material is to make the failure visible. On the local mock, create the smallest possible version of the feature this note discusses. Give it one endpoint, one record, and two identities. Exercise the normal path first so the baseline is clear. Then introduce the single change that breaks the assumption: a different identity, a different object, an unexpected field, or a value beyond the allowed range.

Watch what the server does. Does it reject the request before doing work, or after? Does the error describe the internal reason? Does the state change anyway? Each answer maps to a control described in this note. When an answer surprises you, trace the request through the layers discussed in the internals section and find the decision that was missing.

Finish by correcting the mock and rerunning both cases. The corrected behaviour should be obvious from the pair of results. Keeping this small lab alongside the notes turns abstract guidance into something you can reason about from memory.

### What the client controls

The most common conceptual error in API security is treating the client as a partner in enforcement. A client can cooperate, but it cannot be relied upon. It can be replaced by a script that sends the same request with different values. Those values are the raw material of most API attacks.

Make a habit of marking every request value that the caller can influence. Path segments, query parameters, headers, cookies, and body fields all qualify. Even a value the frontend never displays qualifies, because an attacker can add it. The server side check must exist for each value that influences a security decision.

This principle explains why the controls in this note belong on the server even when they feel redundant. A duplicate server side check is cheap. A missing one can expose data to every user at once.

### Common mistakes in review

Teams often assume that a control applied at one layer covers the whole request path. A gateway can reject an anonymous request but cannot judge object ownership. An application can check ownership but may forget a rate limit. A database can scope a query but cannot decide whether an external callback came from the expected sender. Each layer sees only part of the picture.

Write down which layer makes which decision. A gap in that document is a gap in the design. When a new feature arrives, add its decisions to the same document before code is written. This takes minutes and prevents the long debugging sessions that follow a missing check.

The final common mistake is treating documentation as a control. Documentation helps reviewers and testers, but it does not stop a request. Only enforcement points stop requests. Keep the documentation accurate so reviewers know what to expect, then verify by sending the request.

### Operational checklist

For day to day operation, watch a few concrete signals. A rise in rejected requests from one principal may mean probing. A rise in successful requests from a principal that rarely uses a feature may mean a stolen credential. A change in average request size or shape may mean a new client or a new attack. An unexpected destination in outbound logs may mean a server side request forgery attempt.

Keep a small set of dashboards that show these signals with identity and request id. A dashboard that shows only total traffic will miss all of them. Link the dashboard to the log records so an analyst can move from a signal to the individual decision quickly.

Review the thresholds after a month of baseline data. A threshold chosen before data exists is a guess. Record why each value was chosen so a future operator can tell whether it is still appropriate.

### How this fails in production

The most dangerous production failure is a control that exists but does not run on every path. A check placed in one handler misses a sibling handler. A middleware configured for one route group misses another. A gateway rule applied to one hostname misses an old hostname that still resolves. Attackers find these gaps by comparing behaviour across paths.

Prevent them by placing the decision in a shared component that every path must pass through, and by testing from outside the application. An internal unit test proves the function works; an external request proves the function is wired in. Both are needed.

After a fix, verify the paths that were not changed. A correction to one version should be checked against every version. A rule added at the edge should be checked against a direct backend address. This habit catches the bypasses that are otherwise discovered by an attacker.

### Verification and regression tests

Verification answers a narrow question: does the deployed system make the decision the design requires? It is not the same as validation of the design itself. A system can correctly enforce a bad rule. Keep a human review of the expected decisions so a bad rule is caught before it is encoded.

Automate the repetitive part. Generate cases from the schema, run them with each test principal, and compare the observed decision with the expected one. Put the results in a short report that names any mismatch. A generated suite covers every operation, which a manual suite rarely does.

Keep a record of skipped checks. A check that could not run because of a missing test fixture is a known gap, not a pass. Visibility of gaps is what makes an automated programme trustworthy over time.

### Connecting the five depth levels

A good study session follows the order of this note. Read the overview, then draw the request flow from the internals section on paper. Add the decision points. For each decision, write one way it could be wrong. Then read the security analysis and compare your list with the one in the text.

Next, run the local example and confirm at least one failure and one success case. Finally, read the advanced section and note which ideas depend on infrastructure beyond one service. That structure turns passive reading into an active exercise.

Repeating the exercise for several notes builds a consistent mental model. The same request path appears again and again with different controls attached. Recognising that path is the goal.

### Questions for a threat model

Ask what the attacker learns from each response. A status code can confirm that an object exists. An error can reveal a field name or a library version. A timing difference can reveal whether a record was found. Even a correct denial can be an information leak if it differs from a missing object case.

Ask what the attacker can repeat. A single allowed action may be harmless; the same action repeated a million times may not. Identify operations that cost money, send messages, reserve stock, or write audit records, and give them separate budgets.

Ask what happens after a compromise. If one service or credential is taken, which other services can be reached? The answer should be small. If it is large, the policy needs tightening. This question turns a theoretical design review into a practical containment exercise.

### Evidence and reporting

A good report supports three readers. A developer needs enough detail to reproduce and fix the issue. A reviewer needs the expected decision and the observed one side by side. A manager needs the impact in business terms. Write a short entry that serves all three without repeating itself.

State the scope and the environment at the top. A finding found on a local mock is evidence about the mock, even when the same code runs in production. If you did not test production, say so. Extrapolation is legitimate only when it is labelled as such.

Close the loop after remediation. Rerun the exact evidence and record the new result. Attach it to the finding. A closed finding with before and after evidence is far more valuable than a finding marked fixed by assertion.

### Change management

Treat the deployed configuration and the deployed schema as production artifacts. They deserve the same review and version history as code. A change made through a management console should be exported and diffed so the declared state remains accurate. A change that cannot be exported is a blind spot.

Before a release, compare the candidate state with the approved state. Unexpected additions are either a mistake or an unreviewed feature. Both should stop the release until a human explains them. This check is mechanical and fast.

After a release, verify from outside. Send a request that should be denied and confirm that it is. A successful external check is stronger evidence than a configuration dump, because it proves the whole path is wired correctly.

### Relationship to adjacent controls

Controls overlap by design. A rate limit helps with credential guessing and also with object enumeration. A generic error prevents disclosure and also removes a discovery oracle. A scoped query prevents cross tenant access and also reduces accidental over fetching. Recognising the overlap helps you choose a fix that solves more than one finding.

Overlap is not redundancy. Two controls that address different failure modes are both needed. A rate limit that fails open and a scoped query that is missing are independent problems. Removing one because the other exists creates a single point of failure.

When you document a finding, name both the primary control and the adjacent controls that support it. This guides a remedy that is robust rather than minimal in the wrong way.

### Practice exercise

To test your understanding, answer these without looking back. What is the trust boundary in this topic? Which values cross it? Which decision should happen there? What is the smallest request that shows the decision is missing? Where would you put a regression test? If any answer is unclear, the corresponding section of the note is the place to revisit.

Then do the practical part. A clear explanation that has never been tested in a lab is fragile. Running one positive and one negative case anchors the idea. Keep the output, redacted, as evidence for your own notes.

End by writing a three sentence summary in your own words. If the summary is accurate and short, you understand the topic well enough to explain it to someone else, which is the standard this vault aims for.

## References

- [Burp Suite documentation](https://portswigger.net/burp/documentation) — PortSwigger. Accessed 2026-11-26.
- [OWASP ZAP documentation](https://www.zaproxy.org/docs/) — OWASP. Accessed 2026-11-26.
- [curl documentation — verbose mode](https://curl.se/docs/manpage.html) — curl project. Accessed 2026-11-26.
- [Python requests documentation](https://requests.readthedocs.io/) — Requests maintainers. Accessed 2026-11-26.
- [MDN — Network Inspector](https://developer.mozilla.org/en-US/docs/Tools/Network_Monitor) — Mozilla. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
- [OWASP Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [CWE-532: Insertion of Sensitive Information into Log File](https://cwe.mitre.org/data/definitions/532.html) — MITRE. Accessed 2026-11-26.
