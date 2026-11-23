---
title: Key Share
aliases:
  - key_share Extension
  - TLS Key Share
tags:
  - cryptography
  - protocols
  - tls
  - key-exchange
type: protocol
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Key Share

> [!info]+ Key idea
>
> The key_share extension carries an ephemeral public key that makes TLS 1.3 handshakes forward secret. The client sends shares for the groups it guesses the server prefers, and the server replies with a share in one of those groups or asks for a different one with HelloRetryRequest.

---

> [!note]+ Standards status
>
> TLS 1.3 was originally specified in RFC 8446 (August 2018). The current specification is RFC 9846 (July 2026), a backward-compatible minor update that keeps the version number 1.3 and obsoletes RFC 8446. Among other clarifications, RFC 9846 forbids reusing key shares between connections, forbids negotiating TLS 1.0 and TLS 1.1, makes a key update before the usage limit a MUST, limits the number of KeyUpdate messages, adds the general_error alert, and replaces the term master secret with main secret. Section numbers quoted from RFC 8446 correspond to the same material in RFC 9846.

## 1. Purpose

Key shares are the TLS 1.3 equivalent of the ephemeral DH or ECDH values in earlier protocols. Each side generates a short-lived private key, sends the public part, and combines the received public part with its own private part to obtain a shared secret. The private key is erased after the handshake.

Because the shared secret depends on fresh random private keys, compromise of a long-term certificate key does not reveal it. This is perfect forward secrecy, discussed in [[Perfect-Forward-Secrecy-TLS]]. Static RSA key transport was removed from TLS 1.3 precisely because it lacked this property.

---

## 2. Extension Structure

```text
struct {
    NamedGroup group;
    opaque key_exchange<1..2^16-1>;
} KeyShareEntry;

struct {
    KeyShareEntry client_shares<0..2^16-4>;
} KeyShareClientHello;

struct {
    KeyShareEntry server_share;
} KeyShareServerHello;

struct {
    NamedGroup selected_group;
} KeyShareHelloRetryRequest;
```

The group identifier comes from the TLS Supported Groups registry maintained by IANA and updated for TLS 1.3 by RFC 8447. Common values include x25519 (0x001d), secp256r1 (0x0017), secp384r1 (0x0018), and x448 (0x001e).

For X25519 and X448, key_exchange is the raw 32- or 56-byte public key defined in RFC 7748. For NIST curves it is an uncompressed elliptic-curve point. TLS 1.3 removed the old point-format negotiation, so there is exactly one encoding per group.

---

## 3. Client Behavior

The client typically generates shares for one or two groups. Sending a share for every supported group wastes bytes and reveals more about the client. X25519 is the usual first choice because it is fast, constant-time in good libraries, and has a compact 32-byte encoding.

If the server accepts one of the offered groups, it responds with its own share in ServerHello. If not, it sends HelloRetryRequest naming an acceptable group. The client then generates a fresh private key for that group and sends a second ClientHello containing a single share. The transcript retains the first ClientHello through the message_hash mechanism. See [[ServerHello]] and [[TLS-Handshake]].

A client offering a PSK should also send a key_share. RFC 8446 recommends this so the server can decline resumption and fall back to a full certificate handshake without another round trip.

---

## 4. X25519 Mathematics

X25519 is Diffie-Hellman over Curve25519, a Montgomery curve defined over the prime field $\mathbb{F}_{2^{255}-19}$. If $a$ is Alice's private scalar and $b$ is Bob's, the public values are $A = a \cdot G$ and $B = b \cdot G$, where $G$ is the base point and the operation is scalar multiplication on the curve. The shared value is:

$$
K = a \cdot B = b \cdot A = (ab) \cdot G
$$

The raw 32-byte public key encodes the $u$-coordinate. RFC 7748 specifies clamping of private scalars and the X25519 function, which is designed to be constant-time and to accept any 32-byte input without leaking information about the scalar.

The shared output is 32 bytes. It is not used directly as a key; it enters HKDF-Extract as the IKM in the TLS key schedule. See [[HKDF-in-TLS]] and [[X25519]].

