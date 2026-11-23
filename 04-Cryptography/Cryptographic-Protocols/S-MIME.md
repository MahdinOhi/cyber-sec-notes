---
title: S/MIME
aliases:
  - Secure MIME
  - S/MIME Version 4
tags:
  - cryptography
  - protocol
  - email
  - certificates
type: protocol
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# S/MIME

> [!info]+ Key idea
>
> S/MIME applies the Cryptographic Message Syntax to email, using X.509 certificates for key distribution and CMS SignedData and EnvelopedData structures for signatures and encryption. Its trust model is hierarchical, so a recipient validates the sender's certificate chain before trusting a signature.

## Purpose and scope

S/MIME, Secure/Multipurpose Internet Mail Extensions, provides digital signatures and encryption for MIME messages. Version 4.0 is specified in RFC 8551 for the message format and RFC 8550 for certificate handling, published in 2019. Earlier versions were defined in RFC 2633 and RFC 5751. The underlying Cryptographic Message Syntax is RFC 5652, and SHA-2 usage in CMS is specified in RFC 5754.

The email ecosystem and the comparison with OpenPGP are in [[Secure-Email]] and [[OpenPGP]]. This note explains the S/MIME-specific cryptography: certificate requirements, CMS structures, the two signing modes, algorithm choices, and the failure modes that arise from PKI dependence and legacy ciphers.

## Architecture, participants, and certificate requirements

The participants are the sender, the recipient, and the certificate authorities that issue and revoke their certificates. An S/MIME certificate contains an email address or other identifier, a public key, an extended key usage extension marking it for email protection, and a key usage extension permitting digital signature and, where the same key is used for encryption, key encipherment or key agreement. Many deployments issue separate signing and encryption certificates to different keys, which is better practice because it limits the damage from key compromise.

Certificate discovery is usually through an attachment, a corporate directory, or a published certificate in the recipient's sent mail. S/MIME version 3 and later allow a certificate to be included in a signed message, so the recipient can obtain it directly. Validation still requires a chain to a trust anchor and a revocation check through CRL or OCSP.

```mermaid
flowchart TD
    A["Sender obtains recipient S/MIME certificate"] --> B["Generate random content encryption key"]
    B --> C["Encrypt MIME content with AES-GCM"]
    C --> D["Encrypt content key with recipient public key"]
    D --> E["Sign content attributes with sender private key"]
    E --> F["Assemble CMS EnvelopedData and SignedData"]
    F --> G["Recipient validates sender chain, verifies signature, decrypts"]
```

The diagram shows the two operations as independent. A message may be signed only, encrypted only, or both. When both are used, the recommended order is to sign first and then encrypt, so that the signature is also protected from observers.

## CMS structures and message formats

CMS defines several content types. SignedData contains the content, a set of SignerInfo structures, certificates, and CRLs. Each SignerInfo contains the digest algorithm, signed attributes, a signature over those attributes, and optional unsigned attributes. The signed attributes normally include `contentType` and `messageDigest`, which bind the signature to the exact content, plus `signingTime` and `smimeCapabilities` advertising supported algorithms.

EnvelopedData contains encrypted content and one RecipientInfo structure per recipient. Each RecipientInfo carries the content encryption key wrapped with that recipient's public key, either through RSA key transport or through ECDH with a key derivation step. EncryptedData uses a key agreed out of band and is less common in email.

Two presentation forms exist. The application/pkcs7-mime media type produces an opaque CMS object. The multipart/signed form produces a human-readable body plus a detached signature in a separate part, which is useful when some recipients cannot process S/MIME. Encrypted messages always use an opaque container.

Many implementations add a compressed-data layer before encryption. Compression can reduce bandwidth but interacts badly with encryption of attacker-controlled input, so it should be used cautiously.

## Cryptographic primitives and algorithm selection

