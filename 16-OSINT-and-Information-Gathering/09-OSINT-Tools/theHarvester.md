---
title: theHarvester
aliases:
  - theHarvester OSINT Tool
tags:
  - osint
  - tools
  - discovery
  - email
type: tool
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# theHarvester

> [!info]+ Key idea
>
> theHarvester gathers public information about a domain or organisation from search engines, certificate logs, DNS datasets, code repositories, and other providers. It returns hostnames, email addresses, IP addresses, and other evidence. Use it only for targets you own or are explicitly authorised to test.

This note describes the current tool as documented in the official repository. Older tutorials differ sharply from current usage. Always check `theHarvester -h` in the installed version.

## Purpose and Use Cases

### What the tool does

theHarvester is an open-source reconnaissance tool. It queries many public data providers and normalises the results. It can return subdomains, email addresses, IP addresses, URLs, ASNs, people, breaches, and structured evidence from optional actions.

The tool is used in the early reconnaissance stage of an authorised security assessment. It helps a defender or authorised tester learn what public information exists about a domain. It does not exploit a system.

### Typical use cases

- Find public hostnames for an owned domain before an audit.
- Find public email addresses published for an organisation.
- Collect certificate transparency results for a domain.
- Save repeatable evidence for a report.
- Compare two runs to see which hostnames changed.

> [!warning]+ Boundary
>
> Run the tool only against targets you own or have explicit permission to test. A discovered related hostname does not expand authorisation. `www.example.test` and `example.test` are different targets unless both are in scope.

### Maintenance status at a glance

The official repository documents Python 3.14 and `uv`, a source catalogue with 67 discovery sources, a local web interface named HarvestView, and a REST API. This is an actively developed tool. See `[[Tool-Maintenance-Status]]` for the recording method.

## Features

### Source catalogue

The tool selects sources by name or by capability. Documented capability selectors include `subdomains`, `emails`, `ips`, `asns`, `urls`, `people`, and `breaches`. The selector `all` runs every catalogued P0 passive source.

Documented sources include `crtsh`, `certspotter`, `commoncrawl`, `duckduckgo`, `gitlab`, `otx`, `rapiddns`, `urlscan`, `waybackarchive`, `shodanct`, and many others. Some need an API key, and some work without one. The source inventory in the repository is the authority.

### Activity classes

The repository defines three classes that describe network behaviour, not importance or confidence.

| Class | Network behaviour | Examples |
|---|---|---|
| P0 | Queries an existing provider without directing traffic at the target | Search, certificate transparency, code, passive DNS |
| P1 | Queries DNS about authorised names or addresses | Resolution, brute force, reverse lookup |
| P2 | Contacts a target endpoint directly | HTTP, TLS, screenshots, takeover checks |

P1 and P2 activity runs only when the operator selects it. This design helps keep a passive engagement passive by default.

### Interfaces

- A command-line interface for one-off work and shell workflows.
- HarvestView, a local browser interface for run history and evidence review.
- A REST API for authenticated local automation.

All three share one engine and one evidence model. This matters because a run started in the browser has the same record structure as a run started in the shell.

### Output formats

The `-f NAME` option writes `NAME.jsonl`, `NAME.json`, and `NAME.xml`. JSONL is the primary format for automation. Completed runs are also stored in a local SQLite evidence store. JSON and XML are compatibility reports and carry less provenance.

## Architecture and Working Method

### The finite-run engine

A run has a target, a source list, limits, and actions. The engine starts the selected producers, collects their findings, normalises each finding into a result type, and records an outcome for each producer. The run ends when all producers finish or are cancelled.

This is a finite model. It does not run forever in the background. Schedules in HarvestView create separate finite runs.

### Source states and evidence states

The tool reports control flow, evidence quality, and producer outcomes separately.

- Run lifecycle: queued, running, cancelling, cancelled, completed, failed.
- Terminal evidence: complete, partial, failed.
- Source or action outcome: completed, partial, failed, rate-limited, skipped.

A completed source with zero results is not the same as a partial or failed source. A cancelled or failed run can still retain useful evidence. Read the outcome and stop reason before treating absence as a finding.

```mermaid
flowchart TD
  A["Operator defines target and scope"] --> B["Select P0 sources"]
  B --> C["Engine runs producers"]
  C --> D["Normalise findings by type"]
  D --> E["Record source outcomes"]
  E --> F["Write JSONL and compatibility reports"]
  F --> G["Operator reviews evidence and stop reasons"]
```

The last step is human. The tool records outcomes. The operator decides what those outcomes mean for the engagement.

### Normalised results

Each finding carries a type and a value. Documented types include hostname, email, ip, asn, url, person, and breach. The JSONL summary line records counts, timestamps, run status, and producer outcomes. Later lines record one finding each with source provenance.

Structured types such as person and recursive DNS values contain JSON strings. They need a second parsing step. This is covered in the official output guide.

### Local data and credentials

On first use, the tool creates configuration under `~/.theHarvester/`. `api-keys.yaml` stores provider keys. `proxies.yaml` configures HTTP and SOCKS5 proxies. Completed runs are stored in `~/.local/share/theHarvester/stash.sqlite`.

