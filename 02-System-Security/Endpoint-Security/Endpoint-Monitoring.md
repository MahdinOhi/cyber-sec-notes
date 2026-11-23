---
title: Endpoint Monitoring
aliases:
  - Endpoint Monitoring Architecture
  - Endpoint SOC Monitoring
tags:
  - system-security
  - endpoint-security
  - monitoring
  - soc
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Endpoint Monitoring

> [!info]+ Key idea
>
> Endpoint monitoring turns raw host telemetry into a small number of actionable alerts and a searchable evidence store. It is a pipeline: collect, normalise, baseline, correlate, alert, and investigate — with dashboards for humans and retention rules that keep evidence long enough to be useful.

## What endpoint monitoring adds

Collection ([[Endpoint-Telemetry]]) produces events. Detection ([[Signature-Based-Detection]], [[Heuristic-Detection]], [[Behavioral-Detection]]) produces verdicts. Monitoring is the operational layer that keeps the pipeline healthy, decides which verdicts become alerts, gives analysts a view across the whole estate, and preserves data for later investigation. It is the difference between "Sysmon is installed" and "we noticed the intrusion at 02:14 and had the evidence to act."

> [!note]+ De-duplication
>
> Log forwarding, rotation, and retention mechanics are covered in [[Host-Logging]] and Module 2's [[Logging-and-Auditing]]. This note focuses on the monitoring system: architecture, alerting, dashboards, baselines, correlation, and SOC integration. SIEM and SOC concepts are introduced here in words; detailed lab procedures belong to Module 8.

## Monitoring architecture

```mermaid
flowchart LR
    subgraph Hosts["Endpoints"]
        H1["Agent: Defender, EDR, Sysmon, auditd"]
    end
    subgraph Collect["Collection layer"]
        C1["Forwarder / syslog / WEF"] --> C2["Ingest and queue"]
    end
    subgraph Platform["Analysis platform"]
        N["Normalise fields to common schema"] --> B["Baseline and enrich"]
        B --> R["Correlation and detection rules"]
        R --> A["Alerting and case management"]
        R --> D["Dashboards and searches"]
        S[("Hot store: days to weeks")]
        W[("Warm/cold store: months")]
    end
    H1 --> C1
    C2 --> N
    N --> S
    S --> W
    A --> SOC["SOC analysts"]
    D --> SOC
    SOC -->|"tuning, hunts"| R
```

The stages are:

1. Collection: agents on each endpoint emit events. Health monitoring here is critical — a silent agent must be detected as an anomaly, not treated as a quiet host.
2. Ingest and queue: a buffer absorbs bursts and survives short outages. Backpressure should be visible, not silent.
3. Normalisation: map vendor-specific field names into one schema so a rule works across sources (see [[Endpoint-Telemetry]]).
4. Baseline and enrichment: add context such as asset criticality, user role, software inventory, and typical behaviour per host.
5. Correlation and detection: rules and analytics combine events across hosts and time.
6. Alerting and case management: produce actionable alerts with evidence, assign owners, and track status.
7. Dashboards and search: give analysts both a summary view and the ability to pivot into raw events.

The feedback arrow matters: tuning rules and running hunts changes the detection layer, which changes what gets collected. Monitoring is a loop.

## Alerting

An alert is a notification that a detection fired. Good alerting follows a few principles:

- Alert on evidence, also include the events, process tree, user, host, and rule that triggered it. An alert without context costs more analyst time than it saves.
- Prioritise by impact and confidence. A high-confidence signal on a domain controller outranks a low-confidence signal on a test VM. Asset criticality and user privilege should be part of the score.
- Deduplicate. A single ransomware event can generate thousands of file-write detections; group them into one incident with a count.
- Suppress with care. Every suppression is a blind spot; require an owner, a reason, and a review date (see [[Behavioral-Detection]] on false positives).
- Measure. Track alert volume, true-positive rate, mean time to triage, and the proportion of alerts that reach a decision. A rule with no true positives after a quarter is a candidate for retirement, not eternal trust.

Tiered response is typical: tier 1 triages and filters, tier 2 investigates and scopes, and a threat hunter or incident responder handles confirmed intrusions. The handoff is described in [[Endpoint-Security-Incident-Response]].

## Dashboards

Dashboards answer recurring questions at a glance:

- Fleet health: how many agents are reporting, when each last sent data, signature and engine versions, and firewall state.
- Protection posture: percentage of hosts with real-time protection, tamper protection, disk encryption, and current patches.
- Alert overview: counts by severity, by rule, by host, and trend over time.
- Threat landscape: top detections, newly observed executables, and persistence changes.
- Coverage: which hosts are missing a data source, for example Sysmon or PowerShell script-block logging.

