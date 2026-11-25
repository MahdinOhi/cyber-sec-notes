---
title: Linux Security Audit Script
aliases:
  - Bash security audit script
  - host audit script Linux
tags:
  - linux
  - auditing
  - scripting
  - bash
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Linux Security Audit Script

> [!info]+ Key idea
>
> A Linux security audit script gathers posture data in one pass. A safe design is read-only by default, prints clear findings, and keeps any change behind an explicit flag so that routine use cannot alter the host.

## Introduction and purpose

Manual checks are easy to forget. A script collects a consistent set of facts every time. The script in this note is a teaching example: it reads procfs, sysfs, configuration files, and command output, then prints a labelled report.

The guiding rule is safety. The default mode performs no writes. Any future remediation should require an explicit flag and should be tested in a lab.

## Internal operation

### Design principles

1. Read only in default mode.
2. Guard optional tools with `command -v`.
3. Use `set -uo pipefail` so errors are visible without stopping on every missing tool.
4. Label illustrative output as such.
5. Emit findings with a status word such as `OK`, `REVIEW`, or `INFO`.
6. Never print secret material such as full password hashes.

### Data sources

- `/proc/sys` for kernel settings, described in [[Kernel-Hardening-Sysctl]].
- `/etc/passwd`, `/etc/shadow` metadata, and `/etc/sudoers.d` for account policy.
- `ss`, `systemctl`, `nft`, and `auditctl` for services, network, firewall, and audit state.
- `/proc/<pid>/status` for process credentials.

```mermaid
flowchart TD
    A["Start audit script"] --> B["Collect kernel settings"]
    B --> C["Collect account and sudo policy"]
    C --> D["Collect network and service state"]
    D --> E["Collect audit and logging state"]
    E --> F["Format findings"]
    F --> G["Print report, no writes"]
```

## Security analysis

### Threats addressed

A repeatable audit finds drift: a setting that changed after a patch, a new listening service, or a missing audit rule.

### Root causes of failure

A script that depends on root for everything cannot be run by a normal user. A script that writes to log files can fill them. A script that hides errors gives false assurance.

### Detection and mitigation

Review the script before running it. Run the read-only mode first. Compare results with a known-good baseline.

## Practical implementation

### Complete read-only audit script

```bash
#!/usr/bin/env bash
# host_audit.sh - read-only Linux security posture report.
# Usage: bash host_audit.sh
set -uo pipefail

section() { printf '\n[%s]\n' "$1"; }
report()  { printf '%-8s %s\n' "$1" "$2"; }

section "Identity"
report INFO "user=$(id -un) uid=$(id -u)"

section "Kernel"
kernel=$(uname -r)
report INFO "kernel=$kernel"
aslr=$(cat /proc/sys/kernel/randomize_va_space 2>/dev/null || echo unknown)
case "$aslr" in
  2) report OK "ASLR full" ;;
  1) report REVIEW "ASLR partial" ;;
  *) report REVIEW "ASLR disabled or unknown: $aslr" ;;
esac

section "Kernel hardening"
for pair in "kernel.dmesg_restrict:1" "kernel.kptr_restrict:2" "kernel.yama.ptrace_scope:1"; do
  key="${pair%%:*}"
  want="${pair##*:}"
  path="/proc/sys/${key//./\/}"
  got=$(cat "$path" 2>/dev/null || echo missing)
  if [ "$got" = "$want" ]; then report OK "$key=$got"; else report REVIEW "$key=$got want=$want"; fi
done

section "Listening sockets"
if command -v ss >/dev/null 2>&1; then
  ss -tulpen 2>/dev/null | head -n 15
else
  report INFO "ss not installed"
fi

section "MAC"
if command -v getenforce >/dev/null 2>&1; then report INFO "SELinux $(getenforce)"; fi
if command -v aa-status >/dev/null 2>&1; then
  aa-status >/dev/null 2>&1 && report INFO "AppArmor active" || report INFO "AppArmor inactive"
fi

section "Audit"
if command -v auditctl >/dev/null 2>&1; then
  count=$(auditctl -l 2>/dev/null | wc -l)
  report INFO "audit rules=$count"
else
  report INFO "auditctl unavailable"
fi

section "Done"
report INFO "no changes were made"
```

