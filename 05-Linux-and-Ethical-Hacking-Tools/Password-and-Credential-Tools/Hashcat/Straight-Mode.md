---
title: Straight Mode
aliases:
  - Hashcat Attack Mode 0
  - Dictionary Mode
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

# Straight Mode

> [!info]+ Key idea
>
> Straight mode is Hashcat attack mode 0. It tests each line of a wordlist as a candidate, optionally after applying rules, and is the usual first choice because human passwords are often simple words with predictable modifications.

> [!warning]+ Authorized use only
>
> Use only wordlists you created in the lab and hashes you generated locally from dummy strings. Never run Straight mode against real verifiers or leaked data.

## Introduction

Straight mode is the simplest and most frequently used attack. Each line of one or more wordlists becomes a candidate. With no rules, the attack is a pure dictionary test. With rules, each word is transformed in several ways before being derived and compared, which multiplies coverage at modest cost.

The mode is called Straight in the 6.2.x help output and is selected with `-a 0`. It works with every hash mode. The official wiki calls the same technique a dictionary attack and documents the associated rules and utilities.

Straight mode is usually the first attack in a session because it gives the best return per candidate for human-chosen passwords. If it fails, the next steps are typically rule tuning, Combination mode, or mask attacks.

## Command syntax and options

The basic form is:

```bash
hashcat -m <mode> -a 0 <hashfile> <wordlist> [options]
```

Important options in this mode:

`-r` applies a rule file to every word. Multiple `-r` options combine rules as a Cartesian product rather than chaining them.

`-j` applies a single rule to the word from the command line. It is useful for quick experiments where a rule file would be overkill.

`--stdout` prints the candidate stream instead of cracking. It needs no hash file and is the safest way to validate a command.

`-s` skips a number of words and `-l` limits how many are processed. These support splitting a large list across machines.

`--wordlist-autohex-disable` stops the tool from interpreting `$HEX[...]` sequences in the wordlist, which matters when your dummy list legitimately contains those characters.

`-c` sets the segment size in megabytes cached from the wordlist. It appears in the 6.2.x help and can help when reading from slow storage.

Multiple wordlists can be supplied. Hashcat treats them as a queue: it processes one after another. The status field `Guess.Queue` shows which input is active.

## Practical lab walkthrough

Create a small wordlist from dummy words:

```bash
cat > lab-straight.txt <<'EOF'
alpha
bravo
lab-only-dummy-1
charlie
delta
EOF
```

Generate a target hash for one of those words:

```bash
python3 -c "import hashlib; print(hashlib.md5(b'lab-only-dummy-1').hexdigest())" > lab-straight.hash
```

Inspect candidates before running:

```bash
hashcat -a 0 --stdout lab-straight.txt
```

This prints the five dummy words, one per line. Confirm the target word appears exactly as expected, without a trailing carriage return.

Run the attack:

```bash
hashcat -m 0 -a 0 lab-straight.hash lab-straight.txt --status --session=straight-lab
```

The status display should show the hash mode, the guess base as the wordlist, progress through the five candidates, and a recovered count of one. The potfile now holds the result. Confirm with `--show`:

```bash
hashcat -m 0 lab-straight.hash --show
```

Now demonstrate the effect of rules. Create a dummy target with a capitalised word and append a digit:

```bash
python3 -c "import hashlib; print(hashlib.md5(b'Bravo1').hexdigest())" > lab-straight-rule.hash
printf 'c$1\n' > lab-straight.rule
hashcat -m 0 -a 0 lab-straight-rule.hash lab-straight.txt -r lab-straight.rule --stdout | head -5
```

The `c` rule capitalises the first character and lowercases the rest; `$1` appends the character `1`. The candidate stream should include `Bravo1`. Then run the attack without `--stdout` to confirm recovery.

## Understanding the status fields

In Straight mode, `Guess.Base` shows the wordlist path and `Guess.Mod` is usually absent unless rules are used. `Guess.Queue` reports progress through multiple wordlists. `Progress` shows candidates tested against total words. `Rejected` counts candidates the kernel could not process, typically because they exceeded the password length limit.

A high rejected count means part of the wordlist was never tested. Check the kernel's maximum password length in `Kernel.Feature` and trim very long lines from the list. For most legacy hash modes the limit is well above typical password lengths.

`Recovered` reports both total and new digests. After a recovery, the status changes to Cracked when all targets are found. If the attack reaches the end of the wordlist without a match, the status is Exhausted, which is not an error.

## Performance characteristics

For fast hashes, Straight mode can be limited by how quickly the host reads the wordlist and generates candidates rather than by the derivation kernel. A larger segment size or a faster disk can improve throughput. For memory-hard modes the kernel dominates and wordlist reading is negligible.

