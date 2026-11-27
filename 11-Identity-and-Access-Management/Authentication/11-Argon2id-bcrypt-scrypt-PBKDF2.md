---
title: Argon2id, bcrypt, scrypt, and PBKDF2
module: Identity and Access Management
category: Authentication
difficulty: Advanced
tags:
  - iam
  - authentication
  - passwords
  - key-derivation
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Argon2id, bcrypt, scrypt, and PBKDF2

> [!info]+ Key idea
>
> All four functions turn a password into a slow verifier. Argon2id is preferred for new systems, while bcrypt, scrypt, and PBKDF2 remain acceptable when configured well. Use libraries, never hand-written primitives.

> [!warning]+ Authorized practice
>
> All examples in this note use synthetic identities and isolated lab systems. Never test authentication controls against systems you do not own or have written permission to assess. Never place a real password, token, private key, or recovery code in a note or a log.

## 1. Fundamentals and purpose

Authentication is the act of proving a claimed digital identity before a system grants access. This topic is one part of that problem, and this note explains it from first principles. Authorization decides what an authenticated party may do, so authentication must come first. Auditing also depends on it, because a log entry is only useful when the system knows which identity performed the action.
Argon2id, bcrypt, scrypt, and PBKDF2 are password-based key derivation functions. They take a password, a salt, and cost parameters and produce a value that is expensive to guess. Argon2id combines data-dependent and data-independent memory access. bcrypt is based on the Blowfish cipher. scrypt is memory hard. PBKDF2 applies a pseudorandom function repeatedly.
The general problem is trust across a boundary. A verifier cannot see the party on the other side of a connection, and it cannot assume that data arriving over a network is honest. It therefore needs evidence that it can check by itself. Different functions resist different hardware advantages. Iteration-only designs are cheap to parallelise on graphics processors. Memory-hard designs force an attacker to allocate large memory per guess, which raises cost on specialised hardware.
You meet password hashing functions in credential stores in web applications, operating systems, password managers, and migration projects. The design goal is always the same: make a legitimate proof easy to produce and check, while making a stolen, copied, or guessed proof useless to an attacker.
A lab compares four maintained library calls on the same synthetic input and records only the encoded verifier length and parameter names. No private key or real password is used, and no output is presented as a benchmark result.
How to read this note: the sections move from fundamentals to internal structure, then to security analysis, a practical example, design comparisons, advanced operation, and finally detection. The same password hashing functions scenario is used throughout so that you can follow one example end to end. Read the fundamentals first even if you already know the terminology, because the later sections assume the exact definitions given here.
After studying this note you should be able to define Argon2id, bcrypt, scrypt, and PBKDF2 in your own words, name its main components, explain the checks that a verifier must perform, distinguish it from nearby mechanisms, and describe the signals that would show it is failing. Those outcomes matter more than memorising a list of terms, because the details of products change while the underlying reasoning stays stable.
## 2. Terminology and mental model

Precise words prevent design mistakes. The following terms are used throughout this note and in the rest of the Identity and Access Management module.
| Term | Meaning |
| --- | --- |
| Claim | A statement that a party makes about its identity, for example a user name or a certificate. |
| Verifier | The component that checks a claim and decides whether to accept it. |
| Trust boundary | A point where data crosses from one security domain to another and must be checked again. |
| Replay | The reuse of a valid proof at a later time by a party that did not create it. |
| Argon2id | A memory-hard function that mixes data-dependent and data-independent access. |
| bcrypt | A function based on Blowfish with an adjustable work factor. |
| scrypt | A function whose cost includes memory as well as computation. |
| PBKDF2 | A standard function that repeatedly applies a pseudorandom function. |
| Work factor | A parameter that controls how expensive one operation is. |
| Encoded verifier | A string that carries parameters, salt, and derived value together. |

