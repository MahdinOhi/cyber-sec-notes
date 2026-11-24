---
title: Command Execution in the Shell
aliases:
  - Shell Command Execution
  - Fork and Exec
tags:
  - linux
  - shell
  - process
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Command Execution in the Shell

> [!info]+ Key idea
>
> When a shell runs a command, it expands the words, sets up redirections and pipes, then either executes the command itself as a builtin or forks a child process and replaces that child with the program through execve. Understanding this pipeline explains variable scope, exit statuses, and why scripts behave the way they do.

## Introduction and purpose

Typing a command feels instantaneous and simple, but a carefully choreographed sequence happens underneath. The shell reads text, decides what kind of command it is, expands special constructs, arranges file descriptors, creates processes, and waits for results. When something behaves unexpectedly, the cause is almost always one of these steps, so knowing the sequence turns debugging into a systematic process rather than guesswork.

This note focuses on the mechanism of execution: how a line of text becomes a running program. It connects [[Shell-Expansion]] (which produces the words), [[Redirection]] and [[Pipes]] (which rearrange file descriptors), [[PATH]] (which resolves the program name), and [[Exit-Codes]] (which reports the result). It also underpins [[Background-Processes]] and [[Job-Control]] because those are variations on the same process-creation theme.

## Builtins versus external commands

The shell first decides whether a command is a builtin. A builtin is implemented inside the shell process itself, so running it does not create a new process. Common builtins include `cd`, `export`, `source`, `alias`, `set`, `echo` (in most shells), and `test`. External commands are separate executable files such as `/usr/bin/ls` or `/usr/bin/grep`.

The distinction has observable consequences. A builtin can change the shell's state: `cd` changes the current directory of the shell itself, and `export` changes its environment. An external command cannot do this, because it runs in a separate process with its own copy of the state. This is why `cd` must be a builtin; if it were an external program, it would change its own directory and exit, leaving the shell unchanged.

Use `type` to determine what a name is:

```bash
type cd
type ls
type -a echo
```

Illustrative output:

```text
cd is a shell builtin
ls is aliased to `ls --color=auto'
echo is a shell builtin
echo is /usr/bin/echo
```

Precedence in Bash is aliases, then functions, then builtins, then external commands found through PATH. The `command` builtin bypasses aliases and functions, forcing the builtin or external command to be used. The `builtin` keyword forces a builtin specifically.

## The fork and exec pipeline

For an external command, the shell performs the following steps:

1. The shell parses the line into one or more simple commands, separated by pipes or separators.
2. Expansions are applied to each command's words, producing an argument array.
3. The shell prepares the command's environment, including temporary assignments placed before the command.
4. For each simple command, the shell calls `fork`, creating a child process that is nearly identical to the shell.
5. In the child, the shell applies redirections by manipulating file descriptors, then calls `execve` with the program path, argument array, and environment. If the path was given without a slash, PATH lookup has already resolved it.
6. The `execve` call replaces the child's memory and program image with the new program. The child process keeps the same PID but becomes a different program.
7. The parent shell either waits for the child to finish or, for background commands, records it and continues.
8. When the child exits, the parent collects its status and makes it available as `$?`.

The key insight is that `fork` creates a process and `execve` changes what that process runs. They are separate system calls, and the space between them is where redirections and environment setup happen. If `execve` fails, for example because the file does not exist or is not executable, the child typically prints an error and exits with status 127 or 126.

The diagram below shows the flow for a single simple command. Labels are quoted and contain no semicolons.

```mermaid
flowchart TD
    A["Shell reads a command line"] --> B["Parse into words and operators"]
    B --> C["Perform expansions and quote removal"]
    C --> D{"Is it a builtin?"}
    D -- Yes --> E["Run inside the shell process"]
    D -- No --> F["Resolve command name through PATH"]
    F --> G["Call fork to create a child process"]
    G --> H["In the child apply redirections to file descriptors"]
    H --> I["Call execve to replace the child with the program"]
    I --> J["Program runs and eventually exits"]
    J --> K["Parent collects status into dollar question mark"]
    E --> K
