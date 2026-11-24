---
title: Gobuster Output Formats
aliases:
  - Gobuster -o Option
  - Gobuster Result Formats
tags:
  - gobuster
  - output
  - automation
  - command-reference
type: command-reference
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Gobuster Output Formats

> [!info]+ Key idea
>
> Gobuster writes plain text results to the terminal and optionally to a file with `-o`. Quiet mode removes banners and progress so output is clean for scripts, and each mode uses a slightly different line format that reflects what was discovered.

## Introduction and purpose

A scan is only useful if its output can be read, stored, and parsed. Gobuster keeps output simple: one result per line, with fields separated by spaces and parentheses. This design makes results readable in a terminal and easy to process with shell tools or Python.

Choosing output options well reduces noise. The default run prints a banner, configuration summary, progress bar, results, and a footer. For a report you want a clean list; for a debugging session you want the full display. The flags `-o`, `-q`, `--no-progress`, and `--debug` control this.

This note documents the field meanings in each mode and how to turn output into structured data. [[Gobuster-Architecture]] explains why a single writer produces clean lines, and [[Automation-Gobuster]] builds on this note.

## Terminal output anatomy

A default directory-mode run has four parts.

The banner identifies the tool and version. The configuration block lists the URL, threads, wordlist, and filters. The results section follows a separator line and contains one line per match. A footer reports completion.

Illustrative directory result lines:

```text
/login                (Status: 200) [Size: 1523]
/admin                (Status: 403) [Size: 289]
/phpmyadmin           (Status: 301) [Size: 0]
```

This is illustrative and not a recording of a specific scan. The fields are:

- The first field is the discovered path relative to the base URL.
- `(Status: N)` is the HTTP status code returned by the server.
- `[Size: N]` is the response body length in bytes.

A zero size commonly accompanies a redirect, because the body is empty and the location is in a header.

Illustrative DNS result lines:

```text
Found: www.lab.local
Found: dev.lab.local
```

With `-i`, an address is added to each line. With `-c`, CNAME relationships are reported.

Illustrative virtual host result lines:

```text
Found: dev.lab.local (Status: 200) [Size: 2130]
```

Fuzz mode reports the substituted value or the resulting URL together with status and size, depending on the template. Check `--help` for the exact format in your version.

## Output flags

- `-o` or `--output FILE`: write results to a file. The file contains the result lines, not the status messages.
- `-q` or `--quiet`: suppress the banner, configuration block, progress, and footer, leaving result lines only.
- `--no-progress`: hide the progress display while keeping the banner and summary.
- `--debug`: log HTTP requests, introduced in version 3.7. This is for troubleshooting, not for result files.
- `--no-error`: suppress error output, useful when piping stderr.
- Automatic behaviour: version 3.7 disables progress output when output is redirected, which keeps piped results clean.

Combine quiet mode with an output file for automation:

```bash
gobuster dir -u http://192.168.56.10 -w common.txt -q -o lab_results.txt
```

Inspect the file:

```bash
cat lab_results.txt
```

The file should contain only result lines, which makes parsing straightforward.

## Writing to standard output and piping

Gobuster can write results to a file, and quiet mode makes them pipeable. A simple pipeline extracts discovered paths:

```bash
gobuster dir -u http://192.168.56.10 -w common.txt -q | awk '{print $1}'
```

The awk command prints the first whitespace-delimited field of each line, which is the path. This works because result lines have a consistent structure in a given mode.

Count results:

```bash
gobuster dir -u http://192.168.56.10 -w common.txt -q | wc -l
```

Filter for a specific status code:

```bash
gobuster dir -u http://192.168.56.10 -w common.txt -q | grep 'Status: 200'
```

These shell tools are sufficient for quick analysis. For structured work, Python is clearer.

## Parsing with Python

A short parser extracts path, status, and size from directory-mode output:

```python
import re
from pathlib import Path

pattern = re.compile(r"^(\S+)\s+\(Status:\s+(\d+)\)\s+\[Size:\s+(\d+)\]$")
rows = []
for line in Path("lab_results.txt").read_text(encoding="utf-8").splitlines():
    match = pattern.match(line.strip())
    if match:
        rows.append((match.group(1), int(match.group(2)), int(match.group(3))))

for path, status, size in rows:
    print(path, status, size)
```

The regular expression has three capture groups for path, status, and size. Lines that do not match are ignored, which protects against stray status messages. The `int` conversions make numeric comparisons possible. This is an educational parser for lab output, not a general-purpose tool.

Write the parsed data to CSV:

```python
import csv
with open("lab_results.csv", "w", newline="", encoding="utf-8") as handle:
    writer = csv.writer(handle)
    writer.writerow(["path", "status", "size"])
    writer.writerows(rows)
```

The CSV can be opened in a spreadsheet or read by another script. [[Automation-Gobuster]] extends this idea to multi-stage workflows.

## Recording metadata with output

