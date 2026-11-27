---
title: Requirement 8 — Identify and Authenticate
module: Security Standards and Frameworks
category: PCI DSS
difficulty: Intermediate
tags:
  - pci-dss
  - requirement-8
  - authentication
  - mfa
  - passwords
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - PCI DSS v4.0.1 document library
---

# Requirement 8 — Identify and Authenticate

Requirement 8 establishes who a user is and how the system proves it. Requirement 7 then decides what that identity may access. Authentication is one of the most attacked controls in payment environments because a stolen credential bypasses firewalls and encryption. This note explains the objective, the risk, the technical expectations, and the evidence that supports an assessment. Normative requirement text and testing procedure identifiers are not reproduced.

> [!info]+ Key idea
>
> Every user needs a unique identity and a strong authentication method. Multi-factor authentication is expected for access to the payment environment and for remote access, and weak credentials must not be accepted.

## Objective

The objective is to identify users and authenticate access to system components. Identification means that a system knows which identity is acting. Authentication means that the system has verified a claim about that identity. Both are needed. A shared account can authenticate but cannot identify an individual.

The requirement covers interactive users, administrators, service accounts, and remote parties. It addresses password and passphrase rules, multi-factor authentication, account lifecycle, and the storage of authentication credentials.

## Risk addressed

Credential theft is a leading path into payment environments. Passwords are stolen through phishing, reused on other sites, captured by malware, or guessed. A single strong password does not protect an account if it is reused on a weak site. Multi-factor authentication adds a second proof that an attacker usually cannot supply.

Weak password storage creates a different risk. An attacker who steals a database of readable passwords can use them elsewhere. A fast hash can be guessed offline at high speed. A slow salted function makes guessing expensive.

Poor account lifecycle creates stale credentials. A contractor who left six months ago may still sign in. A service account with a published password may be used by anyone. A generic administrator account makes it impossible to know who performed an action.

## What the requirement asks for in our own words

At a practical level the organization must do the following.

Assign a unique identity to each user. Do not allow shared logins for interactive access.

Use strong authentication. Passwords and passphrases should be long and resistant to guessing. Multi-factor authentication is expected where the standard requires it, including access to the cardholder data environment and remote access.

Implement authentication factors carefully. A second factor should be independent of the first. A code sent to the same device that holds the password is weaker. Resistance to common phishing techniques is desirable.

Manage the account lifecycle. Define processes for creating, changing, disabling, and removing accounts. Remove access promptly when a role changes or a person leaves.

Protect authentication credentials. Store passwords with a salted one-way function. Do not transmit or store them in readable form. Restrict access to credential stores.

Handle service accounts. Give each service a unique identity, protect its credentials, and document its owner.

Control password changes and resets. Verify the identity of a user who requests a reset. Prevent immediate reuse of old passwords.

Log authentication events. Record successful and failed attempts, and monitor for patterns. Requirement 10 covers the logging side.

## Technical components and interactions

```mermaid
flowchart TD
  A["User requests access"] --> B["Unique identity presented"]
  B --> C["First factor: password or passphrase"]
  C --> D{"Second factor required"}
  D --> E["Independent second factor"]
  E --> F["Authentication decision"]
  F --> G["Access granted to role"]
  F --> H["Failed attempt logged"]
  G --> I["Session monitored"]
  H --> J["Alert on pattern"]
```

The diagram shows a typical authentication flow. A unique identity is presented, the first factor is checked, and an independent second factor is required where applicable. Both success and failure are recorded. Monitoring looks for patterns such as repeated failures.

Multi-factor authentication combines something the user knows, something the user has, and something the user is. A password is something known. A hardware token or an application-generated code is something had. A fingerprint is something inherent. Two factors from different categories are stronger than two from the same category.

Phishing-resistant methods resist an attacker who creates a fake login page. Hardware security keys that verify the site address are an example. A code sent by short message service is better than a password alone but can be intercepted or phished. The organization should choose a method appropriate to the risk and keep evidence of the decision.

## Implementation guidance

1. Inventory all authentication points. Include servers, applications, databases, remote access gateways, cloud consoles, and terminals.
2. Enforce unique identities. Remove shared interactive accounts or document a controlled exception.
3. Define password and passphrase rules in policy and enforce them in systems. Prefer length over arbitrary complexity.
4. Enable multi-factor authentication for in-scope access and remote access where required.
5. Choose second factors that are independent and resistant to common attacks. Document the rationale.
6. Store passwords with a slow salted one-way function. Never store a readable password.
7. Implement account lockout or throttling to slow guessing while avoiding denial of service.
8. Create lifecycle procedures for joiners, movers, and leavers. Link them to the human resources process.
9. Log authentication events and alert on unusual patterns.
10. Review authentication configuration on a defined cycle.

