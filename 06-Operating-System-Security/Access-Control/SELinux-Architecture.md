---
title: SELinux Architecture
aliases:
  - SELinux Architecture
  - Security Enhanced Linux
tags:
  - operating-system-security
  - access-control
  - linux
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# SELinux Architecture

> [!info]+ Key idea
>
> SELinux is a mandatory access control system built into the Linux kernel through security hooks. It labels subjects and objects, compares them with a loaded policy on every operation, and default denies anything the policy does not allow.

## Introduction and purpose

Ordinary Linux permissions let an owner decide who may use a file. SELinux adds a layer that the owner cannot override. Every process and object carries a security context, and a central policy says which contexts may perform which operations. A compromised web server cannot read user home directories even if file modes allow it, because the policy denies the flow. See [[MAC]] and [[Reference-Monitor]].

SELinux came from research on secure operating systems and was integrated into Linux through the Linux Security Modules framework. It is widely deployed on enterprise distributions and is a strong example of mandatory access control in a mainstream kernel. For the surrounding kernel design, see the path reference `03-Linux-Security/Linux-Security-Architecture-OS.md`.

> [!note+] Type enforcement
>
> SELinux primarily uses type enforcement: a process type and an object type are compared with rules. Levels and categories from multi level security are optional. Most deployments use the type enforcement part. See [[SELinux-Policy]].

## Depth level 1: fundamentals

### Security contexts

Every subject and object has a security context with four parts: user, role, type, and level. A typical context looks like `system_u:object_r:httpd_sys_content_t:s0`. The type is the most important part for ordinary policy. See the `ls -Z` and `ps -Z` commands in [[MAC]].

### Allow by policy only

SELinux denies an operation unless the loaded policy contains an allow rule. This is default deny. A file mode that grants access cannot override a SELinux denial. Conversely, an allow rule in SELinux does not grant access if the file mode denies it. Both checks must pass. See [[Default-Deny]] and [[Linux-File-Permissions]].

### Modes

SELinux has three modes. Enforcing denies and logs. Permissive logs what would be denied but allows the operation. Disabled turns off enforcement. Permissive mode is used for policy development and troubleshooting; leaving a system permissive in production removes the protection. See [[SELinux-Policy]].

## Depth level 2: technical internals

### LSM hooks

The Linux Security Modules framework places hooks at security critical points in the kernel, such as file open, process creation, socket operations, and system calls that change credentials. When an operation occurs, the kernel calls the registered module with the subject and object contexts. The module returns allow or deny. SELinux registers its hooks at boot. See [[Reference-Monitor]].

```mermaid
flowchart TD
    A["Process requests operation"] --> B["Kernel performs normal checks"]
    B --> C["LSM hook calls SELinux"]
    C --> D["Read subject context"]
    D --> E["Read object context"]
    E --> F["Look up allow rules in policy"]
    F --> G{"Rule permits"}
    G -->|No| H["Deny and log AVC message"]
    G -->|Yes| I["Allow operation"]
```

The hook is inside the kernel, so a process cannot skip it. The decision is added to the ordinary permission check rather than replacing it.

### Policy and access vector cache

The compiled policy is loaded into kernel memory at boot. To speed decisions, SELinux uses an access vector cache that stores recent subject, object, and operation decisions. When a policy changes, the cache is invalidated so stale decisions do not persist. See [[Permissions-and-Policies]].

### Context storage

File contexts are stored as extended attributes on supported file systems. Process contexts are stored in kernel credentials. Tools such as `semanage fcontext` define default contexts for paths, and `restorecon` applies them. A file created in an unexpected location may receive a default context that blocks access. See [[SELinux-Policy]].

## Depth level 3: security analysis

### Containing compromised services

The main benefit is confinement. A web server running as the httpd_t type can read web content labelled for it but cannot read arbitrary user files. A bug in the server does not grant access beyond the type. This is a direct answer to the Trojan horse problem of discretionary control. See [[DAC]].

### Denials and availability

A wrong label or missing rule causes a denial that can stop a service. This is the most common operational issue. Permissive mode and audit analysis let an administrator discover needed rules before enforcing. See [[Access-Control-Auditing]].

