---
title: CIS Control 8 — Audit Log Management
module: Security Standards and Frameworks
category: CIS Controls
difficulty: Intermediate
tags:
  - cis-control-08
  - audit-logs
  - siem
  - log-retention
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.cisecurity.org/controls/cis-controls-list
  - https://www.cisecurity.org/controls/v8-1
---

# CIS Control 8: Audit Log Management

> [!info]+ Key idea
>
> CIS Control 8 asks an organization to collect, alert on, review, and retain audit logs of events that help detect, understand, or recover from an attack. Logs turn activity into evidence.

## Purpose and scope

The official description of Control 8 asks the organization to collect, alert, review, and retain audit logs of events that could help detect, understand, or recover from an attack.

The Control covers four verbs. Collect means gathering events from systems. Alert means generating a notification when a rule matches. Review means having people examine the results. Retain means keeping logs for a defined period.

Logs are the raw material of investigation. Without them, an incident response team cannot tell what happened, when it started, or what data was touched. Logs also support compliance and troubleshooting.

## Threat scenarios

1. An attacker uses stolen credentials. No authentication logs are collected, so the login looks normal.
2. Logs exist only on each local host. The attacker deletes them after gaining access.
3. A suspicious event occurs, but nobody reviews alerts for weeks.
4. Logs are collected but retention is seven days. An investigation starts on day thirty.
5. Time synchronization is wrong, so events from different systems cannot be ordered.

Control 8 addresses these paths through centralized collection, alerting, review, and retention.

## Log sources

A useful log program covers several sources.

- Operating system security and authentication logs.
- Application logs.
- Network device and firewall logs.
- Cloud control plane logs.
- Database access logs.
- Endpoint detection logs.
- Identity provider logs.
- DNS and web proxy logs.

The asset inventory from Control 1 and software inventory from Control 2 define where logs should come from. A source that is absent from the inventory will also be absent from the log program.

```mermaid
flowchart TD
  A["Log sources"] --> B["Collection agents"]
  B --> C["Central log store"]
  C --> D["Normalization"]
  D --> E["Alert rules"]
  E --> F["Review queue"]
  F --> G["Investigation"]
  C --> H["Retention and archival"]
  H --> I["Audit evidence"]
```

The diagram shows two outputs from the central store. One path leads to alerts and review. The other leads to retention and evidence. Both matter.

## Technical requirements

The official safeguards group into themes. The table describes them in original words.

| Theme | Requirement in original words | Typical evidence |
|---|---|---|
| Establish | Define a log management process | Approved procedure |
| Collect | Collect logs from in-scope sources | Forwarder configuration |
| Protect | Protect logs from alteration | Access control and immutability |
| Review | Review logs on a schedule | Review record |
| Alert | Generate alerts for key events | Rule export and sample alerts |
| Retain | Retain logs for a defined period | Retention policy |
| Synchronize | Synchronize system time | NTP configuration |

The official document supplies numeric identifiers. This note does not reproduce them.

### Useful event categories

A log program should prioritize events that reveal attack behavior.

- Authentication success and failure.
- Account creation and privilege change.
- Process creation on endpoints.
- File access on sensitive stores.
- Configuration changes.
- Network connections to unusual destinations.
- Malware detections.
- Backup and restore activity.

Collecting everything without a plan creates cost and noise. Start with high-value events and expand.

## Implementation steps

1. Define the log use cases.
2. List in-scope sources from the asset inventory.
3. Select a central store and retention period.
4. Configure time synchronization across all sources.
5. Deploy collection agents or forwarding rules.
6. Normalize fields such as time, host, user, and event type.
7. Build a small set of high-value alerts.
8. Create a review schedule and assign analysts.
9. Protect the store with restricted write access.
10. Test retrieval of logs from the retention period.

Step 4 is often forgotten. Without synchronized time, an analyst cannot reconstruct an attack sequence.

## Tools

| Tool category | Example | Role |
|---|---|---|
| System logging | syslog, rsyslog, journald | Collect operating system events |
| Windows logging | Event Forwarding, Windows Event Log | Collect Windows events |
| Central store | SIEM or log platform | Store and search events |
| Endpoint telemetry | Sysmon, osquery | Add process detail |
| Time synchronization | NTP or chrony | Align timestamps |
| Alerting | SIEM rules, Sigma rules | Detect patterns |

## Linux implementation

The following Bash script checks that time synchronization is active and that the systemd journal is receiving Recent boot events on a Linux lab host.

```bash
#!/usr/bin/env bash
# Check log readiness on a Linux lab host.
set -uo pipefail

printf 'time_sync_status: '
if command -v timedatectl >/dev/null 2>&1; then
  timedatectl show -p NTPSynchronized --value 2>/dev/null || printf 'unknown'
else
  printf 'timedatectl unavailable'
fi
printf '\n'

printf 'journal_entries_last_boot: '
journalctl -b --no-pager 2>/dev/null | wc -l

printf 'recent_auth_events:\n'
journalctl -b --no-pager -u ssh.service 2>/dev/null | tail -n 5 || printf 'ssh unit not present\n'
```

