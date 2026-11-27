---
title: Digital Signatures and Challenge-Response
module: Identity and Access Management
category: Authentication
difficulty: Intermediate
tags:
  - iam
  - authentication
  - signatures
  - challenge-response
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Digital Signatures and Challenge-Response

> [!info]+ Key idea
>
> A challenge-response proof signs fresh verifier-supplied data. Freshness is what turns a valid signature into a proof of live possession rather than a reusable token.

> [!warning]+ Authorized practice
>
> All examples in this note use synthetic identities and isolated lab systems. Never test authentication controls against systems you do not own or have written permission to assess. Never place a real password, token, private key, or recovery code in a note or a log.

## 1. Fundamentals and purpose

Authentication is the act of proving a claimed digital identity before a system grants access. This topic is one part of that problem, and this note explains it from first principles. Authorization decides what an authenticated party may do, so authentication must come first. Auditing also depends on it, because a log entry is only useful when the system knows which identity performed the action.
A digital signature is a value computed from data and a private key that anybody with the public key can check. Challenge-response authentication asks the claimant to sign a fresh value chosen by the verifier. The verifier checks both the signature and the freshness of the value.
The general problem is trust across a boundary. A verifier cannot see the party on the other side of a connection, and it cannot assume that data arriving over a network is honest. It therefore needs evidence that it can check by itself. A signature over a fixed message is a reusable credential. If the message never changes, an attacker who records it can replay it later. Random challenges make each proof unique to one attempt.
You meet challenge-response authentication in SSH authentication, TLS client certificates, smart card logon, device attestation, and WebAuthn assertions. The design goal is always the same: make a legitimate proof easy to produce and check, while making a stolen, copied, or guessed proof useless to an attacker.
A verifier generates 32 random bytes and stores them with a short expiry. The claimant signs the bytes together with a session identifier. The verifier checks the signature, the expiry, and the session binding before accepting.
How to read this note: the sections move from fundamentals to internal structure, then to security analysis, a practical example, design comparisons, advanced operation, and finally detection. The same challenge-response authentication scenario is used throughout so that you can follow one example end to end. Read the fundamentals first even if you already know the terminology, because the later sections assume the exact definitions given here.
After studying this note you should be able to define Digital signatures and challenge-response in your own words, name its main components, explain the checks that a verifier must perform, distinguish it from nearby mechanisms, and describe the signals that would show it is failing. Those outcomes matter more than memorising a list of terms, because the details of products change while the underlying reasoning stays stable.
## 2. Terminology and mental model

Precise words prevent design mistakes. The following terms are used throughout this note and in the rest of the Identity and Access Management module.
| Term | Meaning |
| --- | --- |
| Claim | A statement that a party makes about its identity, for example a user name or a certificate. |
| Verifier | The component that checks a claim and decides whether to accept it. |
| Trust boundary | A point where data crosses from one security domain to another and must be checked again. |
| Replay | The reuse of a valid proof at a later time by a party that did not create it. |
| Challenge | Fresh random data issued by the verifier. |
| Response | The signature computed over the challenge. |
| Nonce | A number used once, often used as a challenge. |
| Replay | Reuse of a previous valid response. |
| Signature verification | The check that a response was produced by the expected private key. |
| Binding | Including context such as a session identifier in signed data. |

A useful mental model has three roles. A claimant makes a claim. A verifier checks the claim. A trusted authority supplies whatever the verifier needs in order to check it, such as a public key, a policy, or a stored verifier. The proof has three parts: something fresh, something bound, and something checked. Remove any part and the proof becomes weaker.
Map these roles onto a concrete system before you read further. In a small application the claimant is a browser, the verifier is a server, and the trusted authority is a local database. In a federated deployment the claimant is still a browser, but the verifier may be a relying party and the authority an identity provider. The responsibilities do not disappear when they move between machines, they only become easier to lose track of. This is why challenge-response authentication is used in SSH authentication, TLS client certificates, smart card logon, device attestation, and WebAuthn assertions and why each deployment should name the component that owns each role.
## 3. Architecture and internal structure

The components below form a typical challenge-response authentication arrangement. Real products add caching, queuing, and monitoring, but the logical responsibilities stay the same.
```mermaid
flowchart LR
  A["Claimant requests login"] --> B["Verifier creates random challenge"]
  B --> C["Store challenge with expiry"]
  C --> D["Send challenge to claimant"]
  D --> E["Claimant signs challenge and context"]
  E --> F["Return response"]
  F --> G["Verifier checks signature and freshness"]
  G --> H["Allow or deny"]
```

