---
title: Hashcat Performance Tuning
aliases:
  - Hashcat Tuning
  - Optimising Guess Rate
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

# Hashcat Performance Tuning

> [!info]+ Key idea
>
> Performance tuning changes the guess rate without changing which candidates are tested. Start with a workload profile, measure, change one variable at a time, and keep the configuration that is fastest and stable on your hardware.

> [!warning]+ Authorized use only
>
> Tuning here is applied to hashes generated locally from dummy strings. Watch temperature and power, and do not disable hardware protection to chase a higher rate.

## Introduction

A slow Hashcat job can be slow for several unrelated reasons: the wrong device, a conservative workload profile, a host-side bottleneck, thermal throttling, or a memory-hard hash whose cost dominates. Tuning means identifying which of these applies and changing the right thing.

The first rule is that tuning must not change coverage. Workload profiles, manual kernel parameters, device selection, and batching options change speed. Skip, limit, mask length, and rule count change coverage and therefore change the result. Confusing the two can produce a faster run that tests fewer candidates.

The second rule is measurement. A change that helps one hash mode on one device may hurt another. Record the version, mode, device, profile, and measured rate for each experiment.

## Establishing a baseline

Before changing anything, record a baseline:

```bash
hashcat -I
hashcat --version
hashcat -b -m 0
```

The first command documents the hardware, the second the version, and the third a reference rate for MD5. Use `--benchmark-json` if you want a structured record.

Then benchmark the hash mode you actually intend to use. For memory-hard modes, generate a hash with the intended parameters and use `--speed-only` with the planned attack. A rate from a different mode is not a useful baseline.

## Device selection

`-I` lists platforms and devices. If more than one device is present, `-d` selects specific ones and `-D` selects a device type. Choosing a CPU runtime by mistake is a common cause of poor performance.

Mixing dissimilar GPUs is usually inefficient because work is divided so that all devices stay busy, and the slowest determines when batches complete. For a lab, select one device and compare rates individually before using several.

PCIe bandwidth rarely dominates password workloads because candidate data is small. Device memory and bandwidth matter for memory-hard modes, as described in [[GPU-and-CPU-Processing]].

## Workload and kernel parameters

Start with `-w 2`, the default profile. If the machine is dedicated and well cooled, try `-w 3`. Only use `-w 4` on a headless machine with adequate cooling. See [[Workload-Profiles]].

Manual overrides are `-n` for the outer loop step, `-u` for the inner loop step, and `-T` for thread count. These correspond to what the profile sets automatically. Change one at a time and measure. `-M` disables multiplying acceleration by processor count, and `--spin-damp` lets the CPU help with device synchronisation; both are advanced knobs for specific systems.

`-O` enables optimised kernels, which can be faster but limit the maximum password length. If your candidates are short, this may help. Check `Kernel.Feature` in the status output for the supported length and count rejected candidates carefully.

## Host-side bottlenecks

For fast hashes, the GPU may finish a batch before the host prepares the next one. Symptoms include a device that appears idle in monitoring and a rate far below the benchmark. Improving wordlist storage speed, using a reasonable segment size with `-c`, and reducing rule overhead can help.

Rules multiply candidates on the host. A very large rule set applied to a large wordlist can saturate the CPU. Simplify the rule set or split the workload. `--total-candidates` reveals the size of the stream.

Multiple wordlists are processed as a queue, so a huge first list delays work on later ones. Ordering by likelihood matters more for hit rate than for raw speed, but it also affects how soon a useful result appears.

## Thermal and power limits

A rate that falls during a run usually means thermal throttling. Check `Hardware.Mon` in the status output. `--hwmon-temp-abort` sets a cutoff; leave it enabled. Lowering the workload profile is the correct response to high temperatures.

`--hwmon-disable` removes the protection and should not be used to keep a run going. A hot card may reduce its clock automatically, and sustained overheating can damage hardware.

Laptops need particular care. Use profile 1 or 2, keep the machine on a hard surface, and stop if the temperature climbs steadily.

## Memory-hard modes

For Argon2, scrypt, or bcrypt, the derivation dominates and most host-side tuning has little effect. The parameters embedded in the verifier determine the cost. `--scrypt-tmto` overrides a time-memory trade-off value in some versions; changing it changes the derivation and should be done only when reproducing a specific format.

Memory cost sets how many derivations can run concurrently. A cost that exceeds device memory causes swapping or failure. Reduce the cost for a lab observation and record the value. The defensive conclusion is that a high memory cost limits attacker throughput regardless of tuning.

## Measuring the effect of a change

Use a fixed generated hash file, a fixed dummy wordlist large enough that the run does not finish quickly, and a fixed runtime with `--runtime`. Change one option, run again with a named session, and compare the reported speed and progress.