Never commit populated configuration files, API keys, account details, or provider responses. Keep report files and screenshots out of source control.

## Installation and Dependencies

### Documented installation

The current repository requires Python 3.14 and `uv`. The `.python-version` file lets `uv` select the version automatically.

```bash
git clone https://github.com/laramies/theHarvester.git
cd theHarvester
uv sync
uv run theHarvester -h
```

`git clone` fetches the source. `uv sync` creates the environment from the lock file. `uv run` executes the tool inside that environment. Expected output of `-h` is the current option list. Record the version shown.

### Dependencies

- Python 3.14 as declared by the project.
- `uv` for environment and dependency management.
- Provider API keys only for sources that require them.
- `jq` is useful for parsing JSONL but is not required.

Docker Compose is documented for a local service deployment. The service runs as an unprivileged user and binds to host loopback. It reads an operator key from a file secret. Use it only on a local machine with appropriate controls.

### Common installation errors

- A Python version mismatch. Use `uv sync` rather than a system Python.
- A missing provider key. The source outcome will report the failure.
- A network restriction. P0 sources still need access to their providers.

## Basic Usage

Begin with a bounded P0 run against a domain you own:

```bash
uv run theHarvester -d example.com -b crtsh,certspotter
```

The `-d` option names the target domain. The `-b` option selects sources. This command uses two passive sources that need no API key. Expected output is a terminal report with one line per source outcome and retained findings.

Add a third source:

```bash
uv run theHarvester -d example.com -b crtsh,certspotter,commoncrawl
```

Three discovery sources run at once by default. Use `-j` or `--source-workers` to change the worker count.

Save evidence:

```bash
uv run theHarvester -d example.com -b crtsh,certspotter -f report
```

Expected files are `report.jsonl`, `report.json`, and `report.xml`. Use JSONL for review and automation.

## Commands and Options

The following options are documented in the official README. Confirm them with `uv run theHarvester -h` because the project develops quickly.

| Option | Purpose |
|---|---|
| `-d DOMAIN` | Set the target domain. |
| `-b SELECTION` | Select sources or capability groups. |
| `-f NAME` | Write result files with this base name. |
| `-j`, `--source-workers` | Set the number of source workers. |
| `--limit 0` | Remove the shared per-source result cap and local page ceilings. |
| `--no-hosts` | Skip hostname-only sources and omit hostname results. |
| `-r` | Resolve discovered hosts. This is P1 activity. |
| `-c` | DNS brute force. This is P1 activity. |
| `-n` | Reverse DNS. This is P1 activity. |
| `-a` | API path scanning. This is P2 activity. |
| `-t` | Takeover checks. This is P2 activity. |
| `--screenshot` | Capture screenshots. This is P2 activity. |
| `-p` | Enable proxy mode from `proxies.yaml`. |
| `-s`, `--shodan` | Shodan host enrichment action. |

Capability selectors form a union. They choose which sources run without discarding other result types returned by those sources.

Examples from the official documentation:

```bash
uv run theHarvester -d example.com -b subdomains
uv run theHarvester -d example.com -b emails,urls,certspotter
uv run theHarvester -d example.com -b emails,ips,urls --no-hosts -f non-host-results
uv run theHarvester -d example.com -b jsmon -l 100
```

The last command sets a per-source limit of 100. Use `-l 0` to follow all pages reported by that source without a local cap. Provider quotas and runtime safeguards still apply.

## Output Interpretation

### Reading JSONL

The first line is a summary. Later lines are findings. The official documentation provides `jq` examples:

```bash
jq -r 'select(.type == "hostname") | .value' report.jsonl
jq -r 'select(.type == "ip") | .value' report.jsonl
jq -c 'select(.type == "person") | .value | fromjson' report.jsonl
```

`select` filters by type. `.value` prints the finding. `fromjson` parses structured values. Expected output is one value per line. Common errors: a missing `jq` installation; a file path with spaces. Limits: an empty result means no finding of that type was retained, not that none exists.

### Reading outcomes

Read three layers in order. First, was the run completed or cancelled? Second, is the retained evidence complete or partial? Third, what did each source report? A rate-limited source is a gap in coverage. Write that gap in the report.

### From findings to claims

A hostname is an observation from a provider. It is not proof that the host is live or controlled by the target. A takeover indicator is evidence for review, not proof that a resource can be claimed. Corroborate with DNS and certificate data before writing a stronger claim. See `[[DNS-Utilities-OSINT]]` and `[[Amass-OSINT]]`.

## Recommended Workflow

1. Record the exact target and activity the engagement authorises.
2. Start with a bounded P0 run using sources that need no key.
3. Inspect every source outcome, including zero-result and partial sources.
4. Add only the P1 or P2 actions authorised for that target.
5. Review findings, retained DNS evidence, stop reasons, and artifacts together.
6. Export JSONL and keep the run identifier in the report.
7. Compare finalized runs that use matching targets, source lists, limits, and time windows.
8. Pause or delete schedules when authorisation ends.

This workflow comes from the official repository's engagement guidance. It keeps scope visible at every step.