```

The diagram highlights that builtins skip process creation entirely, while external commands take the fork and exec path. Redirections happen in the child between fork and exec, which is why they affect the command but not the parent shell. [[Redirection]] explains the file descriptor manipulation in detail.

## Observing execution directly

Several commands make the mechanism visible.

Use `strace` to see the actual system calls, in a lab:

```bash
strace -f -e trace=process,file /bin/echo hello 2>&1 | head -40
```

Illustrative output (abbreviated):

```text
execve("/bin/echo", ["/bin/echo", "hello"], 0x7ffd...) = 0
brk(NULL)                               = 0x55...
...
exit_group(0)                           = ?
```

The first line shows the `execve` that replaced the process with echo. When launching from a shell, `strace` can be attached to the shell with `strace -f bash -c '/bin/echo hello'` to see the fork and exec calls. This is a powerful way to confirm the model.

Use `echo $$` to see the shell's PID and compare with a child:

```bash
echo "shell pid: $$"
bash -c 'echo "child pid: $$"'
```

Illustrative output:

```text
shell pid: 1204
child pid: 1210
```

Each invocation creates a new process with a different PID. Within a single command, `execve` does not change the PID, which is why replacing a process with a new program preserves its identity.

The `type` and `command -v` builtins show resolution:

```bash
command -v grep
```

Illustrative output:

```text
/usr/bin/grep
```

## Commands, pipelines, and lists

A simple command is one program with its arguments. Shell syntax composes simple commands into larger units:

- A pipeline connects the standard output of one command to the standard input of the next with `|`, as described in [[Pipes]].
- A command list separates commands with `;`, which runs them sequentially regardless of outcome.
- `&&` runs the second command only if the first succeeds, while `||` runs it only if the first fails.
- A subshell created with parentheses runs commands in a forked child shell, so variable changes do not persist.
- A command group created with braces runs in the current shell.
- A background command ended with `&` runs without the shell waiting, as described in [[Background-Processes]].

Each of these constructs affects process creation and status. In a pipeline, Bash creates a process for each element, so a variable changed inside a pipeline element does not affect the parent. In a subshell, the same applies. In a brace group, it does not. These distinctions are a direct consequence of the fork model.

Temporary environment assignments are another detail. In:

```bash
LANG=C grep pattern file
```

The assignment is placed in the environment of the `grep` process only, not in the shell. For a builtin, the behaviour differs: a temporary assignment may affect the shell variable for builtins in some shells, which is a subtle portability trap.

## Practical: tracing and verifying commands

The following assumes Ubuntu 24.04 or Kali 2025.x. Output is illustrative.

Check syntax without executing:

```bash
bash -n script.sh
```

Trace commands as they execute:

```bash
bash -x script.sh
```

Illustrative trace:

```text
+ name=alice
+ echo Hello, alice
Hello, alice
```

The plus prefix shows the expanded command, which is exactly what the shell will execute.

Find the executable that will run:

```bash
type -a python3
```

Measure process creation cost:

```bash
time for i in $(seq 1 1000); do /bin/true; done
```

Illustrative output:

```text
real    0m1.2s
user    0m0.3s
sys     0m0.7s
```

This shows why scripts with many external commands are slow: each one requires a fork and exec.

Use `exec` to replace the current shell instead of forking:

```bash
exec /bin/bash
```

This replaces the shell process with a new one. When the new program exits, the terminal session ends, because there is no parent shell to return to. This is useful in scripts that hand control to another program and in init scripts that want a service to become the main process.

> [!warning]+ Authorized use only
>
> Use tracing and process experimentation only on a local lab VM or an authorized system. Avoid running `strace` on production processes, and never attach to processes you do not own without permission. Use dummy commands for tests.

## Security analysis

Command execution is central to several security concerns:

- PATH hijacking causes a different program to be executed than intended, as described in [[PATH]].
- Aliases and functions can intercept a command name before PATH lookup, as described in [[Aliases]].
- Command injection occurs when untrusted input becomes part of a command line, causing the shell to execute attacker-chosen commands. This is a top web and scripting vulnerability and is why variables must be quoted and `eval` avoided.
- Scripts that use relative command names in privileged contexts can be hijacked.
- Setuid binaries that invoke other programs without sanitising the environment can be exploited to run arbitrary code as root.
- `exec` replaces a process, which can be used legitimately but also to hide the original program name from monitoring.

Detection commands:

```bash
type -a sudo ssh ls
grep -Rn 'eval\|\$(' scripts/ 2>/dev/null
ps -eo pid,ppid,comm,args | head -30
```

The first reveals shadowing. The second finds dynamic command construction that may be unsafe. The third shows the process tree, which helps identify unexpected children of administrative processes. Audit rules on `execve`, available through the audit framework, can record every program execution on a host. [[Audit-Framework]] and [[Privilege-Escalation-Misconfigurations]] cover these monitoring approaches.

Remediation for command-injection risks is to quote all variable references, avoid `eval`, pass arguments as separate array elements, and validate untrusted input against an allowlist. Remediation for PATH issues is to use absolute paths and secure PATH settings. Where high assurance is needed, mandatory access control can restrict which programs a process is permitted to execute.

## Advanced: the execve system call and process image

`execve` takes three arguments: the path to the executable, an array of argument strings, and an array of environment strings. On success it does not return, because the calling program's memory image is replaced. The kernel reads the executable's format, maps its code and data into the process, sets up the stack with arguments and environment, and transfers control to its entry point. For scripts beginning with `#!`, the kernel instead starts the named interpreter and passes the script path as an argument.

