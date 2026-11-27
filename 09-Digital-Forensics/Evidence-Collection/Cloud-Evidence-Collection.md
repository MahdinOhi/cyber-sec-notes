---
title: Cloud Evidence Collection
aliases:
  - Collecting Cloud Evidence
  - Cloud Forensic Collection
tags:
  - digital-forensics
  - evidence-collection
  - cloud-forensics
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Collection Concepts and Workflows
---

# Cloud Evidence Collection

Cloud evidence collection is the process of identifying, exporting, and preserving data held by a cloud service provider. Unlike a local disk, cloud data sits on infrastructure the examiner does not control, and access depends on provider tools, credentials, and policies.

> [!info]+ Key idea
>
> In the cloud you usually cannot image the underlying disk. Collect through supported interfaces, record exactly what was exported and when, and preserve provider logs before their retention window closes.

Cloud collection still follows the same integrity rules as local collection. Preserve the original export, analyze a verified copy, and document every step. See [[Digital-Evidence]] and [[Forensic-Acquisition-Verification]].

```mermaid
flowchart TD
  AUTH["Use a dedicated authorized account"] --> SCOPE["Define provider service region and window"]
  SCOPE --> EXPORT["Export through CLI console or API"]
  EXPORT --> HASH["Hash export and record metadata"]
  HASH --> STORE["Store read-only"]
  STORE --> COPY["Analyze a working copy"]
```

The diagram shows that collection runs through supported interfaces. The export is hashed and stored before any analysis begins.

---

## Fundamentals

### The shared responsibility model

Cloud providers and customers split responsibility. The provider secures the physical infrastructure and often the hypervisor. The customer secures accounts, data, configurations, and logging. For forensics this means:

- The examiner generally cannot seize physical disks from a provider.
- The customer can export its own data and configure its own logs.
- Some evidence, such as hypervisor-level records, exists only with the provider and may require a legal process to obtain.

Understanding this split prevents the examiner from promising evidence that cannot be collected.

### What can be collected

Cloud evidence falls into several groups:

- Control-plane logs that record management actions, such as AWS CloudTrail, Microsoft Entra or Azure Activity logs, and Google Cloud Audit Logs.
- Data-plane logs such as web server logs, application logs, and object-access logs.
- Configuration snapshots such as infrastructure templates, firewall rules, and identity policies.
- Virtual machine snapshots or disk images exported by the customer.
- Object storage content such as files and backups.
- Identity and access records such as sign-in logs and token issuance records.

[[Cloud-Audit-Logs]] in the log analysis domain explains the structure of cloud control-plane logs. This note focuses on collecting them.

### Legal and jurisdictional limits

Data may be stored in multiple regions. Laws about cross-border data transfer can restrict collection. The examiner must record the region of each source and follow the authorization and legal hold requirements. A legal hold (a directive to preserve data) must be applied before routine deletion or rotation occurs.

### Volatility in the cloud

Some cloud data is short-lived. Transient logs, ephemeral instance storage, and in-memory state on a virtual machine can disappear quickly. Retention settings define how long logs are kept. If retention is short, collection must happen early. This is the order of volatility applied to cloud services. See [[Order-of-Volatility]].

---

## Technical internals

### Provider interfaces

Cloud providers expose data through several interfaces:

- Web consoles that let a user download logs or snapshots.
- Command-line interfaces such as the AWS Command Line Interface (CLI), Azure CLI, and Google Cloud CLI.
- Application programming interfaces (APIs) used by scripts and tools.
- Export features that write data to object storage.

Each interface produces a slightly different export format and metadata set. Record which interface was used. APIs are preferred for automation because they produce repeatable results and can record request identifiers.

### Identity and access

Collection requires credentials with appropriate permissions. Use a dedicated forensic account with the minimum permissions needed. Record the account, the permissions, and the time window. Avoid using an administrator's personal credentials, because that mixes actions with the investigation. Multi-factor authentication should be enabled on the collection account. Every action taken through the console or API may itself be logged, so the examiner's own activity becomes part of the evidence.

### Integrity of exports

An export is a file. Compute a cryptographic hash on the file as received from the provider. Record the hash, the export time, and any provider-supplied checksum. Some providers supply their own integrity value; record it but do not assume it replaces an independent hash. A matching hash supports integrity; it does not prove the export was complete or authentic. See [[Hash-Verification]].

### Snapshots and virtual disks

