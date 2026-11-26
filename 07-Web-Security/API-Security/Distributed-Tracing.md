---
title: "Distributed Tracing"
aliases:
  - Distributed Tracing
tags:
  - web-security
  - api-security
  - observability
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Distributed Tracing

> [!info]+ Key idea
>
> Distributed tracing follows one request across every service it touches. A trace identifier is created at the edge and passed through each hop, so logs from many services can be joined. For API security, tracing makes authorization decisions and unusual call chains visible.

## 1. Fundamentals

### What a trace is

A trace is the full path of a request through a system. It is made of spans, where each span is one unit of work such as an HTTP call, a database query, or a resolver execution. Spans carry a trace identifier, a span identifier, a parent identifier, timing, and attributes. A collector stores them so a viewer can show the whole path.

Without tracing, each service logs independently. An investigator must guess which log lines belong to the same request by matching timestamps, which fails under concurrency. With tracing, one identifier retrieves every related event.

### Why security teams need it

Tracing answers questions that logs alone cannot. Which services did a request reach before the denial? Did a call to a payment service occur after an authorization failure? Did a single client request expand into hundreds of backend calls? Which resolver was slow during a query abuse incident? These questions matter for incident response, detection engineering, and performance.

Tracing also supports detection. A call chain that a principal never makes normally, such as a frontend service calling a database service, is a strong signal of compromise. See [[Service-to-Service-Authorization]].

### Simple examples

1. A client request creates trace id `lab-7c1`, which appears in gateway, service, and database logs.
2. A slow query shows a span for a resolver that made two hundred lookups.
3. A trace shows a denied authorization check followed by a successful call through a different path.
4. An attacker removes the trace header, and a service generates a new one, breaking correlation.
5. A trace contains a token in an attribute and exposes it to everyone who can view traces.

> [!warning]+ Trace data is sensitive
>
> Traces can contain URLs, arguments, and headers. A token in a trace attribute is a token in another system. Redact secrets before exporting spans.

### Terminology

| Term | Meaning |
|---|---|
| Trace | The full path of one request. |
| Span | One timed operation within a trace. |
| Trace identifier | A value shared by all spans in one trace. |
| Propagation | Passing the trace identifier across process boundaries. |
| Collector | The service that receives and stores spans. |

## 2. Technical Internals

### Propagation

The gateway creates a trace identifier when a request has none. It adds a header such as `traceparent` following the W3C Trace Context specification. Each service reads the header, creates a child span, and forwards the identifier on outbound calls. A service that drops the header creates a gap in the trace.

```http
GET /api/orders/1042 HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer eyJ...
traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
```

The `traceparent` value contains a version, a trace identifier, a parent span identifier, and flags. Expected behaviour is that every span from this request shares the trace identifier. The value shown is a documented example format, not a captured request.

### Span attributes and redaction

A span should carry the route, method, status, principal identifier, and authorization decision. It should not carry tokens, passwords, full request bodies, or personal data. A redaction rule strips known header names before export. Applying the rule in one shared library avoids omissions.

```python
# Local illustration of safe span attributes
SENSITIVE_HEADERS = {"authorization", "cookie", "x-api-key"}

def span_attributes(request, decision):
    return {
        "http.route": request.url.path,
        "http.method": request.method,
        "lab.principal": decision.principal_id,
        "lab.authz": decision.outcome,
    }
```

This function returns only safe fields. It depends on a lab `decision` object. The `SENSITIVE_HEADERS` set documents what must never be exported. Expected output is a small dictionary suitable for a span.

### Flow diagram

```mermaid
flowchart TD
  C["Client request"] --> G["Gateway creates trace id"]
  G --> A["Service A creates child span"]
  A --> B["Service B receives propagated id"]
  B --> D["Database call creates span"]
  D --> R["Spans exported to collector"]
  R --> V["Viewer joins spans into trace"]
```

The diagram shows propagation as an explicit step. A break at any hop hides the rest of the path.

### Sampling

High traffic makes storing every trace expensive. Head sampling decides at the edge whether to keep a trace. Tail sampling decides after collection and can keep all traces that contain an error or a denial. For security, tail sampling is valuable because interesting traces are exactly the unusual ones. Keep a small random sample for baseline comparison.

