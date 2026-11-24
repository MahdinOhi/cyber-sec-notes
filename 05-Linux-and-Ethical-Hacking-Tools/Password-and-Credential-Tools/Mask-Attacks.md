---
title: Mask Attacks
aliases:
  - Hashcat Mask Attack
  - Pattern-Based Brute Force
tags:
  - linux
  - passwords
  - attack-technique
  - authorized-lab
type: attack-technique
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Mask Attacks

> [!info]+ Key idea
>
> A mask attack is a brute-force search constrained by a pattern. Instead of trying all characters at every position, you specify what each position may be, which shrinks the keyspace dramatically when the password structure is known.

> [!warning]+ Authorized environments only
>
> Masks here are applied to hashes generated locally from dummy strings, and every candidate set is tiny. Never apply masks to real verifiers or accounts you do not own. The technique is studied so that defenders understand which password structures are dangerous.

## Introduction

Pure brute force treats every position as if it could contain any character. That is wasteful when you know something about the target. If a policy requires exactly eight characters starting with an uppercase letter and ending with two digits, trying arbitrary strings of any shape is pointless. A mask expresses the known structure: one uppercase letter, six lowercase letters, two digits.

Hashcat implements this as attack mode 3, labelled Brute-force in the 6.2.x help output and documented on the wiki as the mask attack. The two names reflect history: the mode was originally called brute force, but the practical way to drive it is with a mask. A mask is a string of placeholders and literals, one per password position.

Masks are particularly effective for PINs, default passwords, and passwords created under a strict policy, because those have predictable structure. They are also the natural tool when a partial password is known, for example from a shoulder-surfing observation: if the first three characters and the last two are known, the mask fixes those positions and enumerates only the middle.

## Fundamentals of mask syntax

A mask uses placeholders beginning with a question mark. The built-in character sets in Hashcat are:

- `?l` for lowercase letters a through z.
- `?u` for uppercase letters A through Z.
- `?d` for digits 0 through 9.
- `?h` for lowercase hexadecimal characters, 0 through 9 and a through f.
- `?H` for uppercase hexadecimal characters.
- `?s` for the printable symbol set.
- `?a` for all printable characters, equivalent to lowercase plus uppercase plus digits plus symbols.
- `?b` for all byte values from 0x00 to 0xff.

Any other character in the mask is a literal. For example `Lab?d?d` means the literal letters `Lab` followed by two digits. A literal question mark must be written as `??`.

Custom character sets extend the alphabet. In the 6.2.x baseline, options `-1` through `-4` define `?1` through `?4`. For example, `-1 ?l?d` defines a set of lowercase letters and digits, and the mask `?1?1?1?1` then enumerates four positions from that combined set. Later versions added more custom set slots, so check `hashcat -hh` on your installation.

Increment mode is essential for unknown lengths. With `-i`, Hashcat starts at `--increment-min` and grows up to the mask length or `--increment-max`. This tries shorter passwords first, which is usually the right ordering. Without increment mode, a four-position mask tests exactly four-character candidates.

The keyspace of a mask is the product of the sizes of the sets at each position. A mask of `?l?l?l?d?d` has 26 times 26 times 26 times 10 times 10, which is 1,757,600 candidates. The same length using `?a` for all positions would be about 94 to the fifth power, vastly larger. This is the whole point of masks: encode what you know.

The following diagram shows how a mask constrains the search.

```mermaid
flowchart TD
    M["Mask pattern"] --> P1["Position 1 alphabet"]
    M --> P2["Position 2 alphabet"]
    M --> PN["Remaining positions"]
    P1 --> GEN["Candidate generator"]
    P2 --> GEN
    PN --> GEN
    GEN --> KDF["Derive and compare"]
    KDF --> HIT["Recovered candidate"]
```

## Technical internals

Hashcat converts the mask into a mixed-radix counter. Each position has a radix equal to the size of its character set. The generator increments the rightmost position, carries when it wraps, and stops when the most significant position wraps. Increment mode restarts the generator with a shorter effective mask.

By default, Hashcat applies Markov chaining to mask attacks. A statistical model based on character sequences orders candidates so that more likely ones come first, which improves early coverage. The `--markov-disable` option emulates classic brute force with straightforward ordering. The `-t` threshold option controls when the tool stops accepting new Markov chains.

For a single hash, Hashcat usually applies a single-hash optimisation that processes candidates in large blocks. For multiple hashes it uses bitmaps to filter candidates quickly. The host generates or transfers candidate data to the device, and the GPU kernel performs the derivation. When the mask keyspace is small, host-to-device overhead can dominate, so very small masks are not necessarily fast in wall-clock terms.

## Practical work in the lab

Start by inspecting masks without hashing anything. `--stdout` prints candidates and needs no hash file.

