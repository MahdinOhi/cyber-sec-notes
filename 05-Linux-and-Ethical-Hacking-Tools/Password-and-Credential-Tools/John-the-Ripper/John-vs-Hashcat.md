---
title: John the Ripper versus Hashcat
aliases:
  - JtR vs Hashcat
  - Password Cracking Tool Comparison
tags:
  - john-the-ripper
  - hashcat
  - password-cracking
  - comparison
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# John the Ripper versus Hashcat

> [!info]+ Key idea
>
> John the Ripper is a CPU-oriented tool with unmatched format breadth and strong handling of slow, salted hashes. Hashcat is a GPU-oriented tool that excels at high-throughput guessing on fast hashes. Choose by hash type, hardware, and workflow, not by habit.

## Introduction

John the Ripper and Hashcat are the two most widely used offline password recovery tools. They solve the same problem but come from different design traditions. John grew from Unix password auditing and emphasises portability, configurable modes, and broad format support on general CPUs. Hashcat grew from GPU acceleration and emphasises raw guessing throughput through parallel compute devices.

This note compares them accurately and states when each is useful. It assumes the textbook baselines: John the Ripper 1.9.0 Jumbo and Hashcat 6.2.x, with the caveat that Hashcat's upstream project releases newer major versions over time. Readers must confirm the installed version with `john --version` and `hashcat --version`, and check options with `--help`, because syntax differs between releases.

> [!warning+] Authorized lab only
>
> Every comparison uses hashes generated locally from dummy passwords. Do not use real credentials, leaked databases, or systems outside an authorized lab.

## Fundamentals of the difference

The central difference is the compute device. John's primary target is the central processing unit, which is good at complex control flow and varied hash constructions. Hashcat's primary target is the graphics processing unit, which runs many simple operations in parallel and is exceptionally fast on hashes that can be computed in a uniform kernel.

This difference leads to a second difference. A GPU is most efficient when many candidates follow the same code path. Fast, unsalted hashes such as raw MD5, NTLM, and LM fit that model beautifully. Slow, salted, memory-hard schemes with per-hash parameters fit it less well, because each hash may require different work and large memory accesses. John's CPU implementation handles such variety more gracefully.

A third difference is history and scope. John was designed as a general password auditing framework with many modes and a rich configuration language. Hashcat was designed as a high-speed engine with numbered hash modes, attack modes, and rule files. Both can do wordlist, rule-based, mask, and brute-force attacks, but the syntax and the surrounding workflow differ.

## Hash format coverage

John's Jumbo edition supports hundreds of formats natively and through dynamic recipes. Its strength is breadth: classic Unix crypt variants, many application constructions, encrypted archives and documents through converters, and legacy formats that no longer appear in modern systems. Dynamic formats let a reader describe a composed recipe without writing C code.

Hashcat also supports a very large and actively growing list of hash modes, identified by numbers rather than names. Its coverage includes many modern formats, network protocols, archives, and operating system hashes. The upstream project adds modes frequently, so the installed version determines what is available.

The practical comparison is not simply a count. For widely used formats, both tools support the scheme, and the decision turns on speed. For obscure legacy formats, John's dynamic recipe engine may be the only practical option. For newly added formats, Hashcat may lead. Always check both lists before concluding that a hash is unsupported.

```bash
john --list=formats
hashcat --help
```

The first command lists John's format names. The second prints Hashcat's options and, in the textbook baseline, its supported hash modes. Use `--hash-info` in modern builds to inspect a specific mode.

## Attack modes and syntax

Both tools support the main attack families, but they name them differently.

| Concept | John the Ripper | Hashcat baseline |
|---|---|---|
| Wordlist attack | `--wordlist=FILE` with optional `--rules` | `-a 0` with a dictionary and optional rules |
| Word mangling | Rules in `[List.Rules:Wordlist]`, enabled by `--rules` | Rule files supplied with `-r` |
| Mask attack | `--mask=PATTERN` in Jumbo | `-a 3` with a mask argument |
| Combination | Achieved through rules or external modes | `-a 1` with two dictionaries |
| Brute force by length | `--incremental=MODE` | `-a 3` with increment options |
| Hybrid word plus mask | Achieved through rules or configuration | `-a 4` and `-a 5` |

Hashcat's attack modes are numbered, and the classic baseline defines straight, combination, brute-force, hybrid, and association attacks. John's modes are named and configured through sections in `john.conf`. Neither approach is inherently better; the numbered scheme is compact for scripting, while the named scheme is self-documenting for a reader.

Rule syntax is similar in origin but not identical. John's rules include reject flags, memory commands, and a preprocessor, described in [[Rules-John]]. Hashcat rules use a related but distinct set of operators, and Jumbo includes compatibility documentation for reading hashcat rule files. A rule file copied between tools should be previewed before use.

