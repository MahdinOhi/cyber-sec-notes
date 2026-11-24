---
title: Restoring Hashcat Sessions
aliases:
  - Hashcat Restore
  - --restore Option
tags:
  - linux
  - hashcat
  - tool
  - command-reference
type: command-reference
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Restoring Hashcat Sessions

> [!info]+ Key idea
>
> Hashcat writes restore data during a run so that an interrupted attack can resume from a checkpoint. `--restore` prints the command needed to continue a named session, which lets you review the command before launching it.

> [!warning]+ Authorized use only
>
> Restored sessions here process hashes generated locally from dummy strings. Verify the target file and mode before resuming any session.

## Introduction

Long attacks can be interrupted by a reboot, a power cut, a thermal abort, or a deliberate pause. Restarting from the beginning wastes the work already done. Hashcat addresses this with restore files that record the position in the candidate stream and the state needed to continue.

The 6.2.x help output lists `--restore`, `--restore-disable`, and `--restore-file-path`. A newer option for taking only the position from a restore file appears in current releases; check the installed help before using it.

Restore data is separate from the potfile. The potfile records recovered candidates; the restore file records where the attack had reached. Confusing the two is a common mistake.

## How restore works

During a run, Hashcat periodically writes a restore file. The interval is a trade-off: frequent writes lose little work but add overhead, while infrequent writes are cheaper but lose more progress after a crash. Interactive checkpoints can be forced with the `c` key in the status screen.

The file records the candidate generator's position. For a wordlist attack this includes the word index and, if rules are applied, the rule index. For a mask attack it includes the counter state. For increment mode it includes the current length. The tool also records the options needed to reconstruct the attack so that the resumed run uses the same mode, attack, and inputs.

On restore, Hashcat reads the file and prints the command line it represents. This design is deliberate: it lets the operator inspect exactly what will run. The printed command is not executed automatically by `--restore` in the 6.2.x baseline; it is displayed so you can review and run it.

## Practical lab walkthrough

Create a generated target and a longer dummy wordlist so that a pause is possible:

```bash
python3 -c "import hashlib; print(hashlib.md5(b'lab-only-dummy-1').hexdigest())" > lab-restore.hash
python3 - <<'PY' > lab-restore.txt
for i in range(20000):
    print(f"dummy{i}")
print("lab-only-dummy-1")
PY
```

Start a named session:

```bash
hashcat -m 0 -a 0 lab-restore.hash lab-restore.txt \
  --session=restore-demo --status --status-timer=5
```

While it runs, press `q` to quit. The tool writes restore data on exit.

Print the restore command:

```bash
hashcat --restore --session=restore-demo
```

The output is a command line referencing the same hash file, wordlist, mode, attack, and session. Read it carefully. If it refers to a different path than expected, stop and investigate before running.

Run the printed command to continue. The status display should show progress resuming near the point where you stopped. Because the target word is at the end of the list, the resumed run should recover it.

## Restore options

`--restore` prints the resume command for a session. It does not change the hash file.

`--session` selects which session to restore. If omitted, the default session name is used.

`--restore-file-path` points to a specific restore file. This is useful when session files have been moved or when you want to restore a particular checkpoint.

`--restore-disable` stops writing restore data. This is appropriate for very short labs where the overhead is unnecessary, but it removes the ability to resume.

`--potfile-path` is often set alongside restore so that a lab exercise uses an isolated result store. This does not affect the restore file itself.

## Understanding restore fields

The official wiki documents a restore-file format that includes status fields such as the restore point and sub-position. The status screen shows `Restore.Point` as a fraction of the candidate space and `Restore.Sub` for per-device sub-positions. These values tell you how far the attack progressed.

A restore point expressed as a small fraction of a huge keyspace is normal; it does not mean the attack failed. A restore point that jumps backward after a crash is also normal, because the file records the last checkpoint rather than the exact moment of interruption.

## Troubleshooting

No restore command printed: the session name may be wrong, or restore was disabled. Check the session directory.

Restored command uses wrong paths: session files may have been moved, or the lab directory was renamed. Edit the command before running.

Immediately exhausted after restore: the generator may have reached the end before the interruption, or a skip or limit option may have been recorded. Check the status output.

Restore file missing after a crash: a hard power loss may occur between checkpoint writes. Reduce the checkpoint interval if the lab requires it.

