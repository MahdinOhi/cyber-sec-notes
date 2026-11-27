---
title: Multi-Factor Authentication Fundamentals
module: Identity and Access Management
category: Fundamentals
difficulty: Beginner
tags:
  - mfa
  - authentication
  - factors
  - nist-800-63
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Multi-Factor Authentication Fundamentals

> [!info]+ Key idea
>
> Multi-factor authentication requires a claimant to prove two or more independent authentication factors before a verifier grants access. It reduces the value of a stolen password because the attacker must also possess or control a second factor.

## Introduction

Authentication is the process of establishing that a claimant is the subscriber associated with an account. A password alone proves only that the claimant knows a secret. If an attacker steals that secret through phishing, credential stuffing, or a data breach, the attacker passes the same check as the real subscriber. Multi-factor authentication, often shortened to MFA, addresses this weakness by requiring more than one kind of proof.

NIST Special Publication 800-63-4 defines authentication as the process of determining the validity of one or more authenticators used to claim a digital identity. An authenticator is something the claimant possesses and controls, such as a password, a one-time password generator, or a cryptographic key. The verifier checks those authenticators. A credential service provider, shortened to CSP, issues and manages authenticators and subscriber accounts. In a federated system an identity provider, shortened to IdP, acts as the verifier and asserts the result to a relying party, shortened to RP. These roles matter because MFA must be enforced at the verifier, not merely displayed in a user interface.

MFA grew out of practical necessity. Interactive system passwords appeared in the 1960s. By the 1980s, attackers routinely captured passwords through network sniffing and social engineering, so vendors introduced hardware tokens that displayed a changing code. RFC 2289 standardised a one-time password system based on a hash chain in 1998. RFC 4226 specified the HMAC-based one-time password algorithm, shortened to HOTP, in 2005. RFC 6238 added the time-based variant, shortened to TOTP, in 2011. The FIDO2 and WebAuthn specifications later introduced phishing-resistant public-key authentication. NIST SP 800-63B, part of the 2025 SP 800-63-4 revision, now defines three authentication assurance levels and requires a phishing-resistant option at the middle level.

This note builds the vocabulary and mental model for the whole MFA domain. It explains factors, architecture, flows, assurance levels, threats, and defences. Later notes examine each method and each mechanism in greater depth. Start with [[03-Authentication-Factors]] in the Authentication domain for the general factor model, and read [[02-Factor-Independence]] next in this domain for the rule that makes MFA work.

> [!warning]+ Scope of this domain
>
> All examples in this domain use synthetic identities such as `ada.lovelace@example.test`. The `.test` top-level domain is reserved for documentation. Never use real account data, real phone numbers, or real recovery codes in a lab.

## Terminology and Core Concepts

Precise terms prevent design errors. The following definitions follow NIST SP 800-63B and common industry usage.

- A claimant is the party whose identity is being asserted during an authentication attempt. Before proof, the system does not know whether the claimant is the real subscriber.
- A subscriber is the person or entity that holds an account and has previously been enrolled.
- A subscriber account is the record that binds an identifier to one or more authenticators.
- An authenticator is a factor or mechanism used to prove possession and control. NIST treats a password, a lookup secret, an out-of-band device, an OTP generator, and a cryptographic key as distinct authenticator types.
- A factor is a category of evidence. The three conventional categories are something you know, something you have, and something you are.
- A verifier checks authenticators. The verifier must protect any secret needed to duplicate the authenticator output.
- A primary channel carries the main authentication interaction, usually a browser session over HTTPS.
- A secondary channel, also called an out-of-band channel, carries an authentication secret or approval using a different path, such as a mobile network.
- Enrollment is the process of establishing an account and binding the first authenticator.
- Binding is the process of associating a new authenticator with an existing account. Binding a replacement factor should require strong proof, because an attacker who can bind a factor owns the account.
- Reauthentication is a later authentication event that raises or refreshes an established session.
- Step-up authentication raises the assurance of a session when the user requests a sensitive action.
- Account recovery restores access when all authenticators are lost. Recovery is deliberately harder than authentication because it is the path an attacker will attack.

