---
title: CIS Control 3 — Data Protection
module: Security Standards and Frameworks
category: CIS Controls
difficulty: Intermediate
tags:
  - cis-control-03
  - data-protection
  - data-classification
  - retention
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.cisecurity.org/controls/cis-controls-list
  - https://www.cisecurity.org/controls/v8-1
---

# CIS Control 3: Data Protection

> [!info]+ Key idea
>
> CIS Control 3 asks an organization to identify, classify, securely handle, retain, and dispose of data. It protects the information itself rather than only the devices that store it.

> [!note]+ Naming note
>
> The file name uses the earlier label "Data Management." The official v8.1 name is Data Protection. This note covers Control 3 under its official name.

## Purpose and scope

The official description of CIS Control 3 asks the organization to develop processes and technical controls to identify, classify, securely handle, retain, and dispose of data. Data is treated as an asset in its own right.

This matters because data moves. A file may be created on a laptop, stored in a cloud service, copied into a backup, and shared with a partner. Each location needs protection. A device-focused control cannot follow the file.

The Control covers structured data such as databases and unstructured data such as documents. It also covers data in transit and data at rest. Version 8.1 expanded glossary definitions for terms such as sensitive data, which affects how scope is interpreted.

## Threat scenarios

1. An employee copies a customer list to a personal cloud drive. No classification label exists, so no data loss prevention rule fires.
2. A database backup is left in a public storage bucket. The organization does not know where sensitive data resides.
3. A departed contractor's account still has access to archives. Retention rules never removed the data.
4. A laptop is stolen. The disk is unencrypted, and the data classification was never recorded.
5. An application logs full payment data into a general log store. The data persists beyond its retention period and expands breach scope.

Control 3 reduces these risks by making data visible, classified, and governed through its lifecycle.

## The data lifecycle

The lifecycle has five stages. Each stage has a control concern.

1. Identify. Find where data exists.
2. Classify. Assign a sensitivity level.
3. Handle. Apply protection during use, storage, and transfer.
4. Retain. Keep data as long as required and no longer.
5. Dispose. Remove data securely when the retention period ends.

```mermaid
flowchart TD
  A["Identify data locations"] --> B["Assign classification"]
  B --> C["Apply handling rules"]
  C --> D["Retain per schedule"]
  D --> E{"Retention expired?"}
  E -->|"no"| D
  E -->|"yes"| F["Secure disposal"]
  F --> G["Disposal record"]
```

The loop ensures that retention ends in disposal. Many programs define retention but never implement deletion. The disposal record closes the loop.

## Technical requirements

The official safeguards group into themes. The table describes them in original words.

| Theme | Requirement in original words | Typical evidence |
|---|---|---|
| Inventory | Maintain an inventory of sensitive data | Data map or store inventory |
| Classify | Classify data by sensitivity | Classification standard and labels |
| Handle | Protect data during handling | Encryption settings and DLP rules |
| Retain | Define retention periods | Retention schedule |
| Dispose | Securely delete data | Disposal log |
| Transfer | Protect data in transit | TLS configuration |
| Monitor | Detect unauthorized movement | DLP alerts |

The official document contains exact safeguard identifiers. This note does not reproduce them.

### Classification levels

A common synthetic model uses four levels.

- Public. Safe for anyone to see.
- Internal. Intended for employees and approved partners.
- Confidential. Limited to people with a business need.
- Restricted. Highly sensitive data with strict handling rules.

The labels are examples, not an official CIS scheme. An organization should choose levels that match its legal and business needs. Keep the number small. A scheme with ten levels is hard to apply.

### Handling rules by level

| Level | Storage | Transfer | Sharing |
|---|---|---|---|
| Public | Standard controls | Standard | Unrestricted |
| Internal | Access control | Encrypted link | Approved recipients |
| Confidential | Encrypted at rest | Encrypted in transit | Need-to-know |
| Restricted | Strong encryption plus monitoring | Managed encrypted channel | Explicit approval |

