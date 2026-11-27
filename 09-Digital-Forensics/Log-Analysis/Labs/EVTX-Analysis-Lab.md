---
title: EVTX Analysis Lab
aliases:
  - Windows EVTX Lab
tags:
  - digital-forensics
  - log-analysis
  - lab
  - windows
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Labs
difficulty: intermediate
---

# EVTX Analysis Lab

> [!info]+ Key idea
>
> This lab parses a Windows event log file with a trusted library. The learner exports records to JSON, filters by event identifier, and writes a finding with explicit limits.

## Lab Title

Windows EVTX Parsing and Interpretation


## Objective

The objective of this lab is to practice evtx analysis on a prepared evidence set. The learner applies the documented procedure, records each step, and explains what the result supports. Completion requires the expected evidence artifacts and a written statement of limitations.

## Difficulty

Intermediate. The learner needs basic PowerShell or Python and familiarity with Windows event identifiers.

## Estimated Completion Time

Three to four hours, including dataset acquisition, parsing, and reporting.

## Learning Objectives

1. Acquire an EVTX file from a documented source with a recorded license.
2. Preserve the original file and hash a working copy.
3. Parse EVTX records with `python-evtx`.
4. Filter verified event identifiers such as 4624 and 4688.
5. Normalize event timestamps to UTC.
6. State what a record does and does not prove.


## Prerequisites

Basic Linux or Windows administration. Read `[[Logging-Fundamentals]]` before starting.

## Background Scenario

A training analyst receives an EVTX file that contains attack samples. The task is to identify logon and process creation events and to describe them without over claiming. The scenario is training only. No production system is involved.

## Evidence Description

The evidence is a single `.evtx` file from a public training corpus. The file contains Windows events written during recorded test activity. The learner does not know the exact test in advance. The task is to observe and describe records.

The EVTX format stores binary XML. A parser expands records into XML. The `System` section carries the provider, identifier, channel, computer, and creation time. The `EventData` section carries event specific fields. See `[[Windows-Event-Logs]]` for background.

## Evidence Identifiers

| Identifier | File | Description |
|---|---|---|
| EVTX-LAB-001 | selected sample `.evtx` | Working copy of a public sample |

Record the source URL, the file name, the acquisition date, the SHA-256 hash, and the license in the case sheet. Record the parser name and version.

## Authorization and Scope

The learner works in a personal virtual machine or a local analysis host. The public dataset is intended for DFIR training. Do not use the sample to attack any system. The scope is one EVTX file and derived output in a working directory.

## Required Software

- Python 3.8 or later.
- `python-evtx` installed with pip.
- A text editor.
- Optional: Windows Event Viewer on a Windows lab host.

## Tool Versions

Record the versions used.

```bash
python3 --version
python3 -m pip show python-evtx
```

Expected output is a Python version and package metadata including the version. Write the exact strings into the case sheet. Validation status: NOT_TESTED in this environment.

## Lab Architecture

```mermaid
flowchart TD
  A["Download public EVTX sample"] --> B["Preserve original read only"]
  B --> C["Create working copy and hash"]
  C --> D["python-evtx parses records"]
  D --> E["JSON and CSV derived output"]
  E --> F["Learner filters verified identifiers"]
  F --> G["Finding with limitations"]
```

The diagram shows one file moving through preservation, parsing, and interpretation. The original is never parsed directly. Derived output stays in the working directory.

## Dataset Source

The dataset is the EVTX-ATTACK-SAMPLES repository maintained by Samir Bousseaden on GitHub. The repository contains Windows event samples associated with attack and post exploitation techniques. It is intended for testing detection scripts and DFIR training. The repository was accessed on 2026-11-27. The learner should select one small sample file from the repository.

## Dataset Licensing Information

The repository states GPL-3.0 licensing. The README says the dataset uses the GNU General Public License. The learner must read the `LICENSE.GPL` file in the repository before use and record the exact license text version. GPL-3.0 has obligations for redistribution. Do not redistribute the sample outside the lab without reviewing those obligations. Attribution to the repository and author is required in the report.

## Setup Instructions

Create a working directory and install the parser.

```bash
mkdir -p ~/loglab/evtx && cd ~/loglab/evtx
python3 -m pip install python-evtx
```

`mkdir` creates the directory. `pip install` adds the library. Expected output is an installation message. If the environment blocks pip, use a virtual environment.

Download one small sample from the repository with a browser or a download tool. Record the exact URL and file name. Copy the file to the working directory with a clear name such as `sample.evtx`.


## Safety Requirements

Use the isolated lab network and the supplied synthetic evidence. Do not connect the lab to a production network. Do not run commands on the host or on a device that contains private data. Keep the original evidence read-only and analyze only the verified working copy. Replace placeholder paths, hashes and versions with values observed in your lab. Do not clear, rotate or modify logs on a shared system. Read-only inspection is required.

## Evidence Preservation Instructions

Preserve the original file and hash a working copy.

```bash
sha256sum sample.evtx > hashes.txt
cp sample.evtx work_sample.evtx
sha256sum work_sample.evtx >> hashes.txt
cat hashes.txt
```

Expected output is two identical hash values if the copy succeeded. The matching hash supports integrity of the copy. It does not prove that the sample was captured correctly by the original author. State that limit.

## Step-by-Step Procedure

1. Acquire one EVTX sample and record its URL and license.
2. Hash the original and the working copy.
3. Confirm the file begins with the ASCII string `ElfFile`. Use a hex viewer if available.
4. Run the parser on the working copy.
5. Export all records to JSON Lines.
6. Filter events 4624, 4625, and 4688.
7. Normalize creation times to UTC.
8. Write one finding that cites specific records.
9. State what the records cannot prove.

