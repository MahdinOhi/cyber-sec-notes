---
title: "Amass Output Lab"
aliases:
  - Amass Practical
  - Passive Subdomain Enumeration Lab
tags:
  - osint
  - tools
  - lab
  - amass
  - dns
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Amass Output Lab

> [!info]+ Key idea
>
> In this lab you use OWASP Amass in passive mode against a domain you own. You learn how a graph-based enumeration tool collects host names from public records, how to export its output, and how to rate the confidence of each name before you report it.

Amass is a collector of attack-surface data. It does not decide what a result means. The analytical work stays with you. This lab builds on [[Amass-OSINT]] and links to [[Subdomain-Discovery]], [[Certificate-Transparency]], and [[Corroboration-Reporting]].

> [!warning]+ Authorised targets only
>
> Run passive enumeration against a domain you own or one covered by explicit written permission. Do not use active modes, brute-force modes, or wordlists against third parties. Respect provider rate limits and terms of service. Do not use the output to target private individuals.

## Objective

By the end of this lab you will be able to do five things. First, install Amass and confirm its version. Second, run a passive enumeration against an authorised domain. Third, export results in more than one format. Fourth, build a source record table that distinguishes host names seen in certificates from host names seen in DNS. Fifth, write a short confidence assessment for a subset of the results.

The exercise is deliberately passive. A passive query asks third-party services what they already know. It does not send traffic to the target's own systems. That distinction is explained in [[Passive-and-Active-Reconnaissance]].

## Difficulty

Intermediate. You need command-line confidence and a basic understanding of DNS record types such as A, CNAME, and MX. No advanced programming is required for the core exercise. An optional Python section parses the export.

Estimated time: 60 to 90 minutes, plus installation.

## Prerequisites

Confirm the following before you begin.

1. Go is installed if you build from source, or you have a packaged release from the official project. The project is at https://github.com/owasp-amass/amass.
2. You work inside a dedicated virtual machine, container, or research profile.
3. You own the target domain or hold written authorisation that names it.
4. You have read the Amass documentation for your installed version. Commands and flags changed between major releases.
5. You have an evidence file ready to record source, timestamp, and tool version before the first scan.

You do not need API keys for the basic passive exercise. Some data sources have free tiers. Add keys only if you own them and accept the provider terms.

## Required Tools

| Tool | Purpose | Notes |
|---|---|---|
| OWASP Amass | Passive enumeration and attack-surface mapping | https://github.com/owasp-amass/amass |
| Go toolchain | Build from source | Not needed for packaged releases |
| A terminal | Run commands | Bash or PowerShell |
| A text editor | Evidence notes | Any editor works |
| Python 3 standard library | Optional parsing | `json`, `csv`, `hashlib` |

All commands in this lab are for an authorised target only.

## Environment Setup

Install a packaged release from the official project if one exists for your platform. Otherwise build from source. The source method is shown below.

```bash
git clone https://github.com/owasp-amass/amass.git
cd amass
go install ./cmd/amass
amass -version
```

The `go install` line builds the command into your Go bin directory. Make sure that directory is on your path. The `amass -version` line prints the installed version. Record this version in your evidence file because output formats differ between releases.

Create a working folder.

```bash
mkdir -p ~/osint-lab/evidence/amass
```

If you use Amass configuration, keep the file inside this lab folder and do not copy personal credentials into it. See [[Account-Separation]] for why research identities must stay separate.

## Scope and Authorization

Write a scope statement with four parts.

1. Target: the exact domain you own, for example `osint-lab.example`.
2. Activity: passive enumeration through public data sources only.
3. Forbidden activity: active DNS brute forcing, port scanning, web crawling of the target, login attempts, and any contact with private individuals.
4. Stop condition: stop if a source returns personal data you do not need, if a provider blocks you, or if permission is withdrawn.

Confirm that the domain suffix is safe for practice. The `.example` suffix is reserved for documentation and testing. If you use your own registered domain, confirm that you control its DNS.

> [!important]+ Passive means no direct contact
>
> In passive mode Amass asks third-party services for records they already hold. It does not query the target's authoritative name server directly. This keeps the exercise low-impact. If you later add active modes, you must extend the scope and document the change before doing so.

## Procedure

1. Write the research question: "Which host names does Amass report from public records for my authorised domain?"
2. Record UTC time, tool version, and exact domain string.
3. Run passive enumeration with a single domain and a small timeout.
4. Export to two formats, such as text and JSON, so you can compare them.
5. Hash both output files and record the digests.
6. Open the JSON export and list the data source attached to each name if the version provides one.
7. Create a source record for each retained name. Classify each as an observed fact about tool output, not as proof of a live host.
8. Corroborate one name with an independent public source, such as a certificate log query, and record the second source ID.
9. Write one analytical assessment with a confidence level and an alternative explanation.
10. Describe limitations and close the lab with your retention rule.

Keep the evidence file open during the run. Reconstruction after the fact is unreliable.

## Commands and Code

### Passive enumeration with text output

Objective: collect host names from public sources and write a plain text list.

Dependencies: installed Amass and an authorised domain.

```bash
amass enum -passive -d osint-lab.example -o ~/osint-lab/evidence/amass/passive.txt
```

Flag meanings: `enum` runs enumeration, `-passive` restricts collection to third-party sources, `-d` names the domain, and `-o` writes the output file. Some releases use `-dir` to write a folder of files instead. Read `amass enum -h` for your version.

Expected result: a short run log and a file with one host name per line. An empty file is valid for a domain with little public history.

### JSON export for structured records

Objective: keep structured output that preserves more fields.

```bash
amass enum -passive -d osint-lab.example -json ~/osint-lab/evidence/amass/passive.json
```