A secret is any value that must remain unknown to the attacker. MFA systems handle several secret classes: passwords, OTP shared keys, activation secrets used locally to unlock a token, out-of-band authentication secrets, recovery codes, and session secrets. NIST SP 800-63-4 lists all of these explicitly. Each class needs different storage. Passwords and recovery codes are stored as salted hashes. OTP shared keys are stored encrypted with access controls that limit access to the components that need them. Session secrets are random values bound to the session. Confusing these classes causes many real failures, such as storing a TOTP key as a password hash, which makes verification impossible, or storing a recovery code in plaintext, which makes theft trivial.

## The Three Factor Categories

The classic model groups evidence into three categories. MFA requires evidence from at least two different categories. Two passwords from the same category do not count as MFA, because an attacker who learns one password often learns both.

Something you know is a secret held in memory. Passwords, passphrases, personal identification numbers, and lookup secrets belong here. This category is cheap to deploy and easy to reset, but it is vulnerable to phishing, reuse, and guessing. See [[05-Password-Storage-and-Hashing]] for the storage mechanics.

Something you have is a physical or logical possession. Examples include a hardware token, a smartphone with an authenticator application, a smart card, a USB security key, and a registered device that can receive an out-of-band secret. Possession is usually proven by producing a value derived from a secret stored in the device. TOTP and HOTP generators fall into this category.

Something you are is a biometric characteristic, such as a fingerprint, face, iris, or voice pattern. NIST SP 800-63-4 places strict limits on biometrics. A biometric characteristic is not an authenticator by itself. It must be paired with a physical authenticator, and an alternative non-biometric option must always exist. Biometrics are probabilistic, they cannot be rotated when compromised, and many are observable without consent. Read [[12-Biometric-Authentication]] for the full analysis.

A fourth category sometimes appears in policy documents: somewhere you are, meaning location or network context. Location is not an authentication factor under NIST SP 800-63-4. It is a risk indicator that may trigger additional controls. It cannot substitute for a factor, because it does not prove possession or control of a secret.

> [!important]+ Independent factors are the core requirement
>
> Two factors are independent when compromise of one does not reveal the other. A password and a TOTP code stored in the same password manager are not meaningfully independent. [[02-Factor-Independence]] explains the rule in detail.

## Why Single-Factor Authentication Fails

A password verifier accepts the same authenticator output on every login. That property makes passwords replayable. If an attacker records or guesses the output once, the attacker can present it again. NIST calls this lack of replay resistance. Common attacks exploit it in different ways.

Credential stuffing uses username and password pairs leaked from one service against other services. Users reuse passwords, so a breach anywhere becomes a breach everywhere. Password spraying tries a small set of common passwords against many accounts to avoid lockouts. Phishing persuades a user to enter credentials on a fake site that relays them to the attacker. Keylogging and malware capture the password at the endpoint. Offline cracking attacks a stolen hash file. MFA stops most of these attacks at the second factor, because the stolen password alone produces a failed login.

MFA is not a universal shield. Real-time phishing proxies relay both the password and the OTP to the real site. SIM swapping redirects SMS codes to an attacker-controlled device. Push notification fatigue wears down the user until they approve a prompt. Recovery workflows can be abused when an attacker controls a recovery address. These attacks are examined in [[20-MFA-Fatigue]], [[21-SIM-Swapping-and-OTP-Interception]], [[22-Real-Time-Phishing-Proxies]], and [[23-Recovery-Code-Theft]]. The existence of these attacks explains why this domain devotes whole notes to method selection and phishing resistance.

## MFA Architecture

An MFA system has four logical components. Keeping them separate makes security analysis possible.

The enrollment component establishes the subscriber account and binds authenticators. It must run inside a session that is already authenticated at an adequate level, because binding is a privileged operation. The enrollment component also generates or receives shared secrets and displays recovery material once.

