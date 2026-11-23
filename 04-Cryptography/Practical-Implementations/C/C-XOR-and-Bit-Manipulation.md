---
title: "Lab: C XOR and Bit Manipulation"
aliases:
  - C XOR Lab
  - Bit Manipulation in C
tags:
  - cryptography
  - c
  - lab
  - bitwise
type: lab
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Lab: C XOR and Bit Manipulation

> [!info]+ Key idea
>
> XOR is the workhorse of cryptography: it combines bits without carrying, it is its own inverse, and it underlies stream ciphers, One-Time Pads, S-box construction, and mixing in hash functions. This lab builds the bitwise vocabulary in C and shows both the power and the danger of naive XOR encryption.

> [!warning]+ Educational code only
>
> The repeated-key XOR program in this lab is a teaching device. It is not a secure cipher and must never protect real data. All examples use local files and invented plaintexts.

## Lab Title

Bitwise Operations in C and a Repeated-Key XOR Demonstration

## Objective

You will learn how C represents unsigned integers as bits, how XOR, AND, OR, shifts, and masks behave, and how these operations implement a toy XOR cipher. You will then break that cipher with a known-plaintext observation so that you understand why XOR is safe only when the key is truly random, single-use, and as long as the message.

## Difficulty

Beginner. You need basic C variables, loops, arrays, and pointers. No prior cryptography library experience is required.

## Learning Outcomes

After completing this lab you will be able to:

- Explain bitwise XOR, AND, OR, NOT, and shifts at the bit level.
- Predict the result of a mask, a shift, and an XOR from a short binary string.
- Write a C program that XORs a byte buffer with a repeating key.
- Explain why XOR is self-inverse and how that enables decryption.
- Show why key reuse in a stream cipher leaks plaintext relationships.
- Distinguish an educational XOR demo from a real stream cipher such as ChaCha20 (see [[ChaCha20]] and [[One-Time-Pad]]).

## Prerequisites

- Basic C syntax: `int`, `unsigned char`, arrays, `for` loops, functions.
- Comfort with hexadecimal and binary notation; see [[Number-Systems]] and [[Binary-Arithmetic]].
- A compiler and terminal. The compilation flags are explained in the Commands and Code section.

## Required Software

| Item | Purpose | Assumed version |
|---|---|---|
| GCC or Clang | Compile C programs | GCC 12+ or Clang 15+ |
| `make` (optional) | Automate builds | GNU Make 4.x |
| Linux, macOS, or WSL | Run the binaries | current |
| Text editor | Edit source files | any |

OpenSSL is not needed for this particular lab because the code uses only the C standard library. The secure-cleanup topic is covered properly in [[C-Memory-and-Cleanup]].

## Environment Setup

Create a dedicated folder and confirm the compiler works:

```bash
mkdir -p ~/crypto-labs/c/xor
cd ~/crypto-labs/c/xor
gcc --version
```

The `mkdir -p` command creates the folder and any missing parents. The `cd` command enters it. The final command prints the compiler version; if it is missing, install `build-essential` on Debian or Ubuntu, `gcc` on Fedora or RHEL, or Xcode command line tools on macOS.

This lab writes no secrets to disk. All data stays in memory inside the example program.

## Initial State

You start with an empty working directory. There are no keys, no ciphertext files, and no network connections. The only inputs are string literals inside the source file you are about to create.

> [!note]+ Unsigned types matter
>
> Bitwise operations in C are defined on integer types, but right-shifting a negative signed integer is implementation-defined. Use `unsigned int`, `uint8_t`, or `uint32_t` whenever you manipulate bits so that the behaviour is portable and predictable.

## Step-by-Step Procedure

1. Predict the result of `0xA5 XOR 0x3C` by writing both bytes in binary and XORing column by column.
2. Create `bits.c` with helper functions that print a byte in binary and demonstrate masks and shifts.
3. Compile and run `bits.c`. Compare the printed values with your hand calculation.
4. Create `xor_demo.c` with an encrypt function and a decrypt function that both call the same XOR routine.
5. Compile and run it. Confirm that decrypting the ciphertext returns the original plaintext.
6. Change the key from `KEY` to a single repeated byte and observe that the pattern becomes visible in the ciphertext.
7. Apply a known plaintext (for example, a guessed word at a known position) to recover the repeating key, then decrypt the rest.
8. Delete the binaries at the end of the lab.

