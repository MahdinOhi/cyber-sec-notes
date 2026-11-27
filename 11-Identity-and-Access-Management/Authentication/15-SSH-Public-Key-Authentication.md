---
title: SSH Public-Key Authentication
module: Identity and Access Management
category: Authentication
difficulty: Intermediate
tags:
  - iam
  - authentication
  - ssh
  - public-key
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# SSH Public-Key Authentication

> [!info]+ Key idea
>
> SSH proves possession of a private key by signing a session identifier and exchange data. The server stores only authorized public keys.

> [!warning]+ Authorized practice
>
> All examples in this note use synthetic identities and isolated lab systems. Never test authentication controls against systems you do not own or have written permission to assess. Never place a real password, token, private key, or recovery code in a note or a log.

## 1. Fundamentals and purpose

Authentication is the act of proving a claimed digital identity before a system grants access. This topic is one part of that problem, and this note explains it from first principles. Authorization decides what an authenticated party may do, so authentication must come first. Auditing also depends on it, because a log entry is only useful when the system knows which identity performed the action.
SSH public-key authentication is a method in the Secure Shell protocol where a client signs data derived from the established session with its private key. The server verifies the signature against a public key listed in the user's authorized keys. No reusable password is sent over the connection.
The general problem is trust across a boundary. A verifier cannot see the party on the other side of a connection, and it cannot assume that data arriving over a network is honest. It therefore needs evidence that it can check by itself. Password login exposes a reusable secret to every server and allows online guessing. A private key stays on the client, and the signature is bound to one session so that it cannot be replayed.
You meet SSH public-key authentication in remote administration, automated deployment, Git operations, and jump hosts. The design goal is always the same: make a legitimate proof easy to produce and check, while making a stolen, copied, or guessed proof useless to an attacker.
A lab administrator generates an Ed25519 key pair with an empty synthetic passphrase, installs only the public key on a disposable virtual machine, and confirms that password authentication is disabled for that test user.
How to read this note: the sections move from fundamentals to internal structure, then to security analysis, a practical example, design comparisons, advanced operation, and finally detection. The same SSH public-key authentication scenario is used throughout so that you can follow one example end to end. Read the fundamentals first even if you already know the terminology, because the later sections assume the exact definitions given here.
After studying this note you should be able to define SSH public-key authentication in your own words, name its main components, explain the checks that a verifier must perform, distinguish it from nearby mechanisms, and describe the signals that would show it is failing. Those outcomes matter more than memorising a list of terms, because the details of products change while the underlying reasoning stays stable.
## 2. Terminology and mental model

Precise words prevent design mistakes. The following terms are used throughout this note and in the rest of the Identity and Access Management module.
| Term | Meaning |
| --- | --- |
| Claim | A statement that a party makes about its identity, for example a user name or a certificate. |
| Verifier | The component that checks a claim and decides whether to accept it. |
| Trust boundary | A point where data crosses from one security domain to another and must be checked again. |
| Replay | The reuse of a valid proof at a later time by a party that did not create it. |
| Key pair | A private key and matching public key. |
| Authorized keys | The server-side list of public keys allowed for an account. |
| Agent | A process that holds unlocked keys and answers signing requests. |
| Passphrase | A local secret used to encrypt a private key at rest. |
| Known hosts | The client-side record of server host keys. |
| Host key | A server key used to prove the server identity. |

A useful mental model has three roles. A claimant makes a claim. A verifier checks the claim. A trusted authority supplies whatever the verifier needs in order to check it, such as a public key, a policy, or a stored verifier. The server trusts public keys listed for an account. The trust decision is the authorized keys entry, so control over that file is equivalent to control over the account.
Map these roles onto a concrete system before you read further. In a small application the claimant is a browser, the verifier is a server, and the trusted authority is a local database. In a federated deployment the claimant is still a browser, but the verifier may be a relying party and the authority an identity provider. The responsibilities do not disappear when they move between machines, they only become easier to lose track of. This is why SSH public-key authentication is used in remote administration, automated deployment, Git operations, and jump hosts and why each deployment should name the component that owns each role.
## 3. Architecture and internal structure

The components below form a typical SSH public-key authentication arrangement. Real products add caching, queuing, and monitoring, but the logical responsibilities stay the same.
```mermaid
flowchart LR
  A["SSH client connects"] --> B["Server sends session data"]
  B --> C["Agent signs with private key"]
  C --> D["Server verifies with authorized public key"]
  D --> E{"Signature valid"}
  E -->|"yes"| F["Open session"]
  E -->|"no"| G["Try next method"]
```

