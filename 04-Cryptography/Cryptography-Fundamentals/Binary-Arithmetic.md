---
title: Binary Arithmetic
aliases:
  - Bitwise Arithmetic
  - Base-Two Computation
tags:
  - cryptography
  - mathematics
  - binary
  - computer-arithmetic
type: math
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Binary Arithmetic

> [!info]+ Key idea
>
> Binary arithmetic is ordinary arithmetic performed on strings of bits, where each position has weight $2^{i}$ and carries propagate from right to left. Cryptography depends on it because keys, blocks, and hashes are bit strings, and because operations such as XOR and shift form the raw material of stream ciphers, block cipher components, and finite-field multiplication.

## 1. Bits, bytes, and words

A bit (short for binary digit) is a value that is either 0 or 1. A byte is a group of eight bits and can represent $2^{8} = 256$ distinct values, usually the integers 0 through 255. A word is the natural unit of the processor, typically 32 or 64 bits. Cryptographic specifications count everything in bits: AES has a block size of 128 bits, SHA-256 produces a 256-bit digest, and a common RSA modulus is 2048 bits.

The value of an unsigned bit string $b_{n-1} b_{n-2} \ldots b_1 b_0$ of length $n$ is

\[ X = \sum_{i=0}^{n-1} b_i \, 2^{i} \]

where $n$ is the number of bits, $i$ is the position index counted from the right starting at zero, $b_i$ is the bit at position $i$ with $b_i \in \{0, 1\}$, and $2^{i}$ is the weight of that position. The rightmost bit $b_0$ is the least significant bit and the leftmost bit $b_{n-1}$ is the most significant bit.

## 2. Addition and carry propagation

Binary addition follows the same column-by-column method as decimal addition, except that each column can only produce the sums 0, 1, or 2, and a sum of 2 writes 0 and carries 1 into the next column. If $a_i$ and $b_i$ are the bits of two operands at position $i$, and $c_i$ is the carry entering that position, then the output bit $s_i$ and the outgoing carry $c_{i+1}$ satisfy

\[ a_i + b_i + c_i = s_i + 2 \, c_{i+1} \]

where $a_i, b_i, c_i, s_i, c_{i+1}$ are all single bits, $c_0 = 0$ is the initial carry into the least significant position, and the equation states that the total in a column equals the written bit plus twice the carried bit. This device is called a full adder and the chain of full adders is called a ripple-carry adder.

The following diagram shows how one column passes its carry to the next.

```mermaid
flowchart LR
    A["Operand bit a i"] --> FA["Full adder at position i"]
    B["Operand bit b i"] --> FA
    C["Incoming carry c i"] --> FA
    FA --> S["Result bit s i"]
    FA --> D["Outgoing carry c i plus 1"]
    D --> NEXT["Full adder at position i plus 1"]
```

The diagram makes an important implementation point visible: the carry of one position becomes the input of the next, so the worst-case delay of a naive adder grows linearly with the word length. That is one reason very wide arithmetic, such as the 2048-bit multiplications in RSA, is implemented with specialised algorithms rather than by chaining thousands of single-bit adders.

Worked example: add $101101_2$ and $001110_2$. These are 45 and 14 in decimal, so the expected sum is 59, which is $111011_2$. Column by column from the right, with the carry written above the next column:

- Position 0: $1 + 0 + 0 = 1$, so $s_0 = 1$ and $c_1 = 0$.
- Position 1: $0 + 1 + 0 = 1$, so $s_1 = 1$ and $c_2 = 0$.
- Position 2: $1 + 1 + 0 = 2$, so $s_2 = 0$ and $c_3 = 1$.
- Position 3: $1 + 1 + 1 = 3$, so $s_3 = 1$ and $c_4 = 1$ because $3 = 1 + 2 \cdot 1$.
- Position 4: $0 + 0 + 1 = 1$, so $s_4 = 1$ and $c_5 = 0$.
- Position 5: $1 + 0 + 0 = 1$, so $s_5 = 1$ and $c_6 = 0$.

Reading the result bits from $s_5$ down to $s_0$ gives 111011, matching the decimal check.

## 3. Subtraction and the meaning of two's complement

Subtraction can be reduced to addition by representing the subtrahend in two's complement. To compute $A - B$ in $n$ bits, flip every bit of $B$, add 1, and add the result to $A$. Any carry out of the most significant position is discarded when working with fixed-width unsigned values.