### Bypass and limitations

SELinux cannot protect against a flaw in the kernel or in the enforcement hooks. It does not cover covert channels or every kernel interface if a hook is missing. It also depends on correct labels. These limits mean it is layered with other controls. See [[Reference-Monitor]].

### Detection

SELinux denials are written to the audit log as AVC records. Tools such as `ausearch -m avc` and `sealert` interpret them. A spike in denials may indicate a misconfiguration or an attack. See [[Accounting-and-Auditing]].

## Depth level 4: practical implementation

Use a disposable Linux lab. Use a distribution with SELinux support, such as Fedora or RHEL, for these commands.

### Inspecting SELinux state

```bash
# Show the current enforcement mode
getenforce

# Show detailed status including policy name
sestatus

# List loaded modules that include SELinux
cat /sys/kernel/security/lsm
```

- `getenforce` prints Enforcing, Permissive, or Disabled.
- `sestatus` prints the mode, policy name, and policy version.
- `cat /sys/kernel/security/lsm` lists active modules. An entry for selinux confirms it is loaded.

Expected output on a Fedora-like lab is Enforcing and a policy name such as targeted. No special rights are needed. See [[MAC]].

### Inspecting contexts and denials

```bash
# Show the context of a process
ps -Z -p $$

# Show contexts of files
ls -Z /etc/passwd /var/www/html 2>/dev/null

# Search recent SELinux denials
sudo ausearch -m avc -ts recent | head -n 20
```

- `ps -Z` adds a context column. `$$` is the shell process ID.
- `ls -Z` prints the security context for each file.
- `ausearch -m avc` selects SELinux denial records. `-ts recent` limits the time range and `head` shortens output.

Expected output includes contexts with four colon separated parts. AVC records contain fields such as `scontext`, `tcontext`, and `tclass`. No special rights are needed to read contexts; audit search needs root. See [[SELinux-Policy]].

## Depth level 5: advanced topics

### Policy flavours

Distributions ship policies such as targeted, which confines selected services, and strict, which confines all subjects. Multi level security policies add levels and categories for confidentiality. MLS is used in high assurance environments and requires careful label management. See [[SELinux-Policy]].

### Booleans

SELinux booleans are switchable policy conditions. An administrator can change a boolean at runtime to allow a behaviour, such as a web server connecting to a database, without rebuilding the policy. Booleans are a controlled flexibility mechanism. List them with `getsebool -a`. See [[SELinux-Policy]].

### Containers and virtualization

SELinux is used to confine container runtimes and virtual machines. Each container can receive a distinct category so that one container cannot read another's files even if they share a file system. This is a strong isolation feature. See `03-Linux-Security/` in this vault.

### Comparison with AppArmor

| Aspect | SELinux | AppArmor |
|---|---|---|
| Basis | Labels and types | Path based profiles |
| Granularity | Very fine | Moderate |
| Default deny | System wide | Per confined process |
| Complexity | High | Lower |
| Typical distro | Fedora, RHEL | Ubuntu, Debian |

## Worked example: a web server denial

A web server cannot read a content file after it is moved from a home directory. `ls -Z` shows the file has a context associated with user home directories rather than web content. Running `restorecon` applies the default context for the path, or `semanage fcontext` defines one for a custom path. After the label is corrected, the read succeeds. The file mode never changed. This is a typical SELinux troubleshooting case. See [[SELinux-Policy]].

## Common mistakes and misconceptions

- Setting permissive mode permanently to stop denials.
- Changing file modes when the real cause is a label.
- Assuming an SELinux allow rule replaces the need for file permissions.
- Forgetting that contexts on new files come from parent directory rules.

## Summary

SELinux is a mandatory access control system in the Linux kernel. It labels processes and objects, checks them with a loaded policy through LSM hooks, and default denies unlisted operations. It confines compromised services but needs correct labels and careful policy work. Use permissive mode for development, not production.




## Applied practice

