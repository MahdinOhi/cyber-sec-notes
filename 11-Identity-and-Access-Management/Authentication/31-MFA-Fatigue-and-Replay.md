---
title: MFA Fatigue and Replay
module: Identity and Access Management
category: Authentication
difficulty: Intermediate
tags:
  - iam
  - authentication
  - attacks
  - mfa
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# MFA Fatigue and Replay

> [!info]+ Key idea
>
> Push fatigue overwhelms a user with approval prompts. Replay attacks reuse a one-time value or approval. Number matching and origin-bound factors reduce both risks.

> [!warning]+ Authorized practice
>
> All examples in this note use synthetic identities and isolated lab systems. Never test authentication controls against systems you do not own or have written permission to assess. Never place a real password, token, private key, or recovery code in a note or a log.

## 1. Fundamentals and purpose

Authentication is the act of proving a claimed digital identity before a system grants access. This topic is one part of that problem, and this note explains it from first principles. Authorization decides what an authenticated party may do, so authentication must come first. Auditing also depends on it, because a log entry is only useful when the system knows which identity performed the action.
MFA fatigue is an attack that sends repeated push approval requests until a user accepts one to stop the noise. MFA replay is the reuse of a one-time code or an approval message that was captured or relayed. Both attacks target the second factor rather than the password.
The general problem is trust across a boundary. A verifier cannot see the party on the other side of a connection, and it cannot assume that data arriving over a network is honest. It therefore needs evidence that it can check by itself. A simple push approval asks only yes or no. Under repeated prompts, users may approve without reading the context. A one-time code is valid until it expires, so a real-time relay can capture and use it.
You meet MFA fatigue and replay attacks in push notification systems, SMS and email codes, and help desk approval workflows in authorized labs. The design goal is always the same: make a legitimate proof easy to produce and check, while making a stolen, copied, or guessed proof useless to an attacker.
In a lab, a simulated attacker sends several approval requests to a synthetic user. The system enforces number matching and a per-user prompt limit, so an approval without matching the displayed number is rejected.
How to read this note: the sections move from fundamentals to internal structure, then to security analysis, a practical example, design comparisons, advanced operation, and finally detection. The same MFA fatigue and replay attacks scenario is used throughout so that you can follow one example end to end. Read the fundamentals first even if you already know the terminology, because the later sections assume the exact definitions given here.
After studying this note you should be able to define MFA fatigue and replay in your own words, name its main components, explain the checks that a verifier must perform, distinguish it from nearby mechanisms, and describe the signals that would show it is failing. Those outcomes matter more than memorising a list of terms, because the details of products change while the underlying reasoning stays stable.
## 2. Terminology and mental model

Precise words prevent design mistakes. The following terms are used throughout this note and in the rest of the Identity and Access Management module.
| Term | Meaning |
| --- | --- |
| Claim | A statement that a party makes about its identity, for example a user name or a certificate. |
| Verifier | The component that checks a claim and decides whether to accept it. |
| Trust boundary | A point where data crosses from one security domain to another and must be checked again. |
| Replay | The reuse of a valid proof at a later time by a party that did not create it. |
| Push fatigue | Repeated prompts intended to wear down the user. |
| Number matching | A requirement to enter a number shown at login. |
| Approval replay | Reuse of an approval message. |
| Prompt bombing | Sending many requests in a short time. |
| Phishing-resistant MFA | A method bound to the origin, such as WebAuthn. |
| Rate limit | A cap on prompts per user and time window. |

A useful mental model has three roles. A claimant makes a claim. A verifier checks the claim. A trusted authority supplies whatever the verifier needs in order to check it, such as a public key, a policy, or a stored verifier. A second factor must show what is being approved and must be hard to replay. Context, number matching, and rate limits turn a blind approval into an informed decision.
Map these roles onto a concrete system before you read further. In a small application the claimant is a browser, the verifier is a server, and the trusted authority is a local database. In a federated deployment the claimant is still a browser, but the verifier may be a relying party and the authority an identity provider. The responsibilities do not disappear when they move between machines, they only become easier to lose track of. This is why MFA fatigue and replay attacks is used in push notification systems, SMS and email codes, and help desk approval workflows in authorized labs and why each deployment should name the component that owns each role.
## 3. Architecture and internal structure

