---
title: Call Logs
aliases:
  - Mobile Call History Forensics
  - Call Detail Records on Devices
tags:
  - digital-forensics
  - mobile-forensics
  - artifacts
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Module 09
difficulty: intermediate
---

# Call Logs

> [!info]+ Key idea
>
> Call logs are database records that show numbers, directions, durations, and times recorded by a phone or an application. They support the statement that the device recorded a call, but they do not by themselves prove who made the call or where the device was.

Call history is one of the first artifacts an examiner looks for. It can link a device to a number and provide a timeline of communication. But a call log entry is a record written by software. It can be created by a native telephony service, by a voice over internet protocol application, or by a sync process. This note explains how call records are created, where they live, and how to interpret them. Related notes in this domain include [[SMS-and-Messaging-Artifacts]], [[Contacts]], and [[Mobile-Cloud-Synchronization]].

## Fundamentals

### Definition and Purpose

A call log is a structured record of a call attempt or completed call. It usually contains a number, a direction, a start time, a duration, and a call type. The operating system keeps a log for the user's benefit. Applications that provide voice or video calls may keep their own logs.

The purpose of call history is to let a user review recent calls and call back a number. The forensic value comes from that same convenience. The device keeps a record of communication events.

### Why Call Logs Matter

Call logs can answer several questions. Which numbers did the device contact? When were calls attempted? How long did calls last? Were calls incoming, outgoing, or missed? These facts help build a communication timeline.

Call logs are also limited. A number may belong to a person, a service, or a business. A device may be used by more than one person. A call may be placed through an application that writes to a different store. The examiner reports records, not conclusions about identity.

### Evolution of Call Logging

Early phones stored a small list of recent calls in vendor-specific memory. The list usually included a number, a direction, and a time. There were no third-party calling applications, so the native list was the only local record. Acquisition tools read it directly.

Smartphones changed this in two ways. First, the native call log became a database exposed through a system provider. Second, applications began to provide voice and video calls over data networks. Those applications keep their own logs. A modern device can therefore hold several call histories that do not merge.

Cloud sync added a third source. A vendor account may store call history so that it appears on another device. A synced row can appear on a phone where no call was made. The examiner must identify the source of each row before interpreting it.

### Key Terms

- Calling number is the number associated with the origin of a call.
- Called number is the number that was dialled.
- Direction indicates whether the device recorded an incoming or outgoing call.
- Duration is the length of a connected call as measured by the device.
- Call type classifies a record as incoming, outgoing, missed, rejected, or redirected.
- VoIP means Voice over Internet Protocol, a method of carrying voice over data networks.
- CDR means call detail record, a record held by a service provider.
- Timestamp is a stored value representing a time, with a unit and epoch that must be identified.
- Presentation refers to the number displayed to the user, which may differ from the routed number.

### Sources of Call Records

| Source | What it records | Limitation |
|---|---|---|
| Native phone application database | Calls handled by the telephony stack | May not include app-based calls |
| VoIP application database | Calls made through that application | Separate store and schema |
| Cloud sync record | Calls synced to a vendor account | Times may reflect sync |
| Service provider CDR | Network-side call records | Requires lawful process and separate handling |
| Sim or modem record | Limited call or network information | Often not exposed to normal acquisition |

An examiner should check all relevant sources before concluding that a device made no calls.

A negative result has several meanings. The call may never have happened. It may have happened through an application whose store was not collected. It may have been removed from the device and retained only by the provider. It may have been synced from another device and later removed locally. The report states which of these remain possible after the examination.

### Scope of This Note

This note covers call records as device artifacts. It does not explain telephony signalling or cellular network architecture, which belong to `01-Networking-Fundamentals/` and `03-Network-Security/`. Use path text for those cross-domain references. It also does not repeat the database structures described in [[SQLite-Forensics]]. The focus is the call record itself: its fields, its source, and the conclusions it supports.

## Technical Internals

### Android Call Log Structure

Android exposes call history through a content provider. The underlying database stores rows with columns for a number, a call type, a date, a duration, and additional fields such as a cached name or a photo identifier. The exact column names have changed across versions.

Call types are encoded as integers. A parser must use a documented mapping. A value may represent incoming, outgoing, missed, rejected, or a voicemail call. An examiner does not guess the mapping from the number alone.

The date column is commonly stored as milliseconds since the Unix epoch. The duration is commonly stored in seconds. These units must be verified with a synthetic call. A parser that assumes seconds for the date will produce a date near 1970.