A consequence is that the process ID and many attributes survive the exec. The parent process relationship is unchanged, file descriptors marked as close-on-exec are closed while others are inherited, and the current working directory remains the same. Signal dispositions are mostly reset, while ignored signals remain ignored. These details matter when a daemon launches a child and expects certain file descriptors or signal behaviour.

The shell uses `fork` for most commands, but some shells optimise the last command in a script by using `exec` instead, because a separate child would add no value. This is an implementation detail that can be observed with process tracing. Similarly, a pipeline's elements are all created before any of them runs, which is why all stages see the same initial environment.

Another advanced topic is copy-on-write. After a fork, parent and child initially share the same memory pages, which the kernel marks as copy-on-write. When either writes to a page, a private copy is made. This makes fork cheap even for large processes, which is why the shell can fork without significant cost. [[Processes]] in this domain covers the wider process model.

## Common mistakes and misconceptions

Thinking `cd` is an external program is wrong; it must be a builtin to affect the shell.

Expecting a variable changed inside a pipeline to persist is wrong because each pipeline element runs in a child process.

Confusing `source` with executing a script leads to unexpected changes in the current shell.

Assuming PATH is consulted for names containing a slash is wrong; a slash makes the name a direct path.

Believing `exec` returns to the shell is wrong; it replaces the current process permanently.

## Builtins, keywords, and the parse stage

Before expansion, Bash parses the line into tokens and recognises reserved words such as `if`, `for`, `while`, `case`, `function`, `time`, and `!`. These are keywords, not commands, and they cannot be shadowed by aliases or functions in the same way. Understanding this distinction explains why `type if` reports that `if` is a shell keyword.

```bash
type if
type for
type time
```

Illustrative output:

```text
if is a shell keyword
for is a shell keyword
time is a shell keyword
```

Keywords are handled during parsing, while aliases are expanded when a line is read and functions and builtins are resolved when a command executes. The practical consequence is that the shell's grammar recognises control structures before any command lookup occurs. [[Shell-Expansion]] describes the expansion stages that follow parsing.

## The environment passed to execve

When the child calls `execve`, it supplies an argument array and an environment array. The argument array begins with the program name as invoked, followed by its arguments. The environment array contains exported variables, including temporary assignments placed before the command. This is why a program can see both its arguments and its environment, and why a temporary assignment such as `LANG=C command` is visible to the command but not to the shell. [[Environment-Variables-Linux]] explains the inheritance rules.

