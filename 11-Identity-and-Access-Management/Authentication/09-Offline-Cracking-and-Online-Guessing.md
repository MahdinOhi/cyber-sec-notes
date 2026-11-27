---
title: Offline Cracking and Online Guessing
module: Identity and Access Management
category: Authentication
difficulty: Intermediate
tags:
  - iam
  - authentication
  - passwords
  - attacks
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Offline Cracking and Online Guessing

> [!info]+ Key idea
>
> Offline guessing attacks a stolen verifier at the attacker's own speed. Online guessing attacks a live endpoint at a rate the defender controls. Different controls stop each one.

> [!warning]+ Authorized practice
>
> All examples in this note use synthetic identities and isolated lab systems. Never test authentication controls against systems you do not own or have written permission to assess. Never place a real password, token, private key, or recovery code in a note or a log.

## 1. Fundamentals and purpose

Authentication is the act of proving a claimed digital identity before a system grants access. This topic is one part of that problem, and this note explains it from first principles. Authorization decides what an authenticated party may do, so authentication must come first. Auditing also depends on it, because a log entry is only useful when the system knows which identity performed the action.
Offline cracking is the process of testing candidate passwords against a stolen verifier on hardware controlled by the attacker. Online guessing is the process of submitting candidates to a live verifier. The first is limited by hash cost and leak access. The second is limited by rate limits, lockout, and detection.
The general problem is trust across a boundary. A verifier cannot see the party on the other side of a connection, and it cannot assume that data arriving over a network is honest. It therefore needs evidence that it can check by itself. Teams often apply the wrong control. A slower hash does not stop an attacker making requests to a live login page. Rate limiting does not help once the database has leaked. The threat model must distinguish the two cases.
You meet offline cracking and online guessing in incident response after a database leak, login endpoint hardening, password policy review, and red team exercises in authorized labs. The design goal is always the same: make a legitimate proof easy to produce and check, while making a stolen, copied, or guessed proof useless to an attacker.
In a lab, one exercise measures how many synthetic guesses a slow verifier permits in a fixed time budget. A second exercise submits guesses to a local endpoint with a per-source limiter and shows how the limiter changes the attempt count.
How to read this note: the sections move from fundamentals to internal structure, then to security analysis, a practical example, design comparisons, advanced operation, and finally detection. The same offline cracking and online guessing scenario is used throughout so that you can follow one example end to end. Read the fundamentals first even if you already know the terminology, because the later sections assume the exact definitions given here.
After studying this note you should be able to define Offline cracking and online guessing in your own words, name its main components, explain the checks that a verifier must perform, distinguish it from nearby mechanisms, and describe the signals that would show it is failing. Those outcomes matter more than memorising a list of terms, because the details of products change while the underlying reasoning stays stable.
## 2. Terminology and mental model

Precise words prevent design mistakes. The following terms are used throughout this note and in the rest of the Identity and Access Management module.
| Term | Meaning |
| --- | --- |
| Claim | A statement that a party makes about its identity, for example a user name or a certificate. |
| Verifier | The component that checks a claim and decides whether to accept it. |
| Trust boundary | A point where data crosses from one security domain to another and must be checked again. |
| Replay | The reuse of a valid proof at a later time by a party that did not create it. |
| Offline attack | Guessing against a stolen verifier without contacting the service. |
| Online attack | Guessing against a live service. |
| Hash rate | The number of guesses an attacker can test per unit of time. |
| Rate limit | A server control that caps the number of attempts. |
| Dictionary attack | Guessing from a list of likely passwords. |
| Credential stuffing | Reusing known pairs rather than guessing new ones. |

A useful mental model has three roles. A claimant makes a claim. A verifier checks the claim. A trusted authority supplies whatever the verifier needs in order to check it, such as a public key, a policy, or a stored verifier. The attacker's cost per guess is the central variable. Offline cost is set by the hashing function and hardware. Online cost is set by network round trips and defender controls.
Map these roles onto a concrete system before you read further. In a small application the claimant is a browser, the verifier is a server, and the trusted authority is a local database. In a federated deployment the claimant is still a browser, but the verifier may be a relying party and the authority an identity provider. The responsibilities do not disappear when they move between machines, they only become easier to lose track of. This is why offline cracking and online guessing is used in incident response after a database leak, login endpoint hardening, password policy review, and red team exercises in authorized labs and why each deployment should name the component that owns each role.
## 3. Architecture and internal structure

