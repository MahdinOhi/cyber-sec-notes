---
title: Hashcat Overview
aliases:
  - hashcat
  - Advanced Password Recovery
tags:
  - linux
  - hashcat
  - tool
  - authorized-lab
type: tool
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Hashcat Overview

> [!info]+ Key idea
>
> Hashcat is an offline password recovery tool that generates candidate passwords and tests them against verifier strings using CPUs, GPUs, and other accelerators. It supports many hash formats and attack modes, and every exercise in this vault uses hashes generated locally from dummy strings.

> [!warning]+ Authorized use only
>
> Hashcat is dual-use software. Use it only on verifier strings you generated yourself or on systems for which you have explicit written permission. Never use real credentials, breached databases, or hashes obtained from someone else's system. All examples here use locally generated test hashes and dummy wordlists.

## Introduction and purpose

Hashcat describes itself as an advanced password recovery tool. It takes a list of verifier strings, generates candidate passwords, derives a value for each candidate using the selected algorithm, and records any match. The word recovery is deliberate: the same engine can restore a forgotten password to a file you own or test the strength of verifiers in an authorised audit.

The tool matters because it turns the theoretical cost model of password guessing into something measurable. An organisation can decide whether its chosen verifier is strong enough by generating a few test hashes, running a controlled attack, and observing the guess rate. A learner can see the difference between a fast hash and a memory-hard KDF directly rather than by reading a formula. That educational value is why Hashcat appears in this textbook.

Hashcat does not decrypt data in the general sense. For most of its modes it performs a search: derive, compare, repeat. For a smaller set of modes it performs a known-plaintext key recovery against an encrypted structure. In both cases it needs the target material in a specific textual format, and in both cases it needs a source of candidates.

## History and project status

Hashcat began as a CPU-based tool known today as hashcat-legacy. A separate project, oclHashcat, added GPU support through OpenCL. The two were later merged into a single tool called hashcat, which uses a common backend to run the same kernels on different hardware. The project is released under the MIT licence.

The official wiki, accessed on 2026-11-25, lists the current release as 8.0.0 and points to the project's homepage, forum, wiki, GitHub repository, issue tracker, and the companion hashcat-utils collection. This vault uses 6.2.x as its documented baseline, following the style guide. The two differ in attack mode numbering and in some newer options. Every command in this series should be checked against the installed version with `hashcat --version` and `hashcat -hh`. Treat the official wiki as authoritative for the version you actually run.

The project is actively maintained. New hash modes, backend improvements, and candidate generators appear over time. That is a strength, but it means that a command copied from an old guide may fail or behave differently. Record the version used in any lab report.

## Official resources

- Homepage: https://hashcat.net/hashcat/
- Wiki: https://hashcat.net/wiki/
- Source repository: https://github.com/hashcat/hashcat/
- Issue tracker: https://github.com/hashcat/hashcat/issues
- Support forum: https://hashcat.net/forum/
- Supplemental utilities: https://github.com/hashcat/hashcat-utils

These are the primary sources used throughout this note series. References to attack modes, workload profiles, and output formats are taken from them.

## Installation and dependencies

On Ubuntu 24.04, Hashcat is available from the distribution repositories:

```bash
sudo apt update
sudo apt install hashcat
hashcat --version
```

On Kali Linux 2025.x it is included by default. Check with `hashcat --version` rather than assuming. Building from source is possible but unnecessary for a learning lab; the packaged version is sufficient and reproducible.

Hashcat needs a compute backend. On Linux this is usually OpenCL, with CUDA available for NVIDIA cards. The tool ships with support for several backends and selects one at startup. To check what the machine provides:

```bash
hashcat -I
```

This prints backend information: the platforms detected, the devices found, their memory and compute units, and the driver versions. A common lab problem is that no devices are listed because the OpenCL ICD or the vendor driver is missing. Installing `ocl-icd-opencl-dev`, mesa utilities, or the appropriate NVIDIA package on Ubuntu usually resolves it. In a virtual machine without GPU passthrough, Hashcat can still run on the CPU through a CPU OpenCL runtime, but it will be much slower.

