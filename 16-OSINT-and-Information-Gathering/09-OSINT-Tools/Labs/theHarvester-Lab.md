---
title: "theHarvester Lab"
aliases:
  - theHarvester Practical
  - Email and Host Harvesting Lab
tags:
  - osint
  - tools
  - lab
  - theharvester
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# theHarvester Lab

> [!info]+ Key idea
>
> In this lab you run theHarvester against a domain you own or control. You learn how an email and host harvesting tool turns public search results into a structured list, and why every result must be recorded and verified before it becomes a finding.

This lab uses only a domain, subdomain, or organisation name that you own or have explicit written permission to test. If you do not own a suitable domain, use a synthetic lab domain such as `osint-lab.example` and the offline dataset in the Python section. Do not point the tool at a third party.

## Objective

By the end of this lab you will be able to do five things. First, install and launch theHarvester inside an isolated environment. Second, run a passive collection against an authorised domain. Third, export the results to a structured file. Fourth, record each result with a source identifier, a timestamp, and a reliability rating. Fifth, separate observed facts from source claims and write one careful analytical assessment.

The lab reinforces the ideas in [[theHarvester]] and connects to [[Source-Documentation]], [[Evidence-Records]], and [[Confidence-Assessment]]. The tool is a collector. It is not an analyst and it is not a verification engine.

> [!warning]+ Boundary
>
> theHarvester queries public search engines and certificate sources. Many of those services rate-limit or forbid automated queries in their terms of service. Use the smallest source set that answers your question, keep one request at a time, and stop if a provider asks you to stop. Never harvest personal email addresses for harassment, spam lists, or identity profiling.

## Difficulty

Beginner to intermediate. You need basic command-line confidence and the ability to read a JSON file. No programming is required for the core exercise. The optional Python section uses standard library modules only.

Estimated time: 60 to 90 minutes, plus any time needed to install the tool.

## Prerequisites

Before you start, confirm all of the following.

1. You have Python 3.9 or newer and `pip` available. theHarvester is a Python application.
2. You have a dedicated virtual machine, container, or research profile that is separate from your personal accounts. See [[Browser-Isolation]] and [[Account-Separation]].
3. You own the target domain, or you hold written authorisation that names the domain and the allowed activity. Keep that record.
4. You have read the scope and authorization guidance in [[Legal-and-Ethical-Boundaries]] and you understand the limit between passive and active collection.
5. You have a notebook or evidence file ready before you run the first command. Recording after the fact is the most common failure.

You do not need API keys for the basic exercise. Some sources inside theHarvester use keys. Leave them unset unless you own a key and accept the provider terms.

## Required Tools

| Tool | Purpose | Notes |
|---|---|---|
| theHarvester | Collect public emails, host names, and related identifiers | Official project: https://github.com/laramies/theHarvester |
| Python 3 with `pip` | Runtime and package installer | Use a virtual environment |
| `git` | Optional clone method | Install from a package manager |
| A text editor | Write source records and notes | Any editor works |
| A terminal | Run commands | Bash, PowerShell, or equivalent |
| Python standard library | Parse and hash results | `json`, `csv`, `hashlib`, `datetime` |

All commands below are for an authorised lab only. Do not adapt them for a system you do not own.

## Environment Setup

Create an isolated workspace so the tool, its logs, and its outputs stay separate from your normal files. The example below uses a Python virtual environment.

```bash
python3 -m venv ~/osint-venv
source ~/osint-venv/bin/activate
python -m pip install --upgrade pip
git clone https://github.com/laramies/theHarvester.git
cd theHarvester
python -m pip install -r requirements.txt
python theHarvester.py --help
```

The first line creates a virtual environment, which is a private folder for Python packages. The `source` line activates it on Linux or macOS. On Windows PowerShell, activation is different:

```powershell
python -m venv C:\osint-venv
C:\osint-venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
git clone https://github.com/laramies/theHarvester.git
cd theHarvester
python -m pip install -r requirements.txt
python theHarvester.py --help
```

The `--help` flag prints the options that this installed version actually supports. Flags and source names change between releases, so always read local help before copying a command from a note. Create an output folder before the scan.

```bash
mkdir -p ~/osint-lab/evidence/theharvester
```

If installation fails, read the error text before trying again. Common causes are an old Python version, a missing compiler for a dependency, or a blocked network. Do not disable security controls to make the tool run.

## Scope and Authorization

Write a short scope statement before collection. It must name four things.

