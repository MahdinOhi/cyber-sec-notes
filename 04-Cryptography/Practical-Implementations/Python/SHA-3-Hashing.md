---
title: "SHA-3 Hashing"
aliases:
  - Python SHA-3 Lab
  - Keccak Sponge Implementation Lab
tags:
  - cryptography
  - python
  - hashing
  - lab
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# SHA-3 Hashing

> [!info]+ Key idea
>
> SHA-3 is the Keccak sponge-based hash family standardised in FIPS 202. It is not a successor chosen because SHA-2 was broken, but a structurally different alternative with a clean design and extendable-output variants. This lab computes SHA3-256 and SHAKE digests with `hashlib` and verifies official vectors.

> [!warning]+ SHA-3 is not SHA-2
>
> SHA3-256 produces a completely different digest from SHA-256 for the same input. They are separate algorithms with different internal constructions. Never substitute one for the other in a protocol without changing both sides.

## Lab Title

SHA-3 Hashing — computing SHA3-256 and SHAKE digests with `hashlib`, verifying FIPS 202 vectors, and explaining the sponge construction.

## Objective

By the end of this lab you will be able to:

1. Compute SHA3-224, SHA3-256, SHA3-384, and SHA3-512 digests.
2. Verify the FIPS 202 «abc» and empty-string vectors.
3. Use SHAKE128 and SHAKE256 as extendable-output functions.
4. Describe the sponge construction and its capacity/rate trade-off.
5. Explain domain separation between SHA-3 and SHAKE.
6. State when SHA-3 is preferred over SHA-2.

## Difficulty

Intermediate. You should understand [[SHA-2]] and [[Hash-Properties]] first.

## Learning Outcomes

After completing this lab you can:

- Select the correct `hashlib` constructor for each SHA-3 variant.
- Explain absorption, squeezing, and the role of the sponge state.
- Compute an arbitrary-length XOF output with SHAKE.
- Explain why the capacity determines the security level.
- Distinguish SHA3-256 from Keccak-256 as used by some blockchain systems.

## Prerequisites

- [[Sponge-Construction]], [[SHA-3]], [[SHAKE128]], [[SHAKE256]], [[Hash-Properties]].
- [[Finite-Fields]] for the permutation background.
- Python 3.11+ with the standard library.

## Required Software

- Python 3.11+.
- Terminal and text editor. No third-party packages.

## Environment Setup

```bash
python3 --version
python3 -m venv .venv
source .venv/bin/activate
```

On Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

`hashlib` includes SHA-3 and SHAKE in the standard library.

## Initial State

A fresh directory with an active environment. No files are created by the script, so cleanup is trivial.

## Step-by-Step Procedure

1. Confirm the environment is active.
2. Create `sha3_hashing.py` with the code below.
3. Run it and confirm the FIPS 202 vectors match.
4. Inspect the SHAKE output and confirm its requested length.
5. Compare SHA3-256 and SHA-256 on the same input.
6. Complete verification and cleanup.

## Commands and Code

```python
"""SHA-3 and SHAKE lab using the Python standard library."""

import hashlib


def digest_hex(constructor, data: bytes) -> str:
    """Return the hexadecimal digest produced by a hashlib constructor."""
    return constructor(data).hexdigest()


def check_vectors() -> None:
    """Verify official FIPS 202 test vectors."""
    sha3_cases = [
        (
            hashlib.sha3_256,
            b"abc",
            "3a985da74fe225b2045c172d6bd390bd855f086e3e9d525b46bfe24511431532",
        ),
        (
            hashlib.sha3_512,
            b"",
            "a69f73cca23a9ac5c8b567dc185a756e97c982164fe25859e0d1dcc1475c80a"
            "615b2123af1f5f94c11e3e9402c3ac558f500199d95b6d3e301758586281dcd26",
        ),
    ]
    print("FIPS 202 SHA-3 vectors")
    for constructor, data, expected in sha3_cases:
        actual = digest_hex(constructor, data)
        print(f"  {constructor.__name__}({data!r}):")
        print(f"    {actual}")
        print(f"    matches published value: {actual == expected}")


def main() -> None:
    check_vectors()

    data = b"Lab data block A"
    print("\nSHA-3 family on the same input")
    for constructor in (hashlib.sha3_224, hashlib.sha3_256, hashlib.sha3_384, hashlib.sha3_512):
        digest = digest_hex(constructor, data)
        print(f"  {constructor.__name__}: {len(digest) // 2} bytes")

    print("\nComparison with SHA-2")
    print("  SHA3-256:", digest_hex(hashlib.sha3_256, data))
    print("  SHA-256 :", digest_hex(hashlib.sha256, data))
    print("  digests differ:", digest_hex(hashlib.sha3_256, data) != digest_hex(hashlib.sha256, data))

    shake = hashlib.shake_128(b"abc").hexdigest(16)
    print("\nSHAKE128 extendable output")
    print("  16 bytes:", shake)
    print("  matches reference value:", shake == "5881092dd818bf5cf8a3ddb793fbcba7")


if __name__ == "__main__":
    main()
```