```bash
hashcat -m 0 -a 0 lab-tune.hash lab-tune.txt \
  --session=tune-base -w 2 --runtime=20 --status --status-timer=5
hashcat -m 0 -a 0 lab-tune.hash lab-tune.txt \
  --session=tune-high -w 3 --runtime=20 --status --status-timer=5
```

Keep the machine otherwise idle. Repeat each measurement a few times if the results vary, and use a representative value rather than the best single run.

## Common mistakes

Changing a skip or limit value and calling it a speed improvement changes coverage, not performance.

Benchmarking with one hash and applying the result to a large multi-hash workload ignores different optimisers.

Disabling temperature monitoring to avoid an abort is unsafe and may produce misleading results as the card throttles.

Tuning for a fast hash and assuming the settings help a memory-hard KDF ignores the difference in bottleneck.

Forgetting to record the version means a later reader cannot interpret the result.

## Security relevance

Tuning demonstrates why hardware alone does not decide security. An attacker can optimise a fast hash to enormous rates, which is why fast hashes are unsuitable for password storage. A memory-hard KDF is comparatively resistant to tuning because memory bandwidth is the limit. Measure both on the same machine to see the difference, using locally generated hashes.

## Diagnosing the bottleneck

A systematic diagnosis begins by comparing three rates: the benchmark rate for the mode, the observed rate in the real attack, and the rate with a trivial candidate stream. If the benchmark is high but the attack is low, the candidate generator or the input file is the likely bottleneck. If both are low, the device or the hash mode is the limit. If the rate falls over time, temperature is the likely cause.

For fast hashes, test with a single wordlist and no rules, then add rules and observe the change. A large drop points to host-side transformation. For memory-hard modes, vary the memory cost in generated verifiers and observe the effect; little else will matter.

Check the rejected count. A high rejection rate means work is being discarded because candidates exceed kernel limits. Shortening the wordlist or removing rules that append characters may increase useful throughput even if the raw rate stays the same.

## Detailed device and kernel options

`-I` lists platforms and devices. `-d` selects device numbers, and `-D` selects device types by OpenCL code. `-O` enables optimised kernels, which trade password length for speed. `-M` disables multiplying acceleration by processor count. `--spin-damp` lets the CPU assist with device synchronisation.

`-n`, `-u`, and `-T` set the outer loop step, inner loop step, and thread count. They correspond to the automatic settings of a workload profile. Change one at a time from a known baseline. `--backend-vector-width` is another low-level override in current versions; check whether it exists in your build.

`--hwmon-temp-abort` sets the temperature cutoff. Leave monitoring enabled. A lower cutoff on a warm day is safer than disabling it.

## Worked tuning experiment

Create a generated hash file and a dummy wordlist with several hundred thousand entries. Run a baseline with profile 2 and a fixed runtime. Then run once with profile 1 and once with profile 3, keeping everything else constant. Record the reported speed and the temperature after the fixed interval.

Next, choose one manual parameter, such as `-T`, and try two values around the profile default. Keep the value that improves the rate without raising temperature excessively. If neither helps, revert to the profile default.

Repeat the experiment with a memory-hard hash generated from a dummy password. Observe that the manual parameters have much less effect, which confirms that the kernel cost dominates. Record both experiments in the lab report with the hardware and version.

## Validation and reporting

A tuning report must state the baseline, each change, and the measured result. Include the version, device, hash mode, workload profile, target count, candidate count, and runtime. A result without the baseline is not interpretable.

Verify that coverage did not change. Tuning options must not alter the candidate stream; if you changed a skip, limit, mask, or rule setting, that is a different experiment. Confirm that the recovered set is identical across tuned runs.

## Common misconceptions

A higher workload profile is not always better on a shared machine. Responsiveness and temperature matter.

Manual kernel parameters are not universally beneficial. They are device- and mode-specific.

Disabling optimised kernels is not automatically safer or faster; pure kernels exist for compatibility and length, not for security.

Changing a mask or rule is not tuning; it changes coverage.

A benchmark from one machine does not predict another machine's rate.

## Host-side tuning in detail

When the derivation is cheap, the host often limits throughput. The host must read the wordlist, apply rules, build batches, and transfer them to the device. Each of these can be measured indirectly by comparing rates with and without the corresponding workload.

`-c` sets the wordlist segment size in megabytes in the 6.2.x help. A larger segment reduces read overhead but uses more memory. On a fast local disk the default is usually fine; on slow storage a larger value may help. Test rather than assume.

Rules are applied on the host. A rule file with many entries multiplies work before derivation. If the rate drops sharply when rules are added, simplify the rule set or split it across sessions. `--total-candidates` reports the resulting size.