Worked example: compute $45 - 14$ in 8 bits. The number 45 is 00101101 and 14 is 00001110. Flipping the bits of 14 gives 11110001 and adding 1 gives 11110010, which is the two's complement representation of -14. Adding 00101101 and 11110010 gives 100001111, a 9-bit result whose leading 1 is discarded, leaving 00011111, which is 31 in decimal. The check $45 - 14 = 31$ confirms the method.

The reason the discarded carry is harmless is that an $n$-bit unsigned arithmetic unit computes results modulo $2^{n}$. The 9-bit answer 100001111 equals $256 + 31$, and reducing modulo 256 gives 31. This is the first concrete meeting point between binary arithmetic and [[Modular-Arithmetic]]: a fixed-width register behaves like the integers modulo $2^{n}$ whether or not the programmer intended it.

## 4. Shifts, multiplication, and division

Shifting a bit string left by $k$ positions appends $k$ zeros on the right and multiplies the unsigned value by $2^{k}$, provided no bits are lost off the left end. Shifting right by $k$ positions discards $k$ low bits and divides the unsigned value by $2^{k}$, rounding down. In Python the operators are `<<` and `>>`.

Worked example: $13_{10} = 1101_2$. Shifting left by three gives $1101000_2 = 104_{10}$, and indeed $13 \cdot 8 = 104$. Shifting 13 right by one gives $110_2 = 6_{10}$, and $\lfloor 13 / 2 \rfloor = 6$. The discarded bit was 1, which is why division by shifting rounds down for unsigned values.

Multiplication in general is repeated addition with shifts. To compute $A \cdot B$, examine each bit $b_i$ of the multiplier; if $b_i = 1$, add $A$ shifted left by $i$ positions to an accumulator. This schoolbook method costs roughly $n^{2}$ single-bit operations for $n$-bit operands and is still the basis of many fast multiplication routines that reduce the constant factor with larger radices.

## 5. Bitwise logical operations

Beyond addition, a processor provides four logical operations that act independently on each bit position. They are defined by truth tables on single bits and then applied column by column to whole words.

| Operation | Symbol in Python | Rule for one bit pair | Typical cryptographic use |
|---|---|---|---|
| AND | `&` | Output 1 only when both inputs are 1 | Masking and extracting selected bits |
| OR | $\vert$ in notation, `\|` in Python | Output 1 when at least one input is 1 | Combining flag bits |
| XOR | `^` | Output 1 when the inputs differ | One-time pads, stream ciphers, AES round keys |
| NOT | `~` | Flip 0 to 1 and 1 to 0 | Complement inside two's complement negation |

The XOR operation deserves special attention. For bits $x$ and $y$, XOR is addition modulo 2, written $x \oplus y = (x + y) \bmod 2$. It is its own inverse, because $x \oplus y \oplus y = x$ for every $x$ and $y$. It also has no carries, so each bit of an XOR result depends only on the corresponding input bits. These properties make XOR the natural combining operation for a one-time pad: a plaintext bit string $P$ and a key bit string $K$ of equal length produce ciphertext $C = P \oplus K$, and the receiver recovers $P = C \oplus K$. The same property is used in AES when the round key is combined with the state, and in ChaCha20 when the keystream is combined with the message.

Worked example of masking: suppose an 8-bit value is 10110110 and we want only the low four bits. The mask is 00001111, where ones mark the positions to keep. Computing 10110110 AND 00001111 gives 00000110, which is 6 in decimal. To clear the low four bits instead, use the complement mask 11110000, giving 10110000. To flip the low four bits, XOR with 00001111, giving 10111001.

Endianness describes the order in which bytes of a multi-byte value are stored or transmitted. Big-endian stores the most significant byte first, while little-endian stores the least significant byte first. The 32-bit value $0\text{x}12345678$ is stored as bytes 12 34 56 78 in big-endian and 78 56 34 12 in little-endian. Network protocols traditionally use big-endian order, which is why it is sometimes called network byte order. Hash and signature encodings must state an endian convention explicitly, because reversing the bytes of a digest produces a completely different value.

## 6. Carryless arithmetic and the AES connection

