---
title: Wordlists
aliases:
  - Hashcat Dictionaries
  - Password Wordlists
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

# Wordlists

> [!info]+ Key idea
>
> A wordlist is a plain text file of candidate passwords, one per line. Its quality and ordering matter more than its size, and this vault uses only lists created locally from dummy words.

> [!warning]+ Authorized use only
>
> Do not download or use real breached wordlists. Never collect passwords from real users. Every list here is written in the lab so that its provenance is known and no personal data is involved.

## Introduction

Wordlists feed Straight mode, Combination mode, and hybrid modes. A good list reflects how people actually choose passwords: common words, common passwords, names, and domain-specific terms. A bad list of random strings has poor coverage regardless of size.

This note explains how to build safe lists, how to maintain them, and how Hashcat consumes them. It does not provide or link to real credential lists. The hashcat-utils repository contains maintained utilities for sorting, splitting, and converting lists, which are preferable to ad-hoc scripts for large files.

## Building a safe lab wordlist

Create a list from invented words:

```bash
cat > lab-words.txt <<'EOF'
alpha
bravo
charlie
delta
lab-only-dummy-1
echo
foxtrot
EOF
```

Count lines and check for duplicates:

```bash
wc -l lab-words.txt
sort -u lab-words.txt | wc -l
```

If the two numbers differ, the list contains duplicates that waste work. Remove them while preserving order with a small Python script:

```python
seen = set()
with open("lab-words.txt", encoding="utf-8") as source, \
     open("lab-words-clean.txt", "w", encoding="utf-8") as target:
    for line in source:
        word = line.strip()
        if word and word not in seen:
            seen.add(word)
            target.write(word + "\n")
```

This uses only the standard library. It strips surrounding whitespace, skips empty lines, and keeps the first occurrence of each word.

## Inspecting for hidden characters

A wordlist that looks correct can still fail because of invisible characters. Windows line endings leave a carriage return at the end of each word, which becomes part of the candidate. Display hidden characters with:

```bash
cat -A lab-words.txt
```

A carriage return appears as `^M`. Convert the file with `dos2unix` if available. Encoding also matters: Hashcat expects UTF-8 for most inputs. Keep dummy lists to plain ASCII where possible so that encoding cannot be a source of confusion.

## How Hashcat consumes wordlists

In Straight mode, each line is a candidate. Multiple wordlists are processed as a queue; `Guess.Queue` in the status output shows which one is active. `-s` skips a number of lines and `-l` limits the number processed, which allows splitting a list across machines or a quick trial run.

Length sorting is applied by default in many versions, so shorter words are tried first. `--length-sort-disable` preserves the file order. `--wordlist-autohex-disable` stops the tool from interpreting `$HEX[...]` sequences, which matters only if your dummy list contains those characters.

In Combination mode two lists are joined. In hybrid modes a list supplies the word portion. Rules supplied with `-r` transform each word before derivation.

The list itself is streamed rather than fully loaded, so a large file does not need to fit in memory. The exception is when rules multiply the stream: a large rule set applied to a large list can create an enormous candidate count. Check with `--total-candidates`.

## Validating a list before a run

Use `--stdout` to inspect candidates:

```bash
hashcat -a 0 --stdout lab-words.txt | head -10
```

Confirm that the expected dummy password appears and that no candidate has an unexpected suffix or prefix. If rules are involved, include them in the validation command so that the full transformation is visible.

Estimate the workload:

```bash
hashcat -a 0 --total-candidates lab-words.txt
```

Record the count in the lab report. A result without the candidate count and the wordlist size cannot be reproduced.

## Maintaining multiple lists

A lab benefits from a small set of purpose-built lists: a general list of invented words, a list of fictional project names for targeted scenarios, and a list of known dummy passwords used across exercises. Keep them in a dedicated directory with a short README describing how each was created.

Never mix lists from unknown sources. Provenance matters both ethically and practically: a list of unknown origin may contain real credentials, which would violate the vault's rules.

Deduplicate and normalise when a list changes. A stale duplicate can cause an attack to spend time on the same candidate repeatedly.

## Utilities from hashcat-utils

The companion hashcat-utils repository provides tools for common list operations such as splitting, sorting, and converting. Using maintained utilities reduces the chance of a subtle bug in a hand-written script. If you write your own tool for the lab, use the standard library and test it on a tiny list first.

