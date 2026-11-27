---
title: YARA
aliases:
  - YARA Pattern Matching
  - YARA Rules
tags:
  - digital-forensics
  - evidence-analysis
  - tool
  - malware-analysis
  - pattern-matching
type: tool
category: evidence-analysis
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# YARA

> [!info]+ Key idea
>
> YARA matches textual and binary patterns in files and memory against rules written in a small declarative language. In forensics it classifies files and scans evidence for known indicators, but a rule match is a lead that needs verification, not a conclusion.

## 1. Fundamentals

### Definition and purpose

YARA is an open-source pattern matching tool originally developed by VirusTotal and now maintained by the YARA project under the Apache License 2.0. The name is a recursive acronym often rendered as "YARA Ain't Rule All". It scans files, processes, or memory blocks for patterns described in rule files.

A YARA rule has a name, optional tags and metadata, a strings section, and a condition. The strings section declares text strings, hexadecimal byte sequences, or regular expressions. The condition defines boolean logic that decides whether the rule matches. Rules can also use modules that expose structured data such as PE (Portable Executable) file properties.

In forensic work, YARA supports classification and triage. It can identify known malware families, find configuration blocks, detect packing markers, or locate specific strings in a large evidence set. It does not prove that a file is malicious. See [[Malware-Detection-in-Memory]] for the analytical context.

### Why the tool exists

Signature scanning is useful when an examiner needs to ask the same question across thousands of files. Writing a custom script for each question is slow. YARA gives a portable rule format that can be shared between tools and platforms. Many forensic and security products can consume YARA rules.

The rule language is deliberately small. A practitioner can learn it quickly and express precise byte-level conditions. That precision also creates risk: an overly broad rule produces many false positives, while an overly narrow rule misses variants. Testing matters.

### Terminology defined at first use

- Rule: a named set of strings and a condition.
- String: a textual, hexadecimal, or regular expression pattern declared in a rule.
- Condition: the boolean expression that decides a match.
- Hex string: a pattern written as hexadecimal bytes with wildcards and jumps.
- Regex: a regular expression, a pattern language for text.
- Module: an extension that exposes structured information, such as PE headers.
- False positive: a match that does not mean what the rule author intended.
- Working copy: a verified duplicate of evidence. See [[Original-vs-Forensic-Image-vs-Working-Copy]].

### Supported operating systems and evidence formats

YARA runs on Windows, macOS, and Linux. It can scan files on disk, a process's memory on supported systems, and arbitrary buffers through the library. The command-line tool reads rule files and targets.

| Target | Use | Caution |
|---|---|---|
| Files on disk | Classify evidence files | Read-only scan; hash inputs first |
| Directory tree | Bulk triage | Record file count and exclusions |
| Running process memory | Live hunting | Changes state; use only with authority |
| Memory image | Offline scanning through tooling | Requires compatible memory image format |
| Archives | Varies by tool support | Often need extraction first |

### A simple example

An analyst has a folder of extracted executables from an authorised laboratory image. They write a rule that looks for a distinctive configuration string and a PE section name. They run YARA over the folder and get a list of matching files. They then inspect each match with [[Hex-Editors]] and compute hashes with [[hashdeep]]. A match is a lead for deeper analysis.

## 2. Technical internals

### Architecture and components

YARA compiles rules into an internal representation, then scans targets. The diagram shows the flow.

```mermaid
flowchart TD
  A["Rule file"] --> B["Rule compiler"]
  B --> C["Compiled rule set"]
  C --> D["Scanner engine"]
  E["Files or memory buffers"] --> D
  D --> F["String matcher"]
  D --> G["Module data providers"]
  F --> H["Condition evaluation"]
  G --> H
  H --> I["Match list"]
  I --> J["Console or structured output"]
```

The compiler checks rule syntax. The scanner loads targets and applies string matching. Modules provide structured values such as file size, section names, or import tables. The condition combines these into a boolean result. Matches are reported with rule names and optional tags.

### Rule language essentials

A rule begins with the keyword `rule` and a name. Tags follow the name. A `meta` section holds arbitrary key-value pairs such as description and author. A `strings` section declares patterns with identifiers such as `$a`, `$b`, or `$str1`. A `condition` section uses boolean operators, numeric comparisons, and quantifiers.

