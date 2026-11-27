---
title: Ghidra Cheat Sheet
module: References and Resources
category: Cheat Sheets
resource_type: cheat-sheet
difficulty: Advanced
status: ACTIVE
last_verified: 2026-11-27
tags: [cheat-sheet, reverse-engineering, ghidra, disassembly, lab-only]
url: https://ghidra-sre.org/
related_modules: ["10-Malware-Analysis", "14-Practical-Labs-and-CTFs", "02-System-Security"]
---

# Ghidra Cheat Sheet

> [!info]+ Key idea
>
> Ghidra is a software reverse engineering framework with a disassembler and decompiler. It turns a binary into assembly and readable pseudo-code. Analyse only programs you own or a lab sample.

## 1. Topic and purpose

Ghidra is an open-source framework released by the National Security Agency. It runs on Windows, macOS, and Linux. The main interface is CodeBrowser. It shows disassembly, decompiled code, functions, strings, and data types.

Reverse engineering means studying a program without its source code. You inspect the machine instructions and infer behaviour. Ghidra helps by converting bytes into assembly and then into pseudo-code. Pseudo-code is not the original source. It is a readable approximation.

The tool supports many processor architectures. It also supports scripts for automation. In a lab, you can compile a small program from source and then reverse it. Comparing the source with the decompiled output is an effective learning method.

> [!warning]+ Legal boundary
>
> Do not reverse engineer software you do not own or have permission to analyse. Licences often forbid it. Use your own compiled programs or authorized lab samples.

## 2. Prerequisites

- A current Java runtime.
- Ghidra installed from the official release site.
- A small program you compiled yourself, or an authorized CTF binary.
- Basic knowledge of C, the C calling convention, and CPU registers. See `02-System-Security/` and `15-References-and-Resources/Cheat-Sheets/C-Cheat-Sheet.md`.
- A dedicated project directory.

## 3. Workflow overview

Ghidra stores work in projects. You import a binary into a project, run analysis, and then explore. Headless mode runs the same analysis without the interface.

```mermaid
flowchart TD
  A["Create project"] --> B["Import binary"]
  B --> C["Run auto analysis"]
  C --> D["Browse disassembly"]
  D --> E["Read decompiled view"]
  E --> F["Rename functions and add types"]
  F --> G["Save and export notes"]
```

The diagram shows the normal path. Auto analysis identifies functions and data. Your own renaming makes the program clearer. Save the project often.

## 4. Feature and command summary

| Feature or command | Syntax or location | Purpose |
|---|---|---|
| Start Ghidra | `ghidraRun` | Launch the project manager |
| Create project | File > New Project | Store analysis work |
| Import file | File > Import File | Add a binary to the project |
| Open CodeBrowser | Double-click the imported program | Show disassembly |
| Auto analysis | Analysis > Auto Analysis | Identify functions and data |
| Decompile window | Window > Decompiler | Show pseudo-code |
| Strings view | Defined Strings | List readable strings |
| Function graph | Window > Function Graph | Show control flow |
| Rename symbol | Select and press `L` | Give a function a name |
| Set data type | Select and press `D` | Define bytes as data |
| Headless analysis | `analyzeHeadless PROJECT NAME -import BINARY` | Run analysis without the GUI |
| Run a script | `-postScript SCRIPT.java` | Run a script after import |

The `analyzeHeadless` script lives in the Ghidra support directory. Exact paths vary by release. Check the official documentation for your version. Treat any command you have not checked as `UNVERIFIED`.

## 5. Syntax and examples

```bash
# Start the Ghidra project manager on Linux or macOS.
/opt/ghidra/ghidraRun

# Headless analysis of a lab binary. Use your own install path.
/opt/ghidra/support/analyzeHeadless /labs/ghidra-project LABPROJ \
  -import /labs/lab-binary -postScript /labs/ExportStrings.java
```

