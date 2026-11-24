---
title: Troubleshooting Hashcat
aliases:
  - Hashcat Errors
  - Hashcat Diagnostics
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

# Troubleshooting Hashcat

> [!info]+ Key idea
>
> Most Hashcat problems come from four areas: hardware and drivers, hash format and mode, candidate generation, and output or state files. Diagnose by stage, change one thing at a time, and verify with safe read-only commands.

> [!warning]+ Authorized use only
>
> All diagnostics here apply to hashes generated locally from dummy strings. Do not use troubleshooting steps to expand scope onto real systems.

## Introduction

A failing Hashcat job usually produces one of a few symptoms: no devices, no hashes loaded, no candidates, immediate exhaustion, no recovery despite a correct password, poor speed, or missing results. Each symptom maps to a stage of the pipeline described in [[Hashcat-Architecture]]. Working through the stages in order is faster than random experimentation.

This note organises diagnostics by symptom, explains the likely cause, and gives a safe command to confirm it. It also describes how to record a diagnosis so that the same problem can be recognised later.

## A diagnostic workflow

Follow this order:

Confirm the version with `hashcat --version`. Many problems are version differences in disguise.

Confirm hardware with `hashcat -I`. If no device appears, solve that before anything else.

Confirm the input with `hashcat --identify <hashfile>` and `--example-hashes` for the chosen mode.

Confirm the candidate stream with `--stdout`. This needs no hash file and no device work.

Confirm the planned size with `--total-candidates`.

Run a known-answer test with a generated hash whose password is in the dummy wordlist. If that fails, the problem is in the tool setup, not the target.

Only after these checks pass should you run a long job.

## Symptom: no devices found

Likely causes are a missing OpenCL installable client driver, a missing vendor runtime, or device permissions.

Check with `hashcat -I`. If a CPU platform appears but no GPU, the vendor runtime is missing. On Ubuntu, installing `ocl-icd-opencl-dev` and the appropriate driver package usually helps. In a virtual machine without passthrough, a CPU OpenCL runtime allows teaching exercises at lower speed.

If a device appears but access is denied, check group membership and device node permissions. Avoid running as root as a routine fix because it creates files owned by root.

Do not use `--force` to silence the warning. The official documentation cautions that it can produce incorrect results. Understand the warning first.

## Symptom: no hashes loaded

Likely causes are a wrong mode, a wrong input format, or hidden characters in the hash file.

Run `--identify` on the file. Compare the line with the output of `-m <mode> --example-hashes`. Check field order, separators, and salt placement.

Inspect the file with `cat -A` to reveal carriage returns or trailing spaces. A line copied from a web page may contain non-breaking spaces that the parser rejects.

Confirm the file has one target per line and that no header or comment lines are present. Mixed formats in one file cause some lines to be skipped.

## Symptom: no candidates generated

Likely causes are a wrong wordlist path, an empty list, a mask quoting problem, or skip and limit values.

Run the attack with `--stdout` and no hash file. If nothing is printed, check the path. If the output looks wrong, check quoting: masks must be in single quotes so that the shell does not expand question marks.

Inspect the wordlist with `cat -A`. A file created on Windows may have carriage returns that become part of candidates.

Check `-s` and `-l`. A skip value larger than the list produces an empty stream.

## Symptom: immediate exhausted state

The candidate stream was empty or fully skipped. Check `--total-candidates`, the wordlist path, the mask, and skip and limit options. A zero result explains the behaviour.

## Symptom: correct password present but no recovery

This is usually a wrong hash mode or a format mismatch. A line can parse successfully under the wrong mode and still never match.

Repeat `--identify` and the known-answer test. For salted modes, verify salt order by generating a digest locally with the exact construction. Modes such as `md5($pass.$salt)` and `md5($salt.$pass)` differ only in order.

Check whether rules are transforming candidates unexpectedly by inspecting with `--stdout`. A rule that changes case or appends characters can make the intended candidate absent.

Check the potfile. A candidate already present may be skipped or reported differently. Use a fresh `--potfile-path` for a clean test.

## Symptom: low or falling speed

Check the device with `-I` and the workload profile with `-w`. Verify that a CPU runtime was not selected by mistake.

Check `Hardware.Mon` in the status output. A rising temperature with a falling rate indicates throttling. Lower the workload profile and improve cooling.

Check the mode. A memory-hard KDF is inherently slower than a fast hash; the benchmark for one says nothing about the other.

Check rejected candidates. A high rejected count means candidates exceed the kernel length limit and are not being tested.

For fast hashes, check host-side generation. Large rule sets and slow wordlist storage can bottleneck the device. See [[Performance-Tuning]].