Rules multiply work linearly. A wordlist of a million words with a hundred rules produces a hundred million candidates. Stacking multiple rule files multiplies further and can consume large amounts of memory, so check `--total-candidates` and available RAM before a long run.

Length sorting is applied by default in many versions, so shorter candidates are tried first. `--length-sort-disable` preserves the original order. This matters when reporting which candidate was found first.

## Troubleshooting

No hashes loaded: check the mode and the hash file format with `--example-hashes`.

No candidates: check the wordlist path and encoding. Inspect with `cat -A` for hidden characters.

Immediate exhausted state: the wordlist may be empty or fully skipped by `-s` and `-l`.

Wrong password reported: verify the mode, and check whether rules are transforming candidates unexpectedly by inspecting with `--stdout`.

High rejected count: candidates exceed the kernel length limit. Filter the wordlist.

Slow rate with a fast hash: check the device with `-I`, the workload profile, and the storage speed.

## Security analysis

Straight mode demonstrates why dictionary words make poor passwords. Even a short list of common choices recovers a meaningful share of accounts because human password distribution is highly skewed. Rules make the problem worse by covering the predictable modifications people use to satisfy composition policies.

Defensively, screen new passwords against weak lists, encourage randomly generated passwords, and use a memory-hard KDF so that each candidate is expensive. Multi-factor authentication limits the damage when a password is recovered.

## Generator behaviour in detail

Straight mode reads the wordlist as a sequential stream. Each line becomes a candidate after optional rule transformation. There is no combinatorial expansion inside the mode itself; any multiplication comes from rules. This makes the mode predictable and easy to validate.

When several wordlists are supplied, they form a queue. The tool processes the first completely before moving to the second. `Guess.Queue` in the status output shows which input is active. If a run is stopped early, later lists may never be reached, so ordering them by likelihood matters.

Length sorting is applied by default in many versions. Shorter candidates are tried first, which is usually beneficial because short passwords are more common and because the kernel can process them efficiently. `--length-sort-disable` preserves file order, which is useful when you deliberately ordered the list by likelihood.

The generator streams rather than loading the whole list, so memory use is modest. The exception is rules: a large rule set is held in memory and applied to each word. Stacking multiple rule files multiplies the rule count and can exhaust memory. The official documentation warns about this explicitly.

## Worked comparison of four runs

Use one generated hash for `Bravo1` and a dummy wordlist containing `bravo`. Four runs illustrate the mode's flexibility.

First, Straight mode with no rules fails because `bravo` is not the target. Second, add the rule `c$1` which capitalises the word and appends the digit one; this succeeds. Third, use a rule file with two rules, capitalisation and appending the digit, to see the candidate stream expand. Fourth, add a second rule file with a substitution rule and observe that the two files combine rather than chain, producing every pairing.

Record the candidate count and the position at which the password was found for each run. The comparison shows that a well-chosen rule is far more efficient than a broad rule set, and that adding rule files increases work multiplicatively.

## Wordlist quality and ordering

A short list of likely words outperforms a long list of unlikely ones. For a lab, invent a list that reflects a plausible scenario: a fictional company's project names, for example. Order it by likelihood and record the rationale.

Normalise before use: remove duplicates, strip whitespace, and check line endings. A Windows-created file leaves carriage returns in candidates, causing a correct-looking word to fail. `cat -A` reveals the problem.

Hashcat provides `--wordlist-autohex-disable` for lists that legitimately contain `$HEX[...]` text. For ordinary dummy words, leave the default.

## Validation and reporting

Confirm the version, mode, hash mode, wordlist path, line count, rules, candidate total, and workload before running. Use `--stdout` to inspect the stream. Run a known-answer test with a generated hash. After the run, record the session name, status, recovered count, progress, rejected count, and speed. Use `--show` and `--left` to verify. Preserve the wordlist path and rule file in the report.

A report that says "dictionary attack" without the list and rules is not reproducible. Include them.

## Common misconceptions

Straight mode does not apply rules unless you supply them. The wordlist alone is the complete candidate set.

A larger wordlist is not necessarily better. Coverage depends on the probability of the entries.

An immediate exhausted state means an empty or skipped stream, not that the password is strong.

A high rejected count means candidates were too long for the kernel and were not tested.

Rules are not specific to Straight mode; they work in every mode and should be reported separately.

## Advanced considerations

For a large lab workload, split the wordlist with `-s` and `-l` across several named sessions. Each segment covers a distinct range, and the union of the runs equals the full list. Record the ranges so that the coverage can be verified.