```bash
hashcat --stdout 'Lab?d?d' | head -10
```

This prints the ten candidates from `Lab00` through `Lab09`, assuming the default head limit. Using `head` is important: ten from an unbounded pipe is fine, but printing a large keyspace will flood the terminal.

A lowercase-and-digit mask with a custom set:

```bash
hashcat --stdout -1 '?l?d' '?1?1?1' | head -12
```

This defines `?1` as lowercase letters plus digits and prints the first twelve three-character candidates. Check that the characters match your expectation before running a real attack.

Increment mode demonstrates ordering:

```bash
hashcat --stdout -i --increment-min=1 'Lab?d' | head -12
```

This starts with `Lab0` and continues through the one-digit space. Increment mode with a literal prefix is a common pattern in lab exercises.

Now a genuine offline recovery with a generated hash. Generate the target on your own machine so that the value is always correct for your toolchain. The dummy string is `Lab42`, which the mask `Lab?d?d` covers:

```bash
python3 -c "import hashlib; print(hashlib.md5(b'Lab42').hexdigest())" > lab-mask.hash
cat lab-mask.hash
hashcat -m 0 -a 3 lab-mask.hash 'Lab?d?d'
```

The printed digest is produced on your machine, so no output needs to be memorised. The mask covers exactly one hundred candidates and the attack should finish almost immediately. The status screen should show a recovery; if it shows exhausted with no match, check that the password in the Python command and the mask literals agree exactly, including case.

For a salted example, the record must include the salt in the format expected by the selected hash mode. Use `hashcat -m 0 --example-hashes` to see the documented input format for a mode before constructing a salted test file. This avoids guessing the separator or field order.

## Security analysis

### Prerequisites and mechanism

A mask attack needs a verifier, the algorithm, and a hypothesis about password structure. The hypothesis is the mask. The attack succeeds when the password matches the pattern and the generator reaches it.

### Impact

Structured passwords are common because policies encourage them. A mask that reflects a policy can reduce an apparently large keyspace to a few million guesses, which is trivial for fast hashes and manageable even for slower ones. This is why policy-driven structure is a weakness rather than a strength.

### Detection

Offline mask attacks leave no trace. Online use appears as many related guesses and is stopped by rate limiting. The defensive focus is on the credential store and on password creation policy.

### Prevention and mitigation

Avoid predictable structures. Do not require a fixed position for capitals or digits. Encourage random passwords generated by a password manager or passphrases with randomly chosen words. Store verifiers with a memory-hard KDF and a pepper, and enable multi-factor authentication.

### Limitations

A mask is only as good as the structural hypothesis. If the password does not match the pattern, the attack cannot find it. Long masks produce enormous keyspaces and become infeasible regardless of structure. Attackers therefore use short masks informed by evidence.

## Advanced topics

### Performance planning with keyspace

Hashcat can report the size of an attack before running it. `--keyspace` shows base and modulus values, and `--total-candidates` reports the total candidate count. Use these on a mask to estimate runtime from a measured guess rate. For example, a keyspace of 1.7 million at a measured ten million guesses per second is well under a second of derivation work, though overhead may dominate.

### Incremental strategies

Rather than one huge mask, practitioners run a sequence: first a mask for common short structures, then longer ones. Increment mode automates the length dimension. Combining increment with custom sets lets you explore lowercase-only passwords before adding digits, which matches observed human behaviour.

### Masks and Markov models

The default Markov ordering is most useful when the character set is broad. For a single-digit position it makes no difference. For eight lowercase positions it can substantially improve early coverage. If you want reproducible, simple ordering for teaching, use `--markov-disable` so that candidates follow a pure counter.

### Integration with rules and hybrid modes

Masks can be combined with wordlists in hybrid attacks, where a mask is appended to or prepended to each word. Rules can also transform the word before the mask is applied. This composition is covered in [[Hybrid-Attacks]] and in the Hashcat-specific notes [[Mask-Mode]] and [[Hybrid-Modes]].

## Common mask patterns and what they reveal

Certain masks appear repeatedly because they reflect common policy and habit. Recognising them helps both attackers and defenders.

A single lowercase letter or digit at one position is the classic "I added one character to satisfy the rule" pattern. A mask of `?l?d?d?d?d?d?d` with a known literal prefix covers a six-digit suffix. A mask of `?u?l?l?l?l?l?d?d` models a capitalised word-like string with a year appended, though a dictionary plus rules usually finds those faster.

Pure digit masks model PINs and numeric codes. Four digits give ten thousand candidates, which is trivial against a fast hash and still very feasible against a memory-hard KDF if the attacker has a fast enough rig. This is why PINs should be protected by rate limiting and a second factor rather than by hashing alone.

