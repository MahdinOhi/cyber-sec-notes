---
title: Live vs Dead Acquisition
aliases:
  - Live and Dead Acquisition
  - Live Acquisition versus Dead Acquisition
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

# Live vs Dead Acquisition

> [!info]+ Key idea
>
> Live acquisition captures a running system, including memory and connections. Dead acquisition captures storage after power-off with write protection. The two methods answer different questions and are often used together, with live capture first.

## 1. Fundamentals: two states, two methods

A system can be acquired in two states. Live acquisition happens while the operating system is running. Dead acquisition happens after the system is powered off. The state determines which evidence is available.

Live acquisition can capture memory, process lists, open connections, loaded modules, temporary file systems, and decrypted data. These sources disappear at shutdown. Dead acquisition captures storage: files, unallocated space, slack space, and file system metadata. Storage persists, but its volatile context is gone.

The choice is not about which method is better. It is about which question the investigation must answer. If the question is "what processes and connections existed at the time of the incident," live acquisition is essential. If the question is "what files and deleted records are on the disk," dead acquisition is essential. Many cases need both.

RFC 3227 gives the principle that connects them: proceed from volatile to less volatile, and do not shut down until evidence collection is complete. That implies live capture before dead capture. The same document warns that shutdown scripts may destroy evidence, so powering off early can be harmful.

The terms "live" and "dead" describe the system state, not the investigator's speed. A live acquisition can take minutes. A dead acquisition of a large disk can take hours. Speed is not the defining property.

> [!warning]+ Authorization boundary
>
> Live acquisition changes a running system in small ways. Running a tool allocates memory and may write logs. These changes are acceptable only under a defined authorization and must be recorded. Never perform live acquisition on a system you are not authorized to examine.

## 2. Technical internals: what each method touches

Live acquisition uses trusted tools run from protected media or a controlled channel. On Linux, an analyst captures process tables with `ps`, network state with `ip`, kernel statistics from `/proc`, and a full memory image with a dedicated acquisition module. On Windows, an analyst uses prepared binaries to capture process, network, and memory state. The output goes to external media or a collection server, never to the evidence disk.

The main technical risk in live acquisition is trust. Tools from the system under examination may be modified by a rootkit. RFC 3227 advises running evidence-gathering programs from protected media and notes that kernel-level rootkits can still give an incomplete picture. The collector records that limitation. Cross-checking with a memory image and with independent logs helps.

Dead acquisition attaches the storage device to a forensic workstation through a write blocker. The blocker permits read commands and rejects writes. The workstation then images the device bit by bit. Because the operating system of the evidence machine is not running, file access times are not updated by ordinary use. This is the cleanest way to preserve storage.

The main technical risk in dead acquisition is state loss. Power-off destroys memory, connections, and any encryption keys held there. A full-disk encrypted volume that was mounted becomes unreadable. A system with anti-forensic shutdown scripts may delete files during power-off. RFC 3227 explicitly warns about both outcomes.

A third approach combines the two. A hypervisor snapshot of a virtual machine can capture memory and disk at one instant without running tools inside the guest. This is live in effect but avoids in-guest trust. The collector must record the hypervisor version and snapshot settings.

The diagram compares the flows.

```mermaid
flowchart TD
 A["System state"] --> B{"Powered on"}
 B{"Powered on"} -->|Yes|C["Live acquisition"]
 B{"Powered on"} -->|No|D["Dead acquisition"]
 C["Live acquisition"] --> E["Memory and process state"]
 C["Live acquisition"] --> F["Network connections"]
 C["Live acquisition"] --> G["Then power off safely"]
 D["Dead acquisition"] --> H["Attach write blocker"]
 H["Attach write blocker"] --> I["Bitstream image of storage"]
 G["Then power off safely"] --> I["Bitstream image of storage"]
 E["Memory and process state"] --> J["Verified derived evidence"]
 F["Network connections"] --> J["Verified derived evidence"]
 I["Bitstream image of storage"] --> J["Verified derived evidence"]
```

The diagram shows that the flows converge. Live capture does not replace storage imaging. It precedes it when the system is running. The final outputs are all derived evidence with their own hashes.

## 3. Forensic analysis: tradeoffs and supported claims

