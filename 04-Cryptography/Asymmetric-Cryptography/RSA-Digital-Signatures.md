---
title: RSA Digital Signatures
aliases:
  - RSA Signatures
  - RSASSA
tags:
  - cryptography
  - asymmetric
  - rsa
  - signatures
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# RSA Digital Signatures

> [!info]+ Key idea
>
> An RSA digital signature is produced by applying the private exponent to an encoded hash of a message and verified by applying the public exponent. The encoding scheme, hash function, and strict verification determine whether the result provides real authenticity and non-repudiation.

## Signing with RSA

RSA signatures reuse the same mathematical operation as RSA decryption, with the roles of the values changed. RFC 8017 defines two primitives:

- RSASP1, the signature primitive: $s = m^d \bmod n$, where $m$ is a message representative derived from an encoded hash.
- RSAVP1, the verification primitive: $m = s^e \bmod n$, where $s$ is a signature representative.

As with encryption, the primitive is not a secure signature scheme on its own. A secure scheme adds an encoding method that binds the hash to the key and provides domain separation. See [[RSA-PSS]] and [[RSA-Padding]].

The direction of use is the opposite of encryption: signing uses the private key and verification uses the public key. This is what makes signatures publicly verifiable and non-repudiating. See [[Digital-Signatures]] and [[Public-and-Private-Keys]].

## The complete signing and verification flow

1. Hash the message with an approved hash function, normally SHA-256 or SHA-512: $h = H(M)$.
2. Encode the hash with the chosen scheme, such as EMSA-PSS or EMSA-PKCS1-v1_5, producing an encoded message $EM$ whose length is tied to the modulus.
3. Convert $EM$ to an integer $m$ with OS2IP.
4. Compute the signature representative $s = m^d \bmod n$, optionally using CRT acceleration with $d_P$, $d_Q$, and $q_{Inv}$.
5. Convert $s$ to a fixed-length octet string $S$ with I2OSP.

Verification reverses the process:

1. Check that the signature has exactly $k$ octets.
2. Convert $S$ to an integer $s$ and reject if $s \ge n$.
3. Compute $m = s^e \bmod n$ with the public exponent.
4. Convert $m$ to the encoded message $EM$.
5. Reconstruct the expected encoding from the received message and compare it exactly with $EM$. Accept only if they match.

Step 5 is critical. A verifier that merely searches for the hash somewhere in the recovered block, or that accepts trailing bytes, can be fooled by a forged encoding. Historical forgery attacks against lax PKCS #1 v1.5 verifiers exploited precisely this mistake. See [[RSA-Attacks]].

```mermaid
flowchart TD
    subgraph Signing["Signing side"]
        MSG["Message M"] --> HASH["Hash with SHA-256"]
        HASH --> ENC["Encode with EMSA-PSS or EMSA-PKCS1-v1_5"]
        SALT["Random salt for PSS"] --> ENC
        PRIV["Private key d or CRT values"] --> RSASP["s equals m to the power d mod n"]
        ENC --> RSASP
        RSASP --> SIG["Signature S"]
    end
    SIG --> VERIFY["Verification side"]
    MSG --> VERIFY
    PUB["Public key n and e"] --> RSAV["m equals s to the power e mod n"]
    SIG --> RSAV
    RSAV --> DECODE["Recover encoded message EM"]
    DECODE --> COMPARE["Reconstruct expected encoding and compare exactly"]
    MSG --> COMPARE
    COMPARE --> RESULT["Valid or invalid"]
```

## Signature schemes in RFC 8017 and FIPS 186-5

RFC 8017 defines RSASSA-PSS and RSASSA-PKCS1-v1_5. FIPS 186-5 approves both for signature generation, with conditions on parameters. Current practice strongly prefers PSS where the protocol permits it. See [[RSA-PSS]] for the PSS construction and [[PKCS-Standards]] for the standard's place in the PKCS family.

The hash function must be appropriate for signatures. SHA-256 and SHA-512 are current choices; SHA-1 is deprecated for new signatures because of collision attacks, and MD5 is obsolete. A collision in the hash function would allow an attacker to obtain a signature on one message and apply it to another. See [[SHA-2]], [[SHA-1]], and [[Collision-Attacks]].

## Key usage and key separation

An RSA key intended for signing should be generated and labelled for that purpose. X.509 certificates carry a key usage extension with the digitalSignature bit and an extended key usage extension that may specify code signing, email protection, or server authentication. A relying party must check that the certificate permits the intended use before trusting a signature. See [[Public-Key-Certificates]].

RFC 8017 discourages using the same RSA key pair for both encryption and signature schemes. Reasons include:

- A weakness in one scheme can compromise the other.
- Security proofs for one scheme may not cover combined use.
- Revocation and operational policies differ between uses.
- Key protection requirements differ: a code-signing key may be kept offline, while a TLS signing key is online.

In practice, organisations maintain separate keys and certificates for TLS server authentication, code signing, email signing, and document signing. See [[Key-Pairs]] for lifecycle guidance.

## Library example: signing with PSS and PKCS #1 v1.5

The following example shows both RFC 8017 signature schemes using the same key pair, which is acceptable for demonstration but not recommended for production key separation.

