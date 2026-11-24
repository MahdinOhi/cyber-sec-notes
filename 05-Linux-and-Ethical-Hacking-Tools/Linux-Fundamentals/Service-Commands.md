---
title: Service Commands
aliases:
  - systemctl command
  - service command
  - journalctl command
  - systemd service management
tags:
  - linux
  - command-reference
  - systemd
  - services
type: command-reference
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Service Commands

> [!info]+ Key idea
>
> `systemctl` controls systemd units such as services and sockets, `service` is a compatibility wrapper used on older or non-systemd systems, and `journalctl` reads the structured logs that systemd collects. Together they let you start, stop, enable, inspect, and troubleshoot background services.

A service (also called a daemon) is a program that runs in the background without an interactive terminal, such as a web server or SSH server. Modern Linux distributions use systemd as their init system, the first process started at boot (PID 1) that brings the rest of the system up. systemd manages resources called units. The most common unit types are `.service` for daemons, `.socket` for socket activation, `.timer` for scheduled tasks, `.mount` for filesystems, and `.target` for groups of units.

Two state ideas matter. The immediate runtime state is whether a unit is active or inactive right now. The boot state is whether a unit is enabled to start automatically at boot. A service can be running but disabled, or enabled but currently stopped. Commands that change one do not necessarily change the other.

```mermaid
flowchart TD
    UNIT["Unit file on disk"] --> ENABLE["systemctl enable - boot state"]
    ENABLE --> START["systemctl start - runtime state"]
    START --> ACTIVE["Active service"]
    ACTIVE --> JOURNAL["journalctl - structured logs"]
    ACTIVE --> STATUS["systemctl status - current state"]
```

The diagram separates the persistent boot state from the running state and shows where logs and status fit.

---

## systemctl

Purpose. `systemctl` is the primary command for inspecting and controlling systemd. It can start, stop, restart, enable, disable, mask, and reload units, show their status and dependencies, list units, and manage the system state. It replaced the older `service` and `chkconfig` commands on systemd distributions.

Syntax.

```text
systemctl [OPTION]... COMMAND [UNIT]...
```

Important commands.

- `status [UNIT]`: show the current state of a unit, including recent log lines. With no unit, show overall system status.
- `start UNIT`: start a unit immediately.
- `stop UNIT`: stop a unit immediately.
- `restart UNIT`: stop and start a unit.
- `reload UNIT`: ask a unit to reload its configuration without stopping, if it supports that.
- `try-restart UNIT`: restart only if the unit is already running.
- `enable UNIT`: configure the unit to start at boot by creating symbolic links in the appropriate target directory.
- `disable UNIT`: remove those boot links.
- `enable --now UNIT`: enable and start in one command.
- `mask UNIT`: link the unit to `/dev/null` so it cannot be started, even manually. Used to prevent a service from running.
- `unmask UNIT`: undo a mask.
- `is-active UNIT`, `is-enabled UNIT`, `is-failed UNIT`: print a state and exit status, ideal for scripts.
- `list-units [--type=service]`: list units currently loaded into memory.
- `list-unit-files`: list all installed unit files and their enablement state.
- `cat UNIT`: show the unit file and any drop-in overrides.
- `show UNIT`: print low-level properties in a parseable `key=value` form.
- `daemon-reload`: reload systemd's configuration after a unit file changes. This does not restart services.
- `edit UNIT`: open a drop-in override file for the unit.
- `get-default`, `set-default TARGET`: view or change the default boot target.
- `reboot`, `poweroff`, `halt`: change system state, requiring appropriate privileges.

Important options.

- `--type=TYPE` / `-t`: filter units by type, for example `service` or `timer`.
- `--all`: show inactive units too.
- `--no-pager`: print output directly rather than through a pager, useful in scripts.
- `-q` / `--quiet`: suppress extra output such as hints.
- `-f` / `--force`: override certain safety checks when stopping or restarting.
- `--now`: combined with enable or disable to also start or stop the unit.
- `--user`: operate on the user's systemd instance rather than the system one.
- `--failed`: list failed units.

Arguments. One or more unit names depending on the command. A unit name may be abbreviated, for example `ssh` for `ssh.service`.

Privileges. Status and listing commands are available to ordinary users. Starting, stopping, enabling, disabling, masking, and editing units require root or appropriate polkit authorization. `--user` units are managed by the current user.

Expected output (illustrative). A status listing looks like:

```text
● ssh.service - OpenBSD Secure Shell server
     Loaded: loaded (/usr/lib/systemd/system/ssh.service; enabled; preset: enabled)
     Active: active (running) since Tue 2026-11-25 09:02:11 UTC; 1h 3min ago
   Main PID: 842 (sshd)
      Tasks: 1 (limit: 1131)
     Memory: 8.5M
        CPU: 120ms
     CGroup: /system.slice/ssh.service
             └─842 "sshd: /usr/sbin/sshd -D [listener] 0 of 10-100 startups"

Nov 25 10:04:22 lab-vm sshd[1201]: Accepted publickey for student from 192.168.56.10 port 54321
```

The fields show whether the unit file is enabled at boot, the current runtime state, the main process ID, resource usage, and recent log entries.

Practical examples.

```bash
systemctl status ssh
systemctl is-active ssh
systemctl is-enabled ssh
sudo systemctl start ssh
sudo systemctl enable --now ssh
sudo systemctl restart ssh
sudo systemctl reload nginx
sudo systemctl daemon-reload
systemctl list-units --type=service --state=running
systemctl --failed
```

Before restarting a remote service such as SSH, ensure you have another way into the machine, because a failed restart can lock you out.

Common errors.

- `System has not been booted with systemd as init system (PID 1)`: you are in a container or using a non-systemd init. Use `service` or the init system's own commands.
- `Failed to start x.service: Unit x.service not found`: the unit name is wrong or the package is not installed. List units with `systemctl list-unit-files | grep name`.
- `Failed to restart ssh.service: Connection timed out` over SSH: restarting the service dropped the connection. Reconnect and check status.
- Configuration changes not taking effect after editing a unit: you forgot `systemctl daemon-reload` or a restart/reload.
- `Permission denied`: use `sudo` for state-changing commands.

Security implications. Services define what software listens and runs with which privileges, so controlling them is a core administrative and security task. Disabling unnecessary services reduces attack surface. Masking a unit is stronger than disabling it because it prevents manual starts too, which is useful for hardening a lab image. Attackers often stop security agents or add malicious units to establish persistence, so monitor changes to unit files and new systemd timers. A service running as root with a vulnerable configuration is a high-value target. In authorized labs, practise with a test service rather than critical infrastructure, and snapshot the VM first.

Verification. Confirm runtime state with `systemctl is-active UNIT` and boot state with `is-enabled`. Check recent logs with `journalctl -u UNIT -n 50`. Verify a service is listening on the expected address with `ss -ltnp`. After editing a unit, run `systemctl cat UNIT` to see the effective configuration including drop-ins.

Related commands. `journalctl` for logs. `service` for compatibility. `systemctl list-timers` for scheduled units. `systemd-analyze` for boot performance. `ss` for listening ports. `ps` for the daemon process. `chkconfig` on older Red Hat systems.

Implementation differences. `systemctl` is specific to systemd, which is used by most major distributions but not by Alpine, many containers, or BSD. On non-systemd systems use `service`, `rcctl`, `sysrc`, or init scripts. Commands such as `enable --now` and `get-default` exist in recent systemd versions but not older ones; check `systemctl --version`. BusyBox does not include systemctl.

---

## service

Purpose. `service` is a compatibility command for starting, stopping, and querying services. On systemd distributions it is often a wrapper that translates the command into `systemctl` calls; on older SysV-init systems it runs scripts in `/etc/init.d/`. It exists to provide a stable interface across different init systems.

Syntax.

```text
service [SERVICE] [COMMAND]
service --status-all
```

Important commands and options.

- `SERVICE start`: start the service.
- `SERVICE stop`: stop it.
- `SERVICE restart`: restart it.
- `SERVICE status`: report whether it is running.
- `SERVICE reload`: reload configuration where supported.
- `SERVICE force-reload`: reload or restart if reload is unavailable.
- `--status-all`: list all services and their status on SysV-style systems.
- `--help`: display help.

Arguments. A service name followed by a command. Available names depend on installed init scripts or unit files.

Privileges. Root or `sudo` is required for state-changing commands. Status may be readable by ordinary users.

Expected output (illustrative). A status query might print:

```text
● ssh.service - OpenBSD Secure Shell server
     Active: active (running) since Tue 2026-11-25 09:02:11 UTC
```

On a SysV system the output is simpler, often just `[ OK ]` or a status string. Format depends heavily on the underlying implementation.

Practical examples.

```bash
service ssh status
sudo service ssh restart
service --status-all
sudo service nginx reload
```