Live acquisition supports claims about the running state at capture time. A process list from memory shows what the operating system tracked at that instant. A connection entry shows a socket present at that instant. A memory image may show injected code or decrypted content. These claims are narrow and time-bound.

Dead acquisition supports claims about storage bytes at imaging time. A file in an image shows that its bytes were present in that location. A deleted record in unallocated space shows that its bytes remained there. These claims are also narrow. They do not establish who created the file or when a person acted.

Neither method proves authenticity. A process list can be altered by a rootkit. A disk image can be of the wrong device. Verification confirms that the copy matches the source as read. It does not confirm that the source was the correct one or that it was genuine.

Alternative explanations must be stated. A missing process may mean no process, a hidden process, a failed tool, or a process that exited before capture. A file absent from an image may mean it was deleted, never existed, or lived on a remote share that was not imaged. A decrypted document in memory may have been opened by a user, an automated process, or a decoy.

Contamination differs by method. Live tools write small amounts of data and change in-memory state. Dead imaging with a write blocker changes almost nothing. The collector records both kinds of change. RFC 3227 says to minimize changes and to keep notes and transcripts off evidence media.

Time synchronization matters in both methods. A live capture timestamp and a file timestamp must be placed on a common timeline before correlation. RFC 3227 asks collectors to note the difference between the system clock and UTC. Clock drift is a separate source of error. Never treat a timestamp as proof of a person's action.

## 4. Practical implementation: two small capture workflows

The live example is for an authorized disposable Linux virtual machine. Validation label: `NOT_TESTED`.

```bash
mkdir -p ~/forensics_lab/live_capture
date -u +'%Y-%m-%dT%H:%M:%SZ' > ~/forensics_lab/live_capture/start_utc.txt
ps auxww > ~/forensics_lab/live_capture/processes.txt
ip addr > ~/forensics_lab/live_capture/interfaces.txt
ip route > ~/forensics_lab/live_capture/routes.txt
cat /proc/net/tcp > ~/forensics_lab/live_capture/tcp_kernel.txt
date -u +'%Y-%m-%dT%H:%M:%SZ' > ~/forensics_lab/live_capture/end_utc.txt
```

Purpose: capture process, interface, route, and kernel socket state in order. `/proc/net/tcp` exposes the kernel's TCP table. Expected output is text files in `live_capture`. Limitation: these tools are from the system under examination. A rootkit may alter their view. Privileges: some reads require root.

The dead example images a disposable lab device with a write blocker attached. Validation label: standard `dd` syntax; output illustrative.

```bash
lsblk -o NAME,SIZE,MODEL,SERIAL,ROTA
sudo dd if=/dev/sdX of=/mnt/output/dead_image.raw bs=4M status=progress conv=noerror,sync
sha256sum /mnt/output/dead_image.raw > /mnt/output/dead_image_hash.txt
```

Purpose: identify the device, image it, and hash the image. `lsblk` provides model and serial for identification. Expected output: progress lines and a hash file. Limitation: `dd` does not enforce write protection; the physical write blocker is the control. Verify the `if` value before running. A mistake here can overwrite a disk.

A Python manifest helper records both workflows as derived records. Validation label: `NOT_TESTED`.

```python
#!/usr/bin/env python3
"""Write a manifest that distinguishes live from dead acquisition outputs."""
import json
from datetime import datetime, timezone
from pathlib import Path

OUTPUT = Path.home() / "forensics_lab" / "acquisition_manifest.json"


def main() -> None:
    """Build a small manifest with two method records."""
    now = datetime.now(timezone.utc).isoformat()
    payload = {
        "case_number": "CASE-2026-TRAIN-09",
        "timezone": "UTC+00:00",
        "methods": [
            {
                "method": "live",
                "system_state": "powered on",
                "artifacts": ["processes.txt", "interfaces.txt", "routes.txt"],
                "tool_note": "trusted lab utilities",
                "captured_at_utc": now,
            },
            {
                "method": "dead",
                "system_state": "powered off",
                "artifacts": ["dead_image.raw"],
                "tool_note": "dd with hardware write blocker",
                "captured_at_utc": now,
            },
        ],
    }
    OUTPUT.write_text(json.dumps(payload, indent=2) + "\n", encoding="utf-8")


if __name__ == "__main__":
    main()
```