A dashboard that no one acts on is decoration. Each panel should map to a decision: if this number changes, someone does something.

## Baselining

A baseline is a description of normal: which processes usually run on a host, which accounts normally log on, which destinations are typical, and how much data usually moves. Baselines turn vague anomalies into measurable deviations.

Practical baselining approaches:

- Per-host baselines: what is normal for this specific server? A print server and a developer laptop have different process sets.
- Peer-group baselines: compare hosts of the same role. One web server behaving unlike its peers is interesting.
- Time-based baselines: a maintenance window on Sunday at 02:00 is normal then and suspicious on Tuesday at 14:00.
- Inventory-based baselines: a list of approved software and autostart entries ([[Persistence-Detection]]) makes "new binary" detectable.

Baselines need a learning period, must be rebuilt after major software changes, and should be treated as hints rather than truth. An attacker who stays inside the baseline can avoid anomaly detection — another reason to use multiple detection methods.

## Retention and storage tiers

Retention is a cost/risk decision. Guidance to consider:

- Hot storage (days to weeks): fast search for active investigations and dashboards.
- Warm or cold storage (months): cheaper, slower, used for retrospective hunting when an intrusion is discovered late.
- Legal and regulatory requirements may impose minimum periods; check the relevant policy rather than guessing.
- Integrity matters: logs should be written to storage the endpoint cannot modify, with access logging of who queried them.

The cost of retention scales with telemetry volume, which is why [[Endpoint-Telemetry]] argues for collecting deliberately.

## Correlation

Correlation joins events that individually mean little. Examples:

- A failed logon, a successful logon from the same source, and a new service installation on the target within ten minutes.
- The same rare executable on five hosts within an hour, each followed by a DNS query to the same domain.
- A PowerShell script-block event (4104, [[Windows-Event-Logs]]) followed by a Sysmon process-creation event ([[Sysmon]]) whose command line matches part of the script.

Correlation needs synchronised clocks and consistent identity fields. Without those, events from different hosts cannot be reliably ordered or attributed to one user.

## SOC integration

A Security Operations Centre (SOC) is the team and tooling that watches alerts continuously. Endpoint monitoring integrates with a SOC through:

- Alert forwarding into case management with a consistent schema and priority.
- Enrichment from asset inventory, identity systems, vulnerability data, and threat intelligence.
- Playbooks that define what a tier-1 analyst does for each alert type.
- Escalation to incident response when an alert is confirmed ([[Endpoint-Security-Incident-Response]]).
- Feedback of confirmed false positives and new indicators into detection rules.

Other domains such as `03-Network-Security/` and `09-Digital-Forensics/` contribute network and forensic context; they are described here as paths because those vault sections are not yet written.

## A PowerShell endpoint monitoring check script

The script below gathers health and posture data from the local Windows host and prints a compact report. It is read-only, uses only standard cmdlets, and contains no real credentials or host-specific secrets. Run it in a lab first.

```powershell
# endpoint_monitoring_check.ps1 — read-only Windows endpoint posture check
# Usage (elevated PowerShell): .\endpoint_monitoring_check.ps1
# Purpose: produce a consistent, timestamped health report for one endpoint.
$ErrorActionPreference = 'SilentlyContinue'   # 1

$report = [ordered]@{}                        # 2
$report['TimeUTC'] = (Get-Date).ToUniversalTime().ToString('o')  # 3
$report['Host']    = $env:COMPUTERNAME        # 4
$report['User']    = [Security.Principal.WindowsIdentity]::GetCurrent().Name  # 5

$os = Get-CimInstance Win32_OperatingSystem   # 6
$report['OS'] = $os.Caption                   # 7

# --- Agent and protection health -------------------------------------------
$svc = Get-Service -Name 'Sysmon64','Sense' -ErrorAction SilentlyContinue  # 8
foreach ($name in 'Sysmon64','Sense') {       # 9
    $s = $svc | Where-Object Name -eq $name
    $report[$name] = if ($s) { $s.Status } else { 'Not installed' }  # 10
}

$mp = Get-MpComputerStatus                    # 11
if ($mp) {
    $report['DefenderRealTime'] = $mp.RealTimeProtectionEnabled  # 12
    $report['SignatureAgeDays'] = $mp.AntivirusSignatureAge      # 13
} else {
    $report['DefenderRealTime'] = 'Module unavailable'           # 14
    $report['SignatureAgeDays'] = 'n/a'
}

# --- Posture checks ---------------------------------------------------------
$fp = Get-NetFirewallProfile                  # 15
$report['FirewallProfiles'] = ($fp | ForEach-Object {
    "$($_.Name)=$($_.Enabled)"
}) -join ', '                                 # 16

$auto = Get-CimInstance Win32_StartupCommand  # 17
$report['AutostartCount'] = @($auto).Count    # 18

$log = Get-WinEvent -ListLog 'Microsoft-Windows-Sysmon/Operational'  # 19
$report['SysmonLogEnabled'] = if ($log) { $log.IsEnabled } else { $false }  # 20

# --- Output -----------------------------------------------------------------
$report.GetEnumerator() | ForEach-Object {    # 21
    '{0,-24} {1}' -f $_.Key, $_.Value         # 22
}
```

