---
title: "Scenario: Linux Capabilities - Validating Divided Root Privileges"
aliases:
  - Linux Capabilities Scenario
tags:
  - penetration-testing
  - scenario
  - privilege-escalation
  - linux
  - capabilities
type: scenario
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Practice Scenarios - Linux Privilege Escalation
difficulty: Intermediate
---

# Scenario: Linux Capabilities - Validating Divided Root Privileges

This scenario teaches Linux capabilities, the mechanism that splits root power into smaller units. You work on a deliberately vulnerable virtual machine where a file carries a capability that a low-privilege user can misuse. You learn how to find capabilities, what common capabilities mean, and how to validate the boundary safely.

> [!info]+ Key idea
>
> A capability grants one specific privileged action without granting full root identity. In this lab you inventory capabilities on files and processes, then validate one safe in-scope boundary failure.

---

## Scenario Title

Linux Capabilities - Finding and Validating Overly Broad Capability Assignments

---

## Difficulty Level

Intermediate. You should have completed [[Linux-Local-Enum-Scenario]] and read [[Linux-Privilege-Model]] and [[Linux-Capabilities-PE]]. [[Permission-Misconfigurations]] is useful background. You do not need kernel development experience.

The difficulty is conceptual. Capabilities are easy to list but harder to interpret. You must connect a named capability to the action it permits.

---

## Estimated Completion Time

Five to six hours. This includes setup, capability inventory, reading capability meanings, one safe validation, evidence capture, and reporting.

---

## Learning Objectives

By the end of this scenario you can:

1. Explain how capabilities divide the powers of root.
2. List file capabilities and your shell capability sets.
3. Interpret a capability name using an official reference.
4. Validate one capability boundary with a harmless action.
5. Recommend the smallest necessary capability assignment.

---
## Background Story

A fictional company is hardening a Linux server for a training course. The team replaced some SUID programs with file capabilities, believing this would reduce risk. A reviewer suspects that one capability assignment is too broad. The company deploys a local virtual machine with that assignment and gives you a low-privilege account.

Your task is to identify the capability, explain what it permits, and validate the boundary with a harmless action. You must not change persistent configuration or affect other machines. The story is fictional and the machine is local.

---

## Lab Architecture

The lab has one vulnerable Linux virtual machine and one attacker workstation on an isolated network. The target has a course-provided file with a capability assigned. The capability is one that can change identity or override file permissions. Other files on the machine have normal or narrowly scoped capabilities.

Licensing and availability note. Use a deliberately vulnerable Linux image from a trusted project or a standard Linux virtual machine with a course-provided capability assignment. If you download an image, verify its current availability, license, and source from the official project page. Tools that read and set capabilities are part of standard Linux utilities on most distributions, but package names vary. Confirm them on your own distribution. Keep the virtual machine on a host-only or internal network.

Linux capabilities divide the powers of the root user into distinct units. A process with the `CAP_DAC_OVERRIDE` capability can bypass file read, write, and execute permission checks. A process with `CAP_SETUID` can change its user identifier. A process with `CAP_NET_RAW` can use raw sockets. A capability can be attached to a file so that executing it grants that capability to the process.

File capabilities are stored in extended attributes. The `getcap` tool reads them. The `capsh` tool can print capability sets for the current shell. A capability assigned to a general-purpose interpreter is risky because the caller can use that interpreter to perform the permitted action at will. [[Linux-Capabilities-PE]] explains the model in depth.

---

## Required Software

Prepare the following items.

- A virtualization platform with host-only or internal networking. Check license terms for your use case.
- The vulnerable Linux virtual machine with the course-provided capability.
- The low-privilege account supplied by the instructor.
- A terminal emulator or SSH client on the workstation.
- A text editor for notes.
- The `getcap` and `capsh` utilities on the lab machine. Install them from your distribution package manager if needed. Check package names and licenses for your distribution.

Confirm that `getcap` is available.

```bash
command -v getcap
getcap /usr/bin/ping 2>/dev/null
```

Purpose and explanation. The `command -v` check confirms that `getcap` is installed. The second command reads capabilities on a common network utility that often carries `CAP_NET_RAW` on some distributions. A typical result names the file and its capability. If the file has no capability on your distribution, that is normal. Do not assume a fixed result across distributions.

---

## Network Topology