Conflicting potfile entries: a candidate already in the potfile may not be reported again. Use an isolated potfile path for a clean demonstration.

## Security analysis

Restore is an operational control with a security dimension: it makes an authorised audit reproducible and prevents wasted effort. It also creates files that contain information about the attack, including input paths and candidate positions. Treat session files as lab artefacts and clean them up.

The main risk is scope confusion. A stale restore command may reference a hash file that has since been replaced. Always read the printed command and confirm the target before running it.

## The role of checkpoints

Restore data is written periodically rather than continuously. The interval is a compromise: writing after every candidate would be accurate but would dominate runtime, while writing rarely reduces overhead but loses more work after a failure. Hashcat chooses an interval based on the attack and the device, and the `c` key in the status screen lets you force a checkpoint at a convenient moment.

A restore point is therefore a position near where the attack stopped, not necessarily the exact last candidate tested. A small backward jump after a crash is normal. The status field `Restore.Point` shows the position as a fraction of the keyspace, and `Restore.Sub` shows finer per-device positions. A small fraction of an enormous keyspace is not evidence of failure.

Checkpoint frequency becomes more important for slow hash modes, where each lost hour represents significant work. For fast hashes the loss is usually trivial. In a lab, the default interval is fine; the concept matters when planning a long authorised exercise.

## What the restore file contains

The restore file records enough state to reconstruct the attack: the options that were used, the input paths, the hash mode, the attack mode, and the position of the candidate generator. For a wordlist attack this includes the word index and the rule index. For a mask attack it includes the counter state and, in increment mode, the current length.

Because the file contains paths and options, it is informative about the attack. In a lab that is harmless. In a real engagement it is evidence and should be preserved with the report.

The 6.2.x help output lists `--restore`, `--restore-disable`, and `--restore-file-path`. A newer option that takes only the position from a restore file appears in current releases. Check `-hh` before using an option from recent documentation.

## Detailed resume procedure

The safe sequence is to print, inspect, then run.

Print the resume command:

```bash
hashcat --restore --session=restore-demo
```

Read the printed command carefully. Confirm the hash file path, wordlist path, mode, attack, and session name. A mismatch means the session files were moved or the wrong session was selected.

If the command is correct, run it. The tool should begin near the recorded restore point. The status display confirms the session name and progress.

If the command is wrong, do not run it. Either correct the paths manually or move the session files back to their expected location. A resumed attack with the wrong input is worse than a fresh start because it may silently test the wrong candidates.

For a specific checkpoint file, use `--restore-file-path`:

```bash
hashcat --restore --restore-file-path=lab-session.restore
```

## Interaction with the potfile

The restore file and the potfile are independent. A resumed attack consults the potfile, so a candidate recovered before the interruption is not reported again. This is usually what you want, but it can confuse a lab demonstration where you expect to see the same recovery twice.

Use a lab-specific potfile path when practising restore so that you control the result. If you want to observe the recovery again after resuming, use a fresh potfile path; but then the recovered count will include candidates found before the interruption because the hash file still contains them.

The potfile is written incrementally, so candidates recovered before a crash survive even if restore data is slightly stale. The two files together give a complete picture of a run.

## Automation considerations

A supervisor script can use named sessions and `--restore` to implement resilient long-running jobs. The script should start a session with a known name, monitor status through a structured output option, and on failure print the restore command, validate its paths against an allowlist, and then relaunch.

The path validation step is important. A restored command that points outside the lab directory would be a scope violation. Refuse to resume if the printed command references an unexpected path.

`--runtime` bounds each segment of the job, which makes restarts predictable. The script can loop: run for a fixed duration, check whether the target is recovered, and resume if not.

## Troubleshooting deeper

No restore command printed usually means the session name is wrong or restore was disabled. List the session directory and compare names.

A restore command with wrong paths means the files were moved or the directory renamed. Edit the command before running.

Immediate exhaustion after restore can mean the generator had already reached the end, or that a skip or limit value was recorded. Inspect the printed command for those options.

A missing restore file after a hard power loss is possible if the crash occurred before a checkpoint. Reduce the interval only if the lab genuinely requires it; there is no supported way to set an arbitrary interval in the 6.2.x baseline.

Conflicting potfile entries are resolved by using an isolated potfile path for each exercise.

## Security and scope

Restore makes a long attack reliable, which is valuable in an authorised audit. It also creates a file that records the attack configuration, so preserve it as evidence when relevant and destroy it at the end of a lab.

