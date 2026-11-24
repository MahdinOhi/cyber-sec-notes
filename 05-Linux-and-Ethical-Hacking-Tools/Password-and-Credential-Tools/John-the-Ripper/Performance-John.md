---
title: John the Ripper Performance and Tuning
aliases:
  - JtR Performance
  - John Benchmarking
tags:
  - john-the-ripper
  - password-cracking
  - performance
  - parallelism
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# John the Ripper Performance and Tuning

> [!info]+ Key idea
>
> John's speed is governed by the number of candidates, the cost of one hash computation, the number of salts, and the available parallelism. Benchmarking before a run turns guesswork into measurement and prevents hours of wasted compute.

## Introduction

Performance work on John the Ripper is often mistaken for a search for magic flags. In practice, speed follows from a small number of structural factors that can be measured and reasoned about. A reader who understands those factors can predict whether a run will finish, choose the right parallel strategy, and explain the result in an audit report.

This note covers benchmarking with `john --test`, the effect of salts and key derivation cost, OpenMP and process parallelism, memory options, and the practical limits of distributed runs. It assumes the Jumbo edition in an authorized lab on generated hashes.

> [!warning+] Authorized lab only
>
> Benchmarks and tuning described here use generated hashes and local hardware. Do not run high-load jobs on shared or production systems, and do not use real credentials.

## Fundamentals of the cost model

The total work of a cracking run can be expressed as the number of candidate passwords, multiplied by the number of distinct salts, multiplied by the cost of one hash computation for one salt, divided by the number of effective workers. Each of these four terms corresponds to a concrete choice.

The candidate count is set by the mode. A small wordlist with a few rules produces few candidates; a mask over six positions produces the product of those class sizes; incremental mode may approach an enormous keyspace. The salt count is a property of the hash file and cannot be changed without changing the data. The per-guess cost is a property of the hash format and its parameters, such as bcrypt cost or SHA-crypt rounds. The effective worker count depends on hardware and on how John is parallelised.

This model explains why two runs with the same wordlist can differ by orders of magnitude. A raw MD5 hash has a tiny per-guess cost and no salt, so millions of candidates per second are possible. A bcrypt hash with a high cost and unique salts may manage only thousands per second. The tool is not slow in the second case; the defence is working as intended.

## Benchmarking with john --test

The built-in test serves two purposes. It verifies that the compiled algorithm produces correct results, and it measures speed in guesses per second for each format. The command is the first thing to run after installation or a build change.

```bash
john --test=5
```

The `--test` option runs self-tests and benchmarks for the specified number of seconds per algorithm. With no time argument, it uses a longer default and tests all compiled formats. The output lists format names and speeds. Because it is a local computation on known vectors, it requires no hash file and no privileges.

Restrict the benchmark to one format.

```bash
john --test=5 --format=sha512crypt
```

The `--format` option saves time and makes the result easier to compare. Record the format name, the measured speed, the CPU model, the core count, and whether OpenMP was enabled. Without that context a speed figure is meaningless.

Compare two builds with the supplied helper script.

```bash
./relbench baseline.txt optimized.txt
```

The `relbench` script compares two benchmark files and reports minimum, maximum, median, and geometric mean speedups. It is included in John's run directory. To use it, redirect two `john --test` runs into files, then pass them to the script. This is the reliable way to decide whether a build change helped.

## Measuring a real run

A benchmark measures the format in isolation. A real run also includes candidate generation, hash loading, and comparison overhead. The status display during a run reports the actual guesses per second, which is the number to use in a report.

To collect a clean measurement, use a named session and a fixed wordlist.

```bash
john --session=bench-run --wordlist=lab-words.txt --rules lab-hashes.txt
```

While the run is active, `john --status=bench-run` reports progress from the checkpoint. Compare the reported speed with the `--test` figure. A large gap means candidate generation or salt handling is dominating.

For fast formats such as LM or raw MD5, generator overhead often matters more than cryptographic speed. In that situation a shorter rule set or a sorted wordlist may improve throughput more than a faster CPU. For slow formats, the generator easily stays ahead of the hash computation, and rule complexity is effectively free.

## Salts and their effect

A salt is a random value stored with a hash so that identical passwords produce different stored values. John must combine each candidate with each distinct salt before hashing. If a file has one thousand accounts with one thousand unique salts, one million candidates require one billion format computations. If all accounts share one salt, one million computations produce values that can be compared against all one thousand digests.

The practical implication is that salt count is a first-order performance factor. When auditing a generated file, use realistic unique salts if the goal is to measure a real system, or a single shared salt if the goal is to isolate the mode. State which was used, because results are not comparable otherwise.

