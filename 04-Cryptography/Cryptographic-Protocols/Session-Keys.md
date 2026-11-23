---
title: Session Keys
aliases:
  - Traffic Keys
  - Ephemeral Keys
tags:
  - cryptography
  - protocols
  - key-management
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Session Keys

> [!info]+ Key idea
>
> A session key is a short-lived symmetric key used to protect one connection or one phase of a protocol. Good designs derive many purpose-specific session keys from a single shared secret, use each one briefly, and erase it when the session ends.

---

> [!note]+ Standards status
>
> TLS 1.3 was originally specified in RFC 8446 (August 2018). The current specification is RFC 9846 (July 2026), a backward-compatible minor update that keeps the version number 1.3 and obsoletes RFC 8446. Among other clarifications, RFC 9846 forbids reusing key shares between connections, forbids negotiating TLS 1.0 and TLS 1.1, makes a key update before the usage limit a MUST, limits the number of KeyUpdate messages, adds the general_error alert, and replaces the term master secret with main secret. Section numbers quoted from RFC 8446 correspond to the same material in RFC 9846.

## 1. Why Session Keys Exist

Public-key operations are expensive and long-term private keys are precious. Protocols therefore use asymmetric cryptography only at the start, to authenticate parties and agree on a shared secret, and then switch to fast symmetric encryption for the bulk of the data. The keys used for the bulk data are session keys.

Using a fresh key for each session has three benefits.

- It limits the amount of data encrypted under any one key, which keeps AEAD nonce limits and birthday bounds far from their breaking points.
- It provides forward secrecy when the session keys come from an ephemeral exchange. Compromise of a long-term key does not reveal them.
- It limits the damage of a compromised session key. An attacker who extracts one connection's keys cannot decrypt other connections.

The alternative, encrypting years of traffic under one static key, would be fragile even if the cipher itself were perfect.

---

## 2. The Key Hierarchy

Modern protocols do not derive one key and use it for everything. They build a hierarchy.

1. A root secret is established by key exchange, for example an ECDH shared secret combined with a PSK.
2. Intermediate secrets are derived from the root for named purposes, such as handshake traffic and application traffic.
3. Working keys and IVs are derived from each intermediate secret.
4. Additional values such as finished keys, exporters, and resumption secrets are derived from the same hierarchy with different labels.

TLS 1.3 makes this hierarchy explicit in its key schedule, shown in [[HKDF-in-TLS]]. The intermediate values have names such as early_secret, handshake_secret, and master_secret. The right-hand side of the schedule contains purpose-specific secrets such as client_handshake_traffic_secret and server_application_traffic_secret_0.

This structure gives key separation for free. Each label in HKDF-Expand-Label acts as a domain separator, so two outputs are independent even from the same parent.

> [!important]+ Keys, secrets, and working keys
>
> The TLS specification distinguishes secrets from keys. A traffic secret is intermediate material from which a write key and write IV are derived with the labels "key" and "iv". Applications should treat all of these as equally sensitive and erase them when no longer needed.

---

## 3. Properties a Session Key Should Have

A well-designed session key has the following properties.

- Freshness. It is different for every session.
- Forward secrecy. It cannot be reconstructed from long-term keys recorded earlier.
- Purpose separation. Separate keys exist for each direction and for each protocol phase.
- Key confirmation. Both parties can prove they hold the same key without revealing it.
- Bounded lifetime. The key is replaced or the connection is closed before usage limits are reached.
- Erasure. The key is removed from memory when the session ends.

The TLS 1.3 Finished messages provide key confirmation, the directional traffic secrets provide purpose separation, and the KeyUpdate message provides bounded lifetime within a long connection. See [[Finished-Messages]] and [[AEAD-in-TLS]].

---

## 4. Deriving Session Keys

Key derivation uses a KDF such as HKDF, described in [[HKDF]]. HKDF has two conceptual steps.

- Extract takes input keying material and a salt and produces a short, uniformly random pseudorandom key.
- Expand takes that key and a label and produces as many output bytes as needed.

TLS 1.3 uses HKDF-Extract to combine secrets. It first extracts the PSK with a zero salt to form the early secret, then extracts the (EC)DHE shared secret using a value derived from the early secret as salt to form the handshake secret, and finally extracts a zero value using a derived salt to form the master secret.

The derivation is written compactly as:

$$
\text{early\_secret} = \text{HKDF-Extract}(0, \text{PSK})
$$

$$
\text{handshake\_secret} =
\text{HKDF-Extract}(\text{Derive-Secret}(\text{early\_secret}, \text{''derived''}, ''), \text{DHE})
$$

$$
\text{master\_secret} =
\text{HKDF-Extract}(\text{Derive-Secret}(\text{handshake\_secret}, \text{''derived''}, ''), 0)
$$

Traffic secrets then come from Derive-Secret with labels and a transcript hash. From a traffic secret $S$, the working key and IV are:

$$
\text{write\_key} = \text{HKDF-Expand-Label}(S, \text{''key''}, '', \text{key\_length})
$$

$$
\text{write\_iv} = \text{HKDF-Expand-Label}(S, \text{''iv''}, '', \text{iv\_length})
$$

Each variable is defined in [[HKDF-in-TLS]]. The empty context means no additional data is hashed beyond the fixed label.

---

