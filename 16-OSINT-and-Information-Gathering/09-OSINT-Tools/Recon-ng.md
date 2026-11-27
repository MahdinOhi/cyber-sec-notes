---
title: Recon-ng
aliases:
  - Recon-ng Framework
tags:
  - osint
  - tools
  - framework
  - historical
type: tool
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Recon-ng

> [!info]+ Key idea
>
> Recon-ng is a modular, Metasploit-like framework for web-based open-source reconnaissance. It is a historical tool whose module catalogue depends on many third-party APIs. Check current maintenance and module health before relying on it.

This note explains the framework, its workflow, and its limits. Use it only on owned or authorised domains. Do not use it to profile private individuals.

## Purpose and Use Cases

### What the tool does

Recon-ng is a full-featured reconnaissance framework. The project describes it as a powerful environment for web-based open-source reconnaissance. It uses modules, each with options, that collect or process data. Workspaces keep separate investigations apart.

The framework is not an exploit tool and not a social engineering tool. Its own description directs users to other projects for those activities. This note keeps that boundary.

### Typical use cases

- Run a small set of modules against an owned domain.
- Collect public hostnames and contacts in a workspace.
- Explore modular reconnaissance concepts in a lab.
- Compare its output with a current tool such as `[[theHarvester]]`.

> [!warning]+ Historical tool
>
> The project's wiki home was last edited in June 2020 and its documentation references older releases. Many modules depend on third-party APIs that may have changed or retired. Treat Recon-ng as a historical or legacy framework. Verify maintenance status before teaching it as a current production tool. See `[[Tool-Maintenance-Status]]`.

## Features

### Modular design

A module is a small unit that performs one task, such as querying a public source or processing collected data. Modules are loaded into the framework. Options supply the target and any keys. The `run` command executes the module.

The modular design is educational. A reader can see how a reconnaissance pipeline is assembled from small steps.

### Workspaces

A workspace holds the data for one investigation. Workspaces help keep targets separate. Use one workspace per authorised engagement. Do not mix targets in a single workspace.

### Database and reporting

The framework stores collected data in a local database. Modules can add hosts, domains, contacts, and other records. Reporting modules can export results. Check which reporting modules work in the installed version.

### API keys

Some modules need API keys. The project documents an API keys page in its wiki. Keys must be stored outside source control. A missing key usually produces an error or empty result.

## Architecture and Working Method

### Command-loop model

Recon-ng uses an interactive command loop similar to other frameworks. The operator selects a module, sets options, runs it, and reviews the output. This differs from a single command-line tool that performs a whole scan in one invocation.

```mermaid
flowchart TD
  A["Start framework"] --> B["Create or select workspace"]
  B --> C["Search for a module"]
  C --> D["Load the module"]
  D --> E["Set required options"]
  E --> F["Run module"]
  F --> G["Review stored records"]
  G --> H["Export or report"]
```

The loop is deliberate. Each module runs because the operator selected it. That gives control over scope, but it also means a casual operator can load a module that is outside the engagement.

### Data flow

Modules write records into the workspace database. Later modules read those records. One module may discover a hostname and store it. Another may take stored hostnames as input. This is a pipeline built from database records rather than a live event bus.

### Currentness risk

A module that queried a working API years ago may now fail. The framework can still run while its catalogue is partly broken. Always record which modules succeeded and which failed. A failed module is a coverage gap, not a clean result.

## Installation and Dependencies

### Documented source

The official repository is `lanmaster53/recon-ng`. The README describes the framework and links to a wiki with getting started and API key guidance. Installation methods vary by platform and Python version. Use the official repository and its wiki rather than an old blog post.

```text
Official route: repository README and wiki, then follow the current install notes.
```

This is a procedure description, not an invented shell command. Check the installed version with the framework's `help` or version output.

### Dependencies

- A supported Python version as stated by the current repository.
- Python libraries listed by the installation guide.
- A local database file for the workspace.
- API keys for modules that require them.

### Common setup issues

- Old Python versions break imports.
- A module cannot find its API key.
- A third-party service changed or retired its API.
- A workspace database is locked by another session.

## Basic Usage

The framework uses interactive commands rather than one-line scans. The following commands are part of the framework's documented command set. Confirm them with `help` in the installed version.

```text
workspaces create lab_scope
workspaces list
modules search <keyword>
modules load <module_name>
options set <option_name> <value>
options list
run
```

