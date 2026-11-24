---
title: Benchmarking
aliases:
  - Hashcat Benchmark
  - Measuring Guess Rate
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

# Benchmarking

> [!info]+ Key idea
>
> Benchmarking measures how many candidates per second a given hash mode achieves on a given machine. The number is useful only with the hardware, version, mode, workload profile, and target count recorded alongside it.

> [!warning]+ Authorized use only
>
> Benchmarks here use hashes generated locally from dummy strings. Never benchmark against verifier strings from real systems, and never publish a rate as if it were universal.

## Introduction

A guess rate answers a practical question: how long will an attack take? If a keyspace has one billion candidates and the measured rate is ten million per second, the derivation work takes about a hundred seconds. That estimate guides decisions about whether a verifier is strong enough and whether a work factor needs raising.

The answer is specific to a machine, a hash mode, and a configuration. MD5 and Argon2id on the same card differ by orders of magnitude. A workload profile changes the rate without changing coverage. A single-target benchmark uses different optimisers from a multi-target workload. Recording these details is part of the measurement.

Hashcat provides several benchmarking options. `-b` benchmarks selected hash modes, `-B` forces pure kernels, `--benchmark-all` covers all modes, `--benchmark-json` produces structured output, and `--benchmark-min` and `--benchmark-max` restrict the range. `--speed-only` estimates the speed of a planned attack, and `--progress-only` reports an ideal progress step and time.

## Running a basic benchmark

Start by checking the hardware:

```bash
hashcat -I
```

Record the device names, memory, and driver versions.

Benchmark a single mode:

```bash
hashcat -b -m 0
```

This tests MD5 on the available devices and prints per-device rates in hashes per second, along with the device name and some kernel parameters. The output from your machine is the only output that should be recorded; do not paste a sample rate from documentation.

Restrict to a specific device when several are present:

```bash
hashcat -b -m 0 -d 1
```

Use pure kernels when comparing implementations:

```bash
hashcat -B -m 0
```

Optimised kernels can be faster but impose length limits. `-B` forces the general implementation, which is more representative for comparison across modes.

Use structured output for a report:

```bash
hashcat -b -m 0 --benchmark-json
```

JSON is easier to parse into a table and reduces transcription errors.

## Benchmarking memory-hard modes

A benchmark against Argon2 or scrypt depends heavily on the parameters embedded in the mode or example hash. The mode's built-in benchmark uses its default parameters, which may not match your application's configuration.

For a meaningful comparison, generate a hash with the parameters you actually plan to use and run a real attack with `--speed-only`:

```bash
python3 - <<'PY' > lab-argon2.hash
from argon2 import PasswordHasher
print(PasswordHasher(time_cost=3, memory_cost=65536, parallelism=4).hash("lab-only-dummy-1"))
PY

hashcat -m 34000 -a 0 --speed-only lab-argon2.hash lab-words.txt
```

`--speed-only` estimates the speed of the planned attack and then quits. Confirm the mode number on your version, because KDF mode numbers can change.

The memory cost determines how many derivations can run concurrently. If the cost exceeds available device memory, the run may swap or fail. Lower the cost for a lab observation and record the value used.

## Estimating runtime from a rate

The basic relationship is:

$$
t \approx \frac{\text{candidates}}{\text{rate}}
$$

A keyspace of 1.7 million candidates at ten million per second takes roughly a sixth of a second of derivation work. Wall-clock time will be longer because of startup, self-tests, and batch setup. For short jobs the fixed overhead dominates; for long jobs it is negligible.

`--total-candidates` reports the candidate count for a planned attack. Combine it with a measured rate from the same machine and mode to estimate runtime. Record both numbers.

A rate measured with one hash target is not directly comparable to one with many targets, because different optimisers are active. The status screen's optimiser list reveals which path was used.

## Workload profile effects

Workload profiles change scheduling and batch sizes, so they change the rate. Profile 1 leaves the desktop responsive; profile 4 assumes a dedicated headless machine. Compare rates across profiles on the same mode to see the trade-off.

Manual overrides with `-n`, `-u`, and `-T` change the kernel launch geometry. They should be tuned from measurement, not copied. A wrong value can reduce the rate. See [[Performance-Tuning]].

## Common mistakes

Quoting a benchmark from a forum as a universal figure is the most common error. Hardware, drivers, and parameters differ.

Benchmarking one mode and drawing conclusions about another is meaningless. Each algorithm has its own bottleneck.

Ignoring the number of targets leads to misleading estimates because single-hash and multi-hash optimisers differ.

Forgetting to record the version means the number cannot be reproduced if option or kernel behaviour changed.