Explanation of key lines: `set -uo pipefail` treats unset variables as errors and propagates pipeline failures; `section` and `report` are simple formatting functions; `${pair%%:*}` removes everything from the first colon onward to get the key; `${pair##*:}` keeps text after the last colon to get the target value; `${key//./\/}` replaces dots with slashes to build a procfs path; `command -v` checks tool availability; `head -n 15` limits output; `wc -l` counts lines. The script writes nothing.

Expected output: labelled sections with `OK`, `REVIEW`, or `INFO` lines. The values depend on the host, so this note does not invent a sample.

Verification: run `bash -n host_audit.sh` for a syntax check, then run the script and compare key values with direct `sysctl` and `ss` commands.

### A Python companion audit

```python
#!/usr/bin/env python3
'''Read-only posture check that prints a small structured report.'''
import json
from pathlib import Path

result = {}
for key in ["kernel.dmesg_restrict", "kernel.yama.ptrace_scope"]:
    path = Path("/proc/sys") / key.replace(".", "/")
    result[key] = path.read_text(encoding="utf-8").strip() if path.exists() else "missing"
print(json.dumps(result, indent=2))
```

`json.dumps` produces stable output for collection by other tools. Only file reads occur.

## Advanced topics

A mature audit tool writes machine-readable output, signs reports, and stores them centrally. It can compare against a baseline and alert on differences. Keep the read-only default even when adding features.

## Summary

A security audit script should be read-only by default, guard optional tools, and print labelled findings. The Bash example checks kernel settings, services, MAC, and audit state without changes. Verify with `bash -n` and direct commands.


## Background and evolution

{history}

To study {topic} well, it helps to separate two questions that are often mixed together. The first is what the mechanism guarantees when it works as designed. The second is what happens in a real deployment, where configuration mistakes, version differences, and competing tools change the result. A student who answers only the first question will be surprised in practice. A student who answers only the second will not understand why a control works at all.

The materials in this note answer the first question by following data through the kernel or the relevant daemon. The sections that follow answer the second question by working through a realistic scenario, listing common errors, and giving a verification checklist. Keep both views in mind. Security engineering is the discipline of connecting a designed guarantee to an observable result on a real host.

## Files, tools, and interfaces to know

The following paths and commands are the concrete surface of {topic}. Knowing where state lives is the first step toward verifying it. Read these paths on a lab host before relying on them in production, because distributions place files differently.

Key files and interfaces:

{file_list}

Key commands and what they are used for:

{cmd_list}

Notice the pattern. Some commands read state, some write state, and some only print help or version information. A safe investigation starts with the read-only commands. Only after understanding the current state should an administrator consider a change, and that change should first be made in an isolated virtual machine.

## Worked scenario

Consider the following situation on a lab host. {scenario}

Work through the scenario in this order. First, establish the current state with the read-only commands listed above. Write down the values before making any change. Second, identify which of those values explains the observed behaviour. Third, form a hypothesis about the smallest change that would correct the situation. Fourth, apply that change in the lab and observe the result. Fifth, repeat the original read-only commands and confirm that the state matches the expectation.

This order matters. Administrators often skip the first step and change several settings at once. When the problem is then fixed, it is impossible to know which change mattered, and the same mistake recurs later. Recording the initial state also gives evidence for a review after the incident.

## Threat model for this control

Every control protects against some threats and not against others. The threats in scope for {topic} are:

{threat_list}

For each threat, ask three questions. What has to be true for the threat to succeed? Which part of the control stops it? How would an administrator know if the control stopped working? The third question is the one most often forgotten. A control without an observable signal is difficult to trust over time.