The attacker connects to the vulnerable virtual machine over the isolated network. All capability reading and validation happens locally on that machine.

```mermaid
flowchart TD
  A["Attacker workstation"] --> B["SSH or console"]
  B["SSH or console"] --> C["Isolated lab network"]
  C["Isolated lab network"] --> D["Vulnerable Linux virtual machine"]
  D["Vulnerable Linux virtual machine"] --> E["Low privilege shell"]
  E["Low privilege shell"] --> F["List file capabilities"]
  E["Low privilege shell"] --> G["Inspect process capability sets"]
  F["List file capabilities"] --> H["Select in scope candidate"]
  H["Select in scope candidate"] --> I["Harmless validation"]
```

Read the diagram from top to bottom. You read both file capabilities and process capability sets. You select one candidate and validate it with a harmless action. Record each step.

Verify that the virtual machine is reachable and that your account is low privilege before you begin.

---

## Scope and Authorization

Write a scope document with the following fictional authorization.

- Authorized target. One Linux virtual machine at the lab address assigned by your instructor.
- Authorized account. The single low-privilege account supplied for the exercise.
- Allowed activity. Reading capability assignments, reading capability meanings from documentation, and performing one harmless validation of the course-provided file.
- Prohibited activity. Adding or removing capabilities, changing file ownership, modifying system configuration, adding persistence, testing files outside the lab, and scanning outside the lab subnet.
- Test window. A recorded block of time.
- Emergency stop. Stop if the virtual machine becomes unresponsive or if a test affects a file outside the lab.

Use [[Scope-Definition]] and [[Testing-Boundaries]] for framing. Permission to list capabilities is not permission to change them. Keep the scope file with your evidence.

> [!warning]+ Read and prove only
>
> Do not use `setcap` in this scenario. Do not change any capability assignment. Your validation must be a harmless action that proves the capability permits a privileged operation.

---

## Initial Conditions

Check these conditions before you begin.

- The virtual machine is restored to a clean snapshot.
- The low-privilege account works.
- The course-provided capability assignment is present.
- A snapshot exists for the virtual machine.
- Your notes contain the scope summary and a timestamp.
- You have a reference for capability names, such as the Linux man page.

Connect and confirm identity.

```bash
whoami
id
capsh --print | head -n 20
```

Purpose and explanation. The first two commands confirm your account. The `capsh --print` command prints the capability sets of the current shell. The pipe to `head` limits output. A typical result lists bounding, effective, and permitted capability sets for a normal user. Most sets are empty for an ordinary account. Record the exact output from your lab.

---

## Starting Information

You receive the following brief.

- The machine is a Linux training virtual machine.
- You have one low-privilege account.
- The team replaced a SUID program with a file capability.
- One capability assignment may be too broad.
- The client wants the capability named, explained, and validated with a harmless action.

This is a gray-box start. Write down your assumption that the risky file carries a capability that changes identity or bypasses permissions. You will confirm it from the inventory.

Record the distribution name and the utility versions in your notes before you look for capabilities. Capability names are stable, but the tools that display them can differ between releases. A result that looks unusual on one system may be normal on another. Write down what you expected before each command so you can see where your understanding changed. This habit turns a short lab into a reliable learning record, and it keeps the final report honest about what you actually verified.

---

## Reconnaissance Tasks

Begin by listing capabilities across common paths.

1. Search for files with capabilities using `getcap`.
2. Note the file path, the capability name, and whether the capability is in the effective set.
3. Compare the list with your shell's capability sets.
4. Identify the course-provided file from the lab brief.
5. Look up the meaning of each capability you find in a trustworthy reference.

Use the following command.

```bash
getcap -r /usr /opt /home 2>/dev/null | sort
```

Purpose and explanation. The `-r` flag makes `getcap` recurse through directories. The redirection hides permission errors. The pipe to `sort` orders results. A typical result lists a few files with named capabilities. Treat external guide output as illustrative. Your own lab result is authoritative. Do not infer risk from a name alone; read what the capability permits.

---

## Enumeration Tasks

Turn the list into a candidate table.

1. For each file, record the path, capability name, and owner.
2. Check the file type and permissions with `file` and `ls -l`.
3. Decide whether the file is a general-purpose tool or a narrow single-purpose tool.
4. Look up the capability and write one sentence describing what it permits.
5. Note whether your account can execute the file.

