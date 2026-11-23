---
title: "Educational RSA"
aliases:
  - Python Toy RSA Lab
  - RSA with Small Primes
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

# Educational RSA

> [!info]+ Key idea
>
> RSA encryption is modular exponentiation with a public exponent, and decryption is modular exponentiation with a private exponent derived from the prime factors of the modulus. This lab builds a complete RSA system from the two small primes 61 and 53 so every number can be checked by hand, then shows exactly why the result is not secure.

> [!warning]+ Educational implementation only
>
> The modulus 3233 can be factored by a child with a calculator. This code exists to make the mathematics visible, as required by [[Introduction-to-RSA]] and the final assessment in the learning plan. Never use it to protect data. Real RSA is implemented with a maintained library in [[RSA-with-Maintained-Library]].

## Lab Title

Educational RSA — deriving keys from two small primes, encrypting and decrypting a numeric message, and demonstrating the insecurity of toy parameters.

## Objective

By the end of this lab you will be able to:

1. Generate a toy RSA key pair from two small primes.
2. Explain the role of $n$, $\phi(n)$, $e$, and $d$.
3. Encrypt and decrypt a message using modular exponentiation.
4. Verify the correctness relation $ed \equiv 1 \pmod{\phi(n)}$.
5. Factor the toy modulus and derive the private key as an attacker would.
6. State which security properties this construction lacks and how production RSA addresses them.

## Difficulty

Intermediate. You need modular arithmetic from [[Modular-Arithmetic-Lab]] and modular inverses from [[Modular-Inverse-Lab]].

## Learning Outcomes

After completing this lab you can:

- Derive $n = pq$ and $\phi(n) = (p-1)(q-1)$ from two primes.
- Compute $d = e^{-1} \bmod \phi(n)$ with the extended Euclidean algorithm.
- Apply $c = m^e \bmod n$ and $m = c^d \bmod n$.
- Explain why the message must be smaller than the modulus.
- Demonstrate that knowing the factorisation breaks the system completely.

## Prerequisites

- [[Introduction-to-RSA]], [[RSA-Key-Generation]], [[RSA-Encryption]], [[RSA-Decryption]].
- [[Eulers-Totient-Function]], [[Eulers-Theorem]], [[Multiplicative-Inverses]].
- [[Extended-Euclidean-Algorithm-Lab]] and [[Modular-Inverse-Lab]].
- Python 3.11+ with the standard library.

## Required Software

- Python 3.11+.
- Terminal and text editor. No third-party packages.

## Environment Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
```

On Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

## Initial State

A fresh directory with an active virtual environment. No keys exist yet; the lab generates them deterministically from the fixed small primes 61 and 53.

## Step-by-Step Procedure

1. Confirm the environment is active.
2. Create `educational_rsa.py` with the implementation below.
3. Run it and record $n$, $\phi(n)$, $e$, $d$, and the ciphertext.
4. Verify each value by hand using the formulas in the mathematical section.
5. Run the attacker section to see the private key recovered from the factorisation.
6. Change the message to a value larger than $n$ and observe that decryption fails to recover it.
7. Complete verification and cleanup.

## Commands and Code

```python
"""Toy RSA implementation. INSECURE. Standard library only."""

from math import isqrt

# Educational primes, chosen so n and phi(n) are easy to verify by hand.
P = 61
Q = 53
E = 17
MESSAGE = 65


def egcd(a: int, b: int) -> tuple[int, int, int]:
    """Return (g, x, y) with a*x + b*y == gcd(a, b)."""
    old_r, r = a, b
    old_s, s = 1, 0
    old_t, t = 0, 1
    while r != 0:
        q = old_r // r
        old_r, r = r, old_r - q * r
        old_s, s = s, old_s - q * s
        old_t, t = t, old_t - q * t
    return old_r, old_s, old_t


def mod_inverse(a: int, n: int) -> int:
    """Return a^-1 mod n, reusing the extended Euclidean algorithm."""
    g, x, _ = egcd(a, n)
    if g != 1:
        raise ValueError("no inverse exists")
    return x % n


def generate_keys(p: int, q: int, e: int) -> tuple[int, int, int]:
    """Return (n, phi, d) for the toy key pair."""
    n = p * q
    phi = (p - 1) * (q - 1)
    d = mod_inverse(e, phi)
    return n, phi, d


def encrypt(message: int, e: int, n: int) -> int:
    """Compute c = m^e mod n using square-and-multiply inside pow."""
    if message < 0 or message >= n:
        raise ValueError("message must satisfy 0 <= m < n")
    return pow(message, e, n)


def decrypt(ciphertext: int, d: int, n: int) -> int:
    """Compute m = c^d mod n."""
    return pow(ciphertext, d, n)


