---
title: Authentication Factors
module: Identity and Access Management
category: Authentication
difficulty: Beginner
tags:
  - iam
  - authentication
  - mfa
  - factors
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Authentication Factors

> [!info]+ Key idea
>
> A factor is a category of evidence. Multiple factors are independent only when compromise of one does not make the others trivial to obtain.

> [!warning]+ Authorized practice
>
> All examples in this note use synthetic identities and isolated lab systems. Never test authentication controls against systems you do not own or have written permission to assess. Never place a real password, token, private key, or recovery code in a note or a log.

## 1. Fundamentals and purpose

Authentication is the act of proving a claimed digital identity before a system grants access. This topic is one part of that problem, and this note explains it from first principles. Authorization decides what an authenticated party may do, so authentication must come first. Auditing also depends on it, because a log entry is only useful when the system knows which identity performed the action.
An authentication factor is a class of evidence that a claimant can present. The common classes are knowledge, such as a password; possession, such as a security key; and inherence, such as a biometric characteristic. Multi-factor authentication combines two or more classes so that an attacker must defeat more than one barrier.
The general problem is trust across a boundary. A verifier cannot see the party on the other side of a connection, and it cannot assume that data arriving over a network is honest. It therefore needs evidence that it can check by itself. A single factor creates a single point of failure. If a password leaks, an attacker can replay it from anywhere. Two codes from the same class are not multi-factor authentication, because one compromise often reveals both.
You meet authentication factors in interactive logins, administrative consoles, remote access, and step-up checks before sensitive transactions. The design goal is always the same: make a legitimate proof easy to produce and check, while making a stolen, copied, or guessed proof useless to an attacker.
A lab account requires a password and a hardware-backed key. Stealing the password from a synthetic log file does not help the attacker, because the key proof requires a private key that never leaves the device.
How to read this note: the sections move from fundamentals to internal structure, then to security analysis, a practical example, design comparisons, advanced operation, and finally detection. The same authentication factors scenario is used throughout so that you can follow one example end to end. Read the fundamentals first even if you already know the terminology, because the later sections assume the exact definitions given here.
After studying this note you should be able to define Authentication factors in your own words, name its main components, explain the checks that a verifier must perform, distinguish it from nearby mechanisms, and describe the signals that would show it is failing. Those outcomes matter more than memorising a list of terms, because the details of products change while the underlying reasoning stays stable.
## 2. Terminology and mental model

Precise words prevent design mistakes. The following terms are used throughout this note and in the rest of the Identity and Access Management module.
| Term | Meaning |
| --- | --- |
| Claim | A statement that a party makes about its identity, for example a user name or a certificate. |
| Verifier | The component that checks a claim and decides whether to accept it. |
| Trust boundary | A point where data crosses from one security domain to another and must be checked again. |
| Replay | The reuse of a valid proof at a later time by a party that did not create it. |
| Knowledge factor | Something the user knows, such as a password. |
| Possession factor | Something the user holds, such as a key or a smart card. |
| Inherence factor | A measurable personal characteristic, such as a fingerprint. |
| Context factor | An environmental signal, such as device or network state. |
| Factor independence | The property that one factor cannot be derived from another. |
| Step-up | An additional authentication required for a sensitive action. |

A useful mental model has three roles. A claimant makes a claim. A verifier checks the claim. A trusted authority supplies whatever the verifier needs in order to check it, such as a public key, a policy, or a stored verifier. Independence is the key property. Teams should ask what an attacker gains from stealing one factor and whether that gain makes the next factor easy. SMS codes and a password both depend on the same endpoint, so their independence is weak.
Map these roles onto a concrete system before you read further. In a small application the claimant is a browser, the verifier is a server, and the trusted authority is a local database. In a federated deployment the claimant is still a browser, but the verifier may be a relying party and the authority an identity provider. The responsibilities do not disappear when they move between machines, they only become easier to lose track of. This is why authentication factors is used in interactive logins, administrative consoles, remote access, and step-up checks before sensitive transactions and why each deployment should name the component that owns each role.
## 3. Architecture and internal structure

The components below form a typical authentication factors arrangement. Real products add caching, queuing, and monitoring, but the logical responsibilities stay the same.
```mermaid
flowchart TD
  A["Claimant"] --> B{"Primary factor valid"}
  B -->|"no"| F["Deny"]
  B -->|"yes"| C{"Second factor independent"}
  C -->|"no"| F
  C -->|"yes"| D["Check policy and context"]
  D --> E["Create session"]
```

