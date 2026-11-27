---
title: Process Tree Lab
aliases:
  - Volatility Process Tree Lab
tags:
  - digital-forensics
  - memory-forensics
  - lab
  - processes
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Memory Forensics
difficulty: intermediate
---

# Process Tree Lab

> [!info]+ Key idea
>
> Use `windows.pstree`, `linux.pstree`, or `mac.pstree` to observe recorded parent-child relationships. A tree is a kernel view at capture time, so compare it with process enumeration and treat unusual ancestry as a lead rather than a verdict.

## Lab Title

Reconstructing and Validating a Process Tree from Memory.


## Objective

The objective of this lab is to practice process tree on a prepared evidence set. The learner applies the documented procedure, records each step, and explains what the result supports. Completion requires the expected evidence artifacts and a written statement of limitations.

## Difficulty

Intermediate. The learner should complete the Process Enumeration Lab first.

## Estimated Completion Time

Three to four hours.

## Learning Objectives

After completing this lab, the learner can:

1. Select the correct tree plugin for an image family.
2. Preserve tree output, including indentation information.
3. Parse tree output with Python and render a readable hierarchy.
4. Detect orphaned children and inconsistent parent references.
5. Compare tree output with process enumeration output.
6. Explain what parent relationships do and do not prove.
7. List normal explanations for unusual ancestry.


## Prerequisites

Basic operating-system memory concepts. Read `[[RAM-Architecture]]` and `[[Virtual-Memory]]` before starting.

## Background Scenario

The disposable virtual machine used in the Process Enumeration Lab ran a small chain of synthetic processes: a launcher started a helper, which started a short-lived worker. The supervisor wants a report describing the parent-child relationships recorded in memory. You must run a tree plugin, reconstruct the hierarchy from structured output, and explain any difference from the expected chain. All data is synthetic.

## Evidence Description

The evidence is a verified working copy of the same memory image used in the process enumeration exercise. The tree plugin reads parent pointers stored in kernel process structures. The output is a hierarchy with an indentation level and parent identifiers. The expected chain is recorded in a synthetic scenario note created by the lab setup script.

The tree output is derived evidence. It records relationships that existed at capture time; it does not record the full history of process creation.

## Evidence Identifiers

| Identifier | Meaning | Example value |
|---|---|---|
| Case identifier | Unique case reference | `LAB-MEM-2026-003` |
| Evidence identifier | Unique item reference | `MEM-0003` |
| Image family | Namespace selector | `linux` |
| Tree output | Plugin export | `pstree.csv` |
| List output | From previous lab | `pslist.csv` |
| Timezone | Timezone for recorded times | `UTC` |

Use your own case values. The examples are templates only.

## Authorization and Scope

> [!warning]+ Authorized environment only
>
> Run tree plugins only on authorized working copies. Do not infer intent from ancestry alone. A service manager or container runtime can create unusual parent relationships in normal operation.

Scope boundaries:

- In scope: one working copy, one tree plugin, derived tree output, and the synthetic scenario note.
- Out of scope: the original image, other images, and any real system.
- Stop condition: if the tree plugin fails while the list plugin succeeded, preserve both logs and investigate symbol or structure issues before drawing conclusions.

## Required Software

- Volatility 3 in an activated environment.
- A working copy and matching symbol table.
- The list output from the Process Enumeration Lab.
- Python 3 for tree parsing.
- A text editor for the finding.

## Tool Versions

| Tool | Version field | Where recorded |
|---|---|---|
| Volatility 3 | `<from vol --version>` | Finding header |
| Tree plugin | `<from installed build>` | Finding header |
| Symbol source | `<file or package>` | Finding header |
| Python | `<from python --version>` | Script manifest |

Record only observed values.

## Lab Architecture

```mermaid
flowchart TD
  WC["Verified working copy"] --> LIST["List plugin result"]
  WC --> TREE["Tree plugin result"]
  LIST --> IDs["Set of known process identifiers"]
  TREE --> PARSE["Python parses indentation and parent links"]
  PARSE --> ORPHANS["Detect orphaned children"]
  IDs --> CHECK["Compare tree rows with list rows"]
  ORPHANS --> CHECK
  CHECK --> FIND["Finding with alternatives"]
```

The diagram shows that the tree is validated against the list. Python parses hierarchy and detects orphans. The final finding treats disagreement as a lead. Both plugin outputs are derived evidence in the analysis directory.

## Dataset Source

Use the working copy created for the process exercises. The machine was disposable and contained only synthetic processes. If a course-supplied image is used, record the exact dataset name, source URL, and license wording from the dataset page. Do not assume redistribution rights.

## Dataset Licensing Information

