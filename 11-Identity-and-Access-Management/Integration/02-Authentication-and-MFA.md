---
title: Authentication and Multi-Factor Authentication
module: Identity and Access Management
category: Integration
difficulty: Intermediate
tags:
  - identity-and-access-management
  - integration
  - authentication
  - mfa
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - NIST SP 800-63-4
  - W3C WebAuthn Level 3
  - RFC 6238
---

# Authentication and Multi-Factor Authentication

> [!info]+ Key idea
>
> Authentication is the act of proving a claimed identity. Multi-factor authentication is a strength property of that act, not a separate system. Adding a second independent factor raises the assurance of the same authentication event and makes stolen credentials far less useful.

> [!warning]+ Authorized practice
>
> All examples use synthetic users and a local lab. Never enroll a real authenticator, read a real one-time secret, or test a recovery flow against a production identity provider. Never write one-time secrets or recovery codes into notes.

## 1. Introduction

A common question from learners is whether multi-factor authentication (MFA) is a kind of authentication or a system alongside it. The answer is that MFA is a property of an authentication event. Authentication already exists when a user enters a username and password. MFA changes the quality of that event by requiring evidence from more than one independent category.

This matters because it determines where controls belong. There is no separate "MFA database" that replaces the identity store. The factors are attributes of an identity, the verification logic belongs to the authentication service, and the decision to require MFA belongs to IAM policy. Understanding this prevents the common error of building a second login system that bypasses the first.

This note connects the authentication material in [[01-Authentication-Fundamentals]] with the MFA material in [[01-MFA-Fundamentals]]. It does not repeat their full explanations. It shows the handoff: how a policy becomes a factor requirement, how a factor becomes an assurance level, and how that assurance level flows into access decisions.

## 2. Definitions That Matter

A factor is a category of evidence used in authentication. The three classic categories are something you know (a password), something you have (a key or device), and something you are (a biometric). [[03-Authentication-Factors]] explains the categories in detail.

Independence means that defeating one factor does not defeat the other. A password and a one-time code sent to the same browser are not independent, because malware in that browser can capture both. A password and a hardware key that requires a physical touch are independent. [[02-Factor-Independence]] explains why independence, not count, is the real measure of strength.

Multi-factor authentication requires two or more independent factors. Two-step verification that uses two codes from the same category is not MFA in the strong sense. Phishing resistance means that the protocol binds the authentication to the real origin, so a fake site cannot relay it. [[05-Phishing-Resistance]] covers this property.

Authentication assurance level, or AAL, is the NIST scale for the strength of an authentication event. NIST SP 800-63-4 defines AAL1 as single-factor, AAL2 as multi-factor, and AAL3 as multi-factor with a hardware-backed authenticator and verifier impersonation resistance. IAM sets the required AAL for a resource; authentication produces an event at that level.

> [!note]+ One sentence that prevents confusion
>
> MFA is what authentication looks like when the policy requires more than one independent factor. It is the same event, with stronger evidence.

### 2.1 Comparing Common Factor Types

Different factors provide different levels of protection and different operational costs. The table below is a starting point for reasoning, not a ranking that fits every organization.

| Factor type | Independence from password | Phishing resistance | Operational cost | Typical use |
|---|---|---|---|---|
| SMS one-time code | Good | Low | Low | Basic consumer access |
| TOTP app code | Good | Low to medium | Medium | Employee access |
| Push approval | Good | Low without number matching | Medium | Employee access |
| Hardware security key | Excellent | High | Higher | Privileged access |
| Smart card certificate | Excellent | High | High | Regulated environments |
| Biometric with device binding | Excellent | High when origin-bound | Higher | Passwordless access |

The important observation is that the strongest factors are also those that bind authentication to a specific relying party. That binding is what defeats a real-time phishing proxy. A one-time code, by contrast, is simply a number; if an attacker relays it fast enough, the legitimate service accepts it. This is why the move to WebAuthn is not a cosmetic upgrade but a change in the security property being delivered. [[13-MFA-Method-Comparison]] gives a fuller comparison.

