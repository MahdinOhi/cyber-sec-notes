---
title: John the Ripper Incremental Mode
aliases:
  - JtR Incremental Mode
  - Brute Force in John
tags:
  - john-the-ripper
  - password-cracking
  - incremental
  - brute-force
type: command-reference
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# John the Ripper Incremental Mode

> [!info]+ Key idea
>
> Incremental mode performs a frequency-guided exhaustive search over a character set. It is the most powerful John mode and normally the last one used, because it can answer how long a determined attacker would need rather than whether a common password was chosen.

## Introduction

Incremental mode is the closest thing John the Ripper has to a full brute-force engine. It can try every combination of characters up to a configured length, but it does so in an intelligent order. Instead of walking alphabetically, it uses statistics about which characters tend to follow which other characters, separately for each position and password length. The goal is to recover as many passwords as possible within a limited time.

The official documentation describes this mode as the most powerful and notes that a run will normally be interrupted rather than allowed to finish, because the number of combinations is enormous. That property makes it different from wordlist mode, which has a definite end. It also makes reporting more nuanced: an incremental result is a statement about a prefix of a keyspace, not about a complete search.

> [!warning+] Authorized lab only
>
> Use incremental mode only on hashes generated for the exercise. Keep lengths and character sets small so the run finishes in a controlled time, and never point it at systems or data outside the lab.

## Fundamentals and history

Brute force is the oldest idea in password recovery. If a password is drawn from a finite alphabet and has a finite length, then every possible string can eventually be tested. The difficulty is that the search space grows exponentially. A ten-character password over ninety-five printable characters has roughly ninety-five to the tenth power of possibilities, which is far beyond ordinary hardware.

Early brute-force tools walked the space in a fixed order, wasting effort on implausible strings. John's incremental mode introduced a statistical ordering. It stores frequency data in charset files, often called `.chr` files, which record how often each character appears and which triplets of characters occur in recovered passwords. The generator uses those statistics to try likely patterns first.

The data comes from John's own pot file. As passwords are recovered in earlier runs, `--make-charset` can derive a fresh charset from them, improving the ordering for the same population. This creates a feedback loop that is legitimate inside a lab: more recoveries produce better statistics, which produce faster later recoveries. It is also a reason to keep lab pot files organized by exercise.

## Technical internals

Incremental mode is configured by sections named `[Incremental:MODE]` in `john.conf`. Each section specifies the charset file to use and the minimum and maximum password lengths. John reads the section named on the command line and drives the generator accordingly.

The textbook build ships predefined modes. The official documentation lists the following names.

| Mode name | Character set |
|---|---|
| ASCII | All ninety-five printable characters |
| LM_ASCII | Tailored to the seven-character halves of LM hashes |
| Alnum | Sixty-two letters and digits |
| Alpha | Fifty-two letters |
| LowerNum | Lowercase letters plus digits, thirty-six total |
| UpperNum | Uppercase letters plus digits, thirty-six total |
| LowerSpace | Lowercase letters plus space, twenty-seven total |
| Lower | Lowercase letters only |
| Upper | Uppercase letters only |
| Digits | Digits only |

The supplied charset files cover lengths up to thirteen for most modes, with exceptions noted in the documentation: LM_ASCII assumes truncation at seven characters per half, and Digits supports lengths up to twenty. Not every `.chr` file is bundled with every build, so confirm availability locally before relying on a mode.

The generator uses trigraph frequencies, separately for each character position and each length. A trigraph is a sequence of three characters. By knowing that certain sequences are common at certain positions, the generator can prioritise strings such as those ending in common digits or beginning with common letters. This is why incremental mode often recovers short, human-chosen passwords much earlier than a naive alphabetical walk would.

Markov mode is a related Jumbo feature that models transitions between characters with adjustable order and threshold. It is separate from incremental mode but serves the same goal of ordering a brute-force space by likelihood. Readers who want to explore statistical candidate generation further should consult the Jumbo documentation and the mask mode note.

## Configuration snippet

A custom incremental definition is plain text in the configuration file. The example below defines a lab-only mode over digits with a short length range.

```ini
[Incremental:LabDigits]
File = Digits.chr
MinLen = 1
MaxLen = 5
```

`File` names the charset data file, `MinLen` is the shortest candidate length, and `MaxLen` is the longest. Keeping `MaxLen` small is essential in a lab so the run terminates. The exact list of supported keys and the location of the charset files are build-dependent; inspect the installed `john.conf` for authoritative examples.

A charset can be regenerated from recovered lab passwords.

