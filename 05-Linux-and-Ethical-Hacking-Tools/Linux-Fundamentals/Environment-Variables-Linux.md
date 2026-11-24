---
title: Environment Variables on Linux
aliases:
  - Environment Variables
  - Shell Environment
tags:
  - linux
  - shell
  - process
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Environment Variables on Linux

> [!info]+ Key idea
>
> An environment variable is a named string stored in a process's environment and inherited by its children. Environment variables configure programs without changing their code, but because they are inherited and sometimes influence privileged behaviour, they are both a powerful configuration tool and a security-sensitive interface.

## Introduction and purpose

Every process on Linux carries an environment: a collection of name-value pairs such as `HOME=/home/alice`, `PATH=/usr/bin:/bin`, and `LANG=en_US.UTF-8`. When a process starts a child, it passes a copy of its environment to that child. This inheritance mechanism lets a user configure a whole session once and have every subsequent program see the settings.

Environment variables answer questions that programs need but that should not be hard-coded. Where is the user's home directory? Which locale should be used for messages? Which directories contain executable programs? Which editor should be opened? Which proxy should network tools use? All of these are conventionally answered through environment variables.

They matter in cybersecurity for several reasons. Variables such as `PATH` and `LD_PRELOAD` can alter which code a program executes, so controlling them is part of privilege safety. Secrets placed in environment variables are visible to the same user and to privileged processes, which makes them a poor place for credentials. Startup files that set variables execute automatically, giving them persistence implications. This note connects to [[PATH]], [[Shell-Expansion]], [[Login-Shells]], and [[Command-Execution]].

## How the environment works internally

The kernel stores the environment as an array of strings passed to a program at `execve` time along with the argument vector. Each string has the form `NAME=value`. The C library exposes it through the global variable `environ` and functions such as `getenv` and `setenv`. A shell maintains its own set of variables, some of which are exported, meaning they are included in the environment of child processes.

The distinction between a shell variable and an exported environment variable is important. A shell variable exists only inside the shell:

```bash
myvar="local"
```

An exported variable is passed to children:

```bash
export myvar="visible"
```

The two steps can be combined as `export myvar="visible"`. To see exported variables, use `env` or `printenv`. To see all shell variables including non-exported ones, use `set`.

When a child process is created, it receives a copy of the environment. Changes made by the child do not propagate back to the parent. This is why `export PATH=...` inside a script does not change the calling shell; the script is a separate process. Sourcing a script with `. script.sh` runs it in the current shell, which is why variable changes then persist.

The environment of any process can be inspected through the proc filesystem:

```bash
tr '\0' '\n' < /proc/self/environ
```

The environment is stored with null-byte separators, so `tr` converts them to newlines for display. This is a useful forensic technique when investigating a running process.

## Common environment variables

| Variable | Purpose |
|---|---|
| HOME | User's home directory, used for `~` expansion and many tools |
| PATH | Colon-separated list of directories searched for commands |
| SHELL | Path to the user's login shell |
| USER / LOGNAME | Login name |
| PWD | Current working directory, maintained by the shell |
| OLDPWD | Previous working directory |
| LANG / LC_ALL | Locale and language settings |
| TERM | Terminal type, used for capability lookup |
| PS1 | Primary prompt string in Bash |
| IFS | Internal field separator used in word splitting |
| LD_LIBRARY_PATH | Directories searched for shared libraries at runtime |
| LD_PRELOAD | Library loaded before all others, powerful and dangerous |

Variables such as `HOME`, `USER`, and `SHELL` are typically set by the login process. `PWD` and `OLDPWD` are maintained by the shell as you change directories. `IFS` controls how the shell splits words during expansion; changing it is occasionally useful but can break scripts in surprising ways. [[Shell-Expansion]] explains where it applies.

`LD_LIBRARY_PATH` and `LD_PRELOAD` are dynamic linker variables. They can override which library a program uses or inject a library into it. This is useful for debugging but dangerous in privileged contexts, which is why sudo resets the environment and why setuid programs ignore them. [[PATH]] covers command lookup, and the dynamic linking notes in this domain cover the linker.

## Practical: inspecting and setting variables

The following assumes Ubuntu 24.04 or Kali 2025.x. Output is illustrative.

Print all environment variables:

```bash
env
printenv
```

Print one variable:

```bash
echo "$HOME"
printenv HOME
```

