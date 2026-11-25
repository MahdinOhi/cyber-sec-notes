---
title: auditd Daemon
aliases:
  - audit daemon
  - auditd configuration
tags:
  - linux
  - auditing
  - tool
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# auditd Daemon

> [!info]+ Key idea
>
> auditd is the user-space daemon that collects kernel audit records and writes them to disk. Its configuration controls log location, rotation, disk space thresholds, and what happens when the disk is full.

## Introduction and purpose

The kernel produces audit records but does not store them permanently. auditd (audit daemon) reads records from a netlink socket and writes them to `/var/log/audit/audit.log`. It also manages log rotation and applies rules at startup.

A well-configured auditd keeps enough history for investigation without filling the disk.

## Internal operation

### Configuration file

`/etc/audit/auditd.conf` controls behaviour. Important settings include:

- `log_file`: destination path.
- `log_format`: raw or interpreted.
- `max_log_file`: size in megabytes before rotation.
- `num_logs`: number of rotated files to keep.
- `space_left`: threshold in megabytes that triggers a warning.
- `space_left_action`: action at that threshold, such as `syslog` or `email`.
- `admin_space_left`: critical threshold.
- `disk_full_action`: action when the disk is full, such as `suspend` or `halt`.
- `flush`: how often records are synchronised to disk.
- `dispatcher`: program called for actions.

### Rule files

Rules are stored in `/etc/audit/rules.d/audit.rules` and loaded by `augenrules`, which concatenates `.rules` files. The legacy `/etc/audit/audit.rules` is also seen. At startup the daemon loads the rules into the kernel.

### Data flow

```mermaid
flowchart TD
    A["Kernel audit queue"] --> B["Netlink socket"]
    B --> C["auditd reads records"]
    C --> D{"Disk space OK?"}
    D -->|"Yes"| E["Write to audit.log"]
    D -->|"No"| F["Trigger space_left_action"]
    E --> G["Rotate when max_log_file reached"]
```

### Dispatcher and plugins

The `audisp` dispatcher forwards records to plugins. Common plugins send records to syslog or a remote collector. This separates collection from analysis.

## Security analysis

### Threats addressed

Reliable storage preserves evidence. Disk-full actions prevent silent loss. Remote forwarding protects records if the host is compromised.

### Root causes of failure

A full disk is the most common failure. Another is a stop signal to auditd during maintenance, which leaves records queued.

### Detection and mitigation

Check `systemctl status auditd`. Review `/var/log/audit/audit.log` size. Alert on disk usage. Test the dispatcher in a lab.

## Practical implementation

### Read-only inspection

```bash
sudo systemctl status auditd --no-pager    # Show daemon state
sudo augenrules --check                    # Validate rule files without loading
grep -v '^#' /etc/audit/auditd.conf        # Show non-comment configuration lines
du -h /var/log/audit/                      # Show audit log disk usage
```

`--check` validates rules. `grep -v '^#'` hides comments. `du -h` reports disk usage in human-readable form. All commands are read-only.

### A Python auditd configuration checker

```python
#!/usr/bin/env python3
'''Check that key auditd settings are present and non-empty.'''
from pathlib import Path

path = Path("/etc/audit/auditd.conf")
settings = {}
for line in path.read_text(encoding="utf-8").splitlines():
    stripped = line.strip()
    if not stripped or stripped.startswith("#") or "=" not in stripped:
        continue
    key, _, value = stripped.partition("=")
    settings[key.strip()] = value.strip()
for key in ["log_file", "max_log_file", "num_logs", "space_left_action", "disk_full_action"]:
    print(key, settings.get(key, "MISSING"))
```

The script reads configuration only. `partition("=")` splits once. It reports missing keys. Verification: compare with `grep` of the file.

## Advanced topics

High-volume systems use separate partitions for audit logs and set `flush=incremental_async` for performance, accepting a small risk of losing the most recent records on a crash. Security-sensitive systems prefer synchronous flushing despite the cost.

Immutable audit rules, set with `-e 2`, require a reboot to change. They prevent an attacker from disabling auditing without restarting the machine.

## Summary

auditd writes kernel audit records to disk and manages rotation and disk-full behaviour. Configure it in `auditd.conf`, load rules from `rules.d`, and monitor disk space. Forward records centrally for stronger evidence.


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

- [auditd.conf(5) — Linux man-pages](https://man7.org/linux/man-pages/man5/auditd.conf.5.html) — Linux man-pages project. 2026. Accessed 2026-11-25.
- [auditctl(8) — Linux man-pages](https://man7.org/linux/man-pages/man8/auditctl.8.html) — Linux man-pages project. 2026. Accessed 2026-11-25.
- [Linux Audit subsystem documentation](https://www.kernel.org/doc/html/latest/admin-guide/audit.html) — Linux Kernel Organization. 2026. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. 2024. Accessed 2026-11-25.
- [sysctl / kernel parameters](https://www.kernel.org/doc/html/latest/admin-guide/sysctl/) — Linux Kernel Organization. 2026. Accessed 2026-11-25.
