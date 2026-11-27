---
title: Passwordless Authentication
module: Identity and Access Management
category: Authentication
difficulty: Intermediate
tags:
  - iam
  - authentication
  - passwordless
  - webauthn
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Passwordless Authentication

> [!info]+ Key idea
>
> Passwordless authentication replaces a shared secret with a possession proof such as a passkey or a hardware key. Nothing reusable is sent to the service.

> [!warning]+ Authorized practice
>
> All examples in this note use synthetic identities and isolated lab systems. Never test authentication controls against systems you do not own or have written permission to assess. Never place a real password, token, private key, or recovery code in a note or a log.

## 1. Fundamentals and purpose

Authentication is the act of proving a claimed digital identity before a system grants access. This topic is one part of that problem, and this note explains it from first principles. Authorization decides what an authenticated party may do, so authentication must come first. Auditing also depends on it, because a log entry is only useful when the system knows which identity performed the action.
Passwordless authentication is a login model in which no password is created, transmitted, or stored by the relying party. The user proves possession of a private key through a protocol such as WebAuthn, often with a biometric or PIN check performed locally by the authenticator.
The general problem is trust across a boundary. A verifier cannot see the party on the other side of a connection, and it cannot assume that data arriving over a network is honest. It therefore needs evidence that it can check by itself. Passwords are reusable, phishable, and often reused across services. Removing them eliminates password reuse and the need to store password verifiers. The remaining risks move to enrollment, device security, and account recovery.
You meet passwordless authentication in consumer sign-in, enterprise workforce login, kiosk access, and step-up flows for sensitive operations. The design goal is always the same: make a legitimate proof easy to produce and check, while making a stolen, copied, or guessed proof useless to an attacker.
A synthetic user registers a passkey with a local test relying party. Later the browser obtains an assertion signed by the authenticator. The server verifies it with the stored public key and creates a session without ever handling a password.
How to read this note: the sections move from fundamentals to internal structure, then to security analysis, a practical example, design comparisons, advanced operation, and finally detection. The same passwordless authentication scenario is used throughout so that you can follow one example end to end. Read the fundamentals first even if you already know the terminology, because the later sections assume the exact definitions given here.
After studying this note you should be able to define Passwordless authentication in your own words, name its main components, explain the checks that a verifier must perform, distinguish it from nearby mechanisms, and describe the signals that would show it is failing. Those outcomes matter more than memorising a list of terms, because the details of products change while the underlying reasoning stays stable.
## 2. Terminology and mental model

Precise words prevent design mistakes. The following terms are used throughout this note and in the rest of the Identity and Access Management module.
| Term | Meaning |
| --- | --- |
| Claim | A statement that a party makes about its identity, for example a user name or a certificate. |
| Verifier | The component that checks a claim and decides whether to accept it. |
| Trust boundary | A point where data crosses from one security domain to another and must be checked again. |
| Replay | The reuse of a valid proof at a later time by a party that did not create it. |
| Passwordless | A flow with no reusable shared secret at the relying party. |
| Passkey | A FIDO2 credential that may be synced across a user's devices. |
| Authenticator | The device or software that holds the private key. |
| Discoverable credential | A credential that lets the user be identified without typing a user name. |
| Origin binding | A property that ties a credential to one website origin. |
| Recovery | The process of regaining access when all authenticators are lost. |

A useful mental model has three roles. A claimant makes a claim. A verifier checks the claim. A trusted authority supplies whatever the verifier needs in order to check it, such as a public key, a policy, or a stored verifier. The private key is the credential, the public key is the verifier, and the origin binding is the anti-phishing control. Recovery becomes the hardest part of the design because there is no password to fall back to.
Map these roles onto a concrete system before you read further. In a small application the claimant is a browser, the verifier is a server, and the trusted authority is a local database. In a federated deployment the claimant is still a browser, but the verifier may be a relying party and the authority an identity provider. The responsibilities do not disappear when they move between machines, they only become easier to lose track of. This is why passwordless authentication is used in consumer sign-in, enterprise workforce login, kiosk access, and step-up flows for sensitive operations and why each deployment should name the component that owns each role.
## 3. Architecture and internal structure

The components below form a typical passwordless authentication arrangement. Real products add caching, queuing, and monitoring, but the logical responsibilities stay the same.
```mermaid
flowchart TD
  A["User chooses passwordless sign-in"] --> B["Server issues random challenge"]
  B --> C["Browser requests authenticator assertion"]
  C --> D{"User verification passed"}
  D -->|"no"| E["Deny locally"]
  D -->|"yes"| F["Authenticator signs challenge and origin data"]
  F --> G["Server validates signature and origin"]
  G --> H["Create session, no password stored"]
```

