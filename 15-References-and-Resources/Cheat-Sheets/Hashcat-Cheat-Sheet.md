---
title: Hashcat Cheat Sheet
module: References and Resources
category: Cheat Sheets
resource_type: cheat-sheet
difficulty: Advanced
status: ACTIVE
last_verified: 2026-11-27
tags: [cheat-sheet, passwords, hashing, hashcat, lab-only]
url: https://hashcat.net/wiki/
related_modules: ["04-Cryptography", "06-Operating-System-Security", "08-Penetration-Testing"]
---

# Hashcat Cheat Sheet

> [!info]+ Key idea
>
> Hashcat is an offline password recovery tool that tests candidate passwords against hashes. It supports many hash types and attack modes. Use it only on hashes you own or a lab exercise with permission.

## 1. Topic and purpose

A hash is a fixed-length value produced from input by a one-way function. Password systems store hashes rather than plain passwords. When a user logs in, the system hashes the supplied password and compares the result. Hashcat guesses passwords by hashing candidates and comparing them with a stored hash.

Hashcat is written in C and uses graphics cards through OpenCL. A graphics card can try many candidates in parallel. This makes hashcat much faster than a CPU-only tool for many hash types. The project is free and open source.

The tool is used for two legitimate purposes. First, a defender can test whether passwords in their own system resist guessing. Second, a student can learn how password strength works. Never use hashcat on hashes taken from a system you do not own.

> [!warning]+ Authorized use only
>
> Recovering a password from a hash you do not own can be illegal. Use hashes from your own lab accounts or a training platform. Do not use real user hashes or leaked data.

## 2. Prerequisites

- A Linux, Windows, or macOS host with hashcat installed.
- An OpenCL-capable graphics device or a CPU fallback.
- A text file containing one or more lab hashes.
- A small synthetic word list.
- Understanding of hashing. See `04-Cryptography/` and `15-References-and-Resources/Cheat-Sheets/Hashing-Cheat-Sheet.md`.

## 3. Attack flow

Hashcat reads a hash file, a hash mode, and an attack mode. It generates candidates, hashes each candidate, and compares the result. A match is written to the output and the pot file.

```mermaid
flowchart TD
  A["Hash file"] --> B["Choose hash mode with -m"]
  B --> C["Choose attack with -a"]
  C --> D["Generate candidates"]
  D --> E["Hash and compare"]
  E --> F{"Match"}
  F -->|Yes| G["Write recovered password"]
  F -->|No| D
```

The diagram shows the loop. Candidate generation repeats until the list ends or a match is found. The hash mode must match the hash type. A wrong mode produces no results even with correct passwords.

## 4. Command and flag summary

| Flag | Syntax | Purpose |
|---|---|---|
| Hash mode | `-m N` | Select the hash type |
| Attack mode | `-a N` | Select the attack strategy |
| Hash file | `hashfile.txt` | Input file with one hash per line |
| Word list | `wordlist.txt` | Candidate file for dictionary attacks |
| Output file | `-o FILE` | Write recovered passwords |
| Pot file | `--potfile-disable` | Do not store results in the pot file |
| Rules | `-r FILE` | Apply mutation rules to each word |
| Workload | `-w N` | Set speed profile from 1 to 3 |
| Status | `--status` | Show progress periodically |
| Device type | `-D N` | Select CPU, GPU, or both |
| Mask | `?l?l?l?d?d` | Define a character pattern |
| Force | `--force` | Ignore OpenCL warnings |

Common hash modes include 0 for MD5, 100 for SHA-1, 500 for SHA-256, 1000 for NTLM, 1800 for SHA-512 crypt, and 3200 for bcrypt. These values are stable but confirm them with `hashcat --example-hashes`. Treat any mode number you have not checked as `UNVERIFIED`.

## 5. Syntax and examples

