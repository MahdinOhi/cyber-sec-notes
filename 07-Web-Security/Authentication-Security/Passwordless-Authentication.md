---
title: Passwordless Authentication
aliases:
  - Passwordless Login
  - Passwordless Sign In
tags:
  - web-security
  - authentication
  - passwordless
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Passwordless Authentication

> [!info]+ Key idea
>
> Passwordless authentication removes the shared secret from login and replaces it with a proof the user holds, such as a passkey or a hardware key. This eliminates password reuse and phishing of passwords, but it moves the security burden to authenticator protection and account recovery.

## 1. Fundamentals

### 1.1 What passwordless means

Passwordless authentication is a login method that does not require the user to type a reusable password. Instead, the user proves possession of a credential through another mechanism. Common examples include a passkey stored on a device, a physical security key, a magic link sent to email, or a one-time code sent by message.

The term is broad. Some passwordless methods are phishing resistant, and some are not. A magic link sent to email removes the password but still depends on control of an email account. A passkey bound to a website origin resists phishing because the browser will not offer it on a fake site. A careful reader must ask which method is meant before saying that a system is passwordless.

### 1.2 Why passwords failed

Passwords have several structural weaknesses.

- Reuse: a user who uses the same password on many sites exposes all of them when one site leaks.
- Guessing: many passwords are short or predictable enough for offline or online guessing.
- Theft: passwords can be phished, keylogged, or stolen from server databases.
- Management burden: users forget passwords, and support teams spend resources resetting them.
- No proof of origin: a password typed into a fake site works just as well as one typed into the real site.

Credential stuffing attacks exploit reuse at scale. See [[Brute-Force-Protection-Testing]] and `Common-Vulnerabilities/Credential-Stuffing.md` in this vault. Passwordless methods address the root cause by removing the reusable secret.

### 1.3 A short history

Passwordless ideas have existed for decades. Hardware security keys based on FIDO Universal Second Factor (U2F) appeared in the 2010s. FIDO2 combined the Web Authentication browser standard (WebAuthn) with the Client to Authenticator Protocol (CTAP) and was published as a complete framework. WebAuthn Level 1 became a W3C Recommendation in 2019, and Level 2 followed in 2021. The term passkey was popularized when major platforms began syncing FIDO credentials across a user's devices.

### 1.4 Simple example

A user registers a passkey with a web application. The application stores a public key. On later logins, the application sends a random challenge. The user's device signs the challenge with the private key after confirming the user's presence through a fingerprint or device PIN. The application verifies the signature with the stored public key. No password is transmitted, and no secret is stored on the server.

### 1.5 Categories of passwordless methods

| Method | What the user has | Phishing resistant | Notes |
|---|---|---|---|
| Passkeys and WebAuthn | Private key in device or sync cloud | Yes | Bound to site origin |
| Hardware security key | Private key on physical key | Yes | Strongest form factor |
| Magic link | Control of an email inbox | No | Depends on email security |
| SMS or email one-time code | Control of a phone or inbox | No | Vulnerable to interception and phishing |
| Biometric without local key match | A biometric template on server | No | Biometrics are not secrets |

## 2. Architecture and Technical Internals

### 2.1 The registration and login ceremonies

WebAuthn defines two ceremonies. During registration, the authenticator creates a new key pair and returns the public key to the relying party. During authentication, the authenticator signs a challenge with the private key. The relying party verifies the signature.

```mermaid
flowchart LR
  U["User"] --> RP["Relying Party Web Application"]
  RP --> B["Browser WebAuthn API"]
  B --> A["Authenticator Platform or Roaming"]
  A --> B
  B --> RP
  RP --> DB["Credential Database with Public Keys"]
```

The browser is a critical participant. It checks that the requesting site's origin matches the relying party identifier recorded with the credential. This origin check is what makes phishing resistance possible. See [[Origin-Binding-and-Phishing-Resistance]].

### 2.2 Registration steps

1. The relying party generates a random challenge and sends it with a relying party identifier and user information.
2. The browser calls the authenticator to create a credential.
3. The authenticator generates a key pair and stores the private key. It may require user verification through a biometric or PIN.
4. The authenticator returns a public key and an attestation object.
5. The browser adds client data containing the origin and challenge.
6. The relying party validates the response and stores the public key and credential identifier.

### 2.3 Authentication steps

