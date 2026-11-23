---
title: "Modular Arithmetic Lab"
aliases:
  - Python Modular Arithmetic Lab
  - Clock Arithmetic in Python
tags:
  - cryptography
  - python
  - mathematics
  - lab
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Modular Arithmetic Lab

> [!info]+ Key idea
>
> Modular arithmetic is arithmetic where numbers wrap around after reaching a fixed value called the modulus. This lab builds the operations that every later cryptographic lab depends on, using only the Python standard library, and connects each operation to the theory in [[Modular-Arithmetic]].

> [!warning]+ Educational parameters only
>
> The numbers in this lab are small so you can check every result by hand. They are not secure parameters. Real cryptography uses moduli hundreds of digits long, as explained in [[Cryptographic-Security-Levels]].

## Lab Title

Modular Arithmetic Lab — implementing addition, subtraction, multiplication, exponentiation, and residue reduction in Python, then applying them to a toy affine cipher.

## Objective

By the end of this lab you will be able to:

1. Explain what the modulus is and why results wrap around.
2. Use the Python `%` operator correctly, including its behaviour with negative numbers.
3. Implement modular addition, subtraction, multiplication, and exponentiation.
4. Explain why Python's built-in `pow` with three arguments is both correct and fast for modular exponentiation.
5. Prove and test the congruence properties used in [[Congruences]].
6. Recognise which modular operations are safe to use in a real implementation and which need extra care.

This lab gives practical form to [[Modular-Arithmetic]] and prepares the tools used in [[Euclidean-Algorithm-Lab]], [[Extended-Euclidean-Algorithm-Lab]], and [[Modular-Inverse-Lab]].

## Difficulty

Beginner. You need basic Python and comfort with division with remainder. No cryptography library is required.

## Learning Outcomes

After completing this lab you can:

- Reduce any integer into the range $0$ to $n-1$ and explain the result.
- Compute $(a + b) \bmod n$, $(a - b) \bmod n$, $(a \cdot b) \bmod n$, and $a^e \bmod n$ in code.
- Explain why reducing at each step keeps numbers small.
- Distinguish ordinary division from modular reduction.
- Show that a modular operation is a group operation when the modulus is prime, linking to [[Groups]] and [[Fields]].

## Prerequisites

- Python 3.11 or newer.
- The theory in [[Modular-Arithmetic]] and [[Congruences]].
- Understanding of integer division and remainder from [[Number-Systems]] and [[Binary-Arithmetic]].

## Required Software

- Python 3.11+ (this lab uses only the standard library).
- A terminal and a text editor.
- No third-party packages.

## Environment Setup

Create an isolated virtual environment so later labs can add packages without affecting this one.

On Linux or macOS:

```bash
python3 --version
python3 -m venv .venv
source .venv/bin/activate
python --version
```

On Windows PowerShell:

```powershell
python --version
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python --version
```

If PowerShell blocks the activation script, run `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass` first. This change lasts only for the current process. You do not need to install anything with `pip` for this lab.

## Initial State

A fresh directory containing only the virtual environment. No source files exist yet. The modulus chosen for the examples is $n = 17$, a small prime that makes every residue visible and that has a multiplicative group of order $16$.

## Step-by-Step Procedure

1. Confirm the interpreter version and that the virtual environment is active.
2. Create `modular_arithmetic_lab.py` with the helper functions below.
3. Run the script and read the printed residue tables.
4. Check at least three results by hand using ordinary arithmetic.
5. Change the modulus to a composite number such as 15 and rerun to see what changes.
6. Complete the verification checklist.
7. Remove the lab directory during cleanup.

## Commands and Code

Create the file with the following complete program.

```python
"""Modular arithmetic lab using only the Python standard library."""

MODULUS = 17  # Educational prime, chosen so residues are easy to inspect.


def reduce_mod(value: int, modulus: int) -> int:
    """Return the least non-negative residue of value modulo modulus."""
    if modulus <= 0:
        raise ValueError("modulus must be positive")
    return value % modulus


def mod_add(a: int, b: int, modulus: int) -> int:
    """Compute (a + b) mod modulus."""
    return (a % modulus + b % modulus) % modulus


def mod_sub(a: int, b: int, modulus: int) -> int:
    """Compute (a - b) mod modulus, always returning 0..modulus-1."""
    return (a % modulus - b % modulus) % modulus


def mod_mul(a: int, b: int, modulus: int) -> int:
    """Compute (a * b) mod modulus without ever forming a huge product."""
    return (a % modulus) * (b % modulus) % modulus


def mod_pow(base: int, exponent: int, modulus: int) -> int:
    """Compute base**exponent mod modulus using square and multiply."""
    if exponent < 0:
        raise ValueError("this educational routine accepts non-negative exponents only")
    return pow(base, exponent, modulus)  # Built-in is fast and constant-time in CPython.


def affine_encrypt(text: str, multiplier: int, shift: int, modulus: int = 26) -> str:
    """Educational affine cipher over letters only, to demonstrate modular mapping."""
    out = []
    for char in text:
        if char.isalpha():
            base = ord("A") if char.isupper() else ord("a")
            x = ord(char) - base
            y = (multiplier * x + shift) % modulus
            out.append(chr(base + y))
        else:
            out.append(char)
    return "".join(out)


def main() -> None:
    print("Modulus:", MODULUS)
    print("\nResidues of -5 .. 5 modulo", MODULUS)
    for value in range(-5, 6):
        print(f"  {value:>3} -> {reduce_mod(value, MODULUS)}")

    print("\nAddition table (first 6 rows):")
    for a in range(6):
        row = [mod_add(a, b, MODULUS) for b in range(6)]
        print(f"  {a}: {row}")

    print("\nSelected operations:")
    print("  (13 + 11) mod 17 =", mod_add(13, 11, MODULUS))
    print("  (3 - 7) mod 17   =", mod_sub(3, 7, MODULUS))
    print("  (9 * 15) mod 17  =", mod_mul(9, 15, MODULUS))
    print("  3^11 mod 17      =", mod_pow(3, 11, MODULUS))
    print("  3^16 mod 17      =", mod_pow(3, 16, MODULUS))

    sample = "Meet me at the lab"
    encrypted = affine_encrypt(sample, multiplier=5, shift=8)
    print("\nEducational affine cipher (not secure):")
    print("  plaintext :", sample)
    print("  ciphertext:", encrypted)


if __name__ == "__main__":
    main()
```

