---
title: FIDO2
aliases:
  - FIDO2 Framework
  - FIDO2 Specification Suite
tags:
  - web-security
  - authentication
  - fido2
  - webauthn
type: architecture
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# FIDO2

> [!info]+ Key idea
>
> FIDO2 is a framework for phishing-resistant authentication. It combines the WebAuthn browser standard with the CTAP protocol for external authenticators. Together they let a site verify a user with public key cryptography instead of a shared password.

## 1. Fundamentals

### 1.1 What FIDO2 is

FIDO2 is a set of specifications published by the FIDO Alliance. It has two main parts. WebAuthn defines how a web application talks to the browser for credential registration and authentication. CTAP, the Client to Authenticator Protocol, defines how the browser or operating system talks to an external authenticator such as a USB security key.

FIDO2 evolved from earlier FIDO U2F work. U2F provided second-factor authentication with hardware keys but required browser extensions. FIDO2 replaced the extension with a standard browser API and added support for discoverable credentials and user verification, which made passwordless login possible.

### 1.2 The three goals

FIDO2 was designed with three goals.

- Phishing resistance: credentials are bound to the relying party identifier, and the browser enforces the match.
- Simplicity: users authenticate with a biometric, PIN, or touch instead of typing a secret.
- Standardization: any conforming browser, authenticator, and relying party can work together.

### 1.3 Simple example

A user inserts a USB security key into a computer and visits a site that supports FIDO2. The site sends a challenge through WebAuthn. The browser uses CTAP to ask the key to sign. The key requires a touch, signs the challenge, and returns the result. The site verifies the signature with the stored public key.

### 1.4 Terminology

- CTAP2: version 2 of the Client to Authenticator Protocol.
- Authenticator: a device or component that holds private keys.
- Relying party: the web application using FIDO2.
- Platform authenticator: built into a device, such as a laptop's trusted platform module.
- Roaming authenticator: an external device connected by USB, NFC, or Bluetooth.

## 2. Architecture and Technical Internals

### 2.1 The protocol stack

```mermaid
flowchart LR
  RP["Relying Party Server"] -->|"WebAuthn requests and responses over HTTPS"| BR["Browser or Client"]
  BR -->|"CTAP messages over USB NFC BLE or internal API"| AU["Authenticator"]
  AU -->|"Signed assertion"| BR
  BR -->|"Assertion"| RP
```

The relying party sees only the WebAuthn layer. The CTAP layer is hidden inside the client platform. This separation lets a site work with many authenticator types without changes.

### 2.2 WebAuthn responsibilities

WebAuthn defines the data structures exchanged with the relying party: creation options, request options, client data, authenticator data, attestation objects, and assertions. It also defines the validation rules the relying party must apply. See [[WebAuthn]].

### 2.3 CTAP responsibilities

CTAP defines how the client invokes the authenticator. CTAP2 supports operations such as `MakeCredential` for registration, `GetAssertion` for authentication, `GetInfo` for capabilities, and client PIN management. CTAP2.1 added support for credential management, bio enrollment, and large blobs.

CTAP messages are encoded in CBOR, a compact binary format. The client sends a command with parameters, and the authenticator returns a response with a status code. Transport bindings define how the messages travel over USB, NFC, or Bluetooth.

### 2.4 Registration through both layers

1. The relying party sends creation options to the browser.
2. The browser converts them into a CTAP `MakeCredential` call.
3. The authenticator creates a key pair and returns the public key and attestation.
4. The browser wraps the result with client data and sends it to the relying party.
5. The relying party validates and stores the credential.

### 2.5 Authentication through both layers

1. The relying party sends request options with a challenge.
2. The browser issues a CTAP `GetAssertion` call.
3. The authenticator checks user presence or verification, signs, and returns an assertion.
4. The browser adds client data and returns the response.
5. The relying party validates the context and signature.

### 2.6 Attestation and metadata

FIDO Alliance maintains a Metadata Service that publishes information about certified authenticators. A relying party can use it to check whether an attestation comes from a device with known properties. This is optional. Many deployments accept attestation none and rely on user verification instead.

## 3. Security Analysis

### 3.1 Phishing resistance

The relying party identifier is part of the credential. The browser refuses to use a credential on a page whose origin does not match. A fake site cannot obtain a signature from the real credential. This property is inherited from WebAuthn and is the primary FIDO2 security benefit.