```bash
# Dictionary attack against lab MD5 hashes.
hashcat -m 0 -a 0 /labs/hashes.md5 /labs/words.txt

# Dictionary attack with rules against lab NTLM hashes.
hashcat -m 1000 -a 0 /labs/hashes.ntlm /labs/words.txt -r /labs/rules.rule

# Brute-force attack with a short mask in a lab.
hashcat -m 0 -a 3 /labs/hashes.md5 '?l?l?l?d?d'

# Show progress and write results to a file.
hashcat -m 0 -a 0 /labs/hashes.md5 /labs/words.txt --status -o /labs/found.txt
```

```text
Generic form:
hashcat -m MODE -a ATTACK HASH_FILE [WORDLIST_OR_MASK] [OPTIONS]
```

Attack mode 0 is a straight dictionary attack. Mode 1 combines two word lists. Mode 3 is mask brute force. Mode 6 appends a mask to each word. Mode 7 prepends a mask. Check `hashcat --help` for the full list on your version.

## 6. Parameters explained

The `-m` flag selects the hash algorithm. The hash file must contain the same format. The `-a` flag selects the attack. A dictionary attack is fastest and easiest to understand. A mask attack searches a defined pattern.

The `-r` flag applies rules. A rule changes each word, for example by appending a digit. Rules greatly increase coverage. The `-w` flag sets workload. Level 1 is gentle. Level 3 uses full device capacity. Use level 1 while learning on a shared machine.

The `--status` flag prints speed and progress. The `-o` flag writes results. The pot file stores recovered hashes by default so they are not retried. Use `--potfile-disable` when you want a clean run. The `--force` flag bypasses driver checks. Avoid it unless you understand the risk.

## 7. Practical examples in an authorized lab

### Example A: create a synthetic hash

```bash
# Create a hash of a synthetic lab password.
printf 'labpass1' | md5sum | cut -d' ' -f1 > /labs/hashes.md5

# Create a tiny word list that contains the answer.
printf 'labpass1\n' > /labs/words.txt

# Recover it in the lab.
hashcat -m 0 -a 0 /labs/hashes.md5 /labs/words.txt
```

This exercise teaches the full loop with data you created. No real account is involved.

### Example B: compare two hash types

Create an SHA-256 hash of the same word. Run mode 500 against it. Compare the speed with mode 0. Different algorithms have different costs. This is why modern password storage uses slow hashes.

### Example C: test a mask

Use a four-letter mask on a hash of a four-letter synthetic word. Measure how long the search takes. Then add one digit and measure again. The growth shows why length matters more than complexity alone.

## 8. Output format and interpretation

Hashcat prints a status table when `--status` is used. It shows the hash mode, device, speed, progress, and estimated time. Speed is usually expressed in hashes per second.

A recovered password line contains the hash and the plain value, separated by a colon. Example: `5f4dcc3b5aa765d61d8327deb882cf99:password`. This example uses a well-known synthetic value. The pot file stores the same pair in a hidden directory.

If no result appears, check the hash mode first. Then check that the word list contains the answer. A wrong format in the hash file produces an error line at start. Read that line before changing flags.

## 9. Common errors

| Error or symptom | Likely cause | Fix |
|---|---|---|
| `No hash files matching` | Wrong file path | Check the path and permissions |
| `Token length exception` | Hash format does not match mode | Verify with `--example-hashes` |
| `Device not found` | No OpenCL device | Install drivers or use CPU mode |
| Very slow speed | Wrong workload or device | Increase `-w` carefully |
| `Exhausted` with no result | Candidate not in list | Extend the word list or mask |
| Pot file skips work | Result cached | Use `--potfile-disable` |
| Driver warning stops run | OpenCL issue | Investigate before using `--force` |

## 10. Troubleshooting

Start with `hashcat --example-hashes` for your chosen mode. Copy the sample hash and confirm the tool accepts it. Next, test with a hash you created yourself. If that works, the installation is fine and the problem is your target hash format.

For device problems, run `hashcat -I` to list OpenCL devices. Confirm your graphics driver is current. On a laptop, the tool may select an integrated device. Use `-d` to choose a specific device.

For slow runs, reduce the mask size. A mask with six unknown characters is often too large for a beginner exercise. Limit the search space first, then grow it.

## 11. Security considerations

