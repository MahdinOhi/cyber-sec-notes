---
title: Hashcat Architecture
aliases:
  - hashcat internals
  - Hashcat Pipeline
tags:
  - linux
  - hashcat
  - tool
  - internals
type: tool
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Hashcat Architecture

> [!info]+ Key idea
>
> Hashcat is a pipeline rather than a single loop. Input parsing, candidate generation, device kernels, and result handling are separate stages, and understanding that separation explains why some attacks are fast, why memory-hard hashes are slow, and how sessions and potfiles fit together.

> [!warning]+ Authorized use only
>
> All descriptions and examples here use hashes generated locally from dummy strings. Never point Hashcat at verifier strings obtained from real systems without explicit written permission.

## Introduction

Knowing the tool's architecture helps in three practical ways. It explains which option affects which stage, so you stop tuning the wrong thing. It makes error messages meaningful, because you know which stage produced them. And it lets you predict performance before running a job, because you can identify the bottleneck.

Hashcat's design separates the host, which is the ordinary CPU running the process, from the device, which is the GPU, CPU runtime, or other accelerator executing the derivation kernels. The host handles files, parsing, candidate construction, batching, and result storage. The device does the repetitive derivation work. Data moves between them in batches because transferring many small chunks would dominate runtime.

The tool is modular. Each hash mode is implemented as a module that describes the input format, the derivation function, the kernel, and the verification logic. Each attack mode is implemented as a candidate generator. Combining a mode with an attack is mostly a matter of connecting a generator to a kernel. This is why a new hash mode automatically works with most attack modes.

## The four stages

The pipeline can be drawn as a sequence of four stages with feedback from results to the host.

```mermaid
flowchart TD
    subgraph HOST["Host side"]
        PARSE["Input parsing"]
        GEN["Candidate generation"]
        BATCH["Batching and transfer"]
        RESULT["Result handling"]
    end
    subgraph DEVICE["Device side"]
        KERNEL["Derivation kernel"]
        CMP["Compare and filter"]
    end
    HF["Generated hash file"] --> PARSE
    WL["Dummy wordlists and masks"] --> GEN
    PARSE --> KERNEL
    GEN --> BATCH
    BATCH --> KERNEL
    KERNEL --> CMP
    CMP --> RESULT
    RESULT --> POT["Potfile and outfile"]
    RESULT --> STAT["Status display"]
    RESULT --> RST["Restore data"]
```

Input parsing reads the hash file line by line. The selected mode dictates the expected fields. Salted modes may carry the salt in the line, and some modes need auxiliary data such as an EAPOL message pair. Parsing also deduplicates targets and builds lookup structures so that comparisons are fast.

Candidate generation applies the selected attack mode and any rules. For Straight mode it reads words from a file. For mask mode it runs a mixed-radix counter. For hybrid modes it joins a word with a generated string. Rules transform candidates as they pass through.

Batching collects candidates into chunks and transfers them to the device. The batch size is one of the things workload profiles change. A larger batch amortises transfer overhead but increases latency and memory use, which is why the interactive profiles use smaller batches.

Result handling receives matches, verifies them on the host where necessary, writes them to the potfile and outfile, updates counters, and maintains restore data. Verification on the host avoids recording false positives from kernel-level collisions.

## Input parsing and hash modules

Each hash mode module defines a parser. For a raw MD5 digest the parser expects one 32-character hexadecimal field. For a salted mode it expects the digest and the salt in a defined order. `--example-hashes` prints a valid example for the selected mode, which is the most reliable way to learn a format.

Parsing produces a list of target digests and, where relevant, salts. Hashcat groups targets by salt because many derivations depend on the salt but not on other fields. Grouping lets the same derived value be compared against several digests at once, which is a significant optimisation when a database has many users sharing a salt, though a well-designed system uses unique salts.

For large target sets, Hashcat builds a bitmap. A bitmap is a compact structure that lets the kernel discard most candidates early by checking a few bits derived from the digest. Only candidates that pass the bitmap need a full comparison. The status output reports the bitmap size, and the `--bitmap-min` and `--bitmap-max` options let you influence it.

Deduplication removes identical digests, because testing the same target twice wastes work. The status screen distinguishes total digests from unique digests and salts, which is useful when auditing a generated hash file.

## Candidate generation

Candidate generators live on the host for most attack modes. A wordlist generator reads lines and normalises them. A mask generator maintains a mixed-radix counter across positions. A rule engine applies a sequence of transformations to each word. Hybrid generators combine these sources.

The generator's output is a stream. Hashcat does not materialise the whole candidate set in memory, which is why a very large wordlist can still be processed. Exceptions exist: stacking many rule files produces a combinatorial set of rules, and that set is held in memory. The official documentation warns that the product of multiple rule files can exhaust memory.

