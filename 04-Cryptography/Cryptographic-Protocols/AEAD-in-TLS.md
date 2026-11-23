---
title: AEAD in TLS
aliases:
  - TLS Record Protection
  - TLS AEAD
tags:
  - cryptography
  - protocols
  - tls
  - symmetric
type: protocol
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# AEAD in TLS

> [!info]+ Key idea
>
> TLS 1.3 protects every record with AEAD: a key derived from a traffic secret, a nonce built from an implicit sequence number, the record header as additional data, and an authentication tag. Encryption and integrity come from one primitive, and the key changes when the nonce space approaches its limit.

---

> [!note]+ Standards status
>
> TLS 1.3 was originally specified in RFC 8446 (August 2018). The current specification is RFC 9846 (July 2026), a backward-compatible minor update that keeps the version number 1.3 and obsoletes RFC 8446. Among other clarifications, RFC 9846 forbids reusing key shares between connections, forbids negotiating TLS 1.0 and TLS 1.1, makes a key update before the usage limit a MUST, limits the number of KeyUpdate messages, adds the general_error alert, and replaces the term master secret with main secret. Section numbers quoted from RFC 8446 correspond to the same material in RFC 9846.

## 1. Scope

AEAD (authenticated encryption with associated data) is introduced in [[AEAD]] and [[Authenticated-Encryption]]. This note explains how TLS 1.3 applies it in the record layer. The overview in [[TLS]] covers record-layer purpose; the focus here is the cryptographic construction.

---

## 2. Record Structure

A protected TLS 1.3 record has this form:

```text
struct {
    ContentType opaque_type = application_data;  /* 23 */
    ProtocolVersion legacy_record_version = 0x0303;
    uint16 length;
    opaque encrypted_record[length];
} TLSCiphertext;
```

The outer type is always application_data for encrypted records. The real content type is carried inside the encrypted portion:

```text
struct {
    opaque content[TLSPlaintext.length];
    ContentType type;
    uint8 zeros[length_of_padding];
} TLSInnerPlaintext;
```

A receiver decrypts, then scans backwards from the end to find the first nonzero byte, which is the inner content type. Bytes after it are padding. If no nonzero byte is found, the record is invalid.

The additional data passed to AEAD is the five-byte outer header: type, version, and length. This binds the header to the ciphertext, so an attacker cannot change the record length or type without failing authentication.

---

## 3. Nonce Construction

Each direction maintains a 64-bit sequence number starting at zero. For a record with sequence number $i$, the nonce is:

$$
\text{nonce} = \text{write\_iv} \oplus \text{left\_pad}(i, \text{iv\_length})
$$

where write_iv is the 12-byte IV derived from the traffic secret and left_pad pads the 64-bit sequence number with four zero bytes to 12 bytes. The sequence number is implicit: it is not transmitted. Both sides track it independently.

Because the sequence number strictly increases and the key is fixed for a generation, the nonce never repeats within a generation. This is the requirement of AEAD modes such as AES-GCM and ChaCha20-Poly1305; see [[GCM]] and [[Nonce-Reuse-Symmetric]].

The sequence number resets when a new traffic key is installed, which is safe because the key changes. Using the same nonce with a different key is fine.

---

## 4. Keys and IVs

From a traffic secret $S$:

$$
\text{write\_key} = \text{HKDF-Expand-Label}(S, \text{''key''}, '', \text{key\_length})
$$

$$
\text{write\_iv} = \text{HKDF-Expand-Label}(S, \text{''iv''}, '', 12)
$$

Key lengths are 16 bytes for AES-128-GCM and ChaCha20-Poly1305, and 32 bytes for AES-256-GCM. The tag is 16 bytes for AES-GCM and ChaCha20-Poly1305; CCM-8 uses an 8-byte tag in its special profile.

The four traffic secret generations in a TLS 1.3 connection are:

- client handshake traffic secret, used for client authentication messages;
- server handshake traffic secret, used for server messages from EncryptedExtensions onward;
- client application traffic secret_0, used after the client Finished;
- server application traffic secret_0, used after the server Finished.

Each direction therefore has its own key and IV at every phase. See [[HKDF-in-TLS]].

---

## 5. Encryption and Decryption

For a record with plaintext $P$, header $H$, key $K$, nonce $N$:

$$
(C, T) = \text{AEAD.Encrypt}(K, N, P, H)
$$

The receiver computes:

$$
P' = \text{AEAD.Decrypt}(K, N, C, H, T)
$$

If authentication fails, the connection is terminated with a bad_record_mac alert. TLS 1.3 does not tolerate a single record authentication failure; there is no retry and no warning-level behavior.

This fail-closed design removes the padding-oracle side channel that affected TLS 1.2 CBC suites. There is no separate padding check whose outcome could differ from the MAC check.

---

## 6. Key Usage Limits

AEAD security degrades as more records are protected under one key. TLS 1.3 requires a key update before $2^{24.5}$ records for AES-GCM. The exact limits depend on the algorithm and are given in RFC 8446 section 5.5; RFC 9325 discusses them in deployment terms.

