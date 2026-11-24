---
title: Hybrid Modes
aliases:
  - Hashcat Modes 6 and 7
  - Wordlist Plus Mask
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

# Hybrid Modes

> [!info]+ Key idea
>
> Hybrid modes join a wordlist with mask-generated strings. Mode 6 appends the mask to each word, and mode 7 prepends it, which covers the common patterns of a word followed by digits or a short prefix followed by a word.

> [!warning]+ Authorized use only
>
> All words, masks, and hashes here are dummy values generated locally. Never run hybrid attacks against real verifier strings.

## Introduction

A word plus a short suffix is one of the most common password shapes. Plain Straight mode misses it because the whole string is not in the list. Full mask mode can reach it but wastes effort on strings that are not word-like. Hybrid modes combine the two sources efficiently.

The 6.2.x help output lists mode 6 as Hybrid Wordlist plus Mask and mode 7 as Hybrid Mask plus Wordlist. The wiki calls both hybrid attacks. In mode 6 the wordlist is the base and the mask supplies a suffix; in mode 7 the mask supplies a prefix and the wordlist is appended.

Newer versions add more hybrid forms, including a marker-based mode. Check `-hh` before using a mode number from recent documentation.

## Command syntax

The mode 6 form is:

```bash
hashcat -m <mode> -a 6 <hashfile> <wordlist> <mask> [options]
```

The mode 7 form swaps the order of the inputs:

```bash
hashcat -m <mode> -a 7 <hashfile> <mask> <wordlist> [options]
```

Important options:

`-r` applies rules to the word portion. A capitalisation rule combined with a two-digit mask covers the very common pattern of a capitalised word followed by a number.

`-j` and `-k` apply single rules in modes that support them; check the installed help for how they map to the left and right inputs in hybrid mode.

`--stdout` prints joined candidates. It is essential for confirming which input is the base and which is the modifier.

`--total-candidates` reports the word count multiplied by the mask keyspace.

## Practical lab walkthrough

Create a dummy wordlist:

```bash
cat > lab-hybrid.txt <<'EOF'
alpha
bravo
charlie
EOF
```

Inspect mode 6 candidates:

```bash
hashcat -a 6 --stdout lab-hybrid.txt '?d?d' | head -6
```

The output begins with `alpha00`, `alpha01`, and so on. Then inspect mode 7:

```bash
hashcat -a 7 --stdout '?d?d' lab-hybrid.txt | head -6
```

The output begins with `00alpha` and similar strings. Confirming this difference prevents a common mistake: choosing the mode with the inputs in the wrong order.

Generate a target and recover it:

```bash
python3 -c "import hashlib; print(hashlib.md5(b'Bravo42').hexdigest())" > lab-hybrid.hash
printf 'c\n' > lab-hybrid.rule
hashcat -m 0 -a 6 lab-hybrid.hash lab-hybrid.txt '?d?d' -r lab-hybrid.rule --status --session=hybrid-lab
```

The `c` rule capitalises the first character and lowercases the rest, so `bravo` becomes `Bravo`, and the mask supplies `42`. The run tests six hundred candidates and should recover the dummy password.

## Choosing the mask length

The mask should be as short as the suspected suffix. A two-digit suffix gives one hundred possibilities per word; a four-digit suffix gives ten thousand. Adding a rule multiplies the count again.

Use `--total-candidates` to see the size. A wordlist of ten thousand words with a four-digit mask and twenty rules produces two billion candidates, which is infeasible against a memory-hard KDF and noticeable even against a fast hash. Start small and extend only if needed.

Common masks in learning exercises include `?d`, `?d?d`, `?d?d?d?d`, and `?s`. A literal can be combined with placeholders, for example `?d?d!` for a two-digit suffix followed by an exclamation mark.

## Interaction with rules and character sets

Rules apply before the mask is appended in mode 6. This means a rule that appends a character will place it before the mask output, not after. Validate with `--stdout` to see the exact order.

Custom sets can narrow the suffix alphabet. If a lab scenario uses passwords ending in a letter from a small invented set, define `-1` with those characters and use `?1?1` as the mask. See [[Custom-Character-Sets]].

Markov ordering can be applied to the mask portion, but for one or two positions it makes no practical difference. For longer suffixes it may improve early coverage.

## Troubleshooting

No candidates: check that the wordlist path is correct and the mask is quoted with single quotes.

Candidates in the wrong order: confirm which mode you selected. Mode 6 puts the word first; mode 7 puts the mask first.

Immediate exhausted state: an empty wordlist or a zero-size mask.

Unexpected characters: inspect the wordlist with `cat -A` for hidden carriage returns.

High memory or slow run: reduce the rule count or mask length. Check the candidate total first.

## Security analysis