### 2.2 Assurance as the Common Language

The reason this note can discuss authentication and MFA together is that assurance provides a shared vocabulary. Without it, teams argue about whether a factor is "strong enough". With it, they can state a requirement: this resource needs AAL2. The authentication service then has a testable target. The audit system can record whether the target was met. The governance team can review gaps between requirement and achievement.

A common mapping in a lab environment looks like this: public content requires AAL1, normal employee applications require AAL2 with a TOTP or push factor, and privileged consoles require AAL3 with a hardware key. This mapping is illustrative. A real organization chooses levels based on data sensitivity, regulatory duty, and threat model. [[04-Authentication-Assurance-Levels]] explains how to make that choice.

## 3. Evolution of the Relationship

Early web applications treated "password" and "login" as synonyms. MFA arrived as an add-on: a second page after the password page, often from a different vendor. This bolt-on origin explains many current problems. If MFA is a separate application and the primary login is another application, an attacker may find a path that skips the second page. There is also no shared notion of assurance, so the application cannot tell whether a session came from a strong or weak login.

The modern pattern integrates MFA into the authentication service. The service evaluates a policy, chooses the required factors, verifies them, and issues a session that carries the resulting assurance level. The application never asks "did MFA happen"; it asks "what is the assurance level of this session". This is a cleaner contract and it supports step-up authentication, where a sensitive action demands a higher level later in the session. [[30-Step-Up-Implementation]] shows an implementation.

The shift to cloud and remote work accelerated the change. Passwords were increasingly stolen through phishing and credential stuffing, so a second factor became the default rather than the exception. Regulators followed. Cyber insurance and compliance frameworks now treat MFA as a baseline control for privileged and remote access. [[18-IAM-and-CIS-Controls]] and [[16-IAM-and-NIST-Digital-Identity]] place this in the governance frame.

A third historical lesson is worth stating. Early MFA projects often failed not because the cryptography was weak but because enrollment was owned by a different team than the login. The enrollment team issued factors, and the login team verified them, but nobody owned the policy that connected the two. Users ended up with authenticators that were registered but never required, or required but never checked. Modern programs assign one owner to the whole path from policy to verification. That owner is usually the IAM team, working with the authentication service team.

Federation changed the picture again. When a partner identity provider performs the login, the local application receives an assertion. If that assertion does not describe how the user authenticated, the application cannot enforce an MFA requirement. Early federation deployments frequently lost this information, which produced a silent downgrade. Current practice is to carry authentication context or assurance claims explicitly and to validate them on receipt. This is a recurring theme in the integration notes: a security property only survives a boundary if it is encoded in the data that crosses that boundary.

## 4. Architecture: MFA Inside the Authentication Service

The components involved are straightforward once the boundary is clear.

- The authentication service evaluates policy and orchestrates the login.
- The MFA service or module manages enrollment, challenge generation, and verification. See [[29-MFA-Middleware]].
- The authenticator is the thing the user holds or uses: a phone app, a hardware key, or a smart card. See [[10-Hardware-Security-Keys]].
- The enrollment store holds metadata about registered authenticators, never plaintext secrets. See [[19-Secret-Provisioning-and-Storage]].
- The session service records the assurance level achieved. See [[04-Authentication-Assurance-and-Sessions]].
- The audit system records factor challenges, successes, failures, and recovery events. See [[29-Identity-Audit-Trails]].

```mermaid
flowchart TD
  A["Login request arrives"] --> B["Authentication service reads MFA policy"]
  B --> C{"Required assurance level"}
  C -->|"AAL1"| D["Verify password only"]
  C -->|"AAL2 or AAL3"| E["Verify password then challenge factor"]
  E --> F{"Factor accepted"}
  F -->|"yes"| G["Set session assurance level"]
  F -->|"no"| H["Record failure and apply rate limit"]
  D --> G
  G --> I["Issue session to application"]
  H --> J["Return generic denial"]
```

