---
title: John the Ripper Word Mangling Rules
aliases:
  - JtR Rules
  - Wordlist Rules
tags:
  - john-the-ripper
  - password-cracking
  - rules
type: command-reference
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# John the Ripper Word Mangling Rules

> [!info]+ Key idea
>
> Rules are a compact transformation language that turns one source word into many candidate passwords. They are the main reason a small wordlist can be effective, and their syntax is shared across John's wordlist and single crack modes.

## Introduction

A wordlist alone tests only what is written in the file. People rarely choose passwords that are exactly dictionary words; they capitalise them, append digits, substitute symbols, and combine them with other words. Word mangling rules encode those habits as small programs that John applies to each source word. One line in a rule file can produce dozens or hundreds of candidates.

John's rule syntax is deliberately terse. A rule is a sequence of single-character commands with optional arguments, placed on one line. A preprocessor can expand one line into many rules by supplying a character list in square brackets. This compactness is powerful but dense, so this note introduces the language in layers and validates every example with `--stdout` before it is used against a hash.

> [!warning+] Authorized lab only
>
> All examples operate on generated wordlists and hashes in an isolated lab. Do not use rules against real accounts or third-party systems.

## Fundamentals and history

Rule-based mangling descends from older crackers such as Crack 5.0a, and the John documentation notes that many commands are compatible with it. The basic idea is simple: a password like `Summer2026!` can be generated from the word `summer` by capitalising the first character, appending a year, and appending a symbol. Instead of listing every such password, a rule describes the transformation.

Rules are applied before hashing. That ordering is important for performance. For a slow hash, a large rule set is almost free because the cryptographic work dominates. For a fast hash, the rules engine itself can become the bottleneck, and a shorter rule set may complete sooner even though it tries fewer candidates.

Rules are used in two places. Wordlist mode applies rules from the `[List.Rules:Wordlist]` section when `--rules` is supplied. Single crack mode always applies rules from `[List.Rules:Single]`, which has extra commands for word pairs. The same engine runs both, but the available commands differ.

## Anatomy of a rule

A rule line has two optional parts: reject flags at the beginning and one or more commands after them. Commands are executed left to right on the current word. A reject flag can discard the word or the rule before any command runs, which avoids wasted work.

The table below summarises the most important reject flags, drawn from the official syntax document.

| Flag | Meaning |
|---|---|
| `-` with no letter | No-op, do not reject |
| `-c` | Reject unless the hash type is case sensitive |
| `-8` | Reject unless the hash type uses eight-bit characters |
| `-s` | Reject unless some hashes were split at loading |
| `-p` | Reject unless word pair commands are allowed |
| `-R` | Reject unless stacked rules will be applied later |
| `-S` | Reject if stacked rules will be applied later |
| `->N` | Reject unless length N or longer is supported |
| `-<N` | Reject unless length N or shorter is supported |

The length flags are useful when a hash type has a short maximum length. A rule that appends several digits would be pointless for traditional DES crypt, which only uses eight characters, and the flag prevents the work.

## Numeric constants and variables

Rule commands take numeric arguments such as positions and lengths. The syntax defines constants `0` through `9` for their face values and `A` through `Z` for values ten through thirty-five. Several symbols have special meanings.

- `#` is the minimum password length for the current format.
- `@` is one less than the minimum length.
- `$` is one more than the minimum length.
- `*` is the maximum length.
- `-` is one less than the maximum length.
- `+` is one more than the maximum length.
- `a` through `k` are user-defined variables set with the `v` command.
- `l` is the current word length, updated when `v` runs.
- `m` is the last character position of the initial or memorised word.
- `p` is the position found by the most recent search command.
- `z` represents a position beyond the end of the word, used for appending.

Positions start at zero, so the last character of a five-character word is at position four. This detail matters when writing insertion or extraction rules, and it is a common source of off-by-one mistakes.

## Character classes

Rules use question-mark notation for character classes. The official list includes the following classes.