Objective: keep method descriptions with the artifacts. Dependencies: Python 3.11 standard library. Installation: none. Structure: `main` writes two method records. Execution: `python3 acquisition_manifest.py`. Expected output: one JSON file. Error handling: an unwritable directory raises an error. Evidence-integrity implications: the script writes only derived metadata. Limitations: no hashes in this manifest and one shared timestamp; add both in real work.

## 5. Advanced topics: encryption, virtualization, and decision making

Encryption is the strongest reason to choose live first. An unlocked volume often holds its key in memory. If the analyst powers off, the key disappears and storage becomes unreadable. Live memory capture may preserve the key. A locked volume has no such key in memory, which changes the decision. NIST SP 800-101 Rev. 1, May 2014, discusses mobile lock state but predates modern devices.

Virtualization blurs the distinction. A hypervisor snapshot can capture guest memory and virtual disk at one instant. The snapshot is a derived artifact that may alter hypervisor state. The collector records the hypervisor version, snapshot type, and whether the guest was paused. In-guest tools are avoided when possible because the hypervisor view is independent of a compromised guest.

Anti-forensics shapes the decision. A deadman switch may wipe data when the network is disconnected or when shutdown begins. A malicious startup script may delete files on reboot. RFC 3227 warns about both. The collector assesses the risk and records the reasoning. There is no universal rule that live is always safer. In some incidents immediate isolation prevents remote destruction.

Decision making under uncertainty is the advanced skill. A collector asks: What evidence can only be captured while running? What would be destroyed by power-off? Does encryption make memory critical? Is there a deadman risk? What does the authorization permit? The answers produce a written plan with an order. The plan is recorded before the first action and updated when conditions change.

Scale affects the choice. A fleet of endpoints may be captured with lightweight live triage first, then a subset imaged dead. Triage outputs are derived evidence with their own hashes and identifiers. See [[Evidence-Prioritization]] for the ranking method.

### A hybrid workflow that uses both methods

Most serious cases use both methods. A typical sequence captures volatile data first, then powers the system down under a documented decision, then images storage with a write blocker. The live artifacts and the disk image are separate evidence sets. Each has its own identifier, hash, and record. Neither is folded into the other.

The handover between the two is a decision point. Before shutdown, the collector confirms that the required volatile artifacts were captured and verified. If memory capture failed, powering off destroys the chance to retry. The record should state that the check was performed. RFC 3227 warns that shutdown scripts may destroy evidence, so shutdown is a deliberate step, not an afterthought.

A virtual machine changes the sequence. A hypervisor snapshot can capture memory and virtual disk together, avoiding the shutdown decision. The collector records the hypervisor version, snapshot type, and whether the guest was paused. The snapshot is derived evidence. A working copy is made from it before analysis.

The two evidence sets are then analyzed together. A process from memory is compared with an executable on disk. A connection from memory is compared with logs from the image. Agreement supports a conclusion. Disagreement is a lead. This cross-source correlation is one of the main benefits of collecting both sets.

### Recording the method decision

The choice of live first or dead first is a judgment that must be explained. Record six things: the system state observed, the volatile sources judged at risk, the encryption or lock state, any deadman risk, the authorization boundary, and the chosen order with a UTC timestamp. A reviewer can then evaluate the decision with the information available at the time.

If the decision changes during the incident, append a new entry. Do not rewrite the first. A case may begin with a live capture, move to imaging, and later require a cloud export. Each decision is a separate record. See [[Evidence-Collection-Documentation]] for the field set.

A short example: "System powered on with an unlocked encrypted volume. Memory captured at 09:10 UTC before imaging because the key was likely volatile. No deadman indicator observed. Authorized for this host only." That sentence states observation, reason, and limit without claiming a conclusion about the incident.

### Failure modes in each method

Live acquisition failures include untrusted tools, incomplete process views, partial captures, and writing output to the wrong medium. A tool that comes from the system under examination may be modified. A process list may omit a hidden process. A capture script that writes to the evidence disk can contaminate the system. Each failure has a record and a stated limitation.

Dead acquisition failures include wrong device selection, missing write protection, read errors, and state loss from power-off. A wrong `if` value in an imaging command can overwrite a disk. A missing write blocker can let the workstation mount the device and alter metadata. Read errors produce a partial image. Power-off destroys memory and keys.

