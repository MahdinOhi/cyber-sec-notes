---
title: Memory Network Artifact Lab
aliases:
  - Volatility Network Artifact Lab
tags:
  - digital-forensics
  - memory-forensics
  - lab
  - network
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Memory Forensics
difficulty: intermediate
---

# Memory Network Artifact Lab

> [!info]+ Key idea
>
> Use `linux.ip.Addr`, `linux.ip.Link`, and `mac.ifconfig` to observe interface configuration recorded in kernel memory. These plugins describe local settings, not attribution. Compare the results with a documented baseline and state the limits of address evidence.

## Lab Title

Recovering Network Configuration from a Memory Image with Verified Plugins.


## Objective

The objective of this lab is to practice memory network artifact on a prepared evidence set. The learner applies the documented procedure, records each step, and explains what the result supports. Completion requires the expected evidence artifacts and a written statement of limitations.

## Difficulty

Intermediate. Basic networking concepts from `01-Networking-Fundamentals/` are helpful.

## Estimated Completion Time

Three hours.

## Learning Objectives

After completing this lab, the learner can:

1. Select verified network configuration plugins for Linux and macOS images.
2. Explain why no Windows network plugin name is verified in this vault.
3. Run network plugins on a working copy and preserve structured output.
4. Parse address and link information with Python.
5. Compare recovered configuration with a synthetic baseline.
6. State what a local interface address supports and what it does not prove.
7. List alternative explanations for missing or unexpected configuration.


## Prerequisites

Basic operating-system memory concepts. Read `[[RAM-Architecture]]` and `[[Virtual-Memory]]` before starting.

## Background Scenario

The disposable virtual machine used in earlier labs was configured with a synthetic loopback address and a private address on an isolated virtual interface. The lab supervisor kept a baseline of the intended configuration. Your task is to recover interface configuration from memory and compare it with that baseline. No real network is involved. All addresses are reserved for documentation or private use.

## Evidence Description

The evidence is a verified working copy of a Linux memory image. The relevant artifacts are kernel interface structures captured in memory. The plugins `linux.ip.Addr` and `linux.ip.Link` read those structures. For a macOS image, the verified plugin is `mac.ifconfig`.

The recovered configuration is derived evidence. It describes the state recorded at capture time. It does not show remote peers, traffic, or attribution.

## Evidence Identifiers

| Identifier | Meaning | Example value |
|---|---|---|
| Case identifier | Unique case reference | `LAB-MEM-2026-004` |
| Evidence identifier | Unique item reference | `MEM-0004` |
| Image family | Namespace selector | `linux` |
| Address export | Plugin output | `ip_addr.csv` |
| Link export | Plugin output | `ip_link.csv` |
| Baseline | Synthetic configuration record | `network_baseline.txt` |
| Timezone | Timezone for recorded times | `UTC` |

Use your own values. The examples are templates only.

## Authorization and Scope

> [!warning]+ Authorized environment only
>
> Work only with the disposable image and its synthetic configuration. Do not scan, probe, or connect to any network based on addresses found in memory. An address in a configuration table is not permission to interact with it.

Scope boundaries:

- In scope: one working copy, verified network plugins, derived exports, and the synthetic baseline.
- Out of scope: the host network, the internet, and any system not owned by the laboratory.
- Stop condition: if a plugin reports unsatisfied requirements, stop and resolve symbols before continuing.

## Required Software

- Volatility 3 in an activated environment.
- A working copy with a matching symbol table.
- Python 3 for parsing exports.
- A text editor for the finding.
- The synthetic network baseline created by the lab setup script.

## Tool Versions

| Tool | Version field | Where recorded |
|---|---|---|
| Volatility 3 | `<from vol --version>` | Finding header |
| Plugin names | `<from installed build>` | Finding header |
| Symbol source | `<file or package>` | Finding header |
| Python | `<from python --version>` | Script manifest |

Record observed values only.

## Lab Architecture

```mermaid
flowchart TD
  WC["Verified working copy"] --> SYM["Confirm symbol match"]
  SYM --> ADDR["Run linux.ip.Addr"]
  SYM --> LINK["Run linux.ip.Link"]
  ADDR --> CSV1["Address export"]
  LINK --> CSV2["Link export"]
  CSV1 --> PARSE["Python parses interfaces and addresses"]
  CSV2 --> PARSE
  PARSE --> BASE["Compare with synthetic baseline"]
  BASE --> FIND["Finding with attribution limits"]
```

The diagram shows two plugins reading related kernel structures. Python combines their exports before comparison. The final finding states attribution limits. All exports remain in the analysis directory.

## Dataset Source

Use the disposable virtual machine created for this course. Its configuration contains only synthetic loopback and private addresses. If a course-supplied image is used instead, record the dataset name, source URL, and license wording from the exact dataset page. Do not assume redistribution rights.

