---
title: Passkeys
aliases:
  - Passkey Authentication
  - Syncable Passkeys
tags:
  - web-security
  - authentication
  - passkeys
  - fido2
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Passkeys

> [!info]+ Key idea
>
> A passkey is a FIDO2 credential that replaces a password with a public key pair bound to a website. It is discoverable, often synced across a user's devices, and resistant to phishing because the browser only offers it on the site where it was created.

## 1. Fundamentals

### 1.1 Definition

A passkey is a WebAuthn credential that can be used instead of a password. The FIDO Alliance describes passkeys as FIDO2 credentials that are discoverable and can sync between devices. The private key stays in the user's authenticator or sync cloud; the service stores only the public key.

The word discoverable matters. A discoverable credential, also called a resident key, is stored on the authenticator together with information about the relying party. The user does not need to type a username for the site to find the credential. The browser can suggest the right passkey automatically.

### 1.2 Why passkeys are different from passwords

A password is a shared secret. The user knows it, and the server stores a verifier for it. Anyone who learns the password can use it from anywhere. A passkey is not shared. The service stores a public key and sends a random challenge. Only the authenticator holding the private key can sign it. Even if an attacker steals the entire credential database, they cannot log in.

### 1.3 Simple example

A user creates a passkey for a shopping site on a phone. The private key is stored in the phone's secure element and synced to the user's laptop through the platform's encrypted keychain. When the user visits the shopping site on the laptop, the browser finds the matching passkey and asks for a fingerprint. The user authenticates locally, and the site verifies the signature. No password is typed.

### 1.4 Key properties

- Phishing resistant: bound to the relying party identifier and enforced by the browser.
- Reuse impossible: each site gets a different key pair.
- Breach safe: servers store public keys only.
- User friendly: a biometric or device PIN replaces typing.
- Syncable: the credential can follow the user across devices, with trade-offs.

### 1.5 Common misconceptions

A passkey is not a password stored in a manager. A password manager may store passwords, but a passkey is a cryptographic key pair created by an authenticator. A passkey is also not a biometric. The biometric unlocks the local key; it is never sent to the site. Finally, syncing does not mean the key is stored in plain text in the cloud; platform vendors encrypt it.

## 2. Architecture and Technical Internals

### 2.1 The two ceremonies

Passkeys use the WebAuthn registration and authentication ceremonies. During registration, the authenticator creates a key pair and gives the public key to the relying party. During authentication, it signs a challenge. See [[WebAuthn]] for the message structures.

```mermaid
flowchart LR
  A["User Device with Authenticator"] -->|"Creates key pair and returns public key"| B["Relying Party"]
  B -->|"Stores public key and credential id"| C["Credential Database"]
  B -->|"Sends random challenge"| A
  A -->|"Returns signed assertion"| B
  B -->|"Verifies signature"| C
```

The diagram shows why the server never holds a secret. It needs the public key only for verification.

### 2.2 Discoverable credentials

A discoverable credential stores the user handle and relying party information on the authenticator. This allows a "Sign in with a passkey" flow where the user does not type a username. The browser asks the authenticator which credentials it holds for the current relying party. The user selects one and verifies.

Discoverable credentials consume more storage on the authenticator than non-discoverable ones. Roaming security keys have limited space, so older keys may support only a few. Platform authenticators usually have more capacity.

### 2.3 Sync and cross-device use

Passkeys can be synced through a vendor cloud service. The private key is encrypted with keys held by the user's devices. Sync improves usability but adds a new trust component: the sync account. An attacker who takes over the sync account may be able to enroll a new device and obtain the passkeys. Strong protection of the platform account is therefore part of passkey security.

For a device that does not hold the passkey, WebAuthn supports a hybrid flow. The site displays a quick response code. The user's phone scans it, and the two devices communicate over Bluetooth to confirm proximity. The phone's authenticator then signs the challenge. This flow is defined in the WebAuthn and CTAP specifications.

### 2.4 Credential record on the server

```json
{
  "credential_id": "EXAMPLE-CREDENTIAL-IDENTITY",
  "user_handle": "user-456",
  "public_key": "EXAMPLE-COSE-PUBLIC-KEY",
  "transports": ["internal", "hybrid"],
  "backup_eligible": true,
  "backup_status": true
}
```

