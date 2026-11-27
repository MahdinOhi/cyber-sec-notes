---
title: Volatility Plugin Selection
aliases:
  - Choosing Volatility Plugins
  - Volatility Plugin Decision Guide
tags:
  - digital-forensics
  - memory-forensics
  - volatility
  - workflow
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Memory Forensics
difficulty: intermediate
---

# Volatility Plugin Selection

> [!info]+ Key idea
>
> Choose a plugin from the investigative question and the operating system family, then confirm the name in the installed build. A verified name run against the wrong image or with an unverified symbol table does not produce a reliable finding.

## Introduction

The hardest part of using Volatility is often not running a command. It is deciding which command answers the question. Plugin names are numerous, namespace-specific, and version-dependent. This note gives a decision process built on verified plugin names and on the principle that a plugin is a way of asking a question, not a source of truth by itself. See [[Volatility-Plugin-Categories]] for a category view and [[Volatility-Output-Interpretation]] for what to do with the results.

> [!warning]+ No assumed plugin names
>
> The only plugin names treated as verified in this vault are the twelve listed in the style guide and the helper names documented in the official Volatility 3 documentation. A name from an old tutorial must be confirmed with `vol -l` before use.

## Depth 1 — Fundamentals

### Start with the question

A plugin should be selected because it answers a defined question. Examples of good questions include:

- Which processes does the kernel report at capture time?
- What parent-child relationships are recorded between those processes?
- What password hash material is present in sampled registry data?
- What shell command history structures are present?
- What network address and link configuration are recorded?
- Which memory regions show protection or header patterns worth review?

Each question maps to a small set of plugins. A broad question such as "was the system compromised?" is not a plugin question. It is an investigation that requires many sources.

### Identify the operating system family

Volatility 3 plugins are grouped by namespace. The prefix tells the framework which automagic and symbol convention to use. Before selecting a plugin, establish the image family from case records or from the image itself. A Windows image needs Windows plugins and a Windows symbol table matched by PDB identifier. A Linux or macOS image needs its own namespace and an exact banner match.

```mermaid
flowchart TD
  A["Define the investigative question"] --> B["Identify operating system family"]
  B --> C["List plugins with vol -l"]
  C --> D["Map question to verified plugin name"]
  D --> E["Confirm symbol source and match method"]
  E --> F["Run on verified working copy"]
  F --> G["Save structured output and logs"]
  G --> H["Interpret and list alternatives"]
```

The diagram shows selection as a decision chain. Skipping the operating system identification step is a common cause of empty output. Skipping the symbol check is a common cause of wrong output. Both must precede interpretation.

### The verified selection table

| Question | Windows | Linux | macOS |
|---|---|---|---|
| List processes | `windows.pslist` | `linux.pslist` | `mac.pslist` |
| Show parent-child tree | `windows.pstree` | `linux.pstree` | `mac.pstree` |
| Extract password hashes | `windows.hashdump` | not in verified set | not in verified set |
| Read shell history | not in verified set | `linux.bash` | not in verified set |
| Find suspicious regions | not in verified set | `linux.malfind` | not in verified set |
| Show interface addresses | not in verified set | `linux.ip.Addr` | `mac.ifconfig` |
| Show link configuration | not in verified set | `linux.ip.Link` | not in verified set |

A blank cell means this vault has no verified plugin name for that combination. It does not prove that no plugin exists in the installed build. Check `vol -l` and document the exact name if you use one that is not in the verified set. Do not carry a Volatility 2 name across the version boundary.

### Confirming availability

```bash
# Purpose: list installed plugins and verify a candidate name.
# Installation: Volatility 3 in an activated environment.
# Privileges: none.
vol -l
```

Expected output is a grouped list of names. If the candidate is absent, do not substitute a similarly named plugin without verifying what it does. Record the plugin list as part of the case documentation so that a reviewer can see what was available.

## Depth 2 — Technical internals

### How requirements affect selection

A plugin declares requirements such as a module, a symbol table, optional filters, and versions of reused components. If a requirement cannot be satisfied, the plugin will not run. Selection therefore includes a feasibility check.

- A Windows plugin needs a symbol table matched by PDB GUID and age.
- A Linux or macOS plugin needs an exact banner match.
- Some plugins need a specific architecture.