Ordinary binary multiplication uses XOR for the sum and AND with a carry for each partial product. If the carry is removed, the result is carryless multiplication, also called polynomial multiplication over the field with two elements. In this system, adding two bits means XOR, so $1 + 1 = 0$ rather than 2. The elements are polynomials whose coefficients are bits, and the bit string 10001011 represents the polynomial $x^{7} + x^{3} + x + 1$, where each bit $b_i$ is the coefficient of $x^{i}$.

AES performs exactly this kind of arithmetic inside its MixColumns step and in the finite field used by its S-box. Bytes are treated as polynomials of degree at most 7, multiplication is carryless, and the product is reduced modulo the irreducible polynomial $x^{8} + x^{4} + x^{3} + x + 1$, whose hexadecimal representation is $0\text{x}11\text{B}$. The reason AES uses this structure is that carryless multiplication has no carries, so the operation spreads input bits across output bits in a way that is efficient in both hardware and software and that gives good diffusion properties. A full development appears in [[Polynomials-over-Finite-Fields]], with the underlying algebra in [[Finite-Fields]].

Elliptic curve cryptography also uses binary fields in some parameter sets, where curve coordinates are elements of $\mathbb{F}_{2^{m}}$ and point addition uses carryless field operations. Curves over prime fields are more common in modern standards, but the binary-field case shows the same design principle: represent field elements as bit strings and implement arithmetic with shifts and XOR.

## 7. Ordinary integer arithmetic versus fixed-width binary arithmetic

In ordinary integer arithmetic the expression $255 + 1$ equals 256, and 256 is a distinct value with a distinct representation. In an 8-bit unsigned register the same expression produces 0 because the ninth bit is discarded. The register is performing arithmetic modulo $2^{8}$, so its results belong to the finite set $\{0, 1, \ldots, 255\}$ and the number line closes into a cycle.

This difference has two practical consequences. First, overflow that is harmless in a mathematical proof can change the meaning of a cryptographic computation. Multiplying two 16-bit values and storing the result in 16 bits discards the high half, which can turn a correct modular result into an incorrect one if the intended modulus was not $2^{16}$. Second, the wraparound is sometimes useful: reduction modulo $2^{n}$ is free on an $n$-bit machine because it is exactly what the hardware already does. Implementations of primes of the form $2^{k} - c$, such as the prime $2^{255} - 19$ used by curve25519, exploit this by replacing expensive division with a small number of shifts and additions.

## 8. Python implementation of core binary operations

The following educational script implements the operations discussed above with explicit bit widths so that truncation behaviour is visible. Python has unbounded integers, so masks are needed to emulate fixed-width registers.

```python
# Educational binary arithmetic helpers with explicit word widths

def unsigned(value: int, width: int) -> int:
    """Reduce an integer modulo 2 raised to width."""
    return value & ((1 << width) - 1)


def add_nbits(a: int, b: int, width: int) -> tuple[int, int]:
    """Return the wrapped sum and the carry out of the top bit."""
    total = a + b
    return unsigned(total, width), total >> width


def ripples(a: int, b: int, width: int) -> int:
    """Add two bit strings one column at a time using XOR and AND."""
    carry = 0
    result = 0
    for i in range(width):
        bit_a = (a >> i) & 1
        bit_b = (b >> i) & 1
        sum_bit = bit_a ^ bit_b ^ carry
        carry = (bit_a & bit_b) | (carry & (bit_a ^ bit_b))
        result |= sum_bit << i
    return result


def carryless_multiply(a: int, b: int) -> int:
    """Multiply polynomials over the field with two elements using XOR."""
    product = 0
    while b:
        if b & 1:
            product ^= a
        a <<= 1
        b >>= 1
    return product

print(format(ripples(45, 14, 8), "08b"))      # 00111101
print(add_nbits(255, 1, 8))                   # (0, 1)
print(format(carryless_multiply(0b11, 0b11), "b"))  # 101
```

In `ripples`, the expression `bit_a ^ bit_b ^ carry` is the sum bit $s_i$ and the expression `(bit_a & bit_b) | (carry & (bit_a ^ bit_b))` computes the outgoing carry $c_{i+1}$, both derived from the full-adder equation earlier. In `carryless_multiply`, the accumulator uses XOR instead of addition, so no carry is ever generated and the result is a polynomial product over the field with two elements. The illustrative output `101` corresponds to $(x + 1)(x + 1) = x^{2} + 1$, because the middle term $2x$ vanishes when coefficients are taken modulo 2.

