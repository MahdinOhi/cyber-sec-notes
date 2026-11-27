---
title: Password Reuse and Stuffing
module: Identity and Access Management
category: Authentication
difficulty: Intermediate
tags:
  - iam
  - authentication
  - passwords
  - credential-stuffing
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Password Reuse and Stuffing

> [!info]+ Key idea
>
> Credential stuffing replays real username and password pairs from another breach. The defence is rate limiting, breach detection, multi-factor authentication, and unique passwords.

> [!warning]+ Authorized practice
>
> All examples in this note use synthetic identities and isolated lab systems. Never test authentication controls against systems you do not own or have written permission to assess. Never place a real password, token, private key, or recovery code in a note or a log.

## 1. Fundamentals and purpose

Authentication is the act of proving a claimed digital identity before a system grants access. This topic is one part of that problem, and this note explains it from first principles. Authorization decides what an authenticated party may do, so authentication must come first. Auditing also depends on it, because a log entry is only useful when the system knows which identity performed the action.
Password reuse means the same secret is used on more than one service. Credential stuffing is an automated attack that takes username and password pairs leaked from one service and tries them on other services. It succeeds because many people reuse credentials and because login endpoints often allow many attempts.
The general problem is trust across a boundary. A verifier cannot see the party on the other side of a connection, and it cannot assume that data arriving over a network is honest. It therefore needs evidence that it can check by itself. A leak from an unrelated website becomes a login attempt against your service. The passwords are not guesses, they are real values. Slow hashing does not help because the attacker already knows the password.
You meet password reuse and credential stuffing in public login endpoints, APIs with password grants, and any service that lacks robust rate limiting or bot detection. The design goal is always the same: make a legitimate proof easy to produce and check, while making a stolen, copied, or guessed proof useless to an attacker.
A synthetic log contains attempts from many source addresses against many accounts in a short window, each using a different password from a generated list. The detection rule groups by account and by client fingerprint, then raises a risk score after a threshold.
How to read this note: the sections move from fundamentals to internal structure, then to security analysis, a practical example, design comparisons, advanced operation, and finally detection. The same password reuse and credential stuffing scenario is used throughout so that you can follow one example end to end. Read the fundamentals first even if you already know the terminology, because the later sections assume the exact definitions given here.
After studying this note you should be able to define Password reuse and credential stuffing in your own words, name its main components, explain the checks that a verifier must perform, distinguish it from nearby mechanisms, and describe the signals that would show it is failing. Those outcomes matter more than memorising a list of terms, because the details of products change while the underlying reasoning stays stable.
## 2. Terminology and mental model

Precise words prevent design mistakes. The following terms are used throughout this note and in the rest of the Identity and Access Management module.
| Term | Meaning |
| --- | --- |
| Claim | A statement that a party makes about its identity, for example a user name or a certificate. |
| Verifier | The component that checks a claim and decides whether to accept it. |
| Trust boundary | A point where data crosses from one security domain to another and must be checked again. |
| Replay | The reuse of a valid proof at a later time by a party that did not create it. |
| Credential stuffing | Automated replay of leaked username and password pairs. |
| Password spraying | Trying a few common passwords against many accounts. |
| Breached credential | A pair exposed in a previous incident. |
| Bot detection | Signals that distinguish automation from a human user. |
| Rate limit | A control that caps attempts per source or account. |
| Account takeover | Unauthorised control of a legitimate account. |

A useful mental model has three roles. A claimant makes a claim. A verifier checks the claim. A trusted authority supplies whatever the verifier needs in order to check it, such as a public key, a policy, or a stored verifier. Think of each attempt as a pair of signals: something about the account and something about the source. Either signal alone is noisy, but together they can separate a real user from a distributed attack.
Map these roles onto a concrete system before you read further. In a small application the claimant is a browser, the verifier is a server, and the trusted authority is a local database. In a federated deployment the claimant is still a browser, but the verifier may be a relying party and the authority an identity provider. The responsibilities do not disappear when they move between machines, they only become easier to lose track of. This is why password reuse and credential stuffing is used in public login endpoints, APIs with password grants, and any service that lacks robust rate limiting or bot detection and why each deployment should name the component that owns each role.
## 3. Architecture and internal structure

The components below form a typical password reuse and credential stuffing arrangement. Real products add caching, queuing, and monitoring, but the logical responsibilities stay the same.
```mermaid
flowchart TD
  A["Login attempt"] --> B["Validate input size"]
  B --> C["Check rate limits"]
  C --> D["Check breached credential signal"]
  D --> E["Verify password with library"]
  E --> F{"Risk below threshold"}
  F -->|"yes"| G["Allow"]
  F -->|"no"| H["Deny and alert"]
```

