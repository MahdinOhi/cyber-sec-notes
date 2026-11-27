---
title: Log Formats
aliases:
  - Log File Formats
  - Log Encoding Schemas
tags:
  - digital-forensics
  - log-analysis
  - concept
type: concept
category: log-analysis
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Log Formats

> [!info]+ Key idea
>
> A log format defines how event records are encoded on disk or in transit. Plain text, structured text, and binary formats each preserve and lose different information, so an investigator must identify the format before parsing and keep the raw record for audit.

## 1. Fundamentals

### Definition and purpose

A log format is the encoding used to write event records. It specifies the order of fields, the separators between them, the character encoding, and any header or framing. Common formats include plain text lines, delimiter-separated values, JSON (JavaScript Object Notation), XML (Extensible Markup Language), syslog messages, and binary event logs.

The purpose of a format is to make records machine-readable and compact enough to store. Different systems chose different solutions. A web server may write one line per request with space-separated fields. A Windows host writes binary event records into a dedicated file. A cloud service emits JSON objects. An investigator who recognises the format can parse it reliably; one who guesses will misread fields.

This note complements [[Event-Records]], which describes what a record contains. It also supports [[Timestamp-Formats]], because the timestamp encoding is part of the format. [[Linux-System-Logs]] and [[Windows-Event-Logs]] apply these ideas to specific sources.

Formats also reflect their age. Early Unix tools wrote lines to text files because text was portable and easy to read with simple commands. Windows introduced a structured binary event log because it could support templates and fast filtering. Web servers adopted access-log formats that were compact enough to write at high request rates. Cloud services favour JSON because it maps naturally to application objects. None of these choices was made with forensics as the primary goal, which is why the investigator must adapt to them rather than expect a uniform record.

### Why format matters forensically

Parsing is a transformation. It converts bytes into fields. Every transformation can lose information. A parser that assumes a fixed field count may drop a message with an extra space. A parser that decodes text as UTF-8 (Unicode Transformation Format, 8-bit) may fail on an older Latin-1 message. A parser that reads a binary record with the wrong schema may show wrong field values.

Because parsing can lose data, the raw log must be preserved. A derived table is useful but cannot replace the original bytes. If a parsed field is later questioned, the analyst returns to the raw record. This is the same principle applied to packet analysis in Module 07, where derived exports never replace the capture.

### Terminology defined at first use

- Delimiter: a character that separates fields, such as a comma or a space.
- Schema: the definition of field names and types for a record.
- Encoding: the mapping of characters or values to bytes.
- Framing: the structure that marks where one record ends and the next begins.
- Parser: a program that converts a formatted record into fields.
- Schema evolution: a change in the fields or their meaning over time.
- Escape sequence: a notation for representing a character that would otherwise be ambiguous.

### A simple example

A web server writes a line with a remote address, a user name, a timestamp, a request, a status code, and a byte count. A comma-separated format would place commas between fields. A JSON format would name each field explicitly. The comma-separated line is smaller, but a comma inside a user agent string must be escaped. The JSON object is larger but self-describing. Both can be parsed, but the JSON record is less dependent on a fixed field order.

## 2. Technical internals

### Categories of format

Log formats fall into three broad categories.

```mermaid
flowchart TD
  A["Log formats"] --> B["Plain text"]
  A --> C["Structured text"]
  A --> D["Binary"]
  B --> E["Syslog lines and web access lines"]
  C --> F["JSON, XML and CSV"]
  D --> G["EVTX and journal files"]
  E --> H["Parsing depends on delimiters"]
  F --> I["Parsing depends on schema"]
  G --> J["Parsing depends on format specification"]
```

The diagram shows that parsing depends on different knowledge for each category. Plain text needs delimiter rules. Structured text needs a schema. Binary needs a format specification. An analyst should identify the category before writing a parser.

### Plain text formats

