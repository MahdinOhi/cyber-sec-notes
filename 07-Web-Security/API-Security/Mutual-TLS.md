---
title: "Mutual TLS"
aliases:
  - mTLS
  - Mutual TLS
tags:
  - web-security
  - api-security
  - cryptography
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Mutual TLS

> [!info]+ Key idea
>
> Mutual TLS (mTLS) is TLS where both sides present certificates. The client proves its identity with a certificate, and the server proves its identity as usual. In API systems this gives each workload a cryptographic identity that policy can use.

## 1. Fundamentals

### How it differs from ordinary TLS

When a browser visits a website, the server presents a certificate and the browser verifies it. The server usually does not require a certificate from the browser. That is one-way TLS. In mutual TLS, the server also sends a certificate request, and the client presents a certificate. The server verifies that certificate against a trusted certificate authority and checks that the identity in it is allowed.

The result is an authenticated channel in both directions. An attacker who can reach the server but lacks a valid client certificate cannot complete the handshake. A rogue server cannot impersonate the real one if the client verifies the server certificate against the expected authority.

### Why APIs use it

APIs in a microservice system need to know which workload is calling. A shared password or API key can be copied; a private key tied to a workload identity is harder to steal, and short-lived certificates limit the value if it is. A service mesh can issue and rotate these certificates automatically. Policy then refers to certificate identities rather than addresses. See [[Service-Meshes]] and [[Service-to-Service-Authorization]].

### Simple examples

1. A gateway accepts calls only from workloads with a certificate issued by the internal authority.
2. A service presents its certificate to a database to prove it is the orders service.
3. A client certificate expires after twenty-four hours and is rotated automatically.
4. A server does not verify the client certificate, so any client with a certificate is accepted.
5. A client disables server certificate verification to fix a development error, allowing interception.

> [!warning]+ A certificate without identity binding is not useful
>
> If every workload uses the same certificate, the handshake proves only that the caller has the shared key. Each workload needs a distinct identity encoded in its certificate.

### Terminology

| Term | Meaning |
|---|---|
| Certificate authority (CA) | An entity that signs certificates. |
| Client certificate | The certificate a client presents to prove identity. |
| Trust bundle | The set of CA certificates a party trusts. |
| Subject | The identity encoded in a certificate. |
| SAN | Subject Alternative Name, a field that carries identity values. |
| Certificate rotation | Replacing a certificate before it expires. |

## 2. Technical Internals

### The handshake

The client and server negotiate TLS. The server presents its certificate. The client verifies the chain against its trust bundle and checks the hostname. The server then requests a client certificate. The client sends its certificate and a signature over the handshake, proving possession of the private key. The server verifies the chain, checks the identity, and applies policy.

```mermaid
flowchart TD
  C["Client initiates TLS"] --> S["Server presents certificate"]
  S --> V["Client verifies server certificate"]
  V --> R["Server requests client certificate"]
  R --> P["Client presents certificate and proof"]
  P --> W["Server verifies chain and identity"]
  W --> A{"Identity allowed by policy?"}
  A -- "No" --> F["Reject handshake"]
  A -- "Yes" --> E["Encrypted channel established"]
```

The diagram shows identity verification before the channel is considered usable. A failure at any verification step stops the connection.

### Certificate contents and identity

A workload certificate usually encodes the service name, namespace, and environment in a subject or SAN field. Policy rules refer to those values. A certificate with a broad or generic identity gives the holder broad access. A well-designed issuance system derives identity from platform metadata that the workload cannot choose, such as its service account.

```bash
# Inspect a locally generated client certificate
openssl x509 -in lab-client.pem -noout -subject -issuer -dates
```

This command prints the subject, issuer, and validity window of a local certificate. `-noout` suppresses the encoded certificate, `-subject` shows the identity, `-issuer` shows the signing authority, and `-dates` shows validity. Expected output is three lines describing the lab certificate. Generate the certificate locally with a lab CA; do not use production material.

### Rotation and revocation

Short-lived certificates reduce exposure. A lifetime of hours or a day with automatic renewal is common in a mesh. Rotation requires overlapping validity so a service does not lose connectivity during renewal. Revocation is harder: a short lifetime often replaces a revocation list. If immediate revocation is needed, the server must check an online status source, which adds a dependency.

### Configuration example

```nginx
# Local illustration of mTLS on a reverse proxy
server {
    listen 8443 ssl;
    ssl_certificate lab-server.pem;
    ssl_certificate_key lab-server.key;
    ssl_client_certificate lab-ca.pem;
    ssl_verify_client on;
    proxy_pass http://127.0.0.1:8000;
}
```

This block requires a client certificate signed by the lab CA. `ssl_verify_client on` rejects a client without one. Expected behaviour is that a request without a certificate fails during the handshake. Verify the directives against your proxy version.

## 3. Security Analysis

### Root causes of mTLS failures

1. Client certificate verification disabled or set to optional.
2. A shared certificate across workloads.
3. Long-lived certificates with no rotation.
4. Identity in a field the workload can control.
5. Server certificate verification disabled by clients.
6. A trust bundle that includes an unrelated authority.
7. No policy on top of identity, so any valid certificate is allowed.