Both methods can fail through documentation. A capture with no timestamp, no tool version, or no hash is hard to use. A finding that does not state which method produced an artifact invites confusion. The collector records the method beside each artifact so the analyst knows the source and its limits.

A failed acquisition should not be silently repeated until it looks clean. Record the first failure, understand it, and then reacquire with a new identifier. See [[Acquisition-Errors]] for the error categories. A reacquisition that hides the first attempt is a custody defect.

### Two worked scenarios

Scenario one: a powered-on workstation with an encrypted volume mounted. Live capture preserves the key in memory, the process list, and the connections. The collector then powers off under a documented decision and images the disk. The image alone would have been ciphertext. The two evidence sets together allow decryption and analysis. The finding states that memory was captured before power-off because the volume was unlocked.

Scenario two: a powered-off laptop found in a storage room. No volatile data exists. The collector records that observation, attaches a write blocker, and images the disk. There is no memory artifact and no connection list. The finding states that no volatile source was available and that conclusions about process state are not supported. A reviewer can see why the collection differs from scenario one.

Both scenarios are defensible. Neither is a failure. The quality of a collection is judged by whether it matched the system state and answered the question within authorization, not by whether it used the most elaborate method.

### Tool trust and prepared media

RFC 3227 advises keeping evidence-gathering programs on read-only media and being prepared to testify to their authenticity. A prepared toolkit is built and tested before an incident. It includes tools for each operating system the organization manages. Versions are recorded. The kit is write-protected so that a tool cannot be modified by the system under examination.

Even prepared tools have limits. A kernel-level rootkit can alter what a tool observes. The collector records that risk and seeks corroboration from independent sources, such as a hypervisor view or a memory image parsed with a different structure. A single tool output is rarely enough for a strong claim.

Output must never be written to the evidence medium. A live capture that writes its transcript to the system disk contaminates the system. A dead image written to the source device destroys evidence. The output directory is checked before the first command. See [[Evidence-Preservation]].

### Training and rehearsal

A runbook that has never been tested is not a control. Teams rehearse on disposable systems and measure how long each step takes. They record which commands failed, which privileges were missing, and which tools produced unexpected output. The rehearsal results are used to fix the runbook.

Rehearsal also exposes ordering mistakes. A script that collects disk before memory is a common error when code is written in a convenient order rather than the volatility order. Reviewing the timestamps in a rehearsal manifest reveals the mistake. It is far cheaper to find it in training than in a case.

The final measure of a collection workflow is reproducibility. Another trained person should be able to read the record, repeat the steps on a synthetic system, and obtain the same artifacts and hashes. If they cannot, the record is incomplete. That is the standard the examples in this note aim to illustrate.

### One more consideration: legal scope

Authorization follows the system, not the method. A collector authorized to image a disk is not automatically authorized to capture memory, because memory may contain data outside the scope of the warrant or policy. The decision record should name the exact systems and data classes covered. RFC 3227 tells collectors to follow site policy and legal guidance. When scope is unclear, stop and ask before capturing.

Scope also differs across jurisdictions for cloud and mobile sources. A provider may be in one country, the account holder in another, and the incident in a third. The collection method must respect the relevant rules. This vault does not give legal advice. It records the principle that collection decisions are made within an explicit authorization and that uncertainty is escalate, not ignored.

## Summary

Live acquisition captures a running system and preserves volatile state. Dead acquisition images powered-off storage under write protection. The methods answer different questions and are often combined, with live capture first. Both require documentation, verification, and limits stated clearly. The workflow continues with [[Physical-Acquisition]], [[Logical-Acquisition]], and the order of volatility discussion.

## References

- [Guidelines for Evidence Collection and Archiving (RFC 3227)](https://www.rfc-editor.org/rfc/rfc3227) — D. Brezinski and T. Killalea, IETF. February 2002. Accessed 2026-11-27.
- [ISO/IEC 27037:2012: Guidelines for identification, collection, acquisition and preservation of digital evidence](https://www.iso.org/standard/44381.html) — ISO/IEC. 2012. Accessed 2026-11-27.
- [NIST SP 800-86: Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1: Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
