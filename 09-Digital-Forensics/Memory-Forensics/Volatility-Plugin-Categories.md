---
title: Volatility Plugin Categories
aliases:
  - Volatility Plugin Groups
  - Volatility Capability Map
tags:
  - digital-forensics
  - memory-forensics
  - volatility
  - plugins
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Memory Forensics
difficulty: intermediate
---

# Volatility Plugin Categories

> [!info]+ Key idea
>
> Grouping plugins by the question they answer is safer than memorizing names. The verified set covers processes, relationships, credentials, shell history, network configuration, and suspicious regions. Any category gap means unverified in this vault, not impossible in the installed build.

## Introduction

Plugin lists are long and names are version-specific. A category view helps an investigator think about coverage rather than commands. This note arranges the twelve verified Volatility 3 plugin names into categories, explains what each category observes, and shows how to use categories to plan an examination. See [[Volatility-Plugin-Selection]] for the question-driven approach and [[Volatility-Output-Interpretation]] for result handling.

> [!warning]+ Categories are analytical, not official namespaces
>
> The groups below are a learning aid created for this vault. They are not a classification published by the framework. Namespace prefixes such as `windows.` are the official grouping.

## Depth 1 — Fundamentals

### Why group plugins

Grouping by question provides three benefits.

1. It exposes coverage gaps before an examination begins.
2. It reduces the risk of choosing a plugin by name familiarity.
3. It makes the report structure predictable, because each category answers a different question.

The categories used here are process enumeration, process relationships, credential material, command history, network configuration, and suspicious memory regions. They map directly to the verified names.

### The category map

| Category | Windows | Linux | macOS |
|---|---|---|---|
| Process enumeration | `windows.pslist` | `linux.pslist` | `mac.pslist` |
| Process relationships | `windows.pstree` | `linux.pstree` | `mac.pstree` |
| Credential material | `windows.hashdump` | none verified | none verified |
| Command history | none verified | `linux.bash` | none verified |
| Network configuration | none verified | `linux.ip.Addr`, `linux.ip.Link` | `mac.ifconfig` |
| Suspicious regions | none verified | `linux.malfind` | none verified |

A blank entry means this vault has no verified plugin name for that combination. It does not prove that the installed build lacks a capability. Always check `vol -l` and document any additional plugin name together with its source.

### One category, several names

The same analytical question often has one verified name per operating system family. For example, process enumeration is `windows.pslist` on Windows, `linux.pslist` on Linux, and `mac.pslist` on macOS. The suffix is consistent, but the prefix is mandatory. A bare `pslist` is a Volatility 2 style name and is not a verified Volatility 3 command.

### Coverage thinking

Before starting an examination, write down which categories are relevant to the question. A question about command execution needs process enumeration, relationships, and command history. A question about external communication needs process enumeration and network configuration. A question about possible code injection needs process enumeration, relationships, and suspicious regions. This plan becomes the plugin run list.

```mermaid
flowchart TD
  Q["Investigative question"] --> C1["Process enumeration"]
  Q --> C2["Process relationships"]
  Q --> C3["Credential material"]
  Q --> C4["Command history"]
  Q --> C5["Network configuration"]
  Q --> C6["Suspicious regions"]
  C1 --> OS["Select namespace for image family"]
  C2 --> OS
  C3 --> OS
  C4 --> OS
  C5 --> OS
  C6 --> OS
  OS --> V["Verify name in vol -l"]
  V --> RUN["Run and record"]
```

The diagram shows a question branching into candidate categories and then converging on namespace selection and name verification. Not every category is relevant to every question. Choosing fewer categories deliberately is better than running everything without a plan.

## Depth 2 — Technical internals

### Process enumeration category

`windows.pslist`, `linux.pslist`, and `mac.pslist` read kernel tracking structures. They return one row per structure found. The rows typically include an identifier, a parent identifier, a name, and time-related fields, but exact columns vary by build. These plugins describe the kernel's view at capture time. They are not a complete history of execution.

### Process relationships category

`windows.pstree`, `linux.pstree`, and `mac.pstree` read parent pointers in the same structures. Output is a tree with an indentation level. The parent relationship is recorded state, not proof of which process launched another in a causal sense. Service managers and container runtimes create relationships that may look unusual without context.

### Credential material category

