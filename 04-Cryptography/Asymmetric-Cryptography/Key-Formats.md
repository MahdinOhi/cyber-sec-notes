---
title: Key Formats
aliases:
  - Cryptographic Key Formats
tags:
  - cryptography
  - asymmetric
  - pki
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Key Formats

> [!info]+ Key idea
>
> A key format is a standard structure for representing cryptographic keys so that different implementations can exchange them. Most formats are defined with ASN.1, encoded as DER, and optionally wrapped in PEM text, while newer systems also use JSON-based formats such as JWK.

## Why key formats matter

A key is a set of numbers, but software needs to know which numbers are which, what algorithm they belong to, and how they are protected. Without a standard format, every tool would require its own conversion script, and keys would be lost or misused during migration. Key formats make keys portable between libraries, operating systems, and hardware.

The choice of format affects several practical concerns: whether a key can carry algorithm parameters, whether it can be encrypted with a passphrase, whether every implementation supports it, and how easy it is to inspect. A format that omits metadata can lead to an implementation guessing the algorithm, which is unsafe.

The two layers of almost all traditional formats are:

- An abstract structure defined in ASN.1, which describes the fields and their types.
- A concrete encoding, usually DER, which turns the structure into bytes.
- Optionally a PEM wrapper, which base64-encodes the bytes and adds text markers so the key can be stored in a text file.

ASN.1, DER, and PEM are explained in detail in [[PEM-and-DER]]. This note focuses on the structures and the format landscape.

## ASN.1 and the idea of a typed structure

ASN.1 is a notation for describing data structures independently of any programming language. It defines types such as INTEGER, OCTET STRING, OBJECT IDENTIFIER, SEQUENCE, and choices between alternatives. A structure definition says, for example, that an RSA public key consists of two integers, the modulus and the exponent.

An OBJECT IDENTIFIER, or OID, is a globally unique sequence of numbers that names an algorithm or a data type. For example, the OID for RSA encryption is `1.2.840.113549.1.1.1`, and the OID for SHA-256 with RSA signing is `1.2.840.113549.1.1.11`. OIDs let a parser identify the algorithm without guessing.

The important point is that a key is not just concatenated bytes. It carries type tags, lengths, and algorithm identifiers that a correct parser must interpret.

## Common public-key formats

### SubjectPublicKeyInfo

SubjectPublicKeyInfo, or SPKI, is the generic public-key structure used in X.509 certificates and by many libraries. It contains an algorithm identifier, which includes the algorithm OID and parameters, and a bit string holding the algorithm-specific key bytes. Because the algorithm is named explicitly, SPKI is self-describing and is the preferred general-purpose format.

In PEM form, an SPKI-encoded public key is wrapped like this:

```pem
-----BEGIN PUBLIC KEY-----
MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEA...
-----END PUBLIC KEY-----
```

The label is simply `PUBLIC KEY`, which signals SPKI rather than an algorithm-specific structure. The base64 body is the DER encoding of the SubjectPublicKeyInfo sequence.

### PKCS #1 RSAPublicKey

PKCS #1 defines an RSA-specific public key structure containing just the modulus $n$ and exponent $e$. Its PEM label is `RSA PUBLIC KEY`. This format is older and less flexible than SPKI because it does not identify the algorithm; the surrounding application must know that the bytes are RSA. It is still seen in legacy systems. See [[PKCS-Standards]] for the PKCS family.

### SSH public keys

OpenSSH uses a line-based text format for public keys, for example:

```text
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAI... user@host
```

The first field names the algorithm, the second is base64-encoded binary data containing the key, and the third is an optional comment. These lines are stored in `authorized_keys` and `known_hosts` files. They are compact and convenient but specific to SSH tooling.

### JSON Web Key

A JSON Web Key, or JWK, represents a key as a JSON object with named fields such as `kty`, `n`, and `e` for RSA, or `kty`, `crv`, `x`, and `y` for elliptic curves. JWKs are used in OAuth 2.0, OpenID Connect, and other web protocols. They are easy to handle in web code but require careful validation of fields and algorithm bindings.

