---
title: Multi-Factor Authentication
aliases:
  - MFA
  - Two-Factor Authentication
tags:
  - linux
  - passwords
  - defense
  - identity
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Multi-Factor Authentication

> [!info]+ Key idea
>
> Multi-factor authentication requires evidence from more than one category, such as a password plus a cryptographic key held by the user. It limits the damage of a stolen or guessed password because the attacker lacks the second factor.

> [!note+] Related topics
>
> [[Password-Authentication]] covers the first factor, and [[Credential-Stuffing]] and [[Password-Spraying]] describe attacks that MFA blocks. The cryptographic background for public-key authenticators is in `04-Cryptography/Asymmetric-Cryptography/`.

## Introduction

A password is a single shared secret. If it is guessed, phished, reused, or stolen, the attacker has everything needed to authenticate. Multi-factor authentication, abbreviated MFA, adds another category of evidence so that possession of one secret is insufficient.

The categories are something you know, something you have, and something you are. A password plus a one-time code from an authenticator app uses two categories. Two passwords, even if different, use only one category and are therefore not multi-factor in the technical sense.

MFA is widely regarded as the single most effective control against password-based attacks. Security services report that the vast majority of automated account takeover attempts fail when a second factor is required. The strength varies enormously by implementation: a hardware security key that checks the site's origin is much stronger than a code sent by SMS.

The technology has evolved from hardware tokens sold by vendors in the 1990s, through one-time password standards, to today's passkeys based on WebAuthn and FIDO2. The trend is toward phishing-resistant methods that bind authentication to the legitimate service rather than asking the user to copy a code.

## Factors and authenticator types

Something you know includes passwords, passphrases, and PINs. It is cheap and universal but susceptible to guessing and phishing.

Something you have includes hardware tokens, smart cards, phones with authenticator apps, and key files. Possession is proven by generating a code, signing a challenge, or presenting the device.

Something you are includes fingerprints, face recognition, and other biometrics. Biometrics are convenient but cannot be changed when compromised, so they are normally combined with a device that holds a private key.

Common implementations:

SMS codes are easy to deploy but vulnerable to SIM swapping, interception, and phishing. They are now considered a weak factor.

Time-based one-time passwords, abbreviated TOTP, use a shared secret and the current time to produce a six-digit code that changes every 30 seconds. The standard is RFC 6238. They work offline and are much better than SMS, but a user can still be tricked into entering a code on a fake site.

HMAC-based one-time passwords, or HOTP, use a counter instead of time, standardised in RFC 4226. They are less common in consumer services.

Push notifications ask the user to approve a login on a registered device. They are convenient and resist simple phishing because the prompt shows the login context, but users can be worn down by repeated prompts, a technique known as MFA fatigue.

Hardware security keys implement the FIDO2 and WebAuthn standards. They hold a private key that never leaves the device and sign a challenge that includes the service's origin. A fake site cannot obtain a usable signature, which makes them phishing-resistant.

Passkeys extend the same model to software-backed authenticators synced across devices, so users do not need to carry a separate key. They are increasingly supported by major platforms.

## How TOTP works

TOTP derives a code from a shared secret and the current time step:

$$
\text{code} = \text{truncate}(\text{HMAC-SHA1}(secret, \lfloor t / 30 \rfloor))
$$

The secret is generated when the user enrols and is stored by both the service and the authenticator app. The time step is usually 30 seconds. The result is reduced to six digits. The service computes the expected code for the current step and nearby steps to tolerate small clock differences.

Enrolment typically shows a QR code containing the secret. The user scans it, and both sides derive the same sequence. Backup codes are generated at the same time so that the user can recover if the device is lost.

The security of TOTP depends on the secrecy of the shared key and the difficulty of guessing the code. Six digits give roughly twenty bits of entropy per code, which is enough when the number of attempts is limited. A service that does not rate-limit code entry undermines the factor entirely.

## How WebAuthn works

WebAuthn replaces the shared secret with a key pair. At registration, the authenticator creates a key pair scoped to the service's origin and sends the public key to the service. The private key stays in the authenticator. At login, the service sends a random challenge. The authenticator verifies that the origin matches the registered service and signs the challenge. The service verifies the signature with the stored public key.

The following diagram shows the registration and login flows.

```mermaid
sequenceDiagram
    participant U as "User"
    participant B as "Browser"
    participant S as "Service"
    participant A as "Authenticator"
    U->>S: "Request registration"
    S-->>B: "Send challenge and origin"
    B->>A: "Ask authenticator to create key"
    A->>A: "Generate key pair bound to origin"
    A-->>S: "Return public key and attestation"
    S->>S: "Store public key"
    U->>S: "Request login"
    S-->>B: "Send new challenge"
    B->>A: "Ask authenticator to sign"
    A->>A: "Check origin then sign challenge"
    A-->>S: "Return signature"
    S->>S: "Verify with stored public key"
```

