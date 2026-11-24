---
title: Mask Mode
aliases:
  - Hashcat Attack Mode 3
  - Brute-Force Mode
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

# Mask Mode

> [!info]+ Key idea
>
> Mask mode is Hashcat attack mode 3 in the 6.2.x baseline. It generates candidates from a pattern of character sets, which turns a huge keyspace into a manageable one when the password structure is known.

> [!warning]+ Authorized use only
>
> Masks here are applied only to hashes generated locally from dummy strings. Never run mask attacks against real verifiers or accounts.

## Introduction

The 6.2.x help output labels mode 3 as Brute-force, while the wiki documents it as the mask attack. Both names refer to the same mechanism: a pattern describes each candidate position, and a counter enumerates all combinations. A mask of `?d?d?d?d` produces the ten thousand four-digit strings; a mask of `?l?l?l?l?l?l` produces the lowercase six-letter space.

Masks are the right tool when structure is known. A four-digit PIN, a default password with a fixed prefix, or a password whose first three characters were observed are all good candidates. When structure is unknown, dictionary and rule attacks usually yield more hits per candidate.

## Mask syntax

Placeholders begin with a question mark. The 6.2.x built-in sets are:

| Placeholder | Set |
|---|---|
| `?l` | lowercase letters |
| `?u` | uppercase letters |
| `?d` | digits |
| `?h` | lowercase hexadecimal |
| `?H` | uppercase hexadecimal |
| `?s` | printable symbols |
| `?a` | all printable characters |
| `?b` | all byte values |

Any other character in the mask is a literal. A literal question mark is written as `??`. Custom sets are defined with `-1` through `-4` in 6.2.x and referenced as `?1` through `?4`.

The keyspace is the product of the set sizes at each position. `?l?d?d?d?d` has 26 times ten to the fourth power, or 260,000 candidates. `?a?a?a?a` has about 94 to the fourth power.

## Increment mode

`-i` enables increment mode. The generator starts at `--increment-min` and grows to the mask length or `--increment-max`. This tries shorter passwords first, which is usually the right ordering because short passwords are more common and cheaper to test.

Without increment mode, a four-position mask tests exactly four-character candidates. With increment, it tests lengths one through four in sequence. The final keyspace is larger, but coverage is broader.

`--increment-min` avoids wasting time on lengths that are impossible under a known policy. `--increment-max` prevents an accidental explosion when a broad mask is used.

## Markov ordering

Hashcat applies Markov chaining to mask candidates by default. A statistical model orders likely strings first, which improves early coverage for human-like passwords. `--markov-disable` emulates classic brute force with a pure counter, which is predictable and useful for teaching. `-t` sets the Markov threshold.

For very short masks over a single character class, ordering makes little difference. For long masks over a broad alphabet it matters a lot.

## Practical lab walkthrough

Inspect a small mask:

```bash
hashcat --stdout 'Lab?d?d' | head -6
```

This prints `Lab00` through `Lab05`. Use single quotes so the shell does not expand the question marks.

Define a custom set and inspect it:

```bash
hashcat --stdout -1 '?l?d' '?1?1' | head -6
```

The candidates use lowercase letters and digits only.

Generate a target and recover it:

```bash
python3 -c "import hashlib; print(hashlib.md5(b'Lab42').hexdigest())" > lab-mask.hash
hashcat -m 0 -a 3 lab-mask.hash 'Lab?d?d' --status --session=mask-lab
```

The attack tests one hundred candidates and should recover the dummy password. Confirm with `--show`.

Now demonstrate increment mode with a target of `L7`:

```bash
python3 -c "import hashlib; print(hashlib.md5(b'L7').hexdigest())" > lab-mask-inc.hash
hashcat -m 0 -a 3 -i --increment-min=1 lab-mask-inc.hash 'Lab?d?d'
```

The generator tries one, two, three, and four character forms and should reach `L7` early. Note that the mask length is four but increment allows shorter candidates.

## Keyspace estimation

Use `--total-candidates` before a run:

```bash
hashcat -a 3 --total-candidates '?l?l?l?d?d'
```

The tool reports the number of candidates. Compare it with your own calculation. A mismatch usually means a placeholder was interpreted differently than intended, or a custom set was omitted.

For increment mode, the total is the sum over lengths. With a maximum of six lowercase letters, the total is 26 plus 26 squared and so on up to 26 to the sixth power, dominated by the final term.

Estimate runtime by dividing the candidate count by a measured rate from [[Benchmarking]]. Remember that the rate depends on the hash mode and hardware, so use a measurement from the same machine.

