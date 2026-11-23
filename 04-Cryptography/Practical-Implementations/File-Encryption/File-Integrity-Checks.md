---
title: Lab - File Integrity Checks
aliases:
  - File Integrity Verification Lab
tags:
  - cryptography
  - file-encryption
  - lab
  - integrity
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Lab - File Integrity Checks

> [!info]+ Key idea
>
> A plain hash detects accidental changes but not deliberate ones. This lab compares an unkeyed hash with an HMAC and a digital signature, and shows which one actually proves that a file came from a trusted source.

## Lab Title

Detecting file modification with SHA-256, detecting unauthorised modification with HMAC-SHA-256, and proving origin with an Ed25519 signature, all using local dummy files.

## Objective

Build three integrity checks for the same dummy file. Then simulate an attacker who modifies both the file and its checksum, and observe which checks still detect the change.

## Difficulty

Beginner to intermediate.

## Learning Outcomes

After finishing this lab the learner can:

- compute and verify a SHA-256 digest of a file;
- explain why an unkeyed hash stored next to the file provides no protection against an active attacker;
- compute and verify an HMAC with a locally generated secret key;
- sign a file digest with Ed25519 and verify it with the public key only;
- use constant-time comparison for authentication tags and MACs;
- choose the right integrity mechanism for a given threat model.

## Prerequisites

- Module 4 notes on [[Hash-Properties]], [[HMAC]], and [[Digital-Signatures]].
- Python 3.11+ with the `cryptography` library.

## Required Software

- Python 3.11+
- `cryptography` 42 or newer
- Standard library `hashlib`, `hmac`, `pathlib`

## Environment Setup

```bash
mkdir -p ~/crypto-lab/integrity
cd ~/crypto-lab/integrity
source ~/crypto-lab/file-gcm/.venv/bin/activate
python -c "import hashlib, hmac, cryptography; print('ready')"
```

## Initial State

The directory is empty. The lab creates `contract.txt` with dummy text, a 32-byte HMAC key, and an Ed25519 key pair. All keys and data are generated locally and are for the lab only.

## Step-by-Step Procedure

1. Create the dummy file.
2. Compute its SHA-256 digest and save it in a sidecar file.
3. Compute an HMAC-SHA-256 with a local secret and save it.
4. Generate an Ed25519 key pair, sign the digest, and save the signature and public key.
5. Verify all three mechanisms on the untouched file.
6. Modify the file and rewrite the plain SHA-256 sidecar to match, imitating an attacker. Verify again.
7. Clean up.

## Commands and Code

Create the dummy file:

```bash
printf 'Lab contract, version 1.\nAmount: 100 dummy units.\n' > contract.txt
sha256sum contract.txt
```

The complete verification tool is below. Save as `integrity.py`.

```python
from cryptography.hazmat.primitives import hashes, hmac, serialization
from cryptography.hazmat.primitives.asymmetric import ed25519
from pathlib import Path

def digest(data: bytes) -> bytes:
    h = hashes.Hash(hashes.SHA256())
    h.update(data)
    return h.finalize()

data = Path("contract.txt").read_bytes()

# 1. Unkeyed hash.
plain = digest(data)
Path("contract.sha256").write_text(plain.hex() + "\n")

# 2. Keyed HMAC with a locally generated dummy secret.
mac_key = bytes(range(32))
m = hmac.HMAC(mac_key, hashes.SHA256())
m.update(data)
tag = m.finalize()
Path("contract.hmac").write_bytes(tag)

# 3. Ed25519 signature over the digest.
private = ed25519.Ed25519PrivateKey.generate()
public = private.public_key()
signature = private.sign(data)
Path("contract.sig").write_bytes(signature)
Path("lab-public.pem").write_bytes(
    public.public_bytes(
        encoding=serialization.Encoding.PEM,
        format=serialization.PublicFormat.SubjectPublicKeyInfo,
    )
)

print("sha256 prefix:", plain.hex()[:16])
print("hmac prefix:", tag.hex()[:16])
print("signature bytes:", len(signature))
```

The verification side uses `hmac.compare_digest` so comparison time does not depend on how many leading bytes match; see [[Timing-Safe-Comparison]].

```python
import hmac as py_hmac

saved_plain = bytes.fromhex(Path("contract.sha256").read_text().strip())
saved_hmac = Path("contract.hmac").read_bytes()
pub = serialization.load_pem_public_key(Path("lab-public.pem").read_bytes())
saved_sig = Path("contract.sig").read_bytes()

def verify_all(data: bytes) -> None:
    print("plain hash matches:", py_hmac.compare_digest(digest(data), saved_plain))
    m = hmac.HMAC(mac_key, hashes.SHA256())
    m.update(data)
    try:
        m.verify(saved_hmac)
        print("HMAC valid: True")
    except Exception:
        print("HMAC valid: False")
    try:
        pub.verify(saved_sig, data)
        print("signature valid: True")
    except Exception:
        print("signature valid: False")

verify_all(data)
```

Run the tool once to create the files, then start a fresh Python process and run only the verification section to avoid regenerating keys.

## Expected Output

Illustrative output from a local run:

```text
sha256 prefix: 49fc86f8263df825
hmac prefix: b6a252a0cee6042d
signature bytes: 64
plain hash matches: True
HMAC valid: True
signature valid: True
```

