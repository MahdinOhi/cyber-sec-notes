---
title: CIS Control 17 — Incident Response Management
module: Security Standards and Frameworks
category: CIS Controls
difficulty: Intermediate
tags:
  - cis-control-17
  - incident-response
  - forensics
  - tabletop-exercise
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.cisecurity.org/controls/cis-controls-list
  - https://www.cisecurity.org/controls/v8-1
---

# CIS Control 17: Incident Response Management

> [!info]+ Key idea
>
> CIS Control 17 asks an organization to establish a program with policies, plans, procedures, defined roles, training, and communications so it can prepare for, detect, and quickly respond to an attack.

> [!note]+ Naming note
>
> The file name uses the earlier label "Application Security." In v8.1, Control 17 is Incident Response Management. Application Software Security is official Control 16 and is covered in [[24-Control-16-Secure-Account-Practices]].

## Purpose and scope

The official description of Control 17 asks the organization to establish a program to develop and maintain an incident response capability. The official text names policies, plans, procedures, defined roles, training, and communications. The goal is to prepare, detect, and quickly respond to an attack.

An incident is an event or series of events that threatens the confidentiality, integrity, or availability of assets. Not every alert is an incident. A triage process decides which events need a response.

The Control is about capability, not heroics. A team that improvises during a breach will make mistakes. A documented plan, practiced roles, and rehearsed communications reduce error under stress.

## Threat scenarios

1. Ransomware spreads at 02:00. Nobody knows who is authorized to isolate systems.
2. A breach requires legal notification. The team cannot find the notification procedure.
3. An analyst deletes the only copy of evidence during containment.
4. A provider suffers an incident and the customer has no contact path.
5. After an incident, nothing changes, so the same flaw is exploited again.

Control 17 addresses these through planning, roles, practice, and lessons learned.

## Incident lifecycle

A common lifecycle has six phases.

1. Preparation. Build the plan, train the team, and prepare tools.
2. Identification. Detect and triage the event.
3. Containment. Stop the spread without destroying evidence.
4. Eradication. Remove the cause.
5. Recovery. Restore trusted operations.
6. Lessons learned. Document and improve.

```mermaid
flowchart TD
  A["Preparation"] --> B["Identification"]
  B --> C["Containment"]
  C --> D["Eradication"]
  D --> E["Recovery"]
  E --> F["Lessons learned"]
  F --> A
  G["Control 8 logs"] --> B
  H["Control 13 alerts"] --> B
  I["Control 11 backups"] --> E
```

The diagram shows inputs from other Controls. Logs and alerts feed identification. Backups enable recovery. Lessons learned return to preparation.

## Technical requirements

The official safeguards group into themes. The table describes them in original words.

| Theme | Requirement in original words | Typical evidence |
|---|---|---|
| Establish | Maintain an incident response plan | Approved plan |
| Roles | Assign roles and responsibilities | RACI matrix |
| Procedures | Document response procedures | Runbooks |
| Train | Train responders | Training records |
| Exercise | Conduct exercises | Exercise report |
| Detect | Intake alerts and reports | Intake log |
| Contain | Execute containment | Timeline record |
| Communicate | Notify stakeholders | Communication log |
| Improve | Record lessons learned | Post-incident report |

The official document supplies numeric identifiers. This note does not reproduce them.

### Roles

A small team can combine roles. A large team should separate them.

- Incident commander coordinates the response and makes decisions.
- Technical lead directs investigation and containment.
- Communications lead handles internal and external messages.
- Legal and compliance advisor guides notification duties.
- Evidence custodian preserves artifacts.
- Scribe records the timeline.

The scribe role is often skipped. Without it, the final report relies on memory.

### Evidence handling

Preserve evidence before changing a system where possible. Record who collected an artifact, when, and how. Maintain a chain of custody. Use hashes to prove integrity.

> [!warning]+ Containment can destroy evidence
>
> Rebooting a host or deleting a file may erase volatile data. Balance immediate risk against evidence value. Document the decision.

## Implementation steps

1. Define what counts as an incident.
2. Assign roles and deputies.
3. Write runbooks for common scenarios.
4. Establish an intake channel from alerts and user reports.
5. Build evidence collection procedures.
6. Define containment authority for each system tier.
7. Create communication templates.
8. Train responders.
9. Run tabletop and technical exercises.
10. Hold a lessons learned review after every incident.

Step 6 prevents hesitation. An engineer should not need to find a manager at 02:00 to isolate a critical host.

## Tools

| Tool category | Example | Role |
|---|---|---|
| Ticketing | Incident tracking system | Record timeline |
| Communication | Approved chat channel | Coordinate responders |
| Evidence | Memory and disk capture tools | Preserve artifacts |
| Forensics | Analysis workbench | Examine evidence |
| Orchestration | SOAR platform | Automate containment |
| Backup | Control 11 systems | Restore trusted state |

## Linux implementation

The following Bash script records a synthetic evidence hash for a lab file. It demonstrates integrity recording, not full forensics.

```bash
#!/usr/bin/env bash
# Record a hash for a synthetic evidence file in a lab.
set -euo pipefail

FILE="${1:-/tmp/lab-evidence.txt}"
LOG="${2:-/tmp/evidence-log.csv}"

if [ ! -f "$FILE" ]; then
  printf 'missing evidence file\n' >&2
  exit 1
fi

HASH="$(sha256sum "$FILE" | awk '{print $1}')"
STAMP="$(date -u +%Y-%m-%dT%H:%M:%SZ)"
printf '%s,%s,%s\n' "$STAMP" "$HASH" "$FILE" >> "$LOG"
printf '%s\n' "$HASH"
```

