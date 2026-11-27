---
title: Command History Artifacts
aliases:
  - Shell History in Memory
  - Console Command Artifacts
tags:
  - digital-forensics
  - memory-forensics
  - artifacts
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Memory Artifacts
difficulty: intermediate
---

# Command History Artifacts

> [!info]+ Key idea
>
> Commands typed into a shell can remain in memory even when they were never written to a history file. Memory forensics recovers these strings from shell processes, but a recovered line proves only that the text existed in memory, not that it ran successfully.

Command history is one of the most useful memory artifacts because it can show what an operator intended to do. A shell keeps recently entered lines in memory to support recall and editing. A capture taken while the shell is running can contain those lines. This is valuable when history files were disabled, cleared, or written to a location the examiner does not have.

The artifact is fragile and easily overinterpreted. A line in memory may have been typed and then edited, typed but never submitted, read from a script, or restored from a previous session. This note explains where command strings live, how tools recover them, and how to distinguish observation from interpretation. It follows [[Driver-Analysis]] and connects to [[Environment-Variables]], [[Process-Trees]], and [[Memory-Strings]].

## 1. Fundamentals: What Command History Is

### 1.1 A working definition

Command history is the set of lines a user entered into an interactive command interpreter. On Linux, the bash shell keeps a history list in memory while running and can write it to a file when it exits. On Windows, console and PowerShell processes keep command-line buffers and history in memory. A memory capture can contain these strings as part of the shell's heap or stack.

The strings are not a log in the strict sense. They are the shell's working data for line editing and recall. They exist because the shell needs them, not to record activity for an examiner.

### 1.2 Why it matters

Command history can answer questions that other artifacts cannot. It can show which tool an operator used, which arguments they passed, and in what order they tried actions. A sequence of commands that enumerates accounts, then archives files, then transfers data tells a story that a process list alone cannot. The commands may name files, addresses, and credentials that lead to other evidence.

It matters especially when history files are absent. An attacker may disable history writing or clear the file. Memory may still hold the lines if the shell was running at capture time. This makes timing critical: a shell that exited before capture leaves nothing in memory.

### 1.3 A simple example

A Linux image contains a bash process whose memory holds lines including `whoami`, `tar czf /tmp/out.tgz /srv/data`, and `curl ...`. The examiner observes the strings and the owning process. The interpretation might be data staging and exfiltration. Alternatives include legitimate administration or a test script. The examiner checks the process tree, file handles, network connections, and disk files before concluding. The strings are leads, not proof of completed actions.

### 1.4 Core terminology

- A shell is a command interpreter that reads and executes user commands.
- A history list is the in-memory set of recent command lines kept by a shell.
- A history file is the persistent file a shell may write when it exits.
- A console buffer is the Windows console's record of recent lines.
- PowerShell history is maintained by that shell in its own structures.
- A command line string is the text passed to a process when it starts.

> [!note+] Command line is not command history
>
> A process's command line records how it was started. Command history records lines typed into a shell. Both can appear in memory, and they answer different questions.

## 2. Technical Internals: Where Strings Live

### 2.1 Linux bash history in memory

The bash shell stores history entries in heap structures while it runs. Volatility 3 provides a documented Linux plugin for recovering bash history from a memory image. The plugin finds bash processes and reads their structures to extract the stored lines. Availability depends on the version, so confirm against current documentation.

A recovered line may be partial if the memory page holding it was not present. It may also be stale if the shell edited the line. The line's presence shows the string existed in that process's memory at capture time.

### 2.2 Windows console and PowerShell

Windows console processes keep command strings in buffers and in process memory. PowerShell maintains its own history lists. Recovery requires plugins that understand the relevant structures and the Windows build. A command line stored in a process object is another source, but it describes process creation rather than interactive typing.

### 2.3 The string extraction problem

Command strings are plain text embedded in memory among other data. Extraction means finding printable sequences and deciding which belong to the shell. A raw string search over the whole image will find many unrelated strings, including those from libraries and other processes. The reliable approach starts from the shell process and searches within its reconstructed address space. [[Memory-Strings]] covers extraction methods.

### 2.4 Edit lines and restored sessions

A shell may keep an edit line that was typed but not submitted. A restored session may reintroduce lines from an earlier history file. Both produce strings in memory that did not originate in this session. An examiner should state that a recovered line may be an edit, a restored entry, or a command that was entered and later changed.