Hashcat also writes files at runtime: a potfile of recovered candidates, a session restore file, and a log file. These are created in the user's home directory by default. Run the tool as a normal user, not as root, unless there is a specific reason; running as root can create files owned by root and cause permission problems later.

## Architecture at a glance

The tool separates four concerns: input parsing, candidate generation, derivation kernels, and result handling.

Input parsing reads the hash file and determines the hash mode. Each line is parsed into the fields the selected mode expects: digest, salt, iteration count, and so on. `--identify` lists modes that appear to match the input, while `-m` selects one explicitly.

Candidate generation produces passwords from wordlists, masks, rules, or combinations. The host CPU usually builds candidates and batches them for the device, though some modes use a device-side generator. Attacking with `--stdout` prints candidates without touching a hash file, which is the safest way to validate a command.

Derivation kernels run on the selected compute devices. Each kernel implements one hash mode and performs the derivation and comparison. Kernel selection is automatic based on the mode and the device; `Kernel.Feature` in the status output shows whether an optimised kernel is in use.

Result handling writes recovered candidates to the potfile and optionally to an outfile, updates the status display, and maintains restore data so that a session can be resumed.

```mermaid
flowchart TD
    HF["Hash file"] --> PARSE["Parse and identify"]
    WL["Wordlists masks rules"] --> GEN["Candidate generator"]
    PARSE --> KERN["Derivation kernel"]
    GEN --> KERN
    KERN --> CMP["Compare with targets"]
    CMP --> POT["Potfile"]
    CMP --> OUT["Outfile"]
    CMP --> STAT["Status display"]
    CMP --> RES["Restore data"]
```

The diagram explains why the tool is fast: candidate generation and derivation are decoupled from result handling, and the same kernel can process many targets at once. It also shows why the potfile matters: it is the persistent record of what was found.

## Important command-line options

The following table groups the options used most often in this series. The descriptions match the 6.2.x help output; check `-hh` on your version.

| Option | Purpose |
|---|---|
| `-m`, `--hash-type` | Select the hash mode number |
| `-a`, `--attack-mode` | Select the attack mode number |
| `-I`, `--backend-info` | Show compute platforms and devices |
| `-d`, `--backend-devices` | Restrict execution to listed devices |
| `-D`, `--opencl-device-types` | Select CPU, GPU, or other device types |
| `-w`, `--workload-profile` | Choose a performance profile from 1 to 4 |
| `-n`, `-u`, `-T` | Manually tune kernel acceleration, loops, and threads |
| `-b`, `--benchmark` | Benchmark selected hash modes |
| `-o`, `--outfile` | Write recovered results to a file |
| `--outfile-format` | Choose which fields appear in the outfile |
| `--potfile-path`, `--potfile-disable` | Control the potfile location or disable it |
| `--session`, `--restore` | Name and resume a session |
| `--show`, `--left` | Display cracked or uncracked entries from the potfile |
| `--remove` | Remove cracked hashes from the input file |
| `--status`, `--status-timer` | Enable and time the status display |
| `-r`, `-j`, `-k` | Apply rule files or single rules |
| `-1` to `-4` | Define custom character sets |
| `-i`, `--increment` | Enable incrementing mask lengths |
| `-s`, `-l` | Skip and limit candidates |
| `--stdout` | Print candidates instead of cracking |
| `--identify`, `--example-hashes` | Identify input or show format examples |
| `--force` | Ignore warnings, with a correctness risk |

`-m` and `-a` are the two most important. Getting either wrong wastes the entire run. `--identify` and `--example-hashes` exist to prevent that mistake. `--force` deserves a warning: it suppresses driver and device warnings, and Hashcat's own documentation cautions that it may produce incorrect results. Use it only after you understand the warning.

## A first lab workflow

The sequence below assumes a disposable VM and a generated test hash. It demonstrates identification, validation, execution, and result inspection without any real credential.

Generate a digest for a dummy string and write it to a file:

```bash
printf 'lab-only-dummy-1' | sha256sum | cut -d' ' -f1 > lab-sha256.hash
cat lab-sha256.hash
```

The printed value comes from your own machine, so it is always correct. Identify which modes could apply:

```bash
hashcat --identify lab-sha256.hash
```

