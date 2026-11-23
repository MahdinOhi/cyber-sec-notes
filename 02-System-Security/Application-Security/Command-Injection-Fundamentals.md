---
title: Command Injection Fundamentals
aliases:
  - OS Command Injection
  - Shell Injection
tags:
  - application-security
  - injection
  - subprocess
  - owasp
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Command Injection Fundamentals

> [!info]+ Key idea
>
> OS command injection happens when an application passes untrusted input into a shell command. Shell metacharacters such as `;`, `|`, and `$()` let the input escape the intended argument and run additional commands. The fix is to avoid the shell entirely and pass an argument list directly to the program.

## When applications invoke the operating system

Many applications need to run an external program: a network tool such as `nslookup`, an image converter, a PDF renderer, or a backup utility. The application constructs a command line and asks the operating system to start it. If any part of that command line comes from a user, the application has created a trust boundary between the user and the shell.

A shell (such as `/bin/sh` or `cmd.exe`) is a powerful interpreter. It understands metacharacters that separate commands, redirect output, substitute command results, and expand variables. When untrusted data reaches a shell, those metacharacters become active instructions.

OS command injection is CWE-78 and falls under OWASP Top 10 A03:2021 Injection. It is often more severe than SQL injection because the attacker executes commands with the privileges of the application process, potentially leading to full host compromise.

> [!warning]+ Authorized-lab boundary
>
> All examples are for an authorized lab: a local VM or isolated container running your own code. Use harmless commands such as `echo` and `nslookup` against dummy hostnames, never destructive ones. Take a snapshot first. Never test command injection against a system you do not own or have written permission to assess. Use dummy values only.

> [!note]+ Relationship to other notes
>
> [[Input-Validation]] covers allowlisting as defence in depth. [[Database-Security]] and [[SQL-Injection-Fundamentals]] deal with the separate problem of SQL injection, which targets a database rather than a shell. Least-privilege process execution is covered in Module 2 hardening notes.

---

## Level 1: shell metacharacters

The following characters have special meaning to a typical Unix shell:

| Character | Meaning | Abusive use |
|---|---|---|
| `;` | Separates commands | `nslookup lab.example; echo INJECTED` runs a second command. |
| `&&`, `||` | Conditional execution | Run a second command depending on success. |
| `|` | Pipe output | Feed output into another program. |
| `>`, `<` | Redirect input/output | Overwrite a file with command output. |
| `$(...)`, backticks | Command substitution | Execute and substitute results. |
| `*` , `?` | Wildcards | Expand to many filenames. |
| newline | Command separator | Start a new command line. |

A classic lab payload is `lab.example; echo INJECTED`. If the application appends the user's input to `nslookup ` and passes the result to a shell, the `echo` runs and `INJECTED` appears in the output. That harmless marker is enough to prove execution without causing damage.

## Level 2: how the flaw flows

```mermaid
flowchart TD
    U["User input: lab.example; echo INJECTED"] --> V{How is command run?}
    V -->|"String + shell=True / os.system"| S["Shell parses metacharacters"]
    S --> X["Two commands run: nslookup then echo"]
    V -->|"Argument list, shell=False"| L["OS executes one program with literal args"]
    L --> R["Input treated as a single hostname string"]
```

The decisive factor is whether a shell interprets the string. If the application calls a program directly with an argument list, metacharacters are just characters inside one argument and have no special power.

## Level 2: vulnerable and corrected Python

### Vulnerable version

```python
# VULNERABLE LAB EXAMPLE - never deploy
import os

def resolve_host(host):
    # FLAW: input concatenated into a string, then interpreted by a shell.
    command = "nslookup " + host
    os.system(command)          # invokes /bin/sh -c "nslookup <host>"

# In the lab: resolve_host("lab.example; echo INJECTED")
# The shell runs: nslookup lab.example ; echo INJECTED
```

Line by line:

- `command = "nslookup " + host` builds a single string. The attacker's `;` becomes part of that string.
- `os.system(command)` passes the string to the system shell. The shell parses `;` as a command separator, so `echo INJECTED` executes as a second, independent command.
- The attacker can substitute any command the application's user is permitted to run.

The same flaw appears with `subprocess`:

```python
# VULNERABLE - shell=True with an interpolated string
import subprocess
subprocess.run("nslookup " + host, shell=True)
```

### Corrected version

```python
# CORRECTED - argument list, no shell
import subprocess

def resolve_host(host):
    result = subprocess.run(
        ["nslookup", host],   # each element is one literal argument
        shell=False,          # explicit; this is also the default
        capture_output=True,
        text=True,
        timeout=10,
        check=False,
    )
    return result.stdout
```

Why this is correct, line by line:

- `["nslookup", host]` is a list. The operating system starts `nslookup` directly and passes `host` as a single argument. No shell parses it, so `; echo INJECTED` is just part of a hostname string.
- `shell=False` makes the intent explicit and disables shell interpretation.
- `capture_output=True` and `text=True` collect the command's output as readable text.
- `timeout=10` prevents a hanging command from blocking the application indefinitely, which also supports availability.
- `check=False` avoids raising on a non-zero exit code; the code inspects output instead. Use `check=True` when a failure should be an exception.

If you must build argument strings for a shell for legacy reasons, use `shlex.quote(value)` on every untrusted value. This is a fallback, not the preferred design:

```python
# FALLBACK - quote each value if a shell is unavoidable
import shlex, subprocess
safe = shlex.quote(host)
subprocess.run("nslookup " + safe, shell=True)
```

### Input allowlisting as defence in depth

Even with an argument list, validate that `host` looks like a hostname or IP address. An allowlist rejects nonsense early and protects against logic errors elsewhere:

```python
# CORRECTED - allowlist validation before execution
import re

def is_valid_hostname(host: str) -> bool:
    return bool(re.fullmatch(r"[A-Za-z0-9.-]{1,253}", host)) and ".." not in host
```

`re.fullmatch` requires the entire string to match allowed characters, so metacharacters such as `;`, `|`, and spaces are rejected. The `".." not in host` check blocks a simple traversal-style trick.

## Level 3: attack surface and mitigations

Common vulnerable sinks include `os.system`, `subprocess.run` with `shell=True`, `os.popen`, and equivalents in other languages such as PHP's `system()` or Node's `child_process.exec`. The risk exists whenever input flows into any of them.

Impact includes arbitrary command execution as the application user: reading files, opening reverse shells, installing persistence, or pivoting. The privilege of the application process is the ceiling, which is why services should run as dedicated unprivileged accounts (Module 2 hardening).

Mitigations, in order of strength:

1. Do not invoke a shell. Use an argument list.
2. Avoid external commands entirely when a library call exists (for example use `socket.gethostbyname` instead of `nslookup`).
3. Allowlist input to the expected format.
4. Run the external program with reduced privileges and a timeout.
5. Monitor process creation from the application account (see [[Endpoint-Telemetry]]).

> [!important]+ Avoid the shell, not just the metacharacters
>
> Blacklisting characters such as `;` fails because shells have many alternatives (`&&`, newlines, `$()`, encoded characters). Removing characters is a fragile approach. Structural separation with an argument list is robust.

## Level 4: verifying the fix in the lab

1. Call the vulnerable function with `lab.example; echo INJECTED` and confirm `INJECTED` appears in the output, proving the flaw in your isolated app.
2. Call the corrected function with the same input and confirm no `INJECTED` appears. The hostname lookup should simply fail or treat the whole string as a name.
3. Try other metacharacters such as `&& echo INJECTED` and `$(echo INJECTED)`; all must be inert with the corrected version.
4. Confirm `shell=False` is present in code review and that `os.system` does not appear in the module.
5. Run a SAST tool (Bandit flags `subprocess` with `shell=True`) and confirm the corrected code passes. See [[Static-Application-Security-Testing]].

These steps assume `nslookup` is installed in the lab image; if it is not, substitute a harmless command such as `echo` with a fixed prefix, because the security property being tested is shell interpretation, not DNS behaviour. When interpreting results, remember that a failed lookup is not the same as a rejected injection: check specifically for the marker string `INJECTED` in the output rather than treating any error as success. Record the before-and-after outputs in your lab notes as evidence that the fix changed behaviour.

## Common errors and troubleshooting

- Using `shell=False` with a single string. In Python, `subprocess.run("nslookup " + host, shell=False)` does not invoke a shell, but it treats the entire string as the executable name, including the spaces, so it fails with "file not found". The argument must be a list for the safe path to work.
- Quoting the whole command instead of each value. Wrapping the command in double quotes does not protect the injected part; only `shlex.quote` applied to each untrusted value does, and even then a shell is involved and should be avoided.
- Forgetting that Windows differs. `cmd.exe` uses `&`, `|`, `^`, and `%VAR%` rather than the Unix metacharacters, and PowerShell adds `;`, backticks, and subexpressions. A filter tuned for `/bin/sh` may miss a Windows payload. Test on the OS the application actually runs on.
- Assuming a missing shell means no risk. A helper program may itself interpret arguments as expressions or URLs. Check the documentation of any external tool you call.
- Over-restricting input. A allowlist that rejects legitimate hostnames containing underscores or international characters will frustrate users. Define the accepted format from the requirement, not from a guess about attackers.

## Level 5: advanced considerations

- Argument injection. Even without a shell, some programs interpret arguments beginning with `-` as options. For example, passing `--output=/tmp/x` to a helper could overwrite a file. Use `--` where the tool supports it, or validate that arguments do not start with a dash.
- Environment variables. Untrusted input placed in a child process's environment can be abused by some tools. Pass a minimal, explicit environment.
- Race conditions and symlinks. External programs that write to predictable temporary filenames can be abused; use secure temporary directories.
- Container escape context. A command-injection flaw inside a container is bounded by container privileges; avoid privileged containers and host mounts (see [[Security-Misconfiguration]]).
- Detection engineering. Alert on a web application process spawning shells such as `sh`, `bash`, or `cmd.exe`, which is unusual for most applications and a strong indicator of command injection or a web shell.

---

## References

- [OS Command Injection Defense Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/OS_Command_Injection_Defense_Cheat_Sheet.html) — OWASP Cheat Sheet Series. Accessed 2026-11-23.
- [OWASP Top 10: A03:2021 Injection](https://owasp.org/Top10/A03_2021-Injection/) — OWASP, 2021. Accessed 2026-11-23.
- [CWE-78: Improper Neutralization of Special Elements used in an OS Command](https://cwe.mitre.org/data/definitions/78.html) — MITRE, current version. Accessed 2026-11-23.
- [Python documentation: subprocess](https://docs.python.org/3/library/subprocess.html) — Python Software Foundation, current version. Accessed 2026-11-23.
- [Python documentation: shlex.quote](https://docs.python.org/3/library/shlex.html#shlex.quote) — Python Software Foundation, current version. Accessed 2026-11-23.
- [SEI CERT: IDS07-J. Sanitize untrusted data passed to the Runtime.exec() method](https://wiki.sei.cmu.edu/confluence/display/java/IDS07-J.+Sanitize+untrusted+data+passed+to+the+Runtime.exec%28%29+method) — Carnegie Mellon University, current version. Accessed 2026-11-23.
