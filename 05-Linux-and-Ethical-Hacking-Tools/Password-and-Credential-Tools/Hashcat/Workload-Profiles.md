---
title: Workload Profiles
aliases:
  - Hashcat -w
  - Performance Profiles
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

# Workload Profiles

> [!info]+ Key idea
>
> A workload profile controls how aggressively Hashcat uses the compute device. It changes speed, power, and desktop responsiveness without changing the candidate stream, so it is a tuning control rather than an attack setting.

> [!warning]+ Authorized use only
>
> All workloads here run against hashes generated locally from dummy strings. Watch temperature and power on your own hardware.

## Introduction

Hashcat's workload profiles are numbered 1 through 4. They set the kernel's work size and batching behaviour, which determines how long the device spends on each launch. A short launch leaves the desktop responsive; a long launch keeps the device busy at the cost of responsiveness and heat.

The 6.2.x help output documents the profiles as follows:

| Profile | Name | Workload | Power | Desktop impact |
|---|---|---|---|---|
| 1 | Low | about 2 ms | Low | Minimal |
| 2 | Default | about 12 ms | Economic | Noticeable |
| 3 | High | about 96 ms | High | Unresponsive |
| 4 | Nightmare | about 480 ms | Insane | Headless |

The table uses the tool's own qualitative labels. The workload figure is an internal setting, not a measurement of a particular hash rate.

Select a profile with `-w`:

```bash
hashcat -m 0 -a 0 lab-file.hash lab-words.txt -w 2 --status
```

Profile 2 is the starting point for almost all lab work.

## What the profile actually changes

The profile sets defaults for the kernel acceleration, loop count, and thread count. Those correspond to the manual options `-n`, `-u`, and `-T`. A higher workload means more work per kernel launch, which amortises launch overhead and keeps the device busy.

The effect is strongest for fast hashes. When derivation is cheap, the cost of launching kernels and transferring batches becomes significant, so a larger workload raises the rate substantially. For a memory-hard function the derivation dominates, and the profile has less effect.

The profile does not change how many candidates are tested. Coverage is identical across profiles given the same attack and wordlist. This is why a benchmark with a higher profile is a fair comparison of speed, not of effectiveness.

## Choosing a profile

Use profile 1 when the machine is also being used for other work, when running on a laptop, or when thermal headroom is limited. The rate will be lower but the desktop stays usable.

Use profile 2 as the default for interactive lab work on a dedicated VM. It balances speed and responsiveness.

Use profile 3 when the machine is dedicated to the job and you accept that the desktop will be unresponsive. It is appropriate for an unattended lab run with adequate cooling.

Use profile 4 only on a dedicated headless machine with strong cooling and power. The tool's own label is a warning: desktop interaction is effectively impossible.

## Manual tuning versus profiles

`-n` sets the outer loop step, `-u` the inner loop step, and `-T` the thread count. These override the profile defaults. Manual tuning can occasionally beat a profile on a specific device, but only when guided by measurement.

Start with a profile, record the rate, then change one manual option at a time and measure again. Revert changes that do not help. Keep the machine otherwise idle during comparison, because background load distorts the result.

`-M` disables multiplying acceleration by the processor count. It is another advanced knob for specific systems. `--spin-damp` lets the CPU assist with device synchronisation. Both should be changed only when you can demonstrate a benefit.

## Thermal and power considerations

Higher profiles draw more power and generate more heat. GPUs reduce clock speed when hot, so a rate that starts high may fall during a long run. Hashcat's status display includes hardware monitoring fields; `Hardware.Mon` shows temperature and related values.

`--hwmon-temp-abort` sets the temperature at which the run aborts. Leave it enabled. `--hwmon-disable` removes the protection and should not be used in a lab.

A lab on a laptop should stay at profile 1 or 2. A desktop with a dedicated card can use higher profiles after checking temperatures. Never leave a high-profile run unattended on inadequate cooling.

## Practical lab comparison

Prepare a generated hash file and a dummy wordlist large enough that the run does not finish instantly. A few hundred thousand words is sufficient for a fast hash.

Run the same attack with profiles 1 through 4, using a named session for each and a fixed status timer. Record the reported speed and the temperature after a fixed interval. Compare the rates and confirm that the recovered count is identical across profiles.

```bash
for p in 1 2 3 4; do
  hashcat -m 0 -a 0 lab-file.hash lab-words.txt -w "$p" \
    --session="profile-$p" --runtime=20 --status --status-timer=5
done
```