## 5. Key Lifetimes and Rotation

A session key's lifetime is usually measured in both time and bytes. Time limits reduce the window in which a stolen key remains useful. Byte limits keep AEAD nonces safe.

TLS 1.3 requires implementations to stop using a traffic key before $2^{24.5}$ records have been protected with AES-GCM. The KeyUpdate message lets either side derive the next generation of application traffic secret:

$$
\text{application\_traffic\_secret}_{N+1} =
\text{HKDF-Expand-Label}(\text{application\_traffic\_secret}_{N},
\text{''traffic upd''}, '', \text{Hash.length})
$$

A KeyUpdate may request that the peer also update its sending key. This mechanism replaces TLS 1.2 renegotiation, which was a major source of complexity and attacks.

Session tickets have their own lifetime. RFC 9325 recommends rotating ticket-encryption keys regularly, for example weekly, and keeping ticket validity shorter than the key rotation period. Long-lived tickets undermine forward secrecy because a stolen ticket key can decrypt or resume many sessions.

---

## 6. Session Keys Versus Other Keys

It is worth separating the different keys that appear in a TLS connection.

| Key type | Lifetime | Purpose | Derived from |
|---|---|---|---|
| Long-term private key | Months or years | Sign certificate proofs | Generated at key creation |
| PSK | One resumption or configured period | Authenticate and seed resumption | Previous session or provisioning |
| Ephemeral DH private key | One handshake | Contribute forward secrecy | Random per handshake |
| Handshake traffic key | Handshake only | Protect handshake messages | handshake_secret |
| Application traffic key | Connection or update interval | Protect application data | master_secret |
| Resumption master secret | Until next ticket issue | Seed future PSKs | master_secret |
| Ticket encryption key | Rotation period | Protect ticket contents | Server key management |

The long-term key never encrypts application data. The ephemeral DH private key is used once and erased. The resumption master secret is kept only as long as tickets need to be issued.

---

## 7. Storing and Erasing Session Keys

Session keys live in process memory. An attacker with a memory disclosure bug, a core dump, or access to a hibernation image may recover them. TLS implementations mitigate this in several ways.

- Keep keys in a dedicated buffer and zero it on connection close. In C, use explicit memset through a volatile pointer or a library-provided secure erase; compilers may optimize away a plain memset.
- Avoid swapping by using locked memory where the operating system supports it.
- Never log key material, even at debug level.
- Use hardware security modules for long-term keys so that they never appear in application memory.

Python makes firm guarantees difficult because of immutable bytes objects and garbage collection. The `cryptography` library handles key material in native memory where possible, but a Python application cannot promise perfect erasure. This limitation should be recorded in threat models rather than ignored.

---

## 8. A Small HKDF Example

The following educational example shows how one secret yields two labelled, independent keys. It uses Python's `cryptography` library.

```python
from cryptography.hazmat.primitives import hashes
from cryptography.hazmat.primitives.kdf.hkdf import HKDFExpand

traffic_secret = bytes(range(32))


def expand(label: bytes, length: int) -> bytes:
    # The TLS label prefix is applied by the caller in this toy example.
    full_label = b"tls13 " + label
    return HKDFExpand(
        algorithm=hashes.SHA256(),
        length=length,
        info=full_label,
    ).derive(traffic_secret)


client_key = expand(b"c ap traffic", 16)
server_key = expand(b"s ap traffic", 16)
print(client_key.hex())
print(server_key.hex())
```

Objective: show that distinct labels produce distinct outputs from one secret. Dependencies: Python 3.11 and `cryptography`. Install with `pip install cryptography`. The two printed keys will differ. In real TLS, the label is embedded in a structured HkdfLabel that also includes length and context, and the secret itself comes from the full schedule; this example only demonstrates label separation. Illustrative code, not executed here.

Common errors: using the same info string for two purposes, truncating the output below the cipher's key size, and using SHA-1 where the cipher suite requires SHA-256 or SHA-384.

---

## 9. Summary

Session keys keep bulk encryption fast, bounded, and forward secret. A protocol derives a hierarchy of labelled secrets, splits them by direction and purpose, confirms possession with a Finished message, rotates them before usage limits, and erases them at the end. TLS 1.3 provides a particularly clean instance of all of these rules.

---

## References

- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF, 2018. Original specification, obsoleted by RFC 9846. Accessed 2026-11-24.
- [RFC 9846: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc9846) — IETF, July 2026. Current specification, backward-compatible minor update of RFC 8446. Accessed 2026-11-24.
- [RFC 9325: Recommendations for Secure Use of Transport Layer Security and Datagram Transport Layer Security](https://www.rfc-editor.org/rfc/rfc9325) — IETF, 2022. Accessed 2026-11-24.
- [RFC 5869: HMAC-based Extract-and-Expand Key Derivation Function (HKDF)](https://www.rfc-editor.org/rfc/rfc5869) — IETF, 2010. Accessed 2026-11-24.
- [NIST SP 800-56C Rev. 2: Recommendation for Key Derivation Methods](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-56Cr2.pdf) — NIST, 2020. Accessed 2026-11-24.
- [Python cryptography HKDF documentation](https://cryptography.io/en/latest/hazmat/primitives/key-derivation-functions/) — Python Cryptographic Authority, current. Accessed 2026-11-24.
