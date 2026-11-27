---
title: Order of Volatility
aliases:
  - Volatility Order
  - Evidence Collection Order
tags:
  - digital-forensics
  - evidence-collection
  - concept
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Module 03 Evidence Collection
difficulty: intermediate
---

# Order of Volatility

> [!info]+ Key idea
>
> The order of volatility tells a collector to capture the fastest-changing evidence first. RFC 3227 gives the classic sequence from registers and cache down to archival media, but the sequence is a principle, not a rigid script.

## 1. Fundamentals: what volatility means

Volatility is the tendency of data to change or disappear over time. A value in a processor register may change in nanoseconds. A process table changes as processes start and stop. A file on disk may remain for years. The order of volatility ranks these layers by how quickly they are lost.

The rule is simple: collect the most volatile evidence first. If a system will be powered off, memory must be captured before shutdown because random access memory loses its contents when power is removed. If a log rotates every hour, capture it before rotation. If a cloud provider deletes records after 30 days, export them before expiry.

The idea is formalized in RFC 3227, "Guidelines for Evidence Collection and Archiving," by D. Brezinski and T. Killalea, February 2002. Section 2.1 states: "When collecting evidence you should proceed from the volatile to the less volatile." It then gives an example order for a typical system.

Why does this matter for investigation? Because collection is irreversible in practice. Once power is removed, memory is gone. Once a log rotates, the old file may be overwritten. Once a snapshot expires, the data cannot be recovered. A collector who works in the wrong order loses evidence permanently. No amount of later analysis can restore what was never captured.

The order also shapes the relationship between live and dead acquisition. Live capture targets the upper, volatile layers. Dead acquisition targets storage. A complete collection often needs both, and the order determines which comes first. See [[Live-vs-Dead-Acquisition]] and [[Volatile-Evidence]].

A beginner should not read the order as a statement of importance. A disk image may contain the decisive artifact. The order is about survival, not value. A volatile process list may be collected first and turn out to be ordinary. That is acceptable. Losing it would have been worse.

## 2. Technical internals: the classic sequence and what sits in each layer

RFC 3227 gives this example order, from most to least volatile:

1. Registers and cache.
2. Routing table, address resolution protocol cache, process table, kernel statistics, memory.
3. Temporary file systems.
4. Disk.
5. Remote logging and monitoring data relevant to the system.
6. Physical configuration and network topology.
7. Archival media.

Each layer needs a different tool. Registers and cache require specialized hardware or hypervisor support and are rarely collected in ordinary casework. Routing tables and address resolution protocol caches are read with operating system commands. Process tables and kernel statistics come from process tools. Memory requires a dedicated acquisition tool that writes a dump file. Temporary file systems live in memory-backed directories and disappear on reboot. Disk requires imaging with write protection. Remote logs come from a log server. Physical configuration includes device inventory and cabling, which can be photographed. Archival media includes backups and tapes.

The diagram shows the classic order as a flow.

```mermaid
flowchart TD
 A["Registers and cache"] --> B["Routing and ARP caches"]
 B["Routing and ARP caches"] --> C["Process table and kernel statistics"]
 C["Process table and kernel statistics"] --> D["Memory"]
 D["Memory"] --> E["Temporary file systems"]
 E["Temporary file systems"] --> F["Disk"]
 F["Disk"] --> G["Remote logs and monitoring data"]
 G["Remote logs and monitoring data"] --> H["Physical configuration and topology"]
 H["Physical configuration and topology"] --> I["Archival media"]
```

The arrow means "collect this before the next item." It does not mean one item causes the next. In practice several layers are captured in one live-response script. The script still follows the order internally.

Modern systems add layers the 2002 list does not name. Cloud control plane records and audit logs have their own retention timers. Virtual machine snapshots capture memory and disk together. Mobile devices hold keys in memory only while unlocked. Container runtimes keep ephemeral state in layered file systems. These layers do not fit the seven-item list cleanly. A collector places them by asking the same question: how fast is this lost?

RFC 3227 also gives two cautions in section 2.2. Do not shut down until evidence collection is complete, because startup and shutdown scripts may destroy evidence. Do not trust programs on the system; run evidence-gathering tools from protected media. It further warns that disconnecting a system from the network may trigger deadman switches. These cautions qualify the order. Speed is not achieved by blindly following a list.