Hexadecimal masks model tokens and keys that a user might have chosen as a password. `?h` and `?H` restrict positions to the sixteen hex digits, reducing the space compared with `?a`. If a system generates hexadecimal API keys, those strings should be treated as machine credentials and stored with the same care as passwords.

A full `?a` mask over eight or more positions is effectively brute force and will be infeasible against any reasonable KDF. It is useful as a final exhaustive step for short lengths only.

Custom character sets are valuable when the alphabet is known to be unusual. A password built only from the letters of a fictional company name, for example, can be attacked with a set containing those characters. In the lab, keep such sets small and dummy.

## Validation and safety checks

Before running a mask against a generated hash, print candidates with `--stdout` and confirm that the alphabet and ordering are what you expect. A common error is forgetting that `?a` includes symbols, which shell quoting may mangle. Wrap masks in single quotes so that the shell does not expand question marks.

Check the keyspace with `--total-candidates` before committing to a run. A mask that looks short can hide a large space when custom sets are broad. Compare the reported number with your own calculation from the set sizes; a mismatch usually means a placeholder was interpreted differently than intended.

When using increment mode, confirm the minimum and maximum lengths. Starting at length one is usually right, but a known minimum can save time. The `--increment-max` option prevents an accidentally huge final mask.

Use a named session for any run that might last more than a few minutes. Session management is described in [[Session-Management-Hashcat]]. A named session lets you pause, inspect status, and resume without losing progress.

## Interaction with Markov ordering

By default Hashcat orders mask candidates using Markov chains derived from character statistics. This improves early coverage for human-like strings but makes the candidate order less obvious when teaching the basic counter model. For a classroom demonstration where you want a predictable sequence, add `--markov-disable` so that candidates follow a pure mixed-radix counter.

The `-t` threshold option controls how many Markov chains are accepted. A low threshold keeps order simple; a high threshold allows more statistical ordering. For small masks the difference is negligible, so the option matters mainly for long masks with a broad alphabet.

## Common misconceptions

A mask is not a password policy. It is an attacker's hypothesis about structure. A password that does not match the mask will never be found, no matter how long the attack runs.

Increment mode does not change the final keyspace, only the order in which lengths are visited. The total work is the same as running each length separately.

Custom sets do not add entropy to passwords. They narrow the attacker's search when the alphabet is known, which is the opposite effect. A password drawn from a small custom set is weaker than one drawn from the full printable range.

A short mask against a slow KDF can still be expensive. The keyspace is only part of the cost; the derived value's work factor is the multiplier. Always report both when describing an experiment.

## Mask choice and password policy

A useful defensive exercise is to derive the likely mask from your own password policy. If the policy requires exactly ten characters, one capital, and one digit, users will often place the capital first and the digit last. The corresponding mask is much smaller than the full printable space over ten positions. Seeing that mask makes the weakness of a rigid policy concrete.

The remedy is not to ban capitals or digits but to stop dictating their position. Allow long passphrases and generated passwords, and let the entropy come from random choice rather than from composition. When a mask cannot be inferred from policy, an attacker must fall back to larger spaces or smarter wordlists, both of which cost more.

## Summary

A mask attack constrains brute force with a pattern, using placeholders such as `?l`, `?u`, `?d`, and `?s` plus custom sets. The keyspace is the product of the set sizes, so encoding known structure can reduce billions of guesses to thousands. Hashcat uses attack mode 3 with increment mode and optional Markov ordering. Defences are unpredictable passwords, slow salted KDFs, and multi-factor authentication. Practice only with generated hashes and tiny dummy masks.

## Related notes

- [[Brute-Force-Attacks]]
- [[Hybrid-Attacks]]
- [[Custom-Character-Sets]]
- [[Mask-Mode]]
- [[Password-Entropy]]

## References

- [Hashcat Wiki — mask attack](https://hashcat.net/wiki/doku.php?id=mask_attack) — Hashcat Project, current as of 2026-11-25. Accessed 2026-11-25.
- [Hashcat Wiki — main page, attack modes and built-in charsets](https://hashcat.net/wiki/doku.php?id=hashcat) — Hashcat Project, current as of 2026-11-25. Accessed 2026-11-25.
- [hashcat source, src/usage.c, v6.2.6](https://github.com/hashcat/hashcat/blob/v6.2.6/src/usage.c) — Hashcat Project, 2023. Accessed 2026-11-25.
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-25.
- [NIST SP 800-63B: Digital Identity Guidelines](https://pages.nist.gov/800-63-3/sp800-63b.html) — NIST, June 2017, with later updates. Accessed 2026-11-25.
- [MITRE ATT&CK — Brute Force: Password Cracking](https://attack.mitre.org/techniques/T1110/002/) — MITRE, current. Accessed 2026-11-25.