The diagram below shows the components and the order of the checks. Expensive verification happens after cheap controls. A high-risk attempt can be denied or challenged before a session is created.
| Component | Responsibility |
| --- | --- |
| Login endpoint | Receives credential pairs. |
| Rate limiter | Caps attempts by source, account, and device signals. |
| Breach detector | Checks whether an account appears in known leak data. |
| Risk engine | Combines signals into a decision. |
| Audit pipeline | Stores attempt metadata for detection and response. |

A robust login pipeline applies cheap controls first. Input validation and rate limits run before the expensive password verification. The risk engine consumes metadata such as request rate, device fingerprint, and account age. Only after these checks should the verifier call the hashing library.
State is another important part of the design. Some state is long lived, such as an enrolled key or a stored verifier. Some state is short lived, such as a nonce, a challenge, or a session identifier. Short-lived state must expire on time and must be bound to the party that requested it. If it is not, an attacker can substitute their own value and reuse a proof that was meant for somebody else.
Dependencies deserve the same scrutiny as state. A verifier that needs a remote policy service, a shared secret store, or a revocation feed must decide what to do when that dependency is slow or unavailable. Credential pairs arrive from an untrusted network. Breach indicators arrive from an external service. Both must be treated as data, never as proof of identity. The session created after a successful attempt is the asset the attacker wants. A safe design makes the failure explicit, denies the decision when required data is missing, and records the reason so that an operator can distinguish an outage from an attack.
## 4. Step-by-step operation

The sequence below describes one normal run. Failure handling is described after the list.
1. An automated client submits a username and password pair.
2. The endpoint validates input size and format.
3. The rate limiter checks source, account, and fingerprint counters.
4. The breach detector checks a privacy-preserving indicator for the account.
5. The verifier calls the password hashing library if earlier checks pass.
6. The risk engine combines the signals and applies a policy.
7. The service logs a structured event and allows, challenges, or denies.
Every step that accepts external input is a checkpoint. A checkpoint that silently ignores bad input turns a safety mechanism into decoration. The verifier should reject the request, record a structured event, and continue with a default-deny decision. An attacker who avoids a single-source rate limit can still spray credentials across many accounts.
Order matters as much as presence. Cheap checks should run before expensive ones, and a check that establishes identity should run before a decision that uses that identity. A successful stuffing wave produces many account takeovers that look like normal logins, so post-login controls are essential.
## 5. Security analysis

Security analysis starts with the assets. The main protected asset or assets are account integrity and the confidentiality of accounts that reuse passwords. Secondary assets include the integrity of the decision, the freshness of each proof, and the audit record that describes the outcome.
- Confidentiality: the submitted password pair must not be readable by parties that only need to verify a proof.
- Integrity: an attacker must not be able to alter a claim, a challenge, or a decision without detection.
- Freshness: a proof captured today must not work again tomorrow.
- Accountability: the system must record which identity was accepted, when, and by which verifier.
- Availability: a legitimate user must not be locked out by an attacker sending malformed requests.

STRIDE is a useful checklist because it asks a different question for each threat category. The table applies it to password reuse and credential stuffing.
| Category | Question | Concrete risk and control |
| --- | --- | --- |
| Spoofing | Can leaked pairs be replayed successfully? | Screen for breached credentials and require multi-factor authentication. |
| Tampering | Can a client forge device signals? | Treat client signals as hints and keep authoritative counters server-side. |
| Repudiation | Can a wave of attempts be reconstructed? | Log request metadata with synthetic identifiers. |
| Information disclosure | Can a breach lookup reveal account membership? | Use a privacy-preserving lookup protocol. |
| Denial of service | Can rate limiting lock out real users? | Apply limits to sources and use challenges rather than hard locks for accounts. |
| Elevation of privilege | Can one takeover reach admin functions? | Enforce step-up and least privilege after login. |

Trust boundaries occur where the claimant sends data to the verifier, where the verifier reads stored state, and where a decision is passed to an application. Credential pairs arrive from an untrusted network. Breach indicators arrive from an external service. Both must be treated as data, never as proof of identity. The session created after a successful attempt is the asset the attacker wants.
The controls below are the ones that matter most in practice.
- Require unique passwords and support password managers.
- Apply layered rate limits by source, account, and device signal.
- Detect breached credentials with a privacy-preserving lookup.
- Make multi-factor authentication mandatory for privileged accounts.
- Alert on many account failures from one fingerprint and many fingerprints against one account.

