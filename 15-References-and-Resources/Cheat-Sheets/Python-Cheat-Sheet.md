---
title: Python Cheat Sheet
module: References and Resources
category: Cheat Sheets
resource_type: cheat-sheet
difficulty: Beginner
status: ACTIVE
last_verified: 2026-11-27
tags: [cheat-sheet, python, programming, scripting, secure-coding]
url: https://docs.python.org/3/
related_modules: ["05-Linux-and-Ethical-Hacking-Tools", "14-Practical-Labs-and-CTFs"]
---

# Python Cheat Sheet

> [!info]+ Key idea
>
> Python is a general-purpose language with clear syntax and a large standard library. Use virtual environments and pinned dependencies for repeatable lab scripts.

## 1. Topic and purpose

Python is used for automation, parsing, data analysis, and security tooling. Its syntax is readable. A beginner can write useful scripts quickly. The standard library covers files, networking, hashing, and JSON.

This cheat sheet covers the language basics and the command-line workflow. It also covers safe habits such as input validation and secret handling. All examples use synthetic data.

## 2. Prerequisites

- Python 3 installed from the official source or a package manager.
- A terminal and a text editor.
- Basic command-line knowledge.

## 3. Command summary

| Command | Syntax | Purpose |
|---|---|---|
| Check version | `python3 --version` | Show installed version |
| Run a script | `python3 script.py` | Execute a file |
| Run inline code | `python3 -c "code"` | Execute a one-liner |
| Start interactive shell | `python3` | Open the REPL |
| Create environment | `python3 -m venv .venv` | Isolate dependencies |
| Activate environment | `source .venv/bin/activate` | Use the environment |
| Install package | `python3 -m pip install package` | Add a dependency |
| List packages | `python3 -m pip freeze` | Show installed versions |
| Run a module | `python3 -m module` | Execute a module as a script |

Windows activation uses `.venv\Scripts\activate`. Check `python3 --help` for your version. Treat any flag you have not checked as `UNVERIFIED`.

## 4. Syntax basics

```python
# Variables and types.
name = "labuser"
count = 3
enabled = True
ratio = 0.5

# A list holds ordered values.
items = ["alpha", "beta", "gamma"]

# A dictionary maps keys to values.
record = {"user": name, "count": count}

# A tuple is an immutable sequence.
pair = ("lab", 1)
```

```python
# Conditionals and loops.
if count > 2:
    print("more than two")
elif count == 2:
    print("exactly two")
else:
    print("fewer than two")

for item in items:
    print(item)

i = 0
while i < 3:
    print(i)
    i += 1
```

```python
# Functions with type hints.
def greet(user: str) -> str:
    return f"Hello, {user}"

print(greet("labuser"))
```

## 5. Parameters and concepts explained

Indentation defines blocks in Python. Four spaces are the common style. A colon starts a block. Mixing tabs and spaces causes errors.

A list is mutable. A tuple is not. A dictionary stores key-value pairs. A set holds unique values. Choose the structure that matches the data.

A function groups reusable code. Type hints document expected types. They do not enforce types at runtime. A class defines a blueprint for objects.

```python
class LabUser:
    def __init__(self, name):
        self.name = name

    def describe(self):
        return f"user={self.name}"

print(LabUser("labuser").describe())
```

## 6. Practical examples in an authorized lab

### Example A: parse a synthetic log

```python
# Parse lines of the form: TIMESTAMP LEVEL MESSAGE
from pathlib import Path

path = Path("/labs/sample.log")
for line in path.read_text(encoding="utf-8").splitlines():
    parts = line.split(maxsplit=2)
    if len(parts) != 3:
        continue
    timestamp, level, message = parts
    if level == "ERROR":
        print(timestamp, message)
```

Create `/labs/sample.log` with synthetic lines before running this script.

### Example B: handle errors

```python
try:
    value = int(input("Enter a number: "))
except ValueError:
    print("That input was not a number")
else:
    print("Squared:", value * value)
finally:
    print("done")
```

The `except` block handles a known error. `else` runs when no error occurred. `finally` always runs.

### Example C: create a virtual environment

```bash
python3 -m venv /labs/.venv
source /labs/.venv/bin/activate
python3 -m pip install requests==2.32.3
python3 -m pip freeze > /labs/requirements.txt
```

Pin versions in lab requirements. Verify a package name before installing it.

## 7. Output format and interpretation

`print` writes text to standard output. `input` reads a line from standard input. File reads return strings or bytes. JSON parsing with `json.loads` returns dictionaries and lists.

A traceback shows the file, line, and call stack. Read the last line first. It names the exception type and message.

## 8. Common errors

