---
title: John the Ripper Wordlist Mode
aliases:
  - JtR Wordlist Mode
  - Dictionary Attack in John
tags:
  - john-the-ripper
  - password-cracking
  - wordlist
type: command-reference
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# John the Ripper Wordlist Mode

> [!info]+ Key idea
>
> Wordlist mode tests each line of a text file as a candidate password, optionally after applying mangling rules. It is the most predictable John mode and the best starting point for a reproducible, explainable password audit.

## Introduction

Wordlist mode is the simplest of John the Ripper's strategies and, for most audits, the most useful. A wordlist is a plain text file with one candidate per line. John reads the file in order, applies any enabled rules, and tests the resulting strings against the loaded hashes. There is no randomness and no search strategy to tune, which makes the mode easy to document and easy to repeat.

Its strength lies in how people choose passwords. Real passwords are rarely random strings; they are words, names, dates, and familiar patterns with small modifications. A curated wordlist combined with rules captures that structure efficiently. Its limitation is equally clear: a password outside the wordlist and outside what the rules can produce will never be found in this mode.

> [!warning+] Authorized lab only
>
> Use only wordlists you built yourself or that are distributed for legitimate testing, and only against hashes you generated from dummy passwords in an isolated lab. Do not use leaked credential collections or real user data.

## Fundamentals

The idea of a dictionary attack predates modern computing. If people pick memorable words, a list of memorable words will recover many passwords. John's wordlist mode generalises this by accepting any list and by allowing each word to be transformed before testing. A transformation such as capitalising the first letter and appending a digit turns one source word into several likely candidates.

Wordlist mode differs from single crack mode in where the source words come from. Single crack uses information from the hash file itself, such as usernames and full names. Wordlist mode uses an external file. This makes wordlist mode reproducible across different hash sets and suitable for measuring a policy against a standard set of guesses.

It also differs from incremental mode. Incremental mode walks a character space in a frequency-guided order and has no fixed end. Wordlist mode has a definite end: when the file is exhausted, the run finishes. That property matters for reporting, because a completed wordlist run supports a precise statement about which candidates were tested.

## How John processes a wordlist

The processing loop has five stages. Understanding them explains the effect of each command line option.

1. The input file is opened and lines are read sequentially. John does not sort the file, because preserving the reader's order lets likely candidates be tried first.
2. Duplicate lines are not removed automatically. The documentation notes that wordlists should not contain duplicates, because sorting or deduplicating would consume resources and would change the intended order.
3. Each line is passed to the rules engine if `--rules` was supplied. One source word can produce many candidates.
4. Each candidate is checked against format constraints such as maximum length and minimum length. Reject flags in rules can discard candidates early.
5. Surviving candidates are passed to the format layer, combined with each salt, hashed, and compared with stored digests.

The order of steps matters for performance. Rules are applied before hashing, so an expensive rule set is cheap when the hash format is slow. For a fast hash, rule expansion can dominate, and a smaller rule set may be faster overall even though it tries fewer candidates.

Character encoding is another consideration. If John was built with encoding support, character classes in rules recognise national characters appropriate to the configured codepage. Without it, a UTF-8 word is treated as a sequence of bytes, and position-based rules count bytes rather than characters. Lab wordlists should use plain ASCII unless the exercise specifically tests Unicode handling.

## Command syntax and options

The basic command takes a wordlist and a hash file.

```bash
john --wordlist=lab-words.txt lab-hashes.txt
```

The `--wordlist` option names the file of candidates. The positional argument names the generated hash file. No privileges are required beyond read access to both files. On success, John prints recovered passwords to the terminal as they are found and writes them to the pot file. If the hash file was not understood, the status display reports zero loaded hashes.

To enable mangling rules, add `--rules`.

```bash
john --wordlist=lab-words.txt --rules lab-hashes.txt
```

The `--rules` option tells John to apply the rule set in the `[List.Rules:Wordlist]` section of the configuration file. Without it, only literal lines from the wordlist are tested. With it, each line is transformed according to every rule in the set, so the number of candidates is the number of lines multiplied by the number of rules after preprocessor expansion. The practical effect is usually a large increase in both coverage and runtime.

To read candidates from standard input, use `--stdin`.

```bash
cat lab-words.txt | john --stdin lab-hashes.txt
```

This variant is useful when a wordlist is generated by a pipeline rather than stored in a file. It behaves like wordlist mode but cannot be combined with some options that require seeking in the file. In practice, writing candidates to a temporary file is simpler and more reproducible for lab work.

To inspect candidates without hashing them, use `--stdout`.

```bash
john --wordlist=lab-words.txt --rules --stdout
```

