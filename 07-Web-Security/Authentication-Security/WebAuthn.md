---
title: WebAuthn
aliases:
  - Web Authentication API
  - WebAuthn Level 2
tags:
  - web-security
  - authentication
  - webauthn
  - fido2
type: architecture
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# WebAuthn

> [!info]+ Key idea
>
> WebAuthn is a browser API that lets a web application register and use public key credentials through an authenticator. The browser enforces the link between a credential and the site that created it, which is what makes the method phishing resistant.

## 1. Fundamentals

### 1.1 Definition

Web Authentication, shortened to WebAuthn, is a W3C specification that defines a browser API for creating and using public key credentials. Level 1 became a Recommendation in 2019 and Level 2 followed in 2021. Level 3 continues as a working draft. The specification is part of FIDO2, alongside the Client to Authenticator Protocol (CTAP) that defines how a browser talks to an external authenticator.

WebAuthn does not define a password or a server-side database format. It defines the messages between the relying party, the browser, and the authenticator. The relying party is the web application that wants to authenticate a user.

### 1.2 The problem it solves

Passwords are shared secrets that can be phished. WebAuthn removes the secret from the equation. The authenticator creates a private key that never leaves its secure boundary. The application stores only the public key. To log in, the application sends a random challenge, and the authenticator signs it after confirming the user.

Because the browser checks that the site matches the credential's relying party identifier, a fake site cannot obtain a usable signature. This property is the main reason WebAuthn is considered phishing resistant.

### 1.3 Simple example

A user visits a site and chooses to create a passkey. The site sends registration options including a challenge. The browser asks the authenticator to create a credential. The authenticator generates a key pair and returns the public key. The site stores it. Later the site sends a challenge, the authenticator signs it, and the site verifies.

### 1.4 Terminology

- Relying party, or RP: the web application that uses WebAuthn.
- Authenticator: the hardware or software component that holds private keys and signs challenges.
- Platform authenticator: built into a device, such as a laptop's secure chip.
- Roaming authenticator: a separate device, such as a USB security key.
- Ceremony: a registration or authentication operation.
- Attestation: evidence about the authenticator provided during registration.
- Assertion: the signed response during authentication.

## 2. Architecture and Technical Internals

### 2.1 The participants

```mermaid
flowchart LR
  RP["Relying Party Server"] -->|"Options with challenge"| BR["Browser WebAuthn Client"]
  BR -->|"CTAP or platform call"| AU["Authenticator"]
  AU -->|"Public key or signed assertion"| BR
  BR -->|"Response with client data"| RP
```

The relying party never talks directly to the authenticator. The browser mediates every step and performs the origin check. The browser is therefore part of the trusted computing base for phishing resistance.

### 2.2 Registration ceremony in detail

1. The relying party generates a random challenge and sends `PublicKeyCreationOptions`.
2. The browser validates the options, including the relying party identifier, and calls the authenticator.
3. The authenticator asks the user for presence and optionally verification, generates a key pair, and stores the private key.
4. The authenticator returns an authenticator data structure with the new public key and an attestation statement.
5. The browser adds client data containing the challenge, origin, and type.
6. The relying party validates every part and stores the public key and credential identifier.

### 2.3 Authentication ceremony in detail

1. The relying party generates a fresh challenge and sends `PublicKeyRequestOptions`, possibly with allowed credential identifiers.
2. The browser finds matching credentials for the relying party identifier and calls the authenticator.
3. The authenticator confirms the user and signs the challenge together with authenticator data.
4. The browser returns an assertion.
5. The relying party validates the origin, challenge, flags, relying party hash, and signature.

### 2.4 Client data structure

```json
{
  "type": "webauthn.get",
  "challenge": "EXAMPLE-BASE64URL-CHALLENGE",
  "origin": "http://127.0.0.1:8000",
  "crossOrigin": false
}
```

Explanation: `type` states whether this is registration (`webauthn.create`) or authentication (`webauthn.get`). `challenge` must match the value the relying party issued. `origin` must match the expected origin exactly. `crossOrigin` indicates whether the call came from a cross-origin iframe and is available in Level 2. Expected behavior is acceptance only when all fields match. A common error is to ignore the origin field.

### 2.5 Authenticator data flags

The authenticator data begins with a hash of the relying party identifier, followed by flag bits and a signature counter.

