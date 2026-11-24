---
title: Attack Modes
aliases:
  - hashcat attack modes
  - Hashcat -a options
tags:
  - linux
  - hashcat
  - tool
  - reference
type: command-reference
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Attack Modes

> [!info]+ Key idea
>
> An attack mode tells Hashcat how to generate candidate passwords. The two most important decisions in any job are the hash mode and the attack mode, and `--stdout` lets you inspect the candidate stream before spending time on derivation.

> [!warning]+ Authorized use only
>
> Every candidate stream here is built from dummy words, masks, and locally generated hashes. Never use attack modes against verifier strings you did not generate or systems you do not own.

## Introduction

Hashcat separates what it is attacking from how it generates guesses. The hash mode handles the first question; the attack mode handles the second. Selecting `-a` determines which candidate generator runs, and therefore what kinds of passwords can be recovered.

The 6.2.x help output lists the following modes: 0 Straight, 1 Combination, 3 Brute-force, 6 Hybrid Wordlist plus Mask, 7 Hybrid Mask plus Wordlist, and 9 Association. Mode 3 is also documented as the mask attack. Rules supplied with `-r` work in every mode, multiplying the candidate stream.

Newer releases add more modes, including PCFG, table, generic, and a marker-based hybrid form. This note uses the 6.2.x numbering as the baseline and flags the differences. Always check `hashcat -hh` on the installed version.

## The 6.2.x attack modes

| Mode | Name | Candidate source | Best for |
|---|---|---|---|
| 0 | Straight | Wordlist, optionally with rules | Common passwords and words |
| 1 | Combination | Two wordlists joined | Word plus word passphrases |
| 3 | Brute-force / Mask | Pattern over character sets | Short or structured passwords |
| 6 | Hybrid Wordlist plus Mask | Word followed by mask output | Word plus digits or year |
| 7 | Hybrid Mask plus Wordlist | Mask output followed by word | Digits or prefix plus word |
| 9 | Association | Word plus rule from a rule file | Linked word and rule pairs |

Mode 2 appears in older documentation but is not listed in the 6.2.x help output. Do not use it on the baseline version without confirming that it exists.

## Selecting an attack mode

A practical decision process follows the suspected shape of the password.

If the password is likely to be a word, a name, or a common choice, use Straight mode with a wordlist and rules. This has the highest hit rate per candidate for human passwords.

If the password is likely to be two words joined, use Combination mode. Two common words are easier to remember than a random string and are a common passphrase pattern.

If the password has a known structure, such as a fixed prefix, a known length, or a character-class pattern, use mask mode. It narrows the search dramatically.

If the password is a word with a short suffix, use mode 6. If it has a short prefix, use mode 7.

If rules are already available and you want to pair each word with a specific rule, Association mode links the two.

In practice the modes are combined over separate runs. An attacker starts with the cheapest, highest-yield strategy and escalates. A learner should do the same, recording what each attempt covered.

## How rules multiply every mode

Rules are transformations applied to candidates. They are not tied to one attack mode. `-r` applies a rule file; `-j` and `-k` apply single rules to the left and right inputs where the mode supports them.

In Straight mode each word is transformed by each rule. In Combination mode rules can modify the wordlists before joining. In hybrid modes rules modify the word portion before the mask is appended. This composability is why rules are described as a multiplier rather than a separate attack.

The total candidate count is the base count multiplied by the rule count. Two rule files supplied with `-r` are combined as a Cartesian product, not chained. Stacking large rule files can exhaust memory; the official documentation warns about this.

## Inspecting candidates safely

`--stdout` prints the candidate stream without a hash file and without derivation. It is the correct first step for any attack.

Examples with dummy inputs:

```bash
printf 'alpha\nbravo\n' > lab-words.txt

hashcat -a 0 --stdout lab-words.txt | head -4
hashcat -a 1 --stdout lab-words.txt lab-words.txt | head -4
hashcat -a 3 --stdout 'Lab?d?d' | head -4
hashcat -a 6 --stdout lab-words.txt '?d?d' | head -4
hashcat -a 7 --stdout '?d?d' lab-words.txt | head -4
```

Each command prints the first few candidates for its mode. Using `head` is important: without it, a mask with a large keyspace would flood the terminal. If a command produces nothing, check the input path and the quoting of the mask; single quotes prevent the shell from expanding question marks.

`--total-candidates` reports the size of the planned stream. `--keyspace` reports the underlying base and modulus values. These are useful for estimating runtime before a long job.