A phased rollout works well for multi-factor authentication. Start with administrators and remote access. Then cover all interactive access to the payment environment. Communicate the change early and provide support for users. A rushed rollout leads to workarounds, such as shared accounts that defeat the control.

Password rules should be understandable. Very short passwords are weak. Arbitrary complexity rules with frequent forced changes often lead to predictable patterns. A long passphrase is usually better. The exact expectations belong to the current standard and the organization's policy. Enforce whatever is chosen in the systems themselves, not only in a document.

## Multi-factor authentication design

A strong multi-factor design begins with a threat model. The most common threat is phishing, where an attacker tricks a user into entering credentials on a fake page. A second threat is push fatigue, where an attacker repeatedly sends approval requests until a user accepts. A third is token theft from a device. The chosen method should resist the threats that matter for the organization.

Hardware security keys that check the site address are strong against phishing. An authenticator application that generates a time-based code is better than a short message service code but still vulnerable to a real-time relay attack. A push notification with number matching reduces accidental approval. A biometric factor tied to a device is convenient but depends on the device security model. Each option has a cost. Document the choice and its limits.

Enforcement should be centralized where possible. An identity provider that requires a second factor for all in-scope applications reduces the chance that one application is missed. Applications that cannot integrate with the provider need a compensating design. A list of exceptions with owners and review dates is better than an assumption that everything is covered.

Recovery is a common weakness. An attacker who can bypass multi-factor authentication through a help desk reset defeats the control. Require strong identity verification for recovery. Record who approved it. Notify the user. Review recovery events along with other privileged actions.

## Password storage and credential handling

A password verification system should store a slow salted hash. The salt is unique per account and prevents an attacker from using one precomputed table against many users. A slow function increases the cost of guessing. A memory-hard function increases the cost of building specialized hardware. The exact algorithm should come from current guidance and the capabilities of the platform.

A password should never be written to a log. Failed login handlers are a common source of accidental logging. A stack trace may include local variables that contain the submitted value. Review logging code around authentication. Add a test that submits a synthetic password and confirms that it does not appear in the log output.

Transmission should use a protected channel. A login form should submit over a current encrypted protocol. Credentials in an application programming interface call should not appear in a query string, because URLs are often logged. Use a request body and restrict access to it.

Credential rotation after exposure is part of the process. If a password or a secret appears in a repository, a ticket, or a log, rotate it. Removing the value from the file is not enough, because copies may exist in history or backups. Record the rotation and the reason.

## Account lifecycle in detail

The joiner, mover, leaver process connects human events to system access. When a person joins, a request creates the account with a role approved by the manager. When a person moves, the role changes and old permissions are removed. When a person leaves, all accounts are disabled. The identity team should receive these triggers from the human resources system rather than relying on a manager to remember.

Movers are the hardest case. A person may keep old permissions while gaining new ones. A review of role memberships after each move catches this. Compare the current role with the job description. Remove permissions that no longer apply. Record the decision.

Leavers should be immediate. Disable the account, revoke tokens, and remove it from privileged groups. Check for service accounts owned by the person's team. Check for local accounts on servers and terminals. Check remote access and vendor portals. A checklist prevents missed systems.

Temporary accounts need an end date. A contractor who needs access for a two-week project should have an account that expires automatically. An extension requires a new approval. This pattern prevents the slow accumulation of unused accounts.

## Relevant systems

Systems include directories, identity providers, single sign-on platforms, multi-factor authentication services, operating systems, databases, applications, remote access gateways, virtual private networks, jump hosts, cloud identity services, point-of-sale administration tools, and password managers.

Help desk and human resources systems are relevant because they drive account changes. The log platform matters because it records authentication events. Service provider portals are in scope when vendors authenticate to them for payment work.

## Evidence to collect

Useful evidence includes the authentication policy, configuration exports that show password rules and multi-factor enforcement, user lists that show unique identities, multi-factor enrollment records, account lifecycle records, password reset records, service account inventory, credential storage design, and authentication logs with review records.

Evidence should cover every authentication point in the inventory. A report that shows multi-factor authentication on the virtual private network but not on a database administration tool leaves a gap. Include logs that show both successful and failed attempts.

