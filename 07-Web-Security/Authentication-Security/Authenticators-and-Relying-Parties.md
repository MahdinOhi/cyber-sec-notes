---
title: Authenticators and Relying Parties
aliases:
  - Authenticator and RP Model
  - WebAuthn Participants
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

# Authenticators and Relying Parties

> [!info]+ Key idea
>
> In WebAuthn, the authenticator holds private keys and signs challenges, while the relying party registers credentials and verifies assertions. The security of the system depends on both sides doing their part and on the browser enforcing the link between them.

## 1. Fundamentals

### 1.1 Two roles defined

An authenticator is a component that creates credentials, stores private keys, and signs challenges after confirming the user. It may be built into a device or carried as a separate key. A relying party, often shortened to RP, is the web application that uses those credentials to authenticate users.

The names come from WebAuthn and FIDO2. They replace the vague idea of a client and server with precise roles that have clear duties. Understanding these duties is the key to understanding where security lives.

### 1.2 Types of authenticators

- Platform authenticator: built into a device, such as a laptop or phone. It uses secure hardware such as a trusted platform module or secure enclave. Examples include fingerprint sensors and facial recognition systems tied to local key storage.
- Roaming authenticator: a separate device that connects by USB, near field communication, or Bluetooth. It is often called a security key.
- Software authenticator: a key stored in an operating system keychain without dedicated hardware. It is convenient but weaker against a compromised host.
- Synced authenticator: a platform authenticator whose keys are encrypted and synchronized across a user's devices.

### 1.3 What the relying party does

The relying party performs several duties. It generates random challenges, sends registration and authentication options, validates responses, stores public keys, maps credentials to user accounts, and creates sessions only after successful validation. It also provides recovery and manages the credential lifecycle.

### 1.4 Simple example

A bank website is a relying party. A user's phone with a fingerprint sensor is a platform authenticator. The bank sends a challenge, the phone signs it after the fingerprint match, and the bank verifies the signature with the stored public key. The bank never sees a password or a fingerprint.

## 2. Architecture and Technical Internals

### 2.1 The triangle of trust

```mermaid
flowchart TD
  RP["Relying Party"] -->|"Creation and request options"| BR["Browser Client"]
  BR -->|"CTAP or platform calls"| AU["Authenticator"]
  AU -->|"Key or assertion"| BR
  BR -->|"Response with client data"| RP
  RP --> DB["Credential Database"]
```

The browser sits between the relying party and the authenticator. It creates client data that records the observed origin and enforces the relying party identifier rule. The authenticator knows about keys and user presence. The relying party knows about accounts and policy.

### 2.2 Authenticator responsibilities in detail

An authenticator must generate keys with a secure random source. It must store private keys so they cannot be exported. It must require user presence for each signature and optionally user verification through a PIN or biometric. It must return authenticator data with the correct flags and a signature counter.

A roaming authenticator also implements CTAP commands. It responds to `GetInfo`, `MakeCredential`, and `GetAssertion`. It may support credential management so users can delete credentials directly on the device.

### 2.3 Relying party responsibilities in detail

The relying party must generate a fresh challenge for every ceremony. It must set a relying party identifier that matches its origin. It must state a user verification policy. It must validate client data, authenticator data, flags, and signatures. It must store the public key and credential identifier and map them to a user account.

The relying party must also manage the lifecycle. This includes listing credentials in account settings, deleting them, and handling loss through recovery. See [[Recovery-Mechanisms]].

### 2.4 Trust boundaries

Three boundaries matter.

- Between the relying party and the browser: the relying party trusts client data only after checking the challenge and origin.
- Between the browser and the authenticator: the browser uses CTAP or a platform API and trusts the authenticator to protect its keys.
- Between the relying party and the authenticator: there is no direct trust. The relying party trusts a signature verified with a public key it registered.

### 2.5 Registration record

```json
{
  "user_handle": "EXAMPLE-USER-HANDLE",
  "credential_id": "EXAMPLE-CREDENTIAL-ID",
  "public_key": "EXAMPLE-COSE-KEY",
  "aaguid": "00000000-0000-0000-0000-000000000000",
  "user_verification_required": true
}
```