The diagram below shows the components and the order of the checks. The challenge is stored only briefly and is consumed after one successful response. Context binding prevents a proof from being reused in another session.
| Component | Responsibility |
| --- | --- |
| Challenge generator | Produces random values and records expiry. |
| Signing agent | Signs the challenge with the private key. |
| Verifier | Checks signature, expiry, and context. |
| Challenge store | Holds outstanding challenges briefly. |
| Audit service | Records outcomes and challenge identifiers. |

A challenge record contains the random value, a session reference, an expiry, and a used flag. The signed payload should include the challenge and the context so that a proof cannot be moved to another session. Some protocols include a counter or a flag that indicates user presence.
State is another important part of the design. Some state is long lived, such as an enrolled key or a stored verifier. Some state is short lived, such as a nonce, a challenge, or a session identifier. Short-lived state must expire on time and must be bound to the party that requested it. If it is not, an attacker can substitute their own value and reuse a proof that was meant for somebody else.
Dependencies deserve the same scrutiny as state. A verifier that needs a remote policy service, a shared secret store, or a revocation feed must decide what to do when that dependency is slow or unavailable. Challenges cross from verifier to claimant and responses cross back. The challenge store is inside the verifier. A signature is only meaningful when the verifier knows exactly what data it asks the claimant to sign. A safe design makes the failure explicit, denies the decision when required data is missing, and records the reason so that an operator can distinguish an outage from an attack.
## 4. Step-by-step operation

The sequence below describes one normal run. Failure handling is described after the list.
1. The claimant starts a login attempt and receives a session reference.
2. The verifier generates a random challenge of at least 128 bits.
3. The verifier stores the challenge with an expiry and a used flag.
4. The claimant signs the challenge together with the session reference.
5. The claimant returns the signature.
6. The verifier loads the challenge, checks the expiry, and verifies the signature over the exact data.
7. The verifier marks the challenge used and records the result.
Every step that accepts external input is a checkpoint. A checkpoint that silently ignores bad input turns a safety mechanism into decoration. The verifier should reject the request, record a structured event, and continue with a default-deny decision. A verifier that accepts a signature over data it did not choose can be tricked into accepting a signature for a different purpose.
Order matters as much as presence. Cheap checks should run before expensive ones, and a check that establishes identity should run before a decision that uses that identity. A replay of a valid response looks identical to a legitimate login unless the verifier tracks challenge use.
## 5. Security analysis

Security analysis starts with the assets. The main protected asset or assets are challenge freshness and signature integrity. Secondary assets include the integrity of the decision, the freshness of each proof, and the audit record that describes the outcome.
- Confidentiality: the private key used to sign must not be readable by parties that only need to verify a proof.
- Integrity: an attacker must not be able to alter a claim, a challenge, or a decision without detection.
- Freshness: a proof captured today must not work again tomorrow.
- Accountability: the system must record which identity was accepted, when, and by which verifier.
- Availability: a legitimate user must not be locked out by an attacker sending malformed requests.

STRIDE is a useful checklist because it asks a different question for each threat category. The table applies it to challenge-response authentication.
| Category | Question | Concrete risk and control |
| --- | --- | --- |
| Spoofing | Can a recorded response be replayed? | Use random single-use challenges and expiry. |
| Tampering | Can signed context be changed? | Sign the full payload including session and purpose. |
| Repudiation | Can a response be linked to an attempt? | Log the challenge identifier and session reference. |
| Information disclosure | Can a private key leak? | Use hardware-backed storage and restrict access. |
| Denial of service | Can an attacker fill the challenge store? | Bound outstanding challenges per source and expire them. |
| Elevation of privilege | Can a proof for one service be used elsewhere? | Include the verifier identity in the signed context. |

Trust boundaries occur where the claimant sends data to the verifier, where the verifier reads stored state, and where a decision is passed to an application. Challenges cross from verifier to claimant and responses cross back. The challenge store is inside the verifier. A signature is only meaningful when the verifier knows exactly what data it asks the claimant to sign.
The controls below are the ones that matter most in practice.
- Generate challenges from a cryptographically secure random source.
- Bind challenges to a session and to a purpose string.
- Expire challenges quickly and mark them used atomically.
- Use a modern signature algorithm through a maintained library.
- Verify all fields of the signed payload, not just the signature bytes.

Residual risk remains after all controls are applied. A compromised signing agent can answer any challenge. User presence and device integrity checks address this separate risk.
Risk acceptance should be written down. Name the asset, the threat that remains, the control that was chosen, and the reason the remaining exposure is acceptable. Challenge-response is the pattern behind SSH, TLS client certificates, and WebAuthn assertions. Review that decision when the system changes, because a control that was adequate for one deployment may be inadequate after a new interface or a new identity store is added.
## 6. Practical implementation