Hybrid mode defeats the habit of appending a year or a few digits to a word. This is a direct consequence of composition rules that require a digit: users add one at the end, and the attack encodes that pattern. Passive policies are not enough; screening and password managers are more effective.

The defence is a password with no word-plus-pattern structure. Randomly generated passwords have none. A passphrase with several randomly chosen words is also resistant because the attacker would need a combinator attack over a large vocabulary.

## Design rationale

Passwords often have one part that is linguistic and one part that is structural. A name followed by a birth year, a hobby followed by a digit, or a word followed by punctuation are all examples. Straight mode cannot find them because the complete string is not in the list. Mask mode can find them in principle but wastes almost all of its effort on strings that contain no recognizable word.

Hybrid modes solve this by combining the two sources. The wordlist supplies the high-probability linguistic component, and the mask supplies the small structural component. The result is a targeted candidate stream with a much higher hit rate per candidate than either approach alone.

The 6.2.x baseline provides two directions. Mode 6 appends the mask to the word, which covers the common suffix pattern. Mode 7 prepends the mask to the word, which covers prefixes. Suffixes are more common in practice because users add digits at the end to satisfy composition requirements, but mode 7 exists for the cases where a prefix is used.

## Comparing modes with a concrete stream

The fastest way to understand the difference is to print candidates for the same inputs under each mode. With a dummy list containing `alpha` and a two-digit mask:

```bash
printf 'alpha\n' > lab-one.txt
hashcat -a 6 --stdout lab-one.txt '?d?d' | head -4
hashcat -a 7 --stdout '?d?d' lab-one.txt | head -4
```

Mode 6 produces `alpha00`, `alpha01`, and so on. Mode 7 produces `00alpha`, `01alpha`, and so on. The difference is purely positional, but choosing the wrong mode means every candidate is wrong.

Adding a rule demonstrates the order of operations:

```bash
hashcat -a 6 --stdout lab-one.txt '?d?d' -j 'c' | head -4
```

The capitalisation rule applies to the word before the digits are appended, producing `Alpha00` and similar candidates. If a rule appends a character, that character appears before the mask output in mode 6. Validating with `--stdout` is the only reliable way to confirm the order.

## Scale planning

The candidate count is the product of the wordlist size, the mask keyspace, and the rule count. A list of five thousand words with a two-digit mask produces five hundred thousand candidates. Adding twenty rules produces ten million. A four-digit mask instead of two digits raises the base count to fifty million before rules.

Against a fast hash these are manageable. Against a memory-hard KDF they can be expensive. Use `--total-candidates` to check the size before running. If the number is too large, reduce the mask first, because mask length has an exponential effect while rule count has a linear one.

Ordering matters when a run is cut short. Hashcat processes the wordlist as the base and the mask as the modifier in mode 6, so words at the start of the list are tried with all mask values before the generator moves on. Putting likely words first improves early coverage.

## Character sets and restricted suffixes

A custom set can narrow the suffix alphabet. If a lab scenario uses passwords ending in a digit followed by one of a few punctuation marks, define a set for the second position:

```bash
hashcat --stdout -1 '?!' lab-one.txt 2>/dev/null
hashcat -a 6 --stdout lab-one.txt '?d?1' -1 '?!' | head -6
```

The first command shows that a custom set definition alone produces no stream; it is only meaningful when referenced by a mask. The second produces candidates such as `alpha0?` and `alpha0!`.

Restricted sets are a double-edged sword. They make the attack efficient when the hypothesis is correct and cause total failure when it is wrong. In a lab you control the hypothesis, so they are a good way to study the effect of alphabet size on keyspace.

## Rules interaction details

Rules modify the word portion in hybrid modes. A capitalisation rule combined with a two-digit mask covers a very large share of human-chosen passwords under composition policies. A substitution rule such as replacing `a` with `4` combined with a mask covers another common pattern.

Multiple `-r` rule files combine as a Cartesian product rather than chaining. Two files of ten rules each produce one hundred effective rules, which multiplies the hybrid candidate count by one hundred. Check memory and candidate totals before stacking files.

`-j` and `-k` apply single rules. Their mapping to the left and right inputs depends on the mode; in hybrid modes the word list and the mask are the two inputs. Check the installed help and validate with `--stdout` rather than relying on memory.

## Version considerations

The 8.x help output describes additional hybrid forms, including a marker-based mode that places a word at a position within a mask. That mode does not exist in the 6.2.x baseline. A command copied from recent documentation will fail with an unknown mode error on the baseline version.

Mode numbers 6 and 7 are stable across the versions discussed here, but the naming has varied. The 6.2.x help calls mode 6 Hybrid Wordlist plus Mask and mode 7 Hybrid Mask plus Wordlist. Newer lists use slightly different labels. The command syntax of word list followed by mask, or mask followed by word list, is the reliable guide.