Explanation: the record links a credential to a user and stores the public key. The authenticator identifier, or AAGUID, may describe the authenticator model. The policy flag records whether verification was required at registration. Expected behavior is an assertion that verifies with this public key. A common error is to trust the AAGUID without validating attestation.

## 3. Security Analysis

### 3.1 Authenticator compromise

An attacker who extracts a private key can impersonate the user at that relying party. Hardware protection makes extraction difficult. A relying party cannot directly detect a well-executed clone, though a decreasing signature counter may help for device-bound keys.

### 3.2 Relying party validation failures

A relying party that skips origin or challenge checks accepts assertions out of context. This is the most common implementation flaw. Mitigation: use a maintained library and write negative tests for every field.

### 3.3 Malicious relying party

A malicious site can register a credential on its own origin and ask an authenticator to sign. This cannot steal a credential for another site because the relying party identifier differs. The browser prevents cross-origin use. This is a key phishing resistance property.

### 3.4 User verification gaps

If the relying party does not require user verification, anyone with access to an unlocked device can authenticate. Mitigation: require verification in options and check the UV flag.

### 3.5 Detection

Log registration and assertion events with credential identifier, relying party identifier, and validation outcome. Alert on failure bursts, counter regressions, and registrations from unusual locations.

## 4. Practical Implementation

### 4.1 Defining relying party options

```python
def rp_options(rp_id, challenge, verification_required=True):
    return {
        "rp": {"name": "Local Lab", "id": rp_id},
        "challenge": challenge,
        "authenticatorSelection": {
            "userVerification": "required" if verification_required else "preferred",
            "residentKey": "preferred",
        },
    }
```

Explanation: the function builds options with a relying party identifier and a verification policy. The dependency is the Python standard library. Expected output is a dictionary consumed by the browser. A common error is to set an identifier that is a parent domain when an exact host was intended.

### 4.2 Checking authenticator data flags

```python
UP_FLAG = 0x01
UV_FLAG = 0x04

def check_flags(auth_data, require_uv=True):
    flags = auth_data[32]
    if not (flags & UP_FLAG):
        return False
    if require_uv and not (flags & UV_FLAG):
        return False
    return True
```

Explanation: the function reads the flag byte at offset 32 in authenticator data. User presence is bit zero and user verification is bit two. Expected output is a boolean. A common error is to use the wrong bit positions; the specification defines them precisely.

### 4.3 Vulnerable and corrected credential lookup

Here is a vulnerable lookup.

```python
# Vulnerable: trusts a user id provided by the browser without binding.
def vulnerable_lookup(assertion):
    return assertion["userHandle"]
```

Here is the corrected lookup.

```python
# Corrected: maps the credential id to a stored record and checks the user.
def safe_lookup(assertion, credentials, expected_user):
    record = credentials.get(assertion["credentialId"])
    if not record or record["user_handle"] != expected_user:
        raise ValueError("Credential not found for user")
    return record
```

The vulnerable version accepts any claimed user. The corrected version looks up the credential identifier and checks that it belongs to the expected account.

### 4.4 Lab verification checklist

1. Confirm registration stores a public key and user handle.
2. Confirm user presence and verification flags are required by policy.
3. Confirm an assertion with a missing UV flag is rejected.
4. Confirm a credential cannot be used at another relying party identifier.
5. Confirm a deleted credential stops working.

## 5. Advanced Practice and Enterprise Considerations

### 5.1 Authenticator policy

An enterprise may require specific authenticator properties. It can request attestation and evaluate the device against a metadata service. It can require resident keys for passwordless login. Each requirement reduces the set of usable devices, so policy should be balanced with usability.

### 5.2 Relying party identifier design

The relying party identifier should be chosen carefully. An exact host gives the strongest binding. A registrable parent domain allows subdomains to share credentials, which is useful but broadens the scope. A site served from multiple hosts must document the choice.

### 5.3 Multiple relying parties

A user may hold credentials for many relying parties on one authenticator. The authenticator separates them by relying party identifier. The browser presents only matching credentials. This separation prevents one site from learning about credentials at another site.

### 5.4 Standards direction