John offers a `--salts` option to prioritise salts with a certain number of hashes. The documentation gives the example of cracking salts with at least two hashes first and then the rest. This changes the order of work, not the total, and can recover some passwords earlier. It is mainly useful with large mixed files rather than small generated sets.

## Parallelism options

John provides three mechanisms for using multiple cores or machines. Each has different overhead and checkpoint behaviour.

OpenMP is a build-time feature. When compiled with it, a single John process uses multiple threads. The environment variable `OMP_NUM_THREADS` controls the thread count at runtime on systems where the build supports it. OpenMP works well for formats whose implementation scales with threads, but thread synchronisation can be expensive for very fast hashes.

`--fork=N` spawns N John processes on Unix-like systems. Each worker has its own checkpoint file. The official options documentation notes that forking is often more efficient than OpenMP, especially for fast hash types where thread overhead is unacceptable. It can be combined with OpenMP by running several processes each with several threads.

`--node=MIN-MAX/TOTAL` divides the keyspace across invocations. It is intended for manually configured parallel processing across machines or cores. The documentation warns that workers do not communicate: a hash cracked by one node continues to be tested by others until a session is interrupted and restored. Efficiency varies by mode, hash type, salt count, and node count, and scalability is limited at high node counts.

| Mechanism | Unit of parallelism | Best case | Main limitation |
|---|---|---|---|
| OpenMP | Threads in one process | Slow formats with good thread scaling | Synchronisation overhead on fast formats |
| Fork | Several processes | Fast formats, simple setup | Checkpoint files per worker |
| Node | Keyspace division across invocations | Several machines | No sharing of cracked hashes |

For a lab, start with a single process and measure. Add `--fork` only when the benchmark shows that CPU cores are idle. Use nodes only for an exercise specifically about distributed work.

## Memory options

The `--save-memory` option accepts levels one through three. Level one stops John from storing login names in memory, which is useful when a cracking mode other than single crack is explicitly requested and has no performance penalty. Levels two and three reduce memory used by lookup tables and have a negative performance impact, so they should only be used when the machine would otherwise swap.

Memory pressure is most likely with large hash files, many salts, or very long GECOS fields. In a lab these conditions are easy to avoid by keeping the generated file small. The option is worth knowing about because swapping destroys performance far more than any tuning flag can improve it.

## Flow diagram

```mermaid
flowchart TD
    A["Benchmark with --test"] --> B["Measure real run speed"]
    B --> C{"Large gap?"}
    C -->|"Yes"| D["Inspect generator and salts"]
    C -->|"No"| E["Format dominates"]
    D --> F["Tune rules or wordlist order"]
    E --> G{"Cores idle?"}
    G -->|"Yes"| H["Add fork or OpenMP"]
    G -->|"No"| I["Accept hardware limit"]
    H --> B
```

The loop in the diagram shows that tuning is iterative. Measure, change one factor, measure again. Changing several factors at once makes it impossible to know which helped.

## Practical lab exercise

The exercise compares two hash formats and two parallelism settings on generated data.

```bash
mkdir -p ~/jtr-lab/perf
cd ~/jtr-lab/perf
john --test=2 --format=md5crypt
john --test=2 --format=sha512crypt
```

The two benchmarks measure a fast and a slower format on the same hardware. Record both speeds and explain the difference in terms of rounds and memory access.

Next generate hashes and compare a single process with two forked workers.

```bash
for i in $(seq 1 20); do
  openssl passwd -6 -salt "Perf$i" "DummyPass$i" >> lab-hashes.txt
done
printf '%s\n' 'DummyPass1' 'DummyPass2' > lab-words.txt
john --session=single-run --wordlist=lab-words.txt --rules lab-hashes.txt
john --session=fork-run --fork=2 --wordlist=lab-words.txt --rules lab-hashes.txt
```

The loop generates twenty hashes with unique salts from dummy passwords. The two runs use the same input; the second adds two workers. Compare the status speeds, not just wall time, because the candidate stream is small and startup overhead can dominate.

Clean up generated files and pot entries when finished.

## Security analysis

Performance measurement has an obvious offensive use: estimating how long a recovered hash set will take to crack. It also has a defensive use. An organisation can measure how much a work factor increase raises the cost for an attacker and choose parameters accordingly. This is one of the few places where a defender can directly quantify the value of a control.

Detection of an unauthorized high-throughput run relies on host telemetry. Sustained CPU or GPU load, large wordlists, and access to credential stores are the signals. On shared infrastructure, an unexpected process using many cores is notable. Correlate with tool execution and file access before concluding.

