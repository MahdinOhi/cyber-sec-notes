---
title: Nmap Scripting Engine
aliases:
  - NSE
  - Nmap Scripting Engine
tags:
  - nmap
  - nse
  - lua
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Nmap Scripting Engine

> [!info]+ Key idea
>
> The Nmap Scripting Engine extends a scan with Lua scripts that run against hosts and ports. Scripts can query services, parse responses, and correlate findings, turning Nmap from a scanner into a platform.

> [!warning]+ Authorized use only
>
> All examples target `192.168.56.10` inside the private lab range. Some scripts are intrusive and may crash services or authenticate to systems. Select scripts deliberately and stay within scope.

## Introduction

The Nmap Scripting Engine, usually shortened to NSE, is a Lua interpreter embedded in Nmap. It gives scripts access to scan results and to network sockets. A script can decide to run based on a port or host, send its own requests, and return structured output that appears in the scan report.

NSE is what makes Nmap extensible without changing the core program. Scripts are shipped with Nmap and can be written by users. They cover tasks such as identifying service details, checking for misconfigurations, querying public sources, and testing for known vulnerabilities.

This note explains how the engine works, how scripts are selected, how arguments are supplied, and how results appear in output. The categories are described in [[NSE-Script-Categories]], and script writing in [[Nmap-Scripting]].

## Architecture

The engine runs scripts after the main scan stages have produced host and port information. Each script declares rules that determine when it runs. When a rule matches, the engine calls the script's action function, which returns text or a structured table.

```mermaid
flowchart TD
    A["Scan results available"] --> B["Evaluate prerule scripts"]
    B --> C["Evaluate host rules and port rules"]
    C --> D["Pass arguments to selected scripts"]
    D --> E["Run Lua action functions"]
    E --> F["Evaluate postrule scripts"]
    F --> G["Store script output in results"]
```

The diagram shows that script execution is integrated into the scan pipeline. Scripts that use scan results run after those results exist. Pre-scan and post-scan scripts run at the edges of the process.

## Rule Types

A script can define one or more of four rules.

- prerule: runs before any host is scanned, often to gather input such as a list of targets.
- postrule: runs after all hosts are scanned, often to correlate results.
- hostrule: runs once for a host that meets a condition.
- portrule: runs for a port that meets a condition.

A typical service script uses a portrule that checks the port number and service name. A discovery script may use a hostrule. Understanding the rule type explains why a script appears or does not appear in a run.

## Selecting Scripts

The `-sC` option runs the default script set. The `--script` option selects specific scripts, categories, or expressions.

```bash
# Run default scripts on a lab host
nmap -sC -T3 -p 22,80 192.168.56.10 \
  -oX ~/recon-lab/outputs/nse-default.xml

# Run a specific script in the lab
nmap --script ssh-hostkey -T3 -p 22 192.168.56.10

# Run all scripts in the safe category
nmap --script safe -T3 -p 22,80 192.168.56.10
```

The script database can be queried with `--script-help`, which prints a script's description and arguments. This is the safe way to learn what a script does before running it.

## Script Arguments

Some scripts accept arguments that change their behaviour. Arguments are supplied with `--script-args` as comma-separated name and value pairs, or from a file with `--script-args-file`.

```bash
# Supply a dummy argument to a script in the lab
nmap --script http-headers --script-args 'http-headers.path=/' \
  -T3 -p 80 192.168.56.10

# Show help for a script before running it
nmap --script-help http-headers
```

Use only dummy values in a lab. Never supply real credentials to a script, even in testing. A script that performs authentication should be used only against a system you own with credentials created for the exercise.

## Script Output

Script output appears in normal output as indented text under the relevant host or port. In XML output it appears inside script elements with an `id` attribute and an `output` attribute. Structured output may also appear as child tables.

```bash
# Save script results as XML for parsing
nmap --script safe -T3 -p 22,80 192.168.56.10 \
  -oX ~/recon-lab/outputs/nse-safe.xml
```

The XML form is preferred for automation because the script identifier and output are stored separately.

## Python: Reading Script Results

```python
import xml.etree.ElementTree as ET
from pathlib import Path

path = Path.home() / "recon-lab" / "outputs" / "nse-safe.xml"
root = ET.parse(path).getroot()

for element in root.findall(".//script"):
    script_id = element.get("id", "unknown")
    output = element.get("output", "").replace("\n", " | ")
    print(f"{script_id}: {output}")
```