Plain text records are lines of characters. Syslog is a common example. RFC 3164 describes the older BSD (Berkeley Software Distribution) syslog format, and RFC 5424 describes the newer structured format. A web access log often uses a space-separated or delimiter-separated line with quoted fields.

Plain text is easy to read with a text editor and easy to search with tools such as `grep`. It is also fragile. A field that contains the delimiter must be quoted or escaped. If the application changes its message wording, a parser built on the old wording fails. Character encoding may be inconsistent across sources.

A common access-log format places a quoted request string between two fields. A parser that splits on spaces without respecting quotes will treat each word of the request as a separate field. The result looks like a table but the columns are wrong. An investigator should test a parser against a record known to contain a quoted value and verify that the value stays in one field. This small check prevents a subtle class of errors that can survive into a final report.

The table below compares common delimiter choices.

| Delimiter | Advantage | Risk |
|---|---|---|
| Space | Compact, common in system logs | Fields containing spaces need quoting |
| Comma | Common in exports and spreadsheets | Commas inside values need escaping |
| Tab | Rarely appears in text values | Hard to read without a viewer |
| Pipe | Rare in natural text | Still needs escaping in crafted values |

### Structured text formats

JSON records store field names alongside values. A JSON Lines file contains one JSON object per line, which makes it both structured and easy to append. XML records use tags and are common in older enterprise systems. CSV (comma-separated values) is a table format with a header row.

Structured formats reduce dependence on field order. A parser can find a field by name. However, schemas still evolve. A field may be renamed, removed, or given a different type. A parser should tolerate missing fields and unexpected ones rather than failing.

JSON is self-describing but not self-validating. Two producers can use the same field name for different values, such as a user name in one system and a display name in another. XML can carry a schema definition, but many producers omit it. CSV depends entirely on its header row, and a file without a header requires the analyst to infer column meaning from documentation. In every case the source documentation is part of the evidence interpretation. A field name alone is not enough to support a claim.

### Binary formats

Windows event logs use the EVTX (Event Log XML) format. It stores records in binary chunks with an XML-based schema embedded. The systemd journal uses a binary format with indexed fields. Binary formats are compact and support fast queries, but they require a specialised parser. [[EvtxECmd]] and [[Journald]] cover the practical tools.

A binary file may contain slack space with records that were previously written. Recovering those records requires a parser that understands the file's internal structure. The result is derived evidence and must be validated. A partial recovery must be labelled as such.

Binary formats often store timestamps in a numeric form that is not human-readable. A Windows event time may be a count of intervals from a fixed start date. A journal field may be a 64-bit integer. Converting these values requires the correct specification, including timezone assumptions. An error in the conversion shifts every record in the file. The investigator should verify converted times against a known event, such as a reboot, before relying on them.

### Framing and multi-line records

A record may span several physical lines. An application stack trace is a common example: the first line contains the timestamp and event type, and following lines contain details. A naïve line-based parser treats each line as a separate record and breaks the meaning. An investigator should detect multi-line records by looking for lines that do not begin with a timestamp.

Some formats append a newline at the end of each record. Others use a length prefix. When a log file is truncated, the final record may be partial. A partial record should be preserved and reported, not discarded.

## 3. Forensic analysis

### Observed evidence

The first observation is the format itself. The analyst records the file name, size, encoding, delimiter, and schema version where known. The second observation is the set of records that parse successfully. The third is the set that do not. Failed records are evidence too; they may be malformed, from a different source, or written in a changed format.

A record that parses into a field called `user` is an observation about the record. It is not proof of a human user. The format determines the field name, not its real-world meaning.

### Artifact creation and storage location

Parsed tables are derived artifacts. They should be written to a separate directory and hashed. A parser that normalises several formats into one schema must keep a column for the original format and event identifier. This allows a reviewer to trace a value back to the raw record.

When a binary log is exported to text, the export is a derived representation. It may omit binary fields or translate values. The original binary file remains primary evidence. [[Evidence-Integrity]] applies to both.

### Recovery method

