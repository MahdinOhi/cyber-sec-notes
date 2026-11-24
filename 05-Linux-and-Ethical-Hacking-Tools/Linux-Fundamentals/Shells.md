---
title: Shells on Linux
aliases:
  - Command Shell
  - Linux Shell
tags:
  - linux
  - shell
  - command-line
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Shells on Linux

> [!info]+ Key idea
>
> A shell is a program that reads commands and interprets them, acting as the interface between a user and the operating system. It is not the terminal, not the kernel, and not a single fixed program; it is replaceable, and Bash, Zsh, and fish are different implementations of the same general role.

## Introduction and purpose

When you type a command and press Enter, several programs cooperate. A terminal emulator displays text and sends keystrokes. The shell reads those keystrokes, interprets the command line, and starts the appropriate program. The kernel manages the process and its access to files and devices. Confusing these roles is one of the most common sources of misunderstanding for learners, so the first task is to separate them.

A shell is a command interpreter with a programming language built in. It supports variables, conditionals, loops, functions, and pipes, which makes it both an interactive interface and a scripting environment. The shell's main job is to take a line of text, break it into words, expand special constructs, and execute the resulting command. The detailed order in which it does this is the subject of [[Shell-Expansion]] and [[Command-Execution]].

Shells matter in cybersecurity because they are the environment in which nearly all administrative and offensive tooling runs. Shell history can contain evidence, shell scripts can be automated attacks or defences, and shell features such as pipes and redirection are used to build powerful one-liners. Understanding the shell as an interpreter rather than a mysterious black box makes both its power and its pitfalls clear.

This note is the overview for the shell notes that follow, including [[Bash]], [[Zsh]], [[Terminal-Emulators]], [[Environment-Variables-Linux]], [[Pipes]], [[Redirection]], and [[Shell-Scripts-Introduction]].

## A brief history of shells

The first Unix shell was the Thompson shell, written by Ken Thompson in the early 1970s. It was simple, supporting command execution and redirection but not variables or control flow. The Bourne shell, written by Stephen Bourne and released with Unix Version 7 in 1979, added variables, conditionals, loops, functions, and here documents. Its name survives in `/bin/sh` on many systems, though that path is now often a symbolic link to a newer implementation.

The C shell, created at Berkeley, introduced features familiar to C programmers such as aliases, job control, and history substitution. The Korn shell combined Bourne syntax with C shell conveniences and added features such as command editing. In the 1990s, the GNU Bourne Again Shell, or Bash, became the default on Linux because it was free, compatible with the Bourne shell, and rich in features. Bash remains the most widely used Linux shell today.

Zsh, created in the 1990s, took interactive usability further with advanced completion, themes, and globbing. Fish, created in the 2000s, prioritised a clean scripting language and out-of-the-box interactivity. Each shell reflects a different philosophy about what matters most: portability, scripting power, interactive convenience, or simplicity.

The POSIX standard defines a portable shell language, and `/bin/sh` is expected to implement it. Bash in POSIX mode, dash, and other implementations can serve as `sh` while offering fewer extensions. Scripts that need to run across systems should target POSIX syntax rather than Bash-specific features, which is why the shebang line matters; see [[Shell-Scripts-Introduction]].

## What a shell does

At its core, the shell performs a repeating cycle:

1. Read a line of input, either from a terminal, a script file, or a command string.
2. Parse the line into tokens, recognising operators such as pipes, redirections, and separators.
3. Perform expansions on the tokens, including parameter expansion, command substitution, arithmetic expansion, word splitting, and pathname expansion.
4. Remove quotes, which have served their purpose of controlling expansion.
5. Determine whether each command is a shell builtin or an external program.
6. Set up redirections and pipes by manipulating file descriptors.
7. Fork a new process and use exec to replace it with the command, unless it is a builtin that runs in the current shell.
8. Wait for the command to finish and record its exit status.

This sequence explains many otherwise puzzling behaviours. Why does `echo *.txt` sometimes print a literal asterisk? Because pathname expansion happens only if a matching file exists, depending on shell options. Why does `echo $HOME` in single quotes print the literal text? Because quoting suppresses parameter expansion. Why does a variable assignment before a command affect only that command? Because it is placed in the command's environment rather than the shell's. Each of these is covered in the expansion and quoting notes.

The shell also manages jobs and signals. It tracks background and foreground processes, handles the terminal's control keys, and forwards signals to process groups. This is the subject of [[Signals-Linux-Job]], [[Job-Control]], and [[Background-Processes]].

## Interactive and non-interactive shells

A shell can run interactively, reading from a terminal and presenting a prompt, or non-interactively, reading commands from a script or a string. The mode affects which startup files are read, whether job control is enabled, and whether features such as history and command editing are active.