A candidate plugin that cannot satisfy its requirements is not a failed investigation; it is a signal to fix the symbol or image preparation step.

### Filters and scope

Many plugins accept filters that restrict output, such as a list of process identifiers. Filters reduce noise but can hide relevant rows if used too early. Run a broad enumeration first, then apply filters in post-processing so that the unfiltered output is preserved. The official plugin documentation describes reusable class methods for creating process identifier filters, but the exact option name must be checked in the installed build.

### Automagic selection by namespace

The command-line interface chooses automagic based on the plugin namespace. Windows plugins receive Windows-specific automagic and Linux plugins receive Linux-specific automagic. This reduces unnecessary searching. It also means that running the wrong namespace can consume time and still produce no rows.

### Output contracts

Every plugin returns a TreeGrid with named columns and typed values. Columns differ between plugins and between builds. Selection therefore includes knowing how output will be parsed. Prefer a structured renderer such as CSV or JSON when the output will be processed by Python. Keep a human-readable text copy for review.

```mermaid
flowchart TD
  Q["Question"] --> P["Candidate plugin"]
  P --> R["Requirements satisfied"]
  R --> O["Output columns understood"]
  O --> S["Structured export chosen"]
  S --> V["Verification plan defined"]
  V --> RUN["Run and preserve output"]
```

The diagram adds two checks often skipped: understanding the output columns and defining how the result will be verified. Both belong to selection because they determine whether the run is useful.

### Helper plugins from official documentation

The official documentation names `frameworkinfo`, `banners`, and `isfinfo` as helper plugins. These names were verified from the official documentation on 2026-11-27. Confirm them in the installed build. Use them to learn supported layers, image banner, and available ISF files. They support selection by revealing what the image and symbol collection can actually provide.

## Depth 3 — Forensic analysis

### Observation, interpretation, assumption

Selection must preserve the boundary between these three.

- Observation: a plugin returned a row with a given process identifier and parent identifier.
- Interpretation: the row is consistent with a shell launching a child process.
- Assumption: a person intentionally launched that child process.

The plugin supplies only the first. The analyst adds the second with support from other sources. The third requires evidence beyond memory.

### Artifact source awareness

For each selected plugin, name the source. Process lists read kernel tracking structures. Trees read parent pointers. Shell history reads user-space buffers. Network configuration reads kernel interface structures. Suspicious-region analysis reads protection and header patterns. Knowing the source tells the investigator what an attacker could alter.

### Reliability and limitations

A selected plugin may return no rows because the artifact was absent, the page was not captured, the symbol table was wrong, or the structure was altered. These alternatives must be considered before concluding absence. Reliability is highest when two independent sources agree.

### Supported conclusions

A result supports a statement about captured state. For example, `windows.pstree` supports a statement about recorded parent relationships. It does not prove the order of human actions or that the relationship was trustworthy. Correlation with disk and log sources strengthens the conclusion.

### Alternative explanations

Record alternatives at the time of analysis, before a narrative forms. Common alternatives include normal system behavior, stale state, incomplete capture, and symbol mismatch. A finding without alternatives is incomplete.

## Depth 4 — Practical implementation

### A selection worksheet in Python

The script below is a small decision aid that uses a hand-curated mapping of questions to verified plugin names. It does not run Volatility. Validation status: NOT_TESTED.

```python
verified = {
    ("windows", "processes"): "windows.pslist",
    ("windows", "process_tree"): "windows.pstree",
    ("windows", "hashes"): "windows.hashdump",
    ("linux", "processes"): "linux.pslist",
    ("linux", "process_tree"): "linux.pstree",
    ("linux", "shell_history"): "linux.bash",
    ("linux", "suspicious_regions"): "linux.malfind",
    ("linux", "ip_addresses"): "linux.ip.Addr",
    ("linux", "ip_links"): "linux.ip.Link",
    ("mac", "processes"): "mac.pslist",
    ("mac", "process_tree"): "mac.pstree",
    ("mac", "interfaces"): "mac.ifconfig",
}

questions = [
    ("windows", "processes"),
    ("linux", "shell_history"),
    ("mac", "interfaces"),
]

for os_family, need in questions:
    plugin = verified.get((os_family, need), "NO VERIFIED PLUGIN IN THIS VAULT")
    print(f"{os_family}/{need}: {plugin}")
```

