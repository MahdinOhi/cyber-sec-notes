---
title: "RSA with Maintained Library"
aliases:
  - Python cryptography RSA Lab
  - Production RSA with OAEP and PSS
tags:
  - cryptography
  - python
  - rsa
  - lab
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# RSA with Maintained Library

> [!info]+ Key idea
>
> Real RSA is not the raw modular exponentiation of [[Educational-RSA]]. A maintained library generates large random primes, enforces parameter rules, and provides audited padding schemes: OAEP for encryption and PSS for signatures. This lab uses the `cryptography` library to do all of that correctly.

> [!warning]+ Use dummy data only
>
> The keys generated here exist only for the lab and are written to a temporary directory. They are 2048-bit keys, which are acceptable for learning but should be replaced with 3072-bit keys for long-term production use. Never reuse a lab key or share a private key.

## Lab Title

RSA with Maintained Library — generating a 2048-bit key pair, encrypting with OAEP, signing with PSS, serialising keys, and testing failure cases.

## Objective

By the end of this lab you will be able to:

1. Install and import the `cryptography` package inside a virtual environment.
2. Generate an RSA private key with a maintained library.
3. Encrypt and decrypt with RSA-OAEP and SHA-256.
4. Sign and verify with RSA-PSS and SHA-256.
5. Serialise and load keys in PEM format.
6. Explain why raw RSA must never be used and how padding fixes its weaknesses.

## Difficulty

Intermediate. You need the theory from [[Introduction-to-RSA]] and the toy example from [[Educational-RSA]].

## Learning Outcomes

After completing this lab you can:

- State the recommended RSA key sizes and public exponent.
- Explain what OAEP and PSS add to RSA.
- Implement round-trip encryption, decryption, signing, and verification.
- Reject tampered ciphertext and invalid signatures.
- Handle keys safely in memory and on disk during a lab.

## Prerequisites

- [[Educational-RSA]], [[RSA-OAEP]], [[RSA-PSS]], [[RSA-Digital-Signatures]].
- [[Public-Key-Certificates]] and [[Key-Formats]] for PEM context.
- Python 3.11+ and a virtual environment.

## Required Software

- Python 3.11+.
- The `cryptography` package (version 42 or newer recommended).
- A terminal and text editor.

## Environment Setup

Create the environment and install the single dependency:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install "cryptography>=42"
python -c "import cryptography; print(cryptography.__version__)"
```

On Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install --upgrade pip
pip install "cryptography>=42"
python -c "import cryptography; print(cryptography.__version__)"
```

The version printed must be 42 or higher. The lab was validated against version 50.0.0.

## Initial State

A fresh directory with an active virtual environment and `cryptography` installed. No keys exist. The script creates a temporary subdirectory for PEM files and removes the files at the end of the run.

## Step-by-Step Procedure

1. Confirm the environment and library version.
2. Create `rsa_maintained_library.py` with the code below.
3. Run it and inspect the key size and round-trip results.
4. Confirm the negative tests detect tampering and wrong keys.
5. Inspect the generated PEM headers.
6. Repeat the run and observe that keys and ciphertexts differ each time.
7. Complete verification and cleanup.

## Commands and Code

