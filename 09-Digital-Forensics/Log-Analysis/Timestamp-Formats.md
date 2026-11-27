---
title: Timestamp Formats
aliases:
  - Log Timestamp Encodings
  - Time Value Formats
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

# Timestamp Formats

> [!info]+ Key idea
>
> A timestamp is a number or string that a source uses to report time. Formats differ in precision, timezone marking, and reference point, so an investigator must convert them to a common scale while preserving the original value for audit.

## 1. Fundamentals

### Definition and purpose

A timestamp is the encoded time value attached to a record. It may be a readable string such as `2026-11-27T10:00:00Z` or a number such as `1764234000`. The purpose is to place an event in time so that events can be ordered and correlated across sources.

The format matters because the same instant can be written in many ways. A string may include a timezone offset or omit it. A number may count seconds from a fixed reference or count intervals from another reference. An analyst who misreads the format shifts events by minutes, hours, or years. A small error can change the apparent order of an incident.

This note describes common timestamp formats and how to handle them. [[Timezones]] explains the meaning of offsets. [[Clock-Synchronization]] explains how clocks are kept accurate. [[Log-Formats]] explains where timestamps sit inside a record.

### Why timestamps are unreliable by default

A timestamp is produced by a clock. The clock may be wrong, drifting, or set to a local timezone with no marker. A source may write the time when an event occurred or the time when the record was written. Those can differ. A log shipper may add its own ingestion time, which is a third value.

Because of these uncertainties, an investigator never treats a timestamp as an absolute truth. The format, timezone, clock source, and meaning must be recorded. Converted values are derived data. The original string or number must remain available.

The study of time in forensics has a long history in file systems. [[File-Timestamps]] describes how file systems record creation, modification, and access times with different semantics. Log timestamps add another layer because they are written by software rather than by the file system. A log record may be written hours after the event it describes. Understanding both layers helps an analyst decide which time is relevant to a question.

### Terminology defined at first use

- Epoch: a fixed reference instant from which a numeric timestamp counts.
- UTC (Coordinated Universal Time): the primary time standard used for global coordination.
- Offset: the difference between a local clock and UTC, such as `+02:00`.
- Precision: the smallest time unit represented, such as seconds or microseconds.
- Ambiguous time: a local time that occurs twice or not at all because of a daylight saving transition.
- Normalisation: the conversion of timestamps from several formats to one common scale.
- Leap second: an occasional extra second added to coordinated time.

### A simple example

A web log contains the string `27/Nov/2026:10:00:00 +0000`. A Windows event contains a numeric value counting 100-nanosecond intervals since 1601. A packet capture contains epoch seconds. An investigator converts all three to UTC, keeps the original values, and records the conversion. The converted times allow ordering. The original values allow audit.

## 2. Technical internals

### Common timestamp formats

The table below summarises formats encountered in forensic logs.

| Format | Example form | Reference or meaning | Precision |
|---|---|---|---|
| Unix epoch | `1764234000` | Seconds since 1970-01-01 UTC | Seconds or fractions |
| RFC 3339 | `2026-11-27T10:00:00Z` | ISO-style string with explicit UTC marker | Fractions optional |
| Syslog RFC 3164 | `Nov 27 10:00:00` | Local time, no year, no timezone | Seconds |
| Syslog RFC 5424 | `2026-11-27T10:00:00.123Z` | Structured timestamp with offset | Fractions possible |
| Web access log | `27/Nov/2026:10:00:00 +0000` | Local time with numeric offset | Seconds |
| Windows FILETIME | 64-bit integer | 100-nanosecond intervals since 1601-01-01 UTC | 100 nanoseconds |
| Windows event time | numeric or string | Depends on export tool | Fractions possible |
| Journal | numeric field | Epoch microseconds in many configurations | Microseconds |

Each format has traps. The older syslog form omits the year, so an analyst must infer it from context. A web log may use a timezone offset that changes with daylight saving. A numeric value may be signed or unsigned. An export tool may already convert a value, so the analyst must know which stage produced the number.

