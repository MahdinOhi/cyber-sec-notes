---
title: Certificate Revocation CRL and OCSP
module: Identity and Access Management
category: Authentication
difficulty: Advanced
tags:
  - iam
  - authentication
  - certificates
  - revocation
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Certificate Revocation CRL and OCSP

> [!info]+ Key idea
>
> Revocation withdraws trust before a certificate expires. CRL publishes a list, while OCSP answers per certificate. Short lifetimes reduce dependence on both.

> [!warning]+ Authorized practice
>
> All examples in this note use synthetic identities and isolated lab systems. Never test authentication controls against systems you do not own or have written permission to assess. Never place a real password, token, private key, or recovery code in a note or a log.

## 1. Fundamentals and purpose

Authentication is the act of proving a claimed digital identity before a system grants access. This topic is one part of that problem, and this note explains it from first principles. Authorization decides what an authenticated party may do, so authentication must come first. Auditing also depends on it, because a log entry is only useful when the system knows which identity performed the action.
A certificate revocation list, or CRL, is a signed list of serial numbers that a certificate authority no longer considers valid. OCSP is a protocol that returns the status of one certificate on request. Relying parties use these mechanisms to reject certificates that are still within their validity period but should no longer be trusted.
The general problem is trust across a boundary. A verifier cannot see the party on the other side of a connection, and it cannot assume that data arriving over a network is honest. It therefore needs evidence that it can check by itself. A certificate cannot be recalled once delivered. Without revocation, a stolen private key remains useful until the certificate expires. Revocation mechanisms solve this but add availability and privacy considerations.
You meet certificate revocation in TLS validation, client certificate authentication, code signing, and enterprise PKI. The design goal is always the same: make a legitimate proof easy to produce and check, while making a stolen, copied, or guessed proof useless to an attacker.
A lab authority issues a certificate, adds its serial number to a generated CRL, and a verifier rejects the certificate when it appears on that list. A second exercise describes an OCSP request without contacting a real responder.
How to read this note: the sections move from fundamentals to internal structure, then to security analysis, a practical example, design comparisons, advanced operation, and finally detection. The same certificate revocation scenario is used throughout so that you can follow one example end to end. Read the fundamentals first even if you already know the terminology, because the later sections assume the exact definitions given here.
After studying this note you should be able to define Certificate revocation with CRL and OCSP in your own words, name its main components, explain the checks that a verifier must perform, distinguish it from nearby mechanisms, and describe the signals that would show it is failing. Those outcomes matter more than memorising a list of terms, because the details of products change while the underlying reasoning stays stable.
## 2. Terminology and mental model

Precise words prevent design mistakes. The following terms are used throughout this note and in the rest of the Identity and Access Management module.
| Term | Meaning |
| --- | --- |
| Claim | A statement that a party makes about its identity, for example a user name or a certificate. |
| Verifier | The component that checks a claim and decides whether to accept it. |
| Trust boundary | A point where data crosses from one security domain to another and must be checked again. |
| Replay | The reuse of a valid proof at a later time by a party that did not create it. |
| CRL | A signed list of revoked certificate serial numbers. |
| OCSP | A protocol that returns status for a specific certificate. |
| CRL distribution point | An extension that states where to fetch a CRL. |
| OCSP responder | A service that answers status requests. |
| Stapling | Including a cached OCSP response in the TLS handshake. |
| Soft fail | Accepting a certificate when revocation status cannot be checked. |

A useful mental model has three roles. A claimant makes a claim. A verifier checks the claim. A trusted authority supplies whatever the verifier needs in order to check it, such as a public key, a policy, or a stored verifier. Revocation is a negative signal. The verifier starts from a valid path and then asks whether the authority has withdrawn it. Failure to obtain revocation data is a policy decision, not a silent success.
Map these roles onto a concrete system before you read further. In a small application the claimant is a browser, the verifier is a server, and the trusted authority is a local database. In a federated deployment the claimant is still a browser, but the verifier may be a relying party and the authority an identity provider. The responsibilities do not disappear when they move between machines, they only become easier to lose track of. This is why certificate revocation is used in TLS validation, client certificate authentication, code signing, and enterprise PKI and why each deployment should name the component that owns each role.
## 3. Architecture and internal structure

The components below form a typical certificate revocation arrangement. Real products add caching, queuing, and monitoring, but the logical responsibilities stay the same.
```mermaid
flowchart TD
  A["Validate certificate path"] --> B["Find revocation mechanism"]
  B --> C{"CRL or OCSP"}
  C -->|"CRL"| D["Fetch and verify signed list"]
  C -->|"OCSP"| E["Request status and verify response"]
  D --> F{"Certificate revoked"}
  E --> F
  F -->|"yes"| G["Reject"]
  F -->|"no"| H["Accept if fresh"]
```

