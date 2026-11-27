---
title: Identification and Identity Proofing
module: Identity and Access Management
category: Authentication
difficulty: Beginner
tags:
  - iam
  - authentication
  - identity-proofing
  - enrollment
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Identification and Identity Proofing

> [!info]+ Key idea
>
> Identification states who a party claims to be. Identity proofing establishes that the claim corresponds to a real person or entity before an authenticator is issued.

> [!warning]+ Authorized practice
>
> All examples in this note use synthetic identities and isolated lab systems. Never test authentication controls against systems you do not own or have written permission to assess. Never place a real password, token, private key, or recovery code in a note or a log.

## 1. Fundamentals and purpose

Authentication is the act of proving a claimed digital identity before a system grants access. This topic is one part of that problem, and this note explains it from first principles. Authorization decides what an authenticated party may do, so authentication must come first. Auditing also depends on it, because a log entry is only useful when the system knows which identity performed the action.
Identification is the act of presenting an identifier, such as a user name or a subject number. Identity proofing is the set of checks that link that identifier to a real-world entity before the system issues a credential. The two activities are different: anybody can type a name, but not everybody can satisfy the proofing checks.
The general problem is trust across a boundary. A verifier cannot see the party on the other side of a connection, and it cannot assume that data arriving over a network is honest. It therefore needs evidence that it can check by itself. If a system issues a credential without proofing, an attacker can register an identifier that appears to belong to somebody else. Every later authentication decision then trusts a false binding. The weakness is created at enrollment and cannot be repaired by a stronger login screen.
You meet identification and identity proofing in employee onboarding, customer registration, device enrollment, and any workflow that creates a new principal. The design goal is always the same: make a legitimate proof easy to produce and check, while making a stolen, copied, or guessed proof useless to an attacker.
A lab administrator creates a synthetic persona with a name, an email alias on the test domain, and a generated employee number. The workflow records which evidence was checked, stores the result, and only then allows an authenticator to be enrolled.
How to read this note: the sections move from fundamentals to internal structure, then to security analysis, a practical example, design comparisons, advanced operation, and finally detection. The same identification and identity proofing scenario is used throughout so that you can follow one example end to end. Read the fundamentals first even if you already know the terminology, because the later sections assume the exact definitions given here.
After studying this note you should be able to define Identification and identity proofing in your own words, name its main components, explain the checks that a verifier must perform, distinguish it from nearby mechanisms, and describe the signals that would show it is failing. Those outcomes matter more than memorising a list of terms, because the details of products change while the underlying reasoning stays stable.
## 2. Terminology and mental model

Precise words prevent design mistakes. The following terms are used throughout this note and in the rest of the Identity and Access Management module.
| Term | Meaning |
| --- | --- |
| Claim | A statement that a party makes about its identity, for example a user name or a certificate. |
| Verifier | The component that checks a claim and decides whether to accept it. |
| Trust boundary | A point where data crosses from one security domain to another and must be checked again. |
| Replay | The reuse of a valid proof at a later time by a party that did not create it. |
| Identifier | A value that names a principal within a system, such as a subject identifier. |
| Proofing evidence | A document or signal used to link an identifier to a real entity. |
| Enrollment | The workflow that binds an authenticator to a proofed identifier. |
| Assurance | A measured level of confidence in the proofing result. |
| Attribute | A single fact about an identity, such as a department code. |
| Revocation of proof | A process that invalidates an earlier proofing decision. |

A useful mental model has three roles. A claimant makes a claim. A verifier checks the claim. A trusted authority supplies whatever the verifier needs in order to check it, such as a public key, a policy, or a stored verifier. Proofing produces an assurance statement. The verifier later consumes that statement instead of repeating the original checks. Keeping the statement versioned lets a team raise or lower proofing requirements without changing stored credentials.
Map these roles onto a concrete system before you read further. In a small application the claimant is a browser, the verifier is a server, and the trusted authority is a local database. In a federated deployment the claimant is still a browser, but the verifier may be a relying party and the authority an identity provider. The responsibilities do not disappear when they move between machines, they only become easier to lose track of. This is why identification and identity proofing is used in employee onboarding, customer registration, device enrollment, and any workflow that creates a new principal and why each deployment should name the component that owns each role.
## 3. Architecture and internal structure

The components below form a typical identification and identity proofing arrangement. Real products add caching, queuing, and monitoring, but the logical responsibilities stay the same.
```mermaid
flowchart TD
  A["Applicant requests identity"] --> B["Collect identifier"]
  B --> C["Collect proofing evidence"]
  C --> D{"Evidence meets policy"}
  D -->|"yes"| E["Create proof record"]
  D -->|"no"| F["Reject and log reason"]
  E --> G["Enroll authenticator"]
```

