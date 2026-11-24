---
title: John the Ripper Mask Mode
aliases:
  - JtR Mask Mode
  - Mask Attack in John
tags:
  - john-the-ripper
  - password-cracking
  - mask
  - brute-force
type: command-reference
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# John the Ripper Mask Mode

> [!info]+ Key idea
>
> Mask mode enumerates passwords that match a pattern of character classes, such as two letters followed by four digits. It sits between a wordlist and a full brute force: more structured than exhaustive search, but capable of reaching candidates no wordlist contains.

## Introduction

Mask mode is a Jumbo feature that generates candidates from a template. Each position in the template is either a literal character or a placeholder representing a set of characters. A mask such as `?u?l?l?d?d?d` describes a capital letter, two lowercase letters, and three digits. John walks every string matching that pattern and tests each one.

This mode is valuable when a password policy or a lab exercise defines a known structure. If the exercise generates passwords with a fixed prefix, a fixed suffix, or a known composition, a mask expresses that knowledge directly. It is also a useful middle ground when a wordlist is too narrow and incremental mode is too broad.

> [!warning+] Authorized lab only
>
> Use masks only against hashes generated for the exercise, and keep the pattern small enough that the run finishes. Never target real accounts or third-party systems.

## Fundamentals

A mask is a string of tokens. A literal token is copied into every candidate unchanged. A placeholder token is replaced by each character in its class in turn. The total number of candidates is the product of the sizes of the classes at each variable position.

The notation is deliberately similar to Hashcat's mask syntax, which makes it easier to move between the two tools. John's Jumbo documentation describes built-in placeholders for lowercase letters, uppercase letters, digits, symbols, printable ASCII, and raw bytes, plus numbered custom placeholders defined in the configuration. The exact set of built-in placeholders can vary with the build, so confirm it with the installed documentation and by generating a small candidate stream.

Custom numbered placeholders are defined in the `[Mask]` section of `john.conf`. A definition maps a number to a sequence of existing placeholders or literals, allowing a reader to name a common composition once and reuse it. This is the mask equivalent of a character class in rules.

## Placeholder notation

The commonly available built-in placeholders are summarised below. Treat this as a conceptual guide rather than an authoritative list for every build.

| Placeholder | Character set |
|---|---|
| `?l` | Lowercase letters |
| `?u` | Uppercase letters |
| `?d` | Digits |
| `?s` | Symbols and punctuation |
| `?a` | Printable ASCII characters |
| `?b` | All byte values |
| `?h` | Lowercase hexadecimal digits |
| `?H` | Uppercase hexadecimal digits |

Custom placeholders use the form `?1` through `?9`. A configuration entry such as `?1 = ?l?u` defines placeholder one as the union of lowercase and uppercase letters. A mask can then use `?1` wherever either case is acceptable. This keeps long masks readable and centralises changes.

Literal characters may appear anywhere in the mask. For example, `Lab2026?d?d` fixes the prefix `Lab2026` and varies only the final two digits. Literals that resemble placeholder syntax must be escaped according to the installed documentation; in practice, avoid such characters in lab masks.

## Technical internals

The mask generator is a nested loop over the variable positions. Conceptually it increments the rightmost placeholder first, then carries to the next position when the class is exhausted. More sophisticated implementations order the search by frequency or by length, but the observable behaviour is that every string matching the mask is generated exactly once.

Length handling differs from incremental mode. A mask has a fixed length given by the number of tokens. To search several lengths, either write several masks or use the increment feature available in Jumbo builds, which grows the effective mask length from a minimum to a maximum. Confirm support with `john --help`, because older core builds do not offer mask mode at all.

The generated candidates are passed to the same format layer as any other mode. That means the mask itself does not care whether the hash is SHA-crypt, NTLM, or a dynamic format. It only produces strings.

A custom placeholder definition is an example of configuration-driven behaviour.

```ini
[Mask]
?1 = ?l?u
?2 = ?d?s
```

The first line defines a mixed-case letter class and the second a digit-or-symbol class. A mask such as `?1?l?d?2` then produces candidates with an upper or lower first letter, a lowercase second letter, a digit, and a digit or symbol.

## Commands and options

The basic command supplies the mask as an option and names the hash file.

```bash
john --mask=?u?l?l?d?d lab-hashes.txt
```

The `--mask` option enables mask mode. Shell quoting matters: the question mark can be interpreted by some shells in certain contexts, so quoting the mask is safer.

```bash
john --mask='?l?l?d?d' lab-hashes.txt
```

Quoting with single quotes passes the mask literally to John. The hash file is generated locally and contains dummy passwords.

To preview candidates without cracking, add `--stdout`.

```bash
john --mask='?l?d' --stdout
```

This prints all candidates matching a lowercase letter followed by a digit. With a small mask the output is short enough to inspect fully. This is the correct way to verify placeholder meaning on an unfamiliar build.

To use a custom placeholder, supply a configuration file.

```bash
john --config=john.local.conf --mask='?1?l?d' lab-hashes.txt
```

