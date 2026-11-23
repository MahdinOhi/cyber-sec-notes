---
title: Environment Variable Security
aliases:
  - Environment Variable Leakage
  - Process Environment Exposure
tags:
  - system-security
  - secure-configuration
  - secrets
  - linux
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Environment Variable Security

> [!info]+ Key idea
>
> Environment variables are a convenient way to pass configuration to a process, but they are not a secret store. On Linux the environment of a process is readable by the same user and often by root through `/proc`; systemd unit files and container metadata can expose values to anyone who can inspect them. Use environment variables as a transport, not as protection.

## Version assumptions

Assume Ubuntu 24.04 LTS with a 6.x kernel, systemd 255, and Docker 25 or Podman 5. Windows has an analogous mechanism with a different API, so examples here focus on Linux. Confirm with `uname -r`, `systemd --version`, and `docker version`.

> [!warning]+ Options differ by version
>
> Kernel hardening such as `hidepid` on `/proc` changes who can see another process's environment, and container runtimes differ in how they record environment values. Check the effective permissions on your host rather than assuming a default.

## What the process environment is

Every process has an environment, a list of `NAME=value` strings inherited from its parent at creation. Shells and service managers use it to pass settings such as `PATH`, `HOME`, and application-specific values. A program reads it through a library call such as `getenv` in C or `os.environ` in Python.

The environment is part of the process's address space and is exposed through kernel interfaces. On Linux, `/proc/<pid>/environ` presents the initial environment as null-separated strings. Access is governed by the same-user rule and the `ptrace_scope` setting, but root can typically read it.

The diagram shows common exposure paths for an environment-supplied secret.

```mermaid
flowchart TD
    S["Secret placed in an environment variable"] --> P["Process environment"]
    P --> PROC["/proc/PID/environ readable by same user or root"]
    P --> DBG["Crash dumps and debuggers may capture it"]
    P --> C["Container metadata: docker inspect or podman inspect"]
    P --> U["systemd unit file Environment= visible in systemctl show"]
    P --> L["Application logs that print the whole environment"]
    PROC --> X["Secret disclosed"]
    DBG --> X
    C --> X
    U --> X
    L --> X
```

The important point is that the number of exposure paths is large and most are invisible to the application developer. That is why environment variables are unsuitable as the final resting place for a secret.

## Why environment variables leak

Common leakage paths include:

- `/proc/<pid>/environ` for any process of the same user, and for root.
- `systemctl show <unit>` or `systemctl cat <unit>` when a value is written directly in a unit file.
- `docker inspect <container>` or `podman inspect`, which records environment values in container metadata readable by anyone with access to the daemon or socket.
- Crash dumps, core files, and error reporting tools that include the environment.
- Application logging that prints all variables during startup for debugging.
- Child processes, which inherit the environment and may pass it onward.
- Shell history and CI logs when values are set inline in commands that get recorded.

## Before and after: exposure in practice

INSECURE example, a secret embedded in a systemd unit and a container:

```ini
# INSECURE /etc/systemd/system/labapp.service
[Service]
Environment=DB_PASSWORD=P@ssw0rd-Lab-Only
ExecStart=/usr/local/bin/labapp
```

```bash
# Insecure: secret in container environment
docker run -e DB_PASSWORD='P@ssw0rd-Lab-Only' labimage
```

Why it is insecure:

- `systemctl show labapp` prints the `Environment` line, so any user allowed to inspect units sees the password.
- `docker inspect` shows `DB_PASSWORD` in the container configuration.
- The value is inherited by child processes and may appear in diagnostics.

SECURE replacement using a root-owned file with strict permissions and systemd's `EnvironmentFile`:

```ini
# Secure systemd unit referencing a protected file
[Service]
EnvironmentFile=/etc/labapp/labapp.env
ExecStart=/usr/local/bin/labapp
```