## Troubleshooting

No candidates: check mask quoting and the presence of custom set definitions.

Unexpected characters: `--stdout` reveals whether a placeholder was treated as a literal. A missing leading question mark is a common error.

Immediate exhausted state: the keyspace may be zero if the mask is empty.

High rejected count: candidates may exceed the kernel length limit, particularly with long literals.

Very slow run: a memory-hard hash mode or a large keyspace. Check the mode and the memory cost.

## Security analysis

Mask mode shows why policy-driven structure weakens passwords. A policy that fixes the position of capitals and digits lets an attacker encode that structure in a short mask. The apparent complexity of mixed character classes is irrelevant when the pattern is known.

Defensively, avoid predictable structures. Allow long passphrases and generated passwords. Use a memory-hard KDF so that even a reduced keyspace is expensive to search, and add multi-factor authentication.

## Generator mechanics in detail

The mask compiler builds an array of character sets, one per position. Literal characters become single-entry sets. Placeholders expand to their built-in or custom sets. The generator then behaves like an odometer: it increments the rightmost set index, and when that index wraps it carries to the next position to the left. When the leftmost position wraps, the keyspace is exhausted.

Increment mode changes the effective mask length. With a minimum of one and a maximum of four, the generator runs four separate counters of lengths one through four. It does not pad shorter candidates; it genuinely tests shorter strings. This is why increment mode finds a two-character password even though the full mask has four positions.

Markov chaining changes the order in which each set is traversed. Instead of a fixed character order, a statistical model ranks the next character based on previous characters. The total keyspace is unchanged; only the order changes. This improves early coverage for human-like strings and makes little difference for a single-position digit mask.

The reverse increment option available in newer versions walks from right to left. It is not part of the 6.2.x baseline. Check `-hh` before using it.

## Worked keyspace exercises

Compute the keyspace by hand and confirm with `--total-candidates`.

A mask of four digits gives ten thousand candidates. A mask of one uppercase letter followed by six lowercase letters gives twenty-six times twenty-six to the sixth power, a large number that illustrates why a single leading capital adds little. A mask of eight positions from the full printable set gives a number in the tens of quadrillions, which is out of reach for exhaustive search.

Increment mode totals are sums of powers. For lowercase letters up to length six, the total is the sum of twenty-six to the k for k from one to six, dominated by the final term. When planning runtime, the final length dominates, but the shorter lengths are cheap and may find the password earlier.

Custom sets change the radix of a position. A position with a set of five characters contributes five, not the size of the built-in set it was derived from. A common estimation error is to count a set's components with duplicates; count distinct bytes only.

## Practical lab sequence

Start with a single-digit mask and a generated target. Confirm recovery and note the candidate count. Move to a two-digit mask and repeat. Then fix a literal prefix and use a two-digit suffix. Finally enable increment mode and observe that shorter candidates are tried first.

At each step, use `--stdout` to inspect the stream and `--total-candidates` to check the size. After the run, use `--show` to confirm the recovered hash. Record the mode, mask, increment settings, Markov setting, candidate total, and observed status.

Repeat one of the runs with `--markov-disable` and compare only the ordering, not the outcome. The final recovered count should be the same; the position at which the password was reached may differ.

## Validation and reporting

A mask without its custom set definitions is incomplete. Record every `-1` through `-4` option in the report. Record whether increment was enabled and the minimum and maximum lengths. Record whether Markov ordering was disabled.

A reproducible report states the hash mode, the mask, the sets, the increment settings, the candidate count, the workload profile, and the device. It then describes the observed recovery without quoting sample output from documentation.

## Common misconceptions

A mask is a hypothesis, not a property of the password. A password outside the pattern will never be found.

Increment mode broadens coverage but does not change the final largest length. Setting a huge maximum can make a run infeasible.

Markov ordering improves early hits but does not reduce the keyspace. A claim that it makes a large mask small is incorrect.

Literal characters must match exactly, including case. A mask with `Lab` will not find `lab`.

A custom set must be defined on the same command line. A definition from a previous run does not persist.

## Advanced considerations

For a known partial password, fix the known positions as literals and use placeholders only for the unknown ones. This is the most powerful use of masks and keeps the keyspace small. In a lab, generate a password with a known prefix and suffix, then attack only the middle positions.

Combining masks with rules is possible in hybrid modes, where rules transform the word and the mask supplies the structural part. This composition covers a large share of policy-driven passwords.

## Relationship to password policy

