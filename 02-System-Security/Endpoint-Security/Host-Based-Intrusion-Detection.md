---
title: Host-Based Intrusion Detection
aliases:
  - HIDS
  - Host Intrusion Detection
tags:
  - system-security
  - endpoint-security
  - ids
  - file-integrity
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Host-Based Intrusion Detection

> [!info]+ Key idea
>
> A Host-Based Intrusion Detection System (HIDS) is software on a single machine that looks for signs of intrusion by watching files, logs, and system state. It is detective rather than preventive: its job is to notice suspicious change and produce a useful alert, not necessarily to block it.

This note explains HIDS concepts, file integrity monitoring (FIM), log-based detection, and the OSSEC/Wazuh family as a concrete open-source example. It also shows how to run a small manual integrity check so you understand what FIM does under the hood. [[Host-Based-Firewalls]] covers the complementary preventive control.

---

## What makes HIDS different

An intrusion detection system (IDS) examines activity for signs of attack. A network-based IDS watches traffic on the wire; a HIDS watches the host itself.

That difference gives HIDS abilities a network sensor lacks:

- It can see local actions that never cross the network, such as a new local account or a changed system binary.
- It can operate on encrypted traffic because it observes the process and file effects, not the packets.
- It can use host context: which user, which process, and which configuration file changed.

It also gives HIDS limitations:

- It only sees the hosts where it is installed.
- A privileged attacker can sometimes disable it or alter its logs.
- It consumes local CPU, disk, and log volume.
- It must be tuned per operating system and role.

> [!note]+ HIDS versus EDR
>
> The categories overlap. HIDS traditionally emphasises file integrity and log analysis; EDR emphasises behavioural telemetry and response. Many EDR products include FIM, and many HIDS products can trigger responses. The distinction is useful for learning but not a rigid product taxonomy.

---

## Core HIDS components

A typical HIDS has four parts.

1. Collectors: agents or scripts that read log files, check file hashes, and inspect system state such as open ports, running processes, and installed packages.
2. Analysis engine: compares collected data against rules, baselines, and signatures. Rules may look for specific log patterns or unexpected changes.
3. Alerting and reporting: produces notifications, writes events to a local log, and may forward them to a central server.
4. Management: a server or console that holds policy, receives events from many agents, and provides a search and reporting interface.

Some deployments are agentless, reading logs over the network or polling configuration. Agentless designs are easier to deploy on devices where software cannot be installed, but they have less visibility into local process and file activity.

```mermaid
flowchart TD
    subgraph H["Monitored host"]
        F["Files and directories to watch"]
        L["OS and application logs"]
        S["System state: users, ports, processes"]
        A["HIDS agent: collectors and rules"]
        F --> A
        L --> A
        S --> A
        DB[("Local event queue")]
        A --> DB
    end
    DB --> SRV["Central HIDS server"]
    SRV --> AN["Analysis and rule engine"]
    AN --> AL["Alerts and reports"]
    AL --> OP["Operator triage"]
```

Reading the diagram: the agent gathers three kinds of input, buffers events locally, and forwards them to a server where analysis produces alerts. The local queue matters: if the host is disconnected, events wait rather than vanish, up to a limit.

---

## File integrity monitoring

File integrity monitoring (FIM) is the practice of checking whether important files have changed. It is one of the oldest and most reliable HIDS techniques because many attacks leave a file artefact: a modified system binary, a new startup script, a changed configuration file, or a web shell.

### What FIM checks

- A hash (a cryptographic fingerprint, commonly SHA-256) of each watched file. A changed hash means the content changed.
- Metadata such as owner, permissions, size, and modification time.
- Presence or absence of files in watched directories.
- Sometimes extended attributes and access-control lists.

### How a baseline is built

1. Define the scope: which files and directories matter. Watching everything is expensive; focus on system binaries, configuration, startup locations, and application code.
2. Establish a trusted baseline: compute hashes on a known-clean system, ideally immediately after installation and patching.
3. Store the baseline elsewhere, so an attacker cannot modify it on the monitored host.
4. Recompute and compare on a schedule or in real time, then alert on differences.

### Legitimate change versus attack

The hardest part of FIM is not hashing; it is interpreting change. A package update legitimately changes hundreds of files. A developer legitimately edits code. Good FIM practice therefore includes:

- Maintenance windows during which changes are expected.
- Integration with the patch process so updates refresh the baseline.
- Clear ownership of each watched path.
- Severity based on sensitivity: a change to `/etc/passwd` or a web root matters more than a change to a log file.