`windows.hashdump` reads hash material from sampled registry data. It supports a statement about data present in memory. It does not prove that an account was used, that a password was known by a person, or that the hash can be cracked. Handling this output requires care: store it as sensitive derived material with restricted access and record who accessed it.

### Command history category

`linux.bash` reads shell history structures from process memory. It supports a statement about history entries present at capture time. Shell history in memory can be stale, incomplete, or manipulated. Compare it with disk-resident history files where available and where authorized.

### Network configuration category

`linux.ip.Addr` reads assigned interface addresses. `linux.ip.Link` reads link-layer configuration. `mac.ifconfig` reads interface configuration on macOS. These plugins describe local configuration, not external attribution. An address in a configuration table does not prove ownership of the address or the identity of a remote party.

### Suspicious regions category

`linux.malfind` examines memory ranges for protection and header patterns that may indicate injected or hidden code. A report from this plugin is a lead, not a malware verdict. Legitimate just-in-time compilation and packed software can produce similar indicators. Corroborate with other evidence and state alternatives.

### Helper plugins

The official documentation names `frameworkinfo`, `banners`, and `isfinfo` as helper plugins. They do not fit the analytical categories because they report framework state rather than memory artifacts. Verify their names in the installed build before use. They help establish whether the categories can be answered at all for a given image.

## Depth 3 — Forensic analysis

### Observation source by category

Each category has a defined source.

- Process enumeration: kernel process or task tracking structures.
- Process relationships: parent pointers in those structures.
- Credential material: sampled registry data.
- Command history: shell history buffers in user-space memory.
- Network configuration: kernel interface structures.
- Suspicious regions: page protection values and header bytes.

Naming the source in the report lets a reviewer judge what an attacker could have changed.

### Artifact creation and storage

Kernel structures are created by operating system activity. Shell history is created by user-space programs. All are volatile and exist in the capture only if the pages were collected. Category coverage therefore depends on acquisition quality as well as plugin availability.

### Reliability

Reliability is highest for categories whose source is a stable kernel structure and whose symbol table matches exactly. Process enumeration and network configuration fall in this group when symbols are verified. Command history and suspicious-region findings need more corroboration because their sources are more easily altered or ambiguous.

### Supported conclusions

A category supports a statement about captured state. Process categories support statements about recorded processes and relationships. Credential material supports a statement about hash data. Network configuration supports a statement about local interface settings. Suspicious regions support a statement about page characteristics. None supports a statement about human identity without separate evidence.

### Alternative explanations

Category-specific alternatives matter.

- Process categories: stale structures, unlinked processes, service managers.
- Credential material: sampled data that predates a password change.
- Command history: stale buffers, administrative work, scripted input.
- Network configuration: dynamic assignment, virtualization, network address translation.
- Suspicious regions: just-in-time compilation, packed binaries, memory reuse.

## Depth 4 — Practical implementation

### Planning a run list with Python

The script below builds a run list from a question-to-category mapping for one operating system family. It uses only the verified names in this vault. Validation status: NOT_TESTED.

```python
catalog = {
    "windows": {
        "processes": ["windows.pslist"],
        "relationships": ["windows.pstree"],
        "credentials": ["windows.hashdump"],
    },
    "linux": {
        "processes": ["linux.pslist"],
        "relationships": ["linux.pstree"],
        "history": ["linux.bash"],
        "network": ["linux.ip.Addr", "linux.ip.Link"],
        "suspicious": ["linux.malfind"],
    },
    "mac": {
        "processes": ["mac.pslist"],
        "relationships": ["mac.pstree"],
        "network": ["mac.ifconfig"],
    },
}

os_family = "linux"
questions = ["processes", "relationships", "history", "network"]

for category in questions:
    names = catalog.get(os_family, {}).get(category, [])
    if names:
        for name in names:
            print(f"{category}: {name}")
    else:
        print(f"{category}: NO VERIFIED PLUGIN")
```

The objective is a reproducible plan that exposes gaps. Dependencies are Python standard library. Installation is not required. The script reads no evidence and writes nothing. Key structures are nested dictionaries and list iteration. Expected output is one line per plugin plus gap notices. An error cannot occur with fixed data. A limitation is that the catalog reflects this vault's verified set; update it only after verifying names in the installed build.

### Executing the plan

