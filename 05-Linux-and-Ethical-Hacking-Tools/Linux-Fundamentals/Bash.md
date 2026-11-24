---
title: Bash (GNU Bourne Again Shell)
aliases:
  - GNU Bash
  - Bourne Again Shell
tags:
  - linux
  - shell
  - bash
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Bash (GNU Bourne Again Shell)

> [!info]+ Key idea
>
> Bash is the default shell on most Linux distributions and the most widely used command interpreter and scripting language on the platform. It combines POSIX compatibility with powerful interactive features such as history, tab completion, and job control, plus scripting constructs that make automation practical.

## Introduction and purpose

Bash, the GNU Bourne Again Shell, was released in 1989 as a free replacement for the Bourne shell. Its name is a pun on "born again". It was designed to be compatible with the Bourne shell while adding features from the C shell and Korn shell, such as command history, job control, aliases, and arrays. Because it is free software and highly capable, it became the default on Linux and remains the most commonly encountered shell in servers, labs, and security work.

Bash serves two roles. Interactively, it is the environment in which administrators type commands, navigate the filesystem, and manage processes. As a scripting language, it automates repetitive tasks, glues tools together, and implements control logic. Both roles rely on the same parsing and expansion engine described in [[Shells]] and [[Shell-Expansion]], but they differ in which startup files are read and which features are active.

Bash is central to the shell notes in this domain: [[Aliases]], [[Pipes]], [[Redirection]], [[Command-Substitution]], [[Exit-Codes]], [[Job-Control]], [[Glob-Patterns]], [[Quoting-and-Escaping]], and [[Shell-Scripts-Introduction]] all describe its behaviour. It differs from [[Zsh]] in important ways that matter when moving between systems.

## Startup files and shell modes

Bash reads different files depending on how it is started, and this explains many configuration surprises.

An interactive login shell, such as one started by a console login or SSH, reads `/etc/profile` and then the first available of `~/.bash_profile`, `~/.bash_login`, or `~/.profile`. Most distributions ship a `~/.profile` that sources `~/.bashrc`, so editing `.bashrc` usually affects login sessions too.

An interactive non-login shell, started by typing `bash` in an existing terminal, reads `/etc/bash.bashrc` where present and then `~/.bashrc`. It does not read the profile files. A non-interactive shell, started by a shebang script or `bash -c`, reads none of these by default. If the variable `BASH_ENV` is set, a non-interactive shell sources the file it names.

This matters because environment variables belong in profile files or `/etc/environment`, while aliases and interactive settings belong in `.bashrc`. Putting a PATH change only in `.bashrc` means cron jobs and scripts will not see it. [[Login-Shells]] covers the broader login process.

To inspect which files your shell actually reads, add a temporary `echo` line to each and start different shell types in a lab. This empirical approach is more reliable than assuming a distribution's defaults.

## Key interactive features

Bash provides several features that make interactive work efficient.

Command history records commands in memory and writes them to `~/.bash_history` when the shell exits. Navigate with the Up and Down arrows, search with Ctrl-R, and recall with `!!` for the previous command or `!n` for a numbered entry. History expansion happens before other expansions, so `!$` refers to the last argument of the previous command. Because history files are user-owned and editable, they are not trustworthy evidence, as noted in [[Shells]].

Tab completion uses the `readline` library to complete command names, file paths, and, with programmable completion, options and arguments. Completion scripts live in `/usr/share/bash-completion/completions/` and are loaded by `/etc/bash_completion`. This is a convenience feature, not a security control, but it reduces typos that could be destructive.

Command editing uses readline key bindings, typically Emacs-style by default. Users can switch to Vi-style with `set -o vi`. Key bindings are configured in `~/.inputrc`.

Job control lets a user manage foreground and background processes with `&`, `jobs`, `fg`, `bg`, and Ctrl-Z. Bash assigns each pipeline a process group and the terminal gives foreground jobs control of the terminal device. This is described in [[Job-Control]].