The tool reports one or more candidate modes. For a bare SHA-256 digest the expected mode is 1400 in the current mode lists, but confirm with `--identify` and `-hh` on your version rather than relying on memory.

Create a dummy wordlist and check candidates before running:

```bash
printf 'alpha\nlab-only-dummy-1\nbravo\n' > lab-words.txt
hashcat -a 0 --stdout lab-words.txt
```

Then run the attack:

```bash
hashcat -m 1400 -a 0 lab-sha256.hash lab-words.txt --status
```

The status display shows fields described later in this series. On success the potfile gains an entry and the status line reports the recovered candidate. In a lab report, describe the fields you actually saw rather than pasting a sample output block from documentation.

Inspect results with:

```bash
hashcat -m 1400 lab-sha256.hash --show
```

`--show` compares the hash list with the potfile and prints the recovered entries. It does not recompute anything. Clean up the generated files when the exercise ends.

## Output formats and status

Hashcat writes recovered candidates to the potfile in a mode-specific format, generally a separator followed by the derived value and the candidate. The potfile is described in [[Potfile]].

The outfile can contain different fields selected by number: the hash with salt, the plain candidate, its hexadecimal representation, the crack position, and absolute or relative timestamps. These are documented in [[Output-Formats-Hashcat]].

The status display includes the session name, status, hash mode, target, start and estimated times, kernel feature, guess base and mask, queue position, per-device speed, recovered counts, progress, rejected candidates, restore point, and hardware monitoring values. `Exhausted` means the attack completed without recovering everything; it is not an error. `Cracked` means all targets were recovered.

## Automation

Hashcat is designed to be scripted. A typical automation wraps the tool with a named session, a fixed workload profile, a status timer, and a machine-readable status option so that a supervisor can parse progress. The `--status-json` and `--machine-readable` options support this. Use `--runtime` to cap a run and `--restore` to print the command that resumes it.

A safe automation reads only generated hash files and dummy wordlists from a controlled directory. It should refuse to run if the input file lies outside that directory, which prevents an accidental target on real data. Logs should record the version, mode, attack, workload, and candidate count.

## Security limitations and defensive considerations

Hashcat cannot attack a verifier whose pepper is unknown to the attacker, and it becomes impractical against a memory-hard KDF with strong parameters. It cannot recover a password that is not in the candidate stream. It cannot defeat multi-factor authentication, because a recovered first factor is not enough. These limitations are the defensive lessons of the whole domain.

The tool also has operational risks. GPU workloads draw significant power and generate heat; a lab machine needs adequate cooling and a temperature abort setting. Running as root creates files with the wrong ownership. Using `--force` to silence a warning can hide a real driver problem and produce false negatives.

Defensively, the existence of Hashcat is the reason to choose slow salted KDFs, screen weak passwords, and deploy multi-factor authentication. An organisation should measure its own verifiers in an authorised exercise and record the result, not guess.

## Alternatives

John the Ripper is a CPU-focused alternative with a different rule language and a strong track record on Unix verifier formats. It is documented elsewhere in this module. Commercial GPU tools exist, and cloud services offer distributed guessing, but they raise legal and privacy concerns and are out of scope for this vault. For learning, Hashcat plus locally generated hashes is sufficient.

## Where to go next

[[Hashcat-Architecture]] explains the internal pipeline. [[Supported-Hash-Formats]] and [[Hash-Modes]] cover input formats and mode selection. [[Attack-Modes]] introduces the numbered modes, and the following notes examine each one. [[Workload-Profiles]], [[Performance-Tuning]], [[Benchmarking]], [[Session-Management-Hashcat]], [[Restore-Hashcat]], [[Potfile]], and [[Troubleshooting-Hashcat]] cover operation.

## Detailed command reference

A command-line option is worth learning when you know its syntax, its default, what changes when you set it, and what goes wrong. The following notes expand the table given earlier.

`-m` accepts a mode number. If omitted, Hashcat attempts autodetection for some input types, but autodetection is not reliable for bare digests because many algorithms produce the same length. Always set `-m` explicitly when you know the format. A wrong mode produces either a parse error or, worse, a silent run that never matches.

