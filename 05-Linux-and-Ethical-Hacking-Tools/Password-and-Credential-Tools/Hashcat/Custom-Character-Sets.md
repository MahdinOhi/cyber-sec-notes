---
title: Custom Character Sets
aliases:
  - Hashcat Custom Charsets
  - -1 to -4 Options
tags:
  - linux
  - hashcat
  - tool
  - command-reference
type: command-reference
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Custom Character Sets

> [!info]+ Key idea
>
> Custom character sets let a mask use an alphabet you define. They narrow the keyspace when the allowed characters are known, and they are essential for masks that need combinations of the built-in sets.

> [!warning]+ Authorized use only
>
> All sets and masks here describe dummy scenarios. Never use custom sets to attack verifier strings from real systems.

## Introduction

Hashcat's built-in sets cover lowercase, uppercase, digits, symbols, hexadecimal, and all printable characters. Sometimes the right alphabet is a combination or a subset. A password known to use only lowercase letters and digits, for example, is better attacked with a set containing exactly those characters than with the broad `?a` set.

The 6.2.x baseline defines four custom sets, selected with `-1`, `-2`, `-3`, and `-4` and referenced in masks as `?1` through `?4`. Each option takes a string that may contain built-in placeholders and literal characters. Newer versions add more slots; check `-hh` before using `?5` or higher.

## Syntax

Define a set on the command line:

```bash
hashcat --stdout -1 '?l?d' '?1?1?1' | head -8
```

Here `?1` expands to lowercase letters plus digits, and the mask has three positions. The candidate total is 36 cubed.

A set can include literals:

```bash
hashcat --stdout -1 '?labcXYZ' '?1?1' | head -8
```

This defines a set of lowercase letters, digits, and the literal characters `a`, `b`, `c`, `X`, `Y`, and `Z`. Because `a`, `b`, and `c` are already in `?l`, they add nothing; the extra uppercase letters do.

A set can be reference-only:

```bash
hashcat --stdout -1 '?l?u?d?s' -2 '?1' '?2?2' | head -8
```

Referencing one custom set inside another is supported, though it rarely adds value over writing the expansion directly.

Hex mode changes how arguments are interpreted. `--hex-charset` treats a custom set string as hexadecimal bytes, which is useful for non-printable characters. For ordinary lab work with printable ASCII, it is unnecessary.

## Combining sets in a mask

Different positions can use different sets:

```bash
hashcat --stdout -1 '?u' -2 '?l?d' '?1?2?2?2?2?2?2?2' | head -8
```

This models a capital first character followed by seven lowercase-or-digit characters. It is a compact way to encode a policy-driven structure.

Custom sets also work in hybrid modes. A wordlist plus a two-position mask using a set of digits and a fixed symbol covers suffixes such as `42!`.

## Estimating the keyspace

The size of a custom set is the sum of the sizes of its components, with duplicates counted once by the generator. Lowercase is 26, uppercase 26, digits 10, symbols 32 in the built-in `?s`, and the full printable set about 94.

Compute the total by multiplying position sizes. A mask `?1?2?2` with `?1` as uppercase and `?2` as lowercase plus digits gives 26 times 36 squared, or 33,696 candidates. Compare with the tool's report:

```bash
hashcat -a 3 --total-candidates -1 '?u' -2 '?l?d' '?1?2?2'
```

If the reported value differs from your calculation, check for duplicated characters or an unexpected interpretation of a placeholder.

## Practical lab example

Create a generated target for a dummy password that uses a restricted alphabet:

```bash
python3 -c "import hashlib; print(hashlib.md5(b'Abc123').hexdigest())" > lab-set.hash
```

Attack it with a six-position mask using uppercase, lowercase, and digits:

```bash
hashcat -m 0 -a 3 -1 '?u?l?d' lab-set.hash '?1?1?1?1?1?1' --status --session=set-lab
```

This keyspace is large, so for a quick lab use a narrower set derived from the actual characters in the dummy password:

```bash
hashcat -m 0 -a 3 -1 'Abc123' lab-set.hash '?1?1?1?1?1?1' --status
```

The second run tests only 46,656 candidates and should recover the password quickly. It illustrates both the power and the danger of custom sets: knowing the alphabet helps the attacker, and choosing a small alphabet makes a password weak.

## Troubleshooting

Placeholder not recognised: the installed version may not have that custom set slot. Check `-hh`.

Unexpected candidates: a literal question mark must be written as `??`; otherwise it begins a placeholder.

Keyspace larger than expected: a set may include `?a` or `?s` unintentionally. Inspect the expansion with `--stdout`.

No candidates: check quoting. Single quotes prevent the shell from expanding question marks and dollar signs.

Hex mode errors: `--hex-charset` expects an even number of hexadecimal digits. Do not use it with printable strings.

## Security analysis