- `?l` lowercase letters, `?u` uppercase letters, `?d` digits.
- `?a` letters, `?x` letters and digits.
- `?s` symbols, `?p` punctuation, `?w` whitespace.
- `?v` vowels, `?c` consonants.
- `?b` characters with the eighth bit set, `?o` control characters.
- `?y` valid characters, `?z` all characters.
- `??` matches a literal question mark.
- `?N` where N is a digit refers to a user-defined class in the `[UserClasses]` section.

Uppercasing a class name gives its complement. For example, `?D` matches everything that is not a digit. This is useful for reject rules such as requiring that a word contain no digits.

If John was built with encoding support, classes also recognise national characters for the configured codepage. Without it, positions count bytes rather than characters for UTF-8 input. Lab rules should use ASCII unless Unicode behaviour is the specific topic under study.

## Simple and string commands

The most frequently used commands are short.

- `:` does nothing, which is useful as a placeholder when a line must begin with a command rather than a preprocessor list.
- `l` converts to lowercase, `u` converts to uppercase.
- `c` capitalises the first character and lowercases the rest.
- `C` lowercases the first character and uppercases the rest.
- `t` toggles the case of every character.
- `TN` toggles the case of the character at position N.
- `WN` toggles the shift state of the character at position N, so a digit can become a symbol.
- `r` reverses the word, `d` duplicates it, `f` reflects it.
- `{` rotates the word left, `}` rotates it right.
- `$X` appends character X, `^X` prefixes character X.
- `AN"STR"` inserts the string STR at position N, using `z` to append and `0` to prefix.

Arbitrary characters can be written with the C-style escape `\xhh`, where hh is a hexadecimal byte. This matters for control characters and for non-ASCII bytes, though ordinary lab rules rarely need it.

A concrete example helps. The rule `c$1$!` applied to the source word `summer` capitalises it and appends the digit one and an exclamation mark, producing `Summer1!`. Writing the same rule with a preprocessor list, `c$[0-9]$!` produces ten rules, one for each appended digit.

## Length, grammar, and deletion commands

Length commands reject or truncate words based on size.

- `<N` rejects words shorter than N.
- `>N` rejects words not longer than N.
- `_N` rejects words whose length is not N.
- `'N` truncates the word at length N.
- `aN` rejects early if adding N characters would exceed the maximum length.
- `bN` rejects early if removing N characters would fall below the minimum length.

Grammar commands add common English endings. `p` pluralises, `P` produces a past tense form, and `I` produces an ing form; all three operate on lowercase words. These are convenient for generating variants of ordinary vocabulary.

Insertion and deletion commands operate on positions. `[` deletes the first character, `]` deletes the last, `DN` deletes the character at position N, `xNM` extracts a substring, `iNX` inserts a character, and `oNX` overstrikes a character. Square brackets are special to the preprocessor, so a literal bracket command must be escaped as `\[` or `\]` when it could be confused with a character list.

Character set conversion commands provide keyboard and case transformations. `S` shifts case, `V` lowercases vowels and uppercases consonants, and `R` and `L` shift characters right or left on the keyboard. These model common human substitution habits.

## Memory, search, and class commands

John's rule language includes a small memory. `M` memorises the current word, `Q` rejects the word unless it differs from the memorised value, and `XNMI` extracts a substring from memory and inserts it into the current word. The `Q` command is useful for avoiding duplicates when two similar rules would otherwise produce the same candidate.

Search commands test the presence of characters. `!X` rejects a word containing X, `/X` rejects a word that does not contain X, `=NX` tests the character at position N, `(X` and `)X` test the first and last characters, and `%NX` requires at least N instances of X. Each has a class variant using a question-mark class, such as `!?C` or `/?d`.

The `sXY` command replaces all occurrences of character X with Y, and `s?CY` replaces all characters in class C with Y. The `@X` and `@?C` commands purge characters. These are the classic leetspeak transformations: replacing `a` with `4`, or `o` with `0`, can be expressed compactly.

The `U` command rejects words that are not valid UTF-8, and `eC` applies title case using C as a separator character. These are more advanced and are mainly useful with encoding-aware builds.

## Single crack word pair commands

