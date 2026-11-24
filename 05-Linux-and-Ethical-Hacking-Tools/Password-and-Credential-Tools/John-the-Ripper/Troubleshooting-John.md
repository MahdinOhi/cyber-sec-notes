---
title: Troubleshooting John the Ripper
aliases:
  - JtR Troubleshooting
  - John Common Errors
tags:
  - john-the-ripper
  - password-cracking
  - troubleshooting
type: command-reference
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Troubleshooting John the Ripper

> [!info]+ Key idea
>
> Most John failures map cleanly to one of its layers: input loading, format selection, candidate generation, or session state. Diagnosing by layer turns vague errors into specific checks.

## Introduction

John the Ripper is a mature tool, but its flexibility creates failure modes that can be confusing to a beginner. A run may load zero hashes, detect the wrong format, produce no candidates, fail to restore, or appear slow for reasons unrelated to the hardware. This note provides a systematic approach to those problems using only generated lab data.

The guidance is organised by symptom rather than by error message, because messages vary between builds. For each symptom, the note gives the likely layer, a diagnostic command, and a fix. This approach reflects the architecture described in [[John-Architecture]].

> [!warning+] Authorized lab only
>
> Diagnostics operate on generated hashes and dummy wordlists in a local VM. Do not use production data to test a suspected problem.

## A diagnostic method

Before changing anything, capture four facts: the exact command, the installed version, the loaded hash count from the status display, and the path to the configuration and pot files. Most support questions cannot be answered without these facts.

Then work through the layers in order.

1. Input layer. Does the hash file exist, is it readable, and does `head` show a plausible line?
2. Format layer. Does `john --list=formats` contain the expected name, and does `john --test` pass for it?
3. Candidate layer. Does `--stdout` produce the expected candidates?
4. Session layer. Does `--status` find the checkpoint, and are the pot and checkpoint in the same directory?

This sequence is efficient because a failure in an early layer invalidates everything after it. There is no point tuning rules when zero hashes were loaded.

## Symptom: no password hashes loaded

This is the most common failure. It means the loader rejected every line.

Check the input.

```bash
head -5 lab-hashes.txt
wc -l lab-hashes.txt
```

A file with zero lines, wrong line endings, or a hash string that does not match the expected syntax will be skipped. If a converter produced the file, regenerate it with a converter matching the source format. If a forced format was used, confirm the name with `john --list=formats`.

A mixed-format file is another cause. Because John handles one format at a time, split the file and run once per type. If detection chose a different format than expected, force it explicitly with `--format`.

## Symptom: wrong format detected

Automatic detection uses textual markers. A hash line that resembles another scheme may be misclassified, and a forced format overrides the guess.

```bash
john --list=formats | grep -i 'sha512\|bcrypt\|ntlm'
john --test=1 --format=sha512crypt
```

The first command confirms the exact name in the installed build. The second verifies that the module works. If the format name is absent, the build may be core rather than Jumbo, which is discussed in [[Jumbo-Edition]].

When a file contains several hash types, no single detection choice is correct. Create one file per type and record the split in the lab notes.

## Symptom: no candidates produced

This usually means the wordlist is empty, the path is wrong, or rules rejected every word. Preview the stream.

```bash
john --wordlist=lab-words.txt --rules --stdout | head -20
john --wordlist=lab-words.txt --rules --stdout | wc -l
```

The first command shows sample candidates. The second counts them. A zero count with `--rules` but a nonzero count without rules indicates a rule set problem, often an empty configuration section or a misspelled section name.

Check which configuration file is loaded.

```bash
john --config=john.local.conf --wordlist=lab-words.txt --rules --stdout | head -10
```

If the custom file is not passed with `--config`, John uses the packaged configuration and the custom rules are ignored. This is a frequent cause of a rule edit appearing to have no effect.

Remember that `--stdout` is not available for single crack mode. That is expected behaviour, documented in [[Single-Crack-Mode]].

## Symptom: session not found or restore fails

List checkpoint files and confirm the session name.

```bash
john --status=lab-demo
find ~/jtr-lab ~/.john -name '*.rec' -type f 2>/dev/null
```

If the name is misspelled or the home directory changed, the checkpoint cannot be found. Confirm the environment variables that affect John's home directory and keep them constant.

A forked session has numbered checkpoint files in addition to the main one. Do not delete them. Restore with the session name and do not repeat `--fork`, as described in [[Restore-John]].

If the wordlist, hash file, format, or configuration changed after the interrupt, restore may complete without recoveries. The position in the checkpoint no longer matches the current stream. Start a new session with a new name and leave the old files untouched.

## Symptom: run is unexpectedly slow

Compare the real status speed with the benchmark.

```bash
john --test=3 --format=sha512crypt
john --status=lab-demo
```