The authenticator component lives on the claimant side. It holds a secret or key and produces an authenticator output. Examples include an authenticator application that computes TOTP codes, a hardware security key that signs a challenge, and a phone that receives a one-time secret.

The verifier component receives the primary credentials and the second factor, then duplicates the authenticator computation or checks a signature. For OTP systems the verifier holds the same symmetric key as the authenticator. For public-key systems the verifier holds only a public key, which is a major security advantage.

The policy component decides which factor combination is required for a given action. It consumes the assurance level of the current session, the sensitivity of the requested action, and risk indicators. It calls for step-up authentication when the current assurance is too low. [[03-Step-Up-and-Adaptive-Authentication]] and [[29-MFA-Middleware]] develop this part.

```mermaid
flowchart TD
  U["Claimant with browser"] --> P["Primary channel login form"]
  P --> V["Verifier checks password"]
  V --> F["Second factor challenge issued"]
  A["Authenticator device"] --> O["Authenticator output produced"]
  O --> P
  F --> C["Policy component evaluates required level"]
  C --> S["Session issued at achieved assurance level"]
  V --> E["Enrollment component binds factors"]
  E --> D["Encrypted secret store"]
  C --> D
```

The diagram shows two paths into the verifier. The enrollment component writes secrets into a protected store. The login path reads the minimum necessary material to verify an authenticator output. The policy component then creates a session tagged with the assurance level actually achieved. Tagging the session matters: an application cannot enforce step-up later if it does not know how the session was authenticated.

## MFA Enrollment Flow

Enrollment is the most sensitive workflow in an MFA deployment. An attacker who tricks the system into binding a new factor effectively takes over the account. The flow below follows the post-enrollment binding requirements in NIST SP 800-63B.

```mermaid
flowchart TD
  S["Subscriber signs in with existing credentials"] --> A["Verifier checks current assurance level"]
  A --> B["Enrollment page opened over authenticated protected channel"]
  B --> C["Verifier generates random shared key"]
  C --> D["Key shown as QR code plus manual entry format"]
  D --> E["Authenticator application computes first code"]
  E --> F["Subscriber submits code to prove possession"]
  F --> G["Verifier stores key encrypted at rest"]
  G --> H["Recovery codes generated, hashed, shown once"]
  H --> I["Binding event logged and notification sent"]
  I --> J["Factor marked active on subscriber account"]
```

Several details deserve emphasis. The verifier generates the key with an approved random bit generator, not from a name, a timestamp, or a password. The key travels over an authenticated protected channel, which in practice means HTTPS with server authentication. The subscriber proves possession by returning a correct code before the factor becomes active. This step catches typos and broken authenticator applications. The raw key is encrypted at rest, and access is restricted. Recovery codes are hashed, never stored in readable form. The system shows them once, then discards the plaintext. A notification tells the subscriber that a new factor was bound, so a victim of account takeover has a chance to react. [[25-TOTP-Enrollment-Flow]] and [[19-Secret-Provisioning-and-Storage]] implement these requirements in code.

## Authentication Flow with a Second Factor

The ordinary login flow is simpler than enrollment but still has important ordering rules. The verifier must complete primary authentication before it reveals any information about the second factor. Otherwise an attacker can enumerate accounts by probing which users have MFA enabled.

```mermaid
sequenceDiagram
  participant U as Claimant
  participant W as Web application
  participant V as Verifier
  participant T as Authenticator app
  U->>W: Submit username and password
  W->>V: Check stored password verifier
  V-->>W: Primary factor accepted
  W->>U: Request TOTP code
  U->>T: Open application and read code
  T-->>U: Six digit code
  U->>W: Submit code
  W->>V: Recompute expected codes for current time window
  V-->>W: Code accepted and consumed
  W-->>U: Session cookie issued with assurance level recorded
```