Aliases substitute one command for another after parsing, which is useful for shorthand such as `ll` for `ls -alF`. Aliases are covered in [[Aliases]], including their limitations in scripts.

## Scripting fundamentals

A Bash script begins with a shebang line naming the interpreter:

```bash
#!/usr/bin/env bash
```

Using `env` rather than a hard-coded path makes the script portable across systems where bash may be in `/bin` or `/usr/bin`. The script must be made executable:

```bash
chmod +x script.sh
```

Then it can be run as `./script.sh`. Alternatively `bash script.sh` runs it without requiring the executable bit, but then the shebang is ignored.

Variables are assigned without spaces:

```bash
name="alice"
echo "Hello, $name"
```

Spaces around the equals sign turn the line into a command invocation, which is a common beginner error. Variable expansion is covered in [[Environment-Variables-Linux]] and [[Shell-Expansion]].

Conditionals and loops use Bash syntax:

```bash
if [ -f /etc/passwd ]; then
    echo "passwd exists"
fi

for file in *.log; do
    echo "Found $file"
done
```

The `[` command is actually a program or builtin that evaluates a test expression; the newer `[[ ... ]]` syntax is a Bash keyword with more features and safer quoting behaviour. Quoting matters because unquoted variables undergo word splitting and globbing, which can turn one value into many words. [[Quoting-and-Escaping]] explains the rules.

Exit status is the mechanism by which commands report success or failure. A script can test it with `$?` and branch accordingly. The `set -e` option makes a script exit on the first failing command, and `set -u` treats unset variables as errors. These are important for robust automation and are described in [[Exit-Codes]] and [[Shell-Scripts-Introduction]].

## Practical: inspecting and configuring Bash

The following assumes Ubuntu 24.04 or Kali 2025.x. Output is illustrative.

Show the Bash version:

```bash
bash --version
```

Check whether a name is a builtin, alias, function, or external program:

```bash
type ls
type cd
type -a echo
```

Illustrative output:

