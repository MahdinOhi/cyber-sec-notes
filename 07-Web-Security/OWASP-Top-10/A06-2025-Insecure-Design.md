---
title: A06 2025 Insecure Design
aliases:
  - A06 Insecure Design
  - Insecure Design
tags:
  - web-security
  - owasp
  - secure-design
  - threat-modeling
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# A06:2025 Insecure Design

Insecure Design fell from fourth place in 2021 to sixth in 2025. OWASP introduced the category in 2021 and reports noticeable industry improvement in threat modeling and secure design. This category is different from implementation bugs. A perfectly implemented feature can still be insecure if the design itself allows abuse. This note explains design flaws, how to find them, and how to build secure patterns into requirements.

> [!info]+ Key idea
>
> Insecure design means the plan is wrong before code is written. No amount of correct coding fixes a workflow that lets an attacker abuse legitimate features. The defense is threat modeling, secure design patterns, and tests that check business rules.

## Fundamentals

### Design flaw versus implementation bug

An implementation bug is a mistake in code, such as a missing parameter placeholder. A design flaw is a weakness in the plan, such as a password reset that trusts an email address without a second factor. Both can lead to compromise, but they need different fixes. A code fix changes a few lines. A design fix changes behavior and often requires product decisions.

OWASP emphasizes that secure design is a process. It needs requirements, threat modeling, and validation at each stage. It cannot be added at the end by a scanner.

### Common design flaws

- Business logic abuse, such as applying a discount more than once.
- Missing rate limits on authentication or expensive operations.
- Password recovery that relies on easily guessed answers.
- Workflows that trust client-side state for decisions.
- Systems that fail open when a dependency is unavailable.
- Features with no concept of abuse cases, only happy paths.
- Multistep processes where a step can be skipped.
- Trusting a value from one service because it came from inside the network.

> [!note]+ Different from A10
>
> A10:2025 covers mishandling of exceptional conditions such as failing open on errors. A06 covers flawed design of normal flows. They overlap, but A06 is about the intended workflow while A10 is about abnormal conditions. See [[A10-2025-Mishandling-of-Exceptional-Conditions]].

### Why design matters early

Fixing a design flaw after release is expensive. It may require changing a database schema, an application programming interface (API), or a customer workflow. Catching it during requirements costs far less. Secure design shifts effort left in the development lifecycle.

### Terminology

- Threat modeling (a structured exercise to identify threats, attack surfaces, and mitigations).
- Abuse case (a description of how a feature can be misused).
- Use case (a description of intended behavior).
- Trust boundary (a point where data crosses from one level of trust to another).
- Fail safe or fail closed (denying access when something goes wrong).
- Business logic (the rules that encode real-world processes).

## Technical internals

### Threat modeling methods

A common method is STRIDE, which stands for Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, and Elevation of privilege. For each component and data flow, a team asks whether each threat applies and what control addresses it. Another method is to draw a data flow diagram, mark trust boundaries, and list abuse cases at each boundary.

The diagram below shows a simple data flow with trust boundaries and design questions.

```mermaid
flowchart TD
  U["User"] --> WAF["Edge and WAF"]
  WAF --> API["API service"]
  API --> Auth["Identity service"]
  API --> Cart["Cart service"]
  Cart --> Pay["Payment service"]
  Pay --> DB["Order database"]
  U --> Q1["Abuse: replay a discount code"]
  API --> Q2["Abuse: skip payment step"]
  Pay --> Q3["Abuse: race a double spend"]
  Auth --> Q4["Abuse: enumerate accounts"]
```

Each abuse node is a design question, not a code bug. Replaying a discount code needs a stateful rule. Skipping a payment step needs a workflow guard. Racing a double spend needs transaction design. Enumerating accounts needs a uniform response design. none of these are fixed by a library call.

### Secure design patterns

- Deny by default at every decision point.
- Use server-side state for workflow steps, not client flags.
- Make operations idempotent where replay is possible.
- Apply rate limits and quotas at the boundary.
- Validate the whole object, not just individual fields.
- Separate duties for sensitive actions.
- Design uniform responses to avoid information leakage.
- Bound resource use for expensive operations.

### Business logic and state machines