The `--config` option selects the edited configuration. Without it, John reads the default configuration and the custom placeholder will be undefined.

To apply a mask to a specific format, force it explicitly.

```bash
john --format=ntlm --mask='?l?l?l?l?l' lab-hashes.txt
```

Forcing the format avoids detection surprises when the generated file contains a single known scheme.

## Practical lab exercise

The exercise generates a hash from a password with a known shape and recovers it by enumerating a small mask.

```bash
mkdir -p ~/jtr-lab/mask
cd ~/jtr-lab/mask
openssl passwd -6 -salt MaskLab1 'Ab3' > lab-hash.txt
john --mask='?u?l?d' --stdout
john --mask='?u?l?d' lab-hash.txt
john --show lab-hash.txt
```

The generated password is an uppercase letter, a lowercase letter, and a digit. The mask has exactly that shape, so its keyspace is twenty-six times twenty-six times ten, or six thousand seven hundred and sixty candidates. The preview command lists them all; the run tests them; the final command reports the recovery.

For a second exercise, add a fixed literal prefix.

```bash
openssl passwd -6 -salt MaskLab2 'Lab99' > prefixed-hash.txt
john --mask='Lab?d?d' prefixed-hash.txt
```

Here only two digits vary, so the keyspace is one hundred candidates. This demonstrates how known structure dramatically reduces work.

For a third exercise, define a custom placeholder and verify it.

```bash
printf '%s\n' '[Mask]' '?1 = ?l?u' > john.local.conf
john --config=john.local.conf --mask='?1?d' --stdout | head -20
```

The preview shows mixed-case letter and digit combinations. Confirm that uppercase and lowercase both appear before using the placeholder in a real lab run.

Clean up generated files and pot entries afterwards.

## Flow diagram

```mermaid
flowchart TD
    A["Mask string"] --> B["Parse tokens"]
    B --> C["Literal token"]
    B --> D["Placeholder token"]
    C --> E["Fixed character"]
    D --> F["Character class"]
    F --> G["Next character in class"]
    G --> H["Assemble candidate"]
    E --> H
    H --> I["Format layer"]
    I --> J{"Match?"}
    J -->|"Yes"| K["Pot file"]
    J -->|"No"| G
```

The diagram shows that literals contribute one fixed character while placeholders contribute a loop over a class. The candidate count is the product of the class sizes.

## Cost model

For a mask with variable positions whose class sizes are C1 through Cn, the number of candidates is the product of those sizes. Three lowercase letters and three digits give twenty-six cubed times ten cubed, which is about seventeen point six million candidates. Adding one more lowercase letter multiplies the work by twenty-six.

This model lets a reader budget a run before starting it. At one hundred thousand guesses per second, seventeen million candidates take under three minutes. At one hundred guesses per second for a slow bcrypt format, the same mask takes about two days. The mask size must therefore be chosen with both the pattern and the hash format in mind.

Fixed literals cost nothing in the model because they do not multiply the keyspace. This is why knowing even a short prefix or suffix is valuable. A lab password with a fixed prefix and only three variable digits is trivially searchable even against a slow hash.

## Security analysis

Mask mode turns structural knowledge about passwords into a search. The prerequisite is a hash file plus an assumption about composition. Its impact depends entirely on how accurate that assumption is. A correct mask recovers the password quickly; a wrong mask can run forever without success.

Detection is the same as for other offline modes. Because nothing touches the target service, defenders must look at the host running the crack and at the path by which hashes were obtained. Monitor credential store access, tool execution, and sustained CPU load. A long, repetitive mask run is indistinguishable from other brute-force activity at the host level.

Remediation targets the structure masks exploit. Password policies should reject predictable compositions such as a capital letter, a short word, and a couple of digits. Longer passphrases break fixed-length masks. Slow, memory-hard hashing raises the cost per candidate. Multi-factor authentication prevents a recovered password from being sufficient. These controls are consistent with NIST SP 800-63B guidance and map to ATT&CK T1110.001 for password guessing.

## Comparison with wordlist and incremental modes

Mask mode is more exhaustive than a wordlist, because it does not depend on a pre-existing list. It is less exhaustive than incremental mode, because it only covers the declared pattern. A wordlist with rules is better when passwords resemble words; a mask is better when they resemble structured strings; incremental mode is better when neither assumption holds and time is available.

Masks and rules can be combined conceptually by defining custom placeholders that encode common transformations, but the two engines remain separate. A mask cannot apply a rule such as reverse the word; it can only enumerate characters in positions. For word-derived candidates, use wordlist mode with rules.

In a typical lab audit, run single crack mode, then wordlist with rules, then a small set of masks that reflect the policy being tested, and finally incremental mode if time permits. Each phase answers a different question, and the report should say which was used.

## Advanced usage

Custom placeholders pay off when the same composition appears in many exercises. Define them in a local configuration file, archive that file with the lab notes, and reference it from every run. Because mask definitions are plain text, they can be reviewed for mistakes before use.