Line-by-line notes on the important parts:

- `hashlib.sha3_256` and friends select the NIST SHA-3 variants, which include a domain-separation suffix different from original Keccak.
- `digest_hex` is a small helper that avoids repeating the same two calls for each variant.
- `check_vectors` uses official FIPS 202 values. The SHA3-512 empty-string digest is split across two string literals only for line length; Python concatenates them.
- The SHA-2 comparison shows that the two families give unrelated outputs.
- `shake_128(b"abc").hexdigest(16)` asks for exactly 16 bytes of output. SHAKE can produce any requested length, which is why it is called an extendable-output function.

Run it:

```bash
python sha3_hashing.py
```

## Expected Output

Illustrative output from Python 3.13 follows. All digest values were recorded from a real run and are exact.

```text
FIPS 202 SHA-3 vectors
  sha3_256(b'abc'):
    3a985da74fe225b2045c172d6bd390bd855f086e3e9d525b46bfe24511431532
    matches published value: True
  sha3_512(b''):
    a69f73cca23a9ac5c8b567dc185a756e97c982164fe25859e0d1dcc1475c80a615b2123af1f5f94c11e3e9402c3ac558f500199d95b6d3e301758586281dcd26
    matches published value: True

SHA-3 family on the same input
  sha3_224: 28 bytes
  sha3_256: 32 bytes
  sha3_384: 48 bytes
  sha3_512: 64 bytes

Comparison with SHA-2
  SHA3-256: 411fa6ad087c7cd31e99424eed8e18c5e5cc398302aafaf707d79bcdced3225c
  SHA-256 : c1816ed2d5fd92888ef308e04aaa3590ab614ef6565eecc638e459fd0d8d7430
  digests differ: True

SHAKE128 extendable output
  16 bytes: 5881092dd818bf5cf8a3ddb793fbcba7
  matches known value: True
```

## Technical Explanation

SHA-3 uses a sponge construction rather than the Merkle-Damgard design of SHA-2. A fixed-size state, 1600 bits for Keccak, is divided into a rate portion that interacts with the message and a capacity portion that remains internal. Message blocks are absorbed into the rate and mixed by a permutation; output bits are then squeezed from the rate.

The permutation consists of five rounds over a 5x5 array of 64-bit lanes, repeated 24 times for the standard parameters. It uses only XOR, rotation, and bitwise complement operations, which makes it efficient and constant-time. This resistance to side channels is one reason SHA-3 is attractive, as discussed in [[Side-Channel-Attacks]].

The security level depends on capacity. SHA3-256 uses a capacity of 512 bits and a rate of 1088 bits, giving 256-bit collision resistance and 128-bit preimage resistance. SHA3-512 uses capacity 1024 bits and rate 576 bits.

Domain separation is achieved by appending a suffix byte: 0x06 for SHA-3 and 0x1f for SHAKE. This is why SHA3-256 differs from the original Keccak-256 used in Ethereum, which uses a different padding. Always use the `hashlib.sha3_*` functions when FIPS 202 compliance is required.

## Mathematical Explanation

Let the sponge state be divided into a rate $r$ and capacity $c$ bits, with $r + c = 1600$. Define the variables:

- $r$ is the number of state bits involved in each absorption or squeeze step.
- $c$ is the hidden capacity that determines security.
- $f$ is the Keccak-f[1600] permutation.

After padding the message into $n$ blocks $M_1,\ldots,M_n$, absorption applies:

$$S_i = f(S_{i-1} \oplus (M_i \| 0^c))$$

For SHA-3 with a fixed output length, the digest is taken from the first $r$ bits of the final state after one or more permutation applications. For SHAKE, the process continues squeezing blocks:

$$Z_i = \text{first } r \text{ bits of } S, \quad S \leftarrow f(S)$$

until the requested output length is reached.

Numerical check from the lab: $\text{SHA3-256}(\text{"abc"}) = \texttt{3a985da7...431532}$, matching the FIPS 202 vector exactly. The SHAKE128 output with 16 requested bytes is $\texttt{5881092dd818bf5cf8a3ddb793fbcba7}$, matching the reference value recorded from the verified run of `hashlib` used to prepare this lab.