Because the signature is bound to the origin, a phishing site cannot reuse it. Because the private key never leaves the authenticator, a database breach yields only public keys. This is why WebAuthn is described as phishing-resistant.

## Practical lab work

A safe lab uses a dummy account on a local service and a locally generated TOTP secret. The following Python example generates a secret and several codes with the maintained `pyotp` library. It prints dummy values only; it does not connect to any service.

```bash
python3 -m venv ~/mfa-lab-venv
source ~/mfa-lab-venv/bin/activate
python -m pip install pyotp
```

```python
import pyotp

secret = pyotp.random_base32()
totp = pyotp.TOTP(secret)
print("dummy secret:", secret)
print("current dummy code:", totp.now())
print("provisioning URI:", totp.provisioning_uri("labuser", issuer="LabApp"))
```

The secret and codes change on every run, so no fixed values are printed here. The provisioning URI can be turned into a QR code for an authenticator app in the lab. Store the secret only in the lab and delete it afterwards.

Verifying a code:

```python
import pyotp

secret = "JBSWY3DPEHPK3PXP"
totp = pyotp.TOTP(secret)
candidate = input("enter the current dummy code: ")
print("valid" if totp.verify(candidate, valid_window=1) else "invalid")
```

The fixed secret above is a standard test value from the RFC examples, not a real credential. `valid_window=1` accepts codes from adjacent time steps to tolerate clock skew. In production, every verification must also be rate-limited so that an attacker cannot brute-force the six digits.

On Linux, PAM can add a TOTP factor to local logins through modules such as `pam_oath` or `pam_google_authenticator`. The exact package and configuration differ by distribution. A typical line in a service's PAM file looks like:

```text
auth required pam_oath.so usersfile=/etc/liboath/users.oath window=5
```

Test only with a dummy account and keep a root session open. A broken PAM stack can block all logins. Backup codes or a break-glass account are essential when enabling MFA on a system you administer.

## Security analysis

### Threats addressed

Stolen passwords become insufficient. Credential stuffing and spraying fail at the second factor. Phishing with a password alone fails. Database theft of verifiers does not directly yield a usable second factor when WebAuthn is used.

### Threats not addressed

Session theft after a successful login can bypass MFA, so session cookies must be protected. Malware on the endpoint can capture both factors. SIM swap affects SMS. MFA fatigue can trick users into approving a prompt. Recovery processes are often the weakest link: an attacker who can reset MFA through a helpdesk has bypassed it.

### Detection

Monitor failed second-factor attempts, new device registrations, changes to recovery methods, and a burst of push prompts. Alert on a successful login from a new device followed immediately by a recovery-setting change. Track the proportion of privileged accounts with phishing-resistant MFA.

### Prevention and mitigation

Prefer WebAuthn or passkeys over codes. Rate-limit code entry. Hide whether the first or second factor failed. Require re-authentication before changing recovery settings. Provide backup codes and document their storage. Train users to reject unexpected prompts and report them.

## Advanced topics

### Phishing-resistant authentication

The defining property is that the authenticator checks the service's origin before signing. A user on a fake site cannot be tricked into producing a valid credential for the real site. Passkeys and hardware keys have this property; codes typed by the user do not. Organisations with high-value targets should prioritise phishing-resistant methods.

### Recovery design

Recovery is a second authentication system and must be designed with the same care as login. Options include printed backup codes stored offline, a second registered device, and an assisted process with identity verification. Each has trade-offs; a helpdesk process that accepts a phone call alone is a serious weakness.

### Step-up authentication

Not every action needs the same assurance. A service can accept a password for reading low-value data but require a fresh second factor before changing payment details or exporting data. This is called step-up authentication and improves usability while protecting sensitive actions.

### Regulatory context

Frameworks such as NIST SP 800-63B define assurance levels and describe which authenticator types satisfy them. Some regulated industries require multi-factor authentication for remote access and privileged operations. Document the chosen methods and their recovery processes so that compliance can be demonstrated.

## Choosing an authenticator for a given risk level

Not all accounts need the same authenticator. A risk-based approach matches the strength of the factor to the value of the account.

For low-value consumer accounts, TOTP in an authenticator app is a reasonable baseline. It is free, works offline, and is far better than SMS. The user must protect the secret and keep backup codes safe.

For accounts with access to money or sensitive data, phishing-resistant authenticators are worth the extra effort. A hardware key or a passkey bound to the service origin cannot be reused on a fake site. This matters because targeted phishing is the most likely attack against such accounts.