def factor_small(n: int) -> tuple[int, int]:
    """Trial-divide a small modulus, illustrating an attacker's first step."""
    for candidate in range(2, isqrt(n) + 1):
        if n % candidate == 0:
            return candidate, n // candidate
    raise ValueError("no factor found with trial division")


def main() -> None:
    n, phi, d = generate_keys(P, Q, E)
    print("Educational RSA key generation (INSECURE)")
    print(f"  p = {P}, q = {Q}")
    print(f"  n = p*q = {n}")
    print(f"  phi(n) = (p-1)(q-1) = {phi}")
    print(f"  e = {E}")
    print(f"  d = e^-1 mod phi = {d}")
    print(f"  check e*d mod phi = {(E * d) % phi}")

    c = encrypt(MESSAGE, E, n)
    print("\nEncryption and decryption")
    print(f"  message m = {MESSAGE}")
    print(f"  c = m^e mod n = {c}")
    print(f"  m = c^d mod n = {decrypt(c, d, n)}")

    print("\nAttacker view: factor the public modulus")
    fp, fq = factor_small(n)
    attacker_phi = (fp - 1) * (fq - 1)
    attacker_d = mod_inverse(E, attacker_phi)
    print(f"  recovered factors: {fp} and {fq}")
    print(f"  recovered d: {attacker_d}")
    print(f"  matches real d: {attacker_d == d}")


if __name__ == "__main__":
    main()
```

Line-by-line notes on the important parts:

- `P`, `Q`, `E`, and `MESSAGE` are fixed educational constants. Real systems generate large random primes with a library; see [[RSA-with-Maintained-Library]].
- `generate_keys` computes the modulus and Euler's totient, then delegates the inverse to the routine from [[Modular-Inverse-Lab]] rather than reimplementing it.
- `encrypt` rejects messages outside $0 \le m < n$. RSA operates on residues modulo $n$, so a longer message must be split and padded, which raw toy RSA does not do.
- `pow(message, e, n)` performs fast modular exponentiation. It is the same operation used by real RSA, only with tiny numbers here.
- `factor_small` uses trial division because the modulus is tiny. Factoring a real 2048-bit modulus is infeasible with classical algorithms, which is the entire basis of RSA security.
- The attacker section reconstructs $d$ from the factors, showing that the private key is completely determined by the factorisation.

Run it:

```bash
python educational_rsa.py
```

## Expected Output

Illustrative output from Python 3.13 follows.

```text
Educational RSA key generation (INSECURE)
  p = 61, q = 53
  n = p*q = 3233
  phi(n) = (p-1)(q-1) = 3120
  e = 17
  d = e^-1 mod phi = 2753
  check e*d mod phi = 1

Encryption and decryption
  message m = 65
  c = m^e mod n = 2790
  m = c^d mod n = 65

Attacker view: factor the public modulus
  recovered factors: 61 and 53
  recovered d: 2753
  matches real d: True
