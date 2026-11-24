---
title: Rule-Based Attacks
aliases:
  - Password Rule Attack
  - Hashcat Rules Attack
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

# Rule-Based Attacks

> [!info]+ Key idea
>
> A rule-based attack applies small transformations to each word in a list, such as capitalising it, appending a digit, or replacing letters with symbols. It works because human password creation follows predictable patterns that are cheaper to describe than to enumerate.

> [!warning]+ Authorized environments only
>
> All wordlists and rules in this note are written in the lab and applied to hashes generated locally from dummy strings. Never use rules against real accounts or data obtained from a breach. Rules are dual-use knowledge: study them to understand which password patterns are weak.

## Introduction

A dictionary attack alone only finds passwords that appear verbatim in a list. Real users modify words to satisfy composition rules and to make them feel stronger: they capitalise the first letter, append a year, replace "a" with "4", or double a character. A rule-based attack encodes those modifications as a small program applied to each dictionary entry.

The efficiency gain is enormous. Ten transformations applied to a list of ten thousand words produce a hundred thousand candidates, which still takes little time but covers a large share of human-chosen passwords. Writing the transformations is much cheaper than listing every possible result.

Rules are part of Hashcat's candidate generation pipeline and work with every attack mode through the `-r` option. The rule language is shared in spirit with John the Ripper, but the two implementations are not fully compatible; a rule file from one tool should be checked in the other before use. The language has remained largely stable, with character-class rules added in Hashcat 7.0.0, so a 6.2.x installation will not support those newer commands.

## Fundamentals of the rule language

A rule is a sequence of operations applied left to right. Each operation is a letter, sometimes followed by one or more arguments. Whitespace outside arguments is ignored, which allows readable formatting, and lines beginning with `#` are comments.

Operations fall into several groups:

Case changes change the case of all or part of the word. The most common are `l` for lowercase all, `u` for uppercase all, `c` for capitalise the first character and lowercase the rest, `C` for lowercase the first and uppercase the rest, and `t` to toggle case everywhere. `T` followed by a position toggles one character.

Structural changes rearrange the word. `r` reverses it, `d` duplicates it, `pN` appends the word N extra times, `f` appends its reverse, `{` rotates left, and `}` rotates right. `k` and `K` swap the first two and last two characters.

Adding and removing characters uses `$X` to append a character, `^X` to prepend one, `[` and `]` to remove the first and last character, `DN` to delete at a position, and `iNX` to insert at a position. `oNX` overwrites a character, and `'N` truncates at a position.

Substitution and repetition include `sXY` to replace every occurrence of X with Y, `@X` to purge X, `zN` to duplicate the first character N times, `ZN` to duplicate the last character, and `q` to duplicate every character.

There is also a set of reject rules that discard candidates rather than transforming them, such as `<N`, `>N`, and `_N` for length checks. In modern Hashcat these work when passed with `-j` or `-k` rather than in rule files; this is an important version-specific detail.

The official wiki documents these operations with worked examples. The following table reproduces a few of them so you can see the syntax precisely. The input word in every row is `p@ssW0rd`.

| Rule | Meaning | Result |
|---|---|---|
| `:` | No change | p@ssW0rd |
| `l` | Lowercase all | p@ssw0rd |
| `u` | Uppercase all | P@SSW0RD |
| `c` | Capitalise first, lowercase rest | P@ssw0rd |
| `t` | Toggle case | P@SSw0RD |
| `r` | Reverse | dr0Wss@p |
| `d` | Duplicate | p@ssW0rdp@ssW0rd |
| `$1$2` | Append 1 then 2 | p@ssW0rd12 |
| `^2^1` | Prepend 2 then 1 | 12p@ssW0rd |
| `ss$` | Replace every s with $ | p@$$W0rd |
| `@s` | Remove every s | p@W0rd |
| `D3` | Delete character at position 3 | p@sW0rd |

Positions start at zero, and for positions above nine the letters A through Z represent 10 through 35. These examples come from the official Hashcat rule documentation and are reproduced here as syntax illustrations.

## How rules multiply a wordlist

Each word passes through each rule, so the candidate count is the product of wordlist size and rule count. Two rule files supplied with `-r` are combined rather than chained: every rule in the first file is paired with every rule in the second. Three files of ten rules each therefore produce a thousand combinations. This is powerful but can exhaust memory if large files are stacked.

The following diagram shows the transformation pipeline.

```mermaid
flowchart TD
    W["Word from dummy list"] --> R1["Apply first rule operation"]
    R1 --> R2["Apply next rule operation"]
    R2 --> C["Complete candidate"]
    C --> KDF["Derive verifier"]
    KDF --> CMP{"Match target"}
    CMP -->|"Yes"| HIT["Record recovery"]
    CMP -->|"No"| NEXT["Next word or rule"]
    NEXT --> W
```

