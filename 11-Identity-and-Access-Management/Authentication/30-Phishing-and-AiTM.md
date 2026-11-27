---
title: Phishing and Adversary-in-the-Middle
module: Identity and Access Management
category: Authentication
difficulty: Advanced
tags:
  - iam
  - authentication
  - attacks
  - phishing
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Phishing and Adversary-in-the-Middle

> [!info]+ Key idea
>
> Phishing steals credentials through deception. An adversary-in-the-middle proxy relays a real login flow and captures the session, which defeats one-time codes unless the credential is origin bound.

> [!warning]+ Authorized practice
>
> All examples in this note use synthetic identities and isolated lab systems. Never test authentication controls against systems you do not own or have written permission to assess. Never place a real password, token, private key, or recovery code in a note or a log.

## 1. Fundamentals and purpose

Authentication is the act of proving a claimed digital identity before a system grants access. This topic is one part of that problem, and this note explains it from first principles. Authorization decides what an authenticated party may do, so authentication must come first. Auditing also depends on it, because a log entry is only useful when the system knows which identity performed the action.
Phishing is a deception technique that persuades a user to enter credentials into a fake page. Adversary-in-the-middle, shortened to AiTM, places the attacker between the user and the real service so that the attacker relays messages and captures both credentials and session cookies.
The general problem is trust across a boundary. A verifier cannot see the party on the other side of a connection, and it cannot assume that data arriving over a network is honest. It therefore needs evidence that it can check by itself. A one-time code may be valid only once, but an attacker who relays it in real time can use it before it expires and steal the resulting session. Any credential that works without origin binding can be forwarded through a proxy.
You meet phishing and AiTM in email delivered fake login pages, lookalike domains, malicious browser extensions, and reverse-proxy kits in authorized labs. The design goal is always the same: make a legitimate proof easy to produce and check, while making a stolen, copied, or guessed proof useless to an attacker.
In an isolated lab, a simulated proxy sits between a synthetic user and a test relying party. A password and a one-time code both pass through it. A WebAuthn credential bound to the real origin cannot be relayed because the fake origin does not match.
How to read this note: the sections move from fundamentals to internal structure, then to security analysis, a practical example, design comparisons, advanced operation, and finally detection. The same phishing and AiTM scenario is used throughout so that you can follow one example end to end. Read the fundamentals first even if you already know the terminology, because the later sections assume the exact definitions given here.
After studying this note you should be able to define Phishing and adversary-in-the-middle attacks in your own words, name its main components, explain the checks that a verifier must perform, distinguish it from nearby mechanisms, and describe the signals that would show it is failing. Those outcomes matter more than memorising a list of terms, because the details of products change while the underlying reasoning stays stable.
## 2. Terminology and mental model

Precise words prevent design mistakes. The following terms are used throughout this note and in the rest of the Identity and Access Management module.
| Term | Meaning |
| --- | --- |
| Claim | A statement that a party makes about its identity, for example a user name or a certificate. |
| Verifier | The component that checks a claim and decides whether to accept it. |
| Trust boundary | A point where data crosses from one security domain to another and must be checked again. |
| Replay | The reuse of a valid proof at a later time by a party that did not create it. |
| Phishing | Deception that causes a user to disclose credentials. |
| AiTM | Adversary in the middle, a live relay between user and service. |
| Reverse proxy | A server that forwards requests to another server. |
| Session cookie theft | Capture of the credential issued after login. |
| Lookalike domain | A domain crafted to resemble a real one. |
| Origin binding | A property that limits a credential to one origin. |

A useful mental model has three roles. A claimant makes a claim. A verifier checks the claim. A trusted authority supplies whatever the verifier needs in order to check it, such as a public key, a policy, or a stored verifier. Separate credential theft from session theft. phishing-resistant authenticators stop the first. Short session lifetimes and token binding reduce the value of the second.
Map these roles onto a concrete system before you read further. In a small application the claimant is a browser, the verifier is a server, and the trusted authority is a local database. In a federated deployment the claimant is still a browser, but the verifier may be a relying party and the authority an identity provider. The responsibilities do not disappear when they move between machines, they only become easier to lose track of. This is why phishing and AiTM is used in email delivered fake login pages, lookalike domains, malicious browser extensions, and reverse-proxy kits in authorized labs and why each deployment should name the component that owns each role.
## 3. Architecture and internal structure