1. The exact target. For this lab, use a domain you own such as `osint-lab.example` or your own registered domain.
2. The allowed activity. Here it is passive collection from public sources through theHarvester.
3. The forbidden activity. No active scanning, no login attempts, no credential testing, no contact with private individuals, and no collection of personal data beyond what is needed for the exercise.
4. The stop condition. Stop if a provider rate-limits, if results include private personal information, or if the authorised domain owner withdraws permission.

> [!important]+ Authorised material only
>
> If your own domain has no public email addresses or subdomains, the lab still works. An empty result is a valid result. You may also use the offline Python example at the end of this lab, which reads a synthetic list and contacts no network service.

Record the authorisation reference in your evidence file. When the target is your own domain, the reference is your ownership. When it belongs to someone else, store the written permission next to your notes.

## Procedure

Follow these steps in order. Do not skip the recording steps.

1. Open your evidence file and write the research question: "Which public email addresses and host names does theHarvester report for my authorised domain?"
2. Record the date and UTC time, your tool version from `theHarvester.py --version` or local help, and the exact domain string.
3. Run the smallest scan first. Choose one source, such as a certificate source, before using a broad source set.
4. Save output in a structured format. JSON or CSV is easier to audit than HTML.
5. Hash the output file immediately and record the digest. See [[Hashing-Collected-Files]].
6. For each result, open the evidence note and create a source record with an identifier, the source that produced it, the UTC observation time, and a reliability rating. See [[Source-Documentation-Reporting]].
7. Try to corroborate at least one host name with an independent source such as public DNS or a certificate record. See [[Corroboration-Reporting]].
8. Write one analytical assessment with an explicit confidence level. State at least one alternative explanation.
9. List limitations, including the fact that theHarvester reports what search providers expose, not everything that exists.
10. Close the lab by removing or archiving outputs according to your retention rule. See [[Data-Retention-OSINT]].

The order matters because analysis performed before recording tends to turn claims into assumed facts.

## Commands and Code

### A minimal first scan

Objective: run one source against your authorised domain and save structured output.

Dependencies: the installed environment from the setup section.

```bash
cd ~/theHarvester
python theHarvester.py -d osint-lab.example -b crtsh -l 50 -f ~/osint-lab/evidence/theharvester/scan_crtsh.json
```

Flag meanings: `-d` names the domain, `-b` selects the data source or a comma-separated source list, `-l` limits the number of results, and `-f` writes the output file. The extension `.json` asks the tool for JSON output in current releases. Always confirm this in local `--help`, because output flags changed across versions.

The expected result is a short run log and one file. If the tool reports no results, that is a valid observation for an owned lab domain. Do not increase the result limit repeatedly to force output.

### A broader second scan

Objective: compare a second source set with the first, still inside scope.

```bash
cd ~/theHarvester
python theHarvester.py -d osint-lab.example -b bing,duckduckgo -l 50 -f ~/osint-lab/evidence/theharvester/scan_engines.json
```

This command uses two search providers. Many providers restrict automated queries. Run it once, not in a loop. If the tool returns an error about a blocked request, record the error as a limitation and stop that source. Do not change your identity to bypass a block. See [[Investigator-OPSEC]] for the difference between privacy and evasion.

### Hash and inventory the outputs

Objective: make the outputs verifiable and tamper-evident.

```bash
cd ~/osint-lab/evidence/theharvester
sha256sum scan_crtsh.json scan_engines.json
```

On Windows PowerShell the equivalent is:

```powershell
Get-FileHash -Algorithm SHA256 .\scan_crtsh.json, .\scan_engines.json
```

Write each digest into your evidence file together with the file name and size. A digest is a short fixed-length value derived from file contents. A later change to the file changes the digest, which alerts you to accidental edits.

### Parse results with Python

Objective: turn the JSON output into a flat list for a source record table.

Dependencies: Python 3.9 or newer, standard library only. The example contacts no network service.

```python
import json
from pathlib import Path

path = Path.home() / "osint-lab" / "evidence" / "theharvester" / "scan_crtsh.json"
data = json.loads(path.read_text(encoding="utf-8"))

hosts = sorted({item["host"] for item in data if isinstance(item, dict) and item.get("host")})
emails = sorted({item["email"] for item in data if isinstance(item, dict) and item.get("email")})

print("HOSTS")
for host in hosts:
    print(host)
print("EMAILS")
for email in emails:
    print(email)
```

Key functions: `json.loads` reads the file into Python objects. The set comprehension removes duplicates. `sorted` gives a stable order. The exact keys in the file depend on the tool version, so inspect the raw JSON first with `python -c "print(open('scan_crtsh.json').read()[:800])"` and adjust the field names. Do not fabricate field names if the file differs.

Input: the JSON file produced by the authorised scan. Output: two lists. Common errors: a file that contains HTML instead of JSON, which means the wrong output flag was used, and an empty list, which is valid. Limit: this script does not verify that a host is live or that an email belongs to the organisation.