## Practical work in the lab

Create a tiny wordlist and a rule file from scratch. All values are dummy.

```bash
cat > lab-words.txt <<'EOF'
alpha
bravo
charlie
EOF

cat > lab-rules.rule <<'EOF'
:
c
u
$1
c$2026
sa4
EOF
```

Before using rules against a hash, inspect what they produce. Hashcat's `--stdout` mode prints candidates without needing a hash file, which is the safest way to validate a rule set.

```bash
hashcat --stdout -r lab-rules.rule lab-words.txt | head -12
```

This prints the first twelve generated candidates, for example the unchanged word, the capitalised form, the uppercase form, and the word with a digit appended. The exact ordering follows the rule file. Treat any printed list as illustrative of your own inputs; do not paste a memorised example as expected output.

To test a single rule passed on the command line, use `-j`:

```bash
printf 'alpha\n' | hashcat --stdout -j 'c$2026'
```

This applies capitalisation and appends `2026`, producing a single dummy candidate. Common errors include quoting problems in the shell, especially with `$` which the shell may expand; wrap rules in single quotes. Another error is a rule longer than the implementation limit; the official documentation states that a rule line and combined rules are limited to 31 functions.

Applying the rules to a generated hash uses the same rule file with a hash target:

```bash
printf 'bc22cbf4321de43bb8b8fcaac67a31ce2289be6684953cee88b495dbf1c81287\n' > lab-md5.hash
hashcat -m 0 -a 0 lab-md5.hash lab-words.txt -r lab-rules.rule
```

That hash was generated locally from `lab-only-dummy-1`, which is not in the tiny wordlist, so this particular run is expected to exhaust without a match. That is a useful lesson: a rule set cannot recover a password whose base word is absent. Add the dummy base word to the list and run again to see a recovery. Hashcat's status output reports progress and an exhausted state; exhausted is not an error.

Rule debugging can show which rule produced a match:

```bash
hashcat -m 0 -a 0 lab-md5.hash lab-words.txt -r lab-rules.rule \
  --debug-mode=1 --debug-file=matched.rule
```

The matched rule file records the successful transformation. This is useful for understanding which patterns matter and for building a better rule set, provided the experiment uses only generated data.

## Security analysis

### Prerequisites and mechanism

Rule attacks work offline with a stolen verifier or online with a login endpoint. They need a base wordlist and a set of transformations. The attack succeeds when the target password equals some word after some rule is applied.

### Impact

Rules greatly increase the coverage of a small list. They defeat most composition policies because those policies encourage exactly the transformations rules express: capitalise the first letter, add a digit, add a symbol. A password that merely satisfies a policy is often the first thing a rule set will find.

### Detection

Online rule attacks look like many failed logins with related variants, such as the same base word with different suffixes. Detecting the relationship is harder than detecting raw volume, so rate limiting and account lockout remain the primary controls. Offline attacks are invisible after the theft; protect the verifier store.

### Prevention and mitigation

Screen passwords against weak lists at creation time, including common rule-derived variants. Encourage long random passwords or passphrases from a password manager, because random strings contain no structure for rules to exploit. Use a slow memory-hard KDF to raise the cost of each derived candidate. Add multi-factor authentication.

### Limitations

Rules cannot find a password whose base is not in the list. They also cannot guess true random characters. Very large rule sets consume memory and time, and stacking multiple rule files multiplies the count quickly. Attackers therefore prioritise rules derived from observed patterns rather than using everything at once.

## Advanced topics

### Deriving rules from patterns

Effective rule sets are built by studying how people modify words. If many dummy study passwords in a lab take the form of a capitalised word followed by a two-digit year, the rules `c$2$0$2$6` style append operations capture that pattern. The principle is legitimate for understanding defences; collecting real passwords to derive rules is not acceptable in this vault.

### Generating rules automatically

Hashcat can generate random rules for a session with `--generate-rules`, with options controlling how many functions each rule contains and which functions are allowed. This is useful when existing rule sets are exhausted. The official documentation notes that the generated count can be large, so the function pool should be kept small and relevant.

### Character-class rules and version differences

Hashcat 7.0.0 introduced rules such as `~s?CY` to replace characters of a class and `~@?C` to remove them. These are not available in the 6.2.x baseline used in this vault. If you read a rule set that uses them, check your installed version with `hashcat --version` and the help output before assuming it will work.

### Rule interaction with other attack modes

