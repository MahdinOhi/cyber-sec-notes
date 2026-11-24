---
title: Session Management in Hashcat
aliases:
  - Hashcat Sessions
  - --session Option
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

# Session Management in Hashcat

> [!info]+ Key idea
>
> A Hashcat session is a named run with its own status and restore files. Naming sessions lets several jobs coexist, prevents one run from overwriting another's progress, and makes a long attack resumable.

> [!warning]+ Authorized use only
>
> All sessions here process hashes generated locally from dummy strings. Never use session features to manage attacks on systems or verifier strings you do not own.

## Introduction

By default Hashcat uses the session name `hashcat`. Every run writes files based on that name, so a second run can overwrite the restore data of the first. For short labs this is harmless. For a long job, or when several jobs run in parallel, it is a real problem.

`--session` assigns a name. The tool then uses that name for the restore file and for the status display. The session name appears in the first line of the status screen, which makes it easy to confirm which job you are watching.

Sessions are a host-side feature. They do not change the candidate stream or the hash mode. They simply separate the bookkeeping of different runs.

## When to use a named session

Use a session when a run may take more than a few minutes. A named session allows you to stop the job and resume it later without losing position.

Use a session when running several attacks in parallel, for example one Straight attack and one mask attack against different generated hash files. Without distinct names, their restore files collide.

Use a session in automation. A supervisor script can start a named run, poll its status, and resume it with a known command. The name becomes the stable identifier for the job.

Use a session when documenting a lab. Referring to a named session in a report is clearer than referring to "the run we did yesterday."

## Starting and observing a session

Create a generated target and a dummy wordlist:

```bash
python3 -c "import hashlib; print(hashlib.md5(b'lab-only-dummy-1').hexdigest())" > lab-session.hash
printf 'alpha\nlab-only-dummy-1\nbravo\n' > lab-session.txt
```

Start a named run:

```bash
hashcat -m 0 -a 0 lab-session.hash lab-session.txt \
  --session=session-demo --status --status-timer=5
```

`--status` enables the status display. `--status-timer=5` sets the update interval in seconds. The first status line shows `Session..........: session-demo`, confirming the name.

While the run is active, the status screen shows the current status, progress, speed, and restore point. Pressing `s` shows status, `p` pauses, `r` rewinds, `a` advances, `b` bypasses a checkpoint, `c` writes a checkpoint, `f` finishes, and `q` quits. These interactive keys are listed in Hashcat's help and wiki documentation.

Press `q` to quit a long run. The restore file is written so that the job can be continued.

## Resuming and inspecting

The simplest resume uses `--restore`:

```bash
hashcat --restore --session=session-demo
```

This prints the command needed to continue the named session rather than launching it. The printed command can be reviewed before running. [[Restore-Hashcat]] explains the restore mechanism in detail.

To run multiple sessions at once, start each with a different name and a different hash file. Each session has its own files, so progress is independent. Be aware that two sessions competing for the same GPU will each run slower; the total throughput does not increase. Using `-d` to assign different devices is possible when the machine has several.

## Session files and locations

Hashcat stores session files in its home or session directory, typically under the user's home directory. The exact path depends on the platform and version. Files created by a session include a restore file and, in some cases, a status file. The potfile is shared across sessions by default, because it is a global record of recovered candidates.

A lab-specific potfile path can be set with `--potfile-path`, which keeps results isolated between exercises. This is useful when you want a clean demonstration where a candidate is rediscovered rather than skipped because it is already in the potfile.

`--session` names must be filesystem-safe. Use letters, digits, and hyphens. Avoid spaces and path separators.

## Automation patterns

A safe supervisor script starts a named session with a fixed workload profile and status timer, then monitors the status file. It should record the version, mode, attack, candidate count, and session name in a log. It should refuse to start if the input hash file is outside the lab directory.

Use `--runtime` to bound a run. The option accepts a number of seconds after which the session stops. Combined with a named session, this makes repeatable experiments possible: run for a fixed time, record the progress, then resume if needed.

Use `--status-json` or `--machine-readable` when a script needs to parse status. Plain text status output is designed for humans and may change format between versions.

## Troubleshooting

Session name not shown: confirm `--session` was placed before the positional arguments or in a position the parser accepts. Check `--help` for syntax.