`ET.parse` loads the XML and `.//script` selects every script result element regardless of whether it is attached to a host or a port. The `id` and `output` attributes carry the script name and its text result. Expected output is one line per script that produced a result.

## Script Libraries

NSE scripts can use libraries that provide HTTP, SMB, SSL certificate parsing, socket operations, string formatting, and other functions. The libraries are written in Lua and ship with Nmap. A script declares its dependencies so the engine loads them.

For a learner, reading a shipped script is the best way to understand the engine. Scripts are short, and their structure is visible: description, categories, author, license, rules, and action.

## Privileges and Timing

NSE inherits the privileges of the Nmap process. Scripts that only parse existing results need no extra access. Scripts that open sockets may need the same privilege as the underlying scan type. Scripts that craft raw packets need raw privileges.

Scripts add time. A script that waits for a service response can take much longer than the port scan. Use `--script-timeout` where available to bound execution, and select only the scripts relevant to the question.

## Firewall and IDS Interaction

Scripts generate application-level traffic. A web script sends requests that appear in server logs. A script that brute-forces authentication generates many login attempts and is highly visible. An intrusion detection system may identify scripts by their request patterns.

Safe scripts produce normal-looking requests and are less disruptive. Intrusive scripts deliberately send unusual input. The category system exists largely to make this distinction clear.

## Detection and Remediation

Defenders can detect NSE activity through application logs, unusual request patterns, and repeated authentication attempts. Web server logs are particularly useful because many scripts send identifiable paths.

Mitigation includes rate limiting, monitoring for unusual request paths, and restricting authentication attempts. Keeping services patched reduces the value of vulnerability scripts.

## Limitations

A script result is a claim made by the script. A false positive is possible, particularly for scripts that infer a vulnerability from a version string. Results should be verified manually before they are reported as findings.

## Common Errors

One error is running a broad script set without reading what the scripts do. Another is supplying real credentials. A third is treating a script's vulnerability output as confirmed.

## Historical Context

NSE was added to Nmap to allow the community to extend the tool without modifying its core. The script database grew into a large collection covering many protocols. The category system was introduced to help users choose scripts according to risk.

## Advanced Considerations

A lab exercise can read a shipped script, identify its rules, and predict when it will run. Running it with `--script-trace` then shows the actual requests. Comparing prediction with observation is an effective way to learn the engine.

## Extended Discussion: Safety Discipline

Script selection is a scope decision. A script that performs authentication or sends malformed input may go beyond what the engagement permits. Read the script help, choose a category deliberately, and record which scripts were run. This discipline protects both the target and the tester.

## Summary

NSE runs Lua scripts against hosts and ports using rules and libraries. Scripts are selected with `-sC` or `--script`, configured with `--script-args`, and stored in XML script elements. Results are leads that require verification.

## Historical Context

NSE was introduced to let the Nmap community add capabilities without changing the core program. Early scripts focused on service identification. Over time, the library grew to cover many protocols and tasks, and the category system was added so users could choose scripts by risk and purpose.

The design reflects a simple idea: the scan already produces structured results, and a small program can use those results to ask a better question. That idea is why scripts can attach to a port, inspect the service name, and then send a protocol-specific request.

## Verification With Script Trace

The `--script-trace` option shows the network traffic generated by a script.

```bash
# Trace a safe HTTP script against the lab host
nmap --script http-headers --script-trace -T3 -p 80 192.168.56.10
```

The trace shows the requests the script sends and the responses it receives. Comparing the trace with the script's source makes it clear how the result was produced. This is the best way to learn what a script does before trusting its output.

## Detailed Analysis of Rules

A portrule is evaluated for every port that meets the scan conditions. A script using shortport helpers can match by port number, service name, or protocol. A hostrule is evaluated once per host. A prerule runs before host discovery and can generate targets. A postrule runs after all hosts and can correlate findings.

This structure explains why a script may appear in one run and not another. If no port matched the portrule, the script never ran. If service detection was disabled, a script that depends on a service name may not match. The engine is deterministic given the same inputs.

## Script Categories in Practice