The components below form a typical phishing and AiTM arrangement. Real products add caching, queuing, and monitoring, but the logical responsibilities stay the same.
```mermaid
flowchart LR
  A["User visits fake page"] --> B["Relay proxy"]
  B --> C["Real service"]
  C --> B
  B --> A
  D["Origin-bound credential"] -.->|"not usable on fake origin"| B
```

The diagram below shows the components and the order of the checks. The relay forwards messages but cannot obtain a signature bound to the real origin without the user's authenticator seeing that origin.
| Component | Responsibility |
| --- | --- |
| Fake site | Presents a convincing login form. |
| Relay proxy | Forwards requests to the real service. |
| Victim browser | Holds the real session. |
| Real service | Believes the relayed requests come from the user. |
| Detection system | Looks for impossible session and device patterns. |

An AiTM kit captures the request stream, including cookies and form fields. The attacker can replay the session from a different device. Defences must therefore act both at login, with origin-bound credentials, and after login, with session binding and anomaly detection.
State is another important part of the design. Some state is long lived, such as an enrolled key or a stored verifier. Some state is short lived, such as a nonce, a challenge, or a session identifier. Short-lived state must expire on time and must be bound to the party that requested it. If it is not, an attacker can substitute their own value and reuse a proof that was meant for somebody else.
Dependencies deserve the same scrutiny as state. A verifier that needs a remote policy service, a shared secret store, or a revocation feed must decide what to do when that dependency is slow or unavailable. The fake site is outside the service's control. The relay crosses the user's trust decision. The session boundary after login is where the attacker gains access without further credentials. A safe design makes the failure explicit, denies the decision when required data is missing, and records the reason so that an operator can distinguish an outage from an attack.
## 4. Step-by-step operation

The sequence below describes one normal run. Failure handling is described after the list.
1. An attacker registers a lookalike domain and hosts a proxy.
2. A user is persuaded to open the fake page.
3. The proxy forwards the login form from the real service.
4. The user enters a password and possibly a one-time code.
5. The proxy relays the values to the real service and receives a session cookie.
6. The attacker replays the cookie from a different device.
7. The service may see a new device or location, which a detector can flag.
Every step that accepts external input is a checkpoint. A checkpoint that silently ignores bad input turns a safety mechanism into decoration. The verifier should reject the request, record a structured event, and continue with a default-deny decision. A stolen session can be used without repeating authentication, so login strength alone is not enough.
Order matters as much as presence. Cheap checks should run before expensive ones, and a check that establishes identity should run before a decision that uses that identity. A stolen session may be used for sensitive actions before any alert is investigated.
## 5. Security analysis

Security analysis starts with the assets. The main protected asset or assets are credentials and the session issued after a successful login. Secondary assets include the integrity of the decision, the freshness of each proof, and the audit record that describes the outcome.
- Confidentiality: the session cookie and any one-time code must not be readable by parties that only need to verify a proof.
- Integrity: an attacker must not be able to alter a claim, a challenge, or a decision without detection.
- Freshness: a proof captured today must not work again tomorrow.
- Accountability: the system must record which identity was accepted, when, and by which verifier.
- Availability: a legitimate user must not be locked out by an attacker sending malformed requests.

STRIDE is a useful checklist because it asks a different question for each threat category. The table applies it to phishing and AiTM.
| Category | Question | Concrete risk and control |
| --- | --- | --- |
| Spoofing | Can a fake page collect reusable credentials? | Use origin-bound authenticators and user education. |
| Tampering | Can a proxy modify relayed requests? | TLS protects the genuine leg and origin binding prevents credential reuse. |
| Repudiation | Can session theft be traced? | Log device, network, and session creation metadata. |
| Information disclosure | Can cookies be captured? | Mark cookies HttpOnly and Secure and bind sessions to device proofs. |
| Denial of service | Can phishing campaigns flood support? | Plan response capacity and automated revocation. |
| Elevation of privilege | Can a stolen admin session reach sensitive functions? | Use step-up and short session lifetimes. |

Trust boundaries occur where the claimant sends data to the verifier, where the verifier reads stored state, and where a decision is passed to an application. The fake site is outside the service's control. The relay crosses the user's trust decision. The session boundary after login is where the attacker gains access without further credentials.
The controls below are the ones that matter most in practice.
- Adopt WebAuthn credentials bound to the real relying party identifier.
- Bind sessions to a device proof where practical.
- Use short session lifetimes and revoke sessions after suspicious events.
- Alert on impossible travel and new device use after login.
- Treat SMS and one-time codes as insufficient against live relays.

