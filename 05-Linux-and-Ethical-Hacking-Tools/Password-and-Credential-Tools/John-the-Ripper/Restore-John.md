---
title: Restoring John the Ripper Sessions
aliases:
  - JtR Restore
  - john --restore
tags:
  - john-the-ripper
  - password-cracking
  - sessions
  - recovery
type: command-reference
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Restoring John the Ripper Sessions

> [!info]+ Key idea
>
> Restoring replays a saved John session from its checkpoint and pot file. A clean interrupt preserves the exact generator position; a double interrupt can discard it, so the way a run is stopped determines whether it can be resumed.

## Introduction

A long recovery run is rarely allowed to finish uninterrupted. Systems reboot, terminal sessions close, and analysts need to reallocate resources. John's restore feature exists for these moments. It reads a checkpoint file, reconstructs the original command, and continues the candidate generator from the saved position rather than starting over.

Restore is easy to use when everything goes well and surprisingly subtle when it does not. The checkpoint records a position in a candidate stream, so changing the hash file, format, wordlist, or configuration between the interrupt and the restore can make that position meaningless. Understanding what is stored, and what is not, is the key to reliable recovery.

> [!warning+] Authorized lab only
>
> These procedures apply only to jobs the reader started against generated hashes in an isolated lab. Do not resume jobs against production or third-party data.

## Fundamentals

John writes state to a checkpoint file. By default this file is `john.rec` in the program's home directory; with `--session=NAME` it is named after the session. The file records the command line options, the input files, the format, and the generator position.

State is saved in three situations. First, John saves automatically at intervals; the documentation describes a default of about ten minutes. Second, a single clean interrupt saves the current state. Third, the session layer can be asked to flush state when a status request arrives from a detached process.

The interrupt behaviour has an important exception. A second interrupt delivered before John has finished handling the first can cause an immediate abort without saving. This is documented explicitly and is one of the most common ways a lab user loses a checkpoint. The safe habit is to send one interrupt and wait for the process to exit.

## The role of the pot file

A checkpoint is not sufficient on its own. John uses the pot file to know which hashes are already recovered, so it can skip them when the run resumes. If the pot file is deleted or moved between an interrupt and a restore, the resumed run will retest recovered hashes and may produce confusing results.

The checkpoint and the pot file therefore form a pair. They must live in the same John home directory and be preserved together. In a lab, an exercise directory may contain the hash file and wordlist, while the pot and checkpoint live elsewhere; changing environment variables between invocations can separate them. This is a frequent cause of restores that appear to start from the beginning.

## Commands and options

The basic restore command names the session.

```bash
john --restore=lab-demo
```

The `--restore` option accepts an optional session name. With a name, it reads that session's checkpoint. Without a name, it reads the default `john.rec`. The name must match the one used when the session started.

Check status before restoring.

```bash
john --status=lab-demo
```

Reading status first confirms that a checkpoint exists and shows the last recorded progress. If status reports that no session is found, restore will fail for the same reason, and the reader should locate the file before proceeding.

Find checkpoint files in the lab directory and John's home directory.

```bash
find ~/jtr-lab ~/.john -name '*.rec' -type f 2>/dev/null
```

The `find` command searches both the exercise directory and a typical John home location. The exact home directory depends on the installation; `john --list=build-info` may report it. This is a diagnostic step, not a modification.

Restore a forked session without repeating the fork option.

```bash
john --restore=lab-forked
```

The main checkpoint records the fork count, so passing `--fork` again would double the workers or conflict with the recorded setting. The official options documentation states that `--fork` must not be combined with `--status` or `--restore`.

## Restoring different session types

A single named session is the simplest case: one checkpoint, one pot file, one restore command.

A forked session has a main checkpoint plus numbered worker checkpoints. Status and restore read the main file first, discover the fork count, and then process the numbered files. Do not delete the numbered files; a restore with only the main file will not reconstruct all workers correctly.

A node-based session is one session per node. Each node must restore its own named checkpoint with its own `--node` setting recorded from the original run. There is no central coordinator, so a reader must track which node ran where. The documentation warns that nodes do not share information about cracked hashes, so a restore cycle is the practical way to propagate results.

An OpenMP session uses one checkpoint and restores like a single session. The thread count is a runtime setting rather than a recorded part of the candidate stream, so it can be changed between runs if hardware availability changes.

## Practical lab exercise

This exercise deliberately interrupts a short run and restores it, using only generated data.