The `env` command can make this visible:

```bash
env | sort | head
```

Illustrative output:

```text
HOME=/home/alice
LANG=en_US.UTF-8
PATH=/usr/local/bin:/usr/bin:/bin
PWD=/home/alice
SHELL=/bin/bash
```

Each line is one environment string. A program launched from this shell receives these values, which is why changing them changes program behaviour. [[PATH]] explains why the order of PATH entries matters.

## Process waiting and status propagation

After forking a child, the shell normally calls `wait` to collect its status. Until the child finishes, an interactive shell does not display a new prompt; a script does not proceed to the next command. This is the behaviour observed when running a foreground command. For background commands, the shell records the child and returns immediately, which is the subject of [[Background-Processes]].

The `wait` builtin can be used explicitly in scripts:

```bash
sleep 2 &
pid=$!
echo "waiting for $pid"
wait "$pid"
echo "status: $?"
```

Illustrative output:

```text
waiting for 1261
status: 0
```

This is the script-friendly way to manage concurrent work. [[Job-Control]] describes the interactive equivalent. [[Exit-Codes]] explains how signal termination is reported through the status.

## Exec in practice

The `exec` builtin replaces the current shell with a command rather than forking a child:

```bash
exec /bin/echo "this replaces the shell"
echo "this line never runs"
```

Illustrative output:

```text
this replaces the shell
```

The second echo does not run because the shell process no longer exists. This behaviour is used in scripts that hand control to another program and in init scripts that want a service to become the main process. Used carelessly in an interactive shell, it closes the session. [[Background-Processes]] describes the related pattern of daemonisation.

A variant redirects the shell's own file descriptors:

```bash
exec > /tmp/script.log 2>&1
echo "all later output goes to the log"
```

This applies redirection to the shell itself and therefore to every subsequent command, which is useful in long-running scripts. [[Redirection]] explains how descriptor duplication works.

## Observing the whole sequence

For a complete view of execution, trace a script that uses a variable, a pipeline, and a redirection:

```bash
cat > /tmp/trace.sh <<'EOF'
#!/usr/bin/env bash
set -x
name="alice"
grep "$name" /etc/passwd | wc -l > /tmp/count.txt
EOF
bash /tmp/trace.sh
```

Illustrative trace:

```text
+ name=alice
+ grep alice /etc/passwd
+ wc -l
```

The trace shows the expanded command words but not the pipeline wiring or redirection, because those are set up by the shell before exec. Combining the trace with `strace`, which shows the system calls, gives a complete picture: the shell forks, duplicates descriptors, and execs each program. [[Pipes]] and [[Redirection]] describe those two steps in detail.
## Summary

Command execution is a pipeline of parsing, expansion, redirection setup, forking, and exec. Builtins run inside the shell and can change its state; external commands run in forked children that are replaced by the program through execve. This model explains variable scope in pipelines, the need for `cd` to be a builtin, and the behaviour of subshells and background jobs. Knowing it also helps diagnose PATH hijacking, command injection, and scripting errors.

## References

- [execve(2) — Linux manual page](https://man7.org/linux/man-pages/man2/execve.2.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [fork(2) — Linux manual page](https://man7.org/linux/man-pages/man2/fork.2.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [bash(1) — Linux manual page](https://man7.org/linux/man-pages/man1/bash.1.html) — Free Software Foundation, current. Accessed 2026-11-25.
- [strace(1) — Linux manual page](https://man7.org/linux/man-pages/man1/strace.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Advanced Programming in the UNIX Environment — process model reference](https://www.apuebook.com/) — W. Richard Stevens, current. Accessed 2026-11-25.
- [MITRE ATT&CK — Command and Scripting Interpreter, T1059](https://attack.mitre.org/techniques/T1059/) — MITRE, current. Accessed 2026-11-25.