The objective is to make the mapping explicit and reviewable. Dependencies are Python standard library. Installation is not required. The script reads no evidence and writes nothing. Key function is dictionary lookup. Expected output is one line per question. An error cannot occur with the fixed data shown. A limitation is that the mapping reflects this vault's verified set, not every plugin in the installed build; update it only after verifying new names.

### Running the selected set

```bash
# Purpose: run a small verified Windows plugin set in question order.
# Installation: Volatility 3 in activated environment.
# Privileges: read-only on working copy.
mkdir -p /cases/MEM-0007/analysis
vol -f /cases/MEM-0007/working/mem.raw windows.pslist  -r csv > /cases/MEM-0007/analysis/pslist.csv
vol -f /cases/MEM-0007/working/mem.raw windows.pstree  -r csv > /cases/MEM-0007/analysis/pstree.csv
vol -f /cases/MEM-0007/working/mem.raw windows.hashdump -r csv > /cases/MEM-0007/analysis/hashdump.csv
```

Run order follows the questions: first establish the process population, then relationships, then credential material. Preserve each output separately. If one command fails, keep its error log and continue with the others so that a single symbol problem does not erase all progress. Confirm the `-r csv` flag in the installed build.

### Checking that selection covered the question

After a run, write a short coverage note: which question was asked, which plugin answered it, which source the plugin read, what the output showed, and what remains unanswered. This prevents the common error of assuming that a single plugin covered a broad hypothesis.

## Depth 5 — Advanced topics

### Automated selection pipelines

A batch tool can map case questions to a fixed plugin set and run them across many images. Store the question-to-plugin mapping in version-controlled configuration. Record plugin names, versions, and output paths for each run. Review the mapping after every framework upgrade.

### Cross-source planning

Select memory plugins with disk and network sources in mind. If the question is about command execution, plan to compare `linux.bash` output with disk-resident history files. If the question is about network configuration, plan to compare `linux.ip.Addr` with a packet capture. Document each planned comparison before running plugins.

### Anti-forensic planning

If tampering is suspected, prefer plugins that read different structures and compare them. Disagreement between a list and a tree is informative. A scan-based approach may find structures that a list omits, but only if the installed build supports a verified scanner and the analyst confirms its name. Label such work as exploratory until corroborated.

### Encrypted and incomplete images

A symbol mismatch or encryption can make a selected plugin useless. Build a fallback plan: identify the image family, record the identifier, and stop if no exact symbol table exists. Forcing a near match is worse than documenting a limitation.

### Research and new plugins

When no verified plugin answers a question, record the gap. Research the installed plugin list and test candidates on a synthetic image before using them on case data. Keep research results separate from findings and cite the installed build.

## Common mistakes

- Choosing a plugin by name familiarity rather than by question.
- Running a Windows plugin on a Linux image.
- Assuming a blank cell in the selection table means no plugin exists anywhere.
- Applying filters before preserving full output.
- Treating a returned row as proof of a person's action.
- Omitting the selection rationale from case notes.

## Worked example: planning a process-execution question

A supervisor asks whether a synthetic launcher started a helper on the training machine. The question is about execution relationships. The analyst identifies the image as Linux and maps the question to three categories: process enumeration, process relationships, and command history. The verified names are `linux.pslist`, `linux.pstree`, and `linux.bash`.

Before running anything, the analyst confirms that the symbol table matches the image banner. Then each plugin is run on the working copy with structured output and a separate error log. The analyst reads the real headers before parsing. The process list establishes which tasks were present. The tree establishes recorded parent relationships. The shell history establishes which history entries were present in memory.

The finding states the observations in that order, then interprets them as consistent with the scenario. It does not claim that a person typed a command. It lists alternatives: service managers can create parent relationships, history buffers can be stale, and the capture may be incomplete. The plan, the commands, and the rationale are preserved so a reviewer can see why these three plugins were chosen and no others.

## Worked example: planning a network question

A second question asks what local network configuration the machine had. The image is macOS. The verified name is `mac.ifconfig`. There is no second verified network plugin for macOS in this vault, so the analyst records that the category has a single source. A single source cannot be cross-checked inside the category.

The analyst therefore adds process enumeration from `mac.pslist` to give context to any interface-related process, and states that the network observation is uncorroborated within memory. If a packet capture exists for the exercise, it becomes an independent source. The report states that local configuration does not identify a remote party.