The diagram below shows the components and the order of the checks. The signature covers session-specific data, so a captured signature cannot open a different session.
| Component | Responsibility |
| --- | --- |
| SSH client | Starts the connection and requests key authentication. |
| SSH agent | Holds the private key and signs session data. |
| SSH server | Verifies signatures against authorized keys. |
| Authorized keys file | Stores public keys for each account. |
| Known hosts file | Stores server host keys on the client. |

An authorized keys entry contains a key type, an encoded public key, and an optional comment. Options can restrict the key to a command, a source address, or a forwarding policy. Restrictions matter because a key without options grants full account access.
State is another important part of the design. Some state is long lived, such as an enrolled key or a stored verifier. Some state is short lived, such as a nonce, a challenge, or a session identifier. Short-lived state must expire on time and must be bound to the party that requested it. If it is not, an attacker can substitute their own value and reuse a proof that was meant for somebody else.
Dependencies deserve the same scrutiny as state. A verifier that needs a remote policy service, a shared secret store, or a revocation feed must decide what to do when that dependency is slow or unavailable. Public keys are installed on the server. Private keys remain on the client. Agent forwarding crosses a boundary because a remote host can request signatures, so it should be avoided unless required. A safe design makes the failure explicit, denies the decision when required data is missing, and records the reason so that an operator can distinguish an outage from an attack.
## 4. Step-by-step operation

The sequence below describes one normal run. Failure handling is described after the list.
1. The client establishes a transport connection with the server.
2. The client validates the server host key.
3. The client proposes public-key authentication for a user name.
4. The server checks whether the offered public key is authorized.
5. The server sends data derived from the session exchange.
6. The agent signs that data with the private key.
7. The server verifies the signature and opens the session or tries another method.
Every step that accepts external input is a checkpoint. A checkpoint that silently ignores bad input turns a safety mechanism into decoration. The verifier should reject the request, record a structured event, and continue with a default-deny decision. An unrestricted key that is copied to several hosts becomes a universal administrative credential.
Order matters as much as presence. Cheap checks should run before expensive ones, and a check that establishes identity should run before a decision that uses that identity. A key left authorized after a user leaves creates an access path that password rotation will not close.
## 5. Security analysis

Security analysis starts with the assets. The main protected asset or assets are private key confidentiality and integrity of authorized keys files. Secondary assets include the integrity of the decision, the freshness of each proof, and the audit record that describes the outcome.
- Confidentiality: the private key and its passphrase must not be readable by parties that only need to verify a proof.
- Integrity: an attacker must not be able to alter a claim, a challenge, or a decision without detection.
- Freshness: a proof captured today must not work again tomorrow.
- Accountability: the system must record which identity was accepted, when, and by which verifier.
- Availability: a legitimate user must not be locked out by an attacker sending malformed requests.

STRIDE is a useful checklist because it asks a different question for each threat category. The table applies it to SSH public-key authentication.
| Category | Question | Concrete risk and control |
| --- | --- | --- |
| Spoofing | Can an attacker impersonate the server? | Verify host keys and use known hosts entries. |
| Tampering | Can authorized keys be edited by an attacker? | Restrict file permissions and monitor changes. |
| Repudiation | Can key use be traced? | Log authentication events with key fingerprints. |
| Information disclosure | Can a private key be read from disk? | Encrypt the key with a passphrase and use an agent. |
| Denial of service | Can many failed attempts exhaust resources? | Limit authentication attempts and connections. |
| Elevation of privilege | Can a user key reach root? | Restrict keys and disable direct root login. |

Trust boundaries occur where the claimant sends data to the verifier, where the verifier reads stored state, and where a decision is passed to an application. Public keys are installed on the server. Private keys remain on the client. Agent forwarding crosses a boundary because a remote host can request signatures, so it should be avoided unless required.
The controls below are the ones that matter most in practice.
- Prefer Ed25519 keys for new deployments.
- Protect private keys with a passphrase and an agent.
- Disable password authentication where key management is mature.
- Restrict authorized keys with options such as permitted source and forced command.
- Verify host keys through a trusted channel on first use.

Residual risk remains after all controls are applied. An unlocked agent on a compromised client can sign arbitrary requests. Avoid agent forwarding to untrusted hosts.
Risk acceptance should be written down. Name the asset, the threat that remains, the control that was chosen, and the reason the remaining exposure is acceptable. For humans, a passphrase-protected key is a good baseline. For workloads, prefer short-lived certificates or tightly scoped keys. Review that decision when the system changes, because a control that was adequate for one deployment may be inadequate after a new interface or a new identity store is added.
## 6. Practical implementation