### Prerequisites

An attacker needs network reachability and, for a strong setup, a valid client certificate. If verification is optional, no certificate is needed. A weak issuance process may let an attacker obtain one.

### Exploitation mechanism

The attacker connects without a certificate if verification is optional. If a shared certificate exists, the attacker steals it from any workload. If identity is chosen by the client, the attacker requests a certificate with a privileged identity. If clients do not verify servers, the attacker can intercept traffic with a rogue server.

### Impact

Impact includes unauthorised access to internal services, impersonation of a privileged workload, and interception of traffic. Strong mTLS sharply reduces these risks; weak mTLS can give a false sense of security.

### Detection and prevention

Require client certificates on every internal listener. Issue a distinct short-lived identity per workload from a protected authority. Bind identity to platform metadata. Verify server certificates on every client. Build policy on top of identity, not instead of it. Monitor handshake failures and unexpected identities. See [[Mutual-TLS]] identity guidance in mesh documentation and [[Secrets-Management]] for private key storage.

## 4. Practical Implementation

### Local lab setup

```bash
openssl req -x509 -newkey rsa:2048 -nodes -keyout lab-ca.key \
  -out lab-ca.pem -days 1 -subj "/CN=Lab CA"
openssl req -newkey rsa:2048 -nodes -keyout lab-client.key \
  -out lab-client.csr -subj "/CN=lab-orders"
openssl x509 -req -in lab-client.csr -CA lab-ca.pem \
  -CAkey lab-ca.key -out lab-client.pem -days 1
```

These commands create a lab certificate authority and sign one client certificate with a one-day lifetime. `-nodes` leaves the key unencrypted for automation in the lab; do not use it for production keys. Expected output is OpenSSL generation messages. All material is local and disposable.

### Testing with and without a certificate

```bash
curl -s -i "https://127.0.0.1:8443/api/health"
curl -s -i --cacert lab-ca.pem --cert lab-client.pem \
  --key lab-client.key "https://127.0.0.1:8443/api/health"
```

The first request has no client certificate and should fail. The second presents the local certificate and should succeed. These are illustrative lab outcomes, not captured output.

### A Python client

```python
import requests

r = requests.get("https://127.0.0.1:8443/api/health",
                 cert=("lab-client.pem", "lab-client.key"),
                 verify="lab-ca.pem", timeout=5)
print(r.status_code)
```

This script presents a local client certificate and verifies the server against the lab CA. Install `requests` first. Expected result is `200` for a valid certificate. Printed values are expected classes, not captured output.

## 5. Advanced Topics

### TLS version status

TLS 1.3 is specified by RFC 8446, and RFC 9846 from July 2026 is the current specification that obsoletes it. Both describe TLS 1.3; mention the status when version accuracy matters. Configure modern protocol versions and cipher suites with forward secrecy. See `01-Networking-Fundamentals/` for protocol depth.

### Certificate issuance pipelines

A mesh certificate authority derives identity from the platform. A general deployment can use a private CA with an issuance service that authenticates workloads before signing. Protect the signing key in a hardware module or a managed key service. Log every issuance with the identity and the requester.

### Relationship to other controls

mTLS answers which workload is calling. It does not answer which user is calling or which record may be accessed. Those decisions still belong to [[Microservice-Authentication]] and [[Service-to-Service-Authorization]]. Treat mTLS as one layer in a defence-in-depth design.

> [!note]+ What was not tested
>
> The OpenSSL commands and requests are lab illustrations written for this note. They were not executed. Certificate fields depend on the tools and versions used.

### Applied context

This section applies the ideas above to mutual TLS. In practice the difference between a secure and an insecure implementation is usually one decision made in the right place. The lab comparison uses client certificate identity, because the contrast makes the decision visible. Work through the case slowly and name each value that crosses a trust boundary. The goal is not to memorise a payload but to recognise the shape of the defect when you meet it in real code.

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

- [RFC 8446 — TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF. 2018. Accessed 2026-11-26.
- [RFC 9846 — TLS 1.3 specification update](https://www.rfc-editor.org/rfc/rfc9846) — IETF. 2026. Accessed 2026-11-26.
- [RFC 5280 — X.509 Certificate and CRL Profile](https://www.rfc-editor.org/rfc/rfc5280) — IETF. 2008. Accessed 2026-11-26.
- [Istio documentation — Mutual TLS](https://istio.io/latest/docs/concepts/security/#mutual-tls-authentication) — Istio. Accessed 2026-11-26.
- [OpenSSL documentation](https://docs.openssl.org/) — OpenSSL project. Accessed 2026-11-26.
- [OWASP Transport Layer Protection Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Transport_Layer_Protection_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [SPIFFE documentation](https://spiffe.io/docs/latest/) — SPIFFE. Accessed 2026-11-26.
- [CWE-295: Improper Certificate Validation](https://cwe.mitre.org/data/definitions/295.html) — MITRE. Accessed 2026-11-26.