Result lines alone are not reproducible. Store a metadata file beside the output with the command, version, wordlist path, and timestamp:

```bash
{
  echo "command: gobuster dir -u http://192.168.56.10 -w common.txt -q -o lab_results.txt"
  gobuster version
  echo "wordlist: /usr/share/seclists/Discovery/Web-Content/common.txt"
  sha256sum /usr/share/seclists/Discovery/Web-Content/common.txt
  date -u
} > lab_metadata.txt
```

The braces group the commands so their output goes to one file. The wordlist hash identifies the exact list used. [[Wordlists]] explains why this matters.

## Security analysis and authorized use

Output files contain discovered paths and host names, which can be sensitive in a real engagement. Store them in a protected directory and do not paste them into public documents. In the lab, synthetic targets keep this risk low.

> [!warning]+ Authorized use only
>
> Save and analyse output only from scans of local VMs, intentionally vulnerable local applications, private ranges such as 192.168.56.0/24, 10.0.0.0/24, and 172.16.0.0/16, or systems with written permission. Never publish output from unauthorized targets. Use dummy credentials and synthetic data.

> [!important+] Preserve raw output
>
> Keep the original output file even after parsing. A parser may drop fields that become important later, and reproducibility depends on the raw evidence.

## Common errors and troubleshooting

If the output file is empty, the scan may have found nothing, or `-q` may have been combined with a filter that excluded everything; check the terminal run without `-q`. If the file contains banners, the installed version may not support `-q` in that mode; check help. If a Python parser matches nothing, inspect the exact line format from the installed version, because mode formats differ. See [[Troubleshooting-Gobuster]].

## Advanced: structured integration and detection engineering

For larger workflows, convert output to JSON with a short Python script and feed it to another tool or a dashboard. JSON is easier to merge across modes than plain text because fields are named. Keep the raw text alongside the JSON.

Detection engineering uses saved output to reconstruct a scan for a blue-team exercise. Replaying the paths from an output file against the lab web server generates the same request pattern, which lets a defender test an alert without rerunning the original wordlist. This is a reliable way to compare detection rules.

## Summary

Gobuster writes one result per line to the terminal and optionally to a file with `-o`. Directory results contain a path, status code, and body size; DNS results contain names and optional addresses; vhost results add status and size to the host name. Quiet mode removes banners and progress, and automatic progress suppression applies when output is redirected. Plain text is easy to parse with awk or Python, but the raw output and metadata must be preserved for reproducibility. Keep all output within authorized scope. Continue with [[False-Positives-Gobuster]].

## Output across all modes

The line format depends on the mode because the discovered object differs. Directory mode reports a path, status, and size. DNS mode reports a name, with an optional address when `-i` is used. Vhost mode reports a host name with status and size. Fuzz mode reports the substituted value or resulting request together with status and size. S3, GCS, and TFTP modes report bucket or file names.

A reader parsing output must know which mode produced it. Store the mode in metadata, not only in the command string, so a parser does not guess. A file named `results.txt` is ambiguous; a directory named `dir_pass1` containing `results.txt` and `metadata.txt` is clear.

Illustrative DNS output with addresses:

```text
Found: www.lab.local [192.168.56.10]
Found: dev.lab.local [192.168.56.11]
```

This is illustrative and not a recording of a specific run. An address that falls outside the lab range is out of scope and must not be scanned further.

## Parsing DNS and vhost output

A short regex extracts names from DNS output:

```python
import re
from pathlib import Path

DNS_LINE = re.compile(r"^Found:\s+(\S+)(?:\s+\[(\S+)\])?$")
rows = []
for raw in Path("runs/dns/results.txt").read_text(encoding="utf-8").splitlines():
    match = DNS_LINE.match(raw.strip())
    if match:
        rows.append((match.group(1), match.group(2) or ""))
for name, address in rows:
    print(name, address)
```

The optional group captures an address when `-i` was used. Lines that do not match are ignored, which protects against stray messages. The parser is an educational helper for lab output and should be kept short.

Vhost lines combine a name with status and size, so a parser can reuse the directory pattern with an additional name field. Record the Host header used with each result, because a path found under one virtual host may not exist under another.

## Structured formats and when to use them

Gobuster emits plain text, not JSON or CSV. For larger workflows, converting output to JSON with named fields makes merging across modes easier. A Python script can read parsed rows and write JSON with `json.dump`, keeping the plain text original beside it. JSON is useful when a dashboard or a second tool consumes the data.

Avoid adding format conversion when shell tools suffice. Counting results with `wc -l`, filtering with `grep`, and extracting a field with `awk` are faster and clearer for small lab tasks. Add structured output only when it buys interoperability.

## Metadata content in detail

A metadata file should contain the command, tool version, mode, wordlist path, wordlist hash, timestamp, source address, and target. Include the flags that affect results: threads, timeout, status codes, excluded lengths, extensions, and resolver. A reader comparing two runs needs to know which settings differed.