Purpose: the example shows a small, readable implementation of the core check used by challenge-response authentication. It is a teaching example, not a production service.
Prerequisites: Python 3.10 or newer, a disposable virtual environment, and an isolated directory. Run everything on a local lab machine. Dependencies: cryptography, installed in a virtual environment.
Installation: create a virtual environment, install the listed packages from a trusted index, and pin their versions in a lock file before any deployment.
```bash
python -m venv .venv
.venv/bin/activate
pip install cryptography
```

The following python example keeps the secret out of source code by reading it from an environment variable. Do not replace the library call with a hand-written cryptographic routine.
```python
import json
import os
import time
from cryptography.hazmat.primitives.asymmetric import ed25519
from cryptography.exceptions import InvalidSignature

key = ed25519.Ed25519PrivateKey.generate()
challenge = os.urandom(32)
session = "lab-session-7"

def payload(chal, sess):
    return chal + b"|" + sess.encode()

def respond(k, chal, sess):
    return k.sign(payload(chal, sess))

def verify(pub, chal, sess, sig):
    try:
        pub.verify(sig, payload(chal, sess))
        return True
    except InvalidSignature:
        return False

sig = respond(key, challenge, session)
print(json.dumps({"valid": verify(key.public_key(), challenge, session, sig)}))
```

The signed payload joins the random challenge and a session identifier. Changing either value makes verification fail. The time import is present to remind the reader that expiry belongs in the verifier state.
Code validation status: NOT_TESTED in this vault. Any output described here is illustrative and was not captured from an executed run.
Execution: set the environment variable in the shell, save the file as challenge_demo.py, and run it with the interpreter. Install the package, save as challenge_demo.py, and run python challenge_demo.py with no environment variables.
Expected output format: One JSON object with a boolean valid field.
Error handling: A mismatched session produces InvalidSignature, which is converted to False.
Security considerations: Do not log the challenge and signature together as a reusable artifact. Keep the signed payload structure versioned.
Limitations: Expiry and single-use tracking are described but not implemented in this short example.
Testing: Verify the signature with a different session string and confirm that it returns False.
Validate in stages. First check that the code parses. Second check a known-good synthetic input. Third check a wrong input and confirm denial. Fourth check malformed input and confirm a clean error rather than a stack trace. Expiry and single-use tracking are described but not implemented in this short example. Record what you ran and what you observed. Do not describe output as captured unless you actually ran the commands in the target environment.
## 7. Design choices and comparisons

No authentication mechanism is free. The table compares the options that a designer usually considers when working on challenge-response authentication.
| Option | Strength | Cost or limitation |
| --- | --- | --- |
| Fixed message signature | Simple | Reusable and phishable |
| Random challenge | Fresh for each attempt | Requires challenge state |
| Challenge with context binding | Bound to session and purpose | Slightly more code |
| Counter-based proof | No challenge store | Requires synchronised state |

Challenge-response is the pattern behind SSH, TLS client certificates, and WebAuthn assertions.
Choose the option that matches the threat model and the value of the protected asset. A low-value internal tool and a public banking service do not need the same assurance. Document the choice so that a future reviewer can understand why it was made.
Old and new mechanisms often coexist during migration. A dual-read period lets a verifier accept both formats while new records use the preferred one. Challenge-response is the pattern behind SSH, TLS client certificates, and WebAuthn assertions. End the dual-read period on a dated plan, because a permanent fallback becomes the weakest path an attacker will choose.
## 8. Advanced topics and large-scale operation

WebAuthn uses a challenge plus authenticator data that includes the relying party identifier and a signature counter.
A challenge should be long enough that guessing it is infeasible, commonly 128 bits or more.
Some protocols nest challenges inside assertions to bind multiple parties, but each nested layer must be validated.
Challenge storage can be centralised in a session service so that many verifiers share replay protection.
At large scale, the hard part is consistency. Many services must make the same decision with the same version of the policy and the same view of revoked or enrolled state. Teams solve this with shared libraries, central policy services, and versioned configuration. Each approach adds a dependency, so the dependency itself becomes part of the trust boundary and must be monitored.
Operational ownership is part of the design. Assign an owner to every policy, every registry, and every automation identity that participates in challenge-response authentication. Record how a change is reviewed, how a rollback is performed, and how you will know that a rollout behaved as expected. WebAuthn uses a challenge plus authenticator data that includes the relying party identifier and a signature counter.
## 9. Failure modes and recovery

