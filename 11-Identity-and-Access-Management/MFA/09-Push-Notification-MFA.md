---
title: Push Notification Multi-Factor Authentication
module: Identity and Access Management
category: Methods
difficulty: Intermediate
tags:
  - mfa
  - push-notification
  - out-of-band
  - number-matching
  - fatigue
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Push Notification Multi-Factor Authentication

> [!info]+ Key idea
>
> Push MFA sends an approval request to a registered app on a phone. NIST SP 800-63-4 no longer accepts approval-only prompts; the user must transfer a secret between channels. The method remains phishable and requires careful rate limiting against fatigue attacks.

## Introduction

Push notification MFA replaces typing a code with tapping a button. A login attempt triggers a notification on the user's phone. The notification shows the service name and a prompt such as "Approve sign-in?". The user taps approve, and the server grants access. The usability advantage is obvious, which is why the method is widespread.

The security model is weaker than it appears. An approval tap says little about which session is being approved. An attacker can trigger many requests until the user taps approve to stop the noise. A real-time phishing proxy can start a login on the real site while the victim sees the same prompt. NIST SP 800-63B responded by removing the old compare-and-approve pattern from acceptable out-of-band flows. The current requirement is transfer of a secret between the primary and secondary channels, so the user actively binds the approval to the transaction.

This note covers the architecture, enrollment, current NIST requirements, flow, risk analysis, and implementation of push MFA. Read [[06-SMS-and-Email-OTP]] for code-based out-of-band authentication, [[20-MFA-Fatigue]] for the attack, and [[04-Authentication-Assurance-Levels]] for the level implications.

> [!warning]+ Current requirement
>
> A prompt that only asks "Approve?" does not satisfy NIST SP 800-63B. Require the user to transfer a value shown in the browser into the app, or move to an origin-bound method such as WebAuthn.

## Architecture and Components

A push MFA system has five components.

The verifier creates a challenge after the primary factor succeeds. It generates a random authentication secret and stores a hash with an expiry, a session binding, and a failed-attempt counter.

The notification service delivers a message to the registered device through a push provider such as Apple Push Notification service or Firebase Cloud Messaging. The provider sees metadata and the message payload. It must never receive long-lived authentication secrets.

The registered app receives the notification and displays the challenge. It holds a device registration token and, ideally, a device-bound key used to authenticate to the verifier.

The secondary channel is the path from the push provider to the phone. It is independent of the browser session but depends on a third party and on mobile network or Wi-Fi connectivity.

The primary channel is the login session where the user sees a code or number to transfer. The verifier compares the approval with the challenge bound to that session.

```mermaid
flowchart TD
  P["Password accepted on primary channel"] --> C["Verifier generates random secret"]
  C --> H["Hash stored with expiry and session binding"]
  C --> N["Notification provider sends prompt"]
  N --> A["Registered app displays prompt and code"]
  A --> U["User transfers code into app or browser"]
  U --> R["App sends approval with device key"]
  R --> V["Verifier matches secret and consumes challenge"]
  V --> S["Session raised to achieved assurance level"]
  H --> V
```

The diagram shows the secret transfer step. The user must move information between channels. That is what distinguishes a compliant flow from an approval-only prompt.

## Enrollment and Device Binding

Enrollment binds an app instance to a subscriber account. The app generates a device key pair and sends the public key to the verifier. The private key stays in the device keystore. The app also registers with the push provider and sends the resulting token to the verifier.

NIST treats the phone as a physical authenticator. Binding a new device is therefore a privileged operation. Require an authenticated session at the required assurance level, verify the binding with a confirmation code, and notify the subscriber. Store a hash of the device identifier rather than a reusable identifying key where possible.

The verifier should not store the push provider token as a secret; it is an address, not an authenticator. Protect it from modification, because an attacker who changes it can redirect prompts to their own device.

A subscriber should be able to list and revoke registered devices. Provide that view and log every change. [[31-MFA-Status-Management]] describes the state model.

## NIST Requirements for Out-of-Band Flows

NIST SP 800-63B sets several requirements that apply directly to push MFA.

The authentication secret must be random, at least six decimal digits or equivalent, and generated with an approved random bit generator. If it is shorter than 64 bits, the verifier must implement rate limiting on failed attempts.

The authentication must be invalid unless completed within 10 minutes. The verifier must accept the secret only once during the validity period.

