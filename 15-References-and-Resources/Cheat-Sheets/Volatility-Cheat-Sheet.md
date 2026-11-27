---
title: Volatility Cheat Sheet
module: References and Resources
category: Cheat Sheets
resource_type: cheat-sheet
difficulty: Advanced
status: ACTIVE
last_verified: 2026-11-27
tags: [cheat-sheet, forensics, memory-analysis, volatility, incident-response]
url: https://volatility3.readthedocs.io/en/latest/
related_modules: ["09-Digital-Forensics", "10-Malware-Analysis", "13-Security-Research-and-Case-Studies"]
---

# Volatility Cheat Sheet

> [!info]+ Key idea
>
> Volatility is a framework for analysing volatile memory images. It reads a saved copy of RAM and reconstructs processes, connections, and loaded code. Use it on images from your own lab systems.

## 1. Topic and purpose

Volatile memory, shortened to RAM, holds active data. When a computer powers off, most of that data disappears. A memory image is a file that captures RAM at one moment. Memory analysis can show running processes, network connections, command lines, and injected code.

Volatility is an open-source framework maintained by the Volatility Foundation. Version 3 is the current line. It uses plugins to interpret operating system structures inside an image. Each plugin answers one question, such as which processes were running.

The tool supports several operating systems. Windows plugins are the most common in labs. This cheat sheet focuses on Volatility 3 Windows plugins. Older notes that use `--profile` describe Volatility 2. Do not mix the two syntaxes.

> [!warning]+ Evidence handling
>
> Use a memory image from a lab machine you own. Work on a copy and keep the original read-only. Record a hash of the image before analysis.

## 2. Prerequisites

- Python 3 and Volatility 3 installed from the official repository.
- A memory image from a lab virtual machine.
- Free disk space for extracted files.
- Basic knowledge of processes, DLLs, and sockets. See `02-System-Security/` and `06-Operating-System-Security/`.
- A write blocker mindset: never modify the source image.

## 3. Analysis flow

Volatility identifies the operating system from the image. It then reads memory structures. Plugins present the results as tables or files.

```mermaid
flowchart TD
  A["Memory image copy"] --> B["windows.info identifies OS"]
  B --> C["Process plugins list activity"]
  C --> D["Network plugins list connections"]
  D --> E["Malfind looks for injected code"]
  E --> F["Dump files for further study"]
```

The diagram shows a sensible order. Identify the system first. Then build a process list. Then examine network activity. Only then extract files.

## 4. Command and flag summary

| Plugin or flag | Syntax | Purpose |
|---|---|---|
| Identify OS | `vol -f image.dram windows.info` | Show operating system details |
| Process list | `vol -f image.dram windows.pslist` | List processes |
| Process tree | `vol -f image.dram windows.pstree` | Show parent and child relationships |
| Command lines | `vol -f image.dram windows.cmdline` | Show process arguments |
| DLL list | `vol -f image.dram windows.dlllist` | Show loaded libraries |
| Network sockets | `vol -f image.dram windows.netscan` | Show network connections |
| Suspicious memory | `vol -f image.dram windows.malfind` | Find possible injected code |
| File scan | `vol -f image.dram windows.filescan` | Find file objects |
| Dump files | `vol -f image.dram windows.dumpfiles` | Extract cached files |
| Image file | `-f FILE` | Name the memory image |
| Output directory | `-o DIR` | Choose where extracted files go |
| Plugin list | `vol --list` | Show available plugins |

The `-f` flag names the image file. The `-o` flag sets the output directory. Plugin names start with the operating system in Volatility 3. Check `vol --list` for your installed version. Treat any plugin name you have not checked as `UNVERIFIED`.

## 5. Syntax and examples

```bash
# Identify the operating system in a lab image.
vol -f /labs/lab-memory.dram windows.info

# List processes with their identifiers and parents.
vol -f /labs/lab-memory.dram windows.pslist

# Show command lines and network connections.
vol -f /labs/lab-memory.dram windows.cmdline
vol -f /labs/lab-memory.dram windows.netscan

# Look for injected memory regions.
vol -f /labs/lab-memory.dram windows.malfind

# Extract files into a dedicated directory.
mkdir -p /labs/vol-output
vol -f /labs/lab-memory.dram windows.dumpfiles -o /labs/vol-output
```

```text
Generic form:
vol -f MEMORY_IMAGE OS_PLUGIN [PLUGIN_OPTIONS]
```

Volatility 2 used `vol.py -f image --profile=PROFILE plugin`. Volatility 3 removes the profile flag. It detects the operating system from the image. Keep the versions separate in your notes.

