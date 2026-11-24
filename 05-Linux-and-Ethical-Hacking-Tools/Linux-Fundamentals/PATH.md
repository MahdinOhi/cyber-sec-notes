---
title: The PATH Environment Variable
aliases:
  - PATH
  - Command Search Path
tags:
  - linux
  - shell
  - security
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# The PATH Environment Variable

> [!info]+ Key idea
>
> PATH is a colon-separated list of directories that a shell searches, in order, when a command is typed without a slash. Because the first matching executable wins, PATH controls which program actually runs and is a classic target for both accidental misconfiguration and deliberate attack.

## Introduction and purpose

When you type `ls`, the shell does not know where the `ls` program lives. It looks in each directory listed in PATH, in order, and runs the first executable file with that name. On a typical system PATH might be:

```text
/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
```

This design lets users type short command names regardless of where programs are installed. It also means that PATH is a security decision: whoever controls the directories in PATH, or their order, controls which code executes. A directory earlier in PATH can shadow a legitimate command later in the list.

PATH matters in nearly every shell interaction and in many security scenarios. A user who adds `.` or an empty entry to PATH can accidentally run a program from the current directory. An attacker who can write to a directory early in PATH may cause a privileged user to run a malicious program. Sudo addresses this with `secure_path`, and scripts should use absolute paths for critical commands. This note connects to [[Environment-Variables-Linux]], [[Command-Execution]], [[Shell-Expansion]], [[sudoers-File]], and [[Privilege-Escalation-Misconfigurations]].

## How command lookup works

The precise algorithm is worth stating, because small details matter. When a command name contains no slash, the shell searches PATH as follows:

1. Split PATH into entries using the colon as a separator.
2. For each entry in order, check whether the entry contains a file with the command name that is executable and, for a shell, not a directory.
3. Run the first match found.
4. If no match is found, report "command not found".

An empty entry in PATH, produced by two adjacent colons or a leading or trailing colon, means the current directory. A literal `.` entry does the same. Both are dangerous because the current directory may be attacker-controlled.

Bash and other shells cache the resolved path of commands in a hash table so they do not search PATH every time. This is why installing a new program with the same name in an earlier directory may not take effect until you clear the cache:

```bash
hash -r
```

The `hash` command with no arguments shows the cache. `type -a command` shows every match in PATH order, which is the best diagnostic when an unexpected program runs:

```bash
type -a python3
```

Illustrative output:

```text
python3 is /usr/local/bin/python3
python3 is /usr/bin/python3
```

If a script expects `/usr/bin/python3` but `/usr/local/bin/python3` comes first, behaviour may differ. This is a common source of version confusion.

## Practical: inspecting and modifying PATH

The following assumes Ubuntu 24.04 or Kali 2025.x. Output is illustrative.

Print PATH:

```bash
echo "$PATH"
```

Print it one directory per line:

```bash
tr ':' '\n' <<< "$PATH"
```

Add a directory at the end for the current session:

```bash
export PATH="$PATH:/opt/mytools/bin"
```

Append it rather than prepend unless you are certain you want the new directory to take precedence. Prepending is appropriate for a toolchain version you intend to override system binaries, but it increases risk.

Make a change persistent for a single user by adding the export to `~/.profile` or `~/.bashrc`, depending on whether it should apply to login shells only or all interactive shells. [[Login-Shells]] explains the difference. For a system-wide change, use a file in `/etc/profile.d/` or `/etc/environment`. Avoid editing `/etc/environment` with shell syntax such as `$PATH` expansion, because it is read by pam_env and does not perform shell expansion.

Run a command with a temporary PATH:

```bash
PATH=/usr/bin:/bin command -v python3
```

This affects only that command. To run a program with a guaranteed clean lookup environment:

```bash
env -i PATH=/usr/bin:/bin /usr/bin/python3 --version
```

Find all executables with a given name in PATH:

```bash
type -a ls
which -a ls
```

`which` is a separate utility that searches PATH; `type` is a shell builtin and is generally more reliable because it also reports builtins, aliases, and functions. [[Aliases]] explains how an alias can shadow a command before PATH is even consulted.

> [!warning]+ Authorized use only
>
> Practise PATH changes only on a local lab VM or an authorized system. Do not add untrusted directories to PATH, especially on systems used for administration, and use dummy scripts for tests.

## PATH and privilege

PATH is a central concern whenever a command runs with elevated privileges. If a privileged script uses a relative command name and PATH includes a directory writable by an unprivileged user, that user can place a malicious program there and have it executed as root. This is a well-known escalation pattern.

For interactive sudo, the risk is handled by the `secure_path` option in sudoers:

```text
Defaults secure_path="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"
```