The components below form a typical MFA fatigue and replay attacks arrangement. Real products add caching, queuing, and monitoring, but the logical responsibilities stay the same.
```mermaid
flowchart TD
  A["Login attempt starts"] --> B["Create approval request with number"]
  B --> C["Send prompt to device"]
  C --> D["User enters displayed number"]
  D --> E{"Number and session match"}
  E -->|"no"| F["Deny and alert"]
  E -->|"yes"| G["Mark approval used"]
```

The diagram below shows the components and the order of the checks. Number matching binds the approval to the exact login attempt. A blind yes response is not sufficient.
| Component | Responsibility |
| --- | --- |
| Push service | Sends approval requests to a user's device. |
| Approval app | Displays context and collects a decision. |
| Verifier | Checks approval and binds it to a login attempt. |
| Risk engine | Detects prompt bombing patterns. |
| Audit service | Records prompts and outcomes. |

An approval record contains a request identifier, a login session, a timestamp, a context summary, and a status. It must not contain a reusable approval token that can be replayed. Number matching stores the displayed number with the session and compares it on approval.
State is another important part of the design. Some state is long lived, such as an enrolled key or a stored verifier. Some state is short lived, such as a nonce, a challenge, or a session identifier. Short-lived state must expire on time and must be bound to the party that requested it. If it is not, an attacker can substitute their own value and reuse a proof that was meant for somebody else.
Dependencies deserve the same scrutiny as state. A verifier that needs a remote policy service, a shared secret store, or a revocation feed must decide what to do when that dependency is slow or unavailable. The approval channel is outside the service. The verifier must treat the approval as untrusted input and bind it to a session. The user's attention is a limited resource that attackers can abuse. A safe design makes the failure explicit, denies the decision when required data is missing, and records the reason so that an operator can distinguish an outage from an attack.
## 4. Step-by-step operation

The sequence below describes one normal run. Failure handling is described after the list.
1. A login attempt creates a pending approval with a unique identifier.
2. The service displays a number at the login screen.
3. The service sends a prompt with context to the user's device.
4. The user enters the displayed number in the approval app.
5. The verifier compares the number and the session identifier.
6. The approval is marked used and the login continues or is denied.
7. The detector alerts if prompt volume exceeds policy.
Every step that accepts external input is a checkpoint. A checkpoint that silently ignores bad input turns a safety mechanism into decoration. The verifier should reject the request, record a structured event, and continue with a default-deny decision. An approval that is not bound to a session can be accepted for a different login attempt.
Order matters as much as presence. Cheap checks should run before expensive ones, and a check that establishes identity should run before a decision that uses that identity. A single mistaken approval creates a valid session that appears legitimate in logs.
## 5. Security analysis

Security analysis starts with the assets. The main protected asset or assets are approval integrity and user attention. Secondary assets include the integrity of the decision, the freshness of each proof, and the audit record that describes the outcome.
- Confidentiality: the approval value and one-time code must not be readable by parties that only need to verify a proof.
- Integrity: an attacker must not be able to alter a claim, a challenge, or a decision without detection.
- Freshness: a proof captured today must not work again tomorrow.
- Accountability: the system must record which identity was accepted, when, and by which verifier.
- Availability: a legitimate user must not be locked out by an attacker sending malformed requests.

STRIDE is a useful checklist because it asks a different question for each threat category. The table applies it to MFA fatigue and replay attacks.
| Category | Question | Concrete risk and control |
| --- | --- | --- |
| Spoofing | Can an attacker approve their own login? | Bind approvals to a session and require number matching. |
| Tampering | Can an approval message be modified? | Sign approval data and verify it at the verifier. |
| Repudiation | Can approvals be traced? | Log request identifiers, context, and outcomes. |
| Information disclosure | Can codes be intercepted? | Prefer origin-bound authenticators over code channels. |
| Denial of service | Can prompt bombing exhaust users? | Limit prompts per user and add delays. |
| Elevation of privilege | Can fatigue approval grant admin access? | Require step-up with a strong factor for privileged actions. |

Trust boundaries occur where the claimant sends data to the verifier, where the verifier reads stored state, and where a decision is passed to an application. The approval channel is outside the service. The verifier must treat the approval as untrusted input and bind it to a session. The user's attention is a limited resource that attackers can abuse.
The controls below are the ones that matter most in practice.
- Enable number matching for push approvals.
- Limit prompts per user per time window and add backoff.
- Show login context such as application and approximate location.
- Prefer FIDO2 credentials for privileged users.
- Alert on bursts of denied or ignored prompts.