```text
Generic headless form:
analyzeHeadless PROJECT_PATH PROJECT_NAME -import BINARY [-postScript SCRIPT]
```

The first argument is the project directory. The second is the project name. The `-import` flag names the binary. The `-postScript` flag runs a script after analysis. Headless mode is useful for repeatable lab exercises.

## 6. Interface areas explained

The Listing window shows assembly instructions with addresses and bytes. The Decompiler window shows pseudo-code for the selected function. The Symbol Tree lists functions, classes, and imports. The Defined Strings view lists strings found in the binary.

The Function Graph draws basic blocks and arrows. An arrow shows a possible path of execution. Loops appear as cycles. Conditional branches appear as splits.

Data types matter. A byte is 8 bits. A word is 16 bits. A dword is 32 bits. A pointer holds an address. Setting the right type makes decompiled code clearer.

## 7. Practical examples in an authorized lab

### Example A: compile a small program

```text
#include <stdio.h>

int main(void) {
    int lab_value = 41;
    printf("LAB_VALUE=%d\n", lab_value + 1);
    return 0;
}
```

Compile it on your own machine. Import the resulting executable into a new Ghidra project. This program is synthetic and harmless.

### Example B: find the main function

1. Open the imported program in CodeBrowser.
2. Run auto analysis if prompted.
3. Open the Symbol Tree.
4. Find `main` or the entry function.
5. Click it and open the Decompiler window.
6. Compare the pseudo-code with the source above.

### Example C: follow a string

1. Open Defined Strings.
2. Search for `LAB_VALUE`.
3. Double-click the string to see where it is referenced.
4. Open the referring function in the Decompiler.
5. Rename the function to describe what it does.

### Example D: run headless analysis

1. Save a simple script in the Ghidra scripts directory.
2. Run the headless command from section 5.
3. Check the script output in the project directory.
4. Confirm that the analysis produced the same function list.

## 8. Output format and interpretation

Ghidra does not produce one single report. It stores a project with analysis results. The Listing shows addresses, byte values, mnemonics, and operands. The Decompiler shows C-like code with variable names such as `local_8`.

Pseudo-code can be misleading. Compiler optimisations change structure. A loop may be unrolled. A function may be inlined. Always check disassembly when a decompiled line seems strange.

Renamed symbols and comments are saved in the project. Export them when you finish a lab. A short written summary is more useful than a raw screenshot.

## 9. Common errors

| Error or symptom | Likely cause | Fix |
|---|---|---|
| Ghidra will not start | Java missing or wrong version | Install the supported JDK |
| Import fails | File format unsupported | Confirm the binary type |
| Decompiler shows errors | Analysis incomplete | Re-run auto analysis |
| No `main` symbol | Stripped binary or different entry | Start from the entry point |
| Strings not visible | Strings not defined | Run analysis and check encoding |
| Headless command fails | Wrong project path or script path | Check both paths |
| Project locked | Another instance is open | Close the other instance |

## 10. Troubleshooting

Start with a simple binary you compiled yourself. If Ghidra cannot analyse that, the problem is installation. Check the Java version. Next confirm auto analysis completed. Look at the analysis log for errors.

If the decompiled view is poor, check compiler optimisations. A binary built with `-O0` is easier to read. For a stripped binary, use the entry point and follow calls. Compare strings to find likely functions.

For headless runs, use absolute paths. Check that the project directory exists. Run the script from the official examples first to confirm setup.

## 11. Security considerations

- Do not run unknown binaries on your host. Ghidra analyses bytes; it should not execute them.
- Keep lab samples in an isolated directory.
- Do not decompile proprietary software without permission.
- Project files can contain extracted strings and paths. Store them carefully.
- Use synthetic programs for all learning exercises.

## 12. Limitations

Decompilation is an approximation. It can fail on unusual compilers or packed code. Obfuscation hides structure. Ghidra does not run the program for you. Dynamic behaviour needs a debugger in a safe lab. Analysis of large binaries needs time and memory. Human interpretation remains essential.