The diagram shows a critical property: the assurance level is an output of the login, not a flag supplied by the client. A client that claims to have completed MFA is not trusted. Only the authentication service can assert the level, and it does so in a signed session or token. This is the same principle used by [[27-ID-Token-Validation-Steps]] for identity tokens.

### 4.1 Enrollment and Challenge

Enrollment is the most sensitive part of the MFA lifecycle. During enrollment, the service generates a secret or a key pair and registers it against the identity. The registration must be performed over a trusted channel and preferably after a fresh authentication, otherwise an attacker who has stolen a password can register their own authenticator. [[25-TOTP-Enrollment-Flow]] and [[27-WebAuthn-Registration-Ceremony]] describe the ceremonies.

For time-based one-time passwords (TOTP), the service stores a shared secret and verifies a six-digit code derived from the current time step. [[15-TOTP-Algorithm-and-Time-Steps]] explains the algorithm. The service must allow limited clock drift and must prevent replay of a code within its window. [[18-OTP-Replay-Prevention]] covers replay defenses.

For WebAuthn, the service stores a public key and challenges the authenticator to sign data that includes the origin, a fresh challenge, and authenticator data. WebAuthn Level 3 is a W3C Recommendation dated 25 August 2026 and supersedes Level 2. Registration uses `navigator.credentials.create()`; authentication uses `navigator.credentials.get()`. The service must validate the origin, the challenge, the signature, and the authenticator data. [[24-WebAuthn-Architecture]] gives the full architecture.

Enrollment deserves its own trust model. The service should require a fresh authentication at AAL2 or higher before allowing a new factor to be registered, and it should notify the user through an existing channel when a factor is added. If enrollment is allowed from a session created with a stolen password, the attacker has converted a credential theft into a durable account takeover. [[24-Weak-Enrollment-and-Recovery]] explains this attack in detail. The enrollment record should include the time, the source address, the identity of the administrator if any, and the method used to verify the user.

Challenge values must be single-use and short-lived. A challenge that can be reused allows an attacker to replay a captured assertion. A challenge that lives too long widens the window for a relay attack. The service binds each challenge to a session, consumes it on first use, and discards it after a short timeout. [[31-Token-Replay]] discusses replay in the token context, and the same reasoning applies here.

```mermaid
sequenceDiagram
  participant U as User "lab user bob"
  participant C as Client
  participant AS as Authentication service
  participant AUTH as Authenticator

  U->>C: "Enter username and password"
  C->>AS: "Submit first factor"
  AS->>AS: "Verify first factor"
  AS-->>C: "Request second factor"
  C->>AUTH: "Call navigator.credentials.get"
  AUTH->>AUTH: "Require user presence and sign challenge"
  AUTH-->>C: "Signed assertion"
  C->>AS: "Submit assertion"
  AS->>AS: "Validate origin, challenge, signature, authenticator data"
  AS-->>C: "Session with AAL3"
  Note over C,AS: "TLS protects transport and origin binding stops relay"
```

The sequence shows where validation happens. The client does not decide that the assertion is valid. It forwards the assertion to the service, which performs all four checks. Skipping origin validation is the classic WebAuthn mistake, because a phishing site can otherwise relay a valid signature.

## 5. Security Analysis

### 5.1 Assets

The assets are the enrolled factor metadata, the enrollment workflow, the challenge values, the verification logic, and the assurance level in the session. An attacker who enrolls a new authenticator owns the account. An attacker who can read challenge values may replay them. An attacker who can lower the recorded assurance level can turn a strong login into a weak one without touching the password.

### 5.2 Threats and Mitigations

| Threat | Where it attacks | Mitigation |
|---|---|---|
| MFA fatigue push bombing | Push approval flow | Number matching, deny-by-default timeouts |
| SIM swapping | SMS one-time codes | Avoid SMS for privileged access |
| Real-time phishing proxy | Any phishable factor | WebAuthn origin binding |
| One-time code replay | TOTP verification window | Track used codes per time step |
| Weak enrollment | Enrollment after stolen password | Require fresh strong authentication to enroll |
| Recovery abuse | Reset and backup paths | Strong recovery authentication and alerts |