## Security analysis

Wordlists demonstrate the concentration of human password choices. A short list of common words recovers a surprising fraction of accounts because users pick the same passwords. Rules extend this to predictable modifications.

Defensively, screen new passwords against weak lists at creation time. The privacy-preserving range API lets a client check without sending the full password. Combine screening with length requirements, a memory-hard KDF, and multi-factor authentication.

## Troubleshooting

No candidates: check the path and confirm the file is not empty.

Candidates with trailing characters: inspect with `cat -A` and normalise line endings.

Duplicate work: deduplicate the list.

Immediate exhausted state: an empty list or a skip value beyond the file length.

Unexpected interpretation: disable autohex if the list legitimately contains `$HEX[...]` text.

## List quality and probability

The usefulness of a wordlist is determined by the probability distribution of its entries relative to the target population. A list of random strings has almost no coverage of human passwords. A short list of common choices has high coverage because human choices are concentrated. This is why a focused list of a few thousand entries often outperforms a much larger but poorly ordered one.

Ordering is as important as content. Attackers usually operate under a time budget, so the most likely candidates should come first. In a lab you control the ordering, so use it as a teaching variable: run the same list in its original order and then shuffled, and compare how many generated passwords are recovered in the first thousand candidates.

Domain relevance matters. A list built from a fictional company's project names is more effective against passwords chosen in that fictional scenario than a general list. This models how targeted attacks use public information about an organisation, without using real data.

## Building and maintaining lists safely

Create lists from invented words, system dictionaries, or fictional scenarios. Record the source and the date in a small README beside the list. Never import a list of unknown provenance; it may contain real credentials, and using it would violate the vault rules.

Normalise every new list. Remove duplicates with a standard-library script or a sort and unique pipeline. Strip whitespace and skip empty lines. Check line endings with `cat -A` and convert Windows files with `dos2unix`. Keep lists in plain ASCII where possible so encoding cannot be a source of error.

Maintenance means reviewing the list periodically and removing entries that are no longer relevant to the lab scenarios. A stale list with thousands of unused entries slows runs without improving coverage.

## How Hashcat reads lists

Hashcat streams a wordlist rather than loading it entirely. This is why a large file does not require matching memory. `-s` skips a number of lines and `-l` limits how many are processed, which supports both trial runs and splitting work across machines.

Multiple wordlists form a queue. `Guess.Queue` in the status output shows which list is active. Length sorting is applied by default in many versions; `--length-sort-disable` preserves file order.

Rules transform entries as they are read. Applied rules multiply the candidate count, so a large rule set applied to a large list can produce an enormous stream. Check with `--total-candidates` before committing to a long job.

## Validation and reporting

Confirm the line count, uniqueness, hidden characters, and ordering. Inspect candidates with `--stdout` and check the total with `--total-candidates`. Run a known-answer test with a generated hash whose password is in the list.

Record the list path, line count, source description, any rules, and the hash mode in the report. A reported result without the list and rules cannot be reproduced.

## Common misconceptions

A larger list is not automatically better; probability and ordering dominate.

Duplicate entries waste work and should be removed.

A list with Windows line endings will produce candidates ending in a carriage return, which usually fail to match.

Hashcat does not need the whole list in memory, so a large file is not itself a memory problem.

Using a list from an unknown source is not acceptable in this vault even if it is convenient.

## Advanced considerations

For a very large lab list, split it into segments with `-s` and `-l` and run named sessions. Record each range so that coverage can be verified. Use a lab-specific potfile path per segment so that results are attributed correctly.

Rules can be generated from observed dummy password patterns and applied to the list. This is a legitimate lab activity because the patterns come from passwords you invented. The combination of a focused list and a small rule set is usually more effective than a huge list.

## Status output for list-driven attacks

When a wordlist drives an attack, `Guess.Base` shows the file path and `Guess.Queue` shows which list is active. `Progress` reports tested candidates against the total number of words, multiplied by any rules. `Rejected` counts candidates the kernel could not process. `Recovered` shows the number of targets found.

A run that ends with Exhausted has processed the entire list and all rules. It means the password was not in the stream, not that the tool failed. A high rejected count deserves investigation because those candidates were never actually tested.

`--stdout` does not produce a status display in the same way, because no derivation occurs. It is purely a generator view.

## Security context