## Dataset Licensing Information

Learner-created synthetic data has no third-party license conditions for this exercise. Do not place real addresses, hostnames, or credentials in the baseline file. For external images from NIST CFReDS, Digital Corpora, or the Volatility Foundation, verify item-level terms before use. This note asserts no license for any external dataset.

## Setup Instructions

1. Confirm the working copy hash against the acquisition record.
2. Create an `analysis` directory for this lab.
3. Confirm the Linux symbol table matches the image.
4. Confirm `vol -l` lists `linux.ip.Addr` and `linux.ip.Link`.
5. Read the synthetic network baseline and record its values.
6. Record date, time, and timezone.


## Safety Requirements

Use the isolated lab network and the supplied synthetic evidence. Do not connect the lab to a production network. Do not run commands on the host or on a device that contains private data. Keep the original evidence read-only and analyze only the verified working copy. Replace placeholder paths, hashes and versions with values observed in your lab. Acquire memory only from an authorized test VM. Record any visible impact on the guest.

## Evidence Preservation Instructions

1. Run plugins against the working copy only.
2. Write each export to a separate file in the analysis directory.
3. Capture standard error to a separate log.
4. Do not edit exports after creation.
5. Do not use discovered addresses to generate network traffic.
6. Keep the baseline file unchanged.

## Step-by-Step Procedure

1. Choose the plugin set by image family: Linux uses `linux.ip.Addr` and `linux.ip.Link`; macOS uses `mac.ifconfig`.
2. Note that this vault has no verified Windows network plugin name. Do not invent one.
3. Run each selected plugin with a structured renderer if available.
4. Save output and error logs separately.
5. Inspect the real column names in each export.
6. Parse interfaces and addresses with Python.
7. Compare recovered configuration with the synthetic baseline.
8. Explain each difference with at least one alternative.
9. Write a finding that states what the configuration supports and what it does not prove.

## Commands and Code

```bash
# Purpose: recover assigned interface addresses from a Linux working copy.
# Installation: Volatility 3 with matching Linux symbol table.
# Privileges: read-only on working copy.
vol -f /cases/LAB-MEM-2026-004/working/mem-0004.lime -r csv linux.ip.Addr \
  > /cases/LAB-MEM-2026-004/analysis/ip_addr.csv \
  2> /cases/LAB-MEM-2026-004/analysis/ip_addr.err
```

```bash
# Purpose: recover link-layer configuration from the same working copy.
vol -f /cases/LAB-MEM-2026-004/working/mem-0004.lime -r csv linux.ip.Link \
  > /cases/LAB-MEM-2026-004/analysis/ip_link.csv \
  2> /cases/LAB-MEM-2026-004/analysis/ip_link.err
```

For a macOS image, use `mac.ifconfig` and save to `ifconfig.csv`. Confirm the renderer flag in the installed build. Expected output is a CSV header and rows describing interfaces. An empty result may indicate a symbol mismatch, missing pages, or a genuinely minimal configuration. Do not conclude which without checking logs.

```python
import csv
from pathlib import Path

analysis = Path("/cases/LAB-MEM-2026-004/analysis")

def read_header(path):
    with path.open(newline="", encoding="utf-8") as handle:
        reader = csv.DictReader(handle)
        return reader.fieldnames or []

for name in ("ip_addr.csv", "ip_link.csv"):
    path = analysis / name
    if path.exists():
        print(name, read_header(path))
    else:
        print(name, "MISSING")
```

Validation status: NOT_TESTED. The objective is to discover real column names before interpretation. Dependencies are Python standard library. The script reads derived files only. Key function is `csv.DictReader`. Expected output is a header list per file. A missing file indicates a failed run. A limitation is that header names differ by build.

```python
import csv
from pathlib import Path

analysis = Path("/cases/LAB-MEM-2026-004/analysis")
address_path = analysis / "ip_addr.csv"
baseline_path = analysis / "network_baseline.txt"

with address_path.open(newline="", encoding="utf-8") as handle:
    reader = csv.DictReader(handle)
    header = reader.fieldnames or []
    rows = list(reader)

address_columns = [c for c in header if "addr" in c.lower() or "address" in c.lower()]
observed_values = set()
for row in rows:
    for column in address_columns:
        value = str(row.get(column, "")).strip()
        if value:
            observed_values.add(value)

baseline = {
    line.strip()
    for line in baseline_path.read_text(encoding="utf-8").splitlines()
    if line.strip()
}

print("observed address-like values:", sorted(observed_values))
print("in baseline and observed:", sorted(baseline & observed_values))
print("in baseline but not observed:", sorted(baseline - observed_values))
print("observed but not in baseline:", sorted(observed_values - baseline))
```