The diagram below shows the components and the order of the checks. The passwordless flow keeps the private key on the authenticator and sends only a signed assertion. User verification happens locally before signing.
| Component | Responsibility |
| --- | --- |
| Relying party | Registers public keys and validates assertions. |
| Browser | Mediates WebAuthn ceremonies. |
| Authenticator | Holds the private key and enforces user verification. |
| Credential registry | Stores public keys and credential metadata. |
| Recovery service | Handles loss of all authenticators. |

A credential registry entry contains a user handle, a credential identifier, a public key, a relying party identifier, sign count, transport hints, and backup flags. The registry holds no secret. An account may have several credentials so that loss of one device does not lock out the user.
State is another important part of the design. Some state is long lived, such as an enrolled key or a stored verifier. Some state is short lived, such as a nonce, a challenge, or a session identifier. Short-lived state must expire on time and must be bound to the party that requested it. If it is not, an attacker can substitute their own value and reuse a proof that was meant for somebody else.
Dependencies deserve the same scrutiny as state. A verifier that needs a remote policy service, a shared secret store, or a revocation feed must decide what to do when that dependency is slow or unavailable. The authenticator is a trusted signing boundary. The browser and network are untrusted carriers. The recovery channel is another trust boundary and is often weaker than the primary flow. A safe design makes the failure explicit, denies the decision when required data is missing, and records the reason so that an operator can distinguish an outage from an attack.
## 4. Step-by-step operation

The sequence below describes one normal run. Failure handling is described after the list.
1. The user starts sign-in and provides a user handle or uses a discoverable credential.
2. The relying party generates a random challenge and stores it with a session.
3. The browser calls the WebAuthn API with the challenge and relying party identifier.
4. The authenticator matches the credential and requests a user gesture or biometric check.
5. The authenticator signs the challenge and authenticator data.
6. The browser returns the assertion to the relying party.
7. The relying party validates origin, challenge, signature, and flags, then creates a session.
Every step that accepts external input is a checkpoint. A checkpoint that silently ignores bad input turns a safety mechanism into decoration. The verifier should reject the request, record a structured event, and continue with a default-deny decision. A weak recovery flow restores a password and undoes the security benefit of removing passwords.
Order matters as much as presence. Cheap checks should run before expensive ones, and a check that establishes identity should run before a decision that uses that identity. If recovery restores a password, the service still stores a password verifier and inherits all classic password attacks.
## 5. Security analysis

Security analysis starts with the assets. The main protected asset or assets are private keys in authenticators and the integrity of credential registration. Secondary assets include the integrity of the decision, the freshness of each proof, and the audit record that describes the outcome.
- Confidentiality: the authenticator private key and local biometric template must not be readable by parties that only need to verify a proof.
- Integrity: an attacker must not be able to alter a claim, a challenge, or a decision without detection.
- Freshness: a proof captured today must not work again tomorrow.
- Accountability: the system must record which identity was accepted, when, and by which verifier.
- Availability: a legitimate user must not be locked out by an attacker sending malformed requests.

STRIDE is a useful checklist because it asks a different question for each threat category. The table applies it to passwordless authentication.
| Category | Question | Concrete risk and control |
| --- | --- | --- |
| Spoofing | Can a phishing site use the credential? | Bind credentials to the relying party identifier and validate origin. |
| Tampering | Can an assertion be modified? | Verify the signature and all client data fields. |
| Repudiation | Can use of a credential be traced? | Log credential identifiers and sign counts. |
| Information disclosure | Can a private key be extracted? | Prefer hardware-backed authenticators. |
| Denial of service | Can an attacker register many credentials? | Rate limit registration and cap credentials per account. |
| Elevation of privilege | Can recovery bypass strong authentication? | Require a strong second proof for recovery. |

Trust boundaries occur where the claimant sends data to the verifier, where the verifier reads stored state, and where a decision is passed to an application. The authenticator is a trusted signing boundary. The browser and network are untrusted carriers. The recovery channel is another trust boundary and is often weaker than the primary flow.
The controls below are the ones that matter most in practice.
- Validate every WebAuthn field on the server.
- Allow multiple credentials per account and require at least two for privileged users.
- Design recovery to require equally strong proof.
- Track sign counters where supported.
- Do not retain a password as a permanent fallback.

Residual risk remains after all controls are applied. Synced credentials move private keys through a vendor cloud. Users who lose all devices depend on the recovery design.
Risk acceptance should be written down. Name the asset, the threat that remains, the control that was chosen, and the reason the remaining exposure is acceptable. Passwordless does not mean factorless. A local biometric or PIN usually provides user verification before the authenticator signs. Review that decision when the system changes, because a control that was adequate for one deployment may be inadequate after a new interface or a new identity store is added.
## 6. Practical implementation

