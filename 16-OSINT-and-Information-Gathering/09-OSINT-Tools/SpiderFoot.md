---
title: SpiderFoot
aliases:
  - SpiderFoot OSINT Automation
tags:
  - osint
  - tools
  - automation
  - threat-intel
type: tool
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# SpiderFoot

> [!info]+ Key idea
>
> SpiderFoot automates open-source intelligence collection with more than 200 modules. It offers a local web interface and a command-line interface, a SQLite store, and export formats. Use it on owned or authorised targets and watch the cost of modules that need API keys.

This note describes the open-source SpiderFoot project. A separate commercial product, SpiderFoot HX, is mentioned only to keep the distinction clear.

## Purpose and Use Cases

### What the tool does

SpiderFoot automates OSINT collection and correlation. The project describes more than 200 modules that feed each other in a publisher and subscriber model. One module finds a hostname, another resolves it, and a third queries a reputation source. Findings are stored in SQLite and can be exported.

The tool can be used offensively in an authorised red team exercise or defensively to learn what an organisation exposes. It can target a domain, subdomain, hostname, network subnet, ASN, email address, phone number, username, person's name, or cryptocurrency address. This note discusses only domain and hostname work on owned targets.

### Typical use cases

- Gather public information about an owned domain in one run.
- See which third-party sources hold data about the domain.
- Run a correlation rule set over collected data.
- Export results as CSV, JSON, or GEXF for a report.
- Use the local web interface to explore relationships.

> [!warning]+ Boundary
>
> Some modules perform direct interaction, scraping, or scanning. Select only modules that match the engagement scope. Do not target private individuals or unrelated organisations.

### Maintenance status at a glance

The repository states that SpiderFoot has been actively developed since 2012. It is Python 3 based and MIT licensed. The stable packaged release documented in the README is version 4.0. See `[[Tool-Maintenance-Status]]`.

## Features

### Module system

The README lists module categories such as DNS, certificate transparency, web archives, reputation, geolocation, social media, and file metadata analysis. Many modules need no API key. Others use a free tier or a paid API.

Examples documented in the README include Certificate Transparency via crt.sh, Archive.org, OpenStreetMap, Censys, SHODAN, GreyNoise, VirusTotal, and a file metadata extractor. The module list changes, so check the installed version.

### Correlation engine

Version 4.0 introduced a YAML-configurable correlation engine with 37 pre-defined rules. Rules describe relationships between findings. A correlation can turn two separate observations into a supported link, such as two hostnames sharing a certificate. Correlation is a lead for review, not proof.

### Interfaces and storage

- An embedded web server with a browser interface.
- A command-line interface for scripted runs.
- SQLite back-end for custom queries.
- CSV, JSON, and GEXF export.
- API key import and export.
- Visualisations of relationships.

### Commercial variant

SpiderFoot HX is a separate cloud-based commercial product with attack surface monitoring, multi-user collaboration, a REST API, and support. The open-source tool does not include those hosted features. When reading documentation, check whether it describes the open-source project or HX.

## Architecture and Working Method

### Publisher and subscriber flow

A scan starts with a target. Modules subscribe to event types. When one module produces an event, other modules that subscribe to that type run. For example, a DNS resolver may publish an address, which then triggers a reverse lookup module.

```mermaid
flowchart TD
  A["Operator defines target"] --> B["Initial modules collect data"]
  B --> C["Events published to the bus"]
  C --> D["Subscriber modules process events"]
  D --> E["New events published"]
  E --> C
  D --> F["SQLite store"]
  F --> G["Correlation rules"]
  G --> H["Export and review"]
```

The loop between events and subscriber modules explains why a scan can grow quickly. A small starting target can produce many findings. Bound the scan and review the module list before running it.

### Storage and evidence

Findings are stored in a local SQLite database. Exports can be made in several formats. Keep the database with the scan settings so a reviewer knows which modules ran. API keys can be exported separately; protect that file.

### Web server binding

The documented local startup command binds the web server to `127.0.0.1` on port 5001. Loopback binding keeps the interface on the local machine. Do not expose it to a network unless the deployment is designed and secured for that purpose.

## Installation and Dependencies

### Stable build

The README documents a packaged release installation:

```bash
wget https://github.com/smicallef/spiderfoot/archive/v4.0.tar.gz
tar zxvf v4.0.tar.gz
cd spiderfoot-4.0
pip3 install -r requirements.txt
python3 ./sf.py -l 127.0.0.1:5001
```

`wget` downloads the release archive. `tar` extracts it. `pip3 install -r requirements.txt` installs Python libraries. The final command starts the web interface on loopback. Expected output is a startup message and an address to open in a browser.

### Development build