### 3.2 Authenticator security

A hardware authenticator stores private keys in a protected element and may require a PIN or biometric. Repeated PIN failures cause a lockout. Physical tamper resistance varies by device and certification level. A relying party that requires attestation can express a policy about acceptable devices.

### 3.3 CTAP transport risks

A roaming authenticator communicates over USB, NFC, or Bluetooth. Each transport has different properties. Bluetooth requires a proximity check to prevent a remote attacker from using a paired key. WebAuthn Level 2 added a cross-origin flag to client data to support hybrid flows safely.

### 3.4 Recovery

Losing an authenticator can lock a user out. FIDO2 does not define account recovery. The relying party must provide it, and the recovery path must be as strong as the primary method. See [[Recovery-Mechanisms]].

### 3.5 Detection

Log registration and authentication events, including relying party identifier, credential identifier, and validation results. Alert on failures and unusual registration patterns. Do not log raw attestation or signature data.

## 4. Practical Implementation

### 4.1 Querying authenticator capabilities

A client can call `authenticatorMakeCredential` through the browser API, but a lower-level CTAP tool would first call `GetInfo`. The following JSON illustrates a simplified capability response.

```json
{
  "versions": ["FIDO_2_0", "FIDO_2_1_PRE"],
  "extensions": ["credMgmt", "largeBlobs"],
  "options": {"up": true, "uv": true, "rk": true},
  "maxCredentialCountInList": 8,
  "pinUvAuthToken": true
}
```

Explanation: `versions` lists supported protocol versions, `options` describes user presence, user verification, and resident key support, and `pinUvAuthToken` indicates support for a PIN-derived authorization token. Expected use is to decide whether the authenticator can satisfy the relying party policy. A common error is to assume every authenticator supports resident keys.

### 4.2 Server-side validation of a FIDO2 response

```python
def validate_fido2_response(response, stored_public_key, expected_challenge, rp_id):
    client = response["clientDataJSON"]
    if client["challenge"] != expected_challenge:
        return False
    if client["origin"] != "http://127.0.0.1:8000":
        return False
    auth_data = response["authenticatorData"]
    import hashlib
    if auth_data[:32] != hashlib.sha256(rp_id.encode()).digest():
        return False
    if not (auth_data[32] & 0x01):
        return False
    return verify_signature(stored_public_key, response["signature"], auth_data, client)
```

Explanation: the function checks challenge, origin, relying party hash, and user presence before verifying the signature. The byte `auth_data[32]` holds the flags, and bit `0x01` is user presence. Expected output is a boolean. A common error is to check only the signature.

### 4.3 Vulnerable and corrected policy

Here is a vulnerable policy that accepts any authenticator.

```python
# Vulnerable: no policy on user verification or attestation.
options = {"userVerification": "discouraged", "attestation": "none"}
```

Here is a corrected policy for a higher-assurance application.

```python
# Corrected: require user verification and a known attestation policy.
options = {"userVerification": "required", "attestation": "direct"}
```

The vulnerable policy allows a device without local user verification. The corrected policy requires verification and requests attestation so the relying party can apply a device policy. Attestation direct has privacy implications, so the choice should be deliberate.

### 4.4 Lab verification checklist

1. Register a credential on a local relying party with a platform or roaming authenticator.
2. Confirm the browser translates options into a CTAP call, observable in developer tools if available.
3. Confirm an assertion verifies with the stored public key.
4. Confirm a reused challenge is rejected.
5. Confirm a credential is not usable at a different relying party identifier.

## 5. Advanced Practice and Enterprise Considerations

### 5.1 Authenticator management

CTAP2.1 supports credential management, letting a user delete credentials directly from a security key. Enterprises can use this to manage the lifecycle of keys issued to employees. Without it, credentials must be removed on the server side.

### 5.2 PIN and biometric management

CTAP2 defines how a client PIN protects user verification. Repeated failed attempts block the authenticator. Enterprises should issue keys with an initial PIN policy and instruct users on recovery.

### 5.3 FIDO2 and single sign-on

An identity provider can use FIDO2 as its primary authentication method. Applications then receive identity through OpenID Connect. See [[OpenID-Connect]]. This combines phishing-resistant login with standard federated identity.

### 5.4 Standards direction