```python
from cryptography.hazmat.primitives import hashes
from cryptography.hazmat.primitives.asymmetric import padding, rsa

private_key = rsa.generate_private_key(public_exponent=65537, key_size=2048)
public_key = private_key.public_key()
message = b"important document contents"

pss = padding.PSS(
    mgf=padding.MGF1(hashes.SHA256()),
    salt_length=padding.PSS.MAX_LENGTH,
)
sig_pss = private_key.sign(message, pss, hashes.SHA256())
public_key.verify(sig_pss, message, pss, hashes.SHA256())
print("PSS valid")

v15 = padding.PKCS1v15()
sig_v15 = private_key.sign(message, v15, hashes.SHA256())
public_key.verify(sig_v15, message, v15, hashes.SHA256())
print("PKCS1v1.5 valid")

print("signature lengths:", len(sig_pss), len(sig_v15))
```

Objective: create and verify signatures with both schemes, and show that signature length equals the modulus length.

Dependencies: Python 3.11 or later with `pip install cryptography`.

Important parts: PSS requires an MGF and a salt length; `MAX_LENGTH` selects the largest salt permitted by the modulus and hash. PKCS #1 v1.5 requires only a padding object. The hash argument to `sign` and `verify` must be consistent with the padding configuration.

Expected output: both signatures verify, and each is 256 octets for a 2048-bit modulus.

Common errors: changing the salt length between signing and verification, using a different hash on the two sides, and treating a signature as a fixed public value when PSS makes it randomised.

Security properties: PSS has a tight security reduction; v1.5 is deterministic and depends on strict verification. Production limitations: the example does not bind the signature to an identity or certificate, does not protect the private key in hardware, and demonstrates two schemes with one key for teaching purposes only.

## What a signature does and does not prove

A valid RSA signature proves that the holder of the corresponding private key produced an encoding of that exact message hash. It does not, by itself, prove:

- That the key belongs to a particular person or organisation. That requires a certificate and chain validation, described in [[Public-Key-Infrastructure]].
- That the message is true or safe. It only proves integrity and origin.
- That the signer voluntarily agreed to the content. Legal non-repudiation depends on key control, policy, and law; see [[Non-Repudiation]].
- That the signature is fresh. An old valid signature can be replayed unless the message includes a timestamp, nonce, or context string.

Protocols address the last point by signing a transcript that includes nonces, identities, and version numbers. TLS 1.3 signs a hash of the handshake transcript, preventing a signature from one session being reused in another. See [[TLS-Handshake]].

## RSA signatures in real systems

- X.509 certificates: a CA signs the certificate's DER encoding with its private key, binding a public key to a subject. See [[Certificate-Authorities]].
- TLS handshakes: the server signs the transcript to prove possession of the private key matching its certificate.
- Code signing: a vendor signs a hash of a binary or package; an operating system verifies before installation.
- Email: S/MIME and OpenPGP sign messages so recipients can verify origin and integrity.
- Package managers: repository metadata is signed so clients can detect tampering.
- Document formats: PDF and office documents embed signatures over canonical encodings of the content.

Each of these systems must define exactly what bytes are signed. Ambiguity in the signed structure has led to attacks where a parser interprets a document differently from the signing tool.

## Malleability and canonical encodings

A signature is malleable if an attacker can transform it into a different valid signature on the same message. PSS signatures are randomised, so many valid signatures exist, but the scheme's encoding is well defined and a verifier reconstructs it exactly. PKCS #1 v1.5 signatures are deterministic, but lax verifiers have accepted variants with extra bytes or non-canonical padding, enabling forgery.

The lesson generalises beyond RSA: sign a canonical encoding of a structured message, include algorithm identifiers and context, and make verification strict. Signature malleability affected early Bitcoin transactions because ECDSA signatures could be transformed while remaining valid, changing transaction identifiers. See [[ECDSA]].

## Common mistakes

- Using a deprecated hash such as MD5 or SHA-1 for new signatures.
- Signing raw data without hashing, or using a scheme whose input limit is exceeded.
- Accepting signatures whose encoding is not exactly the expected canonical form.
- Reusing a signing key across purposes without key usage constraints.
- Ignoring certificate validity, revocation, or usage extensions during verification.
- Allowing an attacker to choose what is signed without context binding, enabling cross-protocol replay.

## Summary

RSA signatures apply the private exponent to an encoded message hash and verify with the public exponent. PSS is the preferred scheme because of its randomised encoding and strong security reduction; PKCS #1 v1.5 remains widely deployed but requires strict verification. Signatures prove possession of a key and integrity of the signed bytes, not identity or truth, so certificates and context binding are essential. The next notes examine the security of RSA as a whole and the attacks that have targeted it.

## References

- [RFC 8017: PKCS #1 RSA Cryptography Specifications Version 2.2](https://www.rfc-editor.org/rfc/rfc8017) — K. Moriarty et al., IETF, 2016. Accessed 2026-11-24.
- [FIPS 186-5: Digital Signature Standard (DSS)](https://csrc.nist.gov/pubs/fips/186-5/final) — National Institute of Standards and Technology, 2023. Accessed 2026-11-24.
- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — E. Rescorla, IETF, 2018. Accessed 2026-11-24.
- [RFC 5280: Internet X.509 Public Key Infrastructure Certificate and CRL Profile](https://www.rfc-editor.org/rfc/rfc5280) — D. Cooper et al., IETF, 2008. Accessed 2026-11-24.
- [Python cryptography documentation: Signing and verification](https://cryptography.io/en/latest/hazmat/primitives/asymmetric/rsa/#signing) — Python Cryptographic Authority, current. Accessed 2026-11-24.
- [Handbook of Applied Cryptography, Chapter 11](https://cacr.uwaterloo.ca/hac/) — Alfred Menezes, Paul van Oorschot, and Scott Vanstone, CRC Press, 1996. Accessed 2026-11-24.