A virtual machine snapshot captures the state of a virtual disk at a point in time. It is analogous to a disk image, but it is created by the provider's hypervisor. A snapshot may not capture memory unless a separate option is used. Collecting a snapshot may change the source instance's performance. Record whether the instance was running and whether the snapshot was crash-consistent or application-consistent.

### Metadata that must accompany an export

For each export record:

- Provider, service, region, and account or subscription identifier.
- Source resource name or identifier.
- Time range of the data requested.
- Interface and tool version.
- Export time and timezone.
- Hash algorithm and value.
- Request identifiers where available.
- Name and role of the collector.

Without this context, an export cannot be interpreted reliably.

---

## Forensic analysis

### Observable evidence

Observable evidence includes the exported records, their fields, their timestamps, and provider metadata such as request identifiers. For example, a control-plane log entry may show that a user changed a storage policy at a recorded time. That is an observation about the export.

### Artifact creation and storage

Cloud artifacts are created by provider services. Management actions generate control-plane events. Object access generates data-plane events. Sign-ins generate identity events. Retention policies determine how long each artifact survives. [[Cloud-Audit-Logs]] describes these sources in more depth.

### Supported and unsupported conclusions

An examiner can report that a control-plane event was present in an export. The examiner cannot conclude who performed an action solely from an account name without considering credential compromise, shared accounts, or role assumption. Provider timestamps are in a specific timezone and may have limited resolution. Do not present them as exact human action times.

### Alternative explanations

A missing log may mean the event never happened, the retention window closed, the export filter excluded it, or logging was disabled. A surprising region may reflect replication rather than user action. State these alternatives. An export is a view through a provider interface, not a complete picture of all systems.

### Reliability and correlation

Reliability depends on documented scope, synchronized time, and verified hashes. Correlate cloud logs with endpoint and network evidence. [[Event-Correlation]] gives general methods. Use Coordinated Universal Time (UTC) for all correlation and record each source's original timezone. See [[Timezones]].

---

## Practical implementation

The following examples are illustrative and were not executed. Validation status: `NOT_TESTED`. Use only with authorized accounts and synthetic or owned resources.

### Exporting control-plane events (conceptual CLI)

```bash
# Retrieve cloud audit events for a time window into a working directory.
# Provider-specific command names and flags differ; verify against current docs.
aws cloudtrail lookup-events \
  --start-time 2026-11-27T00:00:00Z \
  --end-time 2026-11-27T23:59:59Z \
  --output json \
  > /work/cloud/control-plane-20261127.json
```

Purpose: export control-plane events through a supported interface. Installation: install the provider CLI and configure a forensic profile. Syntax: `--start-time` and `--end-time` define a UTC window; `--output json` selects a machine-readable format; the redirect writes to the working directory. Privileges: the account needs read permission for the log source. Expected output: a JSON file containing events. Interpretation: check that the time range in the file covers the incident window. Errors: an authorization error indicates missing permissions; an empty result may mean no events or a wrong region. Limitation: some providers cap the number of events per call; pagination may be required. Forensic relevance: never write exports back to the source resource.

### Hashing an export

```bash
# Compute and store a SHA-256 hash of the exported file.
sha256sum /work/cloud/control-plane-20261127.json \
  | tee /work/cloud/control-plane-20261127.json.sha256
```

Purpose: preserve integrity evidence. Installation: GNU coreutils. Expected output: a hexadecimal hash. Interpretation: store it in the collection record and recheck before analysis. Limitation: the hash covers the export file, not the provider's internal records.

### Validating exported JSON

```python
"""
Objective: check that an exported log file is valid JSON and count its records.
Dependencies: Python 3.11+ standard library.
Installation: none required.
Validation status: NOT_TESTED. Illustrative example.
"""
import json
from pathlib import Path

path = Path("/work/cloud/control-plane-20261127.json")
try:
    data = json.loads(path.read_text(encoding="utf-8"))
    events = data.get("Events", []) if isinstance(data, dict) else data
    print(f"Valid JSON with {len(events)} top-level records")
except json.JSONDecodeError as exc:
    print(f"Export is not valid JSON at line {exc.lineno}")
except FileNotFoundError:
    print("Export file not found")
```

Structure: the script loads the file and counts records. Key functions: `json.loads` parses; `Path.read_text` reads. Expected output: a count of records. Error handling: malformed JSON and missing files are reported clearly. Limitation: valid JSON does not prove the export is complete.

### Cloud collection record excerpt

