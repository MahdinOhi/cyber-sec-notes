---
title: A01 2025 Broken Access Control
module: Security Standards and Frameworks
category: OWASP
difficulty: Intermediate
tags:
  - owasp
  - top-10
  - access-control
  - idor
  - ssrf
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://owasp.org/Top10/2025/A01_2025-Broken_Access_Control/
  - https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html
  - https://cwe.mitre.org/data/definitions/639.html
---

# A01:2025 Broken Access Control

> [!info]+ Key idea
>
> Broken access control lets a user act outside the permissions that were granted. It stays first in the 2025 Top 10, absorbs server-side request forgery, and is usually caused by missing or inconsistent server-side checks on object ownership and function access.

## Position and Data

A01 remains the most serious application security risk in the 2025 edition. OWASP maps 40 Common Weakness Enumerations (CWEs) to it, the most of any category. The average incidence rate is 3.74%, the maximum reported incidence is 20.15%, and OWASP reports 100% coverage among tested applications. More than 1.8 million occurrences and over 32,000 related common vulnerabilities and exposures (CVEs) appear in the contributed data.

Notable CWEs include CWE-200 Exposure of Sensitive Information to an Unauthorized Actor, CWE-201 Exposure of Sensitive Information Through Sent Data, CWE-918 Server-Side Request Forgery, and CWE-352 Cross-Site Request Forgery. The presence of SSRF is a deliberate 2025 change. OWASP folded it into A01 because both are failures to enforce what a request is allowed to do.

## Why A01 Stays First

A01 has held the top position since 2021 and was also first in 2017. Several reasons explain this stability. Authorization is required everywhere. Every feature that touches data needs a decision about who may use it. A single missed decision creates a flaw. Unlike a weak cipher or a missing header, authorization logic is custom to each application, so a library cannot cover all of it.

The category also benefits from broad testing. Almost any tester can change an identifier in a request and see whether the response changes. That makes access control findings easy to produce, which raises incidence in the data. Finally, modern architectures make consistency harder. A system with a web client, a mobile client, a partner API, and a batch job has many paths to the same data. Each path needs the same rule.

The 2025 decision to include SSRF reinforces the top rank. SSRF is frequent in applications that fetch remote resources, and its impact can be severe when it reaches cloud metadata services. Grouping it with other authorization failures reflects a root-cause view: the server failed to limit what a request may reach.

## Definition and Terminology

Access control is the enforcement of policy about who may do what. Three related terms are often confused.

Authentication answers "who are you?" It proves an identity. Authorization answers "what may you do?" It grants or denies a specific action. Auditing answers "what happened?" It records the decision. A01 is mainly about authorization failures, though weak authentication can cause the same harm and is covered in [[11-A07-2025-Authentication-Failures|A07]].

Access control operates at several levels. Function-level authorization asks whether the caller may use an endpoint at all. Object-level authorization asks whether the caller may access a specific record. Property-level authorization asks whether the caller may read or change a specific field. A system may get one level right and the others wrong. The API Security Top 10 splits these concerns into [[17-API1-BOLA|API1]], [[19-API3-Broken-Object-Property-Level-Authorization|API3]], and [[21-API5-Broken-Function-Level-Authorization|API5]].

Least privilege is the principle that an account or process should have only the permissions it needs. Deny by default is its practical form: access is denied unless a rule grants it. Many A01 failures happen when a system grants access by default and relies on the caller to stay inside limits.

## Authorization Models

Three models appear in most applications. Understanding them helps place controls correctly.

Role-based access control (RBAC) grants permissions to roles, and assigns roles to users. A user is an editor, an auditor, or an administrator. RBAC is simple and maps well to organizational structures. Its weakness is that it says nothing about which record a role may touch. An editor role may allow editing any document unless ownership is added separately.

Attribute-based access control (ABAC) evaluates attributes of the subject, the resource, and the environment. A rule might allow access when the subject's department matches the record's department and the request comes from a managed device. ABAC is flexible but harder to test, because the decision depends on many inputs.

Relationship-based access control (ReBAC) grants access through relationships between entities. A user may read a document because they are a member of the team that owns it. Social networks and collaborative tools rely on this model.

Most web systems combine them. A role gates the function, an ownership attribute gates the record, and a relationship gates sharing. A robust implementation puts the decision in one place, such as a policy function, and calls it from every endpoint. Scattering checks across controllers is the main source of inconsistency.

