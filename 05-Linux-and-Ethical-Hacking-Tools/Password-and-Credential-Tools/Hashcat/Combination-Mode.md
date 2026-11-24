---
title: Combination Mode
aliases:
  - Hashcat Attack Mode 1
  - Combinator Attack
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

# Combination Mode

> [!info]+ Key idea
>
> Combination mode is Hashcat attack mode 1. It joins every word from one list with every word from another, which targets passphrases made from common words without a separator.

> [!warning]+ Authorized use only
>
> Both lists and every hash here are dummy values created locally. Never combine real credential lists or target verifier strings obtained from real systems.

## Introduction

People sometimes build passwords by joining two familiar words, such as a pet name and a hobby. A plain dictionary attack will not find these because the combined string is not in any list. A brute-force attack wastes effort on strings that are not word-like. Combination mode sits between the two: it takes two wordlists and produces every ordered pair.

The mode is selected with `-a 1` and is documented on the wiki as the combinator attack. It works with all hash modes and composes with rules. The candidate count is the product of the two list sizes, so two lists of a thousand words produce one million candidates.

Combination mode is most effective with short, common words. Passphrases with a separator, capitalisation, or a trailing digit require rules or a hybrid attack to cover the full string.

## Command syntax and options

The basic form is:

```bash
hashcat -m <mode> -a 1 <hashfile> <left-wordlist> <right-wordlist> [options]
```

Important options:

`-j` applies a single rule to words from the left list. `-k` applies a single rule to words from the right list. These are useful for capitalising one side or appending a separator. In the 6.2.x help, `-j` and `-k` are documented as applying to the left and right wordlists respectively.

`-r` applies rule files. Rules in this mode affect the wordlists rather than the joined result, so they can add case changes to one side before joining.

`--stdout` prints the joined candidates. As always, this is the first step in validating a command.

`--total-candidates` reports the product of the list sizes. Check it before a long run.

If both lists are the same file, every ordered pair is generated, including a word joined with itself. This is a common lab configuration.

## Practical lab walkthrough

Create two small dummy lists:

```bash
cat > lab-left.txt <<'EOF'
alpha
bravo
EOF

cat > lab-right.txt <<'EOF'
charlie
delta
EOF
```

Inspect the candidates:

```bash
hashcat -a 1 --stdout lab-left.txt lab-right.txt
```

This prints four candidates in order: `alphacharlie`, `alphadelta`, `bravocharlie`, and `bravodelta`. The ordering follows the left list first, then the right list. Confirm the count with:

```bash
hashcat -a 1 --total-candidates lab-left.txt lab-right.txt
```

Generate a target from one of the joined strings:

```bash
python3 -c "import hashlib; print(hashlib.md5(b'bravodelta').hexdigest())" > lab-combo.hash
```

Run the attack:

```bash
hashcat -m 0 -a 1 lab-combo.hash lab-left.txt lab-right.txt --status --session=combo-lab
```

Confirm the recovery with `--show`. The status should show the guess base as the left list and the guess mod as the right list, with progress measured over the product.

Now add a rule to capitalise the left word:

```bash
printf 'c\n' > lab-cap.rule
hashcat -a 1 --stdout lab-left.txt lab-right.txt -j 'c' | head -4
```

The candidates should begin with a capitalised left word. This models the common pattern of a capitalised first word joined with a lowercase second word.

## Candidate ordering and scale

The generator iterates the right list fastest. For lists of size L and R, the first R candidates use the first left word, then the generator advances. This ordering matters when a run is stopped early: words at the start of the left list are tried first.

The product grows quickly. Two lists of ten thousand entries produce one hundred million candidates. Against a fast hash this is manageable; against a memory-hard KDF it may be impractical. Attacker practice is to order both lists by likelihood so that early candidates have a high hit rate.

If a separator is expected, a rule can prepend or append it to one side. For example, a rule appending an underscore to each left word produces `alpha_charlie` style candidates. Because rules apply before joining, the separator becomes part of the left word.

## Distinguishing combination from hybrid

Combination joins two wordlists. Hybrid joins a wordlist with strings generated from a mask. The two are easy to confuse because both produce a word plus something.

Use combination when the second part is itself a word. Use hybrid when the second part follows a short pattern such as two digits. If the second part is a word with a digit appended, either approach can work: combination with a list of digit-suffixed words, or hybrid with a two-digit mask. The hybrid approach is usually more compact.

