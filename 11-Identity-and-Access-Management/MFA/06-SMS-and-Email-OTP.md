---
title: SMS and Email One-Time Passwords
module: Identity and Access Management
category: Methods
difficulty: Beginner
tags:
  - mfa
  - sms-otp
  - email-otp
  - out-of-band
  - restricted-authenticator
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# SMS and Email One-Time Passwords

> [!info]+ Key idea
>
> SMS and email one-time passwords deliver a short-lived secret over a separate channel. They stop a leaked password, but the public telephone network is a restricted authenticator under NIST SP 800-63-4 and an alternative method must be offered.

## Introduction

A service generates a random code, sends it to a registered telephone number or email address, and asks the user to type it into the login form. This is an out-of-band authenticator: the secret travels on a secondary channel, separate from the primary browser session. The possession factor is the registered endpoint, not the code itself. The code proves that the claimant can read messages sent to that endpoint.

This method is popular because almost every user has a phone or email account, and no extra application is required. It is also the weakest common second factor. The public switched telephone network, shortened to PSTN, carries SMS and voice messages through infrastructure that the service does not control. Number porting, SIM replacement, signalling vulnerabilities, and social engineering can redirect messages. Email accounts are often protected by a single password. Both channels are reachable by real-time phishing proxies.

NIST SP 800-63B classifies use of the PSTN for out-of-band authentication as restricted. That status does not forbid it, but it requires the organisation to assess and accept the risk, offer a non-restricted alternative, give meaningful notice, and consider risk indicators such as SIM change and number porting. Federal agencies must offer phishing-resistant authentication for staff. [[04-Authentication-Assurance-Levels]] explains the level implications.

This note covers the architecture, enrollment, flow, secret rules, risks, detection, and implementation of SMS and email OTP. Compare it with [[07-TOTP]], which keeps the secret on a device and avoids the delivery network, and with [[21-SIM-Swapping-and-OTP-Interception]].

> [!warning+] Authorized scope
>
> All examples use synthetic identities in the reserved `.test` domain and synthetic telephone numbers. Never send test messages to real numbers or real addresses.

## Architecture and Components

Four components participate in an out-of-band OTP system.

The verifier generates the authentication secret, stores a short-lived record, and compares the submitted value. It must use an approved random bit generator. The record contains a hash of the code, the account identifier, the expiry time, the channel, and a failed-attempt counter.

The delivery gateway sends the secret to the registered endpoint. For SMS this is a messaging provider connected to the PSTN. For email this is a mail transport agent. The gateway sees the plaintext code, which makes it a sensitive component. Logs at the gateway must never include message bodies.

The secondary channel carries the secret. Its security properties are outside the verifier's control. This is the defining weakness of the method.

The primary channel is the browser session where the user enters the code. The verifier binds the challenge to that session so a code issued for one login cannot be used for another.

```mermaid
flowchart TD
  U["User submits password"] --> V["Verifier accepts primary factor"]
  V --> G["Random authentication secret generated"]
  G --> H["Hash stored with expiry and session binding"]
  G --> D["Delivery gateway sends message"]
  D --> C["Secondary channel: SMS or email"]
  C --> U2["User reads code"]
  U2 --> F["User submits code on primary channel"]
  F --> V2["Verifier compares hash and consumes record"]
  V2 --> S["Session created at achieved assurance level"]
```

The diagram shows that the verifier never needs to keep the plaintext code. Storing only a hash limits the value of a database leak. The binding between the challenge and the session prevents an attacker from obtaining a code for one login and using it in another.

## Enrollment and Binding of the Destination

Setting or changing a telephone number or email address is binding a new authenticator, not a routine profile edit. NIST states this explicitly for PSTN out-of-band authentication. The binding must occur in a session authenticated at an adequate assurance level, over an authenticated protected channel.

A safe binding flow follows these steps.

