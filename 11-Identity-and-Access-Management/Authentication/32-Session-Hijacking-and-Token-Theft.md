---
title: Session Hijacking and Token Theft
module: Identity and Access Management
category: Authentication
difficulty: Advanced
tags:
  - iam
  - authentication
  - attacks
  - sessions
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Session Hijacking and Token Theft

> [!info]+ Key idea
>
> A session identifier or bearer token is a credential. If an attacker captures one, they can act as the user until it expires or is revoked.

> [!warning]+ Authorized practice
>
> All examples in this note use synthetic identities and isolated lab systems. Never test authentication controls against systems you do not own or have written permission to assess. Never place a real password, token, private key, or recovery code in a note or a log.

## 1. Fundamentals and purpose

Authentication is the act of proving a claimed digital identity before a system grants access. This topic is one part of that problem, and this note explains it from first principles. Authorization decides what an authenticated party may do, so authentication must come first. Auditing also depends on it, because a log entry is only useful when the system knows which identity performed the action.
Session hijacking is the use of a session identifier that belongs to another user. Token theft is the capture of an access or refresh token that the attacker can present to a service. Both attacks target the credential issued after authentication rather than the authentication proof itself.
The general problem is trust across a boundary. A verifier cannot see the party on the other side of a connection, and it cannot assume that data arriving over a network is honest. It therefore needs evidence that it can check by itself. A bearer token works for whoever holds it. Transport encryption protects data in transit, but tokens can leak through logs, browser storage, malware, or cross-site scripting. Once stolen, a token may be valid for minutes or months.
You meet session hijacking and token theft in web applications, single-page applications, API clients, mobile apps, and federated login. The design goal is always the same: make a legitimate proof easy to produce and check, while making a stolen, copied, or guessed proof useless to an attacker.
In a lab, a synthetic token is accidentally written to a log line. A detection rule finds the pattern and triggers revocation. The lesson is that token exposure is a design flaw, not a user mistake.
How to read this note: the sections move from fundamentals to internal structure, then to security analysis, a practical example, design comparisons, advanced operation, and finally detection. The same session hijacking and token theft scenario is used throughout so that you can follow one example end to end. Read the fundamentals first even if you already know the terminology, because the later sections assume the exact definitions given here.
After studying this note you should be able to define Session hijacking and token theft in your own words, name its main components, explain the checks that a verifier must perform, distinguish it from nearby mechanisms, and describe the signals that would show it is failing. Those outcomes matter more than memorising a list of terms, because the details of products change while the underlying reasoning stays stable.
## 2. Terminology and mental model

Precise words prevent design mistakes. The following terms are used throughout this note and in the rest of the Identity and Access Management module.
| Term | Meaning |
| --- | --- |
| Claim | A statement that a party makes about its identity, for example a user name or a certificate. |
| Verifier | The component that checks a claim and decides whether to accept it. |
| Trust boundary | A point where data crosses from one security domain to another and must be checked again. |
| Replay | The reuse of a valid proof at a later time by a party that did not create it. |
| Session identifier | A random value referencing server-side session state. |
| Bearer token | A token that grants access to whoever presents it. |
| Refresh token | A longer-lived credential used to obtain new access tokens. |
| Cross-site scripting | A web flaw that runs attacker script in a user's browser. |
| Token revocation | Invalidating a token before its normal expiry. |
| Sender-constrained token | A token that only a specific client can use. |

A useful mental model has three roles. A claimant makes a claim. A verifier checks the claim. A trusted authority supplies whatever the verifier needs in order to check it, such as a public key, a policy, or a stored verifier. Reduce value and lifetime. Short-lived access tokens, rotation of refresh tokens, sender-constrained tokens where possible, and immediate revocation all limit the attacker's window.
Map these roles onto a concrete system before you read further. In a small application the claimant is a browser, the verifier is a server, and the trusted authority is a local database. In a federated deployment the claimant is still a browser, but the verifier may be a relying party and the authority an identity provider. The responsibilities do not disappear when they move between machines, they only become easier to lose track of. This is why session hijacking and token theft is used in web applications, single-page applications, API clients, mobile apps, and federated login and why each deployment should name the component that owns each role.
## 3. Architecture and internal structure