Cannot resume: the restore file may be missing or the session name may differ. List the session directory and check the names.

Two sessions interfere: they may share a potfile or device. Use distinct session names and decide whether a shared potfile is appropriate.

Immediate restore: a crashed session may restore to the last checkpoint. This is expected; the checkpoint interval is a trade-off between safety and overhead.

Stale session files: delete them at the end of a lab so that a future run does not resume an old exercise accidentally.

## Security analysis

Session management is operational rather than offensive. Its security value is that it makes long authorised audits reliable and their evidence reproducible. A well-named session with recorded parameters lets a reviewer reconstruct what was tested.

The risk is accidental scope creep: a resumed session might be pointed at a different hash file, or a stale session might be confused with a current one. Verify the target path and mode before resuming. Keep session files in a lab directory and clean them up.

## Session lifecycle in detail

A session begins when Hashcat starts with a name and creates its bookkeeping files. During the run, status and restore data are updated. If the run is paused with the interactive key, the session remains active and can be continued in the same process. If the process exits, the restore file preserves the position for a later resume.

When all targets are recovered or the candidate stream is exhausted, the session reaches a terminal state. The files remain on disk until cleaned up. Keeping completed session files around is harmless for a single exercise but confusing when many exercises accumulate, because an old session name may be mistaken for a current one.

The potfile is shared across sessions unless you set a lab-specific path. This is usually desirable in production because recovered results should not be duplicated, but it can make lab results confusing. Use an isolated potfile path per exercise when you want clean evidence.

## Interactive controls

The status screen accepts single-key commands. `s` displays status, `p` pauses, `r` rewinds, `a` advances, `b` bypasses a checkpoint, `c` writes a checkpoint, `f` finishes the remaining work, and `q` quits. These are documented in Hashcat's help and wiki. `p` is useful when another process needs the device briefly; `c` is useful before an expected interruption.

`--status-timer` sets how often the display refreshes. A shorter interval gives finer progress information but adds a small overhead. Five seconds is a reasonable lab setting.

## Parallel sessions and device sharing

Two named sessions can run at the same time, each with its own files. They do not interfere with bookkeeping, but they compete for the same device unless you assign different devices with `-d`. Running two fast-hash jobs on one GPU usually produces roughly the same total throughput as one job, with each running half as fast. The benefit of parallel sessions is organisational, not performance.

When several devices are available, assign one per session and compare rates. Record the device number in the report. Mixing devices in one session is possible but less predictable.

## Validation and reporting

Record the session name, the exact command, the version, the hash mode, the attack, the candidate total, and the workload. Note the status at the end and the recovered count. Use `--show` and `--left` to verify results. If the session was resumed, preserve the printed restore command.

A report that refers to a session by name is clear, but the name alone is not evidence. Include the parameters so that a reviewer can reconstruct the job.

## Common misconceptions

A session is not a potfile. It records position and state, not recovered candidates.

The default session name is `hashcat`. Two unnamed runs share bookkeeping files.

Changing the hash file after a session starts does not update the session. Start a new session for a new target.

A paused session is not a finished session. It still holds device state.

Session files are local artefacts. They are not portable between machines in a guaranteed way.

## Advanced automation

A supervisor script can create one session per exercise, use a unique potfile path, bound runtime with `--runtime`, and capture status through a structured output option. It should validate that all input paths are inside the lab directory before starting. On failure, it should print the restore command, verify it, and relaunch.

This pattern makes a set of exercises reproducible: each has a name, a fixed duration, and a recorded result. It also makes cleanup straightforward, because all artefacts follow a predictable naming scheme.

## Files created by a session

A session produces several artefacts. The restore file records the candidate position and the options needed to resume. A log file may be written unless logging is disabled. The potfile is shared unless a lab-specific path is set, and the outfile is written only if `-o` was supplied. Each has a different role and a different retention requirement.

For a lab exercise, place all of these in a dedicated directory with a name derived from the session. This makes cleanup trivial and prevents an old session from interfering with a new one. Remove the whole directory at the end of the exercise, keeping only the report.

In an authorised audit, preserve all artefacts as evidence. The restore file and command record show exactly what was run; the potfile and outfile show what was found. Losing any of them weakens the audit trail.

