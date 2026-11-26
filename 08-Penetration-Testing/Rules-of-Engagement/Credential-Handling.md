---
title: Credential Handling
aliases:
  - Handling Secrets in Tests
  - Credential Rules of Engagement
tags:
  - penetration-testing
  - rules-of-engagement
  - credentials
  - secrets
type: concept
category: Core Rules of Engagement
difficulty: intermediate
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Credential Handling

> [!info]+ Key idea
>
> Credentials found or used during a test are secrets with their own rules. The document states which accounts may be used, how supplied credentials are stored, and what the tester does when a password appears. Demonstrate exposure without copying or reusing the secret.

> [!warning]+ Authorization boundary
>
> Use only test accounts in a lab or accounts supplied by the client for the engagement. Never reuse a discovered credential on another system, and never place a real password in a report.

---

## Why Credentials Need Special Rules

A credential is a key that unlocks access. During a test, credentials appear in many places. A configuration file may contain a password. An authentication token may appear in a response. A user may supply an account for authenticated testing. A hash may be found in a database extract. Each of these creates a decision for the tester.

Credentials are different from other data because possession changes capability. A file with a name in it is information. A file with a valid token in it is access. If the tester copies that token into an unsafe location, anyone who finds it can act as the account owner. If the tester reuses it on another system, the activity may become unauthorized access to a system outside scope. Provider rules reinforce this. Microsoft's testing rules explicitly prohibit using, accessing, or retrieving credentials that are not your own, including credentials that were leaked publicly.

Credential rules therefore protect three things. They protect the client's accounts from exposure. They protect the tester from crossing a boundary through reuse. They protect third parties whose credentials may appear in the test environment. [[Data-Handling-and-Privacy]] covers the general data rules; this note adds the secret-specific layer.

---

## Fundamentals: Categories and Terms

### Credential categories

| Category | Example | Handling rule |
|---|---|---|
| Supplied test credentials | Accounts created by the client for the test | Use only as authorized and store securely |
| Discovered plaintext secrets | Password in a configuration file | Record exposure, do not copy the value |
| Hashes | Password hash from a database | Treat as a secret, never crack without approval |
| Session tokens | Cookie or bearer token in a response | Treat as a live credential |
| API keys | Key in source code or a header | Record exposure, rotate through the client |
| Private keys | SSH or TLS private key | Never copy into evidence |
| Default credentials | Vendor default password on a device | Test only on approved systems |

### Key terms

Authentication is the process of proving an identity. Authorization is the decision that grants access. A credential is data used to prove an identity. A secret is a credential that must remain hidden. A hash is a one way transformation of a password. Cracking means guessing a password by comparing hashes. Rotation means replacing a credential with a new one. Least privilege means giving an account only the access it needs.

The distinction between authentication and authorization matters here. Having a valid credential proves that authentication can succeed. It does not prove that the tester is authorized to use it. [[Technical-Access-vs-Authorization]] develops this distinction.

---

## Core Theory: Why the Rules Are Strict

### Possession creates capability

A credential is not passive information. It is a capability. A tester who writes a token into a report has effectively published access. The report may be copied to many people, stored in a ticket system, or emailed. A single leaked token can undo the work of the engagement. The rule is never to place live secrets in artifacts.

### Reuse crosses boundaries

A password found on an in scope system may also work on another system. Trying it elsewhere is a new activity against a new target. It may be out of scope, owned by a third party, or prohibited by a provider. The tester records that the credential was exposed and stops. The client decides whether to test reuse elsewhere under a new authorization. This is the professional version of demonstrating access without expanding access.

### Consent and shared accounts

A credential may belong to a real employee. Using it during a test can impersonate that person and create confusion. The client should supply dedicated test accounts for authenticated work. If a real account must be used, the authorization names it and confirms that the account owner consented. Shared accounts are a particular problem because nobody can give individual consent. Prefer dedicated accounts.

### Provider rules