Benchmarking for only a few seconds may capture a clock boost that a long run cannot sustain. Watch the temperature field during longer runs.

## Security interpretation

A benchmark is a defensive measurement. If a generated verifier using your chosen KDF parameters falls in a few seconds, the parameters are too weak for that hardware. If it takes days on a high-end card, the configuration is providing useful protection. The point is not that a password can never be recovered; it is that the recovered value gives you a cost to compare with your threat model.

Remember that an attacker may have many machines. A rate measured on one card is a lower bound on their capability. Memory hardness narrows the scaling advantage, but it does not eliminate distributed attacks.

## Troubleshooting

No devices: check `-I` and the driver installation.

Very low rate: confirm the mode, check thermal throttling, and verify that a CPU runtime was not selected accidentally.

Benchmark fails for a mode: the installed version may not include it. Check `-hh`.

Inconsistent results: run several times, keep the machine idle, and watch temperatures.

Memory errors with KDF modes: lower the memory cost for the lab.

## What a benchmark measures

A benchmark measures the derivation rate under a specific configuration. It does not measure how quickly passwords are found, because finding depends on candidate ordering and password choice. A tool can report an enormous rate while taking a long time to reach a particular password if that password appears late in the stream.

Two numbers should be kept separate: the rate in candidates per second and the time to a specific recovery. The first is a property of the hardware, hash mode, and workload. The second also depends on where the password sits in the candidate stream. Both are useful, but only the first is a benchmark.

The rate itself has layers. The kernel rate is the theoretical speed of the derivation on the device. The effective rate includes host generation, batching, and transfer overhead. For fast hashes the two can differ substantially; for memory-hard modes they are usually close because the kernel dominates.

`--speed-only` estimates the speed of a planned attack including the actual attack mode and input, which makes it more representative than a generic mode benchmark. Use it when the result will inform a parameter decision.

## Worked parameter study

Generate a verifier with a modest Argon2 memory cost and another with a larger cost, both from dummy passwords. Run a known-attack with `--speed-only` against each and record the rates. Then compute how long a fixed candidate budget would take at each rate.

The comparison shows the effect of the memory parameter directly. Doubling memory does not merely double the time; it also reduces how many derivations can run concurrently, which can produce a larger drop than expected. Recording both the memory cost and the observed rate makes the relationship visible.

Repeat the experiment on a different device if one is available. The absolute rates will differ, but the relative effect of the parameter should remain. This is the evidence behind the recommendation to choose the largest memory cost the service can tolerate.

## Workload and device effects on the number

A higher workload profile usually raises the rate for fast hashes by reducing launch overhead. For memory-hard modes the improvement is smaller because the kernel dominates. A profile change does not change the candidate stream, so a rate measured under profile 3 can be used to estimate the runtime of the same attack under profile 2 only if you also measure profile 2.

Device selection matters. A CPU runtime produces much lower rates than a GPU. A machine with two different cards will show different per-device rates. `hashcat -b` prints per-device results, which makes the comparison straightforward.

Thermal effects can make a short benchmark optimistic. Run for long enough to reach a steady temperature, or repeat the measurement and use a stable value. Watch the hardware monitoring fields rather than assuming the first number is representative.

## Reporting a benchmark

A complete benchmark record contains the date, tool version, hardware summary from `-I`, device driver version if available, hash mode and name, workload profile, target count, candidate count, rate with units, and any manual tuning options. Also note whether optimised or pure kernels were used.

Units matter: Hashcat reports hashes per second, and large rates use prefixes. Write the unit explicitly in a report. A number without a unit is not a measurement.

Do not compare a rate from documentation with one measured locally and conclude that your hardware is slow. The documented value may use different parameters, a different target count, or a different workload. Compare only measurements taken under the same conditions.

## Security interpretation in depth

The purpose of benchmarking in this textbook is to inform defence. If a generated verifier using your intended parameters can be attacked at a rate that exhausts a plausible password space in hours, the parameters are inadequate for that threat model. If the same verifier requires years on the same machine, the configuration is providing useful protection.

Remember that the attacker may have more hardware. A single-card measurement is a lower bound on their capability. Memory-hard functions narrow the scaling advantage because bandwidth and memory do not scale as cheaply as arithmetic, but distributed attacks remain possible. Use the measurement as one input to a risk decision, not as proof of safety.

Also remember that a KDF cannot rescue a weak password. A benchmark that shows a low rate is good news only if passwords have reasonable entropy. Combine the parameter decision with breach screening and multi-factor authentication.

## Common misconceptions

A benchmark is not a prediction of when a specific password will be recovered; it is a rate.