The older syslog format deserves special caution. Because it has no year and no timezone, a single line cannot be placed precisely in time. An analyst infers the year from the file's context and the offset from host configuration. Both are assumptions, and the report should say so. When an incident crosses a new year boundary, a line from January may belong to the previous year. This is a real problem in long logs that use the older format.

### Epoch seconds

Unix epoch time counts seconds from 1 January 1970 in UTC. It is timezone independent, which makes it useful for merging sources. Many tools can also produce milliseconds or microseconds by multiplying or dividing. A negative value indicates a time before the reference, though few forensic logs contain one.

Epoch seconds are compact and easy to sort numerically. They are not human-readable, so an analyst should convert them for reporting while keeping the numeric value in the derived table. A common error is treating milliseconds as seconds. A value around 1.7 billion is seconds; a value around 1.7 trillion is milliseconds. Checking the magnitude prevents a date thousands of years in the future.

A related error is confusing elapsed time with clock time. Some tools report seconds since the start of a process or a capture. Those values cannot be compared with a wall-clock timestamp without a known start point. The analyst should read the field name and documentation to decide which kind of value is present. A field named `uptime` is elapsed time. A field named `timestamp` is usually clock time.

### ISO-style and RFC 3339 strings

RFC 3339 defines a readable format with an explicit offset. A trailing `Z` means UTC. An offset such as `+02:00` means local time is two hours ahead of UTC. Fractions of a second are optional. This format is self-describing and is common in JSON (JavaScript Object Notation) logs.

The advantage is clarity and the ability to sort values as strings when they share the same offset. The risk is that producers may omit the offset or use a similar but non-compliant format. A parser should reject a string without an offset rather than guessing. If a source is known to write local time without a marker, the analyst supplies the offset from configuration and records that decision.

### Windows numeric times

Windows FILETIME counts 100-nanosecond intervals from 1 January 1601 in UTC. Converting it to epoch seconds requires subtracting the difference between the two reference dates and dividing by ten million. In practice an analyst uses a library function rather than performing the arithmetic by hand, because an error in the constant shifts every record.

Windows event exports may present times as strings rather than raw FILETIME values. The export tool performs the conversion. Record which tool was used, because different tools apply different timezone settings.

Another Windows-specific value is the 32-bit Unix time used in some file systems and APIs. It counts seconds from 1970 and will roll over in 2038 on systems that still use a signed 32-bit integer. Logs from older equipment near that boundary may show surprising dates. The investigator should identify the width of the field before interpreting an extreme value, rather than assuming a corrupted record.

### Ambiguity and daylight saving

In regions that observe daylight saving, a local clock goes forward in spring and back in autumn. One local hour is skipped in spring and repeated in autumn. A timestamp written without an offset during the repeated hour is ambiguous: it could refer to two instants one hour apart. An investigator must resolve this using an offset, a sequence number, or another source. If the ambiguity cannot be resolved, the report should say so.

Leap seconds are rare and handled differently by different systems. A system that does not account for a leap second may be one second off. For most investigations this is negligible, but it matters when correlating high-precision records from different vendors.

Daylight saving also affects sorting. When clocks go back, events in the repeated hour may appear out of order if they are sorted as local strings. Converting to UTC removes the ambiguity only when an offset is present. Without an offset, the analyst must use the transition rule for the region and date. That rule may have changed over time, so it should be looked up rather than assumed from present practice.

## 3. Forensic analysis

### Observable evidence

The first observation is the timestamp string or number as written. The analyst records it verbatim. The second observation is the format, identified from structure and source documentation. The third is the converted value under a stated offset.

A converted value is not a new observation. It is a transformation of one. The report should say, for example, that a record with timestamp `10:00:00 +0200` converts to `08:00:00Z`. Both forms can be shown.

Precision is part of the observation. A value recorded to the second cannot support a claim about milliseconds, even if the converted value is displayed with a decimal point. A parser that adds `.000` to a second-precision value creates a false impression of accuracy. The derived table should carry a precision column so that a reader can see the limit.

### Artifact creation and storage location

