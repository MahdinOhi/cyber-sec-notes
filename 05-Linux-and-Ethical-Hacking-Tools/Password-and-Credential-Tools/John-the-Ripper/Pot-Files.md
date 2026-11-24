---
title: John the Ripper Pot Files
aliases:
  - JtR Pot File
  - john.pot
tags:
  - john-the-ripper
  - password-cracking
  - evidence
  - privacy
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# John the Ripper Pot Files

> [!info]+ Key idea
>
> The pot file is John's persistent record of recovered passwords. It is both the source for `john --show` and the mechanism that prevents already solved hashes from being tested again, so it must be protected like the credentials it contains.

## Introduction

When John recovers a password, it does two things. It prints the result to the terminal and it writes an entry to a file called `john.pot` in its home directory. This file, usually shortened to the pot file, is the tool's long-term memory. Later invocations read it to decide which hashes are already solved and to produce reports with `john --show`.

The pot file is convenient and dangerous in equal measure. Convenient, because a long-running campaign can be split across sessions without repeating work. Dangerous, because it stores recovered plaintext passwords, sometimes for accounts far beyond the current exercise. In a lab it must be treated as a secret and cleaned up deliberately.

> [!warning+] Authorized lab only
>
> The pot file may contain dummy passwords from every exercise run on a machine. Never copy it to a shared location, never publish it, and never mix lab recoveries with any real credential material.

## Fundamentals

The pot file is a plain text file with one recovered entry per line. The usual layout places the stored hash or its identifying portion first, followed by a separator and the recovered plaintext. Exact formatting depends on the hash format and build, so readers should inspect their own generated file with `head` rather than rely on a remembered shape.

John uses the pot file at load time. When a hash file is read, any hash already present in the pot file is recognised and skipped. This is why a second run against the same file often loads fewer hashes and finishes faster. It is also why deleting the pot file causes recovered hashes to be retested.

The pot file is separate from the checkpoint file. The checkpoint records how far a session reached in its candidate stream; the pot file records which answers were found. A successful restore needs both. This separation was introduced in [[Session-Management-John]] and is expanded in [[Restore-John]].

## Location and environment

In John's documentation, `$JOHN` refers to the program's home directory. This is where `john.conf`, `john.pot`, and checkpoint files are found. Distribution packages and source builds choose different locations, so the effective directory depends on installation. Environment variables can override it in some builds.

A common source of confusion is running one command from a lab directory and another from a different directory or environment. If the pot file location changes, `john --show` reports nothing even though passwords were recovered. The fix is to keep the environment constant and to confirm the effective home directory from the build information command.

Some Jumbo builds offer a pot path override option, such as `--pot=FILE`, and a configuration setting can also change the location. Because this option is build-dependent, confirm it with `john --help` before relying on it. When available, giving each lab exercise its own pot file is a good hygiene practice: it isolates results and makes cleanup simple.

## Commands and options

Displaying recovered passwords uses `--show`.

```bash
john --show lab-hashes.txt
```

The command reads the pot file and prints every hash from the named file that has a recovered plaintext. It does not crack anything and does not change the hash file. If nothing is printed, either no passwords were recovered or a different pot file is being read.

Inspecting the pot file directly is sometimes useful.

```bash
wc -l "$(john --list=build-info >/dev/null 2>&1; echo ~/.john/john.pot)"
ls -l ~/.john/john.pot
```

The first line counts entries in a typical Linux pot file location; the second shows size and permissions. Because locations vary, treat the path as illustrative and confirm it locally. The output reveals how much recovered material has accumulated, which is useful before cleanup.

Protecting the file is a basic control.

```bash
chmod 600 ~/.john/john.pot
```

This restricts read and write access to the owning user. On a shared lab machine, this prevents other users from reading recovered dummy passwords and, more importantly, establishes the habit needed if a real audit ever produces sensitive results.

Removing a file securely is the final step of a lab.

```bash
shred -u ~/.john/john.pot
```

The `shred` command overwrites the file before unlinking it, and `-u` removes it afterwards. On journaling or solid-state filesystems, overwriting is not guaranteed to erase all copies, so the realistic control is to keep the file out of shared locations and back it up only under the same protections as secrets.

## Practical lab exercise

The exercise generates one hash, recovers it, and inspects the pot file at each stage.