```bash
git clone https://github.com/smicallef/spiderfoot.git
cd spiderfoot
pip3 install -r requirements.txt
python3 ./sf.py -l 127.0.0.1:5001
```

The maintainers recommend a packaged release rather than the master branch for normal use, because master can contain untested features.

### Dependencies

- Python 3.7 or newer as documented by the project.
- Python libraries from `requirements.txt`.
- Optional API keys for tiered modules.
- Optional Docker for container deployment.
- Optional external tools for modules that call them.

### Common installation errors

- An old Python version.
- A failed dependency install due to a missing build tool.
- Port 5001 already in use.
- A module failing because its API key is absent. Record the failure instead of ignoring it.

## Basic Usage

Start the web interface:

```bash
python3 ./sf.py -l 127.0.0.1:5001
```

Then open the displayed loopback address in a browser. Create a scan for a domain you own. Select a bounded module set for the first run. Review the results table and the module outcomes.

The repository includes `sfcli.py`, a command-line entry point. Use its help output to see current options before scripting a scan:

```bash
python3 ./sfcli.py -h
```

Expected output is the current option list. Do not invent flags from older tutorials.

## Commands and Options

| Command or setting | Purpose |
|---|---|
| `python3 ./sf.py -l 127.0.0.1:5001` | Start the local web interface. |
| `python3 ./sfcli.py -h` | Show current CLI options. |
| Target type | Choose domain, hostname, IP, network, ASN, or other supported type. |
| Module selection | Choose which data sources and actions run. |
| Correlation rules | Enable the YAML rule set on collected findings. |
| Export | Write CSV, JSON, or GEXF files. |
| API key import and export | Move credentials into or out of the local instance carefully. |

The exact option names for CLI scans depend on the installed version. The help command is the authority.

## Output Interpretation

### Reading scan results

Results are grouped by type. A hostname, an address, an email address, or a URL is a finding with a source module. Record the module name with each important finding. Two findings from the same module are not independent corroboration.

### Reading module outcomes

A module may return no data because the target has no exposure, because the provider has no record, or because a key is missing. Distinguish these cases in the notes. A failed module is a coverage gap.

### Correlation output

A correlation rule highlights a relationship. Open the underlying findings before writing it up. A shared IP address can mean shared hosting, not shared ownership. A shared certificate can cover many unrelated hostnames from a large provider.

### Export files

CSV is useful for a table in a report. JSON is useful for further processing. GEXF is a graph exchange format for visualisation. Keep the scan settings with the export so the module list is known.

## Recommended Workflow

1. Confirm the target is owned or authorised.
2. Install a stable release and record the version.
3. Start the interface on loopback.
4. Select a bounded set of passive modules for the first scan.
5. Run the scan and record module failures.
6. Review findings and open the source behind each important item.
7. Run correlation rules and treat results as leads.
8. Export CSV or JSON with the scan settings.
9. Remove API keys and data when the engagement ends.

## Limitations

- A large module list can produce a large amount of data quickly.
- Many modules depend on third-party APIs and quotas.
- Some modules scrape or scan and may be outside scope.
- Correlation results are leads, not proof.
- Results can include historical data.
- The master branch may be less stable than a release.
- The open-source edition differs from SpiderFoot HX.

## Privacy, Legal and Ethical Notes

Use owned or authorised targets. Do not scan private individuals. Some modules contact third-party services and some may contact the target. Check module descriptions and engagement scope before enabling them. Respect rate limits and provider terms.

Store API keys in the local instance and protect the export file. Keep the SQLite database in an access-controlled location. Do not publish raw scan data that contains personal information. [[Tool-Limits-and-API-Costs]] explains quota and cost decisions. [[Privacy-Protection-OSINT]] explains data minimisation.

## Common Mistakes

- Enabling every module for a first scan.
- Treating a correlation as proof of ownership.
- Ignoring missing API keys in module outcomes.
- Exposing the web interface to a network.
- Confusing open-source SpiderFoot with SpiderFoot HX.
- Exporting results without recording the module list.

## Project Background and Editions

SpiderFoot has been developed since 2012 and is written in Python. The open-source project is MIT licensed. A separate commercial product, SpiderFoot HX, adds hosted monitoring, collaboration, and API features. Documentation can mix the two. Before following a guide, check whether it describes the open-source tool or HX.

Version 4 introduced a YAML-configurable correlation engine with 37 rules. The README recommends a packaged release for normal use because the development branch can contain untested modules. Record the version used in any lab note. A result from version 4 may differ from a result from an older release.

## Worked Self-Audit Scan

Objective: run a bounded scan against a domain you own.

1. Confirm ownership and write the target in the lab notes.
2. Install a stable release and the Python dependencies.
3. Start the web interface on `127.0.0.1:5001`.
4. Create a scan for the owned domain.
5. Select a small module set: DNS, certificate transparency, and an archive module.
6. Run the scan and record module outcomes.
7. Open the source behind two findings and record the addresses.
8. Run the correlation rules and mark each result as a lead.
9. Export JSON and keep the module list with it.