The `--stdout` option prints generated candidates and performs no cracking, so no hash file may be supplied. An optional length argument limits the output length. This is the safest way to verify that a rule set produces the intended candidates before committing to a long run.

Preparing a wordlist is itself a common task.

```bash
tr A-Z a-z < source-words.txt | sort -u > lab-words.txt
```

The `tr` command folds uppercase letters to lowercase, the pipe passes the result to `sort`, and `-u` removes duplicate lines. The documentation specifically recommends this form for use with the default wordlist rule set, because an alphabetically sorted list lets John run a little faster on some hash types when consecutive candidates differ by only a few characters. Do not truncate long entries for DES crypt; rules may need the trailing characters even though the hash only uses the first eight.

## Practical lab exercise

This exercise uses a generated SHA-crypt hash and a small wordlist built by the reader. It is deliberately small enough to finish quickly and to verify by inspection.

```bash
mkdir -p ~/jtr-lab/wordlist
cd ~/jtr-lab/wordlist
openssl passwd -6 -salt LabWord1 'Captain123!' > lab-hash.txt
printf '%s\n' 'captain' 'garden' 'labonly' > source-words.txt
tr A-Z a-z < source-words.txt | sort -u > lab-words.txt
```

The first two lines create an isolated working directory and generate one hash from a dummy password. The third line writes three source words, one per line. The fourth line normalises case and removes duplicates. The generated password is not a real secret and exists only in this lab.

Now test literal words first.

```bash
john --wordlist=lab-words.txt lab-hash.txt
```

This run cannot succeed, because none of the three words equals the dummy password. It demonstrates a negative result and confirms that the hash file loaded correctly.

Next add a rule set that capitalises the word and appends a digit.

```bash
john --wordlist=lab-words.txt --rules --stdout | head -20
```

This prints the first twenty transformed candidates without touching the hash. Inspect the output and confirm that a variant resembling the dummy password is present. The `head` command limits output so the terminal remains readable.

Then run the real attack.

```bash
john --wordlist=lab-words.txt --rules lab-hash.txt
john --show lab-hash.txt
```

The first command applies the full default rule set. The second reports the recovered password from the pot file. Because the dummy password follows a common pattern, it should be recovered quickly. If it is not, inspect the candidate stream with `--stdout` and check that the hash file uses the format you expect.

Finish by removing the generated material, including the relevant pot file entries as described in [[Pot-Files]].

## Flow diagram

```mermaid
flowchart TD
    A["Source word file"] --> B["Read one line"]
    B --> C{"Rules enabled?"}
    C -->|"No"| E["Candidate word"]
    C -->|"Yes"| D["Apply each rule"]
    D --> E
    E --> F{"Within length limits?"}
    F -->|"No"| B
    F -->|"Yes"| G["Hash with salt"]
    G --> H{"Match?"}
    H -->|"Yes"| I["Pot file"]
    H -->|"No"| B
    I --> J["Continue or finish"]
```

The loop shows why wordlist mode always terminates: each pass consumes one line or one transformed candidate. The only path that ends the run early is a successful match that exhausts the remaining hashes, but John generally continues to the end of the candidate stream unless told otherwise.

## Security analysis

From an attacker's perspective, wordlist mode has a low prerequisite: it needs a copy of the hash file and a plausible list of guesses. Its impact is proportional to password weakness. It produces no network traffic against the target account, so an online detection system will not see it. The real detection opportunity is at the point where hashes are obtained, such as unauthorised access to a shadow file, a database backup, or a credential store.

From a defender's perspective, the controls are layered. Prevent weak passwords at creation with a proactive policy checker. Store them with a slow, salted, memory-hard function. Add multi-factor authentication. Monitor access to hash stores and investigate large reads or copies. After an incident, assume any password recovered from a stolen hash set is compromised elsewhere and force resets.

The ATT&CK technique T1110.002, Password Cracking, describes this activity. Mapping a lab exercise to that technique helps connect the tool behaviour to detection engineering. Reference material on brute force techniques is available in `Exploitation-Tools/` and in the identity domain of this vault.

## Advanced usage

Wordlist construction is more important than most other tuning. A small, high-quality list ordered by likelihood outperforms a huge unordered dump. Useful sources for a lab include system dictionary words, intentionally created exercise terms, and the output of a local generator that follows a defined pattern. Keep the list under version control so an audit can be repeated exactly.

Rules can be tested and counted with `--stdout` before a run. Counting the candidate stream reveals whether the rule set is too large for the available time. Combining wordlist mode with a session name allows a long run to be paused and resumed, which is essential when testing slow formats.

Automation should wrap the whole process: create the wordlist, force the format, run a named session, export results, and clean up. A Bash script can enforce that every path stays inside the lab directory, which prevents accidental use of real files. Because John is a local process, an automation script can run entirely offline.