A slow benchmark indicates hardware limits or a slow format. A normal benchmark but slow real run indicates salts, candidate generation overhead, or memory pressure. The analysis is developed in [[Performance-John]].

Count distinct salts in a generated SHA-crypt file.

```bash
cut -d'$' -f3 lab-hashes.txt | sort -u | wc -l
```

This command extracts the salt field from a schematic SHA-crypt line, sorts it, and counts unique values. Adapt the field index for other formats. A high unique salt count explains low throughput because each candidate must be combined with each salt.

If the machine is swapping, use a smaller file or a higher `--save-memory` level, accepting the performance cost.

## Symptom: permission or path errors

John needs read access to hash files and wordlists and write access to its home directory for the pot file and checkpoints.

```bash
ls -l lab-hashes.txt lab-words.txt
test -w ~/.john && echo writable
```

Fix ownership inside the lab directory rather than running the whole exercise as root. Keeping the lab in a directory owned by the current user avoids most permission problems.

## Practical lab exercise

The exercise deliberately introduces three faults and fixes them, using only generated data.

```bash
mkdir -p ~/jtr-lab/troubleshoot
cd ~/jtr-lab/troubleshoot
openssl passwd -6 -salt Fault1 'harbor55' > good-hash.txt
printf '%s\n' 'harbor' 'winter' > lab-words.txt
```

First, create a broken file with an empty line and confirm the loaded count.

```bash
printf '\n\n' > empty-hash.txt
john --wordlist=lab-words.txt empty-hash.txt
```

The run reports zero loaded hashes. The diagnosis is the input layer.

Second, force a wrong format.

```bash
john --format=bcrypt --wordlist=lab-words.txt good-hash.txt
```

The load fails because the hash does not match bcrypt syntax. The diagnosis is the format layer.

Third, run rules with a configuration that has an empty section and compare with and without rules. Confirm the effect with `--stdout`.

Finally, fix all three problems and recover the password.

```bash
john --wordlist=lab-words.txt --rules good-hash.txt
john --show good-hash.txt
```

Clean up generated files and pot entries.

## Flow diagram

```mermaid
flowchart TD
    A["Symptom observed"] --> B["Capture version command and counts"]
    B --> C{"Hashes loaded?"}
    C -->|"No"| D["Check input and format"]
    C -->|"Yes"| E{"Candidates generated?"}
    E -->|"No"| F["Check wordlist rules and config"]
    E -->|"Yes"| G{"Session state OK?"}
    G -->|"No"| H["Check checkpoint pot and paths"]
    G -->|"Yes"| I["Investigate salts and hardware"]
```

The diagram encodes the layer order. Work top to bottom and stop at the first failing check.

## Security analysis

Troubleshooting itself has a defensive dimension. The diagnostic commands reveal command lines, paths, and file names that are useful during incident response. A responder can use the same layer model to determine how far an unauthorized run progressed: a pot file means success, a checkpoint means preparation, and a wordlist alone indicates intent.

Detection of troubleshooting activity is not different from detection of normal tool use. Process command lines containing `--test`, `--stdout`, or `--list` are informative because they show reconnaissance of the tool's capabilities. Correlate with credential store access.

Remediation remains password-focused. Restrict hash access, use a slow salted hashing scheme, enforce long passwords, and enable multi-factor authentication. Keeping detailed lab notes about failures improves the quality of future audits and reduces the chance of a silent bad result.

## Advanced usage

For reproducible troubleshooting, keep a log of every command and its output, with version and configuration checksums. When a result is surprising, the log shows exactly which assumptions changed. This is especially important when comparing builds, because performance and option support differ.

A script can automate the layer checks: verify the file is nonempty, list formats, run a one-second benchmark, preview candidates, and check the pot path. Turning the manual sequence into a script makes it consistent across exercises and reduces the chance of skipping a step.

When asking for help, provide the version, build information, the exact command, the loaded count, and a description of the expected versus observed behaviour. Omitting these details makes diagnosis guesswork.

## Common errors

Assuming a run is broken because it reports zero recovered passwords. A negative result can be correct; verify with a generated hash that is known to be recoverable.

Editing the packaged configuration rather than a local override. Upgrades will overwrite the edit and results will change silently.

Moving files between terminals with different environments. The pot file and checkpoint may no longer be found.

Running benchmarks on a busy machine. Results will be noisy and comparisons invalid.

## Summary

Troubleshoot by layer: input, format, candidates, session, then performance. Capture facts before changing settings, use `--stdout` to inspect generators, and keep files and environment stable across runs. Record every failure in the lab log because a corrected mistake is part of the learning evidence.

## Quick reference table