Residual risk remains after all controls are applied. A determined attacker can rotate sources slowly. Behavioural detection and multi-factor authentication reduce the value of each successful guess.
Risk acceptance should be written down. Name the asset, the threat that remains, the control that was chosen, and the reason the remaining exposure is acceptable. Layered controls work better than one strong control. Multi-factor authentication is the most reliable single addition. Review that decision when the system changes, because a control that was adequate for one deployment may be inadequate after a new interface or a new identity store is added.
## 6. Practical implementation

Purpose: the example shows a small, readable implementation of the core check used by password reuse and credential stuffing. It is a teaching example, not a production service.
Prerequisites: Python 3.10 or newer, a disposable virtual environment, and an isolated directory. Run everything on a local lab machine. Dependencies: Python standard library only.
Installation: create a virtual environment, install the listed packages from a trusted index, and pin their versions in a lock file before any deployment.
```bash
python -m venv .venv
.venv/bin/activate
pip install 
```

The following python example keeps the secret out of source code by reading it from an environment variable. Do not replace the library call with a hand-written cryptographic routine.
```python
from collections import Counter, defaultdict

EVENTS = [
    ("src-1", "lab-alice", False),
    ("src-1", "lab-bob", False),
    ("src-2", "lab-alice", False),
    ("src-2", "lab-alice", True),
]

def detect(events, threshold=3):
    by_source = Counter()
    by_account = Counter()
    for source, subject, ok in events:
        if ok:
            continue
        by_source[source] += 1
        by_account[subject] += 1
    flags = defaultdict(list)
    for source, count in by_source.items():
        if count >= threshold:
            flags[source].append("many failures from source")
    for subject, count in by_account.items():
        if count >= threshold:
            flags[subject].append("many failures on account")
    return dict(flags)

print(detect(EVENTS, threshold=2))
```

The function counts failures by source and by account. Successes are excluded so that a legitimate user does not raise an alert. Thresholds are lab values and must be tuned.
Code validation status: NOT_TESTED in this vault. Any output described here is illustrative and was not captured from an executed run.
Execution: set the environment variable in the shell, save the file as stuffing_detector.py, and run it with the interpreter. Save as stuffing_detector.py and run python stuffing_detector.py with no environment variables.
Expected output format: A dictionary of synthetic source or account identifiers to a list of reason strings.
Error handling: Malformed events raise ValueError or TypeError. Validate event shape at the log ingestion boundary.
Security considerations: Use synthetic identifiers only. Never include raw passwords or real IP addresses in analytic examples.
Limitations: This is a batch illustration. A production detector streams events and uses more signals.
Testing: Add three failures from the same synthetic source and confirm that the source appears in the returned flags.
Validate in stages. First check that the code parses. Second check a known-good synthetic input. Third check a wrong input and confirm denial. Fourth check malformed input and confirm a clean error rather than a stack trace. This is a batch illustration. A production detector streams events and uses more signals. Record what you ran and what you observed. Do not describe output as captured unless you actually ran the commands in the target environment.
## 7. Design choices and comparisons

No authentication mechanism is free. The table compares the options that a designer usually considers when working on password reuse and credential stuffing.
| Option | Strength | Cost or limitation |
| --- | --- | --- |
| Per-account lockout | Simple | Attackers can weaponise it to lock users out |
| Per-source rate limit | Blocks single-source automation | Botnets rotate sources |
| Fingerprint risk scoring | Catches distributed attempts | Client signals can be spoofed |
| Multi-factor authentication | Neutralises most replayed passwords | Adds user friction and recovery needs |

Layered controls work better than one strong control. Multi-factor authentication is the most reliable single addition.
Choose the option that matches the threat model and the value of the protected asset. A low-value internal tool and a public banking service do not need the same assurance. Document the choice so that a future reviewer can understand why it was made.
Old and new mechanisms often coexist during migration. A dual-read period lets a verifier accept both formats while new records use the preferred one. Layered controls work better than one strong control. Multi-factor authentication is the most reliable single addition. End the dual-read period on a dated plan, because a permanent fallback becomes the weakest path an attacker will choose.
## 8. Advanced topics and large-scale operation

Breach lookup protocols allow a client to ask whether a password prefix appears in a corpus without sending the full password.
Impossible travel detection compares geography between consecutive logins, but VPNs and mobile networks create false positives.
Credential stuffing often targets account recovery endpoints because those endpoints may be less protected than login.
Detection rules should be versioned and tested against replayed synthetic event sets before deployment.
At large scale, the hard part is consistency. Many services must make the same decision with the same version of the policy and the same view of revoked or enrolled state. Teams solve this with shared libraries, central policy services, and versioned configuration. Each approach adds a dependency, so the dependency itself becomes part of the trust boundary and must be monitored.
Operational ownership is part of the design. Assign an owner to every policy, every registry, and every automation identity that participates in password reuse and credential stuffing. Record how a change is reviewed, how a rollback is performed, and how you will know that a rollout behaved as expected. Breach lookup protocols allow a client to ask whether a password prefix appears in a corpus without sending the full password.
## 9. Attack profile