Wordlists are the practical expression of password predictability. Because human choices are concentrated, a small list achieves high coverage. This is why breached-password screening at registration is effective: it removes the choices that a short list would find first.

The complementary control is to make user-chosen passwords unnecessary. Password managers generate unique random strings, and passkeys remove shared secrets entirely. Use a memory-hard KDF so that even a good list becomes expensive, and multi-factor authentication so that a recovered candidate is not enough.

## Practical wordlist inventory for a lab

A well-run lab keeps a small inventory of its lists. For each list, record the filename, the number of lines, the source description, the creation date, and the scenarios it is intended for. A short README in the same directory is sufficient. This prevents a learner from reusing a list without knowing what it contains.

Before a run, check the line count against the recorded value. A mismatch means the file changed, which may affect reproducibility. After a run, record the list and its count with the result. Over time this inventory becomes a useful record of which candidate sets were tried.

Delete lists at the end of a project. They contain only dummy words in this vault, but stale files still cause confusion. Preserve only the report and, if needed, the exact generation command so that a list can be recreated.

## Interaction with rules and masks

A wordlist is rarely used alone in a serious exercise. Rules multiply it, and hybrid modes join it with a mask. The effective candidate set is therefore the product of list size, rule count, and mask keyspace. Keeping the list small makes these multipliers easier to reason about.

When rules are applied, use `--stdout` to see the transformed words before deriving anything. A rule that changes length can push candidates past the kernel limit, producing rejected entries. A rule that appends a character the list already ends with creates duplicates, which waste work.

## Final checklist

Record the list path, line count, source description, rules, and candidate total with every result. Validate with `--stdout` and a known-answer test. Normalise new lists and check hidden characters. Delete lists at the end of a project and keep only the generation command if you need to recreate them. A result without the list and its count is not reproducible.

## Closing perspective

A wordlist is an explicit statement of what an attacker thinks a user might choose. Building one from dummy words makes that statement visible and keeps the exercise honest. The defensive lesson is the mirror image: when choices are concentrated, a short list is enough. Passwords should therefore be generated randomly and stored uniquely, so that no short list can describe them. Use password managers and passkeys, screen weak choices, and keep the hashing slow and salted.

## Final reminder

A list is a hypothesis about human behaviour. In the lab it should be one you wrote yourself, so that you can explain every entry. That transparency is what makes the exercise educational rather than merely operational, and it keeps the vault free of real credential data.

## Last check

Compare the recorded line count with the file on disk and confirm that the report refers to the same list. A list edited after a run invalidates the candidate total, so any change requires a new run. Keep the original file until the report has been checked.

## Closing note on accuracy

A list that changed after a run invalidates the candidate total in the report. Preserve the exact file used and its line count. If you normalise or extend a list, treat the result as a new experiment with a new record. This discipline matters more for lists than for almost any other input, because a one-line change can alter every candidate.

## Final word

Record the list path and line count with every result. These two details are small, but without them a reported candidate total cannot be checked.

## Note on reuse

Reuse a list only when its recorded purpose still matches the new exercise. Otherwise build a fresh one; the extra minute is cheaper than explaining a mismatched candidate total later.

## Summary

Wordlists are plain text candidate files. Build them from dummy words, check for duplicates and hidden characters, validate with `--stdout`, and record the candidate count. Use maintained utilities for large-list operations and never use real credential data. The defensive lesson is that common choices are easy to guess, so screening and generated passwords matter.

## Related notes

- [[Dictionary-Attacks]]
- [[Straight-Mode]]
- [[Rules-Hashcat]]
- [[Custom-Character-Sets]]

## References

- [hashcat-utils repository](https://github.com/hashcat/hashcat-utils) — Hashcat Project, current. Accessed 2026-11-25.
- [Hashcat Wiki — dictionary attack](https://hashcat.net/wiki/doku.php?id=dictionary_attack) — Hashcat Project, current. Accessed 2026-11-25.
- [hashcat source, src/usage.c, v6.2.6](https://github.com/hashcat/hashcat/blob/v6.2.6/src/usage.c) — Hashcat Project, 2023. Accessed 2026-11-25.
- [Have I Been Pwned: Pwned Passwords API](https://haveibeenpwned.com/API/v3#PwnedPasswords) — T. Hunt, current. Accessed 2026-11-25.
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-25.