Quoting the variable name prevents word splitting and globbing, which matters when values contain spaces. [[Quoting-and-Escaping]] explains this.

Set a variable for the current shell:

```bash
greeting="hello"
echo "$greeting"
```

Export it so children inherit it:

```bash
export greeting
bash -c 'echo "$greeting"'
```

Illustrative output:

```text
hello
```

Without the export, the child would print an empty line.

Set a variable for a single command only:

```bash
LANG=C date
```

This places the assignment in the command's environment without changing the current shell. It is a common idiom for controlling locale-sensitive tools.

Run a command with a clean environment:

```bash
env -i /usr/bin/env
```

Illustrative output:

```text
PWD=/current/directory
```

The `env -i` option starts with an empty environment, which is useful for testing assumptions and for safely running commands that should not inherit secrets.

Inspect a process's environment:

```bash
tr '\0' '\n' < /proc/$$/environ | sort
```

Unset a variable:

```bash
unset greeting
```

> [!warning]+ Authorized use only
>
> Practise environment manipulation only on a local lab VM or an authorized system. Never place real credentials in environment variables during tests, and never use `LD_PRELOAD` on production binaries to experiment. Use dummy values.

## Where variables come from

Environment variables are set at several layers, and later layers override earlier ones:

1. The kernel or init system provides a minimal environment for the first process.
2. Login programs such as `login` or sshd set `HOME`, `USER`, `SHELL`, `TERM`, and related values based on the account and PAM configuration.
3. System-wide profile files such as `/etc/profile`, `/etc/environment`, and files in `/etc/profile.d/` add settings.
4. User profile files such as `~/.profile` add personal settings.
5. Shell rc files such as `~/.bashrc` add interactive settings.
6. Commands can add temporary assignments for their own execution.

Because `/etc/environment` is read by the PAM `pam_env` module rather than by the shell, it is a good place for variables that must apply to all sessions, including non-shell ones. Shell-specific settings belong in shell files. [[PAM]] explains the session phase where this happens.

A practical diagnostic when a variable is missing is to check each layer in order, starting with `env` in a fresh login shell and comparing with a non-login shell and a cron job. This quickly reveals whether the variable is set in a file that the failing context does not read.

## Security analysis

Environment variables are a security boundary in several ways:

- `PATH` determines which executable runs when a command is typed without a full path. If an attacker can place a directory early in PATH, they can substitute their own program. See [[PATH]].
- `LD_PRELOAD` and `LD_LIBRARY_PATH` can inject code into programs, although setuid binaries ignore them for safety.
- Secrets stored in environment variables are visible in `/proc/<pid>/environ` to the same user and to root, and may be captured by crash dumps or logging tools.
- `IFS` can alter word splitting in scripts that process untrusted input, potentially changing behaviour.
- `BASH_ENV` and `ENV` can cause non-interactive shells to source a file, which is a persistence mechanism if an attacker can control them.
- Startup files that export variables execute automatically at login, making them a target for tampering.

Detection commands:

```bash
env | sort
env | grep -E '^(LD_PRELOAD|LD_LIBRARY_PATH|BASH_ENV|ENV|IFS)='
ls -l ~/.profile ~/.bashrc /etc/environment /etc/profile.d/
sudo find /etc/profile.d -type f -perm -0002 -print 2>/dev/null
```

Unexpected `LD_PRELOAD` or `BASH_ENV` values are a strong finding. World-writable files in system configuration directories should be corrected. Audit watches on startup files provide detection of changes. [[Privilege-Escalation-Misconfigurations]] discusses how environment manipulation is used in escalation.

Remediation for secrets in the environment is to move them to a secrets manager or a protected file with strict permissions, and to pass them at runtime rather than exporting them globally. Remediation for a unsafe PATH is to use absolute paths in privileged scripts and rely on sudo's `secure_path`.

## Advanced: the environment in services and containers

Systemd services do not inherit the interactive user's environment. They receive variables from the unit file through `Environment=` and `EnvironmentFile=` directives, plus a small set provided by the manager. This is a security feature: services cannot be influenced by a user's shell configuration. To pass a value to a service, edit its unit with `systemctl edit` and add the directive, then reload and restart.

```text
[Service]
Environment="APP_MODE=production"
EnvironmentFile=/etc/myapp/env
```

The environment file should be owned by root with mode 600 if it contains sensitive values. Systemd also provides variables such as `$MAINPID` in some contexts, and the `systemd-environment-d-generator` mechanism for distribution defaults.