1. The subscriber signs in with existing credentials at the required level.
2. The application collects the new destination and checks its format.
3. The verifier generates a confirmation code and sends it to the new destination.
4. The subscriber enters the confirmation code in the authenticated session.
5. The verifier stores the destination as verified and logs the binding event.
6. A notification is sent to the previous destination where available.

For newly established recovery addresses, NIST requires verification with a confirmation code that has the same characteristics as a recovery code, and requires CSPs to allow at least two recovery addresses. Applying the same process to MFA destinations is a sensible extension.

> [!important]+ Never bind from an unauthenticated session
>
> An attacker who can change the phone number without strong proof owns the account. Treat destination changes as privileged operations with step-up and notification.

## Secret Generation and Lifetime

NIST SP 800-63B gives precise requirements for out-of-band authentication secrets.

The verifier shall generate random authentication secrets of at least six decimal digits, or an equivalent, using an approved random bit generator. If the secret is shorter than 64 bits, the verifier shall implement rate limiting on failed attempts. Generating a new secret shall not reset the failed-attempt counter. Otherwise an attacker could obtain unlimited guesses by repeatedly requesting new codes.

Authentication is invalid unless completed within 10 minutes. The verifier shall accept a given secret as valid only once during the validity period. This single-use rule supplies replay resistance. A record of consumed challenge identifiers, kept until expiry plus a safety margin, enforces it.

The verifier should not store the identifying key itself; it should use a verification method such as an approved hash function to identify the authenticator. Applied to codes, this means storing a keyed or salted hash rather than plaintext.

Out-of-band authenticators should not display the authentication secret while the device is locked. They should require a PIN, passcode, or biometric to view the secret, but should indicate that a secret arrived. This prevents a thief with a locked phone from reading a code from the notification shade.

The verifier should place a reasonable limit on the rate or total number of push notifications since the last successful authentication. That limit mitigates fatigue attacks. [[20-MFA-Fatigue]] explains the attack in detail.

## Authentication Flow

The ordinary login flow differs from binding. The primary factor is checked first, then a code is issued.

```mermaid
sequenceDiagram
  participant U as User
  participant A as Application
  participant V as Verifier
  participant G as Delivery gateway
  U->>A: Submit username and password
  A->>V: Verify password hash
  V-->>A: Primary factor accepted
  A->>V: Request out-of-band secret
  V->>V: Generate six digit code and hash it
  V->>G: Send code to registered destination
  G-->>U: SMS or email delivered
  U->>A: Submit code
  A->>V: Compare hash, expiry, session binding, retry count
  V-->>A: Accept once and consume record
  A-->>U: Session created
```

The verifier must not disclose whether a user has MFA enabled before the password succeeds. Otherwise an attacker can enumerate accounts and choose targets. The code request happens only after the primary factor is accepted.

## Why the Method Is Weak

The delivery channel is outside the trust boundary. Several attack classes exploit that fact.

SIM swapping occurs when an attacker persuades a carrier to move the victim's number to a new SIM. The attacker then receives SMS codes. Number porting and device swap indicators can help, but the verifier usually has limited visibility. See [[21-SIM-Swapping-and-OTP-Interception]].

Signalling attacks exploit weaknesses in mobile network protocols, including SS7 and diameter interception, to redirect messages or calls. These attacks require resources but have been demonstrated against real networks.

Malware on the phone can read notifications or SMS messages. A device that stores a password manager vault and receives codes is a single compromise point, which breaks factor independence. [[02-Factor-Independence]] covers the analysis.

Email OTP depends on the security of the mailbox. If the mailbox uses the same password as the target service, one credential reveals both factors. Email forwarding rules set by an attacker can silently copy codes. Many email accounts are protected only by a password, or by recovery workflows that are easier than the service being attacked.

Phishing proxies relay codes in real time. The user types the code into a fake page, which forwards it to the real site. This works against any manually entered code, including SMS and TOTP. [[22-Real-Time-Phishing-Proxies]] describes the mechanism.