WebAuthn Level 2 is a W3C Recommendation and CTAP2.1 is a FIDO Alliance standard. Readers should check the latest documents for flag and command details.

## 6. Worked Examples and Deeper Analysis

### 6.1 A registration walkthrough

A user visits a site served from `app.localhost`. The relying party sends creation options with a fresh challenge, a relying party identifier of `app.localhost`, and a requirement for user verification. The browser translates these into a call to the authenticator. The authenticator asks the user to verify with a fingerprint, generates a key pair, and returns the public key in an attestation object. The browser adds client data with the origin and challenge. The relying party validates everything and stores the record.

### 6.2 An authentication walkthrough

The next day the user returns. The relying party sends a new challenge. The browser finds the credential for `app.localhost` and asks the authenticator to sign. The authenticator verifies the user and returns an assertion. The relying party checks that the challenge matches, the origin matches, the flags are set, and the signature verifies. It then creates a session.

### 6.3 Case study: wrong relying party identifier

A developer sets the relying party identifier to `localhost` while serving the site from `app.localhost`. The browser may accept the parent domain under the registrable domain rule. A sibling subdomain could then request the same credential. The fix is to set the identifier to the exact host unless sharing is intentional.

### 6.4 Case study: user verification ignored

A relying party requests user verification but never checks the UV flag. A user with a device that does not support verification still registers and logs in. The site believes it has strong verification but does not. The fix is to check the flag on every assertion.

### 6.5 Testing locally

1. Register a credential with a local relying party on `127.0.0.1`.
2. Confirm the stored record has a public key and user handle.
3. Authenticate and confirm flags are set.
4. Reject an assertion with the UV flag cleared in a controlled harness.
5. Confirm the credential is not available at a different origin.
6. Delete the credential and confirm login fails.

Record observed behavior and mark untested steps.

### 6.6 Common errors

- Wrong relying party identifier. Fix: match the served host.
- Skipping flag checks. Fix: check UP and UV per policy.
- Trusting AAGUID without attestation. Fix: validate attestation or ignore the value.
- Looking up credentials by user-supplied handle. Fix: use the credential identifier.
- Forgetting lifecycle management. Fix: provide listing and deletion.

## 7. Design Review Checklist

1. Confirm the relying party identifier matches the served origin.
2. Confirm challenges are random and single use.
3. Confirm user verification policy is enforced and flags are checked.
4. Confirm origin and client data checks are performed.
5. Confirm only public keys are stored.
6. Confirm credential lookup uses the credential identifier.
7. Confirm users can list and delete credentials.
8. Confirm recovery is independent and strong.
9. Confirm logs exclude sensitive data.
10. Test negative cases in a local lab.

## 8. Final Notes

The authenticator holds the secret and the relying party holds the policy. The browser connects them and enforces origin binding. When each participant performs its duty, the result is a login that resists phishing and server breach.

## 9. Extended Discussion

### 9.1 Why the browser creates client data

The authenticator cannot know which web page requested a signature. It receives a command from the client platform. The browser knows the origin and adds that information to the response. The relying party then checks the origin in client data. This division of knowledge is why the browser is a required participant and why a custom client cannot simply replace it.

### 9.2 Platform versus roaming trade-offs

Platform authenticators are convenient and always available, but they are tied to one device unless synced. Roaming keys can be moved between devices and shared across services, but they must be carried. Many users benefit from both: a synced platform credential for daily use and a roaming key as a backup.

### 9.3 Attestation decisions

A relying party that accepts attestation none gives up device identity but gains privacy and compatibility. One that requires attestation can enforce hardware policy but must maintain a list of accepted devices. Most consumer applications choose none. Regulated enterprises often choose a defined policy.

### 9.4 Credential management commands

CTAP2.1 added commands for enumerating and deleting credentials on a roaming authenticator. This gives users control without depending on each relying party. A relying party cannot force deletion from the device, so server-side revocation is still required.

### 9.5 Operational logging

Log the relying party identifier, credential identifier, and validation result. Avoid logging the raw challenge after use, the signature, or the public key coordinates. A log of failures is useful; a log of secrets is a liability.

## 10. Deep Dive

### 10.1 Authenticator capabilities