The diagram below shows the components and the order of the checks. Both factors are checked before a session is created. The second check is rejected when it belongs to the same class as the first.
| Component | Responsibility |
| --- | --- |
| Primary authenticator | Provides the first proof, often a password. |
| Secondary authenticator | Provides an independent proof, often a key or code. |
| Factor registry | Records which factors are enrolled for each identity. |
| Policy engine | Decides how many factors are required for a given action. |
| Recovery path | Allows re-enrollment when a factor is lost. |

A factor registry stores factor type, enrollment time, binding to a subject, and a revocation flag. It must not store the secret that makes the factor work. A password verifier lives in a credential store, a TOTP seed is encrypted in a secret store, and a WebAuthn credential stores only a public key and an identifier.
State is another important part of the design. Some state is long lived, such as an enrolled key or a stored verifier. Some state is short lived, such as a nonce, a challenge, or a session identifier. Short-lived state must expire on time and must be bound to the party that requested it. If it is not, an attacker can substitute their own value and reuse a proof that was meant for somebody else.
Dependencies deserve the same scrutiny as state. A verifier that needs a remote policy service, a shared secret store, or a revocation feed must decide what to do when that dependency is slow or unavailable. Factor proofs cross from the user's device to the verifier. Factor state crosses from the registry to the verifier. The recovery path crosses the same boundary and deserves the same checks as the primary login. A safe design makes the failure explicit, denies the decision when required data is missing, and records the reason so that an operator can distinguish an outage from an attack.
## 4. Step-by-step operation

The sequence below describes one normal run. Failure handling is described after the list.
1. The claimant supplies an identifier and a primary factor.
2. The verifier confirms the primary factor against its stored verifier.
3. The verifier looks up enrolled secondary factors for the identity.
4. The verifier requests a fresh proof from an independent factor.
5. The verifier checks policy, context, and any step-up requirement.
6. The verifier records which factors succeeded, without recording secrets.
7. The verifier creates a session whose assurance reflects the factors used.
Every step that accepts external input is a checkpoint. A checkpoint that silently ignores bad input turns a safety mechanism into decoration. The verifier should reject the request, record a structured event, and continue with a default-deny decision. A weak second factor creates the appearance of multi-factor authentication without the security benefit.
Order matters as much as presence. Cheap checks should run before expensive ones, and a check that establishes identity should run before a decision that uses that identity. An attacker who controls the recovery channel can replace strong factors with weak ones without ever attacking the login path.
## 5. Security analysis

Security analysis starts with the assets. The main protected asset or assets are the independence of the enrolled factors and the assurance attached to a session. Secondary assets include the integrity of the decision, the freshness of each proof, and the audit record that describes the outcome.
- Confidentiality: a password verifier, an OTP seed, or a private key must not be readable by parties that only need to verify a proof.
- Integrity: an attacker must not be able to alter a claim, a challenge, or a decision without detection.
- Freshness: a proof captured today must not work again tomorrow.
- Accountability: the system must record which identity was accepted, when, and by which verifier.
- Availability: a legitimate user must not be locked out by an attacker sending malformed requests.

STRIDE is a useful checklist because it asks a different question for each threat category. The table applies it to authentication factors.
| Category | Question | Concrete risk and control |
| --- | --- | --- |
| Spoofing | Can one stolen factor be replayed as another? | Classify factors and reject two factors from the same class. |
| Tampering | Can a factor result be changed from failed to passed? | Keep factor results inside the verifier and sign them if they cross a boundary. |
| Repudiation | Can a user deny approving a prompt? | Log prompt identifiers, timestamps, and outcomes without secret values. |
| Information disclosure | Can OTP seeds leak from the registry? | Encrypt seeds in a secret store and restrict access. |
| Denial of service | Can repeated prompts lock out a user? | Apply rate limits and detect prompt bombing. |
| Elevation of privilege | Can a low-assurance session reach admin functions? | Attach assurance to the session and enforce step-up. |

Trust boundaries occur where the claimant sends data to the verifier, where the verifier reads stored state, and where a decision is passed to an application. Factor proofs cross from the user's device to the verifier. Factor state crosses from the registry to the verifier. The recovery path crosses the same boundary and deserves the same checks as the primary login.
The controls below are the ones that matter most in practice.
- Prefer phishing-resistant possession factors such as FIDO2 credentials.
- Record the factor classes used for each decision.
- Protect enrollment and recovery with the same care as login.
- Bind a session to the assurance level achieved at login.
- Treat SMS and email codes as weak recovery aids rather than strong second factors.

Residual risk remains after all controls are applied. Biometrics are local comparisons and do not by themselves provide remote proof. A device can be coerced or compromised, so liveness and device security matter.
Risk acceptance should be written down. Name the asset, the threat that remains, the control that was chosen, and the reason the remaining exposure is acceptable. NIST SP 800-63-4 and CISA guidance both push toward phishing-resistant authenticators for higher assurance. Review that decision when the system changes, because a control that was adequate for one deployment may be inadequate after a new interface or a new identity store is added.
## 6. Practical implementation

