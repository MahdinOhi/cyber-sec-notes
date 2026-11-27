---
title: John the Ripper Cheat Sheet
module: References and Resources
category: Cheat Sheets
resource_type: cheat-sheet
difficulty: Advanced
status: ACTIVE
last_verified: 2026-11-27
tags: [cheat-sheet, passwords, john-the-ripper, offline-attack, lab-only]
url: https://www.openwall.com/john/doc/
related_modules: ["04-Cryptography", "06-Operating-System-Security", "08-Penetration-Testing"]
---

# John the Ripper Cheat Sheet

> [!info]+ Key idea
>
> John the Ripper is an offline password recovery tool for many hash formats. It supports dictionary, rule, and mask attacks. Use it only with hashes from your own lab accounts.

## 1. Topic and purpose

John the Ripper is maintained by Openwall. The community enhanced build, often called jumbo, adds many formats and attack modes. The core idea is simple. John reads a file of hashes, generates candidate passwords, and hashes each candidate. A matching result is stored in a pot file.

John is popular because it handles many formats in one tool. It also has useful session control. You can stop a run and resume it later. This makes it practical for long lab exercises.

The educational goal is to understand password strength. A short or common password falls quickly. A long random password resists the same attack. Compare results in a lab to see the difference.

> [!warning]+ Authorized use only
>
> Do not use John the Ripper on hashes from a system you do not own. Recovered passwords are sensitive data. Use only synthetic lab accounts.

## 2. Prerequisites

- John the Ripper installed from the official source or package repository.
- A lab hash file. Create hashes from synthetic accounts you control.
- A small synthetic word list.
- Basic knowledge of hashing and Linux or Windows command lines.
- See `04-Cryptography/` for the theory of hashing.

## 3. How John works

John identifies the hash format, then applies one or more attack modes. A dictionary attack tries each word. A rules attack changes words with transformations. A mask attack follows a pattern. Results go to the pot file.

```mermaid
flowchart TD
  A["Hash file"] --> B["Detect or set format"]
  B --> C["Choose wordlist or mask"]
  C --> D["Generate candidates"]
  D --> E["Compare hash"]
  E --> F{"Match"}
  F -->|Yes| G["Save to pot file"]
  F -->|No| D
```

The diagram shows the main loop. Format detection is the first step. A wrong format is the most common beginner problem. Use `--format` to set it explicitly when needed.

## 4. Command and flag summary

| Command or flag | Syntax | Purpose |
|---|---|---|
| Basic run | `john HASH_FILE` | Try default modes |
| Word list attack | `john --wordlist=FILE HASH_FILE` | Try words from a file |
| Apply rules | `john --rules --wordlist=FILE HASH_FILE` | Mutate each word |
| Select format | `john --format=NAME HASH_FILE` | Force a hash format |
| Mask attack | `john --mask=PATTERN HASH_FILE` | Try a character pattern |
| Show results | `john --show HASH_FILE` | Print recovered passwords |
| Test performance | `john --test` | Benchmark available formats |
| Named session | `john --session=NAME ...` | Label a run |
| Restore session | `john --restore=NAME` | Continue a stopped run |
| List formats | `john --list=formats` | Show supported formats |
| Wordlist + rules | `--wordlist=FILE --rules` | Common combined attack |

Flag names are stable in the jumbo build. Defaults vary between builds. Check `john --help` and `john --list=formats` on your installation. Mark any syntax you have not checked as `UNVERIFIED`.

## 5. Syntax and examples

```bash
# Benchmark the build and see available formats.
john --test

# Basic run against a synthetic lab hash file.
john /labs/lab-hashes.txt

# Dictionary attack with rules against SHA-512 crypt hashes.
john --format=sha512crypt --wordlist=/labs/words.txt --rules /labs/lab-hashes.txt

# Mask attack with a short synthetic pattern.
john --mask='?l?l?l?d?d' /labs/lab-hashes.txt

# Show recovered passwords.
john --show /labs/lab-hashes.txt
```

```text
Generic form:
john [--format=NAME] [--wordlist=FILE] [--mask=PATTERN] [--rules] HASH_FILE
```

The hash file format depends on the hash type. Unix shadow style entries contain a username and hash separated by a colon. Raw hash files contain one hash per line. Check the documentation for your format.

## 6. Parameters explained

The `--format` flag forces a specific hash algorithm. Use it when detection fails. The `--wordlist` flag supplies candidate words. The `--rules` flag enables word mutations such as adding digits or changing case. Rules increase coverage but also increase run time.