```

Every number here matches the classic textbook example, so you can verify the whole system with pencil and paper.

## Technical Explanation

RSA is an asymmetric cryptosystem whose security rests on the difficulty of factoring the product of two large primes. The public key is $(n,e)$ and the private key is $(n,d)$, where $d$ is the inverse of $e$ modulo $\phi(n)$. Encryption and decryption are the same operation with different exponents.

The toy key generation follows four steps: choose primes $p$ and $q$, compute $n = pq$, compute $\phi(n) = (p-1)(q-1)$, then choose $e$ coprime to $\phi(n)$ and compute $d = e^{-1} \bmod \phi(n)$. Real implementations add many more checks, including minimum prime sizes and safe exponent selection, as described in [[RSA-Key-Generation]] and FIPS 186-5.

Correctness comes from Euler's theorem: $m^{\phi(n)} \equiv 1 \pmod n$ when $\gcd(m,n)=1$. Because $ed = 1 + k\phi(n)$, we get $c^d = m^{ed} = m^{1+k\phi(n)} \equiv m \pmod n$, which is why decryption recovers the message. The full derivation is in [[RSA-Mathematical-Foundations]].

Raw RSA as implemented here is deterministic and malleable. Encrypting the same message twice gives the same ciphertext, and multiplying two ciphertexts multiplies the underlying messages modulo $n$. Production RSA uses padding such as OAEP, explained in [[RSA-OAEP]], to randomise the encoding and provide semantic security.

## Mathematical Explanation

Define the variables:

- $p = 61$ and $q = 53$ are distinct secret primes.
- $n = pq = 3233$ is the public modulus.
- $\phi(n) = (p-1)(q-1) = 60 \cdot 52 = 3120$ is Euler's totient.
- $e = 17$ is the public exponent, chosen with $\gcd(e, \phi(n)) = 1$.
- $d = e^{-1} \bmod \phi(n) = 2753$ is the private exponent.
- $m = 65$ is the message, with $0 \le m < n$.
- $c$ is the ciphertext.

Key relation:

$$ed \equiv 1 \pmod{\phi(n)}$$

Check: $17 \cdot 2753 = 46801$, and $46801 = 15 \cdot 3120 + 1$, so the remainder is 1.

Encryption:

$$c = m^e \bmod n = 65^{17} \bmod 3233 = 2790$$

Decryption:

$$m = c^d \bmod n = 2790^{2753} \bmod 3233 = 65$$

Correctness argument: since $ed = 1 + k\phi(n)$ for some integer $k$,

$$c^d = (m^e)^d = m^{ed} = m^{1 + k\phi(n)} = m \cdot (m^{\phi(n)})^k \equiv m \cdot 1^k \equiv m \pmod n$$

The step $m^{\phi(n)} \equiv 1 \pmod n$ is Euler's theorem from [[Eulers-Theorem]], valid because $\gcd(m,n)=1$ here.

Attacker computation: from the public $n = 3233$, trial division finds $3233 = 61 \cdot 53$. The attacker computes $\phi(n) = 3120$ and $d = 17^{-1} \bmod 3120 = 2753$, exactly the private exponent. No secret information was needed beyond the public modulus.

## Security Analysis

This system is broken for several independent reasons. The modulus is trivially factorable, so the private key is recoverable from public data. The message space is only 3233 values, so an attacker can encrypt every possible message and build a lookup table. Encryption is deterministic, leaking equality of messages. There is no padding, so the algebraic structure of RSA allows ciphertext manipulation. There is no authentication of the sender or the ciphertext.

Production RSA addresses these issues with 2048-bit or 3072-bit moduli, standard public exponents, OAEP padding for encryption, PSS padding for signatures, and careful implementation hygiene. Even then, RSA is typically used only to encapsulate a symmetric key or sign a hash, not to encrypt bulk data; see [[Key-Encapsulation]] and [[RSA-with-Maintained-Library]].

Side-channel attacks are another concern. Exponentiation with secret exponents can leak through timing or power consumption unless constant-time techniques are used, as described in [[Side-Channel-Attacks]].

## Verification

1. Confirm $n = 3233$ and $\phi(n) = 3120$.
2. Confirm $(17 \cdot 2753) \bmod 3120 = 1$.
3. Confirm $65^{17} \bmod 3233 = 2790$ with an independent calculator.
4. Confirm $2790^{2753} \bmod 3233 = 65$.
5. Confirm the attacker recovers the same $d$ from the factors.
6. Try `encrypt(4000, E, n)` and confirm the input check raises `ValueError`.
7. Encrypt the same message twice and confirm the ciphertext is identical, demonstrating determinism.

## Common Errors

- Reusing $p$ as $\phi(n)$ instead of computing $(p-1)(q-1)$.
- Choosing $e$ not coprime to $\phi(n)$, which makes the inverse undefined.
- Using a message greater than or equal to $n$, which loses information on reduction.
- Assuming small examples are representative of real security; they are not.
- Using raw RSA for real data without padding.

## Troubleshooting

If `mod_inverse` raises `ValueError`, check that $\gcd(e,\phi(n)) = 1$. If decryption returns a different number, confirm the same $n$ is used in both directions and that the message was below $n$. If factorisation fails, confirm the modulus was built from the intended primes.

## Cleanup

```bash
deactivate
cd ..
rm -rf educational-rsa-lab
```

On Windows PowerShell use `Remove-Item -Recurse -Force educational-rsa-lab`. No long-lived keys were created; the toy key pair exists only in memory.

## Knowledge Check

1. Derive $n$ and $\phi(n)$ from $p = 61$ and $q = 53$.
2. Why must $e$ be coprime to $\phi(n)$?
3. Verify the key relation $ed \equiv 1 \pmod{\phi(n)}$ numerically.
4. Explain why an attacker who factors $n$ can recover $d$.
5. Why is raw RSA deterministic and why is that a problem?
6. What does OAEP add that this lab's encryption lacks?

## References

- [RSA (cryptosystem)](https://en.wikipedia.org/wiki/RSA_(cryptosystem)) — Wikipedia contributors, general reference. Accessed 2026-11-24.
- [FIPS 186-5: Digital Signature Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.186-5.pdf) — NIST, 2023, RSA key generation requirements. Accessed 2026-11-24.
- [RFC 8017: PKCS #1 v2.2](https://www.rfc-editor.org/rfc/rfc8017) — IETF, 2016, RSA cryptography specifications including OAEP and PSS. Accessed 2026-11-24.
- [Python Documentation: pow](https://docs.python.org/3/library/functions.html#pow) — Python Software Foundation, current. Accessed 2026-11-24.
- [NIST Cryptographic Standards and Guidelines](https://csrc.nist.gov/projects/cryptographic-standards-and-guidelines) — NIST, current. Accessed 2026-11-24.
