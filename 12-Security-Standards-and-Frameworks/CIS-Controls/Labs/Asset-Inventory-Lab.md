---
title: Asset Inventory Lab
module: Security Standards and Frameworks
category: CIS Controls
difficulty: Intermediate
tags:
  - lab
  - asset-inventory
  - nmap
  - osquery
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.cisecurity.org/controls/cis-controls-list
  - https://www.cisecurity.org/controls/v8-1
---

# Asset Inventory Lab

> [!info]+ Key idea
>
> This lab builds a small authoritative asset register from two synthetic discovery sources. It teaches why inventory comes first in the CIS Controls.

## Lab Title

Asset Inventory Lab: discover, normalize, deduplicate, and report.

## Objective

By the end of this lab the learner can:

1. Collect local asset facts from a lab host.
2. Read a synthetic network discovery file.
3. Normalize and merge records into one register.
4. Identify assets seen by only one source.
5. Produce a coverage report.

## Difficulty

Intermediate. The learner needs basic Python and Linux command skills.

## Estimated Duration

90 minutes.

## Required Knowledge

- The purpose of Control 1 from [[09-Control-01-Asset-Inventory]].
- The idea of asset classes from [[06-Safeguards-and-Asset-Types]].
- Basic CSV or JSON handling.

## Prerequisites

- A Linux lab host with Python 3.8 or newer.
- An isolated lab network you are authorized to inspect.
- Synthetic discovery data supplied in this lab.
- No production systems in scope.

> [!warning]+ Authorized scanning only
>
> Do not scan networks you do not own. Use the synthetic files in this lab. If you run a live discovery tool, point it only at the isolated lab segment.

## Environment Setup

1. Create the lab folder.

```bash
mkdir -p "$HOME/asset-lab"
cd "$HOME/asset-lab"
```

2. Create two synthetic source files.

```bash
cat > endpoint-source.csv <<'EOF'
host_id,hostname,os,owner,last_seen
E-01,lab-web-01,Linux,lab-team,2026-11-27T09:00:00Z
E-02,lab-ws-02,Windows,lab-team,2026-11-27T09:05:00Z
E-03,lab-db-01,Linux,lab-team,2026-11-27T09:10:00Z
EOF

cat > network-source.csv <<'EOF'
observed_id,address,hostname,device_type,last_seen
N-01,192.0.2.10,lab-web-01,server,2026-11-27T09:01:00Z
N-02,192.0.2.11,lab-ws-02,workstation,2026-11-27T09:06:00Z
N-03,192.0.2.99,unknown-device,unknown,2026-11-27T09:12:00Z
EOF
```

The addresses use a documentation range. No real host is involved.

## Tools

| Tool | Purpose | Installation |
|---|---|---|
| Python 3 | Merge and report | Preinstalled on most labs |
| `hostname` | Local host fact | Coreutils |
| `nmap` | Optional live discovery | Package manager |
| Text editor | Edit synthetic data | Any |

## Dataset or Sample Configuration

The two source files above form the dataset. They deliberately disagree.

- `lab-web-01` and `lab-ws-02` appear in both sources.
- `lab-db-01` appears only in the endpoint source.
- `unknown-device` appears only in the network source.

The merge must expose all four cases.

```mermaid
flowchart TD
  A["Endpoint source"] --> C["Normalize by hostname"]
  B["Network source"] --> C
  C --> D["Authoritative register"]
  D --> E["Single-source flag"]
  D --> F["Coverage report"]
```

The diagram shows the flow. Single-source assets are not discarded. They are flagged for investigation.

## Step-by-Step Procedure

1. Read both source files.
2. Predict which records will merge.
3. Run the merge script.
4. Inspect the register.
5. Explain the single-source entries.
6. Add an owner and classification to each record.
7. Produce a coverage report.
8. Write a short remediation plan for the unknown device.
9. Store the report with a timestamp.
10. Remove the lab files at the end.

## Commands and Code

```python
#!/usr/bin/env python3
"""Merge two synthetic discovery sources into an asset register."""
import csv
from datetime import datetime, timezone
from pathlib import Path

def read_csv(path, key):
    rows = {}
    with Path(path).open("r", encoding="utf-8") as handle:
        for record in csv.DictReader(handle):
            rows[record[key].strip().lower()] = record
    return rows

def merge(endpoint_path, network_path):
    endpoints = read_csv(endpoint_path, "hostname")
    network = read_csv(network_path, "hostname")
    names = sorted(set(endpoints) | set(network))
    register = []
    for name in names:
        ep = endpoints.get(name)
        net = network.get(name)
        sources = []
        if ep:
            sources.append("endpoint")
        if net:
            sources.append("network")
        register.append({
            "hostname": name,
            "os": ep["os"] if ep else "unknown",
            "owner": ep["owner"] if ep else "unassigned",
            "address": net["address"] if net else "unobserved",
            "device_type": net["device_type"] if net else "unknown",
            "sources": "+".join(sources),
            "needs_review": "yes" if len(sources) < 2 else "no",
        })
    return register

if __name__ == "__main__":
    records = merge("endpoint-source.csv", "network-source.csv")
    fields = ["hostname", "os", "owner", "address", "device_type", "sources", "needs_review"]
    with open("asset-register.csv", "w", newline="", encoding="utf-8") as handle:
        writer = csv.DictWriter(handle, fieldnames=fields)
        writer.writeheader()
        writer.writerows(records)
    stamp = datetime.now(timezone.utc).isoformat()
    print(f"register rows: {len(records)} generated {stamp}")
    for record in records:
        print(f"{record['hostname']:>16} {record['sources']:>15} review={record['needs_review']}")
```