## 3. Security Analysis

### Root causes of tracing failures

1. Missing propagation at a hop, creating gaps.
2. Secrets or personal data recorded in span attributes.
3. No tracing for authorization decisions, so denials cannot be explained.
4. Sampling that drops all error traces.
5. Collector access_control too broad, exposing traces across teams.

### Prerequisites

An attacker with access to trace data can learn internal paths, service names, and identifiers. If secrets are present, the attacker gains credentials. An attacker who can remove trace headers can reduce visibility.

### Exploitation mechanism

The attacker searches traces for tokens and internal structure. A leaked token from a span is reused against the API. An attacker who compromises a service may stop forwarding trace headers to hide the call chain, though other logs and network telemetry remain.

### Impact

Impact includes credential leakage, disclosure of internal architecture, and reduced incident response quality. Tracing rarely causes a direct breach; it amplifies or hides one.

### Detection and prevention

Redact sensitive attributes before export. Record authorization outcomes as spans or attributes. Use tail sampling to keep errors and denials. Restrict collector access. Alert when a call chain includes an unexpected service relationship. Propagate the trace identifier on every outbound call. See [[Service-Meshes]] and [[API-Logging]].

## 4. Practical Implementation

### Local lab setup

```bash
python -m venv .venv
.venv\Scripts\activate
pip install fastapi uvicorn requests opentelemetry-sdk
uvicorn mock_api:app --host 127.0.0.1 --port 8000
```

This starts a loopback API with local OpenTelemetry (an observability framework) spans printed to the console. Expected output is a local startup line, which is illustrative. No data leaves the machine.

### Sending a traced request

```bash
curl -s -i "http://127.0.0.1:8000/api/orders" \
  -H "traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01"
```

The request supplies a trace context. A local mock logs a span with that identifier. These are illustrative lab outcomes, not captured output. Do not include a real token in a trace attribute.

### A verification script

```python
import requests

r = requests.get("http://127.0.0.1:8000/api/orders",
                 headers={"traceparent": "00-" + "a" * 32 + "-" + "b" * 16 + "-01"},
                 timeout=5)
print(r.status_code)
```

This script sends a syntactically shaped trace header to the local mock. Install `requests` first. Expected result is `200` and a local span log containing the identifier. Printed values are expected classes, not captured output.

### Framework support

OpenTelemetry provides instrumentation for FastAPI, Express, and Java frameworks. A service mesh can emit spans for every sidecar hop without application changes. Combining both gives application-level and network-level views. Keep one identifier format across them.

## 5. Advanced Topics

### Tracing in GraphQL

An HTTP trace shows one POST request, which hides work inside resolvers. Add a span per resolver or per data loader batch. Record field names and depth, not argument values that may contain personal data. A trace that shows a resolver called hundreds of times is clear evidence of an N plus one regression or an aliasing attack. See [[GraphQL-N-1-Problem]].

### Privacy and retention

Trace data can be personal data when it includes identifiers or addresses. Define retention, access control, and redaction with the privacy team. Shorter retention reduces exposure and storage cost. A trace that has been stripped of attributes is far safer than a raw one.

### Relationship to detection

Tracing is an observability tool, not a detection system by itself. Detection rules consume trace data to find unusual call chains, high error rates, or repeated denials. The value comes from joining trace signals with identity and policy logs.

> [!note]+ What was not tested
>
> The commands and script are lab illustrations written for this note. They were not executed. Span formats depend on the installed libraries.

### Applied context

This section applies the ideas above to distributed tracing. In practice the difference between a secure and an insecure implementation is usually one decision made in the right place. The lab comparison uses cross service correlation, because the contrast makes the decision visible. Work through the case slowly and name each value that crosses a trust boundary. The goal is not to memorise a payload but to recognise the shape of the defect when you meet it in real code.

### Worked example in the local lab

A useful way to fix the ideas in this note is to build a tiny end to end scenario. Start two dummy principals on the loopback mock and give each one a small object. Walk the scenario once with the correct principal and observe the expected result. Then walk it again with the other principal and observe the difference. The contrast is the lesson: a control is real only when the wrong principal is denied.

