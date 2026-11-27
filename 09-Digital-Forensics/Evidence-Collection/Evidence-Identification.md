---
title: Evidence Identification
aliases:
  - Identifying Digital Evidence Sources
  - Evidence Source Identification
tags:
  - digital-forensics
  - evidence-collection
  - concept
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Module 03 Evidence Collection
difficulty: beginner
---

# Evidence Identification

> [!info]+ Key idea
>
> Evidence identification is the process of finding potential sources of evidence and giving each one a stable reference before anything is collected. A good identification record states what was seen, where, when, and by whom, without claiming what it means.

## 1. Fundamentals: what identification means

Identification is the first active step of collection. It answers the question "what might hold evidence?" before asking "how do we acquire it?" A source can be a laptop, a phone, a server, a network tap, a cloud account, a backup tape, or a piece of paper with a password written on it. Digital forensics often starts with a list of devices, but the list is rarely complete at first.

The output of identification is an inventory. Each entry names a source, its location, its observed characteristics, and a unique reference. The reference is assigned by the process, not taken from a file name or a device label. A device can have many labels. A user can rename a file. Only the case identifier stays fixed. The chain-of-custody note [[Evidence-Identification-CoC]] covers the labeling rules in detail.

A beginner might think identification is trivial: list the devices in the room. In practice it is hard because evidence hides. A laptop may have an external drive attached. A phone may sync to a cloud account. A server may store logs on a different host. A browser may keep history in a profile directory that is not visible in the file manager. Identification requires a method, not a glance.

ISO/IEC 27037:2012 treats identification as a distinct activity with its own guidelines. That separation matters because a mistake made here cannot be fixed later. If a source is not identified, it is never collected. If it is identified incorrectly, the collection targets the wrong item. Both errors weaken the investigation before analysis begins.

The identifications must also be neutral. Calling a device "the attacker's laptop" records a conclusion as if it were a fact. The correct label is a reference such as `E-0007` plus observed details, for example "laptop, black, serial visible as X, found on desk." The conclusion that it belonged to an attacker comes later, if evidence supports it. This rule is a direct application of the observation and interpretation separation required throughout this vault.

## 2. Technical internals: where sources live

Digital evidence sources fall into categories, and each category needs a different identification technique.

Physical storage devices include hard disk drives, solid-state drives, removable media, and memory cards. Identification records the make, model, serial number, capacity, interface, and visible condition. The serial number is valuable because it links the imaged device to the one at the scene. A hash alone cannot make that link.

Computing systems include desktops, laptops, servers, tablets, and embedded devices. Identification records the hostname, operating system, whether the system is powered on, and whether it is connected to a network. A powered-on system holds volatile evidence that disappears on shutdown. That observation drives the order of collection described in [[Order-of-Volatility]].

Mobile devices include phones and tablets. Identification records the device model, operating system version, lock state, and available interfaces. Lock state matters because modern devices encrypt user data when locked. NIST SP 800-101 Rev. 1, May 2014, is the published guide for mobile forensics, but it predates current devices. Its limits must be stated when it is cited.

Network sources include switches, routers, firewalls, and capture devices. Identification records the device role, management interface, log destinations, and whether traffic capture is already running. A switch mirror port may be the only place a packet capture can be made. Once the incident is over, that traffic is gone.

Cloud and remote sources include accounts, storage buckets, and software as a service applications. Identification records the provider, account identifier, region, and available export methods. There is no physical device to seal. The record instead captures the exact query or export used.

Logs and monitoring data may reside on a central server rather than the affected host. Identification records the log source, retention period, and time synchronization method. Remote logging is listed in RFC 3227 as less volatile than local disk but more volatile than archival media. It is easy to overlook because it is not physically present at the scene.

The diagram shows how a scene maps to an inventory.

```mermaid
flowchart TD
 A["Observe the scene"] --> B["List physical devices"]
 A["Observe the scene"] --> C["List running systems and network state"]
 A["Observe the scene"] --> D["List accounts and remote services"]
 B["List physical devices"] --> E["Record serial and condition"]
 C["List running systems and network state"] --> F["Record power and lock state"]
 D["List accounts and remote services"] --> G["Record provider and export method"]
 E["Record serial and condition"] --> H["Assign stable reference"]
 F["Record power and lock state"] --> H["Assign stable reference"]
 G["Record provider and export method"] --> H["Assign stable reference"]
 H["Assign stable reference"] --> I["Inventory with scope notes"]
```

Each branch produces observed facts. The stable reference is assigned only after the facts are written. That order prevents a reviewer from thinking the identifier was chosen before the item was examined.

## 3. Forensic analysis: observation, scope, and alternative explanations

An identification record is evidence about the collection process. It can support the claim that a source was present and observed at a time. It cannot support the claim that the source caused an incident. A laptop on a desk is an observation. "The laptop was used to steal data" is a conclusion that needs artifact analysis and correlation.

Scope is the central analytical concept here. Scope defines which sources are in scope for collection and which are out. A narrow scope can miss evidence. An overly broad scope can collect private data that is irrelevant and may create legal problems. RFC 3227 advises collecting more rather than less when in doubt, but also warns against intruding on privacy without strong justification. A written scope balances those rules.

