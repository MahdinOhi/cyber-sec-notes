---
title: "Secrets Management"
aliases:
  - Secrets Management
tags:
  - web-security
  - api-security
  - operations
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Secrets Management

> [!info]+ Key idea
>
> A secret is a credential a system uses to authenticate: an API key, a database password, a signing key, or a certificate private key. Secrets management covers how secrets are stored, delivered, rotated, and revoked. A secret in source code, a log, or a container image is already exposed.

## 1. Fundamentals

### What counts as a secret

A secret is any value that grants access when known. Passwords, API keys, private keys, tokens used by services, webhook signing secrets, and encryption keys all qualify. Configuration values such as a log level or a feature flag are not secrets. The distinction matters because secrets need a different storage and delivery mechanism.

A common mistake is to treat a value as non-secret because it is "internal". An internal API key still grants access to data. A staging credential still opens a database. If knowing the value grants access, it is a secret.

### Why APIs have many secrets

A modern API system has secrets everywhere: the gateway's upstream credentials, service-to-service tokens, database passwords, third-party API keys, webhook signing secrets, and TLS private keys. The number grows with each integration. Manual handling does not scale; a managed store and automated injection are needed.

### Simple examples

1. A developer commits a database password to a repository. It remains in history after deletion.
2. A webhook secret appears in a debug log and is copied to a log aggregation service.
3. A service uses one API key for every environment, so a staging leak affects production.
4. A signing key never rotates because nobody knows which clients use it.
5. A container image contains a credential that anyone who can pull the image can read.

> [!warning]+ Delete-and-push is not rotation
>
> Removing a secret from a repository does not undo the exposure. Copies may exist in clones, logs, caches, and forks. Rotate the secret and treat the old value as compromised.

### Terminology

| Term | Meaning |
|---|---|
| Secret manager | A service that stores secrets with access control and audit. |
| Rotation | Replacing a secret with a new one on a schedule or after exposure. |
| Injection | Delivering a secret to a workload at runtime, usually as an environment variable or file. |
| Envelope encryption | Encrypting data keys with a master key held in a key service. |
| Blast radius | The scope of access granted by one compromised secret. |

## 2. Technical Internals

### A secret lifecycle

A secret is created by a trusted generator, stored in a managed store, delivered to the workload at runtime, used without being written to disk or logs, rotated on a schedule, and revoked when no longer needed. Each stage needs control:

1. Generation: use a cryptographically secure random source. Never invent keys from passwords.
2. Storage: a managed store with access control, encryption, and audit.
3. Delivery: inject at runtime into the process that needs it.
4. Use: keep it in memory, never log it, never place it in a URL.
5. Rotation: support overlapping old and new values so clients do not break.
6. Revocation: invalidate the old value and confirm it no longer works.

```mermaid
flowchart TD
  G["Generate secret with secure randomness"] --> S["Store in managed vault"]
  S --> P["Authorize workload access"]
  P --> I["Inject at runtime"]
  I --> U["Use without logging"]
  U --> R["Rotate on schedule"]
  R --> V["Revoke old value"]
```

The diagram shows rotation and revocation as part of the lifecycle, not optional extras. A secret without a retirement plan lasts forever.

### Access control and auditing

A secret manager should answer three questions for each request: which identity is asking, which secret it wants, and whether that identity is allowed. Identity should be a workload identity from the platform, not a static credential. Every read is logged with the identity and time. An unusual spike in reads is a signal of compromise.

### Injection patterns

Environment variables are common but visible in some process listings and crash dumps. Mounted files with restrictive permissions are often safer. A sidecar or agent can fetch a secret and expose it locally with a short lifetime. The chosen pattern should keep the value out of images, repositories, and logs. In a local lab, a file with mode `0600` is acceptable; in production, use the platform's managed mechanism.

```bash
# Local lab illustration: inject a dummy secret from a protected file
export LAB_API_KEY="$(cat ./lab-secrets/api-key.txt)"
curl -s -i "http://127.0.0.1:8000/api/orders" \
  -H "X-API-Key: $LAB_API_KEY"
```

This block reads a local dummy key into an environment variable and uses it in a request. `cat` reads the file and the command substitution assigns it. Expected output is the response from the local mock. Never use this pattern with a real secret outside a lab, and never echo the value to a terminal or log.

### Rotation design

Rotation requires the consumer to accept the new value before the old one is revoked. A common pattern publishes two keys with identifiers. Clients present the key identifier, and the server looks up the matching secret. During a rotation window both are valid. After the window, the old key is removed and a monitor confirms it is no longer accepted. See [[JWT-Verification]] in `04-Authentication-Security/` for JWKS key rotation as an example.

## 3. Security Analysis

### Root causes