```yaml
evidence_id: CLD-20261127-001
provider: "example cloud provider"
service: "control-plane audit log"
region: "illustrative-region"
account_or_subscription: "lab-account"
time_range_utc: "2026-11-27T00:00:00Z/2026-11-27T23:59:59Z"
interface: "CLI"
tool_version: "illustrative"
export_time_utc: "illustrative"
hash_algorithm: "SHA-256"
hash_value: "illustrative-placeholder"
verification: "pending"
storage: "/evidence/CLD-20261127-001/"
```

---

## Advanced

### Automating multi-source collection

A script can call several provider CLIs, hash each export, and write one manifest.

```python
"""
Objective: hash a set of cloud exports and write a combined manifest.
Dependencies: Python 3.11+ standard library.
Installation: none required.
Validation status: NOT_TESTED. Illustrative example.
"""
import hashlib
import json
from datetime import datetime, timezone
from pathlib import Path

WORK = Path("/work/cloud")

def sha256(path: Path) -> str:
    h = hashlib.sha256()
    with path.open("rb") as fh:
        for block in iter(lambda: fh.read(1 << 20), b""):
            h.update(block)
    return h.hexdigest()

manifest = []
for export in sorted(WORK.glob("*.json")):
    manifest.append({
        "file": export.name,
        "bytes": export.stat().st_size,
        "sha256": sha256(export),
    })
record = {
    "generated_utc": datetime.now(timezone.utc).isoformat(),
    "files": manifest,
}
(WORK / "manifest.json").write_text(
    json.dumps(record, indent=2), encoding="utf-8"
)
print(f"Manifest written for {len(manifest)} files")
```

Structure: each export is hashed and listed in a JSON manifest. Error handling: a production script should catch read errors per file. Limitations: the manifest records file integrity, not provider-side completeness.

### Legal hold and retention

Apply a legal hold before collection when one is available. Record the hold identifier. If retention is already short, collect the shortest-lived sources first. Record the evidence identifier and preservation actions so the provider can match them.

### Cross-source correlation

Combine cloud logs with network evidence and endpoint logs. A console login followed by a configuration change should align in UTC with network connections from the same account. See [[Network-Timeline-Analysis]] and [[Event-Correlation]] in the network and log analysis domains. Use path text for those cross-domain reads.

### Encrypted and inaccessible evidence

Some cloud data may be encrypted with customer-managed keys. If the key is unavailable, the examiner can collect ciphertext but cannot interpret it. State this clearly. Do not attempt to bypass provider security controls.

### Anti-forensic indicators

Indicators include disabled logging, shortened retention, deletion of snapshots, or unexpected policy changes. These may be deliberate or routine administration. Record them as observations and offer alternatives.

---

## Summary

Cloud collection works through supported interfaces, not physical disks. Export with a dedicated account, record provider and region metadata, hash every export, and preserve evidence before retention expires. Analyze verified copies and keep originals untouched.

## Provider Log Sources and Collection Pitfalls

Cloud providers expose different evidence through different services. Knowing the source prevents the examiner from requesting the wrong export.

### Comparison of common control-plane sources

| Provider | Control-plane example | Data-plane example | Key collection limit |
|---|---|---|---|
| Amazon Web Services | CloudTrail management events | Object access logs, application logs | Region scope and event limits per call |
| Microsoft Azure | Activity log and sign-in logs | Diagnostic settings, storage logs | Tenant and subscription scope |
| Google Cloud | Cloud Audit Logs | VPC flow logs, bucket logs | Project and folder scope |

The table is a starting point, not a complete inventory. Providers change service names and features. Verify against official documentation before collection. Record the provider, service, and region for each export.

### Pagination and partial exports

Many provider interfaces return a limited number of records per request. An examiner who reads only the first response may collect a partial export. The record must state whether pagination was handled and how many pages were retrieved. A small file that covers a long window is a warning sign. Check the event count and the time range in the file itself. If the tool reports a truncated result, collect the remaining pages or state the gap. An export is not complete merely because the command succeeded.

### Retention and legal hold

Log retention is set by the customer. Short retention windows destroy evidence before an examiner can act. Apply a legal hold early and record the hold identifier. Some providers support a dedicated hold or lock feature; verify availability and behavior. If the hold cannot cover a source, collect that source first. Record the exact time when the hold was applied. Do not wait for a full investigation plan before preserving short-lived logs.

### Identity and shared accounts

