---
title: Authentication Fundamentals
module: Identity and Access Management
category: Authentication
difficulty: Beginner
tags:
  - iam
  - authentication
  - fundamentals
  - identity
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Authentication Fundamentals

> [!info]+ Key idea
>
> Authentication proves a claimed identity before access is granted. It is a decision made by a verifier from evidence, not a property of a password or a token by itself.

> [!warning]+ Authorized practice
>
> All examples in this note use synthetic identities and isolated lab systems. Never test authentication controls against systems you do not own or have written permission to assess. Never place a real password, token, private key, or recovery code in a note or a log.

## 1. Fundamentals and purpose

Authentication is the act of proving a claimed digital identity before a system grants access. This topic is one part of that problem, and this note explains it from first principles. Authorization decides what an authenticated party may do, so authentication must come first. Auditing also depends on it, because a log entry is only useful when the system knows which identity performed the action.
Authentication is the process by which a system establishes that a party is who it claims to be. The party presents a claim, such as a user name, together with evidence, such as a password or a signed assertion. The system checks the evidence against trusted state and produces an allow or deny decision.
The general problem is trust across a boundary. A verifier cannot see the party on the other side of a connection, and it cannot assume that data arriving over a network is honest. It therefore needs evidence that it can check by itself. Credentials are data, and data can be copied, guessed, or stolen. A verifier therefore cannot treat the arrival of a claim as proof. It needs a check that binds the evidence to the claimed identity and to this particular attempt.
You meet authentication in every interactive login, every API call that carries a credential, and every service-to-service request in an identity architecture. The design goal is always the same: make a legitimate proof easy to produce and check, while making a stolen, copied, or guessed proof useless to an attacker.
A synthetic user named lab-alice types a user name and a password into a local test page. The page sends them over a protected channel to a verifier. The verifier reads a stored verifier from a local database, performs a slow comparison, and either creates a session or records a failed attempt. Nothing in this flow exposes the original password to the page after submission.
How to read this note: the sections move from fundamentals to internal structure, then to security analysis, a practical example, design comparisons, advanced operation, and finally detection. The same authentication scenario is used throughout so that you can follow one example end to end. Read the fundamentals first even if you already know the terminology, because the later sections assume the exact definitions given here.
After studying this note you should be able to define Authentication in your own words, name its main components, explain the checks that a verifier must perform, distinguish it from nearby mechanisms, and describe the signals that would show it is failing. Those outcomes matter more than memorising a list of terms, because the details of products change while the underlying reasoning stays stable.
## 2. Terminology and mental model

Precise words prevent design mistakes. The following terms are used throughout this note and in the rest of the Identity and Access Management module.
| Term | Meaning |
| --- | --- |
| Claim | A statement that a party makes about its identity, for example a user name or a certificate. |
| Verifier | The component that checks a claim and decides whether to accept it. |
| Trust boundary | A point where data crosses from one security domain to another and must be checked again. |
| Replay | The reuse of a valid proof at a later time by a party that did not create it. |
| Identity | The set of attributes that describes a principal, such as a user name or a subject identifier. |
| Credential | Evidence presented to support a claim, for example a password, a private key proof, or a one-time code. |
| Verifier | The component that evaluates evidence and returns a decision. |
| Authenticator | The thing that produces evidence, such as a password manager, a security key, or a certificate. |
| Session | A period of activity after a successful authentication, identified by a short-lived value. |
| Re-authentication | A fresh authentication performed before a sensitive action, often called step-up authentication. |

A useful mental model has three roles. A claimant makes a claim. A verifier checks the claim. A trusted authority supplies whatever the verifier needs in order to check it, such as a public key, a policy, or a stored verifier. In a federated system the trusted authority may be an identity provider, while the verifier is a relying party. The claimant does not send a password to every application. It receives an assertion that the application can check. This separation is the foundation of single sign-on.
Map these roles onto a concrete system before you read further. In a small application the claimant is a browser, the verifier is a server, and the trusted authority is a local database. In a federated deployment the claimant is still a browser, but the verifier may be a relying party and the authority an identity provider. The responsibilities do not disappear when they move between machines, they only become easier to lose track of. This is why authentication is used in every interactive login, every API call that carries a credential, and every service-to-service request in an identity architecture and why each deployment should name the component that owns each role.
## 3. Architecture and internal structure