NIST states plainly that out-of-band authentication is not phishing-resistant, and that PSTN use is restricted. The older pattern of asking the user to compare two secrets and approve on the secondary channel is no longer acceptable because it encourages approval without comparison.

## Comparison with Other Second Factors

| Property | SMS OTP | Email OTP | Software TOTP | Hardware key |
|---|---|---|---|---|
| Separate device usually required | Yes, phone | No | Yes, phone | Yes |
| Secret stored on user device | No | No | Yes | Yes, non-exportable |
| Depends on third-party network | Yes | Yes | No | No |
| Phishing resistant | No | No | No | Yes |
| Replay resistant when single use | Yes | Yes | Yes | Yes |
| NIST restricted status | Yes for PSTN | No | No | No |
| Typical AAL in combination | AAL2 | AAL2 | AAL2 | AAL2 or AAL3 |

Email OTP is sometimes used for account verification rather than MFA. Verifying control of an address at registration is a legitimate purpose. Treating email possession as a strong second factor at every login is not.

## Detection and Monitoring

Because the channel is weak, monitoring carries more weight. Useful signals include a new phone number or address, a recent SIM or porting change where the provider exposes it, a code request from a new device or location, repeated code requests, and failed attempts across many accounts from one source.

Alert on code requests followed by no successful submission, which may indicate a proxy that abandoned the session. Alert on a successful code submission from a different session or address than the request. Alert on destination changes followed quickly by a login.

Rate limits must be per account and per destination. An attacker who sprays codes across many accounts should hit a global limit. NIST requires limits on consecutive failed attempts and states that generating a new secret must not reset the counter.

## Implementation Pattern

Use maintained libraries for hashing, random generation, and delivery. Never implement a random generator or a cryptographic hash by hand. The example below uses Python's `secrets` module, Django's session framework, and `argon2-cffi` for hashing the code. It is illustrative and `NOT_TESTED`.

Purpose: issue, store, and verify a six-digit out-of-band code with single-use enforcement.

Prerequisites: Django 5.x, Python 3.11 or newer, a lab messaging provider or console backend. Dependencies: `argon2-cffi` and Django.

```bash
python3 -m pip install Django argon2-cffi
```

Model sketch:

```python
from django.db import models
from argon2 import PasswordHasher

hasher = PasswordHasher()

class OutOfBandChallenge(models.Model):
    session_key = models.CharField(max_length=64)
    code_hash = models.CharField(max_length=255)
    created_at = models.DateTimeField(auto_now_add=True)
    expires_at = models.DateTimeField()
    failed_attempts = models.PositiveIntegerField(default=0)
    consumed_at = models.DateTimeField(null=True, blank=True)

    @classmethod
    def issue(cls, session_key: str, minutes: int = 10):
        from datetime import timedelta
        from django.utils import timezone
        import secrets

        code = f"{secrets.randbelow(1_000_000):06d}"
        return cls.objects.create(
            session_key=session_key,
            code_hash=hasher.hash(code),
            expires_at=timezone.now() + timedelta(minutes=minutes),
        ), code
```

Verification:

```python
from django.utils import timezone
from argon2.exceptions import VerifyMismatchError

def verify_challenge(challenge, submitted: str, max_attempts: int = 5) -> bool:
    if challenge.consumed_at is not None:
        return False
    if timezone.now() > challenge.expires_at:
        return False
    if challenge.failed_attempts >= max_attempts:
        return False
    try:
        ok = hasher.verify(challenge.code_hash, submitted)
    except VerifyMismatchError:
        challenge.failed_attempts += 1
        challenge.save(update_fields=["failed_attempts"])
        return False
    if not ok:
        return False
    challenge.consumed_at = timezone.now()
    challenge.save(update_fields=["consumed_at"])
    return True
```

Explanation: `secrets.randbelow` uses the operating system's cryptographically secure source. The model stores only an Argon2id hash of the code. The `consumed_at` field enforces single use. The expiry matches the NIST 10-minute limit. The failed-attempt counter is per challenge and must not reset when a new challenge is issued; enforce that in the issuing view by checking existing records.