For a Windows image, the analyst would face a verified gap: no Windows network plugin name is in the vault's verified set. The correct response is to state the gap and inspect the installed plugin list. An unverified name must not be reported as verified.

## Selection under uncertainty

Sometimes the image family is not certain from the case record. Running a plugin from the wrong namespace wastes time and can produce no rows. The analyst first uses non-plugin evidence: the acquisition record, the file header, and documented helper plugins from the official documentation. Only after the family is established does the analyst choose a namespace.

If two families remain plausible, run only read-only identification steps, not analysis plugins, until the ambiguity is resolved. Document why the family was chosen. A wrong family chosen silently is a documentation failure even if a later correction fixes the output.

## Filters and the order of analysis

Filters are useful but dangerous. A process identifier filter reduces noise when an analyst already knows which process matters. Applying it at the start, before a full enumeration, can hide the context that made the identifier meaningful. The recommended order is:

1. Run an unfiltered enumeration and preserve it.
2. Review the unfiltered output for context and anomalies.
3. Apply filters in post-processing on a copy of the export.
4. Record the filter and why it was applied.
5. Keep the unfiltered export unchanged.

This order supports review. A reviewer who disagrees with a filter can recompute from the full output.

## When a category has no verified plugin

A blank cell in the verified table is a prompt for discipline, not a challenge to be defeated. The analyst records the gap, inspects `vol -l`, and consults official documentation for the installed version. If a candidate plugin is found, the analyst tests it on a synthetic image and records the exact name, source, and result. Only then is it used on case data, and its status is described as locally verified rather than vault-verified.

The alternative is to report the gap and leave the question unanswered. An honest gap is better than an invented plugin name. The evidence-integrity rule prohibits claiming a result from a plugin that was not run.

## Reviewer checklist

A reviewer should confirm the following.

1. The investigative question was written before plugin selection.
2. The operating system family was established from records or identification steps.
3. Every plugin name was confirmed in `vol -l` for the installed build.
4. Symbol readiness was confirmed before analysis.
5. Full unfiltered output was preserved.
6. Filters were applied in post-processing and documented.
7. Category gaps were stated rather than filled with guesses.
8. The finding lists what each plugin did not answer.

These checks make selection reproducible. They also keep the boundary between tool output and investigative conclusion intact.

## Frequently asked questions

### How do I start when I do not know the image family?

Use identification steps first. Read the acquisition record, inspect the container, and use documented helper plugins to learn the banner or identifier. Do not run analysis plugins from a guessed namespace. Record the basis for the family decision.

### Are all process plugins interchangeable?

No. `windows.pslist`, `linux.pslist`, and `mac.pslist` answer the same broad question but read different operating system structures. Each requires its own namespace and symbol convention. A plugin name includes the family for a reason.

### Why is there no verified Windows network plugin here?

The verified set in this vault does not include one. That is a documentation boundary, not a claim about the framework. Inspect `vol -l`, consult official documentation, and test any candidate on a synthetic image before use. Report the gap when it applies.

### Should I run every available plugin?

No. Run plugins that answer the written question. Broad collection without a question produces large output that is hard to interpret and easy to overread. A deliberate smaller set with a coverage table is stronger.

### When should I apply filters?

After preserving full output. A filter can hide context that made an identifier meaningful. Apply filters in post-processing on a copy, record the filter, and keep the unfiltered export unchanged.

### What if a plugin returns an empty result?

Treat it as unresolved. Check the namespace, symbol match, verbose log, and capture completeness. An empty result is not proof that an artifact never existed. Document the checks performed.

### Can I use a plugin from another major version?

Not without verification. A name from Volatility 2 is not a verified Volatility 3 command. Confirm the exact name in the installed build, confirm its purpose in official documentation, and test it on known synthetic data.

### What belongs in the selection rationale?

The question, the family basis, the plugin names, the symbol status, the reason each category was chosen, and the categories not run with reasons. This turns tool choice into a reviewable decision.

### How do I handle a new question mid-examination?

Add a row to the coverage table rather than running an unrelated plugin quietly. Write the new question, map it to categories, confirm names, and record the run. This preserves the chain from question to evidence.

### Does plugin selection affect interpretation?

Yes. A plugin defines the source and therefore the limits of the statement you can make. Knowing that a tree plugin reads parent pointers tells you not to claim human intent. Selection and interpretation are linked.

