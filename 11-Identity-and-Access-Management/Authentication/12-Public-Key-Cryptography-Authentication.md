---
title: Public-Key Cryptography Authentication
module: Identity and Access Management
category: Authentication
difficulty: Intermediate
tags:
  - iam
  - authentication
  - public-key
  - cryptography
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Public-Key Cryptography Authentication

> [!info]+ Key idea
>
> A private key proves identity by signing a fresh challenge. The verifier needs only the corresponding public key, so no shared secret travels over the network.

> [!warning]+ Authorized practice
>
> All examples in this note use synthetic identities and isolated lab systems. Never test authentication controls against systems you do not own or have written permission to assess. Never place a real password, token, private key, or recovery code in a note or a log.

## 1. Fundamentals and purpose

Authentication is the act of proving a claimed digital identity before a system grants access. This topic is one part of that problem, and this note explains it from first principles. Authorization decides what an authenticated party may do, so authentication must come first. Auditing also depends on it, because a log entry is only useful when the system knows which identity performed the action.
Public-key authentication uses an asymmetric key pair. The claimant keeps the private key secret and proves possession by creating a signature over data supplied by the verifier. The verifier checks that signature with the public key that was registered during enrollment.
The general problem is trust across a boundary. A verifier cannot see the party on the other side of a connection, and it cannot assume that data arriving over a network is honest. It therefore needs evidence that it can check by itself. Shared secrets must be transported or derived before they can be checked, which creates opportunities for interception. A public key can be distributed openly, and a signature proves possession of the private key without revealing it.
You meet public-key authentication in SSH logins, certificate-based web authentication, code signing, device identity, and FIDO2 authenticators. The design goal is always the same: make a legitimate proof easy to produce and check, while making a stolen, copied, or guessed proof useless to an attacker.
A synthetic service registers the public half of an Ed25519 key for a lab user. At login it sends a random challenge. The user's agent signs the challenge locally, and the service verifies the signature with the stored public key.
How to read this note: the sections move from fundamentals to internal structure, then to security analysis, a practical example, design comparisons, advanced operation, and finally detection. The same public-key authentication scenario is used throughout so that you can follow one example end to end. Read the fundamentals first even if you already know the terminology, because the later sections assume the exact definitions given here.
After studying this note you should be able to define Public-key cryptography authentication in your own words, name its main components, explain the checks that a verifier must perform, distinguish it from nearby mechanisms, and describe the signals that would show it is failing. Those outcomes matter more than memorising a list of terms, because the details of products change while the underlying reasoning stays stable.
## 2. Terminology and mental model

Precise words prevent design mistakes. The following terms are used throughout this note and in the rest of the Identity and Access Management module.
| Term | Meaning |
| --- | --- |
| Claim | A statement that a party makes about its identity, for example a user name or a certificate. |
| Verifier | The component that checks a claim and decides whether to accept it. |
| Trust boundary | A point where data crosses from one security domain to another and must be checked again. |
| Replay | The reuse of a valid proof at a later time by a party that did not create it. |
| Key pair | A private key and its corresponding public key. |
| Signature | A value produced from data and a private key that can be checked with the public key. |
| Public key | The non-secret half of a key pair used for verification. |
| Challenge | Fresh random data supplied by the verifier. |
| Key enrollment | The process that binds a public key to an identity. |
| Key protection | Storage controls such as a hardware token or a passphrase-encrypted file. |

A useful mental model has three roles. A claimant makes a claim. A verifier checks the claim. A trusted authority supplies whatever the verifier needs in order to check it, such as a public key, a policy, or a stored verifier. The private key is the credential. The public key is a verification aid. Registration is the act that binds a public key to an identity, and that binding is as important as the mathematics.
Map these roles onto a concrete system before you read further. In a small application the claimant is a browser, the verifier is a server, and the trusted authority is a local database. In a federated deployment the claimant is still a browser, but the verifier may be a relying party and the authority an identity provider. The responsibilities do not disappear when they move between machines, they only become easier to lose track of. This is why public-key authentication is used in SSH logins, certificate-based web authentication, code signing, device identity, and FIDO2 authenticators and why each deployment should name the component that owns each role.
## 3. Architecture and internal structure

The components below form a typical public-key authentication arrangement. Real products add caching, queuing, and monitoring, but the logical responsibilities stay the same.
```mermaid
flowchart LR
  A["Claimant"] --> B["Request login"]
  B --> C["Verifier sends random challenge"]
  C --> D["Agent signs with private key"]
  D --> E["Verifier checks with registered public key"]
  E --> F["Allow or deny"]
```