When sudo resets the environment, it sets PATH to this value, which contains system-controlled directories. A user cannot influence it by exporting a different PATH. This is why a command may work in your shell but fail under sudo when it lives in a custom directory. [[sudoers-File]] describes the setting.

For scripts, the defence is to use absolute paths for any command that matters:

```bash
/usr/bin/systemctl restart nginx
```

This removes PATH from the equation entirely. In root-owned cron jobs, the PATH may be minimal or unusual; setting an explicit PATH at the top of the script is good practice. In systemd units, PATH comes from the manager's environment and can be set with `Environment=`, as discussed in [[Environment-Variables-Linux]].

Relative references such as `./script.sh` contain a slash, so PATH is bypassed. This is actually safer than relying on PATH when the script location is trusted.

## Practice: PATH in Cron and automation

Cron provides a simple but often surprising environment. Its default PATH on Debian is typically `/usr/bin:/bin`, much shorter than an interactive shell's. A script that works interactively may fail under cron because a command lives in `/usr/local/bin`. The fix is to set PATH explicitly in the crontab or script:

```text
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
0 2 * * * /usr/local/bin/backup.sh
```

This is a frequent cause of "it works manually but not in cron" problems. Systemd timers run with the manager's environment, which differs again, so always test automation in its real execution context.

In CI pipelines and container images, PATH is defined by the image or runner. Tools installed into non-standard locations may not be found unless PATH is extended. Because pipelines often run with secrets in the environment, allowing untrusted code to modify PATH is a serious risk. Pin tool locations and avoid running untrusted scripts in the same environment.

## Security analysis

PATH-related attack patterns include:

- Adding `.` or an empty entry to PATH, so a command run from an attacker-controlled directory executes a local file.
- Writing a malicious executable into a directory that appears early in a privileged user's PATH.
- Shadowing a security tool, such as placing a fake `sudo` or `ls` earlier in PATH to capture credentials or hide files.
- Exploiting a root script that uses relative command names while PATH includes user-writable directories.
- Manipulating PATH in a startup file to persist a shadowing executable across sessions.

Detection commands:

```bash
echo "$PATH" | tr ':' '\n' | grep -E '^$|^\\.$'
echo "$PATH" | tr ':' '\n' | while read -r d; do [ -w "$d" ] && echo "writable: $d"; done
type -a sudo ls python3
grep -R 'PATH=' /etc/profile /etc/profile.d/ ~/.profile ~/.bashrc 2>/dev/null
```

The first command finds empty or dot entries. The second lists directories writable by the current user, which is a red flag if the session is privileged. The third reveals shadowing. The fourth reviews where PATH is modified. Audit watches on startup files give detection of persistent changes. [[Privilege-Escalation-Misconfigurations]] covers the escalation consequences.

Remediation is to remove dot and empty entries, remove user-writable directories from privileged PATHs, use absolute paths in scripts, and keep sudo's `secure_path` enabled. Where a custom tool directory is needed, place it after system directories unless deliberate overriding is intended, and ensure the directory is owned by root or the appropriate trusted account.

## Advanced: PATH resolution beyond the shell

PATH lookup is performed by several layers, not only by shells. The C library function `execvp` searches PATH when given a name without a slash, which is what many programs use when launching subprocesses. The dynamic linker uses different variables such as `LD_LIBRARY_PATH` for libraries, but the same principle of ordered searching applies. [[Environment-Variables-Linux]] explains those variables.

The shell also has a concept of hashed commands, as noted earlier. When a file is moved or a new one is installed earlier in PATH, a stale hash can cause the old path to be used. This is why `hash -r` is part of troubleshooting. In scripts, calling `hash -r` after installing a new tool is prudent.

Bash's `command` builtin bypasses aliases and functions, which is useful when you want to be sure PATH lookup is used:

```bash
command -v ls
```

Illustrative output:

```text
/usr/bin/ls
```

The `-v` flag prints the resolved path. This is the recommended way to check whether a command is available in a script, because it avoids the ambiguity of `which`, which is an external program with its own behaviour.

Another advanced topic is PATH in privileged contexts such as `sudo -i`, which starts a login shell with a clean environment and the secure PATH. Comparing `echo $PATH` before and after `sudo -i` demonstrates the difference concretely. Similarly, `su -` resets the environment, while plain `su` largely preserves it, which is one reason the hyphen form is recommended in [[Root-User]].

## Common mistakes and misconceptions

Using `.` or an empty PATH entry allows commands to be run from the current directory, which is dangerous in directories you do not control.

Prepending a directory without understanding precedence can shadow system commands and break scripts.

Adding PATH changes only to `.bashrc` means login shells, cron, and systemd services may not see them.

Expecting `which` to report aliases is wrong; `type` is the shell-aware tool.

Assuming sudo uses your PATH is wrong; it uses `secure_path` from sudoers.