### Building a reusable selection sheet

A selection sheet is a small document that turns the method into a repeatable habit. It has four columns: question, family basis, candidate plugin, and verification status. The analyst fills it before opening a terminal. The family basis records why the namespace was chosen. The verification status records whether the name appeared in `vol -l` and whether the symbol match was confirmed.

The sheet is useful in review because it shows what was deliberately excluded. A blank row for credential material on a Linux image is not an oversight; it is a documented gap. A reviewer can see that the analyst considered the category and rejected it for a stated reason. This is stronger than a long command history with no rationale.

### When the question changes

Investigations change as evidence arrives. A question about process execution may become a question about persistence or external communication. When that happens, write the new question before running new plugins. Add rows to the sheet. Keep the earlier rows, because they explain the first pass. Never rewrite the sheet to make it look as if the final question was known from the start.

### Selecting for a Linux image in practice

For a Linux image, a common first set is `linux.pslist`, `linux.pstree`, `linux.bash`, `linux.ip.Addr`, `linux.ip.Link`, and `linux.malfind`. This set covers processes, relationships, history, network configuration, and suspicious regions. It does not cover credential material, because no verified name exists in this vault. Before running any of them, confirm the banner match. If the match fails, selection is complete but execution is blocked; the correct action is to obtain the exact symbol table.

### Selecting for a Windows image in practice

For a Windows image, a common first set is `windows.pslist`, `windows.pstree`, and `windows.hashdump`. The first two describe processes and relationships. The third exposes hash material and must be handled as sensitive derived data. There is no verified Windows network plugin name in this vault, so that category is marked as a gap. An analyst who needs it must inspect the installed build and verify a candidate from official documentation.

### Selecting for a macOS image in practice

For a macOS image, a common first set is `mac.pslist`, `mac.pstree`, and `mac.ifconfig`. Coverage is narrower than for Linux. The analyst records that credential material, history, and suspicious-region categories have no verified name in this vault. Narrow coverage is acceptable when it is stated. It becomes a problem only when an analyst silently assumes that an empty output means an artifact was absent.

### Closing reminder

A plugin is a question expressed in code. If the question is vague, the output will be vague. If the question is precise but the plugin is unverified, the output will be unusable. If both are sound but the symbols are wrong, the output will be misleading. Selection therefore covers the question, the name, and the readiness of the context. Record all three before running a command.

A good selection record is short. It names the question, the family, the plugin, and the verification status. It lists what was not run and why. It leaves interpretation for a separate section. This structure keeps the tool choice auditable and keeps the analytical claim within the limits of the source.

### Keeping the record small

A selection record does not need to be long. One table with five columns is enough: question, family, plugin name, verification status, and reason for exclusion of alternatives. Add a second table for symbol status. These two tables, kept with the output, answer most review questions about tool choice. Write them before the run so that they describe a plan rather than a justification.

## Summary

Plugin selection is a decision process: define the question, identify the family, confirm the name in the installed build, verify symbols, then run and preserve output. The verified table in this note covers process enumeration, process trees, hashes, shell history, suspicious regions, and network configuration across Windows, Linux, and macOS. A blank entry means unverified in this vault, not impossible. Record why each plugin was chosen and what it did not answer.

## References

- [Volatility 3 Documentation](https://volatility3.readthedocs.io/en/latest/) — Volatility Foundation. Accessed 2026-11-27.
- [Windows Getting Started Tutorial](https://volatility3.readthedocs.io/en/latest/getting-started-windows-tutorial.html) — Volatility Foundation. Accessed 2026-11-27.
- [Linux Getting Started Tutorial](https://volatility3.readthedocs.io/en/latest/getting-started-linux-tutorial.html) — Volatility Foundation. Accessed 2026-11-27.
- [macOS Getting Started Tutorial](https://volatility3.readthedocs.io/en/latest/getting-started-mac-tutorial.html) — Volatility Foundation. Accessed 2026-11-27.
- [Volatility 3 Basics](https://volatility3.readthedocs.io/en/latest/basics.html) — Volatility Foundation. Accessed 2026-11-27.
- [Creating New Symbol Tables](https://volatility3.readthedocs.io/en/latest/symbol-tables.html) — Volatility Foundation. Accessed 2026-11-27.
- [NIST SP 800-86](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
