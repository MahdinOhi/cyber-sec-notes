---
title: CIS Control 11 — Data Recovery
module: Security Standards and Frameworks
category: CIS Controls
difficulty: Intermediate
tags:
  - cis-control-11
  - backup
  - disaster-recovery
  - ransomware
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.cisecurity.org/controls/cis-controls-list
  - https://www.cisecurity.org/controls/v8-1
---

# CIS Control 11: Data Recovery

> [!info]+ Key idea
>
> CIS Control 11 asks an organization to establish and maintain data recovery practices that can restore in-scope assets to a pre-incident and trusted state.

> [!note]+ Naming note
>
> The file name uses the earlier label "Secure Configuration." In CIS Controls v8.1, Control 11 is Data Recovery. Secure Configuration is official Control 4 and is covered in [[12-Control-04-Account-Management]].

## Purpose and scope

The official description of Control 11 asks the organization to establish and maintain data recovery practices sufficient to restore in-scope enterprise assets to a pre-incident and trusted state.

Recovery is the last line of defense. Prevention and detection may fail. Ransomware, hardware failure, accidental deletion, and natural disasters all destroy data. A tested recovery capability turns a catastrophe into an inconvenience.

The phrase "trusted state" matters. A backup that contains malware or outdated credentials restores the problem. Recovery must produce a system that is both functional and clean.

## Threat scenarios

1. Ransomware encrypts production data. The only backup is connected to the network and is also encrypted.
2. An administrator deletes a database by mistake. Backups exist but have never been restored.
3. A backup fails silently for months. The failure is discovered during an incident.
4. A restore takes 40 hours while the business target is 4 hours.
5. A restored system uses an old local administrator password that the attacker still knows.

Control 11 addresses these paths through redundancy, isolation, testing, and credential management.

## Recovery concepts

Two metrics define recovery objectives.

- Recovery Time Objective, abbreviated RTO, is the maximum acceptable time to restore service.
- Recovery Point Objective, abbreviated RPO, is the maximum acceptable age of data at restore time.

A synthetic example follows. A web service has an RTO of 4 hours and an RPO of 15 minutes. This requires frequent snapshots and a restore process that can run within four hours. A file archive with an RTO of 3 days and an RPO of 24 hours needs a slower, cheaper design.

Not every system needs the same tier. Classify systems by business impact and assign objectives per tier.

### Recovery tiers

| Tier | Example system | RTO | RPO | Approach |
|---|---|---|---|---|
| 1 | Critical transaction service | 1 hour | 5 minutes | Replicated plus snapshots |
| 2 | Internal web service | 4 hours | 15 minutes | Frequent snapshots |
| 3 | File shares | 24 hours | 24 hours | Daily backups |
| 4 | Archive | 72 hours | 7 days | Periodic archival |

The values are synthetic. Use business analysis to set real objectives.

```mermaid
flowchart TD
  A["Classify systems by impact"] --> B["Set RTO and RPO"]
  B --> C["Choose backup method"]
  C --> D["Store isolated copies"]
  D --> E["Schedule and monitor jobs"]
  E --> F["Perform restore test"]
  F --> G{"Objectives met?"}
  G -->|"no"| B
  G -->|"yes"| H["Record results"]
  H --> I["Repeat on schedule"]
```

The loop through restore testing is the core of the Control. A backup without a restore test is an assumption.

## Technical requirements

The official safeguards group into themes. The table describes them in original words.

| Theme | Requirement in original words | Typical evidence |
|---|---|---|
| Establish | Perform complete system backups | Backup job inventory |
| Isolate | Protect backups from production compromise | Isolation design |
| Automate | Automate backups on a schedule | Job history |
| Test | Test restoration on a schedule | Restore test report |
| Protect | Protect backup credentials | Vault configuration |
| Cover | Include all in-scope assets | Coverage report |
| Review | Review objectives and results | Management review |

The official document provides numeric identifiers. This note does not reproduce them.

### The 3-2-1 idea

A common backup design uses the 3-2-1 rule. Keep three copies of data, on two different media types, with one copy off-site or offline. The rule is a design heuristic, not an official CIS requirement.

Modern variants add immutability and isolation. An immutable copy cannot be changed or deleted for a defined period. An isolated copy sits in a separate account or network so that a compromised production account cannot reach it.

## Implementation steps

1. Classify systems and set RTO and RPO.
2. Inventory data locations from Control 3.
3. Choose backup methods per tier.
4. Configure isolated and immutable storage.
5. Schedule jobs and alert on failures.
6. Protect backup credentials with a vault.
7. Define a restore procedure with named steps.
8. Test restoration on a schedule.
9. Rotate credentials after a restore test.
10. Record results and adjust the design.

Step 8 is the one most often skipped. A test should restore to a clean environment and validate data integrity.

## Tools

| Tool category | Example | Role |
|---|---|---|
| File backup | rsync, restic, Borg | Copy data with deduplication |
| System imaging | Platform imaging tools | Restore full systems |
| Cloud snapshots | Provider snapshot service | Capture cloud volumes |
| Object versioning | Cloud bucket versioning | Recover deleted objects |
| Secrets vault | Vault or provider store | Protect backup credentials |
| Monitoring | Alerting on job results | Detect silent failure |

## Linux implementation

The following Bash script creates a synthetic backup of a lab directory with `tar` and records a timestamp. It is a demonstration, not a production backup system.

```bash
#!/usr/bin/env bash
# Create a synthetic backup archive in a lab.
set -euo pipefail

SOURCE="${1:-/tmp/lab-data}"
DEST="${2:-/tmp/lab-backups}"
STAMP="$(date -u +%Y%m%dT%H%M%SZ)"

mkdir -p "$DEST"
ARCHIVE="$DEST/backup-$STAMP.tar.gz"
tar -czf "$ARCHIVE" -C "$SOURCE" .
printf '%s %s\n' "$STAMP" "$(stat -c %s "$ARCHIVE")" > "$DEST/latest.txt"
printf 'created %s\n' "$ARCHIVE"
```