Learner-created synthetic data has no third-party license conditions for this exercise. Remove any generated credentials before sharing. External datasets from NIST CFReDS, Digital Corpora, or the Volatility Foundation must be checked item by item. This note asserts no license for any external dataset.

## Setup Instructions

1. Confirm the working copy hash against the acquisition record.
2. Create an `analysis` directory for this lab and copy in the list output from the previous lab as a reference.
3. Confirm the symbol table matches the image family.
4. Confirm `vol -l` shows the tree plugin name.
5. Read the synthetic scenario note and record the expected chain without treating it as proof.
6. Record date, time, and timezone.


## Safety Requirements

Use the isolated lab network and the supplied synthetic evidence. Do not connect the lab to a production network. Do not run commands on the host or on a device that contains private data. Keep the original evidence read-only and analyze only the verified working copy. Replace placeholder paths, hashes and versions with values observed in your lab. Acquire memory only from an authorized test VM. Record any visible impact on the guest.

## Evidence Preservation Instructions

1. Run the tree plugin against the working copy only.
2. Write output and error logs to the analysis directory.
3. Preserve indentation or hierarchy information in the export.
4. Do not sort or rewrite the original export.
5. Keep the list output unchanged.
6. If a renderer drops indentation, note that limitation and reconstruct from parent identifiers.

## Step-by-Step Procedure

1. Choose the tree plugin for the image family: `windows.pstree`, `linux.pstree`, or `mac.pstree`.
2. Run the plugin with a structured renderer if available.
3. Save output and standard error separately.
4. Inspect the header and confirm whether an indentation column exists.
5. Parse the export into parent-child relationships.
6. Detect children whose parent identifier is not present in the tree.
7. Compare the set of identifiers with the list output.
8. Render the reconstructed tree as text for review.
9. Write a finding with observation, interpretation, and alternatives.

## Commands and Code

```bash
# Purpose: enumerate the process tree from a Linux working copy.
# Installation: Volatility 3 with matching Linux symbol table.
# Privileges: read-only on working copy.
vol -f /cases/LAB-MEM-2026-003/working/mem-0003.lime -r csv linux.pstree \
  > /cases/LAB-MEM-2026-003/analysis/pstree.csv \
  2> /cases/LAB-MEM-2026-003/analysis/pstree.err
```

For Windows use `windows.pstree`. For macOS use `mac.pstree`. Confirm the renderer flag in the installed build. Expected output is a CSV file with a header row and hierarchy information. If the export omits indentation, use the parent identifier column to rebuild relationships.

```python
import csv
from pathlib import Path

analysis = Path("/cases/LAB-MEM-2026-003/analysis")
source = analysis / "pstree.csv"

with source.open(newline="", encoding="utf-8") as handle:
    reader = csv.DictReader(handle)
    header = reader.fieldnames or []
    rows = list(reader)

print("columns:", header)
print("rows:", len(rows))

pid_candidates = [c for c in header if "pid" in c.lower() or "id" in c.lower()]
parent_candidates = [c for c in header if "parent" in c.lower() or "ppid" in c.lower()]
print("identifier columns:", pid_candidates)
print("parent columns:", parent_candidates)
```

Validation status: NOT_TESTED. The objective is to discover the actual column names before parsing. Dependencies are Python standard library. The script reads derived output only. Key functions are `csv.DictReader` and list filtering. Expected output is a column list and candidate name lists. An error means the export is missing. A limitation is that name-based guessing can be wrong; inspect values before trusting a column.

```python
import csv
from collections import defaultdict
from pathlib import Path

analysis = Path("/cases/LAB-MEM-2026-003/analysis")
source = analysis / "pstree.csv"

with source.open(newline="", encoding="utf-8") as handle:
    rows = list(csv.DictReader(handle))

header = list(rows[0].keys()) if rows else []
pid_col = next((c for c in header if c.lower() in ("pid", "id")), header[0] if header else "")
parent_col = next((c for c in header if "parent" in c.lower() or "ppid" in c.lower()), header[1] if len(header) > 1 else "")

children = defaultdict(list)
all_ids = set()
for row in rows:
    pid = str(row.get(pid_col, "")).strip()
    parent = str(row.get(parent_col, "")).strip()
    if pid:
        all_ids.add(pid)
        children[parent].append(pid)

orphans = {parent: kids for parent, kids in children.items() if parent and parent not in all_ids}

def render(parent, depth=0):
    for child in sorted(children.get(parent, [])):
        print("  " * depth + "- " + child)
        render(child, depth + 1)

print("root branches:")
render("")
print("orphaned parent references:", orphans)
```