Many workflows are state machines. An order moves from cart to paid to shipped. A design flaw exists if the system allows a transition from cart directly to shipped, or if it allows a transition twice. Encode allowed transitions explicitly and validate them on the server. Reject any request that tries an invalid transition.

Races are another design problem. Two concurrent requests may both read a balance and both spend it. The fix is an atomic operation or a transaction with the right isolation level. Application-level checks without a database constraint remain vulnerable.

### Where design meets the other categories

Insecure design is the umbrella for weaknesses that do not fit a single syntax class. A missing rate limit on login can also relate to [[A07-2025-Authentication-Failures]]. A workflow that fails open relates to [[A10-2025-Mishandling-of-Exceptional-Conditions]]. An object reference with no ownership rule relates to [[A01-2025-Broken-Access-Control]]. Choose A06 when no specific implementation bug explains the abuse.

## Security analysis

### Threat model

The attacker is often a legitimate user who bends a feature beyond its intended use. They do not need to break a parser or inject code. Prerequisites are a normal account and an understanding of the workflow. This is why scanners miss these flaws; the traffic looks valid.

The attack surface is the set of business rules, workflows, quotas, and trust assumptions.

### Impact

- Financial loss through replay, refund, or pricing abuse.
- Account takeover through weak recovery design.
- Data exposure through workflow gaps.
- Denial of service through unbounded expensive operations.
- Loss of integrity when a step can be skipped.

### Detection

1. List each feature and write one abuse case for it.
2. Draw state machines for multistep workflows and test invalid transitions.
3. Send requests out of order in a local lab.
4. Repeat a state-changing request and check for duplicate effects.
5. Test rate limits by sending many requests from a single test account.
6. Review client-side flags and confirm the server does not trust them.
7. Look for missing constraints at the database layer.

> [!warning]+ Safety boundary
>
> Perform these tests only against local applications or authorized labs. Do not abuse real pricing, accounts, or services.

### Prevention principles

1. Include security requirements in the product backlog.
2. Run threat modeling at design time and repeat it when the design changes.
3. Define abuse cases beside use cases.
4. Keep workflow state on the server.
5. Make sensitive operations atomic and idempotent.
6. Apply quotas and rate limits by design.
7. Test negative paths and invalid transitions.
8. Review design with someone outside the implementing team.

## Practical implementation

### Vulnerable and secure discount logic

```python
# Vulnerable illustrative discount design for a local lab only.
def checkout_vulnerable(cart, code):
    price = cart.total()
    if valid_code(code):
        price = price * 0.5
    create_order(price)
    return price
```

```python
# Secure alternative with single-use state and atomic write.
def checkout_secure(cart, code, user_id):
    with db.transaction():
        usage = db.lock_and_get_code_usage(code, user_id)
        if usage or not valid_code(code):
            raise ValueError("code not usable")
        price = cart.total()
        if code:
            price = price * 0.5
            db.mark_code_used(code, user_id)
        create_order(price)
    return price
```

Explain the code. The vulnerable version validates the code but never records that it was used, so a user can replay it. The secure version opens a transaction, locks the usage record, checks it, applies the discount, and marks the code used before committing. Dependencies are Python 3.11 and a database supporting transactions. Expected output is one discounted order and a rejection on replay. Security implication: the fix is a design change with a state constraint, not an input filter. A common error is checking usage outside the transaction, which leaves a race. Verify by sending two concurrent checkouts in the lab and confirming only one succeeds.

### Enforcing a workflow state machine

```python
# Secure state transition guard for a local lab.
ALLOWED = {
    "cart": {"paid"},
    "paid": {"shipped"},
    "shipped": set(),
}

def transition_vulnerable(order, target):
    order.state = target  # No validation of the current state.

def transition_secure(order, target):
    if target not in ALLOWED.get(order.state, set()):
        raise ValueError("invalid transition")
    order.state = target
```

Purpose: the `ALLOWED` map encodes legal transitions. The vulnerable function accepts any target. The secure function rejects a target that is not allowed from the current state. Dependencies are Python 3.11 only. Input is an order object and a target state. Expected output is a state update or an error. Security implication: explicit state rules prevent skipping steps. A common error is storing the state in a hidden form field and trusting it. Verify by trying cart to shipped in the lab and confirming an error.