The following diagram shows the path from a shell process to recovered command strings. It marks where staleness and partial recovery enter.

```mermaid
flowchart TD
  A["Shell process object"] --> B["Reconstruct address space"]
  B --> C["Locate history structures or buffers"]
  C --> D["Extract printable strings"]
  D --> E["Recovered command lines"]
  E --> F["Check page presence"]
  F --> G["Correlate with files and network"]
  G --> H["Supported interpretation"]
```

The diagram shows that extraction is only the middle of the process. Page presence decides completeness, and correlation decides meaning. A recovered line without correlation remains a lead.

## 3. Forensic Analysis: Interpreting Command Strings

### 3.1 Observation

Observations are the recovered strings, the owning process identifier, the shell type, and the plugin used. A line containing a file path is an observation. A line containing an external address is an observation. Do not claim the command succeeded or that a person typed it in the observation section.

### 3.2 Interpretation

Interpretation asks what the sequence suggests. A series of discovery commands followed by archiving and transfer may indicate an intrusion. Alternatives include legitimate maintenance, an administrator testing a script, or lines restored from an earlier session. Support the interpretation with process trees, file handles, network connections, timestamps, and disk artifacts. A command that names a file that exists on disk with a matching hash is stronger than a string alone.

### 3.3 Assumption

Assumptions include treating every line as executed, assuming the order in memory reflects the order typed, and assuming the shell was used by a particular person. Test these with timestamps and other evidence. State untested assumptions as uncertainty.

### 3.4 Supported and unsupported conclusions

Supported: a string with given content existed in a shell process's memory at capture time. Unsupported: that the command ran, that it succeeded, that a person typed it at a specific time, or that it caused any observed file or connection. A command line is evidence of intent or activity only when other artifacts agree.

### 3.5 Reliability and correlation

Reliability is moderate for complete recovered lines, lower for partial strings and restored entries. Correlate with process creation times, network connections, file handles, disk files, and logs. A command that matches a process command line and a network connection is well supported. A single string in a shell heap is a lead.

## 4. Practical Implementation: Recovering and Screening Commands

### 4.1 Objective and dependencies

The goal is to recover shell command strings from an authorized Linux image and screen them for interesting actions. The tool is Volatility 3 with matching symbols.

Recovering bash history:

```bash
python -m volatility3 -f /lab/sample.mem linux.bash
```

Expected output is a table of bash processes and recovered command lines where structures are present. Interpretation: look for commands that name files, addresses, or accounts. Common errors include missing symbols and no bash process at capture. The image is read only.

### 4.2 Screening command strings in Python

This script reads a command export and flags lines containing common discovery or transfer tools. It uses standard library only.

```python
import csv
from pathlib import Path

source = Path("/lab/out/bash.csv")
tools = ("whoami", "id", "netstat", "curl", "wget", "tar", "scp")
for row in csv.DictReader(source.open(newline="", encoding="utf-8")):
    line = row.get("Command", "")
    hits = [tool for tool in tools if tool in line.lower()]
    if hits:
        print("REVIEW", hits, line)
```

The script checks each command line for a small set of tool names and prints matches. Expected output is zero or more lines. Interpretation: these names are screening aids, not indicators of malicious intent. Administrators use them routinely. Validation label: `NOT_TESTED`.

### 4.3 Correlating with a process command line

A command string that matches a process's recorded command line gives stronger evidence that the command was executed. Compare the string with process enumeration output. A string with no matching process may have been typed but not run, or the process may have exited before capture. State both possibilities.

## 5. Advanced: Multi-Shell Environments, Encoding, and Scale

### 5.1 Multiple shells and mixed history

A system may have several shells running at once, each with its own history. An examiner should group recovered lines by process identifier and creation time. Lines from different shells can overlap or conflict. A single narrative built from mixed shells can be wrong.

### 5.2 Encoded and obfuscated commands

Commands may be encoded to hide their content. A base64 string in memory can be decoded to reveal the actual command. Decoding is a transformation that must be documented, and the decoded text is derived evidence. Some encodings require knowing the exact alphabet and padding, so record the method used. [[Memory-Strings]] covers extraction and transformation.

### 5.3 Anti-forensic considerations

An attacker can clear history files, disable history logging, or unset the history variable before acting. Memory may still hold lines from before the change, or may hold nothing. A shell that exited before capture leaves no in-memory history. Absence of command history is not evidence that no commands were run.