Purpose: the example shows a small, readable implementation of the core check used by passwordless authentication. It is a teaching example, not a production service.
Prerequisites: Python 3.10 or newer, a disposable virtual environment, and an isolated directory. Run everything on a local lab machine. Dependencies: A WebAuthn server library and a browser. The example shows server-side validation structure in Python-like pseudocode labelled as text.
Installation: create a virtual environment, install the listed packages from a trusted index, and pin their versions in a lock file before any deployment.
```bash
python -m venv .venv
.venv/bin/activate
pip install 
```

The following text example keeps the secret out of source code by reading it from an environment variable. Do not replace the library call with a hand-written cryptographic routine.
```text
1. Load the pending challenge for the session.
2. Decode clientDataJSON and check type, challenge, and origin.
3. Check authenticatorData rpIdHash against the expected relying party.
4. Check user presence and user verification flags.
5. Verify the signature over authenticatorData plus hashed clientData.
6. Check the sign counter against the stored value when supported.
7. Mark the challenge used and create a session.
```

The steps follow the order used by WebAuthn libraries. Skipping the origin or challenge check removes the main security property of the ceremony.
Code validation status: NOT_TESTED in this vault. Any output described here is illustrative and was not captured from an executed run.
Execution: set the environment variable in the shell, save the file as validation_steps.txt, and run it with the interpreter. Use this list as a review checklist during code review. It is not executable code and must not be pasted into a program.
Expected output format: No program output. This is a checklist artifact.
Error handling: A missing challenge record must fail the ceremony rather than create a session.
Security considerations: Never implement signature verification from scratch. Use a maintained WebAuthn library.
Limitations: This checklist omits credential descriptor selection and attestation handling for brevity.
Testing: Review a local implementation against each line and record where the check occurs.
Validate in stages. First check that the code parses. Second check a known-good synthetic input. Third check a wrong input and confirm denial. Fourth check malformed input and confirm a clean error rather than a stack trace. This checklist omits credential descriptor selection and attestation handling for brevity. Record what you ran and what you observed. Do not describe output as captured unless you actually ran the commands in the target environment.
## 7. Design choices and comparisons

No authentication mechanism is free. The table compares the options that a designer usually considers when working on passwordless authentication.
| Option | Strength | Cost or limitation |
| --- | --- | --- |
| Password | Universal compatibility | Reusable and phishable |
| Password plus TOTP | Better than password alone | Code can be relayed in real time |
| Passwordless security key | Origin bound and no stored password | Hardware and enrollment needs |
| Passwordless passkey | Sync and convenience | Trust in the sync provider |

Passwordless does not mean factorless. A local biometric or PIN usually provides user verification before the authenticator signs.
Choose the option that matches the threat model and the value of the protected asset. A low-value internal tool and a public banking service do not need the same assurance. Document the choice so that a future reviewer can understand why it was made.
Old and new mechanisms often coexist during migration. A dual-read period lets a verifier accept both formats while new records use the preferred one. Passwordless does not mean factorless. A local biometric or PIN usually provides user verification before the authenticator signs. End the dual-read period on a dated plan, because a permanent fallback becomes the weakest path an attacker will choose.
## 8. Advanced topics and large-scale operation

Discoverable credentials require storage on the authenticator, so older or constrained devices may not support them.
Conditional mediation lets passkeys appear in browser autofill while preserving origin binding.
Enterprise policies can require hardware-backed authenticators and forbid synced credentials.
Recovery design is the dominant residual risk, so test it as carefully as the primary login flow.
At large scale, the hard part is consistency. Many services must make the same decision with the same version of the policy and the same view of revoked or enrolled state. Teams solve this with shared libraries, central policy services, and versioned configuration. Each approach adds a dependency, so the dependency itself becomes part of the trust boundary and must be monitored.
Operational ownership is part of the design. Assign an owner to every policy, every registry, and every automation identity that participates in passwordless authentication. Record how a change is reviewed, how a rollback is performed, and how you will know that a rollout behaved as expected. Discoverable credentials require storage on the authenticator, so older or constrained devices may not support them.
## 9. Failure modes and recovery