A KeyUpdate message derives the next traffic secret with label "traffic upd":

$$
S_{N+1} = \text{HKDF-Expand-Label}(S_N, \text{''traffic upd''}, '', \text{Hash.length})
$$

From $S_{N+1}$ a new key and IV are derived, and the sequence number resets. Either side may initiate a key update. The request_update flag asks the peer to update its sending key too.

GNSS or long-lived connections such as those used in databases and remote desktops should enable periodic key updates. Short web connections rarely reach the limit.

---

## 7. Practical Example

```python
from cryptography.hazmat.primitives.ciphers.aead import AESGCM
from cryptography.hazmat.primitives.kdf.hkdf import HKDFExpand
from cryptography.hazmat.primitives import hashes

traffic_secret = bytes(range(32))
key = HKDFExpand(algorithm=hashes.SHA256(), length=16, info=b"tls13 key\x00\x04").derive(traffic_secret)
iv = HKDFExpand(algorithm=hashes.SHA256(), length=12, info=b"tls13 iv\x00\x02\x00").derive(traffic_secret)

seq = 5
nonce = bytes(a ^ b for a, b in zip(iv, (seq).to_bytes(12, "big")))
header = bytes.fromhex("1703030010")
inner = b"hello" + bytes([23])
ct = AESGCM(key).encrypt(nonce, inner, header)
pt = AESGCM(key).decrypt(nonce, ct, header)
print(pt)
```

Objective: demonstrate the TLS 1.3 nonce construction and the use of the record header as additional data. Dependencies: Python 3.11 and `cryptography`. Expected output: `b'hello\x17'`. The HkdfLabel encoding here is simplified; real TLS uses the full structure. Illustrative code, not executed here.

Common errors: reusing a nonce after a sequence number rollover, forgetting to pass the header as AAD, using a 16-byte IV, and scanning padding from the wrong end.

---

## 8. Interaction With 0-RTT

Early data uses client_early_traffic_secret and its own key and IV. It is encrypted before the server's random is known and uses a separate key space from handshake and application data. An attacker cannot make 0-RTT data appear as 1-RTT data because the keys differ.

A server that rejects early data discards the records and the client must resend the application data under application traffic keys after the handshake. RFC 8446 defines the EndOfEarlyData message to mark the boundary. See [[Replay-Protection]] and [[Session-Resumption]].

---

## 9. Summary

TLS 1.3 record protection uses AEAD with a key and IV derived from a directional traffic secret, an implicit sequence-number nonce, and the record header as additional data. A single authentication failure is fatal, key usage is bounded, and KeyUpdate rotates the secret before limits are reached. This construction removes the separate MAC and padding logic that produced many TLS 1.2 attacks.

---

## 10. Worked Example: Two Records in Sequence

Suppose the server application traffic key has been installed and the server sends two records. The derived write_iv is `0b0c0d0e0f10111213141516` and the first record has sequence number zero.

The nonce for record zero is the 12-byte IV XORed with the 12-byte representation of zero, so it equals the IV itself. The header is `17 03 03 00 10`: outer type application_data, legacy version TLS 1.2, and length 16. The inner plaintext is the five bytes of application content, the one-byte inner content type 23, and ten zero padding bytes. AEAD encryption produces ciphertext and a 16-byte tag whose total length matches the header.

The receiver decrypts with the same nonce and header as additional data. It scans from the end of the recovered inner plaintext, skips the ten zero bytes, finds the byte 23, and treats it as the real content type. If an attacker flips a bit in the outer header length, the AEAD tag check fails before any parsing occurs.

For the second record the sequence number is one, so the nonce differs in its final byte. The same key is safe because the pair (key, nonce) is unique. When the sequence number approaches the usage limit, a KeyUpdate derives a new secret, a new key and IV, and the sequence number restarts at zero. See [[Nonces-and-Challenges]] for why nonce uniqueness is mandatory.

---

## 11. Security Analysis

AEAD gives confidentiality and integrity in one primitive, which removes the composition errors that affected earlier TLS versions. In TLS 1.2 CBC suites, encryption and MAC were separate operations, and the order and padding checks created side channels. TLS 1.3 has no CBC suites, and record decryption either succeeds completely or fails.

The implicit nonce is both a strength and a responsibility. It saves bandwidth and guarantees uniqueness if state is maintained correctly. If an implementation resets the sequence number without changing keys, the same nonce is reused and AES-GCM can leak the authentication key. If a key update derives a new IV but the implementation forgets to reset the counter, records are still safe because the key changed, but sequence tracking may desynchronize.

Binding the header as additional data prevents an attacker from changing the record length or outer type. The inner content type is encrypted so an observer cannot tell whether a record carries handshake data, application data, or an alert. Padding hides exact lengths only to the granularity of the chosen padding; TLS does not hide timing or total traffic volume.