## Symptom: missing or unexpected results

`--show` reading nothing usually means the wrong mode or potfile path. Confirm both.

An outfile with unexpected fields usually means the wrong `--outfile-format` or separator. Check `-p`.

Permission errors on result files often come from an earlier run as root. Run Hashcat as a normal user and correct file ownership.

A stale result may come from an old potfile. Use a lab-specific potfile path for each exercise.

## Symptom: cannot restore a session

Check the session name with the status display or the session directory. Use a command such as `hashcat --restore --session=lab-session` to print the resume command before running it.

If the restore file is missing, a crash may have occurred between checkpoints or restore may have been disabled. If the printed command references the wrong path, the lab directory may have been renamed; edit the command before running.

## Version traps

Several confusing errors are really version differences. Mode 2 appears in older tutorials but is not listed in the 6.2.x help. Custom set slots beyond `?4` do not exist in 6.2.x. Character-class rules were added in 7.0.0. New modes such as PCFG and table attacks are not in the baseline. `--restore-position` and hash recipes are newer additions.

When a command fails with an unknown option or mode, check `-hh` on the installed machine before searching further.

## Recording a diagnosis

A useful troubleshooting record contains the version, the exact command, the hardware summary from `-I`, the identified mode, the candidate count, and the observed symptom. Record what you changed and the result of that change. Avoid pasting sample output from documentation; the value of a lab record is that it describes a real run.

## Security note

Troubleshooting often tempts a user to broaden a search: adding modes, wordlists, or targets. In an authorised lab this is fine as long as everything remains local and dummy. Outside the lab, broadening scope without permission is not acceptable. If a diagnostic step would involve a real verifier or account, stop.

## A symptom-to-cause reference

No device found points to drivers or device permissions. Use `-I`, install the OpenCL ICD and vendor runtime, and check group membership. Avoid `--force`.

No hashes loaded points to mode or format. Use `--identify` and `--example-hashes`, and inspect hidden characters with `cat -A`.

No candidates points to wordlist path, mask quoting, or skip and limit values. Use `--stdout`.

Immediate exhaustion points to an empty candidate stream. Confirm with `--total-candidates`.

Correct password not recovered points to a wrong mode, salt order, encoding, rule transformation, or potfile state. Repeat identification and a known-answer test with a fresh potfile path.

Falling speed points to thermal throttling or a host bottleneck. Check `Hardware.Mon` and the device selection.

Missing results point to a wrong mode or potfile path with `--show`, or a wrong format or separator with the outfile.

Cannot restore points to a wrong session name, moved files, or disabled restore. Print the command before running it.

## Read-only checks worth memorising

Four commands solve most problems without changing anything: `hashcat --version`, `hashcat -I`, `hashcat --identify <file>`, and `hashcat --stdout` with the attack inputs. Add `hashcat -m <mode> --example-hashes` for format questions and `--total-candidates` for stream size questions. None of these performs derivation against a target, so they are safe to run freely.

A fifth useful command is a known-answer test: generate a hash from a dummy password and confirm that a one-word list recovers it. If that fails, the problem is in the tool setup. If it succeeds, the problem is specific to the original target and can be investigated with the format checks.

## Worked diagnostic scenario

A learner reports that a job finished immediately with no recovery. First check the version and devices; both are fine. Check `--identify` on the hash file; the expected mode is reported. Check `--stdout` on the wordlist; it prints nothing. Check the file with `wc -l`, which reports zero lines. The wordlist was never written because of a shell redirection mistake. Recreate it and the job succeeds.

A second scenario: the wordlist is fine and candidates print correctly, but no recovery occurs. A known-answer test with a generated hash succeeds, so the tool is working. Comparing the generated target with the original line reveals a different salt order. Choosing the matching mode solves it. This shows why a known-answer test separates tool problems from target problems.

## Reporting a diagnosis

Record the version, exact command, hardware summary, identified mode, candidate count, symptom, each check performed, and the change that resolved it. This turns a one-off fix into reusable knowledge and helps a future reader recognise the same symptom.

## Option and version traps

An unknown option usually means a version difference. `-hh` shows the full help for the installed build. Options added after 6.2.x, such as hash recipes, restore-position controls, and extra custom set slots, will not exist on the baseline. Modes added after 6.2.x, such as PCFG, table, generic, and marker-based hybrid modes, will fail with a mode error.

Mode 2 appears in older tutorials but is not in the 6.2.x help. Character-class rules were added in 7.0.0. Reject rules work with `-j` and `-k` in current Hashcat rather than in rule files. When a rule appears to do nothing, test it with `--stdout` on the installed version.