For approval flows, the app must accept a transfer of the secret from the primary channel and send it to the verifier over the secondary channel. The transfer may be manual or assisted by a barcode or QR code. Presenting a list of secrets for the user to compare is not sufficient, because the user may guess from a small list.

Verifiers that send push notifications should limit the rate or total number of pushes since the last successful authentication. Generate a new secret must not reset the failed-attempt counter.

Out-of-band authentication is not phishing-resistant. The manual transfer does not bind the output to the session in a cryptographic sense, so a relay remains possible. However, number matching makes casual approval attacks much harder.

> [!important]+ Approval-only is obsolete
>
> The older pattern asked the user to compare two values and tap approve. NIST now says this is no longer acceptable because users approve without comparing, a behaviour seen in fatigue attacks.

## Authentication Flow with Number Matching

Number matching is the common implementation of secret transfer. The login page shows a number. The app displays three possible numbers and the user selects the matching one, or types the number into the app. The app sends the selection with its device key.

```mermaid
sequenceDiagram
  participant U as User at browser
  participant A as Application
  participant V as Verifier
  participant P as Push provider
  participant M as Registered app
  U->>A: Submit username and password
  A->>V: Verify password hash
  V-->>A: Primary factor accepted
  V->>V: Generate six digit secret and hash it
  V->>P: Send challenge notification
  P-->>M: Deliver notification
  A-->>U: Display number to transfer
  U->>M: Select or enter matching number
  M->>V: Send approval signed with device key
  V->>V: Compare hash, expiry, session, retry count
  V-->>A: Accept once and consume challenge
  A-->>U: Session created
```

The user sees the number on the primary channel and enters it on the secondary channel. An attacker who sends unsolicited prompts cannot supply the matching number unless they also control the login session.

## Threat Analysis

Fatigue attacks dominate the risk list. An attacker with a password sends repeated login requests. The user sees a stream of prompts and eventually approves one. Rate limiting the number of prompts helps. Number matching raises the effort further. [[20-MFA-Fatigue]] explains the psychology and defences.

Phishing proxies remain effective. A fake page relays the password and displays the number from the real login. The victim enters the number in the app, and the proxy proceeds. The secret transfer proves that the user is interacting with both channels, but it does not prove that the primary channel is the legitimate site. Only origin-bound cryptography solves that.

Notification infrastructure is a dependency. A push provider outage locks out users. Device trust matters too: a notification displayed on a compromised phone can be read and answered by malware.

Replay is prevented only when the verifier consumes the challenge once. Store consumed challenge identifiers until expiry plus a margin.

Denial of service can target the user's attention or the provider's quota. Cap pending challenges per account and per device.

## Comparison with Other Methods

| Property | Push with number matching | SMS OTP | TOTP | WebAuthn |
|---|---|---|---|---|
| User action | Select or enter number | Type code | Type code | Touch or biometric |
| Network required on device | Yes | Yes | No | No |
| Phishing resistant | No | No | No | Yes |
| Fatigue resistance | Moderate | Low | High | High |
| Third-party dependency | Push provider | Carrier | None | None |
| NIST status | Compliant transfer flow | Restricted PSTN | Accepted | Preferred |

Push sits between SMS and TOTP. It is easier than typing a code but more dependent on external services.

## Implementation Pattern

Use a maintained web framework and cryptographic library. The example below uses Django and `cryptography` to model challenge creation and verification. The push delivery call is represented by a placeholder because real providers require credentials that must never appear in notes. It is illustrative and `NOT_TESTED`.

Purpose: create and verify a push challenge with number matching and single use.

Prerequisites: Django 5.x, Python 3.11 or newer, a lab push simulator. Dependencies: `cryptography`. Installation:

```bash
python3 -m pip install Django cryptography
```

Model and issuance:

```python
from django.db import models
from datetime import timedelta
from django.utils import timezone
import secrets, hashlib

class PushChallenge(models.Model):
    session_key = models.CharField(max_length=64)
    secret_hash = models.CharField(max_length=64)
    expires_at = models.DateTimeField()
    failed_attempts = models.PositiveIntegerField(default=0)
    consumed_at = models.DateTimeField(null=True, blank=True)

    @classmethod
    def issue(cls, session_key: str):
        value = f"{secrets.randbelow(1_000_000):06d}"
        digest = hashlib.sha256(value.encode("ascii")).hexdigest()
        obj = cls.objects.create(
            session_key=session_key,
            secret_hash=digest,
            expires_at=timezone.now() + timedelta(minutes=10),
        )
        return obj, value
```