When passwordless authentication fails, the impact is rarely limited to one login screen. If recovery restores a password, the service still stores a password verifier and inherits all classic password attacks.
Recover in a deliberate order. First stop accepting the affected proof. Second, identify every decision that used it inside the exposure window. Third, revoke the affected credential or session and require re-enrollment where needed. Fourth, record the timeline in an incident ticket. Finally, change the control that allowed the failure, then test the change in the lab before returning to normal operation.
A failure is also a source of learning. Keep counters for rejected proofs, expired challenges, and verifier errors. A sudden change in any of these counters is often the earliest sign of an attack or a misconfiguration.
Connect this note to incident response before an incident happens. Decide who can stop accepting the affected proof, who can revoke credentials, and how you will identify decisions made inside the exposure window. If recovery restores a password, the service still stores a password verifier and inherits all classic password attacks. Rehearse the sequence with synthetic data so that the real response is calm and repeatable.
## 10. Common mistakes and verification checklist

- Keeping a hidden password fallback after enabling passwordless login.
- Accepting a signed assertion without checking the origin.
- Allowing one credential per account with no backup.
- Treating a successful decode of a token or certificate as a successful validation. Decoding only reads data, it does not prove trust.
- Reusing one secret across several systems. A single leak then affects every system that shares the secret.
- Assuming transport encryption removes the need for application-level checks. Encryption protects data in transit, not a decision made by the application.

Before you accept a design, ask the following questions in order. Each question should have a documented answer.
- Which exact evidence does the verifier check, and which fields does it ignore?
- Where is the freshness value created, stored, and expired?
- What happens when a required check fails or a dependency is unavailable?
- Can a proof captured from one session be used in another session?
- Does the audit record contain enough detail to reconstruct the decision without storing a secret?
Review cadence should match the rate of change in the surrounding system. Revisit this checklist after a library upgrade, a policy change, a new login interface, or any incident involving passwordless authentication. Keep the review short and recorded. A checklist that nobody uses is worse than no checklist, because it creates the impression of control without the substance.
## 11. Monitoring and useful signals

Authentication telemetry is a detection control. The following signals are worth recording for passwordless authentication.
- Ceremony success and failure rates.
- Accounts with only one registered credential.
- Recovery events following failed authentications.
- Use of synced credentials where policy forbids them.

Log structured events with a timestamp, a synthetic subject identifier, a result, a reason code, and a verifier identifier. Never log the secret itself. Correlate events by session or request identifier so that an analyst can follow one attempt from the first claim to the final decision.
Tune alerts before you enable them. Run each rule against a week of synthetic or historical lab events, measure how often it fires, and adjust the threshold so that an analyst can act on every alert. Ceremony success and failure rates. is a useful starting signal, but it should be combined with context rather than used alone.
## 10. Relationship to other IAM topics

Authentication does not stand alone. The following notes in this domain explain neighbouring ideas in more detail.
- [[23-Passkeys]] — explains synced credentials
- [[24-WebAuthn-Architecture]] — maps the roles and ceremonies
- [[27-WebAuthn-Registration-Ceremony]] — covers initial credential creation

For material outside this domain, consult the Web Security notes on transport protections and the Cryptography notes on hashing and signatures. Those notes explain the primitives that this note uses but does not reimplement.
Suggested study sequence. Start with the fundamentals note in this category, then read the note on factors, and then follow the chain into the mechanism described here. After that, read the related note listed first above and work through any matching lab. The key idea to carry forward is this: Passwordless authentication replaces a shared secret with a possession proof such as a passkey or a hardware key. Nothing reusable is sent to the service. Return to the security analysis at the end, because it reads differently once you have seen the mechanism running.
Keep a small comparison table of your own as you study. Write one row for each mechanism you meet and record what evidence it uses, what it stores, what it sends over the network, and what happens when it fails. Passwordless does not mean factorless. A local biometric or PIN usually provides user verification before the authenticator signs. Over time that table becomes a personal reference that is faster to consult than any single note.
Final check. Explain Passwordless authentication to an imaginary beginner in four sentences: what problem it solves, what evidence it checks, where the trust boundary lies, and what remains risky afterwards. If you cannot do that yet, reread sections one, three, and five. Those three sections carry most of the reasoning that the rest of the note applies.
## References

- [WebAuthn Level 3](https://www.w3.org/TR/webauthn-3/) — W3C. 25 August 2026. Accessed 2026-11-27.

- [FIDO2 specifications](https://fidoalliance.org/specifications/) — FIDO Alliance. Accessed 2026-11-27.

- [Passkeys](https://fidoalliance.org/passkeys/) — FIDO Alliance. Accessed 2026-11-27.

- [Credential Management API](https://developer.mozilla.org/en-US/docs/Web/API/Credential_Management_API) — MDN. Accessed 2026-11-27.

- [NIST SP 800-63-4](https://pages.nist.gov/800-63-4/) — NIST. July 2025. Accessed 2026-11-27.

- [CISA guidance on MFA](https://www.cisa.gov/resources-tools/resources/multi-factor-authentication) — CISA. Accessed 2026-11-27.
