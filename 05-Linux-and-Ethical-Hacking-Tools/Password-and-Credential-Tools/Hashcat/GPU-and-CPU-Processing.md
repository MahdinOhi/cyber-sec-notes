---
title: GPU and CPU Processing in Hashcat
aliases:
  - Hashcat Hardware
  - GPU Password Recovery
tags:
  - linux
  - hashcat
  - hardware
  - internals
type: tool
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# GPU and CPU Processing in Hashcat

> [!info]+ Key idea
>
> GPUs excel at the cheap, highly parallel derivations used by fast hashes, while memory-hard functions reduce their advantage by requiring large amounts of RAM per guess. CPUs remain important for control, candidate generation, and environments without accelerators.

> [!warning]+ Authorized use only
>
> Performance examples here describe hardware behaviour and use hashes generated locally from dummy strings. Never benchmark against verifier strings from real systems.

## Introduction

The reason Hashcat can test enormous numbers of candidates is that it uses hardware designed for parallel arithmetic. Understanding how that hardware works explains several otherwise surprising facts: why a GPU is slow at a memory-hard hash, why adding a second GPU does not double the rate, why CPU-only runs are much slower, and why heat and power matter.

This note explains the difference between CPU and GPU execution models, how Hashcat selects and uses devices, how memory cost limits parallelism, and how to read the hardware information the tool prints. It also covers multi-device configurations and the practical limits of a virtualised lab.

## CPUs and GPUs: two execution models

A general-purpose CPU has a small number of complex cores. Each core can run a different instruction stream, branch intelligently, and access large caches. It is optimised for low latency on a single task: get one answer quickly.

A GPU has thousands of simpler cores grouped into units that execute the same instruction across many data items in lockstep. This model, often called single instruction multiple data or single instruction multiple threads, is optimised for throughput: get many answers at once, provided they all follow the same path.

Password derivation is a good fit for a GPU when the computation is uniform. Every candidate runs the same algorithm, so there are no divergent branches. A fast hash such as MD5 needs only a few hundred bytes of state, so thousands of candidates can run at the same time on one card.

A memory-hard function such as Argon2id is a poor fit for the same card. Each candidate needs tens of megabytes of working memory, and the card has a finite amount of memory and a finite memory bandwidth. The number of concurrent guesses is limited by memory capacity, and the rate is limited by how fast data can be moved. Adding more arithmetic units does not help when the bottleneck is bandwidth.

The following diagram contrasts the two situations.

```mermaid
flowchart TD
    GPU["GPU with many cores"] --> FAST["Fast hash small state"]
    FAST --> MANY["Thousands of parallel guesses"]
    GPU --> SLOW["Memory-hard hash large state"]
    SLOW --> FEW["Few parallel guesses limited by RAM"]
    CPU["CPU with few complex cores"] --> CTRL["Control and generation"]
    CTRL --> GPU
```

## How Hashcat uses devices

Hashcat uses a backend abstraction so that the same kernel logic can run through different compute APIs. On Linux the common choices are OpenCL and CUDA. The tool probes available platforms at startup and lists them when `-I` is used. A platform may expose several devices; a CPU OpenCL runtime may appear as a device alongside a GPU.

`hashcat -I` prints information such as the backend name, device name, memory size, number of compute units, clock rates, and driver version. Reading this output is the first step in any hardware investigation. If no device appears, the driver or the installable client driver is missing. If a CPU appears but no GPU, the vendor runtime is not installed or the user lacks device permissions.

`-d` restricts execution to specified device numbers. This is useful when a machine has several GPUs and you want to reserve one for another task. `-D` selects a device type, such as CPU or GPU, through the OpenCL type codes. The 6.2.x help lists type 1 for CPU, 2 for GPU, and 3 for other accelerators. Selecting a CPU explicitly can be useful for deterministic teaching examples, but it is much slower.

`-Y` and `-R` in newer versions create virtual devices on a real device. These are advanced options and are not part of the 6.2.x baseline, so check the installed help before using them.

## Parallelism and occupancy

The number of candidates processed simultaneously depends on the kernel's thread count, loop structure, and memory needs. Workload profiles set these automatically; manual overrides are available with `-T` for threads, `-n` for the outer loop step, and `-u` for the inner loop step.

Occupancy is the fraction of the device's theoretical capacity that is actually busy. A kernel with small state can achieve high occupancy. A memory-hard kernel achieves low occupancy because each work item needs a large buffer. This is not a bug; it is the intended defensive effect of memory hardness.

