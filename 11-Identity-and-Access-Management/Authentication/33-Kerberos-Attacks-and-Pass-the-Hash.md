---
title: Kerberos Attacks and Pass-the-Hash
module: Identity and Access Management
category: Authentication
difficulty: Advanced
tags:
  - iam
  - authentication
  - attacks
  - kerberos
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Kerberos Attacks and Pass-the-Hash

> [!info]+ Key idea
>
> Kerberos and NTLM attacks abuse stored authentication material. Pass-the-hash uses a password hash directly, and ticket attacks reuse Kerberos tickets without knowing the password.

> [!warning]+ Authorized practice
>
> All examples in this note use synthetic identities and isolated lab systems. Never test authentication controls against systems you do not own or have written permission to assess. Never place a real password, token, private key, or recovery code in a note or a log.

## 1. Fundamentals and purpose

Authentication is the act of proving a claimed digital identity before a system grants access. This topic is one part of that problem, and this note explains it from first principles. Authorization decides what an authenticated party may do, so authentication must come first. Auditing also depends on it, because a log entry is only useful when the system knows which identity performed the action.
Pass-the-hash is a technique that uses a stored password hash as the authentication credential instead of the plaintext password. Kerberos ticket attacks reuse captured tickets or request service tickets with stolen key material. Both rely on credentials that are reusable inside a Windows domain.
The general problem is trust across a boundary. A verifier cannot see the party on the other side of a connection, and it cannot assume that data arriving over a network is honest. It therefore needs evidence that it can check by itself. When a protocol accepts a hash or a ticket as proof, the plaintext password is not required. An attacker who extracts credential material from one compromised host can authenticate as that account elsewhere.
You meet Kerberos and pass-the-hash attacks in Active Directory labs, incident response exercises, and authorized penetration tests on isolated Windows domains. The design goal is always the same: make a legitimate proof easy to produce and check, while making a stolen, copied, or guessed proof useless to an attacker.
In an isolated lab domain, a synthetic account's hash is obtained from a test host and reused to authenticate to another lab host. Defensive telemetry records an unusual logon type and a new source for that account.
How to read this note: the sections move from fundamentals to internal structure, then to security analysis, a practical example, design comparisons, advanced operation, and finally detection. The same Kerberos and pass-the-hash attacks scenario is used throughout so that you can follow one example end to end. Read the fundamentals first even if you already know the terminology, because the later sections assume the exact definitions given here.
After studying this note you should be able to define Kerberos attacks and pass-the-hash in your own words, name its main components, explain the checks that a verifier must perform, distinguish it from nearby mechanisms, and describe the signals that would show it is failing. Those outcomes matter more than memorising a list of terms, because the details of products change while the underlying reasoning stays stable.
## 2. Terminology and mental model

Precise words prevent design mistakes. The following terms are used throughout this note and in the rest of the Identity and Access Management module.
| Term | Meaning |
| --- | --- |
| Claim | A statement that a party makes about its identity, for example a user name or a certificate. |
| Verifier | The component that checks a claim and decides whether to accept it. |
| Trust boundary | A point where data crosses from one security domain to another and must be checked again. |
| Replay | The reuse of a valid proof at a later time by a party that did not create it. |
| Pass-the-hash | Using a password hash directly as a credential. |
| Ticket | A Kerberos credential issued for a service. |
| TGT | Ticket granting ticket used to request service tickets. |
| NTLM | An older challenge-response protocol that stores password hashes. |
| LSASS | A Windows process that holds credential material. |
| Lateral movement | Moving from one compromised host to another. |

A useful mental model has three roles. A claimant makes a claim. A verifier checks the claim. A trusted authority supplies whatever the verifier needs in order to check it, such as a public key, a policy, or a stored verifier. These attacks are a consequence of reusable credentials and shared secrets.Reducing reuse, protecting credential material, and monitoring lateral authentication are the core defences.
Map these roles onto a concrete system before you read further. In a small application the claimant is a browser, the verifier is a server, and the trusted authority is a local database. In a federated deployment the claimant is still a browser, but the verifier may be a relying party and the authority an identity provider. The responsibilities do not disappear when they move between machines, they only become easier to lose track of. This is why Kerberos and pass-the-hash attacks is used in Active Directory labs, incident response exercises, and authorized penetration tests on isolated Windows domains and why each deployment should name the component that owns each role.
## 3. Architecture and internal structure

