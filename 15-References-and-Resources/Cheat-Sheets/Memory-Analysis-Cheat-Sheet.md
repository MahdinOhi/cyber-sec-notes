---
title: Memory Analysis Cheat Sheet
module: References and Resources
category: Cheat Sheets
resource_type: cheat-sheet
difficulty: advanced
status: ACTIVE
last_verified: 2026-11-27
tags:
  - forensics
  - memory-analysis
  - cheat-sheet
  - volatility
url: https://volatility3.readthedocs.io/en/latest/
related_modules:
  - 09-Digital-Forensics/Memory-Forensics
  - 09-Digital-Forensics/Forensics-Tools
  - 09-Digital-Forensics/Evidence-Collection
---

# Memory Analysis Cheat Sheet

> [!info]+ Key idea
>
> Memory analysis examines a captured image of random access memory. It can reveal running processes, network connections, injected code, and secrets that a disk image never contains.

> [!warning]+ Scope of this note
>
> Commands are illustrative and were not executed in this environment. Memory images contain credentials and private data. Handle them as sensitive evidence in an authorized lab only.

---

## Topic and Purpose

Memory forensics is the examination of volatile memory after acquisition. Random access memory, abbreviated RAM, holds the active state of a system: processes, loaded modules, sockets, command lines, and often encryption keys. When a machine powers down, most of that state disappears.

The purpose of this cheat sheet is to provide a practical Volatility 3 workflow. Volatility 3 is an open source memory forensics framework. It uses layers, symbol tables, and plugins. A memory layer describes how to read addresses from the image. A symbol table describes where kernel structures live for a specific operating system build. A plugin performs one analysis task.

The deeper treatment is in `09-Digital-Forensics/Memory-Forensics/`. This note gives command patterns and interpretation guardrails only.

---

## Prerequisites

- A memory image acquired under authorization, with a recorded hash.
- The operating system, version, build number, and architecture of the source host.
- Matching symbol tables for that build. Volatility 3 uses Intermediate Symbol Format files, often shortened to ISF JSON files.
- Volatility 3 installed in an isolated analysis lab.
- Enough memory and disk space. Large images need significant resources.
- An offline workstation. Never analyze a hostile memory image on a production machine.

Acquisition must follow the order of volatility in [[Evidence-Acquisition-Cheat-Sheet]]. Capture memory before shutting down. Do not analyze the only copy.

---

## How Volatility 3 Works

Volatility 3 reads a memory image through a stack of layers. A physical layer maps the raw file. A virtual layer translates process or kernel addresses. Symbol tables tell the framework how to interpret structures at those addresses.

```mermaid
flowchart TD
  A["Memory image"] --> B["Physical address layer"]
  B --> C["Kernel virtual layer"]
  C --> D["Symbol table for the OS build"]
  D --> E["Plugin reads structures"]
  E --> F["Rendered table or JSON"]
```

The diagram explains why symbol tables matter. Without the right table, the plugin reads bytes at the wrong offsets and produces nonsense. Always prove the image is recognized before trusting plugin output.

---

## Commands and Syntax

### Identify the image

```bash
vol -f /mnt/work/lab-mem.lime windows.info
```

`-f` names the memory image. `windows.info` reports the detected operating system, build, architecture, and image layout. If this command fails, later plugins will also fail. Record its output at the top of your notes.

For Linux images use the matching plugin family.

```bash
vol -f /mnt/work/lab-mem.lime linux.banners
```

`linux.banners` reads kernel banner strings and helps identify the build.

### Supply symbol tables

```bash
vol -f /mnt/work/lab-mem.lime -s /mnt/work/symbols windows.info
```

`-s` adds a directory of symbol tables. If automagic detection does not find the right table, place the matching ISF JSON in this directory and rerun the identification command. Do not proceed until identification succeeds.

### List processes

```bash
vol -f /mnt/work/lab-mem.lime windows.pslist
vol -f /mnt/work/lab-mem.lime windows.pstree
```

`windows.pslist` lists processes from the kernel process list. `windows.pstree` shows parent-child relationships. Compare both. A process that appears in the tree but not in the list can indicate tampering, though it can also be a normal timing artifact.