On systemd systems, prefer `systemctl` directly because it gives clearer status and supports enablement controls that `service` does not.

Common errors.

- `service: unrecognized service`: the name is wrong or no init script exists.
- `Redirecting to /bin/systemctl ...`: this is informational, not an error; the wrapper is delegating to systemd.
- `service: command not found`: the system uses a different init mechanism. Check `ps -p 1` to identify PID 1.
- Changes not persisting across reboot: `service` controls runtime state only. Use `systemctl enable` or the distribution's equivalent for boot state.

Security implications. `service` provides the same power as the underlying init system, so starting or stopping a service has the same security consequences. Its limited feature set means it cannot mask units or show detailed properties, which can make hardening harder. Attackers may use `service` because it is a familiar, low-suspicion command. Monitor service state changes on sensitive hosts. Prefer `systemctl` where available for better auditability.

Verification. Confirm with the underlying system: `systemctl is-active SERVICE` on systemd, or `service SERVICE status` and `ps` elsewhere. Check the listening port with `ss -ltnp` and logs with `journalctl -u SERVICE` or `/var/log/syslog`.

Related commands. `systemctl` is the modern replacement. `chkconfig` and `update-rc.d` manage boot state on older systems. `initctl` for Upstart. `journalctl` for logs. `ss` for ports.

Implementation differences. On Debian and Ubuntu with systemd, `service` is a script that redirects to systemctl for known units. On Red Hat systems it may also redirect. On SysV systems it executes `/etc/init.d/SCRIPT`. BSD systems do not generally have `service`; they use `service` on FreeBSD with different behaviour or `rcctl` on OpenBSD. The set of available service names and output format differ widely.

---

## journalctl

Purpose. `journalctl` queries the systemd journal, a structured, indexed log store managed by systemd-journald. It can show logs for a specific unit, a time window, a priority level, or the current boot, and it can follow new entries live. It replaces much of the need to grep through plain-text logs on systemd systems.

Syntax.

```text
journalctl [OPTION]... [MATCH]...
```

Important options.

- `-u UNIT` / `--unit=UNIT`: show messages for a unit. Repeatable for multiple units.
- `-f` / `--follow`: show the most recent entries and then wait for new ones, like `tail -f`.
- `-n N` / `--lines=N`: show only the last N entries. Default is 10 when used interactively.
- `-r` / `--reverse`: show newest entries first.
- `--since TIME` and `--until TIME`: restrict to a time window. Times accept formats such as `2026-11-25 09:00`, `today`, `yesterday`, or `1 hour ago`.
- `-b [ID]` / `--boot`: restrict to a specific boot, or the current boot by default. `-b -1` refers to the previous boot.
- `-p PRIORITY` / `--priority=PRIORITY`: show messages at or above a priority, such as `emerg`, `alert`, `crit`, `err`, `warning`, `notice`, `info`, or `debug`.
- `-k` / `--dmesg`: show only kernel messages, equivalent to reading the kernel ring buffer from the journal.
- `-o FORMAT` / `--output=FORMAT`: choose output format, such as `short`, `short-precise`, `json`, `json-pretty`, `verbose`, or `cat`.
- `--no-pager`: print directly without a pager, useful in pipelines.
- `--vacuum-size=SIZE`, `--vacuum-time=TIME`, `--vacuum-files=N`: remove old journal data to reclaim space. Requires root.
- `--disk-usage`: show how much space the journal uses.
- `--rotate`: rotate the current journal file.
- `-S`, `-U`: short forms of `--since` and `--until` in newer versions.

Arguments. Optional match expressions such as `PID=1234` or `_UID=1000` in `FIELD=value` form.

Privileges. Ordinary users can read the journal but may not see all fields or other users' messages unless they are in the `systemd-journal` group or have appropriate polkit rights. Vacuuming and rotation require root.

Expected output (illustrative). A journal line looks like:

```text
Nov 25 10:04:22 lab-vm sshd[1201]: Accepted publickey for student from 192.168.56.10 port 54321 ssh2
```

Each line has a timestamp, hostname, process name and PID, and message. The `short-precise` output adds fractional seconds, which is useful for timelines.

Practical examples.

```bash
journalctl -u ssh -n 50 --no-pager
journalctl -u ssh -f
journalctl -p err -b
journalctl --since '2026-11-25 09:00' --until '2026-11-25 10:00'
journalctl -k | tail -30
journalctl -b -1 -p warning
journalctl -o json-pretty -u ssh -n 5
sudo journalctl --disk-usage
```