```python
"""RSA with the maintained cryptography library. Lab keys only."""

import os
import tempfile
from pathlib import Path

from cryptography.hazmat.primitives import hashes, serialization
from cryptography.hazmat.primitives.asymmetric import padding, rsa


def generate_key() -> rsa.RSAPrivateKey:
    """Generate a 2048-bit RSA key with public exponent 65537."""
    return rsa.generate_private_key(public_exponent=65537, key_size=2048)


def oaep_params() -> padding.OAEP:
    """Return OAEP parameters using SHA-256 for both hash and MGF1."""
    return padding.OAEP(
        mgf=padding.MGF1(algorithm=hashes.SHA256()),
        algorithm=hashes.SHA256(),
        label=None,
    )


def pss_params() -> padding.PSS:
    """Return PSS parameters with a salt as long as the hash output."""
    return padding.PSS(
        mgf=padding.MGF1(hashes.SHA256()),
        salt_length=padding.PSS.MAX_LENGTH,
    )


def save_keys(private_key: rsa.RSAPrivateKey, directory: Path) -> tuple[Path, Path]:
    """Write private and public keys to PEM files in a temporary directory."""
    private_path = directory / "lab_private.pem"
    public_path = directory / "lab_public.pem"
    private_path.write_bytes(
        private_key.private_bytes(
            encoding=serialization.Encoding.PEM,
            format=serialization.PrivateFormat.PKCS8,
            encryption_algorithm=serialization.NoEncryption(),
        )
    )
    public_path.write_bytes(
        private_key.public_key().public_bytes(
            encoding=serialization.Encoding.PEM,
            format=serialization.PublicFormat.SubjectPublicKeyInfo,
        )
    )
    os.chmod(private_path, 0o600)
    return private_path, public_path


def main() -> None:
    private_key = generate_key()
    public_key = private_key.public_key()
    print("RSA with maintained library (lab keys only)")
    print("  key size:", private_key.key_size, "bits")
    print("  public exponent:", public_key.public_numbers().e)

    message = b"Confidential lab note"
    ciphertext = public_key.encrypt(message, oaep_params())
    recovered = private_key.decrypt(ciphertext, oaep_params())
    print("\nOAEP encryption")
    print("  plaintext:", message.decode())
    print("  ciphertext length:", len(ciphertext), "bytes")
    print("  round trip successful:", recovered == message)

    signature = private_key.sign(message, pss_params(), hashes.SHA256())
    public_key.verify(signature, message, pss_params(), hashes.SHA256())
    print("\nPSS signature")
    print("  signature length:", len(signature), "bytes")
    print("  verification successful: True")

    tampered = bytearray(ciphertext)
    tampered[0] ^= 1
    try:
        private_key.decrypt(bytes(tampered), oaep_params())
        print("  tampered ciphertext rejected: False")
    except ValueError:
        print("  tampered ciphertext rejected: True")

    try:
        public_key.verify(signature, b"Different note", pss_params(), hashes.SHA256())
        print("  altered message rejected: False")
    except Exception:
        print("  altered message rejected: True")

    with tempfile.TemporaryDirectory(prefix="rsa-lab-") as tmp:
        private_path, public_path = save_keys(private_key, Path(tmp))
        loaded_private = serialization.load_pem_private_key(
            private_path.read_bytes(), password=None
        )
        loaded_public = serialization.load_pem_public_key(public_path.read_bytes())
        print("\nPEM serialisation")
        print("  private PEM header:", private_path.read_text().splitlines()[0])
        print("  public PEM header:", public_path.read_text().splitlines()[0])
        print("  private key reloads:", loaded_private.key_size == 2048)
        print("  public key reloads:", loaded_public.public_numbers().e == 65537)
    print("\nTemporary key files removed by TemporaryDirectory.")


if __name__ == "__main__":
    main()
```

Line-by-line notes on the important parts:

- `rsa.generate_private_key` creates the primes internally using a cryptographically secure generator. The arguments set the public exponent to 65537 and the modulus to 2048 bits. The library rejects invalid combinations.
- `oaep_params` uses SHA-256 for both the main hash and the mask generation function (MGF1). Both sides must use identical parameters or decryption fails. OAEP is specified in RFC 8017 and explained in [[RSA-OAEP]].
- `pss_params` uses a random salt of maximum length, which makes signatures probabilistic. PSS is specified in RFC 8017 and explained in [[RSA-PSS]].
- `public_key.encrypt` accepts only short messages; the limit is roughly the modulus size minus OAEP overhead. For bulk data, encrypt a symmetric key instead, as in [[Key-Encapsulation]] and [[Secure-File-Encryption]].
- `private_key.sign` and `public_key.verify` provide authenticity and non-repudiation, not confidentiality, as discussed in [[Digital-Signatures]].
- The tampering tests deliberately mutate data and expect an exception. If no exception is raised, that is a failure, not a success.
- `os.chmod(private_path, 0o600)` restricts the private key file to the owner on POSIX systems. On Windows, use appropriate ACLs instead.
- `TemporaryDirectory` deletes the PEM files automatically when the block ends.

Run it:

```bash
python rsa_maintained_library.py
```

## Expected Output

Illustrative output from a run on Python 3.13 with cryptography 50.0.0 follows. Key material and ciphertext are random, so those values are deliberately omitted; the stable, checkable values are shown.

```text
RSA with maintained library (lab keys only)
  key size: 2048 bits
  public exponent: 65537

OAEP encryption
  plaintext: Confidential lab note
  ciphertext length: 256 bytes
  round trip successful: True

PSS signature
  signature length: 256 bytes
  verification successful: True
  tampered ciphertext rejected: True
  altered message rejected: True

PEM serialisation
  private PEM header: -----BEGIN PRIVATE KEY-----
  public PEM header: -----BEGIN PUBLIC KEY-----
  private key reloads: True
  public key reloads: True

Temporary key files removed by TemporaryDirectory.
```

A 2048-bit modulus is 256 bytes, so both ciphertext and signature lengths are 256 bytes. The ciphertext and signature bytes differ on every run because OAEP and PSS use randomness.

## Technical Explanation

The `cryptography` library is a maintained, widely reviewed implementation that binds itself to OpenSSL for low-level operations. Using it removes entire classes of mistakes: weak prime generation, wrong exponent choices, incorrect padding, and unsafe comparison. This is an application of the rule that production systems should use vetted libraries rather than custom cryptography, discussed in [[RSA-Implementation-Mistakes]] context in later modules.

OAEP wraps the message with random padding before exponentiation, giving randomised encryption and resistance to chosen-ciphertext attacks when implemented correctly. PSS adds a random salt to signatures, so the same message produces different signatures and the scheme has a strong security proof.