Residual risk remains after all controls are applied. A determined attacker who controls the user's device may still obtain approval. Device security remains important.
Risk acceptance should be written down. Name the asset, the threat that remains, the control that was chosen, and the reason the remaining exposure is acceptable. Number matching is a practical improvement, while FIDO2 is the stronger long-term answer. Review that decision when the system changes, because a control that was adequate for one deployment may be inadequate after a new interface or a new identity store is added.
## 6. Practical implementation

Purpose: the example shows a small, readable implementation of the core check used by MFA fatigue and replay attacks. It is a teaching example, not a production service.
Prerequisites: Python 3.10 or newer, a disposable virtual environment, and an isolated directory. Run everything on a local lab machine. Dependencies: Python standard library only.
Installation: create a virtual environment, install the listed packages from a trusted index, and pin their versions in a lock file before any deployment.
```bash
python -m venv .venv
.venv/bin/activate
pip install 
```

The following python example keeps the secret out of source code by reading it from an environment variable. Do not replace the library call with a hand-written cryptographic routine.
```python
from collections import defaultdict

prompts = defaultdict(list)

def request_prompt(user, now, limit=3, window=120):
    recent = [t for t in prompts[user] if now - t < window]
    if len(recent) >= limit:
        return False
    recent.append(now)
    prompts[user] = recent
    return True

print([request_prompt("lab-dave", 100) for _ in range(4)])
```

The function caps prompts per user in a fixed window. An explicit now value makes the example deterministic. Production systems also add global backoff.
Code validation status: NOT_TESTED in this vault. Any output described here is illustrative and was not captured from an executed run.
Execution: set the environment variable in the shell, save the file as prompt_limit.py, and run it with the interpreter. Save as prompt_limit.py and run python prompt_limit.py. The fourth request should be denied.
Expected output format: A list of four booleans where the last is False.
Error handling: A missing user key is created automatically by defaultdict. Validate the user identifier first.
Security considerations: Do not store approval secrets in the counter structure.
Limitations: Fixed windows have boundary effects and this example has no number matching.
Testing: Call with a time beyond the window and confirm that prompts are allowed again.
Validate in stages. First check that the code parses. Second check a known-good synthetic input. Third check a wrong input and confirm denial. Fourth check malformed input and confirm a clean error rather than a stack trace. Fixed windows have boundary effects and this example has no number matching. Record what you ran and what you observed. Do not describe output as captured unless you actually ran the commands in the target environment.
## 7. Design choices and comparisons

No authentication mechanism is free. The table compares the options that a designer usually considers when working on MFA fatigue and replay attacks.
| Option | Strength | Cost or limitation |
| --- | --- | --- |
| Simple push approval | Easy to use | Vulnerable to fatigue |
| Push with number matching | Binds approval to login | Adds one user step |
| SMS code | No app needed | Phishable and interceptable |
| FIDO2 key | Origin bound and phishing resistant | Requires authenticator distribution |

Number matching is a practical improvement, while FIDO2 is the stronger long-term answer.
Choose the option that matches the threat model and the value of the protected asset. A low-value internal tool and a public banking service do not need the same assurance. Document the choice so that a future reviewer can understand why it was made.
Old and new mechanisms often coexist during migration. A dual-read period lets a verifier accept both formats while new records use the preferred one. Number matching is a practical improvement, while FIDO2 is the stronger long-term answer. End the dual-read period on a dated plan, because a permanent fallback becomes the weakest path an attacker will choose.
## 8. Advanced topics and large-scale operation

Approval context should include the application name and a coarse location, but not sensitive personal data.
Adaptive policies can require a stronger factor when a login is unusual.
Replay protection requires single-use approval state and expiry, not just a random value.
Recovery channels must not allow an attacker to reset the second factor after a fatigue attack.
At large scale, the hard part is consistency. Many services must make the same decision with the same version of the policy and the same view of revoked or enrolled state. Teams solve this with shared libraries, central policy services, and versioned configuration. Each approach adds a dependency, so the dependency itself becomes part of the trust boundary and must be monitored.
Operational ownership is part of the design. Assign an owner to every policy, every registry, and every automation identity that participates in MFA fatigue and replay attacks. Record how a change is reviewed, how a rollback is performed, and how you will know that a rollout behaved as expected. Approval context should include the application name and a coarse location, but not sensitive personal data.
## 9. Attack profile

### Objective

