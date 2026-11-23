---
title: HKDF in TLS 1.3
aliases:
  - TLS Key Schedule
  - TLS HKDF
tags:
  - cryptography
  - protocols
  - tls
  - kdf
type: protocol
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# HKDF in TLS 1.3

> [!info]+ Key idea
>
> TLS 1.3 replaces the TLS 1.2 PRF with a labelled HKDF schedule. Three HKDF-Extract stages absorb the PSK, the ephemeral Diffie-Hellman secret, and a zero value, and labelled expansions produce separate secrets for each direction, phase, and purpose.

---

> [!note]+ Standards status
>
> TLS 1.3 was originally specified in RFC 8446 (August 2018). The current specification is RFC 9846 (July 2026), a backward-compatible minor update that keeps the version number 1.3 and obsoletes RFC 8446. Among other clarifications, RFC 9846 forbids reusing key shares between connections, forbids negotiating TLS 1.0 and TLS 1.1, makes a key update before the usage limit a MUST, limits the number of KeyUpdate messages, adds the general_error alert, and replaces the term master secret with main secret. Section numbers quoted from RFC 8446 correspond to the same material in RFC 9846.

## 1. Why HKDF

HKDF, specified in RFC 5869 and studied in [[HKDF]], has two conceptual phases: Extract concentrates entropy from a source into a short pseudorandom key, and Expand stretches it into labelled outputs. TLS 1.3 uses both, with a label prefix of `"tls13 "` that gives clean domain separation.

Compared with the TLS 1.2 PRF, the HKDF design offers:

- explicit labels for every derived value;
- a clear distinction between raw secrets and context-bound secrets;
- a structure that has been widely analyzed;
- straightforward combination of two input secrets through successive extracts.

RFC 8446 section 7.1 defines the schedule.

---

## 2. The Two Helper Functions

TLS 1.3 defines HKDF-Expand-Label in terms of ordinary HKDF-Expand:

$$
\text{HKDF-Expand-Label}(S, L, C, n) = \text{HKDF-Expand}(S, \text{HkdfLabel}, n)
$$

where HkdfLabel has the structure:

```text
struct {
    uint16 length = n;
    opaque label<7..255> = "tls13 " + L;
    opaque context<0..255> = C;
} HkdfLabel;
```

A second helper adds the transcript hash:

$$
\text{Derive-Secret}(S, L, M) =
\text{HKDF-Expand-Label}(S, L, \text{Hash}(M), \text{Hash.length})
$$

Here $M$ is the concatenation of handshake messages including their type and length fields but excluding record headers. Hash is the cipher suite hash, SHA-256 or SHA-384. The empty context is written as an empty string.

---

## 3. The Three Extract Stages

The schedule is often drawn as a ladder. Zero means a string of Hash.length zero bytes.

```mermaid
flowchart TD
    Z0["zero salt"] --> E1["HKDF-Extract"]
    PSK["PSK or zeros"] --> E1
    E1 --> ES["Early Secret"]
    ES --> DER1["Derive-Secret derived"]
    DER1 --> E2["HKDF-Extract salt"]
    DHE["DHE secret or zeros"] --> E2
    E2 --> HS["Handshake Secret"]
    HS --> DER2["Derive-Secret derived"]
    DER2 --> E3["HKDF-Extract salt"]
    Z1["zero input"] --> E3
    E3 --> MS["Master Secret"]
```

In equations:

$$
\text{Early Secret} = \text{HKDF-Extract}(0, \text{PSK})
$$

$$
\text{Handshake Secret} =
\text{HKDF-Extract}(\text{Derive-Secret}(\text{Early Secret}, \text{''derived''}, ''), \text{DHE})
$$

$$
\text{Master Secret} =
\text{HKDF-Extract}(\text{Derive-Secret}(\text{Handshake Secret}, \text{''derived''}, ''), 0)
$$

If no PSK is offered, the PSK input is zeros. If the mode is PSK-only, the DHE input is zeros. A single schedule therefore covers all three key exchange modes.

---

## 4. Outputs From Each Stage

From the early secret:

- binder_key with "ext binder" or "res binder";
- client_early_traffic_secret with "c e traffic" and the ClientHello hash;
- early_exporter_master_secret with "e exp master".

From the handshake secret:

- client_handshake_traffic_secret with "c hs traffic" and the ClientHello through ServerHello hash;
- server_handshake_traffic_secret with "s hs traffic" and the same hash.

From the master secret:

- client_application_traffic_secret_0 with "c ap traffic" and the hash through server Finished;
- server_application_traffic_secret_0 with "s ap traffic";
- exporter_master_secret with "exp master";
- resumption_master_secret with "res master" and the hash through client Finished.

