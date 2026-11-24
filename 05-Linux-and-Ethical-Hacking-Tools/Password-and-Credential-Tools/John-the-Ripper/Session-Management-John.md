---
title: John the Ripper Session Management
aliases:
  - JtR Sessions
  - John Named Sessions
tags:
  - john-the-ripper
  - password-cracking
  - sessions
  - automation
type: command-reference
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# John the Ripper Session Management

> [!info]+ Key idea
>
> A John session is a named, checkpointed run. Naming a session lets you inspect progress, run several attacks in parallel, and resume after interruption without losing the position in the candidate stream.

## Introduction

Long password recovery runs cannot be treated as single commands that either finish or fail. They are interrupted by maintenance, power events, resource contention, or the need to try a different strategy first. John's session system addresses this by writing a checkpoint file that records where the generator has reached. A named session turns an ephemeral command into a resumable job.

Session management is also an automation concern. A script that starts a run, checks its status, and collects results needs stable names and predictable file locations. This note explains how sessions are named, where state is stored, how status is read, and how parallel workers are coordinated. The mechanics of resuming are developed further in [[Restore-John]].

> [!warning+] Authorized lab only
>
> All runs described here use hashes generated for the exercise. Do not schedule long-running jobs against systems or credentials outside an authorized lab.

## Fundamentals

Without any session option, John uses a default checkpoint file named `john.rec` in its home directory. Pressing a key during a run prints a status summary, and a clean interrupt saves state to that file. A later `john --restore` continues from the saved point. This default behaviour is adequate for a single short run.

A named session replaces the default file with one derived from the chosen name. If the user supplies `--session=wordlist-run`, the checkpoint file is named after that session with a `.rec` suffix. The name is recorded in the file, so restore can reconstruct the original command settings. Multiple named sessions can exist side by side, which is useful when comparing strategies.

Sessions are distinct from the pot file. The checkpoint records progress through a candidate stream; the pot file records recovered passwords. Both are needed for a complete resume: the checkpoint tells John where to continue, and the pot file tells it which hashes are already solved. Confusing the two is a common source of failed restores.

## What is stored in a checkpoint

The checkpoint contains enough information to reconstruct the run. It records the command line options, the hash files, the format, the session name, and the position of the generator. For modes that use external functions or custom configuration, the relevant state is also saved so that restore produces the same candidate sequence.

The documentation notes that state is saved automatically at intervals, with a default of roughly ten minutes, in addition to explicit interrupts. This protects against a crash where no clean interrupt is possible. A reader should still use named sessions for any run expected to last longer than a few minutes, because the automatic interval may lose the last portion of work.

Parallel sessions create multiple checkpoint files. With `--fork=N`, each worker keeps its own numbered state file, and the main file records the fork count so that status and restore can find the workers. With `--node`, each node has its own session and therefore its own checkpoint. This structure is why a session name must be unique when several jobs run at once.

## Commands and options

Starting a named session is a single option.

```bash
john --session=lab-wordlist --wordlist=lab-words.txt --rules lab-hashes.txt
```

The `--session` option names the run. It may only be used when starting a new session, not when restoring one. The name should be short, descriptive, and unique within the lab directory. Avoid spaces and shell metacharacters.

Checking status reads the checkpoint.

```bash
john --status=lab-wordlist
```

The `--status` option prints the saved progress without starting a new run. The displayed fields include the session name, the mode, the number of guesses processed, and the recovered count. Because status reads a file rather than querying a live process, it reflects the last checkpoint, not the exact current moment.

On Unix systems, a detached running session can be asked to flush its state.

```bash
kill -HUP "$john_pid"
john --status=lab-wordlist
```

The shell variable in the first command holds the process identifier of the running lab job, found from the process table. The hangup signal tells the running John process to update its checkpoint file. The subsequent status command then reads fresh information. This is a lab-only operation on a process the reader started.

Restoring uses the session name.

```bash
john --restore=lab-wordlist
```

The `--restore` option reads the named checkpoint and continues. Do not combine it with `--session`, because the session is already recorded in the checkpoint. The full set of restore edge cases is covered in [[Restore-John]].

Listing running processes helps manage several jobs.

```bash
ps -ef | grep '[j]ohn'
```

The bracket expression prevents the grep process itself from appearing in the results. This is a standard Linux process inspection technique, explained more fully in the Linux Fundamentals module of this domain.

## Status interpretation