1. Secrets committed to source code or images.
2. Secrets in logs, error messages, or URLs.
3. Shared secrets across environments or services.
4. No rotation or revocation process.
5. Broad read access to the secret store.
6. No audit of secret access.
7. A secret used for more than one purpose, which enlarges the blast radius.

### Prerequisites

An attacker needs access to a repository, an image, a log, a backup, or a compromised workload. Secrets leak through many ordinary channels, not only through attacks.

### Exploitation mechanism

The attacker searches repositories, images, logs, client bundles, and configuration files for key-like strings. A found key is used directly against the API. If it is shared across environments, the impact crosses boundaries. If it never rotates, the attacker keeps access for a long time.

### Impact

Impact includes unauthorised API access, database access, ability to sign tokens or webhooks, and lateral movement. A signing key leak is especially severe because it lets an attacker mint credentials.

### Detection and prevention

Scan repositories and images for secrets before merge and on a schedule. Log secret reads and alert on anomalies. Use distinct secrets per environment and per service. Rotate on a defined schedule and immediately after suspected exposure. Keep secrets out of URLs and logs. See [[API8-2023-Security-Misconfiguration]] for the related logging controls.

## 4. Practical Implementation

### Local lab setup

```bash
mkdir -p lab-secrets
printf 'dummy-local-key' > lab-secrets/api-key.txt
chmod 0600 lab-secrets/api-key.txt
```

These commands create a local dummy secret file with restrictive permissions. `chmod 0600` allows only the owner to read and write. Use this only in a lab. Expected output is no output on success.

### Checking a repository for secrets

```bash
grep -R -n -E "api[_-]?key|password|secret" ./src --include="*.py" --include="*.js"
```

This command searches source files for common secret-related words. `-R` recurses, `-n` shows line numbers, and `--include` limits file types. It finds candidates, not confirmed secrets; review each result. Add a dedicated secret scanner in a real project.

### A verification script

```python
import os
import requests

key = os.environ.get("LAB_API_KEY", "")
if not key:
    raise SystemExit("no lab key loaded")

r = requests.get("http://127.0.0.1:8000/api/orders",
                 headers={"X-API-Key": key}, timeout=5)
print(r.status_code)
```

This script reads a key from the environment and calls the local mock. Install `requests` first. It never prints the key. Expected result is `200` in the lab. Printed values are expected classes, not captured output.

## 5. Advanced Topics

### Workload identity instead of static secrets

The strongest design removes long-lived secrets from workloads. A platform-issued identity lets a service obtain short-lived credentials at runtime. The credential expires quickly, so theft has a small window. See [[Microservice-Authentication]]. A secrets manager still protects the small number of long-lived master credentials.

### Secret zero

The first credential a workload needs to reach the secret store is called secret zero. Solving this bootstrapping problem is the hardest part. Cloud platforms provide instance roles or workload identity so no static bootstrap secret is needed. Without platform support, teams use a hardware root of trust or a one-time provisioning process.

### Relationship to inventory

Every secret should have an owner and an inventory entry, just like every API. The entry records purpose, environment, creation date, rotation interval, and last rotation. An orphan secret with no owner is a candidate for revocation. See [[API-Inventory-and-Shadow-APIs]].

> [!note]+ What was not tested
>
> The commands and script are lab illustrations written for this note. They were not executed. All values are dummy.

### Applied context

This section applies the ideas above to secrets management. In practice the difference between a secure and an insecure implementation is usually one decision made in the right place. The lab comparison uses credential storage and rotation, because the contrast makes the decision visible. Work through the case slowly and name each value that crosses a trust boundary. The goal is not to memorise a payload but to recognise the shape of the defect when you meet it in real code.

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

- [OWASP Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [HashiCorp Vault documentation](https://developer.hashicorp.com/vault/docs) — HashiCorp. Accessed 2026-11-26.
- [NIST SP 800-57 — Key Management Recommendations](https://doi.org/10.6028/NIST.SP.800-57pt1r5) — NIST. Accessed 2026-11-26.
- [Azure Key Vault documentation](https://learn.microsoft.com/en-us/azure/key-vault/) — Microsoft. Accessed 2026-11-26.
- [Kubernetes Secrets documentation](https://kubernetes.io/docs/concepts/configuration/secret/) — Kubernetes. Accessed 2026-11-26.
- [CWE-798: Use of Hard-coded Credentials](https://cwe.mitre.org/data/definitions/798.html) — MITRE. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023 — API8](https://owasp.org/API-Security/editions/2023/en/0xa8-security-misconfiguration/) — OWASP. 2023. Accessed 2026-11-26.
- [GitHub secret scanning documentation](https://docs.github.com/en/code-security/secret-scanning) — GitHub. Accessed 2026-11-26.
