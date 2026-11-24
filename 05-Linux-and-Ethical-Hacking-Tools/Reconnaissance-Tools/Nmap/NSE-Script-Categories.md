---
title: NSE Script Categories
aliases:
  - NSE Script Categories
  - Nmap Script Categories
tags:
  - nmap
  - nse
  - safety
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# NSE Script Categories

> [!info]+ Key idea
>
> NSE scripts are tagged with categories that describe their purpose and risk. Selecting by category lets a tester choose a predictable set of scripts instead of running everything, and the safe and intrusive tags make the safety trade-off explicit.

> [!warning]+ Authorized use only
>
> All examples target `192.168.56.10` inside the private lab range. Categories such as intrusive, brute, exploit, and dos can disrupt services. Use them only in a controlled lab.

## Introduction

Nmap ships hundreds of NSE scripts. Running all of them against a target would be slow, noisy, and potentially harmful. Categories solve this problem by grouping scripts according to what they do and how risky they are. A tester can select a category such as safe or discovery, or build an expression that combines categories.

Understanding categories is a safety skill. A script tagged intrusive is expected to affect the target. A script tagged vuln checks for known weaknesses and may send unusual input. A script tagged safe is expected not to disrupt a service, though no tag is a guarantee.

This note lists the categories, explains how selection expressions work, and shows how to inspect a script before running it.

## The Category List

The following table summarises the standard categories.

| Category | Purpose | Risk note |
| --- | --- | --- |
| auth | Tests authentication credentials on a service | May generate login attempts |
| broadcast | Uses broadcast or multicast discovery | Affects the local network segment |
| brute | Performs brute-force credential guessing | Noisy and may lock accounts |
| default | Selected for the `-sC` default run | Generally low risk but not guaranteed safe |
| discovery | Gathers information about services and hosts | Usually passive from the service view |
| dos | Tests denial-of-service conditions | Disruptive, lab only |
| exploit | Attempts to exploit a vulnerability | Intrusive, lab only |
| external | Queries third-party services | May send data outside the lab |
| fuzzer | Sends malformed input to test handling | May crash a service |
| intrusive | Likely to affect the target | Lab only unless explicitly authorized |
| malware | Checks for signs of malware infection | Usually read-only |
| safe | Not expected to disrupt the target | Preferred starting point |
| version | Supports version detection | Runs with `-sV` |
| vuln | Checks for known vulnerabilities | May produce false positives |

## Selecting by Category

The `--script` option accepts a category name, a script name, or a boolean expression.

```bash
# Run safe scripts on the lab host
nmap --script safe -T3 -p 22,80 192.168.56.10

# Run discovery scripts
nmap --script discovery -T3 -p 22,80 192.168.56.10

# Combine categories with an expression
nmap --script 'safe and not external' -T3 -p 80 192.168.56.10
```

The third command excludes scripts that query third-party services, which is useful in a lab that should not send data outside the private network. This is a good habit when learning, because it keeps all traffic inside the intended boundary.

## Default Scripts

The `-sC` option runs scripts in the default category. This is the convenient choice for a routine scan, but it is not the same as running all safe scripts. A report should state that default scripts were used rather than implying that a comprehensive script scan occurred.

```bash
# Default scripts with version detection on a lab host
nmap -sC -sV -T3 -p 22,80 192.168.56.10 \
  -oX ~/recon-lab/outputs/category-default.xml
```

The combination of `-sC` and `-sV` is common. Version detection identifies the service, and default scripts use that information to ask follow-up questions.

## Inspecting a Script

Before running an unfamiliar script, read its help.

```bash
# Show the description and arguments of a script
nmap --script-help http-headers

# List scripts matching an expression without running them
nmap --script 'safe and http' --script-help 2>/dev/null | head -n 40
```

The help output describes the script's purpose, categories, and arguments. This is the correct way to predict whether a script is appropriate for the engagement.

## Risk Categories

The categories that require particular care are intrusive, brute, dos, exploit, and fuzzer. Each can change the state of a target or generate heavy traffic. In a lab, they are useful for learning what defensive systems see. Outside a lab, they require explicit authorization in the scope statement.

The external category is different. It does not necessarily affect the target, but it may send information to a third-party service. In a lab that should remain isolated, exclude it.