> [!note]+ Ownership is a data property
>
> Ownership should live with the record, not in the URL. A query that filters by owner is harder to forget when the data model forces it. Some teams use row-level security in the database as a second layer.

## Root Cause

The root cause is a missing, incomplete, or inconsistent authorization decision on the server. Several patterns produce it.

Developers often check identity but not ownership. They verify that the caller has a valid session, then query a record using an identifier from the request. Because the caller is logged in, the code assumes the request is legitimate. This is an insecure direct object reference (IDOR). The flaw is not the identifier; it is the absence of an ownership predicate.

Another pattern is putting access control in the browser. JavaScript may hide an administrative button, but an attacker can send a request directly with a command line tool. Any control that runs on a system the attacker controls is not a control.

A third pattern is inconsistency. A read endpoint checks ownership, but the update endpoint does not. A new administrative endpoint is added without a role check. A mobile client gains access to a parameter that the web client never exposed. Each gap is a separate path around the policy.

Metadata manipulation is a fourth pattern. A JSON Web Token (JWT), cookie, or hidden field may carry a role or identity value. If the server trusts that value without verification, an attacker can change it. Abusing token invalidation also belongs here: a revoked token that still works is an access control failure.

CORS misconfiguration is a fifth pattern. Cross-Origin Resource Sharing controls which browser origins may read responses. A permissive policy lets a malicious site read authenticated data from a user's browser.

## Attack Surface

Every place that accepts an identifier or invokes a function is part of the attack surface.

- URL path and query parameters that name records, accounts, or documents.
- Request bodies and form fields that carry identifiers or roles.
- Hidden fields and client-side state that the client can modify.
- API endpoints for create, read, update, and delete, especially new ones added late.
- Administrative pages and functions reached by force browsing.
- Static files under a web root, including backups, compiled classes, and repository metadata.
- Redirect parameters that can send a user to an untrusted site.
- Cross-origin resource sharing policy and preflight handling.
- URL-fetching features such as image import, webhook testing, PDF generation, and link preview.
- Cloud storage objects with broad permissions.

SSRF deserves special attention. It occurs when an application fetches a remote resource from a user-supplied address without validation. The attacker makes the server send a request to an unexpected destination. Because the request comes from the server, it may reach internal services, cloud metadata endpoints, or systems behind a firewall or virtual private network (VPN). In the 2025 edition this is A01, and in the API edition it is API7; see [[23-API7-Server-Side-Request-Forgery|API7 SSRF]].

## Technical Mechanism

The diagram below shows a normal authorized request and an attacker's bypass. The key difference is that the server-side ownership check is missing on one path.

```mermaid
sequenceDiagram
  participant U as Legitimate user
  participant A as Attacker
  participant W as Web application
  participant D as Database
  participant I as Internal service
  U->>W: GET /records/42 with session
  W->>D: SELECT where id=42 and owner=subject
  D-->>W: Row owned by user
  W-->>U: 200 with data
  A->>W: GET /records/43 with session
  W->>D: SELECT where id=43
  D-->>W: Row of another user
  W-->>A: 200 with data
  A->>W: POST /fetch with url=internal-service
  W->>I: Request from server network
  I-->>W: Sensitive internal response
  W-->>A: 200 with internal data
```

The first exchange shows a correct check. The query contains an owner predicate tied to the authenticated subject. The second exchange omits that predicate, so the attacker receives another user's row. The third exchange shows SSRF. The attacker supplies a URL; the server fetches it from a privileged network position and returns the result.

A secure design applies four rules at each boundary. Deny by default. Check the rule on the server. Bind the decision to the authenticated subject, not to a client-supplied role. Record failures so repeated attempts can be detected.

## SSRF Mechanics in Detail

SSRF is a confused deputy problem. The attacker cannot reach an internal service directly, so they trick a server that can reach it into making the request. The server acts as a deputy with more privilege than the attacker.

Common entry points include URL preview fields, image import by URL, webhook configuration, report generators that fetch templates, and document conversion services. A feature is risky whenever the application accepts a location and then connects to it.

The attack has several variants. A basic variant targets an internal HTTP service on the same host or network. A blind variant does not return the response, so the attacker infers success through timing or error differences. A cloud metadata variant targets the metadata address used by cloud providers; a response may contain temporary credentials. A redirect variant starts with an allowed address that redirects to a forbidden one. A DNS rebinding variant resolves a hostname to a public address during validation and to a private address during connection.