```bash
john --make-charset=lab-charset.chr lab-hashes.txt
```

The `--make-charset` option builds a new charset from entries in the pot file that correspond to the supplied password files. It can be restricted by `--format` or by an external filter. Because it consumes recovered passwords, it must only be used with generated lab data.

## Commands and options

To run a predefined incremental mode, name it after the option.

```bash
john --incremental=Digits lab-hashes.txt
```

The `--incremental` option enables the mode. If no mode name is given, John uses a default, described in the documentation as ASCII for most hash types and LM_ASCII for LM hashes. Naming the mode explicitly is clearer and prevents a surprising default.

To run a custom definition, use its section name.

```bash
john --incremental=LabDigits lab-hashes.txt
```

The name matches the text inside the square brackets in the configuration file. If John reports that the mode is unknown, the section is missing or the configuration file being read is not the one that was edited.

To generate candidates without hashing them, add `--stdout`.

```bash
john --incremental=LabDigits --stdout | head -30
```

This prints the first candidates in frequency order and stops after thirty lines. It is the safest way to confirm that a custom mode and charset are producing sensible output before starting a real run.

To limit the length range from the command line, use the length options available in Jumbo builds.

```bash
john --incremental=LabDigits --min-len=3 --max-len=4 lab-hashes.txt
```

These options override the configuration section for a single run. Confirm that the installed build supports them with `john --help`, because syntax differs between older core releases and current Jumbo builds.

## Practical lab exercise

The exercise tests a short numeric dummy password so that the search completes quickly and can be verified by hand.

```bash
mkdir -p ~/jtr-lab/incremental
cd ~/jtr-lab/incremental
openssl passwd -6 -salt IncLab1 '7391' > lab-hash.txt
john --incremental=Digits --max-len=4 lab-hash.txt
john --show lab-hash.txt
```

The first lines create an isolated directory and generate a hash from a four-digit dummy password. The incremental run walks digit strings in the charset order until it reaches the correct value. The final command reports the recovery from the pot file. If the build does not include the Digits charset file, prepare a custom mode using locally generated statistics or use a small mask instead, as described in [[Mask-Mode-John]].

To measure the difference between ordered and naive searching, preview the candidate stream.

```bash
john --incremental=Digits --max-len=4 --stdout | head -40
```

Inspect the order and note that it is not simply 0000, 0001, 0002. The frequency data biases the sequence toward more plausible strings.

For a second experiment, generate a hash from a longer random-looking dummy password and run the same mode with a larger maximum length. The run will not finish in a reasonable time, which is the intended lesson: incremental mode demonstrates why random passwords are strong.

Clean up the generated files and the associated pot entries afterwards.

## Flow diagram

```mermaid
flowchart TD
    A["Incremental section"] --> B["Charset file"]
    B --> C["Length limits"]
    C --> D["Frequency ordered generator"]
    D --> E["Candidate password"]
    E --> F["Format layer with salt"]
    F --> G{"Match?"}
    G -->|"Yes"| H["Pot file"]
    G -->|"No"| D
    H --> I["Update statistics later"]
    I --> B
```

The loop back from success to the charset illustrates the feedback path: recovered lab passwords can improve the charset for later runs.

## Cost model and length limits

The size of the search space for a fixed length L over an alphabet of size A is A to the power of L. For the Digits mode with A equal to ten and L equal to four, that is ten thousand candidates, which is trivial. For the LowerNum mode with A equal to thirty-six and L equal to eight, the space is more than two trillion candidates, which is not trivial. For ASCII at length ten, the space is beyond practical reach.

Cumulative space adds all lengths from the minimum to the maximum. A mode with MinLen one and MaxLen eight tests roughly A to the ninth power candidates in total, so the longest length dominates. This is why raising a password length requirement by a single character can increase the work by an order of magnitude. It is the quantitative basis for length-focused password policy.

Charset ordering does not reduce the total space; it reorders it. That distinction is important when reporting results. A recovered password found early means the password was plausible under the statistics, not that the search was complete.

## Security analysis

The prerequisite for incremental mode is a hash file, and the attack is entirely offline. Its impact is bounded by the configured length and character set. Detection is the same as for other offline modes: watch for access to credential stores, long-running CPU intensive processes, and large candidate streams. Because incremental mode can run indefinitely, sustained CPU use over hours is a characteristic signal.