Length sorting is applied by default in many versions: candidates are ordered by length so that shorter passwords are tried earlier. The `--length-sort-disable` option turns this off. Markov ordering may also be applied to mask candidates, improving the chance of an early hit for human-like strings.

`--stdout` exposes the generator directly. Because it prints candidates without launching kernels, it is the correct way to verify that a mask or rule produces what you intend. It is also a safe way to learn the tool: no hash file is involved, so there is no risk of targeting anything real.

## The device side: kernels and comparisons

A kernel is a small program compiled for the device. Each hash mode has one or more kernel variants. A pure kernel implements the algorithm in the general way; an optimised kernel uses shortcuts such as a fixed password length to run faster. `-O` enables optimised kernels and reduces the maximum supported password length, which is reported in the status screen.

The kernel receives a batch of candidates and the target material. It derives a value for each candidate and compares with the target digests. For memory-hard functions the kernel also allocates and fills a working buffer per candidate, which is why memory cost limits how many candidates can run concurrently.

Comparisons are filtered first by bitmap and then by full digest equality. A candidate that survives both is recorded as a hit and returned to the host. The host re-verifies it using the module's verification routine, which prevents a rare kernel collision from being recorded as a recovery.

Workload settings influence the kernel launch geometry. `-n` sets an outer loop step, `-u` an inner loop step, and `-T` a thread count. These are manual overrides of what the workload profile chooses automatically. Changing them without measurement usually makes things worse; see [[Performance-Tuning]].

## Host-device transfer and batching

Transferring data between host and device is slow relative to computation on the device. Hashcat minimises transfers by sending batches and keeping the device busy while the host prepares the next batch. For fast hashes, derivation is so quick that transfer and candidate generation can become the bottleneck. For memory-hard hashes, the kernel dominates and the host is mostly idle.

This explains a surprising observation in the lab: a tiny attack against a fast hash may report an enormous per-second rate yet take noticeable wall-clock time because of startup, self-tests, and batch setup. A larger attack amortises those fixed costs. Benchmarking accounts for this by using a representative workload rather than a single candidate.

The `--spin-damp` option lets the CPU help with device synchronisation, expressed as a percentage. It is an advanced tuning knob for specific systems and is rarely needed in a lab.

## Result handling and persistence

Recovered candidates are written to the potfile, a plain text file in the user's home directory by default. Each mode writes its own format, generally including the derived value and the candidate. Because the potfile persists across runs, a candidate found in one attack is not reported again in another unless `--potfile-disable` is used.

`--show` and `--left` compare the input hash file with the potfile. `--show` prints recovered entries; `--left` prints those still unrecovered. `--remove` goes further and rewrites the input file to drop cracked hashes, which is useful when managing a large generated workload but destructive to the input file, so keep a copy.

Session state is separate from the potfile. A session file records the position in the candidate stream and the device state so that a run can be resumed. [[Session-Management-Hashcat]] and [[Restore-Hashcat]] cover this in detail.

## Optimisers and special cases

Hashcat applies several automatic optimisers. A single-hash optimiser avoids bitmap overhead when only one target is loaded. A single-salt optimiser simplifies derivation when all targets share a salt. Zero-byte and length checks skip candidates that the kernel cannot process. These appear in the status screen under optimisers applied.

Understanding these optimisers prevents misinterpretation. A benchmark with one hash is not comparable with a workload of many hashes, because different optimisers are active. A lab report should state the number of hash targets used for any measurement.

## A worked data-flow example

Suppose a lab file contains one generated MD5 digest and the wordlist has three dummy words. Parsing produces one target and builds no meaningful bitmap because of the single-hash optimiser. Generation emits three candidates. Batching sends them together. The MD5 kernel derives three values and compares each with the target. One matches. The host verifies it, adds it to the potfile, updates the status to Cracked, and writes restore data marking the stream complete.

Now suppose the file has a thousand generated digests and the wordlist has a million words. Parsing builds a bitmap over the unique digests. Generation streams words in batches. The kernel derives values and the bitmap discards almost all of them before full comparison. Matches are returned in small numbers. The potfile grows incrementally, and restore data is written periodically so that an interruption loses only a small amount of work.

The second scenario shows why the architecture matters: the expensive comparison is filtered, the host stays ahead of the device, and progress is recoverable.

## Troubleshooting by stage

If no hash is loaded, look at parsing. Check the mode and the input format with `--example-hashes`.

If no candidates are generated, look at the generator. Use `--stdout` and check the wordlist path, mask syntax, and any skip or limit values.