Purpose. The script verifies two prerequisites for useful logs: synchronized time and a working journal. Prerequisites. A Linux lab host with systemd. Dependencies. `timedatectl`, `journalctl`, `wc`, `tail`. Installation. Save and mark executable. Explanation. `timedatectl show -p NTPSynchronized` reports whether time is synchronized. `journalctl -b` shows the current boot. The last lines from the SSH unit give sample events. Execution. Run `./check_logs.sh`. Expected output. A sync status line, a count of journal entries, and up to five SSH lines. Error handling. `set -uo pipefail` avoids unset-variable crashes. Fallback messages cover missing tools. Security considerations. The output may include usernames and IP addresses. Store it access-controlled. Limitations. The script does not verify forwarding to a central store. Validation. Stop the time service in the lab and confirm the status changes. Code status: NOT_TESTED.

## Windows implementation

PowerShell can query event logs and check the time service.

```powershell
# Check Windows event log readiness on a lab host.
Get-Service -Name W32Time | Select-Object Name, Status, StartType | Format-Table -AutoSize
Get-WinEvent -LogName Security -MaxEvents 5 -ErrorAction SilentlyContinue |
  Select-Object TimeCreated, Id, ProviderName |
  Format-Table -AutoSize
```

Run with rights to read the Security log. If access is denied, the `ErrorAction` suppresses the error and no rows appear. Use this as a readiness check, not as a full log review.

## Cloud implementation

Cloud control plane logs record who changed what. A synthetic log config follows.

```json
{
  "log_source": "control_plane",
  "scope": "synthetic-lab-account",
  "events": ["authentication", "configuration_change", "key_creation"],
  "retention_days": 365,
  "destination": "central-log-store",
  "immutable": true
}
```

Use real provider settings in production. Keep credentials out of the file.

## Verification and monitoring

Verification asks whether the expected sources are sending logs and whether the logs are searchable after retention. A useful test generates a known event, such as a failed login, and confirms it appears centrally.

Monitoring should cover three health checks.

1. A source stops sending logs.
2. Alert rules generate no events for an extended period.
3. Retention storage reaches its limit.

A quiet SIEM is not necessarily healthy. It may be blind.

> [!warning]+ Logs contain sensitive data
>
> Application logs may include personal data or secrets. Restrict access, mask sensitive fields, and apply the retention rules from Control 3.

## Common mistakes

- Collecting logs without reviewing them.
- Using local logs only.
- Ignoring time synchronization.
- Keeping logs too briefly.
- Alerting on every event and creating alert fatigue.
- Allowing administrators to delete their own logs.

## Limitations

Logs show events, not intent. A valid action may still be malicious. Correlation with other Controls improves interpretation. Control 13 adds network context and Control 17 adds investigative process.

## Related controls

Control 1 defines log sources. Control 3 governs sensitive data inside logs. Control 7 records remediation. Control 13 provides network monitoring. Control 17 uses logs during response.

Read [[13-Control-05-Access-Control-Management]], [[15-Control-07-Continuous-Monitoring]], [[21-Control-13-Data-Recovery]], and [[20-Control-12-Boundary-Protection]] in this domain.

## Advanced log operations

### Designing alert rules

A good alert rule has a clear question, a defined threshold, and an owner. A rule that says "detect suspicious activity" is not usable. A rule that says "alert when a privileged account logs in from an address outside the approved range" is testable.

A synthetic rule record follows.

```json
{
  "rule": "privileged_login_outside_range",
  "source": "identity_log",
  "condition": "group=admin AND address NOT IN approved_ranges",
  "severity": "high",
  "owner": "security-operations",
  "test_event": "synthetic admin login from lab range"
}
```

Values are synthetic. Use real fields for production systems.

### Alert fatigue

Too many alerts destroy value. Analysts begin to ignore the queue. A program should measure how many alerts are True positives and tune rules that waste time. A rule with a low true-positive rate should be changed or removed.

Tuning is not the same as disabling. A noisy rule may need a narrower condition or a higher threshold. Record the change and the reason.

### Time synchronization

Correlation depends on time. If one host is five minutes ahead, an analyst cannot order events correctly. Use a reliable time source on every system. Monitor synchronization status as part of log health.

### Retention tiers

Not all logs need the same retention. Security events may need a year. Routine operational events may need thirty days. Define tiers and apply them in the central store.

NIST SP 800-92 provides guidance on log management. Use the official document for exact recommendations. This note explains the concept in original words.

### Privacy and sensitive data

Logs may contain personal data. Control 3 applies. Mask values where possible. Restrict access to log stores. Document the retention reason. A log program that ignores privacy creates new risk while reducing old risk.

## References

- [The 18 CIS Critical Security Controls](https://www.cisecurity.org/controls/cis-controls-list) — Center for Internet Security. Accessed 2026-11-27.
- [CIS Controls Version 8.1](https://www.cisecurity.org/controls/v8-1) — Center for Internet Security. Accessed 2026-11-27.
- [NIST SP 800-92](https://csrc.nist.gov/pubs/sp/800/92/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [Microsoft Windows Event Log documentation](https://learn.microsoft.com/en-us/windows/win32/eventlog/event-logging) — Microsoft. Accessed 2026-11-27.
- [systemd journalctl documentation](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html) — systemd. Accessed 2026-11-27.
- [Sigma project](https://sigmahq.io/) — Sigma. Accessed 2026-11-27.