```bash
# Purpose: execute a planned Linux category set into separate output files.
# Installation: Volatility 3 in an activated environment with matching symbols.
# Privileges: read-only on working copy; write to analysis directory only.
mkdir -p /cases/MEM-0009/analysis
vol -f /cases/MEM-0009/working/mem.raw linux.pslist   -r csv > /cases/MEM-0009/analysis/pslist.csv
vol -f /cases/MEM-0009/working/mem.raw linux.pstree   -r csv > /cases/MEM-0009/analysis/pstree.csv
vol -f /cases/MEM-0009/working/mem.raw linux.bash     -r csv > /cases/MEM-0009/analysis/bash.csv
vol -f /cases/MEM-0009/working/mem.raw linux.ip.Addr -r csv > /cases/MEM-0009/analysis/ip_addr.csv
vol -f /cases/MEM-0009/working/mem.raw linux.ip.Link -r csv > /cases/MEM-0009/analysis/ip_link.csv
vol -f /cases/MEM-0009/working/mem.raw linux.malfind -r csv > /cases/MEM-0009/analysis/malfind.csv
```

Confirm the renderer flag in the installed build. Keep stdout, stderr, and the command line for each run. After execution, compare the produced files against the planned list. A missing file indicates a failed run; investigate before interpreting.

### Recording category coverage

Create a small table in the case notes with one row per category: question, selected plugin, run status, output path, and key limitation. This makes gaps visible to a reviewer. A category marked not applicable should say why, not simply be omitted.

## Depth 5 — Advanced topics

### Automation across categories

A batch runner can execute the planned list for many images and store results in SQLite. Use a schema with columns for image identifier, category, plugin name, run manifest reference, and output path. Flag runs with missing-value markers for review. Keep the category mapping under version control.

### Cross-category correlation

Categories become more powerful when combined. A process from the enumeration category can be linked to a parent in the relationships category, a command in the history category, and an address in the network category. Use identifiers, not names, for joins where possible. Normalize timestamps to Coordinated Universal Time and document each clock source.

### Handling gaps

When a category has no verified plugin for the operating system family, state the gap. Research the installed plugin list, test candidates on a synthetic image, and document the exact name and source before using one. Keep the result separate from findings based on verified names.

### Anti-forensic indicators

An attacker can target the structures behind any category. Compare categories for consistency. A process that appears in a tree but not a list deserves investigation. A shell history that is empty while process evidence shows shell use may indicate clearing or a capture gap. Report the discrepancy and its possible causes.

### Research and emerging techniques

The framework evolves. New plugins and renderers appear. Revisit the category map after each version upgrade and update the verified catalog only after checking official documentation and installed output. Keep research plugins out of case findings until reviewed.

## Common mistakes

- Treating a category gap as proof that a capability does not exist.
- Using a bare Volatility 2 name instead of a namespaced Volatility 3 name.
- Running every category without a question.
- Reporting a suspicious-region lead as confirmed malware.
- Ignoring sensitive handling of credential output.
- Forgetting to record which categories were not run and why.

## Worked example: category plan for a command-execution question

A supervisor asks whether a synthetic launcher started a helper and whether a shell command was involved. The analyst identifies the image as Linux and writes the question into three categories: process enumeration, process relationships, and command history. The verified names are `linux.pslist`, `linux.pstree`, and `linux.bash`.

The analyst confirms symbol readiness, then runs each plugin with structured output and a separate error log. Each export is checked for a header and missing-value markers before interpretation. The process enumeration answers which tasks were present. The tree answers what parent relationships were recorded. The history plugin answers which shell history structures were present.

The finding lists one observation per category with the plugin name and source. It then interprets the three observations together as consistent with the scenario. It states the assumption that a person initiated the activity and marks it unsupported by memory alone. Alternatives are listed for each category. The record includes the category plan, so a reviewer can see why no network or credential plugin was run.

## Worked example: category plan for an external-communication question

A second question asks about local network configuration on a macOS image. The analyst selects the network configuration category with `mac.ifconfig` and adds process enumeration with `mac.pslist` for context. The report states that the network category has one verified source in this vault, so corroboration inside memory is limited.

The analyst notes that a packet capture would be an independent source if the course supplied one. Local configuration is reported without attribution. An address is not described as belonging to a person or as proving communication with a remote party.

For a Windows image, the analyst records a category gap. There is no verified Windows network plugin name in the vault. The analyst inspects the installed plugin list and consults official documentation. If a candidate is found, it is tested on a synthetic image and reported as locally verified, not vault-verified. The gap itself remains in the record.