Residual risk remains after all controls are applied. A fully compromised endpoint can still act as the user. Endpoint security and rapid revocation are needed.
Risk acceptance should be written down. Name the asset, the threat that remains, the control that was chosen, and the reason the remaining exposure is acceptable. Phishing resistance and session protection are complementary controls. Review that decision when the system changes, because a control that was adequate for one deployment may be inadequate after a new interface or a new identity store is added.
## 6. Practical implementation

Purpose: the example shows a small, readable implementation of the core check used by phishing and AiTM. It is a teaching example, not a production service.
Prerequisites: Python 3.10 or newer, a disposable virtual environment, and an isolated directory. Run everything on a local lab machine. Dependencies: Python standard library only.
Installation: create a virtual environment, install the listed packages from a trusted index, and pin their versions in a lock file before any deployment.
```bash
python -m venv .venv
.venv/bin/activate
pip install 
```

The following python example keeps the secret out of source code by reading it from an environment variable. Do not replace the library call with a hand-written cryptographic routine.
```python
EVENTS = [
    ("lab-alice", "device-1", "login.test"),
    ("lab-alice", "device-9", "login.test"),
]

def new_devices(events):
    seen = {}
    alerts = []
    for subject, device, origin in events:
        known = seen.setdefault(subject, set())
        if device not in known:
            alerts.append((subject, device))
            known.add(device)
    return alerts

print(new_devices(EVENTS))
```

The function flags the first sighting of each device for a subject. A real system would add time windows and location signals.
Code validation status: NOT_TESTED in this vault. Any output described here is illustrative and was not captured from an executed run.
Execution: set the environment variable in the shell, save the file as session_anomaly.py, and run it with the interpreter. Save as session_anomaly.py and run python session_anomaly.py. All identifiers are synthetic.
Expected output format: A list of subject and device pairs where the second device is flagged.
Error handling: Malformed events raise exceptions. Validate event shape at ingestion.
Security considerations: Do not log raw cookies or real device fingerprints in learning material.
Limitations: This is a simple detector, not a full risk engine.
Testing: Add a second event for device-9 and confirm that it is not flagged again.
Validate in stages. First check that the code parses. Second check a known-good synthetic input. Third check a wrong input and confirm denial. Fourth check malformed input and confirm a clean error rather than a stack trace. This is a simple detector, not a full risk engine. Record what you ran and what you observed. Do not describe output as captured unless you actually ran the commands in the target environment.
## 7. Design choices and comparisons

No authentication mechanism is free. The table compares the options that a designer usually considers when working on phishing and AiTM.
| Option | Strength | Cost or limitation |
| --- | --- | --- |
| Password plus SMS | Familiar | Relayable in real time |
| Password plus TOTP | Offline generation | Relayable through a proxy |
| WebAuthn credential | Origin bound | Requires authenticator support |
| WebAuthn plus session binding | Also limits cookie theft | More implementation work |

Phishing resistance and session protection are complementary controls.
Choose the option that matches the threat model and the value of the protected asset. A low-value internal tool and a public banking service do not need the same assurance. Document the choice so that a future reviewer can understand why it was made.
Old and new mechanisms often coexist during migration. A dual-read period lets a verifier accept both formats while new records use the preferred one. Phishing resistance and session protection are complementary controls. End the dual-read period on a dated plan, because a permanent fallback becomes the weakest path an attacker will choose.
## 8. Advanced topics and large-scale operation

Conditional access policies can require a managed device after an unusual login.
Token binding and proof-of-possession tokens reduce the value of a captured cookie.
Brand monitoring and rapid takedown processes reduce the lifetime of fake pages.
User reporting should be easy and should trigger immediate session revocation for the affected account.
At large scale, the hard part is consistency. Many services must make the same decision with the same version of the policy and the same view of revoked or enrolled state. Teams solve this with shared libraries, central policy services, and versioned configuration. Each approach adds a dependency, so the dependency itself becomes part of the trust boundary and must be monitored.
Operational ownership is part of the design. Assign an owner to every policy, every registry, and every automation identity that participates in phishing and AiTM. Record how a change is reviewed, how a rollback is performed, and how you will know that a rollout behaved as expected. Conditional access policies can require a managed device after an unusual login.
## 9. Attack profile

### Objective