| Flag | Name | Meaning |
|---|---|---|
| UP | User Present | The user was present |
| UV | User Verified | The user was verified by PIN or biometric |
| BE | Backup Eligible | The credential may be synced |
| BS | Backup State | The credential is currently synced |
| AT | Attested Credential Data | A credential is included, seen in registration |
| ED | Extension Data | Extensions are present |

A relying party that requires strong authentication checks the UV flag. It should also check UP. The relying party identifier hash is SHA-256 of the RP identifier and must match the expected value.

### 2.6 Attestation

Attestation provides evidence about the authenticator model. The relying party may use it to decide whether to trust a credential. Many deployments choose attestation `none` because they rely on user verification and key control rather than device identity. Requiring a specific authenticator model can improve assurance but reduces usability and privacy.

## 3. Security Analysis

### 3.1 Phishing resistance

The browser compares the relying party identifier in the request with the page origin. A credential registered at one site cannot be used at another. Even a perfect fake page fails because the browser will not include the real credential. See [[Origin-Binding-and-Phishing-Resistance]].

### 3.2 Challenge replay

A challenge must be fresh and single use. An attacker who captures an assertion could replay it if the relying party accepts an old challenge. Mitigation: generate random challenges and remove them after use. See [[Challenge-Response-Authentication]].

### 3.3 Missing flag checks

A relying party that ignores the UV flag may accept a signature produced without confirming the user. A relying party that ignores the relying party hash may accept an assertion crafted for another site. Mitigation: check every required field.

### 3.4 Attestation mistakes

Trusting an attestation statement without understanding it can give false confidence. Some attestation formats are weak. Privacy-sensitive users may prefer attestation none. Mitigation: define a clear policy and test it.

### 3.5 Clone detection limits

The signature counter can indicate cloning when it decreases. Synced passkeys legitimately produce counter changes, so this signal is unreliable for them. Use it as a hint, not a decision.

### 3.6 Detection

Log registration and assertion events with relying party identifier, credential identifier, and validation results. Alert on failures, replays, and validation mismatches. Do not log raw key material or signatures.

## 4. Practical Implementation

### 4.1 Generating options on the server

```python
import base64
import secrets

def auth_options(credential_ids, rp_id):
    challenge = base64.urlsafe_b64encode(secrets.token_bytes(32)).rstrip(b"=")
    return {
        "challenge": challenge.decode(),
        "rpId": rp_id,
        "allowCredentials": [
            {"type": "public-key", "id": cid} for cid in credential_ids
        ],
        "userVerification": "required",
    }
```

Explanation: the function creates a random challenge and builds authentication options. `userVerification` required forces a local user check. The dependency is the Python standard library. Expected output is a dictionary for the browser. A common error is to omit the challenge or reuse a previous one.

### 4.2 Calling the browser API

```javascript
async function signIn(options) {
  options.challenge = Uint8Array.from(options.challenge, (c) => c.charCodeAt(0));
  options.allowCredentials = options.allowCredentials.map((c) => ({
    ...c,
    id: Uint8Array.from(c.id, (x) => x.charCodeAt(0)),
  }));
  const assertion = await navigator.credentials.get({ publicKey: options });
  return assertion;
}
```

Explanation: the function converts base64url values to byte arrays and asks the browser for an assertion. Expected output is an assertion object whose fields are sent back to the server. A common error is to forget the conversion, which causes the API to reject the options.

### 4.3 Vulnerable and corrected validation

Here is a vulnerable validation.

```python
# Vulnerable: signature trusted without checking challenge or origin.
def vulnerable_validate(assertion, public_key):
    return verify_signature(public_key, assertion["signature"])
```

Here is the corrected validation.

```python
# Corrected: context and signature are both checked.
def safe_validate(assertion, public_key, expected_challenge, expected_origin, rp_hash):
    client = assertion["clientDataJSON"]
    if client["challenge"] != expected_challenge:
        return False
    if client["origin"] != expected_origin:
        return False
    if client["type"] != "webauthn.get":
        return False
    if assertion["authData"][:32] != rp_hash:
        return False
    if not verify_signature(public_key, assertion["signature"], assertion["authData"], client):
        return False
    return True
```

The vulnerable version accepts a valid signature from any context. The corrected version binds the signature to this challenge, this origin, and this relying party. `verify_signature` is a placeholder for a trusted library call.

