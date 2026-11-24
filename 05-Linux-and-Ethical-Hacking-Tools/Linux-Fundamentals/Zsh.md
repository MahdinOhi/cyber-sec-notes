---
title: Zsh (Z Shell)
aliases:
  - Z Shell
  - zsh
tags:
  - linux
  - shell
  - zsh
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Zsh (Z Shell)

> [!info]+ Key idea
>
> Zsh is an interactive shell that extends the Bourne shell tradition with powerful completion, globbing, spelling correction, and theme support. It is highly configurable, which makes it pleasant for daily use but means scripts written for it may not run under Bash or POSIX sh.

## Introduction and purpose

Zsh was created by Paul Falstad in 1990 and has since become one of the most popular interactive shells on Unix-like systems. Its design goal was to combine the best features of earlier shells while adding conveniences for interactive work. It supports Bash-like syntax for many common constructs, but it also has its own extensions, especially in pattern matching, completion, and configuration.

Zsh gained wide attention when it became the default shell on macOS, and it remains popular among Linux users who value its completion system and prompt themes. Frameworks such as Oh My Zsh, Prezto, and Zim provide large collections of plugins and themes, although they also add complexity and startup overhead.

Understanding Zsh matters because you may encounter it on other people's machines, on macOS, or in security tooling that assumes a particular shell. It also provides a useful contrast with [[Bash]]: the same conceptual shell role implemented with different priorities. The shared foundations are in [[Shells]], [[Shell-Expansion]], and [[Glob-Patterns]].

## Startup files

Zsh reads several files in a defined order. The most important are:

- `/etc/zsh/zshenv` and `~/.zshenv`, read for every invocation, including scripts. Because these are always sourced, they should contain only environment settings and no output or interactive commands.
- `/etc/zsh/zprofile` and `~/.zprofile`, read for login shells.
- `/etc/zsh/zshrc` and `~/.zshrc`, read for interactive shells. This is where prompts, aliases, completion setup, and plugins usually go.
- `/etc/zsh/zlogin` and `~/.zlogin`, read at the end of login shell startup.
- `~/.zlogout`, read when a login shell exits.

File locations can differ between distributions; some use `/etc/zshrc` directly rather than `/etc/zsh/zshrc`. Check the `ZDOTDIR` variable, which changes where Zsh looks for user files, and consult the `zsh` manual page on your system.

The practical rule mirrors Bash: environment variables go in profile or zshenv files, while interactive settings go in zshrc. Because zshenv is read even by non-interactive scripts, putting commands that print output there will corrupt scripts that expect clean output, which is a common mistake.

## Interactive features

Zsh is best known for its completion system. The `compinit` function loads programmable completion, and completion definitions are stored in files under the fpath directories. Unlike Bash's simpler completion, Zsh's system can be configured in detail, including case-insensitive matching, partial-word matching, and descriptions. A typical `~/.zshrc` begins with:

```bash
autoload -Uz compinit
compinit
```

Zsh also supports spelling correction with `setopt CORRECT`, which suggests corrections for mistyped commands. Many users disable this because it can be intrusive, but it illustrates the shell's focus on interactivity.

Its prompt system uses prompt expansion sequences and supports right-hand prompts via `RPS1`. Themes are usually provided by frameworks and can display information such as the current Git branch, which is popular among developers. Frameworks such as Oh My Zsh provide many themes and plugins, but they execute a considerable amount of code at startup. Measuring startup time with `time zsh -i -c exit` before and after installing a framework is a sensible check.

Zsh has powerful globbing, including recursive globbing with `**` and extended glob patterns enabled by `setopt EXTENDED_GLOB`. It also supports named directories and a sophisticated history mechanism. These features are attractive interactively but mean that a script relying on them will fail under Bash. [[Glob-Patterns]] compares the two shells' approaches.

## Practical: installing and using Zsh

The following assumes Ubuntu 24.04 or Kali 2025.x. Output is illustrative.

Install Zsh:

```bash
sudo apt update
sudo apt install zsh
```

Check the version:

```bash
zsh --version
```

Start Zsh temporarily:

```bash
zsh
```

Change your login shell:

```bash
chsh -s $(which zsh)
```

The change applies at the next login. Verify with `echo $SHELL`.

Run a command with Zsh without starting an interactive shell:

```bash
zsh -c 'echo "hello from zsh"'
```

Illustrative output:

```text
hello from zsh
```

Test a zshrc change in a fresh interactive shell:

```bash
zsh -i
```

List options:

```bash
setopt
```

Zsh uses `setopt` and `unsetopt` rather than Bash's `set` and `shopt` for many options. For example:

```bash
setopt EXTENDED_GLOB
setopt NULL_GLOB
```

These change globbing behaviour, as described in [[Glob-Patterns]].

> [!warning]+ Authorized use only
>
> Install and configure shells only on a local lab VM or an authorized system. Review any framework or plugin before running its installer, since such installers download and execute code. Use dummy accounts for practice.

## Differences from Bash that matter

Zsh is not a drop-in replacement for Bash in scripts. Key differences include:

- Array indexing starts at 1 in Zsh, not 0. This single difference breaks many Bash scripts.
- Word splitting behaves differently by default. Zsh does not split unquoted parameter expansions into words the way Bash does, which is usually safer but changes behaviour.
- Globbing includes recursive `**` without the `globstar` option required in Bash.
- Zsh has its own option names and uses `setopt` rather than `shopt`.
- Some Bash-specific constructs are unsupported, and some Zsh constructs are unavailable in Bash.

Because of these differences, a script with `#!/bin/zsh` should be tested under Zsh, and a script intended for portability should target POSIX sh. Using `emulate sh` inside Zsh can make parts of a script behave more like a POSIX shell, but relying on this is a source of subtle bugs.

The `zsh` manual page has a section listing differences from Bash, which is the authoritative reference when porting. For scripts that must work everywhere, prefer POSIX syntax and avoid shell-specific features entirely. [[Shell-Scripts-Introduction]] discusses portability.

## Security analysis

Zsh's security considerations parallel those of Bash, with a few additions:

- Startup files execute automatically, so writing to a user's `.zshrc` or to system-wide files in `/etc/zsh/` provides persistence.
- Frameworks and plugins run third-party code at every shell start. An compromised plugin repository or a malicious theme can execute arbitrary commands with the user's privileges.
- The `ZDOTDIR` variable changes which configuration directory is read, so an attacker who can control a user's environment may redirect shell startup to a different location.
- History files may contain secrets, and Zsh's extended history format stores timestamps and durations, which can be useful in an investigation but also sensitive.
- Shell options that alter globbing or splitting can change how scripts interpret untrusted input.

Detection commands:

```bash
ls -l ~/.zshrc ~/.zshenv ~/.zsh_history
grep -R 'source\|autoload' ~/.zshrc /etc/zsh* 2>/dev/null
env | grep -E '^(ZDOTDIR|ENV|LD_PRELOAD)='
```

Review sourced files and plugins, and verify ownership and permissions. Unexpected `ZDOTDIR` or `LD_PRELOAD` values deserve investigation. As with Bash, audit watches on startup files give real-time detection, and centralized logging prevents evidence loss. [[Privilege-Escalation-Misconfigurations]] places these findings in context.

## Advanced: programmable completion and zsh modules

Zsh's completion system is built from functions stored in directories listed by the `fpath` array. The `compinit` function scans those directories and defines completions for hundreds of commands. Users can add custom completions by placing a file named `_commandname` in a directory on `fpath` and re-running `compinit`. This is useful for internal tools and is a small but genuine programming task.

Zsh also ships loadable modules that can be added with `zmodload`. Modules provide features such as `zsh/parameter`, which exposes shell internals through special parameters, and `zsh/complist`, which enhances completion list navigation. Loading a module changes the shell's capabilities at runtime, which is why the set of loaded modules can matter when debugging behaviour.

The `zsh -f` option starts Zsh without reading any startup files, which is the equivalent of Bash's `--noprofile --norc`. It is the correct way to test whether a problem comes from configuration. Similarly, `zsh -x` traces execution, which helps diagnose startup scripts. Because frameworks load many files, tracing a framework-enabled startup can produce a large amount of output, so narrow the test to a minimal configuration first.

Zsh's line editor, ZLE, allows custom widgets bound to keystrokes. This is powerful for interactive workflows but is another location where code executes automatically, reinforcing the need to review configuration before running someone else's dotfiles.

## Common mistakes and misconceptions

Assuming Zsh is a drop-in replacement for Bash in scripts is wrong, especially because of array indexing differences.

Putting output commands in `.zshenv` breaks non-interactive scripts because that file is always sourced.