## Troubleshooting deeper

If the candidate stream is empty, check that the wordlist is not empty and that the mask is quoted. If the candidates have the word and mask in the wrong order, verify the mode number. If candidates contain invisible characters, inspect the wordlist with `cat -A`. If the run is unexpectedly slow, check the candidate total and the rule count. If no recovery occurs despite the correct password being present, confirm the hash mode with `--identify` and use a fresh potfile path.

## Security analysis and defence

Hybrid attacks exploit the fact that composition rules encourage a word plus a short structural suffix. This is one of the clearest examples of a security policy making passwords more predictable: requiring a digit leads users to append one, and the attack encodes that behaviour in a two-position mask.

The defence is to remove the structure. Generated random passwords have no word component and no predictable suffix. A passphrase with several randomly chosen words resists hybrid attacks because the attacker would need a combinator attack over a large vocabulary. A slow memory-hard KDF raises the cost of every candidate, and multi-factor authentication limits the consequence of a recovered password.

## Validation before and after a run

A hybrid command has three components that can each be wrong: the mode, the wordlist, and the mask. Validate them independently before deriving anything.

Check the wordlist with `wc -l` and `cat -A` to confirm it is non-empty and free of hidden characters. Check the mask with `--stdout` and a single dummy word. Check the mode by comparing the printed candidates with the intended shape: word first for mode 6, mask first for mode 7.

Check the total with `--total-candidates` and compare it with the product of the word count and the mask keyspace. Check the hash format with `--identify` and `--example-hashes`. Then run a known-answer test with a generated hash whose password matches the pattern. Only after that test succeeds should you run a longer attack.

After the run, record the session name, status, recovered count, progress, and speed. Use `--show` to confirm which generated hashes were recovered and `--left` to confirm none remain. Preserve the wordlist path and the mask in the report, because the result cannot be reproduced without them.

## Common misconceptions

Hybrid mode is not the same as Combination mode. Combination joins two wordlists; hybrid joins a wordlist with generated strings. The candidate shape may look similar, but the generator and the mode number differ.

A longer mask is not automatically better. It multiplies the keyspace exponentially. A two-digit suffix is covered completely and cheaply; a six-character suffix over the full printable alphabet is usually infeasible. Start with the smallest mask that covers the suspected pattern.

Rules are applied before the mask. A rule that appends a character adds it to the word portion, so it appears before the mask output in mode 6. This ordering surprises learners and is best resolved with `--stdout`.

Mode 7 is not a repair for a failed mode 6 run. If the password is a word followed by digits, running mode 7 tests a different set of strings entirely. Choose the mode from the suspected structure.

## Worked comparison of strategies

Take a generated hash for `Bravo42` and four different attacks against it. Straight mode with a list containing only `bravo` fails. Straight mode with a rule that appends `42` succeeds. Mode 6 with a two-digit mask and a capitalisation rule succeeds without a specific suffix rule. Mode 3 with a six-position mask succeeds but tests far more candidates.

Recording the candidate total for each run gives a concrete efficiency comparison. The rule-based run and the hybrid run both succeed, but the hybrid run generalises to any two-digit suffix, which is why it is preferred when the exact suffix is unknown.

This comparison also shows why password structure is a weakness. Each strategy exploits a different piece of knowledge about how the password was formed. A randomly generated password offers none of these hooks.

## Summary

Hybrid modes join words with mask output. Mode 6 appends, mode 7 prepends, and rules modify the word portion. Validate with `--stdout`, estimate with `--total-candidates`, and keep masks short. The defensive lesson is that word-plus-suffix passwords are predictable; prefer generated passwords and multi-factor authentication. Use only local dummy data.

## Related notes

- [[Hybrid-Attacks]]
- [[Mask-Mode]]
- [[Custom-Character-Sets]]
- [[Straight-Mode]]
- [[Attack-Modes]]

## References

- [Hashcat Wiki — hybrid attack](https://hashcat.net/wiki/doku.php?id=hybrid_attack) — Hashcat Project, current as of 2026-11-25. Accessed 2026-11-25.
- [Hashcat Wiki — main page, attack modes 6 and 7](https://hashcat.net/wiki/doku.php?id=hashcat) — Hashcat Project, current. Accessed 2026-11-25.
- [hashcat source, src/usage.c, v6.2.6](https://github.com/hashcat/hashcat/blob/v6.2.6/src/usage.c) — Hashcat Project, 2023. Accessed 2026-11-25.
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-25.
- [hashcat-utils repository](https://github.com/hashcat/hashcat-utils) - Hashcat Project, current. Accessed 2026-11-25.
- [NIST SP 800-63B: Digital Identity Guidelines](https://pages.nist.gov/800-63-3/sp800-63b.html) - NIST, June 2017, with later updates. Accessed 2026-11-25.
