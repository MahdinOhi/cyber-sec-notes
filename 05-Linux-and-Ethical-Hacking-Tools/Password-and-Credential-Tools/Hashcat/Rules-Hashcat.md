---
title: Hashcat Rules
aliases:
  - Rule Engine Hashcat
  - Hashcat Rule Files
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

# Hashcat Rules

> [!info]+ Key idea
>
> Hashcat rules are small programs that transform candidate words. A rule file turns a modest wordlist into a large, targeted candidate stream by applying the substitutions and append operations people actually use.

> [!warning]+ Authorized use only
>
> All rules and wordlists here are written in the lab. Never use rules against verifier strings from real systems or with wordlists obtained from breaches.

## Introduction

Rules are Hashcat's transformation language. Each line is a sequence of operations applied to a word from left to right. Operations include case changes, reversal, insertion, deletion, substitution, and length checks. A single rule such as `c$2$0$2$6` capitalises a word and appends a year.

Rules work with every attack mode through `-r`. Single rules can be supplied with `-j` and `-k`. The engine is shared with the design of John the Ripper rules in spirit, but the two implementations are not fully compatible; verify a rule in the target tool.

Hashcat 7.0.0 added character-class rules. The 6.2.x baseline used in this vault does not support them, so rule files from newer sources may fail. The classic operations described here work in both.

## Rule syntax essentials

A rule is a string of operations. Whitespace outside arguments is ignored, which allows readable formatting. Lines beginning with `#` are comments.

Common operations from the official documentation are:

`:` passthrough, no change.
`l` lowercase all.
`u` uppercase all.
`c` capitalise the first character and lowercase the rest.
`C` lowercase the first character and uppercase the rest.
`t` toggle case of all characters.
`TN` toggle case at position N.
`r` reverse.
`d` duplicate the whole word.
`pN` append the word N additional times.
`f` append the reversed word.
`{` and `}` rotate left and right.
`$X` append character X.
`^X` prepend character X.
`[` and `]` delete first and last character.
`DN` delete at position N.
`xNM` extract M characters from position N.
`ONM` delete M characters from position N.
`iNX` insert character X at position N.
`oNX` overwrite at position N with X.
`'N` truncate at position N.
`sXY` replace all instances of X with Y.
`@X` purge all instances of X.
`zN` duplicate the first character N times.
`ZN` duplicate the last character N times.
`q` duplicate every character.

Positions start at zero. For positions above nine, letters A through Z represent 10 through 35.

Reject rules such as `<N`, `>N`, and `_N` discard candidates based on length. In modern Hashcat these work with `-j` or `-k`, not inside a rule file. This version-specific behaviour is a common source of confusion.

## Worked examples

The official documentation uses the input word `p@ssW0rd`. A few verified transformations:

| Rule | Result |
|---|---|
| `l` | p@ssw0rd |
| `u` | P@SSW0RD |
| `c` | P@ssw0rd |
| `r` | dr0Wss@p |
| `d` | p@ssW0rdp@ssW0rd |
| `$1$2` | p@ssW0rd12 |
| `ss$` | p@$$W0rd |
| `@s` | p@W0rd |

These are syntax illustrations, not expected output from a local run. Use `--stdout` to see what your own rules produce.

## Creating and validating a rule file

Create a small dummy rule set:

```bash
cat > lab-rules.rule <<'EOF'
# test the base words
:
# common capitalisation
c
u
# append a single digit
$1
$2
# common substitution
sa4
EOF
```

Inspect its effect on a dummy wordlist:

```bash
printf 'alpha\nbravo\n' > lab-rules.txt
hashcat --stdout -r lab-rules.rule lab-rules.txt | head -12
```

The output includes the original words, their capitalised and uppercase forms, words with appended digits, and words with `a` replaced by `4`. Confirm that each rule produces the intended candidate. If a line has invisible characters, the output will reveal them.

Apply a single rule from the command line:

```bash
printf 'alpha\n' | hashcat --stdout -j 'c$2026'
```

Single quotes prevent the shell from expanding the dollar signs.

## Stacking rule files

Multiple `-r` options are combined rather than chained. Every rule in one file is paired with every rule in the others. Two files of ten rules each produce one hundred combinations. This is powerful but can exhaust memory with large files.

The official documentation states that a single rule line and the combined set are limited to 31 functions. Long rules are ignored. Keep rules short and focused.

`--rules-concat` in newer versions changes this behaviour; it is not part of the 6.2.x baseline. Check the installed help.

## Generating and debugging rules

Hashcat can generate random rules with `--generate-rules`, with options controlling the number of functions per rule and the pool of allowed operations. This is useful after a curated rule set is exhausted. Keep the function pool small and relevant; a wide pool produces many useless candidates.