## Common private-key formats

### PKCS #1 RSAPrivateKey

The traditional RSA private key structure contains the modulus, public exponent, private exponent, the two primes, the CRT exponents, and the CRT coefficient. Its PEM label is `RSA PRIVATE KEY`. It is RSA-specific and predates the generic private-key container.

### PKCS #8 PrivateKeyInfo

PKCS #8 defines a generic private-key container. Its outer structure names the algorithm and wraps the algorithm-specific inner key. This allows any algorithm to be stored in a common container and is the recommended format for new applications. The PEM label is `PRIVATE KEY`.

PKCS #8 also defines an encrypted form, `EncryptedPrivateKeyInfo`, which applies a password-based encryption scheme to the private key. Its PEM label is `ENCRYPTED PRIVATE KEY`. This is preferable to older ad hoc encrypted key files because the encryption algorithm and parameters are named explicitly.

### SEC1 elliptic-curve keys

Elliptic-curve private keys were historically stored in the SEC1 format with the PEM label `EC PRIVATE KEY`. It may include the curve parameters and the public key. Newer systems prefer PKCS #8 with a named curve, which avoids ambiguity about the curve in use.

### OpenSSH private keys

OpenSSH has its own private-key format, usually stored in `~/.ssh/id_ed25519` or `~/.ssh/id_rsa`. Modern OpenSSH versions use an OpenSSH-specific container with built-in key derivation and encryption when a passphrase is set. Older files use PEM with PKCS #1 or PKCS #8.

## Commands for inspecting and converting keys

The OpenSSL command-line tool can generate, inspect, and convert keys. The following commands are for a local lab.

```bash
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out private.pem
openssl pkey -in private.pem -pubout -out public.pem
openssl pkey -in private.pem -text -noout
openssl pkcs8 -topk8 -in private.pem -out encrypted.pem -v2 aes-256-cbc
openssl pkey -in encrypted.pem -pubout -out recovered_public.pem
```

The first command generates a private key using `genpkey`, which produces PKCS #8 by default. The second derives the public key in SPKI form. The third prints the key components in readable form, including the CRT values for RSA. The fourth converts the key to an encrypted PKCS #8 file using AES-256-CBC with a password-based key derivation function; the user is prompted for a passphrase. The fifth confirms that the encrypted key can still be used to derive the matching public key.

```bash
openssl rsa -in private.pem -traditional -out legacy_rsa.pem
head -n 1 legacy_rsa.pem
head -n 1 private.pem
```

The `-traditional` flag writes the older PKCS #1 RSA format with the label `RSA PRIVATE KEY`, while the default PKCS #8 file carries the label `PRIVATE KEY`. Comparing the first lines shows the difference.

Common errors include using a tool that expects PKCS #1 with a PKCS #8 file, forgetting the passphrase for an encrypted key, and assuming a PEM label guarantees the contents are correct. Labels can be misleading if a file was renamed or edited by hand.

## A library example for loading and exporting

The following Python example generates an RSA key and exports it in several formats, showing which structure each option selects.

```python
from cryptography.hazmat.primitives import serialization
from cryptography.hazmat.primitives.asymmetric import rsa

key = rsa.generate_private_key(public_exponent=65537, key_size=2048)

pem_private = key.private_bytes(
    encoding=serialization.Encoding.PEM,
    format=serialization.PrivateFormat.PKCS8,
    encryption_algorithm=serialization.NoEncryption(),
)
pem_public = key.public_key().public_bytes(
    encoding=serialization.Encoding.PEM,
    format=serialization.PublicFormat.SubjectPublicKeyInfo,
)
der_public = key.public_key().public_bytes(
    encoding=serialization.Encoding.DER,
    format=serialization.PublicFormat.SubjectPublicKeyInfo,
)

print(pem_private.decode().splitlines()[0])
print(pem_public.decode().splitlines()[0])
print("DER length:", len(der_public))
```

