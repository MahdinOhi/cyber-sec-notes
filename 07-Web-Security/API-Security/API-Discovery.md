---
title: "API Discovery"
aliases:
  - API Discovery
tags:
  - web-security
  - api-security
  - testing
type: tool
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# API Discovery

> [!info]+ Key idea
>
> API discovery finds the endpoints an application actually uses. A tester combines passive sources such as client code and certificates with active probes against a local lab. The goal is a complete map before any authorization or input testing begins.

## 1. Fundamentals

### What discovery means in a test

A penetration test of an API starts with a map. The tester needs to know the hostnames, base paths, versions, methods, parameters, and authentication requirements. Documentation helps but is often incomplete. Client applications reveal endpoints that documentation omits. Discovery produces a list of candidates that later tests exercise.

Discovery is also a defensive activity. An organisation that discovers its own endpoints continuously can compare them with its inventory. See [[API-Inventory-and-Shadow-APIs]] for the architecture.

### Passive and active sources

Passive discovery observes data without sending probes to the target. In a lab, this means reading the frontend JavaScript, a mobile binary, a local OpenAPI file, or browser developer tools. Certificate transparency and DNS data are passive sources for hostnames. Active discovery sends requests: probing paths, methods, and parameters. Passive first, active second is the right order because it reduces noise and avoids guessing what the client already reveals.

### Simple examples

1. Browser developer tools show a request to `/api/v2/orders/1042`, revealing a version and a path pattern.
2. A JavaScript bundle contains a constant `API_BASE = "http://127.0.0.1:8000/api"`.
3. A local OpenAPI document lists every path and method.
4. A probe of `/api/v1/health` returns `200` even though the documentation mentions only version 2.
5. A response header reveals a framework version.

> [!warning]+ Scope and authorisation
>
> Discovery is active probing. Only probe hosts you own or have written permission to test. All examples here use `127.0.0.1` lab services. Never scan a public system without authorisation.

### Terminology

| Term | Meaning |
|---|---|
| Base path | The common prefix of an API's routes. |
| Wordlist | A list of candidate path names used for probing. |
| Fingerprinting | Identifying software or versions from responses. |
| Schema artifact | A published OpenAPI or GraphQL schema file. |

## 2. Technical Internals

### A discovery workflow

1. Collect passive data from client code, documentation, and configuration.
2. Extract hostnames, base paths, and path patterns.
3. Fetch any published schema artifact.
4. Probe versions and common paths for undocumented endpoints.
5. Record each finding with the response status and a redacted response snippet.
6. Build a target list for authorization and input testing.

```mermaid
flowchart TD
  P["Passive sources"] --> E["Extract hosts and paths"]
  D["Published schema"] --> E
  E --> W["Build candidate list"]
  W --> A["Active probes in local lab"]
  A --> R["Record responses"]
  R --> T["Target list for later tests"]
```

The diagram separates passive collection from active probing. The output is a target list, not a final finding.

### Reading client code

A browser application loads JavaScript that contains API addresses. Search for strings that look like paths, base URLs, and header names. A proxy such as Burp Suite Community can record every request the application makes during a normal workflow. That record is often the most complete map available. In a lab, use a local frontend and capture its traffic; do not capture traffic from a real service.

```bash
# Search a local copy of frontend code for likely API paths
grep -R -n -E "/api/|https?://127\.0\.0\.1" ./lab-frontend/src
```

This command searches local source files for API-looking strings. `-R` recurses, `-n` shows line numbers, and `-E` enables a pattern. Expected output is a list of candidate paths and addresses. It finds candidates, not confirmed endpoints; verify each one against the lab API.

### Probing versions and paths

```bash
for v in v1 v2 v3; do
  curl -s -o /dev/null -w "$v %{http_code}\n" \
    "http://127.0.0.1:8000/api/$v/health"
done
```

The loop sends one request per version prefix and prints status codes. `-o /dev/null` discards bodies. A `200` marks a live version. These are illustrative lab outcomes, not captured output. Keep the probe set small and local.

### Using a schema artifact

When an OpenAPI file exists, parse its `paths` object to list endpoints and methods. That is more reliable than guessing. See [[OpenAPI-Based-Testing]]. For GraphQL, use introspection when enabled or an exported SDL file. See [[GraphQL-Introspection]].

```python
import requests

doc = requests.get("http://127.0.0.1:8000/openapi.json", timeout=5).json()
for path, methods in doc.get("paths", {}).items():
    print(path, ",".join(sorted(methods.keys())))
```