## Limitations

- Results depend on provider coverage and API keys.
- A source can fail or be rate-limited without invalidating other results.
- JSON and XML reports do not carry the full provenance available in JSONL and SQLite.
- Screenshots can contain login pages and internal names.
- A discovered related hostname does not expand authorisation.
- P1 and P2 actions require explicit selection and explicit permission.
- The tool changes quickly. Old commands from tutorials may no longer work.

## Privacy, Legal and Ethical Notes

Use owned or authorised domains. Do not run the tool against private individuals or unrelated organisations. Provider queries may send the target string to third parties even in P0 mode. Check each provider's terms.

Treat collected OSINT as potentially sensitive. Keep report files, screenshots, and the local database out of source control. Share them only inside the authorised engagement. Never commit populated `api-keys.yaml`. Use proxy mode only with proper authorisation and configuration. [[Operational-Security-OSINT]] and [[Privacy-Protection-OSINT]] give the broader practice. [[Tool-Limits-and-API-Costs]] explains quota and cost tracking.

## Common Mistakes

- Using a tutorial written for an older version.
- Selecting P1 or P2 actions without scope.
- Treating a zero-result completed source as a failed source.
- Treating a hostname as proof of ownership.
- Committing a populated configuration file.
- Ignoring stop reasons in the summary line.
- Expanding the target list from discovered hostnames without permission.

## Version Context and Why Tutorials Diverge

Older theHarvester tutorials describe a simpler tool. They show a short list of search engines, a single output file, and a flag set that does not match the current release. The current repository describes Python 3.14 with `uv`, dozens of discovery sources, capability selectors, three interfaces, and an evidence model with source outcomes. Both descriptions can be correct for their time. Only the current one is safe to use.

A practical rule is to treat the installed help output as the authority. Run `uv run theHarvester -h` and compare it with any guide before copying a command. Record the version. If a command fails, check whether it belongs to an older major version. This habit also applies to the other tools in this module. [[Tool-Maintenance-Status]] gives the record format.

## Worked Self-Audit Walkthrough

Objective: run a bounded, passive inventory of a domain you own.

1. Write the domain and confirm ownership.
2. Install from source with `uv sync` and record the version.
3. Run `uv run theHarvester -d <owned-domain> -b crtsh,certspotter` with no active actions.
4. Save the terminal output and the JSONL report.
5. Read the summary line. Note each source outcome and stop reason.
6. Extract hostnames with `jq` and compare them with your DNS zone file.
7. Write one finding about agreement and one about gaps.
8. Delete the report when the audit is complete if policy requires it.

Expected output is a JSONL file and a short comparison note. No captured output is included here because it would be fabricated. The domain placeholder is not a real target. Use a domain you control.

## Comparing theHarvester with Amass and SpiderFoot

| Question | theHarvester | Amass | SpiderFoot |
|---|---|---|---|
| Primary strength | Broad public source aggregation | Asset graph and subdomain discovery | Automated modular collection |
| Default interface | CLI | CLI | Web UI and CLI |
| Evidence model | Per-source outcomes and stop reasons | Graph assets and relationships | SQLite findings and correlations |
| Active actions | Explicit P1 and P2 selection | Explicit active methods | Module dependent |
| Learning curve | Moderate | Moderate to high | Moderate |

The tools answer different questions. theHarvester is a good first pass for public aggregation. `[[Amass-OSINT]]` builds a relationship map. `[[SpiderFoot]]` automates a broad scan with many modules. A mature workflow uses several tools and records what each one contributed. [[Data-Correlation]] explains how to combine results without treating copies as independent evidence.

## Self-Check Questions

1. Which sources did you select and why?
2. Did any source report a partial outcome?
3. What did the stop reason say?
4. Which result types appeared in the JSONL file?
5. Why did you avoid P1 and P2 actions in the first run?
6. How did you corroborate an important hostname?
7. What did you record about the tool version?


## Key Takeaways

1. theHarvester is an actively developed, source-driven discovery tool.
2. P0, P1, and P2 describe network behaviour, not confidence.
3. JSONL is the primary evidence format; read outcomes and stop reasons.
4. Start passive and add active actions only with explicit scope.
5. Keep keys, reports, and screenshots out of source control.

## References

- [theHarvester repository and README](https://github.com/laramies/theHarvester) — project maintainers. Accessed 2026-11-27.
- [theHarvester documentation directory](https://github.com/laramies/theHarvester/tree/master/docs) — project maintainers. Accessed 2026-11-27.
- [uv documentation](https://docs.astral.sh/uv/) — Astral. Accessed 2026-11-27.
- [OWASP Amass project](https://github.com/owasp-amass/amass) — OWASP Amass. Accessed 2026-11-27.
- [RFC 3912 — WHOIS Protocol Specification](https://www.rfc-editor.org/rfc/rfc3912) — IETF. Accessed 2026-11-27.
- [RFC 7484 — RDAP](https://www.rfc-editor.org/rfc/rfc7484) — IETF. Accessed 2026-11-27.
- [Certificate Transparency](https://certificate.transparency.dev/) — CT project. Accessed 2026-11-27.