A useful mental model has three roles. A claimant makes a claim. A verifier checks the claim. A trusted authority supplies whatever the verifier needs in order to check it, such as a public key, a policy, or a stored verifier. Choose a function based on available library support, parameter maturity, and hardware. Then calibrate parameters so that verification stays fast enough for users but expensive for an attacker.
Map these roles onto a concrete system before you read further. In a small application the claimant is a browser, the verifier is a server, and the trusted authority is a local database. In a federated deployment the claimant is still a browser, but the verifier may be a relying party and the authority an identity provider. The responsibilities do not disappear when they move between machines, they only become easier to lose track of. This is why password hashing functions is used in credential stores in web applications, operating systems, password managers, and migration projects and why each deployment should name the component that owns each role.
## 3. Architecture and internal structure

The components below form a typical password hashing functions arrangement. Real products add caching, queuing, and monitoring, but the logical responsibilities stay the same.
```mermaid
flowchart TD
  A["Submitted password"] --> B{"Stored verifier type"}
  B -->|"Argon2id"| C["Argon2id verify"]
  B -->|"bcrypt"| D["bcrypt verify"]
  B -->|"scrypt"| E["scrypt verify"]
  B -->|"PBKDF2"| F["PBKDF2 verify"]
  C --> G{"Needs upgrade"}
  D --> G
  E --> G
  F --> G
  G -->|"yes"| H["Rehash with current policy"]
```

The diagram below shows the components and the order of the checks. A single verification entry point dispatches by stored type, then upgrades the verifier after success when policy has moved on.
| Component | Responsibility |
| --- | --- |
| Library wrapper | Exposes hash and verify operations with safe defaults. |
| Parameter store | Records the chosen cost settings and a policy version. |
| Credential database | Stores encoded verifiers. |
| Migration worker | Upgrades verifiers after successful logins. |
| Benchmark harness | Measures cost on production-like hardware. |

An encoded verifier should be self-describing. Argon2 encoded strings include the version, parameters, salt, and hash. bcrypt strings include the cost and salt. A migration worker reads the embedded parameters and decides whether a rehash is needed. This design avoids a separate schema for each algorithm.
State is another important part of the design. Some state is long lived, such as an enrolled key or a stored verifier. Some state is short lived, such as a nonce, a challenge, or a session identifier. Short-lived state must expire on time and must be bound to the party that requested it. If it is not, an attacker can substitute their own value and reuse a proof that was meant for somebody else.
Dependencies deserve the same scrutiny as state. A verifier that needs a remote policy service, a shared secret store, or a revocation feed must decide what to do when that dependency is slow or unavailable. Password input enters from the network. Encoded verifiers leave the database into the wrapper. Migration writes a new verifier back. Each step needs validation and logging without exposing the password. A safe design makes the failure explicit, denies the decision when required data is missing, and records the reason so that an operator can distinguish an outage from an attack.
## 4. Step-by-step operation

The sequence below describes one normal run. Failure handling is described after the list.
1. The service fetches the encoded verifier for the claimed identity.
2. The wrapper parses the algorithm and parameters from the encoded string.
3. The matching library function verifies the submitted password.
4. The wrapper returns a boolean and a policy age indicator.
5. On success, the service decides whether the verifier needs an upgrade.
6. The service creates a new verifier from the password available at that moment.
7. The service records the algorithm and policy version in an audit event.
Every step that accepts external input is a checkpoint. A checkpoint that silently ignores bad input turns a safety mechanism into decoration. The verifier should reject the request, record a structured event, and continue with a default-deny decision. A weak parameter choice makes a function look modern while providing little resistance to offline guessing.
Order matters as much as presence. Cheap checks should run before expensive ones, and a check that establishes identity should run before a decision that uses that identity. An algorithm mismatch during migration can lock users out if verification accepts only one format and no fallback is provided.
## 5. Security analysis

Security analysis starts with the assets. The main protected asset or assets are stored verifiers and the parameter policy that protects them. Secondary assets include the integrity of the decision, the freshness of each proof, and the audit record that describes the outcome.
- Confidentiality: the submitted password must not be readable by parties that only need to verify a proof.
- Integrity: an attacker must not be able to alter a claim, a challenge, or a decision without detection.
- Freshness: a proof captured today must not work again tomorrow.
- Accountability: the system must record which identity was accepted, when, and by which verifier.
- Availability: a legitimate user must not be locked out by an attacker sending malformed requests.

