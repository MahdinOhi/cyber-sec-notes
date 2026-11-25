---
title: Process Masquerading
aliases:
  - Process Masquerading
tags:
  - operating-system-security
  - process-security
  - detection
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Process Masquerading

> [!info]+ Key idea
>
> Process masquerading makes a process appear to be something it is not, by copying a trusted name, changing a displayed command line, or placing a file in a trusted-looking directory. Detection depends on verifying identity rather than trusting labels.

## Introduction

Security analysts often start with names. A process called `svchost.exe` or `explorer.exe` looks familiar. Attackers know this and use names to blend in. Process masquerading is the set of techniques that make a process appear legitimate while its behaviour is not.

Masquerading is different from injection. Injection changes what a trusted process runs; masquerading changes what an untrusted process is called. Both defeat name-based trust, so the defensive response is similar: verify with multiple independent attributes.

This note explains the common forms of masquerading, the telemetry that reveals each one, detection rules, and mitigation. All examples are conceptual or use harmless lab exercises. See [[Process-Hollowing-Concepts]] for the related case where the name stays right but the code changes.

> [!warning]+
>
> Do not create misleading copies of system binaries on production systems. Use an isolated virtual machine with a snapshot for any experiment.

## Common Forms

Names and paths. An attacker copies a malicious executable to a file named like a system utility, or places it in a directory with a trusted-looking name. The process list shows a familiar label while the executable is unknown.

Command-line spoofing. On Linux, a program can change the memory that holds its argument vector, so `/proc/<pid>/cmdline` reports a different command line than the one used at launch. The process identifier and executable path remain correct. This is why command line alone is not proof of identity.

Right-to-left override characters. A filename can include a Unicode control character that reverses the displayed order of text. A file named to appear as a PDF may actually have an executable extension. This is a presentation trick that affects human review, not kernel behaviour.

Path similarity. A binary placed in `C:\Windows\System32\` lookalike directories or in a user-writable path with a similar name can fool a quick glance. Checking the full canonical path reveals the difference.

Parent spoofing. A process can be started so that its recorded parent appears to be a trusted program. This is a related technique covered in [[Parent-and-Child-Processes]]. The tree looks normal while the true origin is hidden.

Executable name reuse. A legitimate program can be renamed and used to host malicious behaviour through configuration or scripts. The name is genuine but the role has changed.

## The Verification Diagram

```mermaid
flowchart TD
    A["Process observed"] --> B["Reported name"]
    A --> C["Full executable path"]
    A --> D["File hash"]
    A --> E["Command line"]
    A --> F["Parent and start time"]
    C --> G["Compare with baseline"]
    D --> G
    E --> H["Compare with expected arguments"]
    F --> I["Compare with known trees"]
    G --> J["Consistent or inconsistent"]
    H --> J
    I --> J
