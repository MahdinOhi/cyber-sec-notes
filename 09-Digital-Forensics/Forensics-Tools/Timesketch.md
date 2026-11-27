---
title: Timesketch
aliases:
  - Timesketch Collaborative Timeline
  - Timesketch DFIR
tags:
  - digital-forensics
  - log-analysis
  - tool
  - timeline
  - collaboration
type: tool
category: log-analysis
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Timesketch

> [!info]+ Key idea
>
> Timesketch is a collaborative timeline analysis platform that stores events in an indexed backend and lets several investigators search, tag, and annotate the same sketch. In forensics it is used to review output from parsers such as [[Plaso]] without altering the underlying evidence.

## 1. Fundamentals

### Definition and purpose

Timesketch is an open-source timeline analysis platform originally developed at Google and now maintained by a community project. It provides a web interface, an application programming interface, a command-line client, and an interactive notebook. Its purpose is to let investigators work together on one timeline.

The central object is a sketch. A sketch is a container for one or more timelines, plus searches, labels, comments, stories, and intelligence items. A timeline is a set of events imported from a parser such as Plaso, [[Hayabusa]], or a CSV export. Events are indexed so that queries return quickly even on large data sets.

In forensic practice, Timesketch is an analysis environment, not an acquisition or parsing tool. It receives derived data. The original evidence stays in the evidence store. See [[Original-vs-Forensic-Image-vs-Working-Copy]] for the distinction.

### Why the tool exists

A single investigator reading a super timeline can miss patterns. A team needs shared context: one analyst finds a suspicious process, another links it to a network connection, and a third writes the finding. Spreadsheet files passed by email do not support that work well. Timesketch adds shared annotations, saved searches, and stories so that context stays with the events.

The tool also separates data from interpretation. Events are imported as observations. Tags, labels, comments, and stories are analyst interpretation stored beside the events. That separation matches the requirement to keep observation, interpretation, and assumption distinct.

### Terminology defined at first use

- Sketch: a case container holding timelines, searches, annotations, and stories.
- Timeline: a named set of imported events inside a sketch.
- Event: one timestamped row with a message, timestamp, and attributes.
- Analyzer: a module that runs over a timeline to add tags or extract features.
- Label: a marker attached to an event, such as `suspicious` or `false-positive`.
- Story: a written narrative linked to specific events.
- Intelligence: indicator data attached to a sketch.
- API (Application Programming Interface): a programmatic way to read and write Timesketch objects.
- CLI (Command Line Interface): the `timesketch` command client.

### Supported operating systems and evidence formats

Timesketch runs as a server application, typically deployed with Docker and a helper script. The client can run on Windows, macOS, or Linux because it communicates over HTTP. The web interface runs in a browser.

| Input form | Import path | Notes |
|---|---|---|
| Plaso JSONL or CSV | Importer or web upload | Most common source |
| Hayabusa JSONL or CSV | Importer or web upload | Normalise time zone first |
| Generic JSON or CSV | Import from JSON or CSV guide | Must include a timestamp field |
| Direct API upload | API client | Used in automation |
| Zeek and other structured logs | Convert then import | Preserve source field |

The installation guide documents Docker deployment, an OpenSearch index prefix option, user creation, optional TLS, and user setup through OIDC (OpenID Connect) where configured.

### A simple example

An analyst exports a JSONL timeline from [[Plaso]] and imports it into a new sketch. They run the Sigma analyzer to tag known patterns. They search for a suspicious process name, label the matching events, and write a story that links those events to a network connection found by [[Wireshark]]. A second analyst opens the same sketch, reviews the labels, and adds a comment. Neither analyst modifies the source image.

## 2. Technical internals

### Architecture and components

Timesketch has a web front end, an application server, a database, and a search index. The diagram shows how derived timelines enter the system.

```mermaid
flowchart TD
  A["Parser output JSONL or CSV"] --> B["Importer or API"]
  B --> C["Sketch and timeline objects"]
  C --> D["Application database"]
  C --> E["OpenSearch index"]
  E --> F["Web user interface"]
  E --> G["Command line client"]
  E --> H["Interactive notebook"]
  F --> I["Labels comments and stories"]
  G --> I
  H --> I
  I --> J["Export and report"]
```