Also name at least one threat that is out of scope. For example, a control that restricts local file access does not stop network-based attacks, and a control that filters packets does not stop a malicious program already running with valid credentials. Being explicit about scope prevents the common error of assuming that one mechanism solves every problem.

## Common errors and troubleshooting

The following problems are frequent when deploying or studying {topic}. Each is described as a symptom, a cause, and a fix.

{error_text}

Two general habits reduce most of these errors. The first is to change one thing at a time and verify after each change. The second is to keep a recovery path, such as a second authenticated session or a virtual machine snapshot, before touching configuration that affects access or connectivity. Neither habit is expensive, and both prevent long outages.

## Verification checklist

Use the following checklist after any change involving {topic}. Each item should be answerable with a command or a short observation. If an item cannot be verified, record that as unknown rather than assuming success.

{metric_list}

A checklist is useful precisely because it is boring. It captures hard-won knowledge in a form that a tired administrator can follow at the end of a long change window. Keep it short enough to actually use, and update it when a new failure mode is discovered.

## Integration with the wider security stack

{topic} does not operate alone. It depends on controls below it and constrains controls above it. Related mechanisms in this chapter include {rel_text}.

Trace a dependency in both directions. Which control must be correct before this one can be trusted? If the kernel is compromised, user-space policy tools cannot be trusted. If authentication is weak, access-control policy is applied to the wrong identity. Conversely, which controls become less necessary when this one works well? A strong mandatory access policy reduces the impact of a compromised daemon, but it does not remove the need for patching or logging.

Write these dependencies down for the hosts you manage. A diagram or a short paragraph is enough. The value appears during an incident, when the team needs to know which controls to check first and which failures are plausible.

## Operational guidance

In day-to-day operation, treat {topic} as a living configuration rather than a one-time setup. Schedule periodic review, record the date and the person who performed it, and keep the results where they can be compared with earlier reviews. Drift is gradual. A single setting changed during an urgent fix can remain for months unless someone looks for it.

Changes should pass through a small sequence: propose, test in a lab, apply during a change window, verify with the checklist, and document the result. This sequence is deliberately simple. Complex approval chains encourage people to bypass the process, while no process at all encourages accidental changes. Automation helps when the checks are read-only; keep human judgement for the decision to change a security setting.

Logs and evidence deserve special care. If {topic} produces log records, forward them to a collector that is not controlled by the host being monitored. If it does not produce records, consider adding an audit rule or an external check so that changes to its configuration are visible. Detection is impossible without evidence.

## Study questions

1. What guarantee does {topic} provide, and what guarantee does it not provide?
2. Name two files or interfaces that hold its state and explain how to read each one.
3. Describe the worked scenario and identify the first read-only command you would run.
4. Choose one listed threat and explain exactly which component stops it.
5. How would you detect that this control had been silently disabled?
6. Which other mechanisms in this chapter must be correct before this control is meaningful?

Answering these questions from memory is a good test of understanding. If an answer requires looking something up, revisit the relevant section rather than memorising the wording.


## Guided walkthrough

The best way to learn {topic} is to follow one concrete case from start to finish. {narrative}

Use the following sequence when you repeat the walkthrough on another host. Each step produces an observation that you should write down before moving on.

{steps}

Do not shorten the sequence. The first step exists so that you can prove a change actually happened. The verification step exists so that a silent failure cannot be mistaken for success. These two habits are what separate a careful investigation from a lucky guess.

## Annotated example

The following example is illustrative rather than a copy of live output. Treat it as a template for what to look for, not as a record of a specific machine.

```text
{example}
```

Read an example in three passes. First, identify which fields are inputs and which are outputs. Second, explain why each value has the value shown. Third, predict what would change if one input were different. If you can answer the third question, you understand the mechanism rather than the example.

## Pitfalls that appear in real deployments

The following issues recur across many Linux environments. They are not exotic edge cases.

{pit}