Increment over lengths when the structure is known but the length is not. Check the installed help for the exact option, then run a short increment from a minimum to a maximum length with a small alphabet. Preview the candidate stream first to confirm the ordering.

Parallelism works with mask mode through named sessions, `--fork`, and `--node`. Divide the keyspace across workers only after measuring single-worker speed, because small masks finish too quickly to benefit from coordination overhead.

## Background and evolution

Mask attacks became popular through GPU-based tools, where the search pattern maps naturally onto parallel hardware. Hashcat made the question-mark notation familiar to a generation of testers, and Jumbo adopted a compatible notation so that skills and masks could transfer between tools. John's implementation is CPU-oriented and integrates with its configuration system through numbered custom placeholders rather than command line definitions alone.

This history explains a small but important difference. In Hashcat, custom charsets are usually supplied inline with options such as `-1`. In John, they are normally defined in the `[Mask]` section of `john.conf` and selected by number. Both approaches express the same idea, but a mask copied from one tool may need translation before it works in the other. Readers moving between the tools should verify placeholders with `--stdout` rather than assuming compatibility.

The conceptual ancestor of the mask is the pattern used in early brute-force utilities, where a template such as three letters and two digits described the search space. What changed over time is the quality of ordering and the ability to exploit known structure. Modern mask engines still enumerate the same space, but they integrate with format-specific optimisations and session checkpoints that make long runs manageable.

## Counting and validating a mask

A reliable habit is to count a mask before running it. The preview pipe does this without any hashing.

```bash
john --mask='?u?l?d?d?d' --stdout | wc -l
```

For the mask shown, the expected count is twenty-six times twenty-six times ten times ten times ten, which is six hundred and seventy-six thousand. If the reported count differs, a placeholder is not what was assumed, and the run should be paused until the definition is checked.

A second validation is to sample the beginning and end of the stream.

```bash
john --mask='?u?l?d?d?d' --stdout | head -5
john --mask='?u?l?d?d?d' --stdout | tail -5
```

The first command shows how the generator begins, and the second shows how it ends. Together they confirm that both uppercase and lowercase letters are included and that all digit positions vary. This is a small check that prevents hours of wasted work on a malformed mask.

For custom placeholders, repeat the count after defining the placeholder and compare with the expected product. If a definition accidentally includes the full printable ASCII set rather than the intended letters, the count will be far larger than expected.

## Detection engineering detail

At the host level, a mask run looks like any other CPU-bound guessing process. The distinctive feature is sustained, uniform resource use over a predictable period. Endpoint telemetry can capture the command line, which may include the mask itself; a mask such as a fixed company prefix followed by digits is a strong indicator of targeted guessing.

The more reliable detection point remains the acquisition of hashes. Reading a shadow file, exporting a password column, or copying a credential database to an unapproved directory should generate alerts. Data access controls and file integrity monitoring provide coverage that does not depend on recognising the cracking tool.

After an incident, responders should preserve the tool's working directory. Masks, wordlists, configuration files, and pot files reveal the strategy that was used and which accounts were recovered. This evidence supports both remediation and scope assessment. It should be handled as sensitive material because it contains recovered plaintext.

## Common errors

An undefined placeholder means the custom definition is missing or the wrong configuration file was loaded. Use `--config` and check the `[Mask]` section.

No candidates appear when the mask contains only literals. Add at least one placeholder or use a different mode.

An unexpectedly large candidate count indicates that a placeholder class is broader than intended. Preview with `--stdout | wc -l` before the full run.

A syntax error at startup usually comes from unbalanced question marks or an unsupported placeholder. Check the installed documentation for the build in use.

## Summary

Mask mode enumerates a pattern of character classes, offering a middle path between wordlists and exhaustive search. Its cost is the product of the class sizes, so literal prefixes and suffixes are valuable. Validate masks with `--stdout`, keep the lab small and authorized, and translate what the mask reveals into password policy improvements.

## References

- [John the Ripper command line options](https://www.openwall.com/john/doc/OPTIONS.shtml) - Openwall, current. Accessed 2026-11-25.
- [John the Ripper cracking modes](https://www.openwall.com/john/doc/MODES.shtml) - Openwall, current. Accessed 2026-11-25.
- [John the Ripper configuration guide](https://www.openwall.com/john/doc/CONFIG.shtml) - Openwall, current. Accessed 2026-11-25.
- [openwall/john source repository](https://github.com/openwall/john) - Openwall, current. Accessed 2026-11-25.
- [Hashcat mask attack documentation](https://hashcat.net/wiki/doku.php?id=mask_attack) - Hashcat Project, current. Accessed 2026-11-25.
- [NIST SP 800-63B, Digital Identity Guidelines](https://pages.nist.gov/800-63-3/sp800-63b.html) - NIST, current. Accessed 2026-11-25.
- [MITRE ATT&CK, T1110.001 Password Guessing](https://attack.mitre.org/techniques/T1110/001/) - MITRE, current. Accessed 2026-11-25.