## Session naming conventions

A good session name is short, unique, and descriptive: the exercise name plus a date or index works well. Use only letters, digits, and hyphens, because the name becomes part of a filename. Avoid spaces and path separators.

Avoid reusing a name for a different target. A stale restore file under a familiar name is a common source of confusion, because a resume may continue the wrong job. If you must reuse a name, delete the old session files first.

## Observing a running session

The status screen shows the session name on the first line. Confirm it before interpreting any other field. `Status` reports Running, Paused, Exhausted, or Cracked. `Progress` shows how much of the candidate stream has been tested. `Restore.Point` shows the saved position. `Speed` shows the current rate per device.

`--status-timer` sets the refresh interval. A five-second interval is convenient for lab work; a shorter interval adds negligible overhead but makes the screen busy. `--status-json` supports a script that wants to record progress.

Interactive keys let you pause, checkpoint, rewind, advance, or quit. Use `c` before an expected interruption so that the restore point is recent.

## Common misconceptions

A session is not a separate process boundary; it is a set of files and a name.

The default name `hashcat` means two unnamed runs share files.

A paused session still holds device state and is not finished.

Changing the hash file does not update an existing session.

Session files are not portable across machines in a guaranteed way.

## Final checklist

Use a short, unique, filesystem-safe name for every run. Record the name, exact command, version, mode, attack, candidate total, and workload. Preserve any restore command you used. Verify results with `--show` and `--left`, then remove the session files when the report is complete. A session name alone is not evidence; the parameters recorded with it are.

## Closing perspective

Naming a session is a small act that makes a job accountable. It gives the run an identity in the status display, separates its files from other work, and provides a handle for resumption and reporting. In an authorised audit, the session name ties the evidence together. In the lab, it keeps exercises from blending into one another. Use it consistently and record it with every result.

## Final reminder

A session is a local artefact with a finite purpose. Use a clear name, record the command, verify with `--show` and `--left`, and delete the files when the exercise is complete. Keeping stale sessions around eventually causes an old job to be mistaken for a current one, which is a scope risk as well as an inconvenience.

## Last check

List the session directory at the end of a lab and confirm that every file corresponds to a session you recognise. Remove the ones belonging to finished exercises. This prevents a future run from resuming a job you no longer intend to perform.

## Closing note on accuracy

The session name links the command, the status, the restore data, and the result. If a report names a session, all of those artefacts should agree. A session whose files were deleted cannot be verified later, so preserve them until the report has been reviewed, then remove them together.

## Final word

Keep the session name, command, and final status together in the report. A reader who has those three items can tell exactly which run produced the result and whether it finished cleanly.

## Note on reuse

Do not resume a session whose purpose you cannot state in one sentence. If the name no longer means anything, start a fresh run with a new name and clean up the old files. This keeps the lab record unambiguous and avoids continuing a job outside its intended scope.

## Summary

A named session separates the bookkeeping of Hashcat runs. Use `--session` for long jobs, parallel jobs, automation, and documentation. Observe progress with `--status` and `--status-timer`, pause or checkpoint with the interactive keys, and resume with `--restore`. Keep session files in the lab directory and clean them up. Keep every target hash local and dummy.

## Related notes

- [[Restore-Hashcat]]
- [[Potfile]]
- [[Benchmarking]]
- [[Troubleshooting-Hashcat]]

## References

- [Hashcat Wiki — main page, status output and restore file](https://hashcat.net/wiki/doku.php?id=hashcat) — Hashcat Project, current as of 2026-11-25. Accessed 2026-11-25.
- [hashcat source, src/usage.c, v6.2.6](https://github.com/hashcat/hashcat/blob/v6.2.6/src/usage.c) — Hashcat Project, 2023. Accessed 2026-11-25.
- [Hashcat GitHub repository](https://github.com/hashcat/hashcat) — Hashcat Project, current. Accessed 2026-11-25.
- [Hashcat FAQ](https://hashcat.net/faq/) - Hashcat Project, current. Accessed 2026-11-25.
- [NIST SP 800-63B: Digital Identity Guidelines](https://pages.nist.gov/800-63-3/sp800-63b.html) - NIST, June 2017, with later updates. Accessed 2026-11-25.