Explanation: `credential_id` identifies the credential, `user_handle` links it to the account, `public_key` is used for verification, `transports` hints how the browser can reach it, and the backup flags describe whether it is syncable and currently synced. Expected behavior is an assertion that verifies with this key. A common error is to treat backup status as a security signal; it is informational and should not be used to deny login.

### 2.5 User verification

A passkey flow should require user verification. This means the authenticator confirms the user through a biometric or PIN before signing. Without it, anyone with access to the unlocked device could authenticate. Relying parties set the requirement in the WebAuthn options.

## 3. Security Analysis

### 3.1 Phishing resistance

The browser compares the relying party identifier with the origin of the page. If a user visits a fake site, the browser will not use the real site's passkey. Even if the user is tricked into approving something, the signature is bound to the fake relying party and is useless at the real site. This is the central security advantage.

### 3.2 Credential stuffing and reuse

Passkeys are unique per site. There is nothing to reuse, so credential stuffing is impossible. A breach at one service gives no value at another.

### 3.3 Server breach

A database of public keys is not useful for authentication. An attacker who steals it cannot derive private keys. This removes a major class of breach impact associated with password hashes.

### 3.4 Sync account takeover

If an attacker takes over the cloud account that syncs passkeys, they may enroll a device under their control and obtain the credentials. Mitigation includes strong authentication on the platform account, notification on new device enrollment, and a delay before syncing to new devices. Users should understand that their platform account is now part of their security chain.

### 3.5 Recovery risk

A weak recovery path bypasses all passkey protection. Recovery is the most common weak point. See [[Recovery-Mechanisms]]. A good design requires another strong credential or an out-of-band process with human review.

### 3.6 Detection

Log registration, assertion failure, and credential deletion events. Alert on many failed assertions for one credential, new credential registration from an unusual location, and recovery requests that follow failures. Do not log private key material; none should exist on the server.

## 4. Practical Implementation

### 4.1 Server options for registration

```python
def registration_options(user_id, rp_id, challenge):
    return {
        "challenge": challenge,
        "rp": {"name": "Local Demo", "id": rp_id},
        "user": {"id": user_id, "name": "user@example.local"},
        "pubKeyCredParams": [{"type": "public-key", "alg": -7}],
        "authenticatorSelection": {
            "residentKey": "required",
            "userVerification": "required",
        },
    }
```

Explanation: the function builds the options sent to the browser. `residentKey` set to required creates a discoverable credential, which is what makes it a passkey. `userVerification` required enforces a local check. Algorithm `-7` selects ES256. Expected output is a dictionary for the WebAuthn API. A common error is to set `rp.id` to a value that does not match the page origin.

### 4.2 Browser registration

```javascript
async function createPasskey(options) {
  options.challenge = Uint8Array.from(options.challenge, (c) => c.charCodeAt(0));
  options.user.id = Uint8Array.from(options.user.id, (c) => c.charCodeAt(0));
  return await navigator.credentials.create({ publicKey: options });
}
```

Explanation: the function converts base64url strings to byte arrays and calls the WebAuthn API. The expected output is a credential object to send back for validation. A common error is to send the challenge as a string without conversion; the API expects bytes.

### 4.3 Vulnerable and corrected user verification policy

Here is a vulnerable policy.

```python
# Vulnerable: user verification is not required.
options = {"userVerification": "discouraged"}
```

Here is the corrected policy.

```python
# Corrected: user verification is mandatory for a passkey login.
options = {"userVerification": "required", "residentKey": "required"}
```

The vulnerable policy allows a signature from an unlocked device without confirming the user. The corrected policy requires local verification.

### 4.4 Lab verification checklist

1. Confirm a credential is created and a public key is stored.
2. Confirm user verification is required.
3. Confirm the credential is discoverable, allowing login without a username.
4. Confirm an assertion with a used challenge is rejected.
5. Confirm the passkey is not offered on a different origin.
6. Confirm two accounts get different credentials.