The components below form a typical authentication arrangement. Real products add caching, queuing, and monitoring, but the logical responsibilities stay the same.
```mermaid
flowchart LR
  U["Claimant"] -->|"claim and evidence"| C["Client"]
  C -->|"protected channel"| V["Verifier"]
  V --> P["Policy store"]
  V --> D["Credential store"]
  V --> A["Audit sink"]
  V -->|"allow or deny"| APP["Application"]
```

The diagram below shows the components and the order of the checks. Evidence crosses a network, while policy and stored state stay inside the verifier boundary. The audit sink receives only the result and a reason code.
| Component | Responsibility |
| --- | --- |
| Claimant | Sends a claimed identity and evidence to the verifier. |
| Client | The browser or service that carries the evidence across a network. |
| Verifier | Checks the evidence against policy and stored state. |
| Credential store | Holds password verifiers, public keys, or enrollment records. |
| Audit sink | Records the outcome without recording the secret. |

A verifier is usually split into a front end that parses requests and a decision core that performs checks. The decision core reads three kinds of state: a description of the claimed identity, a stored verifier or enrolled key, and a policy that states which mechanisms are acceptable. Keeping these separate lets a team change policy without rewriting the cryptographic checks. It also makes testing easier, because each input can be replaced with a synthetic value.
State is another important part of the design. Some state is long lived, such as an enrolled key or a stored verifier. Some state is short lived, such as a nonce, a challenge, or a session identifier. Short-lived state must expire on time and must be bound to the party that requested it. If it is not, an attacker can substitute their own value and reuse a proof that was meant for somebody else.
Dependencies deserve the same scrutiny as state. A verifier that needs a remote policy service, a shared secret store, or a revocation feed must decide what to do when that dependency is slow or unavailable. The first boundary is between claimant and verifier. The second is between verifier and credential store. The third is between the verifier and the application that consumes the decision. A check performed on one side of a boundary must not be assumed to hold on the other side. A safe design makes the failure explicit, denies the decision when required data is missing, and records the reason so that an operator can distinguish an outage from an attack.
## 4. Step-by-step operation

The sequence below describes one normal run. Failure handling is described after the list.
1. The claimant states a claimed identity, for example a synthetic user name.
2. The client obtains fresh evidence from the authenticator, such as a password or a signature over a challenge.
3. The client sends the claim and the evidence over a protected channel.
4. The verifier normalises the claim and looks up the corresponding stored state.
5. The verifier checks the evidence, the freshness value, and the applicable policy.
6. The verifier records a structured event with a result and a reason code.
7. The verifier returns a decision, and the application creates or refuses a session.
Every step that accepts external input is a checkpoint. A checkpoint that silently ignores bad input turns a safety mechanism into decoration. The verifier should reject the request, record a structured event, and continue with a default-deny decision. If a check is missing, the system may create a session for a party that never proved the claim.
Order matters as much as presence. Cheap checks should run before expensive ones, and a check that establishes identity should run before a decision that uses that identity. A failed verifier can create fraudulent sessions, invalidate legitimate ones, or corrupt the audit record that investigators rely on. The safest response is to deny new decisions and preserve existing evidence.
## 5. Security analysis

Security analysis starts with the assets. The main protected asset or assets are the integrity of the authentication decision and the stored verifiers that support it. Secondary assets include the integrity of the decision, the freshness of each proof, and the audit record that describes the outcome.
- Confidentiality: a submitted password or private-key proof must not be readable by parties that only need to verify a proof.
- Integrity: an attacker must not be able to alter a claim, a challenge, or a decision without detection.
- Freshness: a proof captured today must not work again tomorrow.
- Accountability: the system must record which identity was accepted, when, and by which verifier.
- Availability: a legitimate user must not be locked out by an attacker sending malformed requests.

