---
title: Password Storage and Hashing
module: Identity and Access Management
category: Authentication
difficulty: Intermediate
tags:
  - iam
  - authentication
  - passwords
  - hashing
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Password Storage and Hashing

> [!info]+ Key idea
>
> Store only a slow salted verifier produced by a maintained password hashing library. Never store a plaintext password or a fast general-purpose hash.

> [!warning]+ Authorized practice
>
> All examples in this note use synthetic identities and isolated lab systems. Never test authentication controls against systems you do not own or have written permission to assess. Never place a real password, token, private key, or recovery code in a note or a log.

## 1. Fundamentals and purpose

Authentication is the act of proving a claimed digital identity before a system grants access. This topic is one part of that problem, and this note explains it from first principles. Authorization decides what an authenticated party may do, so authentication must come first. Auditing also depends on it, because a log entry is only useful when the system knows which identity performed the action.
Password storage means keeping a value in a database that lets a verifier check a submitted password without keeping the password itself. The value is produced by a password hashing function that is deliberately slow and memory hungry. A salt makes each stored verifier unique.
The general problem is trust across a boundary. A verifier cannot see the party on the other side of a connection, and it cannot assume that data arriving over a network is honest. It therefore needs evidence that it can check by itself. A fast hash such as SHA-256 is designed for speed. An attacker with a copy of the database can test billions of guesses per second on commodity hardware. Password hashing functions raise the cost of each guess by using many iterations and large memory, which makes an offline attack expensive.
You meet password storage and hashing in any system that authenticates with passwords, including web applications, operating systems, and local test services. The design goal is always the same: make a legitimate proof easy to produce and check, while making a stolen, copied, or guessed proof useless to an attacker.
A synthetic user chooses a long passphrase. The application generates a random salt, calls Argon2id from a maintained library, and stores the encoded result. On login it reads the encoded result and calls the library's verify function with the submitted value.
How to read this note: the sections move from fundamentals to internal structure, then to security analysis, a practical example, design comparisons, advanced operation, and finally detection. The same password storage and hashing scenario is used throughout so that you can follow one example end to end. Read the fundamentals first even if you already know the terminology, because the later sections assume the exact definitions given here.
After studying this note you should be able to define Password storage and hashing in your own words, name its main components, explain the checks that a verifier must perform, distinguish it from nearby mechanisms, and describe the signals that would show it is failing. Those outcomes matter more than memorising a list of terms, because the details of products change while the underlying reasoning stays stable.
## 2. Terminology and mental model

Precise words prevent design mistakes. The following terms are used throughout this note and in the rest of the Identity and Access Management module.
| Term | Meaning |
| --- | --- |
| Claim | A statement that a party makes about its identity, for example a user name or a certificate. |
| Verifier | The component that checks a claim and decides whether to accept it. |
| Trust boundary | A point where data crosses from one security domain to another and must be checked again. |
| Replay | The reuse of a valid proof at a later time by a party that did not create it. |
| Password verifier | The stored output of a password hashing function. |
| Salt | A random value unique to one verifier that prevents precomputed tables. |
| Iteration count | The number of repeated operations in a slow hash. |
| Memory cost | The amount of memory each hash operation requires. |
| Argon2id | A memory-hard password hashing function and the preferred choice for new systems. |
| Pepper | A secret value held outside the database and mixed into the hash input. |

A useful mental model has three roles. A claimant makes a claim. A verifier checks the claim. A trusted authority supplies whatever the verifier needs in order to check it, such as a public key, a policy, or a stored verifier. Think of the stored value as a verifier, not as an encrypted password. Encryption could be reversed with a key. A password hash cannot be reversed, only guessed and compared.
Map these roles onto a concrete system before you read further. In a small application the claimant is a browser, the verifier is a server, and the trusted authority is a local database. In a federated deployment the claimant is still a browser, but the verifier may be a relying party and the authority an identity provider. The responsibilities do not disappear when they move between machines, they only become easier to lose track of. This is why password storage and hashing is used in any system that authenticates with passwords, including web applications, operating systems, and local test services and why each deployment should name the component that owns each role.
## 3. Architecture and internal structure