### Objective

Take over accounts by replaying username and password pairs that were exposed in another service's breach.

### Prerequisites

A list of leaked pairs, a target service that accepts passwords, and an authorized lab environment. No prior access to the target account is required.

### Mechanism

Automation submits each pair to the login endpoint. Because the passwords are real values rather than guesses, slow hashing does not stop the attempt. Attackers rotate sources to avoid simple rate limits.

### Impact

Account takeover, exposure of private data, and reuse of the same credentials on other systems.

### Detection

Alert on many failures by source and account, many accounts touched by one source, and successful logins from new fingerprints after a failure wave.

### Prevention

Unique passwords, breach screening with a privacy-preserving lookup, layered rate limits, and multi-factor authentication.

### Log evidence

Record timestamp, synthetic subject, result, reason code, source signal, and request identifier. Never record the submitted pair.

Worked lab view. In an authorized lab, reproduce the attack with synthetic accounts and record which signal appears first. Then apply one prevention control at a time and observe which part of the mechanism breaks. This turns the abstract description above into a concrete causal chain that you can explain to somebody else.
Defensive ordering. Prevention is cheaper than detection, and detection is cheaper than recovery. Unique passwords, breach screening with a privacy-preserving lookup, layered rate limits, and multi-factor authentication. Keep that order in mind when you review a design, and ask whether a control fails closed. A control that leaves access open when it breaks is worse than one that causes a short outage.
Reporting and evidence. Record timestamp, synthetic subject, result, reason code, source signal, and request identifier. Never record the submitted pair. Preserve those fields with a clear retention period and restrict who can change them. An investigation that cannot reconstruct the attack path will also fail to prove that a fix worked.
Residual exposure. Even with all controls in place, a determined attacker may find a path that was not modelled. A determined attacker can rotate sources slowly. Behavioural detection and multi-factor authentication reduce the value of each successful guess. Treat the attack profile as a living document and update it when the protocol, the product, or the observed threat changes.
Practice loop. Run the lab version of this attack twice. On the first run, change nothing and record the evidence that appears. On the second run, enable one prevention control and record which step of the mechanism no longer works. Take over accounts by replaying username and password pairs that were exposed in another service's breach. This comparison is the cleanest way to learn why a control matters, and it gives you a short story you can tell when explaining the attack to a colleague.
## 10. Relationship to other IAM topics

Authentication does not stand alone. The following notes in this domain explain neighbouring ideas in more detail.
- [[07-Password-Policies]] — reduces reuse through better password choices
- [[09-Offline-Cracking-and-Online-Guessing]] — contrasts offline and online attack economics
- [[10-Password-Reset-Security]] — protects the recovery path that attackers also target

For material outside this domain, consult the Web Security notes on transport protections and the Cryptography notes on hashing and signatures. Those notes explain the primitives that this note uses but does not reimplement.
Suggested study sequence. Start with the fundamentals note in this category, then read the note on factors, and then follow the chain into the mechanism described here. After that, read the related note listed first above and work through any matching lab. The key idea to carry forward is this: Credential stuffing replays real username and password pairs from another breach. The defence is rate limiting, breach detection, multi-factor authentication, and unique passwords. Return to the security analysis at the end, because it reads differently once you have seen the mechanism running.
Keep a small comparison table of your own as you study. Write one row for each mechanism you meet and record what evidence it uses, what it stores, what it sends over the network, and what happens when it fails. Layered controls work better than one strong control. Multi-factor authentication is the most reliable single addition. Over time that table becomes a personal reference that is faster to consult than any single note.
Final check. Explain Password reuse and credential stuffing to an imaginary beginner in four sentences: what problem it solves, what evidence it checks, where the trust boundary lies, and what remains risky afterwards. If you cannot do that yet, reread sections one, three, and five. Those three sections carry most of the reasoning that the rest of the note applies.
## References

- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.

- [NIST SP 800-63B](https://pages.nist.gov/800-63-3/sp800-63b.html) — NIST. Accessed 2026-11-27.

- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE. Accessed 2026-11-27.

- [CVE Program](https://cve.org/) — MITRE. Accessed 2026-11-27.

- [RFC 7617](https://www.rfc-editor.org/rfc/rfc7617) — IETF. Accessed 2026-11-27.

- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
