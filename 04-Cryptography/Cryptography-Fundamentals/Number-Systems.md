---
title: Number Systems
aliases:
  - Positional Number Systems
  - Bases and Radices
tags:
  - cryptography
  - mathematics
  - number-systems
  - foundations
type: math
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Number Systems

> [!info]+ Key idea
>
> A number system is a consistent rule for writing numbers as strings of digits, where the position of each digit determines its contribution to the total value. Cryptography treats keys, plaintexts, and ciphertexts as integers or bit strings, so fluency in decimal, binary, octal, and hexadecimal representation is a prerequisite for every later note.

## 1. What a number system actually is

A number is an abstract quantity. A numeral is a written symbol or string that represents that quantity. A number system (also called a numeral system) is the agreed set of rules that maps numerals to quantities. The rules specify three things: the set of allowed symbols, how positions are weighted, and how to combine the weighted symbols into a single value.

Most systems in use today are positional, meaning the value of a digit depends on where it sits. In the decimal string 537, the digit 5 contributes five hundreds, the 3 contributes three tens, and the 7 contributes seven ones. The same three symbols arranged as 735 produce a different quantity. A non-positional system, such as Roman numerals, uses additive and subtractive rules instead of position; these are historically interesting but almost irrelevant to cryptography because they are awkward for arithmetic.

The base (also called the radix) of a positional system is the number of distinct digit symbols available and the factor by which position weights increase. Decimal uses base 10 with digits 0 through 9. Binary uses base 2 with digits 0 and 1. Hexadecimal uses base 16 with digits 0 through 9 followed by A through F, where A stands for 10 and F stands for 15.

Formally, a numeral consisting of digits $d_k d_{k-1} \ldots d_1 d_0$ in base $b$ represents the integer

\[ N = \sum_{i=0}^{k} d_i \, b^{i} \]

where $b$ is an integer greater than 1 called the base, $k$ is the index of the leftmost digit so that the numeral has $k+1$ digits, $d_i$ is the digit at position $i$ counted from the right starting at zero, and each digit satisfies $0 \le d_i < b$. The rightmost position $i=0$ is called the least significant digit and the leftmost position $i=k$ is the most significant digit. This single definition covers every base; only the value of $b$ and the allowed digit symbols change.

## 2. Why several bases coexist

Humans favour decimal because we have ten fingers and because civilisations that developed written arithmetic standardised on ten. Babylonian astronomers used base 60, which is why an hour has 60 minutes and a circle has 360 degrees; 60 is highly composite and makes many fractions terminate. The Maya used base 20. The Indian subcontinent developed the decimal place-value system with a symbol for zero, which reached Europe through the Islamic world and became the global standard for written mathematics.

Computers favour binary because their underlying hardware has two stable physical states: a transistor is either conducting or not, a capacitor is either charged or not, and a voltage is either high or low. Mapping the two binary digits 0 and 1 onto these two states gives the simplest and most noise-tolerant physical implementation. Claude Shannon's 1937 master's thesis showed that Boolean algebra can describe any logical relationship using only the operations AND, OR, and NOT, which operate on two-valued variables. That result connects binary arithmetic directly to digital circuit design.

Octal (base 8) and hexadecimal (base 16) exist as compact shorthand for binary. Because $8 = 2^{3}$ and $16 = 2^{4}$, each octal digit replaces exactly three binary digits and each hexadecimal digit replaces exactly four. A 256-bit key is 64 hexadecimal characters but 256 binary characters, so hex is far easier for humans to read, copy, and compare. You will see hexadecimal constantly in AES test vectors, hash digests, certificates, and key encodings.

## 3. The number system hierarchy

The following diagram places the everyday number sets in relationship to one another. Each arrow means that every member of the lower set is also a member of the upper set. Understanding this hierarchy matters because modular arithmetic later constructs a new set, the integers modulo $n$, whose members behave like a finite version of the integers rather than like the reals.

```mermaid
flowchart TD
    N["Natural numbers: 1 2 3 and so on"] --> Z["Integers: negative zero and positive"]
    Z --> Q["Rational numbers: fractions of integers"]
    Q --> R["Real numbers: all points on the number line"]
    R --> C["Complex numbers: real plus imaginary parts"]
    Z --> ZN["Integers modulo n: a finite arithmetic system"]
    ZN --> MOD["Modular arithmetic used throughout cryptography"]
```