The `-json` flag writes JSON lines in current releases. Check local help if your version uses a different flag. Do not assume a field name in the JSON until you read one line.

### Inspect one line of the export

Objective: see the real structure before writing a parser.

```bash
head -n 3 ~/osint-lab/evidence/amass/passive.json
```

On Windows PowerShell:

```powershell
Get-Content .\passive.json -TotalCount 3
```

This prints the first three lines. Read them. If the file is empty, record that as the result and move on.

### Hash the outputs

```bash
sha256sum ~/osint-lab/evidence/amass/passive.txt ~/osint-lab/evidence/amass/passive.json
```

Record each digest, file size, and UTC time in your evidence file. A digest lets a reviewer confirm that the file you analysed is the file you collected. See [[Hashing-Collected-Files]].

### Parse the export with Python

Objective: load JSON lines and count names by source if source data exists.

Dependencies: Python 3.9 or newer, standard library only.

```python
import json
from collections import Counter
from pathlib import Path

path = Path.home() / "osint-lab" / "evidence" / "amass" / "passive.json"
records = []
for line in path.read_text(encoding="utf-8").splitlines():
    if line.strip():
        records.append(json.loads(line))

names = sorted({r.get("name") for r in records if r.get("name")})
sources = Counter(r.get("source") for r in records if r.get("source"))

print("unique names:", len(names))
for name in names:
    print(name)
print("sources:", dict(sources))
```

Key functions: `json.loads` converts each line into a dictionary. The set removes duplicate names. `Counter` tallies source values. If the `source` key is absent in your version, the source tally is empty. Adjust the key names after reading actual output. Never invent fields that your file does not contain.

Input: the JSON export from the authorised scan. Output: a unique name list and a source tally. Common errors: empty file, malformed JSON from a partial write, and wrong key names. Limit: a name in the output is a claim from a public source, not proof that the name resolves today.

## Expected Output

You should produce five artefacts.

1. A scope statement and an evidence file with UTC time and tool version.
2. A text export and a JSON export from passive enumeration.
3. Digests for both exports.
4. A source record table with one row per retained host name.
5. One analytical assessment with confidence and an alternative explanation.

The table should use this shape. Values below are illustrative structure, not captured results.

| Field | Meaning |
|---|---|
| Record ID | Stable identifier such as SR-AM-001 |
| Name | Exact host string from the export |
| Source type | certificate log, passive DNS, or unknown |
| Observed UTC | When you saw the record |
| Reliability | high, moderate, low, or unknown |
| Status | observed tool output |
| Corroboration | second source ID or none |
| Note | any limitation for this row |

All example output in this lab is illustrative and NOT_TESTED in this environment. Real digests and values must come from your run.

## Interpretation

Start with the evidence classes defined in [[Evidence-Records]]. A line in the Amass export is an observed fact about what the tool returned. The host name itself is a source claim from a third-party service. Amass is a relay, so you must look through it to the underlying source when you can.

A corroborated finding requires two independent sources. A certificate log and a passive DNS record are independent if they come from different operators. Several exports of the same certificate log are not independent. See [[Corroboration-Reporting]].

An analytical assessment might say: "Four host names appear in two independent public sources. Confidence moderate because certificate records show issuance and not current service." An alternative explanation is that some names were used historically and then abandoned.

An unverified assumption would be: "These are all web servers." Nothing in passive output proves a service type. Keep that statement out of the report or place it in an open questions list. See [[Findings-Writing]] and [[Analytical-Assessments]].

## Limitations

Passive enumeration inherits every weakness of its sources. Certificate logs show issued certificates, not live hosts. Passive DNS shows names that others queried, not a complete zone. Search-based sources are incomplete and may be personalised. Some sources redact or delay data.

Amass output can contain stale names. It can also miss names that have never appeared in a public record. An empty result does not prove that no subdomains exist. See [[OSINT-Limitations]].

The lab does not test active enumeration, zone transfer, or web crawling. Those methods can touch the target and need separate authorisation. The lab does not identify people and must not be extended to do so.

Automation adds risk. Repeated queries can exhaust free tiers or violate terms. One run with a small scope is enough for learning.

## Cleanup

1. Move outputs into an access-controlled archive or delete them per your retention rule.
2. Remove any API keys from the lab configuration file and from environment variables.
3. Delete temporary copies from shared folders or sync services.
4. Close the research browser profile if you opened one.
5. Record errors and version-specific surprises in your notebook for the next run.

## Review Questions

1. What does passive mode avoid that active mode does not?
2. Why is a host name in an Amass export a claim rather than proof of a live host?
3. Which two source types would count as independent corroboration for one name?
4. What did you record before the scan that you could not recover afterwards?
5. How does a certificate log entry differ from a DNS answer in what it proves?
6. What alternative explanation did you write for your assessment?
7. Why must you read local help before copying a command from a note?

## References

- [OWASP Amass project repository](https://github.com/owasp-amass/amass) — OWASP Amass Project. Accessed 2026-11-27.
- [OWASP Amass project page](https://owasp.org/www-project-amass/) — OWASP. Accessed 2026-11-27.
- [RFC 1035 — Domain names — implementation and specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF. Accessed 2026-11-27.
- [Certificate Transparency](https://certificate.transparency.dev/) — Certificate Transparency project. Accessed 2026-11-27.
- [Google Search Central documentation](https://developers.google.com/search/docs) — Google. Accessed 2026-11-27.
- [Python 3 documentation — json](https://docs.python.org/3/library/json.html) — Python Software Foundation. Accessed 2026-11-27.
- [Python 3 documentation — hashlib](https://docs.python.org/3/library/hashlib.html) — Python Software Foundation. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final) — NIST. Accessed 2026-11-27.