Modern S/MIME uses AES-128 or AES-256 in GCM mode for content encryption, RSA-OAEP or ECDH for key wrapping, and RSA-PSS, ECDSA, or EdDSA for signatures with SHA-256 or SHA-512 digests. RFC 8551 requires support for AES-GCM and SHA-256 and deprecates older algorithms.

Legacy algorithms still appear in archived mail and in old systems. RC2, 3DES, IDEA, MD5, and SHA-1 signatures should be treated as insecure. RC2 in particular is no longer acceptable for new data. RSA with PKCS#1 v1.5 encryption is vulnerable to chosen-ciphertext attacks such as Bleichenbacher's when used by a decryption oracle, which is why RSA-OAEP is the correct choice for new messages.

The content-encryption key is random and used for one message only. If AES-GCM is used, the nonce must never repeat with the same key, which is straightforward when the key is fresh for each message. Reusing a key across messages and nonces would destroy the security of GCM, so the one-key-per-message rule is not optional.

## Key establishment, authentication, and trust model

There is no interactive key exchange. The sender obtains the recipient's certificate and wraps a fresh symmetric key with the recipient's public key. That means there is no forward secrecy for the message content: an attacker who records the message and later steals the recipient's private key can decrypt it. This is a fundamental difference from the ratcheted protocols in [[Signal-Protocol-Fundamentals]].

Authentication is provided by the sender's signature and by the certificate chain. A recipient who skips chain validation or ignores revocation can be fooled by a certificate issued to the same email address by an untrusted CA. In enterprise deployments, a private CA with strict issuance controls mitigates this risk. In public deployments, the number of CAs that can issue email certificates is large, which broadens the trust surface.

The trust model is hierarchical and centrally administered. Revocation is available in principle through CRL distribution points and OCSP responders, but many mail clients do not check revocation reliably or work offline. Short certificate lifetimes reduce the window in which a revoked key can be misused.

## Encryption, integrity, and replay protection

Encryption covers the MIME content, including attachments. Headers such as Subject, To, and From are not encrypted because mail servers need them for routing. Some implementations offer a "protected headers" extension that moves a copy of the subject into the encrypted part, but support is not universal.

Integrity comes from the signature, which covers the messageDigest attribute and therefore the exact content. An attacker who changes a byte of the ciphertext will cause signature or decryption verification to fail. When a message is signed and encrypted, signature verification should happen only after decryption and under the same trust decision; presenting an unverified signature as valid is a common user-interface error.

Replay protection is absent. The `signingTime` attribute is not cryptographically fresh: anyone who receives a signed message can replay it verbatim. A signed invoice or instruction can be resent later and still verify. Applications that need freshness must add their own challenge or nonce inside the signed content.

## Security assumptions and common attacks

S/MIME assumes the CA hierarchy is trustworthy, revocation information is available when needed, private keys are protected, and clients correctly handle cryptographic errors. It assumes the recipient actually verifies signatures rather than merely displaying a "signed" badge derived from unverified metadata.

The EFAIL attacks of 2018 showed what happens when implementations mishandle decryption failures. By modifying a CBC-based ciphertext and injecting HTML, an attacker could cause some clients to exfiltrate recovered plaintext through a crafted URL. AEAD modes and careful error handling are the defences. Clients should never render attacker-controlled HTML from a message that failed verification.

Key substitution is less acute than in OpenPGP because certificates bind an email address, but it is not eliminated: a user may hold multiple valid certificates, and a client that picks the wrong one may encrypt to an obsolete key. Algorithm downgrade is possible if a client accepts legacy ciphers from an old contact. Finally, the lack of forward secrecy means that archived encrypted mail becomes readable if a private key leaks years later.

## Defensive configuration and practical implementation

A hardened S/MIME deployment issues separate signing and encryption certificates, uses AES-256-GCM with RSA-OAEP or ECDH and RSA-PSS or ECDSA with SHA-256 or stronger, enforces chain and revocation checks, and disables legacy algorithms. Users should verify the fingerprint of a new contact's certificate out of band at least once.