The diagram below shows the components and the order of the checks. The decision point comes before enrollment. A failed proof never reaches the step that issues an authenticator.
| Component | Responsibility |
| --- | --- |
| Applicant | The party that requests an identity. |
| Proofing service | Collects and evaluates evidence according to policy. |
| Evidence source | A trusted system that can confirm an attribute. |
| Enrollment service | Binds an authenticator to the accepted identifier. |
| Proof record | Stores the result and the evidence references without raw personal data. |

A proofing workflow stores results, not raw documents. Each result contains the identifier, the policy version, the evidence types used, a timestamp, and a decision. This shape supports audits because a reviewer can see which policy applied at the time. It also limits damage from a database leak, because the stored record does not contain copies of identity documents.
State is another important part of the design. Some state is long lived, such as an enrolled key or a stored verifier. Some state is short lived, such as a nonce, a challenge, or a session identifier. Short-lived state must expire on time and must be bound to the party that requested it. If it is not, an attacker can substitute their own value and reuse a proof that was meant for somebody else.
Dependencies deserve the same scrutiny as state. A verifier that needs a remote policy service, a shared secret store, or a revocation feed must decide what to do when that dependency is slow or unavailable. Evidence crosses from an external source into the proofing service. The proof record crosses from the proofing service into the enrollment service. Trust in the evidence source is the foundation of the whole flow, so a weak source invalidates every later check. A safe design makes the failure explicit, denies the decision when required data is missing, and records the reason so that an operator can distinguish an outage from an attack.
## 4. Step-by-step operation

The sequence below describes one normal run. Failure handling is described after the list.
1. The applicant supplies an identifier that is unique inside the system.
2. The proofing service selects a policy based on the requested assurance level.
3. The applicant presents evidence from an accepted source.
4. The service checks consistency and records the checks that succeeded.
5. The service stores a proof record with a policy version and a timestamp.
6. The enrollment service binds an authenticator to the identifier.
7. The system logs the outcome and exposes the assurance level to verifiers.
Every step that accepts external input is a checkpoint. A checkpoint that silently ignores bad input turns a safety mechanism into decoration. The verifier should reject the request, record a structured event, and continue with a default-deny decision. If proofing is skipped, an attacker can enrol an authenticator for an identifier that belongs to somebody else.
Order matters as much as presence. Cheap checks should run before expensive ones, and a check that establishes identity should run before a decision that uses that identity. A false binding created at enrollment can persist for years. Every login will be correct according to the verifier while being wrong in the real world.
## 5. Security analysis

Security analysis starts with the assets. The main protected asset or assets are the binding between an identifier and a real-world entity. Secondary assets include the integrity of the decision, the freshness of each proof, and the audit record that describes the outcome.
- Confidentiality: proofing evidence and any generated enrolment token must not be readable by parties that only need to verify a proof.
- Integrity: an attacker must not be able to alter a claim, a challenge, or a decision without detection.
- Freshness: a proof captured today must not work again tomorrow.
- Accountability: the system must record which identity was accepted, when, and by which verifier.
- Availability: a legitimate user must not be locked out by an attacker sending malformed requests.

STRIDE is a useful checklist because it asks a different question for each threat category. The table applies it to identification and identity proofing.
| Category | Question | Concrete risk and control |
| --- | --- | --- |
| Spoofing | Can an applicant claim another person's attributes? | Require evidence from a trusted source and record which source was used. |
| Tampering | Can a proof record be edited after approval? | Use append-only storage and signing where appropriate. |
| Repudiation | Can an applicant deny enrolling an authenticator? | Record a timestamp, a policy version, and an enrolment identifier. |
| Information disclosure | Can evidence leak from the proof store? | Store references, not raw documents, and restrict access. |
| Denial of service | Can repeated applications exhaust proofing capacity? | Apply rate limits and queue work. |
| Elevation of privilege | Can a low-assurance identity reach a high-assurance role? | Enforce assurance requirements at authorization time. |

Trust boundaries occur where the claimant sends data to the verifier, where the verifier reads stored state, and where a decision is passed to an application. Evidence crosses from an external source into the proofing service. The proof record crosses from the proofing service into the enrollment service. Trust in the evidence source is the foundation of the whole flow, so a weak source invalidates every later check.
The controls below are the ones that matter most in practice.
- Record the policy version with every proof decision.
- Store references to evidence rather than raw personal documents.
- Require a fresh proof when an identifier is reassigned.
- Separate the role that approves proofing from the role that enrolls authenticators.
- Expose the resulting assurance level to downstream verifiers.

Residual risk remains after all controls are applied. Proofing can be deceived when an evidence source is compromised or when an attacker controls the applicant channel. Assurance levels express this uncertainty instead of hiding it.
Risk acceptance should be written down. Name the asset, the threat that remains, the control that was chosen, and the reason the remaining exposure is acceptable. Match proofing strength to the risk of the account. A discussion forum and a banking application do not need the same evidence. Review that decision when the system changes, because a control that was adequate for one deployment may be inadequate after a new interface or a new identity store is added.
## 6. Practical implementation

