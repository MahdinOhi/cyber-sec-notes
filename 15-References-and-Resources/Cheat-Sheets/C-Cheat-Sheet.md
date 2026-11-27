---
title: C Cheat Sheet
module: References and Resources
category: Cheat Sheets
resource_type: cheat-sheet
difficulty: Intermediate
status: ACTIVE
last_verified: 2026-11-27
tags: [cheat-sheet, c, gcc, memory-safety, secure-coding]
url: https://www.open-std.org/jtc1/sc22/wg14/www/docs/n3220.pdf
related_modules: ["02-System-Security", "10-Malware-Analysis", "14-Practical-Labs-and-CTFs"]
---

# C Cheat Sheet

> [!info]+ Key idea
>
> C gives direct control over memory and hardware. That power creates risks such as buffer overflows. Use compiler warnings and sanitizers in every lab exercise.

## 1. Topic and purpose

C is a compiled language close to the machine. It is used for operating systems, embedded code, and security tools. The programmer manages memory by hand.

This cheat sheet covers the compile workflow and the core language. It also covers common memory errors and the flags that find them. Examples use synthetic data in a lab.

## 2. Prerequisites

- GCC or Clang installed.
- A text editor and terminal.
- Basic binary and memory concepts. See `02-System-Security/`.

## 3. Command summary

| Command | Syntax | Purpose |
|---|---|---|
| Compile | `gcc -o program program.c` | Build an executable |
| Warnings | `gcc -Wall -Wextra -o program program.c` | Show common problems |
| Optimise | `gcc -O2 -o program program.c` | Enable optimisation |
| Debug symbols | `gcc -g -o program program.c` | Add debug info |
| Address sanitizer | `gcc -fsanitize=address -g -o program program.c` | Detect memory errors |
| Undefined sanitizer | `gcc -fsanitize=undefined -g -o program program.c` | Detect undefined behaviour |
| Static analysis | `clang --analyze program.c` | Check code paths |
| Link a library | `gcc -o program program.c -lm` | Link the math library |

Flags vary by compiler version. Check `gcc --help` and `clang --help`. Treat unchecked flags as `UNVERIFIED`.

## 4. Syntax basics

```text
#include <stdio.h>
#include <string.h>

int main(void) {
    int count = 3;
    char name[16] = "labuser";
    printf("count=%d name=%s\n", count, name);
    return 0;
}
```

```text
// A struct groups related values.
struct LabRecord {
    int id;
    char label[32];
};

// A function returns a value.
int square(int value) {
    return value * value;
}
```

```text
// A loop with bounds.
int values[3] = {1, 2, 3};
for (int i = 0; i < 3; i++) {
    printf("%d\n", values[i]);
}
```

## 5. Parameters and concepts explained

A pointer holds an address. The `&` operator takes an address. The `*` operator dereferences a pointer. An array decays to a pointer to its first element in many contexts.

Stack memory is allocated automatically for local variables. Heap memory is allocated with `malloc` and released with `free`. Forgetting to free causes a leak. Freeing twice causes a double free.

```text
#include <stdlib.h>

int *make_array(int count) {
    int *array = malloc((size_t)count * sizeof(int));
    if (array == NULL) {
        return NULL;
    }
    return array;
}

void use_array(void) {
    int *values = make_array(4);
    if (values == NULL) {
        return;
    }
    values[0] = 1;
    free(values);
    values = NULL;
}
```

Setting a pointer to NULL after free prevents an accidental second free.

## 6. Practical examples in an authorized lab

### Example A: compile with warnings

```bash
gcc -Wall -Wextra -Werror -g -o /labs/program /labs/program.c
./labs/program
```

`-Werror` treats warnings as errors. It is useful in lab exercises.

### Example B: observe a buffer overflow

Compile a lab program with AddressSanitizer. Write past the end of a local array. The sanitizer prints a report with the source line. Fix the bound and rerun.

```text
#include <stdio.h>

int main(void) {
    char buffer[8];
    for (int i = 0; i < 12; i++) {
        buffer[i] = 'A';  // Deliberate lab-only out-of-bounds write.
    }
    printf("%s\n", buffer);
    return 0;
}
```

Do not use this pattern in real code. It exists only to show detection.

### Example C: check undefined behaviour

Compile with `-fsanitize=undefined`. Exercise integer overflow in the lab. Read the report and fix the logic.

## 7. Output format and interpretation

Compiler warnings include a file, line, and message. Read them all. A warning about format strings often means a mismatch between the format and the argument.

A sanitizer report names the error type and the allocation or access site. It includes a stack trace. Use it to locate the bug.

## 8. Common errors

| Error or symptom | Likely cause | Fix |
|---|---|---|
| Segmentation fault | Invalid pointer access | Check bounds and initialisation |
| Stack smashing detected | Buffer overflow | Use correct bounds |
| Double free | Freed pointer reused | Set pointer to NULL after free |
| Use after free | Pointer used too late | Review ownership |
| Format warning | Wrong format specifier | Match type and specifier |
| Undefined reference | Missing definition or library | Link correctly |