### 5.4 Automation and timelines

Large cases combine command strings from many processes into a timeline with other artifacts. Normalize times to a common reference and record original zones. Alert on sequences that match known patterns but require analyst review. Store tool versions and hashes with outputs.

### 5.5 Research and validation

Shell structures and history behavior differ across shells and versions. Validate recovery on a clean image with known commands. Keep symbol files. Test heuristics against benign administration before use. Community plugins may change names, so verify against current documentation.

## Worked History Scenario

Consider a laboratory image containing a bash process. The case question is whether the operator performed a sequence of discovery and transfer actions. The analyst recovers command strings with a documented plugin and treats each line as a lead rather than a fact about execution.

### Building the context

The analyst first identifies the shell process, its identifier, parent, and creation time. The process tree shows whether the shell was started by a user session, a service, or a script. The working directory and environment variables, if recoverable, explain where commands were run and which paths were searched. This context is essential because the same string can be harmless in one context and significant in another.

### Reading the recovered lines

Recovered lines are placed in order with their source offset or plugin row. The analyst notes that the in-memory order may not match the order typed, because shells manage history in structures that can be edited. Lines that mention accounts, archives, or external addresses are flagged for review. Each flagged line is checked against other artifacts: a named file is searched on disk, an address is compared with network rows, and a tool name is compared with process command lines.

### Testing alternatives

A line naming an archiving tool may come from a legitimate backup. A line containing an address may be documentation text or a URL from a script. A line may be an edit that was never submitted. The analyst lists these alternatives and tests them with file hashes, logs, and process state. Only lines that remain unexplained after testing support a stronger interpretation.

### Reporting the sequence

The report presents commands as strings recovered from a named process at capture time. It gives the sequence with explicit uncertainty about order and execution. It does not claim that a person typed a line at a particular time. It states which lines were corroborated by disk or network evidence and which remain leads.

## Common Errors and Misconceptions

- Treating a recovered line as executed. Shells keep edit lines and restored entries. A string may never have run.
- Assuming order from memory layout. History structures can be reordered or edited. Use timestamps where available.
- Ignoring the shell's role. A build server's shell history differs from a workstation's. Compare against a role baseline.
- Missing wide-character forms. Some shells and terminals store text in encodings that ASCII extraction misses.
- Overstating absence. A shell that exited before capture leaves no in-memory history, and history files may be elsewhere.
- Blending sources. A history string and a log event have different bases. Normalize before combining.

## Cross-Source Use

Command strings become more useful when tied to other artifacts. A command naming a file can be matched to a file handle in the same process and to a file on disk. A command naming an address can be matched to a connection structure and a firewall log. A command that starts a process can be matched to a child in the process tree and to a creation time. Each match is recorded separately with its source, and the report states which matches support which part of the interpretation.

Decoded strings are derived evidence. If a command is base64 encoded, decoding reveals content, but the decoded text must be labeled as a transformation and the original preserved. Record the decoder and its parameters so another examiner can repeat it.

## Summary

Command history in memory can reveal lines typed into a shell even when history files are absent. Recovery starts from the shell process and extracts strings from its address space. A recovered line shows that text existed in memory, not that it ran or succeeded. Correlate with process command lines, files, network connections, and logs before interpreting. The next note examines environment variables, which can explain how processes were configured and how libraries were loaded.

## References

- [Volatility 3 Documentation](https://volatility3.readthedocs.io/en/latest/) — Volatility Foundation. Accessed 2026-11-27.
- [The Art of Memory Forensics](https://www.wiley.com/en-us/The+Art+of+Memory+Forensics-p-9781118825098) — Ligh, Case, Levy, and Richard. Wiley. 2014. Accessed 2026-11-27.
- [GNU Bash Manual: Bash History Facilities](https://www.gnu.org/software/bash/manual/html_node/Bash-History-Facilities.html) — Free Software Foundation. Accessed 2026-11-27.
- [Microsoft Learn: PowerShell history](https://learn.microsoft.com/en-us/powershell/scripting/learn/deep-dives/everything-about-history) — Microsoft. Accessed 2026-11-27.
- [Linux man-pages: environ(7)](https://man7.org/linux/man-pages/man7/environ.7.html) — Linux man-pages project. Accessed 2026-11-27.
- [NIST SP 800-86](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
