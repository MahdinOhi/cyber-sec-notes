---
title: AppArmor Architecture
aliases:
  - AppArmor Architecture
  - AppArmor
tags:
  - operating-system-security
  - access-control
  - linux
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# AppArmor Architecture

> [!info]+ Key idea
>
> AppArmor is a mandatory access control system for Linux that confines individual programs with path based profiles. It uses the Linux Security Modules hooks to enforce rules, and only programs with a loaded profile are restricted.

## Introduction and purpose

SELinux is powerful but complex. AppArmor was designed to be easier to adopt. Instead of labelling every file with a type, it identifies a program by its path and attaches a profile listing the files and operations that program may use. A confined web server can read its content directory and write its log directory, but nothing else. See [[SELinux-Architecture]] and [[MAC]].

AppArmor is widely used on Ubuntu and Debian distributions. It is path based, which makes profiles readable, but also means that a file rename or hard link can change behaviour. Understanding that tradeoff is central to using it well. See [[AppArmor-Profiles]].

> [!note+] Confinement is per program
>
> A program without a profile runs with ordinary Linux permissions only. AppArmor does not impose a system wide default deny. This is different from SELinux, which can confine all subjects. See [[SELinux-Architecture]].

## Depth level 1: fundamentals

### Profiles and confinement

A profile is a text file that names a program path and lists rules. Rules grant file access, network access, capability use, and execution of other programs. A profile in enforce mode blocks operations not listed. A profile in complain mode logs them without blocking. See [[AppArmor-Profiles]].

### Path based identity

AppArmor identifies a program by its executable path, resolved at load time. When that program runs, the kernel attaches its profile to the process. Child processes normally inherit the profile unless an execution rule changes it. This makes profiles intuitive because they refer to paths people recognise.

### Modes

A profile can be in enforce or complain mode. Enforce blocks and logs. Complain logs what would be blocked. Complain mode is used to learn behaviour before enforcing. See [[AppArmor-Profiles]].

## Depth level 2: technical internals

### LSM integration

AppArmor registers with the Linux Security Modules framework. Its hooks check file operations, network operations, capability use, and execution. When a confined process performs an action, the hook compares the action with the profile rules. If no rule allows it, the operation is denied in enforce mode. See [[Reference-Monitor]].

```mermaid
flowchart TD
    A["Process performs operation"] --> B["LSM hook calls AppArmor"]
    B --> C{"Process has a profile"}
    C -->|No| D["Allow, no confinement"]
    C -->|Yes| E["Compare operation with profile rules"]
    E --> F{"Rule allows"}
    F -->|No| G["Deny in enforce mode or log in complain mode"]
    F -->|Yes| H["Allow operation"]
```

The branch at C is important: unconfined processes are not affected. A security policy that assumes all processes are confined must verify profile coverage.

### Profile attachment

When an executable starts, AppArmor resolves its path and looks for a matching profile. Profiles are loaded into the kernel by the AppArmor service at boot. Tools such as `aa-status` show which profiles are loaded and which processes are confined. See [[AppArmor-Profiles]].

### Path resolution issues

Because profiles use paths, a program executed through a different path may not match its profile. Hard links and bind mounts can also change the path seen at check time. AppArmor resolves paths in the context of the process file system namespace. Test carefully when containers or chroots are involved.

## Depth level 3: security analysis

### Containing application compromise

A confined program cannot read files outside its profile even if the user could. A compromised web server cannot read SSH keys or modify system binaries. This is the main benefit and it is achieved with a small, readable profile. See [[Privilege-Escalation-AC]].

### Coverage gaps

Any program without a profile is unconfined. An attacker who can start a different binary in the same session may escape confinement. Profiles should therefore include execution rules that confine the programs a service may launch. See [[AppArmor-Profiles]].

### Path weaknesses

A path based rule can be bypassed if an attacker can create a file at a path that the profile allows, such as a writable directory included in a broad rule. Careful profile design limits write access to directories the program truly needs. Hard links can also create alternate paths to the same file. See [[Complete-Mediation]].

### Detection

AppArmor denials appear in the audit or system log. Tools such as `aa-status` and `dmesg` show loaded profiles and recent denials. A spike in denials after an update indicates profile drift. See [[Access-Control-Auditing]].

