---
title: Shodan
aliases:
  - Shodan Search Engine
  - Shodan CLI
tags:
  - osint
  - tools
  - ip
  - commercial
type: tool
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Shodan

> [!info]+ Key idea
>
> Shodan is a commercial search engine for internet-connected devices. It indexes service banners rather than web pages. Use it on owned address space or within an authorised engagement, and treat a banner as an observation with a collection date.

This note explains Shodan's data model, search filters, and CLI basics. It does not provide queries designed to find vulnerable third-party systems.

## Purpose and Use Cases

### What the tool does

Shodan collects information from internet services and stores it in records called banners. A banner can contain the service response, an IP address, a port, an organisation, and a location. The Shodan Help Center describes the banner as the fundamental unit of data that Shodan gathers.

The search engine is accessible through a website, a command-line interface, and an API. Many functions need an account and credits.

### Safe use cases

- Check which services of an owned public address are visible.
- Find public assets of an owned domain through hostname filters.
- Track changes in an owned address range over time.
- Correlate a discovered address with other public records.

> [!warning]+ Boundary
>
> Do not use Shodan to locate or target vulnerable third-party systems. Do not interact with discovered hosts outside scope. A banner is a historical observation, not a current state. See `[[Reputation-vs-Proof]]`.

### Maintenance status at a glance

Shodan is an actively maintained commercial service with a help centre, CLI, and API. Check current pricing and API terms before automation. See `[[Tool-Limits-and-API-Costs]]`.

## Features

### Banner data

The documented example banner includes fields such as `data`, `ip_str`, `port`, `org`, and `location.country_code`. Real banners contain many more properties. The `data` field is the main response from the service.

### Search filters

By default, Shodan searches the `data` field. Filters target other fields. The documented format is `filtername:value` with no space. If the value contains spaces, wrap it in quotes.

Documented examples include `country:SG` and `org:"SingTel Mobile"`. Filters can be combined. The help centre explains that the filter design reduces false positives, such as matching the city named Apache instead of the web server software.

### Interfaces

- A public website with saved searches and shared queries.
- A command-line interface installed with the Python library.
- A developer API for automation.
- Monitor features for owned networks.
- Bulk data products.

This note covers passive search and lookup only. It does not cover on-demand scanning.

## Architecture and Working Method

### Collection and indexing

Shodan's crawlers contact internet services and record their responses. Those responses become banners in the index. The index has a time dimension, so an observed service may no longer exist. A search result is a record of what the crawler saw.

```mermaid
flowchart TD
  A["Shodan crawler observes a service"] --> B["Service response stored as a banner"]
  B --> C["Banner indexed with filters"]
  C --> D["Operator queries with terms and filters"]
  D --> E["Results returned as banners"]
  E --> F["Operator reads values and observation times"]
  F --> G["Operator corroborates with owned records"]
```

The last step matters. A banner supports an asset inventory. It does not prove current exposure or ownership.

### Query construction

Start broad, then add filters. A term searches the banner `data` field. A filter narrows by a specific property. Use quoted values for names with spaces. Use owned organisation names or owned address ranges when the question is a self-audit.

### CLI and API relationship

The CLI is installed with the Python library. It uses the same API concepts as the website. Credits and rate limits apply. Use `shodan --help` to confirm current subcommands before scripting.

## Installation and Dependencies

### Documented installation

The Shodan help centre documents installation with Python:

```bash
pip install -U --user shodan
```

`pip install` installs the Python library and CLI. `-U` upgrades an existing installation. `--user` installs it for the current user.

Verify the install:

```bash
shodan
```

Expected output is a list of subcommands. If the command is not found after a successful install, reopen the terminal so the path is refreshed.

Initialise with an API key:

```bash
shodan init YOUR_API_KEY
```

The key comes from the account settings on the official site. Never commit it to source control.

### Dependencies

- Python with `pip`.
- A Shodan account and API key for most operations.
- Network access to the API.

### Common errors

- `shodan: command not found` after installation. Reopen the terminal.
- `pip: command not found` on an old Python install. Use `pip3` if documented by the platform.
- Authentication failures after `init`. Check the key in account settings.

## Basic Usage

Look up an owned public address:

```bash
shodan host 192.0.2.10
```

The example address is from the documentation range reserved for examples. Replace it with an address you own. Expected output is a summary of banners recorded for the address, including ports and services.

Search with a filter for an owned organisation:

```bash
shodan search --fields ip_str,port 'org:"Lab Organisation"'
```

The `--fields` option selects output columns. The quoted filter value matches an organisation name. Expected output is a table of addresses and ports. Do not run this against an organisation you do not own or have permission to assess.

## Commands and Options

The following subcommands are part of the documented CLI. Confirm names and options with `shodan --help` and the subcommand help.

| Command | Purpose |
|---|---|
| `shodan init KEY` | Store the API key. |
| `shodan search QUERY` | Run a search query. |
| `shodan host IP` | Look up banners for an address. |
| `shodan count QUERY` | Show the number of matching results. |
| `shodan info` | Show account information and credits. |
| `shodan download FILE QUERY` | Download results to a file. |
| `shodan stats QUERY` | Show statistics for a query. |

Useful search concepts from the help centre include plain terms, filters such as `country:XX`, and quoted values such as `org:"Name"`. Do not use queries aimed at finding exposed credentials or vulnerable third-party hosts.

## Output Interpretation

### Reading a banner

Read the service response, the port, the organisation, and the location field. The organisation is the owner of the address space according to Shodan's data. It may be a hosting provider rather than the operator of the service.

### Time and freshness

A banner has a collection time. A service shown in a result may have been changed or retired. State the observation date in the report. Do not present a banner as a live scan result.

### False positives and context

A hostname may share an address with many unrelated sites. A shared certificate may cover many names. A reputation tag is an indicator, not proof of malicious activity. Corroborate with DNS and registration data from `[[DNS-Utilities-OSINT]]` and `[[WHOIS-RDAP-Utilities]]`.

## Recommended Workflow

1. Define the owned address space or domain in scope.
2. Verify account access and credits.
3. Start with `shodan host` on an owned address.
4. Add filters for owned organisation or hostname.
5. Record the query, the time, and the result count.
6. Open important banners and note the collection time.
7. Corroborate with DNS and certificate sources.
8. Do not contact discovered services outside scope.
9. Delete downloaded result files when the engagement ends.

## Limitations

- The index has gaps and is biased toward reachable services.
- Banners can be old.
- Geolocation is approximate and often wrong at city level.
- Many functions require credits or a paid plan.
- API quotas apply.
- A banner does not prove ownership or current state.
- On-demand scanning is outside the scope of this note and needs explicit authorisation.

## Privacy, Legal and Ethical Notes

Use owned address space or an authorised engagement. Do not build queries to find exposed credentials, private documents, or vulnerable third-party systems. Do not connect to discovered hosts unless the engagement allows it. Respect rate limits and terms.

Protect the API key. Store downloaded result files with restricted access because they can contain internal names. Delete them at the end of the work. [[Operational-Security-OSINT]] explains research hygiene.

## Common Mistakes

- Treating a banner as a live scan result.
- Using `org:` filters for targets outside scope.
- Ignoring the collection time.
- Reading organisation as the service operator.
- Committing an API key to a repository.
- Confusing a reputation flag with proof of malicious activity.

## Background: Device Search Engines

A web search engine indexes pages. A device search engine indexes service responses. Shodan crawls internet services and stores the response from each service in a banner. The Help Center describes a banner as the fundamental unit of data in Shodan. A banner can contain a service header, a device name, an organisation, a port, and a country code.

This design explains both the value and the risk. A banner can reveal public exposure that a page-based search misses. A banner is also a snapshot from a crawler. It does not show the current state of the service, and it does not prove who operates it. Record the observation time with every banner.

## Worked Self-Audit of an Owned Address

Objective: review the Shodan record for a public address you own.

1. Confirm that the address is in your ownership or scope.
2. Verify the CLI install and initialise the API key.
3. Run `shodan host <owned-address>` and save the output.
4. Record the ports, services, and banners shown.
5. Compare the list with your own asset register.
6. For one unexpected service, check internal records before treating it as unknown.
7. Write one finding about agreement and one about a gap.
8. Delete the saved output when the audit ends if policy requires it.

Expected output is a host summary and a short comparison note. No captured output is included here. The documentation address is a placeholder, not a real target. Do not contact any discovered service outside scope.

## Filter Deep Dive

| Filter | Meaning | Safe use |
|---|---|---|
| `country:XX` | Two-letter country code | Self-audit of owned ranges |
| `org:"Name"` | Organisation field | Owned organisation only |
| `port:N` | Service port | Owned assets |
| `hostname:name` | Hostname field | Owned domain |
| `net:CIDR` | Network range | Owned prefix |