Notice that the integers modulo $n$ branch off from the integers rather than from the reals. That branch point is the conceptual heart of Module 1: when we reduce modulo $n$, we leave the infinite world of ordinary integer arithmetic and enter a finite world with its own addition and multiplication rules. The branch labelled "Integers modulo n" becomes the foundation of [[Modular-Arithmetic]], [[Congruences]], [[Prime-Numbers]], and eventually RSA and Diffie-Hellman.

## 4. Converting between bases

Conversion relies entirely on the positional definition given earlier. To convert a numeral in base $b$ to decimal, expand it as a sum of powers of $b$ and evaluate.

Worked example: convert $101101_2$ to decimal. The subscript 2 indicates base 2. The digits from right to left are 1, 0, 1, 1, 0, 1 at positions 0 through 5. Applying the definition:

\[ N = 1 \cdot 2^{5} + 0 \cdot 2^{4} + 1 \cdot 2^{3} + 1 \cdot 2^{2} + 0 \cdot 2^{1} + 1 \cdot 2^{0} \]

where each power of 2 is the weight of its position. Evaluating the powers gives $32 + 0 + 8 + 4 + 0 + 1 = 45$. Therefore $101101_2 = 45_{10}$.

Worked example: convert $\text{2A}_{16}$ to decimal. Here the base $b$ is 16, the digit 2 sits at position 1, and the digit A sits at position 0 and has value 10.

\[ N = 2 \cdot 16^{1} + 10 \cdot 16^{0} = 32 + 10 = 42 \]

Therefore $\text{2A}_{16} = 42_{10}$.

To convert a decimal integer to another base, repeatedly divide by the target base and record the remainders. The remainders read from last to first form the numeral.

Worked example: convert $45_{10}$ to binary. Divide 45 by 2 to get quotient 22 remainder 1. Divide 22 by 2 to get quotient 11 remainder 0. Divide 11 by 2 to get quotient 5 remainder 1. Divide 5 by 2 to get quotient 2 remainder 1. Divide 2 by 2 to get quotient 1 remainder 0. Divide 1 by 2 to get quotient 0 remainder 1. Reading the remainders upward from the last gives 101101, confirming the earlier result.

Converting between binary and hexadecimal is a matter of grouping. Starting from the right, split the binary string into groups of four, padding the leftmost group with zeros if needed, then replace each group with its hex digit. The binary string 101101 becomes 0010 1101, which is 2 and D, so $101101_2 = \text{2D}_{16}$. The reverse expansion works digit by digit: $A_{16}$ becomes $1010_2$.

## 5. Signed integers and two's complement

Unsigned binary strings represent only non-negative values. Cryptography needs signed values too, for example when interpreting field elements as integers in elliptic curve arithmetic or when handling offset values in implementations. Three historical conventions exist for representing negative numbers in a fixed width of $n$ bits.

Sign-magnitude reserves the most significant bit as a sign bit, with 0 meaning positive and 1 meaning negative, while the remaining $n-1$ bits give the magnitude. One's complement forms a negative number by flipping every bit of the positive representation. Two's complement forms a negative number by flipping every bit and then adding 1 to the result. Two's complement is the universal choice in modern processors because it has exactly one representation of zero and because ordinary binary addition produces correct results for signed operands without a separate sign-handling circuit.

For an $n$-bit two's complement word with bits $b_{n-1} b_{n-2} \ldots b_0$, the represented integer is

\[ V = - b_{n-1} \, 2^{n-1} + \sum_{i=0}^{n-2} b_i \, 2^{i} \]

where $n$ is the word width in bits, $b_i$ is the bit at position $i$ with $b_i \in \{0, 1\}$, $b_{n-1}$ is the sign bit, and the summation runs over the remaining $n-1$ positions. The weight of the sign bit is negative, which is what makes the representation work.

