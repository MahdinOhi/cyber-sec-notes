---
title: Censys
aliases:
  - Censys Platform
  - Censys CLI
tags:
  - osint
  - tools
  - certificates
  - commercial
type: tool
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Censys

> [!info]+ Key idea
>
> Censys is a commercial internet intelligence platform with host, certificate, and web property data. The Search v1 and v2 APIs are deprecated in favour of the new Censys Platform, with a new Python SDK and the `cencli` command. Check the current CLI and API before writing automation.

This note describes the current platform and clearly labels the legacy tooling. Use owned assets or authorised scope only.

## Purpose and Use Cases

### What the tool does

Censys collects data about internet-facing hosts, certificates, and web properties. It provides search, asset views, history, enrichment, and attack surface management features. The platform is commercial, with some functions available to free accounts.

### Safe use cases

- View recorded information about an owned public address.
- Search certificates for names related to an owned domain.
- Track changes in an owned host over time.
- Correlate an address with other public sources.

> [!warning]+ Boundary
>
> Do not use Censys to find or target vulnerable third-party systems. Do not treat a platform record as proof of current state or ownership. See `[[Reputation-vs-Proof]]`.

### Important migration note

The README of the legacy `censys-python` library states that the Censys Search v1 and v2 APIs will be deprecated and that users should migrate to the new Censys Platform. It points to new API documentation, a new Python SDK, and a new CLI tool named `cencli`. It also warns that the new CLI uses the `censys` command name, so the legacy CLI should be uninstalled first to avoid a conflict. [[Tool-Maintenance-Status]] explains how to record such migrations.

## Features

### Platform data

- Host records for internet-facing addresses.
- Certificate records.
- Web property records.
- Search across global data or within a collection.
- History and timeline views.
- Asset tagging and organisation management.
- Host enrichment for high-volume lookups on supported plans.
- Attack surface management features under a separate product.

### CLI capabilities

The `cencli` README documents commands for authentication, configuration, viewing assets, enrichment, search, aggregate queries, scanning, history, tags, organisations, and credits. Some commands require an organisation, a paid plan, or credits.

## Architecture and Working Method

### Data model

Censys stores observations about hosts, certificates, and web properties. A view shows an asset at a point in time. History shows how it changed. Search returns matching records using Censys query language.

```mermaid
flowchart TD
  A["Operator authenticates to the platform"] --> B["Search or view an owned asset"]
  B --> C["Platform returns stored observations"]
  C --> D["Operator records observation time"]
  D --> E["Operator corroborates with DNS or certificate data"]
  E --> F["Operator writes limited finding"]
```

A stored observation is a lead. It is not a live scan of the asset.

### Legacy versus current tools

| Item | Status | Use |
|---|---|---|
| Censys Search v1 and v2 APIs | Deprecated per legacy README | Do not use for new work |
| `censys-python` library CLI | Legacy; command name conflicts | Uninstall before installing new CLI |
| Censys Platform API | Current | New automation |
| `censys-sdk-python` | Current Python SDK | New Python integrations |
| `cencli` | Current CLI | Terminal work |

This table is the practical maintenance summary. Verify it again before a new project.

## Installation and Dependencies

### Current CLI

The `cencli` README documents several installation methods.

Homebrew on macOS and Linux:

```bash
brew install censys/tap/cencli
```

The README warns not to run `brew install censys`, because that is a legacy formula that is no longer maintained and is not affiliated with `cencli`.

Go install for Go 1.25 or newer:

```bash
go install github.com/censys/cencli/cmd/cencli@latest
mv "$(go env GOPATH)/bin/cencli" "$(go env GOPATH)/bin/censys"
```

The rename is required because the executable is named `cencli` but the command used in daily work is `censys`. Stable binaries for macOS, Linux, and Windows are also available on the releases page.

If the legacy `censys-python` CLI is installed, uninstall it first. Both packages provide a command named `censys`.

### Authentication

```bash
censys config auth add
censys config org-id add
```

`config auth add` stores a personal access token. `config org-id add` stores an organisation identifier when needed. The CLI also supports browser login through `censys auth login`, using OAuth2 with automatic token refresh.

Expected output is a prompt and a confirmation. Do not paste a token into a shared terminal session or a repository.

### Verify the tool

```bash
censys --help
censys version
```

Expected output is the current command list and version. Record both.

### Dependencies

- One of the documented installation methods.
- A Censys account and personal access token.
- An organisation for some commands.
- Go 1.25 or newer for source builds.

## Basic Usage

View an owned address:

```bash
censys view 192.0.2.10
```