Single crack mode adds three commands for handling word pairs from full names. `1` applies subsequent commands to the first word, `2` applies them to the second word, and `+` inserts the concatenation. A rule using these commands only processes word pairs and rejects single words.

For example, `1l2u+r` lowercases the first word, uppercases the second, concatenates them, and reverses the result. This turns `John Smith` into a structured family of candidates. A `+` is assumed at the end of such a rule unless it is written explicitly. These commands are only valid in the single crack rule section.

## The preprocessor

The preprocessor expands one source line into many rules. A character list in square brackets supplies alternatives. For example, `l$[0-9]` expands into ten rules that lowercase the word and append each digit. `l$[0-9]$[0-9]` expands into one hundred rules. John expands lists at startup for syntax checking and again while cracking, but does not keep every expanded rule in memory, which keeps configuration small.

Preprocessor commands are processed right to left while character lists are processed left to right. This produces natural numeric ordering in common cases. Arbitrary combinations of lists and ranges are valid, and John avoids producing duplicate rules when ranges overlap.

Back-references are written `\1` through `\9`, with `\0` referring to the immediately preceding range. They substitute the same character chosen for an earlier range, which is useful for patterns such as repeated digits. The `\p` prefix processes a range in parallel with another, and `\r` allows repeated characters. The `\xhh` escape also works inside the preprocessor.

Special characters such as `[`, `-`, and `\` must be escaped when they are intended literally. A line that begins with a character list must start with the no-op command `:` or it will be parsed as a new configuration section.

Sections can include other sections with a period directive. A line such as `.include [list.rules:basics]` replaces itself with the rules from the named section, which lets a lab maintain modular rule files.

Jumbo builds also understand additional commands from hashcat rule files through the RULES-hashcat documentation. This means a rule set developed for one tool can often be reused, though the command sets are not identical.

## Commands and validation

Rules are enabled in wordlist mode with `--rules`.

```bash
john --wordlist=lab-words.txt --rules lab-hashes.txt
```

The option reads rules from `[List.Rules:Wordlist]`. Without it, only literal words are tested.

To inspect the candidates a rule set produces, use `--stdout`.

```bash
john --wordlist=lab-words.txt --rules --stdout | head -40
```

This prints candidates without hashing and requires no hash file. It is the primary validation tool for rule authoring, and it should be run before every substantial rule change.

To count the candidate stream without displaying it, pipe to `wc -l`.

```bash
john --wordlist=lab-words.txt --rules --stdout | wc -l
```

The result is the number of candidates after rule expansion and rejection. Comparing this number with the expected size of the wordlist confirms that rules are actually being applied.

## Practical lab exercise

The exercise writes a custom rule section into a local configuration file and tests it against a generated hash. It uses a combined word and a small transformation set.

```bash
mkdir -p ~/jtr-lab/rules
cd ~/jtr-lab/rules
cp "$(dirname "$(command -v john)")/../etc/john.conf" john.local.conf 2>/dev/null || true
```

Locating the packaged configuration varies by installation, so the copy step is deliberately tolerant. Inspect the result and confirm the file exists before editing. If the path is wrong, use the configuration file reported by `john --list=build-info`.

Append a small rule section to the local file.

```ini
[List.Rules:LabRules]
c
c$[0-9]
c$[0-9]$!
lMrQ
```

The first rule capitalises the word. The second capitalises and appends one digit. The third capitalises, appends a digit and an exclamation mark. The fourth lowercases the word and uses the memory query command to avoid duplicates when a later rule repeats a transformation.

Now preview and run.

```bash
printf '%s\n' 'summer' 'garden' > lab-words.txt
john --config=john.local.conf --wordlist=lab-words.txt --rules --stdout | head -30
openssl passwd -6 -salt RuleLab1 'Summer7!' > lab-hash.txt
john --config=john.local.conf --wordlist=lab-words.txt --rules lab-hash.txt
john --show lab-hash.txt
```

The preview shows transformed candidates before any hashing. The generated password is `Summer7!`, which the third rule produces from `summer`. The final command reports the recovery. If the password is not recovered, check that the rule section is spelled correctly and that `--config` points to the edited file.

Clean up generated files and pot entries at the end of the exercise.

## Flow diagram

```mermaid
flowchart TD
    A["Source word"] --> B{"Reject flag matches?"}
    B -->|"Yes"| C["Discard word"]
    B -->|"No"| D["Run first command"]
    D --> E["Run next command"]
    E --> F{"More commands?"}
    F -->|"Yes"| E
    F -->|"No"| G{"Length OK?"}
    G -->|"No"| C
    G -->|"Yes"| H["Candidate to format layer"]