Worked example: interpret the 8-bit pattern 11110010 as a two's complement integer. The sign bit $b_7$ is 1, so its contribution is $-1 \cdot 2^{7} = -128$. The remaining bits are 1110010 at positions 6 down to 0, with ones at positions 6, 5, 4, and 1. Their sum is $64 + 32 + 16 + 2 = 114$. Adding gives $-128 + 114 = -14$. To verify, compute the two's complement of 14: 14 in 8-bit binary is 00001110, flipping gives 11110001, and adding 1 gives 11110010 as required.

The representable range of an $n$-bit two's complement word is $-2^{n-1}$ through $2^{n-1} - 1$. For 8 bits this is -128 to 127. Programmers encounter the asymmetry when they see that negating -128 in 8 bits overflows back to -128, because +128 cannot be represented. Cryptographic code that reduces field elements or computes differences must widen variables enough to avoid such overflow, a point developed further in [[Binary-Arithmetic]].

## 6. Ordinary integer arithmetic versus modular arithmetic

Everything above describes ordinary integer arithmetic, which operates on an infinite set and never wraps around. If you add 1 repeatedly to 45 you eventually reach 100, then 1000, then a million, with no upper bound. Modular arithmetic changes this by declaring a modulus $n$ and treating two integers as the same object whenever their difference is a multiple of $n$. In the world modulo 12, adding one hour to 11 o'clock produces 12 o'clock and adding one more produces 1 o'clock; the values cycle rather than grow without limit.

The contrast matters because ordinary arithmetic and modular arithmetic agree on addition, subtraction, and multiplication in the sense that reducing the ordinary result modulo $n$ gives the modular result, but they diverge sharply on division and order. In ordinary integer arithmetic, 3 has no integer inverse because there is no integer $x$ with $3x = 1$. In arithmetic modulo 7, the number 5 is the inverse of 3 because $3 \cdot 5 = 15$ and 15 leaves remainder 1 when divided by 7. Ordinary integers also have a meaningful ordering, while the integers modulo $n$ form a cycle with no compatible notion of "less than". These differences are the subject of [[Modular-Arithmetic]] and [[Multiplicative-Inverses]].

## 7. Number systems in cryptographic algorithms

Every practical cryptographic algorithm ultimately manipulates bit strings, and every bit string can be read as an integer in base 2 or as a shorter string in base 16.

- AES operates on a 128-bit block, written as 16 bytes. Its internal S-box is defined over the finite field with 256 elements, whose elements are written as bytes and manipulated with binary polynomial arithmetic; see [[Finite-Fields]] and [[Polynomials-over-Finite-Fields]].
- SHA-256 processes 512-bit message blocks and produces a 256-bit digest conventionally printed as 64 hexadecimal characters.
- RSA and Diffie-Hellman work with integers hundreds or thousands of bits long, often encoded as hexadecimal byte strings using standards such as PKCS#1; see [[Prime-Numbers]] and [[Congruences]].
- Elliptic curve cryptography represents curve coordinates as integers modulo a prime, and curve25519 uses a prime of the form $2^{255} - 19$ whose binary structure makes reduction efficient.
- Base64 encoding maps three bytes, that is 24 bits, onto four printable characters of 6 bits each, allowing binary keys and ciphertexts to travel through text-only channels such as email and PEM files.
- Hash comparison and key fingerprint display almost always use hexadecimal because a human can spot a changed nibble more easily than a changed byte expressed in decimal.

## 8. Working with bases in Python

Python integers are arbitrary precision, so they can hold RSA-sized values without special libraries. The built-in functions convert between bases and format output. The following educational script demonstrates the conversions and signed interpretation discussed above.

```python
# Educational demonstration of number system conversion in Python

def to_binary(value: int) -> str:
    """Return the binary digits of a non-negative integer without the prefix."""
    if value < 0:
        raise ValueError("This helper accepts non-negative values only")
    return bin(value)[2:]


def from_binary(digits: str) -> int:
    """Interpret a string of binary digits as an integer."""
    return int(digits, 2)


def to_twos_complement(value: int, width: int) -> str:
    """Encode a signed integer using width bits of two's complement."""
    limit = 1 << (width - 1)
    if not -limit <= value < limit:
        raise ValueError("Value does not fit in the requested width")
    encoded = value & ((1 << width) - 1)
    return format(encoded, f"0{width}b")


def from_twos_complement(digits: str) -> int:
    """Decode a two's complement bit string into a signed integer."""
    value = int(digits, 2)
    sign_bit = 1 << (len(digits) - 1)
    return value - (1 << len(digits)) if value & sign_bit else value

print(to_binary(45))                  # 101101
print(from_binary("101101"))          # 45
print(format(42, "X"))                # 2A
print(int("2A", 16))                  # 42
print(to_twos_complement(-14, 8))     # 11110010
print(from_twos_complement("11110010"))  # -14
```