The importer creates timeline objects and indexes events. The application database holds sketches, users, annotations, and stories. The OpenSearch index holds event content for fast search. The web interface, CLI, and notebook are three clients over the same data. Annotations are stored separately from indexed events, which supports the observation and interpretation split.

### Data model and indexing

Each event has a timestamp, a message, and a set of attributes. Timestamps are indexed for range queries. Search queries operate on message text and attributes. The search query guide documents simple searches, time filters, and wildcard searches.

Analyzers run over timelines and add labels or extracted attributes. Documented analyzers include Tagger, Feature extraction, Sigma, and HashR. The Sigma analyzer applies Sigma rules to indexed events. Analyzer results are stored with provenance, so a reviewer can see which analyzer produced a label.

### Installation and dependencies

The documented deployment uses Docker. The administrator downloads a helper script, chooses an installation location, runs the deployment script, starts the system, and creates the first user. Optional steps include configuring an OpenSearch index prefix and enabling TLS. Upgrades and scaling are covered in the admin guide.

Dependencies are therefore substantial compared with a single-binary tool. For a teaching laboratory, use an isolated host or virtual machine. Do not place evidence on the server unless the storage and access controls are part of the authorised design. Check current version requirements in the official install guide before deployment.

### Interface

Timesketch offers three interfaces.

| Interface | Purpose | Example |
|---|---|---|
| Web UI | Visual timeline review, search, and annotation | Open a sketch, filter by time, label events |
| CLI | Automation and scripted queries | `timesketch search -q "text"` |
| Notebook | Exploratory analysis and data frames | Pandas-style analysis of events |
| API | Programmatic import and export | Custom pipelines |

### Important CLI patterns

The official CLI guide documents global options and subcommands. These patterns are verified from that guide.

| Command | Purpose |
|---|---|
| `timesketch --help` | Show global options and commands |
| `timesketch --output-format text [COMMAND]` | Choose text output |
| `timesketch search -q "term"` | Simple search in the default sketch |
| `timesketch search -q "term" --time-range START END` | Time-filtered search |
| `timesketch search -q "term" --return-fields domain` | Return selected fields for piping |
| `timesketch search-wildcard -q "message:*Eventlog*"` | Wildcard search |
| `timesketch sketch create --name "..." --description "..."` | Create a sketch |
| `timesketch sketch export --filename export.zip` | Export a sketch |
| `timesketch --sketch ID analyze list` | List analyzers |
| `timesketch --sketch ID --output-format text analyze results --analyzer NAME --timeline ID` | Read analyzer results |
| `timesketch --sketch ID events add --message "..." --date ...` | Add a manual event |

Exact flags can change between versions. Check `timesketch --help` on the installed client.

### Evidence integrity behaviour

Timesketch stores derived events. Importing a timeline does not change the parser output file or the evidence image. However, annotations and analyzer labels change the sketch state. Record sketch identifiers, import times, input file hashes, and analyzer versions in the case notes.

An export from Timesketch is analytical output. Its hash shows that the export has not changed, but it does not prove that the stored events were complete or correctly parsed.

## 3. Forensic analysis

### Observable evidence

Events in a sketch are observations imported from parsers. A search result shows the event timestamp, message, and attributes. An analyzer result shows which rule or logic produced a label. A story shows the analyst's narrative linked to events.

The interpretation is added by investigators through labels and comments. Keep the two separate in reporting. The fact that an event carries the label `suspicious` records an analyst judgement. It is not a property of the original artefact.

### Artifact creation and storage location

Original artefacts are created by operating systems and applications on the examined system. Timesketch creates its own artefacts: sketches, indexes, annotations, and exports. These live on the Timesketch server. The server must be included in the case record as a processing location.

### Supported and unsupported conclusions

Supported conclusions include which imported events matched a query, which labels were applied, and how events relate in time within the indexed data set. A sketch supports collaborative review and a documented chain of analyst reasoning.

Unsupported conclusions include completeness of the underlying collection and accuracy of source clocks. Timesketch displays what was imported. It cannot show events that were never collected or parsed. See [[Missing-Log-Analysis]].

### Reliability and limitations