`workspaces create` makes a new investigation space. `modules search` finds modules by keyword. `modules load` selects one. `options set` supplies values such as the target domain. `run` executes the loaded module. Expected output depends on the module and the source.

Do not target a domain that is outside the written scope. Do not use a module that performs active steps unless the engagement allows it.

## Commands and Options

| Command | Purpose |
|---|---|
| `help` | Show available framework commands. |
| `workspaces create NAME` | Create a workspace. |
| `workspaces list` | List workspaces. |
| `modules search KEYWORD` | Search the module catalogue. |
| `modules load NAME` | Load a module. |
| `options list` | Show current module options. |
| `options set NAME VALUE` | Set an option. |
| `run` | Execute the loaded module. |

Module option names vary. Read the loaded module's option list before setting values. Do not assume that a value name from a tutorial is still valid.

## Output Interpretation

### Module output

A module prints status messages and may add records to the workspace. A message that says no results were found can mean an empty source, a missing key, or a retired API. Check the source before writing a finding.

### Stored records

Records in the workspace are observations from modules. They are not verified facts. A host discovered by one module still needs corroboration. Use `[[DNS-Utilities-OSINT]]` or `[[WHOIS-RDAP-Utilities]]` for a second source.

### Reporting

A reporting module may export records. Keep the module names and run times with the export. Without them, a reviewer cannot tell which data source produced each record. [[Source-Documentation]] gives a record format.

## Recommended Workflow

1. Confirm the domain is owned or authorised.
2. Check current maintenance status and module health.
3. Create a dedicated workspace.
4. Search for the smallest module set that answers the question.
5. Set options and run one module at a time.
6. Record module outcomes, including failures.
7. Corroborate important records with a current tool.
8. Export results with module names and times.
9. Delete the workspace when the engagement ends.

## Limitations

- The project is historical and some modules may be broken.
- Many modules depend on third-party APIs that change.
- The interactive workflow does not scale to large engagements.
- A module failure can be hard to diagnose.
- Some modules may perform active steps; scope them carefully.
- The interface resembles an exploitation framework, which can confuse scope decisions.
- Documentation is older than most current tools.

## Privacy, Legal and Ethical Notes

Use owned or authorised domains. Modules that query public sources still send the target value to third parties. Modules that interact with a target need written permission. Do not load modules that collect personal information about private individuals.

Keep API keys out of source control. Restrict access to workspace databases and exports. Delete collected data at the end of the engagement. [[Legal-and-Ethical-Boundaries]] and [[Privacy-Protection-OSINT]] give the wider rules.

## Common Mistakes

- Treating a historical framework as a current maintained tool.
- Loading many modules without checking what they do.
- Ignoring module failures.
- Reusing a workspace across unrelated targets.
- Reporting a workspace record as verified fact.
- Copying option names from old tutorials.

## Historical Context

Recon-ng was popular in an era when many reconnaissance tools were simple command-line scripts. Its framework design borrowed the idea of loading modules and setting options from exploitation frameworks. That design made modular reconnaissance easy to teach. It also made the tool look like an exploitation tool to newcomers, which is why the project description separates reconnaissance from exploitation.

The current context is different. Modern tools such as `[[theHarvester]]` and `[[Amass-OSINT]]` provide current source catalogues and explicit evidence models. Recon-ng modules often depend on APIs that have changed or retired. The framework remains useful for learning how a modular collector is assembled. It is not the first choice for a current production workflow. [[Tool-Maintenance-Status]] explains how to record this status.

## Worked Framework Exercise

Objective: run one small module against a domain you own.

1. Confirm ownership and write the target in the lab notes.
2. Start the framework and record its version output.
3. Create a dedicated workspace for the exercise.
4. Search the module catalogue for a DNS or hostname module.
5. Load the module and read its option list.
6. Set only the required options for the owned domain.
7. Run the module and record its output.
8. Check whether any record was stored in the workspace.
9. Export or note the record with the module name and time.

Expected output is a short module report and one source record. No captured output is included here. Module names and options depend on the installed version. Do not copy a module name from this note without checking the catalogue.

## Why the Historical Label Matters

A historical tool is not a bad tool. It is a tool whose assumptions may no longer match current services. A module that returned data in 2018 may return nothing today. The framework may still run, so the failure is easy to miss. Record each module outcome with a time. A module that failed is a coverage gap.

The label also affects teaching. A student should learn the current workflow first. Recon-ng can then be used to understand the modular idea. This sequence avoids the confusion of learning commands that no longer work.