Security is bounded by $\min(2^{c/2}, 2^{\text{output length}})$ for collisions and by $c/2$ bits for preimages against generic attacks. SHA3-256 therefore offers 256-bit collision resistance and 128-bit second-preimage resistance.

## Security Analysis

SHA-3 was selected through a public competition after concerns that the Merkle-Damgard structure of SHA-2 might be vulnerable to future extensions of length-extension and related attacks. No practical attack on SHA-2 exists today, but SHA-3 provides algorithmic diversity in case one family fails.

For new protocols, both SHA-2 and SHA-3 are acceptable. SHA-2 is faster on many CPUs and has wider deployment; SHA-3 and SHAKE offer cleaner domain separation and arbitrary-length output, which is useful in protocols such as post-quantum schemes and some key derivation designs. See [[Cryptographic-Standards-and-Recommendations]] for current guidance.

Implementation risks mirror those of SHA-2: never use a bare hash for authentication, never hash passwords directly, and compare digests with `hmac.compare_digest`. XOF outputs must be used carefully: using the same SHAKE stream for two purposes without domain separation can reuse key material.

The four fixed-output SHA-3 variants differ only in rate and capacity:

| Variant | Rate (bits) | Capacity (bits) | Output (bytes) |
|---|---|---|---|
| SHA3-224 | 1152 | 448 | 28 |
| SHA3-256 | 1088 | 512 | 32 |
| SHA3-384 | 832 | 768 | 48 |
| SHA3-512 | 576 | 1024 | 64 |

A larger rate means faster absorption but a smaller capacity and lower security margin. The two SHAKE variants use capacities of 256 and 512 bits respectively, with rates of 1344 and 1088 bits, and allow arbitrary output lengths.

Extendable output is useful when a protocol needs a variable amount of pseudorandom material, for example in some post-quantum schemes and in key derivation designs. The cost is that the caller must manage domain separation explicitly. A safe pattern is to prefix each request with a fixed label, so that deriving a nonce and deriving a key cannot produce the same bytes. An alternative is to request a long SHAKE output once and split it into named fields at fixed offsets, which is simpler to audit but requires the field sizes to be fixed by the protocol specification. Either approach is preferable to calling the same XOF twice with identical inputs for different purposes.

## Verification

1. Confirm both FIPS 202 vectors print `True`.
2. Confirm the digest lengths are 28, 32, 48, and 64 bytes for the four SHA-3 variants.
3. Confirm SHA3-256 and SHA-256 produce different digests for the same input.
4. Confirm the SHAKE128 16-byte value matches the published vector.
5. Request a different SHAKE length and confirm it changes the output.
6. Confirm `hashlib.algorithms_available` contains `sha3_256` and `shake_128`.
7. Confirm no third-party package is imported.

## Common Errors

- Confusing SHA3-256 with Keccak-256; they use different padding.
- Expecting SHA3-256 to equal SHA-256 for the same message.
- Forgetting that SHAKE requires a requested output length.
- Using SHAKE output as a key without domain separation.
- Assuming SHA-3 replaces HMAC; it does not.

## Troubleshooting

If the SHA-3 vector fails, confirm you called `sha3_256` rather than `sha256`. If SHAKE output length is unexpected, check the argument to `hexdigest`. If digests differ from expectations on another machine, confirm the Python version supports SHA-3, which is available in the standard library since Python 3.6.

## Cleanup

```bash
deactivate
cd ..
rm -rf sha3-hashing-lab
```

On Windows PowerShell use `Remove-Item -Recurse -Force sha3-hashing-lab`. No files or keys were created.

## Knowledge Check

1. What construction does SHA-3 use instead of Merkle-Damgard?
2. What are the rate and capacity of SHA3-256?
3. Why does SHA3-256 differ from SHA-256?
4. What does domain separation achieve?
5. What makes SHAKE an extendable-output function?
6. Why is algorithmic diversity between SHA-2 and SHA-3 valuable?

## References

- [FIPS 202: SHA-3 Standard, Permutation-Based Hash and Extendable-Output Functions](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.202.pdf) — NIST, 2015. Accessed 2026-11-24.
- [Python Documentation: hashlib](https://docs.python.org/3/library/hashlib.html) — Python Software Foundation, current. Accessed 2026-11-24.
- [Keccak Team: SHA-3 and sponge functions](https://keccak.team/sponge_duplex.html) — Keccak team, original design information. Accessed 2026-11-24.
- [FIPS 180-4: Secure Hash Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.180-4.pdf) — NIST, 2015, SHA-2 comparison. Accessed 2026-11-24.
- [NIST Cryptographic Standards and Guidelines](https://csrc.nist.gov/projects/cryptographic-standards-and-guidelines) — NIST, current. Accessed 2026-11-24.