### 4.4 Lab verification checklist

1. Confirm registration produces an attestation object with a public key.
2. Confirm authentication produces an assertion with a signature.
3. Confirm a reused challenge is rejected.
4. Confirm a mismatched origin is rejected.
5. Confirm a missing UV flag is rejected when user verification is required.
6. Confirm an assertion from a different relying party is rejected.

## 5. Advanced Practice and Enterprise Considerations

### 5.1 Extensions

WebAuthn supports extensions such as credential properties and large blob storage. Extensions can add functionality but also add complexity. A relying party should enable only extensions it understands and should ignore unknown ones safely.

### 5.2 Server-side library use

Implementing WebAuthn verification by hand is difficult. Use a maintained library such as SimpleWebAuthn or the FIDO Alliance server libraries. These packages handle CBOR parsing, COSE key decoding, and flag checks. A common failure is to parse attestation objects incorrectly.

### 5.3 Relationship to FIDO2 and CTAP

WebAuthn is the browser side. CTAP is the protocol between the browser and a roaming authenticator. Together they form FIDO2. See [[FIDO2]] and [[Authenticators-and-Relying-Parties]].

### 5.4 Standards direction

Level 2 is the current Recommendation and adds backup flags and cross-origin data. Level 3 is a working draft. Readers should check the latest specification when implementing new features.

## 6. Worked Examples and Deeper Analysis

### 6.1 Decoding a registration response

A registration response contains client data and an attestation object. The attestation object is CBOR encoded and includes the authenticator data with the credential public key. A library decodes these structures. The relying party checks that the relying party hash matches SHA-256 of its identifier, that the user presence and user verification flags are set, and that the challenge in client data matches the one issued.

If attestation is requested, the relying party also verifies the attestation statement according to its format. Many sites skip this step and store only the public key. That is acceptable when the site does not need device identity.

### 6.2 Assertion verification order

A correct verification follows a strict order. First parse client data and check type, challenge, and origin. Second parse authenticator data and check the relying party hash. Third check the flags required by policy. Fourth check the signature counter if used. Fifth verify the signature over authenticator data and the hash of client data. Sixth look up the credential by identifier and confirm it belongs to the claimed user. Only after all checks should the relying party create a session.

### 6.3 Case study: origin mismatch

A site is served from `app.example.local` but the relying party identifier is set to `example.local`. The browser may accept this because a subdomain is allowed to use a registrable parent domain. However, a different subdomain such as `evil.example.local` might also be able to request the credential. The fix is to set the relying party identifier to the exact host where practical, or to understand and accept the parent domain rule deliberately.

### 6.4 Case study: signature without verification flag

A relying party forgets to check the UV flag. An attacker with access to an unlocked laptop obtains signatures without a biometric check. The login passes. The fix is to require user verification in the options and check the flag during validation.

### 6.5 Testing WebAuthn locally

1. Serve a test page from `127.0.0.1` and register a credential.
2. Confirm the attestation object contains a public key.
3. Authenticate and confirm an assertion is returned.
4. Replay the assertion and confirm rejection.
5. Change the origin in client data and confirm rejection.
6. Clear the UV flag in a controlled harness and confirm rejection.
7. Attempt login from a different origin and confirm the credential is not available.

Record observed results and mark untested steps.

### 6.6 Common errors

- Reusing challenges. Fix: generate a fresh one.
- Ignoring origin. Fix: exact comparison.
- Skipping flag checks. Fix: enforce UP and UV per policy.
- Hand-parsing CBOR. Fix: use a maintained library.
- Treating signature counter as absolute. Fix: use it as a signal only.

## 7. Design Review Checklist

1. Confirm the relying party identifier matches the served origin.
2. Confirm challenges are random and single use.
3. Confirm origin, type, and challenge are checked in client data.
4. Confirm the relying party hash and required flags are checked.
5. Confirm signatures are verified with a maintained library.
6. Confirm attestation policy is documented.
7. Confirm only public keys are stored.
8. Confirm sessions are created only after full validation.
9. Confirm logs redact signatures and key material.
10. Test negative cases in a local lab.

## 8. Final Notes

WebAuthn is precise but unforgiving. Each field exists because a specific attack was considered. A reader who checks every field will build a strong authentication ceremony. A reader who treats the signature as sufficient will miss phishing and replay attacks.