The example address is from the reserved documentation range. Replace it with an address you own. Expected output is a summary of the stored record for that host.

Check credits on a free account:

```bash
censys credits
```

Expected output shows available credit information. Credits matter for commands such as live rescans.

## Commands and Options

The following commands are documented in the `cencli` README. Confirm details with `censys --help` and subcommand help.

| Command | Purpose |
|---|---|
| `censys auth login` | Log in through the browser. |
| `censys config auth add` | Store a personal access token. |
| `censys config org-id add` | Store an organisation identifier. |
| `censys view ASSET` | View a host, certificate, or web property. |
| `censys search ...` | Search platform data. |
| `censys aggregate ...` | Run aggregate queries. |
| `censys enrich ...` | Look up hosts through the enrichment API. |
| `censys history ...` | See changes over time. |
| `censys tags ...` | Manage asset tags. |
| `censys scan ...` | Request a live rescan on supported plans. |
| `censys credits` | Show credit details. |
| `censys version` | Print version information. |

Use `censys search` with an owned domain or address in scope. The README notes that `--count` can print a total without paginating. It also documents `-O short` or `--output-format short` for templated output. Do not invent query syntax; use the platform's current query documentation.

## Output Interpretation

### Asset views

A view returns stored fields for an asset. Read the observation date and the source. A web property may be recorded at a different time from a host record.

### Search results

A search returns records that matched a query. A match does not prove ownership. Shared hosting and large certificates can connect unrelated names. Corroborate with `[[DNS-Utilities-OSINT]]` and certificate transparency data.

### Enrichment

Enrichment is a lightweight lookup with a fixed set of fields on supported plans. It is designed for automation. It still returns observations, not live truth.

### Rescans

A rescan requests fresh data and consumes credits according to the documented CLI README. A rescan is active interaction with the platform's scanning infrastructure and requires an organisation. Use it only on owned assets and with budget awareness.

## Recommended Workflow

1. Confirm the platform status and install the current CLI.
2. Remove the legacy CLI if present.
3. Authenticate with a research account.
4. View an owned asset and record the observation date.
5. Search for related owned names within scope.
6. Corroborate important results with DNS and certificate sources.
7. Use enrichment carefully for automation within plan limits.
8. Avoid rescans unless authorised and budgeted.
9. Remove tokens and exports when the work ends.

## Limitations

- The platform is commercial and many functions need a paid plan.
- Credits and quotas apply.
- The v1 and v2 APIs are deprecated.
- Legacy and current CLI packages conflict.
- Observations can be old.
- Search results do not prove ownership or current exposure.
- Interface and command names can change between releases.

## Privacy, Legal and Ethical Notes

Use owned assets or authorised scope. Do not search for vulnerable third-party systems. Do not use enrichment or rescans for targets outside permission. Protect personal access tokens and organisation identifiers. Keep exports restricted and delete them on schedule. [[Tool-Limits-and-API-Costs]] explains cost decisions. [[Operational-Security-OSINT]] explains account separation.

## Common Mistakes

- Installing the legacy CLI alongside `cencli`.
- Using deprecated API documentation for new code.
- Treating a platform record as a live scan.
- Running a rescan on someone else's asset.
- Ignoring credits and quotas.
- Reporting a shared certificate as shared ownership.

## Migration Background in Detail

The Censys documentation change is a useful case study in maintenance checks. The legacy Python library README states that the Search v1 and v2 APIs will be deprecated and directs users to the new Censys Platform. It names a new API documentation site, a new Python SDK, and a new CLI tool. It also warns that the new CLI uses the `censys` command name, so the old CLI should be uninstalled first.

A reader who follows an old tutorial may install both packages and get a broken command. A reader who reads the deprecation notice will avoid that error. This is why [[Tool-Maintenance-Status]] asks for official notices, not just a project name. The status category for Censys at the time of writing is "active with migration".

## Worked Platform Exercise

Objective: view an owned asset and record the observation.

1. Confirm the asset is owned or in scope.
2. Install the current CLI with Homebrew, Go, or an official binary.
3. Remove the legacy CLI if present.
4. Run `censys config auth add` and store a research token.
5. Run `censys view <owned-address>` and save the output.
6. Record the fields shown and the observation date.
7. Compare with an independent source such as DNS or a certificate log.
8. Remove the token from the environment and delete exports when finished.

Expected output is an asset view and a short comparison note. No captured output is included here. Use an address you own. Do not run a rescan for this exercise.

## Comparing Censys and Shodan