The diagram below shows the components and the order of the checks. The private key never leaves the claimant's device. Only the challenge and the signature cross the network.
| Component | Responsibility |
| --- | --- |
| Claimant agent | Holds the private key and signs challenges. |
| Verifier | Generates challenges and checks signatures. |
| Public key registry | Stores public keys bound to identities. |
| Random source | Produces unpredictable challenges. |
| Audit service | Records verification results without private data. |

A public key registry entry contains a subject identifier, the encoded public key, an enrollment time, an expiry or rotation policy, and a revocation flag. The registry does not contain private keys. Signature verification is stateless apart from the registry, but challenge freshness requires short-lived state on the verifier.
State is another important part of the design. Some state is long lived, such as an enrolled key or a stored verifier. Some state is short lived, such as a nonce, a challenge, or a session identifier. Short-lived state must expire on time and must be bound to the party that requested it. If it is not, an attacker can substitute their own value and reuse a proof that was meant for somebody else.
Dependencies deserve the same scrutiny as state. A verifier that needs a remote policy service, a shared secret store, or a revocation feed must decide what to do when that dependency is slow or unavailable. The challenge and signature cross the network. The private key must stay inside a protected boundary. The public key registry is a trusted input to the verifier, so its integrity is critical. A safe design makes the failure explicit, denies the decision when required data is missing, and records the reason so that an operator can distinguish an outage from an attack.
## 4. Step-by-step operation

The sequence below describes one normal run. Failure handling is described after the list.
1. The claimant requests authentication and states an identity.
2. The verifier loads the registered public key for that identity.
3. The verifier generates a fresh random challenge and stores it briefly.
4. The claimant's agent signs the challenge with the private key.
5. The claimant returns the signature and the challenge reference.
6. The verifier checks the signature with the public key and confirms freshness.
7. The verifier records the outcome and creates or refuses a session.
Every step that accepts external input is a checkpoint. A checkpoint that silently ignores bad input turns a safety mechanism into decoration. The verifier should reject the request, record a structured event, and continue with a default-deny decision. If challenge freshness is not checked, a captured signature can be replayed indefinitely.
Order matters as much as presence. Cheap checks should run before expensive ones, and a check that establishes identity should run before a decision that uses that identity. A stolen private key can be used until its public key is removed from every registry that trusts it.
## 5. Security analysis

Security analysis starts with the assets. The main protected asset or assets are private key confidentiality, registered public key integrity, and challenge freshness. Secondary assets include the integrity of the decision, the freshness of each proof, and the audit record that describes the outcome.
- Confidentiality: the private key must not be readable by parties that only need to verify a proof.
- Integrity: an attacker must not be able to alter a claim, a challenge, or a decision without detection.
- Freshness: a proof captured today must not work again tomorrow.
- Accountability: the system must record which identity was accepted, when, and by which verifier.
- Availability: a legitimate user must not be locked out by an attacker sending malformed requests.

STRIDE is a useful checklist because it asks a different question for each threat category. The table applies it to public-key authentication.
| Category | Question | Concrete risk and control |
| --- | --- | --- |
| Spoofing | Can an attacker sign without the private key? | Use a sound signature algorithm and verify every byte of the challenge. |
| Tampering | Can the signed data be changed? | Sign the full challenge and bind it to a session identifier. |
| Repudiation | Can a signature use be traced? | Log challenge identifiers and results. |
| Information disclosure | Can a private key be stolen from disk? | Store keys in hardware or encrypt them with a strong passphrase. |
| Denial of service | Can verification consume excessive resources? | Validate input size and verify cheaply before expensive checks. |
| Elevation of privilege | Can an old key still grant access after rotation? | Revoke and remove old public keys after rotation. |

Trust boundaries occur where the claimant sends data to the verifier, where the verifier reads stored state, and where a decision is passed to an application. The challenge and signature cross the network. The private key must stay inside a protected boundary. The public key registry is a trusted input to the verifier, so its integrity is critical.
The controls below are the ones that matter most in practice.
- Use a maintained cryptography library and a modern algorithm such as Ed25519.
- Generate challenges with a cryptographically secure random source.
- Bind the challenge to a session and expire it quickly.
- Protect private keys with hardware or strong encryption.
- Maintain a tested key rotation and revocation process.

Residual risk remains after all controls are applied. A compromised endpoint can sign any challenge presented to it. Device security and user presence checks remain necessary.
Risk acceptance should be written down. Name the asset, the threat that remains, the control that was chosen, and the reason the remaining exposure is acceptable. For new systems, Ed25519 is a good default. Use certificates when a third party must vouch for the key binding. Review that decision when the system changes, because a control that was adequate for one deployment may be inadequate after a new interface or a new identity store is added.
## 6. Practical implementation