Objective: show how a single key object can be serialised into different standard containers.

Dependencies: Python 3.11 or later with `pip install cryptography`.

Important parts: `PrivateFormat.PKCS8` selects the generic private-key container, while `PublicFormat.SubjectPublicKeyInfo` selects the self-describing public key. `Encoding.PEM` produces base64 text and `Encoding.DER` produces binary bytes. `NoEncryption()` writes the private key in clear text, which is acceptable only for a lab file.

Expected output: the first lines are `-----BEGIN PRIVATE KEY-----` and `-----BEGIN PUBLIC KEY-----`, and the DER public key is a few hundred octets long.

Common errors: writing a private key unencrypted on a real system, mixing up PEM and DER encodings when reading files, and exporting an RSA-specific format where a generic container is required.

Security properties: the formats preserve all key components, including CRT parameters, so performance is not lost on import. Production limitations: the example does not encrypt the private key and does not set file permissions.

## Choosing a format

A practical rule is to prefer self-describing, standard containers.

| Need | Recommended format |
|---|---|
| Public key in a certificate or general application | SubjectPublicKeyInfo |
| Private key for an application | PKCS #8 |
| Private key needing passphrase protection | Encrypted PKCS #8 |
| SSH authorised keys | OpenSSH public-key line format |
| Web token or browser protocol | JWK |
| Legacy RSA-only system | PKCS #1, with a migration plan |

When a format is forced by an external system, document the decision and add a conversion step at the boundary rather than spreading the legacy format through the whole system.

## Security considerations

Key formats can be a source of subtle problems.

- A parser that accepts trailing garbage or multiple encodings may allow an attacker to present different keys to different components. Strict parsing is important.
- A private key file without encryption is only as secure as the file permissions and disk encryption around it.
- Older encrypted formats may use weak key derivation or ciphers. Prefer encrypted PKCS #8 with a modern password-based scheme.
- Exported keys may omit CRT parameters. Rebuilding them is possible but wastes time and can introduce bugs.
- Algorithm agility must be handled carefully. A key imported with an unexpected algorithm identifier should be rejected rather than processed with assumptions.

## Summary

Key formats define how key material is structured and exchanged. ASN.1 defines the structures, DER encodes them, and PEM wraps them as text. SubjectPublicKeyInfo and PKCS #8 are the preferred general-purpose containers, while PKCS #1, SEC1, OpenSSH, and JWK serve specific ecosystems. Choosing self-describing formats and protecting private keys with encryption and file permissions prevents many operational failures. The next note examines PEM and DER encoding in depth.

## References

- [RFC 5280: Internet X.509 Public Key Infrastructure Certificate and CRL Profile](https://www.rfc-editor.org/rfc/rfc5280) — D. Cooper et al., IETF, 2008. Accessed 2026-11-24.
- [RFC 5208: Public-Key Cryptography Standards (PKCS) #8](https://www.rfc-editor.org/rfc/rfc5208) — B. Kaliski, IETF, 2008. Accessed 2026-11-24.
- [RFC 8017: PKCS #1 RSA Cryptography Specifications Version 2.2](https://www.rfc-editor.org/rfc/rfc8017) — K. Moriarty et al., IETF, 2016. Accessed 2026-11-24.
- [RFC 7517: JSON Web Key (JWK)](https://www.rfc-editor.org/rfc/rfc7517) — M. Jones, IETF, 2015. Accessed 2026-11-24.
- [OpenSSL documentation for pkey and pkcs8](https://docs.openssl.org/master/man1/openssl-pkey/) — OpenSSL Project, current. Accessed 2026-11-24.
- [Python cryptography documentation: Serialization](https://cryptography.io/en/latest/hazmat/primitives/asymmetric/serialization/) — Python Cryptographic Authority, current. Accessed 2026-11-24.