The components below form a typical session hijacking and token theft arrangement. Real products add caching, queuing, and monitoring, but the logical responsibilities stay the same.
```mermaid
flowchart TD
  A["Successful authentication"] --> B["Issue session identifier or token"]
  B --> C["Client stores credential"]
  C --> D["Attacker captures credential"]
  D --> E["Replay from another context"]
  E --> F{"Detector notices anomaly"}
  F -->|"yes"| G["Revoke and require re-authentication"]
  F -->|"no"| H["Attacker retains access"]
```

The diagram below shows the components and the order of the checks. The attack happens after authentication. Detection and revocation are the controls that limit damage.
| Component | Responsibility |
| --- | --- |
| Session service | Issues and expires session identifiers. |
| Token service | Issues access and refresh tokens. |
| Client storage | Holds credentials in the browser or application. |
| Log pipeline | May accidentally capture secrets. |
| Detection service | Finds token reuse from unusual contexts. |

Safe storage depends on the client. Web applications prefer HttpOnly cookies for session identifiers. Single-page applications should avoid persistent browser storage for long-lived tokens where possible. Server-side records should contain a token identifier and a fingerprint rather than the raw token when introspection is used.
State is another important part of the design. Some state is long lived, such as an enrolled key or a stored verifier. Some state is short lived, such as a nonce, a challenge, or a session identifier. Short-lived state must expire on time and must be bound to the party that requested it. If it is not, an attacker can substitute their own value and reuse a proof that was meant for somebody else.
Dependencies deserve the same scrutiny as state. A verifier that needs a remote policy service, a shared secret store, or a revocation feed must decide what to do when that dependency is slow or unavailable. The token crosses many boundaries and is often stored by clients that the service does not control. Logs are another boundary where secrets can leak. Revocation state must be shared across every service that accepts the token. A safe design makes the failure explicit, denies the decision when required data is missing, and records the reason so that an operator can distinguish an outage from an attack.
## 4. Step-by-step operation

The sequence below describes one normal run. Failure handling is described after the list.
1. The service authenticates a user and issues a session identifier or token.
2. The client stores the credential according to its platform.
3. An attacker obtains a copy through a log, script, malware, or network capture.
4. The attacker presents the credential to the service.
5. The service accepts it because bearer credentials do not prove possession of a key.
6. A detector notices a new device, network, or impossible timeline.
7. The service revokes the credential and forces re-authentication.
Every step that accepts external input is a checkpoint. A checkpoint that silently ignores bad input turns a safety mechanism into decoration. The verifier should reject the request, record a structured event, and continue with a default-deny decision. A token that appears in logs remains usable until someone notices and revokes it.
Order matters as much as presence. Cheap checks should run before expensive ones, and a check that establishes identity should run before a decision that uses that identity. A leaked token can be used silently until expiry, so detection depends on context anomalies.
## 5. Security analysis

Security analysis starts with the assets. The main protected asset or assets are session identifiers and tokens issued after authentication. Secondary assets include the integrity of the decision, the freshness of each proof, and the audit record that describes the outcome.
- Confidentiality: the raw session identifier or token must not be readable by parties that only need to verify a proof.
- Integrity: an attacker must not be able to alter a claim, a challenge, or a decision without detection.
- Freshness: a proof captured today must not work again tomorrow.
- Accountability: the system must record which identity was accepted, when, and by which verifier.
- Availability: a legitimate user must not be locked out by an attacker sending malformed requests.

STRIDE is a useful checklist because it asks a different question for each threat category. The table applies it to session hijacking and token theft.
| Category | Question | Concrete risk and control |
| --- | --- | --- |
| Spoofing | Can a stolen token be replayed? | Use sender-constrained tokens where possible and detect anomalies. |
| Tampering | Can token contents be changed? | Validate signatures and required claims on every use. |
| Repudiation | Can token use be traced? | Log token identifiers, not raw tokens. |
| Information disclosure | Can tokens leak into logs? | Redact secrets and scan log pipelines. |
| Denial of service | Can revocation be abused to log users out? | Require strong proof for revocation requests. |
| Elevation of privilege | Can a stolen refresh token create long-lived access? | Rotate refresh tokens and detect replay. |

Trust boundaries occur where the claimant sends data to the verifier, where the verifier reads stored state, and where a decision is passed to an application. The token crosses many boundaries and is often stored by clients that the service does not control. Logs are another boundary where secrets can leak. Revocation state must be shared across every service that accepts the token.
The controls below are the ones that matter most in practice.
- Use short lifetimes for access tokens and rotate refresh tokens.
- Store session identifiers in HttpOnly, Secure cookies for web applications.
- Redact credentials from logs and test log output for leaks.
- Bind sessions to device proofs or use sender-constrained tokens.
- Revoke all sessions after a credential change or suspicious event.