Serialisation uses PKCS#8 for the private key and SubjectPublicKeyInfo for the public key, both standard PEM formats described in [[PEM-and-DER]] and [[Key-Formats]]. The private key is written without encryption only because it is a throwaway lab key; real private keys at rest should be encrypted or stored in a hardware module.

## Mathematical Explanation

The mathematical core is unchanged from [[Educational-RSA]]: $n = pq$, $ed \equiv 1 \pmod{\phi(n)}$, $c = m^e \bmod n$, and $m = c^d \bmod n$. What changes is the encoding of $m$ and the scale of the numbers.

For OAEP, the message is first padded to an encoded message of length close to the modulus. Let $k$ be the modulus length in bytes and $h$ the hash output length. OAEP produces an encoded message of $k$ bytes using two random oracles built from a mask generation function. The padded value is then exponentiated. Decryption reverses the padding and rejects malformed encodings, which is why tampering raises `ValueError`.

For PSS, a salt is hashed with the message and a mask is applied. Verification recomputes the structure and compares it in constant time inside the library. A valid signature proves that the holder of the private key signed that exact message.

The 2048-bit modulus means $n$ has about 617 decimal digits. Factoring such a number is infeasible with known classical algorithms, which is the security assumption discussed in [[RSA-Security]]. The recommended minimum for new deployments is 2048 bits, with 3072 bits preferred for long-term protection.

## Security Analysis

Using the library removes implementation risk but not protocol risk. RSA-OAEP is secure only when decryption failures are indistinguishable to an attacker; applications must not reveal detailed error messages or timing differences, a problem known as the Bleichenbacher family of attacks and covered in [[Padding-Oracle-Vulnerabilities]] context.

Key handling remains the user's responsibility. The lab key is written unencrypted to a temporary file with owner-only permissions. A real deployment should encrypt private keys, restrict access, rotate them, and consider a hardware security module, as covered in `Practical-Implementations/Key-Management/`.

Because RSA encryption is limited to small payloads, real systems use hybrid encryption: generate a random symmetric key, encrypt the data with AES-GCM, and encrypt only the symmetric key with RSA-OAEP. That pattern is implemented in [[Secure-File-Encryption]].

## Verification

1. Confirm the printed key size is 2048 bits and the exponent is 65537.
2. Confirm the OAEP round trip reports `True`.
3. Confirm ciphertext and signature lengths are 256 bytes.
4. Confirm both negative tests report `True`, meaning tampering was rejected.
5. Change one byte of the signature before verification and confirm an exception is raised.
6. Run the script twice and confirm the ciphertext differs, demonstrating randomised encryption.
7. Confirm the temporary directory no longer exists after the script exits.

## Common Errors

- Mismatched OAEP parameters between encryptor and decryptor, causing decryption failures.
- Using PKCS#1 v1.5 padding for new systems; OAEP is preferred.
- Encrypting data longer than the OAEP message limit; use hybrid encryption instead.
- Ignoring exceptions from decryption or verification instead of treating them as failures.
- Writing private keys with default permissions or committing them to version control.

## Troubleshooting

If `pip install` fails, confirm the virtual environment is active and upgrade pip. If decryption raises `InvalidTag`-style errors, check that the same OAEP parameters are used on both sides. If verification fails, confirm the exact message bytes and hash algorithm match those used for signing.

## Cleanup

The script deletes its own temporary key files. Remove the virtual environment and directory when finished:

```bash
deactivate
cd ..
rm -rf rsa-maintained-library-lab
```

On Windows PowerShell use `Remove-Item -Recurse -Force rsa-maintained-library-lab`. Confirm no PEM files remain before finishing.

## Knowledge Check

1. Why is raw RSA insecure and what does OAEP add?
2. What do MGF1 and the label parameter in OAEP control?
3. Why do PSS signatures differ for the same message?
4. What is the maximum practical payload size for RSA-OAEP with a 2048-bit key?
5. Why should decryption failures not reveal details to callers?
6. Describe the hybrid-encryption pattern used for large files.

## References

- [RFC 8017: PKCS #1 v2.2, RSA Cryptography Specifications](https://www.rfc-editor.org/rfc/rfc8017) — IETF, 2016. Accessed 2026-11-24.
- [FIPS 186-5: Digital Signature Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.186-5.pdf) — NIST, 2023. Accessed 2026-11-24.
- [Python cryptography documentation: RSA](https://cryptography.io/en/latest/hazmat/primitives/asymmetric/rsa/) — Python Cryptographic Authority, current. Accessed 2026-11-24.
- [Python cryptography documentation: serialization](https://cryptography.io/en/latest/hazmat/primitives/serialization/) — Python Cryptographic Authority, current. Accessed 2026-11-24.
- [NIST Special Publication 800-57 Part 1 Rev. 5](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-57pt1r5.pdf) — NIST, 2020, key size guidance. Accessed 2026-11-24.