Validation status: NOT_TESTED. The objective is a reconstructed hierarchy and an orphan list. Dependencies are Python standard library. The script reads derived output and writes nothing. Key functions are `defaultdict`, recursion, and set membership. Expected output is an indented tree and a dictionary of orphan references. An error means column guesses were wrong. A limitation is that an orphan can be normal: a parent may have exited before capture. Do not report an orphan as concealment without corroboration.

```python
import csv
from pathlib import Path

analysis = Path("/cases/LAB-MEM-2026-003/analysis")
list_path = analysis / "pslist.csv"
tree_path = analysis / "pstree.csv"

def identifiers(path):
    result = set()
    with path.open(newline="", encoding="utf-8") as handle:
        reader = csv.DictReader(handle)
        header = reader.fieldnames or []
        col = next((c for c in header if c.lower() in ("pid", "id")), header[0] if header else "")
        for row in reader:
            value = str(row.get(col, "")).strip()
            if value:
                result.add(value)
    return result

list_ids = identifiers(list_path)
tree_ids = identifiers(tree_path)
print("only in list:", sorted(list_ids - tree_ids))
print("only in tree:", sorted(tree_ids - list_ids))
```

Validation status: NOT_TESTED. The objective is a consistency check between two plugins. Dependencies are Python standard library. Expected output is two lists. A limitation is that different plugins may use different identifier columns or include system processes differently. Treat differences as leads.

## Expected Output

The learner should produce:

1. A tree plugin export and error log.
2. A column discovery report.
3. A rendered hierarchy and an orphan list.
4. A list-versus-tree comparison.
5. A finding with observation, interpretation, and alternatives.

All values must come from the learner's run. No tree values are supplied by this note.

## Technical Explanation

### What a parent pointer records

A parent pointer is a field in a process structure that refers to another process structure. The operating system sets it when a process is created. When a parent exits, the kernel may reparent its children to another process. The value therefore records a relationship at a moment, not a permanent family history. A tree plugin reads these pointers and reconstructs the hierarchy from them.

The TreeGrid returned by a tree plugin includes an indentation level. The command-line renderer shows this as a visual tree. A structured export may include the level as a column, or a parent identifier, or both. Before parsing, the analyst must check which information survived the export. Reconstructing a tree from parent identifiers is straightforward, but it should be documented because it is an analytical step.

### Orphans and what they mean

An orphan is a child whose parent identifier is not present in the same export. Common causes are entirely normal. The parent may have exited before capture and its structure may no longer be listed. The capture may be incomplete. The child may have been reparented to a process that is outside the export scope. A root process often has a parent identifier that points to a structure not included in the tree.

An attacker can also remove a parent from an enumeration list. That possibility is real but it is one explanation among several. The analyst lists the normal explanations first, then states what additional evidence would be needed to support concealment. A single orphan never proves tampering.

### Why cross-checking matters

A list plugin and a tree plugin read the same family of structures but emphasize different fields. Agreement suggests that the captured view is internally consistent. Disagreement suggests a gap or an inconsistency worth documenting. A reviewer can judge the result only if both exports and both command lines are preserved.

The process identifier is the join key. Both exports must use the same representation and identifier semantics. Normalizing hexadecimal and decimal forms before joining avoids false mismatches. Record the normalization rule.

### From tree to finding

A tree finding should describe the reconstructed hierarchy, name the source, and state the capture-time limitation. It should not assert that one person launched another process. It should list alternatives for unusual ancestry and for any orphan. It should also state that a relationship is recorded state, not proof of causality. This discipline keeps a visually convincing tree from becoming an overclaim.

### Visual versus analytical output

A rendered tree is persuasive because it looks ordered. An analyst may feel that the picture explains itself. It does not. The picture is a presentation of typed rows produced by a plugin under a specific symbol table. The finding must still name the plugin, the build, the symbol source, and the limitations. Keep the rendered text as a review aid, not as the evidence itself.

A tree plugin reads parent pointers in kernel process structures. It does not scan memory for every process that ever existed. The indentation level in TreeGrid output represents depth, while the parent identifier represents the recorded relationship. A CSV renderer may preserve both or only one. The analyst must check the export before parsing.

A parent reference can point to an identifier not present in the tree. This happens when a parent exited before capture, when a structure was unlinked, or when the capture missed a page. It also happens in normal workloads where a supervisor process exits and children are reparented. An orphan is therefore a lead.

Comparing list and tree output uses two plugins that read related but distinct fields. Agreement increases confidence in the captured view. Disagreement may indicate incomplete capture, symbol problems, or deliberate alteration. State all possibilities.

### Interpreting hierarchy carefully

A rendered tree is a presentation of rows. Do not treat its visual order as a timeline. The indentation shows recorded depth, not the order in which processes were created. A child listed above a parent in a sorted export may still have been created after it. Only recorded relationships and timestamps support ordering statements, and timestamps carry clock caveats.