Purpose. The script appends a timestamped hash record to a synthetic evidence log. Prerequisites. A Linux lab host with `sha256sum` and `awk`. Dependencies. Coreutils. Installation. Save and mark executable. Explanation. `sha256sum` produces a digest. `awk` extracts the hash. The log line holds time, hash, and path. Execution. Create `/tmp/lab-evidence.txt`, then run `./hash_evidence.sh`. Expected output. A hash line and a CSV row in the log. Error handling. A missing file causes an error and exit. Security considerations. Store the log separately from evidence. Limitations. A hash proves integrity after collection, not that collection was complete. Validation. Change one byte of the evidence file and confirm a different hash. Code status: NOT_TESTED.

## Windows implementation

PowerShell can compute a hash of a synthetic evidence file.

```powershell
# Record a hash for a synthetic evidence file in a lab.
$file = 'C:\LabEvidence\sample.txt'
if (Test-Path $file) {
  $hash = (Get-FileHash -Path $file -Algorithm SHA256).Hash
  [pscustomobject]@{ file = $file; sha256 = $hash; collected = (Get-Date).ToUniversalTime() } |
    Export-Csv -Path .\evidence-log.csv -Append -NoTypeInformation -Encoding utf8
  $hash
} else {
  Write-Error 'missing evidence file'
}
```

Run it in an authorized lab. Store the log away from the evidence file.

## Cloud implementation

Cloud incident response uses control plane logs and snapshots. A synthetic response record follows.

```json
{
  "incident_id": "synthetic-incident-001",
  "severity": "high",
  "commander": "lab-team",
  "detection_source": "control-plane-log",
  "containment_action": "isolate-instance",
  "evidence_snapshot": "synthetic-snapshot-01",
  "notification_due": "2026-11-28T09:00:00Z"
}
```

Use real provider tools for production. Keep credentials in a vault.

## Verification and monitoring

Verification uses exercises. A tabletop exercise walks through a scenario with discussion. A technical exercise performs real actions in a lab. Both reveal gaps in roles and runbooks.

After each exercise, record the following.

- Time to detect.
- Time to assign an incident commander.
- Time to contain.
- Missing information.
- Actions that depended on one person.

Monitoring should track the age of open incidents and the number of overdue notifications.

## Common mistakes

- Writing a plan and never practicing it.
- Having no deputy for the incident commander.
- Containing before preserving evidence.
- Forgetting legal notification.
- Skipping the lessons learned review.

## Limitations

A plan cannot cover every incident. Runbooks work for common scenarios. Novel events need judgment. Training and exercises build that judgment over time.

## Related controls

Control 8 supplies logs. Control 11 supplies recovery. Control 13 supplies alerts. Control 15 covers provider notification. Control 18 tests the whole program.

Read [[16-Control-08-Audit-Log-Management]], [[19-Control-11-Secure-Configuration]], [[23-Control-15-Firewall-Configuration]], and [[26-Control-18-Security-Awareness-Training]] in this domain.

## Advanced incident response operations

### Runbooks

A runbook is a short, specific procedure for a common incident. Good runbooks answer the first questions an responder has. What is the scope? Who approves containment? What evidence must be preserved? Who must be notified?

A synthetic runbook structure follows.

```text
scenario: suspected stolen credential
1. Record detection source and time
2. Verify account and privilege level
3. Check recent logins and locations
4. Preserve identity logs
5. Disable account after commander approval
6. Reset credentials and review associated sessions
7. Notify owner and communications lead
8. Record timeline and open lessons review
```

Use real systems and approval chains in production.

### Evidence handling detail

Order volatile evidence before stable evidence. Memory may contain encryption keys and network connections that disappear on reboot. Disk images persist. Logs on a central platform may be safer than logs on the host.

Record a hash for each artifact. Store the hash separately. Record who collected the artifact and who received it. This chain of custody matters if the incident leads to legal action.

### Communication

Internal communication should use an approved channel. Attackers may monitor email. External communication should be coordinated with legal and leadership. A single spokesperson reduces conflicting statements.

Notification duties vary by jurisdiction and contract. Keep a reference of likely obligations and involve legal advisers early.

### Exercises

A tabletop exercise is a discussion. It is cheap and reveals role gaps. A technical exercise performs real actions in a lab. It reveals tooling gaps. A program should run both.

After each exercise, list the decisions that were slow or unclear. Each one becomes an improvement item.

### Post-incident improvement

The lessons learned meeting should happen soon after the incident. It should focus on process, not blame. Outputs include updated runbooks, new detections, configuration changes, and training updates. Track these items to closure.

NIST SP 800-61 Revision 2 is a primary source on incident response. NIST SP 800-86 is older historical guidance on forensics. Label it as historical when referencing it.

## References

- [The 18 CIS Critical Security Controls](https://www.cisecurity.org/controls/cis-controls-list) — Center for Internet Security. Accessed 2026-11-27.
- [CIS Controls Version 8.1](https://www.cisecurity.org/controls/v8-1) — Center for Internet Security. Accessed 2026-11-27.
- [NIST SP 800-61 Revision 2](https://csrc.nist.gov/pubs/sp/800/61/r2/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [NIST SP 800-86](https://csrc.nist.gov/pubs/sp/800/86/final) — National Institute of Standards and Technology. Historical guidance. Accessed 2026-11-27.
- [CISA incident response resources](https://www.cisa.gov/resources-tools/resources/incident-response) — Cybersecurity and Infrastructure Security Agency. Accessed 2026-11-27.