Line explanations:

1. Silently continues on non-terminating errors so a missing service does not stop the report — but note this also hides errors you may want to see; remove it while troubleshooting.
2. Creates an ordered map so output order is predictable.
3–5. Records UTC time, host name, and the current user from the Windows identity API.
6–7. Reads the operating-system caption with CIM.
8. Fetches Sysmon and the Defender for Endpoint sensor service in one call.
9–10. Loops over the two expected service names and records their status or `Not installed`.
11–14. Reads Defender status; if the module is unavailable (common with a third-party AV), records an explicit message instead of failing.
15–16. Reads all three firewall profiles and formats them as `Domain=True, Private=True, ...`.
17–18. Counts autostart entries as a simple posture indicator; a sudden jump is worth investigating ([[Persistence-Detection]]).
19–20. Confirms the Sysmon Operational log exists and is enabled.
21–22. Prints each key/value pair with aligned columns.

Required privileges: standard user for most checks; elevated PowerShell gives complete Defender and Security-log detail. Expected output (illustrative):

```text
TimeUTC                  2026-11-23T10:30:00.0000000Z
Host                     LAB-WIN-01
User                     LAB-WIN-01\labuser
OS                       Windows 11 Pro
Sysmon64                 Running
Sense                    Not installed
DefenderRealTime         True
SignatureAgeDays         0
FirewallProfiles         Domain=True, Private=True, Public=True
AutostartCount           34
SysmonLogEnabled         True
```

Common errors: `Get-MpComputerStatus` not recognised means the Defender module is absent; `Get-WinEvent` access denied means elevate; `Get-Service` with two names returns nothing if neither exists, which the loop handles. Verify the report by running it twice and confirming the timestamp and values change appropriately; forward a copy to your SIEM or a protected share rather than leaving the only copy on the audited host.

## Advanced considerations

- Agent health is itself a monitored control. Alert on "no data from host for N hours" and on service stops, which attackers cause deliberately.
- Sampling and filtering at the source reduce cost but create blind spots; record and review filters as security configuration ([[Endpoint-Telemetry]]).
- Automation can close low-risk findings (for example, a known software update reverting a setting), but automatic remediation on endpoints is high-impact and needs guardrails and a rollback path.
- Metrics should be trended: a sudden drop in event volume across the fleet often means a collector broke, not that attacks stopped.
- Detection content should be version-controlled and tested, with a clear path from a confirmed incident to a new rule. This is the same lifecycle described in [[Behavioral-Detection]].

## Summary

Endpoint monitoring is the operational layer that turns telemetry into alerts, dashboards, and preserved evidence. Collect from agents, normalise and enrich the data, establish baselines, correlate across hosts, and route alerts into a SOC with clear ownership. Monitor the monitoring: agent silence is a finding. Keep enough data in searchable storage for a realistic investigation window, and use a small, consistent health-check script to verify posture on each host.

## References

- [NIST SP 800-61 Rev. 2: Computer Security Incident Handling Guide](https://doi.org/10.6028/NIST.SP.800-61r2) — National Institute of Standards and Technology, 2012. Accessed 2026-11-23.
- [CIS Control 8: Audit Log Management](https://www.cisecurity.org/controls/v8/audit-log-management) — Center for Internet Security, CIS Controls v8. Accessed 2026-11-23.
- [CIS Control 13: Network Monitoring and Defense](https://www.cisecurity.org/controls/v8/network-monitoring-and-defense) — Center for Internet Security, CIS Controls v8. Accessed 2026-11-23.
- [Microsoft Sentinel documentation](https://learn.microsoft.com/en-us/azure/sentinel/) — Microsoft Learn, current. Accessed 2026-11-23.
- [Windows Event Forwarding](https://learn.microsoft.com/en-us/windows/security/threat-protection/use-windows-event-forwarding-to-assist-in-intrusion-detection) — Microsoft Learn, current. Accessed 2026-11-23.
- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE, current. Accessed 2026-11-23.