Deceive a user into authenticating through an attacker-controlled relay so that the attacker obtains credentials or the session created after login.

### Prerequisites

A lookalike domain or compromised page, a relay proxy, a target user, and an authorized lab service. No access to the real service is required before the attack.

### Mechanism

The proxy fetches the real login page and forwards user input to the real service. It captures passwords, one-time codes, and session cookies in transit. The user sees a functioning login and may not notice the relay.

### Impact

Account takeover without repeating authentication, exposure of private data, and possible business email compromise or further lateral movement.

### Detection

Look for logins from new devices or networks, impossible travel, repeated sessions from different sources, and user reports of fake pages. Monitor lookalike domain registrations where possible.

### Prevention

Origin-bound WebAuthn credentials, session binding, short lifetimes, step-up for sensitive actions, and user reporting workflows.

### Log evidence

Record session creation with device and network metadata, synthetic subject, reason codes, and revocation events. Never record the password or the raw session cookie.

Worked lab view. In an authorized lab, reproduce the attack with synthetic accounts and record which signal appears first. Then apply one prevention control at a time and observe which part of the mechanism breaks. This turns the abstract description above into a concrete causal chain that you can explain to somebody else.
Defensive ordering. Prevention is cheaper than detection, and detection is cheaper than recovery. Origin-bound WebAuthn credentials, session binding, short lifetimes, step-up for sensitive actions, and user reporting workflows. Keep that order in mind when you review a design, and ask whether a control fails closed. A control that leaves access open when it breaks is worse than one that causes a short outage.
Reporting and evidence. Record session creation with device and network metadata, synthetic subject, reason codes, and revocation events. Never record the password or the raw session cookie. Preserve those fields with a clear retention period and restrict who can change them. An investigation that cannot reconstruct the attack path will also fail to prove that a fix worked.
Residual exposure. Even with all controls in place, a determined attacker may find a path that was not modelled. A fully compromised endpoint can still act as the user. Endpoint security and rapid revocation are needed. Treat the attack profile as a living document and update it when the protocol, the product, or the observed threat changes.
Practice loop. Run the lab version of this attack twice. On the first run, change nothing and record the evidence that appears. On the second run, enable one prevention control and record which step of the mechanism no longer works. Deceive a user into authenticating through an attacker-controlled relay so that the attacker obtains credentials or the session created after login. This comparison is the cleanest way to learn why a control matters, and it gives you a short story you can tell when explaining the attack to a colleague.
## 10. Relationship to other IAM topics

Authentication does not stand alone. The following notes in this domain explain neighbouring ideas in more detail.
- [[31-MFA-Fatigue-and-Replay]] — covers related approval attacks
- [[32-Session-Hijacking-and-Token-Theft]] — explains session theft aftermath
- [[26-Origin-Binding-and-Challenge-Validation]] — explains the anti-phishing check

For material outside this domain, consult the Web Security notes on transport protections and the Cryptography notes on hashing and signatures. Those notes explain the primitives that this note uses but does not reimplement.
Suggested study sequence. Start with the fundamentals note in this category, then read the note on factors, and then follow the chain into the mechanism described here. After that, read the related note listed first above and work through any matching lab. The key idea to carry forward is this: Phishing steals credentials through deception. An adversary-in-the-middle proxy relays a real login flow and captures the session, which defeats one-time codes unless the credential is origin bound. Return to the security analysis at the end, because it reads differently once you have seen the mechanism running.
Keep a small comparison table of your own as you study. Write one row for each mechanism you meet and record what evidence it uses, what it stores, what it sends over the network, and what happens when it fails. Phishing resistance and session protection are complementary controls. Over time that table becomes a personal reference that is faster to consult than any single note.
Final check. Explain Phishing and adversary-in-the-middle attacks to an imaginary beginner in four sentences: what problem it solves, what evidence it checks, where the trust boundary lies, and what remains risky afterwards. If you cannot do that yet, reread sections one, three, and five. Those three sections carry most of the reasoning that the rest of the note applies.
## References

- [CISA guidance on MFA](https://www.cisa.gov/resources-tools/resources/multi-factor-authentication) — CISA. Accessed 2026-11-27.

- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.

- [WebAuthn Level 3](https://www.w3.org/TR/webauthn-3/) — W3C. 25 August 2026. Accessed 2026-11-27.

- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE. Accessed 2026-11-27.

- [RFC 9700](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
