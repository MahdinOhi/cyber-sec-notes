---
title: "Scenario: Linux SUID - Validating Set-User-ID Misconfigurations"
aliases:
  - Linux SUID Scenario
tags:
  - penetration-testing
  - scenario
  - privilege-escalation
  - linux
  - suid
type: scenario
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Practice Scenarios - Linux Privilege Escalation
difficulty: Beginner
---

# Scenario: Linux SUID - Validating Set-User-ID Misconfigurations

This scenario teaches the SUID (set user identifier) privilege boundary on Linux. You work on a deliberately vulnerable virtual machine with a low-privilege account. You learn why SUID exists, how to find SUID files, and how to decide whether one is misconfigured. The full walkthrough lives in a separate Solutions note.

> [!info]+ Key idea
>
> A SUID file runs with the privileges of its owner rather than the caller. In this lab you inventory SUID files and validate one safe, in-scope boundary failure without causing damage.

---

## Scenario Title

Linux SUID - Finding and Validating Set-User-ID Boundary Failures in a Local Lab

---

## Difficulty Level

Beginner. You should have completed [[Linux-Local-Enum-Scenario]] or have equivalent local enumeration experience. Read [[SUID-and-SGID-PE]] and [[Linux-Privilege-Model]] before you start. [[Linux-SUID-Solution]] holds the detailed walkthrough and should be used only after your own analysis.

The commands are simple. The difficulty is judging which SUID binary is interesting and why.

---

## Estimated Completion Time

Four to five hours. This includes setup, enumeration of SUID files, safe validation, evidence capture, and a short report.

---

## Learning Objectives

By the end of this scenario you can:

1. Explain why legitimate programs need the SUID bit.
2. Inventory SUID files with native Linux commands.
3. Select one in-scope candidate from the inventory.
4. Validate a boundary failure with a harmless identity check.
5. Remove every temporary artifact you create.

---
## Background Story

A fictional company operates a training lab with a Linux virtual machine that includes one intentionally misconfigured SUID program. The program was written for the course and has no production role. The company gives you a low-privilege account and asks you to determine whether the SUID boundary can be crossed safely in the lab.

You are the authorized assessor. You already completed a general enumeration pass. Now you focus on one boundary. The company wants proof of the failure and a clear explanation of the root cause. It does not want a chain of further escalation or persistence.

The story is fictional. The machine is local and you own it. You never test SUID binaries on a production system without written permission.

---

## Lab Architecture

The lab has one vulnerable Linux virtual machine and one attacker workstation on an isolated network. The target has several normal SUID programs and one intentionally weak program. The weak program is a small local binary owned by root with the SUID bit set. It performs a simple action that can be redirected in the lab.

Licensing and availability note. Use a deliberately vulnerable Linux image from a trusted project or a standard Linux virtual machine with a course-provided SUID binary. If you download an image, verify its current availability, license, and source from the official project page. Compilers and debugging tools have their own licenses. Check them if you install them. Keep the virtual machine on a host-only or internal network. Do not publish any service to the internet.

A file has three special permission bits. SUID runs the file with the owner's identifier. SGID (set group identifier) runs it with the group's identifier. The sticky bit restricts deletion in a shared directory. This scenario focuses on SUID. The `s` character in a permission string marks the bit. An uppercase `S` means the execute bit is not set for that class, which is usually a misconfiguration of a different kind.

The boundary exists because a privileged program must be careful with input. If it launches another program using an untrusted path, or if it exposes a feature that changes identity, the caller may inherit more privilege than intended. [[PATH-Hijacking]] describes one common pattern.

---

## Required Software

Prepare the following items.

- A virtualization platform with host-only or internal networking. Check license terms for your use case.
- The vulnerable Linux virtual machine from the previous scenario, restored to a clean snapshot.
- The low-privilege account supplied by the instructor.
- A terminal emulator or SSH client on the workstation.
- A text editor for notes.
- Optional: a compiler if your instructor asks you to inspect a small binary. Use it only in the lab. [[GDB-for-Local-Analysis]] in Module 06 covers local analysis tools.

Confirm the SUID bit on a known file to check your understanding.

```bash
ls -l /usr/bin/passwd
```

