---
title: Protocol Messages
aliases:
  - Message Formats
  - Wire Format
tags:
  - cryptography
  - protocols
  - encoding
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Protocol Messages

> [!info]+ Key idea
>
> A protocol message is a byte structure with a precise meaning assigned to every field. Ambiguous encodings, unchecked lengths, and fields left out of the transcript are three of the most common ways a correct cryptographic design becomes a broken implementation.

---

> [!note]+ Standards status
>
> TLS 1.3 was originally specified in RFC 8446 (August 2018). The current specification is RFC 9846 (July 2026), a backward-compatible minor update that keeps the version number 1.3 and obsoletes RFC 8446. Among other clarifications, RFC 9846 forbids reusing key shares between connections, forbids negotiating TLS 1.0 and TLS 1.1, makes a key update before the usage limit a MUST, limits the number of KeyUpdate messages, adds the general_error alert, and replaces the term master secret with main secret. Section numbers quoted from RFC 8446 correspond to the same material in RFC 9846.

## 1. Messages Are the Protocol's Interface

The security of a protocol lives in its messages. Every property must be carried by some field and checked by some receiver. If a value matters to security but is not transmitted or authenticated, the protocol cannot enforce it.

Protocol messages usually combine four kinds of fields.

- Identifiers say what the message is and which version of the protocol it belongs to.
- Parameters carry the security-relevant values: random nonces, key shares, cipher suite lists, algorithm identifiers, and certificates.
- Results carry proofs such as signatures, MACs, or verify_data.
- Control fields say how the message fits into the flow: sequence numbers, fragment lengths, and flags.

A well-designed message leaves no room for interpretation. The receiver should be able to parse it without guessing where one field ends and the next begins.

---

## 2. Encoding Rules

### 2.1 Fixed-Length Fields

A fixed-length field has a size known in advance. TLS random values are exactly 32 bytes. AES-GCM tags are 16 bytes in TLS. Fixed lengths are ideal because the parser knows exactly how many bytes to consume and the field cannot be extended by an attacker.

### 2.2 Length-Prefixed Fields

Variable-length data is encoded with a length field. TLS uses one, two, three, or four bytes of length depending on the maximum size of the vector. The presented language in RFC 8446 writes this as `opaque data<0..2^16-1>`, meaning a vector whose length is encoded in two bytes.

Length fields must be checked against the actual remaining bytes and against a sensible maximum. A length that claims 65,535 bytes in a record that contains 10 bytes is an error, not a reason to allocate 65,535 bytes. Failure to check is a classic buffer over-read and was a root cause of Heartbleed.

### 2.3 Enumerated Values and Reserved Ranges

Algorithms are identified by numbers. TLS uses 16-bit cipher suite values and 16-bit extension types. IANA maintains the registries, updated for TLS 1.3 by RFC 8447. A receiver must treat unknown values as errors when the value is critical, or ignore them when the specification says they are optional. Silently substituting a different algorithm is never acceptable.

> [!warning]+ Never downgrade silently
>
> If a client offers only cipher suites the server does not support, the server must abort. Choosing a weaker suite that happens to be available is precisely the behavior downgrade attacks rely on. See [[Downgrade-Attacks]].

### 2.4 Canonical Encoding

If a value can be encoded in more than one way, an attacker can exploit the difference. A signature might verify over one byte encoding while the application interprets another. Protocols therefore mandate a canonical (single, unique) encoding.

TLS encodes integers in network byte order, also called big-endian. A 32-bit value of 16909060 is encoded as the bytes `01 02 03 04`. Elliptic-curve points in TLS 1.3 use a single uncompressed point format per curve, removing the old point-format negotiation that could be manipulated.

---

## 3. Type-Length-Value and Extensions

An extension is a self-contained block with a type, a length, and a value.

```text
struct {
    ExtensionType extension_type;   /* two bytes */
    opaque extension_data<0..2^16-1>;
} Extension;
```

This design is powerful because new features can be added without changing the base message. TLS 1.3 depends on extensions for almost everything important: supported_versions, key_share, signature_algorithms, psk_key_exchange_modes, pre_shared_key, and early_data. See [[TLS-Extensions]].

The same flexibility creates risks.

- An old implementation may ignore an extension that carries a security-critical instruction. TLS 1.3 avoids this by making the version itself an extension, so an old server cannot mistake a TLS 1.3 ClientHello for a TLS 1.2 one.
- An extension may be sent in the wrong message. RFC 8446 specifies exactly which extensions are legal in ClientHello, ServerHello, EncryptedExtensions, and so on. A receiver must reject misplaced extensions.
- Duplicate extensions are generally forbidden. Accepting the first or last of two conflicting values lets an attacker choose which one a parser sees.

---

## 4. Messages, Flights, and Record Protection

It is useful to distinguish a handshake message from the record that carries it. A handshake message is a logical unit such as ClientHello or Finished. A record is the transport container. TLS may split one handshake message across several records or combine several small handshake messages into a single record.

Each handshake message begins with a one-byte type and a three-byte length. The type values in TLS 1.3 include client_hello(1), server_hello(2), encrypted_extensions(8), certificate(11), certificate_verify(15), finished(20), and new_session_ticket(4).

Record protection changes at the handshake boundary. In a TLS 1.3 connection:

- ClientHello and ServerHello are sent in cleartext records.
- Everything from EncryptedExtensions onward is carried in records protected with handshake traffic keys.
- After both Finished messages, application data uses application traffic keys.

A packet capture therefore shows readable handshake types only for the first two messages. The encrypted handshake messages appear as application_data records, which is why a naive Wireshark filter can make a TLS 1.3 handshake look almost empty. See [[AEAD-in-TLS]] and [[TLS-Handshake]].

