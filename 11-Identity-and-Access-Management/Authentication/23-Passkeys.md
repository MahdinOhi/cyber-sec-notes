---
title: Passkeys
module: Identity and Access Management
category: Authentication
difficulty: Intermediate
tags:
  - iam
  - authentication
  - passkeys
  - fido2
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Passkeys

> [!info]+ Key idea
>
> A passkey is a FIDO2 credential that can be synchronised across devices. It keeps the private key out of the service while making passwordless login convenient.

> [!warning]+ Authorized practice
>
> All examples in this note use synthetic identities and isolated lab systems. Never test authentication controls against systems you do not own or have written permission to assess. Never place a real password, token, private key, or recovery code in a note or a log.

## 1. Fundamentals and purpose

Authentication is the act of proving a claimed digital identity before a system grants access. This topic is one part of that problem, and this note explains it from first principles. Authorization decides what an authenticated party may do, so authentication must come first. Auditing also depends on it, because a log entry is only useful when the system knows which identity performed the action.
A passkey is a discoverable WebAuthn credential that is bound to a relying party and may be synchronised between a user's devices by a platform provider. The private key is protected by the platform and is never sent to the service. The service stores only the public key.
The general problem is trust across a boundary. A verifier cannot see the party on the other side of a connection, and it cannot assume that data arriving over a network is honest. It therefore needs evidence that it can check by itself. Hardware keys are strong but easy to lose. A passkey that syncs through a user's trusted platform reduces lockout while keeping origin binding. The trade-off is that trust now includes the sync provider and the user's platform account.
You meet passkeys in consumer accounts, enterprise passwordless rollouts, and cross-device sign-in. The design goal is always the same: make a legitimate proof easy to produce and check, while making a stolen, copied, or guessed proof useless to an attacker.
A synthetic user creates a passkey on a laptop and later uses it on a phone that shares the same platform account. The relying party sees a valid assertion from a credential it registered earlier and has no password to store.
How to read this note: the sections move from fundamentals to internal structure, then to security analysis, a practical example, design comparisons, advanced operation, and finally detection. The same passkeys scenario is used throughout so that you can follow one example end to end. Read the fundamentals first even if you already know the terminology, because the later sections assume the exact definitions given here.
After studying this note you should be able to define Passkeys in your own words, name its main components, explain the checks that a verifier must perform, distinguish it from nearby mechanisms, and describe the signals that would show it is failing. Those outcomes matter more than memorising a list of terms, because the details of products change while the underlying reasoning stays stable.
## 2. Terminology and mental model

Precise words prevent design mistakes. The following terms are used throughout this note and in the rest of the Identity and Access Management module.
| Term | Meaning |
| --- | --- |
| Claim | A statement that a party makes about its identity, for example a user name or a certificate. |
| Verifier | The component that checks a claim and decides whether to accept it. |
| Trust boundary | A point where data crosses from one security domain to another and must be checked again. |
| Replay | The reuse of a valid proof at a later time by a party that did not create it. |
| Passkey | A syncable FIDO2 credential bound to a relying party. |
| Discoverable credential | A credential stored so that the authenticator can find it for a relying party. |
| Sync fabric | The provider mechanism that moves credentials between devices. |
| Backup eligibility | A flag indicating whether a credential may be synced. |
| Backup state | A flag indicating whether a credential has been backed up. |
| Hybrid flow | A flow where a phone assists a nearby computer. |

A useful mental model has three roles. A claimant makes a claim. A verifier checks the claim. A trusted authority supplies whatever the verifier needs in order to check it, such as a public key, a policy, or a stored verifier. A passkey is a credential, not a password. It is a key pair with an origin binding and a user verification requirement.
Map these roles onto a concrete system before you read further. In a small application the claimant is a browser, the verifier is a server, and the trusted authority is a local database. In a federated deployment the claimant is still a browser, but the verifier may be a relying party and the authority an identity provider. The responsibilities do not disappear when they move between machines, they only become easier to lose track of. This is why passkeys is used in consumer accounts, enterprise passwordless rollouts, and cross-device sign-in and why each deployment should name the component that owns each role.
## 3. Architecture and internal structure

The components below form a typical passkeys arrangement. Real products add caching, queuing, and monitoring, but the logical responsibilities stay the same.
```mermaid
flowchart LR
  A["User creates passkey"] --> B["Platform generates key pair"]
  B --> C["Public key sent to relying party"]
  C --> D["Private key encrypted and synced"]
  D --> E["Assertion from any trusted device"]
  E --> F["Server validates and signs in user"]
```