Multiple wordlists are processed as a queue, and length sorting may reorder candidates by default. `--length-sort-disable` preserves file order. Neither changes the total work, but both affect when a useful result appears.

## Device-side tuning in detail

Workload profiles set defaults for `-n`, `-u`, and `-T`. Manual values override them. The outer loop step controls how many candidates are processed per kernel launch; the inner loop step controls work within a launch; the thread count controls parallel threads. Their interaction is device-specific, so change one value at a time.

`-O` selects optimised kernels, which can be faster but impose a maximum password length. If your candidates are short and the rejected count is zero, an optimised kernel may help. If candidates are long, use pure kernels.

`-M` disables multiplying acceleration by processor count. `--spin-damp` lets the CPU help with device synchronisation. Both are advanced knobs; keep the default unless a measurement supports a change.

## Safety boundaries

Never disable temperature monitoring to chase a rate. A throttled device is protecting itself. Lower the workload profile or improve cooling. Use `--hwmon-temp-abort` and treat an abort as information about the environment.

Memory-hard modes allocate substantial memory. A configuration that exceeds device memory causes swapping or failure. Lower the memory cost for the lab and record the value used.

## Reporting and verification

A tuning result is only meaningful with the baseline. Record the version, device, mode, target count, candidate count, profile, manual parameters, runtime, rate, and temperature. Verify that the recovered set is unchanged across tuned runs using `--show` and `--left`. If it changed, coverage changed and the comparison is invalid.

## Final checklist for tuning work

Keep one baseline run for every set of experiments, and change only one option at a time. Record the version, device, hash mode, target count, candidate count, workload profile, manual kernel parameters, runtime, rate, and temperature. Verify that the recovered set is unchanged across tuned runs; if it changed, coverage changed and the comparison is invalid. Leave thermal monitoring enabled and treat an abort as a signal about the environment.

## Closing perspective

Tuning is a discipline of measurement, not a collection of magic flags. The pipeline design means each symptom points to a stage, and each option belongs to a stage. A device problem is addressed with device selection and workload. A generator problem is addressed with wordlists, rules, and masks. A result problem is addressed with potfile and output settings. Keeping those categories separate prevents the common mistake of changing a coverage option when the real issue is speed.

The defensive lesson is that tuning makes fast hashes cheap and memory-hard hashes comparatively resistant. That is the reason the vault recommends Argon2id with generous parameters, unique salts, a pepper, and multi-factor authentication. Measure on your own hardware with hashes you generated, and let the numbers guide the choice.

## Final reminder

Never change a coverage option during a tuning experiment. Skip, limit, mask, wordlist, and rule changes define a different attack. Keep them fixed, record them, and vary only settings that affect scheduling or device use. That discipline is what makes a comparison meaningful and keeps the report honest.

## Last check

Confirm that the final configuration is the one recorded in the report. A tuning session often ends with experimental values left on the command line. Copy the exact command that produced the reported result into the report, and verify it by a short repeat run if time allows. A good measurement with the wrong recorded command is not useful to anyone who follows the work.

## Summary

Establish a baseline with `-I`, version, and mode-specific benchmarks. Select the right device, start with workload profile 2, and change one kernel parameter at a time while measuring. Address host-side bottlenecks for fast hashes and thermal limits on all workloads. Memory-hard modes are dominated by their parameters, not by tuning. Record every configuration and keep all workloads on local dummy data.

## Related notes

- [[Workload-Profiles]]
- [[Benchmarking]]
- [[GPU-and-CPU-Processing]]
- [[Troubleshooting-Hashcat]]

## References

- [Hashcat Wiki — main page, tuning options](https://hashcat.net/wiki/doku.php?id=hashcat) — Hashcat Project, current as of 2026-11-25. Accessed 2026-11-25.
- [hashcat source, src/usage.c, v6.2.6](https://github.com/hashcat/hashcat/blob/v6.2.6/src/usage.c) — Hashcat Project, 2023. Accessed 2026-11-25.
- [OpenCL specification](https://registry.khronos.org/OpenCL/) — Khronos Group, current. Accessed 2026-11-25.
- [RFC 9106: Argon2 Memory-Hard Function](https://www.rfc-editor.org/rfc/rfc9106) — A. Biryukov et al., IETF, September 2021. Accessed 2026-11-25.
- [hashcat-utils repository](https://github.com/hashcat/hashcat-utils) - Hashcat Project, current. Accessed 2026-11-25.
- [NIST SP 800-63B: Digital Identity Guidelines](https://pages.nist.gov/800-63-3/sp800-63b.html) - NIST, June 2017, with later updates. Accessed 2026-11-25.