## How testing works conceptually

An assessor examines the policy and configuration, samples accounts, checks whether multi-factor authentication is enforced, inspects how passwords are stored in a custom application, and reviews account lifecycle records. Exact testing procedure identifiers are not reproduced here.

Internal testing should include attempted failures. Try a short password in a lab. Try signing in without the second factor. Check that a disabled account cannot authenticate. Confirm that a reset requires identity verification. Record the results.

## Common findings

Common findings include shared accounts, multi-factor authentication enabled only for administrators, a weak second factor that can be phished, passwords stored with a fast unsalted hash, a default password on a device, a departed user with active credentials, a service account with a known password, and no record of password reset verification.

Another pattern is a multi-factor service with an exception list that has grown large. A third is a lockout setting so strict that an attacker can lock out users deliberately. A fourth is an application that logs the password on failed login.

## Remediation

Remediate by enforcing unique identities, extending multi-factor authentication to the required access points, and fixing password storage. Replace weak second factors with stronger ones. Remove stale accounts and default credentials. Add identity verification to resets. Adjust lockout settings to balance security and availability.

After changes, test again and keep the result. Update the inventory and the policy. Track exceptions with owners and expiry dates. A large exception list should be reduced over time rather than accepted as permanent.

## Practical example: checking password policy metadata

Purpose: validate synthetic password policy settings from YAML-like text without handling real passwords. Prerequisites: Python 3.8 or later. Installation: no third-party packages. Dependencies: the standard library. All values are invented.

```python
POLICY = """
min_length: 14
mfa_remote: true
mfa_cde: true
password_reuse_block: 5
"""

def parse_policy(raw):
    result = {}
    for line in raw.strip().splitlines():
        key, value = line.split(":", 1)
        result[key.strip()] = value.strip()
    return result

def check(result):
    if int(result.get("min_length", 0)) < 12:
        print("minimum length below lab threshold")
    if result.get("mfa_remote") != "true":
        print("remote multi-factor not enabled")
    if result.get("mfa_cde") != "true":
        print("environment multi-factor not enabled")

if __name__ == "__main__":
    check(parse_policy(POLICY))
```

Explanation: the script parses a small policy file and prints warnings for settings below a synthetic threshold. It never reads, stores, or prints a password. In a real program the policy would come from the identity platform and the thresholds from the current standard.

Execution: save as `policy_check.py` and run `python policy_check.py`. Expected output format: one warning line per failing setting, with no output when all settings pass. Error handling: malformed lines would raise an error, so a production version should validate input. Security considerations: the example uses invented values and no secrets. Limitations: a policy file is not proof that systems enforce it. Testing method: change one synthetic value below the threshold and confirm that a warning appears. Code validation status: NOT_TESTED.

## Operational considerations

Authentication is a user experience as much as a control. If the secure path is difficult, people will find a shortcut. Provide a password manager. Make multi-factor enrollment simple. Offer support for lost tokens with identity verification. Monitor for workarounds such as shared accounts created to bypass enrollment.

Credential stuffing is a common attack. An attacker uses passwords from another breach against the payment environment. Multi-factor authentication stops most of these attempts. Rate limiting and alerting help with the rest. Monitor for many failures from different accounts in a short period.

Service accounts need a separate discipline. They cannot use interactive multi-factor flows. Protect their credentials with a secrets store, restrict where they can log in, rotate them, and monitor their use. A service account that can sign in from anywhere is a risk. A leaked service credential is often used for lateral movement.

## Evidence quality and testing depth

Evidence for authentication should answer four questions. Who are the users? How are they authenticated? How are accounts managed? What happens when authentication fails? A user list answers the first. Configuration exports answer the second. Lifecycle records answer the third. Logs and alert records answer the fourth. A complete evidence set covers all four.

Sampling should include different account types. Pick an administrator, a general user, a service account, and a third-party account. For each, show how the identity was created, which approvals exist, which authentication methods apply, and when it was last reviewed. This approach finds gaps that a sample of only general users would miss.

A useful internal test is to attempt access without the second factor from a lab account. The attempt should fail. A second test is to attempt a login with a short password. The attempt should be rejected. A third is to confirm that a disabled account cannot authenticate. Record each test with a date. These records are small and meaningful.

Logs support both detection and evidence. They should show successful logins, failed attempts, resets, and multi-factor events. Protect them from alteration. Requirement 10 covers this in detail. An environment with strong authentication but no logs will struggle during an investigation.

## Questions readers often ask

