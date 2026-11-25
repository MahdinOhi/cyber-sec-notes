---
title: Linux Netfilter Framework
aliases:
  - Netfilter internals
  - kernel packet filtering hooks
tags:
  - linux
  - network
  - firewall
  - kernel
type: architecture
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Linux Netfilter Framework

> [!info]+ Key idea
>
> Netfilter is the kernel framework that hooks packets at defined points in the network stack. Firewall tools register rules on these hooks, so every packet can be inspected, altered, accepted, or dropped before it reaches its destination.

## Introduction and purpose

A firewall must see packets at the right moment. Too early and it lacks routing information. Too late and the packet may already have been delivered. Netfilter defines five hook points in the Linux network stack where rules can run.

Tools such as nftables and iptables are user-space configuration clients. The enforcement happens in the kernel. Understanding the hooks explains why a rule in one chain affects some traffic but not others.

## Internal operation

### The five hooks

- PREROUTING: a packet has just arrived, before routing. Destination address translation happens here.
- INPUT: a packet is destined for the local machine.
- FORWARD: a packet is being routed through the machine.
- OUTPUT: a packet is generated locally.
- POSTROUTING: a packet is about to leave, after routing. Source address translation happens here.

Each hook has a priority and a chain of rules. A packet traverses hooks according to its path.

```mermaid
flowchart TD
    A["Packet arrives on interface"] --> B["PREROUTING hook"]
    B --> R{"Routing decision"}
    R -->|"Local"| C["INPUT hook"]
    R -->|"Forward"| D["FORWARD hook"]
    L["Local process"] --> E["OUTPUT hook"]
    C --> F["Local process or socket"]
    D --> G["POSTROUTING hook"]
    E --> G
    G --> H["Packet leaves on interface"]
```

The diagram shows two paths. Traffic to the host passes PREROUTING and INPUT. Traffic through the host passes PREROUTING, FORWARD, and POSTROUTING. Locally generated traffic passes OUTPUT and POSTROUTING.

### Connection tracking

Netfilter includes conntrack (connection tracking). It records the state of each flow in a table, including source, destination, ports, protocol, and a state such as NEW, ESTABLISHED, RELATED, or INVALID. Stateful firewall rules use this information to allow reply traffic without an explicit rule for every direction.

The table has a maximum size controlled by `nf_conntrack_max`. Under heavy load a full table causes dropped connections, a common denial-of-service condition.

### Verdicts

A rule returns a verdict:

- ACCEPT: stop this chain and continue to the next hook.
- DROP: discard silently.
- REJECT: discard and send an error to the sender.
- RETURN: go back to the calling chain.
- JUMP or GOTO: move to a user-defined chain.
- SNAT or DNAT: translate addresses.
- LOG or MARK: record or tag the packet without a final decision.

### Rule traversal

The kernel evaluates rules in order. The first matching rule with a terminating verdict stops evaluation. This is why rule order matters. An early broad ACCEPT can make later restrictive rules ineffective.

## Security analysis

### Threats addressed

Netfilter limits exposed services, blocks unwanted traffic, and can restrict egress. It also supports NAT and port forwarding.

### Root causes of failure

The most common failure is an overly permissive default policy. The second is a rule order mistake. A third is conntrack table exhaustion under load.

### Detection and mitigation

Use counters to see which rules match. Log dropped packets with rate limits to avoid log floods. Monitor conntrack usage through `/proc/sys/net/netfilter/nf_conntrack_count`. See [[nftables-OS]] and [[iptables-OS]].

> [!note]+ Netfilter operates at layers 3 and 4
>
> It filters IP addresses, protocols, and ports. It does not understand application content. Web application firewalls operate higher in the stack.

## Practical implementation

### Read-only observation

```bash
sudo nft list ruleset                              # Show the active nftables ruleset
cat /proc/sys/net/netfilter/nf_conntrack_count     # Current tracked connections
cat /proc/sys/net/netfilter/nf_conntrack_max       # Maximum tracked connections
sudo conntrack -L | head -n 10                     # List tracked connections if tool installed
```

`nft list ruleset` prints the active rules. The conntrack files are read-only views. `conntrack -L` lists entries and needs root. All commands are read-only.

### A Python conntrack health check

```python
#!/usr/bin/env python3
'''Report connection tracking usage as a ratio.'''
from pathlib import Path

base = Path("/proc/sys/net/netfilter")
count_path = base / "nf_conntrack_count"
max_path = base / "nf_conntrack_max"
if not count_path.exists() or not max_path.exists():
    print("conntrack statistics unavailable")
    raise SystemExit
count = int(count_path.read_text(encoding="utf-8").strip())
maximum = int(max_path.read_text(encoding="utf-8").strip())
ratio = count / maximum if maximum else 0.0
print("conntrack", count, "of", maximum, "entries")
print("usage percent", round(ratio * 100, 1))
if ratio > 0.8:
    print("REVIEW: connection tracking table nearly full")
```

Both reads are from procfs and change nothing. Verification: compare with `cat` of the same files.