> [!important]+ FIM detects change, not intent
>
> A changed hash does not prove an attack, and an unchanged hash does not prove safety. Memory-only attacks and misuse of existing accounts leave no file change. FIM is one signal among several.

---

## Log-based detection

The second pillar of HIDS is analysing logs. Operating systems and applications record events that can reveal intrusion.

Common log sources on Linux include:

- `/var/log/auth.log` or `/var/log/secure` for authentication (distribution-dependent).
- `/var/log/syslog` or the systemd journal for general system messages.
- auditd logs under `/var/log/audit/` when audit rules are configured.
- Application logs such as web server access logs.

On Windows, HIDS-style analysis uses the Security, System, and Application event logs, plus Sysmon if installed ([[Sysmon]], [[Windows-Event-Logs]]).

Detection rules look for patterns such as:

- Repeated failed logons from one source.
- A successful logon shortly after many failures.
- Use of a privileged account at an unusual time.
- A service or scheduled task created unexpectedly.
- Log clearing or service termination, which may indicate anti-forensics.

The rules are only as good as the logging configuration. If process command lines or audit rules are not enabled, the corresponding detections cannot fire. [[Host-Logging]] explains how to configure the underlying sources.

---

## OSSEC and Wazuh concepts

OSSEC is an open-source HIDS project that provides log analysis, file integrity monitoring, rootkit detection, and alerts. Wazuh began as a fork of OSSEC and grew into a broader platform with EDR-like features, vulnerability detection, and a web interface. Both are widely used as learning platforms because they are free and well documented.

Concepts shared by the family:

- An agent runs on the monitored host and collects security events.
- A manager or server receives events, applies rules, and stores alerts.
- Rules are written in XML and match patterns in decoded log messages.
- File integrity is handled by a syscheck component that records file hashes and attributes.
- Rootcheck or similar modules look for signs of rootkits, such as hidden processes or suspicious files.
- Active response can run a script when a rule matches, for example blocking an address temporarily.

> [!warning+] Active response is powerful
>
> An active-response script can change firewall rules or kill processes. Test it in an isolated lab first; a poorly written rule can block legitimate traffic. Keep a console session open when testing remote firewall changes so you can roll them back.

Assumed OS for the commands below: Ubuntu 24.04 LTS with a Wazuh agent installed. Package paths and service names differ between OSSEC and Wazuh and across versions, so verify with your installed documentation.

### Check agent status

```bash
# Check the Wazuh agent service through systemd
systemctl status wazuh-agent --no-pager | head -n 12

# Older or alternative installations use a control script
sudo /var/ossec/bin/wazuh-control status
```

- `systemctl status` confirms the service is loaded and running.
- `--no-pager` avoids an interactive pager.
- `head -n 12` keeps output short.
- The control script prints the status of individual agent daemons, which is useful when the overall service is running but a component has failed.

Illustrative output (lab VM):

```text
● wazuh-agent.service - Wazuh agent
     Loaded: loaded (/etc/systemd/system/wazuh-agent.service; enabled)
     Active: active (running) since Mon 2026-11-23 07:55:10 UTC; 3h ago
wazuh-logcollector is running...
wazuh-syscheckd is running...
wazuh-agentd is running...
```

Possible errors: `Unit wazuh-agent.service could not be found` means the package is not installed or the service has a different name; `wazuh-syscheckd is not running` means file integrity monitoring is not active. Security implication: an agent that is running but whose log collector or syscheck daemon has stopped is effectively blind. Verification: confirm all key daemons report running, then generate a test event and check that it appears at the manager.

### Read local agent logs

```bash
# Watch the agent log for startup and connection problems
sudo tail -f /var/ossec/logs/ossec.log
```

Purpose: `tail -f` follows the end of a file as new lines are written, which is ideal for watching an agent connect. Privileges: root, because log files are protected. Expected output: lines showing the agent connecting to the manager and receiving configuration. Possible errors: `cannot open file` means the path is wrong for your version; connection-refused lines mean the manager address or firewall is wrong. Verification: press Ctrl+C to stop following, then confirm a recent successful connection line.

---

## Practical: a manual integrity baseline

You do not need a full HIDS to understand FIM. The commands below create a simple baseline of important directories and compare it later. This is a teaching exercise, not a replacement for a real product.

```bash
# 1. Create a lab working directory
mkdir -p /tmp/lab-fim

# 2. Record hashes of a small, known set of system files
sha256sum /etc/passwd /etc/hosts /etc/ssh/sshd_config 2>/dev/null \
    > /tmp/lab-fim/baseline.sha256

# 3. Display the baseline so you can see its structure
cat /tmp/lab-fim/baseline.sha256

# 4. Later, verify the files against the stored hashes
sha256sum --check /tmp/lab-fim/baseline.sha256
```