Recovery begins by identifying the format from file headers and sample records. The analyst then selects a parser that understands that format, runs it on a working copy, and compares the parsed record count with an independent count such as line count or event count from the source tool. A large discrepancy means parsing failed.

For binary formats, the analyst may use a vendor tool and a second independent parser. Agreement increases confidence. Disagreement must be explained before either output is used in a finding.

### Supported and unsupported conclusions

A format supports conclusions about the bytes in the log and the fields decoded from them. It does not prove that the fields are accurate descriptions of the world. A status code is what the source wrote. A timestamp is what the source clock reported.

An analyst cannot conclude that events absent from a parsed table did not occur. Parsing may have skipped them. Absence must be checked against the raw log and against other sources.

A practical check is to compare three counts: the number of physical lines in a text log, the number of records reported by the source tool, and the number of rows produced by the parser. If all three agree, confidence is higher. If they differ, the difference must be explained. A parser may merge multi-line records, which legitimately reduces the count. It may also skip malformed lines, which is a loss. The explanation belongs in the case notes.

### Alternative explanations and reliability

A parsing failure may be caused by an unsupported format, a schema change, a corrupted file, or a deliberate alteration. A field with an unexpected value may be a new application version, a misconfiguration, or injected data. The analyst lists alternatives and checks the format documentation.

Consider a log that suddenly switches from comma separation to tab separation midway through the file. One explanation is an application upgrade. A second is that two sources were concatenated by a collection script. A third is that an attacker replaced part of the file. The bytes show the change; they do not explain it. Checking the collector configuration and the file modification record would separate these possibilities. Until then the analyst should parse the two sections separately and label them.

Reliability depends on the parser and the preservation of the raw file. A parser that is not version-controlled may change behaviour between runs. Record the tool name, version, and command.

### Correlation

Correlation across formats requires field mapping. A user name in a web log and an account name in a Windows event may refer to the same identity, but the formats do not establish that. Use additional evidence such as a directory service record. Before joining, normalise timestamps as described in [[Timestamp-Formats]] and [[Timezones]].

A mapping table should record three things for each source: the original field name, the canonical field name, and any transformation applied. A transformation may be a case fold, a timezone conversion, or a value lookup. Recording it makes the join auditable. Without the table, a reviewer cannot tell whether two values were genuinely equal or were made equal by a parser.

## 4. Practical implementation

### Identification workflow

1. Record the file name, size, and hash.
2. Inspect the first bytes with a hexadecimal viewer or `file` command.
3. Read several sample records from different parts of the file.
4. Determine the delimiter, encoding, and framing.
5. Identify the producing source and its format documentation.
6. Choose a parser and test it on a small sample.
7. Compare parsed counts with an independent count.
8. Run the parser on the full working copy and hash the output.

### Command examples

Identify a file type from its header.

```bash
file case01/log-sample
```

Purpose: ask the operating system to identify the file from its bytes. Expected output: a description such as ASCII text or data. Interpretation: a result of data suggests a binary format. Limitations: `file` can be wrong for unusual logs.

Show the first lines of a plain-text log.

```bash
head -n 5 case01/access.log
```

Purpose: inspect delimiter and field order. Expected output: five lines. Interpretation: fields are visible but their meaning needs source documentation. Limitations: the first lines may not show later schema changes.

Parse JSON Lines with `jq`.

```bash
jq -c '{time: .ts, user: .user, event: .event}' case01/events.jsonl
```

Purpose: print three named fields from each object. Expected output: one compact object per line. Interpretation: named fields reduce dependence on order. Limitations: a missing field yields a null value.

Parse a delimiter-separated log with Python.