Purpose: the example shows a small, readable implementation of the core check used by SSH public-key authentication. It is a teaching example, not a production service.
Prerequisites: Python 3.10 or newer, a disposable virtual environment, and an isolated directory. Run everything on a local lab machine. Dependencies: OpenSSH client tools. Python is not required for this example.
Installation: create a virtual environment, install the listed packages from a trusted index, and pin their versions in a lock file before any deployment.
```bash
python -m venv .venv
.venv/bin/activate
pip install 
```

The following bash example keeps the secret out of source code by reading it from an environment variable. Do not replace the library call with a hand-written cryptographic routine.
```bash
mkdir -p ~/ssh-key-lab && cd ~/ssh-key-lab
ssh-keygen -t ed25519 -f lab_key -C "lab-user@synthetic"
ssh-keygen -lf lab_key.pub
chmod 700 ~/ssh-key-lab
chmod 600 lab_key
cat lab_key.pub
```

ssh-keygen creates an Ed25519 pair. The -f flag sets the output file, and -C adds a synthetic comment. The fingerprint command shows a short identifier for logs. Permissions restrict access to the private key.
Code validation status: NOT_TESTED in this vault. Any output described here is illustrative and was not captured from an executed run.
Execution: set the environment variable in the shell, save the file as ssh_key_lab.sh, and run it with the interpreter. Run in an isolated lab directory. The final command prints the public key that can be copied to a disposable server's authorized keys file.
Expected output format: A fingerprint line and an encoded public key line. Exact values depend on generated randomness and must not be fabricated.
Error handling: An existing output file triggers an overwrite prompt. Use a new directory to avoid destroying keys.
Security considerations: Never share lab_key. Copy only the .pub file. Never commit private keys to a repository.
Limitations: This example generates a key pair but does not configure a server or disable passwords.
Testing: Confirm that ssh-keygen -lf on the public key prints the same fingerprint as the private key check.
Validate in stages. First check that the code parses. Second check a known-good synthetic input. Third check a wrong input and confirm denial. Fourth check malformed input and confirm a clean error rather than a stack trace. This example generates a key pair but does not configure a server or disable passwords. Record what you ran and what you observed. Do not describe output as captured unless you actually ran the commands in the target environment.
## 7. Design choices and comparisons

No authentication mechanism is free. The table compares the options that a designer usually considers when working on SSH public-key authentication.
| Option | Strength | Cost or limitation |
| --- | --- | --- |
| Password login | Simple to roll out | Reusable and guessable |
| Key without passphrase | Convenient for automation | Any file read is a full compromise |
| Key with passphrase and agent | Strong interactive login | Agent can be abused locally |
| Certificate-backed SSH | Central expiry and revocation | Requires certificate authority |

For humans, a passphrase-protected key is a good baseline. For workloads, prefer short-lived certificates or tightly scoped keys.
Choose the option that matches the threat model and the value of the protected asset. A low-value internal tool and a public banking service do not need the same assurance. Document the choice so that a future reviewer can understand why it was made.
Old and new mechanisms often coexist during migration. A dual-read period lets a verifier accept both formats while new records use the preferred one. For humans, a passphrase-protected key is a good baseline. For workloads, prefer short-lived certificates or tightly scoped keys. End the dual-read period on a dated plan, because a permanent fallback becomes the weakest path an attacker will choose.
## 8. Advanced topics and large-scale operation

SSH certificates bind a key to an identity and a lifetime, reducing the need to distribute authorized keys to every server.
A forced command option restricts a key to one operation, which is useful for backup and monitoring accounts.
Key fingerprints in logs allow investigators to identify which key was used without storing key material.
Regular key inventory reviews find stale keys left by departed users.
At large scale, the hard part is consistency. Many services must make the same decision with the same version of the policy and the same view of revoked or enrolled state. Teams solve this with shared libraries, central policy services, and versioned configuration. Each approach adds a dependency, so the dependency itself becomes part of the trust boundary and must be monitored.
Operational ownership is part of the design. Assign an owner to every policy, every registry, and every automation identity that participates in SSH public-key authentication. Record how a change is reviewed, how a rollback is performed, and how you will know that a rollout behaved as expected. SSH certificates bind a key to an identity and a lifetime, reducing the need to distribute authorized keys to every server.
## 9. Failure modes and recovery