A related effect is that a single-target attack may underuse the device. When only one hash is loaded, Hashcat applies a single-hash optimiser and processes candidates in blocks that keep the device busy, but the comparison work is trivial compared with derivation. With many targets, bitmaps filter candidates and the kernel can process more useful work per batch. Benchmark results therefore depend on the number of targets.

## Why memory hardness changes the picture

A fast hash like MD5 needs a few words of state. A card with many cores and a small amount of state per core can run a huge number of derivations concurrently. The rate can reach billions per second on high-end hardware, which is why unsalted fast hashes are unsafe for password storage.

A memory-hard KDF forces each derivation to allocate and repeatedly access a large buffer. Two resources become limiting: total memory, which caps how many derivations can be in flight, and memory bandwidth, which caps how quickly each one can proceed. A card with many arithmetic units but modest bandwidth gains little over a cheaper card. This narrows the advantage that a well-funded attacker has over a defender.

Argon2's parameters interact here. Raising the memory cost increases RAM per guess. Raising the iteration count increases passes over that memory. Changing parallelism changes how many lanes are used within one derivation. An incorrect combination can waste the card's capacity without increasing resistance. See `04-Cryptography/Hashing-and-MAC/Argon2id.md` for the algorithm and [[Workload-Profiles]] for Hashcat's runtime controls.

The practical implication for a lab is that a benchmark against MD5 and one against Argon2id on the same card are not comparable as measures of the card. They measure different algorithms whose bottlenecks differ. Record the mode and parameters with any number.

## The CPU's role

Even in a GPU-driven attack the CPU is busy. It parses the hash file, builds bitmaps, reads wordlists, applies rules, batches candidates, transfers data, and processes results. For fast hashes the CPU can become the bottleneck: the GPU finishes a batch before the host can prepare the next one. This is why a large wordlist on a fast CPU can matter as much as a faster GPU.

In a CPU-only environment, Hashcat can run through a CPU OpenCL runtime. It will be much slower, which is useful for teaching because it makes the cost of each derivation visible. A lab exercise that takes seconds against MD5 on a GPU may take noticeably longer on CPU, and a memory-hard mode will be slower still.

The `--cpu-affinity` option locks execution to specific CPU cores. `--hook-threads` controls threads used by a hook. These are advanced knobs for tuning a specific host, and their benefit should be demonstrated by measurement rather than assumed.

## Multi-device configurations

When several GPUs are present, Hashcat distributes work across them. The combined rate is close to the sum of individual rates for uniform workloads, but not exactly: host-side generation and result handling are shared, so a very fast pair of cards may be limited by the CPU. Different cards in the same machine are also constrained by the slowest one, because work is divided in a way that keeps all devices busy.

Mixing GPU models is usually inefficient. A fast card will wait for a slow card at synchronisation points. For a lab, one device is simpler and avoids the confusion. `-d` can be used to select a single device and compare rates.

 PCIe bandwidth can matter when data transfer is frequent. For most password workloads the candidate data is small relative to the computation, so the bus is not the primary limit. For memory-hard modes the device's own memory subsystem dominates.

## Thermal and power limits

 GPUs reduce clock speed when hot, a behaviour called thermal throttling. A benchmark run for a few seconds may show a high rate that drops during a long attack. Hashcat's status display includes hardware monitoring fields when available, and `--hwmon-temp-abort` sets a temperature at which the run stops. Leave this protection enabled in a lab.

Power consumption rises with workload. Workload profile 1 is designed for minimal desktop impact, while profile 4 assumes a headless machine. A lab on a laptop should use a low profile and check temperatures. Continuous full-load operation on inadequate cooling can damage hardware.

The workload profiles documented in the 6.2.x help are:

| Profile | Name | Workload | Power | Desktop impact |
|---|---|---|---|---|
| 1 | Low | about 2 ms | Low | Minimal |
| 2 | Default | about 12 ms | Economic | Noticeable |
| 3 | High | about 96 ms | High | Unresponsive |
| 4 | Nightmare | about 480 ms | Insane | Headless |

These numbers describe the internal workload setting, not the speed of a particular hash. See [[Workload-Profiles]] for a full treatment.

## Practical lab observations

Begin with `hashcat -I` and record the platform and device information. Identify whether a GPU is present or whether the run will use a CPU runtime. Note the memory size, because it determines which KDF memory costs are practical.

Run a short benchmark against a generated MD5 target and then against a generated Argon2 target with a modest memory cost. Compare the rates and explain the difference using the memory hierarchy. Do not quote the numbers as universal; they belong to that machine and that moment.

Change the workload profile and repeat a fast-hash benchmark. The rate should change while the coverage stays the same, because the profile affects scheduling rather than candidates. Confirm that a lower profile leaves the desktop more responsive.