STRIDE is a useful checklist because it asks a different question for each threat category. The table applies it to password hashing functions.
| Category | Question | Concrete risk and control |
| --- | --- | --- |
| Spoofing | Can a stolen verifier be used to log in? | Use slow functions and multi-factor authentication. |
| Tampering | Can encoded parameters be downgraded? | Protect database integrity and alert on unexpected algorithm changes. |
| Repudiation | Can a migration be traced? | Log algorithm and policy version, never the verifier. |
| Information disclosure | Can a leak expose usable passwords? | Tune parameters and use unique salts. |
| Denial of service | Can verification consume all CPU? | Rate limit before verification and cap concurrency. |
| Elevation of privilege | Can old admin verifiers remain weak? | Prioritise privileged accounts in migration. |

Trust boundaries occur where the claimant sends data to the verifier, where the verifier reads stored state, and where a decision is passed to an application. Password input enters from the network. Encoded verifiers leave the database into the wrapper. Migration writes a new verifier back. Each step needs validation and logging without exposing the password.
The controls below are the ones that matter most in practice.
- Prefer Argon2id for new systems.
- Use maintained libraries that encode parameters automatically.
- Benchmark parameters on target hardware and record the decision.
- Rehash on successful login rather than in a bulk job that needs plaintext.
- Keep bcrypt input length limits in mind and pre-hash only with a vetted scheme.

Residual risk remains after all controls are applied. Library defects and parameter drift are ongoing risks. Track published advisories and review the policy at least annually.
Risk acceptance should be written down. Name the asset, the threat that remains, the control that was chosen, and the reason the remaining exposure is acceptable. RFC 9106 recommends Argon2id for new applications. OWASP accepts the other functions when configured with adequate parameters. Review that decision when the system changes, because a control that was adequate for one deployment may be inadequate after a new interface or a new identity store is added.
## 6. Practical implementation

Purpose: the example shows a small, readable implementation of the core check used by password hashing functions. It is a teaching example, not a production service.
Prerequisites: Python 3.10 or newer, a disposable virtual environment, and an isolated directory. Run everything on a local lab machine. Dependencies: argon2-cffi and bcrypt, installed in a virtual environment. PBKDF2 uses the standard library.
Installation: create a virtual environment, install the listed packages from a trusted index, and pin their versions in a lock file before any deployment.
```bash
python -m venv .venv
.venv/bin/activate
pip install argon2-cffi bcrypt
```

The following python example keeps the secret out of source code by reading it from an environment variable. Do not replace the library call with a hand-written cryptographic routine.
```python
import hashlib
import os
from argon2 import PasswordHasher
from bcrypt import hashpw, gensalt, checkpw

password = os.environ["LAB_PASSWORD"].encode()

ph = PasswordHasher(time_cost=3, memory_cost=65536, parallelism=2)
argon = ph.hash(password.decode())

bcrypt_hash = hashpw(password, gensalt(rounds=12))

pbkdf2 = hashlib.pbkdf2_hmac("sha256", password, os.urandom(16), 600000)

print("argon prefix:", argon.split("$", 1)[0])
print("bcrypt starts with:", bcrypt_hash[:4].decode())
print("pbkdf2 bytes:", len(pbkdf2))
print("bcrypt verify:", checkpw(password, bcrypt_hash))
```

Each library call produces a verifier. The example prints only structural facts. Verification uses the library's own check function, which reads parameters from the encoded value.
Code validation status: NOT_TESTED in this vault. Any output described here is illustrative and was not captured from an executed run.
Execution: set the environment variable in the shell, save the file as kdf_compare.py, and run it with the interpreter. Set LAB_PASSWORD to a synthetic value, install the packages, and run python kdf_compare.py. Treat the printed values as illustrative structure, not benchmark results.
Expected output format: Four lines describing prefixes, lengths, and a boolean. Exact lengths depend on library versions.
Error handling: Missing packages cause import errors. A missing environment variable causes KeyError. Validate configuration at startup.
Security considerations: Do not print or persist the password. Do not claim these parameter values are production ready.
Limitations: scrypt is described in the theory but not executed here to keep the example short. Use hashlib.scrypt from the standard library if you need it.
Testing: Verify a wrong candidate with checkpw and confirm it returns False.
Validate in stages. First check that the code parses. Second check a known-good synthetic input. Third check a wrong input and confirm denial. Fourth check malformed input and confirm a clean error rather than a stack trace. scrypt is described in the theory but not executed here to keep the example short. Use hashlib.scrypt from the standard library if you need it. Record what you ran and what you observed. Do not describe output as captured unless you actually ran the commands in the target environment.
## 7. Design choices and comparisons