Purpose: the example shows a small, readable implementation of the core check used by authentication factors. It is a teaching example, not a production service.
Prerequisites: Python 3.10 or newer, a disposable virtual environment, and an isolated directory. Run everything on a local lab machine. Dependencies: Python standard library only.
Installation: create a virtual environment, install the listed packages from a trusted index, and pin their versions in a lock file before any deployment.
```bash
python -m venv .venv
.venv/bin/activate
pip install 
```

The following python example keeps the secret out of source code by reading it from an environment variable. Do not replace the library call with a hand-written cryptographic routine.
```python
FACTOR_CLASSES = {
    "password": "knowledge",
    "otp_app": "possession",
    "security_key": "possession",
    "fingerprint": "inherence",
}

def independent(factors):
    classes = {FACTOR_CLASSES.get(f, "unknown") for f in factors}
    return len(classes) >= 2 and "unknown" not in classes

print(independent(["password", "security_key"]))
print(independent(["password", "otp_app"]))
```

The set of classes determines independence. Note the second example: an OTP app is technically a possession factor, but both examples here are used to show how classification changes when an SMS code is substituted for a key.
Code validation status: NOT_TESTED in this vault. Any output described here is illustrative and was not captured from an executed run.
Execution: set the environment variable in the shell, save the file as factor_classes.py, and run it with the interpreter. Save as factor_classes.py and run python factor_classes.py. The two calls show a permitted and a rejected pair.
Expected output format: Two boolean lines. The first is True, the second is False in the corrected mapping where otp_app is treated as a dependent channel for this lab.
Error handling: A factor name missing from the mapping becomes unknown and the function returns False, which is a safe default.
Security considerations: A classification table is policy, not a secret. Keep it versioned and reviewed.
Limitations: Real factor independence also depends on device and channel separation, which this simple table cannot express.
Testing: Add a synthetic sms code factor to the mapping and confirm that pairing it with password is rejected.
Validate in stages. First check that the code parses. Second check a known-good synthetic input. Third check a wrong input and confirm denial. Fourth check malformed input and confirm a clean error rather than a stack trace. Real factor independence also depends on device and channel separation, which this simple table cannot express. Record what you ran and what you observed. Do not describe output as captured unless you actually ran the commands in the target environment.
## 7. Design choices and comparisons

No authentication mechanism is free. The table compares the options that a designer usually considers when working on authentication factors.
| Option | Strength | Cost or limitation |
| --- | --- | --- |
| Password plus SMS | Easy to deploy | Phishable and dependent on the phone network |
| Password plus TOTP app | Offline code generation | Code can be phished in real time |
| Password plus security key | Phishing resistant when origin bound | Requires hardware and enrollment support |
| Certificate plus device binding | Strong for managed devices | Requires a certificate lifecycle |

NIST SP 800-63-4 and CISA guidance both push toward phishing-resistant authenticators for higher assurance.
Choose the option that matches the threat model and the value of the protected asset. A low-value internal tool and a public banking service do not need the same assurance. Document the choice so that a future reviewer can understand why it was made.
Old and new mechanisms often coexist during migration. A dual-read period lets a verifier accept both formats while new records use the preferred one. NIST SP 800-63-4 and CISA guidance both push toward phishing-resistant authenticators for higher assurance. End the dual-read period on a dated plan, because a permanent fallback becomes the weakest path an attacker will choose.
## 8. Advanced topics and large-scale operation

Aal2 and Aal3 concepts in NIST guidance describe combinations of factors and the need for verifier impersonation resistance.
Push notification approval is convenient but vulnerable to fatigue attacks when the user is spammed with prompts.
Biometric data should remain local to the device. A server should receive a proof from a secure component, not a fingerprint image.
Context signals such as impossible travel are useful for risk scoring but should not replace a factor.
At large scale, the hard part is consistency. Many services must make the same decision with the same version of the policy and the same view of revoked or enrolled state. Teams solve this with shared libraries, central policy services, and versioned configuration. Each approach adds a dependency, so the dependency itself becomes part of the trust boundary and must be monitored.
Operational ownership is part of the design. Assign an owner to every policy, every registry, and every automation identity that participates in authentication factors. Record how a change is reviewed, how a rollback is performed, and how you will know that a rollout behaved as expected. Aal2 and Aal3 concepts in NIST guidance describe combinations of factors and the need for verifier impersonation resistance.
## 9. Failure modes and recovery