Custom sets show that password strength depends on the generator, not on appearance. A password using a small alphabet is weak even if it is moderately long, because the keyspace is a smaller power. Conversely, a random password drawn from the full printable range has high entropy per character.

Defensively, generate passwords with a cryptographically secure source over a broad alphabet, or use randomly chosen words from a large list. Never restrict a generated password to a small set for the sake of typing convenience; a password manager removes that constraint.

## Design rationale

Masks would be far less useful if every position had to choose from the same built-in alphabet. Real password structures mix character classes: an uppercase letter followed by lowercase letters and digits, or digits followed by a single punctuation mark. Custom sets are the mechanism that expresses this mixture compactly. Without them, the only alternative would be to write a separate rule or a separate mask for each combination, which would be slow and error-prone.

The design also reflects how the generator works internally. Each mask position holds a small table of possible bytes. A built-in placeholder is expanded into that table at startup. A custom set is another table assembled from the components you supply. The generator then treats both kinds identically, iterating a mixed-radix counter. This is why the syntax feels simple: the tool does the same work regardless of where the alphabet came from.

The four-slot limit in the 6.2.x baseline is a practical constraint rather than a cryptographic one. It reflects how many custom tables the command-line parser and the kernel parameter structure can carry. Newer versions expanded the number of slots, which is why a mask with `?5` fails on the baseline. When writing a lab exercise, stick to `?1` through `?4` unless you have confirmed a newer version.

## Detailed set semantics

A custom set is a concatenation of components. Each component may be a built-in placeholder such as `?l` or a literal character. Duplicate characters are harmless: the generator builds a set of distinct bytes, so listing the same character twice does not change the keyspace. This is useful to know when estimating size, because adding a literal that is already in `?l` adds nothing.

Literal interpretation has one important exception. A question mark always begins a placeholder. To include a literal question mark, write `??`. If you need other special characters such as dollar signs or exclamation marks, wrap the whole set in single quotes so that the shell does not expand them. Double quotes are unsafe for sets containing `$` because most shells will attempt variable substitution.

`--hex-charset` changes the interpretation of set strings. With this option, the argument is treated as a sequence of hexadecimal byte pairs, which allows non-printable values and precise control over the alphabet. It is rarely needed for printable lab work, but it is the correct tool when reproducing a format that uses unusual bytes. An odd number of hex digits is an error.

A custom set may reference another custom set. Defining `-2 '?1?d'` after `-1 '?l'` produces lowercase letters and digits. This nesting is expanded when the set is parsed, so the order of the options matters on the command line. For clarity, write the expansion directly unless the nested form genuinely simplifies the command.

The built-in `?a` set is approximately the union of lowercase, uppercase, digits, and symbols. The `?s` set contains the printable symbol characters. Positions can use different sets: a capital letter first, lowercase and digits afterwards, and a symbol last is a common policy-driven shape that maps naturally to a mask with three different sets.

## A worked multi-set scenario

Imagine a lab scenario where the dummy password is `A7bravo!`. The structure is one uppercase letter, one digit, five lowercase letters, and one symbol. A single `?a` mask over eight positions would be enormous. A structured mask is far smaller.

Define the sets and inspect the stream:

```bash
hashcat --stdout -1 '?u' -2 '?d' -3 '?l' -4 '?s' \
  '?1?2?3?3?3?3?3?4' | head -6
```

The first candidates begin with an uppercase letter, then a digit, then five lowercase letters, then a symbol. Because the generator advances the rightmost position fastest, the symbol position changes first. Confirm the candidate count with `--total-candidates` before running a real attack; even with a structured mask it may be large if all lowercase positions are included.

For a teaching exercise, narrow the lowercase positions to the letters actually present in the dummy word:

```bash
hashcat --stdout -1 'A' -2 '7' -3 'bravo' -4 '!' \
  '?1?2?3?3?3?3?3?4'
```

This produces exactly one candidate, which should equal the dummy password. It is a trivial keyspace but a precise demonstration that each position is controlled by its own set.

To recover the password from a generated hash, widen one position at a time and observe how the count changes. This makes the relationship between alphabet size and keyspace visible in a way that formulas alone do not.

## Interaction with other attack modes

Custom sets are not limited to mask mode. Hybrid modes use a mask for the suffix or prefix, so the same set definitions apply. A wordlist plus a mask of `?1?1` with `?1` defined as digits and a single punctuation character covers suffixes such as `42!`.

Combination mode does not use masks, so custom sets do not apply directly. Rules can achieve similar effects by appending specific characters, but a hybrid attack is usually more compact when the suffix follows a pattern.

Rules can be applied to the word portion of a hybrid attack before the mask is appended. Because rules run first, a capitalisation rule combined with a custom-set mask covers a capitalised word plus a restricted suffix.