### Rate limit configuration

```yaml
# Illustrative rate limit rules for a local gateway.
limits:
  login:
    key: client_ip
    max_requests: 5
    window_seconds: 60
  password_reset:
    key: account_id
    max_requests: 3
    window_seconds: 3600
```

Explain the configuration. The login rule limits attempts per client IP over a minute. The password reset rule limits attempts per account over an hour. Keys should be chosen carefully; an IP key can be bypassed with distributed sources, and an account key can be abused to lock out victims. Pair limits with monitoring. Prerequisites are a local gateway that supports these rules. Expected output is a 429 response after the threshold. Security implication: limits reduce brute force and abuse but do not replace strong authentication. Verify by sending six local login requests and checking the sixth response.

## Advanced topics

### Secure development lifecycle

A mature process adds security at each phase. Requirements include abuse cases. Design includes threat models. Code review checks for insecure patterns. Testing includes negative cases. Deployment includes configuration review. Operations include monitoring. SAMM measures how well an organization performs these activities; see [[OWASP-SAMM]]. ASVS defines what to verify; see [[OWASP-ASVS]].

### Designing for multi-tenant isolation

Tenant isolation is a design decision that must appear in every query and every background job. A shared table without a tenant key is an insecure design, even if every current query happens to filter correctly. Add tenant identifiers to the data model and enforce them in the storage layer.

### Privacy by design

Collect less data, keep it for less time, and restrict access by default. Privacy harms often arise from design choices such as logging full request bodies or retaining unused fields. Minimize collection and define retention before building.

### Relationship to other categories

A06 overlaps with many categories because design underlies all security. Use A06 when the root cause is a missing or weak process or rule, not a specific coding mistake. Use the specific category when a concrete bug exists. This keeps reports actionable.

## Summary

A06:2025 Insecure Design covers flaws in the plan, not the code. Common examples are business logic abuse, missing rate limits, weak recovery workflows, skipped steps, and races. The fix is threat modeling, abuse cases, server-side state, explicit state machines, atomic operations, and negative-path testing. scanners alone cannot find these problems.


## Review questions with worked answers

Question one. How is a design flaw different from an implementation bug? A design flaw exists before code is written. A perfectly implemented feature can still allow abuse. An implementation bug is a mistake in code.

Question two. Which category was introduced in 2021 and now sits at sixth? Insecure Design. OWASP reports improvement in threat modeling and secure design since its introduction.

Question three. What is STRIDE? A threat modeling method covering Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, and Elevation of privilege.

Question four. Why are business logic flaws hard to find with scanners? The traffic looks valid. The attacker uses legitimate features in unintended ways. No malformed input is needed.

Question five. What is a state machine violation? A workflow allows a transition that should not be possible, such as shipping an order before payment. Encode allowed transitions explicitly.

Question six. How do races arise in design? Two requests read the same value and both act on it. The fix is an atomic operation or a transaction with the right isolation level.

## Extended scenario: a discount workflow

A promotion code gives a discount. The code validates the code on each checkout but does not record use. A user applies it repeatedly. The flaw is design, not syntax. The fix stores usage in the same transaction as the order and locks the record. Mark the code used before committing.

Add a test that sends two concurrent checkouts and asserts only one succeeds. A sequential test will not catch the race. This is a good example of why negative-path testing matters.

```python
# Illustrative atomic discount guard for a local lab.
def checkout(code, user_id, cart):
    with db.transaction():
        if db.code_used(code, user_id):
            raise ValueError("code already used")
        total = cart.total()
        if code:
            total = apply_discount(total)
            db.mark_code_used(code, user_id)
        return create_order(total, user_id)
```

Explain the code. The check and the mark happen inside one transaction. Dependencies are Python 3.11 and a database supporting transactions. Expected output is one discounted order and a rejection on replay. Security implication: stateful rules need atomic storage. A common error is checking outside the transaction. Verify with concurrent local requests.

## Extended scenario: a state machine model

An order moves from cart to paid to shipped. The application stores the state in a hidden form field. An attacker changes it to shipped. The design trusts client state. The fix stores state on the server and validates every transition against an allowed map. Reject any request that tries an invalid transition.

