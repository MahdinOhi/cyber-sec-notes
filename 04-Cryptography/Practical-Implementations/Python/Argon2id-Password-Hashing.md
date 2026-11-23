---
title: "Argon2id Password Hashing"
aliases:
  - Python Argon2id Lab
  - argon2-cffi PasswordHasher Lab
tags:
  - cryptography
  - python
  - password-hashing
  - lab
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Argon2id Password Hashing

> [!info]+ Key idea
>
> Argon2id is the winner of the Password Hashing Competition and is the recommended default for storing passwords. It combines data-independent and data-dependent memory access, resists both side-channel and GPU attacks, and stores the salt and parameters inside the encoded hash string. This lab uses `argon2-cffi` to hash, verify, and rehash a dummy password.

> [!warning+] Dummy password only
>
> Use the throwaway string `lab-password-only` in this lab. Never place a real password in source code, a notebook, or command history. Real systems collect passwords through a secure input path and discard them immediately after hashing.

## Lab Title

Argon2id Password Hashing — hashing and verifying a dummy password with `argon2-cffi`, reading the encoded parameters, and testing rehash policy.

## Objective

By the end of this lab you will be able to:

1. Install `argon2-cffi` and configure an `argon2.PasswordHasher`.
2. Hash a password with Argon2id and a unique random salt.
3. Verify a password against a stored hash.
4. Parse the encoded hash to read version, memory, time, and parallelism parameters.
5. Explain why Argon2id is preferred over SHA-256, bcrypt, or scrypt for new systems.
6. Implement a rehash-on-login policy when parameters change.

## Difficulty

Intermediate. You need [[Password-Hashing]] and [[Argon2]] theory.

## Learning Outcomes

After completing this lab you can:

- Choose memory, time, and parallelism parameters for a lab environment.
- Explain the hybrid data-independent and data-dependent phases of Argon2id.
- Describe why memory hardness raises the cost of GPU and ASIC attacks.
- Handle `VerifyMismatchError` safely without revealing which field was wrong.
- Recognise the encoded hash format `$argon2id$v=19$m=...,t=...,p=...$salt$hash`.

## Prerequisites

- [[Password-Hashing]], [[Argon2]], [[Argon2id]], [[Memory-Hard-Functions]].
- [[Salt]], [[Work-Factors]], [[Password-Storage-Design]].
- Python 3.11+ and a virtual environment.

## Required Software

- Python 3.11+.
- `argon2-cffi` version 23 or newer.
- Terminal and text editor.

## Environment Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install "argon2-cffi>=23"
python -c "import argon2; print(argon2.__version__)"
```

On Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install --upgrade pip
pip install "argon2-cffi>=23"
python -c "import argon2; print(argon2.__version__)"
```

This lab was validated with argon2-cffi 25.1.0. The library's `__version__` access may emit a deprecation warning in some releases; the hash operations are unaffected.

## Initial State

A fresh directory with an active environment. No password database exists. The script keeps all hashes in memory and prints them only because they are derived from a public dummy password.

## Step-by-Step Procedure

1. Confirm the environment and library version.
2. Create `argon2id_password_hashing.py` with the code below.
3. Run it and inspect the encoded hash structure.
4. Confirm verification succeeds for the right password and fails for the wrong one.
5. Hash the same password twice and confirm the hashes differ because of unique salts.
6. Inspect the rehash policy check.
7. Complete verification and cleanup.

## Commands and Code