Defenses must address the whole chain. Validate the scheme and address. Resolve host names before connecting and check the resolved addresses against private, loopback, link-local, and reserved ranges. Disable automatic redirects, or revalidate each hop. Pin the validated address so DNS cannot change between check and use. Use an outbound proxy that enforces the same rules. Keep metadata services behind an authentication requirement where possible.

The secure example earlier uses a host allow-list, which is a good teaching step but insufficient alone. Production code needs the full chain. This limitation is worth stating in any report, because a partial fix can give false assurance.

## Vulnerable Local Example

The following Python example uses a small in-memory dictionary to model records. It runs locally and uses synthetic data. It deliberately omits ownership checks so a reader can see the flaw.

Purpose: demonstrate IDOR and SSRF patterns in a local script. Prerequisites: Python 3.8 or newer. Dependencies: none. Installation: none. Code validation: `NOT_TESTED` unless run locally.

```python
RECORDS = {
    42: {"owner": "alice", "note": "synthetic invoice for Alice"},
    43: {"owner": "bob", "note": "synthetic invoice for Bob"}
}

def get_record(record_id, current_user):
    return RECORDS.get(record_id)

def fetch_url(url):
    from urllib.request import urlopen
    with urlopen(url, timeout=2) as response:
        return response.read(200)

print(get_record(43, "alice"))
print(fetch_url("http://127.0.0.1:8080/internal-status"))
```

The `get_record` function accepts `current_user` but never uses it. Calling it with Alice's identity and Bob's record id returns Bob's note. The `fetch_url` function accepts any address and opens it from the server. Pointed at a local internal service, it returns data the caller should not see.

Expected output format: the first print shows Bob's dictionary. The second shows bytes from the local endpoint or an exception if no server is running. Error handling is intentionally minimal. Security considerations: use only local addresses and synthetic data. Do not run this against shared systems. Limitations: a real application has persistent storage, a real identity system, and a router. Testing method: run the script and confirm that Alice receives Bob's note; this verifies the flaw exists.

## Secure Local Example

The corrected version adds an ownership check and an allow-list for fetch targets.

```python
from urllib.parse import urlparse

ALLOWED_HOSTS = {"localhost", "127.0.0.1"}

RECORDS = {
    42: {"owner": "alice", "note": "synthetic invoice for Alice"},
    43: {"owner": "bob", "note": "synthetic invoice for Bob"}
}

def get_record(record_id, current_user):
    row = RECORDS.get(record_id)
    if row is None or row["owner"] != current_user:
        return None
    return row

def fetch_url(url, current_user):
    parsed = urlparse(url)
    if parsed.scheme != "http" or parsed.hostname not in ALLOWED_HOSTS:
        raise ValueError("target not permitted")
    if current_user != "admin":
        raise PermissionError("fetch requires admin role")
    from urllib.request import urlopen
    with urlopen(url, timeout=2) as response:
        return response.read(200)
```

`get_record` now returns None unless the row exists and its owner matches the caller. A web layer should translate None into 404 rather than 403, so the endpoint does not confirm that the record exists. `fetch_url` enforces three controls: scheme restriction, host allow-list, and a role check. It rejects any other target before opening a connection.

Expected output format: `get_record(43, "alice")` returns None, and `fetch_url` raises `ValueError` for an external host. Limitations: an allow-list of host names is not enough in production because DNS rebinding and redirects can bypass it. Production code should resolve and pin addresses, block private ranges, disable redirects, and use an outbound proxy. Testing method: call the functions with mismatched users and disallowed hosts and confirm the denials.

## Detection

Detection combines code review, testing, and monitoring.

In code review, search for database queries that use an identifier from the request without an ownership predicate. Search for endpoint functions that lack a role or permission check. Look for client-supplied role fields, hidden form values, and JWT claims that are trusted without verification.

In monitoring, log every authorization failure with the subject, resource identifier, action, and source address. Alert on repeated failures from one subject or on failures across many distinct object identifiers. A single failure may be a mistake. A sequence of failures across sequential identifiers suggests enumeration.

A09 Security Logging and Alerting Failures explains why these events need alerts, not just storage. A well-designed honeytoken record can produce almost no false positives: a record no real user should ever read generates an alert on any access.

## Testing in a Local Lab

Use two accounts in a local application. Alice owns record 42; Bob owns record 43.