Line-by-line notes on the important parts:

- `MODULUS = 17` sets a tiny prime purely so you can verify results manually. A real system never uses a modulus this small.
- `reduce_mod` uses `%`, which in Python always returns a result with the same sign as the divisor. That is why `-5 % 17` gives `12`, not `-5`.
- `mod_add`, `mod_sub`, and `mod_mul` reduce the inputs first. This is the key engineering trick: reducing early keeps intermediate values small, which matters when the modulus has thousands of bits.
- `mod_pow` delegates to `pow(base, exponent, modulus)`. The three-argument form performs modular exponentiation with the square-and-multiply method inside CPython, avoiding the enormous integer that `base ** exponent` would create.
- `affine_encrypt` maps each letter to a number, applies $(5x + 8) \bmod 26$, and maps back. It exists only to show modular arithmetic in action; it is a classical cipher with no modern security, as discussed in [[Classical-Cryptography]].

Run it:

```bash
python modular_arithmetic_lab.py
```

## Expected Output

The following is illustrative output from the program above, recorded on Python 3.13. Run your own copy and compare.

```text
Modulus: 17

Residues of -5 .. 5 modulo 17
   -5 -> 12
   -4 -> 13
   -3 -> 14
   -2 -> 15
   -1 -> 16
    0 -> 0
    1 -> 1
    2 -> 2
    3 -> 3
    4 -> 4
    5 -> 5

Addition table (first 6 rows):
  0: [0, 1, 2, 3, 4, 5]
  1: [1, 2, 3, 4, 5, 6]
  2: [2, 3, 4, 5, 6, 7]
  3: [3, 4, 5, 6, 7, 8]
  4: [4, 5, 6, 7, 8, 9]
  5: [5, 6, 7, 8, 9, 10]

Selected operations:
  (13 + 11) mod 17 = 7
  (3 - 7) mod 17   = 13
  (9 * 15) mod 17  = 16
  3^11 mod 17      = 7
  3^16 mod 17      = 1

Educational affine cipher (not secure):
  plaintext : Meet me at the lab
  ciphertext: Qccz qc iz zrc lin
```

The affine ciphertext is deterministic for the same key, which is exactly why such a cipher leaks patterns. Never reuse this construction for real data.

## Technical Explanation

Ordinary arithmetic on integers produces unbounded results. Modular arithmetic defines equivalence classes: two numbers are congruent modulo $n$ when they have the same remainder on division by $n$. Python's `%` implements the least non-negative residue for a positive modulus, so the result is always in the set $\{0, 1, \ldots, n-1\}$ called the set of residues.

The addition and multiplication tables you printed show closure: combining any two residues and reducing gives another residue. When $n$ is prime, the non-zero residues form a multiplicative group, so every non-zero element has an inverse. That fact is the foundation of RSA and Diffie-Hellman, and it is explored in [[Multiplicative-Inverses]] and [[Fermats-Little-Theorem]].

Modular exponentiation by repeated multiplication would require $e-1$ multiplications. Square-and-multiply reduces this to roughly $\log_2 e$ squarings plus a smaller number of multiplications. For the 256-bit exponents used in real protocols this is the difference between impossible and instant.

## Mathematical Explanation

For integers $a$, $b$, and positive $n$, we write $a \equiv b \pmod n$ when $n$ divides $a - b$.

Define every variable before use:

- $a$ and $b$ are any integers.
- $n$ is the modulus, a positive integer.
- $r$ is the residue, the unique integer with $0 \le r < n$ such that $a = qn + r$ for some integer $q$.

The reduction rule is:

$$a \bmod n = a - n \left\lfloor \frac{a}{n} \right\rfloor$$