`--debug-mode=1 --debug-file=matched.rule` saves the rule that produced each match. This is useful for understanding which patterns matter in a lab exercise. It can slow a fast attack, so use it with small workloads.

`--stdout` remains the primary debugging tool. Any rule can be tested without a hash file, which makes it safe and fast.

## Version differences

Character-class rules such as `~s?CY` were added in 7.0.0. They are not available in 6.2.x. The `p` character-position feature is documented in newer releases and works with `-j` and `-k` only. The reject rules discussed earlier work only with `-j` and `-k` in current Hashcat. Treat the installed help as the authority.

## Troubleshooting

Rule does nothing: check for a syntax error or an operation not supported by the version. Test with `--stdout`.

Shell expands a rule: wrap rules in single quotes. Dollar signs and exclamation marks are common culprits.

Unexpected candidates: simplify to one rule at a time, then add complexity.

Memory exhausted: reduce the number of rule files or the number of rules in each, because they combine multiplicatively.

Rule ignored: check the 31-function limit and the length of the line.

## Security analysis

Rules encode the patterns that composition policies encourage. Capitalising the first letter, appending a digit, and substituting symbols are exactly the transformations users apply to satisfy rules. A rule-based attack therefore defeats a policy that only checks character classes.

Defensively, screen candidate passwords against common rule-derived variants at creation time. Prefer generated random passwords with no pattern. Use a memory-hard KDF and multi-factor authentication.

## Detailed operation families

The rule language can be grouped by what it does, which makes a large rule file easier to reason about.

Case operations include `l`, `u`, `c`, `C`, `t`, and `TN`. They are cheap and extremely effective because users follow predictable capitalisation habits. A capital at the start is the most common modification, so the `c` rule appears in almost every curated rule set.

Positional operations include `DN`, `iNX`, `oNX`, `xNM`, `ONM`, and `'N`. They use zero-based positions, with letters A through Z representing ten through thirty-five. These operations encode habits such as replacing the last character or inserting a symbol at a fixed point.

Repetition operations include `d`, `pN`, `f`, `zN`, `ZN`, and `q`. Users often repeat a character to satisfy a minimum length, and these rules cover that pattern compactly.

Substitution operations include `sXY` and `@X`. Leet substitutions such as replacing `a` with `4` or `o` with `0` are among the most productive rules in practice.

Structural operations include `r`, `{`, `}`, `k`, `K`, and the block duplication commands. They are less common in real passwords but cheap to include.

Reject operations discard candidates based on length or content. In current Hashcat they work with `-j` and `-k`, not inside a rule file. This is a version-specific detail that catches many learners.

## Worked rule construction

Suppose a lab scenario uses passwords of the form capitalised word followed by a four-digit year. The construction starts with `c` for capitalisation, then appends each digit individually with `$2`, `$0`, `$2`, `$6`. The complete rule is `c$2$0$2$6`. Test it with `--stdout` on a dummy word before using it in a run.

Suppose another scenario uses a word with every `a` replaced by `4` and a trailing exclamation mark. The rule is `sa4$!`. Again, validate with `--stdout`. Shell quoting matters: wrap the rule in single quotes so that the shell does not interpret the exclamation mark.

Combine the two ideas by placing them on separate lines in a rule file. Each line produces a different transformation, and the candidate count is the word count multiplied by the rule count.

## Rule generation and debugging

`--generate-rules=N` creates random rules for a session. `--generate-rules-func-min` and `--generate-rules-func-max` bound the number of functions per rule, and `--generate-rules-func-sel` restricts the pool of operations. The official documentation notes that large generated sets are not recommended; a small, relevant pool is more effective.

`--debug-mode=1 --debug-file=matched.rule` records the rule that produced each recovery. This is useful for understanding which patterns matter in a dummy dataset. It can slow a fast attack, so use it with small workloads.

`--stdout` remains the primary debugging tool. Because it requires no hash file, it is safe and fast. Check the effect of one rule at a time, then combine them.

## Version compatibility

Character-class rules such as `~s?CY` were added in 7.0.0 and are unavailable in 6.2.x. The `p` character-position feature documented in newer releases works with `-j` and `-k` only. Some operations marked as specific to John the Ripper in the documentation are not available in Hashcat at all.

Rule syntax that looks valid may therefore be silently ineffective. Validate every rule with `--stdout` on the installed version rather than trusting a rule file from another source.

## Validation and reporting

Record the rule file contents or path, the number of rules, the wordlist, the hash mode, and the candidate total. Use `--stdout` to validate and a known-answer test to confirm. After the run, state which rule produced the recovery if you used debug mode. A report that lists only the attack mode is incomplete when rules were applied.

## Common misconceptions