A status display is a snapshot, not a report. The most useful fields are the number of hashes loaded, the number of guesses processed, the recovered count, and the elapsed time. The estimated remaining time is a projection based on current speed and should be treated cautiously, especially for modes that never finish.

A loaded count of zero in a status display is a red flag: the session started but no hashes entered the working set. Stop the run and fix the input before spending more time. A recovered count that does not change over several checkpoints may indicate a bad wordlist, a wrong format, or a generator that is producing duplicates.

When several sessions run in parallel, compare their speeds only if they use the same format and similar hardware conditions. A session using a slow hash format will naturally progress more slowly, and that is not a fault.

## Flow diagram

```mermaid
flowchart TD
    A["Start with session name"] --> B["Write checkpoint file"]
    B --> C["Run candidate generator"]
    C --> D["Periodic state save"]
    D --> C
    C --> E{"Interrupt or finish?"}
    E -->|"Interrupt"| F["Save final state"]
    E -->|"Finish"| G["Report and clean up"]
    F --> H["Status reads checkpoint"]
    H --> I["Restore resumes generator"]
    I --> C
```

The diagram shows the checkpoint as a loop that runs alongside generation. Status is a read of that checkpoint, and restore is a new entry point back into the generator.

## Practical lab exercise

The exercise starts a short named session against a generated hash, checks its status, interrupts it, and restores it. Because the hash is designed to be recovered quickly, the full cycle completes in a controlled time.

```bash
mkdir -p ~/jtr-lab/sessions
cd ~/jtr-lab/sessions
openssl passwd -6 -salt SessLab1 'garden99' > lab-hash.txt
printf '%s\n' 'winter' 'garden' 'summer' > lab-words.txt
```

The first lines create the working directory and generate a hash and a tiny wordlist. The dummy password uses a word from the list with a numeric suffix, so rules are needed to recover it.

Start a named session.

```bash
john --session=lab-demo --wordlist=lab-words.txt --rules lab-hash.txt
```

While it runs, open a second terminal in the same directory and check status.

```bash
john --status=lab-demo
```

The status output reads the checkpoint file. If the run has already finished, the status still reports the final recorded state.

If the run is still active, interrupt it with a single interrupt key and then restore.

```bash
john --restore=lab-demo
john --show lab-hash.txt
```

A single interrupt saves state; a second interrupt before the first is handled can abort immediately without saving. This distinction is documented and is a common source of lost checkpoints in lab work.

After the run, locate the checkpoint file and decide whether to keep or remove it.

```bash
ls -la ~/jtr-lab/sessions
```

Depending on the build and environment, the checkpoint may be in the working directory or in John's configured home directory. Confirm the location before cleanup.

## Parallelism and sessions

John offers several ways to use multiple CPUs or machines. OpenMP threading is enabled at build time and controlled at runtime through thread count environment variables. `--fork=N` spawns several processes on a Unix-like system and is often more efficient than OpenMP for fast hash formats. `--node=MIN-MAX/TOTAL` divides the keyspace among cooperating invocations, which can run on different machines.

Each approach interacts with sessions differently. An OpenMP run has one checkpoint. A forked run has numbered checkpoints alongside the main one. A node-based run has one session per node, so a unique name per node is essential. The official options documentation warns that workers do not communicate about cracked hashes; a hash recovered by one worker may continue to be tested by others until the session is interrupted and restored.

For a lab, prefer a single process unless the exercise is specifically about parallelism. Adding workers complicates checkpoint management without changing the educational result. When parallelism is the topic, use a small number of workers and record each session name in the report.

## Advanced usage

A script can automate the full cycle. A Bash wrapper should accept a lab directory, refuse paths outside it, start a named session, poll status at intervals, and collect results with `john --show`. It should also preserve the checkpoint until the report is written, because the checkpoint contains evidence of the candidate count.

Status output can be captured for a report. Since the fields are stable text, a simple parser can extract the recovered count and elapsed time. Avoid depending on exact spacing, because formatting varies between versions. A robust parser matches field names rather than fixed columns.

Sessions can be used to compare strategies fairly. Give each strategy the same hash file and the same time budget, run them as separate named sessions, and compare recovered counts at the end. This is a better experiment than running them sequentially without checkpoints, because each run can be stopped at the same point.

## Security analysis

Sessions do not change the offensive power of the tool, but they do affect evidence and risk. A long-running named job is easier for an analyst to notice, because it appears in the process table with a descriptive argument. That is a minor defensive benefit. Conversely, a session file preserves the original command line and hash file paths, which is valuable during incident response.