The same section warns against tools that modify the access time of all files, such as `tar` or `xcopy`. A collector who uses such a tool on live evidence changes metadata while claiming to preserve it. That is a contamination failure, not a minor detail. See [[Evidence-Contamination]].

## 3. Forensic analysis: limits and alternative explanations

The order of volatility is a heuristic. It is not a law, and it has clear limits.

First, the order assumes a typical system. A modern solid-state drive with TRIM enabled may lose deleted data faster than a remote log stored for a year. The classic placement of disk above remote logs is then misleading for deleted data. A collector must ask about the specific device, not recite the list.

Second, the order does not rank relevance. A process table collected first may hold nothing useful. The order protects against loss, not against wasted effort. Prioritization, covered in [[Evidence-Prioritization]], adds relevance and scope to the decision.

Third, the order can conflict with preservation. Capturing memory may require running an agent that writes a small amount of data to disk. RFC 3227 says to minimize changes and to keep the transcript output off evidence media. The collector balances a small, documented change against a large loss. The decision must be recorded with its reasoning.

Fourth, the order is disrupted by encryption. An unlocked volume may hold the only key in memory. Memory capture then outranks everything. A locked volume may have no useful memory at all. The same device produces different orders in different states.

Alternative explanations matter when volatile data is missing. A process list with no suspicious entry may mean no suspicious process existed, a rootkit altered the tool output, the capture ran after the process exited, or the tool failed to load. A collector states these alternatives rather than concluding the system was clean. RFC 3227 acknowledges that kernel-level rootkits can cause tools to give an incomplete picture.

Time handling is part of volatility analysis. RFC 3227 asks collectors to note the difference between the system clock and UTC and to indicate whether each timestamp is local or UTC. A volatile capture without a timezone label is hard to correlate with log evidence. Clock drift further complicates alignment. Never treat a captured timestamp as proof of when a person acted.

## 4. Practical implementation: an ordered capture script

A live capture script in an authorized lab can collect several volatile layers in order. The script below is a teaching example for a disposable Linux virtual machine. Validation label: `NOT_TESTED`. Do not run it on a production system.

```bash
#!/bin/bash
# Authorized-lab volatile capture. Writes output to a separate directory.
set -u
OUT="/home/learner/forensics_lab/volatile_output"
mkdir -p "$OUT"

date -u +'%Y-%m-%dT%H:%M:%SZ' > "$OUT/capture_start_utc.txt"
ip route > "$OUT/routing_table.txt"
ip neigh > "$OUT/arp_cache.txt"
ps auxww > "$OUT/process_table.txt"
cat /proc/stat > "$OUT/kernel_statistics.txt"
uname -a > "$OUT/kernel_version.txt"
date -u +'%Y-%m-%dT%H:%M:%SZ' > "$OUT/capture_end_utc.txt"
```

Purpose: capture network and process state in a rough volatility order, with UTC timestamps. The `-u` flag on `date` prints UTC. `ip route` and `ip neigh` read the routing table and neighbor cache. `ps auxww` lists processes with full command lines. `/proc/stat` holds kernel statistics. Installation: `ip` is in the `iproute2` package; other tools are standard on Ubuntu. Privileges: some output requires root. Expected output: several text files in `volatile_output`. Interpretation: these are observations at the capture time. Limitations: the tools come from the system under examination and may be untrustworthy. No memory image is taken here. A memory capture requires a dedicated tool such as a Linux memory acquisition module.

A Python helper can record the order and timestamps as a manifest. Validation label: `NOT_TESTED`.

```python
#!/usr/bin/env python3
"""Record an ordered list of volatile capture steps with UTC timestamps."""
import json
from datetime import datetime, timezone
from pathlib import Path

OUTPUT = Path.home() / "forensics_lab" / "volatile_output" / "capture_manifest.json"
STEPS = [
    "routing_table.txt",
    "arp_cache.txt",
    "process_table.txt",
    "kernel_statistics.txt",
    "kernel_version.txt",
]


def main() -> None:
    """Write a manifest that documents capture order and context."""
    now = datetime.now(timezone.utc).isoformat()
    records = [
        {"sequence": index, "artifact": name, "captured_at_utc": now}
        for index, name in enumerate(STEPS, start=1)
    ]
    manifest = {
        "case_number": "CASE-2026-TRAIN-07",
        "environment": "authorized disposable Linux VM",
        "timezone": "UTC+00:00",
        "tool_note": "system utilities from trusted lab image",
        "records": records,
    }
    OUTPUT.parent.mkdir(parents=True, exist_ok=True)
    OUTPUT.write_text(json.dumps(manifest, indent=2) + "\n", encoding="utf-8")


if __name__ == "__main__":
    main()
```