- Search quality depends on import mapping and field names.
- Time zone errors in source data carry into the sketch.
- Analyzer labels are generated by rules and can be false positives.
- A shared sketch can be changed by several users; access control and audit records matter.
- Large imports need adequate index storage and memory.
- Server availability affects access; exports provide a durable copy.

### Correlation

Timesketch is designed for correlation. Import [[Plaso]] output together with [[Hayabusa]] alerts, [[EvtxECmd]] exports, and network metadata. Add a source field to every event during import. Use time filters and saved searches to test hypotheses. See [[Event-Correlation]] and [[Incident-Reconstruction]].

### Alternative explanations

A cluster of events can come from an install, a scan, or an attack. A label applied by an analyzer can be a false positive. A missing event can be absent from the source or lost in import. State these alternatives and check the import log and source file before concluding.

## 4. Practical implementation

### Preparing an authorised workspace

Deploy Timesketch in an isolated laboratory. Download the helper script from the official site and follow the current installation guide. Validation status: NOT_TESTED; commands checked against official documentation but not executed here.

```bash
# Follow the current official install guide for the helper script name.
curl -L -o timesketch-install.sh https://timesketch.org/install.sh
chmod +x timesketch-install.sh
./timesketch-install.sh --help
```

The `curl` command fetches the helper script. The help flag shows current options before any installation changes are made. Verify the URL and script contents against the official documentation for the deployed version. Do not run an installer without reading it.

### Importing a timeline

Import is normally done through the web interface or the importer documented under "Uploading timelines". A typical JSONL file comes from `psort.py -o jsonl` in [[Plaso]].

```bash
psort.py -o jsonl /case/output/plaso/case.plaso > /case/output/timesketch/case.jsonl
sha256sum /case/output/timesketch/case.jsonl
```

The first line exports Plaso events. The second records the hash of the imported file. Upload the file through the documented importer and record the resulting sketch identifier.

### Searching with the CLI

```bash
timesketch --output-format text search -q "powershell" \
  --time-range 2026-01-15T00:00:00 2026-01-16T00:00:00
```

The command searches the default sketch for `powershell` within a time range. Expected output is a list of matching events with timestamps and messages. The exact events depend on the dataset and are not invented here.

### Running an analyzer

```bash
timesketch --sketch 1 --output-format tabular analyze list
timesketch --sketch 1 --output-format text analyze results \
  --analyzer account_finder --timeline 3
```

The first command lists available analyzers for sketch 1. The second reads results from the `account_finder` analyzer for timeline 3. Analyzer names and identifiers must be read from the running system, not assumed.

### Interpreting output

Illustrative event fields, not captured output:

```text
datetime,timestamp_desc,message,source,label
```

A label attached by an analyzer is a derived judgement. Verify the event in the source timeline before using it in a finding. A comment written by a colleague is an analyst statement, not new evidence.

### Common errors and troubleshooting

| Symptom | Likely cause | Response |
|---|---|---|
| Import rejects the file | Missing timestamp field or wrong format | Check the import guide and file structure |
| Events show wrong times | Source time zone not normalised | Re-import with corrected times and record the change |
| Analyzer produces no results | Rule not applicable to event types | Check event fields and analyzer documentation |
| Search returns nothing | Field names differ from query | Use wildcard search or inspect event attributes |
| Server unavailable | Docker service or resource issue | Check admin troubleshooting guide and service status |

### Validation procedure

Compare the event count in the sketch with the row count of the imported file. Sample five events and verify each against the parser output. Record the sketch ID, timeline ID, import hash, analyzer names, and export hash. Archive an export of the sketch so that annotations survive a server rebuild.

## 5. Advanced techniques

### Automation through the CLI

```bash
#!/usr/bin/env bash
set -euo pipefail
SKETCH=1
timesketch --sketch "$SKETCH" --output-format json analyze list > /case/output/timesketch/analyzers.json
timesketch --sketch "$SKETCH" --output-format json sketch export \
  --filename /case/output/timesketch/sketch-export.zip
sha256sum /case/output/timesketch/sketch-export.zip
```

The script records analyzer availability and exports the sketch with its annotations. It writes to a case output directory. Validation status: NOT_TESTED.

### Collaboration discipline