Purpose: the example shows a small, readable implementation of the core check used by identification and identity proofing. It is a teaching example, not a production service.
Prerequisites: Python 3.10 or newer, a disposable virtual environment, and an isolated directory. Run everything on a local lab machine. Dependencies: Python standard library only.
Installation: create a virtual environment, install the listed packages from a trusted index, and pin their versions in a lock file before any deployment.
```bash
python -m venv .venv
.venv/bin/activate
pip install 
```

The following python example keeps the secret out of source code by reading it from an environment variable. Do not replace the library call with a hand-written cryptographic routine.
```python
import json
from datetime import datetime, timezone

def make_proof(subject, evidence_types, policy_version, approved):
    return {
        "subject": subject,
        "evidence_types": sorted(evidence_types),
        "policy_version": policy_version,
        "approved": bool(approved),
        "recorded_at": datetime.now(timezone.utc).isoformat(),
    }

record = make_proof("lab-bob", ["generated-id", "email-alias"], "v3", True)
print(json.dumps(record))
```

The function builds a proof record from synthetic evidence types. It stores category names rather than document values, which is the safe pattern for a teaching example.
Code validation status: NOT_TESTED in this vault. Any output described here is illustrative and was not captured from an executed run.
Execution: set the environment variable in the shell, save the file as proof_record.py, and run it with the interpreter. Save as proof_record.py and run python proof_record.py with no environment variables.
Expected output format: One JSON object with subject, evidence_types, policy_version, approved, and recorded_at fields.
Error handling: Passing a non iterable evidence_types value raises a TypeError. Validate inputs at the service boundary.
Security considerations: Never place a real name, address, or document image into this record in a learning environment. Use generated identifiers only.
Limitations: This is a data-shape example. It does not verify any evidence and must not be used as a real proofing service.
Testing: Call make_proof with approved set to False and confirm that the record still contains the reason-bearing fields.
Validate in stages. First check that the code parses. Second check a known-good synthetic input. Third check a wrong input and confirm denial. Fourth check malformed input and confirm a clean error rather than a stack trace. This is a data-shape example. It does not verify any evidence and must not be used as a real proofing service. Record what you ran and what you observed. Do not describe output as captured unless you actually ran the commands in the target environment.
## 7. Design choices and comparisons

No authentication mechanism is free. The table compares the options that a designer usually considers when working on identification and identity proofing.
| Option | Strength | Cost or limitation |
| --- | --- | --- |
| Self-asserted identity | Fast and cheap | No real-world assurance |
| Email confirmation | Simple for low-risk services | Weak if the mailbox is compromised |
| Document and biometric check | High assurance | Cost, privacy impact, and false rejects |
| Federated proof from a trusted provider | Reuses an existing relationship | Depends on the provider's process |

Match proofing strength to the risk of the account. A discussion forum and a banking application do not need the same evidence.
Choose the option that matches the threat model and the value of the protected asset. A low-value internal tool and a public banking service do not need the same assurance. Document the choice so that a future reviewer can understand why it was made.
Old and new mechanisms often coexist during migration. A dual-read period lets a verifier accept both formats while new records use the preferred one. Match proofing strength to the risk of the account. A discussion forum and a banking application do not need the same evidence. End the dual-read period on a dated plan, because a permanent fallback becomes the weakest path an attacker will choose.
## 8. Advanced topics and large-scale operation

NIST SP 800-63-4 separates identity proofing from authenticator assurance. A system can have strong authentication of a weakly proofed identity, which is still a weak overall result.
Proofing records are valuable for later investigations, but they are also sensitive. Retention rules should keep the minimum needed for audit.
Device enrollment is a form of proofing for machines. The system binds a device key to an inventory record before the device may authenticate.
Reproofing is required when evidence changes or when an account is recovered. A recovery flow that skips proofing bypasses the original decision.
At large scale, the hard part is consistency. Many services must make the same decision with the same version of the policy and the same view of revoked or enrolled state. Teams solve this with shared libraries, central policy services, and versioned configuration. Each approach adds a dependency, so the dependency itself becomes part of the trust boundary and must be monitored.
Operational ownership is part of the design. Assign an owner to every policy, every registry, and every automation identity that participates in identification and identity proofing. Record how a change is reviewed, how a rollback is performed, and how you will know that a rollout behaved as expected. NIST SP 800-63-4 separates identity proofing from authenticator assurance. A system can have strong authentication of a weakly proofed identity, which is still a weak overall result.
## 9. Failure modes and recovery