```

The diagram shows that rejection can happen at two points: before commands through flags, and after commands through length checks. This ordering avoids expensive work on words that cannot be used.

## Security analysis

Rules themselves are not an attack; they are a way of expressing guesses. Their offensive value is in encoding human password habits efficiently. A well-chosen rule set can recover passwords that a much larger raw wordlist would miss, at a fraction of the storage and time.

Detection of rule-driven cracking is identical to detection of wordlist cracking. Because the process is offline, there is no traffic to the target service. Defenders should monitor access to credential stores, process creation for cracking tools, and sustained CPU use on endpoints. Correlating these signals with legitimate administrative activity reduces false positives.

Remediation targets the habits that rules exploit. Block passwords containing common dictionary words with simple appendages, enforce minimum length, reject passwords similar to the username, and use a slow salted hash. A proactive password checker at creation time is more effective than any detection after the fact. Multi-factor authentication limits the damage if a password is recovered.

## Advanced usage

Rule sets can be tuned to a specific policy question. If the lab population uses a known pattern, such as a word followed by a two-digit year, a single preprocessor line can express it compactly. Counting candidates with `--stdout | wc -l` before and after a change quantifies the cost.

Rule ordering matters for reporting. John applies rules in the order listed, so placing high-yield rules first improves early results. However, the default rule sets are already ordered by experience, and a lab reader should avoid assuming that a custom order is better without measurement.

Stacked rules and the `-R` and `-S` reject flags appear in advanced workflows where one rule set feeds another. They are rarely needed in introductory labs. The official RULES document is the authority for these cases, and any use should be validated with `--stdout`.

Automation should archive the configuration file alongside the wordlist and hash file. Without the exact rule set, a result cannot be reproduced. A simple practice is to record a checksum of the configuration in the audit report.

## Common errors

No candidates appear when `--rules` is used if the configuration section is empty or misspelled. Check the section name and confirm that `--config` points to the intended file.

An unexpected number of candidates usually comes from preprocessor expansion. Count the stream and inspect a sample before running against hashes.

A syntax error at startup indicates an invalid rule character or an unescaped special character. The error message identifies the line; correct it and re-run `--stdout`.

Rules that produce out-of-range lengths are silently rejected by length commands. Use the `--stdout` output to confirm that the intended candidates actually appear.

## Summary

Rules are the mechanism that turns a small wordlist into a broad, structured guess set. Their syntax is dense but regular, and every rule should be validated with `--stdout` before use. Keep them in version-controlled configuration, keep the exercise in an authorized lab, and connect the results to password policy improvements.

## References

- [John the Ripper wordlist rules syntax](https://www.openwall.com/john/doc/RULES.shtml) - Openwall, current. Accessed 2026-11-25.
- [John the Ripper command line options](https://www.openwall.com/john/doc/OPTIONS.shtml) - Openwall, current. Accessed 2026-11-25.
- [John the Ripper cracking modes](https://www.openwall.com/john/doc/MODES.shtml) - Openwall, current. Accessed 2026-11-25.
- [openwall/john source repository, rules documentation](https://github.com/openwall/john) - Openwall, current. Accessed 2026-11-25.
- [NIST SP 800-63B, Digital Identity Guidelines](https://pages.nist.gov/800-63-3/sp800-63b.html) - NIST, current. Accessed 2026-11-25.
- [MITRE ATT&CK, T1110.002 Password Cracking](https://attack.mitre.org/techniques/T1110/002/) - MITRE, current. Accessed 2026-11-25.