## Commands and Code

First, the bit-level demo. Save this as `bits.c`:

```c
#include <stdio.h>
#include <stdint.h>

/* Print one byte as eight binary digits, most significant bit first. */
static void print_bits(uint8_t value)
{
    for (int i = 7; i >= 0; i--) {
        putchar((value & (1u << i)) ? '1' : '0');
    }
}

int main(void)
{
    uint8_t a = 0xA5;
    uint8_t b = 0x3C;
    uint8_t low_nibble_mask = 0x0F;

    printf("a      = 0x%02X  ", a);
    print_bits(a);
    printf("\nb      = 0x%02X  ", b);
    print_bits(b);
    printf("\na XOR b= 0x%02X  ", (uint8_t)(a ^ b));
    print_bits((uint8_t)(a ^ b));
    printf("\na AND b= 0x%02X  ", (uint8_t)(a & b));
    print_bits((uint8_t)(a & b));
    printf("\na OR b = 0x%02X  ", (uint8_t)(a | b));
    print_bits((uint8_t)(a | b));
    printf("\nlow nibble of a = 0x%02X\n", (uint8_t)(a & low_nibble_mask));
    printf("a >> 4          = 0x%02X\n", (uint8_t)(a >> 4));
    printf("a << 1          = 0x%02X\n", (uint8_t)(a << 1));

    return 0;
}
```

Compile with warnings enabled and run:

```bash
gcc -std=c11 -Wall -Wextra -Wpedantic -O2 bits.c -o bits
./bits
```

The flags mean: `-std=c11` selects the C11 language standard; `-Wall` enables the common warning set; `-Wextra` adds more checks; `-Wpedantic` warns about non-standard extensions; `-O2` enables optimisation; `-o bits` names the output binary.

Now the XOR program. Save this as `xor_demo.c`:

```c
#include <stdio.h>
#include <string.h>
#include <stdint.h>

#define MAX_LEN 256

/* XOR is its own inverse: the same function encrypts and decrypts. */
static void xor_bytes(uint8_t *out, const uint8_t *in, size_t len,
                      const uint8_t *key, size_t key_len)
{
    if (key_len == 0) {
        return;
    }
    for (size_t i = 0; i < len; i++) {
        out[i] = (uint8_t)(in[i] ^ key[i % key_len]);
    }
}

/* Print a buffer as hexadecimal bytes. */
static void print_hex(const char *label, const uint8_t *buf, size_t len)
{
    printf("%s (%zu bytes): ", label, len);
    for (size_t i = 0; i < len; i++) {
        printf("%02X ", buf[i]);
    }
    putchar('\n');
}

int main(void)
{
    const uint8_t key[] = {'K', 'E', 'Y'};
    const size_t key_len = sizeof(key);

    const char message[] = "ATTACK AT DAWN";
    size_t msg_len = strlen(message);

    uint8_t plaintext[MAX_LEN];
    uint8_t ciphertext[MAX_LEN];
    uint8_t recovered[MAX_LEN];

    if (msg_len > MAX_LEN) {
        fprintf(stderr, "message too long\n");
        return 1;
    }

    memcpy(plaintext, message, msg_len);
    xor_bytes(ciphertext, plaintext, msg_len, key, key_len);
    print_hex("plaintext", plaintext, msg_len);
    print_hex("ciphertext", ciphertext, msg_len);

    xor_bytes(recovered, ciphertext, msg_len, key, key_len);
    printf("recovered text: %.*s\n", (int)msg_len, (char *)recovered);

    if (memcmp(recovered, plaintext, msg_len) == 0) {
        printf("round trip succeeded\n");
    } else {
        printf("round trip FAILED\n");
        return 1;
    }

    return 0;
}
```

Compile and run it:

```bash
gcc -std=c11 -Wall -Wextra -Wpedantic -O2 xor_demo.c -o xor_demo
./xor_demo
```