If available, run with `-d` selecting one device at a time and compare with the combined run. Observe whether the combined rate reaches the sum and explain any shortfall in terms of host-side work.

## Troubleshooting hardware issues

No device listed: install the OpenCL installable client driver and the vendor runtime, then recheck with `-I`. In a VM, consider CPU OpenCL for teaching purposes.

Device present but very slow: check whether a CPU runtime was selected by mistake, whether thermal throttling is active, and whether a memory-hard mode is swapping.

Permission errors: add the user to the relevant device group or correct the device node permissions. Avoid running as root as a routine fix.

Rate drops over time: check the temperature field. A dropping rate with rising temperature indicates throttling. Reduce the workload profile or improve cooling.

Crashes with memory-hard modes: the memory cost may exceed available device memory. Lower the cost for the lab and record the reason.

## Practical device inventory for a lab

Keep a simple record of each lab machine: the output of `-I`, the driver version, the device memory, and a measured rate for one fast hash and one memory-hard hash. This inventory makes later experiments interpretable, because a rate can be compared with a baseline taken under known conditions.

When a device is replaced or a driver is upgraded, repeat the baseline measurements. A large change may indicate a driver regression or a new optimisation. Record the date with each measurement.

For a virtual machine without passthrough, note that a CPU runtime is in use and that rates will be lower. This is acceptable for teaching but should never be compared with GPU rates in a report. State the runtime explicitly.

## Common misconceptions revisited

A GPU is not always faster. For a small number of candidates, startup and transfer overhead dominate, and a CPU can finish sooner. For memory-hard hashes the advantage is narrow because bandwidth limits both.

Adding a second GPU does not guarantee double the rate. Host-side generation and result handling are shared, and a mixed pair of cards is constrained by the slower one.

A high reported rate does not mean a password was found quickly; it means many candidates were derived per second. The position of the password in the stream still determines the recovery time.

Temperature throttling is not a software bug. It is a protective response, and the correct action is to lower the workload or improve cooling.

## Final checklist for hardware work

Record the output of `-I` before any performance experiment. State which device was actually selected and whether a CPU runtime was used. Note the memory size, since it determines feasible memory costs. Watch temperature during longer runs and leave the abort threshold enabled.

When reporting a rate, include the hash mode, workload profile, target count, and device name. A rate without those fields is not reproducible. Compare a new measurement with a baseline taken under the same conditions rather than with a value from documentation.

## Defensive takeaway

The hardware picture explains why password storage must use memory hardness. Arithmetic throughput keeps growing, so a fast hash becomes cheaper to attack every year. Memory bandwidth and capacity grow more slowly, so a function that needs substantial RAM per guess resists that trend. Argon2id with a generous memory cost is the practical expression of this reasoning. Pair it with a pepper held outside the database and multi-factor authentication, because even a slow KDF does not make a weak password strong.

## Final note

State whether a GPU or CPU runtime was used in every performance report. A rate from a CPU runtime is valid for teaching but should never be compared with a GPU rate without saying so. Keep the hardware record with the result.

## Summary

GPUs provide throughput for uniform, low-memory derivations, which makes fast hashes cheap to attack. Memory-hard KDFs limit both concurrency and bandwidth, narrowing the hardware advantage. CPUs still handle parsing, generation, batching, and results, and can become the bottleneck for fast hashes. Use `-I` to inspect devices, workload profiles to balance responsiveness, and temperature monitoring to protect hardware. Keep all benchmarks on locally generated test hashes.

## Related notes

- [[Hashcat-Architecture]]
- [[Benchmarking]]
- [[Workload-Profiles]]
- [[Performance-Tuning]]
- [[Supported-Hash-Formats]]

## References

- [Hashcat Wiki — main page, backend and device options](https://hashcat.net/wiki/doku.php?id=hashcat) — Hashcat Project, current as of 2026-11-25. Accessed 2026-11-25.
- [hashcat source, src/usage.c, v6.2.6](https://github.com/hashcat/hashcat/blob/v6.2.6/src/usage.c) — Hashcat Project, 2023. Accessed 2026-11-25.
- [OpenCL specification](https://registry.khronos.org/OpenCL/) — Khronos Group, current. Accessed 2026-11-25.
- [CUDA documentation](https://docs.nvidia.com/cuda/) — NVIDIA, current. Accessed 2026-11-25.
- [RFC 9106: Argon2 Memory-Hard Function](https://www.rfc-editor.org/rfc/rfc9106) — A. Biryukov et al., IETF, September 2021. Accessed 2026-11-25.
- [Linux kernel documentation — GPU driver management](https://docs.kernel.org/gpu/) — Linux kernel community, current. Accessed 2026-11-25.