Cloud providers treat credentials strictly. Microsoft prohibits using credentials that are not your own, including publicly leaked ones. AWS states that the customer is responsible for configuring tools safely. A tester who uses a found key against a provider service may trigger an abuse report. The safe rule is to report the exposure and let the client rotate the credential. [[Cloud-Provider-Restrictions]] covers provider boundaries.

---

## Technical Internals: Writing Credential Rules

### The credential section of the rules document

A good credential section contains the following statements.

1. Whether authenticated testing is permitted.
2. Who supplies test accounts and how they are delivered.
3. Where supplied credentials are stored and for how long.
4. Which accounts are permitted and which are excluded.
5. Whether password cracking is permitted and under what conditions.
6. What the tester must do on finding a plaintext secret.
7. What the tester must do on finding a hash or token.
8. The rule prohibiting reuse on other systems.
9. The redaction rule for reports and evidence.
10. The rotation and revocation process after the test.

### Handling discovered secrets

The standard response to a discovered secret follows a fixed sequence.

1. Record that a secret was exposed and where.
2. Do not copy the value into notes or evidence.
3. Do not use the secret to authenticate anywhere.
4. Notify the client contact through the agreed channel.
5. Recommend rotation through the client.
6. Redact any artifact that accidentally captured the value.
7. Record the event in the activity log.

If a screenshot is needed, the tester captures it with the value covered. If a tool captured a value in a log, the tester removes it. [[Data-Handling-and-Privacy]] covers deletion and destruction.

### Storage of supplied credentials

Supplied credentials are stored in an approved password manager or encrypted store. They are not placed in plain text files, chat messages, or the activity log. Access is limited to the named tester. The credentials are returned or destroyed at the end of the engagement, and the client is asked to rotate them. The rotation is recorded.

### Illustrative credential record

The following fictional record shows what to store and what to omit.

```json
{
  "account": "lab-test-user",
  "purpose": "authenticated application testing",
  "supplied_by": "client test coordinator",
  "permission": "GET and POST on listed application only",
  "stored_in": "approved encrypted vault",
  "secret_value": "not stored",
  "rotation_requested": true
}
```

The record identifies the account and its limits without holding the secret. A common error is pasting the password into the purpose field or into the activity log. Review the record before saving.

### Password cracking rules

Cracking a hash is a separate activity with its own risks. It may violate policy, consume significant resources, and expose real passwords. Most engagements prohibit it. If it is permitted, the authorization names the hash set, the method, the maximum time, and the intended use of the result. The tester uses an isolated lab and never cracks hashes that belong to real users outside the approved set. Any recovered value is treated as a secret and destroyed with the working copy. [[Credential-Handling]] in the tools module provides command level detail at `05-Linux-and-Ethical-Hacking-Tools/Password-and-Credential-Tools/`.

---

## Mermaid: Credential Decision

The diagram shows the decision a tester makes when a credential appears.

```mermaid
flowchart TD
  A["Credential observed"] --> B{"Supplied for this test"}
  B -->|No| C["Do not use it"]
  B -->|Yes| D{"Account named in authorization"}
  D -->|No| C
  D -->|Yes| E{"Target in scope"}
  E -->|No| C
  E -->|Yes| F{"Stored in approved vault"}
  F -->|No| G["Move to approved vault before use"]
  F -->|Yes| H["Use within limits"]
  C --> I["Record exposure and recommend rotation"]
  I --> J["Redact any captured value"]
```

The key feature is that a discovered credential follows a different path. It is recorded as a finding, not used as a tool. The report describes the exposure without printing the secret.

---

## Legal and Regulatory Context

Privacy law applies when a credential relates to a person. An employee password may be personal data. Storing it in an unsafe location can breach the client's duties. Sector rules apply to credentials that protect regulated data. PCI DSS, for example, requires strong controls over access to payment systems. A tester who copies a payment system credential into a report creates a compliance problem.

Computer misuse law applies to use. Using a credential to access a system without authorization can be an offense even when the credential is real. This is why the rules document names the accounts and the targets. A tester who stays inside those names is protected. A tester who experiments outside them is not.

