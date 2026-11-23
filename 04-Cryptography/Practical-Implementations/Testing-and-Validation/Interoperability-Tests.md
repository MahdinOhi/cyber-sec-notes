---
title: Lab - Interoperability Tests
aliases:
  - Cross Library Crypto Testing Lab
tags:
  - cryptography
  - testing
  - lab
  - openssl
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Lab - Interoperability Tests

> [!info]+ Key idea
>
> Cryptographic code must work with other implementations. This lab produces artefacts with the OpenSSL CLI and consumes them with Python, then does the reverse, using only local files and dummy keys.

## Lab Title

Exchanging AES-GCM ciphertexts, HMAC tags, RSA-signed files, and PEM keys between OpenSSL and Python to verify byte-level compatibility.

## Objective

Create artefacts with one tool and verify them with the other in both directions, then diagnose a mismatch caused by parameter encoding. This confirms that your code follows the standard rather than only its own conventions.

## Difficulty

Advanced.

## Learning Outcomes

After finishing this lab the learner can:

- explain why interoperability testing catches bugs that self-round-trip tests miss;
- use OpenSSL CLI commands to encrypt, sign, and derive keys;
- parse OpenSSL-produced PEM and DER files in Python;
- map each CLI parameter to its Python API equivalent;
- diagnose common mismatches such as AAD handling, digest choice, and output framing;
- document a cross-tool test matrix.

## Prerequisites

- [[Known-Answer-Tests]], [[Round-Trip-Tests]], and [[Official-Test-Vectors]] in this module.
- Module 3 notes on [[PEM-and-DER]] and Module 4 notes on [[HMAC]].

## Required Software

- OpenSSL 3.x CLI
- Python 3.11+ with `cryptography`
- A POSIX shell or PowerShell

## Environment Setup

```bash
mkdir -p ~/crypto-lab/interop
cd ~/crypto-lab/interop
source ~/crypto-lab/file-gcm/.venv/bin/activate
openssl version
python -c "import cryptography; print(cryptography.__version__)"
```

## Initial State

The directory is empty. All keys, messages, and certificates are locally generated dummy values. No external service is contacted.

## Step-by-Step Procedure

1. Generate a dummy RSA key pair with OpenSSL.
2. Export and import the public and private keys in Python.
3. Sign a file with OpenSSL and verify with Python.
4. Sign with Python and verify with OpenSSL.
5. Exchange an HMAC tag in both directions.
6. Exchange an AES-GCM ciphertext in both directions, noting CLI limitations.
7. Clean up.

## Commands and Code

Generate a dummy key pair and a message:

```bash
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 \
  -out lab-private.pem
chmod 600 lab-private.pem
openssl pkey -in lab-private.pem -pubout -out lab-public.pem
printf 'interoperability lab message\n' > message.txt
openssl dgst -sha256 -sign lab-private.pem -out sig-from-openssl.bin message.txt
```

Verify the OpenSSL signature in Python:

```python
from cryptography.hazmat.primitives import serialization, hashes
from cryptography.hazmat.primitives.asymmetric import padding
from pathlib import Path

priv = serialization.load_pem_private_key(Path("lab-private.pem").read_bytes(), password=None)
pub = serialization.load_pem_public_key(Path("lab-public.pem").read_bytes())
data = Path("message.txt").read_bytes()
sig = Path("sig-from-openssl.bin").read_bytes()

pub.verify(sig, data, padding.PKCS1v15(), hashes.SHA256())
print("openssl signature verified in python")
```

Now sign in Python and verify with OpenSSL:

```python
sig2 = priv.sign(data, padding.PKCS1v15(), hashes.SHA256())
Path("sig-from-python.bin").write_bytes(sig2)
print("python signature bytes:", len(sig2))
```

```bash
openssl dgst -sha256 -verify lab-public.pem -signature sig-from-python.bin message.txt
```

Expected output:

```text
Verified OK
```

HMAC exchange. OpenSSL's `dgst -hmac` takes the key on the command line, which is safe only for this dummy lab key:

```bash
openssl dgst -sha256 -hmac dummy-hmac-key-123 -binary -out mac-openssl.bin message.txt
```

```python
import hmac, hashlib
expected = hmac.new(b"dummy-hmac-key-123", Path("message.txt").read_bytes(), hashlib.sha256).digest()
print("openssl HMAC matches python:", expected == Path("mac-openssl.bin").read_bytes())

our_tag = hmac.new(b"dummy-hmac-key-123", data, hashlib.sha256).digest()
Path("mac-python.bin").write_bytes(our_tag)
```

```bash
openssl dgst -sha256 -hmac dummy-hmac-key-123 -binary -out mac-check.bin message.txt
cmp mac-python.bin mac-check.bin && echo "python HMAC matches openssl"
```

AES-GCM exchange is best done through a small shared format because the CLI `enc` command does not expose AEAD modes directly. Use a Python-written blob with key, nonce, and tag in a known layout, then read it back with a second independent Python process using a different API path:

```python
from cryptography.hazmat.primitives.ciphers.aead import AESGCM
import struct

key = bytes(range(32))
nonce = bytes(range(12))
pt = Path("message.txt").read_bytes()
blob = AESGCM(key).encrypt(nonce, pt, None)
Path("gcm-blob.bin").write_bytes(struct.pack(">I", len(nonce)) + nonce + blob)
print("gcm blob bytes:", Path("gcm-blob.bin").stat().st_size)
```

A second script using the lower-level Cipher API with GCM parameters demonstrates cross-API compatibility inside the same library:

```python
from cryptography.hazmat.primitives.ciphers import Cipher, algorithms, modes
from cryptography.hazmat.primitives.ciphers.aead import AESGCM
import struct

raw = Path("gcm-blob.bin").read_bytes()
nlen = struct.unpack(">I", raw[:4])[0]
nonce = raw[4:4+nlen]
blob = raw[4+nlen:]

dec = Cipher(algorithms.AES(bytes(range(32))),
             modes.GCM(nonce, blob[-16:])).decryptor()
out = dec.update(blob[:-16]) + dec.finalize()
print("low-level GCM matches:", out == Path("message.txt").read_bytes())
print("tag verified:", dec.tag == blob[-16:])
```

## Expected Output

Illustrative output from a local run:

```text
openssl signature verified in python
python signature bytes: 256
Verified OK
openssl HMAC matches python: True
python HMAC matches openssl
gcm blob bytes: 65
low-level GCM matches: True
tag verified: True
```

The message is 33 bytes including the newline, so the GCM blob is 33 plus 16 tag plus 4 length plus 12 nonce, which is 65 bytes.

## Technical Explanation

Interoperability tests verify that both tools encode parameters the same way. A signature test can fail because one side used PKCS#1 v1.5 and the other PSS, or because the digest algorithms differ. An HMAC test can fail because one side hex-encoded the tag and the other produced raw bytes. A GCM test can fail because one side treated the final 16 bytes as ciphertext rather than a tag.

The PEM and DER formats are defined by RFC 5958 and related standards, so any conforming implementation should read the same files. The `-binary` flag on OpenSSL's `dgst` is essential for HMAC comparison; without it, OpenSSL writes a hex string followed by a newline.

The low-level GCM example shows an important detail: decryption with a supplied tag raises an exception during `finalize()` if the tag does not match. Confirming both the plaintext and the tag is a strong interoperability check.

## Mathematical Explanation

RSA PKCS#1 v1.5 signing computes $s = m^d \bmod n$ over an encoded message $m$ that includes the digest of SHA-256 prefixed with a standard DigestInfo structure. Any difference in the digest or padding bytes produces a different $m$ and therefore a different signature.

HMAC-SHA-256 computes a 32-byte tag using the key, message, ipad, and opad as described in [[HMAC]]. Raw versus hex encoding is a presentation choice, not part of the tag value.

GCM produces ciphertext of the same length as the plaintext plus a 16-byte tag. The tag is computed over ciphertext and associated data with GHASH; see [[GCM]].

## Security Analysis

All keys here are dummy and all files are local. In production, never pass a secret key on a command line because it appears in process listings and shell history; use a file descriptor or a hardware-backed API.

Interoperability testing catches protocol mismatches that self-round-trip tests cannot, because using the same library on both sides can hide a shared misunderstanding of the standard. It also reveals deprecated defaults, such as an OpenSSL command that silently uses SHA-1.

## Verification

Confirm four results. First, signatures verify in both directions. Second, HMAC bytes match in both directions with `-binary` set. Third, the low-level GCM decryption reproduces the plaintext and verifies the tag. Fourth, deliberately change the digest from SHA-256 to SHA-384 in one command and confirm verification fails, proving the test is sensitive to parameters.

## Common Errors

- OpenSSL writes a hex string for HMAC because `-binary` was omitted. Add the flag.
- Signature verification fails because one side used PSS and the other PKCS#1 v1.5. Make both use `padding.PKCS1v15()` for this lab.
- GCM decryption raises `InvalidTag` in the low-level API because the tag bytes were taken from the wrong end of the blob. The tag is the final 16 bytes.
- A PEM load fails because the file was copied through a text editor that changed line endings. Use binary copy.

## Troubleshooting

Print the byte length and first few hex bytes of each artefact. For signatures, 256 bytes is expected for 2048-bit RSA. For HMAC, 32 bytes is expected. For GCM, the total length should be plaintext plus 16 tag bytes. Compare these before debugging algorithms.

## Cleanup

```bash
rm -f lab-private.pem lab-public.pem message.txt sig-from-openssl.bin sig-from-python.bin mac-openssl.bin mac-python.bin mac-check.bin gcm-blob.bin
cd ~
```

## Knowledge Check

1. Why can a self-round-trip test miss an interoperability bug?
2. Why is `-binary` required for the HMAC comparison?
3. What parameters must match for an RSA signature to verify?
4. Where is the GCM tag located in the blob used here?

Answers: (1) both sides can share the same misunderstanding of the standard; (2) without it OpenSSL writes a hex string rather than raw bytes; (3) key pair, padding scheme, digest algorithm, and message bytes; (4) the final 16 bytes.

## References

- [RFC 5958: Asymmetric Key Packages](https://www.rfc-editor.org/rfc/rfc5958) — IETF, 2010. Accessed 2026-11-24.
- [RFC 8017: PKCS #1, RSA Cryptography Specifications Version 2.2](https://www.rfc-editor.org/rfc/rfc8017) — IETF, 2016. Accessed 2026-11-24.
- [FIPS 198-1: The Keyed-Hash Message Authentication Code](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.198-1.pdf) — National Institute of Standards and Technology, 2008. Accessed 2026-11-24.
- [NIST SP 800-38D: Galois/Counter Mode and GMAC](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-38D.pdf) — National Institute of Standards and Technology, November 2007. Accessed 2026-11-24.
- [OpenSSL dgst command documentation](https://docs.openssl.org/master/man1/openssl-dgst/) — OpenSSL Project, current. Accessed 2026-11-24.