Residual risk remains after all controls are applied. A fully compromised endpoint can use tokens as the user. Rapid detection and revocation are the practical limits.
Risk acceptance should be written down. Name the asset, the threat that remains, the control that was chosen, and the reason the remaining exposure is acceptable. RFC 9700 requires refresh tokens for public clients to be sender-constrained or rotated. Review that decision when the system changes, because a control that was adequate for one deployment may be inadequate after a new interface or a new identity store is added.
## 6. Practical implementation

Purpose: the example shows a small, readable implementation of the core check used by session hijacking and token theft. It is a teaching example, not a production service.
Prerequisites: Python 3.10 or newer, a disposable virtual environment, and an isolated directory. Run everything on a local lab machine. Dependencies: Python standard library only.
Installation: create a virtual environment, install the listed packages from a trusted index, and pin their versions in a lock file before any deployment.
```bash
python -m venv .venv
.venv/bin/activate
pip install 
```

The following python example keeps the secret out of source code by reading it from an environment variable. Do not replace the library call with a hand-written cryptographic routine.
```python
import re

SECRET_PATTERN = re.compile(r"(token|cookie|secret)=[A-Za-z0-9._-]{8,}", re.I)

def redact(line):
    return SECRET_PATTERN.sub(r"\1=[REDACTED]", line)

sample = "login subject=lab-eve token=abcd1234.eFGH result=ok"
print(redact(sample))
```

A regular expression replaces values that look like credentials. Real log pipelines need tested rules for each token format and should fail closed when in doubt.
Code validation status: NOT_TESTED in this vault. Any output described here is illustrative and was not captured from an executed run.
Execution: set the environment variable in the shell, save the file as token_redaction.py, and run it with the interpreter. Save as token_redaction.py and run python token_redaction.py. The printed line should contain [REDACTED].
Expected output format: One line with the synthetic token value replaced by the text [REDACTED].
Error handling: An overly broad pattern may redact useful fields. Test against representative synthetic logs.
Security considerations: Redaction is a safety net. The better control is to never log secrets in the first place.
Limitations: This pattern does not detect every token format and is not a substitute for structured logging discipline.
Testing: Pass a line with no secret and confirm that it is unchanged.
Validate in stages. First check that the code parses. Second check a known-good synthetic input. Third check a wrong input and confirm denial. Fourth check malformed input and confirm a clean error rather than a stack trace. This pattern does not detect every token format and is not a substitute for structured logging discipline. Record what you ran and what you observed. Do not describe output as captured unless you actually ran the commands in the target environment.
## 7. Design choices and comparisons

No authentication mechanism is free. The table compares the options that a designer usually considers when working on session hijacking and token theft.
| Option | Strength | Cost or limitation |
| --- | --- | --- |
| Long-lived bearer token | Simple | High value when stolen |
| Short-lived access token | Small exposure window | More refresh traffic |
| Refresh rotation | Detects replay | Requires shared revocation state |
| Sender-constrained token | Stolen token is unusable elsewhere | Needs proof-of-possession support |

RFC 9700 requires refresh tokens for public clients to be sender-constrained or rotated.
Choose the option that matches the threat model and the value of the protected asset. A low-value internal tool and a public banking service do not need the same assurance. Document the choice so that a future reviewer can understand why it was made.
Old and new mechanisms often coexist during migration. A dual-read period lets a verifier accept both formats while new records use the preferred one. RFC 9700 requires refresh tokens for public clients to be sender-constrained or rotated. End the dual-read period on a dated plan, because a permanent fallback becomes the weakest path an attacker will choose.
## 8. Advanced topics and large-scale operation

Cookie attributes HttpOnly, Secure, and SameSite each address a different theft path.
Content security policy reduces script injection that could read tokens.
Introspection endpoints should authenticate clients and return minimal metadata.
Session revocation must propagate to every service that holds a copy of the token validation key.
At large scale, the hard part is consistency. Many services must make the same decision with the same version of the policy and the same view of revoked or enrolled state. Teams solve this with shared libraries, central policy services, and versioned configuration. Each approach adds a dependency, so the dependency itself becomes part of the trust boundary and must be monitored.
Operational ownership is part of the design. Assign an owner to every policy, every registry, and every automation identity that participates in session hijacking and token theft. Record how a change is reviewed, how a rollback is performed, and how you will know that a rollout behaved as expected. Cookie attributes HttpOnly, Secure, and SameSite each address a different theft path.
## 9. Attack profile