```bash
# Secure: file holds the value, permissions are tight
sudo install -o root -g root -m 600 /dev/null /etc/labapp/labapp.env
echo 'DB_PASSWORD=P@ssw0rd-Lab-Only' | sudo tee -a /etc/labapp/labapp.env >/dev/null
stat -c '%a %U %G %n' /etc/labapp/labapp.env
systemctl daemon-reload
sudo systemctl restart labapp
systemctl show labapp -p EnvironmentFiles
```

What changed and why:

- The secret is no longer in the unit file, so `systemctl cat` and `systemctl show` do not reveal its value.
- The environment file is owned by root with mode 0600, readable only by the service when started as root or via a carefully managed group.
- `EnvironmentFile` injects the value into the process environment at start, so the application code is unchanged.
- Verification shows the file path, not the value.

This is an improvement, not a complete solution. The value is still in the process environment and can be read from `/proc` by privileged users. For higher assurance, use a secret manager that delivers the value directly to the application, as described in [[Secrets-Management]].

SECURE container alternative using a secret file:

```bash
# Secure: mount a secret file instead of passing -e
docker run --mount type=bind,src=/etc/labapp/db_password,dst=/run/secrets/db_password,readonly labimage
```

The application reads the value from `/run/secrets/db_password`. The secret is still visible in the process environment only if the application copies it there, so avoid doing that.

## Inspecting exposure on a lab host

```bash
# Display the environment of a process you own (lab only)
tr '\0' '\n' < /proc/$$/environ | grep -E 'DB_PASSWORD|TOKEN' || echo 'no secret found'
# Show what a service manager records
systemctl show labapp -p Environment -p EnvironmentFiles
# Container metadata
docker inspect labcontainer --format '{{json .Config.Env}}'
```

Expected result: the lab process may show the variable if set; the unit file should show no inline value; container metadata should not contain the secret when a mounted file is used.

> [!warning]+ Authorized lab only
>
> Inspect process environments only on hosts you own or are authorised to administer. Reading another user's process environment on a shared production system may violate policy or law.

## Safer patterns ranked

From least safe to most safe:

1. Hardcoding a secret in source code or config. Never acceptable.
2. Passing a secret inline as an environment variable on a command line. Leaks to history, process listings, and metadata.
3. Referencing an environment variable whose value comes from a protected file. Better, still exposed in `/proc`.
4. Reading a secret from a root-owned file with strict permissions at startup. Good, limits who can retrieve it.
5. Requesting a short-lived secret from a secret manager at runtime, using a managed identity for authentication. Best, because no long-term secret sits in the environment or on disk.

Pattern 5 is the subject of [[Secrets-Management]]. Pattern 4 is a practical middle ground for labs.

## Special cases

- CI/CD pipelines: secrets are often stored as masked variables, but scripts can print them. Use masked variables, restrict who can view logs, and prefer OIDC-based short-term credentials where the platform supports it.
- Containers: environment variables are recorded in image and container metadata. Use secret mounts or a secrets API.
- Crash reporting: disable full-environment capture or filter secret-named variables before sending reports.
- Kernel hardening: mounting `/proc` with `hidepid=2` reduces cross-user visibility but does not protect against root or the same user.

## Summary

Environment variables are inherited by child processes and exposed through `/proc`, service manager output, container metadata, and diagnostics. They should transport configuration but not protect secrets. Prefer a root-owned environment file or a mounted secret file over inline values, and for the strongest posture request short-lived credentials from a secret manager at runtime. Verify exposure with `systemctl show`, `proc` inspection, and `docker inspect` in an authorised lab.

## References

- [Linux man-pages: environ(7)](https://man7.org/linux/man-pages/man7/environ.7.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [systemd.exec manual page — Environment and EnvironmentFile](https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html) — freedesktop.org, current. Accessed 2026-11-23.
- [Docker Documentation — Secrets](https://docs.docker.com/engine/swarm/secrets/) — Docker, current. Accessed 2026-11-23.
- [OWASP Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-23.
- [Linux kernel documentation — procfs](https://www.kernel.org/doc/html/latest/filesystems/proc.html) — Linux Kernel Organization, current. Accessed 2026-11-23.
- [The Twelve-Factor App — Config](https://12factor.net/config) — Heroku, current. Accessed 2026-11-23.