Mask notation is deliberately compatible at the level of `?l`, `?u`, `?d`, and `?s` placeholders. Custom placeholders differ: John commonly defines them in the `[Mask]` configuration section, while Hashcat accepts inline custom charsets through numbered options. Verify with a candidate preview in both tools.

## Performance characteristics

For fast, unsalted hashes, Hashcat on a capable GPU is usually much faster than John on a CPU. The parallel architecture matches the workload, and thousands of candidates can be evaluated simultaneously. If the lab hardware includes a suitable GPU and the format is fast, Hashcat is the natural choice.

For slow, salted formats, the gap narrows or reverses. Bcrypt, SHA-crypt with high round counts, scrypt, and yescrypt include memory access patterns and per-hash parameters that reduce GPU efficiency. John's CPU implementation, combined with `--fork` or OpenMP, can be competitive and sometimes faster, especially when there are many unique salts.

Salts matter to both tools. A file with many unique salts forces repeated computations in either engine. The difference is how well each tool schedules that work. John's grouping by salt is mature; Hashcat has optimisers that reduce work for single-hash and single-salt cases. Measure with a generated file that resembles the real workload.

Benchmarking differs in form. John uses `john --test`. Hashcat offers `-b` benchmark options and status output with detailed speed figures. Neither benchmark predicts real-world speed perfectly, because candidate generation and salt handling add overhead. Always measure a short real run.

## Sessions, results, and reporting

Both tools support resumable sessions. John names a session with `--session` and restores with `--restore`, described in [[Session-Management-John]] and [[Restore-John]]. Hashcat uses `--session` and a restore file, with status output available through interactive keys or status options. In both cases, keep inputs stable between interruption and resume.

Both tools store recovered passwords in a pot file. John writes `john.pot`; Hashcat writes a potfile whose path can be overridden. The formats differ, so results are not directly interchangeable. An audit that uses both tools must merge results deliberately and must check each pot file before concluding that a hash is uncracked.

Reporting should name the tool, version, hash mode, attack, input counts, elapsed time, and measured speed. Comparing a Hashcat GPU figure with a John CPU figure without stating hardware is meaningless. A good report explains why a tool was chosen for each format.

## When to use John

John is the better choice when the hash format is obscure or legacy and a dynamic recipe is available. It is also a strong choice for slow, salted formats on CPU-only hardware, and for environments where GPU access is unavailable or undesirable. Its configuration language makes it convenient for highly customised strategies expressed in rules and external modes.

John is also preferable as a teaching tool. Its modes are documented in a coherent configuration model, `--stdout` makes candidate generation visible, and the step from single crack to wordlist to incremental mode is easy to explain. For a textbook lab, that transparency is valuable.

Use John when the hardware is a standard laptop or VM with no GPU, when the target format is a classic Unix scheme, or when the exercise is about understanding modes and configuration.

## When to use Hashcat

Hashcat is the better choice when the hash format is fast and a suitable GPU is available. Large wordlists with rule sets, mask attacks over wide keyspaces, and high-throughput guessing all benefit from parallel compute. Its optimisers and device selection options make it straightforward to scale on a workstation with one or more GPUs.

Hashcat is also a strong choice when the workflow depends on numbered hash modes and scripted attack sequences, or when a newly added format is only available in that tool. Its status output provides detailed progress information useful for long jobs.

Use Hashcat when the target is NTLM, raw MD5, or another fast hash, when a wordlist plus rules campaign must cover a large keyspace, or when GPU hardware is present and the format maps well to it.

## Side-by-side summary

| Criterion | John the Ripper | Hashcat |
|---|---|---|
| Primary compute device | CPU | GPU with CPU fallback in current builds |
| Format identification | Names with autodetection | Numbered hash modes |
| Signature strength | Breadth and slow salted formats | Throughput on fast hashes |
| Configuration | Rich `john.conf` sections | Command line options and rule files |
| Custom hashing recipes | Dynamic formats | Hash recipes in recent builds |
| Candidate preview | `--stdout` | `--stdout` |
| Typical lab role | Teaching and legacy formats | High-volume fast-hash attacks |

## Practical comparison exercise

The exercise generates one fast hash and one slow hash and runs each tool briefly against both. Use a tiny wordlist so every run finishes quickly.

```bash
mkdir -p ~/jtr-lab/compare
cd ~/jtr-lab/compare
printf '%s\n' 'harbor' 'garden' 'winter' > lab-words.txt
printf '%s\n' 'harbor2026' > fast.txt
python3 -c "import hashlib; print(hashlib.md5(b'harbor2026').hexdigest())" > fast-hash.txt
john --format=raw-md5 --wordlist=lab-words.txt fast-hash.txt
hashcat -m 0 -a 0 fast-hash.txt lab-words.txt
```