The verifier recomputes expected codes for the current time step and neighbouring steps to allow small clock drift. It accepts a code only once within its validity period. Consuming the code is what provides replay resistance. If the verifier accepts the same code twice, an attacker who observes a code can reuse it. [[18-OTP-Replay-Prevention]] explains the storage pattern that enforces single use.

## Assurance Levels and Standards Alignment

NIST SP 800-63B defines three authentication assurance levels, shortened to AAL. An AAL describes the strength of an authentication transaction, not a product certification.

| Requirement | AAL1 | AAL2 | AAL3 |
|---|---|---|---|
| Factor count | One or more | Two distinct factors | Two distinct factors |
| Replay resistance | Not required | Required | Required |
| Phishing resistance | Not required | Option must be available | Required |
| Authentication intent | Not required | Recommended | Required |
| Key exportability | Permitted | Permitted | Prohibited |
| Suggested overall timeout | 30 days | 24 hours | 12 hours |
| Suggested inactivity timeout | Not required | 1 hour | 15 minutes |

AAL1 provides basic confidence that the claimant controls an authenticator. Single-factor authentication is allowed, though verifiers should offer MFA options. AAL2 provides high confidence and requires two distinct factors. At least one authenticator must be replay resistant, and the verifier must offer a phishing-resistant option. AAL3 provides very high confidence. It requires public-key cryptography, a non-exportable key, phishing resistance, replay resistance, and authentication intent. Syncable authenticators, which export keys to a cloud sync fabric, cannot be used at AAL3 because the key is exportable. Read [[04-Authentication-Assurance-Levels]] for the complete treatment.

Federal agencies that make personal information available online must select at least AAL2. This rule alone drives much of the modern move toward MFA in public services.

## Threat Model and Security Analysis

A useful threat model starts with assets. The assets in an MFA system are the password verifier file, the OTP shared keys, recovery codes, the session tokens, the enrollment state, and the audit log. An attacker who reads the OTP shared keys can generate valid codes forever. An attacker who reads hashed recovery codes must still crack them, but weak code formats make cracking easy.

Trust boundaries exist between the claimant's browser and the verifier, between the verifier and the secret store, between the verifier and any identity provider, and between the verifier and the notification service. Every boundary needs an authenticated protected channel or an equivalent control.

The following table uses the STRIDE categories to organise common threats. STRIDE stands for Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, and Elevation of privilege.

| STRIDE category | Example threat | Primary mitigation |
|---|---|---|
| Spoofing | Attacker replays a stolen password | Require an independent second factor |
| Spoofing | Attacker relays an OTP through a phishing proxy | Use a phishing-resistant method |
| Tampering | Attacker binds a new factor to a stolen session | Require strong assurance for binding |
| Repudiation | User denies approving a push request | Log factor events with time and context |
| Information disclosure | Backup contains plaintext OTP keys | Encrypt secrets with a managed key |
| Denial of service | Attacker floods push prompts to exhaust the user | Rate limit prompts and detect anomalies |
| Elevation of privilege | Attacker uses a recovery code to bypass MFA | Throttle recovery and notify the subscriber |

Phishing resistance deserves special attention. NIST defines it as the ability of a protocol to prevent disclosure of authentication secrets and valid authenticator outputs to an impostor verifier, without relying on the vigilance of the claimant. Authenticators that require manual entry of an output, including OTP and out-of-band authenticators, are explicitly not phishing-resistant. The reason is that manual entry does not bind the code to the specific session, so an impostor can relay it. WebAuthn achieves phishing resistance through verifier name binding: the credential is scoped to the authenticated domain, and the browser refuses to use it on a different origin. Client-authenticated TLS achieves it through channel binding. [[05-Phishing-Resistance]] and [[10-Hardware-Security-Keys]] explain both mechanisms.

> [!note]+ Residual risk
>
> MFA raises the cost of attack; it does not remove risk. An attacker who controls the endpoint after authentication can act within the legitimate session. Session protection and authorization checks remain necessary. See [[31-Authorization-Audit-Logging]] in the Authorization domain.