---

## 5. Generating a Share

```python
from cryptography.hazmat.primitives.asymmetric.x25519 import X25519PrivateKey
from cryptography.hazmat.primitives import serialization

private = X25519PrivateKey.generate()
public_raw = private.public_key().public_bytes(
    encoding=serialization.Encoding.Raw,
    format=serialization.PublicFormat.Raw,
)
print(len(public_raw), public_raw.hex())
```

Objective: create an ephemeral X25519 key pair and serialize the public share in the form TLS puts on the wire. Dependencies: Python 3.11 and `cryptography`. Expected output: 32 and a 64-character hex string. The private key must be kept in memory only for this handshake and then discarded. Illustrative code, not executed here.

To derive the shared secret from a peer share:

```python
peer_public = X25519PrivateKey.generate().public_key()
shared = private.exchange(peer_public)
print(len(shared))
```

In a real handshake the peer public key is parsed from the key_share extension with `X25519PublicKey.from_public_bytes(peer_bytes)`, and invalid values must be handled as a fatal alert. Some implementations reject an all-zero shared secret, as required by RFC 8446 for certain groups.

---

## 6. Group Validation and Attacks

A server must only use a group the client offered. A client must verify that the server's share is in the group it selected and is a valid encoding. TLS 1.3 requires that implementations check for invalid public keys and abort rather than continuing with a degenerate secret.

Historical attack lessons include invalid-curve attacks, where a malicious public key outside the expected curve causes a leak of the private key, and small-subgroup attacks in finite-field DH. X25519's design and strict validation avoid these problems. See [[Man-in-the-Middle-DH]] and [[Invalid-Signature-Verification]] context in Module 6.

Another failure mode is group downgrade: an attacker removes strong groups from the supported_groups extension so that a weak group is selected. TLS 1.3 defends by including the extension in the transcript hash, which is covered by Finished.

---

## 7. Key Share and the Key Schedule

The shared secret enters the schedule at the second extract:

$$
\text{DHE} = \text{X25519}(a, \text{server\_public}) =
\text{X25519}(b, \text{client\_public})
$$

$$
\text{Handshake Secret} =
\text{HKDF-Extract}(\text{Derive-Secret}(\text{Early Secret}, \text{''derived''}, ''), \text{DHE})
$$

If the handshake is PSK-only, the DHE input is a string of Hash.length zero bytes, and the resulting connection has no forward secrecy. If both PSK and key share are present, both secrets feed the schedule and the result has forward secrecy. This dual-mode design is one of the reasons TLS 1.3 can support fast resumption without sacrificing long-term security.

---

## 8. Hybrid and Post-Quantum Shares

Post-quantum hybrid key exchange is an active area. A hybrid design concatenates a classical ECDH shared secret with a post-quantum KEM shared secret and feeds the combined value to HKDF. Implementations represent this with new named groups and new key_share encodings.

RFC 9954 (July 2026) describes a concatenation-based construction for hybrid key exchange in TLS 1.3. It is an Informational RFC, not a standards-track specification. Each hybrid combination is represented as a single NamedGroup, the component public keys or ciphertexts are concatenated without length fields in the key_exchange value of a KeyShareEntry, and the resulting shared secrets are concatenated before being fed to HKDF-Extract in place of the ordinary (EC)DHE secret. The component algorithms must have fixed-length outputs.

Specific hybrid groups and their status are evolving. Consult the IANA TLS Supported Groups registry and current IETF TLS working group documents before treating any one as a standard. The architectural point is stable: the key_share extension is the mechanism through which new key-exchange algorithms enter TLS without changing the rest of the protocol.

---

## 9. Common Errors

- Reusing an ephemeral private key across handshakes.
- Sending a share for a group not listed in supported_groups.
- Accepting a server share in a group the client did not offer.
- Treating X25519 bytes as a compressed EC point or applying needless byte reversal.
- Failing to erase the private key after the handshake.
- Using a non-constant-time curve implementation.
- Ignoring an all-zero shared secret.