1. Log in as Alice and read record 42. Expect success.
2. Log in as Alice and request record 43. Expect 403 or 404 with no record data in the body.
3. Repeat step 2 with a modified request body and header. Expect the same denial.
4. Log in as Bob and call the endpoint that updates record 42. Expect denial and no change.
5. Call the same endpoints without a session. Expect 401.
6. Force browse to an administrative path as a normal user. Expect denial.
7. Use the local fetch feature to request an internal address and an external address. Expect both denied unless explicitly allowed.
8. Attempt to replay a logged-out token. Expect denial.

Test the response body, not only the status code. An error page that contains the record's fields is still a disclosure. Also test create and delete, since read checks are often added while write checks are forgotten. [[28-WSTG|WSTG]] and [[33-Juice-Shop-and-WebGoat|Juice Shop]] provide local exercises for these cases.

## Mitigation and Controls

OWASP recommends the following controls.

- Deny by default except for public resources.
- Implement access control once and reuse it. Minimize CORS usage.
- Enforce record ownership in models, so queries cannot easily omit the owner predicate.
- Enforce unique business limits in domain models.
- Disable directory listing and keep metadata and backup files out of web roots.
- Log access control failures and alert on repeated failures.
- Rate limit API and controller access to slow automated tooling.
- Invalidate stateful session identifiers on logout. Keep stateless JWTs short-lived and use refresh tokens with revocation.
- Use established toolkits that provide declarative access controls.
- Include functional access control in unit and integration tests.

For SSRF specifically, validate destination addresses, prefer an allow-list, resolve addresses before connecting, block private and link-local ranges, disable redirects, and route outbound requests through a controlled proxy. Do not rely on string checks of the URL alone.

## CWEs and Mapped Controls

| CWE | Weakness | Primary control |
|---|---|---|
| CWE-200 | Exposure to unauthorized actor | Server-side authorization and data classification |
| CWE-201 | Exposure through sent data | Response filtering and property-level checks |
| CWE-352 | Cross-Site Request Forgery | Anti-CSRF tokens and SameSite cookies |
| CWE-425 | Direct request or forced browsing | Deny by default and route-level checks |
| CWE-639 | Authorization bypass through user-controlled key | Ownership predicate on every query |
| CWE-862 | Missing Authorization | Central middleware applied to all routes |
| CWE-863 | Incorrect Authorization | Tested role and ownership logic |
| CWE-918 | Server-Side Request Forgery | Destination validation and outbound proxy |
| CWE-1275 | Sensitive cookie with improper SameSite | Secure cookie attributes |

These weaknesses map to ASVS V8 Authorization; see [[27-ASVS|ASVS]]. The Proactive Controls C1 covers access control implementation.

## Cross-Site Request Forgery Within A01

Cross-site request forgery (CSRF) appears in A01 through CWE-352. It is an authorization failure in the sense that the server accepts a state-changing request without confirming that the user intended to make it. A browser automatically attaches cookies to cross-site requests. If a victim is logged in, a malicious page can cause the browser to send a request that the server treats as authorized.

Three defenses are common. An anti-CSRF token is a random value tied to the session and included in each state-changing request. The server compares the submitted token with the stored one. A SameSite cookie attribute tells the browser not to send the cookie on cross-site requests. Custom request headers combined with CORS checks can also help, because a cross-site form cannot set arbitrary headers.

State-changing operations should use appropriate methods. A GET request should not modify data, because GET is easy to trigger through an image tag or link. A02 Security Misconfiguration also touches this area through cookie attributes; see [[06-A02-2025-Security-Misconfiguration|the A02 note]].

## Key Takeaways

The following points are worth keeping after the detail has faded.

First, broken access control is a root cause, not a single bug. A fix that applies only to the code that produced a finding will not protect the next feature. A fix that changes a policy, a shared component, or a design rule protects every path that uses it.

Second, every decision has a location. The server makes it at a trust boundary. A client cannot be trusted with a security decision, because the attacker controls the client. This rule explains why the mechanisms in this note belong in server-side code and configuration.

Third, a control without evidence is an assertion. Requirements, threat models, test matrices, and alert rules are the records that show a control exists. Reviewers and auditors work from records, not from confidence.

Fourth, detection and response are part of the design. A preventive control can fail. A log that records the failure and an alert that triggers a response turn a silent failure into a visible event. This is why the logging category and this topic often appear together in a review.

Fifth, risk depends on context. The same weakness in a local lab exercise and in a payment service has different consequences. Use the category guidance to structure thinking, then apply the organization's own data classification and exposure to set priority.