Converted timestamps live in derived tables. The derived table must keep a column for the original value. A table that overwrites the raw value with the converted one destroys the ability to audit the conversion. [[Event-Records]] explains the same requirement for other fields.

When a source provides several time fields, such as event time and ingestion time, keep all of them. The difference between them may be forensically useful. It can reveal buffering or a delayed forwarder.

### Recovery method

Recovery starts with a sample of raw records from the beginning, middle, and end of the file. The analyst identifies the format and checks whether it changes. Then a parser converts values using documented offsets. The parser should be tested against a known event, such as a reboot recorded in another source. A mismatch indicates a wrong offset or a wrong format. A correct conversion agrees with the independent source within the stated precision and tolerance.


### Supported and unsupported conclusions

Converted timestamps support ordering when the clock uncertainty is smaller than the gap between events. They do not support fine ordering when events fall within the uncertainty. They do not prove that a clock was correct.

A report should state the timezone and offset used for each source. If an offset was assumed rather than recorded, that assumption must be visible. An assumed offset is weaker evidence than one taken from configuration.

### Alternative explanations and reliability

An unexpected time may be caused by a wrong offset, a drifting clock, a source that writes record creation time instead of event time, or a parser error. The analyst lists these alternatives and checks configuration. A timestamp that is exactly one hour off suggests a daylight saving issue. A timestamp that drifts over hours suggests clock drift.

Reliability depends on the source clock and the conversion. [[Clock-Synchronization]] explains how clocks are maintained. [[Timezones]] explains offsets. Neither can be assumed without evidence.

A useful diagnostic is to compare the same event recorded by two sources. A reboot may appear in an operating system log and in a monitoring system. If the reported times differ by a constant amount, the difference is an offset. If the difference changes over time, the clocks are drifting. A constant offset can be corrected with a documented value. Drift requires a model and carries more uncertainty.

### Correlation

Correlation requires all timestamps on one scale. Convert to UTC before sorting. Keep precision information so that a reader knows when two times are equal only at second resolution. Join by event keys, not by time alone, wherever possible. [[Event-Correlation]] describes the general method.

A practical rule is to define a tolerance window for each source before joining. A window of one second is reasonable for second-precision logs from synchronized hosts. A window of several minutes may be necessary for unsynchronized cloud records. The window should be recorded and applied consistently. A join that falls outside the window should be reported as a possible association, not a match.

## 4. Practical implementation

### Conversion principles

Always keep the raw value. Record the source, format, offset, and conversion tool. Convert to UTC for sorting. Use a library rather than hand-written arithmetic for numeric formats. Test the conversion against a known event.

### Command examples

Show the system timezone and UTC time.

```bash
date
date -u +"%Y-%m-%dT%H:%M:%SZ"
```

Purpose: compare local time with UTC. Expected output: two lines with possibly different clock values. Interpretation: the difference is the current offset. Limitations: it does not reveal the offset in effect during an older log.

Convert an epoch value to a readable UTC string with Python.

```python
from datetime import datetime, timezone

epoch = 1764234000
print(datetime.fromtimestamp(epoch, tz=timezone.utc).isoformat())
```

Objective: convert seconds since the epoch into an ISO-style UTC string. Dependencies: Python 3 standard library. Expected output: a string such as `2026-11-27T10:00:00+00:00`. Interpretation: the value is a transformation of the input. Error handling: a value in milliseconds would produce a far-future date, which is a useful sanity check. Evidence implications: keep the epoch value in the derived table. Limitations: the code assumes the input is seconds.

Parse a mixed set of timestamp formats with Python.

```python
from datetime import datetime, timezone

def parse(value, fmt, offset_hours=0):
    from datetime import timedelta
    local = datetime.strptime(value, fmt)
    zone = timezone(timedelta(hours=offset_hours))
    return local.replace(tzinfo=zone).astimezone(timezone.utc)

print(parse("27/Nov/2026:10:00:00 +0000", "%d/%b/%Y:%H:%M:%S %z"))
print(parse("2026-11-27 10:00:00", "%Y-%m-%d %H:%M:%S", 2))
```