## Worked recovery sequence

Create a generated test hash for a dummy password such as `Bravo42`.

Start with Straight mode and a tiny wordlist containing `bravo` but no rules. It will fail because the candidate with appended digits is absent.

Repeat Straight mode with a rule that appends `42`. It succeeds, showing that rules can cover a specific suffix.

Remove the rule and try mode 6 with a two-digit mask. It also succeeds, showing how a hybrid attack generalises the suffix pattern without writing one rule per number.

Finally try mode 3 with a full mask over the same length. It succeeds but tests far more candidates, showing why a narrower strategy is preferable when structure is known.

Recording the candidate count for each of the four runs makes the efficiency difference visible. All four runs use the same generated hash, so the comparison is fair.

## Version differences

The 8.x help output lists a different set: mode 0 Straight, 1 Combination, 3 Brute-force, 4 PCFG, 5 Table, 6 and 7 hybrid forms, 8 Generic, 9 Association, and 12 a marker-based hybrid. Modes 4, 5, 8, and 12 do not exist in the 6.2.x baseline. A command written for 8.x will fail or behave differently on 6.2.x.

The older mode 2 is another trap. Some tutorials refer to it as a brute-force mode, but the 6.2.x help does not list it. Use mode 3.

## Security analysis

Each attack mode maps to a class of weak password. Straight mode defeats dictionary choices. Combination defeats word-pair passphrases from common vocabularies. Mask mode defeats short or policy-driven structures. Hybrid modes defeat the very common word plus suffix pattern. Rules defeat predictable substitutions.

The defensive conclusion is that password strength must come from random choice, not from arranging familiar pieces. A randomly generated password has no structure for any mode to exploit. A passphrase made from randomly chosen words resists combination only if the list is large and the number of words is sufficient.

Modes do not address phishing, reuse, or client-side capture. Those require multi-factor authentication and user behaviour changes.

## Detection and remediation context

Attack modes are offline techniques after verifier theft, so they leave no direct trace. Detection focuses on the database access that exposed the verifiers. Remediation is a slow KDF, unique salts, a pepper, breach screening, and multi-factor authentication. The particular mode an attacker would use tells you which password patterns to screen against at creation time.

## Troubleshooting

No candidates: check input paths, mask quoting, and any skip or limit options. Use `--stdout` to isolate the generator.

Too many candidates: check the mask length and rule count. Use `--total-candidates` before committing.

Mode not recognised: check `-hh` on the installed version. Do not assume a newer mode exists.

Candidates look wrong: rules may transform more than intended, or the wordlist may contain hidden characters. Inspect with `cat -A` and simplify the rule set.

Run exhausted immediately: the candidate stream was empty or fully skipped. Check `-s` and `-l`.

## How generators differ internally

Although the modes are presented as a numbered list, their generators work in quite different ways. Understanding the differences explains why some modes are fast to set up and others consume memory or host CPU.

Straight mode reads lines sequentially. It has almost no setup cost and streams candidates directly. Its only state is the current line and the rule index. Because reading is cheap, it is the mode most likely to be limited by the derivation kernel for slow hashes, or by host parsing for very fast hashes.

Combination mode holds two wordlists and iterates their Cartesian product. The right list advances fastest. It streams candidates rather than materialising the product, so memory use is modest, but the total count can be very large. Two large lists produce a candidate set that may take a long time to exhaust.

Mask mode uses a mixed-radix counter. Each position has a radix equal to the size of its character set. The generator increments the rightmost position and carries leftward. It is compact and fast, and Markov ordering can reorder candidates without changing the set.

Hybrid modes combine a stream with a counter. In mode 6 the word is the outer loop and the mask is the inner loop. In mode 7 the roles reverse. The generator must hold the current word while iterating the mask, which is simple but means the word list determines the outer ordering.

Association mode pairs words with rules. It is less commonly used in introductory labs but illustrates the general principle: an attack mode is just a rule for combining sources.

## Selecting a mode from evidence

In a lab you know the password because you generated it, so mode selection is a teaching exercise rather than a real investigation. Use that advantage to compare strategies fairly.

Create a generated hash for a dummy password with a known shape. Run each plausible mode with a small candidate stream and record whether it succeeds and how many candidates it tested. Repeat with a different password shape and observe which mode wins.

For a dictionary word with no modification, Straight wins. For a capitalised word with a two-digit suffix, a hybrid attack with a capitalisation rule wins. For two joined words, Combination wins. For a short structured string, mask mode wins.