## 5. Advanced Practice and Enterprise Considerations

### 5.1 Device-bound versus synced policy

An enterprise can require device-bound credentials by setting backup eligibility constraints in WebAuthn options. This prevents syncing and keeps the private key on one hardware token. It raises assurance but increases recovery burden. Choose based on the sensitivity of the application.

### 5.2 Passkeys in single sign-on

An identity provider can offer passkeys as the primary login method. Applications then receive identity through OpenID Connect. See [[OpenID-Connect]]. The provider owns the phishing-resistant check, and downstream applications inherit it.

### 5.3 Multi-account and shared devices

Discoverable credentials on a shared device may show several accounts. The browser helps the user choose. Applications should support multiple credentials per account and should let users remove lost devices from account settings.

### 5.4 Standards direction

WebAuthn Level 2 is a W3C Recommendation and Level 3 is in development. The FIDO Alliance defines passkey concepts and cross-device flows through CTAP.Readers should verify the latest guidance because sync behavior and transport details evolve. NIST SP 800-63B discusses syncable authenticators in its assurance framework.

## 6. Worked Examples and Deeper Analysis

### 6.1 A full enrollment and login

Ana opens a site on her laptop and chooses Create a passkey. The server sends registration options with a fresh challenge and a relying party identifier of `app.localhost`. The browser asks the platform authenticator to create a discoverable credential with user verification. Ana uses her fingerprint. The authenticator creates a key pair and returns the public key. The server stores it with the credential identifier.

Later Ana returns and clicks Sign in. The server sends a new challenge. The browser finds the discoverable credential for `app.localhost` and asks the authenticator to sign. Ana verifies again. The server checks the origin, challenge, flags, and signature. Ana is logged in without typing anything.

### 6.2 Comparison with passwords and password managers

| Property | Password | Password in manager | Passkey |
|---|---|---|---|
| Shared secret | Yes | Yes | No |
| Unique per site | Often no | Usually yes | Always |
| Phishing resistant | No | Sometimes | Yes |
| Server breach impact | High | High | Low |
| User memory needed | Yes | No | No |

A password manager improves reuse and strength but still sends a shared secret to the site. A passkey changes the protocol.

### 6.3 Case study: sync account takeover

An attacker guesses the password of a user's platform account and enrolls a new device. The passkeys sync to that device. The attacker can now sign in to sites that use those passkeys. The defense is strong authentication on the platform account, alerts on new device enrollment, and a recovery delay. This case shows that passkeys move risk rather than eliminating it.

### 6.4 Case study: weak recovery

A service allows passkey login but lets any user reset it by answering a security question. Attackers use the question to take over accounts. The fix is to require a second strong credential for recovery and to notify the user through a trusted channel. The primary method is only as strong as its recovery path.

### 6.5 Testing passkeys locally

1. Register a discoverable passkey on a site served from `127.0.0.1`.
2. Confirm the server stores a public key and no private key.
3. Sign in without typing a username.
4. Confirm a fresh challenge is required.
5. Confirm an assertion with a reused challenge fails.
6. Confirm the passkey is not offered from a different origin.
7. Register a second passkey and confirm both work.
8. Delete one and confirm it stops working while the other remains.

Record observed behavior only. Mark untested steps clearly.

### 6.6 Common errors

- Treating passkeys as password manager entries. Fix: use WebAuthn.
- Skipping user verification. Fix: require it.
- Allowing a weak recovery path. Fix: strengthen recovery.
- Treating backup status as trust. Fix: use it only for information.
- Reusing a challenge. Fix: generate a new one per ceremony.

## 7. Design Review Checklist

1. Confirm passkeys are created through WebAuthn with discoverable credentials.
2. Confirm user verification is required.
3. Confirm the relying party identifier matches the served origin.
4. Confirm challenges are random and single use.
5. Confirm only public keys are stored.
6. Confirm multiple passkeys per account are supported.
7. Confirm recovery is as strong as login.
8. Confirm sync risk is documented for the platform accounts in use.
9. Confirm logs capture registration and assertion events without secrets.
10. Test negative cases in a local lab.

## 8. Final Notes