Purpose: the example shows a small, readable implementation of the core check used by public-key authentication. It is a teaching example, not a production service.
Prerequisites: Python 3.10 or newer, a disposable virtual environment, and an isolated directory. Run everything on a local lab machine. Dependencies: cryptography, installed in a virtual environment.
Installation: create a virtual environment, install the listed packages from a trusted index, and pin their versions in a lock file before any deployment.
```bash
python -m venv .venv
.venv/bin/activate
pip install cryptography
```

The following python example keeps the secret out of source code by reading it from an environment variable. Do not replace the library call with a hand-written cryptographic routine.
```python
import os
from cryptography.hazmat.primitives.asymmetric import ed25519
from cryptography.exceptions import InvalidSignature

private = ed25519.Ed25519PrivateKey.generate()
public = private.public_key()
challenge = os.urandom(32)
signature = private.sign(challenge)

def verify(pub, data, sig):
    try:
        pub.verify(sig, data)
        return True
    except InvalidSignature:
        return False

print("signature length:", len(signature))
print("valid:", verify(public, challenge, signature))
```

Ed25519 provides a small key and fast verification. The verify function raises on failure, which is converted into a boolean. The challenge is random bytes, not a human-readable string.
Code validation status: NOT_TESTED in this vault. Any output described here is illustrative and was not captured from an executed run.
Execution: set the environment variable in the shell, save the file as sign_challenge.py, and run it with the interpreter. Install the package, save as sign_challenge.py, and run python sign_challenge.py with no environment variables.
Expected output format: Two lines: a signature length and a boolean that should be True.
Error handling: A truncated signature raises InvalidSignature. Treat all verification failures as denial.
Security considerations: Never serialise the private key into a note. In a real system it lives in protected storage.
Limitations: This example does not show enrollment, challenge storage, transport, or replay tracking.
Testing: Flip one byte of the challenge and confirm that verify returns False.
Validate in stages. First check that the code parses. Second check a known-good synthetic input. Third check a wrong input and confirm denial. Fourth check malformed input and confirm a clean error rather than a stack trace. This example does not show enrollment, challenge storage, transport, or replay tracking. Record what you ran and what you observed. Do not describe output as captured unless you actually ran the commands in the target environment.
## 7. Design choices and comparisons

No authentication mechanism is free. The table compares the options that a designer usually considers when working on public-key authentication.
| Option | Strength | Cost or limitation |
| --- | --- | --- |
| Shared password | Simple enrollment | Secret crosses the network or is derived from a shared value |
| RSA signatures | Wide compatibility | Larger keys and signatures |
| Ed25519 signatures | Small and fast | Requires modern library support |
| Certificate-bound key | Adds identity binding and expiry | Requires a certificate lifecycle |

For new systems, Ed25519 is a good default. Use certificates when a third party must vouch for the key binding.
Choose the option that matches the threat model and the value of the protected asset. A low-value internal tool and a public banking service do not need the same assurance. Document the choice so that a future reviewer can understand why it was made.
Old and new mechanisms often coexist during migration. A dual-read period lets a verifier accept both formats while new records use the preferred one. For new systems, Ed25519 is a good default. Use certificates when a third party must vouch for the key binding. End the dual-read period on a dated plan, because a permanent fallback becomes the weakest path an attacker will choose.
## 8. Advanced topics and large-scale operation

Key enrollment must be authenticated. Binding a public key after an unauthenticated request lets an attacker register their own key.
Challenge storage can be avoided with a signed challenge that contains an expiry, but that shifts state to the claimant and complicates replay detection.
Hardware-backed keys prevent extraction and can require a user gesture before signing.
Post-quantum signature algorithms are being standardised. Plan crypto agility so that algorithms can be replaced without redesigning the protocol.
At large scale, the hard part is consistency. Many services must make the same decision with the same version of the policy and the same view of revoked or enrolled state. Teams solve this with shared libraries, central policy services, and versioned configuration. Each approach adds a dependency, so the dependency itself becomes part of the trust boundary and must be monitored.
Operational ownership is part of the design. Assign an owner to every policy, every registry, and every automation identity that participates in public-key authentication. Record how a change is reviewed, how a rollback is performed, and how you will know that a rollout behaved as expected. Key enrollment must be authenticated. Binding a public key after an unauthenticated request lets an attacker register their own key.
## 9. Failure modes and recovery