The diagram below shows the components and the order of the checks. Only the public key reaches the service. The private key is encrypted by the platform and may appear on several of the user's devices.
| Component | Responsibility |
| --- | --- |
| User platform | Provides the authenticator and sync client. |
| Sync provider | Encrypts and moves credentials between devices. |
| Relying party | Stores public keys and validates assertions. |
| Browser | Mediates the WebAuthn ceremony. |
| Account recovery | Restores access when the platform account is lost. |

A passkey registry entry includes a credential identifier, a public key, a user handle, a relying party identifier, sign count, and backup flags. Backup eligibility tells policy whether the credential is device-bound or syncable. Backup state informs risk decisions but must not be treated as proof of device security.
State is another important part of the design. Some state is long lived, such as an enrolled key or a stored verifier. Some state is short lived, such as a nonce, a challenge, or a session identifier. Short-lived state must expire on time and must be bound to the party that requested it. If it is not, an attacker can substitute their own value and reuse a proof that was meant for somebody else.
Dependencies deserve the same scrutiny as state. A verifier that needs a remote policy service, a shared secret store, or a revocation feed must decide what to do when that dependency is slow or unavailable. The sync provider is a new trust boundary compared with a single hardware key. The relying party cannot inspect how keys are stored on the platform. Policy must express acceptable backup states. A safe design makes the failure explicit, denies the decision when required data is missing, and records the reason so that an operator can distinguish an outage from an attack.
## 4. Step-by-step operation

The sequence below describes one normal run. Failure handling is described after the list.
1. The user chooses to create a passkey during registration.
2. The platform creates a key pair bound to the relying party identifier.
3. The user verifies with a biometric or device PIN.
4. The public key and metadata are sent to the relying party.
5. The platform encrypts and syncs the private key to trusted devices.
6. At login the platform finds the credential and obtains a signature.
7. The relying party validates the assertion and creates a session.
Every step that accepts external input is a checkpoint. A checkpoint that silently ignores bad input turns a safety mechanism into decoration. The verifier should reject the request, record a structured event, and continue with a default-deny decision. A compromised platform account may give an attacker access to synced credentials on a new device.
Order matters as much as presence. Cheap checks should run before expensive ones, and a check that establishes identity should run before a decision that uses that identity. A user who loses the platform account can lose every synced passkey at once, so recovery design is critical.
## 5. Security analysis

Security analysis starts with the assets. The main protected asset or assets are synced private keys and the integrity of the platform account. Secondary assets include the integrity of the decision, the freshness of each proof, and the audit record that describes the outcome.
- Confidentiality: the private key and the platform account credential must not be readable by parties that only need to verify a proof.
- Integrity: an attacker must not be able to alter a claim, a challenge, or a decision without detection.
- Freshness: a proof captured today must not work again tomorrow.
- Accountability: the system must record which identity was accepted, when, and by which verifier.
- Availability: a legitimate user must not be locked out by an attacker sending malformed requests.

STRIDE is a useful checklist because it asks a different question for each threat category. The table applies it to passkeys.
| Category | Question | Concrete risk and control |
| --- | --- | --- |
| Spoofing | Can an attacker use a passkey on a fake site? | Rely on origin binding and server validation. |
| Tampering | Can synced credential data be modified? | Use platform encryption and verify signatures at the relying party. |
| Repudiation | Can passkey use be traced? | Log credential identifiers and sign counts. |
| Information disclosure | Can synced keys leak from the provider? | Depend on platform encryption and strong platform account security. |
| Denial of service | Can a platform outage block login? | Allow multiple credential types and plan recovery. |
| Elevation of privilege | Can a synced credential gain admin access? | Restrict privileged roles to device-bound credentials where required. |

Trust boundaries occur where the claimant sends data to the verifier, where the verifier reads stored state, and where a decision is passed to an application. The sync provider is a new trust boundary compared with a single hardware key. The relying party cannot inspect how keys are stored on the platform. Policy must express acceptable backup states.
The controls below are the ones that matter most in practice.
- Allow multiple passkeys per account.
- Require platform account protection with strong authentication.
- Use device-bound credentials for the highest privilege levels.
- Check backup flags against policy during registration.
- Design recovery that does not rely on a password.

Residual risk remains after all controls are applied. Convenience increases the number of places where a credential exists. Enterprises should weigh this against lockout risk.
Risk acceptance should be written down. Name the asset, the threat that remains, the control that was chosen, and the reason the remaining exposure is acceptable. Passkeys are a practical compromise between the strength of hardware keys and the convenience users expect. Review that decision when the system changes, because a control that was adequate for one deployment may be inadequate after a new interface or a new identity store is added.
## 6. Practical implementation

