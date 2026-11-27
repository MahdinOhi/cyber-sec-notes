---
title: Brute-Force and Spraying
module: Identity and Access Management
category: Authentication
difficulty: Intermediate
tags:
  - iam
  - authentication
  - attacks
  - passwords
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Brute-Force and Spraying

> [!info]+ Key idea
>
> Brute force tries many passwords against one account. Spraying tries a few common passwords against many accounts. Both are online guessing attacks controlled by rate limits and detection.

> [!warning]+ Authorized practice
>
> All examples in this note use synthetic identities and isolated lab systems. Never test authentication controls against systems you do not own or have written permission to assess. Never place a real password, token, private key, or recovery code in a note or a log.

## 1. Fundamentals and purpose

Authentication is the act of proving a claimed digital identity before a system grants access. This topic is one part of that problem, and this note explains it from first principles. Authorization decides what an authenticated party may do, so authentication must come first. Auditing also depends on it, because a log entry is only useful when the system knows which identity performed the action.
A brute-force attack submits many candidate passwords against one or a few accounts until one succeeds. Password spraying reverses the shape by trying a small set of common passwords across many accounts to avoid triggering per-account lockout. Both attacks target a live login endpoint.
The general problem is trust across a boundary. A verifier cannot see the party on the other side of a connection, and it cannot assume that data arriving over a network is honest. It therefore needs evidence that it can check by itself. Login endpoints are public by design, so an attacker can make requests without any prior access. Without layered limits, a small list of likely passwords can compromise several accounts in minutes.
You meet brute-force and spraying in web login forms, remote access portals, API password grants, and recovery endpoints in authorized test labs. The design goal is always the same: make a legitimate proof easy to produce and check, while making a stolen, copied, or guessed proof useless to an attacker.
In an isolated lab, a synthetic script tries three common passwords against a list of generated accounts. The detector groups failures by source and account and raises an alert after a threshold. No real accounts or networks are involved.
How to read this note: the sections move from fundamentals to internal structure, then to security analysis, a practical example, design comparisons, advanced operation, and finally detection. The same brute-force and spraying scenario is used throughout so that you can follow one example end to end. Read the fundamentals first even if you already know the terminology, because the later sections assume the exact definitions given here.
After studying this note you should be able to define Brute-force and password spraying in your own words, name its main components, explain the checks that a verifier must perform, distinguish it from nearby mechanisms, and describe the signals that would show it is failing. Those outcomes matter more than memorising a list of terms, because the details of products change while the underlying reasoning stays stable.
## 2. Terminology and mental model

Precise words prevent design mistakes. The following terms are used throughout this note and in the rest of the Identity and Access Management module.
| Term | Meaning |
| --- | --- |
| Claim | A statement that a party makes about its identity, for example a user name or a certificate. |
| Verifier | The component that checks a claim and decides whether to accept it. |
| Trust boundary | A point where data crosses from one security domain to another and must be checked again. |
| Replay | The reuse of a valid proof at a later time by a party that did not create it. |
| Brute force | Many guesses against one account. |
| Password spraying | Few guesses against many accounts. |
| Lockout threshold | The number of failures before an account is restricted. |
| Backoff | Increasing delay after repeated failures. |
| Source signal | An identifier describing where a request came from. |
| False positive | A legitimate user incorrectly flagged as an attacker. |

A useful mental model has three roles. A claimant makes a claim. A verifier checks the claim. A trusted authority supplies whatever the verifier needs in order to check it, such as a public key, a policy, or a stored verifier. The defender controls attempt cost. Every control that raises the cost of one guess reduces the attacker's expected success within a fixed time window.
Map these roles onto a concrete system before you read further. In a small application the claimant is a browser, the verifier is a server, and the trusted authority is a local database. In a federated deployment the claimant is still a browser, but the verifier may be a relying party and the authority an identity provider. The responsibilities do not disappear when they move between machines, they only become easier to lose track of. This is why brute-force and spraying is used in web login forms, remote access portals, API password grants, and recovery endpoints in authorized test labs and why each deployment should name the component that owns each role.
## 3. Architecture and internal structure

The components below form a typical brute-force and spraying arrangement. Real products add caching, queuing, and monitoring, but the logical responsibilities stay the same.
```mermaid
flowchart TD
  A["Attempt arrives"] --> B["Validate input size"]
  B --> C["Check source rate"]
  C --> D["Check account rate"]
  D --> E{"Above threshold"}
  E -->|"yes"| F["Challenge or delay"]
  E -->|"no"| G["Verify password"]
  G --> H["Record result"]
```