Mode numbers differ by version. The 6.2.x baseline uses mode 1 for combination and mode 6 or 7 for hybrid. Check `-hh` on your installation.

## Troubleshooting

No candidates: check both wordlist paths and confirm neither file is empty.

Immediate exhausted state: the product may be zero if one list is empty.

Unexpected candidate text: check for hidden characters in the lists with `cat -A`. A trailing carriage return becomes part of the joined string.

High memory use: the candidate set itself is streamed, but rules applied to both lists can expand memory. Reduce rule counts.

Low rate: check the device and workload profile. For fast hashes the host may be the bottleneck.

## Security analysis

Combination mode shows why a passphrase made from common words is weaker than it looks. Two words from a small vocabulary produce a small search space. Entropy depends on the size of the word list and the number of choices, not on the total character count. Four words chosen randomly from a large list are much stronger than two.

Defensively, encourage passphrases with at least four randomly chosen words from a large list, or generated random passwords. Screen new passwords against weak combinations where practical. Use a memory-hard KDF so that each candidate is expensive, and add multi-factor authentication.

## Generator mechanics

Combination mode treats the two wordlists as the outer and inner loops of a nested iteration. For each entry in the left list, it iterates every entry in the right list. The right list therefore advances fastest. With two lists of a thousand entries, the first left word is paired with all thousand right words before the generator moves to the second left word.

This ordering has a practical consequence when a run is stopped early. Words near the start of the left list receive full coverage, while words near the end may receive none. Ordering both lists by likelihood is therefore more important in Combination mode than in modes where a single list is streamed.

The generator does not materialise the full product, so memory use is modest even for large lists. The candidate count, however, grows as the product, which means runtime can become large. `--total-candidates` reports the size before you commit to a run.

Rules can modify words before joining. `-j` applies to the left input and `-k` to the right in the 6.2.x help. A capitalisation rule on the left produces candidates such as `AlphaBravo` when combined with appropriate words on the right. Separators can be added by appending a character to the left word with a rule.

## Worked comparison with other modes

Take a generated hash for `bravodelta` and three dummy lists. Straight mode with a list containing `bravo` and `delta` separately fails, because neither word alone matches. Combination mode with those lists succeeds. Mask mode over ten lowercase letters fails to finish in reasonable time because the keyspace is enormous.

Now take a hash for `bravo42`. Combination mode fails unless the right list contains `42`. A hybrid attack with a two-digit mask succeeds cheaply. This pair of examples shows how the shape of the password determines the right mode.

Recording the candidate totals for each attempt makes the comparison quantitative. A successful combination attack may test only a few dozen candidates, while a mask attack over the same length would test billions.

## Building lists for combination exercises

Keep the lists small and invented. A left list of common fictional first names and a right list of fictional hobbies models a targeted scenario without real data. A list of ordinary words from a system dictionary models generic passphrase choices. Do not import lists from external sources.

Order each list by likelihood. For a lab, decide the order yourself and record the rationale. This makes the effect of ordering visible when a run is cut short.

Normalise both lists: remove duplicates, strip whitespace, and check line endings with `cat -A`. A duplicate in either list multiplies the wasted work because the product includes it.

## Validation and reporting

Validate with `--stdout` before running. Confirm the first few pairs and the total count. Confirm the hash mode with `--identify` and a known-answer test. After the run, record the session name, status, recovered count, speed, and candidate total. Preserve both wordlist paths in the report, because the result cannot be reproduced without them.

A report that says "combination attack" without listing the two inputs is incomplete. The same mode with different lists produces entirely different candidate sets.

## Common misconceptions

Combination mode is not a rule. It joins lists; rules transform entries.

Using the same list twice is allowed and produces ordered pairs including a word joined with itself. This is common in labs.

A larger list is not always better. If the added words are unlikely, the candidate count grows without improving early coverage.

Combination mode does not add separators. If the target passphrase contains a hyphen or underscore, use a rule or a hybrid attack.

Mode numbers differ across versions, but mode 1 has been stable for combination in the releases discussed here.

## Advanced considerations

For passphrases with three or more words, combination mode can be applied iteratively or a grammar-based generator can be used in newer versions. In the 6.2.x baseline, a practical lab approach is to pre-combine two lists into a dummy intermediate list with a small Python script, then combine that with a third list. Keep the script simple and test it on a few entries first.

The candidate count grows rapidly with each additional word, which is why a passphrase with four randomly chosen words from a large vocabulary is much stronger than two. The defence follows directly from the arithmetic.

