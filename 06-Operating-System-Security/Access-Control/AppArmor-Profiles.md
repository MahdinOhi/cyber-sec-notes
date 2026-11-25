---
title: AppArmor Profiles
aliases:
  - AppArmor Profiles
  - AppArmor Profile Rules
tags:
  - operating-system-security
  - access-control
  - linux
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# AppArmor Profiles

> [!info]+ Key idea
>
> An AppArmor profile is a plain text rule set attached to a program path. It lists the files, capabilities, network operations, and child executables the program may use, and anything not listed is denied in enforce mode.

## Introduction and purpose

Profiles are where AppArmor policy lives. A good profile is small, specific, and readable. It expresses the expected behaviour of one program: which configuration it reads, where it writes logs, which ports it uses, and which helpers it may start. When the program does something outside that set, AppArmor blocks or logs it. See [[AppArmor-Architecture]].

Profile development is a practical skill. The safe method is to start in complain mode, exercise the program, review the logged events, and refine the rules before enforcing. See [[AppArmor-Profiles]] related reading at the end.

> [!note+] Profile names follow paths
>
> A profile for `/usr/sbin/nginx` is usually stored as `/etc/apparmor.d/usr.sbin.nginx`. The name encodes the executable path. This makes profiles easy to find but ties them to path stability.

## Depth level 1: fundamentals

### Profile structure

A profile begins with a header naming the executable path and an optional include. The body contains rules. File rules specify a path and a permission set. Capability rules name a Linux capability. Network rules allow a family and type. Execute rules control which programs may be started and how the child is confined. See [[Linux-Capabilities]].

### File permissions in profiles

Common file permissions are `r` for read, `w` for write, `a` for append, `x` for execute, and `k` for lock. A rule such as `/var/log/myapp.log w,` allows writing that file. Wildcards and glob patterns match sets of paths. A trailing comma ends each rule.

### Include files

Includes pull in shared rule sets, such as base abstractions for common library access. They reduce repetition. Overly broad includes can widen a profile, so review what an include grants. See [[AppArmor-Architecture]].

## Depth level 2: technical internals

### Loading and attaching

Profiles are compiled and loaded into the kernel by the AppArmor service. When a program starts, the kernel resolves its path and attaches the matching profile to the process. The profile stays with the process for its lifetime unless an execution rule changes it. See [[AppArmor-Architecture]].

```mermaid
flowchart TD
    A["Profile source in /etc/apparmor.d"] --> B["Compile and load into kernel"]
    B --> C["Program starts"]
    C --> D["Kernel resolves executable path"]
    D --> E{"Matching profile exists"}
    E -->|No| F["Process unconfined"]
    E -->|Yes| G["Attach profile to process"]
    G --> H["Check each operation against rules"]
```

The branch to unconfined is important. Verify profile attachment with `aa-status` after loading.

### Modes and transitions

A profile is marked enforce or complain. In enforce mode, a rule violation is denied and logged. In complain mode, it is logged but allowed. An execute rule can specify a transition so that a child process receives a different profile, which supports least privilege for helpers.

### Audit events

Denials appear in the system log with the profile name, the attempted path, and the denied permission. Tools such as `aa-logprof` turn these events into suggested rules. Review each suggestion before accepting it. See [[Accounting-and-Auditing]].

## Depth level 3: security analysis

### Narrow versus broad rules

A rule such as `/home/** rw,` gives the program access to all user home files. A narrow rule naming one directory is much safer. A common mistake is to broaden a rule to silence a denial without understanding why it happened. See [[Least-Privilege]].

### Path based bypass

If a program can write to a directory covered by a broad read rule, it may create a file there and then read it. Hard links can give a different path to the same file. Profiles should avoid broad rules over writable locations. See [[Complete-Mediation]].

### Unconfined children

A confined program that starts an unconfined helper escapes its policy. An execute rule should either confine the child with a specific profile or deny the execution. Audit child process behaviour during profile development. See [[Privilege-Escalation-AC]].

### Detection

Monitor AppArmor denials and profile changes. A new denial after a software update means the profile may need review. Alert when a profile is switched from enforce to complain. See [[Access-Control-Auditing]].

## Depth level 4: practical implementation

Use a disposable Linux lab with AppArmor. Install `apparmor-utils` if tools are missing.

### Inspecting profiles