STRIDE is a useful checklist because it asks a different question for each threat category. The table applies it to authentication.
| Category | Question | Concrete risk and control |
| --- | --- | --- |
| Spoofing | Can an attacker claim somebody else's identity? | Require evidence bound to the claimed identity and reject missing checks. |
| Tampering | Can a claim or challenge be changed in transit? | Use a protected channel and reject modified fields. |
| Repudiation | Can a party deny performing a login? | Write structured audit events with request identifiers. |
| Information disclosure | Can stored verifiers leak? | Use a slow password hashing library and restrict database access. |
| Denial of service | Can malformed requests exhaust the verifier? | Validate input size and apply per-source rate limits. |
| Elevation of privilege | Can a weak proof unlock administrative functions? | Require step-up authentication for sensitive actions. |

Trust boundaries occur where the claimant sends data to the verifier, where the verifier reads stored state, and where a decision is passed to an application. The first boundary is between claimant and verifier. The second is between verifier and credential store. The third is between the verifier and the application that consumes the decision. A check performed on one side of a boundary must not be assumed to hold on the other side.
The controls below are the ones that matter most in practice.
- Bind evidence to the exact claimed identity and to a fresh challenge where the mechanism supports it.
- Use maintained libraries for all cryptographic checks and never write a primitive by hand.
- Apply rate limits and account lockout carefully so that an attacker cannot turn the verifier into a denial-of-service tool.
- Record enough metadata to reconstruct a decision without storing the evidence itself.
- Default to deny when a required component is unavailable.

Residual risk remains after all controls are applied. No single proof removes all risk. A strong verifier still depends on the safety of the endpoint that collects evidence, the quality of enrollment, and the security of the session issued after success. Defence in depth is required.
Risk acceptance should be written down. Name the asset, the threat that remains, the control that was chosen, and the reason the remaining exposure is acceptable. Most systems combine categories. A password alone is a single factor. A password plus a hardware-backed key provides two independent factors and raises the cost of an attack substantially. Review that decision when the system changes, because a control that was adequate for one deployment may be inadequate after a new interface or a new identity store is added.
## 6. Practical implementation

Purpose: the example shows a small, readable implementation of the core check used by authentication. It is a teaching example, not a production service.
Prerequisites: Python 3.10 or newer, a disposable virtual environment, and an isolated directory. Run everything on a local lab machine. Dependencies: Python standard library only, specifically hmac, os, and json.
Installation: create a virtual environment, install the listed packages from a trusted index, and pin their versions in a lock file before any deployment.
```bash
python -m venv .venv
.venv/bin/activate
pip install 
```

The following python example keeps the secret out of source code by reading it from an environment variable. Do not replace the library call with a hand-written cryptographic routine.
```python
import hmac
import json
import os

EXPECTED = os.environ.get("LAB_EXPECTED_TAG", "").encode()

def verify_tag(tag: str) -> bool:
    supplied = tag.encode("utf-8")
    if len(supplied) != len(EXPECTED):
        return False
    return hmac.compare_digest(supplied, EXPECTED)

event = {"subject": "lab-alice", "result": verify_tag("demo-tag")}
print(json.dumps(event))
```

The example isolates one idea: a comparison of evidence against trusted state. compare_digest avoids early exit, which reduces timing leakage. The printed event contains a subject and a result only, never the evidence.
Code validation status: NOT_TESTED in this vault. Any output described here is illustrative and was not captured from an executed run.
Execution: set the environment variable in the shell, save the file as auth_decision.py, and run it with the interpreter. Set LAB_EXPECTED_TAG to a synthetic value such as demo-tag, then run python auth_decision.py. Change the value and run again to see a denied decision.
Expected output format: A single JSON line with a subject field and a boolean result field. The exact result depends on the environment variable.
Error handling: If the environment variable is unset, EXPECTED is an empty byte string and every comparison fails. That is a safe default because it denies access.
Security considerations: Do not replace compare_digest with the equality operator. Do not print the environment variable. In a real service the trusted tag would be replaced by a verifier produced by a maintained password hashing or signature library.
Limitations: This teaches decision structure only. It does not implement a login protocol, session handling, or a real credential store.
Testing: Run once with a matching synthetic value and once with a different value. Confirm that the first returns true and the second returns false.
Validate in stages. First check that the code parses. Second check a known-good synthetic input. Third check a wrong input and confirm denial. Fourth check malformed input and confirm a clean error rather than a stack trace. This teaches decision structure only. It does not implement a login protocol, session handling, or a real credential store. Record what you ran and what you observed. Do not describe output as captured unless you actually ran the commands in the target environment.
## 7. Design choices and comparisons