The components below form a typical password storage and hashing arrangement. Real products add caching, queuing, and monitoring, but the logical responsibilities stay the same.
```mermaid
flowchart LR
  A["Submitted password"] --> B["Fetch encoded verifier"]
  C["Random salt"] --> D["Password hashing library"]
  A --> D
  B --> D
  D --> E["Store encoded verifier"]
  E --> F["Verify on later login"]
```

The diagram below shows the components and the order of the checks. The password and the salt enter the same library call. Only the encoded verifier is persisted, never the password.
| Component | Responsibility |
| --- | --- |
| Registration service | Collects a password and creates a verifier. |
| Random source | Produces a unique salt for each verifier. |
| Hashing library | Performs the slow key derivation and encodes parameters. |
| Credential store | Holds the encoded verifier and a parameter version. |
| Verification service | Compares a submitted value with the stored verifier. |

An encoded verifier usually contains the algorithm name, its parameters, the salt, and the derived value in one string. Keeping parameters inside the encoded value lets a system upgrade old records when a user next logs in. The database table should also hold a policy version and a timestamp so that migration can be measured.
State is another important part of the design. Some state is long lived, such as an enrolled key or a stored verifier. Some state is short lived, such as a nonce, a challenge, or a session identifier. Short-lived state must expire on time and must be bound to the party that requested it. If it is not, an attacker can substitute their own value and reuse a proof that was meant for somebody else.
Dependencies deserve the same scrutiny as state. A verifier that needs a remote policy service, a shared secret store, or a revocation feed must decide what to do when that dependency is slow or unavailable. The password crosses from the user agent to the server. The verifier crosses from the library to the database. Both boundaries must be protected, and neither the password nor the verifier should appear in application logs. A safe design makes the failure explicit, denies the decision when required data is missing, and records the reason so that an operator can distinguish an outage from an attack.
## 4. Step-by-step operation

The sequence below describes one normal run. Failure handling is described after the list.
1. The registration service receives a password over a protected channel.
2. The service generates a cryptographically random salt.
3. The service calls a maintained password hashing library with chosen parameters.
4. The service stores the encoded verifier and a policy version.
5. On login the service fetches the encoded verifier for the claimed identity.
6. The service calls the library's verify function with the submitted password.
7. The service records a result and upgrades the verifier if parameters are old.
Every step that accepts external input is a checkpoint. A checkpoint that silently ignores bad input turns a safety mechanism into decoration. The verifier should reject the request, record a structured event, and continue with a default-deny decision. A database leak becomes a mass credential exposure when verifiers are fast hashes or unsalted.
Order matters as much as presence. Cheap checks should run before expensive ones, and a check that establishes identity should run before a decision that uses that identity. After a leak, an attacker can test guesses offline at high speed if verifiers are weak. The impact grows with every account that reused a password elsewhere.
## 5. Security analysis

Security analysis starts with the assets. The main protected asset or assets are the stored password verifiers and the confidentiality of submitted passwords. Secondary assets include the integrity of the decision, the freshness of each proof, and the audit record that describes the outcome.
- Confidentiality: the submitted plaintext password must not be readable by parties that only need to verify a proof.
- Integrity: an attacker must not be able to alter a claim, a challenge, or a decision without detection.
- Freshness: a proof captured today must not work again tomorrow.
- Accountability: the system must record which identity was accepted, when, and by which verifier.
- Availability: a legitimate user must not be locked out by an attacker sending malformed requests.