## Comparing Frameworks with Modern Tools

| Dimension | Recon-ng | theHarvester | SpiderFoot |
|---|---|---|---|
| Interface | Interactive framework | CLI with local web option | Web UI and CLI |
| Source health | Mixed and older | Current catalogue | Current module catalogue |
| Evidence model | Workspace records | Per-source outcomes | SQLite findings |
| Best use now | Learning modular design | Fast public aggregation | Broad automation |

The table is a dated comparison. Re-check the tools before using the table for a decision. [[Tool-Maintenance-Status]] gives the method.

## Self-Check Questions

1. What version output did you record?
2. Which workspace did you create?
3. Which module did you select and why?
4. What did the option list show?
5. Did the module succeed, fail, or return nothing?
6. How did you corroborate a stored record?
7. Why is the tool labelled historical?


## Additional Notes and Practice

The framework's interactive style has an advantage for teaching. Each step is visible. The operator creates a workspace, loads a module, sets options, and runs it. A student can see exactly where a target value enters the process. This is less obvious in a tool that runs many sources with one command. Use that clarity while it is available.

The same style has a cost. A long session can mix modules from different scopes. If a workspace is reused, records from an old engagement can contaminate a new one. Create a new workspace for every target and write the target name at the top of the session notes. Delete the workspace when the exercise ends.

Module health varies. A module that depends on a public API may still load and then fail at run time. A failure message is evidence about the module, not about the target. Record the exact message. If a module returns no records, check its options and its source before writing a finding. [[Tool-Maintenance-Status]] explains the historical label.

Practice task: run one DNS-related module against a domain you own. Record the module name, the options, the output, and any error message. Verify one record with `[[DNS-Utilities-OSINT]]`. Write one sentence about why the framework is useful for learning and one about why it is not a first choice for current work.


## Closing Practice Notes

The framework's value today is educational. It makes the steps of modular reconnaissance visible. A workspace is created. A module is loaded. Options are set. The module runs. A record is stored. Seeing those steps helps a student understand what a modern tool does automatically. [[Tool-Maintenance-Status]] explains why it is labelled historical.

A quiet framework can hide failure. A module may load and then return nothing because an API changed. Record the exact output and the error message. A failure is evidence about the module, not about the target. Corroborate every stored record with a current tool such as `[[theHarvester]]`.

Workspaces must not be reused across targets. Old records can contaminate a new exercise. Write the target at the top of the session notes and delete the workspace at the end. [[Privacy-Protection-OSINT]] explains data minimisation.

| Step | What to record |
|---|---|
| Workspace name | One per authorised target |
| Module name | Identifies the data source |
| Options | Shows the target and limits |
| Outcome | Success, empty, or error |

Practice task: run one DNS module against a domain you own. Record the four fields above. Verify one record with `[[DNS-Utilities-OSINT]]`. Write one sentence on the teaching value and one on why it is not a first-choice production tool.


A final reminder about learning value: the framework shows each step of a collection pipeline. When a modern tool produces a result in one command, come back to this model and ask which module-like step produced it. That question is more durable than any specific command. [[OSINT-Lifecycle]] describes the same idea at the domain level.


## Key Takeaways

1. Recon-ng is a modular, interactive reconnaissance framework.
2. It is a historical tool; verify module health before use.
3. Workspaces separate engagements and module options control targets.
4. Module output is a lead that needs corroboration.
5. Keep scope tight and delete collected data when finished.

## References

- [Recon-ng repository](https://github.com/lanmaster53/recon-ng) — project maintainers. Accessed 2026-11-27.
- [Recon-ng wiki](https://github.com/lanmaster53/recon-ng/wiki) — project maintainers. Accessed 2026-11-27.
- [theHarvester repository](https://github.com/laramies/theHarvester) — project maintainers. Accessed 2026-11-27.
- [SpiderFoot repository](https://github.com/smicallef/spiderfoot) — project maintainers. Accessed 2026-11-27.
- [RFC 3912 — WHOIS Protocol Specification](https://www.rfc-editor.org/rfc/rfc3912) — IETF. Accessed 2026-11-27.
- [RFC 7484 — RDAP](https://www.rfc-editor.org/rfc/rfc7484) — IETF. Accessed 2026-11-27.
- [Certificate Transparency](https://certificate.transparency.dev/) — CT project. Accessed 2026-11-27.