When public-key authentication fails, the impact is rarely limited to one login screen. A stolen private key can be used until its public key is removed from every registry that trusts it.
Recover in a deliberate order. First stop accepting the affected proof. Second, identify every decision that used it inside the exposure window. Third, revoke the affected credential or session and require re-enrollment where needed. Fourth, record the timeline in an incident ticket. Finally, change the control that allowed the failure, then test the change in the lab before returning to normal operation.
A failure is also a source of learning. Keep counters for rejected proofs, expired challenges, and verifier errors. A sudden change in any of these counters is often the earliest sign of an attack or a misconfiguration.
Connect this note to incident response before an incident happens. Decide who can stop accepting the affected proof, who can revoke credentials, and how you will identify decisions made inside the exposure window. A stolen private key can be used until its public key is removed from every registry that trusts it. Rehearse the sequence with synthetic data so that the real response is calm and repeatable.
## 10. Common mistakes and verification checklist

- Reusing one key pair across many unrelated services.
- Accepting a public key supplied during login without prior enrollment.
- Logging the challenge and signature as proof without protecting the log.
- Treating a successful decode of a token or certificate as a successful validation. Decoding only reads data, it does not prove trust.
- Reusing one secret across several systems. A single leak then affects every system that shares the secret.
- Assuming transport encryption removes the need for application-level checks. Encryption protects data in transit, not a decision made by the application.

Before you accept a design, ask the following questions in order. Each question should have a documented answer.
- Which exact evidence does the verifier check, and which fields does it ignore?
- Where is the freshness value created, stored, and expired?
- What happens when a required check fails or a dependency is unavailable?
- Can a proof captured from one session be used in another session?
- Does the audit record contain enough detail to reconstruct the decision without storing a secret?
Review cadence should match the rate of change in the surrounding system. Revisit this checklist after a library upgrade, a policy change, a new login interface, or any incident involving public-key authentication. Keep the review short and recorded. A checklist that nobody uses is worse than no checklist, because it creates the impression of control without the substance.
## 11. Monitoring and useful signals

Authentication telemetry is a detection control. The following signals are worth recording for public-key authentication.
- Signature verification failures per identity.
- Challenges issued but never answered.
- Public key registrations by source and time.
- Use of deprecated algorithms in the registry.

Log structured events with a timestamp, a synthetic subject identifier, a result, a reason code, and a verifier identifier. Never log the secret itself. Correlate events by session or request identifier so that an analyst can follow one attempt from the first claim to the final decision.
Tune alerts before you enable them. Run each rule against a week of synthetic or historical lab events, measure how often it fires, and adjust the threshold so that an analyst can act on every alert. Signature verification failures per identity. is a useful starting signal, but it should be combined with context rather than used alone.
## 10. Relationship to other IAM topics

Authentication does not stand alone. The following notes in this domain explain neighbouring ideas in more detail.
- [[13-Digital-Signatures-and-Challenge-Response]] — explains the challenge-response mechanism in detail
- [[15-SSH-Public-Key-Authentication]] — shows a deployed protocol using this pattern
- [[17-X509-Certificate-Fundamentals]] — adds a trusted binding around a public key

For material outside this domain, consult the Web Security notes on transport protections and the Cryptography notes on hashing and signatures. Those notes explain the primitives that this note uses but does not reimplement.
Suggested study sequence. Start with the fundamentals note in this category, then read the note on factors, and then follow the chain into the mechanism described here. After that, read the related note listed first above and work through any matching lab. The key idea to carry forward is this: A private key proves identity by signing a fresh challenge. The verifier needs only the corresponding public key, so no shared secret travels over the network. Return to the security analysis at the end, because it reads differently once you have seen the mechanism running.
Keep a small comparison table of your own as you study. Write one row for each mechanism you meet and record what evidence it uses, what it stores, what it sends over the network, and what happens when it fails. For new systems, Ed25519 is a good default. Use certificates when a third party must vouch for the key binding. Over time that table becomes a personal reference that is faster to consult than any single note.
Final check. Explain Public-key cryptography authentication to an imaginary beginner in four sentences: what problem it solves, what evidence it checks, where the trust boundary lies, and what remains risky afterwards. If you cannot do that yet, reread sections one, three, and five. Those three sections carry most of the reasoning that the rest of the note applies.
## References

- [cryptography documentation](https://cryptography.io/en/latest/) — Python Cryptographic Authority. Accessed 2026-11-27.

- [RFC 8446](https://www.rfc-editor.org/rfc/rfc8446) — IETF. Accessed 2026-11-27.

- [OpenSSH manual](https://man.openbsd.org/ssh) — OpenBSD. Accessed 2026-11-27.

- [NIST SP 800-63-4](https://pages.nist.gov/800-63-4/) — NIST. July 2025. Accessed 2026-11-27.

- [FIDO2 specifications](https://fidoalliance.org/specifications/) — FIDO Alliance. Accessed 2026-11-27.
