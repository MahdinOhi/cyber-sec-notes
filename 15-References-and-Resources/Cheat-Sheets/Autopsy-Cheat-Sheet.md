---
title: Autopsy Cheat Sheet
module: References and Resources
category: Cheat Sheets
resource_type: cheat-sheet
difficulty: Intermediate
status: ACTIVE
last_verified: 2026-11-27
tags: [cheat-sheet, forensics, autopsy, the-sleuth-kit, disk-analysis]
url: https://github.com/sleuthkit/autopsy
related_modules: ["09-Digital-Forensics", "13-Security-Research-and-Case-Studies", "15-References-and-Resources"]
---

# Autopsy Cheat Sheet

> [!info]+ Key idea
>
> Autopsy is a graphical digital forensics platform built on The Sleuth Kit. It indexes a disk image and helps you browse files, recover deleted items, and find artifacts. Analyse copies of lab images only.

## 1. Topic and purpose

Autopsy is an open-source forensics tool maintained by Basis Technology with a community around The Sleuth Kit. It provides a browser-based interface. You add a disk image, choose ingest modules, and then explore the results.

The platform is used for file system analysis. It can show deleted files, file metadata, web artifacts, email, and keyword hits. Ingest modules run automatically when you add an image. Each module adds a category of evidence.

Autopsy is a good first forensics tool because it presents complex structures clearly. A beginner can see a directory tree, a timeline, and file details in one place. This cheat sheet covers the main workflow and the command-line tools that support it.

> [!warning]+ Evidence handling
>
> Use a disk image from a lab machine you own. Work on a copy. Record a hash before you start. Never mount the original image read-write.

## 2. Prerequisites

- Autopsy installed from the official project releases.
- A raw disk image from a lab virtual machine.
- Java runtime if required by your installer.
- A dedicated case directory with enough free space.
- Basic knowledge of file systems and disk partitions. See `09-Digital-Forensics/`.

## 3. Case workflow

Autopsy organises work into cases. A case holds one or more data sources. Ingest modules process each source. Results appear in tree views and tables.

```mermaid
flowchart TD
  A["Create new case"] --> B["Add disk image as data source"]
  B --> C["Select ingest modules"]
  C --> D["Wait for processing"]
  D --> E["Browse files and artifacts"]
  E --> F["Export selected files with a hash"]
```

The diagram shows the order. Create the case first. Add the image second. Let ingest finish before you form conclusions. Partial results can be misleading.

## 4. Feature and command summary

| Feature or command | Syntax or location | Purpose |
|---|---|---|
| Start Autopsy | `autopsy` | Launch the local web interface |
| Create case | New Case wizard | Store a new investigation |
| Add source | Add Data Source | Add a disk image |
| Ingest modules | Ingest wizard | Run analysis modules |
| File browser | Data Sources tree | Browse files and folders |
| Deleted files | Deleted Files view | Show recovered entries |
| Keyword search | Keyword Search | Find text in files |
| Timeline | Timeline view | Show events over time |
| Export | Right-click > Export | Copy selected files out |
| Hash set | Hash Sets | Match known files |
| `mmls` | `mmls image.raw` | List partition table |
| `fls` | `fls image.raw` | List file system entries |
| `icat` | `icat image.raw inode` | Extract a file by inode |
| `fsstat` | `fsstat image.raw` | Show file system details |

The command-line tools belong to The Sleuth Kit. They are useful when you need a quick check. Check `autopsy --help` and each tool's help page on your system. Any syntax you have not checked is `UNVERIFIED`.

## 5. Syntax and examples

```bash
# Start the Autopsy interface from the command line.
autopsy

# List partitions in a lab image.
mmls /labs/lab-disk.raw

# Show file system details for a partition offset reported by mmls.
fsstat -o 2048 /labs/lab-disk.raw

# List entries at the root of the file system.
fls -o 2048 /labs/lab-disk.raw

# Extract one file by its metadata address.
icat -o 2048 /labs/lab-disk.raw 12345 > /labs/recovered-file.bin
```

```text
Generic Sleuth Kit form:
TOOL [-o OFFSET] IMAGE_FILE [ARGUMENTS]
```

The `-o` flag gives a partition offset in sectors. Get that value from `mmls`. The `icat` tool writes the file contents to standard output. Redirect it to a file in your case directory.

## 6. Parameters explained

The `-o` flag selects an offset. Without it, tools read from the start of the image. The `-r` flag on `fls` lists directories recursively. The `-p` flag shows full paths. The `-f` flag on `fsstat` forces a file system type.

In the Autopsy interface, ingest modules control depth. The file system module builds the directory tree. The hashing module calculates hashes. The keyword search module indexes text. Extra modules may parse browsers or email. Enable only what you need for the exercise.

## 7. Practical examples in an authorized lab

### Example A: prepare an image

```bash
# Hash a lab image before adding it to Autopsy.
sha256sum /labs/lab-disk.raw | tee /labs/case-image.sha256

# Confirm the partition layout.
mmls /labs/lab-disk.raw
```

Record both outputs in the case notes. The hash identifies the exact source.

### Example B: create a case and add a source

1. Start Autopsy and open a browser to the address it prints.
2. Choose New Case.
3. Enter a case name such as `LAB-DISK-01`.
4. Add the image as a data source.
5. Select the basic ingest modules.
6. Wait for ingest to finish.
7. Open the Data Sources tree.

### Example C: find and export a deleted file

1. Open the Deleted Files view.
2. Find a file marked deleted.
3. Check the path and the metadata address.
4. Right-click and choose Export.
5. Hash the exported file and record the value.

### Example D: run a keyword search

1. Open Keyword Search.
2. Search for a synthetic word used in the lab.
3. Open one hit and read the context.
4. Record where the word appeared.