[[20-MFA-Fatigue]], [[21-SIM-Swapping-and-OTP-Interception]], and [[22-Real-Time-Phishing-Proxies]] explain these attacks. [[24-Weak-Enrollment-and-Recovery]] explains the recovery weakness.

### 5.3 STRIDE View

Spoofing is reduced but not removed: a fatigated user can approve a fake prompt. Tampering targets the assertion and the challenge; signatures and fresh challenges address it. Repudiation is a concern because an approval may be claimed as accidental; logging the factor, origin, and time helps. Information disclosure targets enrollment secrets, which must be encrypted at rest. Denial of service targets the challenge endpoint, so rate limits apply. Elevation of privilege appears when a low-assurance session is accepted for a high-assurance action, which is why the application must check the session assurance level.

### 5.4 Residual Risk

MFA does not protect a session after it is issued. A stolen session cookie can bypass every factor. It does not protect against a malicious insider who is entitled to the data. It does not help if recovery is weak. The right response is defense in depth: short session lifetimes, continuous evaluation, and alerts on factor changes. [[31-MFA-Fatigue-and-Replay]] and [[36-Continuous-and-Context-Aware-Access]] extend the discussion.

### 5.5 Trust Boundaries in the MFA Path

The MFA path crosses several trust boundaries. The browser is untrusted, so every value it returns is treated as data to validate. The authenticator is a separate device, so the service must assume that its assertion can be replayed. The enrollment channel is sensitive, so the service must assume that a session created with a weak factor may be attacker-controlled. The audit store is a separate system, so the service must sign or protect its event records.

```mermaid
flowchart LR
  U["Untrusted browser"] -->|"assertion"| AS["Authentication service boundary"]
  AUTH["Authenticator device"] -->|"signed challenge"| AS
  DS["Identity and enrollment store"] -->|"public key or secret reference"| AS
  AS -->|"assurance level"| SS["Trusted session service"]
  AS -->|"signed event"| LOG["Audit system"]
```

Only the authentication service is trusted to convert evidence into an assurance level. Everything else provides inputs or records outputs. This is why a client-supplied "mfa complete" flag is never accepted.

## 6. Practical Implementation

### 6.1 Purpose

The following Python example verifies a TOTP code with a maintained library. It shows the handoff between the identity record and the verification step, and it enforces replay prevention with a synthetic in-memory store. It does not implement the TOTP algorithm itself.

### 6.2 Prerequisites and Dependencies

Use Python 3.11 or later in a local lab. Install `pyotp` and `python-dotenv` with `pip install pyotp python-dotenv`. The one-time secret is read from an environment variable that holds a synthetic base32 value. No real secret is stored in the file.

### 6.3 Code

```python
import os
import pyotp
from dotenv import load_dotenv

load_dotenv()

#Synthetic base32 secret supplied only in the lab environment.
SYNTHETIC_SECRET = os.environ["LAB_SYNTHETIC_TOTP_SECRET"]
USED_CODES: dict[str, int] = {}

def verify_totp(user_id: str, submitted_code: str, window: int = 1) -> bool:
    totp = pyotp.TOTP(SYNTHETIC_SECRET)
    if not totp.verify(submitted_code, valid_window=window):
        return False
    current_step = int(totp.time) // 30
    key = f"{user_id}:{current_step}"
    if key in USED_CODES:
        return False
    USED_CODES[key] = current_step
    return True

result = verify_totp("synthetic-user-01", os.environ.get("LAB_SUBMITTED_CODE", ""))
print({"factor_result": "accepted" if result else "rejected"})
```

### 6.4 Explanation

`pyotp.TOTP` implements the standard algorithm, so no cryptography is written by hand. `valid_window=1` tolerates one time step of clock drift, which is a practical necessity. The `USED_CODES` dictionary prevents the same code from being accepted twice in the same step. In production this store must be shared across nodes and must expire old keys. The function returns a boolean rather than detailed errors, so a failure does not reveal whether the code was wrong or replayed.