The components below form a typical offline cracking and online guessing arrangement. Real products add caching, queuing, and monitoring, but the logical responsibilities stay the same.
```mermaid
flowchart TD
  A["Attacker obtains verifier copy"] --> B["Offline guessing on own hardware"]
  C["Attacker sends guesses to endpoint"] --> D["Rate limit and detection"]
  B --> E["Slow hash raises cost"]
  D --> F["Limit raises cost"]
```

The diagram below shows the components and the order of the checks. The two attack paths are separate. The controls act at different places and must both be present.
| Component | Responsibility |
| --- | --- |
| Credential store | Holds verifiers that may be stolen. |
| Hashing library | Sets the offline cost per guess. |
| Login endpoint | Receives online guesses. |
| Rate limiter | Caps online attempts. |
| Detection pipeline | Finds patterns that indicate guessing. |

Defence has two layers. At rest, verifiers use a memory-hard function with tuned parameters and unique salts. At runtime, the endpoint validates input, applies layered limits, and records structured metadata. Neither layer substitutes for the other.
State is another important part of the design. Some state is long lived, such as an enrolled key or a stored verifier. Some state is short lived, such as a nonce, a challenge, or a session identifier. Short-lived state must expire on time and must be bound to the party that requested it. If it is not, an attacker can substitute their own value and reuse a proof that was meant for somebody else.
Dependencies deserve the same scrutiny as state. A verifier that needs a remote policy service, a shared secret store, or a revocation feed must decide what to do when that dependency is slow or unavailable. A database leak crosses the boundary from trusted storage to attacker control. Live guesses cross the network boundary into the endpoint. Both require separate logging and separate controls. A safe design makes the failure explicit, denies the decision when required data is missing, and records the reason so that an operator can distinguish an outage from an attack.
## 4. Step-by-step operation

The sequence below describes one normal run. Failure handling is described after the list.
1. An attacker obtains a copy of stored verifiers, or chooses to attack a live endpoint.
2. For offline work, the attacker tests candidates using the parameters stored with each verifier.
3. For online work, the attacker submits candidates through the public interface.
4. The endpoint applies input validation and layered rate limits.
5. The verifier checks candidates only if earlier controls allow the request.
6. The detection pipeline groups failures by source and account.
7. The service records outcomes and alerts on suspicious patterns.
Every step that accepts external input is a checkpoint. A checkpoint that silently ignores bad input turns a safety mechanism into decoration. The verifier should reject the request, record a structured event, and continue with a default-deny decision. Confusing the two attack modes leads to controls that do not address the actual path.
Order matters as much as presence. Cheap checks should run before expensive ones, and a check that establishes identity should run before a decision that uses that identity. Recovered passwords are commonly reused elsewhere, so the impact of one leak spreads beyond the original service.
## 5. Security analysis

Security analysis starts with the assets. The main protected asset or assets are password verifiers and the integrity of the live login endpoint. Secondary assets include the integrity of the decision, the freshness of each proof, and the audit record that describes the outcome.
- Confidentiality: stolen verifiers and submitted candidate passwords must not be readable by parties that only need to verify a proof.
- Integrity: an attacker must not be able to alter a claim, a challenge, or a decision without detection.
- Freshness: a proof captured today must not work again tomorrow.
- Accountability: the system must record which identity was accepted, when, and by which verifier.
- Availability: a legitimate user must not be locked out by an attacker sending malformed requests.

STRIDE is a useful checklist because it asks a different question for each threat category. The table applies it to offline cracking and online guessing.
| Category | Question | Concrete risk and control |
| --- | --- | --- |
| Spoofing | Can guessed passwords produce valid sessions? | Use multi-factor authentication and rate limits. |
| Tampering | Can an attacker alter stored parameters to speed cracking? | Protect verifier integrity and monitor changes. |
| Repudiation | Can a guessing wave be reconstructed? | Log attempt metadata without candidate values. |
| Information disclosure | Can a leak expose verifiers? | Restrict store access and encrypt backups at rest. |
| Denial of service | Can guessing exhaust verifier CPU? | Rate limit before hashing and cap input size. |
| Elevation of privilege | Can a cracked admin password spread laterally? | Use unique credentials and privileged access controls. |

Trust boundaries occur where the claimant sends data to the verifier, where the verifier reads stored state, and where a decision is passed to an application. A database leak crosses the boundary from trusted storage to attacker control. Live guesses cross the network boundary into the endpoint. Both require separate logging and separate controls.
The controls below are the ones that matter most in practice.
- Use Argon2id with parameters measured on target hardware.
- Apply layered rate limits before the hashing step.
- Detect many failures by source and by account.
- Require multi-factor authentication for high-value accounts.
- Plan for credential rotation after any verifier leak.