## Depth level 4: practical implementation

Use a disposable Linux lab with AppArmor support, such as Ubuntu. Inspecting state is read-only.

### Inspecting AppArmor state

```bash
# Show AppArmor status and loaded profiles
sudo aa-status

# List AppArmor modules and kernel support
cat /sys/kernel/security/lsm

# Show kernel messages about AppArmor denials
sudo dmesg | grep -i apparmor | tail -n 20
```

- `aa-status` prints the enforcement status, loaded profiles, and confined processes.
- `cat /sys/kernel/security/lsm` lists active modules; look for apparmor.
- `dmesg | grep -i apparmor` filters kernel messages. `tail -n 20` shows the latest lines.

Expected output on Ubuntu lists many profiles in enforce mode. No special rights are needed for the lsm file; the other commands need root.

### Viewing a profile

```bash
# List available profile files
ls /etc/apparmor.d

# Show a representative profile
cat /etc/apparmor.d/usr.sbin.nginx 2>/dev/null || echo "profile not installed"

# Show processes and their confinement state
ps -efZ | grep -i apparmor | head -n 10
```

- `ls /etc/apparmor.d` lists profile files named after executable paths.
- `cat` shows a profile. The fallback message handles a profile that is not installed.
- `ps -efZ` adds a security column. `grep` and `head` filter and shorten output.

Expected output includes rules such as `/var/www/** r,` and capability lines. See [[AppArmor-Profiles]].

## Depth level 5: advanced topics

### Complain mode workflow

Deploy a new profile in complain mode, run the application through its normal workload, review the generated events, refine the profile, then switch to enforce. Tools such as `aa-genprof` and `aa-logprof` help build profiles from logs. Review suggestions because a permissive suggestion can widen access too much. See [[AppArmor-Profiles]].

### AppArmor and containers

Container runtimes often provide AppArmor profiles for containers. A default profile blocks many privileged operations while allowing common application behaviour. Custom profiles can give a container exactly the access it needs. See `03-Linux-Security/` in this vault.

### Comparison with SELinux

| Aspect | AppArmor | SELinux |
|---|---|---|
| Identity | Executable path | Security label and type |
| Scope | Confined programs only | Can confine all subjects |
| Default deny | Per profile | System wide |
| Readability | High | Lower |
| Path sensitivity | Yes | No |

### Limitations

AppArmor does not label files, so it cannot express rules based on data sensitivity as naturally as SELinux. It depends on path stability and does not confine programs without profiles by default. These limits are acceptable in many desktop and server scenarios but not in high assurance environments.

## Worked example: confining a small service

A custom daemon runs as a dedicated user. An administrator writes a profile that allows reading its configuration, writing its log file, and binding one port. All other file access is denied. They load the profile in complain mode, run the daemon through its tasks, add any legitimate rules found, then switch to enforce. They verify with `aa-status` that the process is confined and confirm that a denied read is logged. See [[AppArmor-Profiles]].

## Profile development workflow

A safe workflow turns an untrusted program into a confined one without breaking it. Start by identifying the executable path and creating a profile in complain mode. Run the program through its normal tasks while a representative user exercises it. Collect the denials from the log and decide for each whether the behaviour is legitimate. Add narrow rules for legitimate paths and leave violations unlisted so they remain denied when enforcement begins.

Repeat the cycle with different workloads. A profile built from a single test often misses paths used only during error handling, updates, or maintenance. Include these in the test plan. Once no legitimate denials remain, switch to enforce mode and monitor for new ones for a defined period. Keep a rollback plan until the profile has survived real use. See [[AppArmor-Profiles]].

## Interactions with other controls

AppArmor is one layer. It does not replace file modes, capabilities, or mandatory labels from another module if both are loaded. On Linux only one major mandatory module is typically active, so a host uses either SELinux or AppArmor. When AppArmor is active, ordinary file permissions still apply: a profile rule that allows a file does not override a mode that denies it. Both must permit the operation. See [[Linux-File-Permissions]].

Capabilities interact in a similar way. A profile can grant capability use, but the process must also hold the capability in its permitted set. Removing capabilities from a service and then writing a narrow profile gives two independent barriers. This is defence in depth applied inside one host.