```python
"""Argon2id password hashing lab. Dummy password and lab parameters only."""

from argon2 import PasswordHasher, Type
from argon2.exceptions import VerifyMismatchError

DUMMY_PASSWORD = "lab-password-only"


def make_hasher(memory_kib: int = 19456, time_cost: int = 2, parallelism: int = 1) -> PasswordHasher:
    """Create a PasswordHasher with explicit, lab-sized Argon2id parameters."""
    return PasswordHasher(
        time_cost=time_cost,
        memory_cost=memory_kib,
        parallelism=parallelism,
        hash_len=32,
        salt_len=16,
        type=Type.ID,
    )


def describe_encoded(encoded: str) -> dict[str, str]:
    """Split an Argon2 encoded hash into its human-readable parts."""
    parts = encoded.split("$")
    return {
        "algorithm": parts[1],
        "version": parts[2],
        "parameters": parts[3],
        "salt": parts[4],
        "hash": parts[5],
    }


def main() -> None:
    hasher = make_hasher()
    stored = hasher.hash(DUMMY_PASSWORD)
    fields = describe_encoded(stored)
    print("Argon2id password hashing (dummy password)")
    print("  encoded hash:", stored)
    print("  algorithm:", fields["algorithm"])
    print("  version:", fields["version"])
    print("  parameters:", fields["parameters"])
    print("  salt (base64):", fields["salt"])
    print("  digest (base64):", fields["hash"])

    print("\nVerification")
    print("  correct password accepted:", hasher.verify(stored, DUMMY_PASSWORD))
    try:
        hasher.verify(stored, "wrong-password")
        print("  wrong password accepted: True")
    except VerifyMismatchError:
        print("  wrong password accepted: False")

    second = hasher.hash(DUMMY_PASSWORD)
    print("\nSalt uniqueness")
    print("  two hashes of same password differ:", stored != second)
    print("  both still verify:", hasher.verify(second, DUMMY_PASSWORD))

    print("\nRehash policy")
    print("  rehash needed with current parameters:", hasher.check_needs_rehash(stored))
    stronger = make_hasher(memory_kib=38912)
    print("  rehash needed with stronger parameters:", stronger.check_needs_rehash(stored))


if __name__ == "__main__":
    main()
```

Line-by-line notes on the important parts:

- `type=Type.ID` selects Argon2id, the hybrid variant recommended for most applications. Argon2i resists side channels better, and Argon2d resists time-memory trade-offs better; id combines them, as explained in [[Argon2id]].
- `memory_cost=19456` is 19 MiB, expressed in KiB. This is a deliberately small lab value so the script runs quickly. Production guidance starts much higher and should be calibrated to the host.
- `time_cost=2` is the number of passes over memory. `parallelism=1` uses one lane.
- `salt_len=16` asks for a 128-bit random salt. The library generates a fresh salt on every `hash` call, which is why two hashes of the same password differ.
- `hasher.verify` returns `True` on success and raises `VerifyMismatchError` on failure. Applications should treat all verification failures identically.
- `check_needs_rehash` compares the encoded parameters with the hasher's configuration, enabling a transparent upgrade when policy changes.

Run it:

```bash
python argon2id_password_hashing.py
```

## Expected Output

Illustrative output from Python 3.13 with argon2-cffi 25.1.0 follows. The salt and digest are random and will differ on every run; the structure and Boolean results are stable.

```text
Argon2id password hashing (dummy password)
  encoded hash: $argon2id$v=19$m=19456,t=2,p=1$oEQySnmsplPiNvUZPwG52g$+0Ndm67I+0OX4Z8vgeptfaLEt27zgU4u+URG4cHPrcY
  algorithm: argon2id
  version: v=19
  parameters: m=19456,t=2,p=1
  salt (base64): oEQySnmsplPiNvUZPwG52g
  digest (base64): +0Ndm67I+0OX4Z8vgeptfaLEt27zgU4u+URG4cHPrcY

Verification
  correct password accepted: True
  wrong password accepted: False

Salt uniqueness
  two hashes of same password differ: True
  both still verify: True

Rehash policy
  rehash needed with current parameters: False
  rehash needed with stronger parameters: True
```

The encoded hash stores everything needed to verify: algorithm, version, memory, time, parallelism, salt, and digest. Only the digest and salt are secret-independent; the parameters are public.

## Technical Explanation

Argon2id fills a large block of memory with data derived from the password and salt, then repeatedly mixes those blocks. Memory hardness makes parallel attacks expensive because each guessing attempt needs its own large memory allocation, unlike SHA-256 where a GPU can evaluate millions of candidates cheaply.

Argon2id starts with the data-independent phase of Argon2i, which accesses memory in a pattern that does not depend on secret data and therefore resists cache-timing attacks. It then uses the data-dependent phase of Argon2d, which improves resistance to time-memory trade-off attacks.

The encoded string follows the PHC string format. Storing parameters inside the hash means a database can hold hashes created under different policies, and `check_needs_rehash` can upgrade them the next time a user logs in, as described in [[Password-Storage-Design]].

## Mathematical Explanation

Argon2 is defined over a memory matrix $B$ of $m$ blocks, each 1024 bytes. The hash output depends on the password $P$, salt $S$, and parameters.

Define the variables:

- $m$ is memory in KiB, written as `m=` in the encoded string.
- $t$ is the number of passes, written as `t=`.
- $p$ is the number of parallel lanes, written as `p=`.
- $H_0$ is an initial digest computed from the encoded parameters, password, and salt.

The initial block is:

$$H_0 = H^t\big(H_0 \| P \| S \| \text{params}\big)$$

where $H$ is BLAKE2b and $\text{params}$ encodes $m$, $t$, $p$, the hash length, and the type. The memory blocks are then filled using a compression function $G$ that mixes two blocks:

$$B[i] = G\big(B[i-1], B[\phi(i)]\big)$$

where $\phi(i)$ is an index computed from previous block data in the data-dependent phase. The final digest is the XOR of the last blocks across lanes, truncated to the requested length.

Numerical reading of the lab hash: `m=19456,t=2,p=1` means 19456 KiB of memory, two passes, and one lane. The final 32-byte digest is base64-encoded in the last field. The 16-byte salt is base64-encoded in the second-to-last field.

Security against brute force is determined by the cost per guess. Doubling `m` roughly doubles the memory and time per guess, while doubling `t` doubles the number of passes. Both should be calibrated so a legitimate login takes an acceptable time while mass guessing remains expensive.

## Security Analysis

Never use SHA-256 or SHA-3 directly for password storage; they are designed to be fast, which is exactly wrong for passwords. bcrypt is still acceptable but has a 72-byte input limit and weaker GPU resistance. scrypt is memory-hard but Argon2id has a stronger design and is the current recommendation, as discussed in [[Password-Hashing]] and [[Memory-Hard-Functions]].

Parameters must be tuned on the actual deployment hardware. A value that is comfortable on a developer laptop may be too slow on a production server or too weak on a powerful GPU. Measure the hashing time and choose the largest memory setting that meets latency requirements.

Verification must not reveal whether the username or the password was wrong, and must use constant-time comparison internally, which `argon2-cffi` does. Applications should also consider a pepper stored outside the database, as described in [[Pepper]], and rate limiting login attempts.

## Verification

1. Confirm the encoded hash begins with `$argon2id$v=19$`.
2. Confirm the parameter field is `m=19456,t=2,p=1`.
3. Confirm the correct password verifies and the wrong password raises `VerifyMismatchError`.
4. Confirm two hashes of the same password differ.
5. Confirm both hashes verify successfully.
6. Confirm `check_needs_rehash` is `False` for the original hasher and `True` for the stronger one.
7. Confirm no real password appears anywhere in the script.

## Common Errors

- Using `Type.I` or `Type.D` when Argon2id is intended.
- Setting memory so high that the process is killed or swaps to disk.
- Comparing encoded hashes with `==` instead of calling `verify`.
- Logging passwords or hashes from a real authentication flow.
- Reusing a fixed salt; the library already generates a unique one.

## Troubleshooting

If hashing is slow, lower `memory_cost` for the lab only. If `VerifyMismatchError` appears for the correct password, confirm no trailing whitespace was added to the dummy string. If the encoded string cannot be split into six parts, confirm the library version supports the PHC format.

## Cleanup

```bash
deactivate
cd ..
rm -rf argon2id-password-hashing-lab
```

On Windows PowerShell use `Remove-Item -Recurse -Force argon2id-password-hashing-lab`. No password database or key file was created.

## Knowledge Check

1. Why is Argon2id preferred over SHA-256 for passwords?
2. What do `m`, `t`, and `p` mean in the encoded hash?
3. Why do two hashes of the same password differ?
4. What attack does the data-independent phase resist?
5. How does `check_needs_rehash` support parameter upgrades?
6. Why must verification failures be reported generically?

## References

- [RFC 9106: Argon2 Memory-Hard Function](https://www.rfc-editor.org/rfc/rfc9106) — IETF, 2021. Accessed 2026-11-24.
- [Argon2: the memory-hard function for password hashing and other applications](https://github.com/P-H-C/phc-winner-argon2) — D. Dinu, Y. Coelho, D. Khovratovich, 2016, competition submission. Accessed 2026-11-24.
- [argon2-cffi documentation](https://argon2-cffi.readthedocs.io/) — H. Hildener, current. Accessed 2026-11-24.
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-24.
- [NIST Special Publication 800-63B](https://pages.nist.gov/800-63-3/sp800-63b.html) — NIST, 2017, authentication guidance. Accessed 2026-11-24.