A mask is often derived from an organisation's password policy. If the policy fixes the length and the position of character classes, the mask can be written directly from the rule text. This is a powerful demonstration that rigid policies reduce effective entropy: the policy tells the attacker exactly which positions can contain which characters.

A better policy allows variable length and does not dictate positions. A passphrase of randomly chosen words or a generated random string has no fixed mask. In the lab, compare a policy-driven mask with a broad mask over the same length and observe the difference in keyspace. The numbers make the argument more convincingly than prose.

## Verification checklist

Before a run, confirm the version, the mode number, the mask, all custom set definitions, increment settings, the Markov setting, the candidate total, and the hash mode. Run `--stdout` and inspect the first few candidates. Run a known-answer test on a generated hash.

After the run, record the session name, status, recovered count, progress, and rejected count. Use `--show` and `--left` to verify results. Keep the mask and set definitions in the report, because a mask without them is not reproducible.

## Working with partial knowledge

The most efficient use of a mask is when part of the password is known. Fix those positions as literals and use placeholders only for the unknown ones. In a lab, generate a password with a known prefix and suffix, then attack only the middle positions. The keyspace collapses from an enormous number to something small, which makes the recovery immediate.

This models a realistic situation where an attacker has partial information, for example from a written note or an observed login. It also shows why users should not choose passwords with predictable personal elements: a small amount of information about the person can fix several positions of the mask.

A related case is a known policy. If the policy requires exactly eight characters and a digit at the end, the last position is fixed to `?d` and the rest can be narrowed by other observations. Again, the policy has done part of the attacker's work.

## Checking increment behaviour

Verify increment mode with `--stdout` before a real run. A mask of three positions with increment enabled should print one-character candidates first, then two-character candidates, then three-character candidates. If the output begins with three-character strings, increment was not enabled or the minimum equals the maximum.

`--increment-min` should reflect any known lower bound. Starting at one is harmless for a short mask but wastes time when the password is known to be longer. `--increment-max` prevents an accidental expansion to a length that is infeasible.

## Reporting checklist for a mask run

Record the hash mode, attack mode, mask, custom set definitions, increment settings, Markov setting, candidate total, workload profile, device, and final status. A mask without its set definitions is not reproducible, and increment settings change which lengths were tested. Use `--show` and `--left` to verify the recovered set. Keep the generated hash and its dummy password until the report is checked, then remove them.

## Final note on scope

A mask is a hypothesis about password structure. In the lab you control that hypothesis because you generated the password. Outside the lab, choose masks only from information within the agreed scope. Never broaden a mask to cover targets outside an authorised engagement, and never use data obtained from a breach to inform it.

## Closing perspective

A mask is a compact statement of belief about a password. When the belief is right, the attack is remarkably efficient. When it is wrong, no amount of runtime helps. This is why a lab that lets you generate the password and then derive the mask is such an effective teacher: it shows that the power comes from knowledge, not from hardware.

The defensive counterpart is to give an attacker no useful knowledge. Generated random passwords reveal no structure, and passkeys reveal no reusable secret at all. A slow memory-hard KDF raises the price of being wrong about the mask, and multi-factor authentication limits the damage of being right.

## Summary

Mask mode enumerates candidates from a pattern. Use built-in sets or custom sets, `-i` for increment, and Markov ordering for realistic strings. Always validate with `--stdout` and estimate the keyspace with `--total-candidates`. The defensive lesson is that known structure collapses a large keyspace, so passwords should be randomly chosen. Keep all masks and hashes in the lab.

## Related notes

- [[Custom-Character-Sets]]
- [[Mask-Attacks]]
- [[Attack-Modes]]
- [[Hybrid-Modes]]
- [[Benchmarking]]

## References

- [Hashcat Wiki — mask attack](https://hashcat.net/wiki/doku.php?id=mask_attack) — Hashcat Project, current as of 2026-11-25. Accessed 2026-11-25.
- [Hashcat Wiki — main page, attack mode 3 and built-in charsets](https://hashcat.net/wiki/doku.php?id=hashcat) — Hashcat Project, current. Accessed 2026-11-25.
- [hashcat source, src/usage.c, v6.2.6](https://github.com/hashcat/hashcat/blob/v6.2.6/src/usage.c) — Hashcat Project, 2023. Accessed 2026-11-25.
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-25.
- [hashcat-utils repository](https://github.com/hashcat/hashcat-utils) - Hashcat Project, current. Accessed 2026-11-25.
- [NIST SP 800-63B: Digital Identity Guidelines](https://pages.nist.gov/800-63-3/sp800-63b.html) - NIST, June 2017, with later updates. Accessed 2026-11-25.