The diagram below shows the components and the order of the checks. Revocation checking happens after path validation. Both mechanisms require signature checks and freshness checks.
| Component | Responsibility |
| --- | --- |
| Certificate authority | Publishes revocation information. |
| CRL distribution point | Hosts signed lists. |
| OCSP responder | Answers per-certificate status requests. |
| Relying party | Fetches and validates revocation data. |
| Cache | Stores responses to reduce load and latency. |

A CRL contains an issuer name, an update time, a next update time, and a list of revoked serial numbers with reasons. An OCSP response contains a status of good, revoked, or unknown, together with timestamps and a signature. Both must be validated as coming from an authorised source.
State is another important part of the design. Some state is long lived, such as an enrolled key or a stored verifier. Some state is short lived, such as a nonce, a challenge, or a session identifier. Short-lived state must expire on time and must be bound to the party that requested it. If it is not, an attacker can substitute their own value and reuse a proof that was meant for somebody else.
Dependencies deserve the same scrutiny as state. A verifier that needs a remote policy service, a shared secret store, or a revocation feed must decide what to do when that dependency is slow or unavailable. Revocation data crosses from an external service to the verifier. It is signed data, but freshness and source authorization still matter. A cached response is only as good as its timestamp. A safe design makes the failure explicit, denies the decision when required data is missing, and records the reason so that an operator can distinguish an outage from an attack.
## 4. Step-by-step operation

The sequence below describes one normal run. Failure handling is described after the list.
1. The verifier completes path and name validation.
2. The verifier reads the revocation information access method from the certificate.
3. For a CRL, the verifier fetches the signed list and checks its issuer and dates.
4. For OCSP, the verifier sends a request and checks the signed response.
5. The verifier looks for the certificate serial number and status.
6. The verifier applies policy when revocation data is unavailable.
7. The verifier caches results within their freshness window.
Every step that accepts external input is a checkpoint. A checkpoint that silently ignores bad input turns a safety mechanism into decoration. The verifier should reject the request, record a structured event, and continue with a default-deny decision. A verifier that ignores revocation accepts a certificate whose private key may already be in attacker hands.
Order matters as much as presence. Cheap checks should run before expensive ones, and a check that establishes identity should run before a decision that uses that identity. Revocation outages can cause widespread login failures when a verifier hard-fails and no cached status exists.
## 5. Security analysis

Security analysis starts with the assets. The main protected asset or assets are revocation information integrity and freshness. Secondary assets include the integrity of the decision, the freshness of each proof, and the audit record that describes the outcome.
- Confidentiality: private keys associated with revoked certificates must not be readable by parties that only need to verify a proof.
- Integrity: an attacker must not be able to alter a claim, a challenge, or a decision without detection.
- Freshness: a proof captured today must not work again tomorrow.
- Accountability: the system must record which identity was accepted, when, and by which verifier.
- Availability: a legitimate user must not be locked out by an attacker sending malformed requests.

STRIDE is a useful checklist because it asks a different question for each threat category. The table applies it to certificate revocation.
| Category | Question | Concrete risk and control |
| --- | --- | --- |
| Spoofing | Can an attacker fake a good status? | Validate the signature on revocation data and pin the responder. |
| Tampering | Can a CRL entry be edited? | Verify the authority signature over the whole list. |
| Repudiation | Can revocation publication be traced? | Keep signed publication logs and timestamps. |
| Information disclosure | Can OCSP requests reveal browsing habits? | Use stapling or privacy preserving methods. |
| Denial of service | Can a responder outage block logins? | Cache responses with bounded lifetimes and define policy. |
| Elevation of privilege | Can a revoked admin certificate still work? | Enforce revocation checks on privileged endpoints. |

Trust boundaries occur where the claimant sends data to the verifier, where the verifier reads stored state, and where a decision is passed to an application. Revocation data crosses from an external service to the verifier. It is signed data, but freshness and source authorization still matter. A cached response is only as good as its timestamp.
The controls below are the ones that matter most in practice.
- Prefer short-lived certificates to shrink the revocation window.
- Validate signatures and next-update times on all revocation data.
- Use OCSP stapling to reduce latency and privacy leakage.
- Define a clear policy for unavailable revocation data.
- Monitor CRL and responder availability.

Residual risk remains after all controls are applied. Soft-fail policies preserve availability but can accept revoked certificates. Hard-fail policies improve security but turn responder outages into outages for the service.
Risk acceptance should be written down. Name the asset, the threat that remains, the control that was chosen, and the reason the remaining exposure is acceptable. Many modern deployments combine short lifetimes with stapling to reduce reliance on live revocation checks. Review that decision when the system changes, because a control that was adequate for one deployment may be inadequate after a new interface or a new identity store is added.
## 6. Practical implementation

