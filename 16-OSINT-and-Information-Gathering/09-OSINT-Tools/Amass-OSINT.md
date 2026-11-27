---
title: Amass OSINT
aliases:
  - OWASP Amass
  - Amass Attack Surface Mapping
tags:
  - osint
  - tools
  - subdomains
  - attack-surface
type: tool
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Amass OSINT

> [!info]+ Key idea
>
> OWASP Amass maps external attack surfaces and discovers assets with open-source information and optional active techniques. It combines many data providers, DNS methods, certificate sources, and web archives. Use it only for domains you own or are authorised to assess.

This note describes the current v4 project as documented by the maintainers. Command syntax changed between major versions, so confirm options with the installed binary.

## Purpose and Use Cases

### What the tool does

Amass performs network mapping and external asset discovery. It asks many data sources about a domain and combines the answers. It can discover subdomains, associated networks, and other assets that form an organisation's external footprint.

The tool supports both passive collection and active techniques. Passive collection asks existing providers. Active collection can include DNS brute forcing, reverse DNS sweeping, zone transfers, and other direct methods. Choose the mode that matches the engagement scope.

### Typical use cases

- Build an inventory of public hostnames for an owned domain.
- Compare discovered assets with an organisation's internal register.
- Feed hostnames into a later, authorised assessment step.
- Track changes over time with repeat runs and a persistent graph database.
- Support defensive attack surface management.

> [!warning]+ Boundary
>
> Only assess domains you own or have explicit permission to test. Active techniques can send traffic toward a target. Do not use them outside scope.

### Maintenance status at a glance

The official repository is maintained under the `owasp-amass` organisation and documents v4 installation with Go. The README lists a large set of current data sources. This is an actively developed project. See `[[Tool-Maintenance-Status]]`.

## Features

### Data source families

The official README groups information gathering techniques as follows.

- APIs: many commercial and public providers, including certificate, DNS, and threat-intel services.
- Certificates: active pulls are optional, plus certificate data from public sources.
- DNS: brute forcing, reverse DNS sweeping, NSEC zone walking, zone transfers, alterations and permutations, and similarity-based guessing.
- Routing: ASN and routing data from public providers.
- Scraping: public search engines, site data, and other public pages.
- Web archives: several archive providers, including the Wayback Machine.
- WHOIS: several registration data providers.

Many source integrations need an API key. Others do not. The catalogue in the project documentation is the authority for current names.

### Architecture concepts

Amass stores findings in a graph model. Nodes represent assets such as domains, hosts, addresses, and ASNs. Edges represent relationships such as resolution or certificate association. A persistent database allows later queries and comparisons. This is more structured than a flat list of hostnames.

### Interfaces

The project provides a command-line tool. It also documents a scripting engine for more control over enumeration. A Docker deployment is documented for users who want a prebuilt container.

## Architecture and Working Method

### Collection and correlation

Amass runs selected data sources and normalises their output into assets and relationships. A hostname discovered in a certificate log and a hostname discovered in DNS can be linked to the same domain node. The graph then supports queries that a flat list cannot answer easily.

```mermaid
flowchart TD
  A["Authorised domain"] --> B["Passive providers and APIs"]
  A --> C["Certificate data"]
  A --> D["DNS methods"]
  B --> E["Normalised assets"]
  C --> E
  D --> E
  E --> F["Graph relationships"]
  F --> G["Operator reviews and exports"]
```

The three collection branches are not equal in scope. Passive providers are the default starting point. DNS methods can be active. The operator decides which branches the engagement allows.

### Passive versus active

Passive sources ask third-party providers about the target. They do not direct traffic at the target system, but the provider still receives the target string. Active methods query DNS or contact endpoints. Active work needs explicit authorisation.

### Output and persistence

The tool writes findings to a configurable output directory. A Docker example in the README mounts a host directory at `/.config/amass/` so the graph database persists between executions and output files can be read on the host. Keep this directory inside the authorised workspace and restrict access.

## Installation and Dependencies

### Documented installation methods

The README lists four methods. Use the one that fits the lab.

Prebuilt packages: unzip the package, put the binary on the path, and start using the tool.

Homebrew:

```bash
brew tap owasp-amass/amass
brew install amass
```

Docker:

```bash
docker pull caffix/amass
docker run -v OUTPUT_DIR_PATH:/.config/amass/ caffix/amass enum -d example.com
```

The volume argument maps a host directory into the container. The first field before the colon is the host output directory. The second is the path inside the container where Amass writes data.

From source with Go:

```bash
go install -v github.com/owasp-amass/amass/v4/...@master
```

The binary is then in `$GOPATH/bin`. `go install` requires Go to be installed and a workspace to be configured.

### Dependencies