The bitwise AND in `to_twos_complement` with $(2^{n} - 1)$ keeps the low $n$ bits of a negative integer, which is exactly the two's complement encoding. The decoder subtracts $2^{n}$ when the sign bit is set, implementing the negative weight of the most significant bit from the formula earlier. Both helpers enforce the representable range, because silently truncating a value that does not fit is a common source of cryptographic implementation bugs.

Dependencies are the Python 3.11 standard library only. Installation is not required. The expected output is the six values shown in the comments. Run the file with `python number_systems_demo.py` and compare each line. A common error is passing a string with a `0b` or `0x` prefix to `int` without specifying base 0; use `int("0b101101", 0)` in that case.

## 9. Common mathematical mistakes

- Writing a digit that is not less than the base, such as $19_{8}$ or $2_{2}$. A digit must always lie strictly between 0 and $b-1$, so $19_{8}$ is not a valid octal numeral.
- Confusing the subscript with an exponent. In $101101_2$, the subscript names the base; it does not mean the number is squared.
- Dropping leading zeros when grouping binary into hexadecimal. The string 101101 must be padded to 0010 1101 before grouping from the right, otherwise the leftmost group has only two bits and converts incorrectly.
- Forgetting that two's complement has a range asymmetric about zero. Negating the most negative value in a fixed width wraps to itself, which can silently corrupt a computation.
- Assuming hexadecimal is a different kind of number. It is the same integer written with a different base; the arithmetic does not change, only the representation does.
- Treating a bit string and an integer as interchangeable without fixing an endian convention. The bytes `01 00` represent 256 in big-endian order and 1 in little-endian order, and confusing the two breaks signature and hash encodings.
- Carrying decimal intuition into modular arithmetic. The statement $7 + 8 = 3$ is false in ordinary arithmetic but true modulo 12, and the modulus must always be stated explicitly.

## 10. Where to go next

This note establishes representation. [[Binary-Arithmetic]] develops operations directly on bit strings, including shifts, masks, and carry handling. [[Modular-Arithmetic]] then introduces the finite arithmetic that most public-key cryptography is built on. Together these two notes convert the ability to write numbers into the ability to compute with them securely.

## References

- [Handbook of Applied Cryptography, Chapter 2](https://cacr.uwaterloo.ca/hac/) — Menezes, A. J., van Oorschot, P. C., and Vanstone, S. A., CRC Press, 1996. Accessed 2026-11-24.
- [A Computational Introduction to Number Theory and Algebra](https://shoup.net/ntb/) — Shoup, V., Cambridge University Press, 2nd edition, 2008. Accessed 2026-11-24.
- [Discrete Mathematics and Its Applications](https://www.mheducation.com/) — Rosen, K. H., McGraw-Hill, 8th edition, 2019. Accessed 2026-11-24.
- [The Art of Computer Programming, Volume 2: Seminumerical Algorithms](https://www-cs-faculty.stanford.edu/~knuth/taocp.html) — Knuth, D. E., Addison-Wesley, 3rd edition, 1997. Accessed 2026-11-24.
- [NIST FIPS 197: Advanced Encryption Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.197.pdf) — NIST, 2001. Accessed 2026-11-24.
- [NIST FIPS 180-4: Secure Hash Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.180-4.pdf) — NIST, 2015. Accessed 2026-11-24.
- [RFC 8017: PKCS #1, RSA Cryptography Specifications Version 2.2](https://www.rfc-editor.org/rfc/rfc8017) — IETF, 2016. Accessed 2026-11-24.
- [Python 3 documentation: Built-in Types](https://docs.python.org/3/library/stdtypes.html) — Python Software Foundation, current. Accessed 2026-11-24.