Purpose: the example shows a small, readable implementation of the core check used by certificate revocation. It is a teaching example, not a production service.
Prerequisites: Python 3.10 or newer, a disposable virtual environment, and an isolated directory. Run everything on a local lab machine. Dependencies: OpenSSL command line tools.
Installation: create a virtual environment, install the listed packages from a trusted index, and pin their versions in a lock file before any deployment.
```bash
python -m venv .venv
.venv/bin/activate
pip install 
```

The following bash example keeps the secret out of source code by reading it from an environment variable. Do not replace the library call with a hand-written cryptographic routine.
```bash
mkdir -p crllab && cd crllab
openssl req -x509 -newkey rsa:2048 -nodes -days 2 \
  -keyout ca.key -out ca.crt -subj "/CN=Lab Revocation CA"
touch index.txt && echo 1000 > serial
openssl ca -config /dev/null -selfsign -keyfile ca.key -in ca.crt \
  -out ca-again.crt -days 1 2>/dev/null || true
openssl crl -help | head -n 5
```

A full CRL lab needs an OpenSSL configuration file with a database. This short example shows the setup steps and the help output; a complete configuration is left as an exercise in the related lab.
Code validation status: NOT_TESTED in this vault. Any output described here is illustrative and was not captured from an executed run.
Execution: set the environment variable in the shell, save the file as crl_lab.sh, and run it with the interpreter. Run in an isolated directory. The final command prints OpenSSL CRL usage hints. It is illustrative and does not produce a real CRL.
Expected output format: A few lines of OpenSSL usage text. No certificate status is asserted by this command.
Error handling: The openssl ca command requires a configuration file and may fail. The example suppresses that expected error with a guard.
Security considerations: Keep all lab keys local and never publish this authority's revocation data.
Limitations: This snippet deliberately does not fabricate CRL contents. Use the configuration driven procedure in a lab for real output.
Testing: Check that openssl crl -help exits successfully and lists input options.
Validate in stages. First check that the code parses. Second check a known-good synthetic input. Third check a wrong input and confirm denial. Fourth check malformed input and confirm a clean error rather than a stack trace. This snippet deliberately does not fabricate CRL contents. Use the configuration driven procedure in a lab for real output. Record what you ran and what you observed. Do not describe output as captured unless you actually ran the commands in the target environment.
## 7. Design choices and comparisons

No authentication mechanism is free. The table compares the options that a designer usually considers when working on certificate revocation.
| Option | Strength | Cost or limitation |
| --- | --- | --- |
| CRL | Simple and cacheable | Large lists and delayed propagation |
| OCSP | Per-certificate status | Requires responder availability and raises privacy issues |
| OCSP stapling | No client-to-responder request | Server must obtain and refresh responses |
| Short-lived certificates | Minimal revocation dependence | Requires automated issuance |

Many modern deployments combine short lifetimes with stapling to reduce reliance on live revocation checks.
Choose the option that matches the threat model and the value of the protected asset. A low-value internal tool and a public banking service do not need the same assurance. Document the choice so that a future reviewer can understand why it was made.
Old and new mechanisms often coexist during migration. A dual-read period lets a verifier accept both formats while new records use the preferred one. Many modern deployments combine short lifetimes with stapling to reduce reliance on live revocation checks. End the dual-read period on a dated plan, because a permanent fallback becomes the weakest path an attacker will choose.
## 8. Advanced topics and large-scale operation

Delta CRLs publish only changes since the previous list, reducing download size.
OCSP responses carry thisUpdate and nextUpdate fields that define their freshness window.
A verifier must decide whether unknown status means accept or reject, and that decision belongs in documented policy.
Certificate transparency and short lifetimes provide complementary detection and risk reduction.
At large scale, the hard part is consistency. Many services must make the same decision with the same version of the policy and the same view of revoked or enrolled state. Teams solve this with shared libraries, central policy services, and versioned configuration. Each approach adds a dependency, so the dependency itself becomes part of the trust boundary and must be monitored.
Operational ownership is part of the design. Assign an owner to every policy, every registry, and every automation identity that participates in certificate revocation. Record how a change is reviewed, how a rollback is performed, and how you will know that a rollout behaved as expected. Delta CRLs publish only changes since the previous list, reducing download size.
## 9. Failure modes and recovery