The following OpenSSL commands illustrate signing, encrypting, verifying, and decrypting. They use illustrative filenames and local test certificates; no real key material is shown:

```bash
openssl smime -sign -in message.txt -out signed.eml -text \
  -signer sender-cert.pem -inkey sender-key.pem -md sha256

openssl smime -verify -in signed.eml -CAfile ca-cert.pem \
  -out verified.txt -purpose any

openssl smime -encrypt -in message.txt -out encrypted.eml \
  -aes-256-gcm recipient-cert.pem

openssl smime -decrypt -in encrypted.eml -out decrypted.txt \
  -inkey recipient-key.pem -recip recipient-cert.pem
```

The `-md sha256` flag selects the digest for the signature. The `-aes-256-gcm` flag selects AEAD content encryption. The verification command's exit status and the absence of an error are the meaningful results; the `.eml` output is just the wire format.

## Signed attributes and what they actually bind

The S/MIME signature is not computed directly over the message bytes. It is computed over a DER-encoded set of signed attributes, which must include `contentType` and `messageDigest`. The messageDigest is the hash of the content, so including it binds the signature to the exact body. The contentType attribute binds the signature to a particular CMS content type, preventing an attacker from transplanting a signature from one structure into another.

Optional signed attributes include `signingTime`, `smimeCapabilities`, and `signingCertificate` or its version 2 form. The signing-certificate attribute is a important defence: it identifies the exact certificate used, usually by hashing it, so a verifier cannot be tricked into using a different certificate with the same subject name. Without it, an attacker who controls another certificate for the same email address might substitute it during validation.

Unsigned attributes sit outside the signature and are not authenticated. Countersignatures and signing-time tokens may appear here. A verifier must not treat an unsigned attribute as proof of anything. Confusing signed and unsigned attributes is a classic CMS implementation bug.

The signingTime attribute deserves a warning. It is chosen by the signer and is not a trusted timestamp. A signer can backdate or forward-date it, and a verifier that uses it alone for freshness can be deceived. A trusted timestamp token from a time-stamping authority, placed as an unsigned attribute and separately verified, is the correct mechanism when non-repudiation with time matters.

## Certificate lifecycle and enterprise deployment

Enterprise S/MIME deployment usually includes an enrolment process that proves control of a mailbox before issuing a certificate, a directory that publishes certificates for automatic discovery, and a revocation service. Hardware-backed keys, either on smart cards or on a Trusted Platform Module, prevent private-key export and make credential theft much harder. When keys are non-exportable, losing the hardware means losing the ability to decrypt old mail, so a key-escrow or recovery process must be designed deliberately.

Certificate rollover follows the same logic as other PKI systems. A new encryption certificate is issued and published before the old one expires. Old certificates remain in the directory for at least as long as archived messages that were encrypted to them might be read. Sending clients should automatically fetch the newest certificate for a recipient, but they must validate its chain and check its extended key usage rather than simply taking the first certificate returned.

Revocation is the weakest link. CRLs can be large and stale, and OCSP requires network access at verification time. Many clients therefore cache a positive validation result and never check again. A practical mitigation is to keep encryption certificate lifetimes moderate and to design the directory so that a revoked certificate is removed quickly. Short-lived certificates issued automatically reduce reliance on revocation entirely.

Interoperability testing matters more than algorithm theory in S/MIME. Different clients disagree about which digest to use for RSA signatures, whether to include a signingCertificate attribute, and how to handle multipart versus opaque signed messages. A deployment should test signing and verification across every client in use before rollout, and should treat a verification failure as a hard error rather than displaying the message as if it were verified.

## A complete sign-then-encrypt workflow