Purpose: the example shows a small, readable implementation of the core check used by passkeys. It is a teaching example, not a production service.
Prerequisites: Python 3.10 or newer, a disposable virtual environment, and an isolated directory. Run everything on a local lab machine. Dependencies: No code dependencies. This note uses a JSON policy artifact.
Installation: create a virtual environment, install the listed packages from a trusted index, and pin their versions in a lock file before any deployment.
```bash
python -m venv .venv
.venv/bin/activate
pip install 
```

The following json example keeps the secret out of source code by reading it from an environment variable. Do not replace the library call with a hand-written cryptographic routine.
```json
{
  "allow_synced_credentials": true,
  "require_user_verification": true,
  "minimum_credentials_per_account": 2,
  "privileged_roles": {
    "allow_synced_credentials": false,
    "require_hardware_backed": true
  }
}
```

The policy allows synced passkeys for normal users but restricts privileged roles to hardware-backed credentials. User verification is required in both cases.
Code validation status: NOT_TESTED in this vault. Any output described here is illustrative and was not captured from an executed run.
Execution: set the environment variable in the shell, save the file as passkey_policy.json, and run it with the interpreter. Store as a lab policy document and validate it with a JSON linter. It is declarative, not executable.
Expected output format: No program output. This is a policy document.
Error handling: Invalid JSON causes a parser error in a linter. Fix syntax before applying the policy.
Security considerations: Do not place user identifiers or secrets in policy documents.
Limitations: Enforcement must be implemented in the relying party registration and authentication logic.
Testing: Validate the file with a JSON parser and confirm that the privileged override is present.
Validate in stages. First check that the code parses. Second check a known-good synthetic input. Third check a wrong input and confirm denial. Fourth check malformed input and confirm a clean error rather than a stack trace. Enforcement must be implemented in the relying party registration and authentication logic. Record what you ran and what you observed. Do not describe output as captured unless you actually ran the commands in the target environment.
## 7. Design choices and comparisons

No authentication mechanism is free. The table compares the options that a designer usually considers when working on passkeys.
| Option | Strength | Cost or limitation |
| --- | --- | --- |
| Hardware security key | Strong device binding | Loss and distribution burden |
| Synced passkey | Convenient across devices | Trust in platform sync |
| SMS code | No key management | Weak against interception and phishing |
| Password manager entry | Reuses existing habit | Still a reusable secret |

Passkeys are a practical compromise between the strength of hardware keys and the convenience users expect.
Choose the option that matches the threat model and the value of the protected asset. A low-value internal tool and a public banking service do not need the same assurance. Document the choice so that a future reviewer can understand why it was made.
Old and new mechanisms often coexist during migration. A dual-read period lets a verifier accept both formats while new records use the preferred one. Passkeys are a practical compromise between the strength of hardware keys and the convenience users expect. End the dual-read period on a dated plan, because a permanent fallback becomes the weakest path an attacker will choose.
## 8. Advanced topics and large-scale operation

Hybrid transports use a phone as a roaming authenticator over a local proximity channel, with origin binding preserved.
The backup state flag may change after registration, so relying parties should not treat it as permanent.
Enterprise attestation can help an organisation verify that a credential is stored on an approved device.
Cross-device flows need careful account matching to avoid linking the wrong accounts.
At large scale, the hard part is consistency. Many services must make the same decision with the same version of the policy and the same view of revoked or enrolled state. Teams solve this with shared libraries, central policy services, and versioned configuration. Each approach adds a dependency, so the dependency itself becomes part of the trust boundary and must be monitored.
Operational ownership is part of the design. Assign an owner to every policy, every registry, and every automation identity that participates in passkeys. Record how a change is reviewed, how a rollback is performed, and how you will know that a rollout behaved as expected. Hybrid transports use a phone as a roaming authenticator over a local proximity channel, with origin binding preserved.
## 9. Failure modes and recovery