From any traffic secret $S$:

$$
\text{write\_key} = \text{HKDF-Expand-Label}(S, \text{''key''}, '', \text{key\_length})
$$

$$
\text{write\_iv} = \text{HKDF-Expand-Label}(S, \text{''iv''}, '', \text{iv\_length})
$$

From a traffic secret a finished key is derived with label "finished", and the next generation traffic secret with label "traffic upd". See [[Finished-Messages]] and [[AEAD-in-TLS]].

---

## 5. Why Labels Matter

The label is hashed into HKDF-Expand through HkdfLabel. Two expansions of the same secret with different labels give independent-looking outputs. This is what makes client and server keys different and prevents a value derived for resumption from being used as a traffic key.

If TLS omitted labels, an attacker might exploit accidental equality between derived values. With labels, even the label string itself is a domain separator. The `"tls13 "` prefix additionally separates TLS derivations from any other protocol using HKDF with the same secret.

The transcript hash provides a second kind of separation: it binds a secret to the exact sequence of handshake messages. A secret derived with a different transcript is different even with the same label.

---

## 6. Python Key Schedule Sketch

The following educational code uses the `cryptography` library to perform the extract and expand operations. It is not a complete TLS implementation.

```python
import hmac
import hashlib
from cryptography.hazmat.primitives import hashes
from cryptography.hazmat.primitives.kdf.hkdf import HKDFExpand

HASH = hashes.SHA256
HLEN = 32

def hkdf_extract(salt: bytes, ikm: bytes) -> bytes:
    return hmac.new(salt, ikm, hashlib.sha256).digest()

def expand_label(secret: bytes, label: str, context: bytes, length: int) -> bytes:
    full = b"tls13 " + label.encode()
    info = length.to_bytes(2, "big") + bytes([len(full)]) + full \
           + bytes([len(context)]) + context
    return HKDFExpand(algorithm=HASH(), length=length, info=info).derive(secret)

def derive_secret(secret: bytes, label: str, transcript_hash: bytes) -> bytes:
    return expand_label(secret, label, transcript_hash, HLEN)

psk = bytes(32)
dhe = bytes(range(32))
early = hkdf_extract(bytes(HLEN), psk)
salt1 = derive_secret(early, "derived", bytes(HLEN))
handshake = hkdf_extract(salt1, dhe)
ch_ts = derive_secret(handshake, "c hs traffic", bytes(range(32)))
write_key = expand_label(ch_ts, "key", b"", 16)
write_iv = expand_label(ch_ts, "iv", b"", 12)
print(write_key.hex(), write_iv.hex())
```

Objective: reproduce the first two stages of the TLS 1.3 schedule and derive a working key and IV. Dependencies: Python 3.11 and `cryptography`. Expected output: a 32-character hex key and 24-character hex IV. The transcript hashes here are placeholders; a real client uses actual handshake hashes. Illustrative code, not executed here.

Common errors: using a one-byte length for the label when it exceeds 255 bytes, omitting the `"tls13 "` prefix, using the wrong hash for HKDF and HMAC, and treating the early secret as a traffic key.

---

## 7. Security Properties

The schedule has been studied with formal methods, as summarized in RFC 8446 Appendix E and discussed in [[Formal-Protocol-Analysis]]. The intended properties are:

- derived secrets are indistinguishable from random given the inputs;
- compromise of one derived secret does not reveal other secrets;
- the PSK and DHE inputs are combined so that either alone suffices;
- exporter output is independent of traffic keys.

HKDF relies on HMAC being a good pseudorandom function. With SHA-256 or SHA-384 and full-entropy inputs, this is a standard assumption. Low-entropy PSKs remain vulnerable to offline guessing through the binder, as [[PSK]] explains.

---

## 8. Key Updates and Exporters

Within a connection, a KeyUpdate derives the next application traffic secret:

$$
\text{application\_traffic\_secret}_{N+1} =
\text{HKDF-Expand-Label}(\text{application\_traffic\_secret}_{N},
\text{''traffic upd''}, '', \text{Hash.length})
$$

Exporters let an application derive additional keys from the connection:

$$
\text{exporter} =
\text{HKDF-Expand-Label}(\text{HKDF-Expand-Label}(S, \text{label}, '', \text{Hash.length}),
\text{''exporter''}, \text{context}, \text{length})
$$

where $S$ is exporter_master_secret or early_exporter_master_secret. RFC 8446 requires using exporter_master_secret unless explicitly specified otherwise.

---

## 9. Summary

HKDF is the backbone of TLS 1.3 key derivation. Its Extract stages combine the PSK, DHE secret, and zero input, while labelled Expand operations produce independent secrets bound to transcript hashes. This design gives key separation across directions, phases, and purposes, and replaced the less structured PRF of TLS 1.2.