Verification:

```python
import hashlib
from django.utils import timezone

def approve(challenge, submitted: str, max_attempts: int = 5) -> bool:
    if challenge.consumed_at or timezone.now() > challenge.expires_at:
        return False
    if challenge.failed_attempts >= max_attempts:
        return False
    digest = hashlib.sha256(submitted.encode("ascii")).hexdigest()
    if not secrets.compare_digest(digest, challenge.secret_hash):
        challenge.failed_attempts += 1
        challenge.save(update_fields=["failed_attempts"])
        return False
    challenge.consumed_at = timezone.now()
    challenge.save(update_fields=["consumed_at"])
    return True
```

Explanation: `secrets.randbelow` supplies the six-digit value. Only a SHA-256 digest is stored, and `compare_digest` gives constant-time comparison. The expiry is 10 minutes. The consumed timestamp enforces single use. In production, add a salt or keyed digest and bind the approval to a device signature.

Expected output format: `issue` returns a model instance and a six-digit string. `approve` returns a Boolean.

Error handling: reject expired, consumed, or throttled challenges. Do not create unlimited pending challenges for one session. Security considerations: never log the value, keep the push provider payload minimal, and authenticate the app to the verifier with a device key. Limitations: the example omits device key verification and push delivery. Testing should cover expiry, single use, wrong values, and throttle persistence across reissues.

## Operational Controls

Set a cap on pending challenges per account and a cooldown after repeated failures. Require the user to re-enter the password after a cap is reached. Alert on a burst of challenges across many accounts from one source.

Track which device approved each challenge. If a new device appears, require step-up before binding it. Notify the subscriber after a new device is registered.

Provide a clear "This wasn't me" action in the app. It should revoke the session, disable the affected factor, and open an incident. That turns a fatigue attempt into a detection event.

Document provider outages in the availability plan. Offer TOTP or a hardware key as a backup for users who cannot receive push messages.

## Common Mistakes

Approval-only prompts are the biggest mistake. They are no longer acceptable under NIST guidance.

Treating a push token as an authenticator is wrong. The token is an address. Possession of it does not prove control of the device.

Sending the full challenge secret in the notification payload exposes it to the provider and to lock-screen previews. Send a pointer and display the secret only after the app unlocks.

Resetting the failed counter on each new challenge gives attackers unlimited guesses.

Assuming push is phishing resistant leads to policy errors. Use WebAuthn where phishing resistance is required.

## Historical Evolution

Push MFA appeared after smartphones became common. Early systems reused the out-of-band model from SMS: the server sent a number and the user approved on the phone. Vendors marketed the tap as a secure second factor. Attacks followed quickly. Campaigns used automated login attempts to generate prompts until a tired user approved one. Security researchers called the pattern MFA fatigue, and incidents showed that a single accidental tap could grant full access.

Vendors responded with number matching, contextual details such as the login location and application, and limits on repeated prompts. NIST formalised the change in SP 800-63B. The guideline now says the older pattern that asks the claimant to compare secrets and approve on the secondary channel is no longer acceptable. It requires a transfer of the secret between channels so active participation is clear.

The evolution shows a general lesson. Any method that reduces the user's action to a single tap will eventually be attacked through that tap. Security must come from binding the action to the session, not from assuming the user will pay attention.

## STRIDE Threat Analysis

Spoofing threats include prompt flooding, relay proxies, and registration of an attacker-controlled device. Mitigations are number matching, prompt rate limits, strong binding during enrollment, and notification of new devices.

Tampering threats include modification of the push token or the challenge record. An attacker who changes the token receives approvals on their own phone. Protect the registration record with access controls and require step-up for changes.

Repudiation threats arise when a user claims they never approved a request. Log the challenge identifier, device identifier, time, session, and outcome. Do not log the transferred secret.

Information disclosure threats include notification previews on a locked screen and secrets in provider payloads. Keep payloads minimal and require device unlock before displaying the challenge value. NIST states that out-of-band authenticators should not display the secret while locked, but should indicate receipt.

Denial of service threats include exhausting the user's attention or the provider quota. Cap pending challenges and apply a cooldown.

Elevation of privilege threats include using a stolen session to register a new device. Require strong assurance for device binding.

## Worked Scenarios with Synthetic Identities