The main risk is resuming the wrong job. Always read the printed command and confirm the target and mode. Never resume a session whose origin you cannot account for, because it may have been created against a target outside your scope.

## Worked interruption scenario

Start a named session against a generated hash with a wordlist of a few tens of thousands of dummy entries. Let it run long enough to build progress, then quit with the status key. The tool writes restore data on exit.

Print the restore command and compare it with the original command. The paths, mode, attack, and session name should match; the principal difference is the addition of the restore behaviour. This comparison is a useful teaching moment because it shows that restore is about position, not about changing the attack.

Launch the printed command and observe that progress resumes near the previous point. If the target password is near the end of the wordlist, the resumed run should recover it. Use `--show` with a lab-specific potfile path to confirm.

Now deliberately change one thing: move the wordlist to a different filename and try to restore. The printed command still refers to the old path and will fail or use the wrong input. This demonstrates why paths must be validated before resuming.

## Common misconceptions

A restore file is not a potfile. The potfile records what was recovered; the restore file records where the generator was. Confusing them leads to expecting `--restore` to display results, which it does not.

Restoring does not restart the device from scratch in a way that guarantees identical timing. It resumes the candidate stream. The rate may differ if the machine is under different load or thermal conditions.

`--restore` prints a command rather than executing the attack in the 6.2.x baseline. Reading the printed command is a feature, not an extra step to skip.

A crash does not necessarily corrupt the restore file. Because writes are periodic, the file contains the last consistent checkpoint. A small backward jump is expected.

Restore data is not portable between versions in a guaranteed way. After upgrading Hashcat, prefer to finish old jobs rather than resuming them across a major version change.

## Recording restore evidence

For an authorised exercise, keep a copy of the original command, the printed restore command, and the status output before and after resumption. This establishes that the resumed job used the same inputs and only continued the candidate stream. Store these alongside the potfile and outfile as part of the run record.

In the lab, the same habit makes a report credible. It also helps when a run is interrupted by a thermal abort: the record shows exactly where it stopped and how it was continued.

## Verification checklist

After a resumed run, confirm that the session name in the status output matches the one you intended, that the candidate stream continued rather than restarted, and that `--show` reports the recovered generated hashes. If the progress value is lower than the saved restore point, the resume may have used the wrong file. Stop and re-check the printed command before continuing.

Record the original command, the printed restore command, and the final status in the lab report. Those three artefacts establish that the interruption and continuation were handled correctly.

## Final checklist

Always print the restore command before running it, and confirm the paths and mode. Keep the original command, the restore command, and the final status together as evidence. Use a lab-specific potfile path and session name so that a resumed job can be attributed correctly. Delete session files when the exercise ends.

## Closing perspective

Resilience is valuable in a long authorised audit, but it also makes scope discipline important. A restored job is still the same job, with the same target and the same boundaries. Reading the printed command before running it is the small habit that prevents a stale session from becoming an unintended action. Keep that habit in every exercise, even with dummy data.

## Summary

Hashcat records restore data so interrupted attacks can continue. Use `--session` to name runs, `--restore` to print the resume command, and `--restore-file-path` for a specific file. Review the printed command before executing it, and keep session and potfile paths lab-specific. Restore data is separate from the potfile, and checkpoint frequency is a trade-off between overhead and lost work.

## Related notes

- [[Session-Management-Hashcat]]
- [[Potfile]]
- [[Troubleshooting-Hashcat]]
- [[Benchmarking]]

## References

- [Hashcat Wiki — main page, restore file and status output](https://hashcat.net/wiki/doku.php?id=hashcat) — Hashcat Project, current as of 2026-11-25. Accessed 2026-11-25.
- [hashcat source, src/usage.c, v6.2.6](https://github.com/hashcat/hashcat/blob/v6.2.6/src/usage.c) — Hashcat Project, 2023. Accessed 2026-11-25.
- [Hashcat GitHub repository](https://github.com/hashcat/hashcat) — Hashcat Project, current. Accessed 2026-11-25.
- [Hashcat FAQ](https://hashcat.net/faq/) - Hashcat Project, current. Accessed 2026-11-25.
- [NIST SP 800-63B: Digital Identity Guidelines](https://pages.nist.gov/800-63-3/sp800-63b.html) - NIST, June 2017, with later updates. Accessed 2026-11-25.