The Python command is educational and processes only a dummy password. The John command uses the Jumbo name for raw MD5; confirm the name with `john --list=formats`. The Hashcat command selects mode zero for MD5 and attack mode zero for a straight dictionary attack.

Now generate a slow hash.

```bash
openssl passwd -6 -salt Compare1 'harbor2026' > slow-hash.txt
john --format=sha512crypt --wordlist=lab-words.txt slow-hash.txt
```

For Hashcat, select the SHA-crypt mode supported by the installed build and confirm with `--hash-info`. Compare the reported speeds and explain the difference in terms of device architecture and per-guess cost. Do not treat the numbers as universal; they describe this lab hardware only.

Clean up generated files and both pot files at the end.

## Security analysis

Both tools are legitimate for authorized audits and both are dual-use. Detection of unauthorized use focuses on the same behaviours: access to hash stores, staging of wordlists and rule files, long-running compute processes, and pot files containing recovered plaintext. The choice of tool changes the telemetry: Hashcat often produces GPU load, while John produces CPU load.

Remediation does not depend on the tool. Use a modern, salted, memory-hard password hashing function with an appropriate work factor. Enforce length and block common passwords at creation. Enable multi-factor authentication. Restrict and audit access to credential material.

From an ATT&CK perspective, both tools map to T1110.002 Password Cracking. Detection engineering should cover the behaviour rather than a specific executable name, because either tool can be renamed or replaced.

## Version caveats

The style baseline for this series is Hashcat 6.2.x, but upstream releases newer majors over time and option names can change. John's official documentation also contains older 1.8.x material alongside current Jumbo behaviour. Do not copy a command from memory into a report without verifying it with `--help`.

Specific points to verify on installation: the exact John format name for a scheme, whether a Jumbo-only mode is present, the Hashcat mode number, the spelling of restore and pot options, and the availability of a GPU backend. Each of these has changed across versions at some point.

## Summary

John and Hashcat are complementary. Use John for breadth, slow salted formats, CPU-only environments, and transparent teaching. Use Hashcat for fast hashes and high-throughput GPU campaigns. Verify versions, measure on the actual lab hardware, and merge results carefully. In all cases, keep the work inside authorized boundaries and connect recoveries to concrete remediation.

## A practical decision guide

When choosing between the two tools, answer four questions in order. What is the hash format, and does each tool support it in the installed version? What hardware is available, and does the format benefit from that hardware? What is the time budget, and which tool reaches the needed coverage within it? What reporting and evidence requirements apply, including the need to reproduce the run later?

For a classic Unix crypt hash on a CPU-only VM, John is the clear choice: the format is native, the modes are transparent, and no GPU setup is needed. For a large set of NTLM hashes on a workstation with a capable GPU, Hashcat is the clear choice because the format is fast and highly parallel. For a legacy application hash built from two hash calls, John's dynamic recipe engine may be the only option. For a newly added format, check both lists before deciding.

The two tools can also be used in sequence. A quick Hashcat pass over a fast format may recover the easy passwords, after which John can be used with a different mode for the remainder. If both are used, the pot files must be merged deliberately in the report, and each hash must be checked against both result sets before it is called uncracked.

## Reproducibility and evidence

A professional comparison records more than the final count. Keep the tool version, the exact command, the hash file checksum, the wordlist or mask, the configuration or rule file, the measured speed, and the elapsed time. Without these, another person cannot reproduce the result or explain a difference between two runs.

Version drift is a particular risk because both tools add formats over time. A hash that one tool cannot load today may be supported after an upgrade, and a format name may change. Freeze versions for a comparison exercise and note the upgrade if one occurs mid-project.

Evidence handling is shared with the pot file guidance in [[Pot-Files]]. Recovered plaintext is sensitive regardless of which tool produced it. Store results in a protected directory, describe them in aggregate in the report, and destroy them when the engagement ends.

## References

- [John the Ripper password cracker, official overview](https://www.openwall.com/john/) - Openwall, current. Accessed 2026-11-25.
- [John the Ripper command line options](https://www.openwall.com/john/doc/OPTIONS.shtml) - Openwall, current. Accessed 2026-11-25.
- [Hashcat, official project page](https://hashcat.net/hashcat/) - Hashcat Project, current. Accessed 2026-11-25.
- [Hashcat wiki, main documentation](https://hashcat.net/wiki/doku.php?id=hashcat) - Hashcat Project, current. Accessed 2026-11-25.
- [openwall/john source repository](https://github.com/openwall/john) - Openwall, current. Accessed 2026-11-25.
- [NIST SP 800-63B, Digital Identity Guidelines](https://pages.nist.gov/800-63-3/sp800-63b.html) - NIST, current. Accessed 2026-11-25.
- [MITRE ATT&CK, T1110.002 Password Cracking](https://attack.mitre.org/techniques/T1110/002/) - MITRE, current. Accessed 2026-11-25.