Validation status: NOT_TESTED. The objective is a baseline comparison. Dependencies are Python standard library. The script reads derived files and writes nothing. Key functions are set operations and `csv.DictReader`. Expected output is four lists. An error means a prerequisite file is missing. Limitations are significant: an address-like column may hold a mask, a family label, or a link address rather than an internet protocol address. Confirm column meaning before reporting.

## Expected Output

The learner should produce:

1. Address and link exports with saved error logs, or a macOS `ifconfig` export.
2. A header discovery report.
3. A baseline comparison listing matching, missing, and unexpected values.
4. A finding that states attribution limits and alternative explanations.

No configuration values are supplied by this note. Every value comes from the learner's run.

## Technical Explanation

### What interface configuration represents

An interface configuration structure records local settings: which interfaces exist, what addresses are assigned, and what link-layer properties are present. These settings are created during boot and changed by network management. They are stored in kernel memory and captured as part of a memory image. A plugin that reads them describes the machine's own configuration at capture time.

This is different from network traffic evidence. A packet capture shows communications. A flow record shows connections. Interface configuration shows only local state. It cannot show who used an address, which remote party was involved, or whether traffic occurred. The finding must stay within that boundary.

### Address families and link properties

An address export may contain values for several address families. A column that looks like an address may hold a network mask, a family label, or a link-layer identifier. The analyst must read the column names and the plugin documentation before comparing values. A set comparison that mixes families produces meaningless matches and mismatches.

Link configuration describes properties such as interface state and hardware address. Virtual interfaces often differ from physical ones. In a disposable virtual machine, the observed configuration reflects virtualization defaults and the lab setup script. Reporting those values is safe because the data is synthetic, but it is not representative of a real deployment.

### Verified coverage by family

The verified set for this vault contains `linux.ip.Addr` and `linux.ip.Link` for Linux, and `mac.ifconfig` for macOS. There is no verified Windows network plugin name. This gap is intentional and must be reported when a Windows image is analyzed. A learner who inspects `vol -l` may find other names, but using them requires verification against official documentation and a synthetic test. Until then, the correct statement is that the vault does not verify a Windows network plugin.

Coverage gaps are part of forensic reporting. An examiner who silently substitutes an unverified plugin makes the result hard to review. An examiner who states the gap gives the reviewer a clear boundary.

### Symbol dependence

Interface structures are kernel structures. Their layout depends on the exact build. A Linux banner must match an Intermediate Symbol Format file exactly. A macOS table must similarly match the image. If the symbol match fails, the plugin will not run or will produce unreliable values. The analyst checks match status before interpreting any address.

### Corroboration

A configuration observation can be compared with the lab baseline or with a packet capture if one exists. The baseline is independent of the memory image but was created by the same setup script, so it is not fully independent. A packet capture would be a stronger source because it is produced by a different mechanism. State the strength of each source in the finding.

Do not use recovered addresses to generate traffic or to probe systems. Analysis remains read-only. This rule protects both the evidence and any systems that might happen to use the same private addresses.

Network configuration plugins read kernel structures that hold interface settings. `linux.ip.Addr` reads assigned addresses, and `linux.ip.Link` reads link-layer configuration. `mac.ifconfig` serves the macOS family. The plugins observe local state at capture time. They do not reconstruct sessions, resolve hostnames, or identify remote parties.

The vault has no verified Windows network plugin name. This is a deliberate limitation of the verified set. A learner who needs Windows network analysis must inspect the installed plugin list and verify any candidate name from official documentation before use. Reporting an unverified name as verified would violate the evidence-integrity rule.

A comparison with a baseline uses two independent sources: the captured kernel view and the lab setup record. Agreement supports a statement about configuration. Disagreement may reflect dynamic address assignment, interface changes before capture, missing pages, or symbol problems. None of these imply malicious activity by themselves.

### Comparing with the synthetic baseline

The baseline file was created by the lab setup script. It records the intended loopback and private addresses. It is useful because it is not derived from the memory image. It is not fully independent, because the same script created both the configuration and the baseline. State this relationship in the finding.

When an address matches the baseline, report agreement without claiming that the address was used for communication. When an address is missing, check the export column meanings first. A column may hold a mask or a family label rather than an address. Only after confirming the column should the difference be interpreted.

### Local configuration versus network activity

This lab recovers configuration, not traffic. A configuration table can show that an interface had an address at capture time. It cannot show that a packet was sent or received. It cannot identify a remote party. If a packet capture is available in a later exercise, it becomes a separate source with its own acquisition record and hash. Keep the two analyses distinct and join them only through documented identifiers.

### Evidence-handling notes