Objective: make the collection order auditable. Dependencies: Python 3.11 standard library. Installation: none. Structure: `main` builds a list of records and writes JSON. Execution: `python3 capture_manifest.py`. Expected output is a JSON file with five steps. Error handling: an unwritable directory raises an error. Evidence-integrity implications: the script writes only to the output directory. Limitations: all records share one timestamp, which is a simplification. A real script stamps each step separately.

Record the tool versions and the collector in notes. Without them, the manifest is a list without provenance.

## 5. Advanced topics: cloud, mobile, virtualization, and deadman risks

Cloud environments replace physical volatility with retention policy. An audit log may expire in 30 days. An object version may be deleted immediately. An instance store volume disappears when the instance stops. Collectors must learn provider retention rules and export high-risk records first. The hash of an export supports integrity of the export, not of the provider's database. See [[Cloud-Evidence-Collection]].

Mobile devices add lock state to the order. An unlocked device may expose memory and keys that vanish when it locks or powers off. A locked device may require a different acquisition path. NIST SP 800-101 Rev. 1, May 2014, is the published mobile forensics guide but predates modern devices. Its limits must be stated. See [[Mobile-Evidence-Acquisition]].

Virtual machines challenge the layer model. A running guest has memory held in a host file. A hypervisor snapshot can capture disk and memory at one instant, which avoids ordering conflicts inside the guest. The collector must still record the hypervisor version, snapshot type, and whether the snapshot changed guest state. A snapshot is a derived artifact, not the original guest.

Anti-forensics interacts directly with volatility. A deadman switch may wipe data when a network cable is removed or when a process stops. RFC 3227 explicitly warns about this. The response is not to skip isolation but to assess the risk and record the decision. In some cases volatile capture comes before isolation. In others, immediate isolation prevents remote destruction. The correct choice depends on the incident and must be justified in notes.

Large-scale collection changes the order again. When many systems are in scope, a team captures triage data from all of them before full imaging of any. This is a global application of volatility: light, fast captures first across the fleet, then deep captures of selected systems. The priority worksheet from [[Evidence-Prioritization]] records that choice.

Automation must preserve the order visibly. A script that collects disk before memory because the code is shorter defeats the principle. Review the script, record the sequence, and verify the timestamps. A collector who cannot explain the order should not run the tool.

### Turning the order into a runbook

A principle becomes useful when it is written as a runbook. A runbook lists the steps in the order they must be performed, the tool for each step, the output file name, and the timestamp field. It is prepared before an incident and rehearsed. RFC 3227 recommends procedures that are unambiguous and tested, because speed and accuracy both matter in a crisis.

A simple runbook for a Linux system might read: record UTC time, capture routing table, capture neighbor cache, capture process table, capture kernel statistics, capture memory, then power off under a documented decision, then image storage with a write blocker. Each step writes to a separate directory. Each output gets a hash. The runbook states which steps require root privileges and which tools must come from prepared media.

The runbook also states stop conditions. If a step fails, the collector records the failure and does not skip ahead. If a deadman switch is suspected, the collector pauses and escalates. If the system is a virtual machine, the runbook substitutes a hypervisor snapshot and records the hypervisor version. A runbook that allows silent skipping is not a control.

Rehearsal matters. A procedure that looks correct on paper may fail because a tool is missing a library or a command needs privileges the collector does not have. Testing on a disposable system reveals those problems before a real case. The test itself produces derived output that should not be retained as case evidence.

### Where the classic list breaks

The seven-item list in RFC 3227 was written for a typical 2002 system. Several modern layers do not fit cleanly.