- Go for source builds.
- Docker for the container method.
- Homebrew on macOS or Linux for the package method.
- API keys for sources that require them.
- Write access to an output directory.

### Common installation errors

- An old Go version for a v4 build.
- A missing output directory for the Docker mount.
- A binary installed outside the shell path.

Check the installation with the help command:

```bash
amass -h
```

Expected output is the current command list. Record the version.

## Basic Usage

Start with a bounded enumeration against an owned domain:

```bash
amass enum -d example.com
```

The `enum` subcommand performs enumeration. The `-d` option names the domain. Expected output is a list of discovered assets and progress messages, depending on the version and configuration.

To persist data with Docker, use the documented mount form shown in installation. Review the help for current options before selecting additional sources or active methods.

## Commands and Options

The README documents `enum -d` and the general help command. It points to the user guide, installation guide, tutorial, and scripting engine manual for the full option set. Do not copy flags from older tutorials without checking them.

| Command or concept | Purpose |
|---|---|
| `amass -h` | Show current top-level commands. |
| `amass enum -d DOMAIN` | Run enumeration for an authorised domain. |
| `enum -h` | Show current enumeration options. |
| Persistent output directory | Keep the graph database between runs. |
| Data source configuration | Enable providers and supply API keys. |
| Scripting engine | Control the enumeration process in detail. |

Options change between v3 and v4. A v3 option may not exist in v4. When in doubt, run the help command and read the current documentation.

## Output Interpretation

### Read assets, not conclusions

An asset discovered by Amass is a lead. It does not prove that the host is currently live, that it belongs to the target organisation, or that it is vulnerable. Corroborate with DNS queries from `[[DNS-Utilities-OSINT]]`, certificate data, and direct observation only when authorised.

### Graph relationships

A relationship such as "host resolves to address" is a recorded observation from a source. It may be old. Providers keep historical data. Record the observation time and the source when exporting.

### Common errors and limits

- No output may mean no discovery, missing API keys, or provider failure.
- A large result list may include historical assets.
- Similar-looking domains may be unrelated.
- Active methods need a separate scope decision.

## Recommended Workflow

1. Define the exact domain and authorisation in writing.
2. Install a current version and record it.
3. Start with passive sources and a bounded run.
4. Inspect discovered assets and their sources.
5. Add active DNS methods only when authorised.
6. Persist the graph database in an access-controlled directory.
7. Export findings with observation times.
8. Corroborate important assets with a second source before reporting.
9. Remove credentials and collected data when the engagement ends.

## Limitations

- Many useful sources require API keys or paid plans.
- Provider coverage changes over time.
- Results can include historical assets that no longer exist.
- Active techniques can be noisy and must be scoped.
- The v4 command set differs from older versions.
- A graph relationship is an observation, not ownership proof.
- The learning curve is steeper than a single-purpose tool.

## Privacy, Legal and Ethical Notes

Use Amass on owned or authorised domains. Provider queries reveal the target string to third parties. Active DNS methods can be observed by the target's operators. Keep the output directory private because it can contain a detailed asset map.

Store API keys outside source control. Follow provider terms and rate limits. Do not use discovery results to expand scope automatically. [[Tool-Limits-and-API-Costs]] explains cost control. [[Legal-and-Ethical-Boundaries]] explains the ethical frame.

## Common Mistakes

- Applying v3 flags to a v4 installation.
- Running active methods without explicit permission.
- Treating a historical asset as a live host.
- Ignoring provider failures in the output.
- Storing the graph database in a shared folder.
- Reporting a discovered hostname as proof of ownership.

## Project Context and Version Changes

OWASP Amass is a long-running project for external asset discovery. The current repository documents version 4 and an active source catalogue. Older tutorials describe earlier versions with different command structures. A v4 installation may not accept a flag shown in a v3 guide. Check the help output of the installed binary before using any command from a secondary source.

The project moved under the `owasp-amass` organisation on GitHub. The README lists many API, certificate, DNS, routing, scraping, archive, and WHOIS providers. Some need keys. Others do not. The catalogue changes as providers change their terms. Record the source list used in a run, not just the tool name.

## Worked Example: Bounded Enumeration of an Owned Domain

Objective: perform a first pass of asset discovery on a domain you own.

1. Write the domain and the authorisation in the lab notes.
2. Install a current version with Go, Homebrew, or a prebuilt package.
3. Record the version and the output directory.
4. Run `amass enum -d <owned-domain>` with a persistent output directory if using Docker.
5. List the discovered assets and the sources that produced them.
6. Choose two hostnames and verify them with DNS queries from `[[DNS-Utilities-OSINT]]`.
7. Write one finding about agreement and one about historical or unverified assets.
8. Remove the output directory when the audit ends if policy requires it.

Expected output is a list of assets and a short verification note. No captured output is included here. A domain placeholder is not a real target. Use a domain you control.