The `i % key_len` expression indexes the key cyclically. When `i` reaches the key length, the index wraps to zero, which is exactly the repeating-key behaviour. The `memcmp` call checks the round trip; note that it is used here for equality of a non-secret test string, not for comparing secret values. For secret comparison use a constant-time primitive such as `CRYPTO_memcmp`, described in [[C-OpenSSL-HMAC]].

## Expected Output

The following output is illustrative, taken from the logic of the program above, not copied from a recorded terminal session. Reproduce it locally before trusting it.

```text
a      = 0xA5  10100101
b      = 0x3C  00111100
a XOR b= 0x99  10011001
a AND b= 0x24  00100100
a OR b = 0xBD  10111101
low nibble of a = 0x05
a >> 4          = 0x0A
a << 1          = 0x4A
```

For the XOR demo, the exact ciphertext depends on the key and message above. The important observations are that the recovered text equals the plaintext and that the program prints `round trip succeeded`. Changing one bit of the key changes many bits of the ciphertext.

## Technical Explanation

XOR, written as `^` in C and as $a \oplus b$ in mathematics, returns 1 exactly when its two input bits differ. The truth table gives four cases: 0 XOR 0 is 0, 0 XOR 1 is 1, 1 XOR 0 is 1, and 1 XOR 1 is 0. Because of this, XOR has three properties that matter in cryptography.

First, XOR is self-inverse. For any bit $b$, $b \oplus b = 0$ and $b \oplus 0 = b$. Therefore $(p \oplus k) \oplus k = p$. The same operation that hides the plaintext restores it, which is why one function serves as both encrypt and decrypt in the code above.

Second, XOR has no carry. Unlike addition, each bit is independent of its neighbours. This makes XOR extremely cheap in hardware and software, which is why stream ciphers generate a keystream and XOR it with the plaintext. It is also why a bad keystream is catastrophic: any structure in the keystream passes directly into the ciphertext.

Third, XOR composes cleanly. If you XOR two ciphertexts produced with the same keystream, the keystream cancels: $(p_1 \oplus k) \oplus (p_2 \oplus k) = p_1 \oplus p_2$. This is the two-time pad weakness and the reason nonce reuse in AES-GCM and ChaCha20-Poly1305 is a severe failure (see [[Nonce-Reuse-Symmetric]]).

The mask `0x0F` keeps only the low four bits of a byte because its binary form is `00001111`. AND with a mask clears bits where the mask is zero. A shift right by four moves the high nibble into the low nibble position. Combined, these two operations extract a nibble, a pattern used constantly in S-box implementations and byte-oriented hash functions.

## Mathematical Explanation

For bytes, XOR is addition in the vector space $(\mathbb{F}_2)^8$. Each byte is an eight-element vector over the field with two elements, and XOR is component-wise addition modulo 2. If $p$ is the plaintext byte, $k$ the key byte, and $c$ the ciphertext byte, then

\[ c = p \oplus k, \qquad p = c \oplus k \]

where $\oplus$ denotes bitwise addition modulo 2. The repeated-key variant uses $k_i = K_{i \bmod L}$, with $L$ the key length and $K$ the key array. The keystream is periodic with period $L$.

That periodicity is the whole weakness. If an attacker knows $p_i$ at two positions $i$ and $j$ with the same key byte, then $c_i \oplus c_j = p_i \oplus p_j$, which reveals the relationship between two plaintext bytes without revealing the key itself. With enough guessed text, the full repeating key can be recovered by counting byte frequencies at each key position. This is the classical Vigenere cryptanalysis problem; see [[Vigenere-Cipher]] and [[Frequency-Analysis]].

A One-Time Pad fixes this by using a key that is truly random, at least as long as the message, and never reused. Then the keystream has no period and the ciphertext is information-theoretically secure.

## Security Analysis

The toy cipher in this lab fails every modern requirement. It offers no integrity, so an attacker who flips a bit in the ciphertext flips the matching bit in the plaintext. It offers no authentication, so an attacker can modify messages undetected. It reuses a three-byte key, so known plaintext immediately exposes it. It has no nonce, so every message with the same key produces related ciphertexts.