`-a` selects the attack mode. The 6.2.x numbering is 0 for Straight, 1 for Combination, 3 for mask and brute force, 6 for wordlist plus mask, 7 for mask plus wordlist, and 9 for Association. Earlier documentation sometimes shows mode 2; the 6.2.x help output does not list it. Confirm on your version.

`-w` selects a workload profile from 1 to 4. It changes the kernel workload, not the number of candidates, so it affects speed and responsiveness but not coverage. Profile 2 is the default and is a reasonable starting point. Profile 4 is intended for dedicated machines with no interactive user.

`-o` writes recovered candidates to a file, while `--outfile-format` selects the fields. The potfile is written regardless of `-o` unless disabled, so the outfile is an additional convenience for reporting rather than the primary record.

`--potfile-path` and `--potfile-disable` control the persistent result store. Setting a lab-specific potfile path keeps generated results separate from anything else on the machine. Disabling the potfile is useful when you want a clean run where every candidate is rediscovered, but it makes `--show` and `--left` unusable.

`--session` names a run so that its files are distinct. A named session is essential when several attacks run in parallel or when a long run must be resumed. `--restore` prints the command needed to continue the most recent session.

`-s` skips a number of candidates and `-l` limits how many are processed. These are useful for splitting a wordlist across machines and for trial runs. They change coverage, so record them whenever you report a result.

`--stdout` replaces the cracking step with candidate printing. It requires no hash file and performs no derivation, which makes it the safest validation tool. Any command can be checked with `--stdout` first.

`--force` suppresses warnings. The Hashcat wiki explicitly warns that it can cause incorrect results. If a warning appears, understand it before continuing. In a lab the correct response is usually to fix the driver or device selection rather than silence the warning.

## Common errors and their causes

No devices found usually means a missing OpenCL driver or ICD. Run `-I` to see what the tool detects. On Ubuntu, installing `ocl-icd-opencl-dev` and the vendor runtime is typical. In a VM without GPU passthrough, a CPU OpenCL runtime is needed.

Line length errors appear when a candidate exceeds the kernel's maximum password length. The status screen reports rejected candidates. Rules that append characters to long words are a common cause.

No hash loaded usually means the input file has the wrong format for the selected mode. Use `--example-hashes` with `-m` to see the expected layout, and compare it with your generated file. A stray newline or a missing salt field is often the cause.

Token or access denied errors on Windows can occur when the process cannot allocate large GPU buffers. Running as a normal user with adequate permissions and reducing the workload profile usually helps. This vault focuses on Linux, where the equivalent is a device permission problem; adding the user to the appropriate group may be needed.

Unexpectedly low speed is often caused by the wrong device being selected, a thermal limit, or a memory-hard hash mode. Check `Hardware.Mon` in the status output for temperature, and verify with `-I` which devices are active.

A run that immediately reports exhausted means the candidate stream was smaller than expected. Check the wordlist path, the mask length, and any skip or limit options. An empty wordlist produces an immediate exhausted state.

## A complete lab session walkthrough

The following narrative ties the options together. Assume a disposable Ubuntu 24.04 VM and a generated digest for a dummy string.

Begin by taking a snapshot of the VM. Create a working directory so that generated files stay together. Generate the digest from a dummy string with `sha256sum` and write only the hexadecimal value to a hash file. Confirm the file contains one line and no extra text.

Check the backend with `hashcat -I`. Note the device names and memory sizes in your lab record. If no device is available, install the CPU OpenCL runtime before continuing.

Identify the input with `--identify`. Compare the reported modes with the expected mode for a SHA-256 digest. Query `--example-hashes` for that mode to see the documented format and confirm your file matches.

Create a dummy wordlist containing the correct password and a few incorrect ones. Validate the candidate stream with `-a 0 --stdout` and confirm the correct string appears. This step catches typos before any derivation runs.

Run the attack with an explicit mode, attack, session name, status display, and workload profile. Let it complete. Observe the status fields: the status should become Cracked, the recovered count should be one, and the progress should reach the end of the wordlist.

Inspect the potfile with `--show` to confirm the recovered entry. Then run `--left` and confirm that nothing remains uncracked. Delete the generated files, including the session and potfile entries created for this exercise, so that the next lab starts clean.