Scenario one: `barbara.liskov@example.test` receives twenty prompts in two minutes while working. The verifier caps pending challenges at three and starts a cooldown. The attacker cannot continue. The user reports the event through the "not me" action, which revokes sessions and disables the factor.

Scenario two: An attacker runs a phishing proxy against `alan.turing@example.test`. The page shows the number from the real login. The user enters it in the app because the page looks convincing. The login succeeds. This demonstrates why number matching is not phishing resistance and why privileged actions need WebAuthn.

Scenario three: `grace.hopper@example.test` replaces her phone. The old device is revoked, the new device generates a key pair, and the public key is bound after a step-up challenge. A notification is sent to the account email. A later login uses the new device without issue.

## Device Key Architecture and Attestation

A robust push app authenticates to the verifier with a key pair generated on the device. The private key lives in the platform keystore, which may be backed by a secure enclave. The verifier stores only the public key. The approval message is signed, so an attacker who guesses the push token cannot approve a challenge.

Platform attestation can tell the verifier whether the app is genuine and the device is healthy. NIST requires attestations to be signed with a signature providing at least 112 bits of security strength. Federal enterprise verifiers should use attestation where available. Public-facing applications should not require it universally, because many devices cannot provide it.

Device keys make revocation precise. Removing a registered public key invalidates that app instance without affecting other devices. Rotate keys when a device is repaired or the app is reinstalled.

## Transaction Binding and Risk Signals

Number matching binds the user to a login session. It does not bind them to the details of a transaction. A more advanced design shows the operation in the app: the amount, the destination, and the resource. The user approves that specific operation, and the app signs a hash of the details. This moves the design toward transaction signing.

Transaction binding helps against an attacker who controls the browser session. Even if they can trigger a prompt, they cannot change the signed details without invalidating the signature. This is an authorization control built on authentication infrastructure.

Risk signals decide when to require push MFA at all. A familiar device on a corporate network may not need a prompt. A new device in a new region should require one. NIST allows fraud indicators to prompt additional controls but says they do not change the AAL of a transaction and do not substitute for a factor. Store the signal and its evaluation time, and assess the privacy impact.

## User Experience and Accessibility

Push MFA is popular because it is fast. Preserve that advantage while adding security. Show the service name, a short description of the request, and the approximate location. Keep the number matching interface simple. Avoid asking for a long string.

Accessibility matters. Users with motor or visual impairments may struggle with small matching grids. Provide an alternative factor such as TOTP or a hardware key. NIST requires an alternative non-biometric option when biometrics are used, and the same inclusive principle applies here.

Clear error messages help. Tell the user that an unexpected prompt may mean someone has their password and that they should not approve it. Provide one-tap reporting. Support staff must never ask a user to approve a prompt over the phone.

## Common Misconceptions

Some teams believe push is more secure than TOTP because it needs no code entry. The opposite can be true when the prompt is approval-only. TOTP requires the user to read and type a value, which makes blind approval harder.

Others believe number matching stops phishing. It stops blind fatigue attacks but not a live proxy that displays the same number.

Some assume push providers authenticate the user. They deliver messages to a device. The verifier must authenticate the app and the user separately.

Finally, some treat a device registration as permanent. Devices are lost, stolen, and repaired. A lifecycle with revocation and notification is essential.

## Compliance Mapping and Testing Checklist

Push MFA with secret transfer can contribute to AAL2 in combination with a password. It cannot reach AAL3, and it does not satisfy the phishing-resistant option requirement. Organisations that use it should document it as a convenience method and provide WebAuthn or a certificate method for privileged users.

A test plan for a lab deployment should assert the following. A challenge expires after ten minutes. A consumed challenge cannot be approved again. A wrong value increments a counter that survives reissue. The number of pending challenges per account is capped. A new device binding requires step-up and produces a notification. A push payload contains no reusable secret. The app authenticates to the verifier with a device key. No log entry contains the transferred number.

Measure the completion rate and the number of abandoned challenges. A high abandonment rate may mean the transfer step is confusing. Tune the interface, not the security requirement.

## Advanced Threat Modelling and Operational Controls

A push system has a larger attack surface than a code generator because it includes a third-party delivery network and a mobile application. Map the trust boundaries explicitly. The first boundary is between the browser and the verifier. The second is between the verifier and the push provider. The third is between the provider and the registered app. The fourth is inside the phone, between the app and the platform keystore.