## 6. Parameters explained

The `-f` flag is required for most plugins. It accepts a raw memory image. The `-o` flag controls output for plugins that write files. Some plugins accept a process id with `--pid`. Some accept an address with `--virtaddr`.

`windows.pslist` shows each process with a process id, a parent id, and timestamps. `windows.pstree` arranges the same data as a tree. A process whose parent no longer exists may be orphaned. That is not always malicious.

`windows.malfind` looks for memory regions with unusual permissions. A region that is writable and executable deserves review. Many legitimate programs use such regions. Confirm with other evidence before calling it malicious.

## 7. Practical examples in an authorized lab

### Example A: record image integrity

```bash
# Hash the image before analysis and save the value in your notes.
sha256sum /labs/lab-memory.dram > /labs/image.sha256
cat /labs/image.sha256
```

The hash proves that later analysis used the same image. Repeat the hash at the end of the exercise.

### Example B: find a process of interest

1. Run `windows.pslist`.
2. Note the process name, process id, and parent id.
3. Run `windows.pstree` and locate the same process.
4. Run `windows.cmdline` and read its arguments.
5. Write a short note about what the process does.

### Example C: check network activity

1. Run `windows.netscan`.
2. Find a connection linked to your process id.
3. Note the local and remote address and the state.
4. Compare with the lab network diagram.

### Example D: examine suspicious memory

1. Run `windows.malfind`.
2. Pick one region and note its process and address.
3. Search for the process name in your process list.
4. Decide whether the finding needs deeper analysis.

## 8. Output format and interpretation

Most plugins print a table. Columns depend on the plugin. `windows.pslist` includes offsets, process ids, parent ids, image names, and timestamps. Times are usually in UTC. Record the time zone of the lab machine.

`windows.malfind` prints hex data and a disassembly of the first bytes. The hex dump may show readable strings. The disassembly shows machine instructions. Do not treat the output as proof of malware.

Extracted files are written to the output directory. Give each analysis run its own directory. Record which plugin produced each file.

## 9. Common errors

| Error or symptom | Likely cause | Fix |
|---|---|---|
| `Unsatisfied type requirement` | Image format unsupported | Confirm the image is a raw capture |
| Plugin not found | Wrong plugin name | Run `vol --list` |
| Empty process list | Wrong image or unsupported OS | Recheck `windows.info` |
| Permission error on output | Directory not writable | Choose a writable `-o` path |
| Very slow analysis | Large image or slow disk | Use a local SSD and enough memory |
| Timestamps look wrong | Time zone difference | Record UTC and local time separately |
| File extraction fails | File object paged out | Note the limitation in your report |

## 10. Troubleshooting

Start with `windows.info`. If that fails, the image may be trimmed or in a different format. Confirm the capture method. Next run a simple plugin such as `windows.pslist`. If that works, the installation is fine.

For plugin errors, run `vol --list` and check spelling. Plugin names changed between versions. For slow runs, copy the image to local storage. Avoid network drives.

For missing data, remember that memory is partial. A process may have exited. A file may be paged out. Absence from memory does not prove absence from the system.

## 11. Security considerations

- Work on a copy of the image and keep the original read-only.
- Store the image hash with your notes.
- Extracted files may contain secrets. Restrict access to the output directory.
- Use synthetic lab accounts and data only.
- Do not publish an image that contains real personal data.

## 12. Limitations

Volatility cannot recover data that was never in memory. Encryption can hide file contents. Some plugins need symbol tables for the exact operating system build. An image from an unknown build may produce partial results. Timestamps can be manipulated by software on the lab machine. Analysis requires correlation with disk and log evidence.

## 13. A repeatable learning workflow

1. Copy the lab image to your analysis directory.
2. Hash the copy and record the value.
3. Run `windows.info` and save the output.
4. Run process, command line, and network plugins.
5. Write a timeline of the activity you observe.
6. Extract one file and hash it.
7. Summarise what the evidence shows and what it does not show.
8. Rehash the image at the end.

## 14. Key terms

Volatile memory is data held in RAM. A memory image is a file copy of RAM. A plugin is a module that answers one analysis question. A process id is a number that identifies a process. A parent process started another process. A DLL is a shared library loaded by a Windows program.

A socket is an endpoint for network communication. injected code is code placed in a process by another program. A symbol table maps addresses to names. A hash is a fixed-length value used to detect change. Use these terms in a forensics report.

## 15. Study questions

Question: Why run `windows.info` first? Answer: It identifies the operating system and confirms the image is readable. Later plugins depend on that information.

