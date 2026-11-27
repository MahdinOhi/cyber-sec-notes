---
title: Weak Enrollment and Recovery Workflows
module: Identity and Access Management
category: Security
difficulty: Advanced
tags:
  - mfa
  - enrollment
  - account-recovery
  - binding
  - help-desk
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Weak Enrollment and Recovery Workflows

> [!info]+ Key idea
>
> Enrollment and recovery are privileged paths that can replace every authentication factor. If either can be reached from a low-assurance session or a weak identity proof, the strength of the MFA method is irrelevant.

## Introduction

Organisations spend effort choosing strong MFA methods, then leave a side door open. A help desk that resets MFA after a phone call defeats hardware keys. An enrollment page that accepts a new TOTP device from a password-only session lets an attacker bind a factor they control. A recovery flow that accepts an email address as proof hands the account to whoever controls the mailbox.

NIST SP 800-63B treats enrollment, authenticator binding, and account recovery as distinct events with their own requirements. Binding a new authenticator to an existing account must follow a strong process. Recovery must use approved methods and cause notification. At AAL2, recovery requires two codes from different methods, or one code plus a bound single-factor authenticator, or repeated identity proofing.

This note explains the attack paths, the requirements, and a safe design for both workflows. [[25-TOTP-Enrollment-Flow]] implements enrollment, [[28-Recovery-Codes]] implements recovery codes, and [[23-Recovery-Code-Theft]] covers theft of those codes.

## Why These Workflows Are Attractive

An attacker who cannot defeat the factors will attack the process that installs or replaces them. Enrollment and recovery are often less protected than login because they are rare and their interfaces are built by different teams.

Three properties make them dangerous. They change the set of valid authenticators, so a single successful action has lasting effect. They are usually initiated by a user in distress or with a new device, which makes social engineering plausible. They often involve a human agent who can be persuaded.

> [!warning]+ Design principle
>
> The assurance required to bind or recover a factor must be at least as high as the assurance the factor provides. A weak path cannot install a strong factor.

## Enrollment Attacks

Unauthenticated binding is the most direct attack. If an attacker can reach the enrollment endpoint with only a password, or with no session at all, they bind their own authenticator and lock out the real user.

Registration hijacking occurs when an attacker starts a registration for their own key and tricks the victim into approving it. The verifier must bind the credential to the authenticated user, not to a token supplied by the client.

Seed leakage occurs when provisioning secrets appear in screenshots, logs, support tools, or emails. A leaked seed gives an attacker the same authenticator as the user.

Malicious insider enrollment occurs when an administrator adds a factor to an account without a documented request. Logging and notification make this detectable.

Bulk enrollment abuse occurs when an attacker creates many accounts with weak proofing to build a pool of valid identities. Identity proofing requirements and rate limits address it.

## NIST Requirements for Binding

NIST describes post-enrollment binding as the process of adding an authenticator to an existing account. The requirements include the following.

Binding occurs in a session authenticated at an adequate assurance level. For PSTN out-of-band authenticators, setting or changing the telephone number is explicitly a binding event and shall follow the post-enrollment process.

The verifier shall use approved cryptography for key establishment when binding an OTP authenticator.

After binding, the subscriber account has one or more authenticators, and the subscriber is notified.

For OTP authenticators, the user should bind the new device and invalidate the old one when changing phones. Exporting a key to a sync fabric is permitted only if the fabric meets the requirements in NIST Appendix B.

> [!important]+ Proof of possession
>
> A factor is not active until the user proves possession by using it. This step catches typos and prevents an attacker from binding a factor the user cannot use.

## Recovery Attacks

Help desk reset is the classic recovery attack. An attacker calls with a story, supplies basic personal information, and persuades an agent to reset MFA.

Recovery address takeover occurs when the attacker changes the email address or phone number used for recovery, then uses it to complete recovery.

Weak proofing occurs when the service asks knowledge-based questions whose answers appear on public records or social media. NIST prohibits knowledge-based authentication when choosing passwords and treats repeated identity proofing as a formal process, not a trivia quiz.

Recovery code theft is described in [[23-Recovery-Code-Theft]]. It bypasses all factors in one step.

Recovery replay occurs when a service does not invalidate a recovery code after use.

## NIST Recovery Requirements

NIST defines four classes of account recovery: saved recovery codes, issued recovery codes, recovery contacts, and repeated identity proofing. A CSP shall support one or more and base the choice on risk analysis.

For an account without identity proofing, recovery shall require a saved code, an issued code, or a recovery contact.

For an AAL2 account, the CSP shall require one of the following: two recovery codes obtained using different methods from the set; one such code plus authentication with a bound single-factor authenticator; or repeated identity proofing when the account was proofed.