## 9. Troubleshooting

Compile with warnings on. Run with sanitizers. If a crash appears only in optimized builds, check uninitialized variables. Use a debugger to inspect values at the crash line.

For memory leaks, run under a leak checker in the lab. Track each allocation and its matching free.

## 10. Security considerations

- Check bounds before every write.
- Initialise variables before use.
- Validate input lengths.
- Use `snprintf` instead of `sprintf`.
- Avoid `gets` entirely.
- Free memory once and set the pointer to NULL.
- Use compiler warnings and sanitizers.

## 11. Limitations

C has no built-in bounds checking. The programmer is responsible. Sanitizers add overhead and are for testing. Static analysis misses some bugs. Safe coding discipline is still required.

## 12. A repeatable learning workflow

1. Write a small program with a struct and a function.
2. Compile with `-Wall -Wextra -Werror`.
3. Run it and confirm output.
4. Add a deliberate bounds bug in a lab copy.
5. Compile with AddressSanitizer and read the report.
6. Fix the bug and rerun.
7. Record the flags used.

## 13. Key terms

A pointer stores an address. Dereferencing reads the value at an address. The stack holds local variables. The heap holds dynamically allocated memory. A struct groups data.

A buffer overflow writes past an allocated area. A dangling pointer points to freed memory. Undefined behaviour means the standard gives no guarantee. Use these terms in a code review.

## 14. Study questions

Question: What does `-Wall` do? Answer: It enables a broad set of warnings.

Question: Why set a pointer to NULL after free? Answer: It prevents an accidental double free or use after free.

Question: What does AddressSanitizer detect? Answer: Out-of-bounds access, use after free, and other memory errors.

Question: Why avoid `gets`? Answer: It has no bounds checking.

Question: Is a warning an error? Answer: Not by default. Use `-Werror` to enforce it.

## 15. Summary

C offers control but requires care. Compile with warnings and sanitizers. Manage memory explicitly and check every bound. Use deliberate lab bugs to learn how detection tools report problems. Keep all exercises local and synthetic.

## 18. Common mistakes and how to avoid them

A learner often reads a cheat sheet too quickly. The C topic rewards slow reading. Write down what each command does before you run it. Predict the result. Then compare your prediction with the real result. That habit turns a list of steps into understanding.

- Mistake 1. Running commands without knowing the target. Write the lab scope first.
- Mistake 2. Copying a flag without reading its meaning. Look up every flag once.
- Mistake 3. Trusting tool output as proof. Verify a result with a second method.
- Mistake 4. Using real data in a practice exercise. Use synthetic values only.
- Mistake 5. Skipping the error section. Read the error before you change settings.
- Mistake 6. Forgetting to clean up. Remove lab files, containers, and sessions.
- Mistake 7. Ignoring version differences. Check the installed version before you script.
- Mistake 8. Treating the tool as the goal. The goal is to understand the underlying idea.

Each mistake has a simple fix. Slow down. Write notes. Use a lab you control. These habits apply to C and to every other tool in this vault.

## 19. Verifying your work in a lab

Use this checklist when you practise C. It keeps the exercise safe and repeatable.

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

The C material connects to several other parts of the vault. The theory lives in `04-Cryptography/`, `07-Web-Security/`, or `11-Identity-and-Access-Management/` depending on the subject. The practical side connects to `08-Penetration-Testing/`, `09-Digital-Forensics/`, and `14-Practical-Labs-and-CTFs/`. Read the related note when a term in this cheat sheet is unclear. A cheat sheet is a quick reminder. It is not a full explanation.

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

Keep a short record of each C exercise. Write the date, the lab target, the exact command, and one sentence explaining the result. This record becomes your own reference. It is more useful than a copied guide because it reflects what you actually observed.

When you return to a topic after several weeks, read your record before you read the cheat sheet. Try to predict the command from memory. Then check the table in this note. The gap between your prediction and the real command shows what needs review. Focus on that gap instead of rereading everything.

Share findings carefully. A lab report may contain addresses, file paths, or generated values. Remove anything that identifies a real system. Keep synthetic examples when you explain an idea to another learner. Accuracy and privacy both matter in security work.

Finally, remember that tools change. A flag that works today may be renamed. The official references at the end of this note are the source of truth. Recheck them when you upgrade software or when a command behaves differently from the example shown here.


## References

- [ISO C working draft](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n3220.pdf) — ISO/IEC JTC1/SC22/WG14. Accessed 2026-11-27.

Related vault paths: `02-System-Security/`, `10-Malware-Analysis/`, `15-References-and-Resources/Cheat-Sheets/Ghidra-Cheat-Sheet.md`.