The pattern that emerges is that no mode is universally best. Each encodes an assumption about how the password was made. A defensive programme should reduce the number of assumptions that are true for its users, which is another way of saying that passwords should be random.

## Rules as a cross-cutting concern

Rules are not an attack mode; they are a transformation applied within any mode. This distinction matters when reporting a result. Saying "we used Straight mode" is incomplete if a rule file was applied, because the candidate stream was different.

A single rule can turn a failing Straight attack into a successful one. A rule file with many rules multiplies the stream and can dominate runtime. Multiple rule files combine as a Cartesian product, so stacking them is not the same as running them in sequence.

For teaching, start with no rules, then add one rule at a time while observing the candidate stream with `--stdout`. This makes the contribution of each transformation explicit.

## Validation and reporting

Every mode has three failure modes that look alike: wrong mode number, wrong input format, and wrong candidate stream. Separate them with read-only checks.

Check the mode with `-hh` on the installed version. Check the input with `--identify` and `--example-hashes`. Check the stream with `--stdout` and the size with `--total-candidates`. Then run a known-answer test with a generated hash.

A lab report should state the mode number and name, the attack mode number and name, the wordlists or masks used, the rule count, the candidate total, the workload profile, the hardware, and the version. Without those fields, a reported rate or recovery time cannot be interpreted.

## Common misconceptions

Mode 2 is not available in the 6.2.x baseline despite appearing in older tutorials. Use mode 3 for mask and brute-force work.

A higher mode number is not necessarily more powerful. The modes generate different sets, not better ones.

Rules do not belong to Straight mode. They work in every mode and should be reported separately.

Mode numbering is not stable across major releases. A command from a recent guide may fail on the baseline version.

Changing the attack mode changes which passwords can be found, not how fast each candidate is derived. Speed is governed by the hash mode, device, and workload.

## Advanced considerations

For large campaigns, practitioners run modes in sequence rather than simultaneously, starting with the highest-yield strategy and escalating. Each run uses a named session and an isolated potfile so that results can be attributed. The order is chosen from observed password patterns, not from mode numbers.

Automation can select a mode based on a known policy. If a target organisation requires a fixed length and character classes, a mask derived from that policy may be more efficient than a wordlist. In the lab, derive the mask from your own dummy policy and confirm the reasoning with a known-answer test.

## Practice sequence for learners

A productive learning sequence uses one generated hash and several dummy lists. Start with Straight mode and no rules. Add a rule that capitalises the first character. Switch to mode 6 with a two-digit mask and no rule. Add the capitalisation rule to mode 6. Finish with mode 3 using a narrow mask. Record the candidate count and outcome for each run.

The sequence shows that several strategies can reach the same password but at very different costs. It also shows that rules and modes are independent: the same transformation can be expressed as a rule in Straight mode or absorbed into a mask in hybrid mode.

Repeat the sequence with a password that is two joined words and observe that Combination mode is the only efficient option. This reinforces the idea that mode choice follows password shape.

## Summary

Attack modes choose the candidate generator. The 6.2.x baseline offers Straight, Combination, mask, two hybrid modes, and Association, with rules multiplying each. Use `--stdout` and `--total-candidates` to validate a stream before deriving anything. Mode numbering changed in 8.x, so confirm with `-hh`. Choose defences that remove the patterns every mode exploits: random passwords, slow KDFs, and multi-factor authentication.

## Related notes

- [[Straight-Mode]]
- [[Combination-Mode]]
- [[Mask-Mode]]
- [[Hybrid-Modes]]
- [[Rules-Hashcat]]

## References

- [Hashcat Wiki — main page, attack modes](https://hashcat.net/wiki/doku.php?id=hashcat) — Hashcat Project, current as of 2026-11-25. Accessed 2026-11-25.
- [hashcat source, src/usage.c, v6.2.6](https://github.com/hashcat/hashcat/blob/v6.2.6/src/usage.c) — Hashcat Project, 2023. Accessed 2026-11-25.
- [Hashcat Wiki — mask attack](https://hashcat.net/wiki/doku.php?id=mask_attack) — Hashcat Project, current. Accessed 2026-11-25.
- [Hashcat Wiki — hybrid attack](https://hashcat.net/wiki/doku.php?id=hybrid_attack) — Hashcat Project, current. Accessed 2026-11-25.
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-25.