| Error or symptom | Likely cause | Fix |
|---|---|---|
| `IndentationError` | Mixed tabs and spaces | Use four spaces |
| `NameError` | Undefined variable | Check spelling and scope |
| `TypeError` | Wrong value type | Convert or check input |
| `KeyError` | Missing dictionary key | Use `get` with a default |
| `ModuleNotFoundError` | Package not installed | Activate venv and install |
| `SyntaxError` | Missing colon or bracket | Read the line shown |

## 9. Troubleshooting

Read the traceback from bottom to top. The last line names the error. The lines above show the call path. Check the line number in your file.

For import errors, confirm the virtual environment is active. Confirm the package name. For file errors, confirm the path and permissions.

## 10. Security considerations

- Never use `eval` on untrusted input.
- Validate and convert input before use.
- Use `secrets` for tokens, not `random`.
- Load secrets from environment variables.
- Pin dependencies and review updates.
- Avoid ` pickle` on untrusted data.
- Use parameterized queries for databases.

## 11. Limitations

Python is slower than compiled languages. The Global Interpreter Lock limits CPU parallelism in threads. Runtime type errors appear only when code runs. Use tests to catch them.

## 12. A repeatable learning workflow

1. Create a virtual environment.
2. Write a script that reads a synthetic log file.
3. Add a function with type hints.
4. Add error handling for a missing file.
5. Run the script and read the output.
6. Introduce one error and read the traceback.
7. Record the final script with comments.

## 13. Key terms

A variable names a value. A function is reusable code. A module is a file of code. A package is a collection of modules. An exception is an error signal.

A virtual environment isolates dependencies. An iterable yields items one at a time. A comprehension builds a collection in one expression. Use these terms in a script note.

## 14. Study questions

Question: Why use a virtual environment? Answer: It isolates dependencies for one project.

Question: What does indentation do? Answer: It defines blocks in Python.

Question: How do you handle a known error? Answer: Use a `try` block with `except`.

Question: Why avoid `eval` on input? Answer: It executes arbitrary code.

Question: What does `pip freeze` show? Answer: Installed packages with versions.

## 15. Summary

Python is a practical language for security automation. Learn the core data structures, functions, and error handling. Use virtual environments and pinned dependencies. Validate input and keep secrets out of code. Test scripts with synthetic data in a lab.

## 18. Common mistakes and how to avoid them

A learner often reads a cheat sheet too quickly. The Python topic rewards slow reading. Write down what each command does before you run it. Predict the result. Then compare your prediction with the real result. That habit turns a list of steps into understanding.

- Mistake 1. Running commands without knowing the target. Write the lab scope first.
- Mistake 2. Copying a flag without reading its meaning. Look up every flag once.
- Mistake 3. Trusting tool output as proof. Verify a result with a second method.
- Mistake 4. Using real data in a practice exercise. Use synthetic values only.
- Mistake 5. Skipping the error section. Read the error before you change settings.
- Mistake 6. Forgetting to clean up. Remove lab files, containers, and sessions.
- Mistake 7. Ignoring version differences. Check the installed version before you script.
- Mistake 8. Treating the tool as the goal. The goal is to understand the underlying idea.

Each mistake has a simple fix. Slow down. Write notes. Use a lab you control. These habits apply to Python and to every other tool in this vault.

## 19. Verifying your work in a lab

Use this checklist when you practise Python. It keeps the exercise safe and repeatable.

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

The Python material connects to several other parts of the vault. The theory lives in `04-Cryptography/`, `07-Web-Security/`, or `11-Identity-and-Access-Management/` depending on the subject. The practical side connects to `08-Penetration-Testing/`, `09-Digital-Forensics/`, and `14-Practical-Labs-and-CTFs/`. Read the related note when a term in this cheat sheet is unclear. A cheat sheet is a quick reminder. It is not a full explanation.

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

Keep a short record of each Python exercise. Write the date, the lab target, the exact command, and one sentence explaining the result. This record becomes your own reference. It is more useful than a copied guide because it reflects what you actually observed.

When you return to a topic after several weeks, read your record before you read the cheat sheet. Try to predict the command from memory. Then check the table in this note. The gap between your prediction and the real command shows what needs review. Focus on that gap instead of rereading everything.

Share findings carefully. A lab report may contain addresses, file paths, or generated values. Remove anything that identifies a real system. Keep synthetic examples when you explain an idea to another learner. Accuracy and privacy both matter in security work.

Finally, remember that tools change. A flag that works today may be renamed. The official references at the end of this note are the source of truth. Recheck them when you upgrade software or when a command behaves differently from the example shown here.


## References

- [Python 3 Documentation](https://docs.python.org/3/) — Python Software Foundation. Accessed 2026-11-27.

Related vault paths: `05-Linux-and-Ethical-Hacking-Tools/`, `14-Practical-Labs-and-CTFs/`.
