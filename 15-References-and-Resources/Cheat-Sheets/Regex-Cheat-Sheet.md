---
title: Regex Cheat Sheet
module: References and Resources
category: Cheat Sheets
resource_type: cheat-sheet
difficulty: Beginner
status: ACTIVE
last_verified: 2026-11-27
tags: [cheat-sheet, regex, regular-expressions, python, redos]
url: https://docs.python.org/3/library/re.html
related_modules: ["05-Linux-and-Ethical-Hacking-Tools", "07-Web-Security"]
---

# Regex Cheat Sheet

> [!info]+ Key idea
>
> A regular expression describes a text pattern. Use it for search and validation. Keep patterns simple to avoid slow matching and mistakes.

## 1. Topic and purpose

A regular expression, shortened to regex, is a compact language for matching text. It can find dates, extract fields from logs, or validate a format. Most languages provide a regex engine.

Regex is powerful and easy to misuse. A pattern that looks correct may match too much or run slowly. This cheat sheet covers common syntax and safe habits.

## 2. Prerequisites

- Python 3 for examples.
- A synthetic text file to search.
- Basic string concepts.

## 3. Character summary

| Pattern | Meaning |
|---|---|
| `.` | Any character except newline |
| `\d` | Digit |
| `\w` | Word character |
| `\s` | Whitespace |
| `[abc]` | One of a, b, or c |
| `[^abc]` | Anything except a, b, or c |
| `^` | Start of string or line |
| `$` | End of string or line |
| `*` | Zero or more |
| `+` | One or more |
| `?` | Zero or one |
| `{n,m}` | Between n and m times |
| `|` | Alternation |
| `(...)` | Capture group |
| `(?:...)` | Non-capturing group |
| `\b` | Word boundary |

## 4. Syntax and examples

```python
import re

text = "labuser1 logged in from 192.168.56.10"

# Find a word followed by digits.
match = re.search(r"\b\w+\d+\b", text)
print(match.group() if match else "no match")

# Find an IPv4-like address.
ip = re.search(r"\b\d{1,3}(?:\.\d{1,3}){3}\b", text)
print(ip.group() if ip else "no match")

# Extract named fields.
pattern = re.compile(r"(?P<user>\w+)\s+logged")
found = pattern.search(text)
print(found.group("user"))
```

```bash
# Search a synthetic log file for error lines.
grep -E '^ERROR' /labs/sample.log

# Count matching lines.
grep -cE 'lab[0-9]+' /labs/sample.log
```

`r"..."` is a raw string in Python. It avoids double escaping. `re.search` finds the first match. `re.findall` returns all matches. `re.fullmatch` requires the whole string to match.

## 5. Parameters and flags

| Flag | Meaning |
|---|---|
| `re.I` | Case-insensitive |
| `re.M` | Multi-line anchors |
| `re.S` | Dot matches newline |
| `re.X` | Verbose pattern with comments |

```python
# Validate a synthetic identifier with a full match.
pattern = re.compile(r"^lab-[a-z]{3}-[0-9]{2}$")
print(bool(pattern.fullmatch("lab-abc-01")))
print(bool(pattern.fullmatch("lab-abc-01-extra")))
```

Anchors matter for validation. Without `^` and `$`, a pattern can match a substring of an invalid value. Use `fullmatch` when the whole value must conform.

## 6. Practical examples in an authorized lab

### Example A: parse a synthetic log

```python
# Lines look like: 2026-11-27 ERROR labuser1
import re

pattern = re.compile(r"^(?P<date>\d{4}-\d{2}-\d{2})\s+(?P<level>[A-Z]+)\s+(?P<user>\w+)$")
with open("/labs/sample.log", encoding="utf-8") as handle:
    for line in handle:
        found = pattern.match(line.strip())
        if found:
            print(found.groupdict())
```

Create the log file with synthetic lines first.

### Example B: replace text

```python
redacted = re.sub(r"\d+\.\d+\.\d+\.\d+", "IP_REDACTED", "host 192.168.56.10")
print(redacted)
```

### Example C: observe a slow pattern

Compare a simple pattern with a nested quantifier on a long synthetic string. Measure time in the lab. Avoid patterns with overlapping alternatives such as `(a+)+` on untrusted input. This is regular expression denial of service, shortened to ReDoS.

## 7. Output format and interpretation

`re.search` returns a match object or `None`. `group()` returns the matched text. `groupdict()` returns named groups. `findall` returns a list of strings or tuples.

`grep -E` prints matching lines. `grep -cE` prints a count. A zero count means no match, not an error.

## 8. Common errors

| Error or symptom | Likely cause | Fix |
|---|---|---|
| No match on obvious text | Missing flag or wrong anchor | Simplify and test |
| `re.error` at position | Unbalanced bracket or bad escape | Read the position |
| Matches too much | Greedy quantifier | Use `*?` or `+?` |
| Validation accepts bad value | No full match | Add anchors or use fullmatch |
| Very slow match | Catastrophic backtracking | Rewrite the pattern |

## 9. Troubleshooting