## Separators and transformations

A plain combination produces words joined with no separator. Many passphrases include a hyphen, underscore, space, or dot. Hashcat's rule language can add such characters to one side before joining. Appending an underscore to every word in the left list with the `$_` rule produces candidates such as `alpha_bravo`. Prepending a separator to the right list with `^_` produces the same shape from the other direction.

Case transformations are equally important. Applying the `c` rule to the left list capitalises the first word; applying it to both produces a title-style passphrase. A substitution rule on one side covers common leet variants. Each rule multiplies the work, so check the total before running.

Because rules apply before joining, a rule that changes length changes the resulting candidate length. Kernel length limits may reject the longest combinations. Watch the rejected count in the status output.

## Verification checklist

Before the run, confirm the version, the mode number, both wordlist paths, the line counts, the absence of hidden characters, the candidate total, and the hash mode from identification. Run `--stdout` and inspect the first few pairs. Run a known-answer test with a generated hash.

After the run, confirm the session name, status, recovered count, and progress. Use `--show` and `--left` to verify which generated hashes were recovered. Record both wordlist paths and any rules in the report.

## Working with pre-combined lists

For a passphrase of three or more words, a practical lab approach is to build an intermediate list from the first two lists with a small Python script, then use Combination mode with the third list. The script should use the standard library, preserve order, and be tested on a few entries before running on a full list.

```python
left = ["alpha", "bravo"]
right = ["charlie", "delta"]
with open("lab-combined.txt", "w", encoding="utf-8") as out:
    for a in left:
        for b in right:
            out.write(a + b + "\n")
```

The resulting file is a dummy intermediate list. Combine it with a third dummy list to model a three-word passphrase. Record the intermediate generation step in the report, because the candidate set depends on it.

The candidate count grows rapidly with each additional word, which is the arithmetic reason that a passphrase with four randomly chosen words from a large vocabulary is strong. Each additional word multiplies the search space.

## Final verification list

Before a Combination run, confirm the version, mode number, both list paths, line counts, hidden characters, rule definitions, candidate total, and hash mode. Print the first few pairs with `--stdout` and run a known-answer test on a generated hash. After the run, record the session name, status, recovered count, progress, and speed, and use `--show` and `--left` to verify. Keep both list paths and any rules in the report so the job can be reconstructed.

## Security lesson

Combination mode makes the weakness of small-vocabulary passphrases concrete. Two words from a list of a thousand entries give one million ordered pairs, which a fast hash exhausts quickly. Four randomly chosen words from a large vocabulary give a vastly larger space. The defence is to increase the number of independent random choices, not to add symbols to a word that is already in a list. Use a memory-hard KDF to raise the cost of each pair and multi-factor authentication to limit the damage of a recovered passphrase.

## Final note

Keep both wordlists and any rules in the report so that another person can reconstruct the candidate stream. State the candidate total and the hash mode. A result without these fields is an observation rather than evidence.

## Summary

Combination mode joins every word from one list with every word from another. Use `-j` and `-k` to modify each side, `--stdout` to inspect the pairs, and `--total-candidates` to check scale before running. It targets word-pair passphrases, which are weak when the vocabulary is small. Keep every list and hash local and dummy, and prefer randomly chosen words or generated passwords as the defence.

## Related notes

- [[Hybrid-Attacks]]
- [[Wordlists]]
- [[Attack-Modes]]
- [[Password-Entropy]]
- [[Straight-Mode]]

## References

- [Hashcat Wiki — combinator attack](https://hashcat.net/wiki/doku.php?id=combinator_attack) — Hashcat Project, current as of 2026-11-25. Accessed 2026-11-25.
- [Hashcat Wiki — main page, attack mode 1](https://hashcat.net/wiki/doku.php?id=hashcat) — Hashcat Project, current. Accessed 2026-11-25.
- [hashcat source, src/usage.c, v6.2.6](https://github.com/hashcat/hashcat/blob/v6.2.6/src/usage.c) — Hashcat Project, 2023. Accessed 2026-11-25.
- [NIST SP 800-63B: Digital Identity Guidelines](https://pages.nist.gov/800-63-3/sp800-63b.html) — NIST, June 2017, with later updates. Accessed 2026-11-25.
- [hashcat-utils repository](https://github.com/hashcat/hashcat-utils) - Hashcat Project, current. Accessed 2026-11-25.
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) - OWASP, current. Accessed 2026-11-25.