Alternative explanations matter when a source is missing from the inventory. Perhaps it was never present. Perhaps it was present but not recognized. Perhaps it was recognized and deliberately excluded. Perhaps it was collected but the entry was lost. The record alone cannot decide. Investigators note the gap and seek independent evidence such as photographs, access logs, or witness statements.

Clock handling belongs in identification. A timestamp written in an inventory should include the timezone and the relationship between the system clock and UTC. RFC 3227 explicitly asks collectors to note the difference between the system clock and UTC and to label each timestamp. A log entry that says only "09:00" is ambiguous when compared with another system in a different timezone. Clock drift can shift times further. Never treat a file timestamp as proof of when a person acted.

Device identifiers need care. A serial number read from a label may differ from a serial number reported by the operating system. If both are available, record both and note the source of each. A discrepancy is an observation, not proof of tampering. It may be a label error, a firmware bug, or a different numbering scheme.

## 4. Practical implementation: building an inventory

A good inventory is a structured list. The fields below are a practical minimum for a training exercise. Real cases add legal authorization references and witness details.

| Field | Example | Why it matters |
|---|---|---|
| Reference | `E-0007` | Stable link to all later records. |
| Source type | laptop | Chooses acquisition method. |
| Location | desk in lab room 2 | Supports scene reconstruction. |
| Observed details | black, serial X, powered on | Links to the physical item. |
| State | locked, network connected | Drives volatility decisions. |
| Collector | learner | Names the observer. |
| Date and time | 2026-11-27 09:15 UTC+00:00 | Anchors the observation. |
| In scope | yes | Records the scope decision. |

Create an inventory file with a text editor. The file is derived output, so write it outside the evidence directory.

```bash
mkdir -p ~/forensics_lab/output
nano ~/forensics_lab/output/inventory.txt
```

Expected output is empty. The editor opens a buffer where you type the fields. No privileges are required.

A small Python script can write a structured inventory without modifying any source. Validation label: `NOT_TESTED`.

```python
#!/usr/bin/env python3
"""Write a structured evidence inventory record as JSON."""
import json
from datetime import datetime, timezone
from pathlib import Path

OUTPUT = Path.home() / "forensics_lab" / "output" / "inventory.json"


def main() -> None:
    """Build one inventory record and write it to disk."""
    record = {
        "case_number": "CASE-2026-TRAIN-06",
        "reference": "E-0007",
        "source_type": "synthetic text file standing in for a laptop",
        "location": "lab_original/inventory_case",
        "observed_details": "UTF-8 text, small file, generated for training",
        "state": "read-only after creation",
        "collector": "learner",
        "observed_at": datetime.now(timezone.utc).isoformat(),
        "timezone": "UTC+00:00",
        "in_scope": True,
    }
    OUTPUT.parent.mkdir(parents=True, exist_ok=True)
    OUTPUT.write_text(json.dumps(record, indent=2) + "\n", encoding="utf-8")


if __name__ == "__main__":
    main()
```

Objective: capture identification fields in a repeatable format. Dependencies: Python 3.11 standard library. Installation: none. Structure: `main` builds a dictionary and writes JSON. Execution: `python3 inventory.py`. Expected output is a new file with one record. Error handling: an unwritable output directory raises an error. Evidence-integrity implications: the script reads no evidence and writes only to the output directory. Limitations: no signature, no witness field, and no automatic check that the reference is unique. A production system adds those.

Verify the record is readable JSON.

```bash
python3 -m json.tool ~/forensics_lab/output/inventory.json
```

Expected output is the formatted JSON. Interpretation: a parse error means the record is malformed and must be rewritten.

## 5. Advanced topics: dynamic environments and corroboration

Modern environments make identification harder than a room search. Cloud resources can be created and deleted in minutes. Container instances may exist only for the duration of a task. Remote workers hold evidence in home offices across jurisdictions. Identification must keep pace with these changes.

One advanced technique is a repeated inventory. Instead of listing sources once, a team records the observed state at several times. This reveals changes such as a device appearing or disappearing, a log rotation, or a snapshot being created. Each observation gets its own timestamp and reference to the observer.

Corroboration means checking one source against another. A device listed in an inventory can be compared with a management console record. A cloud account can be compared with billing records. A hostname can be compared with a DHCP lease log. Corroboration does not prove truth, but disagreement points to a gap worth investigating. This feed into cross-source correlation described later in the learning plan.

Anti-forensic behavior complicates identification. A user may rename devices, disable network interfaces, or store data in unusual locations. An inventory based only on the operating system's view may miss hidden partitions or unmounted volumes. RFC 3227 warns that rootkits can alter the tools used to observe a system. A collector who suspects this should record the limitation and use multiple observation methods rather than claim a complete view.

Triage is another advanced topic. When hundreds of systems are in scope, a team cannot image all of them at once. Triage collects a small, high-value set from each system first: process lists, network connections, recent files, and selected logs. The triage results guide full acquisition of the most relevant systems. Triage changes the identification record because it distinguishes "identified" from "fully acquired."