`--stdout` works with all of these combinations. Use it to confirm that the set definitions are actually being used; a missing `-1` option produces placeholder text in the candidates, which is immediately visible.

## Common mistakes

Forgetting to define a referenced set is the most common error. If `?1` appears in a mask without a `-1` option, the tool may treat it as literal text or fail, depending on version.

Using double quotes in a shell lets the shell expand dollar signs and exclamation marks inside a set. Single quotes are the safe default.

Assuming that duplicate characters increase the keyspace leads to bad estimates. Count distinct bytes only.

Using `?a` when a narrower set would do wastes effort. If the structure is known, encode it.

Confusing `?h` and `?H` changes the alphabet from lowercase hexadecimal to uppercase hexadecimal. A password with uppercase hex digits will not be found with `?h`.

## Verification checklist

Before a run, confirm the version with `hashcat --version`, inspect the candidate stream with `--stdout`, check the keyspace with `--total-candidates`, and run a known-answer test against a generated hash. Record the set definitions in the lab report, because a mask without its set definitions is incomplete and cannot be reproduced.

## Defensive interpretation

A custom set illustrates that entropy depends on the generator. A password drawn from a small alphabet is weak even when it looks complicated. Generated passwords should use a cryptographically secure source over a broad alphabet, and passphrases should draw words randomly from a large list. A password manager makes both approaches practical by removing the need to type the result.

## Validation and reporting checklist

A reproducible lab result records more than the final password. For a custom-set exercise, record the tool version, the exact set definitions, the mask, the candidate total, the hash mode, the workload profile, and the observed recovery. Without the set definitions the mask is ambiguous: `?1?1` means different things depending on what `-1` contained.

Before a long run, confirm that every referenced set is defined. A quick way is to print the stream with `--stdout` and inspect the first few candidates. If a placeholder appears literally in the output, the definition was missed. Check the keyspace with `--total-candidates` and compare it with a hand calculation from the set sizes. A large discrepancy means an unexpected character entered a set.

Run a known-answer test with a dummy password whose characters are all inside the defined sets. If that fails, the problem is the mode or the hash file, not the custom sets. If it succeeds, you can be confident the generator is doing what you intended.

## Common misconceptions

A custom set is not a rule. Rules transform words; custom sets define the alphabet used by mask positions. They can be combined, but they solve different problems.

A custom set does not add entropy to a password. It narrows the attacker's hypothesis when the alphabet is known. A password drawn from a small set is weaker than one drawn from a broad range, regardless of how the attack is configured.

The order of characters in a set definition does not usually matter for the keyspace, but it can affect the order in which candidates are generated. For a teaching example where you want a predictable sequence, define the set in the order you want the generator to iterate.

A set containing a built-in placeholder is expanded at parse time. If you later change the built-in set in a different version, an old command may produce a different stream. Record the version with the result.

## Advanced use: reproducing unusual encodings

Some legacy formats encode passwords in non-standard ways. `--hex-charset` lets a set contain arbitrary bytes, which is how a lab can reproduce such an encoding from a generated hash. The procedure is to generate a hash from a known byte sequence, define the corresponding hexadecimal set, and confirm with a known-answer attack that the tool recovers it.

This is an educational exercise in format reproduction, not a general solution. For real formats, use a maintained converter or the documented example hashes for the mode. Hand-built encodings are easy to get subtly wrong and should be used only when the source format is fully understood.

## Summary

Custom character sets define the alphabet used by mask positions. In the 6.2.x baseline, `-1` through `-4` define `?1` through `?4`, each of which may combine built-in sets and literals. Validate with `--stdout`, estimate with `--total-candidates`, and remember that a restricted alphabet makes passwords easier to guess. Keep all sets and hashes local and dummy.

## Related notes

- [[Mask-Mode]]
- [[Mask-Attacks]]
- [[Hybrid-Modes]]
- [[Wordlists]]

## References

- [Hashcat Wiki — main page, custom charsets and built-in charsets](https://hashcat.net/wiki/doku.php?id=hashcat) — Hashcat Project, current as of 2026-11-25. Accessed 2026-11-25.
- [Hashcat Wiki — mask attack](https://hashcat.net/wiki/doku.php?id=mask_attack) — Hashcat Project, current. Accessed 2026-11-25.
- [hashcat source, src/usage.c, v6.2.6](https://github.com/hashcat/hashcat/blob/v6.2.6/src/usage.c) — Hashcat Project, 2023. Accessed 2026-11-25.
- [NIST SP 800-63B: Digital Identity Guidelines](https://pages.nist.gov/800-63-3/sp800-63b.html) — NIST, June 2017, with later updates. Accessed 2026-11-25.
- [hashcat-utils repository](https://github.com/hashcat/hashcat-utils) - Hashcat Project, current. Accessed 2026-11-25.
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) - OWASP, current. Accessed 2026-11-25.