If the device is idle, look at batching and hardware. Check `-I`, the workload profile, and the temperature display. A memory-hard mode with too much memory cost may be swapping.

If results appear but are wrong, look at verification and mode selection. A wrong mode can produce plausible-looking matches that fail host verification. Confirm with `--identify`.

If a run cannot be resumed, look at session state. Confirm the session name and the restore file path. See [[Restore-Hashcat]].

## How the design explains tuning

The pipeline makes it clear which control affects which stage. Workload profiles and manual kernel options affect the device stage. Wordlists, masks, rules, and skip or limit options affect the generator stage. Potfile paths and outfile formats affect the result stage. Hash mode and input format affect parsing and the kernel.

This mapping is the practical reason to learn the architecture. When a job is slow, you can ask which stage is limited rather than changing random options. When a result is missing, you can ask whether generation covered the candidate or whether result handling recorded it.

For example, a fast hash with a high reported rate but slow wall-clock progress is usually host-limited: generation cannot keep the device busy. A memory-hard hash with a low rate is kernel-limited by design. A run that reports Exhausted with a correct candidate missing is a generator problem, not a device problem.

## Modularity and extensibility

Each hash mode module supplies a parser, a kernel, and verification logic. Adding a mode means adding a module, which is why the tool supports hundreds of algorithms. The same candidate generators work with every module because the interface between stages is a stream of derived values.

The backend abstraction provides a similar separation for hardware. Kernels are written once and compiled for the available API. This is why the same command works on different devices, though the rate differs. `-I` reveals which backend and device were selected.

## Observing the stages in the status display

The status screen maps directly onto the pipeline. `Hash.Mode` and `Hash.Target` describe the parsed input. `Guess.Base`, `Guess.Mod`, `Guess.Mask`, and `Guess.Queue` describe the generator. `Speed` and `Hardware.Mon` describe the device stage. `Recovered`, `Progress`, and `Rejected` describe results. `Restore.Point` records the generator position.

Learning to read these fields in stage order turns the status screen into a diagnostic tool. A job with a high speed but low progress is likely generator-limited. A job with a low speed and high temperature is device-limited. A job with a high rejected count has a generator producing candidates the kernel cannot use.

This mapping also explains why recording the status at the end of a run is valuable evidence: it captures the state of every stage at once.

## Final checklist for a lab report

Record the version, hash mode, attack mode, candidate total, device, workload profile, session name, and final status in every report. Use the status fields in stage order: input, generator, device, and results. Confirm recovered entries with `--show` and remaining targets with `--left`. Keep generated hashes and dummy wordlists until the report is verified, then remove them.

## Defensive takeaway

Every stage of the pipeline has a defensive counterpart. Fast derivation kernels are why passwords must be stored with a slow KDF. Efficient candidate generators are why passwords must be random. Persistent potfiles are why a recovered credential must not be reused elsewhere and why multi-factor authentication matters. The tool's architecture is, in effect, a map of the attacker's cost model, and it is best studied with hashes you generated yourself.

## Summary

Hashcat's architecture separates parsing, candidate generation, device kernels, and result handling. The host manages files and streams candidates in batches; the device derives and filters values; the host verifies and persists results. Modularity allows any hash mode to work with most attack modes, and optimisers such as bitmaps and single-hash paths change performance characteristics. Diagnose problems by identifying the failing stage, and keep every exercise on locally generated hashes.

## Related notes

- [[Hashcat-Overview]]
- [[GPU-and-CPU-Processing]]
- [[Supported-Hash-Formats]]
- [[Session-Management-Hashcat]]
- [[Performance-Tuning]]

## References

- [Hashcat Wiki — main page](https://hashcat.net/wiki/doku.php?id=hashcat) — Hashcat Project, current as of 2026-11-25. Accessed 2026-11-25.
- [Hashcat Wiki — rule-based attack and candidate generation](https://hashcat.net/wiki/doku.php?id=rule_based_attack) — Hashcat Project, current. Accessed 2026-11-25.
- [hashcat source repository](https://github.com/hashcat/hashcat) — Hashcat Project, current. Accessed 2026-11-25.
- [hashcat source, src/usage.c, v6.2.6](https://github.com/hashcat/hashcat/blob/v6.2.6/src/usage.c) — Hashcat Project, 2023. Accessed 2026-11-25.
- [OpenCL specification](https://registry.khronos.org/OpenCL/) — Khronos Group, current. Accessed 2026-11-25.
- [RFC 9106: Argon2 Memory-Hard Function](https://www.rfc-editor.org/rfc/rfc9106) — A. Biryukov et al., IETF, September 2021. Accessed 2026-11-25.