Containers receive an environment defined in the image and overridden at runtime with `-e` flags or an env file. Everything in a container's environment is visible to any process inside it, so secrets should be injected through a secrets mechanism where available rather than baked into the image or passed as plain variables. Docker and Kubernetes both provide secret objects that mount files rather than expose values in the environment, which reduces leakage through inspection.

An advanced interaction is environment handling in `sudo`. By default sudo resets the environment, preserving only a small allowlist, and uses `secure_path` for command lookup. This prevents a user from influencing a privileged command through PATH, LD_PRELOAD, or similar variables. Options such as `env_keep` and `env_check` in sudoers control what passes through, and should be used sparingly. [[sudoers-File]] describes these settings.

## Common mistakes and misconceptions

Thinking a variable set in a script changes the parent shell is wrong; source the script with `.` if persistence is needed.

Exporting secrets globally exposes them to every child process and to inspection through procfs.

Putting variables only in `.bashrc` means cron jobs and non-interactive scripts will not see them.

Assuming setuid programs honour `LD_PRELOAD` is wrong; the dynamic linker ignores such variables for privileged binaries.

Forgetting to quote variable references leads to word splitting and globbing, which can corrupt values with spaces.

## Environment variables in authentication and privilege

Several environment variables influence authentication and privilege, which is why privileged contexts treat them carefully. `LD_PRELOAD` can load a library into a process before all others, potentially overriding functions such as `open` or `read`. Dynamic loaders ignore it for setuid and setgid binaries, as described in [[Environment-Variables-Linux]] above, but it remains a concern for ordinary programs launched from a writable directory. [[PATH]] covers the related problem of command lookup.

`BASH_ENV` and `ENV` can cause non-interactive shells to source a file. In a privileged script, an attacker who controls these variables might inject code. Sudo resets the environment partly to prevent this. [[sudoers-File]] documents the options that control which variables survive.

`HOME` can influence where a program looks for configuration files. If a privileged process uses `HOME` to locate a config file and an attacker can set it, the process may read attacker-controlled configuration. This is one reason setuid programs and system services should use fixed paths or validate environment values. [[Privilege-Escalation-Misconfigurations]] discusses such issues.

## Inspecting another process's environment

The environment of a running process is available through `/proc/<pid>/environ`:

```bash
pid=$(pgrep -n bash)
tr '\0' '\n' < "/proc/$pid/environ" | sort
```

Illustrative output:

```text
HOME=/home/alice
LANG=en_US.UTF-8
PATH=/usr/local/bin:/usr/bin:/bin
SHELL=/bin/bash
USER=alice
```

The file is null-separated, so `tr` converts the separators to newlines. Access is restricted to the same user and root, which is appropriate because environments can contain secrets. A process may update its environment after startup, in which case `/proc/<pid>/environ` can be stale; it reflects the initial environment area. [[Processes]] covers the proc filesystem in more depth.

This technique is useful in incident response. A process launched with an unusual `LD_PRELOAD` or a strange `BASH_ENV` may indicate tampering. Conversely, secrets found in an environment may need rotation. Preserve the output as evidence before terminating a suspicious process.

## Environment inheritance in practice

A simple experiment demonstrates inheritance:

```bash
export SHARED=value
bash -c 'echo "child sees: $SHARED"'
unset SHARED
bash -c 'echo "child sees: [${SHARED:-unset}]"'
```

Illustrative output:

```text
child sees: value
child sees: [unset]
```

The child receives a copy of the environment; changes in the child never propagate back. This is why `export PATH=...` inside a script has no effect on the calling shell unless the script is sourced. [[Shell-Scripts-Introduction]] explains sourcing.

Temporary assignments provide a scoped alternative:

```bash
SHARED=temp bash -c 'echo "$SHARED"'
echo "[${SHARED:-unset}]"
```

Illustrative output:

```text
temp
[unset]
```

The variable exists only in the child's environment. This is the safe way to pass configuration to a single command without changing the session.

## Locale variables and deterministic output

Locale variables such as `LANG`, `LC_ALL`, and `LC_COLLATE` affect sorting, character classification, and message language. A script that expects a particular sort order should set `LC_ALL=C` explicitly, as noted in [[Glob-Patterns]]. Tools that process textual data can behave differently under different locales, which is a common cause of "works on my machine" bugs.

