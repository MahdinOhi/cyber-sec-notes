---
title: "API Fuzzing"
aliases:
  - API Fuzzing
tags:
  - web-security
  - api-security
  - testing
type: tool
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# API Fuzzing

> [!info]+ Key idea
>
> Fuzzing sends many varied inputs to an API and watches for crashes, unhandled errors, validation gaps, and unexpected behaviour. It finds cases a human did not think to try. Run it only against a local mock with dummy data and bounded request rates.

## 1. Fundamentals

### What fuzzing adds

Manual tests use values chosen from known rules. Fuzzing uses generated values: random bytes, boundary numbers, long strings, unusual Unicode, malformed JSON, and repeated structures. It explores the space between the cases a tester wrote by hand. The goal is not to guess a password but to find a parser or validation defect.

A fuzzer needs three things: a seed request, a mutation strategy, and an oracle. The seed is a valid request captured from the local API. The strategy changes parts of it. The oracle decides what counts as interesting, such as a `500` response, a change in response length, or a timeout.

### Simple examples

1. A string parameter receives a very long value and the server returns a stack trace.
2. A JSON body receives an extra closing brace and the parser throws an unhandled exception.
3. A numeric field receives a huge integer and the database overflows.
4. A repeated nested object causes the parser to consume memory.
5. A URL parameter receives a value that changes the response shape unexpectedly.

> [!warning]+ Lab-only and rate-bounded
>
> Fuzzing generates many requests. Point it at `127.0.0.1`, use dummy data, and cap the request rate so the mock is not overwhelmed. Never fuzz a system you do not own.

### Terminology

| Term | Meaning |
|---|---|
| Seed | The valid request used as a starting point. |
| Mutation | A change applied to a seed. |
| Oracle | The rule that decides whether a response is interesting. |
| Corpus | The set of seeds and generated inputs. |
| Coverage | How much of the code or schema the fuzzing exercised. |

## 2. Technical Internals

### Choosing a strategy

Mutation-based fuzzing changes a captured request: replace a value, add a field, truncate the body, change a content type. Generation-based fuzzing builds requests from a schema, using declared types and formats. Generation gives better coverage of the documented surface; mutation finds parser edge cases. Use both when time allows.

```mermaid
flowchart TD
  S["Capture valid seed request"] --> M["Apply mutations"]
  G["Generate values from schema"] --> M
  M --> X["Send to local mock at bounded rate"]
  X --> O["Apply oracle to responses"]
  O --> F["Save interesting cases"]
```

The diagram shows fuzzing as a loop: seeds and generated values feed mutations, responses feed the oracle, and interesting cases are saved for review.

### An oracle

An oracle is a rule, not a human. Common rules include: status `500`, a body containing words such as `traceback` or `exception`, a response much larger than the baseline, a timeout, and a state change on a read request. A response that differs from the baseline without an obvious error is worth review because it may indicate a type confusion.

```python
import requests
import random
import string

BASE = "http://127.0.0.1:8000/api/search"

def random_string(n):
    return "".join(random.choice(string.ascii_letters) for _ in range(n))

for _ in range(50):
    payload = {"term": random_string(random.randint(1, 500))}
    r = requests.post(BASE, json=payload, timeout=5)
    if r.status_code >= 500 or "traceback" in r.text.lower():
        print("interesting", len(payload["term"]), r.status_code)
```

This script generates fifty random string lengths and flags server errors or tracebacks. Install `requests` first. It targets the loopback mock with a small, bounded run. Printed lines are candidate findings, not captured output. Review each one manually.

### Rate limiting the fuzzer

A fuzzer that sends thousands of requests per second can exhaust its own lab. Add a small delay between requests or use a rate limiter in the script. Document the rate and the duration. A fuzzing run that triggers the API's rate limit produces `429` responses that pollute the oracle; either raise the lab limit or treat `429` as a skip.

### Structured fuzzing of JSON

JSON fuzzing includes wrong types, duplicate keys, deeply nested objects, very large arrays, and numbers beyond the expected range. Duplicate keys are interesting because two parsers may choose different values. Deep nesting tests recursion limits. Large arrays test size bounds. A schema-aware fuzzer can produce these systematically from the declared types.

## 3. Security Analysis

### Root causes found