Control-plane events name an identity, but an identity is not a person. Shared accounts, role assumption, and credential compromise can separate the named identity from the human actor. Report the identity as recorded. Do not infer a person from it. Seek corroboration from sign-in logs, network evidence, and endpoint records. [[Authentication-Logs]] describes identity records in the log analysis domain.

### A worked cloud collection

A lab scenario concerns a fictional object storage bucket. The examiner identifies the provider, region, and account from the authorization. A dedicated forensic account with read-only permissions is used. The time range is 00:00 to 23:59 UTC on the incident day. The examiner exports control-plane events and object-access logs through the command-line interface, hashing each file after export. The record lists provider, service, region, account, time range, interface, tool version, export time, and hash. Analysis runs on copies. The report states that events were observed in the exports and that completeness was limited by pagination, which was handled by retrieving all pages. No claim is made that the exports contain every event the provider ever recorded.

### Review checklist

Confirm that each export has a hash, provider metadata, a recorded time range, and a documented interface. Confirm that legal hold was applied where available. Confirm that analysis used copies. Confirm that the report separates observed events from interpretations about people. A missing field is a limit to state, not a reason to invent a value.

## Key Terms and Guided Review

### Glossary

Control plane is the part of a cloud service that manages resources, such as creating a virtual machine or changing a policy. Control-plane logs record these management actions.

Data plane is the part that handles actual data traffic, such as reading an object or delivering a packet. Data-plane logs record access events rather than management events.

Export is the file or set of files produced by a provider interface. In cloud forensics the export is the evidence, because the examiner cannot image provider infrastructure.

Identity and Access Management (IAM) is the system that defines users, roles, and permissions. Cloud logs name identities, but an identity is not proof of a specific human actor.

Legal hold is an instruction to preserve data that would otherwise be deleted or rotated. Record the hold identifier, scope, and time of application.

Object storage is a service that stores data as objects in buckets. Object-access logs may show reads and writes to those objects.

Pagination is the practice of returning results in pages when a provider limits records per request. An examiner must retrieve all pages or record the gap.

Region is a geographic area in which a provider operates resources. Data and logs may be replicated across regions, so the region is part of the evidence record.

Retention is the period a provider or customer keeps logs before deletion. Short retention makes early collection essential.

Shared responsibility model describes the split of security duties between provider and customer. The provider secures infrastructure; the customer secures accounts, data, and logging.

Snapshot is a point-in-time copy of a virtual disk created by the provider. It may not include memory and may be crash-consistent rather than application-consistent.

Subscription is the Microsoft Azure billing and management container. Tenant is the broader organization container. Record both when they appear in evidence.

Time range is the UTC window requested in an export. The record must state it even if the provider returned fewer events.

Virtual private cloud (VPC) flow log is a record of network flows within a cloud network. It provides metadata rather than packet payloads.

Working copy is a duplicate of an export used for analysis. Parsing and formatting happen on the copy so the file of record stays unchanged.

### Guided review questions

Question one: why can the examiner not image the provider's disks? Guidance: because the infrastructure is owned and operated by the provider and is outside the customer's physical control.

Question two: what metadata must accompany a cloud export? Guidance: provider, service, region, account or subscription, time range, interface, tool version, export time, and hash.

Question three: how does pagination affect completeness? Guidance: an export may contain only the first page. The examiner must retrieve all pages or state the gap in the record.

Question four: why is a named identity not proof of a person? Guidance: identities can be shared, assumed by roles, or compromised. Corroboration is needed.

Question five: what does a legal hold do? Guidance: it suspends deletion so evidence survives. Apply it early and record the identifier and scope.

Question six: why is a snapshot not the same as a full forensic image? Guidance: it is created by the hypervisor, may omit memory, and may not preserve metadata in the same way.

Question seven: what does a hash of an export prove? Guidance: that the file did not change after hashing. It does not prove provider-side completeness or authenticity.

## References

- [NIST SP 800-86 Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [NIST Cloud Computing Forensic Science Challenges (NISTIR 8006)](https://csrc.nist.gov/pubs/ir/8006/final) — NIST. Accessed 2026-11-27.
- [AWS CloudTrail User Guide](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html) — Amazon Web Services. Accessed 2026-11-27.
- [Microsoft Entra sign-in logs documentation](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/concept-sign-ins) — Microsoft. Accessed 2026-11-27.
- [Google Cloud Audit Logs overview](https://cloud.google.com/logging/docs/audit) — Google LLC. Accessed 2026-11-27.
- [SWGDE Digital Forensics Best Practices](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