Bridged modes in current releases are not part of the baseline. A documented example hash from the wiki may belong to a mode that does not exist in your version. Check before building a lab around it.

## Environment problems

Running Hashcat as root creates files owned by root, which causes permission errors for later runs as a normal user. Use a normal user for lab work and clean up any root-owned artefacts.

A potfile or session file in a shared directory may be unwritable. Check the path with `--potfile-path` and confirm ownership of the directory. A read-only home directory prevents all result writing.

A virtual machine without GPU passthrough needs a CPU OpenCL runtime. Without it, `-I` reports no usable device. Installing a CPU runtime allows slow but valid teaching exercises.

Antivirus or endpoint protection may block the executable or its file access. In a lab VM this is usually resolved by adding an exception for the lab directory; in a managed environment, seek approval rather than bypassing controls.

## Performance diagnosis in practice

Compare three numbers: the mode benchmark, the observed rate, and the rate with the simplest candidate stream. If the simple stream is fast and the real attack is slow, the generator or rules are the bottleneck. If both are slow, the device or mode is the limit. If the rate falls with time, check temperature.

Check `Rejected` in the status output. A high count means candidates are being discarded, so the effective coverage is lower than the candidate total suggests. Shorten the wordlist or remove appending rules.

Memory-hard modes need substantial RAM. If the machine swaps, performance collapses. Lower the memory cost for the lab and record the change.

## Verification checklist for any fix

After applying a fix, repeat the read-only checks: version, devices, identification, candidate stream, and candidate total. Then run the known-answer test. Only when that succeeds should you resume the original job. A fix that makes the tool start but not recover the known password is not a fix.

Record the symptom, each check, and the change that resolved it. This converts a one-off problem into a reusable diagnostic entry.

## Final checklist

Record the version, exact command, hardware summary, identified mode, candidate count, symptom, checks performed, and the change that resolved it. Repeat the read-only checks after every fix, then run a known-answer test before resuming the original job. A fix that starts the tool but does not recover the known password is not a fix.

## Closing perspective

The read-only checks are the most valuable tools in troubleshooting because they isolate a problem without changing the experiment. Version, devices, identification, example hashes, candidate stream, and candidate count answer most questions before any derivation begins. A known-answer test then separates a tool problem from a target problem. Building this habit makes every later exercise faster and more trustworthy, and it keeps all work inside the authorised lab.

## Final reminder

Never let troubleshooting become an excuse to widen scope. Adding a hash file, a wordlist, or a target outside the lab directory is not a diagnostic step. If a check requires real data, stop. Every technique described here works with hashes and words you generated, so there is no reason to leave the authorised environment.

## Last check

After resolving an issue, run the full read-only sequence once more from the top: version, devices, identification, example hashes, candidate stream, candidate total, and known-answer test. This confirms that no earlier change introduced a new problem. Record the final state so that the next exercise starts from a known-good configuration.

## Closing note on accuracy

A diagnosis is a claim about cause, so it needs the same evidence as a recovery. Record the symptom, each read-only check and its result, and the change that resolved it. A fix you cannot explain is a fix you cannot repeat, and an unexplained fix will return in the next exercise.

## Summary

Diagnose Hashcat problems by stage: version, hardware, hash format, candidate stream, candidate count, then execution. Use `-I`, `--identify`, `--example-hashes`, `--stdout`, and `--total-candidates` as safe read-only checks. A correct password that is not recovered usually means a wrong mode or format. Falling speed usually means throttling or host bottleneck. Record versions and observed values, and keep every diagnostic on locally generated dummy data.

## Related notes

- [[Hashcat-Architecture]]
- [[Hash-Modes]]
- [[Output-Formats-Hashcat]]
- [[Restore-Hashcat]]
- [[Performance-Tuning]]

## References

- [Hashcat Wiki — main page and FAQ](https://hashcat.net/wiki/doku.php?id=hashcat) — Hashcat Project, current as of 2026-11-25. Accessed 2026-11-25.
- [Hashcat FAQ](https://hashcat.net/faq/) — Hashcat Project, current. Accessed 2026-11-25.
- [hashcat source, src/usage.c, v6.2.6](https://github.com/hashcat/hashcat/blob/v6.2.6/src/usage.c) — Hashcat Project, 2023. Accessed 2026-11-25.
- [Hashcat issue tracker](https://github.com/hashcat/hashcat/issues) — Hashcat Project, current. Accessed 2026-11-25.
- [OpenCL specification](https://registry.khronos.org/OpenCL/) — Khronos Group, current. Accessed 2026-11-25.