```bash
# List profile files
ls /etc/apparmor.d

# Show a profile file
cat /etc/apparmor.d/usr.sbin.nginx 2>/dev/null || echo "not installed"

# Show loaded profiles and confinement status
sudo aa-status
```

- `ls` lists profile files.
- `cat` displays a profile. The fallback message handles an absent file.
- `aa-status` prints loaded profiles, modes, and confined processes.

Expected output includes rule lines like `/var/log/nginx/*.log w,` and capability lines. No special rights are needed to read profile files; `aa-status` needs root.

### A minimal profile in the lab

Create a file `/etc/apparmor.d/lab.demo` with the following content. Use a disposable lab and a harmless test program.

```text
#include <tunables/global>

/usr/local/bin/lab-demo {
  #include <abstractions/base>

  /usr/local/bin/lab-demo r,
  /etc/lab-demo.conf r,
  /var/log/lab-demo.log w,
  network inet stream,
}
```

Explanation:

- The include with tunables defines common path variables.
- The header names the executable path.
- `abstractions/base` grants common library and system file access.
- The first rule allows reading the executable.
- The next two rules allow reading one configuration file and writing one log file.
- `network inet stream` allows IPv4 stream sockets.
- Anything else is denied in enforce mode.

```bash
# Load the profile in complain mode first
sudo apparmor_parser -C -a /etc/apparmor.d/lab.demo

# After reviewing logs, load in enforce mode
sudo apparmor_parser -r -a /etc/apparmor.d/lab.demo

# Verify status
sudo aa-status
```

- `apparmor_parser -C -a` adds the profile in complain mode.
- `-r -a` replaces and loads it in enforce mode.
- `aa-status` confirms the profile is loaded and its mode.

Expected result is a confined process when the program runs. Keep this in the lab and remove the profile with `apparmor_parser -R` when finished. See [[AppArmor-Architecture]].

## Depth level 5: advanced topics

### Profile development tools

`aa-genprof` creates a starting profile by watching a program, and `aa-logprof` turns logged denials into rules. These tools speed development but their suggestions must be reviewed. A generator tends to propose broad rules when it sees many paths. See the AppArmor documentation.

### Abstractions and tunables

Abstractions are reusable rule sets for common tasks such as DNS or user home access. Tunables define variables for paths that differ between systems. Use them to keep profiles portable. Review the content of an abstraction before including it, because it grants real rights.

### Containers and profiles

Container runtimes can attach a profile to every container process. A default profile blocks mount and raw socket operations while allowing normal application work. Custom profiles give per application control. See `03-Linux-Security/` in this vault.

### Comparison with SELinux policy

| Aspect | AppArmor profile | SELinux policy |
|---|---|---|
| Identity | Path | Type label |
| Learning | Complain mode | Permissive mode |
| Default deny | Per profile | System wide |
| Readability | High | Lower |
| File label needed | No | Yes |

## Worked example: tightening a profile

A profile for a small service contains `/srv/app/** rw,` because it was generated automatically. An administrator reviews logs and finds the service only reads `/srv/app/config/` and writes `/srv/app/cache/`. They replace the broad rule with two narrow rules, switch to enforce, and run the service through its workload. No new denials appear and the service still works. The profile now grants much less power. See [[Least-Privilege]].

## Profile syntax in detail

A profile body can contain several rule families. File rules take a path and a permission set. The path may include glob patterns such as a single star for one path component or a double star for many. A variable defined in tunables can stand for a common prefix. Prefixes modify a rule: a leading `owner` restricts it to files the process owns, and a leading `audit` forces a log entry even when the rule allows the operation. File permissions include read, write, append, execute, and lock. A trailing comma is required.

Capability rules name a Linux capability in lowercase without the `CAP_` prefix, for example `capability net_bind_service,` allows binding a low port. Network rules name a family and type, such as `network inet stream,` for IPv4 TCP sockets. Execute rules use `px` to transition to a named profile, `ux` to run unconfined, and `cx` to transition to a child profile. An unconfined transition is a deliberate decision and should be rare.

Include files pull in shared rules. The base abstraction grants access to common libraries and runtime files that nearly every program needs. Other abstractions cover name service lookup, user home access, and X11. Review an abstraction before including it because it grants real rights, and a broad abstraction can dominate a narrow profile. See [[AppArmor-Architecture]].

## Patterns for common services