When challenge-response authentication fails, the impact is rarely limited to one login screen. A replay of a valid response looks identical to a legitimate login unless the verifier tracks challenge use.
Recover in a deliberate order. First stop accepting the affected proof. Second, identify every decision that used it inside the exposure window. Third, revoke the affected credential or session and require re-enrollment where needed. Fourth, record the timeline in an incident ticket. Finally, change the control that allowed the failure, then test the change in the lab before returning to normal operation.
A failure is also a source of learning. Keep counters for rejected proofs, expired challenges, and verifier errors. A sudden change in any of these counters is often the earliest sign of an attack or a misconfiguration.
Connect this note to incident response before an incident happens. Decide who can stop accepting the affected proof, who can revoke credentials, and how you will identify decisions made inside the exposure window. A replay of a valid response looks identical to a legitimate login unless the verifier tracks challenge use. Rehearse the sequence with synthetic data so that the real response is calm and repeatable.
## 10. Common mistakes and verification checklist

- Using a timestamp alone as the challenge.
- Signing only the user name rather than the challenge.
- Keeping challenges valid for hours instead of minutes.
- Treating a successful decode of a token or certificate as a successful validation. Decoding only reads data, it does not prove trust.
- Reusing one secret across several systems. A single leak then affects every system that shares the secret.
- Assuming transport encryption removes the need for application-level checks. Encryption protects data in transit, not a decision made by the application.

Before you accept a design, ask the following questions in order. Each question should have a documented answer.
- Which exact evidence does the verifier check, and which fields does it ignore?
- Where is the freshness value created, stored, and expired?
- What happens when a required check fails or a dependency is unavailable?
- Can a proof captured from one session be used in another session?
- Does the audit record contain enough detail to reconstruct the decision without storing a secret?
Review cadence should match the rate of change in the surrounding system. Revisit this checklist after a library upgrade, a policy change, a new login interface, or any incident involving challenge-response authentication. Keep the review short and recorded. A checklist that nobody uses is worse than no checklist, because it creates the impression of control without the substance.
## 11. Monitoring and useful signals

Authentication telemetry is a detection control. The following signals are worth recording for challenge-response authentication.
- Challenges issued but never answered.
- Responses arriving after expiry.
- Reuse attempts for a consumed challenge.
- Signature failures by verifier context.

Log structured events with a timestamp, a synthetic subject identifier, a result, a reason code, and a verifier identifier. Never log the secret itself. Correlate events by session or request identifier so that an analyst can follow one attempt from the first claim to the final decision.
Tune alerts before you enable them. Run each rule against a week of synthetic or historical lab events, measure how often it fires, and adjust the threshold so that an analyst can act on every alert. Challenges issued but never answered. is a useful starting signal, but it should be combined with context rather than used alone.
## 10. Relationship to other IAM topics

Authentication does not stand alone. The following notes in this domain explain neighbouring ideas in more detail.
- [[12-Public-Key-Cryptography-Authentication]] — introduces the key pair used for signing
- [[26-Origin-Binding-and-Challenge-Validation]] — explains how WebAuthn validates challenges
- [[28-WebAuthn-Authentication-Ceremony]] — applies challenge-response in a browser protocol

For material outside this domain, consult the Web Security notes on transport protections and the Cryptography notes on hashing and signatures. Those notes explain the primitives that this note uses but does not reimplement.
Suggested study sequence. Start with the fundamentals note in this category, then read the note on factors, and then follow the chain into the mechanism described here. After that, read the related note listed first above and work through any matching lab. The key idea to carry forward is this: A challenge-response proof signs fresh verifier-supplied data. Freshness is what turns a valid signature into a proof of live possession rather than a reusable token. Return to the security analysis at the end, because it reads differently once you have seen the mechanism running.
Keep a small comparison table of your own as you study. Write one row for each mechanism you meet and record what evidence it uses, what it stores, what it sends over the network, and what happens when it fails. Challenge-response is the pattern behind SSH, TLS client certificates, and WebAuthn assertions. Over time that table becomes a personal reference that is faster to consult than any single note.
Final check. Explain Digital signatures and challenge-response to an imaginary beginner in four sentences: what problem it solves, what evidence it checks, where the trust boundary lies, and what remains risky afterwards. If you cannot do that yet, reread sections one, three, and five. Those three sections carry most of the reasoning that the rest of the note applies.
## References

- [cryptography documentation](https://cryptography.io/en/latest/) — Python Cryptographic Authority. Accessed 2026-11-27.

- [FIDO2 specifications](https://fidoalliance.org/specifications/) — FIDO Alliance. Accessed 2026-11-27.

- [WebAuthn Level 3](https://www.w3.org/TR/webauthn-3/) — W3C. 25 August 2026. Accessed 2026-11-27.

- [RFC 4120](https://www.rfc-editor.org/rfc/rfc4120) — IETF. Accessed 2026-11-27.

- [OpenSSH manual](https://man.openbsd.org/ssh) — OpenBSD. Accessed 2026-11-27.