1. The relying party generates a fresh random challenge.
2. The browser asks the authenticator to sign it with the credential for that relying party.
3. The authenticator requires user presence and often user verification.
4. The authenticator returns an assertion containing a signature.
5. The relying party verifies the signature with the stored public key and checks the challenge, origin, and flags.

### 2.4 What the server stores

A passwordless server stores public keys rather than password hashes. This is a major security improvement because a database breach does not reveal anything that can be used to log in. The following JSON illustrates a credential record.

```json
{
  "credential_id": "EXAMPLE-CREDENTIAL-ID",
  "user_handle": "user-123",
  "public_key": "EXAMPLE-PUBLIC-KEY-COSE",
  "sign_count": 0,
  "rp_id": "app.localhost",
  "created": "2026-11-26"
}
```

Explanation: `credential_id` identifies the credential, `user_handle` links it to an account, `public_key` is used for verification, `sign_count` helps detect cloned authenticators, and `rp_id` binds it to a site. Expected behavior is that a login assertion verifies with this public key. A common error is to store a private key on the server, which defeats the design.

### 2.5 User verification and presence

User presence means the user touched or otherwise confirmed the authenticator. User verification means the authenticator confirmed the user's identity through a PIN or biometric. These are different assurance levels. A relying party can require either. For higher assurance, require user verification.

## 3. Security Analysis

### 3.1 Phishing resistance

A passkey is bound to a relying party identifier. The browser only offers it when the page origin matches. A fake site cannot obtain a signature for the real relying party. This is the strongest practical defense against credential phishing. It is why passkeys are preferred over one-time codes for high-value accounts. See [[Origin-Binding-and-Phishing-Resistance]].

### 3.2 Authenticator loss

If a user loses the device holding a credential, they may lose access. Recovery is therefore the hardest part of a passwordless deployment. Options include multiple registered credentials, a synced passkey, and a documented recovery process. Each option has trade-offs described in [[Recovery-Mechanisms]].

### 3.3 Clone detection

The `sign_count` field can reveal a cloned authenticator: if a credential is used with a lower count than previously recorded, cloning is suspected. This control is weak for synced passkeys because syncing is a legitimate form of copying. Relying parties should not treat a sign count regression as proof of attack.

### 3.4 Weaker passwordless methods

Magic links and one-time codes remove passwords but keep other weaknesses. An attacker who controls the user's email can request a link. A user can be phished into entering a one-time code. These methods may be acceptable for low-value accounts but should not be described as phishing resistant.

### 3.5 Detection

Log registration events, assertion failures, user verification results, and recovery requests. Alert on many failed assertions for one credential, registration from unusual locations, and recovery attempts that follow a failed login burst.

## 4. Practical Implementation

### 4.1 Generating a challenge on the server

```python
import secrets
import base64

def new_challenge():
    return base64.urlsafe_b64encode(secrets.token_bytes(32)).rstrip(b"=").decode("ascii")
```

Explanation: the function creates 32 random bytes and encodes them for transport. The dependency is the Python standard library. Expected output is a 43-character challenge string. A common error is to reuse a challenge; every ceremony needs a fresh one.

### 4.2 A browser registration call

```javascript
async function registerPasskey(optionsFromServer) {
  const decoded = {
    challenge: Uint8Array.from(
      optionsFromServer.challenge,
      (c) => c.charCodeAt(0)
    ),
    rp: { name: "Local Demo", id: "127.0.0.1" },
    pubKeyCredParams: [{ type: "public-key", alg: -7 }],
  };
  return await navigator.credentials.create({ publicKey: decoded });
}
```

Explanation: the function converts the server's challenge to bytes and calls the WebAuthn API to create a credential. `pubKeyCredParams` with algorithm `-7` requests ES256. The expected output is a credential object that the browser sends back to the server for validation. A common error is to set the relying party identifier to a domain the page is not served from; the browser will reject it.

### 4.3 Vulnerable and corrected verification intent

Here is a vulnerable design that treats any credential as valid.

```python
# Vulnerable: ignores the challenge and origin in the response.
def vulnerable_verify(assertion, stored_key):
    return True
```

Here is the corrected design.

```python
# Corrected: challenge, origin, and signature must all match.
def safe_verify(assertion, stored_key, expected_challenge, expected_origin):
    if assertion["client_data"]["challenge"] != expected_challenge:
        return False
    if assertion["client_data"]["origin"] != expected_origin:
        return False
    return verify_signature(stored_key, assertion["signature"], assertion["auth_data"])
```