```bash
mkdir -p ~/jtr-lab/restore
cd ~/jtr-lab/restore
openssl passwd -6 -salt RestoreLab1 'orchard42' > lab-hash.txt
printf '%s\n' 'winter' 'garden' 'orchard' 'summer' > lab-words.txt
john --session=lab-restore --wordlist=lab-words.txt --rules lab-hash.txt
```

The generated password uses a word from the list plus digits, so a rule is required. The run is short; to practise interruption, start it and send a single interrupt before it finishes. In an interactive terminal this is done with the interrupt key combination. Wait for the process to exit before doing anything else.

Check the recorded state.

```bash
john --status=lab-restore
```

The status command reads the checkpoint and reports the last saved progress. If the run had already completed, status still reports the final state.

Restore the session.

```bash
john --restore=lab-restore
john --show lab-hash.txt
```

The restore continues from the checkpoint. The final command confirms the recovered password from the pot file. If the password is recovered before the interrupt, the exercise still demonstrates the restore mechanism but not a mid-stream resume; add more source words to lengthen the run if needed.

Finally, simulate a broken restore by moving the wordlist.

```bash
mv lab-words.txt lab-words.hidden
john --restore=lab-restore
mv lab-words.hidden lab-words.txt
```

The restore should fail because the recorded wordlist path no longer exists. This teaches an important rule: keep all input files unchanged until the session is finished. Restore the file immediately so the lab remains consistent.

## Failure scenarios

A missing checkpoint produces a session-not-found message. Locate the file, confirm the session name, and check that the home directory has not changed.

A corrupted checkpoint can occur after a power loss or an abrupt termination. The file may be unreadable, and restore cannot recover the exact position. In that case, start a new named session from the beginning with the same inputs; the pot file will still prevent recovered hashes from being retested.

A changed wordlist or hash file produces a restore that continues at a position that no longer corresponds to the original stream. It may complete quickly with no recoveries. Stop it and restart with the correct inputs.

A changed format or configuration similarly invalidates the checkpoint. The candidate sequence depends on rules and format length limits, so a different configuration means a different stream. Treat a session as tied to the exact configuration file used at start.

A moved pot file causes recovered hashes to be retested. The run will still work, but results will be duplicated and the recovered count will be misleading. Keep the pot file in place.

## Flow diagram

```mermaid
flowchart TD
    A["Running session"] --> B["Single interrupt"]
    B --> C["Save checkpoint"]
    C --> D["Status reads checkpoint"]
    D --> E["Restore command"]
    E --> F["Load checkpoint and pot file"]
    F --> G["Continue generator"]
    A --> H["Double interrupt"]
    H --> I["Immediate abort without save"]
    I --> J["Restart from beginning"]
```

The diagram highlights the fork in behaviour: a single interrupt leads to a resumable checkpoint, while a double interrupt leads to a restart.

## Advanced usage

Long lab runs benefit from a wrapper script that records the session name, hash file checksum, wordlist checksum, and configuration checksum at start. Before restore, the script verifies those checksums and refuses to continue if anything changed. This guard turns a subtle failure into a clear message.

Status polling can be automated at fixed intervals. A script can call `john --status` and append the result to a log, producing a timeline of guesses and recoveries. This is useful for comparing strategies and for demonstrating how a slow format progresses.

Distributed runs require a manifest: node number, session name, host, and keyspace range. Restore each node from its own checkpoint, then interrupt and restore all nodes once to propagate solved hashes. Record each step so the final report can explain the sequence.

## Security analysis

Restore does not change the offensive characteristics of the attack, but it does affect evidence. Checkpoint files record command lines and file paths, which are useful during incident response. Preserve them before cleanup.

Detection of unauthorized resume behaviour relies on the same signals as the initial run: process command lines, credential store access, and sustained compute. A restore command is notable because it implies a prior session, so a responder who sees one should look for older checkpoint and pot files.

Remediation remains credential-centred. Rotate exposed passwords, migrate weak hash formats, and add multi-factor authentication. In addition, clean up lab checkpoints after the report is written so recovered plaintext does not persist on shared systems.

## Background and evolution

John's original checkpoint behaviour was intentionally minimal. A single default file was written on interrupt, with periodic saves added to protect against crashes. The design assumed one run at a time on one machine. As analysts began running several formats in parallel and distributing work across nodes, the checkpoint scheme had to expand. Named sessions, worker-specific state files, and a status command were added to make a multi-run environment manageable.