Categories are tags on scripts. Selecting `safe` runs scripts that are not expected to disrupt a service. Selecting `vuln` runs scripts that check for known weaknesses. An expression can combine categories with words such as and, or, and not. The full list is described in [[NSE-Script-Categories]].

```bash
# Select safe scripts with a category expression
nmap --script 'safe and not intrusive' -T3 -p 80 192.168.56.10
```

Category expressions should be used carefully. A broad selection may include scripts that send unexpected input. Read the script help before running a new script against any system.

## Security Analysis for Defenders

Scripts generate application traffic. Web scripts send requests to specific paths, authentication scripts generate login attempts, and discovery scripts query services. All of these appear in logs. A defender can correlate script traffic with the port scan that preceded it.

Mitigation includes rate limiting, monitoring unusual paths, and restricting repeated authentication attempts. Keeping services patched reduces the chance that a vulnerability script produces a useful result.

## Extended Discussion: Structured Output

A script can return a Lua table instead of plain text. Nmap renders that table as structured XML elements with nested tables. A parser can read the structure rather than trying to interpret prose. This is why XML output is the right choice for script automation.

When a script returns only text, the parser must treat the output as a string. In either case, the script identifier is preserved, which lets a reader look up the script documentation.

## Additional Practical Notes

Scripts add time to a scan. A script that waits for a response can dominate the runtime. Select a small set relevant to the question rather than running everything. In a lab, running a broad set is acceptable for learning; on an authorized production engagement, it is not.

## Summary of Practice

Read script help, choose by category, use dummy arguments, and store XML output. Treat script results as leads that require verification.

## Common Errors in Practice

A frequent error is running a vulnerability script without understanding what it checks. A script may infer a weakness from a version string and produce a false positive. Another error is supplying real credentials to a script. A third is running a large script set on a fragile service and causing a disruption.

## Script Maintenance

The script database can be updated with `--script-updatedb`, which rebuilds Nmap's index of available scripts. This is useful after adding custom scripts. The official script repository is also available online for reference.

```bash
# Refresh the local script database
sudo nmap --script-updatedb
```

After an update, check the Nmap version and record it with the scan evidence. Script behaviour changes between releases.

## Final Note on Evidence

Script output should be stored with the script name and the command that selected it. A result without those details cannot be reproduced. XML output preserves both, which is another reason to prefer it over normal output.

## Additional Note on Script Selection

A scan with no scripts is still a complete port scan. Scripts add detail but are not required for an inventory. Start with a correct scan and add scripts only when they answer a specific question. This keeps traffic low and results interpretable.

## Final Note

The engine is a platform, not a set of answers. Its output should be read alongside the port and service evidence that caused each script to run. A script result without context is easy to misinterpret.

## Additional Discussion

A script result is produced under specific conditions: a matching rule, a detected service, and a responding target. If any of those conditions changes, the script may not run again. A report should therefore record the full command and the scan outputs, not just the script text.

The XML output preserves script identifiers separately from their text, which makes it possible to build a table of script results. That table is more useful than a block of terminal output because each result can be linked to the port or host that produced it.

One more practical habit is to save the script help output with the scan evidence. A reader can then see what the selected scripts claimed to do without having to look them up in a different Nmap version. This is especially useful when a report is reviewed long after the scan.

The engine is most valuable when its output is tied to the scan evidence that triggered it. A report should link each script result to the host or port it came from.

Script output should be read together with the port state and service that triggered it. That context is what turns a line of text into a finding.

## Knowledge Check

- Which option runs the default script set?
- What four rule types can a script define?
- Where does script output appear in XML?
- Why should script help be read before running a script?

## References

- [Nmap Scripting Engine](https://nmap.org/book/man-nse.html) — Nmap Project, current. Accessed 2026-11-25.
- [NSE Usage](https://nmap.org/book/nse-usage.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap Reference Guide](https://nmap.org/book/man.html) — Nmap Project, current. Accessed 2026-11-25.
- [NSE Script Documentation](https://nmap.org/nsedoc/) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap XML Output](https://nmap.org/book/output-formats-xml-output.html) — Nmap Project, current. Accessed 2026-11-25.
- [Lua 5.4 Reference Manual](https://www.lua.org/manual/5.4/) — Lua.org, current. Accessed 2026-11-25.