Passkeys are the most practical phishing-resistant replacement for passwords today. Their strength comes from public key cryptography and browser-enforced origin binding. Their weakness is the surrounding system: sync accounts, recovery paths, and enrollment. A deployment should focus as much attention on those edges as on the cryptography.

## 9. Extended Discussion

### 9.1 What happens during sync

Syncable passkeys are encrypted before they leave a device. The encryption keys are derived from the user's platform account and stored in the device's secure hardware. When a new device signs in to the platform account, it receives the encrypted blob and decrypts it locally. The service that provides the sync never sees the private key in usable form.

This design has a consequence worth understanding. The security of a synced passkey depends on the platform account. A weak platform password or a phished platform login can put the passkeys within reach of an attacker. Users should enable strong authentication on the platform account. Enterprises should factor this dependency into their risk assessments.

### 9.2 Cross-device authentication in practice

When a user wants to sign in on a device that does not hold the passkey, the site can offer a hybrid flow. The site displays a code. The user scans it with a phone that holds the passkey. The phone and the destination device establish a short-range connection, often through Bluetooth, to prove proximity. The phone's authenticator then signs the challenge and the result is relayed to the site.

The proximity check matters. It prevents a remote attacker who learns the code from completing the login. Users should still verify that the code came from the site they intended to visit.

### 9.3 Interaction with session management

A passkey authenticates a login event; it does not create the application session by itself. After verification, the relying party creates a session using the practices described in [[Session-Fundamentals]] and [[Secure-Cookie-Attributes]]. A strong login followed by a weak session cookie still produces a weak system. Session rotation on login is important, as described in [[Session-Creation-and-Renewal]].

### 9.4 Passkeys and step-up authentication

A site may allow a passkey for normal login but require a fresh verification for a sensitive action, such as changing a recovery method. WebAuthn supports this by letting the relying party request user verification again and by exposing the authentication time. This is a form of step-up authentication. It gives a good balance between friction and assurance.

### 9.5 Measuring passkey adoption

Organizations track several metrics after rollout. The number of users with at least one passkey shows enrollment progress. The share of logins using passkeys shows adoption. The count of recovery events reveals whether users are losing credentials. A high recovery rate suggests a usability problem that needs attention.

### 9.6 Limitations worth stating

Passkeys do not protect against an attacker who has full control of the user's unlocked device. Such an attacker can make the authenticator sign a challenge. They also do not replace authorization checks inside the application. Finally, they depend on browser support and correct relying party configuration. A deployment that ignores these limits may overestimate its security.

### 9.7 A note on terminology

The terms passkey, WebAuthn credential, and FIDO2 credential are related but not identical. WebAuthn is the browser API. FIDO2 is the broader framework that includes WebAuthn and CTAP. A passkey is a particular kind of FIDO2 credential that is discoverable and often syncable. Using the terms precisely helps readers understand which specification applies to a given question.

Before rollout, test the entire lifecycle locally: enrollment, login, second device, revocation, and recovery. A passkey that works once but cannot be recovered will generate support calls and force a return to passwords.

When teaching passkeys, emphasize that the biometric never leaves the device. This single fact clears up most learner confusion about privacy and server breach impact.

## Summary

A passkey is a discoverable FIDO2 credential that replaces a password with a public key pair bound to a website. It resists phishing, credential stuffing, and server breach. Security depends on user verification, fresh challenges, correct relying party configuration, and recovery that does not bypass the strong method.

## References

- [Web Authentication: An API for accessing Public Key Credentials Level 2](https://www.w3.org/TR/webauthn-2/) — W3C, April 2021. Accessed 2026-11-26.
- [FIDO Alliance Passkeys](https://fidoalliance.org/passkeys/) — FIDO Alliance. Accessed 2026-11-26.
- [FIDO2: WebAuthn and CTAP](https://fidoalliance.org/fido2/) — FIDO Alliance. Accessed 2026-11-26.
- [NIST SP 800-63B: Authentication and Authenticator Management](https://pages.nist.gov/800-63-3/sp800-63b.html) — NIST, June 2017. Accessed 2026-11-26.
- [OWASP Multifactor Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