These rules are illustrative. They show how a classification scheme becomes technical policy.

## Implementation steps

1. Define classification levels and owners.
2. Discover data stores. Include databases, file shares, cloud buckets, backups, and endpoints.
3. Tag sensitive data. Use labels in documents and metadata in stores.
4. Define handling rules for each level.
5. Implement encryption at rest and in transit.
6. Configure data loss prevention where practical.
7. Write a retention schedule. Name the legal or business reason for each period.
8. Implement secure disposal, including backups.
9. Log disposal events.
10. Review the data map on a schedule.

Step 2 is usually the hardest. Data discovery tools help, but human knowledge of business processes remains important.

## Tools

| Tool category | Example | Role |
|---|---|---|
| Data discovery | Scanner or DLP tool | Find sensitive data |
| Classification labels | Document metadata, tags | Mark sensitivity |
| Encryption | Full-disk and database encryption | Protect stored data |
| Transport protection | TLS on services | Protect data in motion |
| Data loss prevention | DLP policies | Detect unwanted movement |
| Backup and disposal tools | Backup software with retention | Manage lifecycle |

## Linux implementation

The following Bash script flags files with a synthetic sensitive tag in their names. It is a simple discovery aid for a lab, not a full DLP tool.

```bash
#!/usr/bin/env bash
# Find files with a synthetic sensitive tag in a lab directory.
set -euo pipefail

ROOT="${1:-/tmp/lab-data}"
printf 'path,size_bytes,modified\n'

find "$ROOT" -type f -print0 2>/dev/null |
  while IFS= read -r -d '' file; do
    case "$file" in
      *SENSITIVE*|*restricted*)
        size="$(stat -c %s "$file")"
        mtime="$(stat -c %y "$file")"
        printf '%s,%s,%s\n' "$file" "$size" "$mtime"
        ;;
    esac
  done
```

Purpose. The script produces a simple inventory of files that carry a naming tag. Prerequisites. A Linux lab host with `find` and `stat`. Dependencies. Coreutils. Installation. Save and mark executable. Explanation. `find -print0` handles spaces in names. The `case` pattern matches synthetic tags. `stat` supplies size and modification time. Execution. Create a lab folder with a file named `report_SENSITIVE.txt`, then run `./find_sensitive.sh /tmp/lab-data`. Expected output. A CSV header plus one row for the tagged file. Error handling. `2>/dev/null` suppresses permission errors. Security considerations. Do not point the script at real user data without authorization. Limitations. Name-based discovery misses untagged data and content-based discovery is not implemented. Validation. Add a tagged file and confirm a new row. Code status: NOT_TESTED.

## Windows implementation

PowerShell can find files with a classification keyword in a lab folder.

```powershell
# Find files with a synthetic sensitive tag in a lab folder.
$root = 'C:\LabData'
Get-ChildItem -Path $root -Recurse -File -ErrorAction SilentlyContinue |
  Where-Object { $_.Name -match 'SENSITIVE|restricted' } |
  Select-Object FullName, Length, LastWriteTime |
  Export-Csv -Path .\sensitive_files.csv -NoTypeInformation -Encoding utf8
```

Use an authorized lab folder. The output reveals file names and should be stored access-controlled. Extend the script with content inspection only in a controlled test.

## Cloud implementation

Cloud data protection uses provider tools for classification, encryption, and retention. A synthetic policy record follows.

```json
{
  "store": "synthetic-lab-bucket",
  "classification": "confidential",
  "encryption_at_rest": true,
  "encryption_in_transit": true,
  "retention_days": 365,
  "disposal_method": "scheduled-delete",
  "owner": "lab-team"
}
```

Use environment variables for credentials. Never store access keys in the policy file.

## Verification and monitoring

Verification asks whether data locations match the data map and whether handling rules apply. Test by sampling stores and checking labels, encryption settings, and retention flags.