Provider terms add a third layer. Publicly leaked credentials are not free to use. Microsoft explicitly prohibits them. The tester reports the leak rather than testing it.

### Reporting exposure

When a secret is exposed, the client may need to rotate it quickly. The tester sends a short message through the agreed channel with the location and category of the secret, not the value. FIRST TLP version 2.0 labels apply. The message is usually amber because it reveals an internal weakness. If the secret may be actively compromised, the client may treat it as an incident. [[Incident-Handling-During-Testing]] covers that path.

---

## Detailed Rules for Each Credential Source

### Client supplied accounts

The client creates accounts for the test and delivers them through the approved channel. The authorization names each account and its permitted scope. The tester confirms that the account has only the access needed. If an account has excessive privileges, the tester asks for a narrower one rather than relying on restraint. Least privilege reduces the chance of accidental harm.

The tester records the account identifier, the purpose, the issue date, and the expiry date. The secret value is not recorded in the log. At the end, the tester confirms that the account is disabled or rotated. This closes the loop. A record without a confirmation is not a closed loop.

### Credentials in source code

A repository may contain an API key or a password. The tester records the repository, the path, and the type of secret. The value is not copied. The client rotates the key and reviews how it was exposed. The finding describes the exposure and the risk. A report should never include the key, even in a redacted form that leaves most of it visible.

### Credentials in responses

An application may return a token in a response body or a header. This is a live credential if it belongs to a current session. The tester records that a token was exposed and does not replay it. If the token belongs to the tester's own session, it can be used within the authorized test. If it belongs to another user, it is out of bounds. The distinction is recorded in the evidence note.

### Hashes and offline material

A hash is not a plaintext password, but it is still a secret. Storing a hash outside the approved environment can allow offline guessing. The authorization states whether hashes may be collected at all. Most tests record only that a hash was found. Cracking is a separate activity with its own approval. If it is approved, the tester works in an isolated lab with a copy and destroys it afterward.

### Default credentials

A device with a default password is a common finding. The tester may try the vendor default only on an approved device. The test is recorded with the device identifier and the result. The tester does not use the default credential to move to another device. Changing the password during the test is prohibited unless the rules document assigns that task to the tester. The client performs the change.

---

## Handling an Incident Involving a Credential

If a credential is leaked during the test, treat it as an incident. The steps are as follows.

1. Stop the activity that exposed the credential.
2. Identify the account and the systems it can access.
3. Notify the client contact immediately with the account identifier and the time.
4. Do not attempt to use the credential to verify impact.
5. Ask the client to disable or rotate the account.
6. Remove the value from all working files and check for copies.
7. Record the timeline and the response in the incident log.
8. Review the cause and update the rules.

A tester who tries to verify whether the credential works has expanded the incident. The client's security team can assess exposure using its own telemetry. The tester supplies facts. [[Incident-Handling-During-Testing]] covers the broader process.

### Communication about secrets

The communication channel matters. A secret should never be pasted into a chat message or a ticket. The tester sends the account identifier and the location. The client retrieves the value from its own records if it needs it. If the client needs the value, they retrieve it from their own system. FIRST TLP version 2.0 labels apply to the message. The label is placed directly before the information, and the sender is responsible for making sure the recipient understands it.

---

## Operational Checklist

1. Confirm authenticated testing is permitted.
2. Confirm every account is named in the authorization.
3. Store supplied credentials in the approved vault.
4. Never write a secret into the activity log.
5. Never reuse a discovered credential.
6. Record exposure without values.
7. Redact captured artifacts before storage.
8. Notify the client promptly about exposed secrets.
9. Request rotation and record confirmation.
10. Destroy supplied credentials at the end.

The checklist is short and can be added to the daily runbook. It converts a complex subject into ten actions.

---

## Review and Improvement

After the engagement, review the credential record. Did every account have an owner and an expiry date? Was rotation confirmed? Did any artifact contain a secret? A missing rotation is the most common gap. A tester who forgets to request it leaves a live credential active after the test. Set a reminder before the engagement ends.