Common pattern forms include:

- Text string: `$s = "CreateProcessA"`
- Case-insensitive text: `$s = "cmd.exe" nocase`
- Wide string: `$s = "cmd.exe" wide`
- Hex string: `$h = { 4D 5A 90 00 }`
- Hex with wildcard: `{ E8 ?? ?? ?? ?? }`
- Hex with jump: `{ 6A 40 E8 [4-8] 5B }`
- Regular expression: `$r = /md5:[a-f0-9]{32}/`

Conditions can require all strings, a count of strings, offsets, or file size. A well-written rule includes a comment explaining why the pattern is meaningful and what false positives are expected.

### Modules

Modules extend conditions with structured data. The PE module exposes executable properties such as section names, imports, entry point, and machine type. The Cuckoo module can consume sandbox reports, and the Math module provides calculations. Module availability depends on the build. Use modules to reduce false positives, for example requiring both a string and a specific imported function.

### Installation and dependencies

On Debian and Ubuntu, install `yara`. On macOS, Homebrew provides it. On Windows, download a release binary or build from source. The Python bindings (`yara-python`) are useful for automation. Record the version because rule syntax and modules evolve.

### Interface

The main command is `yara`.

| Option | Meaning | Forensic relevance |
|---|---|---|
| `-r` | Recurse into directories | Bulk scanning |
| `-w` | Warnings as errors | Useful in rule development |
| `-m` | Print metadata | Adds rule context to output |
| `-t` | Print tags | Helps categorise matches |
| `-s` | Print matching strings | Shows matched offsets and strings |
| `-j` | JSON output | Machine-readable results |
| `-p <n>` | Number of threads | Speeds up large scans |
| `-l` | Scan a process's memory | Live hunting; use with authority |
| `-d key=value` | Define an external variable | Parameterised rules |

### Evidence integrity behaviour

YARA reads targets. It does not write to them. Scan a working copy and redirect output to a case output directory. Record the rule file hash, YARA version, scan command, and file manifest. A match is analytical output.

## 3. Forensic analysis

### Observable evidence

A YARA result reports a rule name and the files or memory regions that matched. With `-s`, it shows which strings matched and at what offsets. These are observations about byte patterns.

Interpretation follows. A rule named after a malware family means that its author believed the patterns indicated that family. The examiner must verify the match by reading the surrounding bytes, checking hashes against threat intelligence, and examining behaviour. See [[Malware-Detection-in-Memory]] and [[Code-Injection-Indicators]].

### Artifact creation and storage location

Files are created by applications or attackers. YARA creates no artefacts on the scanned system. Its output is case data. If scanning process memory, the action can affect the system and should be authorised.

### Supported and unsupported conclusions

Supported conclusions include which files matched which rules under the recorded rule version, and where matching strings appeared. Unsupported conclusions include malicious intent, attribution, and family membership without corroboration.

### Reliability and limitations

- Rules produce false positives and false negatives.
- Packed or encrypted files may hide strings.
- Rule quality varies widely in public repositories.
- Text strings can appear in legitimate documentation or logs.
- Hex patterns can match coincidentally.
- Modules are version-dependent.

### Correlation

Combine YARA matches with [[hashdeep]] known-hash lists, [[Strings-Utilities]] output, [[Hex-Editors]] inspection, and [[Volatility-3]] memory findings. Use [[Plaso]] to place matched files in a timeline. See [[Event-Correlation]].

### Alternative explanations

A matching string can come from a security product's signature database, a test file, or documentation. A matching byte sequence can be coincidence. A non-match can result from packing or a newer variant. State these alternatives before reporting.

## 4. Practical implementation

### Preparing an authorised workspace

Use a laboratory folder of synthetic or authorised files. Validation status: NOT_TESTED; commands checked against documented syntax but not executed here.

```bash
mkdir -p /case/output/yara /case/working/samples
```

This creates an output directory and a sample working folder. Never scan original evidence directly when an output path is needed.

### Writing a rule

```yara
rule Lab_Suspicious_Config
{
    meta:
        description = "Laboratory test rule for a synthetic config marker"
        author = "lab"
    strings:
        $text = "LAB-CONFIG-MARKER" nocase
        $hex = { 43 4F 4E 46 49 47 ?? ?? 01 }
    condition:
        $text and $hex and filesize < 2MB
}
```