No authentication mechanism is free. The table compares the options that a designer usually considers when working on authentication.
| Option | Strength | Cost or limitation |
| --- | --- | --- |
| Knowledge-based proof | Easy to deploy and understand | Vulnerable to guessing, reuse, and phishing |
| Possession-based proof | Resistant to remote guessing | Requires enrollment and device management |
| Inherence-based proof | Hard to transfer to another person | Privacy concerns and false rejection rates |
| Federated assertion | Centralises policy and reduces password spread | Adds a dependency on the identity provider |

Most systems combine categories. A password alone is a single factor. A password plus a hardware-backed key provides two independent factors and raises the cost of an attack substantially.
Choose the option that matches the threat model and the value of the protected asset. A low-value internal tool and a public banking service do not need the same assurance. Document the choice so that a future reviewer can understand why it was made.
Old and new mechanisms often coexist during migration. A dual-read period lets a verifier accept both formats while new records use the preferred one. Most systems combine categories. A password alone is a single factor. A password plus a hardware-backed key provides two independent factors and raises the cost of an attack substantially. End the dual-read period on a dated plan, because a permanent fallback becomes the weakest path an attacker will choose.
## 8. Advanced topics and large-scale operation

Assurance levels describe how much confidence a verifier may place in a claim. NIST SP 800-63-4 defines authenticator assurance levels that combine identity proofing with authenticator strength.
Continuous evaluation extends a one-time decision by observing context during a session. A change in device, network, or location can trigger re-authentication.
Machine identities authenticate without a human. Workloads use short-lived credentials or certificates, and the same verifier principles still apply.
Authentication is a protocol problem as well as a cryptographic problem. Message ordering, error handling, and replay protection matter as much as the underlying primitive.
At large scale, the hard part is consistency. Many services must make the same decision with the same version of the policy and the same view of revoked or enrolled state. Teams solve this with shared libraries, central policy services, and versioned configuration. Each approach adds a dependency, so the dependency itself becomes part of the trust boundary and must be monitored.
Operational ownership is part of the design. Assign an owner to every policy, every registry, and every automation identity that participates in authentication. Record how a change is reviewed, how a rollback is performed, and how you will know that a rollout behaved as expected. Assurance levels describe how much confidence a verifier may place in a claim. NIST SP 800-63-4 defines authenticator assurance levels that combine identity proofing with authenticator strength.
## 9. Failure modes and recovery

When authentication fails, the impact is rarely limited to one login screen. A failed verifier can create fraudulent sessions, invalidate legitimate ones, or corrupt the audit record that investigators rely on. The safest response is to deny new decisions and preserve existing evidence.
Recover in a deliberate order. First stop accepting the affected proof. Second, identify every decision that used it inside the exposure window. Third, revoke the affected credential or session and require re-enrollment where needed. Fourth, record the timeline in an incident ticket. Finally, change the control that allowed the failure, then test the change in the lab before returning to normal operation.
A failure is also a source of learning. Keep counters for rejected proofs, expired challenges, and verifier errors. A sudden change in any of these counters is often the earliest sign of an attack or a misconfiguration.
Connect this note to incident response before an incident happens. Decide who can stop accepting the affected proof, who can revoke credentials, and how you will identify decisions made inside the exposure window. A failed verifier can create fraudulent sessions, invalidate legitimate ones, or corrupt the audit record that investigators rely on. The safest response is to deny new decisions and preserve existing evidence. Rehearse the sequence with synthetic data so that the real response is calm and repeatable.
## 10. Common mistakes and verification checklist