The vuln category checks for known weaknesses. A result is a lead, not proof. Many scripts infer a vulnerability from a version string, which can be wrong.

> [!important]+ Categories are guidance
>
> A safe tag means the script is not expected to disrupt a service. It is not a guarantee. Read the help output and understand the request before running any script.

## Python: Counting Script Results by Category Source

The XML output stores script identifiers but not categories directly. A parser can group results by script name and then look up the category from the script file if needed.

```python
import xml.etree.ElementTree as ET
from pathlib import Path

path = Path.home() / "recon-lab" / "outputs" / "category-default.xml"
root = ET.parse(path).getroot()

counts = {}
for element in root.findall(".//script"):
    script_id = element.get("id", "unknown")
    counts[script_id] = counts.get(script_id, 0) + 1

for script_id in sorted(counts):
    print(script_id, counts[script_id])
```

`ET.parse` loads the file and `.//script` selects all script results. The dictionary counts results by script identifier. Expected output is a list of script names and how many times each produced output.

## Detection and Remediation

Scripts produce application traffic. A web script sends requests to identifiable paths, and a brute script generates login attempts. Defenders can detect these patterns in logs and rate limit or block them. Excluding high-risk categories in routine scans reduces the chance of disruption and the amount of evidence left on a target.

## Limitations

Categories are coarse. A script can have several categories, and a category can contain scripts with quite different behaviours. A script's category may change between Nmap releases. Always read the help output for the installed version.

## Common Errors

One error is assuming that safe means harmless in every environment. Another is running all scripts and then trying to interpret the noise. A third is forgetting that external scripts may contact third parties.

## Historical Context

Categories were introduced as the script library grew. Before them, users had to know individual script names. Grouping by purpose and risk made script selection practical and encouraged safer defaults.

## Advanced Considerations

A lab exercise can compare the results of `--script safe`, `--script default`, and `--script discovery` on the same host. The differences show how selection changes coverage. Record each command with its output so that the comparison is reproducible.

## Extended Discussion: Safety as a Workflow

Choose the least intrusive category that answers the question. Start with safe or discovery. Escalate to version or vuln only when the lab confirms it is appropriate. Reserve intrusive categories for deliberate experiments on systems you own. This workflow is the same principle used throughout this domain: begin with quiet observation and escalate deliberately.

## Summary

Categories group NSE scripts by purpose and risk. Safe and discovery are good starting points. Intrusive, brute, dos, exploit, and fuzzer require a controlled lab. Always read script help before running a script.

## Historical Context

Categories were introduced when the NSE library grew beyond a handful of scripts. Early users had to know script names individually, which did not scale. Grouping scripts by purpose and risk made it possible to express intent, such as running only safe checks or only vulnerability checks.

The category system also reflected a growing awareness that some scripts are harmful. As scripts were written that could crash services or guess passwords, tags were needed to warn users. The safe and intrusive tags became the most important distinction for anyone working outside a lab.

## Inspecting Categories From the Installed Database

The script files on disk carry their category declarations. Reading them is a reliable way to see what the installed version considers safe.

```bash
# Find installed scripts and inspect a category declaration
ls /usr/share/nmap/scripts | head -n 10
grep -n 'categories' /usr/share/nmap/scripts/http-headers.nse

# List all scripts with the vuln category using a local search
grep -l 'vuln' /usr/share/nmap/scripts/*.nse | head
```

The paths assume a Debian-style installation. A script's header contains fields such as description, categories, author, and license. Reading that header is the first step before running an unfamiliar script.

## Detailed Analysis of High-Risk Categories

The intrusive category is applied to scripts that are likely to affect a target. This may mean sending malformed input, opening many connections, or changing state. It is the clearest warning in the system and should be respected.

The brute category performs credential guessing. Even in a lab it generates many authentication attempts and may lock accounts if the service has such controls. Use only dummy credentials created for the exercise. The dos category tests denial-of-service behaviour and is appropriate only on systems you own and can rebuild. The exploit category attempts to use a vulnerability, and the fuzzer category sends unexpected input to test error handling. Each of these can crash a service.

The external category is different because it may send data to third-party services. In a lab that should remain isolated, exclude it with an expression. This is a practical way to guarantee that reconnaissance stays inside the intended boundary.

## Security Analysis for Defenders