Assign one analyst as sketch owner. Require each label to include a short comment with the reason. Use stories to link events into a narrative, but keep unsupported inference in a separate section. Because several users can change a sketch, record who applied each annotation. See [[Forensic-Documentation]].

### Large-scale timelines

For large cases, split sketches by host or by evidence source and keep a common naming scheme. Use the documented index prefix option to isolate deployments. Export regularly; an index rebuild is not a substitute for an archived export.

### Detection engineering

Use the Sigma analyzer to tag events with known patterns. Keep the rule set version in the case record. A rule change can alter labels on re-run, so do not overwrite an annotated sketch without archiving it first. Compare with [[Hayabusa]] detections to see whether both tools agree.

### Research and notebooks

The interactive notebook supports exploratory analysis of events, such as counting events by hour or by host. Treat notebook output as analytical output. Save the notebook with the case record so that another analyst can reproduce the steps.

## Related notes

- [[Plaso]] —produces the super timelines that Timesketch reviews.
- [[Hayabusa]] —Windows event log alerts that can be imported.
- [[EvtxECmd]] —source-level verification of event rows.
- [[Chainsaw]] —triage detections to compare with analyzer labels.
- [[Event-Correlation]], [[Timeline-Reconstruction]], [[Incident-Reconstruction]].

### Worked example: from parsed events to a shared finding

This example shows how a team uses a sketch without confusing stored events with analyst opinions. The question is whether a suspicious process event and a network connection event occurred close together on the same host. The inputs are a Plaso JSONL export and a Hayabusa JSONL alert file. Both come from verified working copies.

The analyst creates a sketch named with the case number and imports each file as a separate timeline. A source field is added during import where the format permits it; otherwise the timeline names themselves record the source. The import log and the input file hashes are archived. The sketch now contains observations from two parsers. It does not yet contain a conclusion.

Next the analyst runs a documented analyzer to tag known patterns. The analyzer name and version are recorded. Labels are treated as analyst or analyzer judgements, not as new evidence. A second analyst reviews the same events and adds comments with reasons. Because several users can change a sketch, each annotation should name its author. The case record stores the sketch identifier and the export hash.

| Sketch object | Nature | Reporting treatment |
|---|---|---|
| Imported event | Observation from a parser | Cite the source file and parser |
| Analyzer label | Rule-based judgement | State rule name and version |
| Analyst label | Human judgement | State author and reason |
| Story | Narrative linking events | Separate supported links from hypotheses |
| Intelligence item | Indicator data | Record source and confidence |

The search step tests the hypothesis. A time-filtered search for the process name returns a small set of events. A second search for the destination address returns network events. The analyst compares timestamps after confirming that both imports used the same timezone. If they did not, the comparison is invalid until normalised. The observation is that events from two sources appear within the same interval. The interpretation is that the process and the connection may be related. The assumption that the process caused the connection remains open.

The final step is an export with annotations. The export is archived with its hash. If the server is rebuilt, the export preserves both events and reasoning. Without it, a sketch is only as durable as the deployment. See [[Forensic-Documentation]] for the reporting standard.

A useful discipline is to review one negative case. The analyst searches for a process name that was not alerted and confirms that no label was applied. This guards against confirmation bias. It also reveals whether the analyzer covered the relevant event type. An analyzer that never runs on a given timeline is a coverage gap, not a clean result.

## References

- [Timesketch Documentation](https://timesketch.org/) — Timesketch Project. Accessed 2026-11-27.
- [Timesketch Install Guide](https://timesketch.org/guides/admin/install/) — Timesketch Project. Accessed 2026-11-27.
- [Timesketch Command Line Client](https://timesketch.org/guides/user/cli-client/) — Timesketch Project. Accessed 2026-11-27.
- [Timesketch Import from JSON or CSV](https://timesketch.org/guides/user/import-from-json-or-csv/) — Timesketch Project. Accessed 2026-11-27.
- [Timesketch Analyzers](https://timesketch.org/guides/user/analyzers/) — Timesketch Project. Accessed 2026-11-27.
- [Timesketch GitHub Repository](https://github.com/google/timesketch) — Timesketch Project. Accessed 2026-11-27.
- [Plaso Documentation](https://plaso.readthedocs.io/) — log2timeline Team. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006, historical guidance. Accessed 2026-11-27.