The rule has a name, metadata, two strings, and a condition. `$text` matches a case-insensitive ASCII marker. `$hex` matches a byte sequence with two wildcard bytes. The condition requires both strings and a file size limit. The size limit reduces accidental matches in very large files. This rule targets synthetic laboratory data only.

### Compiling and checking the rule

```bash
yara -w /case/output/yara/lab-rule.yar /case/working/samples > /case/output/yara/matches.txt
```

`-w` treats warnings as errors. The first argument is the rule file; the second is the scan target. Expected output is one line per matching rule and file. If no file matches, the output is empty and the exit status still indicates a successful scan. Do not invent match lines.

### Scanning a directory with structured output

```bash
yara -r -j -m -s /case/output/yara/lab-rule.yar /case/working/samples \
  > /case/output/yara/matches.json
```

`-r` recurses, `-j` writes JSON, `-m` includes metadata, and `-s` includes matched strings and offsets. This output supports later review and archiving.

### Interpreting output

Illustrative output line, not captured data:

```text
Lab_Suspicious_Config /case/working/samples/sample1.bin
```

This line shows the rule name and target path. It does not prove maliciousness. Open the file in a [[Hex-Editors|hex editor]] and verify the bytes at the reported offset.

### Common errors and troubleshooting

| Symptom | Likely cause | Response |
|---|---|---|
| Syntax error | Missing braces, semicolon, or bad string | Read the compiler message and fix the rule |
| No matches | Rule too narrow or files packed | Test on a synthetic positive sample |
| Many matches | Rule too broad | Add conditions using modules or size limits |
| Unknown module | Build lacks module support | Check `yara --help` and version |
| "Access denied" on memory scan | Insufficient rights or policy | Use an offline memory image instead |

### Validation procedure

Build a synthetic positive sample and a synthetic negative sample in a laboratory. Confirm that the rule matches only the positive. Record the rule hash, YARA version, and test result. Re-run the scan twice and compare output hashes for determinism.

## 5. Advanced techniques

### Automation with Python

```python
# NOT_TESTED: requires the yara-python package and a local rule file.
import yara

rules = yara.compile(filepath="/case/output/yara/lab-rule.yar")
matches = rules.match(filepath="/case/working/samples/sample1.bin")
for match in matches:
    print(match.rule, [str(s) for s in match.strings])
```

The script compiles a rule file and scans one file. It prints rule names and matching strings. Use it to integrate YARA into a larger triage pipeline. Run only on authorised working copies.

### Large-scale scanning

Use `-p` to set thread count and `-j` for machine-readable output. Scan per directory so that results map to evidence sources. Keep rule files under version control. A rule change between two scans makes the results non-comparable.

### Memory scanning

YARA can scan process memory on a live system with appropriate rights. This changes the examined system and should be authorised and documented. Offline scanning of a memory image through compatible tooling is safer. See [[Volatility-3]] and [[Memory-Strings]].

### Rule development practice

Start with a hypothesis about what distinguishes the target. Write strings that reflect that hypothesis. Test against benign files that contain similar terms. Add module conditions to reduce false positives. Document expected false positives in rule metadata.

### Anti-forensic indicators

Packing, encryption, and obfuscation reduce YARA effectiveness. A negative scan does not prove absence. Combine with [[Strings-Utilities]], entropy analysis, and memory artefacts. See [[Anti-Forensic-Concepts]].

## Related notes

- [[Strings-Utilities]] —simple string extraction for comparison.
- [[Hex-Editors]] —byte-level verification of matches.
- [[hashdeep]] —known-hash comparison.
- [[Volatility-3]] —memory analysis context.
- [[Malware-Detection-in-Memory]], [[Code-Injection-Indicators]].

### Developing and validating a rule

A YARA rule is an analytical claim written as code. Treat it with the same discipline as any other forensic method. This section describes a development workflow for a laboratory rule.

Start with a hypothesis. State in plain language what the rule is intended to detect and what it is not intended to detect. Write that statement in the rule metadata. A rule without a stated purpose is hard to evaluate later.