STRIDE is a useful checklist because it asks a different question for each threat category. The table applies it to password storage and hashing.
| Category | Question | Concrete risk and control |
| --- | --- | --- |
| Spoofing | Can an attacker use a leaked verifier to log in? | Use a slow hash so a verifier cannot be turned into a usable password cheaply. |
| Tampering | Can stored parameters be lowered to speed cracking? | Store parameters with integrity protection and monitor changes. |
| Repudiation | Can a login with a leaked verifier be attributed? | Log structured verification results with request identifiers. |
| Information disclosure | Can a database dump reveal passwords? | Use Argon2id with unique salts and restrict database access. |
| Denial of service | Can an attacker exhaust CPU with login attempts? | Apply rate limits before the hashing step. |
| Elevation of privilege | Can an admin password be cracked to reach other systems? | Use unique passwords and protect administrative accounts with stronger factors. |

Trust boundaries occur where the claimant sends data to the verifier, where the verifier reads stored state, and where a decision is passed to an application. The password crosses from the user agent to the server. The verifier crosses from the library to the database. Both boundaries must be protected, and neither the password nor the verifier should appear in application logs.
The controls below are the ones that matter most in practice.
- Use Argon2id for new systems with parameters calibrated by benchmark.
- Let the library generate and encode the salt.
- Add a pepper from a secret manager when the threat model includes database-only compromise.
- Upgrade verifiers on successful login when parameters change.
- Rate-limit verification attempts before the expensive hashing step.

Residual risk remains after all controls are applied. A slow hash protects against offline guessing after a leak. It does not protect against phishing, keylogging, or a password typed into a fake site.
Risk acceptance should be written down. Name the asset, the threat that remains, the control that was chosen, and the reason the remaining exposure is acceptable. OWASP guidance and RFC 9106 both favour Argon2id for new deployments, while accepting bcrypt, scrypt, or PBKDF2 in existing systems with adequate parameters. Review that decision when the system changes, because a control that was adequate for one deployment may be inadequate after a new interface or a new identity store is added.
## 6. Practical implementation

Purpose: the example shows a small, readable implementation of the core check used by password storage and hashing. It is a teaching example, not a production service.
Prerequisites: Python 3.10 or newer, a disposable virtual environment, and an isolated directory. Run everything on a local lab machine. Dependencies: argon2-cffi, installed in a virtual environment.
Installation: create a virtual environment, install the listed packages from a trusted index, and pin their versions in a lock file before any deployment.
```bash
python -m venv .venv
.venv/bin/activate
pip install argon2-cffi
```

The following python example keeps the secret out of source code by reading it from an environment variable. Do not replace the library call with a hand-written cryptographic routine.
```python
import os
from argon2 import PasswordHasher
from argon2.exceptions import VerifyMismatchError

ph = PasswordHasher(time_cost=3, memory_cost=65536, parallelism=2)
stored = ph.hash(os.environ["LAB_PASSWORD"])

def verify(candidate, encoded):
    try:
        return ph.verify(encoded, candidate)
    except VerifyMismatchError:
        return False

print("verifier length:", len(stored))
print("matches:", verify(os.environ["LAB_PASSWORD"], stored))
```

PasswordHasher creates a random salt and returns an encoded string that includes parameters. verify re-reads those parameters. The exception handler converts a mismatch into a false result without revealing which part failed.
Code validation status: NOT_TESTED in this vault. Any output described here is illustrative and was not captured from an executed run.
Execution: set the environment variable in the shell, save the file as hash_demo.py, and run it with the interpreter. Set LAB_PASSWORD to a synthetic long passphrase in the shell, install the package, then run python hash_demo.py.
Expected output format: Two lines: a verifier length and a boolean. The exact length depends on the library version, so treat it as illustrative.
Error handling: A missing LAB_PASSWORD raises KeyError. A wrong package name causes an import error. Both should be handled at service startup.
Security considerations: Never print the stored verifier or the environment variable in a real deployment. The printed length is only a sanity check.
Limitations: Parameters in a teaching example are modest. Production parameters must be measured on the target hardware.
Testing: Call verify with a different candidate and confirm that it returns False without raising.
Validate in stages. First check that the code parses. Second check a known-good synthetic input. Third check a wrong input and confirm denial. Fourth check malformed input and confirm a clean error rather than a stack trace. Parameters in a teaching example are modest. Production parameters must be measured on the target hardware. Record what you ran and what you observed. Do not describe output as captured unless you actually ran the commands in the target environment.
## 7. Design choices and comparisons