Purpose and explanation. This command lists the permissions of the password change utility. A typical result shows an `s` in the owner execute position, because the utility must update privileged files. Treat the exact output as dependent on your distribution. Do not assume that every SUID file is dangerous. Many are necessary for normal system operation.

---

## Network Topology

The attacker connects to the vulnerable virtual machine over the isolated network. All work happens locally on that machine after connection.

```mermaid
flowchart TD
  A["Attacker workstation"] --> B["SSH or console"]
  B["SSH or console"] --> C["Isolated lab network"]
  C["Isolated lab network"] --> D["Vulnerable Linux virtual machine"]
  D["Vulnerable Linux virtual machine"] --> E["Low privilege shell"]
  E["Low privilege shell"] --> F["SUID inventory"]
  F["SUID inventory"] --> G["Candidate selection"]
  G["Candidate selection"] --> H["Safe validation"]
```

Read the diagram from top to bottom. The workstation connects to the lab machine. The shell produces a SUID inventory. You choose one candidate and validate it safely. Each step should appear in your notes.

Verify that the virtual machine is reachable and that your account is still low privilege before you begin.

---

## Scope and Authorization

Write a scope document with the following fictional authorization.

- Authorized target. One Linux virtual machine at the lab address assigned by your instructor.
- Authorized account. The single low-privilege account supplied for the exercise.
- Allowed activity. Listing SUID files, reading their metadata, and performing one controlled validation of the course-provided weak binary.
- Prohibited activity. Modifying system binaries, changing other users' files, adding users, installing persistence, testing SUID files outside the lab, and scanning outside the lab subnet.
- Test window. A recorded block of time.
- Emergency stop. Stop if the virtual machine becomes unresponsive or if a test touches a file outside the lab.

Use [[Scope-Definition]] and [[Testing-Boundaries]] for framing. Permission to find SUID files is not permission to exploit every one of them. Keep the scope file with your evidence.

> [!warning]+ One binary only
>
> Your authorization covers the single course-provided weak binary. Do not attempt escalation through any other SUID program on the machine. Record other candidates as observations only.

---

## Initial Conditions

Check these conditions before you begin.

- The virtual machine is restored to a clean snapshot.
- The low-privilege account works.
- The course-provided weak binary is present, if your instructor uses one.
- A snapshot exists for the virtual machine.
- Your notes contain the scope summary and a timestamp.
- You completed the general enumeration scenario or you can repeat its core commands quickly.

Connect to the machine and confirm your identity.

```bash
whoami
id
hostname
```

Purpose and explanation. These three commands confirm the account and the machine. A typical result shows a non-root user. If you are already root, the lab is not in the intended state. Reset it before continuing.

---

## Starting Information

You receive the following brief.

- The machine is a Linux training virtual machine.
- You have one low-privilege account.
- Several SUID binaries exist. One was placed by the course.
- The client wants a validated boundary failure for that one binary, plus a root cause.
- No list of SUID files is provided.

This is a gray-box start. Write down your assumption that the course binary is the intended target. You will confirm it by comparing inventory results with the lab brief.

---

## Reconnaissance Tasks

Begin by learning what SUID files exist.

1. Find all SUID files on common filesystem paths. Keep the output to a file.
2. Note which files are owned by root.
3. Compare the list with the standard binaries you expect on a Linux system.
4. Identify any file that does not belong to a known package or that has an unusual path.
5. Record the full permission string, owner, and path for each candidate.

Use `find` to list SUID files.

```bash
find /usr /opt /home -perm -4000 -type f 2>/dev/null | sort
```

Purpose and explanation. The `find` command searches the given directories for regular files with the SUID bit set. The `-perm -4000` test matches the SUID bit. The redirection hides permission errors for directories you cannot read. The pipe to `sort` orders the output. A typical result includes several standard utilities and perhaps one unusual file. Treat any external guide's output as illustrative. Your own lab result is the source of truth.

A common error is to search the whole filesystem without limiting depth, which produces noise and can be slow. Limit the search to common paths first.

---

## Enumeration Tasks

Turn the list into a candidate table.

1. For each candidate, record the path, owner, group, and permission string.
2. Check whether the file is a script or a compiled binary. Scripts with SUID are often ignored by the kernel, but record what you observe.
3. Check which commands or libraries the candidate uses. Use read-only tools for this.
4. Note any reference to a relative path or a user-controlled location.
5. Note any interactive feature the binary offers.