Document the state machine in the design. Review it when a new step is added. A workflow that changes without updating the transition map is a common source of bugs.

## Extended scenario: rate limits as design

A login endpoint has no limit. An attacker guesses passwords at high speed. Adding a rate limit after deployment is a patch, but the better process includes abuse cases during design. Ask how each feature could be misused. For login, the answer includes brute force and account enumeration. Define the limit and the uniform response before implementation.

Choose keys carefully. An IP key can be bypassed by distributed sources. An account key can be abused to lock out victims. Combine both where appropriate and monitor for patterns.

## Extended scenario: privacy by design

A logging feature records full request bodies. This includes passwords and tokens. The design decision to log everything creates a privacy and security problem. Minimize collection, define retention, and restrict access to logs. Collect less data and keep it for less time. This is a design choice, not a code fix.

## Extended scenario: mapping to other categories

A missing rate limit on login also touches A07 Authentication Failures. A workflow that fails open also touches A10 Mishandling of Exceptional Conditions. Use A06 when no specific implementation bug explains the abuse. If a concrete missing check exists, use the specific category. This keeps reports actionable.

## Final notes

Secure design means asking how a feature can be abused before writing code. Use threat modeling, abuse cases, server-side state, explicit state machines, atomic operations, quotas, and negative-path tests. Scanners alone cannot find these problems.


## Closing review points

Design flaws need design fixes. Threat modeling and abuse cases belong in the requirements phase. Every multistep workflow should have an explicit state machine on the server. Every finite resource should have a quota. Every sensitive operation should be atomic and idempotent. Negative-path tests are as important as happy-path tests.

When reporting, explain why the feature can be abused even though it works as specified. That wording distinguishes A06 from an implementation bug. If a specific missing check explains the abuse, use the concrete category instead. Use A06 when the plan itself is unsafe.


## Final verification note

Use A06:2025 when the plan is unsafe even if the code matches it. Name the abuse case and the design change that removes it. If a concrete missing check explains the problem, use the specific category instead. Scanners cannot find these flaws; threat modeling and negative-path tests can.

Record the access date for the OWASP 2025 introduction. It confirms that Insecure Design slipped two places to sixth and that OWASP observed improvement in threat modeling since 2021. Pair this note with SAMM for the process that makes design review repeatable.


## Final note on design evidence

Insecure Design sits at sixth place in the verified 2025 list. OWASP introduced it in 2021 and reports noticeable industry improvement in threat modeling and secure design. The category is about the plan, not the code. A feature that works exactly as specified can still be insecure if the specification ignores abuse cases.

Evidence for this category comes from design documents, threat models, state machines, and negative-path tests. A scanner cannot produce it. When you write a finding, describe the legitimate use of the feature and the unintended use it also permits. State the design change that removes the abuse. If a concrete missing check explains the problem, use the specific category instead of A06. Record the access date for the OWASP 2025 introduction and pair this note with SAMM for the process that makes design review repeatable.

## References

- [OWASP Top 10:2025 A06 Insecure Design](https://owasp.org/Top10/2025/A06_2025-Insecure_Design/) — OWASP. 2025. Accessed 2026-11-26.
- [OWASP Top 10:2025 Introduction](https://owasp.org/Top10/2025/0x00_2025-Introduction/) — OWASP. 2025. Accessed 2026-11-26.
- [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/) — OWASP. Accessed 2026-11-26.
- [OWASP SAMM](https://owasp.org/www-project-samm/) — OWASP. Accessed 2026-11-26.
- [OWASP Cheat Sheet: Transaction and Business Logic](https://cheatsheetseries.owasp.org/cheatsheets/Transaction_Authorization_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Microsoft STRIDE Threat Model](https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats) — Microsoft. Accessed 2026-11-26.
- [NIST SP 800-218 Secure Software Development Framework](https://csrc.nist.gov/pubs/sp/800/218/final) — NIST. 2022. Accessed 2026-11-26.
- [CWE-840: Business Logic Errors](https://cwe.mitre.org/data/definitions/840.html) — MITRE. Accessed 2026-11-26.