WebAuthn lets a relying party express preferences through authenticator selection criteria. It can require resident keys, user verification, and a specific attachment type. Each requirement narrows the set of usable authenticators. A policy that requires hardware-backed resident keys may exclude older security keys. Test with the devices your users actually have before enforcing strict criteria.

### 10.2 The AAGUID field

The authenticator identifier describes the model of a roaming authenticator. It appears in attested credential data. A relying party can use it with a metadata service to learn device properties. Without attestation validation, the value is unverified and should be treated as informational. Trusting it blindly gives false assurance.

### 10.3 Credential discovery

When a credential identifier is not provided, the browser asks the authenticator for credentials matching the relying party. Discoverable credentials support this flow. Non-discoverable credentials require the server to send candidate identifiers. The choice affects user experience: a username-free login needs discoverable credentials.

### 10.4 Backup flags

WebAuthn Level 2 added flags indicating whether a credential is eligible for backup and whether it is currently backed up. These flags help a relying party understand synced credentials. A synced credential may be legitimately present on a new device. Rejecting it would break passkeys. Use the flags for reporting and risk decisions rather than blanket denial.

### 10.5 Server validation in full

A complete validation checks client data type, challenge, and origin; authenticator data relying party hash; user presence and verification flags; signature counter; and the signature itself. It then looks up the credential identifier and confirms it belongs to the user. Only then does it create a session. Each check maps to a specific attack.

### 10.6 Roaming transport considerations

USB keys require physical presence. NFC keys require proximity. Bluetooth keys require a proximity check to prevent remote use. WebAuthn and CTAP define these rules. A relying party should rely on the browser implementation rather than a custom transport layer.

### 10.7 Lifecycle operations

A credential can be created, used, renamed in the user interface, and deleted. Deletion on the server prevents further login but does not remove the key from the authenticator. For hardware keys, CTAP2.1 credential management lets the user delete it locally. Both sides should be kept in sync where possible.

### 10.8 Testing locally

Register a credential and inspect the stored record. Confirm the public key is present and no private material exists. Authenticate and check the flags. Reject an assertion with a missing verification flag. Confirm the credential is unavailable at another origin. Delete it and confirm login fails.

### 10.9 Final reflection

The authenticator and relying party model is useful because it assigns clear responsibilities. The authenticator protects keys. The relying party protects accounts. The browser protects context. When a system follows these responsibilities, security failures are easier to localize and fix. A reviewer who finds a failing check can ask which participant owns that check.

### 10.10 Additional considerations

A relying party should treat the authenticator as an untrusted device that happens to hold a useful key. The signature proves key possession, not that the device followed every security rule. Attestation can add device identity, but it comes with privacy and compatibility costs. Most consumer applications rely on user verification and public key cryptography instead.

For learners, a useful exercise is to list what each participant knows. The authenticator knows the private key and whether the user verified. The browser knows the origin. The relying party knows the account and the stored public key. No single participant knows everything, and the protocol combines their statements into an authentication decision.

Keep a short glossary nearby: authenticator holds keys, browser records origin, relying party validates. This prevents role confusion.

### 10.11 One last point

A relying party should not treat the backup flags as a trust signal. They describe where a credential lives, not whether the user is legitimate. Use them for reporting and policy decisions that account for synced credentials.

## Summary

Authenticators hold private keys and sign challenges. Relying parties register credentials and validate assertions. The browser enforces origin binding between them. Security depends on fresh challenges, flag checks, exact origin validation, and careful credential lifecycle management.

## References

- [Web Authentication Level 2](https://www.w3.org/TR/webauthn-2/) — W3C, April 2021. Accessed 2026-11-26.
- [FIDO CTAP2.1 Proposed Standard](https://fidoalliance.org/specs/fido-v2.1-ps-20210311/) — FIDO Alliance, March 2021. Accessed 2026-11-26.
- [FIDO2: WebAuthn and CTAP](https://fidoalliance.org/fido2/) — FIDO Alliance. Accessed 2026-11-26.
- [NIST SP 800-63B: Authentication and Authenticator Management](https://pages.nist.gov/800-63-3/sp800-63b.html) — NIST, June 2017. Accessed 2026-11-26.