### Android Call Log Provider in Detail

Android's call log provider exposes a table of call records. A query can request columns such as the number, the call type, the start time, the duration, and a cached display name. The provider applies permissions. An application needs the read call log permission to query it. An examiner using a logical acquisition through supported interfaces sees the same view the system allows.

A file system extraction can reach the underlying database directly when access and keys permit. That view may include columns the provider does not expose. It may also include rows that the provider filters. The examiner records which view was collected.

The call type field uses integer constants. Common categories include incoming, outgoing, missed, rejected, and voicemail. The mapping is documented by the platform but has changed over time. A tool must apply the mapping for the device's Android version. A mismatch produces wrong direction labels.

The date field is commonly milliseconds from the Unix epoch. The duration field is commonly seconds. A row with zero duration may be a missed call or a very short connected call. The type field helps distinguish them.

### iOS Call History Structure

iOS stores call history in a system database. Records include a number, a date, a duration, and flags for direction and type. The database may be present in a backup with a hashed name resolved through the manifest. A file system extraction from an unlocked device can expose the original path.

iOS timestamps in call databases have used different conventions across versions. Some values are Unix seconds. Others use a reference date of the year 2001. The examiner validates the conversion with a known call from a test device.

Call history may also appear in other system databases that record recent interactions. An examiner should compare sources rather than rely on a single table.

A backup may contain call history even when the device extraction does not. The backup process reads system databases through the operating system. If the device was unlocked when the backup was created, protected rows can be included. The backup timestamp is not the call time. It is the time the backup process copied the data.

### VoIP and Application Call Logs in Detail

A voice application records calls in its own schema. Common fields include a participant identifier, a start value, an end value, a state, and a call identifier. A participant identifier may be a phone number, an account name, or an opaque value resolved through another table.

The state field may distinguish a call that rang from one that connected. A state that says completed may mean the signalling session ended, not that a person spoke. A group call may have one row with several participants in a related table. An examiner who reads only the main rows may miss participants.

Application call logs are often excluded from device backups by developer choice. A local backup may contain no trace of them. A file system extraction from an unlocked device is more likely to succeed. Cloud records from the service may be the only remaining source.

### Deleted Call Records in Detail

A deleted call row may remain in a database free page. Recovery requires a page-level tool and schema validation. A recovered row supports the conclusion that the database once held those values. It does not show the deletion time or the person responsible.

A call log may also be cleared through a system interface. That action removes live rows and may leave free page remnants. It may also create a system event in another database. The examiner looks for that event but does not assume it exists.

### VoIP and Application Call Logs

A voice or video call made through a third-party application may not appear in the native call log. The application writes its own records. These may include a participant identifier, a start time, an end time, a call state, and a room or group identifier.

Application call records are useful but need careful interpretation. A participant identifier may be an account name rather than a phone number. A call state may indicate that a call was initiated but not answered. A group identifier may show a conference call without showing who was present.

### Duration and Call State

Duration is measured by the device or application. It may be zero for a missed call. It may be short for a rejected call. It may be longer than the connected time if the application counted ringing. An examiner reports the stored value and does not convert it into a claim about conversation length.

Call state flags may indicate that a call was outgoing, incoming, missed, or screened. A screened call may have been diverted to voicemail. A missed call may never have reached the device if the network rejected it.

### Number Presentation

The number stored in a call log may be the number presented to the user. It can differ from the actual routing number. A service may present a different caller identifier. An application may store a username instead of a number. A number may be formatted with a country code in one record and without it in another.

Normalization helps comparison but must be documented. The examiner keeps the original value next to the normalized value.

A number with a plus prefix and a country code may refer to the same endpoint as a national format. A short code may be a service rather than a person. An extension may be stored as part of the number. A normalized value that strips these details can create a false match. The examiner performs normalization in a derived field and never overwrites the source value.

### Cached Names

A call row may include a cached name resolved from contacts when the call was logged. That name is a snapshot. If the contact was renamed later, the cached name and the current contacts entry differ. This is normal and does not indicate tampering.

The examiner states which table supplied each name. A name from a call row is a cache. A name from a contacts row is current state. Neither proves identity. Both are useful for linking records.

### Deleted Call Records

A deleted call row may remain in free pages of the database. Recovery follows the same principles as other SQLite artifacts. A recovered row supports the conclusion that the database once held that value. It does not show who deleted it or when.

## Forensic Analysis

