---
title: YARA Cheat Sheet
module: References and Resources
category: Cheat Sheets
resource_type: cheat-sheet
difficulty: Intermediate
status: ACTIVE
last_verified: 2026-11-27
tags: [cheat-sheet, malware-analysis, yara, signatures, detection]
url: https://yara.readthedocs.io/en/latest/
related_modules: ["10-Malware-Analysis", "09-Digital-Forensics", "13-Security-Research-and-Case-Studies"]
---

# YARA Cheat Sheet

> [!info]+ Key idea
>
> YARA matches text or byte patterns in files and memory. A rule describes strings plus a condition. Use YARA to classify synthetic samples in a lab.

## 1. Topic and purpose

YARA is an open-source pattern matching tool created by Victor Alvarez and now maintained by the YARA project. A YARA rule is a small text file. It contains a name, optional metadata, strings, and a condition. When the condition is true, the rule matches the file.

YARA is widely used in malware analysis and threat intelligence. Analysts write rules to identify families or tools. Rules can look for plain text, hexadecimal byte sequences, or regular expressions. The condition can combine strings with counts and Boolean logic.

The tool is also useful for defence. You can scan a lab directory for files that match a rule you wrote. This teaches how detection signatures work. All examples here use synthetic files you create.

> [!note]+ Pattern matching is not judgement
>
> A YARA match means the patterns were found. It does not prove a file is malicious. Always confirm with other analysis.

## 2. Prerequisites

- YARA installed from the official repository or package manager.
- A text editor for writing rule files.
- A directory of synthetic lab files.
- Basic knowledge of hexadecimal notation and file formats. See `10-Malware-Analysis/`.
- A clean output directory for scan results.

## 3. Rule structure

A rule has three main sections. The `strings` section defines patterns. The `condition` section decides when the rule matches. The optional `meta` section stores notes.

```text
rule LAB_SimpleText
{
    meta:
        description = "Lab example only"
        author = "lab-student"
    strings:
        $text = "SYNTHETIC_LAB_MARKER"
        $hex = { 41 42 43 }
    condition:
        $text or $hex
}
```

```text
Generic rule form:
rule NAME { meta: KEY = VALUE strings: $id = PATTERN condition: EXPRESSION }
```

The example matches when either the text or the bytes `41 42 43` appear. Hexadecimal `41` is the letter A. A rule name should be short and unique.

## 4. Command and flag summary

| Command or flag | Syntax | Purpose |
|---|---|---|
| Scan a file | `yara rules.yar file.bin` | Print matches for one file |
| Scan a directory | `yara -r rules.yar /labs/samples` | Scan recursively |
| Show strings | `yara -s rules.yar file.bin` | Print matching strings |
| Show metadata | `yara -m rules.yar file.bin` | Print meta values |
| Show tags | `yara -g rules.yar file.bin` | Print rule tags |
| Count matches | `yara -c rules.yar /labs/samples` | Count matches per rule |
| Negative results | `yara -n rules.yar /labs/samples` | Show files with no match |
| Define a value | `yara -d NAME=VALUE rules.yar file` | Set an external variable |
| Threads | `yara -p N rules.yar /labs/samples` | Use parallel workers |
| Warnings | `yara -w rules.yar file.bin` | Treat warnings as errors |

The first argument is the rule file. The second is the target. Check `yara --help` for your installed version. Treat any flag you have not checked as `UNVERIFIED`.

## 5. Pattern syntax

| Pattern type | Example | Meaning |
|---|---|---|
| Plain text | `$a = "hello"` | Exact byte string |
| Case-insensitive text | `$a = "hello" nocase` | Ignore letter case |
| Wide text | `$a = "hello" wide` | UTF-16 style encoding |
| Hex bytes | `$b = { 4D 5A }` | Exact byte sequence |
| Hex wildcard | `$b = { 4D ?? 90 }` | Any byte in one position |
| Hex jump | `$b = { 4D [1-4] 90 }` | Between one and four unknown bytes |
| Regular expression | `$c = /lab[0-9]+/` | Regex match |
| Full word | `$a = "lab" fullword` | Match only whole words |

Combine patterns with `and`, `or`, and `not`. Use `any of them` when at least one string must match. Use `all of them` when every string must match. Use `N of them` for a count.

## 6. Parameters and condition logic

The `filesize` value compares the file size. The expression `filesize < 100KB` matches small files. The `uint16(0)` value reads bytes at an offset. The expression `uint16(0) == 0x5A4D` checks a Windows executable marker.

The `at` operator checks a position. The expression `$a at 0` requires the string at the start. The `in` operator checks a range. The expression `$a in (0..1024)` searches the first kilobyte.

External variables are defined at scan time with `-d`. Declare them with `condition` only in the rule. They let one rule serve several lab cases.

## 7. Practical examples in an authorized lab

### Example A: create synthetic files

```bash
# Create two synthetic files for a detection exercise.
mkdir -p /labs/yara-samples
printf 'SYNTHETIC_LAB_MARKER and nothing else\n' > /labs/yara-samples/one.txt
printf 'ordinary synthetic lab content\n' > /labs/yara-samples/two.txt
```

Both files are harmless. One contains the marker used in the rule.

### Example B: write and run a rule

```bash
# Save the LAB_SimpleText rule from section 3 as /labs/lab.yar.
yara /labs/lab.yar /labs/yara-samples
```

The output shows the rule name and the file that matched. Expected output is the rule name followed by `/labs/yara-samples/one.txt`.

### Example C: show matching strings

```bash
yara -s /labs/lab.yar /labs/yara-samples/one.txt
```