## Commands and Code

The script below opens an EVTX working copy and writes selected records to JSON Lines.

```python
import json
from Evtx.Evtx import Evtx
from xml.etree import ElementTree as ET
from datetime import datetime, timezone

NS = {'e': 'http://schemas.microsoft.com/win/2004/08/events/event'}
WANTED = {'4624', '4625', '4688'}


def system_value(system, name):
    node = system.find('e:' + name, NS)
    return node.text if node is not None else ''


def event_time(system):
    node = system.find('e:TimeCreated', NS)
    if node is None:
        return ''
    raw = node.attrib.get('SystemTime', '')
    try:
        return datetime.fromisoformat(
            raw.replace('Z', '+00:00')).astimezone(timezone.utc).isoformat()
    except ValueError:
        return ''


def export(path, output_path):
    count = 0
    with Evtx(path) as log, open(output_path, 'w', encoding='utf-8') as out:
        for record in log.records():
            try:
                root = ET.fromstring(record.xml())
            except ET.ParseError:
                continue
            system = root.find('e:System', NS)
            if system is None:
                continue
            event_id = system_value(system, 'EventID')
            if event_id not in WANTED:
                continue
            data = {node.attrib.get('Name', ''): (node.text or '')
                    for node in root.findall('.//e:Data', NS)}
            out.write(json.dumps({
                'event_id': event_id,
                'time_utc': event_time(system),
                'channel': system_value(system, 'Channel'),
                'computer': system_value(system, 'Computer'),
                'target_user': data.get('TargetUserName', ''),
                'logon_type': data.get('LogonType', ''),
                'new_process': data.get('NewProcessName', ''),
                'command_line': data.get('CommandLine', ''),
            }, sort_keys=True) + '\n')
            count += 1
    return count


if __name__ == '__main__':
    total = export('work_sample.evtx', 'selected.jsonl')
    print(f'Exported {total} records')
```

Objective: export selected EVTX records to JSON Lines. Dependencies: Python 3, `python-evtx`. Installation: as shown. Structure: `system_value` reads metadata. `event_time` normalizes time. `export` filters identifiers. Execution: run the script in the working directory. Expected output: a count. Validation status: NOT_TESTED.

## Expected Output

The following is illustrative. It shows the shape of results, not captured output.

```text
Exported N records
```

N depends on the sample selected. The JSON Lines file should contain objects with `event_id`, `time_utc`, and other fields. If N is zero, the sample may not contain the chosen identifiers. Select another sample or widen the filter after documenting the change.

## Technical Explanation

EVTX records use binary XML. A parser expands the tokens into an XML document. The namespace matches the Windows event schema. Field names in `EventData` vary by event version. A parser that assumes one version may leave fields empty. Read a sample record before interpreting fields.

Event 4624 is a successful logon. Event 4625 is a failed logon. Event 4688 is a process creation. These meanings are verified against Microsoft documentation. The command line field may be empty unless the group policy for command line capture was enabled. An empty field is not proof that no command was used.

## Evidence Interpretation

Observation: list the records found with their times, identifiers, and fields. Interpretation: describe the pattern using careful words. A 4624 event with logon type 10 suggests a remote interactive session. A 4688 event with a command line suggests a process creation with that command. Assumption: the events belong to the same actor. The sample may contain activity from several tests. Do not merge them without a shared key.

## Alternative Explanations

The sample may be a red team test rather than real malicious activity. A 4688 event may come from a benign tool. A logon may be a simulated user. A field may be empty because of configuration. State these alternatives.

## Validation Procedure

1. Confirm the working copy hash matches the original hash.
2. Confirm that the parser version is recorded.
3. Count records with a simple XML parser and compare with the script count.
4. Check that all `time_utc` values are present.
5. Verify at least one event identifier against Microsoft documentation.
6. Ask a peer to run the same export and compare counts.


## Verification

Verify the evidence identifier, source hash, acquisition method and tool version before analysis. Recalculate the working-copy hash and compare it with the recorded value. Confirm that output artifacts were written to the working directory and not to the evidence image. Record each command and its observed output. A successful lab produces the expected output and a consistent evidence trail.

## Limitations

The dataset is a training corpus. It does not represent a real incident. The sample may be incomplete. Event records are self reported by Windows. A field may depend on configuration. Absence of an identifier does not prove that the activity did not occur. GPL-3.0 obligations apply to redistribution.


## Troubleshooting

If timestamps disagree, record clock drift and use UTC for correlation. A missing event does not prove the action did not occur. Verify event IDs against the installed product version before reporting them.

## Cleanup Instructions

Keep the working directory and the case sheet. Do not delete the license record. Remove downloaded samples from shared storage if your organization requires it. Do not install the sample on a production system.

## Review Questions

1. What does the `ElfFile` header indicate?
2. Why is the working copy hashed?
3. What does event 4624 record?
4. Why might the command line field be empty?
5. What does a matching hash not prove?

## References

- [EVTX-ATTACK-SAMPLES dataset](https://github.com/sbousseaden/EVTX-ATTACK-SAMPLES) — Samir Bousseaden. GPL-3.0. Accessed 2026-11-27.
- [python-evtx parser](https://github.com/williballenthin/python-evtx) — Willi Ballenthin. Apache License 2.0. Accessed 2026-11-27.
- [Event 4624 — An account was successfully logged on](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4624) — Microsoft. Accessed 2026-11-27.
- [Event 4688 — A new process has been created](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4688) — Microsoft. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