At each step, record what you did and what you observed. A report that says "the tool recovered the password" without the mode, attack, wordlist size, and status fields is not evidence.

## Version differences worth knowing

The 6.2.x baseline and the 8.x release described on the official wiki differ in several ways that affect commands in this series.

Attack mode numbering changed. Mode 3 in 6.2.x is the mask or brute-force mode; in 8.x the help output lists mode 3 as Brute-force and adds modes 4 for PCFG, 5 for Table, 8 for Generic, and 12 for a hybrid marker form. Do not copy an 8.x mode number into a 6.2.x command.

Custom character set slots expanded. The 6.2.x help lists `-1` through `-4`; newer listings include more slots. A mask using `?5` will fail on 6.2.x.

Several options are new in 8.x, including restore-position controls, hash recipes, and benchmark variants. An option that appears in online documentation may simply not exist in the installed version.

Rule syntax gained character-class commands in 7.0.0. Rule files that use them will not work on 6.2.x. The classic operations described in [[Rules-Hashcat]] are common to both.

The durable habit is to treat `hashcat --help` and `hashcat -hh` on the installed machine as the authority, and to record the version in every lab report.

## Hardware and power considerations

A GPU workload can draw hundreds of watts. A lab machine needs adequate cooling, and the temperature abort threshold should be left enabled. `--hwmon-temp-abort` sets the cutoff in degrees Celsius; lowering it on a hot day is safer than disabling monitoring. `--hwmon-disable` removes the protection and should not be used casually.

Long runs should be scheduled when the machine is unattended and physically monitored in a lab setting. A laptop running at full load on a desk is a fire and comfort risk. Workload profile 1 reduces power and desktop impact at the cost of speed, which is appropriate when the machine is also being used for other work.

Memory-hard hash modes allocate substantial memory per derivation. A machine with limited RAM may swap heavily, which destroys performance and can make the system unresponsive. Check the memory cost before starting and compare it with available RAM.

## Glossary of terms

A digest is the output of a hash function. A verifier is the stored string that allows a password to be checked. A hash mode is Hashcat's number for one algorithm or construction. An attack mode is the tool's number for one candidate generation strategy. A candidate is one guessed password. A mask is a pattern describing candidate positions. A rule is a transformation applied to a word. The potfile is the persistent record of recovered candidates. A session is a named run with its own restore data. A kernel is the device program that performs one hash mode's derivation. A backend is the compute API, such as OpenCL or CUDA, used to run kernels.

## Summary

Hashcat is a mature, actively maintained offline password recovery tool that combines many hash modes with several candidate generators and a cross-platform compute backend. Install it from the distribution repository, verify devices with `-I`, identify inputs with `--identify`, and validate candidate streams with `--stdout`. The tool is dual-use: every exercise in this textbook uses locally generated test hashes and dummy wordlists, and the defensive takeaway is the need for slow salted verifiers and multi-factor authentication.

## Related notes

- [[Hashcat-Architecture]]
- [[Hash-Modes]]
- [[Attack-Modes]]
- [[Workload-Profiles]]
- [[Potfile]]
- [[Benchmarking]]

## References

- [Hashcat Wiki — main page, options and hash modes](https://hashcat.net/wiki/doku.php?id=hashcat) — Hashcat Project, current as of 2026-11-25. Accessed 2026-11-25.
- [Hashcat homepage](https://hashcat.net/hashcat/) — Hashcat Project, current. Accessed 2026-11-25.
- [Hashcat source repository](https://github.com/hashcat/hashcat) — Hashcat Project, current. Accessed 2026-11-25.
- [hashcat source, src/usage.c, v6.2.6](https://github.com/hashcat/hashcat/blob/v6.2.6/src/usage.c) — Hashcat Project, 2023. Accessed 2026-11-25.
- [hashcat-utils repository](https://github.com/hashcat/hashcat-utils) — Hashcat Project, current. Accessed 2026-11-25.
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-25.
- [MITRE ATT&CK — Brute Force: Password Cracking](https://attack.mitre.org/techniques/T1110/002/) — MITRE, current. Accessed 2026-11-25.