Remediation follows directly from the cost model. Require long passwords, ideally passphrases, so the longest configured length is beyond the attacker's time budget. Use a memory-hard hashing function so each candidate is expensive. Add multi-factor authentication so a recovered password alone is not enough. Monitor and restrict access to hash stores. These controls are aligned with NIST SP 800-63B guidance on authenticator management and with the ATT&CK technique for password cracking.

## Advanced usage

Custom charsets are powerful when the lab population has a known composition. If the exercise uses only lowercase letters and digits, a custom mode over that set wastes no time on other characters. Building the charset from recovered passwords in the same lab reinforces the feedback loop.

Combining incremental mode with named sessions is important for long runs. A session allows status checks and a clean restore after interruption. Because the generator position is precise, restore resumes exactly where the run stopped. See [[Session-Management-John]] for the mechanics.

Parallelism works well with incremental mode because the keyspace can be divided by node. The official options documentation notes that efficiency in terms of guesses per second is nearly perfect for this mode, though nodes can receive unequal amounts of work when ranges are restrictive. Use small node counts in a lab and verify that each worker is progressing.

## Worked numerical example

Consider a lab exercise that uses lowercase letters only and a password of length six. The alphabet size is twenty-six, so the total number of strings of length six is twenty-six to the sixth power, which is about three hundred and nine million. If the format layer can test one hundred thousand candidates per second on the lab hardware, a complete search of that length would take roughly three thousand seconds, or a little under an hour. Adding a seventh character multiplies the work by twenty-six, pushing the time to more than a day.

Now change the format to bcrypt with a cost that reduces throughput to one hundred candidates per second. The same six-character search would take about thirty-six days. This comparison shows why the hash format matters as much as the password length. It also shows why an auditor must state the measured speed in the report rather than assuming a number from a different machine.

Frequency ordering changes the time to recovery, not the total time. If the target password uses common letter patterns, it may appear within the first few percent of the ordered stream, reducing the wait from hours to minutes. If it is a random string, its position is essentially uniform in the stream and ordering provides little benefit. This is the quantitative reason that random passwords resist incremental attacks.

## Enterprise and automation considerations

In an enterprise audit, incremental mode is normally reserved for a final phase after cheaper modes have been exhausted. The reason is cost: every hour spent on exhaustive search could have been spent on a broader wordlist across more accounts. A mature process sets a time budget for each phase and stops when the budget is reached, recording the prefix of the keyspace that was covered.

Automation for such a process needs three elements. First, a named session so the run can be resumed without losing position. Second, a status collection step that records the recovered count and the candidate count at the end of the budget. Third, a cleanup step that isolates the pot file so the next exercise starts fresh. A small Bash wrapper can enforce all three and refuse to operate outside an approved lab directory.

Reporting should be explicit about what was not covered. A statement such as exhaustive over digits up to length four is meaningful; a statement such as brute force was attempted is not. Include the alphabet, the minimum and maximum lengths, the session name, the elapsed time, and the number of candidates tested. This discipline prevents readers from overestimating the strength of the conclusion.

## Common errors

An unknown incremental mode means the configuration section is absent or the wrong configuration file is being read. Check the installed `john.conf` and pass `--config` if the build supports it.

Missing charset data produces a startup error. Confirm the `.chr` file exists and that the `File` entry points to the correct name.

A run that never finishes indicates the maximum length is too large for the exercise. Reduce `MaxLen` or use a smaller alphabet.

Unexpected candidate ordering is normal. The generator follows frequency statistics rather than lexicographic order.

## Summary

Incremental mode searches a configured keyspace in statistical order. It is the most thorough John mode and the most expensive, so it belongs at the end of an audit. Short lab lengths make it verifiable, while the exponential cost model explains why long random passwords and slow hashing schemes are effective defences.

## References

- [John the Ripper cracking modes](https://www.openwall.com/john/doc/MODES.shtml) - Openwall, current. Accessed 2026-11-25.
- [John the Ripper command line options](https://www.openwall.com/john/doc/OPTIONS.shtml) - Openwall, current. Accessed 2026-11-25.
- [John the Ripper configuration guide](https://www.openwall.com/john/doc/CONFIG.shtml) - Openwall, current. Accessed 2026-11-25.
- [openwall/john source repository](https://github.com/openwall/john) - Openwall, current. Accessed 2026-11-25.
- [NIST SP 800-63B, Digital Identity Guidelines](https://pages.nist.gov/800-63-3/sp800-63b.html) - NIST, current. Accessed 2026-11-25.
- [MITRE ATT&CK, T1110.001 Password Guessing](https://attack.mitre.org/techniques/T1110/001/) - MITRE, current. Accessed 2026-11-25.