WebAuthn Level 2 is a W3C Recommendation, and CTAP2.1 is a FIDO Alliance Proposed Standard. The FIDO Alliance Metadata Service continues to evolve. Readers should verify current versions when implementing device policy.

## 6. Worked Examples and Deeper Analysis

### 6.1 Comparing U2F and FIDO2

FIDO U2F provided second-factor authentication with a hardware key. It required a browser extension and did not support discoverable credentials or resident user verification. FIDO2 replaced the extension with WebAuthn and added CTAP2 features such as resident keys and PIN management. The practical result is that FIDO2 can replace the password entirely, while U2F usually supplemented it.

### 6.2 Understanding the metadata service

The FIDO Alliance Metadata Service is a signed list of authenticator models and their certified properties. A relying party can check whether a device supports user verification, what level of tamper resistance it claims, and whether its attestation key is known. This is valuable in regulated environments where device policy matters. For consumer applications, the extra complexity is often unnecessary.

### 6.3 Case study: transport downgrade

An application assumes that a roaming key always uses USB. A user connects over Bluetooth, and the application's client-side helper does not implement the proximity check. A remote attacker with a paired key could attempt authentication. The fix is to rely on the browser's WebAuthn implementation, which handles transport rules, rather than a custom helper.

### 6.4 Case study: attestation overreach

A site requires a specific authenticator model through attestation. Users with other compliant keys cannot register. Support costs rise and adoption suffers. The fix is to define a policy based on properties such as user verification, rather than on one model.

### 6.5 Testing FIDO2 locally

1. Use a browser that supports WebAuthn and a platform authenticator or a test key.
2. Register a credential at a site served from `127.0.0.1`.
3. Confirm user verification is required by policy.
4. Authenticate and verify the assertion.
5. Confirm a reused challenge fails.
6. Confirm the credential is not offered at a different origin.
7. If a roaming key is available, repeat registration and login with it.

Record actual results and mark any step not performed as untested.

### 6.6 Common errors

- Implementing CTAP directly instead of using the browser API. Fix: use WebAuthn.
- Assuming all authenticators support resident keys. Fix: query capabilities.
- Requiring attestation without a device policy. Fix: define the policy first.
- Ignoring the cross-origin flag. Fix: follow browser validation.
- Treating FIDO2 as a complete recovery solution. Fix: design recovery separately.

## 7. Design Review Checklist

1. Confirm WebAuthn is used for browser interactions.
2. Confirm CTAP details are handled by the platform, not the application.
3. Confirm relying party identifier matches the served origin.
4. Confirm challenges are random and single use.
5. Confirm user verification policy is enforced.
6. Confirm attestation policy is deliberate and documented.
7. Confirm only public keys are stored.
8. Confirm recovery is as strong as login.
9. Confirm logs capture events without sensitive material.
10. Test registration and login with at least one authenticator type.

## 8. Final Notes

FIDO2 is best understood as a stack rather than a single protocol. WebAuthn handles the web-facing part, CTAP handles the authenticator part, and the relying party ties them together with validation. Strength comes from origin binding, user verification, and public key cryptography.

## 9. Extended Discussion

### 9.1 Why standardization matters

Before FIDO2, every vendor had a proprietary authentication mechanism. Applications had to integrate each one separately, and users needed multiple apps. FIDO2 gives a common interface so a site can support many authenticators with one implementation. This is a major reason the framework has been adopted widely.

### 9.2 Resident keys and user experience

A non-discoverable credential requires the relying party to send a list of credential identifiers before authentication. A discoverable credential lets the browser find the credential from the relying party alone. This is what enables a username-free login. The trade-off is storage on the authenticator, which is limited on some hardware keys.

### 9.3 Hybrid transport

CTAP2.2 introduced hybrid transport, where a phone acts as an authenticator for another device. The two devices exchange information through a short-range channel and a QR code. This makes passkeys portable across devices that do not share a sync account. The browser validates the cross-origin flag so the flow cannot be abused by a malicious page.

### 9.4 Passwordless versus second factor

FIDO2 can be used as a second factor alongside a password or as the sole authentication method. In the first mode, the password remains phishable. In the second mode, the FIDO2 credential replaces it and gives phishing resistance. Applications should choose deliberately and document which assurance they claim.

### 9.5 Operational metrics