When identification and identity proofing fails, the impact is rarely limited to one login screen. A false binding created at enrollment can persist for years. Every login will be correct according to the verifier while being wrong in the real world.
Recover in a deliberate order. First stop accepting the affected proof. Second, identify every decision that used it inside the exposure window. Third, revoke the affected credential or session and require re-enrollment where needed. Fourth, record the timeline in an incident ticket. Finally, change the control that allowed the failure, then test the change in the lab before returning to normal operation.
A failure is also a source of learning. Keep counters for rejected proofs, expired challenges, and verifier errors. A sudden change in any of these counters is often the earliest sign of an attack or a misconfiguration.
Connect this note to incident response before an incident happens. Decide who can stop accepting the affected proof, who can revoke credentials, and how you will identify decisions made inside the exposure window. A false binding created at enrollment can persist for years. Every login will be correct according to the verifier while being wrong in the real world. Rehearse the sequence with synthetic data so that the real response is calm and repeatable.
## 10. Common mistakes and verification checklist

- Treating an email address as proof of identity rather than as a contact channel.
- Storing raw evidence documents when a reference would support the audit need.
- Allowing an enrolment token to be used more than once.
- Treating a successful decode of a token or certificate as a successful validation. Decoding only reads data, it does not prove trust.
- Reusing one secret across several systems. A single leak then affects every system that shares the secret.
- Assuming transport encryption removes the need for application-level checks. Encryption protects data in transit, not a decision made by the application.

Before you accept a design, ask the following questions in order. Each question should have a documented answer.
- Which exact evidence does the verifier check, and which fields does it ignore?
- Where is the freshness value created, stored, and expired?
- What happens when a required check fails or a dependency is unavailable?
- Can a proof captured from one session be used in another session?
- Does the audit record contain enough detail to reconstruct the decision without storing a secret?
Review cadence should match the rate of change in the surrounding system. Revisit this checklist after a library upgrade, a policy change, a new login interface, or any incident involving identification and identity proofing. Keep the review short and recorded. A checklist that nobody uses is worse than no checklist, because it creates the impression of control without the substance.
## 11. Monitoring and useful signals

Authentication telemetry is a detection control. The following signals are worth recording for identification and identity proofing.
- Count of applications by policy version and outcome.
- Rate of repeated applications from one source.
- Number of proof records without an enrolled authenticator.
- Age of proof records awaiting review.

Log structured events with a timestamp, a synthetic subject identifier, a result, a reason code, and a verifier identifier. Never log the secret itself. Correlate events by session or request identifier so that an analyst can follow one attempt from the first claim to the final decision.
Tune alerts before you enable them. Run each rule against a week of synthetic or historical lab events, measure how often it fires, and adjust the threshold so that an analyst can act on every alert. Count of applications by policy version and outcome. is a useful starting signal, but it should be combined with context rather than used alone.
## 10. Relationship to other IAM topics

Authentication does not stand alone. The following notes in this domain explain neighbouring ideas in more detail.
- [[01-Authentication-Fundamentals]] — introduces the role of the verifier
- [[03-Authentication-Factors]] — describes the authenticators issued after proofing
- [[34-Weak-Recovery-Workflows]] — explains how recovery can bypass proofing

For material outside this domain, consult the Web Security notes on transport protections and the Cryptography notes on hashing and signatures. Those notes explain the primitives that this note uses but does not reimplement.
Suggested study sequence. Start with the fundamentals note in this category, then read the note on factors, and then follow the chain into the mechanism described here. After that, read the related note listed first above and work through any matching lab. The key idea to carry forward is this: Identification states who a party claims to be. Identity proofing establishes that the claim corresponds to a real person or entity before an authenticator is issued. Return to the security analysis at the end, because it reads differently once you have seen the mechanism running.
Keep a small comparison table of your own as you study. Write one row for each mechanism you meet and record what evidence it uses, what it stores, what it sends over the network, and what happens when it fails. Match proofing strength to the risk of the account. A discussion forum and a banking application do not need the same evidence. Over time that table becomes a personal reference that is faster to consult than any single note.
Final check. Explain Identification and identity proofing to an imaginary beginner in four sentences: what problem it solves, what evidence it checks, where the trust boundary lies, and what remains risky afterwards. If you cannot do that yet, reread sections one, three, and five. Those three sections carry most of the reasoning that the rest of the note applies.
## References

- [NIST SP 800-63-4](https://pages.nist.gov/800-63-4/) — NIST. July 2025. Accessed 2026-11-27.

- [NIST SP 800-63B](https://pages.nist.gov/800-63-3/sp800-63b.html) — NIST. Accessed 2026-11-27.

- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.

- [RFC 4086](https://www.rfc-editor.org/rfc/rfc4086) — IETF. Accessed 2026-11-27.

- [FIDO2 specifications](https://fidoalliance.org/specifications/) — FIDO Alliance. Accessed 2026-11-27.