Residual risk remains after all controls are applied. A sufficiently long offline attack may still recover weak passwords. The goal is to raise cost beyond the attacker's value and to detect use of any recovered value.
Risk acceptance should be written down. Name the asset, the threat that remains, the control that was chosen, and the reason the remaining exposure is acceptable. Use both families of control. Hashing protects a leaked store, while limits and multi-factor authentication protect a live endpoint. Review that decision when the system changes, because a control that was adequate for one deployment may be inadequate after a new interface or a new identity store is added.
## 6. Practical implementation

Purpose: the example shows a small, readable implementation of the core check used by offline cracking and online guessing. It is a teaching example, not a production service.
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
import time

class Limiter:
    def __init__(self, limit, window):
        self.limit = limit
        self.window = window
        self.hits = defaultdict(list)

    def allow(self, key, now=None):
        now = now or time.time()
        hits = self.hits[key]
        recent = [t for t in hits if now - t < self.window]
        if len(recent) >= self.limit:
            self.hits[key] = recent
            return False
        recent.append(now)
        self.hits[key] = recent
        return True

limiter = Limiter(limit=3, window=60)
print([limiter.allow("src-lab", now=100) for _ in range(4)])
```

A fixed window limiter tracks attempts per key. Supplying an explicit now value makes the example deterministic and testable without waiting.
Code validation status: NOT_TESTED in this vault. Any output described here is illustrative and was not captured from an executed run.
Execution: set the environment variable in the shell, save the file as rate_budget.py, and run it with the interpreter. Save as rate_budget.py and run python rate_budget.py. The fourth attempt should be denied.
Expected output format: A list of four booleans where the last value is False.
Error handling: A missing key raises no error because defaultdict creates one. Validate that the key is a synthetic identifier before use.
Security considerations: Rate limit by source and account together. Never use a raw password as a key.
Limitations: A fixed window has boundary effects. Production limiters use sliding windows or token buckets.
Testing: Call allow with a now value beyond the window and confirm that attempts are permitted again.
Validate in stages. First check that the code parses. Second check a known-good synthetic input. Third check a wrong input and confirm denial. Fourth check malformed input and confirm a clean error rather than a stack trace. A fixed window has boundary effects. Production limiters use sliding windows or token buckets. Record what you ran and what you observed. Do not describe output as captured unless you actually ran the commands in the target environment.
## 7. Design choices and comparisons

No authentication mechanism is free. The table compares the options that a designer usually considers when working on offline cracking and online guessing.
| Option | Strength | Cost or limitation |
| --- | --- | --- |
| Fast hash | Low server cost | Cheap offline guessing after a leak |
| Slow memory-hard hash | Expensive offline guessing | Higher login CPU cost |
| Per-source limit | Blocks single-source guessing | Botnets rotate sources |
| Multi-factor authentication | Neutralises a guessed password | Recovery and enrollment complexity |

Use both families of control. Hashing protects a leaked store, while limits and multi-factor authentication protect a live endpoint.
Choose the option that matches the threat model and the value of the protected asset. A low-value internal tool and a public banking service do not need the same assurance. Document the choice so that a future reviewer can understand why it was made.
Old and new mechanisms often coexist during migration. A dual-read period lets a verifier accept both formats while new records use the preferred one. Use both families of control. Hashing protects a leaked store, while limits and multi-factor authentication protect a live endpoint. End the dual-read period on a dated plan, because a permanent fallback becomes the weakest path an attacker will choose.
## 8. Advanced topics and large-scale operation

Benchmark hashing parameters on the same class of hardware used in production so that cost estimates are meaningful.
Attackers parallelise offline work across GPUs or specialised hardware, which is why memory hardness matters.
Online guessing can be slowed by progressive delays and challenges, but hard locks create denial-of-service risk.
After a leak, force a reset for accounts whose verifiers are weak even if no misuse is yet observed.
At large scale, the hard part is consistency. Many services must make the same decision with the same version of the policy and the same view of revoked or enrolled state. Teams solve this with shared libraries, central policy services, and versioned configuration. Each approach adds a dependency, so the dependency itself becomes part of the trust boundary and must be monitored.
Operational ownership is part of the design. Assign an owner to every policy, every registry, and every automation identity that participates in offline cracking and online guessing. Record how a change is reviewed, how a rollback is performed, and how you will know that a rollout behaved as expected. Benchmark hashing parameters on the same class of hardware used in production so that cost estimates are meaningful.
## 9. Attack profile

### Objective

Recover passwords from stolen verifiers offline or guess them against a live endpoint until a valid credential is found.

### Prerequisites

For offline work, a copy of stored verifiers and guessing hardware. For online work, a reachable login endpoint and an authorized lab. No real user data is used in this note.

### Mechanism

Offline attackers test candidates locally at a rate set by the hash function. Online attackers submit candidates through the public interface at a rate set by the defender's controls.

### Impact

Recovered passwords enable account takeover and lateral reuse. Large recoveries can affect many systems at once.

### Detection

Monitor guessing patterns on live endpoints, database access anomalies that precede a leak, and credential use after an incident.

### Prevention

Memory-hard password hashing for offline resistance, layered rate limits and multi-factor authentication for online resistance, and rotation after a leak.

### Log evidence

Record attempt metadata and reason codes without candidate passwords. Preserve database access logs for leak investigation.

Worked lab view. In an authorized lab, reproduce the attack with synthetic accounts and record which signal appears first. Then apply one prevention control at a time and observe which part of the mechanism breaks. This turns the abstract description above into a concrete causal chain that you can explain to somebody else.
Defensive ordering. Prevention is cheaper than detection, and detection is cheaper than recovery. Memory-hard password hashing for offline resistance, layered rate limits and multi-factor authentication for online resistance, and rotation after a leak. Keep that order in mind when you review a design, and ask whether a control fails closed. A control that leaves access open when it breaks is worse than one that causes a short outage.
Reporting and evidence. Record attempt metadata and reason codes without candidate passwords. Preserve database access logs for leak investigation. Preserve those fields with a clear retention period and restrict who can change them. An investigation that cannot reconstruct the attack path will also fail to prove that a fix worked.
Residual exposure. Even with all controls in place, a determined attacker may find a path that was not modelled. A sufficiently long offline attack may still recover weak passwords. The goal is to raise cost beyond the attacker's value and to detect use of any recovered value. Treat the attack profile as a living document and update it when the protocol, the product, or the observed threat changes.
Practice loop. Run the lab version of this attack twice. On the first run, change nothing and record the evidence that appears. On the second run, enable one prevention control and record which step of the mechanism no longer works. Recover passwords from stolen verifiers offline or guess them against a live endpoint until a valid credential is found. This comparison is the cleanest way to learn why a control matters, and it gives you a short story you can tell when explaining the attack to a colleague.
## 10. Relationship to other IAM topics

Authentication does not stand alone. The following notes in this domain explain neighbouring ideas in more detail.
- [[05-Password-Storage-and-Hashing]] — explains slow verifiers
- [[08-Password-Reuse-and-Stuffing]] — covers replay of real pairs
- [[11-Argon2id-bcrypt-scrypt-PBKDF2]] — compares functions by offline cost

For material outside this domain, consult the Web Security notes on transport protections and the Cryptography notes on hashing and signatures. Those notes explain the primitives that this note uses but does not reimplement.
Suggested study sequence. Start with the fundamentals note in this category, then read the note on factors, and then follow the chain into the mechanism described here. After that, read the related note listed first above and work through any matching lab. The key idea to carry forward is this: Offline guessing attacks a stolen verifier at the attacker's own speed. Online guessing attacks a live endpoint at a rate the defender controls. Different controls stop each one. Return to the security analysis at the end, because it reads differently once you have seen the mechanism running.
Keep a small comparison table of your own as you study. Write one row for each mechanism you meet and record what evidence it uses, what it stores, what it sends over the network, and what happens when it fails. Use both families of control. Hashing protects a leaked store, while limits and multi-factor authentication protect a live endpoint. Over time that table becomes a personal reference that is faster to consult than any single note.
Final check. Explain Offline cracking and online guessing to an imaginary beginner in four sentences: what problem it solves, what evidence it checks, where the trust boundary lies, and what remains risky afterwards. If you cannot do that yet, reread sections one, three, and five. Those three sections carry most of the reasoning that the rest of the note applies.
## References

- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.

- [Argon2 specification](https://github.com/P-H-C/phc-winner-argon2/blob/master/argon2-specs.pdf) — PHC. Accessed 2026-11-27.

- [RFC 9106](https://www.rfc-editor.org/rfc/rfc9106) — IETF. Accessed 2026-11-27.

- [NIST SP 800-63B](https://pages.nist.gov/800-63-3/sp800-63b.html) — NIST. Accessed 2026-11-27.

- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE. Accessed 2026-11-27.