The `--mask` flag defines a pattern. The symbol `?l` means a lowercase letter. The symbol `?d` means a digit. The symbol `?u` means an uppercase letter. The symbol `?s` means a special character.

The `--session` flag names a run so you can resume it. The `--restore` flag continues a named run. The `--show` flag prints results from the pot file. The `--test` flag measures speed. Use `--test` to compare formats rather than hardware claims.

## 7. Practical examples in an authorized lab

### Example A: create a synthetic hash file

```bash
# Create a SHA-512 crypt hash of a synthetic lab password.
# Use openssl on your own machine and store only in the lab.
openssl passwd -6 'labpass1' > /labs/lab-hash.txt

# Try to recover it with a tiny word list.
printf 'labpass1\n' > /labs/words.txt
john --format=sha512crypt --wordlist=/labs/words.txt /labs/lab-hash.txt
```

The output should show one recovered password. This confirms format, file layout, and word list.

### Example B: compare word lengths

Create hashes for `lab1`, `labpass1`, and a longer random synthetic value. Run the same word list attack on each. Record which ones recover. This shows why length helps more than symbol substitution.

### Example C: use a session

```bash
john --session=labrun --wordlist=/labs/words.txt --rules /labs/lab-hashes.txt
# Press Q to stop, then resume later.
john --restore=labrun
```

Session control is useful when a run is long. It prevents repeated work.

## 8. Output format and interpretation

During a run, John prints the number of hashes and the current guess count. It also prints a candidate word from time to time. A recovered line appears with the username and password when the file contains usernames.

`john --show` prints each hash with its recovered value. If nothing appears, no result is in the pot file. The pot file path depends on the build. Check `john --list=build-info` or the documentation for its location.

A `No password hashes loaded` message means the file format does not match. Check the file before you change the attack. A warning about unsupported format means your build lacks that module.

## 9. Common errors

| Error or symptom | Likely cause | Fix |
|---|---|---|
| `No password hashes loaded` | Wrong file format | Check the expected format for the hash type |
| `Unsupported format` | Build lacks a module | Use the jumbo build or another tool |
| No result from word list | Word missing | Extend the synthetic word list |
| Rules produce huge run time | List too large | Reduce the list or disable rules |
| Session will not restore | Wrong session name | List sessions in the pot directory |
| Mask never ends | Pattern too wide | Shorten the mask |
| `--show` prints nothing | Pot file not written | Confirm a match occurred |

## 10. Troubleshooting

Start with `john --test`. If the build runs, installation is fine. Next create a hash you control. Use the exact format you plan to test. Confirm John loads it with `john --show`. If it does not load, the file layout is wrong.

For format problems, run `john --list=formats` and search for the algorithm name. Use the exact name with `--format`. For slow runs, check whether rules are enabled. Rules can multiply the work by a large factor.

For session problems, check the working directory. John stores session files there by default. Run restore from the same directory where you started the session.

## 11. Security considerations

- Use only synthetic hashes and passwords.
- The pot file stores recovered passwords. Delete it after the lab.
- Do not run password recovery on a shared machine without permission.
- Keep hash files out of backups and shared drives.
- Record the command and the source of each hash in your notes.

## 12. Limitations

John cannot recover a password that is outside the search space. It does not break encryption directly. Some formats need extra fields such as salts. The jumbo build is large and may be missing in minimal packages. CPU speed limits long mask attacks. GPU support depends on build and drivers. A result in a lab does not predict performance on a different machine.

## 13. A repeatable learning workflow

1. Create three synthetic hashes of different lengths.
2. Confirm the format name with `--list=formats`.
3. Run a small word list attack.
4. Record which passwords were recovered.
5. Run the same list with `--rules`.
6. Compare the run times.
7. Use a named session and restore it once.
8. Delete the hash file, word list, and pot file.

## 14. Key terms

A hash file is a text file of stored hashes. A format is the parser and algorithm for a hash type. A pot file stores recovered values. A rule is a transformation applied to a candidate word. A mask is a pattern of character classes. A session is a saved run.

A salt is random data added before hashing. A candidate is one guessed password. A benchmark measures how many guesses a build can try per second. Exhausted means the search ended without success. Use these terms in a lab report.

## 15. Study questions

Question: Why set `--format` explicitly? Answer: Detection can fail when the file layout is unusual. An explicit format removes that guesswork.