No authentication mechanism is free. The table compares the options that a designer usually considers when working on password hashing functions.
| Option | Strength | Cost or limitation |
| --- | --- | --- |
| Argon2id | Strong resistance to GPU and ASIC guessing | Newer library support and careful tuning needed |
| bcrypt | Long track record and simple cost factor | Input length limits and no memory hardness |
| scrypt | Memory hard and standardised | Parameter choice is less intuitive |
| PBKDF2 | Widely available and standards approved | Iteration-only cost is cheaper to parallelise |

RFC 9106 recommends Argon2id for new applications. OWASP accepts the other functions when configured with adequate parameters.
Choose the option that matches the threat model and the value of the protected asset. A low-value internal tool and a public banking service do not need the same assurance. Document the choice so that a future reviewer can understand why it was made.
Old and new mechanisms often coexist during migration. A dual-read period lets a verifier accept both formats while new records use the preferred one. RFC 9106 recommends Argon2id for new applications. OWASP accepts the other functions when configured with adequate parameters. End the dual-read period on a dated plan, because a permanent fallback becomes the weakest path an attacker will choose.
## 8. Advanced topics and large-scale operation

Memory cost in Argon2id is set in kibibytes and should be chosen against available memory per verification thread.
bcrypt truncates long inputs in some implementations, so teams sometimes pre-hash with a vetted construction before calling it.
PBKDF2 remains common in standards and compliance contexts because it is specified in RFC 8018.
Migration should track a policy version per verifier so completion can be measured without inspecting plaintext.
At large scale, the hard part is consistency. Many services must make the same decision with the same version of the policy and the same view of revoked or enrolled state. Teams solve this with shared libraries, central policy services, and versioned configuration. Each approach adds a dependency, so the dependency itself becomes part of the trust boundary and must be monitored.
Operational ownership is part of the design. Assign an owner to every policy, every registry, and every automation identity that participates in password hashing functions. Record how a change is reviewed, how a rollback is performed, and how you will know that a rollout behaved as expected. Memory cost in Argon2id is set in kibibytes and should be chosen against available memory per verification thread.
## 9. Failure modes and recovery

When password hashing functions fails, the impact is rarely limited to one login screen. An algorithm mismatch during migration can lock users out if verification accepts only one format and no fallback is provided.
Recover in a deliberate order. First stop accepting the affected proof. Second, identify every decision that used it inside the exposure window. Third, revoke the affected credential or session and require re-enrollment where needed. Fourth, record the timeline in an incident ticket. Finally, change the control that allowed the failure, then test the change in the lab before returning to normal operation.
A failure is also a source of learning. Keep counters for rejected proofs, expired challenges, and verifier errors. A sudden change in any of these counters is often the earliest sign of an attack or a misconfiguration.
Connect this note to incident response before an incident happens. Decide who can stop accepting the affected proof, who can revoke credentials, and how you will identify decisions made inside the exposure window. An algorithm mismatch during migration can lock users out if verification accepts only one format and no fallback is provided. Rehearse the sequence with synthetic data so that the real response is calm and repeatable.
## 10. Common mistakes and verification checklist

- Writing a custom loop that imitates a hashing function.
- Choosing parameters by copying a value from a blog without benchmarking.
- Migrating verifiers in bulk without a fallback for old formats.
- Treating a successful decode of a token or certificate as a successful validation. Decoding only reads data, it does not prove trust.
- Reusing one secret across several systems. A single leak then affects every system that shares the secret.
- Assuming transport encryption removes the need for application-level checks. Encryption protects data in transit, not a decision made by the application.