---

## 10. Worked Example: Following One Secret Through the Schedule

Assume a handshake with no PSK and X25519, using SHA-256. The PSK input is 32 zero bytes, so the early secret is HKDF-Extract of zeros with zeros. From it, Derive-Secret with label "derived" and an empty context produces a 32-byte salt.

The X25519 shared secret is 32 bytes. HKDF-Extract with the derived salt and this shared secret produces the handshake secret. Two Derive-Secret calls with labels "c hs traffic" and "s hs traffic" and the ClientHello-to-ServerHello transcript hash produce the two handshake traffic secrets. From each, HKDF-Expand-Label with "key" produces a 16-byte AES key, and with "iv" produces a 12-byte IV for AES-GCM.

After the server's Finished, a third extract with a derived salt and a zero input produces the master secret. It yields "c ap traffic" and "s ap traffic" bound to the transcript through the server Finished, plus the exporter and resumption secrets. Notice that no derived value is used directly as a key: every one is either a parent secret or a labelled expansion.

If the same connection is resumed, the resumption secret with label "resumption" and a ticket nonce becomes the PSK input for the next handshake's first extract. The ladder starts again.

---

## 11. Frequently Asked Questions

Why three extracts rather than one? Each extract absorbs a new source of entropy: first the PSK, then the asymmetric shared secret, then a final separation step. This design gives clean key separation and lets one schedule support several modes.

What does the empty context mean? HKDF-Expand-Label is called with a zero-length context for labels whose output does not need additional data. Derive-Secret supplies a transcript hash as context when the output must be bound to handshake messages.

What is the tls13 prefix? A domain separator inside the HkdfLabel structure. It prevents a TLS derivation from colliding with another protocol that uses HKDF with the same secret.

How large is Finished verify_data? Hash.length, so 32 bytes with SHA-256 and 48 with SHA-384.

Are exporter outputs independent of traffic keys? Yes. The exporter master secret is a separate labelled output, as RFC 9846 describes.

What happens with a zero PSK? HKDF-Extract with a zero key and zero input still produces a pseudorandom value suitable for the schedule. TLS 1.3 relies on the DHE input for security in certificate handshakes.

Does changing the cipher suite change all keys? Yes, because the hash function changes and the suite is in the transcript. This is why resumption tickets are tied to a KDF hash.

---

## 12. Review Questions

1. Write the three extract equations. early = Extract(0, PSK); handshake = Extract(Derive(early, "derived"), DHE); main = Extract(Derive(handshake, "derived"), 0).

2. What is Derive-Secret? HKDF-Expand-Label with the transcript hash as context.

3. Which labels produce handshake traffic secrets? "c hs traffic" and "s hs traffic".

4. How are a write key and IV derived? HKDF-Expand-Label(traffic_secret, "key" or "iv", empty, length).

5. What label updates application traffic secrets? "traffic upd".

---

## 13. Security Analysis

The design has been studied in both symbolic and computational models, as summarized in RFC 8446 Appendix E and the corresponding material in RFC 9846. The key assumptions are that HMAC with the selected hash is a good pseudorandom function and that at least one of the PSK and DHE inputs has sufficient entropy.

Label separation is the central defense. Without labels, a secret derived for one purpose could equal a secret needed elsewhere. With labels, the label string is hashed into every output, so purposes are computationally independent.

Implementers must use the exact HkdfLabel structure. A short length field, a missing prefix, or a context encoded with the wrong length produces a key that the peer cannot reproduce. Debugging such issues requires comparing derived values at each stage with a reference implementation, not guessing.

---

## References

- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF, 2018. Original specification, obsoleted by RFC 9846. Accessed 2026-11-24.
- [RFC 9846: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc9846) — IETF, July 2026. Current specification, backward-compatible minor update of RFC 8446. Accessed 2026-11-24.
- [RFC 5869: HMAC-based Extract-and-Expand Key Derivation Function (HKDF)](https://www.rfc-editor.org/rfc/rfc5869) — IETF, 2010. Accessed 2026-11-24.
- [FIPS 198-1: The Keyed-Hash Message Authentication Code (HMAC)](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.198-1.pdf) — NIST, 2008. Accessed 2026-11-24.
- [NIST SP 800-56C Rev. 2: Recommendation for Key Derivation Methods](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-56Cr2.pdf) — NIST, 2020. Accessed 2026-11-24.
- [Python cryptography HKDF documentation](https://cryptography.io/en/latest/hazmat/primitives/key-derivation-functions/) — Python Cryptographic Authority, current. Accessed 2026-11-24.