The components below form a typical Kerberos and pass-the-hash attacks arrangement. Real products add caching, queuing, and monitoring, but the logical responsibilities stay the same.
```mermaid
flowchart LR
  A["Compromised lab host"] --> B["Obtain hash or ticket"]
  B --> C["Present material to target"]
  C --> D["Target asks domain controller"]
  D --> E["Authentication succeeds"]
  E --> F["Detection sees unusual source"]
```

The diagram below shows the components and the order of the checks. The attacker skips the password step because the stolen material is accepted as proof.
| Component | Responsibility |
| --- | --- |
| Compromised host | Source of stolen credential material. |
| Credential store | Holds hashes or tickets in memory. |
| Domain controller | Issues tickets and validates authentication. |
| Target host | Accepts the reused credential. |
| Detection system | Correlates logon events across hosts. |

Kerberos message flow follows AS-REQ and AS-REP for the initial ticket, TGS-REQ and TGS-REP for service tickets, and AP-REQ and AP-REP for service access. Defenders should not invent extra fields. Monitoring focuses on where and when tickets and hashes are used, not on protocol internals alone.
State is another important part of the design. Some state is long lived, such as an enrolled key or a stored verifier. Some state is short lived, such as a nonce, a challenge, or a session identifier. Short-lived state must expire on time and must be bound to the party that requested it. If it is not, an attacker can substitute their own value and reuse a proof that was meant for somebody else.
Dependencies deserve the same scrutiny as state. A verifier that needs a remote policy service, a shared secret store, or a revocation feed must decide what to do when that dependency is slow or unavailable. Credential material crosses from one host to another. The domain controller is a trusted authority. Each host is a trust boundary that should not expose credentials reusable elsewhere. A safe design makes the failure explicit, denies the decision when required data is missing, and records the reason so that an operator can distinguish an outage from an attack.
## 4. Step-by-step operation

The sequence below describes one normal run. Failure handling is described after the list.
1. An attacker compromises one host in an isolated lab domain.
2. Credential material such as a hash or ticket is obtained from that host.
3. The attacker presents the material to a second host.
4. The second host authenticates the material with the domain controller.
5. A session is created under the stolen account identity.
6. The defender correlates logon events from the new source.
7. The account is contained and its credential material is rotated.
Every step that accepts external input is a checkpoint. A checkpoint that silently ignores bad input turns a safety mechanism into decoration. The verifier should reject the request, record a structured event, and continue with a default-deny decision. Reuse of administrative credentials across hosts turns one compromise into domain-wide access.
Order matters as much as presence. Cheap checks should run before expensive ones, and a check that establishes identity should run before a decision that uses that identity. A stolen administrative credential can be used across many hosts before an alert is triaged.
## 5. Security analysis

Security analysis starts with the assets. The main protected asset or assets are credential material in memory and the integrity of domain authentication. Secondary assets include the integrity of the decision, the freshness of each proof, and the audit record that describes the outcome.
- Confidentiality: password hashes, tickets, and encryption keys must not be readable by parties that only need to verify a proof.
- Integrity: an attacker must not be able to alter a claim, a challenge, or a decision without detection.
- Freshness: a proof captured today must not work again tomorrow.
- Accountability: the system must record which identity was accepted, when, and by which verifier.
- Availability: a legitimate user must not be locked out by an attacker sending malformed requests.

STRIDE is a useful checklist because it asks a different question for each threat category. The table applies it to Kerberos and pass-the-hash attacks.
| Category | Question | Concrete risk and control |
| --- | --- | --- |
| Spoofing | Can a stolen hash authenticate as the user? | Restrict credential exposure and use privileged separation. |
| Tampering | Can ticket contents be modified? | Kerberos protects tickets cryptographically; protect the keys. |
| Repudiation | Can lateral logons be traced? | Collect logon events on all hosts and forward them centrally. |
| Information disclosure | Can hashes be extracted from memory? | Use credential guard and restrict local administration. |
| Denial of service | Can account lockout be triggered? | Avoid domain-wide lockout policies that attackers can weaponise. |
| Elevation of privilege | Can a standard hash reach domain admin? | Separate administrative accounts and limit logon scope. |

Trust boundaries occur where the claimant sends data to the verifier, where the verifier reads stored state, and where a decision is passed to an application. Credential material crosses from one host to another. The domain controller is a trusted authority. Each host is a trust boundary that should not expose credentials reusable elsewhere.
The controls below are the ones that matter most in practice.
- Use distinct administrative accounts with limited logon scope.
- Enable credential protection features on supported systems.
- Disable legacy protocols where they are not required.
- Monitor logon events from unexpected sources.
- Rotate credentials after a confirmed compromise.