When SSH public-key authentication fails, the impact is rarely limited to one login screen. A key left authorized after a user leaves creates an access path that password rotation will not close.
Recover in a deliberate order. First stop accepting the affected proof. Second, identify every decision that used it inside the exposure window. Third, revoke the affected credential or session and require re-enrollment where needed. Fourth, record the timeline in an incident ticket. Finally, change the control that allowed the failure, then test the change in the lab before returning to normal operation.
A failure is also a source of learning. Keep counters for rejected proofs, expired challenges, and verifier errors. A sudden change in any of these counters is often the earliest sign of an attack or a misconfiguration.
Connect this note to incident response before an incident happens. Decide who can stop accepting the affected proof, who can revoke credentials, and how you will identify decisions made inside the exposure window. A key left authorized after a user leaves creates an access path that password rotation will not close. Rehearse the sequence with synthetic data so that the real response is calm and repeatable.
## 10. Common mistakes and verification checklist

- Leaving password authentication enabled while believing key login is mandatory.
- Enabling agent forwarding on untrusted hosts.
- Sharing one key among several administrators.
- Treating a successful decode of a token or certificate as a successful validation. Decoding only reads data, it does not prove trust.
- Reusing one secret across several systems. A single leak then affects every system that shares the secret.
- Assuming transport encryption removes the need for application-level checks. Encryption protects data in transit, not a decision made by the application.

Before you accept a design, ask the following questions in order. Each question should have a documented answer.
- Which exact evidence does the verifier check, and which fields does it ignore?
- Where is the freshness value created, stored, and expired?
- What happens when a required check fails or a dependency is unavailable?
- Can a proof captured from one session be used in another session?
- Does the audit record contain enough detail to reconstruct the decision without storing a secret?
Review cadence should match the rate of change in the surrounding system. Revisit this checklist after a library upgrade, a policy change, a new login interface, or any incident involving SSH public-key authentication. Keep the review short and recorded. A checklist that nobody uses is worse than no checklist, because it creates the impression of control without the substance.
## 11. Monitoring and useful signals

Authentication telemetry is a detection control. The following signals are worth recording for SSH public-key authentication.
- Authentication events by key fingerprint.
- Authorized keys files changed outside a managed workflow.
- Use of deprecated key types such as DSA.
- Keys with no expiry or no inventory owner.

Log structured events with a timestamp, a synthetic subject identifier, a result, a reason code, and a verifier identifier. Never log the secret itself. Correlate events by session or request identifier so that an analyst can follow one attempt from the first claim to the final decision.
Tune alerts before you enable them. Run each rule against a week of synthetic or historical lab events, measure how often it fires, and adjust the threshold so that an analyst can act on every alert. Authentication events by key fingerprint. is a useful starting signal, but it should be combined with context rather than used alone.
## 10. Relationship to other IAM topics

Authentication does not stand alone. The following notes in this domain explain neighbouring ideas in more detail.
- [[12-Public-Key-Cryptography-Authentication]] — explains the underlying key pair model
- [[13-Digital-Signatures-and-Challenge-Response]] — details how SSH binds a signature to a session
- [[21-Certificate-Lifecycle-Management]] — covers expiry and rotation at scale

For material outside this domain, consult the Web Security notes on transport protections and the Cryptography notes on hashing and signatures. Those notes explain the primitives that this note uses but does not reimplement.
Suggested study sequence. Start with the fundamentals note in this category, then read the note on factors, and then follow the chain into the mechanism described here. After that, read the related note listed first above and work through any matching lab. The key idea to carry forward is this: SSH proves possession of a private key by signing a session identifier and exchange data. The server stores only authorized public keys. Return to the security analysis at the end, because it reads differently once you have seen the mechanism running.
Keep a small comparison table of your own as you study. Write one row for each mechanism you meet and record what evidence it uses, what it stores, what it sends over the network, and what happens when it fails. For humans, a passphrase-protected key is a good baseline. For workloads, prefer short-lived certificates or tightly scoped keys. Over time that table becomes a personal reference that is faster to consult than any single note.
Final check. Explain SSH public-key authentication to an imaginary beginner in four sentences: what problem it solves, what evidence it checks, where the trust boundary lies, and what remains risky afterwards. If you cannot do that yet, reread sections one, three, and five. Those three sections carry most of the reasoning that the rest of the note applies.
## References

- [OpenSSH manual](https://man.openbsd.org/ssh) — OpenBSD. Accessed 2026-11-27.

- [ssh-keygen manual](https://man.openbsd.org/ssh-keygen) — OpenBSD. Accessed 2026-11-27.

- [RFC 8446](https://www.rfc-editor.org/rfc/rfc8446) — IETF. Accessed 2026-11-27.

- [NIST SP 800-63-4](https://pages.nist.gov/800-63-4/) — NIST. July 2025. Accessed 2026-11-27.

- [OpenSSL documentation](https://docs.openssl.org/) — OpenSSL Project. Accessed 2026-11-27.