## Category interaction and apparent contradictions

Categories can appear to disagree. A process may appear in an enumeration but have no node in a tree. A shell history entry may reference a program that is absent from the process list. These are not contradictions in the evidence; they are differences between sources and capture times.

A process that exited before capture can leave a history entry but no process structure. A parent that exited can leave a child with a parent identifier that is no longer present. A program named in a command may have failed to start. The analyst records the discrepancy, names the source for each observation, and lists explanations. Only after corroboration should a stronger claim be considered.

## Coverage documentation

A coverage table is a small but valuable product. It lists each category with the question, selected plugin, run status, output path, and limitation. Categories not run are marked not applicable with a reason. A reviewer can then see the boundary of the examination.

Coverage documentation also prevents scope drift. When a new question arrives during an examination, the analyst adds a row rather than quietly running an unrelated plugin. This keeps the link between question and tool intact.

## Handling growth in the plugin catalog

The framework evolves, and an installed build may contain plugins beyond the verified set. Adding a name to a local catalog requires three steps: confirm it in `vol -l`, confirm its purpose in official documentation, and test it on a synthetic image with known content. Record the build version with the result. Keep the vault's verified table unchanged until the style guide is updated.

This discipline avoids two errors. The first is treating a tutorial name from a different major version as current. The second is using an unfamiliar plugin without knowing which structure it reads. Both errors produce output that looks authoritative but cannot be interpreted responsibly.

## Reviewer checklist

A reviewer should confirm the following.

1. The category plan was written before plugins were run.
2. Every name was confirmed in the installed build.
3. Blank entries were reported as gaps, not filled with guesses.
4. Output was preserved per category with separate logs.
5. Missing-value markers were reviewed.
6. Apparent contradictions were explained with alternatives.
7. Corroborating sources were independent and identified.
8. The finding states what each category did not answer.

These checks make the category method a planning tool and a review tool, not just a naming scheme.

## Frequently asked questions

### Are these categories official?

No. They are a learning aid created for this vault. The official grouping is the namespace prefix such as `windows.`, `linux.`, and `mac.`. The categories organize questions, not framework code.

### Why does a category have one name per family?

Because each operating system exposes similar concepts through different structures. Process enumeration is `windows.pslist`, `linux.pslist`, or `mac.pslist`. The suffix is consistent; the prefix is required. A bare name is not a verified command.

### What does an empty cell mean?

It means this vault has no verified plugin name for that family and question. It does not prove that the installed framework lacks a capability. Check `vol -l`, consult official documentation, and test any candidate before use.

### Which categories need the most corroboration?

Command history and suspicious regions. Shell history buffers can be stale or cleared. Region indicators can come from legitimate compilers and packers. Process and network configuration are more stable when symbols match, but still describe only capture-time state.

### Can one category answer a broad hypothesis?

No. A broad hypothesis needs several categories. "Was the machine used for command execution?" needs process enumeration, relationships, history, and possibly disk evidence. Write the question, then choose categories.

### What is a coverage table?

A table listing each category, the question, the selected plugin, run status, output path, and limitation. Categories not run are marked not applicable with a reason. It makes the boundary of the examination visible to a reviewer.

### How do I handle a category gap in a report?

State the gap and its consequence. If no verified Windows network plugin exists in the vault, say that network configuration was not recovered from memory and that a different source is needed. Do not fill the gap with an invented name.

### Do categories tell me what a plugin observes?

Yes, when combined with the source map. Process categories read kernel tracking structures. Credential material reads sampled registry data. History reads user-space buffers. Network configuration reads kernel interface structures. Suspicious regions read protection and header bytes.

### Why compare categories?

Because they read related but distinct fields. A process that appears in a tree but not a list is informative. A shell command that names a file absent from disk is informative. Disagreement generates questions; it does not generate verdicts.

### How should I update this map?

After a framework upgrade, check the installed plugin list and official documentation. Add a name only after verifying its purpose and testing it on synthetic data. Record the build version with the change.

### How to teach the category method to a beginner

Start with four boxes on a page: who was running, what they ran, where they connected, and what looked strange. Map the verified plugins into those boxes. Then explain that each box is a question, not a verdict. A beginner who learns the boxes can select a plugin without memorizing a long list, and is less likely to reach for a familiar name from the wrong operating system.