## Practical Illustration with Maintained Libraries

A production MFA implementation must not implement cryptography by hand. Use a maintained library for code generation, a maintained cryptographic library for encryption at rest, and a maintained password hashing function for recovery codes. The example below uses `pyotp` for TOTP, `cryptography` for Fernet encryption, and `argon2-cffi` for recovery code hashing. It is illustrative and `NOT_TESTED` in this environment.

Purpose: demonstrate the shape of a safe secret store and verification call for a synthetic user.

Prerequisites: Python 3.11 or newer, an isolated virtual environment, and a lab-only key source. Dependencies: `pyotp`, `cryptography`, and `argon2-cffi`.

Installation:

```bash
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install pyotp cryptography argon2-cffi
```

The code below keeps the OTP key encrypted at rest. In a real deployment the Fernet key comes from a managed secret store or key management service, never from a source file. The environment variable is used here only to keep the demonstration self-contained.

```python
import os
import secrets
from argon2 import PasswordHasher
from cryptography.fernet import Fernet
import pyotp

# Synthetic identity only. No real personal data appears here.
USER_ID = "ada.lovelace@example.test"

# Prerequisite: export MFA_KEY from a managed secret store in a real deployment.
fernet_key = os.environ["MFA_KEY"]
cipher = Fernet(fernet_key.encode("ascii"))
hasher = PasswordHasher()

# Enrollment: generate 160 bits of key material, store only ciphertext.
raw_key = secrets.token_bytes(20)
base32_key = pyotp.random_base32(length=32)
encrypted_key = cipher.encrypt(base32_key.encode("ascii"))
# Persist encrypted_key, not base32_key, in the account record.

# Provisioning URI for an authenticator application.
provisioning_uri = pyotp.TOTP(base32_key).provisioning_uri(
    name=USER_ID, issuer_name="Lab IAM"
)

# Verification: decrypt in memory, recompute, then compare in constant time.
def verify_code(encrypted: bytes, submitted: str) -> bool:
    key = cipher.decrypt(encrypted).decode("ascii")
    totp = pyotp.TOTP(key)
    return totp.verify(submitted, valid_window=1)

# Recovery codes: show the plaintext once, store only Argon2id hashes.
recovery_code = secrets.token_urlsafe(18)
recovery_hash = hasher.hash(recovery_code)
# Show recovery_code to the user once; store recovery_hash only.
```

Explanation of key lines: `pyotp.random_base32(length=32)` produces 160 bits of key material in Base32 form, which meets the 112-bit minimum strength recommended by NIST SP 800-131A. `Fernet.encrypt` produces authenticated ciphertext, so an attacker who alters the stored blob cannot produce a valid decryption. `valid_window=1` tells `pyotp` to check one time step on each side of the current step, which handles modest clock drift. `secrets.token_urlsafe(18)` produces at least 64 bits of randomness, which matches the NIST requirement for saved recovery codes. `PasswordHasher.hash` stores an Argon2id verifier, so a database leak does not expose usable codes.

Expected output format: the provisioning URI is a string beginning with `otpauth://totp/` and containing `secret` and `issuer` query parameters. The verification function returns a Boolean. The recovery hash is a string beginning with `$argon2id$`.

Error handling: a missing `MFA_KEY` raises `KeyError`; handle it by failing closed at startup. An invalid Fernet token raises `InvalidToken`, which should trigger a security alert because it indicates tampering or key rotation. A wrong code returns `False` and must increment a throttling counter.

Security considerations: the plaintext key exists briefly in process memory. Limit the number of processes that can decrypt keys, restrict the secret store with access controls, and rotate the encryption key with a documented re-encryption procedure. Never log the provisioning URI.

Limitations: this snippet does not show replay prevention, throttling, or secure recovery code display. Those are implemented in [[18-OTP-Replay-Prevention]], [[27-TOTP-Verification]], and [[28-Recovery-Codes]]. Testing should assert that a code generated for the current time step verifies once, that a code outside the window fails, and that the stored record contains no plaintext key or code.

