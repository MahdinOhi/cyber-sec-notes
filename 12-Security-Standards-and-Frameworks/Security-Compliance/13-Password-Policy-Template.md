---
title: Password Policy Template
module: Security Standards and Frameworks
category: Security Compliance
difficulty: beginner
tags:
  - template
  - policy
  - passwords
  - authentication
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - NIST Digital Identity Guidelines
  - OWASP Password Storage Cheat Sheet
  - CIS Controls v8.1
---

# Password Policy Template

> [!info]+ Key idea
>
> A password policy should favor long, unique secrets, screen against known-breached passwords, require a second factor where risk is high, and define secure storage. Forced frequent rotation is no longer the default answer.

## Purpose of this policy

Passwords remain a common way to prove identity, even though stronger methods exist. This policy sets the rules for creating, storing, changing, and protecting passwords and other authenticators. It sits under the information security policy in [[11-Information-Security-Policy-Template]] and is supported by the access control policy in [[12-Access-Control-Policy-Template]].

The purpose is not to make passwords complicated. The purpose is to make guessing, reuse, and theft difficult while keeping legitimate use practical. A rule that is too strict encourages users to write passwords down or reuse them. A rule that is too weak allows easy compromise. The policy must balance these outcomes and explain why each rule exists.

Modern guidance from NIST Digital Identity Guidelines emphasizes length, screening against known compromised values, and multi-factor authentication, rather than periodic forced changes. Check the current revision of that guidance before adopting exact numbers. The OWASP Password Storage Cheat Sheet provides practical storage rules. These are referenced as sources, not reproduced.

> [!important]+ Verify exact thresholds locally
>
> The numbers in a template are placeholders. Set length, retry limits, and rotation rules from the current official guidance and the organization's risk assessment. Do not present a template value as a universal requirement.

## Scope and applicability

The policy applies to all passwords, passphrases, personal identification numbers, and recovery codes used to access organizational systems and data. It applies to staff, contractors, suppliers, service accounts, and any application that stores credentials on behalf of the organization.

It does not apply to cryptographic keys used only for machine-to-machine signing, which are covered by the cryptography standard. It does apply to the human-managed secrets that protect those keys. Clarifying this boundary avoids gaps where a key is protected by a weak password.

## Authority and references

Authority comes from the information security policy and the risk appetite statement. Where a law, regulation, contract, or framework requires specific password controls, the legal register records the duty. Payment card rules and some sector regulations include authentication requirements that may be stricter than the general policy. [[03-Legal-Regulatory-and-Contractual-Requirements]] explains how to identify them.

References include NIST Digital Identity Guidelines, the OWASP Password Storage Cheat Sheet, CIS Controls v8.1 secure account practices, and the organization's own cryptography standard. As with all standards in this vault, requirements are explained in original words and official sources are cited.

## Roles and responsibilities

| Role | Responsibility |
|---|---|
| CISO | Approves the policy and the minimum standards |
| Identity administrator | Configures technical enforcement and monitors failures |
| Application owner | Ensures applications store and handle credentials correctly |
| Security architect | Reviews new authentication designs |
| Users | Choose and protect their credentials and report compromise |
| Managers | Reinforce the policy and support reporting |
| Internal audit | Tests configuration and sampled records |

Developers are also responsible when they build authentication into an application. They should use approved libraries and never implement their own password storage. That rule belongs in secure development guidance and is referenced here.

## Principles

Several principles shape the rules. Unique credentials prevent one breach from unlocking other systems. Length gives resistance to guessing better than complexity rules. Screening against known breached passwords blocks values attackers already have. Multi-factor authentication limits the damage of a stolen password. Secure storage makes theft of the credential database less useful. Limited attempts slow online guessing. Logging and alerting make attacks visible.

The policy should state that passwords are a shared responsibility. The organization provides systems that enforce and store them safely; users choose strong values and report loss. One side cannot succeed without the other.

## Policy statements

1. Each user shall have a unique credential for each system. Credential reuse across organizational systems is prohibited.
2. Passwords and passphrases shall meet the minimum length set in the approved standard and shall not appear in known compromised-password lists.
3. Multi-factor authentication shall be required for privileged access, remote administrative access, and systems handling classified data.
4. Passwords shall be stored using an approved slow, salted, one-way function. Plaintext or reversible storage is prohibited.
5. Authentication attempts shall be limited and repeated failures shall be logged and alerted.
6. Passwords shall be changed when compromise is suspected or confirmed, and on the schedule defined in the standard.
7. Temporary passwords and recovery codes shall be delivered securely, expire quickly, and be usable once where practical.
8. Service account credentials shall have a named owner and shall be rotated on a defined schedule and after exposure.
9. Credentials shall not be shared, written in plain text in tickets, embedded in scripts, or placed in source code.
10. Exceptions require CISO approval, a compensating control, and an expiry date.