## Expected Output

You should have four artefacts.

1. A scope statement with target, activity, forbidden actions, and stop condition.
2. One or two structured output files from theHarvester.
3. An evidence file with a source record for each retained result. A minimal source record uses the fields shown below.
4. A short analytical assessment with a confidence level and at least one alternative explanation.

A source record table should look like this shape. The values are illustrative structure, not captured results.

| Field | Example value shape |
|---|---|
| Source ID | SR-TH-001 |
| Tool and source | theHarvester, certificate source |
| Observed UTC | ISO 8601 timestamp with zone |
| Result type | host name or email address |
| Value | the exact string returned |
| Reliability | high, moderate, low, or unknown |
| Claim or fact | observed fact at collection time |
| Corroboration | independent source ID or none |

Do not copy any illustrative value into a report as if it were real. Real digests, timestamps, and results must come from your own run. All output in this note is labelled illustrative and is NOT_TESTED in this environment.

## Interpretation

Interpretation begins by classifying each statement. theHarvester prints a host name. That printout is an observed fact about what the tool returned at a point in time. It is not proof that the host is live, that it belongs to the target, or that it is important.

A search provider may claim that an email address is associated with a domain. That is a source claim. It becomes a corroborated finding only when an independent source supports the same association. Ten pages that repeat the same press release are one source, not ten. See [[Source-Reliability-Reporting]].

An analytical assessment interprets the pattern. For example: "The domain publishes three host names across two independent public sources. Confidence moderate because all three appear in certificate records, which show issuance and not current service." A reasonable alternative explanation is that some certificates are old or cover hosts that no longer exist.

An unverified assumption would be: "These hosts are probably production servers." There is no evidence for that statement, so it must stay out of the report or be listed as an open question. Keeping the classes separate is the main skill in this lab. See [[Findings-Writing]] and [[Analytical-Assessments]].

## Limitations

The tool reports exposure, not truth. Search indexes are incomplete and personalised. Certificate logs show issued certificates, not live hosts. Results can be stale. Email addresses found in public pages may belong to former staff or to unrelated people who happen to use the same domain string.

Automation creates its own limits. Providers change markup, add rate limits, and block repeated queries. A result that appears today may not appear tomorrow. This is why every record includes a timestamp. See [[URL-and-Timestamp-Records]].

The lab does not test active enumeration. It does not prove ownership. It does not verify that a host responds. It does not collect private data, and you must not extend it to do so.

There is also a privacy limit. Collected email addresses are personal data in many legal systems. Keep only what the question needs, restrict access, and delete on schedule. See [[Metadata-Leakage-OSINT]] and [[Privacy-Protection-OSINT]].

## Cleanup

1. Delete output files that you no longer need, or move them into an access-controlled archive if your retention rule requires keeping them.
2. Remove API keys from environment variables if you added any.
3. Deactivate the virtual environment with `deactivate`.
4. Clear browser history for the research profile if your organisation requires it. Do not delete records that your retention rule says to keep.
5. Mark the lab complete in your notebook and record any errors you hit, so the next run starts with better information.

Do not leave harvested personal email addresses in a shared folder or sync service.

## Review Questions

1. What is the difference between an observed fact and a source claim in this lab? Give one example of each from your own run.
2. Why is a certificate log entry weaker evidence of a live host than a direct DNS answer?
3. Why must two copies of the same press release not be counted as two independent sources?
4. What did you record at the moment of observation that you could not reconstruct later?
5. Which alternative explanation did you consider before writing your assessment?
6. Name one provider term or rate limit that affected your scan and how you responded.
7. What would you change if the target were a domain you did not own?

## References

- [theHarvester project repository](https://github.com/laramies/theHarvester) — laramies. Accessed 2026-11-27.
- [ExifTool](https://exiftool.org/) — Phil Harvey. Accessed 2026-11-27.
- [Google Search Central documentation](https://developers.google.com/search/docs) — Google. Accessed 2026-11-27.
- [RFC 7484 — Finding the Authoritative Registration Data (RDAP) Service](https://www.rfc-editor.org/rfc/rfc7484) — IETF. Accessed 2026-11-27.
- [Certificate Transparency](https://certificate.transparency.dev/) — Certificate Transparency project. Accessed 2026-11-27.
- [Python 3 documentation — json](https://docs.python.org/3/library/json.html) — Python Software Foundation. Accessed 2026-11-27.
- [Python 3 documentation — hashlib](https://docs.python.org/3/library/hashlib.html) — Python Software Foundation. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final) — NIST. Accessed 2026-11-27.