### Observable Evidence

Call log evidence includes numbers, directions, call types, timestamps, durations, cached names, and row identifiers. Each is an observation.

A cached name may come from the contacts database at the time of the call. If the contact was later renamed, the cached name may differ from the current name. The examiner states which source supplied the name.

### Artifact Creation

A native call row is written by the telephony service. A VoIP row is written by the application. A synced row may be inserted by a background service. The writer affects meaning. A row written by a sync process may reflect a call made on another device.

### Supported and Unsupported Conclusions

A call row with an outgoing type and a timestamp supports the conclusion that the device recorded an outgoing call attempt with that stored time. It does not prove that the call connected, that a person placed it, or that the device was at a particular location.

Alternative explanations include sync from another device, an automated dialler, an application placing a call through an embedded telephony feature, and clock error. The examiner states them when they cannot be excluded.

### Reliability and Correlation

Call records written by the operating system are more reliable than cached names. A database row is stronger than a notification banner. A provider call detail record is an independent source that can corroborate a call.

Correlation improves findings. A device call row can be compared with a provider record, a messaging reference to the same number, and a contacts entry. Each source remains separate. A mismatch may reflect timezone, number formatting, or a call that failed at one layer.

A provider record can also supply cell information. That information supports a statement about which network area served the call. It does not give a precise location. The examiner does not treat a cell identifier as a home address or a meeting point.

### Documentation Requirements

A call log finding should include the source path, the database or provider name, the Android or iOS version, the query used, the timestamp unit, the timezone rule, and the call type mapping. Without those details, a second examiner cannot verify the result. The hash of the collection is recorded once and referenced by all findings from that collection.

When a row is recovered from deleted space, the report states that it was recovered and how it was validated. A recovered row is not presented in the same way as a live row. The distinction matters to the reader.

### A Worked Interpretation with a Provider Record

Consider a synthetic case. A device call row shows an outgoing call to a number at a stored time. A service provider record shows a call attempt from the associated account at nearly the same UTC time. A contacts entry gives the number a name.

Observation one: the device database holds a row with that number and stored time. Observation two: the provider holds a record with a matching number and time. Observation three: the contacts database maps the number to a name. Interpretation: two independent sources record a call attempt involving that number at approximately that time. The name is a label from the contacts database.

Assumption: a specific person made the call. This is not supported by the three observations alone. The device may have been used by someone else. An application may have placed the call. The contacts label may be outdated.

Now consider that the device time is two hours ahead of the provider time. This may reflect a timezone conversion error, a wrong device clock, or a delayed network record. The examiner does not claim tampering. The two values are reported with their sources and conversion rules.

### Timezones and Clock Drift

A stored call timestamp may be UTC, local time, or a local time with an offset. The report must state which. A device clock can drift. A device that changes timezone while travelling may write inconsistent local values. A service provider record usually uses UTC.

The examiner converts all values to UTC for a timeline and keeps the original values. A timeline is derived output. A mismatch between sources is an observation to explain, not a conclusion to assert.

## Practical Implementation

### Lab Environment

Use a synthetic call database from a test device or training set. The following examples do not contact a device.

### Example: Querying a Synthetic Call Log

```sql
SELECT number, call_type, date, duration
FROM calls
ORDER BY date ASC
LIMIT 25;
```

Purpose: the query returns the earliest twenty-five call rows. Installation: use a SQLite client on a working copy. Expected output: rows with a number, an integer type, a numeric date, and a duration. Interpretation: the type needs a documented mapping. The date needs a documented unit and epoch. Errors: a missing table means the schema is different. Limitations: the query reads live rows only.

Validation status: NOT_TESTED.

### Example: Converting a Call Timestamp

```python
from datetime import datetime, timezone

milliseconds = 1700000000000
seconds = milliseconds / 1000
converted = datetime.fromtimestamp(seconds, tz=timezone.utc)
print(converted.isoformat())
```

Objective: the script converts milliseconds since the Unix epoch to UTC. Expected output is an ISO formatted UTC value. Interpretation: the result is a conversion of a stored number. It does not prove the event occurred at that local time. Error handling: out-of-range values raise an exception. Limitations: the code assumes milliseconds. Validate the unit first.

Validation status: NOT_TESTED.

### Command Notes

The SQL example reads live rows from a working copy. It does not apply a call type mapping. The examiner must add that mapping in a separate documented step. A raw integer in a report is not meaningful to a reader who does not know the mapping.