The diagram below shows the components and the order of the checks. Rate checks run before password verification. This keeps CPU cost low during an attack and makes the attacker pay network cost per guess.
| Component | Responsibility |
| --- | --- |
| Login endpoint | Accepts credential attempts. |
| Rate limiter | Caps attempts by source and account. |
| Risk engine | Combines signals into a decision. |
| Challenge service | Adds friction such as a puzzle after failures. |
| Detection pipeline | Groups attempts and raises alerts. |

A safe design applies cheap checks first. Validate input size, apply per-source and per-account limits, then call the password hashing library. Hard account lockout creates a denial-of-service risk, so progressive delay and challenges are often better for user accounts.
State is another important part of the design. Some state is long lived, such as an enrolled key or a stored verifier. Some state is short lived, such as a nonce, a challenge, or a session identifier. Short-lived state must expire on time and must be bound to the party that requested it. If it is not, an attacker can substitute their own value and reuse a proof that was meant for somebody else.
Dependencies deserve the same scrutiny as state. A verifier that needs a remote policy service, a shared secret store, or a revocation feed must decide what to do when that dependency is slow or unavailable. Attempts arrive from an untrusted network. Source signals may be manipulated through proxies. Counts and decisions must remain server-side. A safe design makes the failure explicit, denies the decision when required data is missing, and records the reason so that an operator can distinguish an outage from an attack.
## 4. Step-by-step operation

The sequence below describes one normal run. Failure handling is described after the list.
1. An attacker selects accounts and a password list.
2. Requests arrive at the public login endpoint.
3. The endpoint validates input size and format.
4. The limiter checks source and account counters.
5. If allowed, the verifier calls the password hashing library.
6. The detector groups failures by source, account, and fingerprint.
7. The service applies a challenge, delay, or denial as policy requires.
Every step that accepts external input is a checkpoint. A checkpoint that silently ignores bad input turns a safety mechanism into decoration. The verifier should reject the request, record a structured event, and continue with a default-deny decision. Overly aggressive account lockout lets an attacker deny service to legitimate users.
Order matters as much as presence. Cheap checks should run before expensive ones, and a check that establishes identity should run before a decision that uses that identity. A successful guessing campaign produces valid sessions that look normal, so post-login monitoring remains necessary.
## 5. Security analysis

Security analysis starts with the assets. The main protected asset or assets are account access and availability of the login service. Secondary assets include the integrity of the decision, the freshness of each proof, and the audit record that describes the outcome.
- Confidentiality: the submitted passwords in the attempt stream must not be readable by parties that only need to verify a proof.
- Integrity: an attacker must not be able to alter a claim, a challenge, or a decision without detection.
- Freshness: a proof captured today must not work again tomorrow.
- Accountability: the system must record which identity was accepted, when, and by which verifier.
- Availability: a legitimate user must not be locked out by an attacker sending malformed requests.

STRIDE is a useful checklist because it asks a different question for each threat category. The table applies it to brute-force and spraying.
| Category | Question | Concrete risk and control |
| --- | --- | --- |
| Spoofing | Can guessed passwords create valid sessions? | Rate limit and require multi-factor authentication. |
| Tampering | Can counters be reset by the attacker? | Keep counters server-side and keyed by trusted signals. |
| Repudiation | Can a guessing wave be reconstructed? | Log attempt metadata with reason codes. |
| Information disclosure | Can responses reveal valid accounts? | Use generic messages and timing. |
| Denial of service | Can lockout be weaponised? | Prefer progressive delay over hard lockout for user accounts. |
| Elevation of privilege | Can one guessed account reach admin functions? | Enforce least privilege and step-up. |

Trust boundaries occur where the claimant sends data to the verifier, where the verifier reads stored state, and where a decision is passed to an application. Attempts arrive from an untrusted network. Source signals may be manipulated through proxies. Counts and decisions must remain server-side.
The controls below are the ones that matter most in practice.
- Apply layered limits by source, account, and fingerprint.
- Use progressive delay and challenges rather than permanent lockout.
- Require multi-factor authentication for privileged accounts.
- Screen new passwords against weak values.
- Alert on many failures from one source and many sources against one account.