Remediation follows from the model. Increase the per-guess cost by choosing a memory-hard hash with an appropriate work factor. Enforce long passwords so the candidate space is large. Reduce the number of accounts whose hashes are stored in weak formats. Add multi-factor authentication so recovery does not equal account takeover.

## Advanced usage

Distributed runs require careful bookkeeping. Each node should have a unique session name, a recorded keyspace range, and a copy of the same hash file and configuration. After a phase, interrupt and restore each node to propagate solved hashes. Record the sequence in the report.

Workload tuning options exist for advanced users, including accelerator and loop settings in related tools. John's primary tuning levers are the mode, the rule count, and the number of workers. Avoid changing build-level parameters without a benchmark to justify it.

Automation should log the benchmark result with every run. A script that records format, speed, worker count, and candidate count produces a dataset that supports honest comparisons across exercises and hardware.

## Common errors

Benchmark speeds that vary widely between runs usually indicate thermal throttling or other load on the machine. Run on an idle system and take several measurements.

A forked run that is slower than a single process is common with small candidate streams, where coordination overhead exceeds the benefit. Use larger inputs for the comparison.

Status speed far below benchmark speed means candidate generation or salts are dominating. Inspect the mode and the salt count.

Swapping or out-of-memory errors call for a smaller hash file or a higher memory-saving level, accepting the performance cost.

## Summary

Performance is a product of candidates, salts, per-guess cost, and workers. Benchmark with `john --test`, measure the real run with a named session, and change one factor at a time. Use fork or node parallelism only when measurement shows idle cores, and translate every finding into a stronger password storage policy.

## Background and evolution

Early password crackers were judged almost entirely by raw guesses per second on DES crypt. That metric made sense when one hash dominated the workload. As schemes diversified, a single number became misleading. SHA-crypt introduced adjustable rounds, bcrypt introduced a cost parameter, and yescrypt introduced memory hardness. Each change made the cost per guess a property of the hash rather than of the tool.

John's performance features evolved alongside this change. OpenMP support was added for formats whose implementation could use threads. Forking was introduced as an alternative where thread overhead was unacceptable. Node-based partitioning was added for distributed work. These features are not magic accelerators; they are ways of keeping the available hardware busy with the specific cost profile of a format.

Understanding this history prevents a common misconception. A reader who sees a low guesses-per-second figure may assume the tool is badly configured. In many cases the figure is the defence working as designed, and the correct response is to accept the limit and choose a different strategy rather than adding workers.

## Measuring on shared systems

Benchmarks are only meaningful on an idle machine. On a shared host, background processes, thermal throttling, and virtual machine scheduling all distort results. Run several short benchmarks and use the median rather than the first value. Record the CPU model, core count, and whether the machine was otherwise idle.

Virtual machines add another variable. A VM with a limited core allocation cannot use more parallelism than it has been given, and a host under load may pause the guest. When comparing a single process with a forked run inside a VM, keep the allocation fixed and repeat the measurement at different times of day.

For a lab report, state that figures were measured on a specific lab configuration and are not universal. This honesty is more useful than a precise-looking number without context.

## Common mistakes

Changing several tuning factors at once and attributing the result to the wrong one.

Adding workers to a small candidate stream, where coordination overhead makes the run slower.

Ignoring the number of distinct salts when explaining slow progress.

Comparing a benchmark figure from one machine with a real-run figure from another.

## Recording measurements

Keep a simple table for each exercise with the format, the benchmark speed, the real-run speed, the worker count, the candidate count, and the unique salt count. Over several labs this becomes a personal dataset that supports better predictions and clearer reports. A single measurement in isolation teaches much less than a series collected under consistent conditions.

## References

- [John the Ripper command line options](https://www.openwall.com/john/doc/OPTIONS.shtml) - Openwall, current. Accessed 2026-11-25.
- [John the Ripper documentation index](https://www.openwall.com/john/doc/) - Openwall, current. Accessed 2026-11-25.
- [openwall/john source repository](https://github.com/openwall/john) - Openwall, current. Accessed 2026-11-25.
- [NIST SP 800-63B, Digital Identity Guidelines](https://pages.nist.gov/800-63-3/sp800-63b.html) - NIST, current. Accessed 2026-11-25.
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) - OWASP, current. Accessed 2026-11-25.
- [MITRE ATT&CK, T1110.002 Password Cracking](https://attack.mitre.org/techniques/T1110/002/) - MITRE, current. Accessed 2026-11-25.