Use the following commands. Replace the path with a candidate from your lab.

```bash
file /opt/lab/bin/capHelper
ls -l /opt/lab/bin/capHelper
getcap /opt/lab/bin/capHelper
```

Purpose and explanation. The `file` command identifies the binary type. The `ls -l` command shows permissions and ownership. The `getcap` command prints the capability assignment. A typical result shows an executable with a named capability. Record exact values. Do not run the file with crafted arguments during enumeration.

Keep the candidate table with a column for the capability meaning in your own words.

---

## Vulnerability Analysis Tasks

Form a hypothesis before you act.

1. Confirm that the course file carries a capability that changes identity or bypasses permissions. [[Linux-Capabilities-PE]] lists common examples.
2. Explain why a general-purpose tool with that capability is broader than a single-purpose tool.
3. Predict a harmless action that would show the capability in effect. For `CAP_SETUID`, an identity-printing command after a change is enough. For `CAP_DAC_OVERRIDE`, reading a file your account cannot normally read is enough.
4. Write the precondition and predicted observation in your notes.
5. Add a candidate you expect to be safe, such as a narrow tool with a single necessary capability.

Use a note format like this.

```text
Candidate K1
  Path: /opt/lab/bin/capHelper
  Capability: identity change
  Meaning: permits changing the process user identifier
  Risk factor: general-purpose helper with a broad capability
  Planned proof: harmless identity print after using the helper
  Status: hypothesis only
```

Purpose and explanation. This text block is a note template, not executable code. It records your reasoning before action. Do not include the exact command here. The learning goal is to connect a capability to the action it permits.

---

## Exploitation Validation Tasks

Validate the hypothesis with one harmless action.

Rules for validation.

- Use only the course-provided file named in your scope.
- Use a harmless proof such as printing an effective user identifier or reading a lab file that the helper is intended to read.
- Do not change capability assignments with `setcap`.
- Do not modify system configuration or add persistence.
- Stop as soon as one clear result is captured.

Proof of a capability boundary failure means that a process you started from a low-privilege shell performed an action that normally requires root. Record the command, the output, and the evidence file. If the proof shows no change, check whether the capability is in the effective set and whether the tool actually uses it.

Clean up any temporary file you create. [[Exploit-Validation-Methods]] explains proof standards.

> [!note]+ Walkthrough stays separate
>
> This scenario does not include the exact command sequence. Use an instructor-provided Solutions note only after your own hypothesis and candidate table are complete. If no solution note exists for this exercise, ask your instructor for the intended proof condition.

---

## Privilege Analysis Tasks

Analyze the privilege change.

1. Explain how a capability differs from full root identity. A capability grants one action, not all actions. [[Linux-Privilege-Model]] defines the model.
2. Identify which capability was in play and what it permits.
3. Classify the result as vertical escalation if it granted a privileged action. [[Horizontal-vs-Vertical-Privilege-Escalation]] defines the term.
4. Explain why assigning a broad capability to a general-purpose tool is risky. The caller can reach many actions through that one permission.
5. Note whether the result changed your login identity or only the child process. [[Credential-and-Secret-Exposure]] is relevant if the proof exposed sensitive data; redact anything you find.

Do not expand the result into persistence or lateral movement. Those actions are outside the scenario boundary.

---

## Evidence Collection Tasks

Collect the following evidence.

- The scope document with a timestamp.
- The full capability inventory saved as a text file.
- The candidate table with capability meanings in your own words.
- The shell capability sets from `capsh --print`.
- The exact validation command and output.
- A record of any temporary file created and removed.
- A statement that you did not change any capability assignment.

Never fabricate output. If you reformat output for readability, keep the raw file. Label illustrative examples clearly. [[Evidence-Collection-PE]] gives the standard.

Redact any sensitive value you encounter. Do not include real personal data in the report.

---

## Reporting Tasks

Write one finding and a short inventory summary.

The finding should include the following parts.

1. Title naming the capability and the affected file.
2. Scope statement with the authorized machine and file.
3. Precondition, including the low-privilege account and the capability assignment.
4. Reproduction steps with the exact command and expected proof.
5. Evidence reference.
6. Root cause. State that a broad capability was attached to a tool that lets a caller exercise it freely.
7. Impact. Describe the real-world risk in plain language and tie it to the harmless proof.
8. Remediation. Recommend the smallest necessary capability, a narrow purpose-built tool, regular capability audits, and removal of unnecessary assignments. [[Mitigation-and-Hardening-PE]] covers hardening.
9. Severity using [[CVSS-v4.0]]. Consider how easily the capability can be exercised. [[Exploitability-Assessment]] helps with that judgment.