Question: Why use a copy of the image? Answer: Analysis tools may write near the image or create sidecar files. A copy protects the original evidence.

Question: What does a parent id tell you? Answer: It shows which process started another. A broken chain may mean the parent exited.

Question: Why treat malfind results carefully? Answer: Writable and executable memory can be legitimate. Correlate with other evidence before judging it.

Question: Why record a hash twice? Answer: It shows the image did not change during analysis. That supports the reliability of your notes.

## 16. Summary

Volatility turns a memory image into structured evidence. Identify the system, list processes, review connections, and then examine suspicious regions. Work on a copy and hash it. Keep each output in its own directory. Remember that memory is a snapshot with gaps. A careful analyst states what the image shows and what it cannot show.

## 18. Common mistakes and how to avoid them

A learner often reads a cheat sheet too quickly. The Volatility topic rewards slow reading. Write down what each command does before you run it. Predict the result. Then compare your prediction with the real result. That habit turns a list of steps into understanding.

- Mistake 1. Running commands without knowing the target. Write the lab scope first.
- Mistake 2. Copying a flag without reading its meaning. Look up every flag once.
- Mistake 3. Trusting tool output as proof. Verify a result with a second method.
- Mistake 4. Using real data in a practice exercise. Use synthetic values only.
- Mistake 5. Skipping the error section. Read the error before you change settings.
- Mistake 6. Forgetting to clean up. Remove lab files, containers, and sessions.
- Mistake 7. Ignoring version differences. Check the installed version before you script.
- Mistake 8. Treating the tool as the goal. The goal is to understand the underlying idea.

Each mistake has a simple fix. Slow down. Write notes. Use a lab you control. These habits apply to Volatility and to every other tool in this vault.

## 19. Verifying your work in a lab

Use this checklist when you practise Volatility. It keeps the exercise safe and repeatable.

1. Confirm the lab is isolated from production networks.
2. Write the scope in plain text and keep it beside you.
3. Check the tool version and record it.
4. Create synthetic input before you run a command.
5. Run the smallest useful example first.
6. Read the output line by line and explain each field.
7. Change one setting and observe the difference.
8. Force one error and read the message.
9. Record the command, the output, and your conclusion.
10. Delete temporary files and restore the lab to its starting state.

The tenth step matters as much as the first. A clean lab gives the same result next time. If you skip cleanup, a later exercise may fail for reasons you cannot see. Keep a short journal with a date, a command, and one sentence of interpretation.

## 20. Where this fits in the wider course

The Volatility material connects to several other parts of the vault. The theory lives in `04-Cryptography/`, `07-Web-Security/`, or `11-Identity-and-Access-Management/` depending on the subject. The practical side connects to `08-Penetration-Testing/`, `09-Digital-Forensics/`, and `14-Practical-Labs-and-CTFs/`. Read the related note when a term in this cheat sheet is unclear. A cheat sheet is a quick reminder. It is not a full explanation.

Standards and reference material live in `15-References-and-Resources/Documentation/`. Use those notes when you need the exact wording of a specification. Use this cheat sheet when you need the command syntax at hand. Keeping the two roles separate makes both more useful.

## 21. Quick reference checklist

| Check | What to look for |
|---|---|
| Scope | Only lab targets are listed |
| Version | Tool version is recorded |
| Input | Synthetic data is used |
| Syntax | Flags match the installed version |
| Output | Every field is understood |
| Error | One failure case was tested |
| Cleanup | Files and sessions are removed |

Print this table or copy it into your lab journal. Tick each row before you finish a session. A missed row is usually the cause of a confusing result later.

## 22. Self-test questions

Question: What is the first thing to check before running a tool? Answer: Confirm the target is inside your lab scope.

Question: Why record the tool version? Answer: Flags and defaults change. A command from a guide may not match your installation.

Question: Why use synthetic data? Answer: It avoids exposing real credentials or personal information.

Question: What should you do with an unfamiliar flag? Answer: Read the help output and write down its meaning before using it.

Question: Why test a failure case? Answer: Error messages teach the limits of the tool and help you troubleshoot later.

Question: What makes a cheat sheet useful? Answer: It is short enough to scan and accurate enough to trust. Both come from verification.


## References

- [Volatility 3 Documentation](https://volatility3.readthedocs.io/en/latest/) — Volatility Foundation. Accessed 2026-11-27.

Related vault paths: `09-Digital-Forensics/`, `10-Malware-Analysis/`, `15-References-and-Resources/Cheat-Sheets/Evidence-Acquisition-Cheat-Sheet.md`.