Next, add the boundary rule: a plugin reports what a source contained at capture time. It does not report a person, an intent, or a complete history. Finally, add the corroboration rule: a second source from a different mechanism is stronger than a second plugin from the same structures. These three ideas cover most of what a new analyst needs before running a first command.

### Practice scenario one

A lab image contains a shell history entry naming a script, a process whose name matches the script, and a parent relationship pointing to a launcher. The analyst maps these to history, process enumeration, and relationships. All three come from memory. The analyst writes three observations and one cautious interpretation. The assumption that a person ran the script is marked unsupported. A disk file matching the script name is added later as an independent source. The finding then states that two mechanisms agree, while keeping the clock caveat.

### Practice scenario two

A macOS image has an interface export but no corroborating source. The analyst maps it to the network category and notes that the category has one verified source. A process list is added for context, not as confirmation of the address. The report states local configuration without attribution. A blank cell for credential material and suspicious regions is reported as a gap, with the reason that no verified plugin name exists in the vault for that family.

### Maintaining category discipline under time pressure

Under time pressure, the temptation is to run everything and sort the output later. That approach hides the link between question and tool and makes review harder. A faster and safer habit is to write four questions, choose at most six plugins, and keep a coverage table. The work is often quicker because there is less output to read. When a new question appears, add a row rather than expanding the run list informally.

### What categories do not tell you

Categories do not tell you whether an artifact is important. Importance comes from the investigative question and from corroboration. A process row can be central in one case and background noise in another. Categories also do not tell you whether output is accurate; that depends on symbols, capture completeness, and structure integrity. Keep category selection separate from judgment.

### A final mapping exercise

Take a blank page and write four questions: who was running, what was typed, where did the machine connect, and what looked unusual. Map the verified names to those questions from memory. Then mark each family gap. If you can do this without looking at a command list, you are less likely to choose a name from the wrong namespace under pressure.

Now add a fifth line: which categories need an independent source before a claim can be made? Command history and suspicious regions belong on that line. Add a sixth line: which categories are supported by several plugins that read related structures? Processes and relationships belong there. This final map captures both coverage and corroboration in a form that survives a long gap between study and practice.

### Closing perspective

Categories are a planning device, an interpretive boundary, and a review aid. They are not a substitute for reading the actual output. A category tells you what kind of statement a plugin can support; the export tells you what was actually seen. Keep both in the report. An examiner who writes only the category claim has written a possibility, not an observation.

### Keeping categories useful over time

Revisit the category map at the start of each new case. Ask whether the image family changed, whether the installed build changed, and whether a previously unverified plugin has become documented. Update the local catalog only after checking those sources. A map that is updated deliberately stays useful; a map copied from memory drifts.

Keep the map short enough to fit on one page. Long lists discourage use and invite name-based shortcuts. The value of categories is that they reduce a large framework to a few questions with known limits. Anything that makes the map harder to scan weakens that value.

## Summary

Categories turn a long plugin list into a coverage plan. The verified set covers processes, relationships, credentials, command history, network configuration, and suspicious regions, with different names by operating system family. Blank entries mean unverified here, not impossible. Plan categories from the question, confirm names in the installed build, record coverage, and interpret each category as a narrow observation about captured state.

## References

- [Volatility 3 Documentation](https://volatility3.readthedocs.io/en/latest/) — Volatility Foundation. Accessed 2026-11-27.
- [List of plugins](https://volatility3.readthedocs.io/en/latest/volatility3.plugins.html) — Volatility Foundation. Accessed 2026-11-27.
- [Windows Getting Started Tutorial](https://volatility3.readthedocs.io/en/latest/getting-started-windows-tutorial.html) — Volatility Foundation. Accessed 2026-11-27.
- [Linux Getting Started Tutorial](https://volatility3.readthedocs.io/en/latest/getting-started-linux-tutorial.html) — Volatility Foundation. Accessed 2026-11-27.
- [macOS Getting Started Tutorial](https://volatility3.readthedocs.io/en/latest/getting-started-mac-tutorial.html) — Volatility Foundation. Accessed 2026-11-27.
- [Volatility Plugin Architecture](https://volatility3.readthedocs.io/en/latest/simple-plugin.html) — Volatility Foundation. Accessed 2026-11-27.
- [NIST SP 800-86](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
- [Python 3 Documentation](https://docs.python.org/3/) — Python Software Foundation. Accessed 2026-11-27.