- Only use hashes from your own lab accounts.
- Run hashcat on a machine you control. Do not run it on a shared work computer.
- recovered passwords are sensitive. Delete output and pot files after the exercise.
- Keep workloads modest on shared hardware. High workload can overheat a device.
- Use synthetic passwords in exercises. Never load a real password list.

## 12. Limitations

Hashcat cannot recover a password that is not in the search space. A long random password will not be found. Slow hashes such as bcrypt resist GPU attacks. Salted hashes need the salt in the file. Some formats need a specific line structure. Hardware limits speed. A small device may take days for a large mask.

## 13. A repeatable learning workflow

1. Create one synthetic hash from a known word.
2. Confirm the hash mode with `--example-hashes`.
3. Create a tiny word list that includes the word.
4. Run the dictionary attack at workload 1.
5. Read the result and the status output.
6. Repeat with a different hash mode.
7. Record the speed difference in your notes.
8. Delete the hash file, word list, output, and pot file.

## 14. Key terms

A hash is a fixed-length value produced by a one-way function. A salt is random data added before hashing. A dictionary attack tries words from a list. A mask attack tries patterns of characters. A rule transforms each candidate word. The pot file is a cache of recovered hashes.

OpenCL is a programming interface for parallel devices. Workload is the intensity setting. Exhausted means the search finished without a match. A collision is when two inputs produce the same hash. Use these terms when you describe a password strength test.

## 15. Study questions

Question: Why must the hash mode match the file? Answer: Each mode parses a specific format. A wrong mode either fails to read the hash or compares the wrong value.

Question: Why is a slow hash better for storage? Answer: It increases the cost of each guess. An attacker must spend more time per candidate. This slows offline attacks.

Question: What does a salt change? Answer: It makes identical passwords produce different hashes. It also prevents precomputed tables from working across accounts.

Question: When is a mask attack useful? Answer: When you know the password shape, such as three letters and two digits. It searches only that shape.

Question: Why delete the pot file after a lab? Answer: It contains recovered passwords. Those values are sensitive even when synthetic.

## 16. Summary

Hashcat teaches the cost of guessing. It works only with hashes you control. Choose the correct mode, start with a small list, and read the status output. Compare hash types to see why salted slow hashes are recommended. The tool is fast, but the lesson is about password design. Keep every exercise inside a lab and clean up the files afterwards.

## 18. Common mistakes and how to avoid them

A learner often reads a cheat sheet too quickly. The Hashcat topic rewards slow reading. Write down what each command does before you run it. Predict the result. Then compare your prediction with the real result. That habit turns a list of steps into understanding.

- Mistake 1. Running commands without knowing the target. Write the lab scope first.
- Mistake 2. Copying a flag without reading its meaning. Look up every flag once.
- Mistake 3. Trusting tool output as proof. Verify a result with a second method.
- Mistake 4. Using real data in a practice exercise. Use synthetic values only.
- Mistake 5. Skipping the error section. Read the error before you change settings.
- Mistake 6. Forgetting to clean up. Remove lab files, containers, and sessions.
- Mistake 7. Ignoring version differences. Check the installed version before you script.
- Mistake 8. Treating the tool as the goal. The goal is to understand the underlying idea.

Each mistake has a simple fix. Slow down. Write notes. Use a lab you control. These habits apply to Hashcat and to every other tool in this vault.

## 19. Verifying your work in a lab

Use this checklist when you practise Hashcat. It keeps the exercise safe and repeatable.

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

The Hashcat material connects to several other parts of the vault. The theory lives in `04-Cryptography/`, `07-Web-Security/`, or `11-Identity-and-Access-Management/` depending on the subject. The practical side connects to `08-Penetration-Testing/`, `09-Digital-Forensics/`, and `14-Practical-Labs-and-CTFs/`. Read the related note when a term in this cheat sheet is unclear. A cheat sheet is a quick reminder. It is not a full explanation.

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

- [Hashcat Wiki](https://hashcat.net/wiki/) — hashcat project. Accessed 2026-11-27.

Related vault paths: `04-Cryptography/`, `06-Operating-System-Security/`, `15-References-and-Resources/Cheat-Sheets/Hashing-Cheat-Sheet.md`.