## 8. Output format and interpretation

The Data Sources tree shows directories and files. Each file has metadata such as size, times, and hashes. Times may be stored in several formats. Note the time zone setting of the lab machine.

Deleted files appear with a marker. A deleted entry may be partially overwritten. Recovered content can be incomplete. Always note the limitation.

The timeline view places events in order. A cluster of changes in a short period may be interesting. Correlate with other evidence before drawing conclusions.

Exported files should be hashed. The hash ties the copy to the evidence. Store exports in a separate directory with restricted access.

## 9. Common errors

| Error or symptom | Likely cause | Fix |
|---|---|---|
| Image not accepted | Format unsupported | Confirm a raw image or supported format |
| Wrong partition content | Missing `-o` offset | Use the offset from `mmls` |
| `fsstat` reports unknown type | Wrong offset or damaged image | Recheck partitions |
| Ingest never finishes | Too many modules | Reduce modules and re-add source |
| No deleted files | File system does not retain entries | Note the limitation |
| Empty keyword results | Word not present or not indexed | Check spelling and ingest settings |
| Export fails | Path not writable | Choose a writable directory |

## 10. Troubleshooting

Start with `mmls`. If it cannot read the partition table, Autopsy will struggle too. Next run `fsstat` with the offset. If that works, the file system is readable.

For interface problems, confirm the browser address from the startup message. Check that no other service uses that port. If ingest stalls, wait before restarting. Restarting a long ingest can waste hours.

For search problems, confirm the keyword module ran. Check the ingest log. A search for a synthetic word you placed in the lab is the best test.

## 11. Security considerations

- Use synthetic data in every lab exercise.
- Work from a copy and preserve the original image read-only.
- Autopsy stores case data locally. Restrict access to the case directory.
- Exported files may contain secrets. Do not share them.
- Keep the case hash record with your notes.

## 12. Limitations

Autopsy cannot recover data that has been fully overwritten. Some file systems leave little metadata. Ingest modules depend on parser support. A new application version may not be parsed. Timeline accuracy depends on stored timestamps, which can be changed. The tool presents evidence; it does not interpret intent.

## 13. A repeatable learning workflow

1. Copy the lab image and hash it.
2. List partitions with `mmls` and record offsets.
3. Create a new Autopsy case.
4. Add the image and run basic ingest modules.
5. Browse the file tree and note the operating system.
6. Find one deleted file and export it.
7. Run a keyword search for a synthetic word.
8. Write a short case summary with the hash and findings.

## 14. Key terms

A disk image is a file copy of a storage device. Ingest is the process of analysing a source. A metadata address is a number that identifies a file system entry. A partition offset is the start of a partition in sectors. A hash set is a list of known hashes.

A deleted file is an entry marked as removed. A carved file is data recovered without file system metadata. A timeline orders events by time. An artifact is a record left by an application. Use these terms in a case report.

## 15. Study questions

Question: Why hash the image first? Answer: The hash identifies the exact source and shows that it did not change during analysis.

Question: What does `mmls` provide? Answer: It lists partitions and their offsets. Those offsets let other tools read the correct file system.

Question: Why wait for ingest to finish? Answer: Partial results can miss files or artifacts. Conclusions based on partial data may be wrong.

Question: What is the value of a keyword search? Answer: It finds text inside files quickly. It helps locate a known synthetic word in the lab.

Question: Why export with a hash? Answer: The hash ties the exported copy to the evidence and detects later changes.

## 16. Summary

Autopsy makes disk forensics approachable. Create a case, add a copy of the image, and run focused ingest modules. Use The Sleuth Kit tools for quick checks of partitions and files. Browse the tree, examine deleted entries, and search for known words. Export with hashes and write a clear summary. Keep every exercise inside a lab with synthetic data.

## 18. Common mistakes and how to avoid them

A learner often reads a cheat sheet too quickly. The Autopsy topic rewards slow reading. Write down what each command does before you run it. Predict the result. Then compare your prediction with the real result. That habit turns a list of steps into understanding.

- Mistake 1. Running commands without knowing the target. Write the lab scope first.
- Mistake 2. Copying a flag without reading its meaning. Look up every flag once.
- Mistake 3. Trusting tool output as proof. Verify a result with a second method.
- Mistake 4. Using real data in a practice exercise. Use synthetic values only.
- Mistake 5. Skipping the error section. Read the error before you change settings.
- Mistake 6. Forgetting to clean up. Remove lab files, containers, and sessions.
- Mistake 7. Ignoring version differences. Check the installed version before you script.
- Mistake 8. Treating the tool as the goal. The goal is to understand the underlying idea.

Each mistake has a simple fix. Slow down. Write notes. Use a lab you control. These habits apply to Autopsy and to every other tool in this vault.

## 19. Verifying your work in a lab

Use this checklist when you practise Autopsy. It keeps the exercise safe and repeatable.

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

The Autopsy material connects to several other parts of the vault. The theory lives in `04-Cryptography/`, `07-Web-Security/`, or `11-Identity-and-Access-Management/` depending on the subject. The practical side connects to `08-Penetration-Testing/`, `09-Digital-Forensics/`, and `14-Practical-Labs-and-CTFs/`. Read the related note when a term in this cheat sheet is unclear. A cheat sheet is a quick reminder. It is not a full explanation.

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

- [Autopsy project repository](https://github.com/sleuthkit/autopsy) — Basis Technology and contributors. Accessed 2026-11-27.

Related vault paths: `09-Digital-Forensics/`, `13-Security-Research-and-Case-Studies/`, `15-References-and-Resources/Cheat-Sheets/Evidence-Acquisition-Cheat-Sheet.md`.