Residual risk remains after all controls are applied. Slow distributed attacks remain hard to distinguish from normal traffic. Risk scoring and multi-factor authentication limit their value.
Risk acceptance should be written down. Name the asset, the threat that remains, the control that was chosen, and the reason the remaining exposure is acceptable. Combine controls. No single limit handles both concentrated and distributed guessing. Review that decision when the system changes, because a control that was adequate for one deployment may be inadequate after a new interface or a new identity store is added.
## 6. Practical implementation

Purpose: the example shows a small, readable implementation of the core check used by brute-force and spraying. It is a teaching example, not a production service.
Prerequisites: Python 3.10 or newer, a disposable virtual environment, and an isolated directory. Run everything on a local lab machine. Dependencies: Python standard library only.
Installation: create a virtual environment, install the listed packages from a trusted index, and pin their versions in a lock file before any deployment.
```bash
python -m venv .venv
.venv/bin/activate
pip install 
```

The following python example keeps the secret out of source code by reading it from an environment variable. Do not replace the library call with a hand-written cryptographic routine.
```python
from collections import Counter

ATTEMPTS = [
    ("src-a", "lab-1", False), ("src-a", "lab-2", False),
    ("src-b", "lab-3", False), ("src-b", "lab-4", False),
]

def source_failures(events):
    counts = Counter()
    for source, subject, ok in events:
        if not ok:
            counts[source] += 1
    return counts

print(source_failures(ATTEMPTS))
```

The function counts failures per synthetic source. A production detector would add sliding windows and per-account counters.
Code validation status: NOT_TESTED in this vault. Any output described here is illustrative and was not captured from an executed run.
Execution: set the environment variable in the shell, save the file as spray_lab.py, and run it with the interpreter. Save as spray_lab.py and run python spray_lab.py. All identities are synthetic.
Expected output format: A Counter mapping each synthetic source to two failures.
Error handling: Malformed events raise exceptions. Validate event shape before counting.
Security considerations: Do not include real addresses or passwords in this example.
Limitations: This batch illustration does not implement rate limiting, only the detection view.
Testing: Add a third failure from src-a and confirm that the count increases.
Validate in stages. First check that the code parses. Second check a known-good synthetic input. Third check a wrong input and confirm denial. Fourth check malformed input and confirm a clean error rather than a stack trace. This batch illustration does not implement rate limiting, only the detection view. Record what you ran and what you observed. Do not describe output as captured unless you actually ran the commands in the target environment.
## 7. Design choices and comparisons

No authentication mechanism is free. The table compares the options that a designer usually considers when working on brute-force and spraying.
| Option | Strength | Cost or limitation |
| --- | --- | --- |
| Per-account lockout | Stops concentrated guessing | Enables denial of service |
| Per-source limit | Stops single-source attacks | Botnets rotate sources |
| Progressive delay | Raises cost without hard lockout | Adds latency for real users after failures |
| Multi-factor authentication | Neutralises guessed passwords | Requires enrollment and recovery |

Combine controls. No single limit handles both concentrated and distributed guessing.
Choose the option that matches the threat model and the value of the protected asset. A low-value internal tool and a public banking service do not need the same assurance. Document the choice so that a future reviewer can understand why it was made.
Old and new mechanisms often coexist during migration. A dual-read period lets a verifier accept both formats while new records use the preferred one. Combine controls. No single limit handles both concentrated and distributed guessing. End the dual-read period on a dated plan, because a permanent fallback becomes the weakest path an attacker will choose.
## 8. Advanced topics and large-scale operation

Use token bucket limiters for smooth rate control rather than fixed windows with boundary bursts.
Password spraying often targets accounts that are disabled or lacking multi-factor authentication, so inventory quality matters.
Time-based backoff can be applied globally during a detected campaign.
Test detection rules against replayed synthetic logs before enabling alerts.
At large scale, the hard part is consistency. Many services must make the same decision with the same version of the policy and the same view of revoked or enrolled state. Teams solve this with shared libraries, central policy services, and versioned configuration. Each approach adds a dependency, so the dependency itself becomes part of the trust boundary and must be monitored.
Operational ownership is part of the design. Assign an owner to every policy, every registry, and every automation identity that participates in brute-force and spraying. Record how a change is reviewed, how a rollback is performed, and how you will know that a rollout behaved as expected. Use token bucket limiters for smooth rate control rather than fixed windows with boundary bursts.
## 9. Attack profile

### Objective

Guess a valid password for one or more accounts by making many attempts against a live endpoint, or avoid per-account limits by spraying common values across many accounts.

### Prerequisites