## Full template

```text
DOCUMENT: Password and Authentication Policy
ID: POL-003
TYPE: Policy
VERSION: <major.minor>
OWNER: Identity and Access Manager
APPROVER: CISO
APPROVED DATE: <YYYY-MM-DD>
EFFECTIVE DATE: <YYYY-MM-DD>
REVIEW CYCLE: 12 months
NEXT REVIEW: <YYYY-MM-DD>
CLASSIFICATION: Internal

1. PURPOSE
   <State the goal of the policy in two or three sentences.>

2. SCOPE
   <Credentials for people, suppliers, service accounts, and recovery.>

3. AUTHORITY
   <Reference the information security policy and applicable duties.>

4. DEFINITIONS
   <Define password, passphrase, authenticator, factor, salt, and hash.>

5. ROLES AND RESPONSIBILITIES
   <CISO, identity administrator, application owner, architect, user, auditor.>

6. POLICY STATEMENTS
   <Numbered mandatory statements.>

7. PASSWORD LIFECYCLE
   <Creation, use, change, recovery, revocation.>

8. STORAGE REQUIREMENTS
   <Approved functions, salting, and prohibitions. Reference the standard.>

9. MULTI-FACTOR AUTHENTICATION
   <Where required and what is acceptable.>

10. SERVICE ACCOUNTS
   <Ownership, rotation, and secure storage of secrets.>

11. EXCEPTIONS
   <Approver, compensating control, maximum duration.>

12. EVIDENCE
   <Configuration exports, logs, training records, review results.>

13. ENFORCEMENT
   <Escalation and consequences.>

14. REVISION HISTORY
   <Version, date, author, change, approver.>
```

## The credential lifecycle

The diagram shows the stages a credential passes through. Each stage has a control and a record.

```mermaid
flowchart TD
  C["Create a strong unique credential"] --> S["Store using an approved function"]
  S --> U["Use with attempt limits and logging"]
  U --> M["Change on suspicion or schedule"]
  M --> R["Recover through a verified process"]
  R --> X["Revoke on exit or exposure"]
  X --> C
```

The loop returns to creation because every credential eventually ends. The most important stage in practice is revocation. An account that remains active after a person leaves bypasses every other control. Tie revocation to the human resources leaver process. [[12-Access-Control-Policy-Template]] covers the access side of that trigger.

## Secure storage requirements

Storage rules belong in a technical standard, but the policy must state the principle. Passwords shall be stored as salted values produced by an approved slow one-way function. A salt is a random value unique to each credential, added before hashing, which prevents identical passwords from producing identical stored values. A slow function makes each guess expensive, which limits an attacker who steals the database.

Plaintext storage, reversible encryption, and unsalted fast hashes are prohibited. Legacy systems that cannot meet this rule need an exception with a migration date. Application teams should use established libraries rather than writing their own storage logic. Review the implementation during code review and security testing.

> [!warning+] Do not log credentials
>
> A login failure log that records the attempted password turns a log file into a credential store. Log the username, time, source, and result, never the secret.

## Multi-factor authentication

Multi-factor authentication requires two or more different kinds of proof: something the user knows, something they have, or something they are. It sharply reduces the value of a stolen password. Require it for privileged access, remote administration, and access to classified data. Consider it for all users where practical.

Approved factors and recovery methods belong in the standard. Avoid factors that can be reset by answering questions whose answers are public. Document the recovery process because a user locked out of their only factor needs a safe path back. Recovery is a common weakness: an attacker who can reset a factor bypasses the protection.

## Service accounts and secrets

A service account credential is a shared machine secret. It needs a named owner, a documented purpose, a restricted scope, and rotation. Store it in a managed secret store, not in source code, configuration files, tickets, or chat messages. Use environment variables or a secret API at runtime. Rotate on a schedule and immediately after suspected exposure.

When an application or integration is retired, revoke its credentials as part of the closure checklist. This is the same discipline as supplier offboarding in [[09-Third-Party-Risk]].

## Ownership, approval, version control, review, exceptions, enforcement

The identity and access manager owns the policy and the CISO approves it. Legal and human resources should review the enforcement wording. Use major dot minor versioning and review annually or after a credential-related incident. The review should sample configuration exports to see whether the stated rules are actually enforced.

Exceptions are approved by the CISO, state the system and the reason, require a compensating control such as stricter monitoring, and carry an expiry. Enforcement ranges from a password reset and coaching to formal action for deliberate sharing or credential theft.

## A fictional example