```

The diagram shows that a single attribute is weak. Consistency across path, hash, command line, and parentage gives confidence. Any inconsistency is a reason to investigate further.

## Observable Telemetry

Windows sources:

Sysmon event identifier 1 records the executable path, the command line, the parent, and a hash. This single event provides four of the attributes in the diagram. A hash that does not match the known good value for that path is a strong signal.

Windows Security event 4688 records process creation with command line when auditing is enabled. It may not include a hash, so Sysmon is richer.

File system auditing records the creation of new executables in sensitive directories. A new binary in a system directory deserves attention even before it runs.

Linux sources:

Audit rules on `execve` record the executable path and command line. Comparing them reveals mismatches.

`/proc/<pid>/exe` is a symbolic link to the file that was executed. Even if the command line was changed, this link points to the real executable. `/proc/<pid>/cmdline` shows the current argument vector. Differences between the two are suspicious.

```bash
readlink /proc/self/exe
tr '\0' ' ' < /proc/self/cmdline
```

`readlink` resolves the executable link. The `tr` command converts null separators in the command line into spaces so the text is readable. The expected output is a path and a command line. For a normal process they agree. See [[Linux-proc-Process]].

## Detection Logic

Build detections around inconsistency.

Compare the hash of the executable at a given path with a known baseline. A mismatch means the file was replaced or the path is being impersonated.

Compare the full canonical path with an allow list of legitimate locations. A process named like a system utility but running from a user profile is suspicious.

Compare the command line with what that program normally receives. A system utility launched with no arguments from an office application is unusual.

Compare parentage with known trees. A trusted program started by a script interpreter may be legitimate in some environments and impossible in others. Baseline first.

Look for Unicode control characters in filenames and command lines. These are rare in legitimate software and are a strong signal of presentation tricks.

> [!note]+
>
> A single inconsistency is a lead, not a conclusion. Legitimate installers and updaters often break assumptions. Combine signals and test rules against clean systems.

## Mitigation

Mitigation reduces the value of a convincing name.

Use application control. A product that permits only approved executables blocks a renamed malicious binary regardless of its name. Windows Defender Application Control is a strong example.

Protect system directories. Restrict write access so an attacker cannot drop a lookalike binary where trusted programs live.

Collect hashes. A detection system that records executable hashes can compare against known good values. Without hashes, path-based rules are easy to fool.

Avoid name-based allow lists. Rules that allow anything called a specific name are unsafe. Use path plus hash plus signer information.

Educate analysts. Training should emphasise verifying identity with multiple attributes. A process list is a starting point, not evidence.

## Safe Lab Exercise

In an isolated Linux virtual machine, start a harmless program with a harmless argument, then use a small test program that changes its own displayed command line. Inspect `/proc/<pid>/exe` and `/proc/<pid>/cmdline` and confirm that they disagree. This is safe and demonstrates why the command line is not authoritative. Clean up the process and files.

In an isolated Windows virtual machine, copy a harmless utility to a temporary directory under a different name and run it. Use Sysmon event 1 to observe that the path and hash reveal the truth even when the name looks familiar. Remove the copy afterwards.

## Common Mistakes and Misconceptions

Masquerading is not the same as a naming convention. Many legitimate programs share similar names because they belong to the same vendor. Judge by path and hash, not by string similarity.

A signed executable is not automatically trusted in context. A legitimate signed tool can be used for malicious purposes. This is the living-off-the-land pattern, covered in [[Suspicious-Process-Behavior]].

Changing a displayed name does not change the process identifier or the executable file. The kernel still knows which file was mapped. That is why `/proc/<pid>/exe` and kernel telemetry are more reliable than listings.

## Advanced Perspective

Masquerading evolved with endpoint detection. Early malware simply copied names. When vendors began logging hashes, attackers moved to signing their binaries with stolen certificates. When vendors added signer reputation checks, attackers moved to using trusted system tools with malicious arguments. Each defensive improvement shifted the technique rather than eliminating it.

Kernel-level telemetry helps because it reports the file object that was mapped, not the string a process displays. Endpoint agents that record image loads and file hashes can detect a binary that appears under many names across a fleet.

Research in this area includes name similarity scoring and Unicode normalisation before comparison. These techniques help analysts spot lookalike names that are visually identical but technically different. They are a supplement to, not a replacement for, hash-based verification.

## Comparison with Related Deception Techniques

Masquerading is one of several ways an attacker shapes perception. Process hollowing keeps the correct name but changes the code. DLL injection keeps the process but changes its libraries. Masquerading keeps the code but changes the label. Filename tricks affect human readers rather than the kernel.

The telemetry differs in each case. Hollowing needs memory analysis. Injection needs handle, thread, and module events. Masquerading needs path, hash, and command-line verification. Filename tricks need Unicode normalisation before comparison. A good detection program covers all four because an attacker can switch techniques when one is blocked.

## Historical Background

Early malware relied on simple name copying. Anti-virus products responded with signature scanning, which looked for known malicious file content. Attackers then adopted packed and generated binaries to evade signatures, and defenders added reputation and hashing.

When endpoint tools began logging command lines, attackers found that a process could change its own displayed arguments. Defenders responded by recording the executable path and a hash at creation time, which the process could not easily change. This is why Sysmon event 1 includes both fields.

The use of Unicode control characters in filenames became known through phishing campaigns where an executable appeared to be a document. Security tools added normalisation and display warnings. The broader lesson is that any label shown to a human can be manipulated; machine-verifiable attributes are safer.

## Additional Lab Exercise

In an isolated Linux virtual machine, start a harmless program with a distinctive argument, then use a small test program that rewrites its own command-line memory. Inspect `/proc/<pid>/exe` and `/proc/<pid>/cmdline` and confirm that they disagree. Record the process identifier and explain which source is authoritative.

In an isolated Windows virtual machine, use PowerShell to list processes with `Get-CimInstance Win32_Process` and compare the `ExecutablePath` and `CommandLine` fields. Look for any process where the path and command line disagree in a way that cannot be explained by the program's normal behaviour. Do not terminate anything. Clean up test files.

## Troubleshooting Identity Questions

When two tools report different names for one process, check which field each tool reads. A task manager may show a display name, while an event log records the executable path. Both can be correct in a narrow sense, but only the path and hash identify the file that was mapped.

When a command line looks implausible, compare it with the executable path and the parent. A system utility launched with unusual arguments from a user directory deserves investigation even if the name is familiar.

When a filename looks correct but fails signature checks, inspect it for Unicode control characters. Normalise the string before comparison.

## Key Takeaways

Names are labels, not identities. Verify with path, hash, and signer information.

Command lines can be changed by the process after launch. The executable path from kernel telemetry is more reliable.

Context matters. A familiar name in an unfamiliar directory or with an unfamiliar parent is a lead.

## Defensive Checklist

- Record the full canonical executable path at process creation.
- Record a hash of the executable and compare it with a known baseline.
- Check that the command line matches what the program normally receives.
- Verify parentage against known trees for the environment.
- Normalise Unicode strings before comparing filenames.
- Reject allow lists based only on a process name.
- Use application control to block unapproved binaries.
- Investigate inconsistencies with several attributes rather than one alert.

A name can be copied in seconds. A path, hash, and signer combination is much harder to forge. Build rules around the combination.

## Connecting Masquerading to Behaviour

Masquerading is a concealment technique, so the underlying behaviour is what ultimately reveals it. A process with a trusted name that reads browser cookie files, connects to an unfamiliar host, or modifies a startup location is acting out of character. Behavioural detection catches the activity even when the label is convincing.

Build profiles for common processes on your network. A text editor in an office has a very different expected behaviour from the same editor on a developer workstation. Alert on deviations rather than on names.

Correlate across machines. A name that appears on a single endpoint may be harmless; the same unexpected path appearing across many endpoints in one day is a fleet-wide event. Central correlation turns a weak local signal into a strong global one.

## Measuring Identity Confidence

Analysts can assign a rough confidence level to a process identity. Low confidence means only a name is known. Medium confidence means the path and command line are known and consistent. High confidence means the path, hash, signer, and parentage all agree with a baseline.

Most process listings give low confidence. Event logs give medium confidence. Endpoint telemetry with hashes and signatures gives high confidence. Detection rules should require high confidence when the consequence is a block, and can use medium confidence when the consequence is an alert for human review.

This model explains why masquerading works: it attacks the cheapest source of confidence. It also explains the fix: add independent attributes until the cost of forging all of them is too high.

## Common Mistakes and Misconceptions

A documented name does not prove the file is genuine. Attackers copy names exactly. Use a hash or signer check.

A legitimate binary can still be used in a misleading context. Running a real system tool from a user profile is suspicious even when the binary itself is unmodified.

Unicode normalisation is necessary before comparing filenames. Two strings can look identical to a human and differ in their underlying code points.

## Final Note on Scope

All observations suggested here use harmless programs in an isolated lab. The purpose is to learn how identity is verified, not to build misleading binaries. Keep every experiment inside a virtual machine you control. Record what you observed and compare it with the identity-confidence model above; the practice of checking several attributes is the skill that transfers to real investigations.

## Summary

Process masquerading makes an untrusted process look legitimate through names, paths, command lines, or parentage. Detection compares reported labels with the executable path, file hash, command line, and process tree. Windows Sysmon event 1 and Linux `/proc/<pid>/exe` provide the strongest evidence. Mitigations include application control, protected system directories, hash collection, and rules that never trust a name alone. Study the discrepancies in an isolated lab, and always verify identity with several independent attributes.

## References

- [MITRE ATT&CK: T1036 Masquerading](https://attack.mitre.org/techniques/T1036/) — MITRE. Accessed 2026-11-25.
- [Sysmon — Microsoft Learn](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) — Microsoft. Accessed 2026-11-25.
- [Windows Defender Application Control — Microsoft Learn](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/) — Microsoft. Accessed 2026-11-25.
- [proc(5) — Linux manual page](https://man7.org/linux/man-pages/man5/proc.5.html) — Linux man-pages project. Accessed 2026-11-25.
- [execve(2) — Linux manual page](https://man7.org/linux/man-pages/man2/execve.2.html) — Linux man-pages project. Accessed 2026-11-25.
- [Get-CimInstance — Microsoft Learn](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-ciminstance) — Microsoft. Accessed 2026-11-25.
- [MITRE ATT&CK: T1055.012 Process Hollowing](https://attack.mitre.org/techniques/T1055/012/) — MITRE. Accessed 2026-11-25.
- [MITRE ATT&CK: T1059 Command and Scripting Interpreter](https://attack.mitre.org/techniques/T1059/) — MITRE. Accessed 2026-11-25.