For an AAL3 account proofed at IAL1 or IAL2, the AAL2 rules apply. For an AAL3 account proofed at IAL3, recovery shall include a successful biometric comparison against the sample collected during attended identity proofing.

Every recovery event shall cause a notification. Saved codes shall include at least 64 bits, be hashed, throttled, invalidated after use, and replaced. Issued codes have strict validity limits: 10 minutes by text or voice, 24 hours by email, 21 or 30 days by postal mail depending on region.

## Safe Enrollment Design

A safe enrollment workflow follows these steps.

1. The subscriber authenticates at the required assurance level.
2. The application checks the current session AAL against the policy for binding.
3. The verifier generates a fresh key or accepts a public key from the authenticator.
4. The secret is shown once in an authenticated protected channel.
5. The subscriber uses the new factor to submit a proof code or assertion.
6. The credential is stored encrypted, or the public key is stored with integrity.
7. Existing credentials are reviewed; the user may keep a backup.
8. A binding event is logged and a notification is sent.
9. Recovery codes are generated, hashed, and shown once.

Step two is frequently omitted. Add it to middleware so every binding route inherits the check. [[29-MFA-Middleware]] describes the pattern.

## Safe Recovery Design

A safe recovery workflow follows these steps.

1. The user starts recovery from a login page without an authenticated session.
2. The verifier requires the combination mandated by policy for the account AAL.
3. Each code is checked with throttling and single-use rules.
4. On success, all existing factors are reviewed; weak factors may be revoked.
5. The user binds at least one new authenticator in a fresh session at the required AAL.
6. Existing sessions are invalidated and a new session is created.
7. A notification is sent through a verified channel.
8. The event is logged with time, methods used, and source address.

Notice that recovery does not simply let the user back in. It requires rebuilding the factor set. That is why it is more inconvenient than authentication by design.

## Help Desk Controls

Human agents are part of the authentication system. Treat them accordingly.

Require verified identity through an independent channel before any reset. Do not accept caller ID as proof. Record the reason, the method of verification, the agent, and the time. Notify the subscriber through a channel on file.

Limit what an agent can do. An agent may initiate a recovery workflow but should not be able to read a recovery code or approve a factor binding directly. Separate duties between verification and execution.

Alert on unusual volume by agent, many resets from one source, or resets followed quickly by sensitive actions. Review a sample of recoveries each month.

> [!important]+ Never reveal codes
>
> An agent who reads a code to a caller converts a possession factor into a knowledge factor. Support scripts must explicitly forbid this.

## STRIDE Threat Analysis

Spoofing threats include false identity claims at the help desk and registration hijack. Independent verification and authenticated binding address them.

Tampering threats include modification of credential records. Use integrity controls and audit changes.

Repudiation threats arise when recovery is not logged. Record every event.

Information disclosure threats include provisioning secrets in tickets and logs. Restrict display and redact.

Denial of service threats include an attacker binding a factor to lock out the user. Notification and rapid response limit damage.

Elevation of privilege threats include a low-assurance binding path. Enforce AAL in middleware.

## Worked Scenarios with Synthetic Identities

Scenario one: `ada.lovelace@example.test` has a password and a hardware key. An attacker with the password reaches the enrollment page and tries to bind a new TOTP device. The session AAL is too low, so the request is denied and an alert is raised.

Scenario two: `grace.hopper@example.test` loses her phone. She completes recovery with a saved code plus her still-valid password, which satisfies the AAL2 rule. The service revokes the lost TOTP credential, requires her to bind a new one, invalidates old sessions, and sends a notification.

Scenario three: A help desk agent receives a call from someone claiming to be `alan.turing@example.test`. The caller supplies a birth date found online. Policy requires verification through a channel on file, which the caller cannot access. The reset is denied.

## Implementation Controls

The following illustrative Python function enforces the assurance check for binding. It is `NOT_TESTED`.

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Session:
    aal: int
    fresh: bool
    user_id: str

def may_bind(session: Session, required_aal: int = 2) -> bool:
    if session.aal < required_aal:
        return False
    if not session.fresh:
        return False
    return True