Purpose. The script packages a lab directory into a timestamped archive. Prerequisites. A Linux lab host with `tar` and `stat`. Dependencies. Standard utilities. Installation. Save and mark executable. Explanation. `tar -czf` creates a compressed archive. The timestamp prevents overwriting. `latest.txt` records the latest archive and size. Execution. Put synthetic files in `/tmp/lab-data`, then run `./backup_lab.sh`. Expected output. A `created` line with the archive path. Error handling. `set -euo pipefail` stops on failure. Security considerations. Store the archive away from the source. Do not place real secrets in the lab data. Limitations. The script has no encryption, no rotation, and no restore test. Validation. Extract the archive to a new lab folder and compare file lists. Code status: NOT_TESTED.

## Windows implementation

PowerShell can create a simple compressed archive for a lab.

```powershell
# Create a synthetic backup archive in a lab.
$source = 'C:\LabData'
$dest = 'C:\LabBackups'
New-Item -ItemType Directory -Path $dest -Force | Out-Null
$stamp = (Get-Date).ToUniversalTime().ToString('yyyyMMddTHHmmssZ')
$archive = Join-Path $dest "backup-$stamp.zip"
Compress-Archive -Path "$source\*" -DestinationPath $archive
Get-Item $archive | Select-Object FullName, Length, LastWriteTime | Format-List
```

Run it in an authorized lab. For production, use a system with scheduling, retention, and isolated storage.

## Cloud implementation

Cloud recovery uses snapshots, versioning, and cross-account copies. A synthetic recovery configuration follows.

```json
{
  "scope": "synthetic-lab-account",
  "snapshot_frequency": "hourly",
  "retention_days": 30,
  "cross_account_copy": true,
  "immutable_lock_days": 14,
  "restore_tested_on": "2026-11-27",
  "rto_hours": 4,
  "rpo_minutes": 15
}
```

Use real provider settings in production. Keep credentials in a secrets manager.

## Verification and monitoring

Verification is a restore test. The test should confirm three things.

1. The data is complete and uncorrupted.
2. The restore finishes within the RTO.
3. The restored system uses current credentials and has no known malware.

Monitoring should alert on failed jobs, missed schedules, and storage growth. A backup that quietly stops is worse than no backup because it creates false confidence.

> [!warning]+ Backup credentials are high value
>
> An account that can delete backups is a prime target. Protect it with a vault, restrict its use, and alert on deletion events.

## Common mistakes

- Keeping backups on the same network as production.
- Never testing restoration.
- Applying one objective to every system.
- Ignoring backup job alerts.
- Restoring old credentials into production.
- Forgetting cloud objects and configuration state.

## Limitations

Backups do not prevent downtime. They reduce data loss. A system with a long RTO still hurts the business. Pair backups with redundancy where availability is critical.

## Related controls

Control 3 covers data locations. Control 4 covers trusted configuration. Control 10 covers malware that backups may preserve. Control 12 supports segmentation of backup networks. Control 17 coordinates recovery during incidents.

Read [[11-Control-03-Data-Management]], [[18-Control-10-Data-Protection]], [[20-Control-12-Boundary-Protection]], and [[22-Control-14-Incident-Response]] in this domain.

## Advanced recovery operations

### Choosing backup methods

Different data needs different methods. File-level backup suits documents. Image-level backup suits servers. Database logging supports point-in-time recovery. Snapshots suit cloud volumes but may share storage with the source.

A synthetic design table follows.

| System | Method | Frequency | Isolated copy |
|---|---|---|---|
| Transaction database | Log shipping plus snapshots | Every 15 minutes | Yes |
| File server | Incremental backup | Daily | Yes |
| Cloud object store | Versioning plus cross-account copy | Continuous | Yes |
| Lab workstation | Image capture | Weekly | No |

Values are illustrative. The pattern matters: critical systems get frequent, isolated copies.

### Testing that proves capability

A meaningful restore test does more than copy a file. It restores to a clean environment, validates data integrity, confirms application function, and measures elapsed time.

A test plan should name the following.

- The system and data set.
- The restore target.
- The validation steps.
- The expected RTO and RPO.
- The people involved.
- The result and any deviation.

Keep the report as evidence. A test that fails is valuable because it finds the problem before an incident does.

### Credential hygiene after restore

A restored system may contain old credentials, old keys, and old configuration. After a restore, rotate local secrets and confirm that the system trusts current identity sources. A restore that brings back an attacker's persistence is worse than no restore.

### Backup monitoring

A backup that fails silently is a common problem. Monitor job results, storage growth, and the age of the newest successful copy. Alert on missed schedules.

An immutable copy protects against ransomware that can reach backup storage. An isolated account or network adds another barrier. Both are design choices worth the extra effort for critical systems.

## References

- [The 18 CIS Critical Security Controls](https://www.cisecurity.org/controls/cis-controls-list) — Center for Internet Security. Accessed 2026-11-27.
- [CIS Controls Version 8.1](https://www.cisecurity.org/controls/v8-1) — Center for Internet Security. Accessed 2026-11-27.
- [NIST SP 800-34 Revision 1](https://csrc.nist.gov/pubs/sp/800/34/r1/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [NIST SP 800-88 Revision 1](https://csrc.nist.gov/pubs/sp/800/88/r1/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [GNU tar manual](https://www.gnu.org/software/tar/manual/) — GNU. Accessed 2026-11-27.
- [Microsoft Compress-Archive documentation](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.archive/compress-archive) — Microsoft. Accessed 2026-11-27.