`--runtime` bounds each run to twenty seconds so that the comparison finishes promptly. Record the values observed on your machine rather than assuming a particular ordering of magnitudes.

## Troubleshooting

No speed change between profiles: the hash mode may be memory-hard and dominated by derivation, or the device may be throttling. Check the temperature.

System unresponsive: lower the profile. A profile 4 run on a desktop machine is expected to freeze interaction.

Thermal abort: improve cooling or lower the profile. Do not simply disable monitoring.

Crash at high profile: the device may lack buffers or power. Lower the profile and check driver messages.

Inconsistent results: run with the machine idle and repeat the measurement.

## Security analysis

Workload profiles do not change security directly. Their defensive relevance is in parameter selection: a verifier whose cost is acceptable on a high-workload attack is not made stronger by running the attack at a lower profile. When evaluating a KDF, measure under a configuration an attacker would realistically use, while respecting the limits of your own hardware.

## How profiles map to kernel settings

A profile is a convenient name for a set of low-level kernel settings. The underlying options are `-n` for the outer loop step, `-u` for the inner loop step, and `-T` for thread count. The profile selects defaults for these values based on assumptions about responsiveness and power. Understanding the mapping helps when a profile does not behave as expected on a particular device.

For a fast hash, the kernel work is small, so launch overhead dominates. A larger workload processes more candidates per launch and raises the rate. For a memory-hard hash, the derivation itself dominates and changing the launch geometry has little effect. This is why the same profile change can double one rate and barely change another.

Profiles do not change the candidate stream, the hash mode, or the comparison rule. They change only how work is scheduled on the device. Any recovery obtained under one profile would be obtained under another given the same time; only the time differs.

## Worked comparison across profile and mode

Generate two hash files: one MD5 digest and one Argon2 verifier, both from dummy passwords. Use a dummy wordlist long enough that the runs do not finish instantly. Run each hash with profiles 1 through 4 under a fixed runtime and record the reported speed and temperature.

The MD5 rates should vary noticeably across profiles. The Argon2 rates should vary much less. Confirm that the recovered set is identical across profiles for each hash. Record the version, device, and memory cost with the results.

This experiment is a compact demonstration of the relationship between hardware parallelism and algorithm design. It also teaches that a benchmark number is meaningless without the mode and profile.

## Interaction with other controls

`-d` selects devices and can change the effect of a profile, especially when devices differ. `-O` selects optimised kernels with shorter maximum password length, which can change the rate. `--hwmon-temp-abort` can terminate a high-profile run on a hot machine, which is the intended safety behaviour.

`--spin-damp` and `-M` are advanced options that interact with the profile's choices. Change them only when you can demonstrate a benefit with measurement. Keep a baseline run for comparison.

## Validation and reporting

A profile experiment should record the version, device, mode, target count, candidate count, profile number, runtime, rate, and temperature. State explicitly that coverage was unchanged, and verify it with `--show` and `--left`. A report that omits the profile number cannot be reproduced.

## Common misconceptions

Profile 4 is not a security setting. It only changes scheduling.

A higher profile is not appropriate on a laptop or a shared desktop.

Profiles do not change which candidates are tested.

A profile that improves a fast hash may do nothing for a memory-hard KDF.

Thermal abort is a safety feature, not a failure to be bypassed.

## Device-specific behaviour

The same profile does not produce the same rate on every device. A card with many small compute units benefits from a larger workload because it has more work to distribute. A card with fewer, stronger units may prefer a different geometry. A CPU runtime behaves differently again, with its own cache and memory constraints.

This is why a profile should be treated as a starting point, not a guarantee. Measure on the machine you will use, and record the device name from `-I` with the result. If a higher profile produces a lower rate, keep the lower one; the profile numbers are not a quality ranking.

Memory capacity also interacts with the profile. A memory-hard hash with a large cost leaves little room for concurrent work items, so increasing the workload may cause swapping or failure rather than higher throughput. Reduce the memory cost for the lab if the device cannot support it, and record the value.

## Practical experiment design

Use one generated hash file and one dummy wordlist for all profile comparisons. Keep the candidate count fixed and the machine otherwise idle. Set `--runtime` to a fixed duration so that each run covers the same wall-clock time. Use a distinct session name per profile. Capture the status output and the rate at the same point in each run.

After the runs, compare the rates and the temperatures. Confirm that the recovered count is identical across profiles; if it is not, some other variable changed. Write the results into a small table with the profile number, rate, temperature, and status. This table is the evidence for any conclusion about which profile is appropriate.