Detection of unauthorized cracking should include process command lines containing `--session`, `--restore`, or long wordlist paths, correlated with access to credential stores. Checkpoint files are also artifacts worth preserving.

Remediation remains unchanged: restrict access to hash material, use strong password hashing, and deploy multi-factor authentication. Good operational hygiene in the lab, such as cleaning up checkpoints after a report is written, prevents recovered plaintext from lingering on a shared machine.

## Background and evolution

Early versions of John saved state only when the user interrupted a run, with a default file in the program's home directory. That was sufficient when a run lasted minutes on a single machine. As hash sets grew and formats became slower, runs began to last hours or days, and the need for named, parallel, and periodically saved sessions became clear. `--session`, `--status`, `--fork`, and `--node` were introduced to meet those needs.

This evolution explains a design detail that surprises new users: the session name is stored inside the checkpoint rather than supplied at restore time. The designers wanted restore to reconstruct the exact original invocation, including options the user might forget. It also explains why `--session` cannot be combined with `--restore`; the name is already known from the file.

The same history explains the limited communication between workers. Adding coordination between processes would improve efficiency when hashes are cracked early, but it would complicate the checkpoint format across platforms. The chosen design favours portability and simplicity, with the recommendation that users interrupt and restore occasionally to propagate solved hashes.

## Comparing session strategies

| Strategy | Checkpoint structure | Best use |
|---|---|---|
| Single named session | One `.rec` file | Short and medium lab runs |
| Forked session | Main file plus numbered files | Several CPU cores on one machine |
| Node-based sessions | One named file per node | Several machines sharing a keyspace |
| Unnamed default | Single `john.rec` | Quick experiments only |

Choosing a strategy depends on the question being asked. A reader comparing wordlists should use separate named sessions so each has its own status history. A reader testing core scaling should use a forked session and record the worker count. A reader demonstrating distributed cracking should use node-based sessions with a clear numbering scheme. In every case, the names should be recorded in the lab report.

## Detection engineering detail

A named session appears in the process list as a command line argument, which makes it a useful detection signal when correlated with other evidence. On a system that does not normally run password recovery tools, any John process is notable. On a security workstation where such tools are expected, the context of credential store access becomes the deciding factor.

Checkpoint and pot files are durable artifacts. A responder who finds a `.rec` file can read the session name and often infer the strategy from the recorded command line. Preserve these files before cleanup. Correlate their timestamps with file access records to establish when hashes were obtained and how long the guessing ran.

Remediation after a suspected offline audit is credential-focused. Rotate any passwords whose hashes may have been exposed, migrate weak storage formats, and add multi-factor authentication. Restrict and audit access to the hash store so the precondition for offline guessing is harder to satisfy.

## Common errors

A session name that is reused for a new run can overwrite an existing checkpoint. Use unique names and list the directory before starting.

Restoring with `--session` as well as `--restore` produces an error or unexpected behaviour, because the session is already recorded. Use only `--restore=NAME`.

Status that never changes may mean the process has not reached another checkpoint. Send a hangup signal to a running lab process if a fresh snapshot is needed.

A missing checkpoint after a crash means the automatic save interval had not elapsed. Shorten the interval if the build supports it, or accept the loss of the last few minutes.

## Summary

Sessions make John runs observable, interruptible, and repeatable. Name every substantive run, check status from the checkpoint, and restore with the session name. Keep checkpoint files with the audit evidence until the report is complete, then clean them up so recovered passwords do not persist.

## References

- [John the Ripper command line options](https://www.openwall.com/john/doc/OPTIONS.shtml) - Openwall, current. Accessed 2026-11-25.
- [John the Ripper documentation index](https://www.openwall.com/john/doc/) - Openwall, current. Accessed 2026-11-25.
- [John the Ripper cracking modes](https://www.openwall.com/john/doc/MODES.shtml) - Openwall, current. Accessed 2026-11-25.
- [openwall/john source repository](https://github.com/openwall/john) - Openwall, current. Accessed 2026-11-25.
- [MITRE ATT&CK, T1110.002 Password Cracking](https://attack.mitre.org/techniques/T1110/002/) - MITRE, current. Accessed 2026-11-25.
- [NIST SP 800-63B, Digital Identity Guidelines](https://pages.nist.gov/800-63-3/sp800-63b.html) - NIST, current. Accessed 2026-11-25.