Line-by-line explanation:

- Line 2 creates a temporary directory for the lab files.
- Line 5 computes SHA-256 hashes with `sha256sum`. The listed files are common configuration files; `2>/dev/null` hides errors for files that do not exist on a given distribution. The `>` operator redirects output into the baseline file. The backslash continues the command on the next line.
- Line 8 prints the baseline. Each line contains a 64-character hash, two spaces, and the file path.
- Line 11 re-reads the stored lines and recomputes each hash. `OK` means unchanged; `FAILED` means the file differs.

Illustrative output (lab VM):

```text
a3f5c...  /etc/passwd
b7d1e...  /etc/hosts
911ca...  /etc/ssh/sshd_config
```

After a legitimate change:

```text
/etc/passwd: FAILED
sha256sum: WARNING: 1 computed checksum did NOT match
```

Possible errors: `No such file or directory` means a watched file was removed, which is itself an alert-worthy change; permission errors mean the reading user cannot access a file. Security implication: store the baseline off-host, because an attacker who can edit the baseline can hide their changes. Verification: make a harmless change to a copy of a file in `/tmp`, confirm `FAILED`, then restore the original.

> [!warning]+ Do not modify real system configuration for this exercise
>
> Create a test file under `/tmp` and include it in the baseline instead of editing `/etc/passwd`. The example above only reads system files; never alter them to test FIM on a machine you care about.

---

## Alerts: making them useful

An alert is only valuable if someone can act on it. A good HIDS alert contains:

- What changed or what pattern matched, stated plainly.
- Which host, file, user, and process were involved.
- When it happened, with a trustworthy timestamp.
- The rule that fired and its severity.
- Recommended next steps and links to related events.

Alert fatigue is the main operational failure. Reduce it by:

- Tuning noisy rules rather than ignoring alerts.
- Grouping related events into one incident.
- Suppressing expected changes during maintenance windows.
- Assigning owners to watched paths so changes can be validated quickly.

---

## Limitations and common mistakes

- Watching too much. Broad FIM scopes create noise and performance problems.
- Storing baselines on the monitored host. This lets an attacker rewrite the evidence.
- Assuming HIDS prevents attacks. Unless active response is configured and tested, it only reports.
- Ignoring agent health. A stopped agent produces no alerts, which looks like safety.
- Treating every change as malicious. Legitimate administration is the majority of changes.
- Forgetting time synchronisation. Cross-host correlation fails with skewed clocks.

---

## Advanced considerations

- Real-time versus scheduled FIM: real-time detection gives speed but costs resources; scheduled checks are cheaper but leave a window. Choose per directory.
- Rootkit detection: tools look for hidden processes, modified kernel modules, and suspicious library injections. A kernel-level rootkit can defeat a user-space detector, so secure boot and kernel protections matter.
- Central correlation: HIDS events combined with EDR telemetry give both file-change context and behavioural context.
- Compliance mapping: FIM and log review map to several CIS Controls and to requirements in many standards; see `12-Security-Standards-and-Frameworks/` as path text.
- Performance tuning: exclude high-churn directories such as caches and temporary folders from FIM, but document each exclusion.
- Tamper resistance: protect the agent's own files and services, and alert when the agent stops reporting.

---

## Where to go next

Continue with [[Host-Based-Firewalls]] for the preventive counterpart, [[Host-Logging]] for the event sources HIDS consumes, [[Rootkit-Detection]] for deeper stealth techniques, . Wazuh and OSSEC may receive dedicated notes in a later part of the series; until then use their official documentation. Module 8 labs give hands-on practice.

---

## References

- [Wazuh documentation](https://documentation.wazuh.com/) — Wazuh, current. Accessed 2026-11-23.
- [Wazuh official website](https://www.wazuh.com/) — Wazuh, current. Accessed 2026-11-23.
- [auditd(8) manual page](https://man7.org/linux/man-pages/man8/auditd.8.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [NIST SP 800-61 Revision 2: Computer Security Incident Handling Guide](https://csrc.nist.gov/pubs/sp/800/61/r2/final) — National Institute of Standards and Technology, 2012. Accessed 2026-11-23.
- [CIS Controls Version 8](https://www.cisecurity.org/controls/v8) — Center for Internet Security, 2021. Accessed 2026-11-23.
- [auditd.conf(5) manual page](https://man7.org/linux/man-pages/man5/auditd.conf.5.html) — Linux man-pages project, current. Accessed 2026-11-23.