```bash
mkdir -p ~/jtr-lab/pot
cd ~/jtr-lab/pot
openssl passwd -6 -salt PotLab1 'meadow77' > lab-hash.txt
printf '%s\n' 'meadow' 'winter' > lab-words.txt
john --wordlist=lab-words.txt --rules lab-hash.txt
```

The generated password is a word from the list plus two digits, so the rules are required. After the run, display the result.

```bash
john --show lab-hash.txt
```

The command should print the username and recovered password. Now inspect the pot file itself with `head` and note the layout. Do not copy its contents into notes or reports; describe the structure instead.

Run a second time.

```bash
john --wordlist=lab-words.txt --rules lab-hash.txt
```

The second run reports fewer loaded hashes because the pot file marks the hash as solved. This demonstrates the skip behaviour.

Finally, remove the generated material and the pot file.

```bash
shred -u lab-hash.txt lab-words.txt
shred -u ~/.john/john.pot
```

If the lab uses a project-specific pot path, remove that file instead. Record in the lab log that cleanup was performed.

## Flow diagram

```mermaid
flowchart TD
    A["Hash file loaded"] --> B{"Hash in pot file?"}
    B -->|"Yes"| C["Skip already recovered hash"]
    B -->|"No"| D["Test candidates"]
    D --> E{"Match?"}
    E -->|"Yes"| F["Write entry to pot file"]
    E -->|"No"| D
    F --> G["john --show reads pot file"]
    C --> G
```

The diagram shows the pot file at two points: filtering input and producing output. Those two roles explain why the file is both operationally useful and sensitive.

## Security analysis

The pot file contains plaintext passwords, which makes it a high-value target. An attacker who obtains it gains the recovered credentials without doing any work. In a real incident, a pot file found on a compromised workstation is as important as the hash file that produced it.

Detection of unauthorized pot file creation can be built into endpoint monitoring. Watch for new or growing files with typical pot names in user home directories, especially when accompanied by cracking tool processes. Correlate with access to credential stores and with unusual CPU or GPU use. Because the file is small, it is easy to miss in a triage that focuses on large artifacts.

Remediation has two layers. First, treat any pot file found during an investigation as a credential exposure and rotate the affected passwords. Second, prevent the precondition by restricting access to hash stores and by using password hashing schemes that make recovery slow. In the lab, chmod the file and delete it after each exercise.

## Comparison with Hashcat

Hashcat keeps its recovered results in a potfile as well, typically named `hashcat.potfile`, with `--potfile-path` to override the location and `--show` to display matches. The concept is the same: a persistent record that skips solved hashes. The formats of the entries differ, so tools cannot share pot files directly without conversion.

This difference matters when comparing John and Hashcat in an audit. Running both tools on the same hash file produces two separate result sets. A report must merge them deliberately, and the analyst must account for hashes recovered by one tool but not the other. Do not assume that a hash absent from one pot file is uncracked; check both.

## Advanced usage

Separate pot files per exercise are a strong hygiene practice. If a build supports a pot path option, pass a lab-specific path for every run. If it does not, use a dedicated user account or container for the lab so the default pot file is isolated. This prevents old recoveries from contaminating a new experiment.

Pot files can be used to build statistics for incremental mode through `--make-charset`, as described in [[Incremental-Mode]]. This is a legitimate lab technique but another reason to isolate files by exercise: statistics drawn from unrelated recoveries may not describe the current password population.

Automation must handle the pot file explicitly. A wrapper that archives results should copy the pot file into the evidence set under restrictive permissions, then clear the active file before the next exercise. It should never print pot contents to a log, because logs are often shared more widely than credential material.

## Background and evolution

The pot file concept dates back to the earliest versions of John. The original design needed a way to avoid repeating successful guesses across separate invocations, especially when a user returned to an old password file after obtaining a new wordlist. A simple append-only text file was the lightest solution that worked across all supported platforms, from Unix to Windows to OpenVMS. That portability requirement is still visible in the format: plain text, one entry per line, no database.

The file's name is a piece of cracker terminology: a pot is where a recovered password is kept after it has been "cooked" from a hash. The informal name survived into the documentation and command line. It is worth explaining to beginners because the name gives no hint of the file's sensitivity.

Over time the pot file acquired a second role as the primary input to reporting. `john --show` reads it rather than re-running any computation. This made the file part of the audit record and raised the stakes of losing or corrupting it. Modern guidance treats it as credential material even though it is just a text file.