Purpose. The script merges two synthetic discovery sources using hostname as the join key. Prerequisites. Python 3.8 or newer. Dependencies. Standard library only. Installation. None. Explanation. `read_csv` loads each file into a dictionary keyed by lowercase hostname. `merge` builds the union of names. Each record keeps values from whichever source has them. A `needs_review` flag marks single-source assets. Execution. Run `python3 merge_assets.py`. Expected output. `register rows: 4` and four lines with source counts. Error handling. A missing file raises an error. Security considerations. The data is synthetic. Real inventories are sensitive. Limitations. Hostname is a weak join key. Real programs use stable identifiers such as a machine ID. Validation. Add a fifth row to a source file and confirm the register grows. Code status: NOT_TESTED.

Optional live discovery in the lab only.

```bash
#!/usr/bin/env bash
# Optional lab-only discovery on an authorized segment.
set -euo pipefail
SUBNET="192.0.2.0/24"
nmap -sn -n "$SUBNET" 2>/dev/null | awk '/Nmap scan report for/ {print $NF}'
```

## Expected Results

The register should contain four rows.

| Hostname | Sources | Review |
|---|---|---|
| lab-db-01 | endpoint | yes |
| lab-web-01 | endpoint+network | no |
| lab-ws-02 | endpoint+network | no |
| unknown-device | network | yes |

The two single-source rows are the interesting outputs. One may be an agent gap. The other may be an unauthorized device.

## Technical Explanation

The lab shows why a single discovery source is insufficient. Endpoint agents see software and ownership. Network discovery sees addresses and devices that have no agent. Neither source alone gives a complete picture.

Normalization is the hard part. Real environments report the same machine with different hostnames, multiple addresses, and changing owners. A canonical identifier solves this. The lab uses hostname for simplicity.

The review flag is an important design choice. The script does not delete single-source records. It marks them for investigation. An inventory that silently drops uncertain records gives false assurance.

This lab supports Control 1. It also feeds Control 2, Control 7, Control 8, and Control 13 because those Controls need an asset list.

## Verification

1. Confirm `asset-register.csv` has four data rows.
2. Confirm `lab-web-01` and `lab-ws-02` show both sources.
3. Confirm `lab-db-01` and `unknown-device` show `needs_review=yes`.
4. Add a synthetic fifth row to one source and confirm the register grows.
5. Confirm the printed timestamp uses UTC.

## Troubleshooting

- If Python reports a key error, check CSV headers for exact spelling.
- If hostnames differ in case, the lowercase normalization should handle it.
- If the register has duplicate rows, check for trailing spaces in the source files.
- If nmap is missing, skip the optional step. The lab works with synthetic files only.
- If a live scan returns no hosts, confirm the lab subnet is correct.

## Security Considerations

- Use only synthetic data or an authorized lab network.
- The register describes an attack surface. Store it access-controlled.
- Do not attach real credentials to discovery scripts.
- Do not publish the register outside the lab.

## Cleanup

1. Delete the lab folder.

```bash
rm -rf "$HOME/asset-lab"
```

2. Stop any discovery tool started for the lab.
3. Restore the VM snapshot if a live scan changed state.
4. Confirm no synthetic files remain in shared folders.

## Review Questions

1. Why combine endpoint and network sources?
2. Why is hostname a weak join key?
3. What does the `needs_review` flag prevent?
4. How does this register support Control 7?
5. What fields would you add for cloud assets?
6. Why is inventory considered the first Control?

### Extended practice

### Adding a third discovery source

Create a synthetic cloud source file.

```bash
cat > cloud-source.csv <<'EOF'
instance_id,hostname,region,owner,last_seen
C-01,lab-web-01,lab-region-1,lab-team,2026-11-27T09:02:00Z
C-02,lab-api-01,lab-region-1,lab-team,2026-11-27T09:15:00Z
EOF
```

Modify the merge script to accept a third file. Predict the new register rows before running it. Explain which records now have two sources and which remain single-source.

### Adding an owner check

```python
#!/usr/bin/env python3
"""Flag synthetic register rows with no assigned owner."""
import csv
with open("asset-register.csv", newline="", encoding="utf-8") as handle:
    for row in csv.DictReader(handle):
        if row["owner"] in ("unassigned", "", "unknown"):
            print("missing owner:", row["hostname"])
```

Explain why ownership matters during incident response. Explain why an automated check helps but cannot assign a real owner.

### Discussion prompts

1. What happens if a hostname changes?
2. Why should single-source records be kept?
3. Which source would you trust for cloud assets?
4. How often should the register be refreshed?
5. What field would help during a ransomware incident?

### Connection to the module

This lab demonstrates Control 1. The register produced here becomes the scope input for software inventory, vulnerability management, log collection, and network monitoring. A team that skips this step repeats discovery work in every later Control.

## References

- [The 18 CIS Critical Security Controls](https://www.cisecurity.org/controls/cis-controls-list) — Center for Internet Security. Accessed 2026-11-27.
- [CIS Controls Version 8.1](https://www.cisecurity.org/controls/v8-1) — Center for Internet Security. Accessed 2026-11-27.
- [Nmap Reference Guide](https://nmap.org/book/man.html) — Nmap Project. Accessed 2026-11-27.
- [Python csv documentation](https://docs.python.org/3/library/csv.html) — Python Software Foundation. Accessed 2026-11-27.
- [osquery documentation](https://osquery.readthedocs.io/) — osquery. Accessed 2026-11-27.