For privileged administrative access, require a phishing-resistant factor and a separate administrative identity. The admin account should not share a second factor with a personal account, and its recovery process should involve a documented, audited procedure.

For shared service accounts, prefer machine credentials such as short-lived certificates or API keys over any human second factor. Shared authenticators remove individual accountability and are difficult to rotate when someone leaves.

## Enrolment and recovery as attack surfaces

Enrolment is the moment a new second factor is registered. If an attacker can reach that endpoint with only a password, they can register their own authenticator and lock out the legitimate user. Re-enrolment must therefore require a strong check: an existing factor, an administrative approval, or an out-of-band verification.

Recovery is the same problem from the other direction. A helpdesk that resets MFA after a simple phone call has effectively removed MFA. Recovery should require multiple signals, produce an audit record, and notify the user through a channel they control. Backup codes are useful because they are offline and do not depend on a phone, but they must be stored like other secrets.

Device loss is the common legitimate reason for recovery. A user with two registered devices can lose one without losing access, so encouraging a second device reduces helpdesk load and the pressure to weaken the process.

## Operational metrics and testing

Track the percentage of accounts with at least one second factor, and separately the percentage with a phishing-resistant one. The first number shows coverage; the second shows quality. A service can report high MFA adoption while most users rely on SMS.

Track failed second-factor attempts. A spike may indicate a guessing campaign against codes or a user with a broken authenticator. Track new device registrations and recovery events as security-relevant actions requiring review.

Test the recovery process periodically with a dummy account. Confirm that a reset requires the intended checks, that notifications are sent, and that the audit log records the event. A recovery procedure that has never been tested is likely to have gaps.

## Common misconceptions

Two passwords are not two factors. They are two instances of the same factor category, so a phishing page can capture both at once.

SMS is better than nothing but is no longer considered strong. SIM swapping and interception are realistic attacks, and a code typed into a fake site can be relayed in real time.

Biometrics are not a secret. A fingerprint is a username-like identifier that the device checks locally; the security comes from the private key released after a successful match. This is why biometric MFA is strong on a secure device but not when the biometric template is copied.

MFA does not protect an already-stolen session. Session tokens must be protected with secure cookies, short lifetimes, and re-authentication for sensitive actions.

## Cost and usability trade-offs

Hardware keys have an upfront cost and require distribution, which is why organisations often start with authenticator apps. The additional protection is worth it for administrative and high-value accounts even if it is not economical for every user. Passkeys reduce the distribution problem because they can be synced through a platform account, though that moves trust to the platform's sync mechanism.

Usability determines whether a control is actually followed. A factor that users find confusing will be worked around, and a recovery process that is too painful will generate helpdesk pressure to weaken it. Pilot the chosen authenticator with a small group, measure support requests, and adjust before a wide rollout. Record the decisions so that a future reviewer understands why one method was chosen over another.

## Summary

Multi-factor authentication combines evidence from different categories so that a stolen password alone is insufficient. TOTP and SMS are common but weaker; WebAuthn and passkeys are phishing-resistant because the authenticator binds the credential to the service origin. Protect code entry with rate limits, guard recovery processes, and prefer hardware-backed or synced passkeys for high-value accounts. Test only with dummy accounts and locally generated secrets.

## Related notes

- [[Password-Authentication]]
- [[Credential-Stuffing]]
- [[Password-Spraying]]
- [[Secure-Credential-Storage]]

## References

- [NIST SP 800-63B: Digital Identity Guidelines](https://pages.nist.gov/800-63-3/sp800-63b.html) — NIST, June 2017, with later updates. Accessed 2026-11-25.
- [RFC 6238: TOTP: Time-Based One-Time Password Algorithm](https://www.rfc-editor.org/rfc/rfc6238) — S. Jansma and M. Miller, IETF, May 2011. Accessed 2026-11-25.
- [RFC 4226: HOTP: An HMAC-Based One-Time Password Algorithm](https://www.rfc-editor.org/rfc/rfc4226) — D. M'Raihi et al., IETF, December 2005. Accessed 2026-11-25.
- [WebAuthn Level 2](https://www.w3.org/TR/webauthn-2/) — W3C, 2021. Accessed 2026-11-25.
- [FIDO2: WebAuthn and CTAP specifications](https://fidoalliance.org/fido2/) — FIDO Alliance, current. Accessed 2026-11-25.
- [CISA guidance on multi-factor authentication](https://www.cisa.gov/MFA) — CISA, current. Accessed 2026-11-25.
- [pyotp documentation](https://pyauth.github.io/pyotp/) — PyOTP contributors, current. Accessed 2026-11-25.