Assuming `**` globbing requires an option as in Bash; Zsh supports it natively.

Installing a large framework without reviewing it adds startup cost and executes third-party code.

Expecting Bash's word-splitting behaviour in Zsh leads to scripting errors; the default differs.

## Zsh in practice and configuration patterns

A well-formed Zsh configuration separates concerns. Environment variables belong in `.zshenv` or `.zprofile` so they apply to scripts and login shells alike, while interactive settings belong in `.zshrc`. Because `.zshenv` is read by every Zsh invocation, even non-interactive ones, it must never print output. A script that captures command output will be corrupted if a stray line appears there. This is the single most common configuration error in Zsh setups.

A minimal and safe `.zshrc` for a lab user looks like this:

```bash
autoload -Uz compinit
compinit

setopt EXTENDED_GLOB
setopt HIST_IGNORE_DUPS
HISTSIZE=5000
SAVEHIST=5000
HISTFILE=~/.zsh_history

PROMPT='%n@%m %~ %# '
```

Each line has a purpose. `compinit` loads programmable completion. `EXTENDED_GLOB` enables patterns such as `**` and `!(pattern)`. The history options avoid duplicate consecutive commands and set the history file and size. `PROMPT` uses Zsh prompt escapes: `%n` is the user, `%m` the hostname, `%~` the current directory with home abbreviated, and `%#` a prompt character. This configuration contains no third-party code, which makes it a good baseline before experimenting with frameworks.

Frameworks such as Oh My Zsh offer hundreds of plugins and themes, but each plugin adds files that are sourced at startup. A heavily customised setup can take a second or more to start, which is annoying when opening many terminals. Measure with `time zsh -i -c exit` and remove plugins that are not used. More importantly, remember that every plugin is third-party code running with your privileges; review what you install and prefer the distribution's packages over arbitrary scripts fetched from the network.

## Comparing Zsh and Bash behaviour with a test

The differences between Zsh and Bash are best understood by running the same commands in both. A simple test uses word splitting:

```bash
values="one two"
for v in $values; do echo "[$v]"; done
```

In Bash this prints two lines, because unquoted parameter expansion is split on whitespace. In Zsh it prints one line, because Zsh does not split unquoted parameter expansions by default. This is not a bug; it is a deliberate design choice that makes many common operations safer. However, it means a Bash script copied into Zsh can behave differently.

Arrays provide another clear difference. In Bash, `arr=(a b c)` and `${arr[0]}` is `a`. In Zsh, `${arr[1]}` is `a`, because indexing starts at one. A Bash script that iterates an array by index will silently skip or misaddress elements in Zsh. These two differences alone are enough to justify the rule that scripts should declare their interpreter explicitly and be tested under it.

A third difference is globbing. In Bash, recursive `**` requires `shopt -s globstar`; in Zsh it works by default. A script that relies on `**` without setting the option will fail under Bash. Conversely, a Bash script that depends on word splitting will behave differently under Zsh. When writing for portability, use POSIX sh syntax, quote deliberately, and avoid shell-specific constructs entirely.

## Troubleshooting Zsh startup

If Zsh behaves strangely, start it with `zsh -f`, which skips all startup files. If the problem disappears, the cause is in configuration. Bisect by commenting out sections of `.zshrc` until the culprit is found. Common offenders are plugins that redefine commands, completion systems that shadow builtins, and prompt themes that run external programs on every prompt.

If completion does not work, confirm that `compinit` is called and that `fpath` contains directories with completion definitions. Inspect with:

```bash
print -l $fpath | head
```

If the shell reports that completion is insecure, Zsh is warning that some completion directories have unsafe permissions. Fix ownership and permissions rather than ignoring the warning; it protects against a user placing a malicious completion function in a directory that others trust. The `compaudit` function identifies the offending directories.

If history is not saved, check that `HISTFILE` points to a writable path and that `SAVEHIST` and `HISTSIZE` are set. A history file owned by another user or with wrong permissions will be silently ignored. Because history can contain sensitive commands, set its permissions to 600 and review it periodically.

## Zsh in security work

Zsh appears on macOS by default, on many developer workstations, and occasionally on compromised hosts where an attacker has changed a user's login shell. Recognising a Zsh prompt and knowing where its configuration lives helps when responding to an incident. Check the seventh field of a user's passwd entry with `getent passwd username` to see the configured shell, as described in [[Login-Shells]].