A reachable login endpoint, a list of candidate user names or a known account, a password list, and an authorized test environment. No prior authentication is required.

### Mechanism

The attacker sends attempts in sequence or in parallel. Brute force concentrates on one account. Spraying spreads a small password set across many accounts to stay below per-account thresholds. Automation rotates source addresses to weaken per-source limits.

### Impact

Successful guessing produces account takeover, exposure of private data, and possible lateral movement. Failed attempts can still cause denial of service through lockout and CPU load.

### Detection

Alert on failures per account over short windows, failures per source, many accounts touched by one source, and successful logins following a failure wave. Correlate with device fingerprints and unusual geography.

### Prevention

Layered rate limits, progressive delay, challenges, weak password screening, multi-factor authentication, and generic responses that do not reveal account existence.

### Log evidence

Record timestamp, synthetic subject, result, reason code, source signal, request identifier, and challenge outcome. Never record the submitted password.

Worked lab view. In an authorized lab, reproduce the attack with synthetic accounts and record which signal appears first. Then apply one prevention control at a time and observe which part of the mechanism breaks. This turns the abstract description above into a concrete causal chain that you can explain to somebody else.
Defensive ordering. Prevention is cheaper than detection, and detection is cheaper than recovery. Layered rate limits, progressive delay, challenges, weak password screening, multi-factor authentication, and generic responses that do not reveal account existence. Keep that order in mind when you review a design, and ask whether a control fails closed. A control that leaves access open when it breaks is worse than one that causes a short outage.
Reporting and evidence. Record timestamp, synthetic subject, result, reason code, source signal, request identifier, and challenge outcome. Never record the submitted password. Preserve those fields with a clear retention period and restrict who can change them. An investigation that cannot reconstruct the attack path will also fail to prove that a fix worked.
Residual exposure. Even with all controls in place, a determined attacker may find a path that was not modelled. Slow distributed attacks remain hard to distinguish from normal traffic. Risk scoring and multi-factor authentication limit their value. Treat the attack profile as a living document and update it when the protocol, the product, or the observed threat changes.
Practice loop. Run the lab version of this attack twice. On the first run, change nothing and record the evidence that appears. On the second run, enable one prevention control and record which step of the mechanism no longer works. Guess a valid password for one or more accounts by making many attempts against a live endpoint, or avoid per-account limits by spraying common values across many accounts. This comparison is the cleanest way to learn why a control matters, and it gives you a short story you can tell when explaining the attack to a colleague.
## 10. Relationship to other IAM topics

Authentication does not stand alone. The following notes in this domain explain neighbouring ideas in more detail.
- [[08-Password-Reuse-and-Stuffing]] — covers replay of known credential pairs
- [[09-Offline-Cracking-and-Online-Guessing]] — compares online and offline attacks
- [[07-Password-Policies]] — reduces the chance that a guess succeeds

For material outside this domain, consult the Web Security notes on transport protections and the Cryptography notes on hashing and signatures. Those notes explain the primitives that this note uses but does not reimplement.
Suggested study sequence. Start with the fundamentals note in this category, then read the note on factors, and then follow the chain into the mechanism described here. After that, read the related note listed first above and work through any matching lab. The key idea to carry forward is this: Brute force tries many passwords against one account. Spraying tries a few common passwords against many accounts. Both are online guessing attacks controlled by rate limits and detection. Return to the security analysis at the end, because it reads differently once you have seen the mechanism running.
Keep a small comparison table of your own as you study. Write one row for each mechanism you meet and record what evidence it uses, what it stores, what it sends over the network, and what happens when it fails. Combine controls. No single limit handles both concentrated and distributed guessing. Over time that table becomes a personal reference that is faster to consult than any single note.
Final check. Explain Brute-force and password spraying to an imaginary beginner in four sentences: what problem it solves, what evidence it checks, where the trust boundary lies, and what remains risky afterwards. If you cannot do that yet, reread sections one, three, and five. Those three sections carry most of the reasoning that the rest of the note applies.
## References

- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.

- [NIST SP 800-63B](https://pages.nist.gov/800-63-3/sp800-63b.html) — NIST. Accessed 2026-11-27.

- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE. Accessed 2026-11-27.

- [CISA guidance on MFA](https://www.cisa.gov/resources-tools/resources/multi-factor-authentication) — CISA. Accessed 2026-11-27.

- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.

- [RFC 4086](https://www.rfc-editor.org/rfc/rfc4086) — IETF. Accessed 2026-11-27.