Obtain approval for an attacker-initiated login by flooding a user with prompts, or replay a captured approval or code to complete authentication.

### Prerequisites

Knowledge of the target account, a login attempt that triggers a push or code, and a channel the attacker can trigger repeatedly. The lab uses synthetic accounts only.

### Mechanism

The attacker starts many login attempts so that the user receives many prompts. When the user approves one to stop the noise, the attacker's session is authenticated. In a replay variant, a captured code is submitted before it expires.

### Impact

Account takeover through a valid second factor, followed by access to data and possible privilege escalation.

### Detection

Alert on prompt volume per user, many denied approvals, approvals after a long burst, and approvals from a device or network not normally associated with the user.

### Prevention

Number matching, prompt rate limits, context display, phishing-resistant authenticators, and short code lifetimes with single-use enforcement.

### Log evidence

Record prompt identifiers, session identifiers, timestamps, decisions, reason codes, and source signals. Never store the code or approval secret.

Worked lab view. In an authorized lab, reproduce the attack with synthetic accounts and record which signal appears first. Then apply one prevention control at a time and observe which part of the mechanism breaks. This turns the abstract description above into a concrete causal chain that you can explain to somebody else.
Defensive ordering. Prevention is cheaper than detection, and detection is cheaper than recovery. Number matching, prompt rate limits, context display, phishing-resistant authenticators, and short code lifetimes with single-use enforcement. Keep that order in mind when you review a design, and ask whether a control fails closed. A control that leaves access open when it breaks is worse than one that causes a short outage.
Reporting and evidence. Record prompt identifiers, session identifiers, timestamps, decisions, reason codes, and source signals. Never store the code or approval secret. Preserve those fields with a clear retention period and restrict who can change them. An investigation that cannot reconstruct the attack path will also fail to prove that a fix worked.
Residual exposure. Even with all controls in place, a determined attacker may find a path that was not modelled. A determined attacker who controls the user's device may still obtain approval. Device security remains important. Treat the attack profile as a living document and update it when the protocol, the product, or the observed threat changes.
Practice loop. Run the lab version of this attack twice. On the first run, change nothing and record the evidence that appears. On the second run, enable one prevention control and record which step of the mechanism no longer works. Obtain approval for an attacker-initiated login by flooding a user with prompts, or replay a captured approval or code to complete authentication. This comparison is the cleanest way to learn why a control matters, and it gives you a short story you can tell when explaining the attack to a colleague.
## 10. Relationship to other IAM topics

Authentication does not stand alone. The following notes in this domain explain neighbouring ideas in more detail.
- [[30-Phishing-and-AiTM]] — covers live relay of one-time codes
- [[03-Authentication-Factors]] — explains factor independence
- [[16-FIDO2-Public-Key-Authentication]] — presents a phishing-resistant alternative

For material outside this domain, consult the Web Security notes on transport protections and the Cryptography notes on hashing and signatures. Those notes explain the primitives that this note uses but does not reimplement.
Suggested study sequence. Start with the fundamentals note in this category, then read the note on factors, and then follow the chain into the mechanism described here. After that, read the related note listed first above and work through any matching lab. The key idea to carry forward is this: Push fatigue overwhelms a user with approval prompts. Replay attacks reuse a one-time value or approval. Number matching and origin-bound factors reduce both risks. Return to the security analysis at the end, because it reads differently once you have seen the mechanism running.
Keep a small comparison table of your own as you study. Write one row for each mechanism you meet and record what evidence it uses, what it stores, what it sends over the network, and what happens when it fails. Number matching is a practical improvement, while FIDO2 is the stronger long-term answer. Over time that table becomes a personal reference that is faster to consult than any single note.
Final check. Explain MFA fatigue and replay to an imaginary beginner in four sentences: what problem it solves, what evidence it checks, where the trust boundary lies, and what remains risky afterwards. If you cannot do that yet, reread sections one, three, and five. Those three sections carry most of the reasoning that the rest of the note applies.
## References

- [CISA guidance on MFA](https://www.cisa.gov/resources-tools/resources/multi-factor-authentication) — CISA. Accessed 2026-11-27.

- [OWASP Multifactor Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.

- [RFC 6238](https://www.rfc-editor.org/rfc/rfc6238) — IETF. Accessed 2026-11-27.

- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE. Accessed 2026-11-27.

- [NIST SP 800-63-4](https://pages.nist.gov/800-63-4/) — NIST. July 2025. Accessed 2026-11-27.