Question: What do rules add? Answer: They create variations of each word, such as adding a digit or changing case. This covers common password patterns.

Question: What is the purpose of `--show`? Answer: It reads stored results and prints them. It does not run a new attack.

Question: Why compare short and long synthetic passwords? Answer: The time to recovery shows the value of length. This is the main lesson of the exercise.

Question: When is a session useful? Answer: When a run is long and you need to pause. Restore continues from the saved point.

## 16. Summary

John the Ripper is a flexible tool for studying password strength. Create hashes you own, set the correct format, and start with a small word list. Use rules and masks only after you understand the basics. Compare results across password lengths to learn the practical effect of good password design. Keep every run in a lab and remove the pot file when you finish.

## 18. Common mistakes and how to avoid them

A learner often reads a cheat sheet too quickly. The John the Ripper topic rewards slow reading. Write down what each command does before you run it. Predict the result. Then compare your prediction with the real result. That habit turns a list of steps into understanding.

- Mistake 1. Running commands without knowing the target. Write the lab scope first.
- Mistake 2. Copying a flag without reading its meaning. Look up every flag once.
- Mistake 3. Trusting tool output as proof. Verify a result with a second method.
- Mistake 4. Using real data in a practice exercise. Use synthetic values only.
- Mistake 5. Skipping the error section. Read the error before you change settings.
- Mistake 6. Forgetting to clean up. Remove lab files, containers, and sessions.
- Mistake 7. Ignoring version differences. Check the installed version before you script.
- Mistake 8. Treating the tool as the goal. The goal is to understand the underlying idea.

Each mistake has a simple fix. Slow down. Write notes. Use a lab you control. These habits apply to John the Ripper and to every other tool in this vault.

## 19. Verifying your work in a lab

Use this checklist when you practise John the Ripper. It keeps the exercise safe and repeatable.

1. Confirm the lab is isolated from production networks.
2. Write the scope in plain text and keep it beside you.
3. Check the tool version and record it.
4. Create synthetic input before you run a command.
5. Run the smallest useful example first.
6. Read the output line by line and explain each field.
7. Change one setting and observe the difference.
8. Force one error and read the message.
9. Record the command, the output, and your conclusion.
10. Delete temporary files and restore the lab to its starting state.

The tenth step matters as much as the first. A clean lab gives the same result next time. If you skip cleanup, a later exercise may fail for reasons you cannot see. Keep a short journal with a date, a command, and one sentence of interpretation.

## 20. Where this fits in the wider course

The John the Ripper material connects to several other parts of the vault. The theory lives in `04-Cryptography/`, `07-Web-Security/`, or `11-Identity-and-Access-Management/` depending on the subject. The practical side connects to `08-Penetration-Testing/`, `09-Digital-Forensics/`, and `14-Practical-Labs-and-CTFs/`. Read the related note when a term in this cheat sheet is unclear. A cheat sheet is a quick reminder. It is not a full explanation.

Standards and reference material live in `15-References-and-Resources/Documentation/`. Use those notes when you need the exact wording of a specification. Use this cheat sheet when you need the command syntax at hand. Keeping the two roles separate makes both more useful.

## 21. Quick reference checklist

| Check | What to look for |
|---|---|
| Scope | Only lab targets are listed |
| Version | Tool version is recorded |
| Input | Synthetic data is used |
| Syntax | Flags match the installed version |
| Output | Every field is understood |
| Error | One failure case was tested |
| Cleanup | Files and sessions are removed |

Print this table or copy it into your lab journal. Tick each row before you finish a session. A missed row is usually the cause of a confusing result later.

## 22. Self-test questions

Question: What is the first thing to check before running a tool? Answer: Confirm the target is inside your lab scope.

Question: Why record the tool version? Answer: Flags and defaults change. A command from a guide may not match your installation.

Question: Why use synthetic data? Answer: It avoids exposing real credentials or personal information.

Question: What should you do with an unfamiliar flag? Answer: Read the help output and write down its meaning before using it.

Question: Why test a failure case? Answer: Error messages teach the limits of the tool and help you troubleshoot later.

Question: What makes a cheat sheet useful? Answer: It is short enough to scan and accurate enough to trust. Both come from verification.


## References

- [John the Ripper Documentation](https://www.openwall.com/john/doc/) — Openwall. Accessed 2026-11-27.

Related vault paths: `04-Cryptography/`, `06-Operating-System-Security/`, `15-References-and-Resources/Cheat-Sheets/Hashcat-Cheat-Sheet.md`.