This script fetches a local OpenAPI document and prints each path with its methods. Install `requests` first. Expected output is one line per path. The printed lines are illustrative expectations, not captured output. If the document is not served, use the local file instead.

## 3. Security Analysis

### What discovery reveals about security

Discovery often finds undocumented versions, debug routes, and endpoints used only by mobile clients. These are the same endpoints that miss security updates and monitoring. A high ratio of discovered endpoints to documented endpoints is a governance finding. See [[API9-2023-Improper-Inventory-Management]].

### Common mistakes

- Trusting documentation as complete.
- Probing aggressively before passive collection.
- Recording full responses that contain personal data.
- Using a wordlist without understanding the application's naming conventions.
- Forgetting GraphQL, which usually has one endpoint and many fields.

### Limitations

Discovery cannot find an endpoint nobody calls and no artifact describes. A route generated at runtime may be invisible. Negative results are therefore weak evidence. Report what was searched and what sources were available.

## 4. Practical Implementation

### Local lab setup

```bash
python -m venv .venv
.venv\Scripts\activate
pip install fastapi uvicorn requests
uvicorn mock_api:app --host 127.0.0.1 --port 8000
```

This starts a loopback mock with three version prefixes, one of which is undocumented. Expected output is a local startup line, which is illustrative. All data is dummy.

### A discovery script

```python
import requests

BASE = "http://127.0.0.1:8000"
CANDIDATES = ["/api/v1/health", "/api/v2/health", "/api/v3/health",
              "/api/debug/config", "/openapi.json"]

for path in CANDIDATES:
    try:
        r = requests.get(BASE + path, timeout=3)
        print(path, r.status_code)
    except requests.RequestException:
        print(path, "error")
```

This script probes five local paths and prints statuses. Install `requests` first. Expected classes are `200` for live paths and `404` for absent ones. Printed values are illustrative. Do not run this against a system you do not own.

### Recording findings safely

Use a table with columns for host, path, method, source of discovery, status, and evidence id. Redact tokens and personal data from snippets. Keep raw evidence inside the lab. The report refers to evidence ids so a reviewer can inspect details in the authorised system.

## 5. Advanced Topics

### Continuous discovery

A defensive team runs discovery on a schedule rather than during a test. Collectors watch certificates, DNS, gateway routes, and traffic. Differences from the inventory become findings. This is the same process as [[API-Inventory-and-Shadow-APIs]] with a security operations focus.

### Client applications as a source

Mobile and desktop applications ship the API addresses they use. Static analysis of a local binary can reveal endpoints that never appear in documentation. Dynamic analysis with a proxy records the actual calls during use. Handle proprietary code according to the engagement rules.

### Relationship to enumeration

Discovery finds hosts and paths. [[Endpoint-Enumeration]] goes deeper on methods and parameters within a known endpoint. The two steps feed each other: an enumerated parameter may reveal a new base path, and a discovered host may reveal new endpoints.

> [!note]+ What was not tested
>
> The commands and scripts are lab illustrations written for this note. They were not executed. Paths and statuses depend on the mock configuration.

### Applied context

This section applies the ideas above to API discovery. In practice the difference between a secure and an insecure implementation is usually one decision made in the right place. The lab comparison uses passive and active endpoint mapping, because the contrast makes the decision visible. Work through the case slowly and name each value that crosses a trust boundary. The goal is not to memorise a payload but to recognise the shape of the defect when you meet it in real code.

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

- [OWASP Web Security Testing Guide — Information Gathering](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/01-Information_Gathering/) — OWASP. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023 — API9](https://owasp.org/API-Security/editions/2023/en/0xa9-improper-inventory-management/) — OWASP. 2023. Accessed 2026-11-26.
- [OpenAPI Specification](https://spec.openapis.org/oas/latest.html) — OpenAPI Initiative. Accessed 2026-11-26.
- [OWASP ZAP documentation](https://www.zaproxy.org/docs/) — OWASP. Accessed 2026-11-26.
- [Burp Suite documentation](https://portswigger.net/burp/documentation) — PortSwigger. Accessed 2026-11-26.
- [Certificate Transparency documentation](https://certificate.transparency.dev/) — Certificate Transparency project. Accessed 2026-11-26.
- [MDN — Using the Network panel](https://developer.mozilla.org/en-US/docs/Tools/Network_Monitor) — Mozilla. Accessed 2026-11-26.
- [CWE-200: Exposure of Sensitive Information to an Unauthorized Actor](https://cwe.mitre.org/data/definitions/200.html) — MITRE. Accessed 2026-11-26.