Equivalent Linux plugins are `linux.pslist` and `linux.pstree`. macOS uses `mac.pslist`.

### Inspect process details

```bash
vol -f /mnt/work/lab-mem.lime windows.cmdline
vol -f /mnt/work/lab-mem.lime windows.dlllist --pid 4242
vol -f /mnt/work/lab-mem.lime windows.filescan
```

`windows.cmdline` reports command line arguments. `windows.dlllist` lists loaded libraries for a process. `--pid` limits output to one process. `windows.filescan` scans for file objects in memory. The process identifier 4242 is illustrative lab data.

### Network connections

```bash
vol -f /mnt/work/lab-mem.lime windows.netscan
vol -f /mnt/work/lab-mem.lime windows.netstat
```

`windows.netscan` scans memory for network objects. `windows.netstat` focuses on active sockets. Results can include connections that have already closed, so label them as observed objects rather than live sessions.

For Linux, `linux.ip.Addr` and `linux.ip.Link` report address and interface information. For macOS, `mac.ifconfig` reports interfaces.

### Find injected code

```bash
vol -f /mnt/work/lab-mem.lime windows.malfind
vol -f /mnt/work/lab-mem.lime linux.malfind
```

`malfind` reports memory regions with suspicious protections and contents. It produces leads, not verdicts. Legitimate software can use similar memory protections. Extract and examine a region before calling it malicious.

### Credential material

```bash
vol -f /mnt/work/lab-mem.lime windows.hashdump
```

`windows.hashdump` extracts password hashes from the sampled hive structures. This is sensitive material. Store it in a restricted evidence folder, do not paste it into notes, and never use it outside authorization. The plugin requires the correct symbol table and may fail on some builds.

### Command history on Linux

```bash
vol -f /mnt/work/lab-mem.lime linux.bash
```

`linux.bash` recovers bash command history fragments from memory. The result depends on what was present in the process at capture time. An empty result does not prove no commands were run.

### Render structured output

```bash
vol -f /mnt/work/lab-mem.lime -o json windows.pslist > /mnt/work/pslist.json
```

`-o json` changes the output renderer. JSON is useful for further processing with a script. Check the list of available renderers in the installed version.

---

## Output Format

`windows.pslist` produces a table with columns such as process identifier, parent identifier, image file name, offset, thread count, handle count, session, and creation time.

```text
PID   PPID  ImageFileName   Offset              Threads  Handles  CreateTime
4242  1088  lab-tool.exe    0x8b0d1a4b8170     4        92       2026-11-01 09:12:03
4810  4242  cmd.exe         0x8b0d1a5c3048     1        31       2026-11-01 09:12:11
```

The rows above are illustrative synthetic lab data. Never present fabricated values as real findings. The offsets and times must come from the actual image.

A good memory report records the image hash, Volatility version, symbol table source, image identification output, every plugin command, and the conclusions with confidence levels.

---

## Common Errors

- Using Volatility 2 plugin names with Volatility 3. The frameworks are different.
- Providing the wrong symbol table. The plugin runs but reports garbage.
- Assuming `pslist` shows hidden processes. Cross-check with `pstree` and scan plugins.
- Treating `malfind` output as proof of malware. It is a lead.
- Capturing memory after shutting down. The evidence is already gone.
- Copying hashdump output into a shared report. That leaks credentials.
- Forgetting to hash the memory image before analysis.

---

## Troubleshooting

| Symptom | Likely cause | Response |
|---|---|---|
| `windows.info` cannot identify the image | Corrupt capture, unsupported format, or missing symbols | Check `file` output and add the correct symbol directory |
| Plugin reports unsatisfied requirements | Missing layers or symbol table | Run image identification first and supply matching symbols |
| Process list is empty | Wrong symbol table or unusual kernel | Verify build information from the system owner |
| Plugin fails with address error | Layer translation problem | Confirm architecture and image type |
| `malfind` returns many hits | Normal use of executable memory by applications | Prioritize unusual processes and validate each hit |
| `hashdump` returns nothing | Build not supported or hive not resident | Record the limitation and use other evidence |

Never force a plugin to continue after a structural error. A partial result can be misleading.

---

## Security Considerations