No authentication mechanism is free. The table compares the options that a designer usually considers when working on password storage and hashing.
| Option | Strength | Cost or limitation |
| --- | --- | --- |
| Plaintext | Trivial to implement | Catastrophic on any database leak |
| Fast general hash | Very fast | Billions of guesses offline |
| PBKDF2 | Standards based and widely available | Lower memory hardness than Argon2id |
| Argon2id | Memory hard and parameterised | Needs careful parameter tuning |

OWASP guidance and RFC 9106 both favour Argon2id for new deployments, while accepting bcrypt, scrypt, or PBKDF2 in existing systems with adequate parameters.
Choose the option that matches the threat model and the value of the protected asset. A low-value internal tool and a public banking service do not need the same assurance. Document the choice so that a future reviewer can understand why it was made.
Old and new mechanisms often coexist during migration. A dual-read period lets a verifier accept both formats while new records use the preferred one. OWASP guidance and RFC 9106 both favour Argon2id for new deployments, while accepting bcrypt, scrypt, or PBKDF2 in existing systems with adequate parameters. End the dual-read period on a dated plan, because a permanent fallback becomes the weakest path an attacker will choose.
## 8. Advanced topics and large-scale operation

Parameter selection is a benchmark exercise. Measure hash time on production-class hardware and choose the largest cost that keeps login latency acceptable.
Verifier upgrades are performed after a successful login, because the plaintext is available only at that moment.
A pepper stored in a hardware security module raises the bar when an attacker obtains only the database.
Password hashing does not stop credential stuffing. Rate limits, breach detection, and multi-factor authentication address that separate risk.
At large scale, the hard part is consistency. Many services must make the same decision with the same version of the policy and the same view of revoked or enrolled state. Teams solve this with shared libraries, central policy services, and versioned configuration. Each approach adds a dependency, so the dependency itself becomes part of the trust boundary and must be monitored.
Operational ownership is part of the design. Assign an owner to every policy, every registry, and every automation identity that participates in password storage and hashing. Record how a change is reviewed, how a rollback is performed, and how you will know that a rollout behaved as expected. Parameter selection is a benchmark exercise. Measure hash time on production-class hardware and choose the largest cost that keeps login latency acceptable.
## 9. Failure modes and recovery

When password storage and hashing fails, the impact is rarely limited to one login screen. After a leak, an attacker can test guesses offline at high speed if verifiers are weak. The impact grows with every account that reused a password elsewhere.
Recover in a deliberate order. First stop accepting the affected proof. Second, identify every decision that used it inside the exposure window. Third, revoke the affected credential or session and require re-enrollment where needed. Fourth, record the timeline in an incident ticket. Finally, change the control that allowed the failure, then test the change in the lab before returning to normal operation.
A failure is also a source of learning. Keep counters for rejected proofs, expired challenges, and verifier errors. A sudden change in any of these counters is often the earliest sign of an attack or a misconfiguration.
Connect this note to incident response before an incident happens. Decide who can stop accepting the affected proof, who can revoke credentials, and how you will identify decisions made inside the exposure window. After a leak, an attacker can test guesses offline at high speed if verifiers are weak. The impact grows with every account that reused a password elsewhere. Rehearse the sequence with synthetic data so that the real response is calm and repeatable.
## 10. Common mistakes and verification checklist

- Using SHA-256 or MD5 for password storage.
- Using one salt for every account.
- Logging the password on failed login to help debugging.
- Treating a successful decode of a token or certificate as a successful validation. Decoding only reads data, it does not prove trust.
- Reusing one secret across several systems. A single leak then affects every system that shares the secret.
- Assuming transport encryption removes the need for application-level checks. Encryption protects data in transit, not a decision made by the application.