| Symptom | Likely layer | First diagnostic |
|---|---|---|
| Zero hashes loaded | Input or format | `head` the file and list formats |
| Wrong hash type detected | Format | Force the expected format explicitly |
| No candidates produced | Generator or configuration | Preview with `--stdout` |
| Rules have no effect | Configuration file | Pass `--config` with the edited file |
| Session not found | Session state | List `.rec` files and check the home directory |
| Restore finishes with no recoveries | Changed inputs | Compare checksums with the original run |
| Slow progress | Salts, format, or hardware | Compare status speed with `--test` |
| Permission errors | Filesystem | Check ownership of lab files and home directory |

The table is a triage aid. Work from the top of the relevant row downward and confirm each layer before moving to the next. A diagnostic that changes nothing should be recorded, because it narrows the set of possible causes.

## Environment and build issues

Some failures are not about the command at all. A build without OpenMP cannot use thread options. A core build lacks Jumbo formats and modes. A converter from a different version may reject a file. A shell with an unusual locale may alter how a mask is passed to John.

Check the build information and the installed documentation before assuming misuse. `john --list=build-info` reports compile-time features, and `john --help` lists the options actually present in the installed binary. These two commands resolve a large class of confusing errors.

Locale and quoting problems appear most often with masks and rules. A mask containing special characters should be quoted, and a rule file should be saved as plain ASCII unless an encoding-aware build is intentionally being tested. If a candidate preview shows unexpected characters, inspect the shell quoting before editing the configuration.

## When to stop and restart

Not every session is worth restoring. If the hash file, wordlist, format, or configuration changed, the checkpoint no longer describes a meaningful position. Continuing wastes time and produces a result that cannot be reported honestly. Stop the run, start a new named session, and record why the old one was abandoned.

A similar decision applies to a corrupted checkpoint after a power loss. The automatic save interval means some work is lost, but the pot file still contains every recovered password. Restarting from the beginning with the same inputs will skip solved hashes, so the loss is smaller than it appears.

A good lab habit is to record the reason for every restart. Over time, these notes reveal patterns, such as a configuration file that is repeatedly edited mid-run.

## Escalation and reporting

When a problem resists the layer method, collect a complete evidence packet before asking for help. Include the version and build information, the exact command, the loaded count, a sample of the candidate stream, the checksums of input files, and a description of expected versus observed behaviour. Omitting any of these usually leads to guesses rather than answers.

In a professional setting, a suspected tool problem may actually be a data problem. Confirm that the hash file was generated correctly and that the expected format was used. Many apparent tool bugs are input mistakes that look convincing after a long run.

## Common mistakes beyond the basics

Assuming a negative result is a failure. A run that tries every candidate and recovers nothing may be correct.

Editing files while a session is active. The checkpoint records paths, not contents, so an edited wordlist silently changes the stream.

Running diagnostics on a machine under heavy load and attributing noisy timings to the tool.

Discarding the pot file before the report is written, which removes the evidence of earlier recoveries.

## Building a troubleshooting habit

After each resolved problem, add a short line to the lab log describing the symptom, the layer, the diagnostic, and the fix. Over time these lines become a personal reference that is more useful than a generic list, because it reflects the exact environment the reader uses. Review the log before a new exercise to avoid repeating a known mistake.

## Final check before escalating

Before concluding that a tool is broken, reproduce the problem with the smallest possible generated hash file and a single known dummy password. If that works, the tool is fine and the issue lies in the larger input set or configuration. This reduction step resolves most apparent bugs quickly and produces a clean example that can be documented in the lab log.

## Knowledge check

A run reports zero loaded hashes. Name the layer involved and give two diagnostics that distinguish an input problem from a format problem. Then explain why `--stdout` is the correct tool for investigating an empty candidate stream, and why it cannot be used with single crack mode.

Answer guidance: zero loaded hashes points to the input or format layer. Inspect the file with `head` and confirm the format name with `john --list=formats` and a short `--test`. `--stdout` prints candidates without hashing, which isolates the generator. Single crack mode derives candidates from account data and does not support that option, as documented in the official options page.

## References

- [John the Ripper command line options](https://www.openwall.com/john/doc/OPTIONS.shtml) - Openwall, current. Accessed 2026-11-25.
- [John the Ripper documentation index](https://www.openwall.com/john/doc/) - Openwall, current. Accessed 2026-11-25.
- [John the Ripper wordlist rules syntax](https://www.openwall.com/john/doc/RULES.shtml) - Openwall, current. Accessed 2026-11-25.
- [openwall/john source repository](https://github.com/openwall/john) - Openwall, current. Accessed 2026-11-25.
- [NIST SP 800-63B, Digital Identity Guidelines](https://pages.nist.gov/800-63-3/sp800-63b.html) - NIST, current. Accessed 2026-11-25.
- [MITRE ATT&CK, T1110.002 Password Cracking](https://attack.mitre.org/techniques/T1110/002/) - MITRE, current. Accessed 2026-11-25.