The `--since` and `--until` form is the right way to investigate a specific incident window. The JSON output is useful when feeding logs into a parser or a reporting script.

Common errors.

- `No journal files were found`: journald is not running, or persistent logging is disabled and there are no current-boot entries. Check `systemctl status systemd-journald`.
- Hints such as `-- Logs begin at ... --`: informational banners showing the journal's time range, not errors.
- Too much output: add `-n`, `-p`, `-u`, or a time window. Piping into `less` is also effective.
- Missing older boots: journals may be volatile and stored under `/run/log/journal` unless persistence is configured in `/etc/systemd/journald.conf`.
- A pager appearing when you expected plain output: add `--no-pager`.

Security implications. The journal is a key evidence source. It records authentication events, service failures, and kernel messages, which supports detection and incident response. Because journald can store structured metadata such as PID, UID, and cgroup, it is richer than plain-text logs. Attackers may try to clear or tamper with logs; forwarding journals to a remote server makes that harder. Note that local journal entries can still be deleted by root, so absence of evidence is not proof. Sensitive data may appear in log messages, so restrict access to journal files and protect exported logs. In labs, practise querying authentication failures and service restarts to learn the patterns.

Verification. Cross-check with `systemctl status UNIT`, which shows the same recent entries. Compare with plain-text logs in `/var/log` where they exist. Use `-o verbose` to see all metadata fields for a specific entry. Confirm time windows with `date` and with `uptime -s`.

Related commands. `systemctl status` for per-unit logs. `dmesg` for the kernel ring buffer. `tail -f /var/log/syslog` on systems with plain-text logging. `loginctl` for sessions. `logger` to generate a test log entry. `journald.conf` for configuration.

Implementation differences. `journalctl` is part of systemd and does not exist on non-systemd systems, where `tail`, `grep`, `rsyslog`, or `syslog-ng` are used instead. Options such as `--vacuum-files`, `-S`/`-U`, and some output formats depend on systemd version. BusyBox does not include journalctl. Check `journalctl --version` before relying on newer options.

---

## Cross-cutting notes for this group

Runtime state versus boot state. `systemctl start` affects only the current boot; `systemctl enable` affects future boots. Use `enable --now` when you want both. Verify each separately with `is-active` and `is-enabled`.

Diagnosis order. When a service fails, check `systemctl status UNIT` for the immediate error, then `journalctl -u UNIT -n 100` for context, then `ss -ltnp` to see whether it is listening, and finally the unit file with `systemctl cat UNIT`. This order moves from symptom to configuration.

Changing unit files. After editing a unit or a drop-in, run `sudo systemctl daemon-reload`, then restart or reload the service. Forgetting this is the most common reason changes appear not to apply.

Authorized-lab framing. Stopping or masking services can break remote access. Practise in a personal VM with a harmless test service, take a snapshot first, and ensure console access is available. Do not modify services on production or third-party systems.

## Related commands

- [[Process-Info-top-htop-ps-lsof-vmstat-iostat-dmesg]] for the daemon processes and kernel messages behind services.
- [[Network-ip-ss-ping-traceroute-tracepath]] for checking listening sockets with `ss`.
- [[Text-Viewing-cat-less-head-tail]] for paging log output.
- [[User-Management-Commands]] for service accounts that units run as.

## References

- [systemd documentation: systemctl](https://www.freedesktop.org/software/systemd/man/latest/systemctl.html) — systemd project, current. Accessed 2026-11-25.
- [systemd documentation: journalctl](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html) — systemd project, current. Accessed 2026-11-25.
- [systemd documentation: systemd.service](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html) — systemd project, current. Accessed 2026-11-25.
- [Red Hat documentation: managing services with systemd](https://docs.redhat.com/) — Red Hat, current. Accessed 2026-11-25.
- [Ubuntu documentation: systemd essentials](https://documentation.ubuntu.com/server/) — Canonical, current. Accessed 2026-11-25.
- [Linux man-pages: service(8)](https://man7.org/linux/man-pages/man8/service.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [systemd documentation: journald.conf](https://www.freedesktop.org/software/systemd/man/latest/journald.conf.html) — systemd project, current. Accessed 2026-11-25.
- [Linux man-pages: syslog(3)](https://man7.org/linux/man-pages/man3/syslog.3.html) — Linux man-pages project, current. Accessed 2026-11-25.