When certificate revocation fails, the impact is rarely limited to one login screen. Revocation outages can cause widespread login failures when a verifier hard-fails and no cached status exists.
Recover in a deliberate order. First stop accepting the affected proof. Second, identify every decision that used it inside the exposure window. Third, revoke the affected credential or session and require re-enrollment where needed. Fourth, record the timeline in an incident ticket. Finally, change the control that allowed the failure, then test the change in the lab before returning to normal operation.
A failure is also a source of learning. Keep counters for rejected proofs, expired challenges, and verifier errors. A sudden change in any of these counters is often the earliest sign of an attack or a misconfiguration.
Connect this note to incident response before an incident happens. Decide who can stop accepting the affected proof, who can revoke credentials, and how you will identify decisions made inside the exposure window. Revocation outages can cause widespread login failures when a verifier hard-fails and no cached status exists. Rehearse the sequence with synthetic data so that the real response is calm and repeatable.
## 10. Common mistakes and verification checklist

- Accepting an OCSP response from an unauthorised responder.
- Ignoring next-update times on cached data.
- Using a single revocation policy for both low-risk and privileged endpoints.
- Treating a successful decode of a token or certificate as a successful validation. Decoding only reads data, it does not prove trust.
- Reusing one secret across several systems. A single leak then affects every system that shares the secret.
- Assuming transport encryption removes the need for application-level checks. Encryption protects data in transit, not a decision made by the application.

Before you accept a design, ask the following questions in order. Each question should have a documented answer.
- Which exact evidence does the verifier check, and which fields does it ignore?
- Where is the freshness value created, stored, and expired?
- What happens when a required check fails or a dependency is unavailable?
- Can a proof captured from one session be used in another session?
- Does the audit record contain enough detail to reconstruct the decision without storing a secret?
Review cadence should match the rate of change in the surrounding system. Revisit this checklist after a library upgrade, a policy change, a new login interface, or any incident involving certificate revocation. Keep the review short and recorded. A checklist that nobody uses is worse than no checklist, because it creates the impression of control without the substance.
## 11. Monitoring and useful signals

Authentication telemetry is a detection control. The following signals are worth recording for certificate revocation.
- CRL age and next update time.
- OCSP responder latency and error rate.
- Count of certificates rejected as revoked.
- Frequency of soft-fail decisions.

Log structured events with a timestamp, a synthetic subject identifier, a result, a reason code, and a verifier identifier. Never log the secret itself. Correlate events by session or request identifier so that an analyst can follow one attempt from the first claim to the final decision.
Tune alerts before you enable them. Run each rule against a week of synthetic or historical lab events, measure how often it fires, and adjust the threshold so that an analyst can act on every alert. CRL age and next update time. is a useful starting signal, but it should be combined with context rather than used alone.
## 10. Relationship to other IAM topics

Authentication does not stand alone. The following notes in this domain explain neighbouring ideas in more detail.
- [[17-X509-Certificate-Fundamentals]] — introduces the certificate structure
- [[18-Certificate-Chains-and-Validation]] — places revocation in the validation path
- [[21-Certificate-Lifecycle-Management]] — covers renewal and revocation planning

For material outside this domain, consult the Web Security notes on transport protections and the Cryptography notes on hashing and signatures. Those notes explain the primitives that this note uses but does not reimplement.
Suggested study sequence. Start with the fundamentals note in this category, then read the note on factors, and then follow the chain into the mechanism described here. After that, read the related note listed first above and work through any matching lab. The key idea to carry forward is this: Revocation withdraws trust before a certificate expires. CRL publishes a list, while OCSP answers per certificate. Short lifetimes reduce dependence on both. Return to the security analysis at the end, because it reads differently once you have seen the mechanism running.
Keep a small comparison table of your own as you study. Write one row for each mechanism you meet and record what evidence it uses, what it stores, what it sends over the network, and what happens when it fails. Many modern deployments combine short lifetimes with stapling to reduce reliance on live revocation checks. Over time that table becomes a personal reference that is faster to consult than any single note.
Final check. Explain Certificate revocation with CRL and OCSP to an imaginary beginner in four sentences: what problem it solves, what evidence it checks, where the trust boundary lies, and what remains risky afterwards. If you cannot do that yet, reread sections one, three, and five. Those three sections carry most of the reasoning that the rest of the note applies.
## References

- [RFC 5280](https://www.rfc-editor.org/rfc/rfc5280) — IETF. Accessed 2026-11-27.

- [RFC 6960](https://www.rfc-editor.org/rfc/rfc6960) — IETF. Accessed 2026-11-27.

- [RFC 5019](https://www.rfc-editor.org/rfc/rfc5019) — IETF. Accessed 2026-11-27.

- [OpenSSL documentation](https://docs.openssl.org/) — OpenSSL Project. Accessed 2026-11-27.

- [RFC 8446](https://www.rfc-editor.org/rfc/rfc8446) — IETF. Accessed 2026-11-27.