Expected output format: `issue` returns a model instance and a six-digit string. `verify_challenge` returns a Boolean.

Error handling: fail closed on a missing or expired challenge. Treat a hash verification exception as a failed attempt. Delete or expire challenge records after the validity window.

Security considerations: the plaintext code exists in the delivery gateway and in memory during issuance. Do not log it. Do not include it in a URL. Use an authenticated protected channel for submission. The destination itself is sensitive personal data and should be protected accordingly.

Limitations: this pattern does not implement the destination binding check, the SIM change signal, or notification delivery. Those belong in the enrollment and monitoring layers. Testing should assert that a code expires after ten minutes, that the second use fails, that a wrong code increments the counter, and that the stored record contains no plaintext code.

## User Guidance and Notice

NIST requires meaningful notice when a restricted authenticator is accepted. Tell users that SMS codes can be delayed, redirected, or intercepted, and that a stronger option is available. Explain that staff will never ask for a code. Provide clear instructions for reporting a lost phone or an unexpected code.

Offer at least one non-restricted alternative, such as TOTP or a hardware key. A service that offers only SMS fails the restricted-authenticator requirements even if the codes are implemented correctly.

## Historical Background and Current Status

SMS became a popular second factor in the 2000s because phones were widespread and banks wanted a cheap way to add a step to online login. Early systems sent a code after password entry and asked the user to type it back. The design mirrored hardware tokens without the hardware. As smartphone adoption grew, authenticator applications could generate codes locally, and later FIDO2 added origin-bound cryptography.

NIST guidance changed with the threat landscape. SP 800-63B revision 3 already described PSTN out-of-band authentication as restricted. The 2025 SP 800-63B revision keeps that status and adds a stronger statement about approval-only flows. It says the older method that asks users to compare secrets and approve on the secondary channel is no longer acceptable because it increases the chance of approval without comparison, a pattern seen in fatigue attacks. It also requires transfer of a secret between channels so the claimant actively participates in the session.

The practical consequence is that a plain "Approve?" push or a code shown on a locked screen without any user action is not enough. A design must require the user to move information from one channel to the other. For SMS and email, typing the code is that transfer. For push, entering a number shown on the site into the app is the transfer.

## Threat Model with STRIDE

STRIDE stands for Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, and Elevation of privilege. Applying it to out-of-band OTP clarifies where controls belong.

Spoofing threats include SIM swap, number porting, mailbox takeover, and relay proxies. Mitigations include binding the destination in an authenticated session, checking porting or SIM indicators where available, offering a phishing-resistant alternative, and never treating the code as bound to the session.

Tampering threats include modifying the destination through a weak profile endpoint or altering the challenge record. Mitigations include step-up for destination changes, authenticated protected channels, and database integrity controls.

Repudiation threats arise when a user denies requesting a code. Log the request, destination identifier, session identifier, outcome, and time. Do not log the code.

Information disclosure threats include codes in application logs, message bodies in gateway logs, and destination data in analytics. Restrict logging at each layer and apply retention limits.

Denial of service threats include flooding a user with codes to exhaust their attention or a provider with requests to increase cost. Rate limit per account, per destination, and globally. Cap the number of pending challenges.

Elevation of privilege threats include using a recovered destination to reset MFA. Treat recovery as a separate privileged workflow with notification and multiple methods. [[24-Weak-Enrollment-and-Recovery]] covers it.

## Worked Scenarios with Synthetic Identities

Scenario one: `margaret.hamilton@example.test` signs in with a password and requests an SMS code. A real-time proxy relays both values. The service accepts. The attack succeeds because the code is not origin bound. The lesson is that SMS cannot defend against a targeted proxy, which is why a phishing-resistant option must exist.

Scenario two: `john.backus@example.test` changes his phone number through a profile page that requires only a password. An attacker with the password changes the number and then requests a code. The service has no way to distinguish the change from a legitimate one. The fix is step-up on the destination change and notification to the previous number.