---

## 5. The Transcript

The transcript is the concatenation of handshake messages, including their type and length headers, but excluding record headers. Because each message carries its own length, the concatenation is unambiguous.

TLS computes a transcript hash with the cipher suite's hash function. That hash is used as context in Derive-Secret, as the data signed by CertificateVerify, and as the input to the Finished MAC. The exact contexts are:

- handshake traffic secrets use the hash of ClientHello through ServerHello;
- application traffic secrets use the hash of ClientHello through the server Finished;
- the resumption master secret uses the hash through the client Finished;
- CertificateVerify signs a hash of the handshake up to but not including CertificateVerify itself.

This chain means each later check covers everything before it. An attacker who changes one early byte must also make every later MAC and signature still verify, which is infeasible without the keys.

> [!note]+ Why record headers are excluded
>
> Record boundaries depend on implementation choices such as fragmentation and maximum record size. Including them in the transcript would make the hash depend on details that are not part of the protocol semantics. The handshake message bytes, by contrast, are fixed by the specification.

---

## 6. Parsing Safely

Parsing untrusted bytes is where most implementation vulnerabilities live. A safe parser follows a strict discipline.

1. Check that at least the fixed header bytes are available.
2. Read the type and length fields.
3. Check that the declared length is within the allowed range and does not exceed the bytes available.
4. Only then decode the body.
5. Reject trailing bytes that the specification does not allow.
6. Never allocate a buffer based solely on an attacker-supplied length without an upper bound.

In Python, a small parser for TLS-style vectors illustrates the pattern. This is educational code for understanding encodings, not a TLS implementation.

```python
import struct


def read_vector(data: bytes, offset: int, length_bytes: int):
    """Read a length-prefixed vector and return (payload, new_offset)."""
    if offset + length_bytes > len(data):
        raise ValueError("truncated length field")
    length = int.from_bytes(data[offset:offset + length_bytes], "big")
    offset += length_bytes
    if length > len(data) - offset:
        raise ValueError("vector longer than remaining input")
    return data[offset:offset + length], offset + length


raw = b"\x00\x03abc" + b"\x00\x01X"
first, pos = read_vector(raw, 0, 2)
second, pos = read_vector(raw, pos, 2)
print(first, second)  # b'abc' b'X'
```

Objective: show how a length prefix is validated before use. The function rejects truncated input and over-long vectors before slicing. Dependencies: Python 3.11 or later, standard library only. The printed output is illustrative and was not executed in this note. In production, use a maintained TLS library rather than a hand-written parser; the code exists only to make the safety checks visible.

Common errors include using signed integers for lengths, forgetting network byte order, and accepting zero-length values where the specification requires at least one element.

---

## 7. Message Ordering and State

A message that is valid in isolation can be invalid in context. TLS enforces order strictly. Receiving ServerHello before ClientHello, or CertificateVerify before Certificate, must produce an unexpected_message alert. See [[Protocol-State-Machines]].

Order matters for security because each message is interpreted using state created by earlier ones. CertificateVerify is verified with the public key from the Certificate message. Finished is verified with a key derived from secrets established by the Hello exchange. If order were flexible, an attacker could mix messages from different connections.

HelloRetryRequest is a deliberate exception with careful transcript rules. If the server cannot accept the client's key share, it sends HelloRetryRequest instead of ServerHello. The client sends a second ClientHello. The transcript is not reset: it includes the first ClientHello, the HelloRetryRequest, and the second ClientHello, with a synthetic message_hash used to compress the first ClientHello. This detail prevents downgrade or omission of the first flight.

---

## 8. Privacy of Message Contents

Cleartext fields leak information. In TLS 1.2 an observer could read the certificate, the list of supported cipher suites, and session tickets. TLS 1.3 encrypts all messages after ServerHello, so an observer sees the ClientHello, the ServerHello, and encrypted record lengths.

The ClientHello still exposes SNI in ordinary deployments, along with IP addresses and traffic patterns. Encrypted client hello is an active standardization area; treat it as evolving rather than as a settled recommendation. The general design rule remains: do not put long-lived identifiers in cleartext unless there is no alternative.

---

## 9. Summary

Messages are the concrete form of a protocol's security claims. Fixed and length-prefixed encodings must be unambiguous, enumerations must be validated, and extensions must be constrained to the correct messages. The transcript ties messages together by hashing their exact bytes, and strict ordering prevents cross-connection mixing. Most implementation failures occur at the parsing boundary, so length checks and canonical encodings are security features, not housekeeping.

---

## References

- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF, 2018. Original specification, obsoleted by RFC 9846. Accessed 2026-11-24.
- [RFC 9846: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc9846) — IETF, July 2026. Current specification, backward-compatible minor update of RFC 8446. Accessed 2026-11-24.
- [RFC 8447: IANA Registry Updates for TLS and DTLS](https://www.rfc-editor.org/rfc/rfc8447) — IETF, 2018. Accessed 2026-11-24.
- [RFC 9325: Recommendations for Secure Use of Transport Layer Security and Datagram Transport Layer Security](https://www.rfc-editor.org/rfc/rfc9325) — IETF, 2022. Accessed 2026-11-24.
- [RFC 5116: An Interface and Algorithms for Authenticated Encryption](https://www.rfc-editor.org/rfc/rfc5116) — IETF, 2008. Accessed 2026-11-24.
- [Python documentation: struct](https://docs.python.org/3/library/struct.html) — Python Software Foundation, current. Accessed 2026-11-24.