The recommended order for a message that needs both properties is to sign first and then encrypt the signed result. Alice's client computes the digest of the MIME body, builds SignedData with the required attributes, signs with her private key, and attaches her certificate chain. It then treats the whole SignedData object as the content to be encrypted, generates a fresh AES content-encryption key, wraps that key for Bob using RSA-OAEP or ECDH, and produces EnvelopedData. The final message is an application/pkcs7-mime entity containing the EnvelopedData.

Bob's client reverses the order. It identifies the RecipientInfo that matches one of its private keys, unwraps the content-encryption key, decrypts the content, and only then processes the SignedData. It builds the certificate chain from the attached certificates and local trust anchors, checks validity dates and key usage, checks revocation if available, verifies that the signing certificate is authorised for email protection, and finally verifies the signature over the signed attributes. Only after all of those steps should the body be displayed as trusted.

Sign-then-encrypt has a useful property: the signature remains available to Bob after decryption even if the transport strips other metadata. Encrypt-then-sign would leave the signature visible to outsiders and would let an attacker strip it without breaking encryption, which is why it is generally avoided.

A frequent implementation error is to treat a valid signature as proof that the message was encrypted to the current user. Those are independent checks. Another is to accept a certificate whose key usage permits only key agreement when the message used RSA key transport. Certificate validation must match the algorithm actually used.

## Comparison with OpenPGP at the primitive level

S/MIME and OpenPGP can provide equivalent confidentiality and integrity when both use modern algorithms. The differences are structural. S/MIME carries a chain to a CA and relies on path validation; OpenPGP carries certifications and relies on local trust decisions. S/MIME uses CMS content types; OpenPGP uses its own packet grammar. S/MIME revocation is centralised in principle; OpenPGP revocation is a signed packet that must reach correspondents.

Both formats support hybrid encryption with a random per-message key. Both lack forward secrecy. Both leave envelope headers visible. Both have suffered from malleability issues in legacy cipher modes, as discussed in [[Secure-Email]]. The practical security difference usually comes from how carefully the client validates and displays results, not from the algorithms themselves.

## Relationship to the rest of the vault

S/MIME is one of the two end-to-end email standards surveyed in [[Secure-Email]]. Its alternative is [[OpenPGP]], and the comparison is drawn out there. Certificate validation follows [[Public-Key-Infrastructure]] and [[Certificate-Authorities]]. The CMS content type is an application of [[Authenticated-Encryption]] and [[Digital-Signatures]]. The attacks that exploit malleability are related to [[Chosen-Ciphertext-Attacks]].

## References

- [RFC 8551: Secure/Multipurpose Internet Mail Extensions (S/MIME) Version 4.0 Message Specification](https://www.rfc-editor.org/rfc/rfc8551) — IETF, 2019. Accessed 2026-11-24.
- [RFC 8550: Secure/Multipurpose Internet Mail Extensions (S/MIME) Version 4.0 Certificate Handling](https://www.rfc-editor.org/rfc/rfc8550) — IETF, 2019. Accessed 2026-11-24.
- [RFC 5652: Cryptographic Message Syntax (CMS)](https://www.rfc-editor.org/rfc/rfc5652) — IETF, 2009. Accessed 2026-11-24.
- [RFC 5754: Using SHA2 Algorithms with Cryptographic Message Syntax](https://www.rfc-editor.org/rfc/rfc5754) — IETF, 2010. Accessed 2026-11-24.
- [RFC 5280: Internet X.509 Public Key Infrastructure Certificate and Certificate Revocation List Profile](https://www.rfc-editor.org/rfc/rfc5280) — IETF, 2008. Accessed 2026-11-24.
- [RFC 8017: PKCS #1: RSA Cryptography Specifications Version 2.2](https://www.rfc-editor.org/rfc/rfc8017) — IETF, 2016. Accessed 2026-11-24.
- [S/MIME EFAIL Details and Mitigations](https://www.eff.org/deeplinks/2018/05/attack-revealing-encrypted-email-content) — Electronic Frontier Foundation, 2018. Accessed 2026-11-24.