Residual risk remains after all controls are applied. Determined attackers with local administrative access can often obtain some credential material. Detection and segmentation limit the blast radius.
Risk acceptance should be written down. Name the asset, the threat that remains, the control that was chosen, and the reason the remaining exposure is acceptable. Layered identity and host controls are more effective than any single mitigation. Review that decision when the system changes, because a control that was adequate for one deployment may be inadequate after a new interface or a new identity store is added.
## 6. Practical implementation

Purpose: the example shows a small, readable implementation of the core check used by Kerberos and pass-the-hash attacks. It is a teaching example, not a production service.
Prerequisites: Python 3.10 or newer, a disposable virtual environment, and an isolated directory. Run everything on a local lab machine. Dependencies: Python standard library only. No offensive tooling is used.
Installation: create a virtual environment, install the listed packages from a trusted index, and pin their versions in a lock file before any deployment.
```bash
python -m venv .venv
.venv/bin/activate
pip install 
```

The following python example keeps the secret out of source code by reading it from an environment variable. Do not replace the library call with a hand-written cryptographic routine.
```python
EVENTS = [
    ("lab-admin", "host-1", "host-1"),
    ("lab-admin", "host-1", "host-2"),
]

def unusual(events):
    first_host = {}
    alerts = []
    for account, source, target in events:
        baseline = first_host.setdefault(account, source)
        if source != baseline and target != source:
            alerts.append((account, source, target))
    return alerts

print(unusual(EVENTS))
```

The function flags an account authenticating to another host from a source other than its baseline. Real detection needs richer context and tuning.
Code validation status: NOT_TESTED in this vault. Any output described here is illustrative and was not captured from an executed run.
Execution: set the environment variable in the shell, save the file as lateral_correlation.py, and run it with the interpreter. Save as lateral_correlation.py and run python lateral_correlation.py. All hosts and accounts are synthetic.
Expected output format: A list containing one tuple for the second event.
Error handling: Malformed events raise exceptions. Validate event shape before analysis.
Security considerations: Do not include real host names, ticket values, or hashes in analytic examples.
Limitations: This is a simple correlation illustration, not a complete detection rule.
Testing: Add an event from the baseline host and confirm that it is not flagged.
Validate in stages. First check that the code parses. Second check a known-good synthetic input. Third check a wrong input and confirm denial. Fourth check malformed input and confirm a clean error rather than a stack trace. This is a simple correlation illustration, not a complete detection rule. Record what you ran and what you observed. Do not describe output as captured unless you actually ran the commands in the target environment.
## 7. Design choices and comparisons

No authentication mechanism is free. The table compares the options that a designer usually considers when working on Kerberos and pass-the-hash attacks.
| Option | Strength | Cost or limitation |
| --- | --- | --- |
| Single shared admin account | Simple operations | Large blast radius when stolen |
| Separated admin accounts | Limits lateral reuse | More accounts to manage |
| Just-in-time privilege | Small exposure window | Requires approval workflow |
| Credential protection | Blocks common extraction | Needs supported hardware and OS |

Layered identity and host controls are more effective than any single mitigation.
Choose the option that matches the threat model and the value of the protected asset. A low-value internal tool and a public banking service do not need the same assurance. Document the choice so that a future reviewer can understand why it was made.
Old and new mechanisms often coexist during migration. A dual-read period lets a verifier accept both formats while new records use the preferred one. Layered identity and host controls are more effective than any single mitigation. End the dual-read period on a dated plan, because a permanent fallback becomes the weakest path an attacker will choose.
## 8. Advanced topics and large-scale operation

Kerberos message sequence in RFC 4120 is AS-REQ and AS-REP, then TGS-REQ and TGS-REP, then AP-REQ and AP-REP.
Privileged accounts should not log on to ordinary workstations.
Credential rotation after compromise must include tickets and keys, not only passwords.
Detection engineering should use synthetic attack data to validate rules before deployment.
At large scale, the hard part is consistency. Many services must make the same decision with the same version of the policy and the same view of revoked or enrolled state. Teams solve this with shared libraries, central policy services, and versioned configuration. Each approach adds a dependency, so the dependency itself becomes part of the trust boundary and must be monitored.
Operational ownership is part of the design. Assign an owner to every policy, every registry, and every automation identity that participates in Kerberos and pass-the-hash attacks. Record how a change is reviewed, how a rollback is performed, and how you will know that a rollout behaved as expected. Kerberos message sequence in RFC 4120 is AS-REQ and AS-REP, then TGS-REQ and TGS-REP, then AP-REQ and AP-REP.
## 9. Attack profile

### Objective

Authenticate to systems using stolen password hashes or Kerberos tickets without knowing the plaintext password, in order to move laterally or reach privileged accounts.