The digest prefixes were computed locally from the exact dummy file content and the patterned lab key, so they should match if you used the same printf command. The signature itself is random because Ed25519 uses internal randomness.

Now simulate the attacker:

```python
tampered = data.replace(b"100", b"900")
Path("contract.txt").write_bytes(tampered)
Path("contract.sha256").write_text(digest(tampered).hex() + "\n")
verify_all(tampered)
```

Expected illustrative output:

```text
plain hash matches: True
HMAC valid: False
signature valid: False
```

The plain hash still matches because the attacker rewrote it. The HMAC and the signature fail because the attacker does not hold the secret key or the private key.

## Technical Explanation

A cryptographic hash function is deterministic and collision-resistant, so it detects accidental changes such as disk corruption or a bad download. It does not prove who produced the digest. Anyone can compute a hash and overwrite the sidecar file.

An HMAC is a keyed hash. An attacker who can modify the file but does not know the key cannot produce a valid tag. That makes the HMAC suitable for integrity between parties who already share a secret, for example a backup system and its client.

A digital signature uses a private key to sign and a public key to verify. Only the holder of the private key can produce a valid signature, but anyone with the public key can check it. That is the right tool when many parties must verify a file from one trusted originator, such as a software vendor.

All three mechanisms detect changes to the bytes they cover. None of them says anything about whether the original content was correct or safe.

## Mathematical Explanation

SHA-256 produces a 256-bit digest $h = H(m)$. Finding a different message with the same digest requires about $2^{256}$ operations for a preimage and about $2^{128}$ for a collision by the birthday bound.

HMAC is defined as:

\[
\text{HMAC}_K(m) = H\big((K \oplus \text{opad}) \| H((K \oplus \text{ipad}) \| m)\big)
\]

where ipad and opad are fixed padding constants. Forgery requires knowing $K$ or finding a hash weakness.

Ed25519 is an elliptic-curve signature scheme over Curve25519. A signature is 64 bytes and verification checks an equation involving the public key $A$, the message digest, and a nonce-derived point $R$. Security relies on the elliptic-curve discrete logarithm problem; see [[Ed25519]].

## Security Analysis

The threat model decides which mechanism is appropriate. For accidental corruption, a plain hash is sufficient and simple. For a malicious party who can rewrite both the data and the checksum, a keyed HMAC or a signature is required.

HMAC has a key-distribution problem: every verifier needs the secret. A signature avoids that but requires public-key infrastructure or a trusted distribution channel for the public key. If the attacker can replace the public key as well, even a signature provides no assurance; see [[Certificate-Validation-Failures]].

Constant-time comparison matters for HMAC because a naive byte-by-byte comparison can leak how many leading bytes matched. The library's `verify` method handles this correctly.

## Verification

Confirm three outcomes. First, modification without rewriting any sidecar is detected by all three mechanisms. Second, modification plus a rewritten plain hash is detected only by the HMAC and the signature. Third, replacing the HMAC key or the public key with a different one causes failure. The last check demonstrates that the verifier's trust anchor matters as much as the algorithm.

## Common Errors

- `ValueError: Invalid hex string` when reading a digest file written with a trailing newline and extra text. Strip whitespace before `bytes.fromhex`.
- A signature check fails because the file was read in text mode and line endings were converted. Always read binary.
- The plain hash appears to work in the attacker scenario because the test forgot to rewrite the sidecar. Rewrite it deliberately to see the weakness.
- Using `==` to compare MAC values. Replace with `hmac.compare_digest`.

## Troubleshooting

If verification fails unexpectedly, print the length and first bytes of each stored artefact. A 32-byte digest, a 32-byte HMAC, and a 64-byte Ed25519 signature are the expected sizes. Confirm that the same file bytes were used when creating and verifying.

## Cleanup

```bash
rm -f contract.txt contract.sha256 contract.hmac contract.sig lab-public.pem integrity.py
cd ~
```

## Knowledge Check

1. What does a plain SHA-256 sidecar prove, and what does it not prove?
2. Why is HMAC appropriate when both parties share a secret?
3. Why is a digital signature needed when many parties verify one originator?
4. What happens if an attacker replaces the public key used for verification?

Answers: (1) it proves the file has not changed since the digest was recorded, but not who recorded it; (2) only the key holder can produce a valid tag; (3) the public key can be distributed widely while the signing key stays private; (4) all assurance is lost because the attacker can sign with their own private key.

## References

- [FIPS 180-4: Secure Hash Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.180-4.pdf) — National Institute of Standards and Technology, 2015. Accessed 2026-11-24.
- [FIPS 198-1: The Keyed-Hash Message Authentication Code](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.198-1.pdf) — National Institute of Standards and Technology, 2008. Accessed 2026-11-24.
- [RFC 2104: HMAC, Keyed-Hashing for Message Authentication](https://www.rfc-editor.org/rfc/rfc2104) — IETF, 1997. Accessed 2026-11-24.
- [RFC 8032: Edwards-Curve Digital Signature Algorithm (EdDSA)](https://www.rfc-editor.org/rfc/rfc8032) — IETF, 2017. Accessed 2026-11-24.
- [Python hmac documentation](https://docs.python.org/3/library/hmac.html) — Python Software Foundation, current. Accessed 2026-11-24.