- Assuming that a user name is secret. It is an identifier, not evidence.
- Sending a password to a service that only needs an assertion about the user.
- Reusing the same session value before and after a privilege change.
- Treating a successful decode of a token or certificate as a successful validation. Decoding only reads data, it does not prove trust.
- Reusing one secret across several systems. A single leak then affects every system that shares the secret.
- Assuming transport encryption removes the need for application-level checks. Encryption protects data in transit, not a decision made by the application.

Before you accept a design, ask the following questions in order. Each question should have a documented answer.
- Which exact evidence does the verifier check, and which fields does it ignore?
- Where is the freshness value created, stored, and expired?
- What happens when a required check fails or a dependency is unavailable?
- Can a proof captured from one session be used in another session?
- Does the audit record contain enough detail to reconstruct the decision without storing a secret?
Review cadence should match the rate of change in the surrounding system. Revisit this checklist after a library upgrade, a policy change, a new login interface, or any incident involving authentication. Keep the review short and recorded. A checklist that nobody uses is worse than no checklist, because it creates the impression of control without the substance.
## 11. Monitoring and useful signals

Authentication telemetry is a detection control. The following signals are worth recording for authentication.
- Count of denied decisions grouped by reason code.
- Count of attempts with a claimed identity that does not exist.
- Rate of successful decisions from a new device or network.
- Verifier error rate and latency, which can reveal an outage or an overload attack.

Log structured events with a timestamp, a synthetic subject identifier, a result, a reason code, and a verifier identifier. Never log the secret itself. Correlate events by session or request identifier so that an analyst can follow one attempt from the first claim to the final decision.
Tune alerts before you enable them. Run each rule against a week of synthetic or historical lab events, measure how often it fires, and adjust the threshold so that an analyst can act on every alert. Count of denied decisions grouped by reason code. is a useful starting signal, but it should be combined with context rather than used alone.
## 10. Relationship to other IAM topics

Authentication does not stand alone. The following notes in this domain explain neighbouring ideas in more detail.
- [[02-Identification-and-Identity-Proofing]] — explains how an identity is established before an authenticator is issued
- [[03-Authentication-Factors]] — classifies the kinds of evidence a verifier may accept
- [[04-Authentication-Assurance-and-Sessions]] — connects a decision to the session that follows it
- [[32-Session-Hijacking-and-Token-Theft]] — describes what happens when the result of a decision is stolen

For material outside this domain, consult the Web Security notes on transport protections and the Cryptography notes on hashing and signatures. Those notes explain the primitives that this note uses but does not reimplement.
Suggested study sequence. Start with the fundamentals note in this category, then read the note on factors, and then follow the chain into the mechanism described here. After that, read the related note listed first above and work through any matching lab. The key idea to carry forward is this: Authentication proves a claimed identity before access is granted. It is a decision made by a verifier from evidence, not a property of a password or a token by itself. Return to the security analysis at the end, because it reads differently once you have seen the mechanism running.
Keep a small comparison table of your own as you study. Write one row for each mechanism you meet and record what evidence it uses, what it stores, what it sends over the network, and what happens when it fails. Most systems combine categories. A password alone is a single factor. A password plus a hardware-backed key provides two independent factors and raises the cost of an attack substantially. Over time that table becomes a personal reference that is faster to consult than any single note.
Final check. Explain Authentication to an imaginary beginner in four sentences: what problem it solves, what evidence it checks, where the trust boundary lies, and what remains risky afterwards. If you cannot do that yet, reread sections one, three, and five. Those three sections carry most of the reasoning that the rest of the note applies.
## References

- [NIST SP 800-63-4](https://pages.nist.gov/800-63-4/) — NIST. July 2025. Accessed 2026-11-27.

- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.

- [RFC 6749](https://www.rfc-editor.org/rfc/rfc6749) — IETF. Accessed 2026-11-27.

- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html) — OpenID Foundation. Accessed 2026-11-27.

- [SAML 2.0](https://docs.oasis-open.org/security/saml/v2.0/) — OASIS. Accessed 2026-11-27.

- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