Rules are transformations, not patterns to match. They create candidates rather than filter them.

Multiple rule files combine as a Cartesian product; they do not chain into a longer rule.

A rule line and the combined set are limited to 31 functions. Longer rules are ignored.

Reject rules do not work inside rule files in current Hashcat; use `-j` or `-k`.

More rules are not always better. Irrelevant transformations waste effort and can increase rejected candidates.

## Interaction with attack modes and performance

Rules are applied in every attack mode, which makes them a cross-cutting feature rather than a mode of their own. In Straight mode they transform each word. In Combination mode they can modify either wordlist before joining. In hybrid modes they modify the word before the mask is appended. The candidate count is always multiplied by the rule count.

For fast hashes the host can become the bottleneck when many rules are applied, because transformation happens before derivation. For memory-hard modes the kernel dominates and rule overhead is negligible. Check the rate and the device utilisation before assuming that reducing rules will help.

Optimised kernels limit the maximum password length. Rules that append several characters can push candidates beyond that limit, causing rejected candidates. Inspect `Kernel.Feature` and the rejected count in the status output.

## Practice exercise

Create a dummy wordlist with five words and a rule file with four rules: passthrough, capitalisation, append digit, and a substitution. Inspect the stream with `--stdout` and count the candidates. Generate a hash for one of the transformed words and recover it. Then add a second rule file and observe that the candidate count becomes the product of the two rule counts, not the sum.

Record the rule file contents, the wordlist, the candidate total, and the observed recovery. This exercise makes the multiplicative nature of rules concrete and prepares the learner for larger rule sets.

## Final checklist

Record the rule file contents or path, the rule count, the wordlist, the hash mode, and the candidate total. Validate every rule with `--stdout` on the installed version and confirm a known-answer recovery. After the run, use debug mode on a small workload if you want to know which rule produced the result. Keep rule files in the lab directory and remove them with the generated data at the end.

## Closing perspective

Rules are the clearest demonstration that human password choices follow patterns. A few dozen transformations cover a large share of the modifications people apply to satisfy composition policies. That is why screening at creation time is valuable and why random generated passwords are stronger than clever arrangements of familiar words. The rule engine is also a reminder that a policy which dictates character classes tells an attacker which transformations to try first.

## Final reminder

Keep rule files in the lab directory and remove them with the generated data. Record the rule count and the candidate total with every result. A rule set that is not recorded cannot be reproduced, and a rule that was not validated with `--stdout` may have been doing something other than what you intended.

## Last check

Open the rule file and the report side by side. Confirm that every rule listed in the report appears in the file and that the rule count matches the candidate total divided by the word count. This final check catches the common error of reporting a result from a rule set that was changed after the run.

## Closing note on accuracy

A rule file is part of the experimental setup. If it changes between the run and the report, the candidate total no longer matches and the result cannot be reproduced. Preserve the exact file used, record its line count, and validate it with `--stdout` on the installed version. This is especially important when rules were generated randomly, because a fresh generation produces a different set.

## Final word

Keep the rule file, its line count, and the candidate total together in the report. These three items make a rule-based result checkable by anyone who reads your work later.

## Note on reuse

A rule file from another tool may look familiar but behave differently. Validate it in Hashcat before trusting it, even when the operation names match. A five-minute check with the candidate printer prevents a long run built on a wrong assumption.

## Summary

Rules transform candidate words with a compact language of case, substitution, insertion, and deletion operations. Use `-r` for rule files and `-j` or `-k` for single rules, validate everything with `--stdout`, and remember that multiple rule files multiply rather than chain. Check version differences before reusing a rule set. Keep all rules and wordlists local and dummy.

## Related notes

- [[Rule-Based-Attacks]]
- [[Wordlists]]
- [[Attack-Modes]]
- [[Straight-Mode]]

## References

- [Hashcat Wiki — rule-based attack](https://hashcat.net/wiki/doku.php?id=rule_based_attack) — Hashcat Project, current as of 2026-11-25. Accessed 2026-11-25.
- [Hashcat Wiki — main page](https://hashcat.net/wiki/doku.php?id=hashcat) — Hashcat Project, current. Accessed 2026-11-25.
- [hashcat source, src/usage.c, v6.2.6](https://github.com/hashcat/hashcat/blob/v6.2.6/src/usage.c) — Hashcat Project, 2023. Accessed 2026-11-25.
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-25.
- [hashcat-utils repository](https://github.com/hashcat/hashcat-utils) - Hashcat Project, current. Accessed 2026-11-25.
- [NIST SP 800-63B: Digital Identity Guidelines](https://pages.nist.gov/800-63-3/sp800-63b.html) - NIST, June 2017, with later updates. Accessed 2026-11-25.