## Comparing Amass with Other Discovery Tools

| Dimension | Amass | theHarvester | SpiderFoot |
|---|---|---|---|
| Data model | Graph of assets and relationships | Normalised result types | SQLite findings and correlations |
| Passive start | Yes | Yes | Yes, module dependent |
| Active methods | DNS and direct options | P1 and P2 actions | Many modules |
| Best first use | Asset map and history | Fast public aggregation | Broad automated sweep |
| Persistence | Configurable output directory | SQLite evidence store | SQLite database |

A graph is useful when relationships matter. A flat list is easier to read when the question is simply "which names exist?". Choose the tool that fits the question. `[[theHarvester]]` and `[[SpiderFoot]]` cover the other approaches. [[Data-Correlation]] explains how to record which source supported each claim.

## Reading a Graph Without Overclaiming

A graph edge is a statement from a data source. It may be old. A hostname can resolve to an address that changed last month. A certificate can cover a name that is not operated by the organisation. Before writing a finding, open the source behind the edge and record the observation time. State confidence for the relationship, not for a broader claim about ownership.

## Self-Check Questions

1. Which installation method did you use?
2. What did the help output show for `enum`?
3. Where did you store the graph database?
4. Which discovered assets did you verify with DNS?
5. What did you do with a historical asset?
6. Why did you start with passive sources?
7. How did you record the source of an important edge?


## Additional Notes and Practice

A graph database is useful because it keeps context. A hostname without a relationship is a name. A hostname linked to a certificate, an address, and a domain is a lead with provenance. When exporting results, keep the relationships as well as the asset names. A flat list loses the reason why an asset appeared. [[Data-Correlation]] explains how to record which source supported each claim.

Scope discipline is especially important with a tool that can discover many related names. Write the authorised domain at the start of the run. When a discovered name points to a different registrable domain, record it as a lead and stop. Do not add it to the target list. This rule prevents a passive exercise from becoming an unbounded investigation of unrelated organisations.

API keys change the shape of the results. A run without keys may find few assets, not because none exist, but because the configured providers require credentials. Record the source list and key status in the run notes. A later reader can then explain a small result set. [[Tool-Limits-and-API-Costs]] covers quota and cost tracking.

Practice task: run one passive enumeration against a domain you own. Export the assets with their relationships. Choose two assets and verify each with a second tool from this module. Write one paragraph on agreement and one on gaps. Do not select active methods for this exercise. [[theHarvester]] can serve as the second tool.


## Closing Practice Notes

Amass is a tool for building an asset picture, not for proving ownership. Every discovered name should be recorded with its source and its observation time. A relationship in the graph is an observation from a provider. It can be historical. It can link a name to an address that has since changed. Write the relationship as a lead, then corroborate it with a current DNS query from `[[DNS-Utilities-OSINT]]`.

The first run should be passive. Active DNS methods are powerful and visible. Add them only when the written scope includes them. A discovered related domain is review evidence. It is not permission to expand the target list. [[Legal-and-Ethical-Boundaries]] explains the rule.

Keys shape coverage. A run without keys can be small for ordinary reasons. Record the configured sources before judging a result set. [[Tool-Limits-and-API-Costs]] explains quota tracking. Re-check maintenance before the next use with `[[Tool-Maintenance-Status]]`.

| Record field | Why it matters |
|---|---|
| Tool version | Commands change between releases |
| Source list | Explains coverage and gaps |
| Output directory | Identifies the stored graph |
| Observation time | Fixes assets in time |
| Verification source | Shows corroboration |

Practice task: export two assets with their relationships and verify each with a second tool. Write one paragraph on agreement and one on a gap. Do not select active methods for this exercise.


## Key Takeaways

1. Amass maps external assets with many sources and a graph model.
2. The current project is v4 and actively maintained.
3. Start passive; select active methods only with scope.
4. Verify discovered assets with a second source.
5. Keep keys and output data private and controlled.

## References

- [OWASP Amass README](https://github.com/owasp-amass/amass/blob/master/README.md) — OWASP Amass project. Accessed 2026-11-27.
- [Amass repository and documentation links](https://github.com/owasp-amass/amass) — OWASP Amass project. Accessed 2026-11-27.
- [OWASP Amass project page](https://owasp.org/www-project-amass/) — OWASP. Accessed 2026-11-27.
- [RFC 1035 — Domain names](https://www.rfc-editor.org/rfc/rfc1035) — IETF. Accessed 2026-11-27.
- [Certificate Transparency](https://certificate.transparency.dev/) — CT project. Accessed 2026-11-27.
- [RFC 7484 — RDAP](https://www.rfc-editor.org/rfc/rfc7484) — IETF. Accessed 2026-11-27.