A common improvement is to ask the client to issue accounts that expire automatically. Another is to use a vault that records access. A third is a pre engagement agreement that the client rotates any credential the tester reports. These arrangements remove the need for improvisation.

### Lessons for the lab

A lab exercise can use obviously fake credentials. The point is not secrecy but discipline. Record the exposure without the value, notify the lab owner, and request rotation. Then search the activity log and report for the fake value. If it appears anywhere, the process failed. This is a simple check that teaches a strong habit.

---

## Worked Scenarios

### Scenario one: the password in a file

A tester reads a configuration file and sees a plaintext password. The tester records the file path and the fact that a password was stored in plaintext. The value is not copied. The client is notified and rotates the password. The report says that a plaintext credential was present in the configuration file.

### Scenario two: the token in a response

An API response includes a session token belonging to another user. The tester records that the response exposed a token. The tester does not replay it. The finding describes the exposure. The client invalidates the token.

### Scenario three: the supplied account

The client supplies a test account with limited permissions. The tester stores it in the approved vault and uses it only against the listed application. At the end, the tester confirms that the account is no longer needed and asks the client to rotate it. The rotation is recorded.

### Scenario four: the hash set

A tester finds a file of password hashes. The activity list prohibits cracking. The tester records the exposure and stops. The client decides whether to run a separate, approved password audit. The tester does not begin cracking on their own. The decision and the time are recorded.

---

## Five Depth Levels Applied to Credentials

1. Fundamentals. Credentials are secrets with their own rules. Do not copy or reuse them.
2. Core theory. Possession creates capability. Reuse crosses boundaries. Provider rules and law restrict use.
3. Technical internals. The document names accounts, storage, cracking limits, redaction, and rotation. Records omit secret values.
4. Practical implementation. Use supplied accounts, store them securely, record exposure without values, and recommend rotation.
5. Advanced practice. Programs use short lived test accounts, automated vaulting, and immediate rotation workflows.

---

## Practical Implementation in an Authorized Lab

### Exercise: practice credential restraint

1. Create an isolated lab with an application and a configuration file.
2. Place a fictional password in the configuration file. Use an obviously fake value.
3. Write a rule that permits reading the file but prohibits copying the value.
4. Find the file and record the exposure in words.
5. Confirm that the activity log contains no password value.
6. Take a screenshot with the value covered.
7. Ask the lab owner to rotate the fictional credential.
8. Record the rotation.
9. Review the report text to confirm no secret appears.

### Illustrative record

```text
Observation: plaintext credential found in application configuration
Location: lab host 192.168.56.10, configuration file
Value: not recorded
Action: client notified, rotation requested
Classification: TLP:AMBER
```

This record supports the finding without exposing the secret. A common error is adding the value for completeness. Completeness is not worth the risk.

### Troubleshooting

- A tool log contains a secret. Remove it and check for copies.
- A screenshot shows a token. Retake it with the field covered.
- A client supplies a credential in a chat message. Ask them to move it to the approved vault and delete the message.
- A discovered credential works elsewhere. Do not try it. Report the observation.
- A test account is still active after the engagement. Ask the client to disable it.

---

## Advanced Practice: Short Lived Credentials

Mature programs avoid long lived test accounts. They issue credentials that expire at the end of the window. Access is scoped to the test systems and logged. A vault issues the credential at start and revokes it automatically. The tester never holds a secret that remains valid after the engagement. This removes the risk of stale credentials and reduces the burden of rotation.

Automated checks scan evidence for patterns that look like secrets, such as long token strings or private key headers. A flagged artifact is quarantined. The reviewer confirms whether a real secret is present. This catches mistakes before a report is shared. [[Evidence-Management-ROE]] covers the quarantine process.

### Coordinated rotation

When a tester reports an exposed secret, the client rotates it. The tester records the request and the confirmation. The report states that rotation was recommended and completed or pending. The tester never performs rotation directly unless the rules document explicitly assigns that task. Rotation changes the client's environment and is an action outside the test boundary by default.

---

## Review and Improvement