The vulnerable version accepts any assertion. The corrected version checks the two values that bind the assertion to the current request and verifies the signature. `verify_signature` is a placeholder for a trusted library call.

### 4.4 Lab verification checklist

1. Confirm registration stores a public key and no private key.
2. Confirm each login uses a fresh challenge.
3. Confirm an assertion with a reused challenge is rejected.
4. Confirm an assertion whose origin does not match is rejected.
5. Confirm a credential registered for one relying party is not offered on another.

## 5. Advanced Practice and Enterprise Considerations

### 5.1 Synced versus device-bound credentials

Synced passkeys move through a vendor's cloud so the user can use them on multiple devices. This improves usability but adds a sync account to the trust chain. Device-bound credentials stay on one authenticator and give tighter control. Enterprises choose between them based on policy. NIST SP 800-63B discusses syncable authenticators and their assurance implications.

### 5.2 Migration from passwords

A practical migration keeps passwords temporarily and offers passkeys as an upgrade. Once enough users have enrolled, passwords can be disabled. During the transition, the password must not become a bypass around the passkey, or phishing resistance is lost.

### 5.3 Passwordless and single sign-on

Passwordless authentication at an identity provider can feed into OAuth 2.0 and OpenID Connect. The login method changes, but the token flows stay the same. See [[OpenID-Connect]]. The identity provider becomes the place where phishing resistance must be enforced.

### 5.4 Research and standards direction

WebAuthn Level 2 is a W3C Recommendation, and Level 3 continues development. FIDO2 and CTAP2 define the authenticator side. Current research focuses on recovery, synced credentials, and making passkeys portable between vendors. Readers should verify the latest specifications because this area evolves quickly.

## 6. Worked Examples and Deeper Analysis

### 6.1 A full login walkthrough

Consider a user named Ana with a passkey registered at `app.localhost`. She opens the site and clicks Sign in. The server creates a random challenge and sends it with `rp_id` set to `app.localhost`. The browser checks that the current origin matches that identifier. It asks the authenticator for an assertion. The authenticator requires Ana's fingerprint, signs the challenge with the stored private key, and returns the assertion. The browser sends it to the server. The server verifies the signature with the stored public key, checks that the challenge matches the one it issued, and checks that the client data records the expected origin. Ana is logged in.

At no point does Ana type a secret that could be replayed elsewhere. If Ana visits a look-alike site, the browser will not offer the credential because the origin differs.

### 6.2 Comparing assurance levels

Different passwordless methods give different assurance.

| Method | Resists phishing | Resists server breach | User friction |
|---|---|---|---|
| Passkey with user verification | Yes | Yes | Low |
| Hardware key without PIN | Yes | Yes | Low, but no strong user verification |
| Magic link | No | Yes | Medium |
| SMS code | No | Yes | Medium |
| Server-side biometric template | No | No | Low |

A high-value application should choose the first row. Lower rows may be acceptable for low-risk services, but they should not be marketed as equivalent.

### 6.3 Case study: passwordless but phishable

A company replaces passwords with email magic links. Attackers respond by sending fake login pages that ask users to forward the magic link. Users comply, and the attackers replay the link. The company had removed passwords but not phishing. The fix is to adopt origin-bound credentials or to add a second factor that is phishing resistant. This case shows that the word passwordless is not a security guarantee.

### 6.4 Case study: recovery bypass

An organization deploys passkeys but keeps a simple "answer your security question" recovery path. Attackers ignore the passkey and use the recovery path. The passkey investment is wasted. Recovery must be at least as strong as the primary method. See [[Recovery-Mechanisms]].

### 6.5 Testing checklist

1. Register a passkey on a local relying party using `127.0.0.1`.
2. Confirm the database contains a public key and no private material.
3. Sign in and confirm a fresh challenge is used.
4. Replay a previous assertion and confirm rejection.
5. Try the credential on a different origin and confirm it is not offered.
6. Remove all credentials and confirm the recovery flow works.
7. Confirm logs record registration and assertion failures without private data.

Record only observed results. Mark steps that cannot be completed as untested.

### 6.6 Common errors