Each boundary has a different failure mode. The browser boundary can be attacked by a phishing proxy. The provider boundary can fail through an outage or a misconfigured credential. The app boundary can be attacked by malware with notification access. The keystore boundary is the strongest, because a secure element resists extraction. A design that stores the device key in ordinary app storage loses most of that strength.

NIST treats the push message as an out-of-band channel. It explicitly says the verifier should not store the identifying key itself but should use a verification method such as an approved hash to identify the authenticator. Applied to a push app, this means the server keeps a public key and a device identifier, not a shared secret. The approval message should be signed with the device key so that possession of a push token alone is not enough.

Consider the failure of a push provider. If the provider is unavailable, no challenges arrive and users are locked out. Maintain a second factor path that does not depend on the provider. TOTP works offline and is a sensible backup. Track provider delivery latency and completion rate as operational metrics. A slow provider effectively shortens the ten-minute validity window because the user sees the prompt late.

Consider the failure of the app. A user may uninstall it, lose the phone, or replace the device. The registered device key must be revoked when the app is removed where the platform supports it. Otherwise an old installation on a lost phone could still receive challenges. Provide a self-service device list and a revaction path. Log each change and notify the subscriber.

> [!note]+ Design trade-off
>
> Number matching stops blind approval but adds a step. Measure completion time in a pilot. If users cannot complete the transfer reliably, simplify the interface rather than removing the control.

### Metrics That Matter

Collect the following measurements for a push deployment. Prompt count per account since last success, challenge completion rate, median time from challenge to approval, abandoned challenge rate, failures by reason, and the number of challenges rejected by rate limits. A rising prompt count without successful logins is a strong indicator of a fatigue campaign.

Avoid collecting contents of notification messages. Metadata is sufficient. Keep retention short and document the purpose. NIST requires organisations to assess fraud indicators for efficacy and negative impact, so the measurement plan should include a review of false positives.

### Case Study with Synthetic Identities

A lab service with 300 synthetic accounts starts with approval-only push. During a simulated campaign, an attacker sends ten prompts per account. Twelve percent of the synthetic test users approve one. The team then enables number matching and caps pending challenges at three. The simulated approval rate drops below one percent. The team keeps TOTP as a backup for users who cannot receive push messages. The lesson is that protocol changes and rate limits work together; neither alone is sufficient.

## Comparing Push Variants

| Variant | User action | Fatigue resistance | Phishing resistance | NIST status |
|---|---|---|---|---|
| Approval only | Tap approve | Very low | No | No longer acceptable |
| Number matching with small grid | Select matching number | Moderate | No | Acceptable transfer of secret |
| Code entry into app | Type code shown on site | High | No | Acceptable transfer of secret |
| Transaction detail approval plus matching | Read details and select number | High | No | Acceptable, stronger intent |
| WebAuthn with user verification | Touch or biometric | Very high | Yes | Preferred |

The table shows a progression. Each step raises the cost of an attack without changing the underlying fact that a manually transferred value is not origin bound. Organisations should adopt the strongest practical variant while planning migration to a phishing-resistant method for privileged users.

## Summary

Push MFA delivers an approval request to a registered app. Current NIST guidance requires a transfer of a secret between the browser and the app; approval-only prompts are no longer acceptable. Generate at least six random digits, expire within ten minutes, accept once, throttle failures without resetting on reissue, and cap the number of prompts. Number matching reduces fatigue risk but does not provide phishing resistance. Continue with [[20-MFA-Fatigue]], [[10-Hardware-Security-Keys]], and [[29-MFA-Middleware]].

## References

- [NIST Special Publication 800-63B, Digital Identity Guidelines: Authentication and Authenticator Management](https://pages.nist.gov/800-63-4/sp800-63b.html) — NIST. 2025. Accessed 2026-11-27.
- [NIST Special Publication 800-63-4, Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) — NIST. 2025. Accessed 2026-11-27.
- [OWASP Multifactor Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
- [Django documentation: Models](https://docs.djangoproject.com/en/stable/topics/db/models/) — Django Software Foundation. Accessed 2026-11-27.
- [Apple Developer Documentation: User Notifications](https://developer.apple.com/documentation/usernotifications) — Apple. Accessed 2026-11-27.
- [Firebase Cloud Messaging documentation](https://firebase.google.com/docs/cloud-messaging) — Google. Accessed 2026-11-27.