## PATH in login versus non-login sessions

PATH often differs between session types because each layer of startup configuration may modify it. A common example is a user who adds a custom tool directory in `.bashrc`. That directory will appear in interactive non-login shells but may be absent in a login shell if the profile chain does not source `.bashrc`, and it will be absent from cron jobs and systemd services entirely. [[Login-Shells]] explains which files each session type reads.

Diagnose this by comparing PATH in different contexts:

```bash
echo "$PATH"
bash -lc 'echo "$PATH"'
env -i bash -c 'echo "$PATH"'
```

Illustrative output might show progressively shorter lists. The third command starts with an empty environment and shows the shell's built-in default, which is useful for understanding what is minimal. If a tool is missing in one context, the difference in PATH is usually the cause.

System-wide PATH changes should go in `/etc/profile.d/` as a `.sh` file, or in `/etc/environment` for a plain assignment. Do not use shell syntax such as `$PATH` in `/etc/environment`, because it is read by pam_env and does not expand variables. [[Environment-Variables-Linux]] describes that mechanism.

## PATH and scripting discipline

A script that relies on PATH is portable across machines with different installation layouts, which is useful, but it is also exposed to hijacking. The compromise is to set a known PATH at the start of privileged scripts and use absolute paths for security-critical commands:

```bash
#!/usr/bin/env bash
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin

/usr/bin/id
/bin/echo "done"
```

Setting PATH explicitly prevents a caller from injecting a malicious directory through the environment. Using absolute paths for `id` and `echo` removes any remaining ambiguity. [[Privilege-Escalation-Misconfigurations]] explains how PATH manipulation is used in attacks.

For unprivileged user scripts that call many standard tools, relying on the user's PATH is usually acceptable, but `command -v` should be used to verify that required tools exist:

```bash
command -v jq >/dev/null || { echo "jq is required" >&2; exit 1; }
```

This fails clearly rather than producing confusing errors later. [[Command-Execution]] explains why `command -v` is more reliable than `which`.

## PATH-related errors and their meaning

`command not found` means no executable with that name was found in PATH, or the path was given incorrectly. Check with `type -a name`. `Permission denied` means the file was found but is not executable, often because the executable bit is missing; check with `ls -l`. `Is a directory` means the matching entry is a directory rather than a file.

A stale hash can cause an old location to be used after a new program is installed:

```bash
hash
hash -r
```

The first command prints the cache and the second clears it. This is common when a new version of a tool appears earlier in PATH and the shell keeps using the previous one. [[Command-Execution]] describes the hashing mechanism.

If a command works for another user but not for you, compare PATH values and directory permissions. A directory without execute permission for your account cannot be searched, even if you know the exact filename inside it. [[Filesystem-Permissions]] explains directory execute semantics.

## PATH in containers and CI systems

Container images define PATH in the image configuration, and runtime flags can override it. Tools installed into non-standard locations are invisible unless PATH is extended. Because container workloads often run with secrets in the environment, allowing untrusted code to modify PATH is dangerous; it can shadow a tool used later in the pipeline. Pin tool locations and avoid running untrusted code in the same environment as privileged operations.

CI runners behave similarly. Each step may run in a fresh shell with a runner-defined PATH, and tools installed in one step may not be available in another unless installed into a directory on that PATH. Debugging usually starts with `echo "$PATH"` and `command -v tool` in the failing step. [[Shell-Scripts-Introduction]] discusses automation environments more broadly.

Finally, note that `sudo` and `su -` deliberately reset PATH. Comparing `echo "$PATH"` before and after `sudo -i` demonstrates this. The reset is a security feature, not an inconvenience, and it is why custom tools may need their absolute paths in sudo commands. [[sudoers-File]] documents `secure_path`.
## Summary

PATH is an ordered list of directories used to resolve command names without slashes. The first match wins, which makes order and directory ownership security-relevant. Dot or empty entries and writable directories in PATH are dangerous, especially for privileged sessions. Use `type -a` to diagnose shadowing, absolute paths in scripts, and sudo's `secure_path` to keep command resolution predictable.

## References

- [environ(7) — Linux manual page](https://man7.org/linux/man-pages/man7/environ.7.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [execvp(3) — Linux manual page](https://man7.org/linux/man-pages/man3/execvp.3.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [bash(1) — Linux manual page](https://man7.org/linux/man-pages/man1/bash.1.html) — Free Software Foundation, current. Accessed 2026-11-25.
- [sudoers(5) — Linux manual page](https://man7.org/linux/man-pages/man5/sudoers.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [crontab(5) — Linux manual page](https://man7.org/linux/man-pages/man5/crontab.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [MITRE ATT&CK — Path Interception, T1574](https://attack.mitre.org/techniques/T1574/) — MITRE, current. Accessed 2026-11-25.