## Deployment considerations

Distribution profiles cover many common services out of the box. Review the loaded set with `aa-status` and confirm which profiles are in enforce mode. A system with many profiles in complain mode is not enforcing as much as an administrator may assume. Include profile mode in routine compliance checks. Custom software needs its own profile; without one it runs unconfined regardless of how strict the rest of the system is.

## Troubleshooting denials

When a confined program fails, follow a fixed sequence. First confirm that the process is actually confined and identify the active profile with `aa-status`. A process running without a profile is not being blocked by AppArmor at all, so the cause lies elsewhere. Next find the denial in the log and read the profile name, the path, and the requested permission. Then decide whether the path is a legitimate part of the program's behaviour. If it is, add the narrowest rule that permits it. If it is not, the denial is doing its job and the program or its input is the problem.

A frequent source of confusion is a file that was renamed or moved. Because profiles use paths, a rule for the old path no longer matches. The program then fails after what looks like an unrelated change. Check the current path against the profile before changing the profile itself. Hard links and bind mounts can produce a similar effect by presenting a different path for the same data.

Another source is inherited execution. A confined program that starts a helper may have the helper confined by a different profile through a transition rule. If that helper fails, the active profile is not the one you expect. Include child processes in the test plan. See [[AppArmor-Profiles]].

## Common mistakes and misconceptions

- Assuming all processes are confined by AppArmor.
- Writing broad path rules that include writable directories.
- Leaving a profile in complain mode permanently.
- Forgetting that hard links and alternate paths can change behaviour.

## Summary

AppArmor confines programs with path based profiles enforced through LSM hooks. Only programs with profiles are restricted. Profiles use enforce or complain mode and are developed by observing real behaviour. Use narrow rules, confine child processes, and watch for path based weaknesses. Verify confinement with `aa-status` and keep profiles in enforce mode after development. When a confined program fails, confirm that a profile is active before changing the rules, and remember that a renamed path or a different hard link can change the match. File modes and capabilities still apply, so a profile grant does not bypass an ordinary denial. Include error handling and maintenance workloads in the profile test plan because those paths are easy to miss.




## Applied practice

The best way to make the ideas in AppArmor Architecture stick is to observe them in a disposable lab. Use a virtual machine with a snapshot you can restore, and never practise on a host you depend on. Record what you see before you change anything, because the first question in any investigation is what the configuration was at the time of the failure.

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

Unconfined programs remain outside the policy entirely.

This limitation does not make the mechanism useless. It defines the job it can do and the jobs that must be handled elsewhere. A secure design assumes each layer has a gap and places an independent control beside it. When you review a system, name the gap explicitly and identify the control that covers it. If no control covers it, record that as a finding rather than assuming some other layer will catch the problem.

The same habit helps during troubleshooting. A refusal may come from the layer you are inspecting or from an adjacent one. Check the adjacent controls before you widen a rule, because a broad rule applied to the wrong layer creates exposure without fixing the denial.

### Related notes

- [[AppArmor-Profiles]] covers a related part of the same decision and is worth reading next.
- [[SELinux-Architecture]] covers a related part of the same decision and is worth reading next.
- [[MAC]] covers a related part of the same decision and is worth reading next.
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

Path based confinement is easy to read but depends on the stability of the paths it names.

Work through the following short cases. Each one asks you to apply the rules from this note rather than repeat a definition. Write your answer in one or two sentences, then check it against the relevant section.

### Case 1

A confined program is moved to a new path; predict the effect on its profile.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 2

Only some processes are confined; explain what happens to the rest.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 3

A helper fails after a confined program starts it; identify which profile is active.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

## References

- [AppArmor documentation](https://gitlab.com/apparmor/apparmor/-/wikis/home) — AppArmor Project. Accessed 2026-11-25.
- [Ubuntu AppArmor documentation](https://documentation.ubuntu.com/server/how-to/security/apparmor/) — Canonical. Accessed 2026-11-25.
- [Linux Security Modules documentation](https://www.kernel.org/doc/html/latest/admin-guide/LSM/index.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5, AC-3](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
- [[AppArmor-Profiles]] and [[SELinux-Architecture]].