An interactive login shell is started when you log in at a console or over SSH. It reads system profile files and then a user profile file. An interactive non-login shell is started by typing `bash` inside an existing session; it reads rc files instead. A non-interactive shell is started by a shebang script or by a command such as `bash -c 'echo hello'`; it generally reads no startup files unless special variables direct it to.

The practical consequence is that a command or environment setting may exist in one mode and not another. This is why a PATH adjustment in `.bashrc` may work in a terminal but not in a cron job. [[Login-Shells]] explains the startup-file sequence, and [[Environment-Variables-Linux]] explains how variables propagate.

## Practical: identifying and using shells

The following assumes Ubuntu 24.04 or Kali 2025.x. Output is illustrative.

List installed shells:

```bash
cat /etc/shells
```

Show your configured login shell and the shell actually running:

```bash
echo "$SHELL"
ps -p $$ -o comm=
```

The first reads an environment variable inherited at login, while the second asks the kernel which program is running in the current process. They can differ if you started another shell manually.

Show the shell's version:

```bash
bash --version
zsh --version
```

Start a different shell temporarily:

```bash
zsh
```

Type `exit` to return. To start a shell with a clean environment:

```bash
env -i bash --noprofile --norc
```

This is useful for testing whether a problem comes from your configuration or from the system defaults.

Run a single command without starting an interactive shell:

```bash
bash -c 'echo "hello from a subshell"'
```

Illustrative output:

```text
hello from a subshell
```

Check whether you are in an interactive shell:

```bash
case $- in *i*) echo interactive ;; *) echo non-interactive ;; esac
```

The `$-` special parameter contains the current shell option flags, and `i` indicates interactive. This is a common idiom in scripts that must behave differently in both modes.

## Comparing common shells

| Shell | Strengths | Typical use |
|---|---|---|
| sh | Portable POSIX scripting | System scripts, maximum compatibility |
| bash | Widely available, scripting power, completion | Default on most Linux servers |
| zsh | Advanced completion, globbing, themes | Interactive desktop use |
| fish | Clean syntax, good defaults out of the box | Users who value simplicity |
| csh/tcsh | C-like syntax, history features | Legacy environments |

Bash is the safest default choice for scripts because it is almost always installed and its behaviour is well documented. Zsh is attractive interactively but its scripting syntax differs in subtle ways. Fish has a deliberately non-POSIX scripting language, so fish scripts are not portable. When writing automation for a broad audience, target POSIX sh or Bash explicitly.

## Security analysis

Shells are a security-relevant component:

- Shell history records commands and may contain passwords or tokens typed as arguments. History files are user-owned and can be edited, so they are not trustworthy audit evidence.
- Startup files such as `.bashrc` and `.profile` are executed automatically. If an attacker can write them, they can establish persistence that runs whenever the user logs in.
- Aliases and functions can change the meaning of familiar commands, which is useful for convenience but dangerous if a malicious definition is inserted.
- Shell scripts with world-writable permissions can be modified to run arbitrary commands with the script owner's privileges, especially if invoked by a privileged process.
- Non-interactive shells used by services may have dangerous defaults, such as sourcing files from writable directories.

Detection commands:

```bash
ls -l ~/.bashrc ~/.profile ~/.bash_history
sudo find / -xdev -name '*.sh' -perm -0002 -print 2>/dev/null
grep -R 'alias\|export PATH' /etc/profile /etc/profile.d/ ~/.bashrc 2>/dev/null
```

Home configuration files should be owned by the user and not writable by others. World-writable scripts are a finding. Unexpected aliases or PATH additions in system-wide profile files may indicate tampering. Audit watches on these files provide real-time detection, and centralized logging prevents a compromised user from erasing local evidence. [[Privilege-Escalation-Misconfigurations]] discusses how shell configuration can be abused.

## Advanced: shell internals and optimisation

Understanding the shell as a process explains its performance characteristics. Every external command normally requires a `fork` followed by an `execve`, which is relatively expensive. Shell builtins such as `cd`, `export`, and `echo` avoid this cost because they run inside the shell process. The `type` command reveals whether a name is a builtin, an alias, a function, or an external file:

```bash
type cd
type ls
type echo
```

Illustrative output:

```text
cd is a shell builtin
ls is aliased to `ls --color=auto'
echo is a shell builtin
```

Scripts that invoke many external commands in loops are slow because each invocation creates a process. Replacing repeated calls with builtins or a single awk or Python process is a common optimisation. This matters in log-processing pipelines where millions of lines are handled.

Another advanced topic is shell options that change expansion behaviour. Bash provides `shopt` and `set` options such as `nullglob`, `globstar`, `extglob`, and `nocaseglob`. They alter how patterns expand, which can make scripts more robust or, if set unexpectedly, change behaviour in surprising ways. [[Glob-Patterns]] covers these options.

Shells also support subshells, created with parentheses, which fork a child shell. Variables changed in a subshell do not affect the parent, a property used extensively for isolated operations. Command substitution and pipes both create subshells in many cases, which explains why variable assignments inside a pipe do not persist. [[Command-Substitution]] and [[Pipes]] explore this.

## Common mistakes and misconceptions

Thinking the terminal is the shell is wrong. The terminal displays text; the shell interprets commands.

Assuming `/bin/sh` is always the Bourne shell is wrong; it is often a symlink to dash or bash in POSIX mode.

Putting environment variables only in `.bashrc` means they may be missing in login shells, cron jobs, and non-interactive scripts.

Assuming aliases work in scripts is wrong; non-interactive shells usually do not expand aliases.

Running a script with `sh script.sh` when it uses Bash-specific syntax causes errors; use `bash script.sh` or a correct shebang.

## Shells and the system startup path

The shell a user encounters is started at the end of a longer chain. The kernel starts init, init starts a login service or display manager, and that component authenticates the user and launches the shell configured in `/etc/passwd`. The same chain applies to SSH, where sshd performs authentication and then starts the shell. [[Login-Shells]] describes the startup files that the shell reads once launched, and [[Linux-Boot-Process]] covers the earlier stages.

This chain explains why a broken passwd entry, a missing shell binary, or a misconfigured PAM stack can all prevent login, even though each failure occurs at a different point. Diagnosing login problems means checking each link: does the account exist, does the shell path exist and is it executable, does the home directory exist, and does PAM permit the session? [[PAM]] explains the authentication and session phases.

## Shells as scripting languages and their limits

A shell is a programming language, but it is a small one optimised for launching programs. It has variables, conditionals, loops, and functions, but it lacks robust data structures in POSIX sh, has no native floating-point arithmetic, and handles binary data poorly. These limits shape its role: orchestration and text streams are excellent uses; numerical computation and structured parsing are not.

The distinction is visible in a simple task. Summing a column of numbers with a shell loop that calls an external command once per row is slow and error-prone. A single `awk` process does it correctly and quickly:

```bash
awk '{sum += $1} END {print sum}' numbers.txt
```

Illustrative output:

```text
42
```

[[Command-Execution]] explains the cost of repeated forks, and [[Pipes]] shows how tools are composed. Recognising when to stop using the shell and switch to awk or Python is a mark of practical experience. [[Shell-Scripts-Introduction]] returns to this boundary.

## Shell portability across systems

Shell scripts often move between machines with different default shells. A script with `#!/bin/sh` must use POSIX syntax, while one with `#!/usr/bin/env bash` may use Bash features. The two are not interchangeable. Common portability traps include `[[ ... ]]`, arrays, `function` keyword syntax, brace expansion, and `set -o pipefail`, none of which are POSIX.

Check a script with a strict POSIX shell where available:

```bash
dash -n script.sh
```

Illustrative output is silent if the syntax is valid. [[Bash]] and [[Zsh]] describe shell-specific features, and [[Shell-Scripts-Introduction]] discusses static analysis with ShellCheck. When in doubt, target POSIX sh and avoid extensions unless the environment is controlled.

## Shells and security policy

Because the shell is the interface through which users exercise their privileges, security policy often targets it. Restricting which shells are listed in `/etc/shells`, setting service accounts to nologin, auditing startup files, and monitoring shell history are all common controls. None of them is sufficient alone: a user with sudo can start a shell regardless of their configured login shell, and an attacker with code execution does not need an interactive shell at all. [[Access-Control-Linux]] explains the layered model, and [[Privilege-Escalation-Misconfigurations]] discusses how shell configuration can be abused for persistence.
## Summary

A shell is a replaceable command interpreter that parses, expands, and executes commands while managing processes, jobs, and the environment. Its history runs from the Thompson and Bourne shells to today's Bash and Zsh. Distinguishing interactive and non-interactive modes, understanding startup files, and recognising that builtins and external commands behave differently provide the foundation for the detailed shell notes that follow.

## References

- [bash(1) — Linux manual page](https://man7.org/linux/man-pages/man1/bash.1.html) — Free Software Foundation, current. Accessed 2026-11-25.
- [sh(1) — POSIX shell command language](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/sh.html) — The Open Group, current. Accessed 2026-11-25.
- [zsh documentation](https://zsh.sourceforge.io/Doc/) — Zsh project, current. Accessed 2026-11-25.
- [fish documentation](https://fishshell.com/docs/current/) — Fish project, current. Accessed 2026-11-25.
- [The Linux Documentation Project — Advanced Bash-Scripting Guide](https://tldp.org/LDP/abs/html/) — TLDP, current. Accessed 2026-11-25.
- [GNU Bash manual](https://www.gnu.org/software/bash/manual/) — Free Software Foundation, current. Accessed 2026-11-25.