## Common Audit Findings

Reviews of broken access control commonly produce the following observations.

A policy exists in a document but not in code. The team can describe the rule but cannot show where it is enforced. The remedy is to express the rule in a shared component.

A control covers one environment but not another. Development and staging are hardened while production drifts, or the reverse. The remedy is automated deployment from one baseline.

A test checks the happy path only. The negative case that matters most is never exercised. The remedy is a matrix with explicit expected results for each actor.

An exception has no owner or expiry. What began as a temporary workaround becomes permanent. The remedy is an exception register with review dates.

An alert exists but no playbook explains the response. The alert arrives and is ignored. The remedy is a use case with an action.

Each observation is process-level. Technical fixes alone will not prevent recurrence.

## Review Questions

1. What asset does this note help protect, and where does its data cross a trust boundary?
2. Which decision must the server make at that boundary?
3. What happens if the decision code fails or is unavailable?
4. What record proves that the decision was made correctly on the last release?
5. Which test would catch a regression introduced by a harmless-looking refactor?
6. How would an attacker automate an attack against this boundary?
7. What would you change first with a one-week budget and a two-person team?

## How to Practise

Use a local application and synthetic data. Start by drawing the relevant part of the architecture. Mark the boundary. Write the policy in one sentence. Implement the smallest control that enforces it. Write a test that fails without the control. Add a log event for the decision. Run the test after a deliberate regression.

Repeat the exercise with a second actor who has different permissions. Most controls that look correct with one actor fail with two. This is the cheapest way to find the gap before an attacker does.

Keep the artifacts in version control with the code. A note in a chat message disappears. A requirement, a test, and a log event survive.

Related notes: [[17-API1-BOLA|API1]], [[23-API7-Server-Side-Request-Forgery|API7]].

## Common Mistakes

- Checking authorization only in the client. An attacker controls the client.
- Checking that a user is logged in and assuming that proves ownership.
- Returning different errors for "not found" and "not allowed" so attackers can enumerate records.
- Forgetting write endpoints. Read checks are added more often than update and delete checks.
- Trusting a role field supplied by the client or stored in an unsigned token.
- Using a deny-list for SSRF. Attackers can use redirects, alternative IP formats, and DNS rebinding.
- Keeping revoked tokens valid until expiry. Revocation must be checked.

## Relationship to Other Notes

A01 connects directly to [[15-Top-10-2021-to-2025-Comparison|the 2021-to-2025 comparison]] because SSRF moved here. It overlaps with [[17-API1-BOLA|API1]] at the object level, [[19-API3-Broken-Object-Property-Level-Authorization|API3]] at the property level, and [[21-API5-Broken-Function-Level-Authorization|API5]] at the function level. [[22-API6-Sensitive-Business-Flows|API6]] covers abuse that may pass authorization checks but still harm the business.

## Summary

Broken access control remains the top risk because authorization is easy to omit and hard to make consistent. The fix is server-side, centralized, deny-by-default checks bound to the authenticated subject, plus logging and rate limits. The 2025 edition adds SSRF to this category, so destination validation is now part of A01.

## References

- [OWASP Top 10 2025: A01 Broken Access Control](https://owasp.org/Top10/2025/A01_2025-Broken_Access_Control/) — OWASP Top 10 Team. Accessed 2026-11-27.
- [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) — OWASP Foundation. Accessed 2026-11-27.
- [OWASP Proactive Controls: Implement Access Control](https://top10proactive.owasp.org/archive/2024/the-top-10/c1-accesscontrol/) — OWASP Foundation. Accessed 2026-11-27.
- [OWASP Web Security Testing Guide: Authorization Testing](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/05-Authorization_Testing/) — OWASP Foundation. Accessed 2026-11-27.
- [OWASP API Security Top 10 2023: API1 Broken Object Level Authorization](https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/) — OWASP API Security Project. Accessed 2026-11-27.
- [CWE-639 Authorization Bypass Through User-Controlled Key](https://cwe.mitre.org/data/definitions/639.html) — MITRE. Accessed 2026-11-27.
- [CWE-918 Server-Side Request Forgery](https://cwe.mitre.org/data/definitions/918.html) — MITRE. Accessed 2026-11-27.
- [OWASP Application Security Verification Standard V8 Authorization](https://owasp.org/www-project-application-security-verification-standard/) — OWASP Foundation. Accessed 2026-11-27.