### 6.5 Execution and Expected Output

Set `LAB_SYNTHETIC_TOTP_SECRET` to a synthetic base32 value and `LAB_SUBMITTED_CODE` to a code generated from that secret in the lab. A correct unused code produces `{"factor_result": "accepted"}`. Reusing it produces `{"factor_result": "rejected"}`. Output is illustrative and not a captured run. Validation state is `NOT_TESTED`.

### 6.6 Error Handling, Security, Limitations, and Testing

The code does not raise on a missing variable because the environment supplies it; a missing variable fails fast at startup, which is desirable. Security depends on encrypting the secret at rest and on never logging it. Limitations are that the replay store is in memory, clock drift is tolerated only one step, and no rate limiting exists. A small test should assert that a wrong code is rejected, that a correct code is accepted once, and that the same code is rejected on immediate replay.

### 6.7 WebAuthn Client Sketch

The browser side of WebAuthn is intentionally small. The following JavaScript shows the authentication call. The server-side validation of origin, challenge, signature, and authenticator data is mandatory and is not shown here.

```javascript
const response = await navigator.credentials.get({
  publicKey: {
    challenge: Uint8Array.from(atob(challengeFromServer), (c) => c.charCodeAt(0)),
    rpId: window.location.hostname,
    timeout: 60000,
    allowCredentials: [{ type: "public-key", id: credentialIdFromServer }],
    userVerification: "required"
  }
});
await fetch("/lab/mfa/webauthn", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ assertion: response.toJSON() })
});
```

The `challengeFromServer` and `credentialIdFromServer` values must come from the authentication service for this session. A client-supplied challenge is worthless. `userVerification` requires the authenticator to verify the user, which is necessary for AAL3. Validation state is `NOT_TESTED`.

## 7. Advanced Topics

### 7.1 Phishing Resistance and Passkeys

A passkey is a discoverable WebAuthn credential that can sync across devices. It can serve as both a password replacement and a second factor. Because WebAuthn binds the credential to a relying party identifier, a phishing site at a different origin cannot obtain a usable assertion. This is why phishing-resistant factors are now preferred for privileged access. [[23-Passkeys]] and [[22-Passwordless-Authentication]] cover the details.

### 7.2 Step-Up and Adaptive Policy

Not every action needs the same assurance. Reading a profile may need AAL1; changing a recovery method may need AAL3. Step-up authentication asks for a stronger factor at the moment of the sensitive action. Adaptive evaluation considers device, location, and behavior to decide whether to step up. [[03-Step-Up-and-Adaptive-Authentication]] explains the policy model. The key is that the application requests a level, and the authentication service produces it; the application never self-declares that step-up happened.

### 7.3 Assurance in Federation

When authentication happens at a partner identity provider, the assurance level must travel with the assertion. SAML supports an authentication context, and OIDC can carry assurance information in claims. [[17-Authentication-Context]] and [[33-OIDC-SSO-Integration]] explain these mechanisms. If the assertion does not carry assurance, the relying party cannot enforce a policy that requires MFA.

### 7.4 Failure and Audit Considerations

MFA systems fail in characteristic ways: a time drift makes codes invalid, a lost device locks out a user, and a busy push service delays approvals. Each failure should be observable. Audit records should include the factor type, the outcome, the originating service, and the assurance level requested and achieved. [[36-SSO-Audit-Logging]] discusses correlation. A gap in these records makes it impossible to answer whether a privileged action was protected by MFA.

### 7.5 Deployment Patterns

Three patterns appear in real programs. In the gateway pattern, a reverse proxy enforces MFA before requests reach applications. This is easy to deploy but weak for applications with public endpoints, because an attacker can sometimes reach the application through another path. In the identity-provider pattern, MFA happens in the shared IdP and applications trust the resulting token. This is the strongest pattern because the assurance level travels with the token. In the application pattern, each application implements its own MFA. This offers flexibility but recreates the fragmentation that IAM was meant to remove.