Before you accept a design, ask the following questions in order. Each question should have a documented answer.
- Which exact evidence does the verifier check, and which fields does it ignore?
- Where is the freshness value created, stored, and expired?
- What happens when a required check fails or a dependency is unavailable?
- Can a proof captured from one session be used in another session?
- Does the audit record contain enough detail to reconstruct the decision without storing a secret?
Review cadence should match the rate of change in the surrounding system. Revisit this checklist after a library upgrade, a policy change, a new login interface, or any incident involving password hashing functions. Keep the review short and recorded. A checklist that nobody uses is worse than no checklist, because it creates the impression of control without the substance.
## 11. Monitoring and useful signals

Authentication telemetry is a detection control. The following signals are worth recording for password hashing functions.
- Count of verifiers by algorithm and policy version.
- Verification latency percentiles.
- Rate of successful migrations after login.
- Failures caused by unparseable encoded verifiers.

Log structured events with a timestamp, a synthetic subject identifier, a result, a reason code, and a verifier identifier. Never log the secret itself. Correlate events by session or request identifier so that an analyst can follow one attempt from the first claim to the final decision.
Tune alerts before you enable them. Run each rule against a week of synthetic or historical lab events, measure how often it fires, and adjust the threshold so that an analyst can act on every alert. Count of verifiers by algorithm and policy version. is a useful starting signal, but it should be combined with context rather than used alone.
## 10. Relationship to other IAM topics

Authentication does not stand alone. The following notes in this domain explain neighbouring ideas in more detail.
- [[05-Password-Storage-and-Hashing]] — explains how verifiers are stored
- [[06-Salt-Pepper-and-Entropy]] — covers salt generation and input quality
- [[09-Offline-Cracking-and-Online-Guessing]] — describes the attack these functions resist

For material outside this domain, consult the Web Security notes on transport protections and the Cryptography notes on hashing and signatures. Those notes explain the primitives that this note uses but does not reimplement.
Suggested study sequence. Start with the fundamentals note in this category, then read the note on factors, and then follow the chain into the mechanism described here. After that, read the related note listed first above and work through any matching lab. The key idea to carry forward is this: All four functions turn a password into a slow verifier. Argon2id is preferred for new systems, while bcrypt, scrypt, and PBKDF2 remain acceptable when configured well. Use libraries, never hand-written primitives. Return to the security analysis at the end, because it reads differently once you have seen the mechanism running.
Keep a small comparison table of your own as you study. Write one row for each mechanism you meet and record what evidence it uses, what it stores, what it sends over the network, and what happens when it fails. RFC 9106 recommends Argon2id for new applications. OWASP accepts the other functions when configured with adequate parameters. Over time that table becomes a personal reference that is faster to consult than any single note.
Final check. Explain Argon2id, bcrypt, scrypt, and PBKDF2 to an imaginary beginner in four sentences: what problem it solves, what evidence it checks, where the trust boundary lies, and what remains risky afterwards. If you cannot do that yet, reread sections one, three, and five. Those three sections carry most of the reasoning that the rest of the note applies.
## References

- [RFC 9106](https://www.rfc-editor.org/rfc/rfc9106) — IETF. Accessed 2026-11-27.

- [Argon2 specification](https://github.com/P-H-C/phc-winner-argon2/blob/master/argon2-specs.pdf) — PHC. Accessed 2026-11-27.

- [bcrypt paper](https://www.usenix.org/legacy/event/usenix99/provos/provos.pdf) — USENIX. Accessed 2026-11-27.

- [RFC 7914](https://www.rfc-editor.org/rfc/rfc7914) — IETF. Accessed 2026-11-27.

- [RFC 8018](https://www.rfc-editor.org/rfc/rfc8018) — IETF. Accessed 2026-11-27.

- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.

- [Python hashlib documentation](https://docs.python.org/3/library/hashlib.html) — Python Software Foundation. Accessed 2026-11-27.