Documentation quality is the final advanced concern. An identification record written hours later from memory is weaker than one written at the scene. RFC 3227 recommends detailed notes with dates and times, and suggests automatic transcripts where possible. It also warns that the transcript output must not be written to media that is part of the evidence. That detail is easy to miss and important in practice.

### Documenting the scene and the location of a source

Location is part of identification. A device found in a server rack, a desk drawer, a car, or a cloud region has different implications for access and preservation. The record should state where the source was observed, how it was accessed, and who was present. RFC 3227 advises making notes of the people involved and what they observed. That detail can matter months later when a reviewer asks how a source came into custody.

Photographs are useful when allowed by policy. A photograph can show cabling, device labels, screen state, and the relationship between devices. It is a derived record with its own timestamp and storage location. Record the camera or tool used and the timezone. Do not treat a photograph as proof of authenticity. It documents an observation at a moment.

A location record also supports scope. If a device was found in a shared area, the investigator may need to consider other users before claiming it belonged to one person. If a cloud account spans multiple regions, the export must state which region was queried. These are observations that constrain later conclusions.

### Corroborating an inventory with independent sources

An inventory based on one method is fragile. Corroboration means checking an entry against an independent record. A device serial from a label can be compared with a serial reported by a management console. A hostname can be compared with a dynamic host configuration protocol lease log. A cloud account can be compared with billing or administrative records. A storage device can be compared with a purchase or asset register.

Corroboration does not establish truth. Two records can be wrong in the same way, especially if one was copied from the other. The value is in detecting disagreement. When two sources disagree, the investigator records the conflict and seeks a third source. A conflict is a lead, not a failure of the investigation.

A practical technique is a second pass. After the first inventory, walk the scene again or query the environment again and compare. New sources often appear: a device that was powered off and later noticed, a log source on a different host, or a backup account not in the first list. Append the new entries rather than editing the old ones.

### Handling uncertainty in identification

Identification often happens with incomplete information. A device may have no visible serial. A cloud account may be accessible only through an uncertain credential. A system may be in a state the collector does not recognize. The correct response is to record the uncertainty, not to guess.

Write the observed fact and the limit separately. For example: "Serial not visible on label. Device identified by model and location only." That sentence is useful. "Serial probably X" is not useful because it invites a reviewer to treat a guess as a fact. An identifier can still be assigned. The identifier refers to the item observed, with the stated limitation.

Uncertainty also affects linkage. An item with no serial may still be linked by a photograph, a custody entry, and a hash of its image. The link is a combination of records rather than a single number. State the combination in the finding. See [[Chain-of-Custody-Documentation]] for the record structure that supports this.

If a source cannot be identified with confidence, do not acquire it silently. Escalate the decision. An acquisition of an unidentified device may be useless or may collect data outside scope. The cost of a short delay is usually lower than the cost of an unusable image.

### Special cases: virtual machines and cloud sources

A virtual machine is both a running system and a set of files on a host. Identification must record both views. The guest view provides a hostname, operating system, and network state. The host view provides the virtual disk path, the snapshot files, and the hypervisor version. A collector who records only one view may later be unable to explain which artifact came from where. See [[Live-vs-Dead-Acquisition]] for the acquisition consequences.

Cloud sources have no physical location the collector can touch. Identification records the provider, account identifier, region, service, and the data classes believed relevant. The exact export or query is part of the identification record because it defines the boundary of what was examined. A change in the query can change the result. See [[Cloud-Evidence-Collection]].

A related special case is a source that is both local and remote. A synced folder exists on a laptop and in a cloud account. The two copies may differ. Identification should list them as separate sources with separate references. Treating them as one item hides the differences and makes provenance unclear.

### Common identification errors

One error is using a device name as an identifier. Names such as `/dev/sdb` change between boots. A stable identifier and a serial number are required. Another error is recording a device model as if it were unique. Many devices share a model. Model helps describe an item; it does not identify it.

A third error is recording a location without a time. "Found in the server room" is incomplete without the date and UTC time of the observation. A fourth is naming an item by a conclusion, such as "suspicious phone." The label should be neutral. Conclusions belong in findings, where they can be supported or rejected.

A fifth error is failing to record what was not found. If the collector looked for a backup drive and found none, that is an observation worth keeping. A reviewer who later asks why no backup was collected can read the note. Silence invites the assumption that nobody looked.

## Summary

Identification finds sources and assigns stable references before collection begins. It records observed facts, scope decisions, states, and timestamps. It avoids conclusions. The quality of later analysis depends on this step because uncollected or misidentified sources cannot be recovered by analysis. The related notes [[Evidence-Prioritization]] and [[Evidence-Preservation]] continue the workflow.

## References

- [Guidelines for Evidence Collection and Archiving (RFC 3227)](https://www.rfc-editor.org/rfc/rfc3227) — D. Brezinski and T. Killalea, IETF. February 2002. Accessed 2026-11-27.
- [ISO/IEC 27037:2012: Guidelines for identification, collection, acquisition and preservation of digital evidence](https://www.iso.org/standard/44381.html) — ISO/IEC. 2012. Accessed 2026-11-27.
- [NIST SP 800-86: Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1: Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