Objective: convert two log formats to UTC. Dependencies: Python 3 standard library. Expected output: two UTC timestamps. Interpretation: the second value depends on the assumed offset of two hours. Error handling: an unmatched format raises an exception. Evidence implications: record the assumed offset. Limitations: `%z` handles numeric offsets but not named zones.

### Workflow summary

1. Preserve and hash the raw log.
2. Identify the timestamp format from samples and documentation.
3. Record whether the timestamp is event time, record time, or ingestion time.
4. Determine the timezone or offset for each source.
5. Convert to UTC with a tested parser.
6. Keep raw and converted values side by side.
7. Record precision and uncertainty for every converted source.

8. Sort and correlate only after conversion, and apply a documented tolerance window to every join.

A reviewer should be able to repeat each conversion from the notes alone and obtain the same UTC values.

## 5. Advanced techniques

### Automation and regression tests

Keep a small sample log with known timestamps as a regression test for conversion scripts. When a library changes, the test reveals the change. Record library versions with every result. A conversion bug that shifts all events by an hour can otherwise survive unnoticed through an entire investigation.

### Large-scale processing

At scale, conversion is performed during ingestion. The index may store only the converted value. Preserve the raw log and the ingestion configuration so that a reviewer can verify the conversion. Sampling is acceptable for exploration but not for final time claims.

### Cross-source drift

Two clocks may agree at the start of a capture and diverge later. A single offset is then insufficient. An investigator can estimate drift from repeated events observed at both sources, such as a heartbeat. The estimate is an interpretation and should be labelled. [[Clock-Synchronization]] covers the underlying mechanism.

### Ambiguous and missing timestamps

A record may lack a timestamp or contain an impossible value. Such records should be preserved and reported. Do not assign a guessed time unless the guess is documented and justified. A missing timestamp weakens correlation but does not make the record irrelevant.

An impossible value, such as a date in the future relative to acquisition, may be a clock error, a parser bug, or a deliberate value. Check the raw bytes to confirm the parsed value before drawing a conclusion. If the raw value is correct, report the anomaly and exclude the record from time-based joins while retaining it in the evidence set.

### Anti-forensic indicators

An attacker may change a system clock to confuse a timeline. Signs include a sudden jump in timestamps, events out of sequence, and disagreement with independent sources. A clock change may also be legitimate, such as a manual correction. [[Log-Tampering-Indicators]] describes the broader set of signs.

Distinguishing a legitimate correction from manipulation requires context. A clock change that coincides with a maintenance window is likely benign. A change that occurs just before an suspicious authentication event is more concerning. Neither conclusion is certain from timestamps alone. Check the system's time-service log and any administrative record before reporting a cause.

> [!important]+ Conversion rule
>
> Never overwrite the original timestamp with the converted value. Keep both, with the offset, precision, and tool used, so that a reviewer can reproduce and audit the transformation.

## References

- [RFC 3339: Date and Time on the Internet](https://www.rfc-editor.org/rfc/rfc3339) — IETF. Accessed 2026-11-27.
- [RFC 3164: The BSD Syslog Protocol](https://www.rfc-editor.org/rfc/rfc3164) — IETF. Accessed 2026-11-27.
- [RFC 5424: The Syslog Protocol](https://www.rfc-editor.org/rfc/rfc5424) — IETF. Accessed 2026-11-27.
- [W3C Date and Time Formats](https://www.w3.org/TR/NOTE-datetime) — World Wide Web Consortium. Accessed 2026-11-27.
- [Microsoft FILETIME documentation](https://learn.microsoft.com/en-us/windows/win32/api/minwinbase/ns-minwinbase-filetime) — Microsoft. Accessed 2026-11-27.
- [Python datetime documentation](https://docs.python.org/3/library/datetime.html) — Python Software Foundation. Accessed 2026-11-27.
- [NIST SP 800-92](https://csrc.nist.gov/pubs/sp/800/92/final) — NIST. September 2006. Historical guidance. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