```bash
LC_ALL=C sort file.txt > sorted.txt
```

This forces byte-wise ordering and is deterministic across systems. For user-facing output, the system locale is usually preferable. Knowing when to force C locale and when to respect the user's setting is part of writing portable scripts. [[Environment-Variables-Linux]] above lists the common variables and their purposes.
## Environment variables and secrets in practice

A common mistake is passing a secret as an environment variable because it seems more private than a command-line argument. It is somewhat better, because command lines are visible in the process table, but it is still not safe. Any process running as the same user can read `/proc/<pid>/environ`, and root can read all environments. Crash dumps and debugging tools may also capture them.

```bash
tr '\0' '\n' < /proc/self/environ | grep -i token
```

Illustrative output shows that a token placed in the environment is readable by the process itself. The same is true for any process with the same UID. [[Regular-Expressions]] and [[Pipes]] show how easily such data can be searched.

The preferred pattern is to store secrets in a file with mode 600 and read them at runtime, or to use a secrets manager that injects them only when needed. Systemd's `EnvironmentFile=` is convenient for services, provided the file is owned by root with restrictive permissions. [[Environment-Variables-Linux]] above describes that directive. Container secrets should be mounted as files rather than passed as plain environment variables where the platform supports it.

## Variables in shells versus services

An environment variable exported in a terminal does not appear in a systemd service, because services do not inherit the interactive environment. This is a deliberate isolation property. To make a value available to a service, set it in the unit with `Environment=` or `EnvironmentFile=` and reload the manager:

```bash
systemctl --user daemon-reload
systemctl --user restart lab-service
systemctl --user show lab-service -p Environment
```

Illustrative output shows the configured variable. [[Background-Processes]] compares services with shell-detached jobs, and [[PATH]] explains why the service environment also controls command lookup.

Cron jobs similarly receive a minimal environment, which is why a PATH that works interactively may fail under cron. Set PATH explicitly in the crontab or use absolute paths, as described in [[PATH]]. [[Job-Control]] notes that non-interactive shells do not have job control, another consequence of the reduced environment.

## Environment inheritance and process trees

A child process receives a copy of its parent's environment at creation. Changes in the child never propagate back to the parent, which is why `export` inside a script does not change the calling shell unless the script is sourced. [[Shell-Scripts-Introduction]] explains sourcing, and [[Command-Execution]] describes the fork and exec sequence that carries the environment.

This inheritance is useful for passing configuration down a process tree. A service that sets `LANG` will have children that use the same locale. A shell that exports a proxy variable will have tools that use it. It is also a risk: a value set high in the tree affects everything below it, including programs that were not written with that variable in mind. Auditing unusual values near the top of the tree is therefore worthwhile. [[Privilege-Escalation-Misconfigurations]] discusses environment-based attacks.

## Quick checks for a clean session

When behaviour is inconsistent, compare environments:

```bash
env | sort > /tmp/now.env
env -i bash --noprofile --norc -c 'env | sort' > /tmp/clean.env
diff /tmp/now.env /tmp/clean.env
```

Illustrative output highlights the variables contributed by startup files and the login process. This is a fast way to find an unexpected definition. Remove the temporary files afterwards. [[Shell-Expansion]] explains which variables affect expansion, and [[Login-Shells]] describes where they are set.
## Summary

Environment variables are inherited name-value pairs that configure processes without changing code. Shells distinguish local variables from exported ones, and the environment is assembled from login programs, profile files, and shell rc files. Variables such as PATH and LD_PRELOAD are security-sensitive, so privileged contexts reset or restrict them. Inspecting and controlling the environment is essential for reliable automation and for understanding escalation paths.

## References

- [environ(7) — Linux manual page](https://man7.org/linux/man-pages/man7/environ.7.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [bash(1) — Linux manual page](https://man7.org/linux/man-pages/man1/bash.1.html) — Free Software Foundation, current. Accessed 2026-11-25.
- [pam_env(8) — Linux manual page](https://man7.org/linux/man-pages/man8/pam_env.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [systemd.exec(5) — Linux manual page](https://man7.org/linux/man-pages/man5/systemd.exec.5.html) — systemd project, current. Accessed 2026-11-25.
- [ld.so(8) — Linux manual page](https://man7.org/linux/man-pages/man8/ld.so.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Docker documentation — environment variables](https://docs.docker.com/engine/reference/commandline/run/) — Docker, current. Accessed 2026-11-25.