Choose patterns that reflect the hypothesis. Use specific strings rather than generic words. Add a byte pattern where the file format supports it. Use module conditions, where available, to constrain the file type. Avoid a condition that matches every file simply because it contains a common word.

Build a test set before scanning evidence. The set needs at least three parts: a synthetic positive sample that should match, a synthetic negative sample that is similar but should not match, and a benign file that contains similar words in a different context. The positive and negative samples must be generated by you or come from an authorised source. Never use private case data as a public rule fixture.

| Test case | Expected result | What it checks |
|---|---|---|
| Synthetic positive | Match | Rule can detect the intended pattern |
| Synthetic negative | No match | Rule is not overly broad |
| Benign lookalike | No match | Context matters, not just words |
| Empty file | No match | Condition handles edge cases |
| Corrupt file | No match or documented error | Rule does not crash |

Compile with warnings treated as errors. Record the compiler output and the rule file hash. Run the rule on the test set and compare with expectations. If a test fails, change the rule and re-run all tests. Do not tune a rule against evidence until it has passed the laboratory set.

After testing, run the rule on the working copy of evidence with structured output. Record the YARA version, rule hash, command, file count, and output hash. A match is a lead. Verify it with [[Hex-Editors]] at the reported offset and confirm the surrounding context.

### Interpreting a match

A match means the condition evaluated to true for that target. It does not mean the file is malicious, that it executed, or that a person placed it there. A string can come from a library, a log, a document, or a signature database. Always read the matched bytes.

A non-match is weaker still. It means the rule did not match. The file may be packed, encrypted, compressed, or a variant that lacks the chosen strings. Report non-matches as absence of detection, not absence of malicious content.

### Maintaining a rule set

Rules age. Software updates change strings and formats. A rule set that worked last year may miss current samples. Keep rules under version control with change notes. Record the commit or date used in each case. If two scans used different rule sets, their results are not directly comparable.

Sharing rules is useful but requires care. A public rule may be tuned to a public sample and perform poorly on your environment. Test every external rule on your own benign set before relying on it. See [[Malware-Detection-in-Memory]].

### Common rule-writing mistakes

The first mistake is writing a rule from a single sample. A rule that matches one file may match many harmless files. The second mistake is using only generic strings such as common DLL names. The third mistake is skipping a negative test set. Without a benign lookalike, the rule's false-positive rate is unknown. The fourth mistake is changing a rule between two scans and treating the outputs as comparable.

| Mistake | Result | Fix |
|---|---|---|
| One-sample rule | High false positives | Test on a varied benign set |
| Generic strings | Meaningless matches | Use specific byte patterns |
| No negative test | Unknown precision | Add benign lookalikes |
| Rule changed mid-case | Non-comparable results | Freeze rule file and hash it |
| Match called malicious | Overstated claim | Verify bytes and context |

A fifth mistake is scanning original evidence when a working copy is available. YARA is read-only, but output redirection and workspace discipline still matter. Keep output in a case directory.

A rule release checklist:

1. Write the detection hypothesis in metadata.
2. Build positive and negative synthetic samples.
3. Compile with warnings treated as errors.
4. Test all cases and record results.
5. Hash and freeze the rule file.
6. Record the YARA version and modules.
7. Scan the working copy with structured output.
8. Verify matches with a hex editor.

Consider a rule that matches the string `powershell.exe` in every script log on a host. The rule produces hundreds of results. The analyst narrows it by requiring an encoded command pattern and a specific parent process. The new rule is tested again on the benign set. This is rule engineering, and it is documented in the case notes. See [[Malware-Detection-in-Memory]].

## References

- [YARA Documentation](https://yara.readthedocs.io/) — VirusTotal and YARA contributors. Accessed 2026-11-27.
- [YARA GitHub Repository](https://github.com/VirusTotal/yara) — VirusTotal. Accessed 2026-11-27.
- [YARA-Python Documentation](https://yara.readthedocs.io/en/latest/writingpython.html) — VirusTotal and contributors. Accessed 2026-11-27.
- [SigmaHQ Sigma Rules](https://github.com/SigmaHQ/sigma) — SigmaHQ. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006, historical guidance. Accessed 2026-11-27.
- [Volatility 3 Documentation](https://volatility3.readthedocs.io/en/latest/) — Volatility Foundation. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