Rules apply to every attack mode. In Straight mode they transform each dictionary word. In Combination mode they can be applied to the left or right list. In hybrid modes rules can transform the dictionary portion before the mask is appended. This composability is why rules are considered a multiplier rather than a standalone attack.

## Building an effective lab rule set

A rule set is most useful when it expresses a small number of well-chosen patterns. A practical way to build one is to start with a base list of transformations and then inspect the candidates with `--stdout`.

A minimal set might contain the passthrough rule `:` to test the raw words, `c` for capitalisation, `u` for uppercase, `$1` through `$9` for appended digits, and `sa4` plus `so0` for common substitutions. Ten rules over a small wordlist produce a manageable candidate stream that you can inspect line by line.

Add complexity only when a pattern is observed. If dummy study passwords often end with a four-digit year, append rules using `$2$0$2$6` style operations. If they often use punctuation, add `$!` and `$@`. Each addition multiplies the work, so measure the candidate count after each change.

Keep rule files readable. Whitespace is ignored outside arguments, and comments beginning with `#` are allowed. Group rules by pattern and document why each group exists. A rule file that nobody can understand will not be maintained, and a stale rule set gives a misleading picture of which patterns are dangerous.

## Rule files versus command-line rules

Files supplied with `-r` are the normal way to run many rules. Single rules supplied with `-j` and `-k` are useful for quick experiments and for reject conditions. In Hashcat 6.2.x, reject rules such as `<N` and `>N` work only with `-j` or `-k`, not inside a rule file. This is a frequent source of confusion: a rule that appears valid is silently ineffective when placed in a file.

Multiple `-r` options do not chain rules sequentially. Every rule in one file is combined with every rule in the others, producing the Cartesian product. Two files of twenty rules create four hundred combinations. This is a feature, but it can exhaust memory if large files are stacked.

A rule line and the combined set are limited to 31 functions according to the official documentation. Long rules that exceed the limit are ignored, which can reduce coverage without an obvious error. Keep rules short.

## Interaction with hash modes and kernels

Rules affect candidate generation, not the hash function. They work with every hash mode and every attack mode. For slow KDFs, the cost of verifying each candidate dominates, so the number of rules matters more than for fast hashes. For fast hashes, candidate generation and data transfer may become the bottleneck.

Optimised kernels can impose a maximum password length. If rules append characters to already long words, candidates beyond that limit are rejected. The status screen reports rejected candidates; check it when a rule set uses heavy appending.

## Common misconceptions

Rules are not regular expressions. They describe transformations, not patterns to match. A rule that appends a digit does not say "find words ending in a digit"; it creates such words from every base entry.

More rules do not always mean better coverage. Rules that do not match how people actually choose passwords waste time and increase the chance of rejecting valid candidates through length changes. A focused set is better than an exhaustive one.

Rule syntax is not fully portable between Hashcat and John the Ripper. Many operations are similar, but arguments and edge cases differ. Verify a rule in the target tool with `--stdout` before trusting it.

Rules cannot repair a bad wordlist. If the base words are not the ones users chose, no transformation will produce the target. Wordlist quality and rule quality are separate concerns.

## Summary

Rule-based attacks transform dictionary words with a compact language of case changes, substitutions, insertions, and deletions. Because human password patterns are predictable, a small rule set dramatically increases coverage. In Hashcat, rules are applied with `-r` or single rules with `-j` and `-k`, and `--stdout` lets you validate them safely. Defences are breach screening, high-entropy generated passwords, slow KDFs, and multi-factor authentication. Keep every rule and wordlist in the lab.

## Related notes

- [[Dictionary-Attacks]]
- [[Hybrid-Attacks]]
- [[Rules-Hashcat]]
- [[Wordlists]]
- [[Password-Complexity]]

## References

- [Hashcat Wiki — rule-based attack](https://hashcat.net/wiki/doku.php?id=rule_based_attack) — Hashcat Project, current as of 2026-11-25. Accessed 2026-11-25.
- [Hashcat Wiki — main page and attack modes](https://hashcat.net/wiki/doku.php?id=hashcat) — Hashcat Project, current as of 2026-11-25. Accessed 2026-11-25.
- [hashcat source, src/usage.c, v6.2.6](https://github.com/hashcat/hashcat/blob/v6.2.6/src/usage.c) — Hashcat Project, 2023. Accessed 2026-11-25.
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-25.
- [NIST SP 800-63B: Digital Identity Guidelines](https://pages.nist.gov/800-63-3/sp800-63b.html) — NIST, June 2017, with later updates. Accessed 2026-11-25.
- [MITRE ATT&CK — Brute Force: Password Cracking](https://attack.mitre.org/techniques/T1110/002/) — MITRE, current. Accessed 2026-11-25.