### Prerequisites

A compromised host in an authorized lab domain, access to credential material in memory or on disk, and one or more target systems that accept the same credential.

### Mechanism

The attacker extracts reusable material and presents it directly to a target. Kerberos and NTLM may accept the hash or ticket as proof, so no password cracking is required. Ticket-based variants request or reuse service tickets.

### Impact

Lateral movement, privilege escalation, and potential compromise of domain-wide resources under the stolen identity.

### Detection

Correlate logon events across hosts, alert on administrative accounts logging on to unexpected systems, monitor access to credential storage processes, and watch for unusual ticket requests.

### Prevention

Credential separation, restricted administrative logon scope, credential protection features, disabling legacy protocols where possible, and rapid rotation after compromise.

### Log evidence

Collect logon type, account, source host, target host, timestamp, and process metadata. Never record hashes or tickets in log entries.

Worked lab view. In an authorized lab, reproduce the attack with synthetic accounts and record which signal appears first. Then apply one prevention control at a time and observe which part of the mechanism breaks. This turns the abstract description above into a concrete causal chain that you can explain to somebody else.
Defensive ordering. Prevention is cheaper than detection, and detection is cheaper than recovery. Credential separation, restricted administrative logon scope, credential protection features, disabling legacy protocols where possible, and rapid rotation after compromise. Keep that order in mind when you review a design, and ask whether a control fails closed. A control that leaves access open when it breaks is worse than one that causes a short outage.
Reporting and evidence. Collect logon type, account, source host, target host, timestamp, and process metadata. Never record hashes or tickets in log entries. Preserve those fields with a clear retention period and restrict who can change them. An investigation that cannot reconstruct the attack path will also fail to prove that a fix worked.
Residual exposure. Even with all controls in place, a determined attacker may find a path that was not modelled. Determined attackers with local administrative access can often obtain some credential material. Detection and segmentation limit the blast radius. Treat the attack profile as a living document and update it when the protocol, the product, or the observed threat changes.
Practice loop. Run the lab version of this attack twice. On the first run, change nothing and record the evidence that appears. On the second run, enable one prevention control and record which step of the mechanism no longer works. Authenticate to systems using stolen password hashes or Kerberos tickets without knowing the plaintext password, in order to move laterally or reach privileged accounts. This comparison is the cleanest way to learn why a control matters, and it gives you a short story you can tell when explaining the attack to a colleague.
## 10. Relationship to other IAM topics

Authentication does not stand alone. The following notes in this domain explain neighbouring ideas in more detail.
- [[29-Brute-Force-and-Spraying]] — contrasts guessing with credential reuse
- [[32-Session-Hijacking-and-Token-Theft]] — compares token theft with hash reuse
- [[20-Client-Certificates]] — offers a non-reusable alternative in some contexts

For material outside this domain, consult the Web Security notes on transport protections and the Cryptography notes on hashing and signatures. Those notes explain the primitives that this note uses but does not reimplement.
Suggested study sequence. Start with the fundamentals note in this category, then read the note on factors, and then follow the chain into the mechanism described here. After that, read the related note listed first above and work through any matching lab. The key idea to carry forward is this: Kerberos and NTLM attacks abuse stored authentication material. Pass-the-hash uses a password hash directly, and ticket attacks reuse Kerberos tickets without knowing the password. Return to the security analysis at the end, because it reads differently once you have seen the mechanism running.
Keep a small comparison table of your own as you study. Write one row for each mechanism you meet and record what evidence it uses, what it stores, what it sends over the network, and what happens when it fails. Layered identity and host controls are more effective than any single mitigation. Over time that table becomes a personal reference that is faster to consult than any single note.
Final check. Explain Kerberos attacks and pass-the-hash to an imaginary beginner in four sentences: what problem it solves, what evidence it checks, where the trust boundary lies, and what remains risky afterwards. If you cannot do that yet, reread sections one, three, and five. Those three sections carry most of the reasoning that the rest of the note applies.
## References

- [RFC 4120](https://www.rfc-editor.org/rfc/rfc4120) — IETF. Accessed 2026-11-27.

- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE. Accessed 2026-11-27.

- [NIST SP 800-63-4](https://pages.nist.gov/800-63-4/) — NIST. July 2025. Accessed 2026-11-27.

- [CISA guidance on MFA](https://www.cisa.gov/resources-tools/resources/multi-factor-authentication) — CISA. Accessed 2026-11-27.

- [OpenSSL documentation](https://docs.openssl.org/) — OpenSSL Project. Accessed 2026-11-27.