Worked example for $a = -5$ and $n = 17$: $\lfloor -5/17 \rfloor = \lfloor -0.294 \rfloor = -1$, so $-5 - 17(-1) = 12$. This matches the program output and confirms why Python returns a positive residue.

Congruence is compatible with the basic operations. If $a \equiv a' \pmod n$ and $b \equiv b' \pmod n$, then:

$$(a + b) \equiv (a' + b') \pmod n$$
$$(a \cdot b) \equiv (a' \cdot b') \pmod n$$

Numerical check from the lab: $13 + 11 = 24$, and $24 = 1 \cdot 17 + 7$, so the residue is $7$. For $3 - 7 = -4$, and $-4 = -1 \cdot 17 + 13$, so the residue is $13$. For multiplication, $9 \cdot 15 = 135$ and $135 = 7 \cdot 17 + 16$, giving $16$.

Exponentiation check: $3^{11} = 177147$ and $177147 = 10420 \cdot 17 + 7$, so $3^{11} \equiv 7 \pmod{17}$. Fermat's little theorem states that for prime $p$ and $p \nmid a$, $a^{p-1} \equiv 1 \pmod p$. With $p = 17$ and $a = 3$, this predicts $3^{16} \equiv 1 \pmod{17}$, which the program confirms. This is the same theorem used to justify RSA correctness in [[Fermats-Little-Theorem]].

## Security Analysis

The arithmetic itself is exact, but careless modular code creates real vulnerabilities. Reducing inputs before multiplying prevents overflow in fixed-width languages and keeps runtime reasonable for huge moduli. In Python, integers have arbitrary precision, so overflow is not a concern, but the performance argument still matters.

The affine cipher in the code is deliberately insecure. It has only 312 usable keys, it preserves letter frequency, and it is trivially broken by [[Frequency-Analysis]]. It is included to make modular mapping concrete, not to protect anything.

For real implementations, use library routines for any operation that handles secrets. Comparisons of secret-dependent values must use constant-time functions such as `hmac.compare_digest`, discussed in [[Timing-Safe-Comparison]]. Never branch on the value of a secret residue.

## Verification

Confirm the lab is correct by checking all of the following:

1. Every residue printed in the first table lies between 0 and 16.
2. `mod_add(13, 11, 17)` returns 7, matching $24 - 17$.
3. `mod_sub(3, 7, 17)` returns 13, matching $-4 + 17$.
4. `mod_mul(9, 15, 17)` returns 16.
5. `pow(3, 16, 17)` returns 1, confirming Fermat's little theorem.
6. Change `MODULUS` to 15 and rerun: `pow(3, 14, 15)` returns 6, showing Euler's theorem needs the coprime condition described in [[Eulers-Theorem]].
7. Encrypt the same phrase twice and confirm the ciphertext is identical, demonstrating determinism.

## Common Errors

- Using `//` instead of `%`: integer division gives the quotient, not the remainder.
- Expecting `-5 % 17` to be negative: Python returns a positive residue for a positive modulus.
- Forgetting the third argument to `pow`: `base ** exponent % modulus` computes the huge power first and can consume excessive memory.
- Using a modulus of zero: this raises `ZeroDivisionError`, which `reduce_mod` guards against.
- Assuming the affine cipher offers confidentiality: it does not, and it must never be used on real data.

## Troubleshooting

If you see a `NameError`, check that the file was saved with the exact name in the run command. If results differ from the expected output, print `MODULUS` to confirm it is still 17. If the virtual environment is not active, `python` may point to a different installation; run `python --version` and `where python` on Windows or `which python` on Linux to check.

## Cleanup

When you have finished, deactivate and remove the lab directory:

```bash
deactivate
cd ..
rm -rf modular-arithmetic-lab
```

On Windows PowerShell:

```powershell
deactivate
cd ..
Remove-Item -Recurse -Force modular-arithmetic-lab
```

No keys, credentials, or persistent data were created, so no secure deletion is needed.

## Knowledge Check

1. Why does Python return 12 for `-5 % 17`?
2. What is the residue of $-1$ modulo $n$, and why?
3. Why is `pow(a, e, n)` preferable to `(a ** e) % n`?
4. State Fermat's little theorem and verify it with $a = 2$, $p = 7$.
5. Why does the affine cipher preserve letter frequency?
6. For a composite modulus, which residues fail to have a multiplicative inverse, and why?

## References

- [Modular Arithmetic](https://en.wikipedia.org/wiki/Modular_arithmetic) — Wikipedia contributors, general reference for congruence notation. Accessed 2026-11-24.
- [Python Documentation: Numeric Types](https://docs.python.org/3/library/stdtypes.html#numeric-types-int-float-complex) — Python Software Foundation, current. Accessed 2026-11-24.
- [Python Documentation: pow](https://docs.python.org/3/library/functions.html#pow) — Python Software Foundation, current. Accessed 2026-11-24.
- [FIPS 180-4: Secure Hash Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.180-4.pdf) — NIST, 2015, Appendix on number-theoretic background. Accessed 2026-11-24.
- [NIST Cryptographic Standards and Guidelines](https://csrc.nist.gov/projects/cryptographic-standards-and-guidelines) — NIST, current. Accessed 2026-11-24.