When passkeys fails, the impact is rarely limited to one login screen. A user who loses the platform account can lose every synced passkey at once, so recovery design is critical.
Recover in a deliberate order. First stop accepting the affected proof. Second, identify every decision that used it inside the exposure window. Third, revoke the affected credential or session and require re-enrollment where needed. Fourth, record the timeline in an incident ticket. Finally, change the control that allowed the failure, then test the change in the lab before returning to normal operation.
A failure is also a source of learning. Keep counters for rejected proofs, expired challenges, and verifier errors. A sudden change in any of these counters is often the earliest sign of an attack or a misconfiguration.
Connect this note to incident response before an incident happens. Decide who can stop accepting the affected proof, who can revoke credentials, and how you will identify decisions made inside the exposure window. A user who loses the platform account can lose every synced passkey at once, so recovery design is critical. Rehearse the sequence with synthetic data so that the real response is calm and repeatable.
## 10. Common mistakes and verification checklist

- Treating a passkey as a password stored in the cloud.
- Allowing synced credentials for privileged roles without a policy reason.
- Providing only one recovery path that depends on the same platform account.
- Treating a successful decode of a token or certificate as a successful validation. Decoding only reads data, it does not prove trust.
- Reusing one secret across several systems. A single leak then affects every system that shares the secret.
- Assuming transport encryption removes the need for application-level checks. Encryption protects data in transit, not a decision made by the application.

Before you accept a design, ask the following questions in order. Each question should have a documented answer.
- Which exact evidence does the verifier check, and which fields does it ignore?
- Where is the freshness value created, stored, and expired?
- What happens when a required check fails or a dependency is unavailable?
- Can a proof captured from one session be used in another session?
- Does the audit record contain enough detail to reconstruct the decision without storing a secret?
Review cadence should match the rate of change in the surrounding system. Revisit this checklist after a library upgrade, a policy change, a new login interface, or any incident involving passkeys. Keep the review short and recorded. A checklist that nobody uses is worse than no checklist, because it creates the impression of control without the substance.
## 11. Monitoring and useful signals

Authentication telemetry is a detection control. The following signals are worth recording for passkeys.
- Accounts with fewer than two credentials.
- Registration events by backup eligibility.
- Recovery events and their success rate.
- Assertion failures from unknown credential identifiers.

Log structured events with a timestamp, a synthetic subject identifier, a result, a reason code, and a verifier identifier. Never log the secret itself. Correlate events by session or request identifier so that an analyst can follow one attempt from the first claim to the final decision.
Tune alerts before you enable them. Run each rule against a week of synthetic or historical lab events, measure how often it fires, and adjust the threshold so that an analyst can act on every alert. Accounts with fewer than two credentials. is a useful starting signal, but it should be combined with context rather than used alone.
## 10. Relationship to other IAM topics

Authentication does not stand alone. The following notes in this domain explain neighbouring ideas in more detail.
- [[22-Passwordless-Authentication]] — introduces the passwordless model
- [[25-CTAP-and-Authenticators]] — explains roaming authenticators
- [[28-WebAuthn-Authentication-Ceremony]] — details assertion validation

For material outside this domain, consult the Web Security notes on transport protections and the Cryptography notes on hashing and signatures. Those notes explain the primitives that this note uses but does not reimplement.
Suggested study sequence. Start with the fundamentals note in this category, then read the note on factors, and then follow the chain into the mechanism described here. After that, read the related note listed first above and work through any matching lab. The key idea to carry forward is this: A passkey is a FIDO2 credential that can be synchronised across devices. It keeps the private key out of the service while making passwordless login convenient. Return to the security analysis at the end, because it reads differently once you have seen the mechanism running.
Keep a small comparison table of your own as you study. Write one row for each mechanism you meet and record what evidence it uses, what it stores, what it sends over the network, and what happens when it fails. Passkeys are a practical compromise between the strength of hardware keys and the convenience users expect. Over time that table becomes a personal reference that is faster to consult than any single note.
Final check. Explain Passkeys to an imaginary beginner in four sentences: what problem it solves, what evidence it checks, where the trust boundary lies, and what remains risky afterwards. If you cannot do that yet, reread sections one, three, and five. Those three sections carry most of the reasoning that the rest of the note applies.
## References

- [Passkeys](https://fidoalliance.org/passkeys/) — FIDO Alliance. Accessed 2026-11-27.

- [FIDO2 specifications](https://fidoalliance.org/specifications/) — FIDO Alliance. Accessed 2026-11-27.

- [WebAuthn Level 3](https://www.w3.org/TR/webauthn-3/) — W3C. 25 August 2026. Accessed 2026-11-27.

- [Credential Management API](https://developer.mozilla.org/en-US/docs/Web/API/Credential_Management_API) — MDN. Accessed 2026-11-27.

- [CISA guidance on MFA](https://www.cisa.gov/resources-tools/resources/multi-factor-authentication) — CISA. Accessed 2026-11-27.