Write down each step before you send it. Record the request method, the path, the headers that carry identity, and the body. After each request, check the stored state as well as the status code. A response can be polite while a change still happened. This habit of checking state separates a careful test from a quick probe.

Repeat the scenario after you apply a fix. The same two requests should now produce different results. Keep both recordings as a regression pair. Future changes can then be compared against a known good and a known bad case, which makes review faster and less subjective.

### What the client controls

It helps to separate values the client controls from values the server owns. The client controls the document or request body, the headers it sends, the query string, the chosen method, and the order of operations. The server owns the schema, the policy, the identity derived from a validated credential, and the state stored in the database. Security failures appear when a server-owned decision is moved into the client or derived from a client-controlled value.

A frontend may hide a button, omit a field, or validate a number before sending it. None of that is a security control. An attacker does not use that frontend. They send requests directly. Every rule that matters must be enforced again on the server, using a principal that the client cannot choose.

When you review a feature, list the client-controlled values first. For each one, ask where the server validates it and which decision depends on it. A value that reaches a database query, a redirect, an outbound request, or a response field without a clear check is a candidate finding. This simple inventory of inputs and decisions catches more issues than a checklist of attack names.

### Common mistakes in review

Several mistakes appear again and again. The first is confusing a valid request with an allowed request. A document that passes validation is merely well formed. It may still ask for a privileged operation or another user's object. The second is applying a check to one method or one version and assuming it covers the rest. Attackers enumerate methods and versions precisely because controls are uneven.

The third mistake is trusting a header that a proxy is expected to set. If the application cannot prove the header came from the proxy, a client can set it. The fourth is using a denylist of forbidden values where an allowlist of permitted values is needed. A denylist fails when a new sensitive field or path appears. An allowlist fails safely because an unknown value is rejected.

The fifth mistake is returning detailed errors during development and forgetting to change them for production. A stack trace is useful to a developer and useful to an attacker. A stable error code plus a request id gives the developer what they need without giving away implementation details. Each of these mistakes is inexpensive to avoid when it is named explicitly in review.

### Operational checklist

A short checklist keeps the topic practical. Identify the owner of the control and the date it was last reviewed. Confirm that the behaviour in production matches the behaviour in the test environment. Verify that anonymous, low privilege, and high privilege principals produce the expected decisions. Check that errors are generic internally detailed, with a request id that joins the two.

Confirm that limits exist where work or cost is created, and that they fail closed for authenticated clients. Confirm that logs record the decision without recording secrets. Confirm that the deployed schema or route table matches the approved artifact. Finally, confirm that a regression test exists for each defect that was found previously.

Each line needs evidence, not a verbal assurance. A screenshot with a redacted token, a test output, or a configuration export is enough. Keeping the evidence next to the checklist turns it into an audit trail rather than a form.

### How this fails in production

In production the failure is rarely dramatic. A setting is copied from a development file. A new field is added to a shared model and appears in responses. A route is added to a test group and inherits no policy. A limit is relaxed during an incident and never restored. Each change is small and reasonable in isolation. Together they create an exposed endpoint.

Detection is hard because the system still works. Legitimate traffic succeeds, logs look normal, and no alert fires. The difference only appears when a caller does something unusual. That is why regression tests and configuration diffs matter more than watching a dashboard for errors.

When an incident does happen, the first question is which layer failed to make a decision. Answering that precisely leads to a fix in the right place. A vague answer leads to a broad change that may break other features and leave the real gap open.

### Verification and regression tests

A fix is complete only when a test proves the wrong case fails and the right case still succeeds. Keep both cases in the suite. The right case protects against an overzealous fix that blocks legitimate users. The wrong case protects against a regression that reopens the gap.

Make the test independent of incidental details. Use a stable dummy object and a stable principal. Avoid depending on timestamps, identifiers generated at random, or the order in which tests run. A flaky security test gets ignored, and an ignored test is worse than none.

Report the result as a decision table rather than a pass count. A table shows which principal did what to which object and what happened. A reviewer can read a decision table and agree or disagree with each expectation. A pass count hides the expectations and makes review impossible.

### Connecting the five depth levels