A high rate against MD5 does not mean MD5 is a good hash. It means the opposite for storage.

A low rate against Argon2 does not make passwords unnecessary. It raises the cost per guess, not the entropy of the password.

Benchmarks from other machines are not transferable without the full configuration.

A single-target benchmark is not comparable to a multi-target workload because different optimisers are active.

## Troubleshooting deeper

If the benchmark rate is zero, check device detection with `-I`. If the tool reports an error for the mode, check `-hh` for the installed mode list. If the result varies widely between runs, keep the machine idle and watch temperatures. If a memory-hard mode fails, lower the memory cost for the lab and record the value used.

## Worked lab report structure

A benchmark result in a lab report should be written so that a reader could repeat it. Begin with the date, tool version, and operating system. Add the device summary from `-I`, including the device name and memory. State the hash mode number and name, the workload profile, the target count, and whether a generic mode benchmark or `--speed-only` was used.

Then state the observed rate with its unit and the duration of the measurement. If several runs were made, report the range and the value used for calculations. If temperature changed during the run, note it. Finally, show the runtime calculation: candidate count divided by rate, with the fixed overhead mentioned for short jobs.

End with the interpretation. Say what the number means for the chosen verifier parameters and what it does not mean. A report that stops at the rate leaves the reader to draw the conclusion, which is where mistakes happen.

## Quick reference to benchmark options

`-b` runs a benchmark of selected hash modes. `-B` forces pure kernels. `--benchmark-all` covers all modes and requires `-b`. `--benchmark-min` and `--benchmark-max` restrict the range. `--benchmark-json` produces structured output. `--speed-only` estimates the speed of a planned attack and exits. `--progress-only` reports an ideal progress step size and processing time. These options are listed in the installed help, which remains the authority for exact syntax.

Use `-b` for a quick device check, `-B` for implementation comparisons, `--speed-only` for parameter decisions, and JSON output when the result will be processed by a script. Each answers a different question.

## Benchmarking with real attack inputs

A generic mode benchmark is useful for a device check, but it does not include candidate generation, rules, or the number of targets. `--speed-only` runs the planning steps of a real attack and reports the expected rate. Use it when the number will inform a decision about a KDF parameter.

For a memory-hard hash, generate the verifier locally with the intended parameters and run `--speed-only` against a small dummy wordlist. Record the memory cost, iteration count, parallelism, and mode number. Repeating with a larger memory cost shows the effect directly. Because the value comes from your own generated hash, the measurement is reproducible.

The output should be recorded with the unit of hashes per second. Compare it with the mode benchmark to see how much the specific attack configuration differs. A large gap means overhead or a different optimiser is active.

## Final checklist

Before writing a benchmark into a report, confirm that the version, device, mode, workload, target count, and candidate count are recorded. Confirm that the rate includes its unit and that the measurement was taken under steady thermal conditions. State clearly whether the number came from `-b`, `-B`, or `--speed-only`, because each answers a different question.

Then write the interpretation: what the number implies about the chosen verifier parameters and what it cannot tell you. A bare rate without interpretation is not a finding.

## Summary

Benchmarking converts guess rates into time estimates, but only when the hardware, version, mode, workload profile, target count, and parameters are recorded. Use `-b`, `-B`, `--speed-only`, and `--benchmark-json` for different purposes, and generate your own test hashes for memory-hard modes. Treat the result as a cost measurement for a defensive decision, not a universal number. Keep every benchmark on local dummy data.

## Related notes

- [[Performance-Tuning]]
- [[Workload-Profiles]]
- [[GPU-and-CPU-Processing]]
- [[Hash-Modes]]

## References

- [Hashcat Wiki — main page, benchmark options](https://hashcat.net/wiki/doku.php?id=hashcat) — Hashcat Project, current as of 2026-11-25. Accessed 2026-11-25.
- [hashcat source, src/usage.c, v6.2.6](https://github.com/hashcat/hashcat/blob/v6.2.6/src/usage.c) — Hashcat Project, 2023. Accessed 2026-11-25.
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-25.
- [RFC 9106: Argon2 Memory-Hard Function](https://www.rfc-editor.org/rfc/rfc9106) — A. Biryukov et al., IETF, September 2021. Accessed 2026-11-25.
- [hashcat-utils repository](https://github.com/hashcat/hashcat-utils) - Hashcat Project, current. Accessed 2026-11-25.
- [NIST SP 800-63B: Digital Identity Guidelines](https://pages.nist.gov/800-63-3/sp800-63b.html) - NIST, June 2017, with later updates. Accessed 2026-11-25.