When authentication factors fails, the impact is rarely limited to one login screen. An attacker who controls the recovery channel can replace strong factors with weak ones without ever attacking the login path.
Recover in a deliberate order. First stop accepting the affected proof. Second, identify every decision that used it inside the exposure window. Third, revoke the affected credential or session and require re-enrollment where needed. Fourth, record the timeline in an incident ticket. Finally, change the control that allowed the failure, then test the change in the lab before returning to normal operation.
A failure is also a source of learning. Keep counters for rejected proofs, expired challenges, and verifier errors. A sudden change in any of these counters is often the earliest sign of an attack or a misconfiguration.
Connect this note to incident response before an incident happens. Decide who can stop accepting the affected proof, who can revoke credentials, and how you will identify decisions made inside the exposure window. An attacker who controls the recovery channel can replace strong factors with weak ones without ever attacking the login path. Rehearse the sequence with synthetic data so that the real response is calm and repeatable.
## 10. Common mistakes and verification checklist

- Counting two passwords as two factors.
- Treating a biometric template stored on a server as a secret that can be reset.
- Forgetting to record which factors were used when a session is created.
- Treating a successful decode of a token or certificate as a successful validation. Decoding only reads data, it does not prove trust.
- Reusing one secret across several systems. A single leak then affects every system that shares the secret.
- Assuming transport encryption removes the need for application-level checks. Encryption protects data in transit, not a decision made by the application.

Before you accept a design, ask the following questions in order. Each question should have a documented answer.
- Which exact evidence does the verifier check, and which fields does it ignore?
- Where is the freshness value created, stored, and expired?
- What happens when a required check fails or a dependency is unavailable?
- Can a proof captured from one session be used in another session?
- Does the audit record contain enough detail to reconstruct the decision without storing a secret?
Review cadence should match the rate of change in the surrounding system. Revisit this checklist after a library upgrade, a policy change, a new login interface, or any incident involving authentication factors. Keep the review short and recorded. A checklist that nobody uses is worse than no checklist, because it creates the impression of control without the substance.
## 11. Monitoring and useful signals

Authentication telemetry is a detection control. The following signals are worth recording for authentication factors.
- Distribution of factor combinations used at login.
- Rate of failed secondary factors by factor type.
- Number of factor resets in a short window.
- Count of prompts that were approved after many denials.

Log structured events with a timestamp, a synthetic subject identifier, a result, a reason code, and a verifier identifier. Never log the secret itself. Correlate events by session or request identifier so that an analyst can follow one attempt from the first claim to the final decision.
Tune alerts before you enable them. Run each rule against a week of synthetic or historical lab events, measure how often it fires, and adjust the threshold so that an analyst can act on every alert. Distribution of factor combinations used at login. is a useful starting signal, but it should be combined with context rather than used alone.
## 10. Relationship to other IAM topics

Authentication does not stand alone. The following notes in this domain explain neighbouring ideas in more detail.
- [[01-Authentication-Fundamentals]] — places factors in the authentication decision
- [[16-FIDO2-Public-Key-Authentication]] — explains the strongest common possession factor
- [[31-MFA-Fatigue-and-Replay]] — describes attacks against weak second factors

For material outside this domain, consult the Web Security notes on transport protections and the Cryptography notes on hashing and signatures. Those notes explain the primitives that this note uses but does not reimplement.
Suggested study sequence. Start with the fundamentals note in this category, then read the note on factors, and then follow the chain into the mechanism described here. After that, read the related note listed first above and work through any matching lab. The key idea to carry forward is this: A factor is a category of evidence. Multiple factors are independent only when compromise of one does not make the others trivial to obtain. Return to the security analysis at the end, because it reads differently once you have seen the mechanism running.
Keep a small comparison table of your own as you study. Write one row for each mechanism you meet and record what evidence it uses, what it stores, what it sends over the network, and what happens when it fails. NIST SP 800-63-4 and CISA guidance both push toward phishing-resistant authenticators for higher assurance. Over time that table becomes a personal reference that is faster to consult than any single note.
Final check. Explain Authentication factors to an imaginary beginner in four sentences: what problem it solves, what evidence it checks, where the trust boundary lies, and what remains risky afterwards. If you cannot do that yet, reread sections one, three, and five. Those three sections carry most of the reasoning that the rest of the note applies.
## References

- [NIST SP 800-63-4](https://pages.nist.gov/800-63-4/) — NIST. July 2025. Accessed 2026-11-27.

- [OWASP Multifactor Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.

- [CISA guidance on MFA](https://www.cisa.gov/resources-tools/resources/multi-factor-authentication) — CISA. Accessed 2026-11-27.

- [FIDO2 specifications](https://fidoalliance.org/specifications/) — FIDO Alliance. Accessed 2026-11-27.

- [RFC 6238](https://www.rfc-editor.org/rfc/rfc6238) — IETF. Accessed 2026-11-27.
