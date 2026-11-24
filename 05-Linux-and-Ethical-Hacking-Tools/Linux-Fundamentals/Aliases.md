---
title: Shell Aliases
aliases:
  - Bash Aliases
  - Alias Command
tags:
  - linux
  - shell
  - bash
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Shell Aliases

> [!info]+ Key idea
>
> An alias is a shell shortcut that substitutes one string for another before a command line is parsed. Aliases are convenient for interactive work and are expanded only in the shell that defines them, which means they do not work in non-interactive scripts and can be shadowed by functions or external commands.

## Introduction and purpose

Aliases let a user define shorthand for commonly used commands. The classic example on Ubuntu is `ll`, which expands to `ls -alF`. Typing three characters instead of eight is a small convenience, but aliases become valuable when they encode complex options that are easy to forget, such as colour settings, human-readable sizes, or safety flags.

An alias is a shell-level feature, not an operating system feature. It is maintained by the shell in memory and is typically defined in an interactive startup file such as `~/.bashrc`. When the shell reads a command line, it checks whether the first word matches an alias and replaces it with the alias value before parsing continues. This timing is important and explains several otherwise confusing behaviours.

Aliases matter in security work because they can change the meaning of familiar commands. A malicious alias could cause `sudo` to run a different program, or `ls` to hide certain files. Because aliases are stored in user-owned startup files, they are a plausible persistence mechanism. [[Shells]], [[Bash]], [[Zsh]], [[Shell-Expansion]], and [[Privilege-Escalation-Misconfigurations]] are related notes.

## How alias expansion works

Alias expansion happens early in the shell's processing of a line, after reading but before parsing into commands. The key rules are:

- The shell checks only the first word of each simple command for an alias. Words in later positions are not checked.
- An alias ending with a trailing space causes the next word to be checked for alias expansion as well. This is a subtle feature used to chain aliases.
- Aliases are not recursive; an alias cannot expand to itself, which prevents infinite loops.
- Alias expansion can be disabled temporarily by quoting part of the word or by using the `command` builtin, which bypasses aliases and functions.
- Aliases are expanded when a line is read, not when it is executed. This matters for aliases used in loops or compound commands, where the definition must exist before the line is read.

Consider this definition:

```bash
alias ll='ls -alF'
```

Typing `ll /tmp` results in the shell executing `ls -alF /tmp`. The alias value is a string, and the arguments you type are appended. Quoting the alias value with single quotes prevents the shell from expanding variables at definition time, so they expand at use time instead.

To see the expansion without running it, Bash does not provide a direct flag, but you can observe the effect with a harmless alias:

```bash
alias echo='printf "expanded: "'
echo hello
```

Illustrative output:

```text
expanded: hello
```

This demonstrates that the alias replaced the command word before execution. Remove it afterwards with `unalias echo` to avoid confusion.

## Practical: defining and managing aliases

The following assumes Ubuntu 24.04 or Kali 2025.x. Output is illustrative.

List all aliases:

```bash
alias
```

Define an alias:

```bash
alias ll='ls -alF'
alias gs='git status'
alias ..='cd ..'
```

Remove an alias:

```bash
unalias ll
```

Remove all aliases:

```bash
unalias -a
```

Show one alias:

```bash
alias ll
```

Illustrative output:

```text
alias ll='ls -alF'
```

Make aliases persistent by placing definitions in `~/.bashrc` for Bash or `~/.zshrc` for Zsh. Remember that these files are read only by interactive shells, which is why aliases are unavailable in scripts. After editing, reload with:

```bash
source ~/.bashrc
```

Useful safety-oriented aliases include:

```bash
alias rm='rm -i'
alias cp='cp -i'
alias mv='mv -i'
```

These add interactive confirmation before destructive operations. They are popular but create a dependency: a command that prompts interactively may hang in automation, and a user who relies on the prompt may be unprotected when running under sudo or in a script where the alias is absent. For this reason, many experienced administrators avoid safety aliases and instead build careful habits. If you use them, never assume they will be present in every context.

> [!warning]+ Authorized use only
>
> Practise alias definitions only on a local lab VM or an authorized system. Do not define aliases that silently change the behaviour of security tools on a shared system, and review any aliases inherited from someone else's configuration.

## Aliases versus functions versus scripts

Aliases are the simplest of three mechanisms that customise commands.

An alias is pure text substitution. It cannot take arguments in a structured way, cannot use conditionals, and is expanded only in interactive shells.

A shell function is a block of shell code with a name. It can take positional parameters, use control flow, and work in scripts. Functions take precedence over aliases of the same name when invoked in a way that allows functions. For example:

```bash
ll() {
    ls -alF "$@"
}
```

This function behaves similarly to the alias but is more capable and survives in non-interactive shells if defined there. Functions are the recommended choice for anything beyond a simple substitution.

A script is a separate executable file. It runs in its own process and cannot change the parent shell's state unless sourced. Scripts are the right choice for reusable tools, especially those used by other users or by automation.

The precedence order in Bash is: aliases, then shell functions, then builtins, then external commands in PATH. The `type` command reveals what a name resolves to:

```bash
type ll
```

Illustrative output:

```text
ll is aliased to `ls -alF'
```

Using `command ls` bypasses aliases and functions and runs the builtin or external command directly. Using `\ls` with a backslash also bypasses an alias because the first word no longer matches exactly. These techniques are useful when an alias interferes with a task.

## Security analysis

Aliases are security-relevant because they change command semantics silently:

- A malicious alias for `sudo`, `su`, `ssh`, or `passwd` can capture credentials by running a lookalike program.
- An alias for `ls` can hide files by adding options or filtering output, concealing an attacker's artifacts.
- An alias defined in a system-wide bashrc affects every user, making it a powerful and dangerous persistence location.
- Aliases in a privileged user's configuration may be invoked by sudo if an interactive shell is started, so they can affect administrative actions.
- Relying on safety aliases such as `rm -i` creates a false sense of protection in scripts and other contexts where the alias is absent.

Detection commands:

```bash
alias
grep -R '^alias' /etc/bash.bashrc /etc/profile /etc/profile.d/ ~/.bashrc ~/.bash_profile 2>/dev/null
ls -l ~/.bashrc /etc/bash.bashrc /etc/profile.d/
```

Review each alias and compare with a known baseline. Startup files should be owned by root or the user and not writable by others. Audit watches on these files give real-time detection of tampering. [[Privilege-Escalation-Misconfigurations]] discusses how shell configuration is used for persistence, and [[Shells]] covers the broader startup-file model.

Remediation for an unexpected alias is to remove the definition and investigate how it was added. If it was in a system-wide file, check package integrity and other accounts. If credentials may have been captured through a lookalike prompt, rotate them immediately.

## Advanced: alias quirks and portability

A subtle behaviour is that aliases are expanded when a line is read, not when each command in it runs. Consider:

```bash
alias say='echo first'
say; alias say='echo second'; say
```

Both invocations on that line expand to `echo first`, because the whole line was read before the alias changed. This surprises people testing alias changes interactively. The practical implication is that defining and immediately using an alias within a single compound command may not work as expected; use a separate line or a function.

Trailing-space aliases are another quirk. Defining `alias warn='echo Warning: '` with a trailing space causes the following word to be checked for alias expansion. This can be used to build chains such as an alias that prepares arguments for another alias, but it is rarely needed and can produce confusing results.

Aliases are not portable across shells. Zsh supports aliases with similar syntax, but the startup files differ, as described in [[Zsh]]. Fish uses a different mechanism entirely. Scripts that must work across shells should avoid aliases and use functions or external commands.

Another advanced point is that aliases do not work in non-interactive shells even if they are defined in a file that the shell sources. Bash explicitly disables alias expansion in non-interactive mode unless the `expand_aliases` shopt option is set. Setting it is possible but unusual and generally a sign that a function would be more appropriate.

## Common mistakes and misconceptions

Expecting aliases to work in scripts is wrong; use functions or scripts instead.

Using `sh script.sh` when the script relies on aliases defined in `.bashrc` fails for two reasons: the wrong shell and the wrong mode.

Assuming safety aliases like `rm -i` protect you everywhere is wrong; sudo, scripts, and other shells bypass them.

Defining an alias with spaces around the equals sign causes an error; the syntax is `name='value'` with no spaces.

Forgetting to quote the alias value can cause premature expansion of variables and wildcards at definition time.

## Aliases in system-wide configuration

Aliases can be defined for all users through files such as `/etc/bash.bashrc` or files in `/etc/profile.d/`. This is a legitimate way to provide consistent shortcuts, but it is also a powerful place for an attacker to establish persistence, because every interactive shell will read it. For that reason, system-wide alias files should be owned by root, not writable by others, and included in file-integrity monitoring.

Inspect them with:

```bash
grep -R '^alias' /etc/profile /etc/profile.d/ /etc/bash.bashrc 2>/dev/null
ls -l /etc/bash.bashrc /etc/profile.d/
```

Illustrative output might show aliases such as `ll='ls -alF'` and `grep='grep --color=auto'`, which are normal on many distributions. Anything involving `sudo`, `ssh`, `curl`, or a path to an unusual binary deserves investigation. [[Privilege-Escalation-Misconfigurations]] discusses configuration-based persistence in more detail.

Root's own aliases matter too. An administrator who uses `sudo -i` gets root's interactive shell, which reads root's startup files. If an alias there changes the meaning of a command, administrative actions may not do what the operator expects. Reviewing root's configuration is therefore part of a host audit.

## Aliases and command precedence in practice

The precedence order of aliases, functions, builtins, and external commands can be observed directly. Define several versions of the same name in a lab:

```bash
alias hello='echo alias version'
hello() { echo "function version"; }
hello
command hello 2>/dev/null || echo "no external hello"
```

Illustrative output:

```text
alias version
no external hello
```

The alias wins. Remove it and the function runs:

```bash
unalias hello
hello
```

Illustrative output:

```text
function version
```

This hierarchy explains why an alias can override a carefully chosen external command and why a function is a better choice when you need logic. The `type` builtin reports the current resolution, as described in [[Command-Execution]].

## Portability and alias limitations

Aliases are not part of the POSIX shell command language in a portable form for scripts. Both Bash and Zsh support them interactively, but non-interactive shells disable alias expansion unless an option is set. A script that depends on aliases will therefore fail in cron, in systemd units, and in pipelines that start a new shell.

The practical rule is simple: use aliases only in interactive configuration, and use functions or scripts for everything else. This also makes behaviour easier to audit, because functions and scripts are visible as separate definitions rather than being buried in startup files. [[Zsh]] documents the corresponding Zsh behaviour, and [[Shell-Scripts-Introduction]] presents the scripting alternatives.

Another limitation is that aliases are expanded when a line is read. A compound command that defines and then immediately uses an alias may not behave as expected, because the whole line was parsed before the definition took effect. This is a classic source of confusion when testing aliases interactively and is another reason to prefer functions for anything dynamic.

## Practical alias sets for lab work

For a lab VM, a small set of aliases can reduce repetitive typing:

```bash
alias ll='ls -alF'
alias lh='ls -lh'
alias ports='ss -tulpn'
alias myip='ip -br addr'
alias h='history'
```

These are convenience features only. Avoid aliases that hide dangerous defaults, because they can produce false confidence. In particular, an alias that adds `-i` to `rm` or `cp` does not protect you when the command is run through `sudo`, from a script, or under a different account. Build careful habits instead of relying on interactive safeguards. [[PATH]] and [[Redirection]] explain other contexts where interactive assumptions break down.
## Aliases and interactive safety in practice

A frequent use of aliases is to add default options to commands that are dangerous when used carelessly. The classic examples add `-i` to `rm`, `cp`, and `mv`. They are helpful interactively, but they create a false sense of safety. An alias is not present in scripts, under sudo, in a different account, or in a different shell. A command that prompts interactively can also hang a background job.

A better approach for important work is to use explicit commands and to verify targets before acting. For example, list what a wildcard matches before removing:

```bash
printf '%s\n' *.log
rm -- *.log
```

Illustrative output shows the matched files before deletion. [[Glob-Patterns]] explains why verifying patterns matters, and [[PATH]] explains why the `--` separator protects against filenames beginning with a hyphen. If you do use safety aliases, treat them as a convenience for interactive typing only, not as a control.

## Aliases and functions in security tooling

Security professionals often define aliases for frequently used commands with long option sets. For example, an analyst might define an alias for a scan profile or a log query. This is convenient, but an alias stored in a personal startup file is not visible to colleagues and will not appear in a script, which makes work hard to reproduce. For anything that matters, prefer a documented function or a small script under version control.

Functions are also more testable because they accept arguments and can be called from scripts. Compare:

```bash
alias ports='ss -tulpn'
ports() { ss -tulpn "$@"; }
```

The function can accept a filter argument, such as `ports | grep 22`, and can be sourced by a script if needed. It is also visible in `type` output and easier to audit. [[Shell-Scripts-Introduction]] covers functions.

## Reviewing aliases during an incident

Because aliases execute automatically at shell start, they are a plausible persistence mechanism. When investigating a compromised account, review the user's startup files and the system-wide ones, and compare them with a known baseline. Look for aliases that shadow security tools, change the behaviour of `sudo`, or invoke an unusual path. [[Privilege-Escalation-Misconfigurations]] and [[Login-Shells]] cover the wider investigation.

```bash
grep -R '^alias' /etc/bash.bashrc /etc/profile.d/ ~/.bashrc 2>/dev/null
alias
```

The first reads configuration, and the second shows the aliases active in the current shell. Remember that an alias in a configuration file may not be active until a new shell starts, so check both. If credentials may have been captured by a lookalike prompt, rotate them immediately. [[SSH-Authentication-Linux]] explains key-based alternatives that are less exposed to this class of attack.
## Summary

An alias is an early text substitution that shortens interactive commands. It applies only to the first word of a command, only in the shell that defines it, and only in interactive contexts. Functions are more capable and portable within scripts. Because aliases can silently change command behaviour and live in startup files, reviewing them is part of both troubleshooting and security auditing.

## References

- [bash(1) — Linux manual page](https://man7.org/linux/man-pages/man1/bash.1.html) — Free Software Foundation, current. Accessed 2026-11-25.
- [GNU Bash manual — Aliases](https://www.gnu.org/software/bash/manual/html_node/Aliases.html) — Free Software Foundation, current. Accessed 2026-11-25.
- [zsh(1) — Linux manual page](https://man7.org/linux/man-pages/man1/zsh.1.html) — Zsh project, current. Accessed 2026-11-25.
- [Bash Hackers Wiki — Aliases and functions](https://wiki.bash-hackers.org/syntax/alias) — Bash community, current. Accessed 2026-11-25.
- [POSIX shell command language](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/sh.html) — The Open Group, current. Accessed 2026-11-25.
- [MITRE ATT&CK — Persistence via startup files](https://attack.mitre.org/tactics/TA0003/) — MITRE, current. Accessed 2026-11-25.