[[TLS-Configuration-and-Testing]] describes local tests for group negotiation, and [[Common-TLS-Attacks]] covers historical weak-group attacks such as Logjam.

---

## 10. Summary

The key_share extension carries ephemeral public keys and is the source of TLS 1.3 forward secrecy. Its group must be negotiated carefully, its encoding must be validated, and its shared secret is fed into the HKDF ladder rather than used directly. X25519 is the common default, and the same extension framework is how future hybrid post-quantum exchanges will be introduced.

---

## 10. Frequently Asked Questions

Why not send shares for every supported group? It wastes bytes and reveals more about the client. X25519 plus one NIST curve is a common compromise.

What does a server do if it dislikes all client shares? It sends HelloRetryRequest naming a group it supports. The client retries with a fresh share for that group.

Is X25519 a group in the mathematical sense? It is scalar multiplication on a Montgomery curve; TLS calls it a named group for historical reasons, as RFC 9954 also notes.

Does key share reuse hurt? RFC 9846 forbids reusing key shares between connections. Reuse undermines forward secrecy and, for some KEMs, can reveal private keys.

How are X25519 bytes encoded on the wire? As 32 raw bytes. No point compression negotiation exists in TLS 1.3.

Can an attacker substitute its own share? Not in an authenticated handshake, because CertificateVerify signs the transcript containing both shares. In PSK mode, the binder and Finished provide the binding.

What about post-quantum shares? RFC 9954 describes an Informational concatenation-based construction in which a hybrid combination is a single named group and component public keys are concatenated. Consult current registries for specific groups.

---

## 11. Review Questions

1. Which X25519 values are transmitted? The 32-byte public key only; the private scalar stays local.

2. What is the shared secret used for? It is input to HKDF-Extract, not used directly as a key.

3. What group mismatch triggers HelloRetryRequest? A server that supports none of the client's offered shares.

4. Why are invalid public keys rejected? To avoid degenerate secrets and invalid-curve attacks.

5. What changes in a hybrid key share? The key_exchange value concatenates component values, and the shared secrets are concatenated before HKDF.

---

## 12. Security Analysis

Key shares provide forward secrecy only if private values are fresh and erased. An implementation that pools ephemeral keys or writes them to disk loses the property. RFC 9846 tightens this by forbidding reuse of KeyShare values between connections.

Validation matters. For X25519, RFC 7748 defines clamping and constant-time arithmetic. For NIST curves, uncompressed points must be checked to be on the curve. Rejecting an all-zero shared secret is a standard defensive check.

Group negotiation is authenticated through the transcript. An attacker that removes strong groups from supported_groups changes the hash and fails Finished. An attacker that offers a weak group as the only share gets either a HelloRetryRequest or an abort. See [[Downgrade-Attacks]].

---

## References

- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF, 2018. Original specification, obsoleted by RFC 9846. Accessed 2026-11-24.
- [RFC 9846: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc9846) — IETF, July 2026. Current specification, backward-compatible minor update of RFC 8446. Accessed 2026-11-24.
- [RFC 9954: Hybrid Key Exchange in TLS 1.3](https://www.rfc-editor.org/rfc/rfc9954) — IETF, July 2026. Informational, not a standards-track RFC; concatenation-based construction. Accessed 2026-11-24.
- [RFC 8447: IANA Registry Updates for TLS and DTLS](https://www.rfc-editor.org/rfc/rfc8447) — IETF, 2018. Accessed 2026-11-24.
- [RFC 7748: Elliptic Curves for Security](https://www.rfc-editor.org/rfc/rfc7748) — IETF, 2016. Accessed 2026-11-24.
- [NIST SP 800-56A Rev. 3: Recommendation for Pair-Wise Key-Establishment Schemes Using Discrete Logarithm Cryptography](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-56Ar3.pdf) — NIST, 2018. Accessed 2026-11-24.
- [Python cryptography documentation](https://cryptography.io/en/latest/hazmat/primitives/asymmetric/x25519/) — Python Cryptographic Authority, current. Accessed 2026-11-24.