Two of these pitfalls deserve special emphasis. First, documentation often describes defaults rather than the configuration actually running on a host. Verify with a command. Second, a control that produces no output is not necessarily working; it may simply be uninstrumented. Look for counters, logs, or state files that prove activity.

## Review questions with guidance

{qs}

When answering, cite the specific file, command, or kernel structure that supports your answer. A claim without a source is a guess, even when it sounds plausible. Keeping this discipline builds the habit of verifying technical statements, which is one of the most valuable skills in security work.

## Closing perspective

{topic} is one part of a larger system. Its value comes from being configured correctly, verified regularly, and combined with other controls. A mechanism that is misunderstood is worse than no mechanism, because it creates false confidence. Use the walkthrough and the review questions to test your understanding before you rely on the mechanism in a real environment.


## Conceptual foundations

Every mechanism in this chapter can be described at three levels. At the surface level it is a command or a configuration file. At the middle level it is a decision procedure that accepts or rejects an operation. At the deep level it is a data structure inside the kernel or a daemon. A student who learns only the surface level can follow a tutorial but cannot diagnose a failure. The sections above have moved between all three levels for {topic}. This section consolidates the ideas so that the transitions are explicit.

At the surface level, the observable behaviour of {topic} is what an operator sees. {focus} That behaviour is produced by a decision procedure. To understand the procedure, identify the inputs it reads, the rule it applies, and the output it returns. The inputs are usually state stored in a file, a kernel structure, or a counter. The rule is the policy or algorithm. The output is an allow or deny decision, a value returned to a caller, or a record written to a log.

At the middle level, the important question is where the decision happens. Some decisions are made in the kernel because they must be enforced on every operation. Others are made in user space by a daemon that configures kernel state. Confusing these two levels causes many mistakes. If a control is enforced in the kernel, a user-space process cannot bypass it by ignoring a configuration file. If a control is only a user-space convention, a privileged process can ignore it. Knowing which layer owns a decision tells you how strong the guarantee is.

At the deep level, mechanisms are represented by structures. Credentials live in a shared structure attached to a task. Policy rules are compiled into tables. Namespaces and cgroups are objects referenced by tasks. System calls are dispatched through a table. When a mechanism misbehaves, the explanation is often found in one of these structures: a stale value, a wrong label, a missing reference, or a cached decision. Reading kernel state through procfs and sysfs is a way to observe those structures without modifying them.

These three levels also explain why verification must be specific. A command that prints a configuration file checks the surface level. A command that reads kernel state checks the middle level. A command that exercises an operation checks the deployed result. A thorough audit uses all three. For example, reading a policy file proves that an administrator intended a rule; reading the active rule list proves the kernel accepted it; attempting the operation proves that the rule has the intended effect. Skipping any step leaves room for a silent mismatch.

Terminology deserves similar care. Many Linux security terms are overloaded. A user in one context is an account; in another it is an SELinux user identity. A capability in one context is a kernel privilege bit; in another it is a general ability. A policy in one context is a sudoers file and in another a compiled SELinux rule set. Always define the term before using it in an argument. This habit prevents confusion when several mechanisms are discussed together.

Finally, remember that documentation describes intent while the running system describes reality. Distribution defaults change, boot parameters override configuration, and other tools insert rules. The only reliable statement about a host is one backed by an observation made on that host. Record the command, the value, and the time. A short note with evidence is worth more than a long assumption.

## References

- [sysctl / kernel parameters](https://www.kernel.org/doc/html/latest/admin-guide/sysctl/) — Linux Kernel Organization. 2026. Accessed 2026-11-25.
- [Kernel Self-Protection Project](https://kernsec.org/wiki/index.php/Kernel_Self_Protection_Project) — kernsec. 2026. Accessed 2026-11-25.
- [CIS Benchmarks — Linux](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security. 2026. Accessed 2026-11-25.
- [Linux Audit subsystem documentation](https://www.kernel.org/doc/html/latest/admin-guide/audit.html) — Linux Kernel Organization. 2026. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. 2024. Accessed 2026-11-25.