1. Unhandled exceptions on unusual input.
2. No maximum on string, list, or nesting size.
3. Parser differences between gateway and application.
4. Validation applied after the expensive operation.
5. Type confusion where a string is accepted for a number and reaches a backend.
6. Verbose error messages that leak internals.

### Impact

Findings include denial of service, information disclosure through errors, and validation bypass that leads to injection or mass assignment. A fuzzer rarely proves a high-severity issue on its own; it produces candidates that a tester then confirms with a targeted request.

### Prevention

Use strict schemas with bounded types. Catch exceptions and return generic errors. Validate before expensive work. Test parser agreement between layers. Add discovered cases to the regression suite so the same input can never break the API again. See [[API-Input-Validation-Testing]].

## 4. Practical Implementation

### Local lab setup

```bash
python -m venv .venv
.venv\Scripts\activate
pip install fastapi uvicorn requests
uvicorn mock_api:app --host 127.0.0.1 --port 8000
```

This starts a loopback mock with a search endpoint. Expected output is a local startup line, which is illustrative. All data is dummy.

### Capturing a seed

```bash
curl -s -i -X POST "http://127.0.0.1:8000/api/search" \
  -H "Content-Type: application/json" \
  -d '{"term":"lab"}'
```

The request is a valid seed. Its body shape becomes the template for mutations. These are illustrative lab outcomes, not captured output.

### Using OWASP ZAP

OWASP ZAP includes a fuzzer that takes a request from its history and a file of values. In a lab, capture the seed request with ZAP as a proxy, select the parameter, and supply a local wordlist of boundary values. Run the fuzzer with a modest thread count. Review only the responses flagged by the oracle. See [[API-Traffic-Inspection]] for capture setup.

### Using Burp Suite Community

Burp Repeater can send one mutated request at a time, which is slow but precise. The Community edition lacks the full Intruder feature set, so Python or ZAP is better for larger runs. Do not attempt to bypass tool limits; use the lab-appropriate tool.

### Reporting

Record the seed, the number of requests, the rate, the oracle rules, and each interesting case with a redacted response. Label all output as illustrative unless captured in your own lab. A finding must be confirmed with a manual request before it is reported as a vulnerability.

## 5. Advanced Topics

### Coverage-guided fuzzing

Coverage-guided fuzzers instrument the application and keep inputs that reach new code paths. This finds deeper defects than random mutation but requires build-time instrumentation. It is common for parsers and less common for web APIs, where network and database state dominate.

### Stateful fuzzing

An API with state needs sequences, not single requests. A fuzzer may create an order, then mutate the payment call, then read the result. Building stateful seeds is more work but finds workflow defects that stateless fuzzing misses. Connect this to business flow testing in [[API6-2023-Unrestricted-Access-to-Sensitive-Business-Flows]].

### Relationship to other tests

Fuzzing complements [[API-Input-Validation-Testing]] and [[API-Schema-Testing]]. Manual boundary tests prove known rules; fuzzing finds unknown ones. Both feed the same regression suite.

> [!note]+ What was not tested
>
> The script and commands are lab illustrations written for this note. They were not executed. Responses depend on the mock implementation.

### Applied context

This section applies the ideas above to API fuzzing. In practice the difference between a secure and an insecure implementation is usually one decision made in the right place. The lab comparison uses generated inputs and oracles, because the contrast makes the decision visible. Work through the case slowly and name each value that crosses a trust boundary. The goal is not to memorise a payload but to recognise the shape of the defect when you meet it in real code.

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

- [OWASP Fuzzing guide](https://owasp.org/www-community/Fuzzing) — OWASP. Accessed 2026-11-26.
- [OWASP ZAP fuzzing documentation](https://www.zaproxy.org/docs/desktop/addons/fuzzer/) — OWASP. Accessed 2026-11-26.
- [OWASP Input Validation Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [PortSwigger — Burp Suite Community](https://portswigger.net/burp/communitydownload) — PortSwigger. Accessed 2026-11-26.
- [CWE-20: Improper Input Validation](https://cwe.mitre.org/data/definitions/20.html) — MITRE. Accessed 2026-11-26.
- [CWE-248: Uncaught Exception](https://cwe.mitre.org/data/definitions/248.html) — MITRE. Accessed 2026-11-26.
- [Python requests documentation](https://requests.readthedocs.io/) — Requests maintainers. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide — Input Validation](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