A mature organization standardizes on the identity-provider pattern and uses step-up for sensitive operations. The application pattern is reserved for systems that cannot integrate with the IdP, and those systems carry documented residual risk. [[05-OAuth-and-SSO]] and [[13-OIDC-for-SSO]] show how assurance travels in federated flows.

### 7.6 Measuring Whether MFA Works

A program should measure outcomes, not just enrollment. Useful indicators include the share of privileged authentications that use a phishing-resistant factor, the number of factor resets per month, the rate of failed challenges by user, and the time between a factor change and a confirmation notification. A sudden rise in failed challenges can indicate an attack. A high reset rate often indicates a poor enrollment experience that pushes users toward weak recovery paths.

These indicators belong in the audit and monitoring layer. [[16-Audit-and-Monitoring-Systems]] explains the collection model. The IAM team reviews them on a schedule and adjusts policy. This closes the loop between authentication events and governance decisions.

### 7.7 Special Cases

Service accounts cannot receive a push notification. They use keys, certificates, or short-lived tokens instead. [[30-Service-Accounts-and-Workload-Identity]] explains the pattern. Break-glass accounts need a different rule: they must be available during an IdP outage, so their factors are stored offline under strict custody and their use triggers a high-priority alert. [[03-Shared-and-Break-Glass-Accounts]] covers the governance. These exceptions prove the general rule: MFA policy is set by IAM based on risk and operational need, and authentication implements whatever policy is chosen.

## 8. How Authentication and MFA Depend on Each Other

Authentication without a strength policy is a single-factor event, which is weak against credential theft. MFA without an integrated authentication service is a bolt-on that can be bypassed. Together they form one event with a measurable assurance level.

The dependency runs in both directions. MFA needs authentication for identity context: the factor is enrolled against a verified identity, not against an anonymous session. Authentication needs MFA for strength: a password alone cannot meet AAL2 or AAL3. IAM sits above both, defining when each level is required and reviewing whether the achieved levels match policy.

> [!important]+ Design rule
>
> Treat MFA as a policy on authentication, not as a second login. Enforce it in the authentication service and carry the resulting assurance level in the session.

## 9. Common Mistakes and Misconceptions

- Counting factors instead of checking independence. Two phishable codes are not strong MFA.
- Allowing enrollment immediately after a password login with no fresh proof. This is the weakest point in most MFA deployments.
- Treating SMS as equivalent to a hardware key. SIM swapping defeats SMS.
- Recording only "MFA passed" in logs. Without the factor type and assurance level, the record is not useful for review.
- Forgetting that recovery is part of MFA. An attacker will choose the weaker path.

## 10. Summary

Authentication proves identity; MFA strengthens that proof with independent factors. The assurance level produced by the event is the contract between the authentication service and the applications that consume it. WebAuthn Level 3, with origin binding and user verification, provides the strongest practical factor. IAM decides when each level is required, and audit records prove what was achieved.

## References

- [NIST SP 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) — NIST. July 2025. Accessed 2026-11-27.
- [W3C WebAuthn Level 3](https://www.w3.org/TR/webauthn-3/) — W3C. 25 August 2026. Accessed 2026-11-27.
- [RFC 6238: TOTP: Time-Based One-Time Password Algorithm](https://www.rfc-editor.org/rfc/rfc6238) — IETF. Accessed 2026-11-27.
- [OWASP Multifactor Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
- [FIDO Alliance: WebAuthn](https://fidoalliance.org/fido2/fido2-web-authentication-webauthn/) — FIDO Alliance. Accessed 2026-11-27.
- [RFC 4226: HOTP](https://www.rfc-editor.org/rfc/rfc4226) — IETF. Accessed 2026-11-27.
- [CISA: More Than a Password](https://www.cisa.gov/secure-our-world/above-the-noise/more-than-a-password) — CISA. Accessed 2026-11-27.