Track enrollment rate, authentication success rate, user verification rate, and recovery frequency. A low verification rate may indicate that policy is too weak. A high recovery rate may indicate that users are losing keys. These metrics guide improvements better than guesses.

### 9.6 Research direction

Research continues into attestation privacy, synced credentials, and recovery. The goal is to keep phishing resistance while improving usability. Readers should follow FIDO Alliance and W3C publications for current specifications.

## 10. Extended Context

### 10.1 The role of client data in both layers

Client data is created by the browser, not by the authenticator. This distinction is important. The authenticator knows that a user was present and that it signed something, but it does not know which web page requested the operation. The browser knows the page origin and the challenge that the relying party sent. By combining authenticator data with client data, the relying party gets both halves of the story: proof of key possession and proof of context.

A relying party that validates only the signature misses the context half. An attacker could replay a signature from another site where the same key was used. The challenge and origin checks prevent this. This is why WebAuthn requires the relying party to validate client data on every ceremony.

### 10.2 Credential identifiers and privacy

The credential identifier is returned by the authenticator and stored by the relying party. It should be treated as an opaque value. A relying party should not encode user data into it, because it is sent to the browser and may be visible to scripts. Use a random identifier and keep the mapping in the server database.

### 10.3 Backup flags and sync awareness

WebAuthn Level 2 added flags that indicate whether a credential is eligible for backup and whether it is currently backed up. These flags help a relying party understand the credential lifecycle. A synced credential can appear on a new device without a new registration ceremony. A relying party should not reject a credential simply because it is synced. Instead, it should account for the fact that syncing changes where the private key may exist.

### 10.4 User verification methods

Authenticators can verify users with a PIN, a fingerprint, facial recognition, or another method. The relying party usually does not learn which method was used; it sees only that verification occurred. Some deployments want more detail and use the authentication methods references claim through OpenID Connect. That claim is assigned by the identity provider, not by WebAuthn itself, so it must be interpreted in the context of that provider.

### 10.5 Key lifecycle in an organization

An organization should define how FIDO2 credentials are issued, registered, rotated, and revoked. Issue keys through a controlled process. Require users to register at least two credentials so one can be lost without lockout. Revoke credentials when a device is reported lost. Record all changes in an audit log. These practices are similar to those for other authenticators and are described in [[Authentication-Factors]].

### 10.6 Why FIDO2 resists server breach

A breach of the relying party database exposes public keys, credential identifiers, and user handles. None of these allow an attacker to sign an assertion. The attacker would need the private key held by the authenticator. This is a fundamental change from password systems, where a database breach often exposes verifiers that can be attacked offline.

### 10.7 Limits of the framework

FIDO2 does not define account recovery, session management, or authorization inside the application. It authenticates a login event. The surrounding system must handle everything else. A strong FIDO2 login followed by a weak session cookie or a weak recovery path produces a weak overall system. Readers should view FIDO2 as one component in a larger identity architecture.

A practical learning exercise is to inspect a real registration response with a library and identify each field described in this note. Seeing the structures in a decoded object makes the stack concrete.

For a first implementation, focus on WebAuthn validation and leave device policy for later. Getting the core ceremony correct matters more than advanced attestation rules.

Keep the distinction clear in your notes: WebAuthn is the browser API, CTAP is the authenticator protocol, and FIDO2 is the framework that contains both.

## Summary

FIDO2 combines WebAuthn and CTAP into a phishing-resistant authentication framework. WebAuthn defines the browser interface and validation rules, while CTAP defines communication with authenticators. Security depends on origin binding, fresh challenges, user verification, and strong recovery.

## References

- [FIDO2: WebAuthn and CTAP](https://fidoalliance.org/fido2/) — FIDO Alliance. Accessed 2026-11-26.
- [FIDO CTAP2.1 Proposed Standard](https://fidoalliance.org/specs/fido-v2.1-ps-20210311/) — FIDO Alliance, March 2021. Accessed 2026-11-26.
- [Web Authentication Level 2](https://www.w3.org/TR/webauthn-2/) — W3C, April 2021. Accessed 2026-11-26.
- [FIDO Alliance Metadata Service](https://fidoalliance.org/metadata/) — FIDO Alliance. Accessed 2026-11-26.
- [NIST SP 800-63B: Authentication and Authenticator Management](https://pages.nist.gov/800-63-3/sp800-63b.html) — NIST, June 2017. Accessed 2026-11-26.