## 9. Extended Discussion

### 9.1 Why the browser is essential

The browser is not a passive pipe in WebAuthn. It creates the client data that records the observed origin, and it refuses to use a credential whose relying party does not match the current page. A native application that tries to emulate WebAuthn without a browser would have to implement this check itself, and a malicious site could bypass it. This is why the specification places the client in the trust model explicitly.

### 9.2 Attestation privacy

Attestation can identify a device model, which may be a privacy concern. A user who registers the same key at many sites could be correlated if each site receives the same attestation identity. This is one reason many deployments select attestation none. A high-assurance enterprise may accept the privacy cost in exchange for device control.

### 9.3 Credential lifecycle management

Credentials should be removable. Provide an account page that lists registered credentials and lets users delete them. When a credential is deleted, remove the public key from the server. Also define what happens when a user is removed from an organization: the credentials should stop working immediately through account suspension rather than relying on device changes.

### 9.4 Interaction with session lifecycle

A successful WebAuthn ceremony authenticates the user but does not manage the session. Rotate the session identifier at login to prevent fixation, as described in [[Session-Creation-and-Renewal]]. Set secure cookie attributes as described in [[Secure-Cookie-Attributes]]. A strong authentication ceremony followed by a weak cookie undoes the benefit.

### 9.5 Performance considerations

Verification involves public key operations, which are more expensive than a password hash comparison but still fast. The main cost is usually the network and the user interaction. Cache credential records in memory where possible, and keep credential lookup by identifier indexed. Avoid fetching the full credential table for each login.

### 9.6 Common learning pitfalls

Beginners often expect WebAuthn to return a user identity directly. It does not. It returns proof that a specific credential was used. The relying party must map the credential identifier to a user record. Another pitfall is assuming that a signature proves freshness; freshness comes from the challenge check, not the signature.

## 10. Additional Context

### 10.1 Attestation statement formats

The attestation object contains a statement whose format is named by the `fmt` field. Common formats include `packed`, `tpm`, `android-key`, `android-safetynet`, and `u2f`. Each format has its own validation rules. The `none` format carries no statement. A relying party that wants to validate attestation must implement the rules for the formats it accepts or use a library that does so. Accepting an unknown format without validation gives no security benefit.

### 10.2 Credential descriptors

During authentication, a relying party may provide a list of credential descriptors with transport hints such as `internal`, `usb`, `nfc`, or `ble`. These hints help the browser decide which authenticator to contact. They are hints, not security controls. An attacker who knows a credential identifier cannot use it without the private key.

### 10.3 User handle privacy

The user handle is an opaque identifier for the account. It should not contain an email address or other personal data, because it is visible to authenticators and browsers. Use a random byte string and map it to the account on the server. This is a small privacy improvement that costs nothing.

### 10.4 Extension safety

Extensions are optional, and a relying party should treat unknown extensions as ignorable. A brittle implementation that fails when an authenticator returns extra data will break as browsers evolve. Test with more than one browser and authenticator type before deployment.

A final reminder for learners: the signature proves possession, while the challenge and origin prove context. Both halves are required.

## Summary

WebAuthn is a browser API for public key authentication. It defines registration and authentication ceremonies, client data, authenticator data, flags, and attestation. Security comes from browser-enforced origin binding, fresh challenges, and full validation of every field before creating a session.

## References

- [Web Authentication: An API for accessing Public Key Credentials Level 2](https://www.w3.org/TR/webauthn-2/) — W3C, April 2021. Accessed 2026-11-26.
- [Web Authentication Level 1](https://www.w3.org/TR/webauthn-1/) — W3C, March 2019. Accessed 2026-11-26.
- [FIDO2: WebAuthn and CTAP](https://fidoalliance.org/fido2/) — FIDO Alliance. Accessed 2026-11-26.
- [FIDO CTAP2.1 Proposed Standard](https://fidoalliance.org/specs/fido-v2.1-ps-20210311/) — FIDO Alliance, March 2021. Accessed 2026-11-26.
- [NIST SP 800-63B: Authentication and Authenticator Management](https://pages.nist.gov/800-63-3/sp800-63b.html) — NIST, June 2017. Accessed 2026-11-26.
- [MDN Web Authentication API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Authentication_API) — Mozilla. Accessed 2026-11-26.