Dependencies are the Python 3.11 standard library only. No installation is required. The values shown are computed by the code as written and were verified by inspection against the worked examples; no cryptographic library or external test vector was used. The script is educational and must not be used to implement production cryptography, because it has no constant-time guarantees and performs no input validation beyond the fixed-width helper.

## 9. Cryptographic algorithms that use binary arithmetic

- AES uses XOR for AddRoundKey, byte shifts and carryless multiplication for MixColumns, and bitwise rotations in its key schedule.
- ChaCha20 uses 32-bit addition, rotation, and XOR in each quarter-round; the ARX design, meaning addition, rotation, and XOR, avoids lookup tables and is therefore resistant to many cache-timing attacks.
- SHA-256 uses right shifts and rotations together with bitwise AND, OR, and XOR in its compression function.
- One-time pads and stream ciphers combine keystream and message with XOR, relying on the self-inverse property.
- RSA and Diffie-Hellman need big-integer multiplication built from many fixed-width binary operations, with Montgomery reduction using shifts and masked additions.
- Elliptic curve implementations over binary fields use carryless multiplication and reduction with XOR and shifts.
- HMAC and many MAC constructions XOR a key with an inner or outer pad, as specified in [[Rings]]-adjacent constructions and RFC 2104.

## 10. Common mathematical mistakes

- Confusing logical shift with arithmetic shift. A right logical shift fills with zeros, while a right arithmetic shift fills with the sign bit and therefore preserves the sign of a two's complement value. Using the wrong one changes negative values.
- Forgetting that Python's `~` operator returns a negative number because of infinite two's complement semantics. Apply a width mask, as the `unsigned` helper does, before printing or comparing.
- Losing the carry out of a multiplication and assuming the low half of the product is the correct answer modulo an arbitrary prime. Truncation gives reduction modulo $2^{n}$, not modulo the intended prime.
- Treating XOR as a form of addition with carries. XOR over 8 bits and addition modulo 256 agree only when the operands have no overlapping 1 bits.
- Assuming endianness does not matter for symmetric keys. Reversing the bytes of a key produces a different key, and some libraries expect big-endian while others expect little-endian.
- Shifting by an amount greater than or equal to the word width. In C this is undefined behaviour, and in Python it produces a larger integer rather than zero; both can silently break code ported between languages.
- Presenting fixed-width arithmetic as if it were the integers. Always state the width and the implied modulus when writing equations for an implementation.

## 11. Where to go next

[[Number-Systems]] introduced the representations, and this note developed operations on them. [[Modular-Arithmetic]] generalises the wraparound behaviour seen in fixed-width registers to arbitrary moduli and introduces the algebraic rules that make public-key cryptography possible. [[Finite-Fields]] then specialises those rules to the carryless world that AES uses.

## References

- [Handbook of Applied Cryptography, Chapter 2 and Chapter 14](https://cacr.uwaterloo.ca/hac/) — Menezes, A. J., van Oorschot, P. C., and Vanstone, S. A., CRC Press, 1996. Accessed 2026-11-24.
- [NIST FIPS 197: Advanced Encryption Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.197.pdf) — NIST, 2001. Accessed 2026-11-24.
- [NIST FIPS 180-4: Secure Hash Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.180-4.pdf) — NIST, 2015. Accessed 2026-11-24.
- [RFC 7539: ChaCha20 and Poly1305 for IETF Protocols](https://www.rfc-editor.org/rfc/rfc7539) — IETF, 2015. Accessed 2026-11-24.
- [RFC 7748: Elliptic Curves for Security](https://www.rfc-editor.org/rfc/rfc7748) — IETF, 2016. Accessed 2026-11-24.
- [The Art of Computer Programming, Volume 2: Seminumerical Algorithms](https://www-cs-faculty.stanford.edu/~knuth/taocp.html) — Knuth, D. E., Addison-Wesley, 3rd edition, 1997. Accessed 2026-11-24.
- [Python 3 documentation: Bitwise Operations on Integers](https://docs.python.org/3/library/stdtypes.html) — Python Software Foundation, current. Accessed 2026-11-24.