Northwind Example Ltd sets a long minimum length and screens new passwords against a breached-password list. It requires a second factor for all administrative access and for remote access to customer data. A developer builds a new portal and stores passwords with an approved library. A code review catches a debug log that writes the attempted password; the developer removes the field before release. A quarterly check confirms that three service accounts have owners and rotation dates. One account is found with no owner; the finding is assigned and closed with a new owner and a rotation.

## Mapping to guidance

The policy aligns with CIS Controls v8.1 secure account practices and with NIST Digital Identity Guidelines on authenticator management. It does not reproduce those documents. The mapping record should note that exact thresholds come from the current official guidance and the local risk assessment. [[23-Risk-Matrix-and-Scoring]] explains that local scoring and thresholds are governance decisions, not universal formulas.

## Implementation checklist

1. Fill in thresholds from current official guidance and local risk decisions.
2. Confirm the technical system can enforce each statement.
3. Define recovery for lost factors.
4. Inventory service accounts and assign owners.
5. Remove credential logging from applications.
6. Train users on passphrases and reporting.
7. Record approval and set the review date.
8. Test one account creation, change, and revocation end to end.

## Measuring effectiveness

Track the percentage of privileged accounts with a second factor, the count of passwords found in breached lists during screening, the number of service accounts without an owner, the time to revoke credentials after exit, and the count of credential-related incidents. A high rejection count during screening is a success, not a failure: it shows the control is blocking weak choices.

## Common mistakes and limitations

One common mistake is to copy a complex character rule from an old policy without testing whether the identity system enforces it. A rule that exists only on paper gives false assurance. Verify each statement against a configuration export and a live test in a lab. Another mistake is to apply the same password rules to every system, including legacy appliances that cannot support long values or multi-factor authentication. Handles such cases with a documented exception and a migration plan.

- Forcing frequent changes without screening for weak values.
- Allowing complexity rules to substitute for length.
- Reusing a password across systems.
- Storing credentials where logs or backups expose them.
- Treating recovery as an afterthought.
- Leaving service account secrets in code.
- Forgetting to revoke credentials at exit.

A password policy cannot protect against phishing that tricks a user into entering a valid credential. Multi-factor authentication reduces that risk but is not absolute. Combine the policy with monitoring, training, and detection. See the OWASP material in this domain through path text in `12-Security-Standards-and-Frameworks/OWASP/`.

## Why the guidance changed

For many years, security policies required short passwords with frequent changes and a mix of character types. This approach came from early guidance that aimed to limit the time an attacker had to guess a password. Experience showed two problems. Users chose predictable patterns to satisfy complexity rules, such as a capital letter at the start and a digit at the end. Forced changes encouraged small variations of the same base value, which an attacker who knew the old password could guess quickly.

Current guidance from NIST Digital Identity Guidelines and similar sources moved toward length, screening against known breached passwords, and multi-factor authentication. Length increases the search space without forcing odd patterns. Screening blocks values that attackers already hold. A second factor limits the damage when a password is stolen. Periodic change remains useful after a known or suspected compromise, but routine forced rotation is no longer the default.

This history matters when a policy review proposes keeping old rules. Ask what harm the rule prevents and whether evidence supports it. A rule that existed for a technical reason that no longer applies should be changed through the review process, not kept by inertia.

## Screening against breached passwords

A breached-password screen compares a proposed value against a list of credentials exposed in past incidents. It can run at creation and at import. The list should come from a maintained source and be updated on a schedule. Use a privacy-preserving method such as a hash prefix where possible, so the organization does not send full candidate passwords to an external service.

Screening is a control with measurable results. Track how many proposed values are rejected and adjust the message shown to users. A message that explains why the value is unacceptable helps users choose better ones. A vague rejection causes frustration and repeated attempts.

> [!note]+ Screening does not replace length
>
> A long password made from a famous phrase can still be guessed. Use screening and length together, and require a second factor for high-value access.

## Recovery and reset procedures

Recovery is the moment when authentication is weakest. An attacker who can reset a password or a second factor has bypassed the protection without guessing anything. The reset procedure should verify the requester through a separate channel, use a short-lived single-use token, and record the event. Never reveal whether an account exists to an unauthenticated requester through a reset form.

Temporary credentials should be delivered through a channel separate from the one used to request them where practical. They should expire quickly and force a change on first use. A temporary password sent by email to an address that the attacker also controls defeats the purpose. For privileged accounts, require an additional approval before reset.

Document recovery for lost second factors. A user without their device must be able to regain access through a verified path, and that path must be at least as strong as the factor it replaces. Record the decision and notify the user when a reset occurs so they can report one they did not request.

## Password policy as code

Some password rules can be expressed as configuration and checked automatically. The YAML example below is fictional and shows the shape of a policy that a script could validate against directory settings.