When the comparison between list and tree shows an identifier in one export but not the other, record the exact difference before explaining it. Different plugins can include different system processes, and a renderer may drop a column. Check the headers of both exports first. Only after confirming comparable columns should the difference be interpreted.

### Preparing the review package

The review package contains the tree export, the error log, the list export, the parser scripts, the rendered hierarchy, the orphan list, and the finding. Keep these together in the analysis directory. A reviewer who receives only the rendered tree cannot verify how it was produced. A reviewer who receives the full package can rerun the parser and test each explanation.

## Evidence Interpretation

Observation: the tree plugin returned rows with specific identifiers, parent references, and names. Interpretation: the captured kernel view recorded those relationships. Assumption: the synthetic scenario note lists every expected process. That assumption is weak because system services also appear. Report the observed chain, then discuss differences with alternatives.

Do not write that one process "launched" another as a fact about a person. The tree records a relationship, not human intent.

## Alternative Explanations

- Orphaned child: parent exited, parent unlinked, page missing, or normal reparenting.
- Identifier present in tree but not list: different enumeration sources or a list-plugin omission.
- Identifier present in list but not tree: missing parent pointer or a tree plugin limitation.
- Unexpected ancestry: service manager, container runtime, or lab helper process.
- Missing row: incomplete capture or symbol mismatch.

### Final review reminder

Check that the rendered tree came from the saved export and not from a hand-drawn diagram. Confirm that the orphan list was produced by the script and that each entry has an explanation or is marked unresolved. Confirm that the comparison between list and tree used the same identifier column semantics in both files. A tree that looks convincing but cannot be regenerated from the export is not a reviewable product.

### Submission check

Confirm that the export, error log, rendered hierarchy, orphan list, list comparison, and finding are all present. Keep the products together so that a reviewer can regenerate the tree from the export. A hand-drawn diagram without its source export is not acceptable evidence.

## Validation Procedure

1. Confirm the working copy hash matches the acquisition record.
2. Confirm the tree export has a header and hierarchy information.
3. Confirm the parser used real column names.
4. Confirm the rendered tree has at least one root branch.
5. Confirm orphan references were reviewed and explained or listed as unresolved.
6. Confirm list and tree comparisons used the same identifier semantics.
7. Have a second learner rerun the parser and compare outputs.


## Verification

Verify the evidence identifier, source hash, acquisition method and tool version before analysis. Recalculate the working-copy hash and compare it with the recorded value. Confirm that output artifacts were written to the working directory and not to the evidence image. Record each command and its observed output. A successful lab produces the expected output and a consistent evidence trail.

## Limitations

- Tree plugins depend on parent pointers in one structure set.
- Reparenting is normal after a parent exits.
- A renderer may drop indentation.
- Symbol errors can corrupt parent references.
- The synthetic chain is simple and does not model complex service behavior.
- The tree records capture-time state, not full history.


## Troubleshooting

If no symbols load, record the image build and create or obtain matching symbols. A missing process may have exited before capture. Plugin names change between Volatility versions; confirm them against installed help output.

## Cleanup Instructions

1. Keep exports, logs, parser outputs, and the finding.
2. Do not modify the working copy or the original image.
3. Remove temporary scripts outside the analysis directory.
4. Keep the synthetic scenario note with the lab documentation.
5. Delete the disposable virtual machine when the exercise is complete.

## Review Questions

1. Which tree plugin matches each operating system family?
2. What information does indentation provide?
3. Why is an orphaned child not proof of concealment?
4. Why compare tree output with list output?
5. What does a parent relationship prove, and what does it not prove?
6. Name three normal causes of unusual ancestry.

## References

- [Volatility 3 Documentation](https://volatility3.readthedocs.io/en/latest/) — Volatility Foundation. Accessed 2026-11-27.
- [Windows Getting Started Tutorial](https://volatility3.readthedocs.io/en/latest/getting-started-windows-tutorial.html) — Volatility Foundation. Accessed 2026-11-27.
- [Linux Getting Started Tutorial](https://volatility3.readthedocs.io/en/latest/getting-started-linux-tutorial.html) — Volatility Foundation. Accessed 2026-11-27.
- [macOS Getting Started Tutorial](https://volatility3.readthedocs.io/en/latest/getting-started-mac-tutorial.html) — Volatility Foundation. Accessed 2026-11-27.
- [Volatility 3 Basics](https://volatility3.readthedocs.io/en/latest/basics.html) — Volatility Foundation. Accessed 2026-11-27.
- [NIST SP 800-86](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [Python 3 Documentation](https://docs.python.org/3/) — Python Software Foundation. Accessed 2026-11-27.