## 13. A repeatable learning workflow

1. Compile a small program from source you wrote.
2. Hash the binary and record the value.
3. Create a Ghidra project and import the binary.
4. Run auto analysis.
5. Find `main` and read the decompiled view.
6. Rename one function and add one comment.
7. Compare the pseudo-code with the source.
8. Write a short summary of what matched and what differed.

## 14. Key terms

Disassembly is text representation of machine instructions. Decompilation is the conversion of instructions into higher-level pseudo-code. A symbol is a name for an address. A basic block is a sequence of instructions with one entry and one exit. An entry point is where execution starts.

A pointer is a value that holds an address. A stripped binary has most symbols removed. Optimisation is compiler rewriting for speed or size. A function graph shows paths through a function. Use these terms in a reverse engineering report.

## 15. Study questions

Question: Is decompiled code the original source? Answer: No. It is a readable approximation produced from instructions. Optimisation changes the structure.

Question: Why analyse a program you compiled yourself? Answer: You can compare the result with the source. That makes the learning concrete and safe.

Question: What does renaming a symbol do? Answer: It gives a meaningful name to an address. It does not change the binary.

Question: Why check disassembly after decompilation? Answer: Decompilation can misread optimised code. Disassembly is closer to what the processor runs.

Question: What is a stripped binary? Answer: A binary with most symbol names removed. You must infer structure from code and strings.

## 16. Summary

Ghidra makes binary analysis accessible through disassembly and pseudo-code. Start with a program you compiled yourself. Run auto analysis, find the entry function, and compare the decompiled view with the source. Rename symbols as you learn. Treat pseudo-code as a hint, not a fact. Keep every sample authorized and every project inside the lab.

## 18. Common mistakes and how to avoid them

A learner often reads a cheat sheet too quickly. The Ghidra topic rewards slow reading. Write down what each command does before you run it. Predict the result. Then compare your prediction with the real result. That habit turns a list of steps into understanding.

- Mistake 1. Running commands without knowing the target. Write the lab scope first.
- Mistake 2. Copying a flag without reading its meaning. Look up every flag once.
- Mistake 3. Trusting tool output as proof. Verify a result with a second method.
- Mistake 4. Using real data in a practice exercise. Use synthetic values only.
- Mistake 5. Skipping the error section. Read the error before you change settings.
- Mistake 6. Forgetting to clean up. Remove lab files, containers, and sessions.
- Mistake 7. Ignoring version differences. Check the installed version before you script.
- Mistake 8. Treating the tool as the goal. The goal is to understand the underlying idea.

Each mistake has a simple fix. Slow down. Write notes. Use a lab you control. These habits apply to Ghidra and to every other tool in this vault.

## 19. Verifying your work in a lab

Use this checklist when you practise Ghidra. It keeps the exercise safe and repeatable.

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

The Ghidra material connects to several other parts of the vault. The theory lives in `04-Cryptography/`, `07-Web-Security/`, or `11-Identity-and-Access-Management/` depending on the subject. The practical side connects to `08-Penetration-Testing/`, `09-Digital-Forensics/`, and `14-Practical-Labs-and-CTFs/`. Read the related note when a term in this cheat sheet is unclear. A cheat sheet is a quick reminder. It is not a full explanation.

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


## Parameters

The main analysis parameters are the project directory, the project name, and the imported binary. Headless mode also accepts a script name. Inside CodeBrowser, the meaningful parameters are addresses, function names, and data types. Set these deliberately so later analysis is easier to read.

## References

- [Ghidra official site](https://ghidra-sre.org/) — National Security Agency. Accessed 2026-11-27.

Related vault paths: `10-Malware-Analysis/`, `14-Practical-Labs-and-CTFs/`, `15-References-and-Resources/Cheat-Sheets/C-Cheat-Sheet.md`.