Expected output is a scan result table and a short source record. No captured output is included here. Live results depend on current third-party data. Do not select scanning or scraping modules for this first exercise.

## Module Selection Strategy

When to add a module:

- Add a module when it answers a question already written in the plan.
- Add a module when a previous finding leaves a specific gap.
- Avoid a module whose description mentions direct interaction unless the scope allows it.
- Avoid a module that needs a paid API for a learning exercise.
- Record why each module was selected.

A small module set is easier to audit. It also makes failures easier to understand. If a module returns no data, check whether it needs a key or whether the provider has no record. A missing key is a coverage gap, not a clean result. [[Tool-Limits-and-API-Costs]] explains cost decisions.

## Reading Correlations Carefully

A correlation rule joins two findings. It does not prove that the underlying entities are the same organisation. Shared addresses, shared certificates, and shared analytics identifiers are common on the public web. Open both findings and check their sources. Write the correlation as a lead with a confidence word. [[Data-Correlation]] gives the shared method for combining observations.

## Self-Check Questions

1. Which SpiderFoot edition did you read about?
2. What version did you install?
3. Which modules did you select and why?
4. Which module failed or returned no data?
5. How did you treat a correlation result?
6. Why did the interface stay on loopback?
7. What did you export with the results?


## Additional Notes and Practice

A scan is a set of choices. The target, the module list, the API keys, and the limits all shape the result. Record them together. A JSON export without the module list is hard to interpret. A reviewer cannot tell whether a source was not queried or queried with no result. A short settings note prevents that ambiguity.

Modules can produce data about people as a side effect of domain collection. A name extracted from a public page is not a target. Do not add it as a new scan target. Delete the record if it is outside the question. This rule keeps a domain audit from becoming a person investigation. [[Ethical-Boundaries-Social]] explains the boundary.

The correlation engine is useful for triage. It can suggest which findings deserve attention. It cannot decide which findings are true. Open the underlying records and record their sources. A shared address between two hostnames is a common occurrence on the public web. Write it as a lead with a confidence word. [[Data-Correlation]] gives the shared method.

Practice task: run a scan with three modules on a domain you own. Export JSON and write a settings note. Choose one correlation result and trace it back to two source records. Write one sentence about agreement and one about why the correlation is not proof. [[theHarvester]] can be used as a second source.


## Closing Practice Notes

A scan is the sum of its settings. Target, modules, keys, and limits all shape the result. Write them together. A JSON export without the module list leaves a reviewer unable to tell whether a source was skipped or returned nothing. [[Source-Documentation]] gives a fuller record format.

Modules can surface personal information as a side effect. A name found on a public page is not a new target. Do not add it to the scan. Delete it from the working notes if it is outside the question. [[Ethical-Boundaries-Social]] explains the boundary.

Correlations are leads. They join findings that share a property. Shared hosting and large certificates are common. Open the underlying records and write a confidence word. [[Data-Correlation]] explains the shared method. Re-check the project status with `[[Tool-Maintenance-Status]]`.

| Setting | Why it matters |
|---|---|
| Target | Defines scope |
| Module list | Defines coverage |
| API keys | Defines which sources can run |
| Export format | Defines what a reviewer can check |

Practice task: run three modules on an owned domain. Export JSON with a settings note. Trace one correlation back to two source records. Write one sentence on agreement and one on why the correlation is not proof.


## Key Takeaways

1. SpiderFoot automates collection with a large module catalogue.
2. Modules publish events that trigger other modules.
3. Start with a bounded passive module set on an owned target.
4. Treat correlations as leads and record module failures.
5. Keep the interface on loopback and protect API keys.

## References

- [SpiderFoot repository and README](https://github.com/smicallef/spiderfoot) — project maintainers. Accessed 2026-11-27.
- [SpiderFoot documentation](https://www.spiderfoot.net/documentation/) — SpiderFoot. Accessed 2026-11-27.
- [SpiderFoot release archive v4.0](https://github.com/smicallef/spiderfoot/archive/v4.0.tar.gz) — project maintainers. Accessed 2026-11-27.
- [OWASP Amass project](https://github.com/owasp-amass/amass) — OWASP Amass. Accessed 2026-11-27.
- [Shodan Help Center](https://help.shodan.io/) — Shodan. Accessed 2026-11-27.
- [RFC 1035 — Domain names](https://www.rfc-editor.org/rfc/rfc1035) — IETF. Accessed 2026-11-27.
- [Certificate Transparency](https://certificate.transparency.dev/) — CT project. Accessed 2026-11-27.