## Comparison with the other guessing modes

Choosing the right mode is a decision about where guesses come from. Wordlist mode imports guesses from outside the hash file. Single crack mode derives them from the accounts themselves. Incremental mode enumerates a character space. Mask mode enumerates a pattern. Each has a role in a structured audit.

Wordlist mode is preferred when the policy question is about common passwords, because a standard list applied consistently produces comparable results. It is also preferred when the audit must be reproducible by another person, since the list and rules can be archived. Single crack mode is faster and should usually run first, but it depends on account metadata that may not be available in a converted file. Incremental mode answers a different question, namely how long a determined exhaustive attacker would need; it is slower and harder to report precisely. Mask mode answers a structural question about password composition rules.

A typical audit runs single crack first, then wordlist with rules, and only then uses mask or incremental mode if time remains. The wordlist stage is where most recovered passwords are usually found in a lab, because the generated passwords are intentionally chosen to reflect common human patterns.

## Terminology worth fixing

A source word is one line from the input file before any transformation. A candidate is the string actually tested after rules have run. A rule set is the ordered collection of transformations in a configuration section. The number of candidates is therefore the product of source words and rules after preprocessor expansion, minus any words rejected by length checks or reject flags. Confusing source words with candidates leads to incorrect time estimates and misleading reports.

The wordlist itself should be described in the report by its source, size, ordering, and any normalisation applied. Saying that a rule set was used is not enough; the specific configuration file and section should be named so the run can be repeated. This is a small discipline that makes the difference between an anecdote and evidence.

## Common errors

A loaded count of zero means the hash file format is wrong or a forced format does not match. Check the input with `head` and confirm the format name with `john --list=formats`.

No candidates produced means the wordlist is empty, the path is wrong, or a rule rejected every word. Run `--stdout` to see the candidate stream.

Unexpectedly slow progress usually means many salts or an expensive format, not a broken wordlist. Compare with `john --test` for the format.

A recovered password that does not match the expected dummy value indicates that the hash file was not the one generated for the exercise. Stop and verify the working directory.

## Building effective lab wordlists with Python

A wordlist for an exercise should be generated, not copied from an unknown source. Python's standard library is enough to create a controlled list that reflects a defined policy question. The example below writes a small list combining exercise vocabulary with structured variants; it is educational and produces only dummy data.

```python
from pathlib import Path

roots = ["captain", "garden", "labonly", "winter"]
suffixes = ["", "1", "123", "!"]
lines = []
for root in roots:
    for suffix in suffixes:
        lines.append(root + suffix)
        lines.append(root.capitalize() + suffix)
Path("lab-words.txt").write_text("\n".join(lines) + "\n", encoding="utf-8")
```

The nested loops generate each root word with each suffix in both lowercase and capitalised form. `Path.write_text` writes the result one candidate per line. Running the script produces a deterministic file that can be committed to a lab repository and reused. Because the words are invented for the exercise, no real credential is involved.

This generator is intentionally simple. A more realistic exercise would read a system dictionary, but any external source must be checked for licensing and for accidental inclusion of real credentials. Avoid sources built from leaked password databases; they are both ethically problematic and legally risky. The purpose of a lab is to learn the mechanism, not to harvest real secrets.

Before using the generated list, inspect it with `head` and count it with `wc -l`. Then preview the effect of rules with `john --stdout` as described earlier. These three checks catch most wordlist mistakes before an expensive run begins.

## Summary

Wordlist mode converts a text file into a controlled, repeatable guessing run. Its value comes from careful list construction and rule selection, and its limits are defined by what the list and rules can express. Always verify candidates with `--stdout`, keep the exercise inside an authorized lab, and pair the result with concrete password policy remediation.

## References

- [John the Ripper cracking modes](https://www.openwall.com/john/doc/MODES.shtml) - Openwall, current. Accessed 2026-11-25.
- [John the Ripper command line options](https://www.openwall.com/john/doc/OPTIONS.shtml) - Openwall, current. Accessed 2026-11-25.
- [John the Ripper wordlist rules syntax](https://www.openwall.com/john/doc/RULES.shtml) - Openwall, current. Accessed 2026-11-25.
- [Openwall wordlists collection](https://www.openwall.com/wordlists/) - Openwall, current. Accessed 2026-11-25.
- [MITRE ATT&CK, T1110.002 Password Cracking](https://attack.mitre.org/techniques/T1110/002/) - MITRE, current. Accessed 2026-11-25.
- [NIST SP 800-63B, Digital Identity Guidelines](https://pages.nist.gov/800-63-3/sp800-63b.html) - NIST, current. Accessed 2026-11-25.