The best way to make the ideas in SELinux Architecture stick is to observe them in a disposable lab. Use a virtual machine with a snapshot you can restore, and never practise on a host you depend on. Record what you see before you change anything, because the first question in any investigation is what the configuration was at the time of the failure.

Start with a read only pass. Run the inspection commands from the practical section and save their output. Compare the output with the explanation in the internals section. If a field or a column does not match what the text described, find out why before continuing. A difference is often a distribution choice or a policy setting, and understanding it prevents a wrong conclusion later.

Next make one small change and observe the effect. Change one setting, run the same inspection command again, and describe the difference in a sentence. Then attempt an operation that should still succeed and one that should now fail. Testing both outcomes is important: a configuration change that fixes a denial while silently granting too much is worse than the original problem. Write down the expected result before you run the test so that you cannot reinterpret an unexpected outcome afterwards.

Finally check the audit trail. A security control that cannot explain its decisions is hard to trust. Find the log record for the change and for the allowed and denied operations. Confirm that the record contains the subject, the object, and the outcome. If it does not, note the gap and decide whether a rule needs to be added. This closes the loop between configuration, enforcement, and accountability.

When you finish, restore the snapshot and run the inspection commands one more time. The environment should match the starting state. If it does not, the difference is a reminder that a lab change can persist in ways that are not obvious. Keeping the lab reproducible is what allows you to repeat an experiment when an answer is uncertain.

### Questions to answer after the lab

1. Which value changed, and which command showed the change?
2. What operation was still allowed after the change, and why?
3. What operation was denied, and which layer produced the denial?
4. Which log entry recorded the event, and did it include the subject identity?
5. What would you check first if the same symptom appeared on a different host?

Answering these in writing turns a hands on exercise into knowledge you can reuse. A short lab notebook with one page per topic is enough. Review it before an exam or a real incident, because the commands and the reasoning fade faster than the general idea.

## Limits and cross references

### Where this mechanism falls short

A missing hook or a wrong label defeats the protection even when enforcement is on.

This limitation does not make the mechanism useless. It defines the job it can do and the jobs that must be handled elsewhere. A secure design assumes each layer has a gap and places an independent control beside it. When you review a system, name the gap explicitly and identify the control that covers it. If no control covers it, record that as a finding rather than assuming some other layer will catch the problem.

The same habit helps during troubleshooting. A refusal may come from the layer you are inspecting or from an adjacent one. Check the adjacent controls before you widen a rule, because a broad rule applied to the wrong layer creates exposure without fixing the denial.

### Related notes

- [[SELinux-Policy]] covers a related part of the same decision and is worth reading next.
- [[MAC]] covers a related part of the same decision and is worth reading next.
- [[AppArmor-Architecture]] covers a related part of the same decision and is worth reading next.
- [[Reference-Monitor]] covers a related part of the same decision and is worth reading next.

Read the related notes in sequence when you first meet this subject. On a second pass, use them as a checklist: each one asks a question that this note may not answer.

### Final checks

1. Can you state the subject side and the object side of the decision in your own words?
2. Can you name the layer that makes the final allow or deny decision?
3. Can you list one command that inspects the current configuration without changing it?
4. Can you describe one way the mechanism can be bypassed or misconfigured?
5. Can you name the log record that would prove a decision was made?

If any answer is uncertain, return to the internals section and work through the flow again before moving on.

## Scenario review

Labels and hooks turn a kernel wide policy into an unavoidable decision.

Work through the following short cases. Each one asks you to apply the rules from this note rather than repeat a definition. Write your answer in one or two sentences, then check it against the relevant section.

### Case 1

A file is moved from a home directory to a web root; describe the denial.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 2

A service is started with the wrong type; explain the result.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 3

A system runs in permissive mode; describe the risk.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

## References

- [SELinux documentation](https://selinuxproject.org/page/Main_Page) — SELinux Project. Accessed 2026-11-25.
- [Linux Security Modules documentation](https://www.kernel.org/doc/html/latest/admin-guide/LSM/index.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [Red Hat SELinux documentation](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/latest/html/using_selinux/) — Red Hat. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5, AC-3](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
- [[SELinux-Policy]] and [[MAC]].