- Calling a magic link system phishing resistant. Fix: describe it accurately.
- Using a static challenge. Fix: generate a fresh random challenge per ceremony.
- Skipping origin validation. Fix: compare the client data origin exactly.
- Treating sign count as absolute proof of cloning. Fix: account for synced credentials.
- Leaving a weak recovery path. Fix: strengthen recovery.

## 7. Design Review Checklist

1. Define which passwordless method is used and its assurance level.
2. Confirm all challenges are random and single use.
3. Confirm origin and relying party identifier checks are enforced.
4. Confirm only public keys are stored.
5. Confirm user verification policy matches the risk of the application.
6. Confirm recovery is at least as strong as login.
7. Confirm old passwords cannot bypass the new method.
8. Confirm logging captures registrations, assertions, and recovery events.
9. Confirm a migration plan exists for lost credentials.
10. Test all negative cases in a local lab.

## 8. Final Notes

Passwordless is a journey rather than a single switch. Organizations should start by offering a strong method, measure adoption, and then remove weaker methods. The security gain comes from eliminating reusable secrets and from binding credentials to origins. If either property is missing, the deployment is weaker than it appears.

## 9. Extended Discussion

### 9.1 The role of the browser

It is easy to think of authentication as a conversation between a user and a server, but passwordless methods add the browser as an active security participant. The browser owns the check that the site asking for a credential is the same site the credential belongs to. A server cannot perform that check alone, because the server sees only a request that may have been generated by a malicious page. The browser knows the origin of the page that called the WebAuthn API.

This design explains why passwordless authentication must run in a real browser with WebAuthn support. A custom application that emulates the protocol without the browser's origin check loses phishing resistance. It also explains why the relying party identifier is configured carefully: it must match the domain from which the application is served.

### 9.2 What the authenticator actually protects

An authenticator protects a private key. It does not necessarily protect the user's biometric template. In many implementations, the biometric data never leaves the device and is used only to unlock the key locally. The relying party receives a signature, not a fingerprint. This distinction matters for privacy and for breach impact. A server breach exposes public keys, which are useless for login. A device compromise may expose the private key, but hardware-backed authenticators make extraction difficult.

### 9.3 Onboarding considerations

A smooth enrollment flow is essential. Users need clear instructions, a fallback when the authenticator is unavailable, and confirmation that enrollment succeeded. A common mistake is to enroll a credential but not test it before disabling the old password. Test the new credential with a real login before retiring the old method.

### 9.4 Multiple credentials per account

Users often have several devices. Allow several passkeys per account so a lost phone does not lock the user out. Present the list of credentials in account settings and let users name them. Each credential should be independently revocable. This is similar to the session management practice of allowing multiple active sessions with individual revocation.

### 9.5 Enterprise policy concerns

An enterprise may require device-bound credentials for regulated systems and allow synced passkeys elsewhere. Policy should also define how credentials are issued to employees, how they are revoked on offboarding, and how lost devices are handled. The identity provider becomes the enforcement point, so its own authentication must be strong.

### 9.6 Measuring success

Useful metrics include the percentage of users with an enrolled strong credential, the rate of failed assertions, the share of logins using the strong method, and the number of recovery events. A falling recovery rate suggests users are keeping access to their credentials. A high failure rate may indicate a poor enrollment flow or a mismatch in relying party identifiers.

## Summary

Passwordless authentication replaces reusable passwords with possession proofs such as passkeys and hardware keys. Strong methods are phishing resistant because the browser binds them to the site origin. Security depends on fresh challenges, exact origin checks, protection of authenticators, and recovery that is as strong as login.

## References

- [Web Authentication: An API for accessing Public Key Credentials Level 2](https://www.w3.org/TR/webauthn-2/) — W3C, April 2021. Accessed 2026-11-26.
- [FIDO2: WebAuthn and CTAP](https://fidoalliance.org/fido2/) — FIDO Alliance. Accessed 2026-11-26.
- [FIDO CTAP2.1 Proposed Standard](https://fidoalliance.org/specs/fido-v2.1-ps-20210311/) — FIDO Alliance, March 2021. Accessed 2026-11-26.
- [NIST SP 800-63B: Digital Identity Guidelines, Authentication and Authenticator Management](https://pages.nist.gov/800-63-3/sp800-63b.html) — NIST, June 2017. Accessed 2026-11-26.
- [OWASP Multifactor Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [RFC 6238: TOTP](https://www.rfc-editor.org/rfc/rfc6238) — IETF, May 2011. Accessed 2026-11-26.