## Common Mistakes and Misconceptions

Treating two passwords as MFA is the most common conceptual error. Both are the same factor category, so a single phishing attack captures both.

Assuming that any second step is MFA is the second common error. A second prompt that asks for the same password, or a security question whose answer is public, adds friction without adding assurance.

Confusing identification with authentication causes subtle bugs. Asking for a username identifies an account. It does not prove that the claimant controls it. Disclosing whether MFA is enabled before password verification enables account enumeration.

Assuming that SMS codes are secure because they arrive on a phone is wrong. The phone is a delivery endpoint, not a cryptographic authenticator. NIST classifies use of the public switched telephone network for out-of-band authentication as restricted and requires an alternative authenticator. [[06-SMS-and-Email-OTP]] explains the risks.

Assuming that a recovered account is fully trusted is dangerous. Recovery is often the weakest path. NIST requires notification after any account recovery event, and recovery at AAL2 requires two different recovery methods or a recovery code plus a bound single-factor authenticator.

## Operational and Large-Scale Considerations

At scale, MFA operations become a data management problem. Each subscriber may hold several authenticators, each with a state such as pending, active, suspended, or revoked. The system must handle device replacement, lost keys, key rotation, and logging without exposing secrets. [[31-MFA-Status-Management]] describes a status model.

Logging must capture factor type, event type, time, source address, and outcome, but never the code or the secret. Logs are a common leak path for OTP values. Audit events support both incident response and user redress. [[29-Identity-Audit-Trails]] in the IAM Fundamentals domain covers the general pattern.

Availability matters too. If a push service fails, users may be locked out. A design that supports at least two factor options avoids a single point of failure. NIST requires alternatives for restricted authenticators and recommends them for usability.

Risk indicators such as impossible travel, unfamiliar device, or an IP address in a cloud provider range may trigger step-up authentication. They must never replace a factor. NIST states explicitly that fraud indicators do not change the AAL of a transaction.

## Summary

MFA requires two independent factors from different categories. The verifier, not the interface, enforces the requirement. Enrollment and binding are privileged operations that need strong protection. Assurance levels express how much confidence an authentication transaction provides. NIST SP 800-63-4 requires replay resistance at AAL2 and phishing resistance at AAL3, with a phishing-resistant option available at AAL2. OTP methods are convenient but not phishing-resistant because the user manually transfers the output. Public-key methods such as WebAuthn bind the credential to a verifier name and stop relay attacks. Secrets need different storage by class: hashed passwords and recovery codes, encrypted OTP keys, protected session secrets. Continue with [[02-Factor-Independence]], then [[07-TOTP]] and [[14-HMAC-and-Shared-Secrets]] for the mechanism.

## References

- [NIST Special Publication 800-63B, Digital Identity Guidelines: Authentication and Authenticator Management](https://pages.nist.gov/800-63-4/sp800-63b.html) — NIST. 2025. Accessed 2026-11-27.
- [NIST Special Publication 800-63-4, Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) — NIST. 2025. Accessed 2026-11-27.
- [RFC 4226: HOTP: An HMAC-Based One-Time Password Algorithm](https://www.rfc-editor.org/rfc/rfc4226) — IETF. Accessed 2026-11-27.
- [RFC 6238: TOTP: Time-Based One-Time Password Algorithm](https://www.rfc-editor.org/rfc/rfc6238) — IETF. Accessed 2026-11-27.
- [WebAuthn Level 3](https://www.w3.org/TR/webauthn-3/) — W3C. 25 August 2026. Accessed 2026-11-27.
- [OWASP Multifactor Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
- [pyotp documentation](https://pyauth.github.io/pyotp/) — PyOTP contributors. Accessed 2026-11-27.
- [Fernet specification for the cryptography library](https://cryptography.io/en/latest/fernet/) — cryptography contributors. Accessed 2026-11-27.