- Memory images can contain plaintext passwords, tokens, and encryption keys. Encrypt storage and restrict access.
- Work offline in an isolated lab. Do not attach a hostile image to a production system.
- Follow the acquisition rules in [[Evidence-Acquisition-Cheat-Sheet]] and hash the image before analysis.
- Do not use extracted credentials for access. They are evidence, not a tool.
- Keep synthetic lab images for training. Do not practice on real user memory without authorization.
- Report limitations clearly. A failed plugin is not evidence of absence.

---

## Worked Example

A lab memory image was captured from a Windows virtual machine. The analyst records the image hash, then runs `windows.info` with the correct symbol directory. The output identifies a Windows build and architecture. That output is saved at the top of the notes because every later plugin depends on it.

`windows.pslist` lists a process named `lab-tool.exe` with identifier 4242. `windows.pstree` shows that its parent is a command shell rather than the usual service host. On its own, an unusual parent is a lead, not a finding. The analyst checks `windows.cmdline` and sees a command line that references a file in a user directory.

`windows.netscan` shows an established connection owned by the same process identifier. The remote address is in a documentation range used by the lab. `windows.dlllist` confirms that the process loaded a small set of common libraries. The analyst then runs `windows.malfind` and receives three regions with executable and writable protection.

At this point the analyst has a coherent story about a lab process that started from a shell, opened a connection, and held unusual memory regions. The report still avoids the word malware. It says the observations are consistent with injected code and that the region contents need further review. A second analyst can repeat every command because the plugin list is recorded.

The analyst does not paste `windows.hashdump` output into the report. The values are stored in a restricted folder and referenced by file name. That choice follows the security rule that credentials found in memory are evidence, not working material.

The final report states which symbol table was used. If a reviewer later obtains a better symbol table, the analysis can be rerun and compared.

---

## Validation Checklist

Work through this list before you trust memory analysis output.

- The image hash is recorded and verified.
- `windows.info` or the matching identification plugin succeeded.
- The symbol table source and file name are recorded.
- The operating system build matches the source host records.
- Plugin names belong to Volatility 3, not Volatility 2.
- Each finding is confirmed by a second plugin where possible.
- Suspicious memory regions are described as leads until reviewed.
- Credential material is stored separately from the report.
- Failed plugins and empty results are documented.
- The analysis workstation is isolated from production systems.

A clean checklist does not turn a lead into proof. It makes the reasoning visible to the next analyst.

---

## Common Questions

Does a disk image contain the same evidence as memory? No. A disk image preserves persistent data. Memory holds active state such as decrypted content, command lines, and socket objects. The two sources complement each other.

Why does the wrong symbol table produce wrong output? Structures live at fixed offsets for a specific build. If the table describes a different build, the plugin reads bytes at the wrong offsets and reports plausible but incorrect fields.

Can an empty `malfind` result prove there was no injected code? No. It means the scan found nothing under the current configuration. Scanning has limits, and an attacker can disguise allocations. Write the result as no findings rather than as proof of absence.

---

## Related Notes

- [[Evidence-Acquisition-Cheat-Sheet]] for memory capture order and hashing.
- [[Disk-Analysis-Cheat-Sheet]] for persistent evidence.
- [[Timeline-Analysis-Cheat-Sheet]] for correlating process times with other events.
- [[Python-File-Hashing-Tool]] for verifying image hashes.
- Path text: `09-Digital-Forensics/Memory-Forensics/`, `09-Digital-Forensics/Forensics-Tools/`.

---

## References

- Volatility 3 documentation, official Read the Docs site. https://volatility3.readthedocs.io/en/latest/ — Accessed 2026-11-27.
- Volatility Foundation, official project site. https://www.volatilityfoundation.org/ — status REVIEW_REQUIRED, not fetched during this pass.
- Volatility 3 source repository. https://github.com/volatilityfoundation/volatility3 — status REVIEW_REQUIRED, not fetched during this pass.
- NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response. https://csrc.nist.gov/pubs/sp/800/86/final — Accessed 2026-11-27.
- NIST SP 800-101 Rev. 1, Guidelines on Mobile Device Forensics, May 2014. https://csrc.nist.gov/pubs/sp/800/101/r1/final — Accessed 2026-11-27.