Repeat the experiment with a different hash mode to see how the shape changes. The comparison is more informative than any single number.

## Relationship to safety

A workload profile is also a safety control. Profile 1 minimises desktop impact and power, which matters on a laptop or a machine with marginal cooling. Profile 4 assumes a dedicated headless host. Choosing a profile appropriate to the physical environment prevents throttling, crashes, and hardware stress.

`--hwmon-temp-abort` provides a backstop. It should remain enabled regardless of profile. A run that aborts on temperature is doing its job by protecting the hardware; the response is to lower the profile or improve cooling, not to disable the monitor.

## Common mistakes in reporting

Reporting a rate without the profile number is the most common error. The same job under profile 4 may be much faster than under profile 1, so the number is incomplete. Reporting a rate without the device name has the same problem.

Another mistake is attributing a difference in recovery time to the profile when the candidate stream also changed. Tuning and coverage changes must be kept separate.

## Final checklist

Record the profile number, version, device, hash mode, target count, runtime, rate, and temperature with any measurement. Verify that the recovered set is unchanged across profiles using `--show` and `--left`. Choose the lowest profile that fits the physical environment; a higher number is not automatically better. Leave temperature monitoring enabled and treat an abort as information about cooling.

## Closing perspective

A workload profile is a reminder that speed is an operational choice with physical consequences. It changes how hard the hardware works but not what the attack tests, so it can be tuned freely without affecting coverage. The defensive conclusion is that an attacker can turn up the workload, which is exactly why the storage side must stay expensive. Choose a memory-hard KDF and parameters that remain costly even under profile 4, and protect accounts with multi-factor authentication.

## Final reminder

Record the profile number whenever you report a rate. It is one of the variables that most changes the number, and omitting it makes a comparison meaningless. Keep the hardware record beside it, because the same profile behaves differently on different devices.

## Last check

Confirm that the profile used in the reported run matches the command recorded in the report. A profile changed for a quick experiment and then forgotten is a common source of mismatched results. Re-run a short trial with the recorded command if there is any doubt.

## Closing note on accuracy

A rate is a measurement, and a measurement without its conditions is not a fact. Keep the profile number with the device name, the hash mode, and the target count. When you compare two runs, change only the profile. That single rule prevents most of the mistaken conclusions learners draw from benchmark numbers.

## Final word

Treat the workload profile as part of the command, not as an invisible default. Write it down, keep it stable during a comparison, and change it deliberately when you want a different balance between speed and responsiveness. That is the whole discipline of performance work with this tool.

## Note on reuse

A profile choice belongs to a specific machine and a specific moment. When you move an exercise to another host, repeat the profile comparison rather than carrying the number over. The profile name stays the same, but its effect depends entirely on the hardware behind it.

## Last note

The four profiles are a starting framework, not a substitute for measurement. Use them to get close, then verify on the actual hardware. A record that states the profile and the observed rate is worth more than a rule of thumb about which number is fastest.

## Summary

Workload profiles set how aggressively Hashcat uses the device. Profile 1 is low impact, 2 is the default, 3 is high, and 4 assumes a headless machine. They change speed, power, and responsiveness but not coverage. Use `-w` for normal work, manual `-n`, `-u`, and `-T` only with measurement, and keep thermal monitoring enabled. Compare profiles on locally generated hashes and dummy wordlists.

## Related notes

- [[Performance-Tuning]]
- [[Benchmarking]]
- [[GPU-and-CPU-Processing]]
- [[Troubleshooting-Hashcat]]

## References

- [Hashcat Wiki — main page, workload profiles](https://hashcat.net/wiki/doku.php?id=hashcat) — Hashcat Project, current as of 2026-11-25. Accessed 2026-11-25.
- [hashcat source, src/usage.c, v6.2.6](https://github.com/hashcat/hashcat/blob/v6.2.6/src/usage.c) — Hashcat Project, 2023. Accessed 2026-11-25.
- [OpenCL specification](https://registry.khronos.org/OpenCL/) — Khronos Group, current. Accessed 2026-11-25.
- [hashcat-utils repository](https://github.com/hashcat/hashcat-utils) - Hashcat Project, current. Accessed 2026-11-25.
- [NIST SP 800-63B: Digital Identity Guidelines](https://pages.nist.gov/800-63-3/sp800-63b.html) - NIST, June 2017, with later updates. Accessed 2026-11-25.