## Advanced topics

Netfilter supports bridge and inet families, so one ruleset can handle IPv4 and IPv6 together. `nft` uses the inet family for this purpose. Earley filtering and sets improve performance for large rule tables.

Hardware offload moves simple rules to network interface cards. This increases throughput but reduces flexibility. eBPF-based alternatives such as Cilium bypass parts of Netfilter for container traffic.

## Summary

Netfilter defines packet hooks at PREROUTING, INPUT, FORWARD, OUTPUT, and POSTROUTING. Rules run at these points with verdicts such as ACCEPT, DROP, and NAT. Conntrack adds stateful awareness. Tools like nftables configure the kernel; the kernel enforces the rules.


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


## Quick reference summary

Netfilter defines hook points at PREROUTING, INPUT, FORWARD, OUTPUT, and POSTROUTING. Packets traverse hooks according to whether they are local, forwarded, or generated. Rules on each hook return verdicts such as ACCEPT, DROP, REJECT, or NAT actions. Connection tracking records flow state so that established replies can be allowed with one rule. Tools such as nftables and iptables only configure these kernel hooks. Rule order determines the result because the first terminating verdict wins.

Use this summary as a map, not as a substitute for the detailed sections above. When a term is unfamiliar, return to the section that introduces it. When a command is unclear, check the relevant manual page and confirm the option on a lab host before relying on it.

A final study habit is to explain the material aloud. Choose one section and teach it to an imaginary beginner using only terms you have defined. Where you cannot continue without jargon, you have found a gap in your understanding. Revisit that part of the note and try again. This method is slow but reliable, and it turns a collection of facts into usable knowledge.


## Conceptual foundations

Every mechanism in this chapter can be described at three levels. At the surface level it is a command or a configuration file. At the middle level it is a decision procedure that accepts or rejects an operation. At the deep level it is a data structure inside the kernel or a daemon. A student who learns only the surface level can follow a tutorial but cannot diagnose a failure. The sections above have moved between all three levels for {topic}. This section consolidates the ideas so that the transitions are explicit.

At the surface level, the observable behaviour of {topic} is what an operator sees. {focus} That behaviour is produced by a decision procedure. To understand the procedure, identify the inputs it reads, the rule it applies, and the output it returns. The inputs are usually state stored in a file, a kernel structure, or a counter. The rule is the policy or algorithm. The output is an allow or deny decision, a value returned to a caller, or a record written to a log.

At the middle level, the important question is where the decision happens. Some decisions are made in the kernel because they must be enforced on every operation. Others are made in user space by a daemon that configures kernel state. Confusing these two levels causes many mistakes. If a control is enforced in the kernel, a user-space process cannot bypass it by ignoring a configuration file. If a control is only a user-space convention, a privileged process can ignore it. Knowing which layer owns a decision tells you how strong the guarantee is.

At the deep level, mechanisms are represented by structures. Credentials live in a shared structure attached to a task. Policy rules are compiled into tables. Namespaces and cgroups are objects referenced by tasks. System calls are dispatched through a table. When a mechanism misbehaves, the explanation is often found in one of these structures: a stale value, a wrong label, a missing reference, or a cached decision. Reading kernel state through procfs and sysfs is a way to observe those structures without modifying them.

These three levels also explain why verification must be specific. A command that prints a configuration file checks the surface level. A command that reads kernel state checks the middle level. A command that exercises an operation checks the deployed result. A thorough audit uses all three. For example, reading a policy file proves that an administrator intended a rule; reading the active rule list proves the kernel accepted it; attempting the operation proves that the rule has the intended effect. Skipping any step leaves room for a silent mismatch.

Terminology deserves similar care. Many Linux security terms are overloaded. A user in one context is an account; in another it is an SELinux user identity. A capability in one context is a kernel privilege bit; in another it is a general ability. A policy in one context is a sudoers file and in another a compiled SELinux rule set. Always define the term before using it in an argument. This habit prevents confusion when several mechanisms are discussed together.

Finally, remember that documentation describes intent while the running system describes reality. Distribution defaults change, boot parameters override configuration, and other tools insert rules. The only reliable statement about a host is one backed by an observation made on that host. Record the command, the value, and the time. A short note with evidence is worth more than a long assumption.

## References

- [Netfilter — packet filtering system](https://www.kernel.org/doc/html/latest/networking/netfilter.html) — Linux Kernel Organization. 2026. Accessed 2026-11-25.
- [nft(8) — Linux man-pages](https://man7.org/linux/man-pages/man8/nft.8.html) — Linux man-pages project. 2026. Accessed 2026-11-25.
- [iptables(8) — Linux man-pages](https://man7.org/linux/man-pages/man8/iptables.8.html) — Linux man-pages project. 2026. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. 2024. Accessed 2026-11-25.
- [sysctl / kernel parameters](https://www.kernel.org/doc/html/latest/admin-guide/sysctl/) — Linux Kernel Organization. 2026. Accessed 2026-11-25.