The inventory summary should list how many files carried capabilities and how you chose the candidate. Use [[Reporting-in-Penetration-Testing]] for structure.

Write an executive summary without command syntax. A manager needs to know that a single privileged action was available to an ordinary user.

---

## Expected Observations

You should observe the following.

- A few files carry capabilities on a normal Linux system.
- One course-provided file carries a capability that changes identity or bypasses permissions.
- Your ordinary shell has few or no effective capabilities.
- A harmless proof shows that the process could perform the privileged action.
- Your login identity remains unchanged after the test.

You should not observe changed capability assignments, persistence, or effects on other machines. If any of those happen, stop and restore the snapshot.

Your own lab is authoritative. Do not force results to match this list.

---

## Hints

- If `getcap` returns nothing, check that you searched the correct paths and that the tool is installed.
- If a capability name is unfamiliar, read the Linux man page before you form a hypothesis.
- If a proof shows no change, confirm that the capability is in the effective set.
- If a file is a narrow single-purpose tool, explain why the assignment may be appropriate.
- Choose a proof that is harmless and reversible.
- Record the capability name exactly. Similar names can have very different meanings.
- Read [[Linux-Capabilities-PE]] in Module 07 if the model is new to you.

---

## Common Mistakes

- Using `setcap` during a read-only assessment.
- Assuming any capability is equivalent to root.
- Confusing a bounding set with an effective set.
- Choosing a proof that changes system state.
- Ignoring a capability whose assignment is appropriate.
- Leaving a temporary file in a shared directory.
- Reporting the proof as full business impact.
- Testing capability assignments on a machine outside the lab.

---

## Cleanup Instructions

Clean up at the end of the session.

1. Remove any temporary file you created during validation.
2. Confirm that no capability assignment changed. Use `getcap` again to verify the original state.
3. Close the SSH session or console window.
4. Save notes and evidence in the dedicated folder.
5. Restore the virtual machine snapshot.

A snapshot restore returns the filesystem to the starting state. If snapshots are unavailable, power off the virtual machine and discard changes according to your lab policy. Confirm that no test process remains running. [[Cleanup-and-Restoration]] explains the professional reason for restoration.

---

## Discussion Questions

1. Why split root privileges into capabilities at all?
2. What makes a capability assignment risky on a general-purpose tool?
3. How does a capability differ from the SUID bit?
4. Why is a harmless proof enough for a finding?
5. Which remediation removes the root cause rather than the symptom?
6. How would you retest after the capability is narrowed?
7. What would you tell a manager about capability risk in two sentences?

---

## Further Learning Resources

- [[Linux-Capabilities-PE]] for the capability model in depth.
- [[Linux-Privilege-Model]] for identity and capability interaction.
- [[Linux-Local-Enum-Scenario]] for the enumeration pass that precedes this exercise.
- [[Linux-SUID-Scenario]] for the related SUID mechanism.
- [[Mitigation-and-Hardening-PE]] for defensive guidance.
- `06-Operating-System-Security/` in this vault for Linux privilege internals.
- Linux man pages for `capabilities(7)`, `getcap(8)`, and `capsh(1)`.

## References
- [Linux capabilities overview](https://man7.org/linux/man-pages/man7/capabilities.7.html) — Linux man-pages project. Accessed 2026-11-26.
- [Linux man pages - getcap(8)](https://man7.org/linux/man-pages/man8/getcap.8.html) — Linux man-pages project. Accessed 2026-11-26.
- [MITRE ATT&CK - Privilege Escalation](https://attack.mitre.org/tactics/TA0004/) — MITRE. Accessed 2026-11-26.
- [MITRE CWE-250 Execution with Unnecessary Privileges](https://cwe.mitre.org/data/definitions/250.html) — MITRE. Accessed 2026-11-26.
- [NIST SP 800-115](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
- [CVSS v4.0 specification](https://www.first.org/cvss/v4.0/) — FIRST. Accessed 2026-11-26.