The record layer provides no replay protection by itself beyond the implicit sequence number within one connection and key generation. Across connections, freshness comes from the handshake secrets. 0-RTT is the exception because its keys do not depend on a fresh server contribution; see [[Replay-Protection]].

---

## 12. Troubleshooting and Common Errors

| Symptom | Likely cause | Fix |
|---|---|---|
| bad_record_mac after a KeyUpdate | Sides updated at different times | Check KeyUpdate ordering and request_update handling |
| Decryption fails on first record | Wrong IV or sequence start | Confirm both start at zero with the installed key |
| Inner type parsed incorrectly | Padding scan started from the front | Scan backwards for the first nonzero byte |
| AAD mismatch | Header bytes changed or omitted | Pass the exact five-byte header to AEAD |
| Performance surprise on mobile | AES hardware unavailable | Prefer ChaCha20-Poly1305 suites |

Test with local lab certificates and Wireshark key logging as described in [[TLS-Configuration-and-Testing]]. Never reuse a recorded nonce in a real connection, and never treat a decryption failure as recoverable.

---

## 13. Frequently Asked Questions

Why is the record header authenticated as additional data? So an attacker cannot change the length or outer content type without invalidating the tag. The header is not encrypted because the receiver needs it to locate the record, but it is covered by authentication.

Where is the real content type? Inside the encrypted inner plaintext, as the last nonzero byte before optional padding. The outer type is always application_data for protected records.

Why is the nonce implicit instead of transmitted? It saves bytes and guarantees uniqueness under a fixed key, because both sides derive it from a sequence number. A transmitted nonce would have to be validated and could be manipulated.

What happens if a single record fails authentication? The connection is closed with a fatal alert. TLS 1.3 does not retry or skip records. This is deliberate and removes padding-oracle behavior.

When does the sequence number reset? When a new traffic key is installed, either at a handshake phase change or after KeyUpdate. Resetting it with the same key would be a catastrophic nonce reuse.

How many records can one key protect? RFC 8446 sets limits; for AES-GCM the commonly cited bound is 2^24.5 records. RFC 9846 makes key update before the limit a MUST and limits the number of KeyUpdate messages.

Can 0-RTT data be mistaken for application data? No. It is protected with a different key derived from the early secret. The server can tell which generation it is decrypting.

Does AEAD hide record lengths? Not completely. The outer length is visible. Padding in the inner plaintext can obscure small differences, but traffic analysis remains possible.

---

## 14. Review Questions

1. Write the nonce formula for a TLS 1.3 record. write_iv XOR left-padded sequence number.

2. Which bytes are passed as additional data? The five-byte outer header: content type, legacy version, and length.

3. How does the receiver find the inner content type? It scans backwards for the first nonzero byte after decryption.

4. Why must a sequence number never repeat under one key? AEAD security fails, and for GCM the authentication key can be recovered.

5. What changes after a KeyUpdate? A new traffic secret, key, and IV are derived, and the sequence number restarts.

---

## 15. Additional Questions

Can two records share a nonce if they use different keys? Yes. Uniqueness is required per key, not globally. Phase changes and KeyUpdate provide new keys, so nonce reuse across phases is harmless.

Why does TLS 1.3 not transmit an explicit nonce? Because the implicit sequence number is smaller on the wire and cannot be tampered with. An explicit nonce would need its own validation rules.

What is the role of padding in the inner plaintext? It obscures the exact content length and allows records to be aligned to block sizes where useful. It does not defeat traffic analysis of total volume or timing.

How does a receiver know when to expect a key update? A KeyUpdate message is sent as a handshake message under the current application keys. After processing it, both sides derive the next generation. The receiving side must not accept old-generation records afterward.

Are CCM and CCM-8 handled the same way? They use the same record structure and nonce construction, but shorter tags in the CCM-8 profile. Follow the algorithm-specific limits in RFC 8446.

Where do I verify nonce construction in a real stack? With a local server, key logging, and a packet capture that shows record sequence numbers. See [[TLS-Configuration-and-Testing]].

---

## References

- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF, 2018. Original specification, obsoleted by RFC 9846. Accessed 2026-11-24.
- [RFC 9846: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc9846) — IETF, July 2026. Current specification, backward-compatible minor update of RFC 8446. Accessed 2026-11-24.
- [RFC 5116: An Interface and Algorithms for Authenticated Encryption](https://www.rfc-editor.org/rfc/rfc5116) — IETF, 2008. Accessed 2026-11-24.
- [RFC 9325: Recommendations for Secure Use of Transport Layer Security and Datagram Transport Layer Security](https://www.rfc-editor.org/rfc/rfc9325) — IETF, 2022. Accessed 2026-11-24.
- [RFC 5869: HMAC-based Extract-and-Expand Key Derivation Function (HKDF)](https://www.rfc-editor.org/rfc/rfc5869) — IETF, 2010. Accessed 2026-11-24.
- [Python cryptography AEAD documentation](https://cryptography.io/en/latest/hazmat/primitives/aead/) — Python Cryptographic Authority, current. Accessed 2026-11-24.