| Question | Censys | Shodan |
|---|---|---|
| Host data | Platform host records | Service banners |
| Certificate data | Core record type | Available through search data |
| CLI installation | Separate binary | Python package |
| Migration issue | v1 and v2 APIs deprecated | Current API documented |
| Cost model | Plan and credits | Credits |

The two services complement each other. A certificate record in Censys can suggest a hostname. A banner in `[[Shodan]]` can show a service. Both need corroboration. Write the source name with every finding. [[Visual-Source-Verification]] gives the general source record method.

## Reading History and Enrichment

The current CLI documents a history command for timeline events and observation ranges. A history result shows how a record changed. It does not show why. An enrichment result is a curated subset of host data designed for high-volume lookup on supported plans. Both are observations with a source and a time.

A rescan requests fresh data and consumes credits according to the CLI documentation. It requires an organisation. Use it only on owned assets and only when the question needs current data. Record the credit cost in the run notes. [[Tool-Limits-and-API-Costs]] explains why this matters.

## Self-Check Questions

1. Which CLI installation method did you use?
2. Did you need to remove a legacy CLI?
3. What did the asset view show?
4. How did you record the observation time?
5. Why did you avoid a rescan?
6. Which deprecated API did the legacy README mention?
7. How did you corroborate the platform record?


## Additional Notes and Practice

The migration from legacy APIs to the Platform is a reminder that tool notes need dates. A note written before the migration remains useful as a record of what changed. A note written after it should point to the current documentation. Keep both dates in the record. This is why the status category in this note is "active with migration" rather than simply "active".

A host view and a certificate view answer different questions. A host view describes what the platform recorded about an address. A certificate view describes names and validity information. A certificate can include a name that is not currently served by the address. Write the record type next to every finding. [[Certificate-Transparency]] in Module 4 explains the related public log data; use path text for that module.

Tokens and organisation identifiers are credentials. A research token in a shared shell can be read by other users. Use a local profile, avoid logging commands that contain secrets, and remove exports after the session. If a command fails authentication, check the token and the organisation setting before repeating it. Repeated failed attempts can create noise.

Practice task: view one owned host and one owned certificate. Record the observation dates. Compare a certificate name with a DNS answer from `[[DNS-Utilities-OSINT]]`. Write one sentence about agreement and one about why the two sources can differ. Do not request a rescan for this exercise.


## Closing Practice Notes

The Censys platform is a source of dated observations. A host view, a certificate view, and a web property view answer different questions. Write the record type next to each finding. A certificate name is not proof that the name is served today. A host record is not proof that the operator is the domain owner. Corroborate with DNS and registration data.

The migration from legacy APIs is a permanent lesson. A tool can be current while its old interface is retired. Record which interface was used and the date of the check. A note that says only "Censys" is not enough for a reviewer. [[Tool-Maintenance-Status]] gives the record format.

Tokens and organisation identifiers are credentials. Keep them out of reports and repositories. A failed authentication should be recorded and investigated calmly, not repeated many times. A rescan consumes credits and interacts with the platform's scanning infrastructure. Use it only on owned assets with a budget. [[Tool-Limits-and-API-Costs]] explains cost control.

| Observation | Safe wording |
|---|---|
| Host view | The platform recorded these fields on this date |
| Certificate name | The certificate includes this name |
| History event | A change was recorded between two dates |
| Enrichment | A curated subset of host data was returned |

Practice task: view one owned host and one owned certificate. Record observation dates. Compare a certificate name with a DNS answer. Write one sentence about agreement and one about why the sources can differ.


## Key Takeaways

1. Censys is a commercial platform for host, certificate, and web property data.
2. Search v1 and v2 APIs are deprecated; use the Platform API and current SDK.
3. The current CLI is `cencli` but the command is `censys`.
4. Records are dated observations that need corroboration.
5. Use owned assets and protect tokens and exports.

## References

- [Censys documentation](https://docs.censys.com/reference/get-started) — Censys. Accessed 2026-11-27.
- [cencli README](https://github.com/Censys/cencli/blob/main/README.md) — Censys. Accessed 2026-11-27.
- [censys-python README with deprecation notice](https://github.com/Censys/censys-python/blob/main/README.md) — Censys. Accessed 2026-11-27.
- [censys-sdk-python repository](https://github.com/Censys/censys-sdk-python) — Censys. Accessed 2026-11-27.
- [Censys website](https://censys.io/) — Censys. Accessed 2026-11-27.
- [RFC 7484 — RDAP](https://www.rfc-editor.org/rfc/rfc7484) — IETF. Accessed 2026-11-27.
- [Certificate Transparency](https://certificate.transparency.dev/) — CT project. Accessed 2026-11-27.