The following command shows metadata for one candidate. Replace the path with a candidate from your own lab.

```bash
ls -l /opt/lab/bin/course-helper
file /opt/lab/bin/course-helper
```

Purpose and explanation. The `ls -l` command shows permissions and ownership. The `file` command identifies the file type. A typical result describes an ELF (Executable and Linkable Format) binary. If the file is a text script, record that instead. Do not run the binary with crafted arguments during enumeration. You are only reading metadata.

Keep the candidate table in a text file with a column for evidence references.

---

## Vulnerability Analysis Tasks

Form a hypothesis about the intended candidate.

1. Confirm that the candidate is owned by root and has the SUID bit.
2. Identify an input path that the binary trusts. A relative command name is a common example. [[PATH-Hijacking]] explains the mechanism.
3. Predict what would happen if the binary resolved that command from a directory you control.
4. Write the precondition and predicted observation in your notes.
5. Add a second candidate that you expect to be safe, and explain why.

Use a note format like this.

```text
Candidate S1
  Path: /opt/lab/bin/course-helper
  Owner: root
  SUID bit: set
  Trusted input: command name resolved from PATH
  Prediction: a user-controlled directory earlier in PATH changes the command that runs
  Status: hypothesis only
```

Purpose and explanation. This text block is a note template, not program code. It records the precondition and prediction before you act. That order is what separates analysis from trial and error. Do not write the exact test command here. The walkthrough belongs in [[Linux-SUID-Solution]].

---

## Exploitation Validation Tasks

Validate the hypothesis with one controlled action.

Rules for validation.

- Use only the single course-provided binary named in your scope.
- Use a harmless demonstration that reports identity, such as a command that prints the effective user. [[Local-Code-Execution-Concepts]] explains what proof of execution means.
- Do not modify system files or persist any change.
- Do not call destructive commands.
- Stop as soon as you have one clear result.

Proof of a SUID boundary failure means that a process started by your low-privilege shell reported an effective user identifier of root. Record the command, the output, and the evidence file. If the result is a permission error, record that and decide whether your precondition was wrong.

Clean up any temporary file you created for the test before you move on. A validation that leaves artifacts is incomplete.

> [!note]+ Walkthrough is separate
>
> This scenario does not include the exact command sequence. The learning goal is to reason about a trusted input path and design a minimal proof. [[Linux-SUID-Solution]] in the Solutions folder contains the full walkthrough. Read it only after your own hypothesis is written.

---

## Privilege Analysis Tasks

Analyze the privilege change.

1. Explain the difference between the real UID and the effective UID. The effective UID controls access checks during execution. [[Linux-Privilege-Model]] defines these terms.
2. Explain why the SUID bit changes the effective UID rather than your login identity.
3. Describe the boundary that failed. Name the trusted input and the missing validation.
4. State whether this is vertical escalation. It is, because the process gained root privilege. [[Horizontal-vs-Vertical-Privilege-Escalation]] defines the term.
5. Explain why the result is limited to that process and does not change your shell's identity.

Do not attempt to expand the result into persistent access. That step is outside the scope of this scenario and outside the professional purpose of the exercise.

---

## Evidence Collection Tasks

Collect the following evidence.

- The scope document with a timestamp.
- The full SUID inventory saved as a text file.
- The candidate table with owner, permissions, and path.
- The exact validation command and its output.
- A record of any temporary file you created and removed.
- A note stating that no persistence was added.

Never fabricate command output. If you reformat output for readability, keep the raw file. Label illustrative examples clearly. [[Evidence-Collection-PE]] gives the standard for minimal evidence.

Redact any credential you encounter. Do not include real personal data in the report.

---

## Reporting Tasks

Write one finding plus a short inventory summary.

The finding should include the following parts.

1. Title naming the SUID boundary failure and the binary.
2. Scope statement with the authorized machine and binary.
3. Precondition, including the low-privilege account and the SUID bit.
4. Reproduction steps written clearly enough for another student to follow.
5. Evidence reference.
6. Root cause. State that the binary trusted a user-controlled input path without validation.
7. Impact. Describe what a real attacker could do if such a binary existed in production. Keep the claim tied to the lab result.
8. Remediation. Recommend removing the SUID bit, using an absolute path, dropping privileges early, and auditing SUID files regularly. [[Mitigation-and-Hardening-PE]] covers hardening.
9. Severity using [[CVSS-v4.0]] with current v4.0 metric names. [[Exploitability-Assessment]] helps you judge how easy the condition is to reach.