```

Explanation: the function refuses binding from a stale or low-assurance session. Expected output is a Boolean. Error handling must deny on missing fields. Security considerations: derive the session object from server-side state. Limitations: the function does not implement proof of possession or notification. Testing should assert that an AAL1 session fails and that a fresh AAL2 session succeeds.

## Common Mistakes

Allowing binding from a password-only session is the most serious mistake.

Treating email possession as strong proof of identity is next.

Omitting notification after binding or recovery removes the victim's chance to react.

Letting recovery codes remain valid after use enables replay.

Allowing an agent to read codes defeats the factor.

Failing to invalidate sessions after recovery leaves the attacker's session alive.

## Deep Dive into Privileged Workflow Design

Enrollment and recovery are privileged workflows that happen rarely. That rarity is itself a risk. Developers test login frequently and binding rarely. Operators practise password resets often and MFA recovery seldom. When an incident occurs, the weak path is the one nobody has exercised.

Treat these workflows as first-class security features. Give them the same code review, testing, and monitoring as login. Write a runbook for help desk staff and rehearse it with synthetic accounts.

The core rule is that assurance cannot be created from nothing. A session that starts at AAL1 cannot bind an AAL3 credential. A caller who proves only a birth date cannot recover an account protected by a hardware key. The process must carry proof from a trusted source.

### Identity Proofing Versus Authentication

Identity proofing establishes that a person is who they claim to be in the real world. Authentication establishes that a claimant controls an authenticator bound to an account. These are different processes. NIST SP 800-63A covers proofing; SP 800-63B covers authentication.

Repeated identity proofing is a valid recovery method only when the account was originally proofed. A service with no proofing cannot use it. Such services must rely on saved codes, issued codes, or recovery contacts. [[04-Authentication-Assurance-Levels]] explains the mapping by AAL.

Knowledge-based questions are not identity proofing. Answers are often public or guessable. NIST prohibits security questions when choosing passwords and does not recognise them as a recovery method in its list.

### Help Desk Design

Design the help desk workflow so the agent cannot bypass policy by convenience. The agent verifies identity through a channel on file, records the reason, and initiates a recovery process. The agent does not read codes, approve prompts, or bind factors directly.

Separate duties between verification and execution. One person verifies; another approves if the request is high risk. Log both actions. Alert on a single agent performing many recoveries in a short period.

Give agents a script that tells users the service will never ask for a code. Reinforce it in training and in the ticket system. A single exception creates a habit that attackers exploit.

### Worked Scenarios with Synthetic Identities

Scenario one: `ada.lovelace@example.test` reaches the enrollment page with a password-only session. The middleware checks the AAL and returns 428. No factor is bound.

Scenario two: `grace.hopper@example.test` loses her phone. She completes recovery with a saved code plus her password, satisfying the AAL2 rule. The service revokes the lost credential, requires a new one, invalidates sessions, and notifies her.

Scenario three: A caller claims to be `alan.turing@example.test` and supplies a birth date from a public record. The agent follows policy and sends a confirmation to the address on file. The caller cannot access it. The reset is denied.

### Testing Programme

A lab validation plan should assert the following. Binding from a low-assurance session fails. Activation requires proof. A recovery code alone is insufficient at AAL2. A bound factor plus a code succeeds. Sessions are invalidated after recovery. A notification is recorded. An agent cannot read a code. Every transition is logged. No secret appears in logs.

### Standards Mapping

NIST SP 800-63B requires post-enrollment binding at adequate assurance, approved key establishment, notification, and recovery by approved methods. NIST SP 800-63A defines identity proofing for the cases where repeated proofing is used. [[25-TOTP-Enrollment-Flow]] and [[28-Recovery-Codes]] implement the technical side.

## Additional Governance Notes

Write the policy before writing the code. Define which assurance level is required for binding a new authenticator, which recovery methods are allowed for each account type, and what notification is sent. A policy that exists only in a developer's head will be different in every endpoint.

Review the help desk procedure as a security control. Verify identity through a channel on file, record the reason, and initiate recovery without reading codes or binding factors directly. Separate verification from execution. Alert on unusual volume by agent. A single exception creates a habit that attackers exploit.

Test the rare paths. Most testing focuses on login, so binding and recovery often contain bugs. Use synthetic accounts and assert that a low-assurance session cannot bind, that a pending credential cannot authenticate, that recovery requires the methods policy demands, that sessions are invalidated, and that notification is recorded. Run these tests on every release.

NIST distinguishes identity proofing from authentication. Repeated proofing is a recovery method only when the account was originally proofed. Knowledge-based questions are not proofing. Services without proofing must rely on saved codes, issued codes, or recovery contacts. [[04-Authentication-Assurance-Levels]] maps the methods to levels.

Audit transitions over time. A high rate of recovery events may indicate an attack or a usability problem. A high rate of binding failures may indicate a confusing interface. Use the data to improve the process without lowering requirements.

Residual risk remains at the human layer. An attacker with enough personal information may pass a verification check. Reduce this by using channels the attacker cannot control and by requiring two independent methods at higher levels. Never allow a single phone call to replace all factors.

## Case Studies and Response Exercises

Exercise one uses `ada.lovelace@example.test`. An attacker with a password-only session tries to bind a new TOTP device. The middleware checks the session AAL and returns 428. No credential is created. The team records that the assurance check was the control.

Exercise two uses `grace.hopper@example.test`. The user loses all factors. Recovery requires a saved code plus the password. The service invalidates sessions, requires a new device binding, and sends notification. The team records that recovery rebuilt the factor set rather than creating a bypass.

Exercise three uses `alan.turing@example.test`. A caller supplies personal data to a help desk agent. The agent follows policy and verifies through a channel on file. The caller cannot access it. The reset is denied. The team records that the human process was the control.

Run these exercises with synthetic accounts and a written script. Never use real personal data.

### Policy Checklist

Write down the required AAL for binding, the allowed recovery methods by account type, the verification required for help desk actions, the notification rules, and the audit fields. Review the document annually and after any incident. A policy that is not written down will be eroded by convenience changes.

### Testing Checklist

Assert that binding from a low-assurance session fails, that activation requires proof, that recovery at AAL2 requires two methods or a code plus a bound factor, that sessions are invalidated, that notification is recorded, and that an agent cannot read codes. Include these assertions in the release suite.

## Additional Notes on Programme Governance

Keep an exception register. Any account or workflow that cannot meet the standard policy should have a documented reason, an approver, a compensating control, and an expiry. An exception without an expiry becomes a permanent weakness.

Review code changes to enrollment and recovery with the same care as login changes. These paths are smaller but more powerful. A one-line change that removes an assurance check can hand an attacker durable access. Require security review for any change to transition guards.

Include the help desk in tabletop exercises. Give the team a synthetic scenario with a caller who has convincing personal data but no access to the verified channel. Practice denial and notification. The exercise reveals whether the written procedure is actually followed.

Report metrics to the same forum as login metrics. Binding events, recovery events, exceptions, and denials should be visible. Rare events need visible monitoring because a small number of them can compromise an account completely.

## Last Review Point

Binding and recovery can replace every factor. Require adequate session assurance for binding, proof of possession before activation, approved methods for recovery, and notification for both. Train the help desk as part of the authentication system. Write the policy down and test the rare paths on every release.

## Additional Review Material

Consider the case where a new employee is enrolled during onboarding. The identity proofing happens in person, but the MFA binding happens later over the internet. The binding session must still carry adequate assurance. A badge or an HR record does not create a server-side session.

Consider the case where a contractor uses a shared workstation. A browser session may be left unlocked. Binding a factor from that session is unsafe. Require a fresh primary authentication and user presence for binding, and clear sessions when the workstation locks.

Consider the case where a recovery agent is under pressure to help a locked-out executive. Social pressure is a real attack vector. A written policy and a second approver protect the agent. Log the reason so the decision can be reviewed later.

Consider the case where an exception is granted for one user and never removed. Set an expiry and a review owner. An exception register that is never pruned becomes an alternative policy.

## Closing Summary Extension

A final point about review cadence: revisit these workflows after any incident and at least annually. A login hardening project may change the assumptions that binding and recovery rely on. For example, adopting WebAuthn for login does not automatically make enrollment safe. The privileged paths need their own review, their own tests, and their own metrics.

## Final Validation Note

Before closing the review, confirm that the policy document names an owner and a review date. A document without an owner is not maintained. Include the maximum AAL, permitted authenticators, recovery methods, notification rules, and exception process. [[03-Step-Up-and-Adaptive-Authentication]] explains how requirements are enforced once policy is written.

## Summary

Enrollment and recovery are privileged paths that can replace every factor. Require an authenticated session at adequate assurance for binding, prove possession before activation, and notify the subscriber. At AAL2, recovery needs two different methods or a code plus a bound factor. Treat help desk agents as part of the system with verification, separation of duties, and logging. Continue with [[25-TOTP-Enrollment-Flow]], [[28-Recovery-Codes]], and [[31-MFA-Status-Management]].

## References

- [NIST Special Publication 800-63B, Digital Identity Guidelines: Authentication and Authenticator Management](https://pages.nist.gov/800-63-4/sp800-63b.html) — NIST. 2025. Accessed 2026-11-27.
- [NIST Special Publication 800-63A, Enrollment and Identity Proofing](https://pages.nist.gov/800-63-4/sp800-63a.html) — NIST. 2025. Accessed 2026-11-27.
- [NIST Special Publication 800-63-4, Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) — NIST. 2025. Accessed 2026-11-27.
- [OWASP Multifactor Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
- [RFC 9106: Argon2 Memory-Hard Function for Password Hashing and Proof-of-Work Applications](https://www.rfc-editor.org/rfc/rfc9106) — IETF. Accessed 2026-11-27.
- [CISA: Multi-Factor Authentication guidance](https://www.cisa.gov/resources-tools/resources/multi-factor-authentication) — CISA. Accessed 2026-11-27.