Monitoring should alert on three events.

1. A sensitive file appears in an unapproved location.
2. Encryption is disabled on a classified store.
3. A retention period expires without a disposal record.

> [!warning]+ Backups are part of scope
>
> Data in backups is still data. A disposal process that ignores backups leaves copies alive. Include backup systems in the data map.

## Common mistakes

- Classifying devices but not data.
- Using too many classification levels.
- Defining retention without implementing deletion.
- Ignoring backups and archives.
- Logging sensitive data into general log stores.
- Sharing the data map too widely because it is "just inventory."

## Limitations

Classification depends on context. The same field may be public in one system and restricted in another. Automated discovery produces false positives and false negatives. Human review remains necessary.

## Related controls

Control 1 and Control 2 locate the systems that hold data. Control 6 enforces need-to-know access. Control 8 logs access to data. Control 10 blocks malware that targets data. Control 11 restores data. Control 16 prevents applications from leaking data.

Read [[13-Control-05-Access-Control-Management]], [[16-Control-08-Audit-Log-Management]], [[18-Control-10-Data-Protection]], and [[21-Control-13-Data-Recovery]] in this domain.

## Advanced data governance

### Finding data in unexpected places

Data discovery tools find files with known patterns. They miss data in databases, chat messages, tickets, logs, and backups. A program should combine automated scanning with interviews with data owners.

A useful interview question is: where do you keep your work? The answer often reveals personal cloud storage, local spreadsheets, and shared folders that no scanner covers. These locations are not always wrong. They need to be known and governed.

### Classification that people can use

A classification scheme fails when busy employees cannot apply it. Keep it short. Provide examples for each level. Put the label in the file name or metadata where practical.

Technical enforcement helps. A storage service can require a classification tag before a file is shared outside the organization. A mail system can warn when a classified attachment leaves. These controls turn a label into behavior.

### Retention design

Retention rules need a legal or business reason. Common reasons include contract terms, financial reporting rules, and limitation periods. A rule without a reason cannot be defended.

Retention should cover copies. A file may exist in a primary store, a backup, a cache, and a search index. Deleting only the primary copy leaves the data alive. A mature program defines retention for each store type.

### Secure disposal

Disposal method depends on media. Files on magnetic disks need special handling. Solid-state storage behaves differently because of wear leveling. Cloud objects may have version history that keeps older copies.

NIST SP 800-88 Revision 1 is a primary source on media sanitization. Use the official document for exact guidance. The key idea is that deletion and sanitization are not the same.

### Data in logs

Logs often contain personal data, tokens, and query parameters. This creates a tension with Control 8, which asks for useful logs. The answer is careful design. Log the event, not the secret. Mask identifiers where possible. Restrict log access and apply retention.

A synthetic logging rule follows.

```text
log: authentication event
include: user_id, timestamp, source_address, outcome
exclude: password, session_token, full request body
```

The values are illustrative. Use real policy for production systems.

### Measuring data controls

Useful metrics include the following.

- Percentage of classified stores with an owner.
- Count of sensitive files in unapproved locations.
- Percentage of stores with encryption enabled.
- Count of retention rules past review date.
- Count of disposal records in the last quarter.

A growing count of unapproved locations may mean discovery improved. Read metrics with context.

## References

- [The 18 CIS Critical Security Controls](https://www.cisecurity.org/controls/cis-controls-list) — Center for Internet Security. Accessed 2026-11-27.
- [CIS Controls Version 8.1](https://www.cisecurity.org/controls/v8-1) — Center for Internet Security. Accessed 2026-11-27.
- [NIST SP 800-88 Revision 1](https://csrc.nist.gov/pubs/sp/800/88/r1/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [GNU Findutils manual](https://www.gnu.org/software/findutils/manual/html_mono/find.html) — GNU. Accessed 2026-11-27.
- [Microsoft Get-ChildItem documentation](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-childitem) — Microsoft. Accessed 2026-11-27.