Plain terms search the banner `data` field. Filters search other fields. Quote values that contain spaces. Combine filters to narrow a result set. Do not craft queries aimed at finding exposed credentials or vulnerable third-party systems. [[Tool-Limits-and-API-Costs]] explains credit use for API queries.

## Comparing Shodan with Censys

| Dimension | Shodan | Censys |
|---|---|---|
| Core unit | Service banner | Host, certificate, and web property records |
| CLI install | Python package | Separate current CLI binary |
| API status | Current documented API | Platform API after v1 and v2 deprecation |
| Typical first use | Owned address lookup | Owned asset view and certificate search |

Both services are commercial. Both return dated observations. Use them together when the question matters. `[[Censys]]` explains its platform and migration. [[Reputation-vs-Proof]] explains why a flag is not a verdict.

## Self-Check Questions

1. Which owned address did you look up?
2. What did the banner show, and when was it collected?
3. Which filter did you use and why?
4. How did you compare the result with your asset register?
5. Why did you avoid contacting a discovered service?
6. What credits or limits affected the run?
7. Why is an organisation field not proof of ownership?


## Additional Notes and Practice

A banner is a statement about a service response. It is not a statement about a person or an organisation. The organisation field names the holder of the address space as recorded by the service. That holder may be a hosting provider. The operator of the application on the service can be different. Write the field name in the report so a reader knows which claim is being made.

Search results are shaped by the crawl. A service that was briefly available may appear. A service that never answered a crawler may be absent. A firewall can change the banner between crawls. These are ordinary explanations for differences between Shodan and a live view. Do not use a banner as evidence of a current vulnerability.

Credits and filters are linked. A broad query can consume credits quickly. Start with a single owned address lookup. Add one filter at a time. Record the exact query string in the run notes. If a query returns many results, narrow it rather than downloading everything. [[Tool-Limits-and-API-Costs]] explains why bounded queries matter.

Practice task: look up one owned address and one owned domain-derived hostname. Record the banners and their collection times. Compare with your own asset register. Write one finding about a known service and one about an unexpected record. Do not contact the unexpected service. [[IP-Geolocation]] in Module 5 explains location limits; use path text for that module.


## Closing Practice Notes

A banner is a dated observation of a service response. It is not a live view and not an ownership record. The organisation field names the address holder as recorded by the service. That holder may be a hosting provider. Write the field name in the report so the claim is clear. [[IP-Ownership]] in Module 5 explains ownership limits; use path text for that module.

Searches should start with owned addresses. Add filters one at a time. Record the exact query string. A broad query can consume credits and produce results outside scope. Do not craft queries designed to find exposed credentials or vulnerable third-party systems. [[Tool-Limits-and-API-Costs]] explains bounded use.

A banner can disagree with a live view for ordinary reasons. The crawler may have seen a different configuration. A service may have been retired. Write those explanations before treating a difference as an incident. [[Reputation-vs-Proof]] explains why a flag is not a verdict.

| Field | Meaning |
|---|---|
| `data` | Service response text |
| `ip_str` | Address recorded by the crawler |
| `port` | Service port |
| `org` | Address holder in the record |

Practice task: look up one owned address. Record the banner and its collection time. Compare with your asset register. Write one finding about a known service and one about an unexpected record without contacting it.


## Key Takeaways

1. Shodan indexes service banners, not web pages.
2. Filters use the format `filtername:value`; quote values with spaces.
3. A banner is a dated observation with gaps and bias.
4. Start with owned addresses and stay inside scope.
5. Protect the API key and downloaded results.

## References

- [Shodan Help Center](https://help.shodan.io/) — Shodan. Accessed 2026-11-27.
- [Shodan CLI installation](https://cli.shodan.io/) — Shodan. Accessed 2026-11-27.
- [Search Query Fundamentals](https://help.shodan.io/the-basics/search-query-fundamentals) — Shodan. Accessed 2026-11-27.
- [Shodan search engine](https://www.shodan.io/) — Shodan. Accessed 2026-11-27.
- [RFC 1035 — Domain names](https://www.rfc-editor.org/rfc/rfc1035) — IETF. Accessed 2026-11-27.
- [RFC 7484 — RDAP](https://www.rfc-editor.org/rfc/rfc7484) — IETF. Accessed 2026-11-27.
- [ICANN RDAP overview](https://www.icann.org/rdap) — ICANN. Accessed 2026-11-27.