```yaml
password_policy:
  id: POL-003
  minimum_length: 16
  screen_breached: true
  rotation_days: 0
  rotate_on_suspicion: true
  mfa_required_for:
    - privileged_access
    - remote_administration
    - confidential_data
  failed_attempts: 5
  lockout_minutes: 15
```

A validation script can compare these values with the exported settings from the identity system and report drift. Keep the policy file under version control with an approval record. Do not put actual credentials, tokens, or secrets in this file; it contains rules only. [[05-Control-Objectives-and-Baselines]] describes the same pattern for technical baselines.

## Password managers and user support

A policy that demands unique credentials for every system is impractical unless users have help. Provide an approved password manager and train staff to use it. A manager generates and stores unique values, which removes the temptation to reuse a memorable one. The master credential for the manager should be long, unique, and protected by a second factor.

Support should cover the transition period. Staff who currently reuse a small set of passwords need migration help, not a warning. Run a short workshop where they load their accounts into the manager and change the most sensitive ones first. Measure completion and follow up with managers. A policy that changes behavior without changing tools tends to fail quietly.

For service accounts, users cannot rely on a personal manager. Use a shared secret store with access control and audit logging. Record who retrieved a secret and when. Rotate it when a person with access leaves.

## Records to retain

Keep the approved policy with its version and approver. Keep exports of the enforced settings from the identity system. Keep samples of reset and recovery tickets with verification evidence. Keep the service account inventory with owners and rotation dates. Keep screening configuration and its update dates. Keep training completion records. Together these show that the policy is not only written but applied.

An examiner may ask how the organization knows a specific account met the policy at a past date. A configuration export with a timestamp and the account's creation record is a strong answer. Without it, the team relies on memory.

## Handling legacy systems

Most organizations have systems that cannot meet a modern password policy. A legacy appliance may not support long values, may lack a second factor, or may store credentials in a way that cannot be changed. These systems need a documented exception, not silence. Record the system, the limitation, the owner, the compensating controls, and a date for replacement or upgrade.

Compensating controls for legacy authentication usually involve isolation. Place the system on a restricted network segment, limit the accounts that can reach it, monitor access closely, and remove it from general user paths. Where the system holds sensitive data, increase the classification controls around it. Record the evidence for each compensating control and review it with the exception. A compensating control that is never tested provides no assurance.

A long list of legacy exceptions is a signal for investment. The CISO should report the count and age to the steering committee each quarter. Where several exceptions point to the same aging product, a single replacement project may be cheaper than maintaining many individual workarounds. This is a governance decision that links the password policy to the asset lifecycle in [[15-Asset-Management-Policy-Template]].

## Password policy and the wider authentication program

Passwords are one part of authentication. The policy should be read alongside the access control policy, the identity standards, and the monitoring rules. A strong password rule cannot compensate for a grant process that gives the wrong person access. Likewise, a good grant process does not help if a credential can be guessed. Treat authentication as a chain: identity proof, credential strength, access decision, and monitoring. Each link needs an owner.

Review the policy when the authentication architecture changes. Moving to a single sign-on provider, adding a new factor, or introducing passwordless methods changes what the policy should say. The document should describe outcomes, so a technical change does not automatically require a rewrite, but a new factor or recovery path does need a governance decision. Record that decision with the risk assessment that supported it.

One final practical point concerns measurement. A high count of password resets is not automatically a failure; it may show that staff report suspected compromise quickly. A low count may mean nobody is reporting. Interpret password metrics alongside incident reports and training completion. The goal is a program where weak choices are blocked and problems are surfaced early, not a program with impressive-looking numbers.

## Summary

A password policy favors long unique secrets, screens against breached values, requires a second factor where risk is high, and mandates secure storage. It covers the full credential lifecycle and gives service accounts owners and rotation. Keep thresholds tied to current official guidance and local risk decisions.

> [!success]+ Key takeaways
>
> Prefer length and screening over frequent forced rotation. Require multi-factor authentication for high-risk access. Never store or log credentials in plain form. Give every service account an owner and rotate secrets.

## References

- [NIST Digital Identity Guidelines](https://pages.nist.gov/800-63-3/) — National Institute of Standards and Technology. Check the current revision before adopting exact thresholds. Accessed 2026-11-27.
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — OWASP Foundation. Accessed 2026-11-27.
- [CIS Controls v8.1](https://www.cisecurity.org/controls/v8-1) — Center for Internet Security. Accessed 2026-11-27.
- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework) — NIST. Accessed 2026-11-27.
- [CISA Resources and Tools](https://www.cisa.gov/resources-tools) — Cybersecurity and Infrastructure Security Agency. Accessed 2026-11-27.
- [PCI SSC Document Library](https://www.pcisecuritystandards.org/document_library/) — PCI Security Standards Council. Accessed 2026-11-27.