```bash
{
  echo "tool: $(gobuster version | head -n 1)"
  echo "mode: dir"
  echo "command: gobuster dir -u http://192.168.56.10 -w common.txt -t 15 -q"
  echo "wordlist: common.txt"
  sha256sum /usr/share/seclists/Discovery/Web-Content/common.txt
  echo "source: 192.168.56.20"
  date -u '+%Y-%m-%dT%H:%M:%SZ'
} > runs/pass1/metadata.txt
```

Purpose: record the reproducibility information beside the output. The hash identifies the exact wordlist, which matters because lists change.

## Output hygiene and evidence handling

Result files may contain internal host names and paths. In a real engagement they are sensitive and should be stored in a protected directory. In the lab, synthetic targets keep the risk low. Never paste raw output from an unauthorized target into a shared document.

Hash the output files when the report is issued so a reader can confirm they were not altered. [[Enumeration-Reporting]] describes the evidence format. Preserve the original output even after parsing, because a parser can drop fields that later become important.

## Extended troubleshooting of output

An empty result file usually means the scan found nothing or a filter excluded everything; re-run without `-q` to see status messages. Banners in the file mean quiet mode was not supported in that mode or version. A parser that matches nothing means the format differs from the assumed one; inspect a raw line. Progress that appears in a pipeline is normal on older versions because automatic suppression was added in 3.7.

A file with duplicate lines can result from overlapping runs writing to the same path. Use a fresh output file for each run. A file with partial results can result from an interrupted scan; note the interruption in metadata rather than treating it as complete. [[Troubleshooting-Gobuster]] covers the diagnostic sequence.

## Common mistakes extended

Parsing without knowing the mode produces wrong fields. Discarding raw output after parsing destroys evidence. Omitting the wordlist hash makes a result irreproducible. Treating an empty file as a clean result ignores filters and failures. Assuming all modes share one line format is wrong. Publishing output from an unauthorized scan is unethical.

## Interpreting a complete run

A default terminal run contains a banner, a configuration block, a separator, result lines, and a footer. The configuration block is part of the evidence because it records the threads, wordlist, status codes, and filters. Copy it into the metadata even when the output file contains only results. Without it, a reader cannot tell which settings produced the lines.

A footer reporting completion is useful for classification. An interrupted run has no completion footer, so an output file with results but no footer should be marked partial. A run that reports errors in the status messages should be classified as failed or partial even if it printed results. [[Troubleshooting-Gobuster]] explains the diagnostic steps.

## Joining output across modes

A DNS result name and a vhost result name refer to the same string but were produced by different mechanisms. When joining them in a report, keep the source field so a reader can see which method confirmed each fact. A name found by DNS but not by vhost may not serve a web application; a name found by vhost but not DNS may exist only on the server.

A simple CSV schema with columns `source, name, address, status, size, confidence` supports all modes. Rows that do not apply to a mode can leave fields blank. This is more flexible than mode-specific tables when building a combined inventory.

## Preservation and integrity

Hash the raw output files when the report is issued. A reader can then confirm that an analysis table matches the original evidence. Store the hashes in a manifest alongside the report. [[Enumeration-Reporting]] describes the evidence handling rules, including the requirement not to reproduce sensitive data.

Keep output files in a protected directory. In a lab with synthetic targets this is straightforward, but the habit matters for later authorized work. Do not paste raw output from an unauthorized target into a shared document.

## Final verification of parsed data

After parsing output, compare the parsed row count with the number of non-empty lines in the raw file. A large difference means the parser silently dropped lines, which usually indicates an unexpected format. Inspect the unmatched lines before accepting the table.

Check a few parsed rows against the raw file by hand. Confirm that the status and size values were converted to integers correctly and that paths with unusual characters were not truncated. A parser that works on simple lines can fail on a path containing spaces or parentheses, which is why spot checks matter.

Store the parser script with the evidence. A reader who wants to reproduce the analysis should not have to rewrite it. Record the Python version if the script uses features that differ between releases. [[Scan-Result-Analysis]] applies the same evidence discipline to tool output in general.

## References

- [Gobuster repository and README](https://github.com/OJ/gobuster) — Jordan Drysdale and contributors, current. Accessed 2026-11-25.
- [Gobuster changelog](https://github.com/OJ/gobuster/blob/master/README.md) — Jordan Drysdale and contributors, current. Accessed 2026-11-25.
- [Python re documentation](https://docs.python.org/3/library/re.html) — Python Software Foundation, current. Accessed 2026-11-25.
- [Python csv documentation](https://docs.python.org/3/library/csv.html) — Python Software Foundation, current. Accessed 2026-11-25.
- [Nmap Reference Guide — Output formats](https://nmap.org/book/man-output.html) — Nmap Project, current. Accessed 2026-11-25.
- [MITRE ATT&CK T1083: File and Directory Discovery](https://attack.mitre.org/techniques/T1083/) — MITRE, current. Accessed 2026-11-25.