Do not use recovered addresses to generate traffic, resolve names, or probe systems. Private address ranges are reused in many laboratories, so an address may correspond to an unrelated device elsewhere. Analysis remains read-only. Keep all exports and logs in the analysis directory, and never write them into the evidence directory. Record who accessed any file that contains configuration details.

## Evidence Interpretation

Observation: the plugins returned rows describing interfaces and addresses. Interpretation: the captured kernel view recorded that local configuration. Assumption: the baseline file accurately describes the intended configuration. That assumption is reviewable because the baseline was created by the lab script. Attribution is not supported: an address in local configuration does not prove that a person controlled it or communicated with it.

Avoid claiming that a private address identifies a specific device. Private addresses are reused across many networks. Dynamic assignment and network address translation further weaken attribution.

## Alternative Explanations

- Address missing from memory: interface created after capture, page not captured, or plugin limitation.
- Unexpected address: lab helper service, dynamic assignment, or a stale structure.
- Different link information: virtual interface behavior or a symbol mismatch.
- Empty output: missing symbols, unsupported kernel configuration, or genuinely minimal setup.
- Address-like value that is not an address: mask, family label, or link-layer identifier.

### Reporting boundary

The final finding must not describe remote parties, traffic volumes, or attribution. It reports local configuration observed in memory. If the exercise later adds a packet capture, that becomes a separate evidence item with its own identifier, hash, and analysis record. Joining the two is a new analytical step that must be documented. Keeping the boundary clear prevents a configuration table from being read as a communication record.

### Handling sensitive configuration

Even synthetic configuration details should be handled carefully. Do not publish addresses from a real environment in a training report. Keep the baseline file with the lab records and record who created it. If the image is shared, confirm that no real hostnames or credentials remain. These habits carry over to real cases where network configuration can reveal internal infrastructure.

### Submission check

Confirm that each plugin export has its error log, that the header discovery report is present, and that the baseline comparison names the columns it compared. Confirm that the finding does not attribute the configuration to a person. Keep all products in the analysis directory with the tool version record.

## Validation Procedure

1. Confirm the working copy hash matches the acquisition record.
2. Confirm each export has a header and at least one row, or document why not.
3. Confirm error logs were reviewed.
4. Confirm column meanings before comparing values.
5. Confirm the baseline contains only synthetic data.
6. Confirm the finding states attribution limits.
7. Have a second learner repeat the comparison and check the lists.


## Verification

Verify the evidence identifier, source hash, acquisition method and tool version before analysis. Recalculate the working-copy hash and compare it with the recorded value. Confirm that output artifacts were written to the working directory and not to the evidence image. Record each command and its observed output. A successful lab produces the expected output and a consistent evidence trail.

## Limitations

- Local configuration does not show traffic or remote peers.
- No verified Windows network plugin name exists in this vault.
- Symbol mismatches can produce wrong values.
- Virtual interfaces may behave differently from physical ones.
- Private addresses do not support attribution.
- The lab uses synthetic data and a single point in time.


## Troubleshooting

If no symbols load, record the image build and create or obtain matching symbols. A missing process may have exited before capture. Plugin names change between Volatility versions; confirm them against installed help output.

## Cleanup Instructions

1. Keep exports, logs, comparison output, and the finding.
2. Do not modify the working copy or original image.
3. Remove temporary scripts outside the analysis directory.
4. Do not generate network traffic from recovered addresses.
5. Delete the disposable virtual machine when finished.

## Review Questions

1. Which verified plugins recover Linux interface addresses and links?
2. Which verified plugin serves macOS interface configuration?
3. Why does this vault have no verified Windows network plugin name?
4. What does a local interface address support as evidence?
5. Why does a private address not support attribution?
6. Name three explanations for an address missing from plugin output.

## References

- [Volatility 3 Documentation](https://volatility3.readthedocs.io/en/latest/) — Volatility Foundation. Accessed 2026-11-27.
- [Linux Getting Started Tutorial](https://volatility3.readthedocs.io/en/latest/getting-started-linux-tutorial.html) — Volatility Foundation. Accessed 2026-11-27.
- [macOS Getting Started Tutorial](https://volatility3.readthedocs.io/en/latest/getting-started-mac-tutorial.html) — Volatility Foundation. Accessed 2026-11-27.
- [Volatility 3 Basics](https://volatility3.readthedocs.io/en/latest/basics.html) — Volatility Foundation. Accessed 2026-11-27.
- [Volatility Plugin Selection](https://volatility3.readthedocs.io/en/latest/volatility3.plugins.html) — Volatility Foundation. Accessed 2026-11-27.
- [NIST SP 800-86](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [Python 3 Documentation](https://docs.python.org/3/) — Python Software Foundation. Accessed 2026-11-27.