The inventory summary should list how many SUID files you found and how you selected the candidate. Use [[Reporting-in-Penetration-Testing]] for structure.

Write an executive summary without command syntax. A manager needs to know that one privileged program trusted user input and that the lab proof was contained.

---

## Expected Observations

You should observe the following.

- Several SUID files exist on a normal Linux system.
- One course-provided binary has the SUID bit and an unusual path or behavior.
- Your low-privilege shell can influence an input that the binary trusts.
- A harmless validation reports an effective root identity for the child process.
- Your own login identity remains unchanged after the test.

You should not observe persistence, modified system files, or access to other machines. If any of those happen, stop and restore the snapshot.

Your own lab is authoritative. Do not force results to match this list.

---

## Hints

- If many SUID files appear, start with the ones outside standard system paths.
- If a candidate is a script, note that the kernel may ignore its SUID bit.
- If a validation prints your own identity, check whether the binary actually has the SUID bit.
- If a command is not found during validation, check the PATH order in your own shell.
- Use a harmless identity-printing command for proof. Do not choose a destructive one.
- Remove every temporary file you create.
- Read [[Linux-SUID-Solution]] only after your candidate table and hypothesis are complete.

---

## Common Mistakes

- Exploiting more than the single in-scope binary.
- Assuming every SUID file is dangerous.
- Using a destructive command to prove execution.
- Leaving a temporary file in a shared directory.
- Confusing effective UID with login identity.
- Adding persistence after a successful validation.
- Ignoring a candidate that failed because of a wrong precondition.
- Reporting a boundary failure without raw output.
- Testing SUID files on a system outside the lab.

---

## Cleanup Instructions

Clean up at the end of the session.

1. Close the SSH session or console window.
2. Remove every temporary file created during validation.
3. Save notes and evidence in the dedicated folder.
4. Restore the virtual machine snapshot.

A snapshot restore returns the filesystem to the starting state. If snapshots are unavailable, power off the virtual machine and discard changes according to your lab policy. Confirm that no test process remains running. [[Cleanup-and-Restoration]] explains the professional reason for restoration.

---

## Discussion Questions

1. Why do legitimate programs need the SUID bit?
2. How would you tell an expected SUID file from an unexpected one?
3. What is the difference between real UID and effective UID?
4. Why is a harmless identity check enough to prove a boundary failure?
5. Which remediation removes the root cause, and which only reduces the impact?
6. How would you retest after the SUID bit is removed?
7. What would you tell a manager about SUID risk in two sentences?

---

## Further Learning Resources

- [[Linux-SUID-Solution]] for the complete walkthrough and reasoning.
- [[SUID-and-SGID-PE]] for the permission model in depth.
- [[PATH-Hijacking]] for a common trusted-path weakness.
- [[Linux-Local-Enum-Scenario]] for the enumeration pass that precedes this exercise.
- [[Linux-Capabilities-Scenario]] for a different privilege mechanism.
- [[Mitigation-and-Hardening-PE]] for defensive guidance.
- `06-Operating-System-Security/` in this vault for Linux permission internals.

## References
- [Linux man pages - chmod(1)](https://man7.org/linux/man-pages/man1/chmod.1.html) — Linux man-pages project. Accessed 2026-11-26.
- [Linux man pages - credentials(7)](https://man7.org/linux/man-pages/man7/credentials.7.html) — Linux man-pages project. Accessed 2026-11-26.
- [Linux man pages - find(1)](https://man7.org/linux/man-pages/man1/find.1.html) — Linux man-pages project. Accessed 2026-11-26.
- [MITRE ATT&CK - Setuid and Setgid](https://attack.mitre.org/techniques/T1548/003/) — MITRE. Accessed 2026-11-26.
- [MITRE CWE-426 Untrusted Search Path](https://cwe.mitre.org/data/definitions/426.html) — MITRE. Accessed 2026-11-26.
- [NIST SP 800-115](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. Accessed 2026-11-26.
- [CVSS v4.0 specification](https://www.first.org/cvss/v4.0/) — FIRST. Accessed 2026-11-26.