Rules can be generated automatically with `--generate-rules` when a curated set is exhausted. Keep the function pool small and relevant, and validate the generated rules with `--stdout` on a tiny list before using them on a larger one.

When a recovered candidate contains unusual bytes, check whether hexadecimal notation was used in the output. For printable dummy data this should not occur.

## Status interpretation in this mode

In Straight mode the status screen is especially informative. `Guess.Base` names the active wordlist. `Guess.Queue` shows progress through multiple lists. `Progress` counts tested candidates against the total. `Rejected` counts candidates the kernel could not process, usually because they exceeded the length limit. `Recovered` shows both total and new digests.

A status of Exhausted means the generator reached the end of every list without recovering all targets; it is a normal outcome and not an error. A status of Cracked means every target was recovered. A rate that starts high and falls may indicate thermal throttling or a host-side bottleneck, which are discussed in [[Performance-Tuning]].

When a rule file is applied, the candidate total increases but `Guess.Base` still shows the wordlist. The rule count is not always displayed, which is why it must be recorded in the report.

## Security context

Straight mode provides the clearest evidence that dictionary passwords are weak. Real-world password distributions are highly skewed, so a short list recovers a large fraction of accounts. Rules extend this to the predictable modifications people use to satisfy composition policies.

The defence is to remove the pattern. Screen new passwords against weak lists, encourage randomly generated credentials, use a slow memory-hard KDF, and add multi-factor authentication. Every successful lab recovery in Straight mode is an argument for one of those controls.

## Final checklist

Record the wordlist path, line count, rule file, rule count, hash mode, candidate total, workload profile, and version. Validate with `--stdout` and a known-answer test. After the run, capture the status, use `--show` and `--left` to verify, and clean up generated files. A result without the list and rules cannot be reproduced.

## Closing perspective

Straight mode is the baseline against which other attacks are judged. If a simple dictionary with a few rules recovers a password, nothing more elaborate is needed. If it does not, the added structure of combination, hybrid, or mask attacks must be justified by evidence about how the password was formed. Working through the modes in that order teaches both efficiency and the fact that password strength comes from randomness rather than from unusual-looking arrangements.

## Final reminder

A candidate stream with no rules is the cleanest experiment, because every entry is visible in the wordlist. Add rules only when you can explain the pattern they represent. That discipline keeps the result understandable and makes it clear which password choices are actually weak.

## Last check

Re-read the report and confirm that the wordlist, rule file, hash mode, and candidate total are all present. If any are missing, the run cannot be reproduced. Add them before closing the exercise, while the generated files are still available for verification.

## Closing note on accuracy

A reported recovery is only as strong as the record around it. Keep the generated hash, the dummy password, the wordlist, the rule file, and the status together until the report is verified. If any of them cannot be produced, describe the limitation honestly rather than filling the gap with an assumed value. This habit is what makes a textbook exercise trustworthy.

## Final word

A Straight mode run is the simplest experiment in the tool, which makes it the best place to learn good recording habits. Keep every input, state the mode, and verify the result before moving on to more complex attacks. The discipline pays off when the candidate stream becomes harder to inspect.

## Note on reuse

Reusing a wordlist across exercises is fine only when you record that fact. Otherwise a result may appear to come from the current run while actually reflecting a potfile entry from an earlier one. Use a fresh potfile path whenever you want an independent measurement.

## Summary

Straight mode tests wordlist entries as candidates and is the default first attack. Use `--stdout` to validate the stream, `-r` or `-j` to apply rules, and `--status` to observe progress. Interpret the guess base, queue, progress, rejected, and recovered fields. Keep every wordlist and hash local and dummy, and remember that the defensive lesson is the weakness of dictionary-based passwords.

## Related notes

- [[Dictionary-Attacks]]
- [[Rules-Hashcat]]
- [[Wordlists]]
- [[Attack-Modes]]
- [[Combination-Mode]]

## References

- [Hashcat Wiki — dictionary attack](https://hashcat.net/wiki/doku.php?id=dictionary_attack) — Hashcat Project, current as of 2026-11-25. Accessed 2026-11-25.
- [Hashcat Wiki — main page, attack mode 0](https://hashcat.net/wiki/doku.php?id=hashcat) — Hashcat Project, current. Accessed 2026-11-25.
- [hashcat source, src/usage.c, v6.2.6](https://github.com/hashcat/hashcat/blob/v6.2.6/src/usage.c) — Hashcat Project, 2023. Accessed 2026-11-25.
- [hashcat-utils repository](https://github.com/hashcat/hashcat-utils) — Hashcat Project, current. Accessed 2026-11-25.
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-25.