Scenario three: `radia.perlman@example.test` receives three codes in one minute from different IP addresses. The third request comes after two failures. The verifier keeps the failed counter across reissues, blocks further requests, and alerts. The legitimate user calls support and learns that an attacker was guessing codes.

## Number Intelligence and Risk Signals

Some messaging providers expose metadata about a telephone number, such as whether it was recently ported, whether it is a landline, and whether it belongs to a prepaid range. This information can inform risk decisions. A recent port combined with a login from a new device is a strong reason to step up or deny.

Use such signals carefully. They are probabilistic, may be inaccurate, and can discriminate against users in certain regions. NIST requires organisations to assess fraud indicators for efficacy and negative impact and include them in a privacy risk assessment. Store the signal and its evaluation time, and never let it replace an authentication factor.

Email equivalents include checking whether a mailbox domain is newly registered, whether forwarding rules changed recently, and whether the account was involved in a known breach. These signals are noisy. Treat them as triggers for step-up, not as proof.

## Large-Scale Operations and Deliverability

At scale, message delivery becomes an availability concern. Providers apply rate limits, filter short messages, and may block traffic that looks like fraud. A code that arrives late is useless because the verifier expires it in ten minutes. Measure delivery latency and completion rate, and choose providers with lab-tested fallbacks.

Maintain at least two delivery providers if the method is critical. Route by region and provider health. Do not retry a code indefinitely, because retries create fatigue and cost. A single retry with a fresh code and a reset expiry is reasonable.

Code entry should tolerate common formatting differences. Accept codes with or without spaces and leading zeros, but do not accept a code that has been consumed. Normalise input before comparison. Do not trim so aggressively that a wrong code becomes correct.

Support operations need a documented process for lost devices. The agent must verify identity through an independent method, record the reason, and notify the subscriber. Never reveal a code to a caller. An agent who reads a code aloud has turned the second factor into a knowledge factor.

## Common Mistakes

Using four-digit codes is a frequent mistake. Six decimal digits are the NIST floor for out-of-band secrets, and shorter codes need extra controls.

Accepting codes for more than ten minutes is another mistake. Long windows help attackers who phish a code and use it later.

Resetting the failed-attempt counter on each new code gives an attacker unlimited guesses. The counter must be tied to the account or destination, not just to one challenge.

Storing codes in plaintext in a database or cache defeats the purpose of a separate channel. Store a hash with a salt or a keyed digest.

Treating an email address as verified because the user typed it is wrong. Control of an address must be proven with a confirmation code before it becomes a factor destination.

## Summary

SMS and email OTP deliver a short-lived secret over a channel the verifier does not control. They are useful for broad reach and meet AAL2 in combination with a password, but PSTN use is restricted under NIST SP 800-63-4. Generate at least six decimal digits with an approved random source, expire within ten minutes, accept once, store only a hash, and rate limit failures without resetting the counter on reissue. Bind destinations through a verified process and notify subscribers. Always offer a stronger alternative. Continue with [[07-TOTP]] and [[21-SIM-Swapping-and-OTP-Interception]].

## References

- [NIST Special Publication 800-63B, Digital Identity Guidelines: Authentication and Authenticator Management](https://pages.nist.gov/800-63-4/sp800-63b.html) — NIST. 2025. Accessed 2026-11-27.
- [NIST Special Publication 800-63-4, Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) — NIST. 2025. Accessed 2026-11-27.
- [OWASP Multifactor Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
- [RFC 6238: TOTP: Time-Based One-Time Password Algorithm](https://www.rfc-editor.org/rfc/rfc6238) — IETF. Accessed 2026-11-27.
- [Django documentation: Sessions](https://docs.djangoproject.com/en/stable/topics/http/sessions/) — Django Software Foundation. Accessed 2026-11-27.
- [Argon2 reference implementation and documentation](https://github.com/P-H-C/phc-winner-argon2) — Password Hashing Competition. Accessed 2026-11-27.