Each category produces a different observable pattern. Discovery scripts generate ordinary-looking requests. Vulnerability scripts may send unusual paths. Brute scripts generate many login attempts. A defender can use these differences to prioritise alerts.

Mitigation includes rate limiting, monitoring for unusual request paths, and restricting repeated authentication failures. Keeping software patched reduces the value of vulnerability scripts, which is the most durable control.

## Extended Discussion: Category Expressions

An expression combines category names with the words and, or, and not. A simple expression such as `safe and not external` is a good default for a lab that should not send traffic outside the private network. A broader expression such as `discovery or safe` increases coverage while keeping risk low.

Expressions can also match script names. Combining a name pattern with a category, such as `http and safe`, narrows the selection to relevant scripts. This is more predictable than running a whole category and then filtering the output.

> [!tip]+ Predict before you run
>
> List the scripts an expression will select before running them. The `--script-help` option with an expression shows descriptions without executing anything. This is the safest way to confirm a selection.

## Additional Practical Notes

A script can belong to several categories. Selecting `safe` may therefore include a script that also appears in `discovery`. That is expected and is why expressions use set logic. A report should record the exact expression used rather than a vague statement such as "scripts were run".

## Summary of Practice

Choose the least intrusive category that answers the question, exclude external scripts in an isolated lab, and read script help before running anything unfamiliar. Record the selection expression with the scan evidence.

## Common Errors in Practice

A frequent error is assuming that the default category covers a comprehensive check. It does not. Another is running a vulnerability script and reporting its output as confirmed. A third is selecting a category without reading the included scripts, then being surprised by traffic leaving the lab.

## Final Note on Selection

Category selection is a safety decision as much as a technical one. Choose deliberately, record the expression, and keep the output with the command that produced it. This makes the scan reproducible and the evidence defensible.

## Extended Example: Building a Safe Lab Selection

A learner can build a repeatable selection for lab exercises. Start with safe scripts, exclude those that query external services, and add discovery scripts that stay inside the private network.

```bash
# A conservative selection for isolated lab exercises
nmap --script 'safe and not external and not broadcast' \
  -T3 -p 22,80 192.168.56.10 \
  -oX ~/recon-lab/outputs/nse-conservative.xml
```

The expression removes scripts that send traffic beyond the target and scripts that use broadcast on the local segment. This keeps the exercise contained while still producing useful script output. Record the exact expression so that a later run uses the same selection.

## Additional Considerations for Reporting

A report should name the categories or expression used to select scripts. A statement such as "NSE scripts were run" is too vague because the scope of a safe run differs greatly from an intrusive one. Record the expression, the script count, and the output file.

## Final Note

The category system is a safety tool. Use it to make deliberate choices and to communicate those choices in a report. When in doubt, choose the narrower selection.

## Additional Discussion

Categories describe intent, not certainty. A script tagged safe is expected not to disrupt a service, but no tag removes the need to read the description. A script tagged vuln may produce a false positive when it infers a weakness from a version string. Both should be verified.

The most useful habit is to list the scripts an expression selects before running them. This prevents surprises and makes the scope of the script run explicit in the evidence. A report that records the expression is much clearer than one that simply says scripts were used.

A final practical rule is to keep a record of which expression was used for every scripted scan. Without that record, a later reader cannot know whether the run was conservative or broad. The expression belongs in the metadata file alongside the command and version.

The category system rewards deliberate selection. A tester who can explain why a category was chosen is better placed to defend the scan than one who ran everything by habit.

The categories are a language for describing intent. Using them precisely makes a scan easier to explain and easier to repeat.

Record the expression in the run metadata.

## Knowledge Check

- Which category is used by `-sC`?
- Which categories are likely to disrupt a service?
- Why might a lab exclude the external category?
- Does a safe tag guarantee no disruption?

## References

- [NSE Usage and Categories](https://nmap.org/book/nse-usage.html#nse-categories) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap Scripting Engine](https://nmap.org/book/man-nse.html) — Nmap Project, current. Accessed 2026-11-25.
- [NSE Script Documentation](https://nmap.org/nsedoc/) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap Reference Guide](https://nmap.org/book/man.html) — Nmap Project, current. Accessed 2026-11-25.
- [MITRE ATT&CK: Active Scanning T1595](https://attack.mitre.org/techniques/T1595/) — MITRE, current. Accessed 2026-11-25.