This history explains the asymmetry between session and restore options. A session name is supplied only at start because the checkpoint must record it for later use. A restore name is supplied only at resume because the original name is already inside the file. Trying to supply both is conceptually redundant and is rejected by the tool.

It also explains why checkpoint files are relatively small and why they do not contain the hash data itself. The hashes stay in the input file, and the recovered passwords stay in the pot file. The checkpoint is only a cursor into a candidate stream plus the command needed to rebuild that stream. This separation is efficient but creates the dependency on unchanged inputs that dominates restore troubleshooting.

## Comparing restore scenarios

| Scenario | What is preserved | Main risk |
|---|---|---|
| Single clean interrupt | Exact generator position | Second interrupt loses the save |
| Automatic checkpoint after crash | Position at last interval | Up to one interval of work lost |
| Forked session | Worker positions and fork count | Missing numbered worker files |
| Node session | Per-node position | Different nodes restored with wrong names |
| Changed configuration | Nothing useful | Position no longer matches stream |

Reading this table before a lab exercise prevents most mistakes. The single clean interrupt is the gold standard. An automatic checkpoint is acceptable but loses recent work. Forked and node sessions require file discipline. A changed configuration invalidates the checkpoint entirely, and the correct response is to start a fresh session rather than trying to repair the old one.

## Worked example of checkpoint reasoning

Suppose a wordlist session is interrupted after forty thousand candidates. The checkpoint records that position together with the wordlist path, the rule set name, the format, and the hash file path. On restore, John reopens the wordlist, reapplies the same rules, and advances to candidate forty thousand one. It reloads the hash file and uses the pot file to skip any hash already recovered.

Now suppose the rule set is edited before restore, adding two new rules at the top. The configuration still has the same name, but the sequence of candidates has changed. Advancing to candidate forty thousand one now lands on a different word. The run will complete, but the portion of the original stream between the new and old positions was never tested, and some candidates are tested twice. The result is not wrong in the sense of producing false recoveries, but it is incomplete and cannot be reported as a continuation of the original experiment.

The practical rule is simple: freeze inputs and configuration for the life of a session. If a change is needed, finish or abandon the current session, then start a new one with a new name.

## Detection engineering detail

A restore command in a process list implies a prior run. A responder who sees one should look for checkpoint and pot files, wordlists, and the original hash file. Timestamps on these artifacts establish a timeline of preparation and execution. Preserve them before cleanup.

The files themselves are small and easy to overlook during triage. A `.rec` file in a home directory or an unexpected pot file in a shared location can be the strongest evidence that offline guessing occurred. Correlate their creation times with access to credential stores and with unusual CPU activity on the host.

Remediation follows the standard pattern. Rotate credentials whose hashes may have been exposed, migrate weak storage formats, restrict and audit hash store access, and deploy multi-factor authentication. Lab users should also remove their own checkpoints and pot files after reporting so that recovered dummy passwords do not persist.

## Common errors

Session not found means the name or home directory has changed. List checkpoint files with `find` and confirm the exact name.

Restore starts from the beginning if the pot file was moved. Keep checkpoint and pot files together.

Passing `--fork` with `--restore` conflicts with the recorded fork count. Use only the restore option.

Restore completes with no recoveries after a file change. Verify that the wordlist, hash file, format, and configuration match the original run.

## Summary

Restore resumes a John session from its checkpoint and pot file. A single clean interrupt preserves the generator position; a double interrupt can lose it. Keep inputs and configuration unchanged, restore forked sessions without repeating worker options, and use the mechanism only within authorized lab exercises.

## References

- [John the Ripper command line options](https://www.openwall.com/john/doc/OPTIONS.shtml) - Openwall, current. Accessed 2026-11-25.
- [John the Ripper documentation index](https://www.openwall.com/john/doc/) - Openwall, current. Accessed 2026-11-25.
- [John the Ripper cracking modes](https://www.openwall.com/john/doc/MODES.shtml) - Openwall, current. Accessed 2026-11-25.
- [openwall/john source repository](https://github.com/openwall/john) - Openwall, current. Accessed 2026-11-25.
- [MITRE ATT&CK, T1110.002 Password Cracking](https://attack.mitre.org/techniques/T1110/002/) - MITRE, current. Accessed 2026-11-25.
- [NIST SP 800-63B, Digital Identity Guidelines](https://pages.nist.gov/800-63-3/sp800-63b.html) - NIST, current. Accessed 2026-11-25.