The output includes the string identifier and the offset where it appeared. This helps you confirm that the right pattern matched.

### Example D: count matches

```bash
yara -c -r /labs/lab.yar /labs/yara-samples
```

The output lists each rule with a count of matching files. Counts are useful when you scan many lab samples.

## 8. Output format and interpretation

A normal match line contains the rule name and the target path. With tags enabled, tags appear before the name. With metadata enabled, each meta value appears on its own line.

The `-s` flag adds string lines. Each line shows the string identifier, the offset, and the matched text. Offsets are decimal or hexadecimal based on the tool version. Check the documentation for your build.

No output means no match. It does not mean the rule is wrong. Confirm with a file you know contains the pattern. Then check the condition.

## 9. Common errors

| Error or symptom | Likely cause | Fix |
|---|---|---|
| `syntax error` | Missing brace or semicolon | Read the reported line |
| `duplicated identifier` | Two strings use the same id | Rename one string |
| `unknown identifier` | Typo in condition | Check string names |
| No match on known file | Condition too strict | Simplify the condition |
| Warning about string count | Condition uses fewer strings | Remove unused string |
| Permission denied | Directory not readable | Check path and rights |
| Slow scan of large directory | Too many wide patterns | Narrow the target set |

## 10. Troubleshooting

Start with a minimal rule that matches one text string. Confirm it works on a file you created. Then add one feature at a time. This method isolates the cause of a failure.

For syntax errors, read the line number in the message. A missing closing brace is the most common issue. For logic errors, print the strings with `-s`. If a string matches but the rule does not, the condition is the problem.

For scans that never end, reduce the directory size. Large binary files with regex patterns are slow. Use hex strings when you know exact bytes.

## 11. Security considerations

- Use synthetic samples only. Do not download real malware for a beginner exercise.
- Store rules in a text file and record their source.
- A rule that matches broadly can create noise. Test it on benign lab files too.
- Scan output may reveal file contents. Handle it as sensitive data.
- YARA matches bytes. It does not execute files.

## 12. Limitations

YARA cannot unpack files by itself. It cannot decide if a file is malicious. Packed or encrypted samples may hide patterns. Regex patterns can be slow. Rules need testing against benign files to avoid false positives. A match on one lab sample does not generalise.

## 13. A repeatable learning workflow

1. Create two synthetic files with known content.
2. Write a rule with one text string.
3. Scan the directory and confirm one match.
4. Add a hex string and scan again.
5. Run with `-s` and check the offsets.
6. Run with `-c` and compare counts.
7. Add a `filesize` condition and observe the change.
8. Save the rule with a short description of its purpose.

## 14. Key terms

A rule is a named set of strings and a condition. A string is a pattern defined in a rule. A condition is a Boolean expression. A tag is a label attached to a rule. Metadata is extra text stored in a rule. An offset is the position of a match in a file.

A false positive is a match on a benign file. A false negative is a missed match. Hex notation writes bytes as two-digit values. A wildcard is a placeholder for one byte. Use these terms when you document a detection rule.

## 15. Study questions

Question: What does a YARA match prove? Answer: It proves the defined patterns were found. It does not prove malicious intent.

Question: Why test on benign files? Answer: To find false positives before you use the rule in a real workflow.

Question: What is the difference between `any of them` and `all of them`? Answer: The first needs one string match. The second needs every string to match.

Question: Why use a hex pattern? Answer: It matches exact bytes, which is useful for binary file markers.

Question: What does `-s` add? Answer: It prints the strings that matched and where they appeared.

## 16. Summary

YARA gives you a clear way to express pattern detection. Write a simple rule, test it on synthetic files, and grow it one feature at a time. Use `-s` and `-c` to understand results. Always test against benign files. A rule is a hypothesis about evidence, not a verdict. Keep all samples and rules inside your lab.

## 18. Common mistakes and how to avoid them

A learner often reads a cheat sheet too quickly. The YARA topic rewards slow reading. Write down what each command does before you run it. Predict the result. Then compare your prediction with the real result. That habit turns a list of steps into understanding.

- Mistake 1. Running commands without knowing the target. Write the lab scope first.
- Mistake 2. Copying a flag without reading its meaning. Look up every flag once.
- Mistake 3. Trusting tool output as proof. Verify a result with a second method.
- Mistake 4. Using real data in a practice exercise. Use synthetic values only.
- Mistake 5. Skipping the error section. Read the error before you change settings.
- Mistake 6. Forgetting to clean up. Remove lab files, containers, and sessions.
- Mistake 7. Ignoring version differences. Check the installed version before you script.
- Mistake 8. Treating the tool as the goal. The goal is to understand the underlying idea.

Each mistake has a simple fix. Slow down. Write notes. Use a lab you control. These habits apply to YARA and to every other tool in this vault.

## 19. Verifying your work in a lab

Use this checklist when you practise YARA. It keeps the exercise safe and repeatable.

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

The YARA material connects to several other parts of the vault. The theory lives in `04-Cryptography/`, `07-Web-Security/`, or `11-Identity-and-Access-Management/` depending on the subject. The practical side connects to `08-Penetration-Testing/`, `09-Digital-Forensics/`, and `14-Practical-Labs-and-CTFs/`. Read the related note when a term in this cheat sheet is unclear. A cheat sheet is a quick reminder. It is not a full explanation.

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

- [YARA Documentation](https://yara.readthedocs.io/en/latest/) — YARA project. Accessed 2026-11-27.

Related vault paths: `10-Malware-Analysis/`, `09-Digital-Forensics/`, `15-References-and-Resources/Cheat-Sheets/Memory-Analysis-Cheat-Sheet.md`.