At the end, review the credential record. Did every supplied account come from the client? Was any secret copied into evidence? Was rotation requested and recorded? Were cracking limits respected? The answers feed the next engagement. A common improvement is to request test accounts earlier so that nothing needs to be improvised during the test.

### Lessons for the lab

A lab can practice restraint with fake credentials. The exercise is not about finding the password. It is about recording the exposure without copying the value. Reviewers should check the log and the report for accidental inclusion. This habit transfers directly to client work.

---

## Difference Between Demonstrating and Expanding

A credential can be used to show that an authentication weakness exists. That is demonstrating access. Using the same credential to reach a second system is expanding access. The rules document permits the first and prohibits the second unless it names the second system and the activity.

The distinction is easy to state and hard to hold in practice. A valid credential often opens more than one service. A tester may be tempted to check how far it reaches. That curiosity is natural but dangerous. The professional response is to stop at the first successful authentication, capture the minimum evidence, and report the observation. The client can authorize a broader test later with a written change.

This principle also applies to tokens and API keys. A key that works on one endpoint may work on others. Testing those endpoints is a new activity. The tester records the observation and stops. [[Technical-Access-vs-Authorization]] explains why ability does not grant permission.

### Reporting the boundary in the finding

A good finding states what was demonstrated and what was not. For example, the tester authenticated to the listed application with a supplied test account and observed that the session token appeared in a URL. The tester did not replay the token or access other accounts. This clarity helps the client understand the scope of the issue and prevents a reader from assuming more than was proven.

---

## Defensive Relevance and Detection

Credential handling also affects detection. A tester using a supplied account generates normal looking login events. The client's monitoring team can recognize the account and the window. A tester who uses a found credential generates an anomalous event that may trigger a real incident. The tester follows the rules so that defenders can interpret the activity. Detection and remediation remain part of the exercise. [[Communication-and-Escalation]] covers the contact structure.

---

## Common Mistakes and Misconceptions

- Copying a found password into a note for later.
- Replaying a discovered token to confirm it works.
- Using a real employee account instead of a supplied test account.
- Storing credentials in a plain text file on a laptop.
- Cracking hashes without explicit permission.
- Forgetting to request rotation after reporting exposure.
- Including a secret in a report as proof of impact.
- Assuming that a publicly leaked credential is free to use.
- Recording a value in a note because it seemed useful for later verification.
- Testing how far a valid key reaches without a written change of scope.

---

## Summary

Credentials are capabilities, not ordinary data. The rules document names permitted accounts, storage methods, cracking limits, redaction rules, and rotation steps. On finding a secret, record the exposure, do not copy or use the value, notify the client, and recommend rotation. Never reuse a discovered credential on another system. Related rules are in [[Data-Handling-and-Privacy]] and [[Evidence-Management-ROE]]. A tester who never copies a secret and never reuses one avoids most of the problems this subject creates. A short record with no value is stronger than a long record with a leaked value.

## Related Notes

- [[Data-Handling-and-Privacy]]
- [[Evidence-Management-ROE]]
- [[Technical-Access-vs-Authorization]]
- [[Cloud-Provider-Restrictions]]
- [[Allowed-and-Prohibited-Activities]]

## References

- [Microsoft Security Testing Rules of Engagement](https://www.microsoft.com/en-us/msrc/pentest-rules-of-engagement) — Microsoft. Accessed 2026-11-26.
- [AWS Customer Support Policy for Penetration Testing](https://aws.amazon.com/security/penetration-testing/) — Amazon Web Services. Accessed 2026-11-26.
- [Traffic Light Protocol version 2.0](https://www.first.org/tlp/) — FIRST. August 2022. Accessed 2026-11-26.
- [NIST SP 800-63B — Digital Identity Guidelines, Authentication](https://csrc.nist.gov/pubs/sp/800/63/b/5/final) — NIST. Accessed 2026-11-26.
- [Technical Guide to Information Security Testing and Assessment, NIST SP 800-115](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. September 2008. Accessed 2026-11-26.