A web service profile typically allows reading its configuration and content directory, writing logs and a cache, binding its listen port, and executing a small set of helpers. It should not allow reading user home directories, SSH keys, or system binaries beyond libraries. A database service profile allows its data directory and a specific socket, with no network access beyond what clients need. A desktop application profile allows its own configuration directory and user selected files through an interface rather than a broad home rule.

Each pattern shares a method: list the resources the program needs, write rules for exactly those, and deny everything else by omission. Avoid a rule that grants write to a directory the program also reads broadly, because content written there can become new input. This is the path based version of a confused deputy. See [[Complete-Mediation]].

## Learning from logs

Complain mode records would-be denials as audit events. A log entry includes the profile name, the operation, the path, and the denied permission. A tool such as `aa-logprof` can turn a set of entries into suggested rules. Treat suggestions as a starting point, not a final answer. A tool that sees a program reading many files in a directory may suggest a broad directory rule where several specific rules would be safer. Review each suggestion against the expected behaviour of the program.

Run the learning workload in a clean environment. If the machine already has unrelated denials, the generated profile will include rules for noise. Start with a fresh log, exercise the program through normal tasks, then stop collection. Repeat for maintenance tasks and error paths, which are often the only way some rules appear. Once the profile is stable, switch to enforce mode and keep monitoring for a defined observation period.

## Worked example: an unconfined script

A small Python script reads a configuration file and writes a status file. An administrator writes a profile that allows reading the interpreter and libraries through the base abstraction, reading one configuration file, writing one status file, and nothing else. They load it in complain mode, run the script with representative inputs, and review the log. The log shows an unexpected read of a locale file, which is legitimate through an abstraction rather than a new rule. They switch to enforce mode and verify that an attempt to open an unrelated file is denied. The profile now contains only the rules the script needs. See [[AppArmor-Architecture]].

## Comparison with SELinux and Windows controls

AppArmor is path based and per program. SELinux is label based and can confine the whole system. Windows integrity levels are a single ordered rating that mainly blocks writes up. Each approach answers a different question. AppArmor asks what this program may touch; SELinux asks what this labelled subject may do to this labelled object; integrity levels ask whether the subject level is high enough to write the object. A host normally uses one major Linux mandatory module, so choose based on the need. AppArmor suits a small set of applications that are easy to describe by path. SELinux suits an environment that needs uniform rules across all subjects. See [[SELinux-Architecture]].



## Scenario review

A profile is a precise description of expected program behaviour written as rules.

Work through the following short cases. Each one asks you to apply the rules from this note rather than repeat a definition. Write your answer in one or two sentences, then check it against the relevant section.

### Case 1

A generated profile grants a whole directory; narrow it to the paths the program actually uses.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 2

A profile stays in complain mode; describe the risk and the step to correct it.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 3

A new version of the program reads a new file; describe the update process.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

## Review questions and key terms

### Key terms

- Profile: a text rule set attached to a program path
- Enforce mode: profile state that blocks unlisted operations
- Complain mode: profile state that logs but does not block
- Abstraction: a reusable file of common rules included by a profile
- Execute transition: a rule that gives a child process a chosen profile
- Attenuation: narrowing a capability before passing it to a child

### Review questions

1. What four families of rules can a profile contain?
2. Why must generated rules be reviewed before they are loaded?
3. How does a renamed path break a profile rule?
4. What role do abstractions and tunables play in portability?
5. Why must child processes be included in a profile test plan?

Answering these questions without looking back is a good test of understanding. If an answer is uncertain, revisit the corresponding section before moving to the next note.

## Common mistakes and misconceptions

- Leaving a profile in complain mode after development.
- Accepting generated rules without reviewing them.
- Writing broad rules over writable directories.
- Forgetting to confine child processes with execute rules.

## Summary

AppArmor profiles are text rules attached to program paths. They list allowed files, capabilities, network operations, and child executables, with anything else denied in enforce mode. Develop in complain mode, write narrow rules, review generated suggestions, and verify confinement with `aa-status`.

## References

- [AppArmor documentation](https://gitlab.com/apparmor/apparmor/-/wikis/home) — AppArmor Project. Accessed 2026-11-25.
- [apparmor.d(5) — Linux manual page](https://man7.org/linux/man-pages/man5/apparmor.d.5.html) — Linux man-pages project. Accessed 2026-11-25.
- [Ubuntu AppArmor guide](https://documentation.ubuntu.com/server/how-to/security/apparmor/) — Canonical. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5, AC-3](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
- [[AppArmor-Architecture]] and [[SELinux-Policy]].