## Structure and interpretation of entries

A pot entry normally contains the hash as it appeared in the input, a separator, and the recovered plaintext. Some formats store a shortened form of the hash; others store the full string. Because the layout is format-specific, a reader should inspect a locally generated file rather than memorize examples.

Several practical consequences follow from this structure. A recovered password may contain characters that are awkward to display, including spaces or non-ASCII bytes. A report should describe such cases rather than pasting raw output. An entry tied to a specific salt cannot automatically be reused for a different salt, even if the plaintext is the same, because the stored hash differs. And a pot file built from one format will not satisfy `--show` for a different format of the same password.

The pot file is append-only during normal operation. John does not rewrite it to remove duplicates on every run. Over time this means the file can grow and contain entries for exercises long forgotten. Periodic isolation by exercise is therefore not just tidiness; it prevents stale data from influencing current work.

## Legal and ethical handling

Recovered passwords are personal data even when they were invented for a lab. If a lab uses names or words that resemble real identities, the pot file still deserves careful handling. Never paste pot contents into chat messages, shared documents, or version control. Describe results in aggregate: the number recovered, the format, the strategies used, and the policy lesson.

In a real authorized engagement, the rules of engagement should state how recovered credentials are stored, who may see them, and when they are destroyed. The pot file falls under those rules. A common practice is to encrypt the evidence set at rest, restrict access to the assessment team, and delete it at the defined end of the engagement.

For a textbook lab, the equivalent discipline is simple: work inside a disposable VM, restrict file permissions, and delete the pot file at the end of each exercise. The purpose is to build habits that transfer safely to professional work.

## Detection engineering detail

From a defender's perspective, a pot file is an outcome artifact. Its presence means someone successfully recovered passwords, which is a more serious finding than the mere presence of a cracking tool. Investigators should collect it early and record its timestamps and permissions.

Detection rules can look for new files with pot-like names in user-writable directories, particularly when created near the same time as process events for password recovery tools. The signal is weak by itself because security teams create such files legitimately, so correlate with access to hash stores and with unusual compute load.

Remediation after discovery is incident response, not prevention. Treat every recovered password as exposed, rotate it, check for reuse elsewhere, and investigate how the hash was obtained. Longer term, migrate the affected storage to a modern password hashing scheme and enable multi-factor authentication.

## Common errors

No output from `john --show` usually means the pot file location differs between runs. Confirm the home directory and environment.

Hashes retested on a second run usually mean the pot file was moved or deleted. Keep it in place until the report is complete.

Unexpectedly many loaded hashes in a restored session indicate that solved hashes were not skipped, which again points to a missing pot file.

Permission errors writing results mean the John home directory is not writable by the current user. Use a lab directory the user owns.

## Summary

The pot file is John's record of recovered passwords and the reason later runs can skip solved hashes. It is sensitive material: protect it, isolate it by exercise, include it in evidence handling, and remove it after reporting. Use `john --show` for reports and avoid copying raw pot contents into shared documents.

## Verification checklist

A pot file workflow is healthy when four conditions hold. The file is writable by the user running John, its location is unchanged across invocations, `john --show` returns the expected results, and the file contains no material from exercises outside the current scope. Check these conditions at the start of every lab session rather than after a surprising result.

A second habit is to record the pot file size or entry count at the beginning and end of an exercise. A count that grows when no run was started indicates another process is writing to the same file, perhaps an old session that was never stopped. Investigate before continuing, because a shared pot file makes results impossible to attribute.

## References

- [John the Ripper command line options](https://www.openwall.com/john/doc/OPTIONS.shtml) - Openwall, current. Accessed 2026-11-25.
- [John the Ripper documentation index](https://www.openwall.com/john/doc/) - Openwall, current. Accessed 2026-11-25.
- [Hashcat wiki, hashcat options](https://hashcat.net/wiki/doku.php?id=hashcat) - Hashcat Project, current. Accessed 2026-11-25.
- [openwall/john source repository](https://github.com/openwall/john) - Openwall, current. Accessed 2026-11-25.
- [NIST SP 800-63B, Digital Identity Guidelines](https://pages.nist.gov/800-63-3/sp800-63b.html) - NIST, current. Accessed 2026-11-25.
- [MITRE ATT&CK, T1555 Credentials from Password Stores](https://attack.mitre.org/techniques/T1555/) - MITRE, current. Accessed 2026-11-25.