Does this requirement require a specific multi-factor technology? It states an outcome. The exact expectations and any discussion of attack resistance belong to the standard. An organization should choose a method that meets the outcome and document the rationale.

Are service accounts subject to password rules? They are accounts and should be protected. Because they cannot always use interactive factors, compensating controls such as restricted logon locations and monitored use are important.

Can a password be stored encrypted and reversible? A readable password recovered from encryption is still a password. A salted one-way function is the standard approach for verification. Encryption is appropriate for secrets that a service must use, not for user passwords used for login.

Does single sign-on remove the requirement? No. It can centralize strong authentication and improve control. The identity provider and the systems that trust it must still meet the outcome.

## Limitations and trade-offs

This note does not quote normative requirement text or testing procedure identifiers. The thresholds in the example are synthetic. The current standard decides exact expectations for passwords, multi-factor authentication, and account management.

Stronger authentication adds friction. A second factor can slow a busy support team. The right response is good user design and clear exception handling, not weakening the control. A documented exception with monitoring is better than an unrecorded gap in enforcement.

A final consideration is resilience. A multi-factor service can fail. The organization needs a documented break-glass procedure that allows authorized access during an outage without creating a permanent weakness. A break-glass account should be stored under control, have a long random credential, produce alerts when used, and be rotated after use. A test once a year confirms that the procedure works.

The YAML-like policy in the example is synthetic. Its length threshold is a lab value, not a number quoted from the standard. The script checks policy metadata only. It cannot prove that a system enforces the policy, and it must not be used as the sole evidence for an assessment. The current standard and official guidance should be consulted before setting a real policy. An authentication configuration should be checked after every identity platform upgrade. An upgrade can reset settings or add a new sign-in path that is not covered by the existing rule. Record the check with the change ticket.

The identity inventory should include application identities as well as people. An application that authenticates to a database is a user in the eyes of that database. Give it a unique identity, a restricted scope, and an owner. Review it when the application changes. A forgotten application identity is a common finding in otherwise well-managed environments. Record where each application identity may authenticate. An identity that can be used from any address is weaker than one restricted to a single host or service. The restriction is a simple control that an assessor can verify with a configuration export.

## A short case study

A fictional payment company enables multi-factor authentication for its remote access gateway. Administrators are enrolled first. A month later the team expands it to all interactive access to the payment environment. A handful of service accounts cannot use an interactive second factor. The team records each one with an owner, restricts where it can log in, stores the credential in a vault, and monitors its use.

During a quarterly review, the team finds that a help desk procedure allows a password reset after a single verbal confirmation. An attacker could use that path to bypass multi-factor authentication. The procedure is changed. Reset requests now require identity verification through a second channel, an approval record, and a notification to the user. A test in a lab confirms that an unverified request is rejected.

At the assessment, the evidence includes the configuration that enforces the second factor, the service account register, the reset procedure, and the test result. The assessor samples one administrator and one service account. Both have clear records. The company did not claim perfection. It showed that it knew where the exceptions were and how they were controlled.

## Authentication in numbers

A useful monthly report can be small. Count accounts by type. Count accounts without multi-factor enrollment where it is expected. Count privileged accounts and the ones reviewed this month. Count reset events and the ones with complete verification records. Count failed login patterns that were escalated. Each number points to a specific action.

Treat sudden changes as signals. A jump in reset requests may indicate an attack on the help desk. A rise in accounts without enrollment may mean a rollout stalled. A fall in privileged accounts may be good, or it may mean a role was changed incorrectly. Investigate before celebrating or panicking.

## Related requirements and notes

Requirement 7 grants permissions to the identity established here. Requirement 10 logs authentication events. Requirement 12 governs the policy. See also [[15-Requirement-7-Restrict-Access]] and [[18-Requirement-10-Log-and-Monitor]].

## References

- [PCI SSC Document Library](https://www.pcisecuritystandards.org/document_library/) — PCI Security Standards Council. Accessed 2026-11-27.
- [PCI Data Security Standard](https://www.pcisecuritystandards.org/standards/pci-dss/) — PCI Security Standards Council. Accessed 2026-11-27.
- [NIST SP 800-63B](https://pages.nist.gov/800-63-3/sp800-63b.html) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [CISA Multi-Factor Authentication](https://www.cisa.gov/resources-tools/resources/multi-factor-authentication) — Cybersecurity and Infrastructure Security Agency. Accessed 2026-11-27.
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) — OWASP Foundation. Accessed 2026-11-27.