> [!warning]+ Do not use ECB or home-made XOR ciphers for real data
>
> The pattern leaks in an ECB-encrypted image and in a repeating-key XOR ciphertext have the same root cause: deterministic reuse of a fixed transformation. Use an authenticated mode such as AES-GCM (see [[GCM]] and [[C-OpenSSL-AES-GCM]]) or ChaCha20-Poly1305 instead.

The bit operations themselves are extremely important in legitimate code. S-box lookup tables, bit-sliced implementations, GF(2^8) multiplication in AES MixColumns, parity checks, and mask-based constant-time selection all rely on the same primitives. Learning them here pays off in [[C-AES-Structural-Demo]] and [[C-Educational-Hash]].

## Verification

To verify the bitwise demo, check these hand calculations:

- `0xA5 XOR 0x3C` equals `0x99` because `10100101 XOR 00111100 = 10011001`.
- `0xA5 AND 0x0F` equals `0x05`, which extracts the low nibble.
- `0xA5 >> 4` equals `0x0A`, the high nibble moved down.

To verify the XOR demo, confirm that the program reports a successful round trip, then deliberately change one byte of the key and re-run: the ciphertext should change completely while the recovered text becomes garbage. Finally, run under a sanitiser if available:

```bash
gcc -std=c11 -Wall -Wextra -fsanitize=address,undefined bits.c -o bits_asan
./bits_asan
```

The AddressSanitizer and UndefinedBehaviorSanitizer options detect out-of-bounds access and undefined shifts. They are a habit worth building for all later labs.

## Common Errors

- `warning: left shift count >= width of type` means you shifted by 8 or more on an 8-bit value after integer promotion confusion. Cast to a wider unsigned type before shifting when needed.
- Garbage in the recovered text usually means a different key was used for decryption, or the key length changed.
- `strlen` returns the length without the terminating NUL, so printing with `%s` on a decrypted buffer is unsafe unless you add your own terminator. The example uses `%.*s` with an explicit length.
- Using plain `char` for bit operations can produce sign extension on platforms where `char` is signed. Use `uint8_t`.

## Troubleshooting

If the printed binary digits look reversed, you have confused most-significant-bit-first with least-significant-bit-first order. Both are valid conventions, but you must state which one you use. The helper function above prints bit 7 first.

If XOR with a key containing non-ASCII bytes prints unreadable output, remember that ciphertext is binary data. Print it in hexadecimal as the example does rather than with `%s`.

## Cleanup

Remove the compiled binaries when you are done:

```bash
rm -f bits bits_asan xor_demo
```

No keys or sensitive files were created, so no secure deletion is needed for this lab.

## Knowledge Check

1. What is `0xFF XOR 0xFF`? What about `0xFF XOR 0x00`?
2. Explain in one sentence why XOR is its own inverse.
3. If two messages encrypted with the same repeating key are XORed together, what remains?
4. Why is a mask of `0x0F` used to extract a nibble?
5. Name one real cipher that uses XOR internally and explain what makes it safe compared with this demo.

## References

- [XOR swap and bitwise operations, C standard library documentation](https://en.cppreference.com/w/c/language/operator_arithmetic) — cppreference, current. Accessed 2026-11-24.
- [FIPS 197: Advanced Encryption Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.197.pdf) — NIST, 2001. Accessed 2026-11-24.
- [NIST SP 800-90A Revision 1: Recommendation for Random Number Generation Using Deterministic Random Bit Generators](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-90Ar1.pdf) — NIST, 2015. Accessed 2026-11-24.
- [GCC Command Options](https://gcc.gnu.org/onlinedocs/gcc/Invoking-GCC.html) — GNU Project, current. Accessed 2026-11-24.
- [AddressSanitizer](https://clang.llvm.org/docs/AddressSanitizer.html) — LLVM Project, current. Accessed 2026-11-24.
- [SEI CERT C Coding Standard: Express arithmetic results correctly](https://wiki.sei.cmu.edu/confluence/display/c/INT30-C.+Ensure+that+unsigned+integer+operations+do+not+wrap) — Carnegie Mellon University, current. Accessed 2026-11-24.