```text
ls is aliased to `ls --color=auto'
cd is a shell builtin
echo is a shell builtin
echo is /usr/bin/echo
```

The `-a` flag shows every match in order of precedence, which is useful when an unexpected version of a command runs.

List aliases:

```bash
alias
```

List shell options:

```bash
set -o
shopt -p
```

`set -o` shows options inherited from the Bourne and Korn shells, such as `noclobber` and `histexpand`. `shopt` shows Bash-specific options such as `globstar` and `nullglob`.

Check syntax of a script without running it:

```bash
bash -n script.sh
```

Trace execution for debugging:

```bash
bash -x script.sh
```

The `-x` flag prints each command after expansion, which is invaluable for seeing what the shell actually executes. It is a core debugging technique covered in [[Shell-Scripts-Introduction]].

> [!warning]+ Authorized use only
>
> Practise scripts and shell configuration only on a local lab VM or an authorized system. Never run untrusted scripts as root, and inspect any script before execution. Use dummy data for tests and avoid commands that affect real systems.

## Security analysis

Bash is involved in several security concerns:

- Startup files are executed automatically. If an attacker can write to `~/.bashrc`, `~/.profile`, or a file in `/etc/profile.d/`, they gain persistence that runs at every login.
- Aliases and functions can shadow legitimate commands. A malicious `alias sudo='...'` could capture credentials or run a different program.
- History files may contain secrets typed as command arguments, and they are readable by the user and anyone with root.
- Shell scripts invoked by privileged processes must not be writable by unprivileged users, or they become escalation paths.
- Environment variables such as `BASH_ENV`, `ENV`, `LD_PRELOAD`, and `PATH` can alter behaviour, especially in privileged contexts.
- Bash has had vulnerabilities of its own, including the Shellshock family of bugs in exported function handling, which is why keeping the package patched matters.

Detection commands:

```bash
ls -l ~/.bashrc ~/.profile ~/.bash_history
sudo find /etc/profile.d /etc/bash_completion.d -type f -perm -0002 -print 2>/dev/null
env | grep -E '^(BASH_ENV|ENV|LD_PRELOAD|PATH)='
```

Ownership and permissions should be restrictive. World-writable files in system-wide configuration directories are a finding. Unexpected environment variables, especially `LD_PRELOAD`, deserve investigation. Audit watches on startup files, as suggested in [[Shells]], give real-time detection. [[Privilege-Escalation-Misconfigurations]] covers how these issues are exploited.

## Advanced: Bash internals and behaviour control

Bash maintains a rich internal state. The `declare` command reveals variable attributes:

```bash
declare -p
declare -F
```

The first prints shell variables with their attributes, and the second lists defined functions. Understanding attributes such as `readonly`, `export`, and `array` helps when debugging scripts.

Bash supports arrays, including indexed and associative arrays, which are described in the adjacent Bash scripting notes in this domain. It supports arithmetic expansion with `$(( ... ))`, which uses integer arithmetic. Regular expressions are available through the `[[ string =~ regex ]]` operator, which uses extended regular expression syntax. [[Regular-Expressions]] covers the pattern language.

Bash's `PROMPT_COMMAND` runs a command before each prompt, which is commonly used to update the title bar or display status. Because it executes automatically, it is also a potential persistence location and should be included in audits. The prompt itself uses escape sequences such as `\u` for the user and `\w` for the working directory, configured through `PS1`.

A subtle but important behaviour is that each element of a pipeline runs in its own subshell in Bash. Consequently, a variable increment inside a pipeline does not affect the parent shell:

```bash
count=0
printf 'a\nb\n' | while read -r line; do count=$((count+1)); done
echo "$count"
```

Illustrative output:

```text
0
```

The count remains zero because the `while` loop runs in a subshell. This surprises many learners and is a direct consequence of how pipes and processes work, as explained in [[Pipes]].

Bash can be started in POSIX mode with `--posix` or by setting `POSIXLY_CORRECT`, which changes behaviour to match the standard more closely. This is useful for testing portability but rarely needed in daily work.

## Common mistakes and misconceptions

Putting spaces around the equals sign in an assignment turns it into a command and fails.

Expecting aliases to work in non-interactive scripts is wrong; use functions instead.

Assuming a variable changed inside a pipeline persists is wrong because the pipeline element runs in a subshell.

Forgetting to quote variables leads to word splitting and globbing, which can corrupt filenames and arguments.

Using `sh script.sh` on a script that uses Bash-only syntax causes errors; invoke it with bash or rely on the shebang.

## Bash options that change behaviour

Bash has many options, and a few have a large effect on script behaviour. `set -e` exits on an unhandled failure, `set -u` errors on unset variables, and `set -o pipefail` makes a pipeline fail if any element fails. Together they form the strict mode introduced in [[Shell-Scripts-Introduction]]. They are set with:

```bash
set -euo pipefail
```

Other useful options include `set -o noclobber`, which prevents `>` from overwriting an existing file, and `shopt -s nullglob`, which makes non-matching globs expand to nothing. [[Redirection]] and [[Glob-Patterns]] explain these in their respective contexts.

Options can be set on the command line, in startup files, or inside scripts. Because they affect all later commands in the shell, a script should not change global options in a way that leaks into its caller. When a script is executed normally it runs in a separate process, so this is not an issue; when it is sourced, it is. Prefer executing scripts unless you deliberately want to modify the current shell.

Inspect current options with:

```bash
set -o
shopt -p
```

The first lists `set` options and the second lists `shopt` options with their current state. Comparing them between an interactive shell and a script is a useful debugging step when behaviour differs.

## Bash history and its forensic value

Bash records commands in memory and writes them to `~/.bash_history` when an interactive shell exits. The variables `HISTSIZE` and `HISTFILESIZE` control how many commands are kept, and `HISTCONTROL` can suppress duplicates or commands beginning with a space. A typical configuration:

```bash
HISTSIZE=5000
HISTFILESIZE=10000
HISTCONTROL=ignoredups:ignorespace
```

A leading space then prevents a command from being recorded, which some users use for passwords typed as arguments. This is a poor security practice, because the password is still visible in the process table while the command runs and may appear in other logs. [[Password-Management]] explains why secrets should not be passed as arguments.

From a defensive perspective, history is weak evidence. It is user-owned, editable, and can be disabled with `set +o history`. An attacker who gains access can remove incriminating entries. Centralized audit logging is the reliable alternative, as discussed in [[Users]] and [[Audit-Framework]]. Nevertheless, history can provide useful leads during an initial investigation, so preserve it before making changes to a compromised account.

## Bash and the login environment

Bash's behaviour depends on whether it is interactive and whether it is a login shell, as described in [[Login-Shells]] and [[Bash]] above. A graphical terminal usually starts an interactive non-login shell, which reads `.bashrc`. A console login starts an interactive login shell, which reads profile files. An SSH command such as `ssh host 'command'` often starts a non-interactive shell, which reads neither.

This matters when a variable or function is defined in one file but needed in another. A robust approach is to put environment variables in `/etc/environment` or a profile file, put interactive settings in `.bashrc`, and put functions used by scripts in a dedicated file that the scripts source explicitly. Relying on startup files for script configuration makes behaviour dependent on how the script was launched.

The `BASH_ENV` variable can cause a non-interactive shell to source a file, which is occasionally useful and also a persistence mechanism. Unexpected values should be investigated. [[Environment-Variables-Linux]] lists other sensitive variables.

## Bash vulnerabilities and updates

Bash is widely deployed and has had significant vulnerabilities. The Shellshock family of bugs in 2014 allowed specially crafted environment variables to execute commands when a Bash script started, because exported function definitions were parsed as code. The incident demonstrated that even long-standing, trusted software can contain serious flaws and that patch management is a security control.

The practical response is to keep Bash patched through the distribution package manager and to avoid exposing shell scripts to untrusted environment variables in web contexts. Modern CGI and web frameworks no longer rely on Bash in the way older systems did, but legacy applications may still do so. [[Privilege-Escalation-Misconfigurations]] discusses patching as a defence against local escalation.

Version differences also matter for features. Associative arrays require Bash 4 or later, `mapfile` is similarly recent, and `**` globbing requires the `globstar` option. A script targeting an older distribution may fail if it uses these features. Check with `bash --version` and test on the intended platform. [[Shell-Scripts-Introduction]] discusses portability.
## Summary

Bash is the dominant Linux shell, offering POSIX compatibility plus history, completion, job control, arrays, and a capable scripting language. Which startup files it reads depends on whether it is interactive and whether it is a login shell, which explains most configuration surprises. Auditing startup files and scripts and understanding subshell behaviour are important for both reliable automation and security.

## References

- [bash(1) — Linux manual page](https://man7.org/linux/man-pages/man1/bash.1.html) — Free Software Foundation, current. Accessed 2026-11-25.
- [GNU Bash manual](https://www.gnu.org/software/bash/manual/) — Free Software Foundation, current. Accessed 2026-11-25.
- [Bash Beginners Guide — The Linux Documentation Project](https://tldp.org/LDP/Bash-Beginners-Guide/html/) — TLDP, current. Accessed 2026-11-25.
- [Bash Hackers Wiki](https://wiki.bash-hackers.org/) — Bash community, current. Accessed 2026-11-25.
- [readline documentation](https://tiswww.case.edu/php/chet/readline/rltop.html) — Free Software Foundation, current. Accessed 2026-11-25.
- [POSIX shell command language](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/sh.html) — The Open Group, current. Accessed 2026-11-25.