Cloud records have retention timers set by provider policy rather than by power state. An audit log that expires in 30 days is more urgent than a disk that will remain unchanged for years. The list places disk above remote logs, but a short cloud retention reverses that practical order. The collector asks about retention before ranking.

Solid-state storage breaks the assumption that deleted data persists. TRIM can erase deleted blocks quickly. A disk that would have preserved deleted data in 2002 may not do so on a modern drive. The list still places disk below memory, which is correct, but expectations about recovery must change.

Virtual machines hold guest memory in host files and can be snapshotted as a unit. The distinction between volatile and non-volatile blurs. A snapshot captures both at one instant, which avoids ordering conflicts inside the guest but introduces hypervisor state changes that must be recorded.

Mobile devices add lock state as a factor. An unlocked device may expose keys that vanish on locking. A locked device may yield nothing from memory. The order depends on a condition the 2002 list does not mention. NIST SP 800-101 Rev. 1, May 2014, is the published guide but predates current devices, so state that limit.

### Recording the sequence

A collector must be able to show the order actually used. A manifest with a sequence number, artifact name, UTC timestamp, tool name, tool version, and hash is sufficient for a small capture. The Python helper earlier in this note writes part of that record. In a real case, each step is stamped separately rather than sharing one timestamp.

The record should also state the reason for the order. A sentence such as "memory captured before shutdown because the volume was unlocked" explains a judgment. A reviewer can then evaluate the decision with the information available at the time. A list of steps without reasons is harder to defend.

When the order changes, append a new version. Do not rewrite the first manifest. A case that spans days may have an initial live capture, a later storage image, and a final cloud export. Each has its own sequence and reason. Together they show the collection history.

### The order and the written record

The order of volatility is a claim about process. To make that claim defensible, the collector records the sequence with timestamps and tool versions. A manifest such as the one in this note is a simple form. It should state that the sequence was chosen from the volatility principle and that the system state allowed each step. A memory capture that was skipped because the tool failed is different from one skipped because the system was already off. Both are recorded.

A reviewer may ask why a less volatile source was collected before a more volatile one. The answer must be in the record. Common reasons include a deadman risk, a tool failure, an authorization limit, or a source that was not yet identified. Each reason is a fact about the collection, not an excuse. Write it at the time.

The order also affects what can be concluded. If memory was never captured, a finding cannot claim anything about process state. If remote logs were exported after storage imaging, the collector states that delay. The absence of a step is a limit of the evidence. See [[Evidence-Collection-Documentation]].

### Practice with a synthetic scenario

A training exercise makes the order concrete. Imagine a Linux virtual machine that is running, holds an unlocked encrypted volume, and has a log directory that rotates hourly. The correct sequence is to record UTC time, capture process and network state, capture memory, export the current log before rotation, then power off under a documented decision, then image the disk with a write blocker. Each step writes to a separate output directory and gets a hash.

Now change one condition. Suppose the system is already powered off when the collector arrives. Memory is gone. The collector records that observation and moves to storage imaging, then seeks remote logs that may still exist. The order still applies, but it starts at a different point. A rigid recitation of the seven-item list would not capture that reasoning.

A second change: suppose a deadman switch is suspected. The collector may choose to isolate first despite losing some volatile data. That decision is recorded with its reason. The point of practice is not to memorize one sequence. It is to apply the principle to changing conditions and explain the result.

## Summary

The order of volatility collects fast-changing data before stable data. RFC 3227 gives the classic sequence from registers and cache to archival media. Modern systems add cloud, mobile, and virtual layers. The order is a principle, not a script. It must be combined with relevance, scope, preservation controls, and explicit documentation of limits and alternative explanations.

## References

- [Guidelines for Evidence Collection and Archiving (RFC 3227)](https://www.rfc-editor.org/rfc/rfc3227) — D. Brezinski and T. Killalea, IETF. February 2002. Accessed 2026-11-27.
- [ISO/IEC 27037:2012: Guidelines for identification, collection, acquisition and preservation of digital evidence](https://www.iso.org/standard/44381.html) — ISO/IEC. 2012. Accessed 2026-11-27.
- [NIST SP 800-86: Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1: Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [Volatility 3 Documentation](https://volatility3.readthedocs.io/en/latest/) — Volatility Foundation. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