```python
import csv
import json

rows = []
with open("case01/access.log", encoding="utf-8", errors="replace") as handle:
    for line in handle:
        if not line.strip():
            continue
        parts = line.rstrip().split()
        if len(parts) >= 7:
            rows.append({
                "raw": line.rstrip(),
                "remote": parts[0],
                "status": parts[-2],
                "bytes": parts[-1],
            })
with open("case01/derived/access-parsed.jsonl", "w") as handle:
    for row in rows:
        handle.write(json.dumps(row) + "\n")
print("parsed:", len(rows), "skipped:", sum(1 for _ in open("case01/access.log")) - len(rows))
```

Objective: convert a space-separated access log into JSON Lines while keeping the raw line. Dependencies: Python 3 standard library. Structure: each row is a dictionary with four fields. Expected output: parsed and skipped counts. Interpretation: skipped lines need manual review. Error handling: replacement characters avoid decode errors. Evidence implications: the output is derived and must be hashed. Limitations: the split assumes a fixed layout and will misread quoted fields containing spaces.

### Workflow summary

1. Preserve and hash the raw log.
2. Identify the format and the producing source.
3. Document encoding, delimiter, framing, and schema version.
4. Parse a sample and compare counts.
5. Parse the full working copy into a derived file.
6. Keep raw fields alongside parsed values.
7. Hash the derived file and record the parser version.
8. Report any records that failed to parse and keep them in the raw evidence store.

A reviewer should be able to repeat each parsing step from the notes alone and obtain the same field values. Record the parser version, the source file hash, and the format identified at the start of the workflow so that a later review can confirm the transformation.

## 5. Advanced techniques

### Schema evolution

A source may change its schema during the period of interest. An investigator should detect the change by looking for lines with a different field count or different field names. Parse each schema version separately and label rows with the version. Joining them without labels can create a false impression of consistency.

### Large-scale processing

At scale, logs are indexed by field. An index may normalise values, which can hide the original form. Preserve the raw store and retrieve original records for any cited event. Use sampling for exploration but not for final counts.

### Binary recovery and carving

Some binary log formats allow recovery of deleted records from slack space. This is analogous to file carving in [[File-Carving]]. Recovered records must be validated against the format specification and labelled as recovered. A single recovered record is weak evidence; corroboration is needed.

### Encrypted and cloud formats

Cloud providers often emit structured records with documented schemas. They may redact fields. Encrypted fields cannot be parsed without keys that the investigator may not have. [[Cloud-Audit-Logs]] covers these limitations. Report the redaction rather than guessing the content.

### Anti-forensic indicators

An attacker may write records in a foreign format to confuse a parser, or alter a schema definition. An unexpected format in the middle of a log is a lead worth recording and checking against configuration history. [[Log-Tampering-Indicators]] describes related signs. Verify with the source configuration before calling it tampering.

> [!warning]+ Parsing rule
>
> Never discard records that fail to parse. Preserve them, count them, and report them. A parsing failure is an observation about the log, not proof that the records are meaningless.

## References

- [RFC 3164: The BSD Syslog Protocol](https://www.rfc-editor.org/rfc/rfc3164) — IETF. Accessed 2026-11-27.
- [RFC 5424: The Syslog Protocol](https://www.rfc-editor.org/rfc/rfc5424) — IETF. Accessed 2026-11-27.
- [RFC 8259: The JavaScript Object Notation (JSON) Data Interchange Format](https://www.rfc-editor.org/rfc/rfc8259) — IETF. Accessed 2026-11-27.
- [Microsoft EVTX documentation](https://learn.microsoft.com/en-us/windows/win32/eventlog/event-file-format) — Microsoft. Accessed 2026-11-27.
- [systemd journal file format](https://systemd.io/JOURNAL_FILE_FORMAT/) — systemd project. Accessed 2026-11-27.
- [jq documentation](https://jqlang.github.io/jq/manual/) — jq project. Accessed 2026-11-27.
- [Python documentation](https://docs.python.org/3/) — Python Software Foundation. Accessed 2026-11-27.
- [NIST SP 800-92](https://csrc.nist.gov/pubs/sp/800/92/final) — NIST. September 2006. Historical guidance. Accessed 2026-11-27.