An attacker who can write a user's `.zshrc` can execute code at every login, which is a persistence technique. Because Zsh sources `.zshenv` even for non-interactive invocations, that file is an especially attractive target. Auditing startup files and using file-integrity monitoring on them is therefore part of host hardening. [[Privilege-Escalation-Misconfigurations]] discusses shell-based persistence in a wider context. The general startup-file model is explained in [[Shells]].
## Zsh and the modern macOS default

Zsh became the default login shell for macOS starting with Catalina, which means many users encounter it without choosing it. A Linux user who moves to a Mac will find that their Bash configuration is ignored and that interactive behaviour differs in small but noticeable ways. The startup files are different, as described above, and the completion system works differently.

The practical response is to keep shell configuration in a form that can be shared. Store environment variables in a file sourced by both `.profile` and `.zshrc`, and keep shell-specific interactive settings separate. This avoids duplicating settings and reduces the chance that a change in one shell leaves the other broken. [[Login-Shells]] explains the login and non-login distinction on both systems.

When a script must run on a Mac, remember that the system ships with an old Bash version in `/bin/bash` because of licensing. Scripts needing modern Bash features should require a newer installation and use `#!/usr/bin/env bash` with a controlled PATH, or simply target POSIX sh. [[PATH]] explains why resolution depends on PATH.

## Completion and security

Zsh's completion system is powerful because it can complete options, arguments, host names, and more. It is also code that runs in your shell. Completion functions are loaded from directories in `fpath`, and a malicious function placed in a directory that is searched can execute arbitrary commands when you press Tab. Zsh warns about insecure completion directories; that warning should be fixed by correcting permissions rather than suppressed.

```bash
print -l $fpath
```

Illustrative output lists directories such as `/usr/share/zsh/functions`. They should be owned by root and not writable by ordinary users. If you add a personal completion directory, keep it in your home and restrict it to your account. [[Privilege-Escalation-Misconfigurations]] discusses startup-file persistence, and [[Shells]] covers the general configuration model.

## Zsh patterns in daily work

Zsh's extended globbing is one of its most useful interactive features. A few examples:

```bash
ls *(.)
ls *(@)
setopt EXTENDED_GLOB
ls ^*.txt
```

Illustrative meanings: the first lists regular files, the second lists symbolic links, and the third lists everything not ending in `.txt`. These qualifiers replace what would require several `find` tests in Bash. They are convenient interactively but should not be used in portable scripts. [[Glob-Patterns]] compares Bash's approach.

Named directories are another Zsh convenience. With `hash -d lab=/srv/lab`, the path `~lab` refers to `/srv/lab`, which shortens long commands. The mapping is per shell and can be placed in `.zshrc`. Because it changes path resolution, an unexpected entry in a shared configuration could redirect a command to a different directory. Review named directories when auditing a user's environment.

## Summary of differences to remember

Three differences cause most portability problems: array indices start at one, unquoted parameter expansions are not split by default, and recursive globbing works without an option. A fourth is that option names and commands differ, with `setopt` and `unsetopt` replacing much of Bash's `set` and `shopt`. Keep these in mind when reading or writing scripts that may run under both shells, and test under the intended interpreter. [[Bash]] provides the comparison point.
## Summary

Zsh is a capable interactive shell whose strengths are completion, globbing, and configuration. It reads a larger set of startup files than Bash and uses different option commands, and its scripting behaviour differs in ways that break naive porting. For interactive work it is powerful; for portable scripts, POSIX sh or Bash remains safer. Auditing startup files and third-party plugins is the main security task.

## References

- [zsh(1) — Linux manual page](https://man7.org/linux/man-pages/man1/zsh.1.html) — Zsh project, current. Accessed 2026-11-25.
- [Zsh documentation](https://zsh.sourceforge.io/Doc/) — Zsh project, current. Accessed 2026-11-25.
- [Zsh FAQ](https://zsh.sourceforge.io/FAQ/) — Zsh project, current. Accessed 2026-11-25.
- [ArchWiki — Zsh](https://wiki.archlinux.org/title/Zsh) — Arch Linux community, current. Accessed 2026-11-25.
- [Oh My Zsh project](https://github.com/ohmyzsh/ohmyzsh) — Oh My Zsh contributors, current. Accessed 2026-11-25.
- [POSIX shell command language](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/sh.html) — The Open Group, current. Accessed 2026-11-25.