Before you accept a design, ask the following questions in order. Each question should have a documented answer.
- Which exact evidence does the verifier check, and which fields does it ignore?
- Where is the freshness value created, stored, and expired?
- What happens when a required check fails or a dependency is unavailable?
- Can a proof captured from one session be used in another session?
- Does the audit record contain enough detail to reconstruct the decision without storing a secret?
Review cadence should match the rate of change in the surrounding system. Revisit this checklist after a library upgrade, a policy change, a new login interface, or any incident involving password storage and hashing. Keep the review short and recorded. A checklist that nobody uses is worse than no checklist, because it creates the impression of control without the substance.
## 11. Monitoring and useful signals

Authentication telemetry is a detection control. The following signals are worth recording for password storage and hashing.
- Distribution of stored verifier policy versions.
- Verification latency compared with the expected benchmark.
- Rate of failed verifications per identity.
- Count of verifiers upgraded after login.

Log structured events with a timestamp, a synthetic subject identifier, a result, a reason code, and a verifier identifier. Never log the secret itself. Correlate events by session or request identifier so that an analyst can follow one attempt from the first claim to the final decision.
Tune alerts before you enable them. Run each rule against a week of synthetic or historical lab events, measure how often it fires, and adjust the threshold so that an analyst can act on every alert. Distribution of stored verifier policy versions. is a useful starting signal, but it should be combined with context rather than used alone.
## 10. Relationship to other IAM topics

Authentication does not stand alone. The following notes in this domain explain neighbouring ideas in more detail.
- [[06-Salt-Pepper-and-Entropy]] — explains salts, peppers, and password entropy
- [[11-Argon2id-bcrypt-scrypt-PBKDF2]] — compares the four recommended functions
- [[09-Offline-Cracking-and-Online-Guessing]] — describes the attacks that slow hashes defend against

For material outside this domain, consult the Web Security notes on transport protections and the Cryptography notes on hashing and signatures. Those notes explain the primitives that this note uses but does not reimplement.
Suggested study sequence. Start with the fundamentals note in this category, then read the note on factors, and then follow the chain into the mechanism described here. After that, read the related note listed first above and work through any matching lab. The key idea to carry forward is this: Store only a slow salted verifier produced by a maintained password hashing library. Never store a plaintext password or a fast general-purpose hash. Return to the security analysis at the end, because it reads differently once you have seen the mechanism running.
Keep a small comparison table of your own as you study. Write one row for each mechanism you meet and record what evidence it uses, what it stores, what it sends over the network, and what happens when it fails. OWASP guidance and RFC 9106 both favour Argon2id for new deployments, while accepting bcrypt, scrypt, or PBKDF2 in existing systems with adequate parameters. Over time that table becomes a personal reference that is faster to consult than any single note.
Final check. Explain Password storage and hashing to an imaginary beginner in four sentences: what problem it solves, what evidence it checks, where the trust boundary lies, and what remains risky afterwards. If you cannot do that yet, reread sections one, three, and five. Those three sections carry most of the reasoning that the rest of the note applies.
## References

- [Argon2 specification](https://github.com/P-H-C/phc-winner-argon2/blob/master/argon2-specs.pdf) — PHC. Accessed 2026-11-27.

- [RFC 9106](https://www.rfc-editor.org/rfc/rfc9106) — IETF. Accessed 2026-11-27.

- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.

- [NIST SP 800-63B](https://pages.nist.gov/800-63-3/sp800-63b.html) — NIST. Accessed 2026-11-27.

- [bcrypt paper](https://www.usenix.org/legacy/event/usenix99/provos/provos.pdf) — USENIX. Accessed 2026-11-27.

- [Python hashlib documentation](https://docs.python.org/3/library/hashlib.html) — Python Software Foundation. Accessed 2026-11-27.