Build a pattern one piece at a time. Test each piece on synthetic text. Use a visual tester in the lab if helpful. Print what matched rather than guessing.

For greedy behaviour, remember that `*` and `+` match as much as possible. Add `?` to make them lazy. For validation, prefer a whitelist pattern over a blacklist.

## 10. Security considerations

- Do not run complex regex on untrusted input without limits.
- Avoid nested quantifiers that cause backtracking.
- Use anchors for validation.
- Limit input length before matching.
- Keep patterns documented.

## 11. Limitations

Regex is not a parser for nested structures such as HTML. It cannot count arbitrary nesting reliably. Patterns differ between engines. A pattern that works in Python may differ in JavaScript.

## 12. A repeatable learning workflow

1. Create a synthetic log file.
2. Write a pattern to extract three fields.
3. Test it with `re.match`.
4. Add named groups.
5. Add anchors and test an invalid line.
6. Replace an address with a redaction string.
7. Record the final pattern with comments.

## 13. Key terms

A pattern describes text to match. A metacharacter has special meaning. A quantifier sets how many times a part repeats. A group captures part of a match. An anchor fixes a position.

Greedy means matching as much as possible. Backtracking is retrying alternatives. ReDoS is slow matching caused by pattern structure. Use these terms in a parsing note.

## 14. Study questions

Question: What does `\d` match? Answer: A digit character.

Question: Why use raw strings in Python regex? Answer: They avoid double escaping of backslashes.

Question: What does `fullmatch` require? Answer: The entire string must match the pattern.

Question: What is a non-capturing group? Answer: A group that groups without storing the matched value.

Question: Why avoid nested quantifiers on input? Answer: They can cause catastrophic backtracking.

## 15. Summary

Regex is a compact way to describe text patterns. Learn the character classes, quantifiers, and anchors. Test patterns on synthetic text one piece at a time. Use full matches for validation and avoid patterns that backtrack heavily.

## 18. Common mistakes and how to avoid them

A learner often reads a cheat sheet too quickly. The Regex topic rewards slow reading. Write down what each command does before you run it. Predict the result. Then compare your prediction with the real result. That habit turns a list of steps into understanding.

- Mistake 1. Running commands without knowing the target. Write the lab scope first.
- Mistake 2. Copying a flag without reading its meaning. Look up every flag once.
- Mistake 3. Trusting tool output as proof. Verify a result with a second method.
- Mistake 4. Using real data in a practice exercise. Use synthetic values only.
- Mistake 5. Skipping the error section. Read the error before you change settings.
- Mistake 6. Forgetting to clean up. Remove lab files, containers, and sessions.
- Mistake 7. Ignoring version differences. Check the installed version before you script.
- Mistake 8. Treating the tool as the goal. The goal is to understand the underlying idea.

Each mistake has a simple fix. Slow down. Write notes. Use a lab you control. These habits apply to Regex and to every other tool in this vault.

## 19. Verifying your work in a lab

Use this checklist when you practise Regex. It keeps the exercise safe and repeatable.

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

The Regex material connects to several other parts of the vault. The theory lives in `04-Cryptography/`, `07-Web-Security/`, or `11-Identity-and-Access-Management/` depending on the subject. The practical side connects to `08-Penetration-Testing/`, `09-Digital-Forensics/`, and `14-Practical-Labs-and-CTFs/`. Read the related note when a term in this cheat sheet is unclear. A cheat sheet is a quick reminder. It is not a full explanation.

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


## 23. Final practice notes

Keep a short record of each Regex exercise. Write the date, the lab target, the exact command, and one sentence explaining the result. This record becomes your own reference. It is more useful than a copied guide because it reflects what you actually observed.

When you return to a topic after several weeks, read your record before you read the cheat sheet. Try to predict the command from memory. Then check the table in this note. The gap between your prediction and the real command shows what needs review. Focus on that gap instead of rereading everything.

Share findings carefully. A lab report may contain addresses, file paths, or generated values. Remove anything that identifies a real system. Keep synthetic examples when you explain an idea to another learner. Accuracy and privacy both matter in security work.

Finally, remember that tools change. A flag that works today may be renamed. The official references at the end of this note are the source of truth. Recheck them when you upgrade software or when a command behaves differently from the example shown here.


## 24. Closing reminder

Practice with small inputs and check every result by hand. Growth in skill comes from explaining why a command works, not from memorising its spelling. Return to the official references whenever a detail is uncertain. Keep your patterns short and document them for later review.

## Verification note

Command syntax in this cheat sheet reflects the official documentation listed below. Library APIs and tool flags may change between releases. Recheck the installed version before you rely on a command in automation. Treat any syntax you have not checked against your own installation as `UNVERIFIED`. Output shown in examples is illustrative and uses synthetic data.

## References

- [Python `re` documentation](https://docs.python.org/3/library/re.html) — Python Software Foundation. Accessed 2026-11-27.

Related vault paths: `05-Linux-and-Ethical-Hacking-Tools/`, `15-References-and-Resources/Cheat-Sheets/Python-Cheat-Sheet.md`.