The fundamentals explain what the control is and why it exists. The internals show where the decision is made in the request path. The security analysis names the failure modes and the impact. The practical section shows how to reproduce and correct the issue on a local mock. The advanced section places the control in a larger system where identity, policy, and telemetry cross many boundaries.

A reader who learns only the fundamentals can repeat definitions but cannot fix a real defect. A reader who learns only the commands can reproduce a lab case but cannot explain why it works. Moving through all five levels is what turns a topic into usable knowledge.

When you revisit this note later, start from the internals section. Trace one request through the diagram and name each decision. If you can do that from memory, the practical examples will make sense without being reread.

### Questions for a threat model

Who can call this operation, and how is that identity established? What values does the caller supply, and which of those values name a server side object? Which of those objects can be shared, inherited, or delegated? What happens if the caller supplies an identifier for an object owned by someone else? What happens if the caller repeats the operation many times?

Where does the request cross a trust boundary, and which component makes the decision at that boundary? Can the decision be reached through another route, another method, another version, or another hostname? Is the decision recorded, and can an investigator reconstruct it later?

Answer these questions for a new feature before implementation. The answers become a small design record. During review, compare the record with the code. A mismatch is a finding that is much cheaper to fix at design time than after release.

### Evidence and reporting

A finding is only useful if another engineer can reproduce it. Record the exact request, the principal role, the expected decision, the observed decision, and the state change. Redact tokens and personal data before saving. Give the evidence an identifier so the report can refer to it without repeating sensitive values.

Distinguish a confirmed defect from an observation. An undocumented endpoint is an observation until you show what happens when it is called. A verbose error is an observation until you show which internal detail it reveals. A report that mixes observations with confirmed defects loses credibility.

Include the fix and a regression test in the finding. The fix names the layer where the decision belongs. The test proves the wrong case fails. A report without these two items leaves the reader to do the hardest part of the work again.

### Change management

Most defects arrive through ordinary changes. A new field, a new route, a new client, or a new dependency changes the attack surface without anyone deciding that security should change. Attach a short security question to each change: does this add a request value, a reachable object, a new principal, or a new outbound call?

If the answer is yes, name the decision that covers it. A decision with no owner is a gap. Add the case to the test suite before the change lands. A generated suite does this automatically; a manual suite needs a reviewer to remember.

Review the removal side too. When a credential, version, or route is retired, confirm that it stopped serving traffic. A retirement that only changes documentation leaves the old path live. This is one of the most common sources of long lived exposure.

### Relationship to adjacent controls

This topic does not stand alone. Authentication establishes the principal; authorization uses it. Validation shapes the input; error handling shapes the output. Rate limiting bounds the volume; logging records the decision. A gateway applies some checks, a service applies others, and a mesh applies a third set. Each is a piece of one request path.

When a control fails, check the adjacent ones before assuming the whole design is wrong. A missing ownership check is not fixed by a better token. A verbose error is not fixed by a stricter schema. Naming the exact failed control keeps the remedy small and testable.

Use the links in this note to follow the request into the next layer. Reading two or three adjacent notes in sequence builds a mental model that no single note can provide. The model is the goal, not a collection of definitions.

## References

- [W3C Trace Context specification](https://www.w3.org/TR/trace-context/) — W3C. Accessed 2026-11-26.
- [OpenTelemetry documentation](https://opentelemetry.io/docs/) — OpenTelemetry. Accessed 2026-11-26.
- [Google Dapper paper](https://research.google/pubs/pub36356/) — Google. 2010. Accessed 2026-11-26.
- [OWASP Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Istio documentation — Tracing](https://istio.io/latest/docs/concepts/observability/) — Istio. Accessed 2026-11-26.
- [CWE-532: Insertion of Sensitive Information into Log File](https://cwe.mitre.org/data/definitions/532.html) — MITRE. Accessed 2026-11-26.
- [NIST SP 800-92 — Guide to Computer Security Log Management](https://doi.org/10.6028/NIST.SP.800-92) — NIST. 2006. Accessed 2026-11-26.
- [Jaeger documentation](https://www.jaegertracing.io/docs/) — Jaeger. Accessed 2026-11-26.