### Objective

Obtain a session identifier or token issued to another party and use it to gain access without repeating authentication.

### Prerequisites

A target session or token, a method to capture it such as insecure storage, logging, script injection, or malware, and an authorized lab service for testing.

### Mechanism

The attacker captures the bearer credential and replays it to the service. Because the credential is a bearer token, the service accepts it from any holder until expiry or revocation. Refresh tokens extend the attack window.

### Impact

Unauthorised access to the account, exposure of data, and possible privilege escalation or lateral movement using delegated access.

### Detection

Look for token use from new devices or networks, impossible travel, concurrent sessions, reuse of rotated refresh tokens, and secrets discovered in logs.

### Prevention

Short token lifetimes, refresh token rotation, sender-constrained tokens, secure cookie attributes, log redaction, and session revocation on suspicious events.

### Log evidence

Record token identifiers, session identifiers, timestamps, source signals, results, and revocation events. Never record raw tokens or cookies.

Worked lab view. In an authorized lab, reproduce the attack with synthetic accounts and record which signal appears first. Then apply one prevention control at a time and observe which part of the mechanism breaks. This turns the abstract description above into a concrete causal chain that you can explain to somebody else.
Defensive ordering. Prevention is cheaper than detection, and detection is cheaper than recovery. Short token lifetimes, refresh token rotation, sender-constrained tokens, secure cookie attributes, log redaction, and session revocation on suspicious events. Keep that order in mind when you review a design, and ask whether a control fails closed. A control that leaves access open when it breaks is worse than one that causes a short outage.
Reporting and evidence. Record token identifiers, session identifiers, timestamps, source signals, results, and revocation events. Never record raw tokens or cookies. Preserve those fields with a clear retention period and restrict who can change them. An investigation that cannot reconstruct the attack path will also fail to prove that a fix worked.
Residual exposure. Even with all controls in place, a determined attacker may find a path that was not modelled. A fully compromised endpoint can use tokens as the user. Rapid detection and revocation are the practical limits. Treat the attack profile as a living document and update it when the protocol, the product, or the observed threat changes.
Practice loop. Run the lab version of this attack twice. On the first run, change nothing and record the evidence that appears. On the second run, enable one prevention control and record which step of the mechanism no longer works. Obtain a session identifier or token issued to another party and use it to gain access without repeating authentication. This comparison is the cleanest way to learn why a control matters, and it gives you a short story you can tell when explaining the attack to a colleague.
## 10. Relationship to other IAM topics

Authentication does not stand alone. The following notes in this domain explain neighbouring ideas in more detail.
- [[04-Authentication-Assurance-and-Sessions]] — explains session creation and expiry
- [[30-Phishing-and-AiTM]] — describes how sessions are captured
- [[31-MFA-Fatigue-and-Replay]] — shows how attackers reach the session stage

For material outside this domain, consult the Web Security notes on transport protections and the Cryptography notes on hashing and signatures. Those notes explain the primitives that this note uses but does not reimplement.
Suggested study sequence. Start with the fundamentals note in this category, then read the note on factors, and then follow the chain into the mechanism described here. After that, read the related note listed first above and work through any matching lab. The key idea to carry forward is this: A session identifier or bearer token is a credential. If an attacker captures one, they can act as the user until it expires or is revoked. Return to the security analysis at the end, because it reads differently once you have seen the mechanism running.
Keep a small comparison table of your own as you study. Write one row for each mechanism you meet and record what evidence it uses, what it stores, what it sends over the network, and what happens when it fails. RFC 9700 requires refresh tokens for public clients to be sender-constrained or rotated. Over time that table becomes a personal reference that is faster to consult than any single note.
Final check. Explain Session hijacking and token theft to an imaginary beginner in four sentences: what problem it solves, what evidence it checks, where the trust boundary lies, and what remains risky afterwards. If you cannot do that yet, reread sections one, three, and five. Those three sections carry most of the reasoning that the rest of the note applies.
## References

- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.

- [RFC 9700](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.

- [RFC 6750](https://www.rfc-editor.org/rfc/rfc6750) — IETF. Accessed 2026-11-27.

- [RFC 7636](https://www.rfc-editor.org/rfc/rfc7636) — IETF. Accessed 2026-11-27.

- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE. Accessed 2026-11-27.