The Python example converts milliseconds to UTC. A different device may store seconds. Running the conversion on the wrong unit produces an absurd date, which is a useful warning sign. The examiner validates the unit using a call made on a test device at a known time.

For casework, the query and the conversion code are saved with the output. The original database hash is recorded before the query. A WAL file is collected with the database when present. A query that consumes a WAL file during recovery changes the working copy but not the original collection.

### Validation Exercise

Create a synthetic call database with four rows: incoming, outgoing, missed, and rejected. Use known timestamps. Run the query and the conversion. Confirm that the types map correctly and that the converted times match the known times. Record any mismatch. This exercise builds confidence in the parser before it is used on evidence.

## Advanced Topics and Limitations

### Cross-Source Correlation

Call history becomes stronger when several sources agree. Useful pairs include the following.

- A device call row and a provider record for the same number and time.
- A call row and a messaging row that refers to the same number.
- A call row and a contacts entry that supplies a label.
- A call row and a cloud sync record from the user's account.
- A VoIP application row and a service record from that provider.

Each pair is documented with both source paths. A match is an observation about two records. A mismatch is also an observation and may have several explanations. The examiner does not resolve a mismatch by discarding one source.

### Duration Semantics

Duration is measured differently by different systems. The native telephony stack may measure connected time. A VoIP application may measure signalling session time. A provider may measure billed time. These values can differ for the same call.

An examiner reports the field name and the source. A duration of zero in a call log may mean the call was missed, or it may mean the call connected for less than one second. The call type field helps, but it is not always decisive. Do not convert duration into a claim about conversation content.

### Provider Records

A service provider call detail record is created by the network. It can confirm that a call attempt reached the network. It may include cell information and routing data. It is governed by different legal process and must be requested lawfully. A provider record and a device record are independent sources.

### Spoofing and Presentation

A presented number can be changed by a service or an application. An examiner must not treat a displayed number as a verified identity. A call log row describes what the device recorded. It does not establish who controlled the other endpoint.

### Limits to State

- The acquisition may have excluded the call database or its WAL file.
- Application calls may be stored outside the native call log.
- Sync can insert rows from other devices.
- Number presentation may not reflect routing.
- The examples are synthetic and were not executed for this note.

### Final Review Checklist

A call finding should include the source database, the column names, the call type mapping, the timestamp unit, the timezone rule, and the duration unit. It should state whether the record came from the native log, an application store, a cloud sync, or a provider export.

A native call row is evidence that the device recorded a call attempt. It is not evidence of who held the device. Keep that limit visible in the report.

### Common Student Errors

Students often apply the SMS timestamp unit to MMS rows. Students also report a call type number without a mapping. A number without a mapping means nothing to the reader. A third error is treating a cached contact name as proof of identity. The name is a label from another table.

### One More Distinction

A call record and a messaging record may refer to the same number. That does not merge them into one event. They are two records from two applications. Correlation links them. It does not make them identical.

### Practice Reminder

Collect the call database with its WAL file. A recent call may exist only in the WAL. A tool that reads the main file alone can report a shorter history than the device displayed.

### Final Note on Scope

This note covers local call records. It does not explain cellular network operation or call detail record formats from providers. Those belong to other domains and are referenced by path only. A provider record is a separate source with its own integrity and legal requirements.

## Summary

Call logs record numbers, directions, durations, and times. They are useful for building communication timelines but must be interpreted as software records. An examiner validates timestamp units and call type mappings, checks application stores, and correlates with independent sources before making a claim.

The safest finding names the source and the field. A number in a call log is a recorded number. A time in a call log is a stored value with a unit. A name is a label from a contacts table. Keeping those distinctions makes the timeline clear and prevents a small record from being turned into a large claim.

## References

- [Android Developers: Call Log provider](https://developer.android.com/reference/android/provider/CallLog) — Google. Accessed 2026-11-27.
- [Apple Developer documentation](https://developer.apple.com/documentation/) — Apple. Accessed 2026-11-27.
- [SQLite documentation](https://www.sqlite.org/docs.html) — SQLite Consortium. Accessed 2026-11-27.
- [ALEAPP: Android Logs Events And Protobuf Parser](https://github.com/abrignoni/ALEAPP) — Abrignoni and contributors. Accessed 2026-11-27.
- [iLEAPP: iOS Logs, Events, And Plist Parser](https://github.com/abrignoni/iLEAPP) — Abrignoni and contributors. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1, Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
