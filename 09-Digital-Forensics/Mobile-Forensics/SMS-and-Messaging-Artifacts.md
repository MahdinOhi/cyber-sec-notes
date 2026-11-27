---
title: SMS and Messaging Artifacts
aliases:
  - Messaging Forensics on Mobile
  - SMS and MMS Artifacts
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

# SMS and Messaging Artifacts

> [!info]+ Key idea
>
> Messaging artifacts include SMS and MMS records, iMessage rows, chat application messages, threads, attachments, and delivery statuses. They show what a device stored, not who wrote a message, and cloud sync or restore can place rows on a device that never sent them.

Messages are among the most requested artifacts in mobile investigations. They can provide content, participants, times, and conversation structure. They also have many sources. A short message service record comes from the telephony stack. An iMessage row comes from Apple's service. A chat application has its own database. This note explains those sources and the rules for interpreting them. Related notes in this domain include [[Call-Logs]], [[Contacts]], [[Media-Files]], and [[Mobile-Cloud-Synchronization]].

## Fundamentals

### Definition and Purpose

A messaging artifact is a record created by a messaging service or application that describes a message, a conversation, or an attachment. The record may include a body, a participant, a timestamp, a direction, and a delivery state.

Messaging applications keep records for thread display and search. The forensic value is the same record. An examiner can reconstruct a conversation from rows if the schema is understood.

### Why Messaging Artifacts Matter

Messages can answer questions about content and timing. What was said? Who received it? When was it sent? Was it delivered? Was an attachment included? These questions often drive an investigation.

Messages are also easy to misinterpret. A delivery status is reported by a service, not observed by the examiner. A timestamp may be the send time, the receive time, or a server time. A participant identifier may be a phone number, an account name, or an opaque value.

### Evolution of Messaging Artifacts

Early phones stored text messages in a small vendor-specific store. A message record held a number, text, and a time. There were no group chats, no attachments beyond simple media messages, and no cloud sync. An acquisition tool could read the whole store.

Smartphones introduced internet messaging. Apple added iMessage, which carries messages over data networks. Android gained rich messaging applications. Each service kept its own database. A single conversation could span several stores. MMS added attachments with separate parts.

Cloud sync and multi-device messaging changed the picture again. A message may be authored on one device and appear on another. A backup may restore an old conversation. A provider export may contain messages that were deleted locally. The examiner must ask which source holds each row.

SP 800-101 Revision 1, published in May 2014, describes messaging as a general artifact. It remains the published NIST guide. Modern practice requires current app-specific documentation and validated parsers.

### Key Terms

- SMS means Short Message Service, a text messaging service on cellular networks.
- MMS means Multimedia Messaging Service, which supports attachments.
- iMessage is Apple's internet-based messaging service.
- Thread is a group of messages treated as one conversation.
- Participant is an endpoint in a conversation.
- Attachment is a file linked to a message.
- Delivery status is a flag reported by a service.
- RCS means Rich Communication Services, an advanced messaging standard.
- Synced message is a record copied from another device or a cloud service.

### Scope Within This Domain

This note covers messaging records as device artifacts. It does not repeat the SQLite structures described in [[SQLite-Forensics]] or the general database concepts in [[Mobile-Databases]]. Use those notes for file-level detail. Cross-domain topics such as cellular signalling belong to `01-Networking-Fundamentals/` and are referenced by path only. The focus here is the message record: its fields, its transport, and the conclusions it supports.

### Sources of Messaging Records

| Source | Typical content | Limitation |
|---|---|---|
| Native SMS or MMS database | Text, number, date, thread, attachments | May omit app-based messages |
| Apple Messages database | iMessage and SMS rows, attachments | May be partial in a backup |
| Chat application database | Account identifiers, bodies, group data | Schema varies by app and version |
| Cloud export | Messages retained by a service | Times may reflect upload |
| Notification records | Preview text and timestamps | May not include full message |

An examiner checks multiple sources before concluding that a conversation did not occur.

## Technical Internals

### SMS and MMS Records

Android exposes SMS and MMS through content providers. The underlying database stores rows with an address, a body, a date, a thread identifier, a direction flag, and a type. MMS rows may reference an attachment table. The date field is commonly milliseconds since the Unix epoch for SMS. MMS dates may be stored in seconds. This difference must be verified.

A thread identifier groups messages. The mapping from thread to participants may live in a separate table. A group conversation may have several participants. The examiner reads the related tables rather than relying on a single address column.

Deleted message rows may remain in free pages. Recovery is possible but uncertain. A recovered row supports the conclusion that the database once held that value.

### Android SMS and MMS in Detail

Android stores SMS rows with an address, a body, a date, a thread identifier, and type flags. The address may be a phone number or an email address. The date is commonly milliseconds from the Unix epoch. The type field uses integer constants that represent incoming, sent, draft, failed, and other states.

MMS messages are more complex. A single MMS may have several parts, such as text and an image. The parts are stored in related tables. The date for MMS may be in seconds rather than milliseconds. An examiner who applies the SMS unit to an MMS row will get a wrong date.

The thread table groups messages by conversation. A thread identifier is local to the device database. The same conversation on another device may have a different thread identifier. A thread identifier is not a portable conversation identifier.

Deleted rows may remain in free pages. The database may also contain draft messages that were never sent. A draft is evidence of text stored in the application, not evidence of communication.

### Apple Messages Database

iOS stores messages in a system database. It holds both SMS and iMessage records. Rows include a body, a date, a service identifier, a direction flag, and a conversation reference. Attachments are stored in related tables and linked by identifiers. The database may appear in a backup with a hashed name resolved through the manifest.

Timestamps in the Messages database are commonly stored with a reference date of the year 2001. The examiner validates the conversion with a known message from a test device. A wrong epoch produces a date offset by decades.

A message row may have a service field that distinguishes iMessage from SMS. A row with an attachment may reference a file that is no longer present. The message record can remain after the file is removed by a storage cleanup.

### Apple Messages in Detail

The iOS Messages database holds both SMS and iMessage records. A service field distinguishes them. A row may include a body, a date, a direction flag, a conversation identifier, and a GUID. Attachments are stored in related tables with identifiers that link to files.

Dates commonly use a reference of the year 2001. The examiner confirms this with a test message. A conversion that uses the Unix epoch will produce a date far in the future.

A message may be stored without a body when it contains only an attachment or a reaction. A reaction may be stored as a separate row that references another message. An examiner who reads only the main message table may miss reactions and edits.

Deleted messages may remain in free pages or in a related database that tracks recent deletions. A backup may contain a copy of a message that was later removed from the device. Comparing the device and the backup can show change, but each source is reported separately.

### Chat Application Stores

Third-party chat applications keep their own databases. Common fields include a message identifier, a sender identifier, a body, a timestamp, a conversation identifier, and a status. Some applications encrypt databases or individual messages. Some store message content in cloud sync files rather than in a local database.

Participant identifiers are often account names or opaque values. A separate contacts or participant table may map them to display names. Display names are user-controlled and can change. The examiner records both the raw identifier and the display name with its source.

Group conversations add complexity. A group identifier may be stable, while membership changes. A message may be addressed to a group rather than to a person. The examiner does not infer who read a group message from the group record.

### Attachments and Media

An attachment is a separate file linked to a message row. The link may be a path, a content identifier, or a database key. The file may be stored in the application container, in shared media storage, or only in the cloud.

A message row with an attachment link supports the conclusion that the application recorded a linked file. It does not prove that the file was delivered or opened. The examiner compares the row with the file hash when the file is available.

An attachment may be compressed or renamed by the application. The file name in the message row may not match the stored file name. A hash comparison is more reliable than a name comparison. A thumbnail may be generated at a different time from the original file.

### Deleted Messages in Detail

A deleted row may remain in free pages, in a WAL file, or in a notification archive. Each source has its own reliability. Free page remnants may be partial. A WAL frame may show a committed insert without showing a later delete. A notification preview may show only a fragment of text.

The examiner treats each as a separate observation. A fragment in a notification is not a complete message. A recovered row is not proof of when deletion occurred. The report states which source supplied each piece.

### Participant Identity

A participant identifier is not a person. A phone number may be shared. An account name may be an alias. An opaque identifier may only be meaningful to the service. The examiner reports the identifier as stored and any label from a contacts or participants table.

A display name can change without changing the identifier. A message row may store a cached name from the time of sending. A participants table may show the current name. Both are observations. Neither proves identity.

### Attachment Storage in Detail

An attachment may be stored inside the application container, in shared media storage, or only in a cloud service. The link in the message row may be a file path, a content identifier, or a database key. A path in a message row may no longer resolve because the file was moved or removed.

A backup may include the message row but omit the attachment file. A cache directory may hold a thumbnail even when the original file is absent. A thumbnail supports the conclusion that an image was rendered. It does not prove that the full image was present or that a person viewed it.

### Delivery and Read States

Delivery states are reported by the messaging service. A sent state may mean the device handed the message to a network. A delivered state may mean a service acknowledged it. A read state may mean a client reported a read event. None of these proves that a person read the text.

A state can change after the message was written. A row may show a later state than the one displayed at send time. The examiner reports the state as recorded in the collected copy.

### Synchronization

Cloud sync may place messages on a device without a local send or receive event. A restored backup may insert older rows with new file timestamps. A sync service may keep only recent messages locally and fetch older ones on demand. The examiner considers sync when a message appears without a matching local event.

## Forensic Analysis

### Observable Evidence

Messaging evidence includes bodies, addresses or identifiers, timestamps, thread identifiers, service types, status flags, and attachment links. Each is an observation with a limit.

A body is text stored by an application. It may have been typed, pasted, generated, or restored. A timestamp is a stored value with a unit. A status is a service report.

### Artifact Creation

A native SMS row is written by the telephony service. An iMessage row is written by the Messages application. A chat row is written by that application. A synced row is inserted by a background service. Knowing the writer helps interpret the record.

### Supported and Unsupported Conclusions

A message row with a body and timestamp supports the conclusion that the application stored that body with that value. It does not prove that a person wrote it at that local time. A direction flag supports the conclusion that the application classified the message as incoming or outgoing. It does not prove who controlled the other endpoint.

Alternative explanations include sync from another device, restore from backup, automated messages, and clock error. The examiner states them when they cannot be excluded.

### Reliability and Correlation

Database rows from a documented schema are stronger than notification previews. A notification may show only the first line of a message. A group membership record is user-controlled. A service identifier written by the system is structural.

Correlation improves findings. A message row can be compared with an attachment file, a contacts entry, a notification record, and a cloud export. Each source remains separate.

### A Worked Interpretation

Consider a synthetic case. A chat application database contains a message with a body, a sender identifier, a timestamp, and a status flag. A participants table maps the sender identifier to a display name. An attachment row links to an image file.

Observation one: the message row exists with those fields. Observation two: the participants table maps the identifier to a name. Observation three: an attachment row links to a file that is present in the extraction. Interpretation: the application stored a message from that identifier with a linked image. The display name is a label from the participants table.

Assumption: the person named wrote the message. This is not supported by the rows alone. The account may be shared. The display name may be stale. The message may have been synced from another device.

Now consider that the timestamp converts to a time when the device reports being powered off. The examiner does not conclude tampering. The timestamp may be a server time, the device clock may be wrong, or the row may have been restored. The report lists these alternatives.

### Message Status in Practice

A status flag should be reported with the field name and a documented mapping. A value described as delivered in one application version may mean something different in another. The examiner does not translate a status into a claim about a person reading the message.

## Practical Implementation

### Lab Environment

Use a synthetic message database from a test device or training set. The following examples do not contact a device.

### Example: Querying a Synthetic Message Thread

```sql
SELECT body, address, date, type, thread_id
FROM sms
WHERE thread_id = 1
ORDER BY date ASC
LIMIT 30;
```

Purpose: the query returns a synthetic thread in time order. Installation: use a SQLite client on a working copy. Expected output: rows with text, an address, a numeric date, an integer type, and a thread identifier. Interpretation: the date needs a unit check. The type needs a documented mapping. Errors: a missing column means a different schema. Limitations: the query reads live rows only.

Validation status: NOT_TESTED.

### Example: Counting Messages by Participant

```python
import sqlite3
from pathlib import Path

db = Path.home() / "mobile-lab" / "messages" / "working" / "chat.db"
connection = sqlite3.connect(f"file:{db}?mode=ro", uri=True)

counts = {}
for (address,) in connection.execute("SELECT address FROM sms"):
    counts[address] = counts.get(address, 0) + 1
connection.close()

for address, count in sorted(counts.items(), key=lambda item: -item[1])[:10]:
    print(f"{address}: {count}")
```

Objective: the script counts stored messages by address. Expected output is up to ten address lines. Interpretation: counts describe stored rows, not the number of messages exchanged in reality. Error handling: a missing table raises an error. Limitations: group conversations may be stored with a group identifier rather than a person address.

Validation status: NOT_TESTED.

### Command Notes

The SQL example filters by a thread identifier. That identifier is local to the database. A different extraction may use a different number for the same conversation. The examiner records the source path with the query.

The Python example counts rows by address. An address may be a phone number, an email address, or an opaque identifier. A count is not a measure of conversation length because group messages and duplicates may be stored differently. A production script should examine the schema before counting.

For casework, the database and its WAL file are copied together. The original collection is hashed before any query. The query text is saved with the output. A recovered row from free space is reported separately from live rows.

### Validation Exercise

Create a synthetic database with a sent message, a received message, a draft, and a message with an attachment. Use a known timestamp. Run the query and the conversion. Confirm that the rows appear with the expected values. Record any mismatch. This exercise validates the parser before casework.

## Advanced Topics and Limitations

### Encrypted Messaging

Some chat applications encrypt message content at rest or in transit. An examiner may see conversation metadata without bodies. A message row with an empty body may reflect encryption rather than an empty message. The report states the limit.

### RCS and Modern Messaging

Rich Communication Services, shortened to RCS, adds features such as read receipts, typing indicators, and richer media to cellular messaging. Records may appear in a native provider database or in a service-specific store. The schema may differ from classic SMS.

An examiner should not assume that a message is SMS because it appears in a messaging application. The service field or provider information identifies the transport. A message that uses data may leave no cellular record at the provider. A message that uses cellular service may be recorded by the provider but not by an internet service.

### Cross-Source Correlation

Messaging findings become stronger with independent sources.

- A message row and an attachment file with a matching identifier.
- A message row and a notification record with matching preview text.
- A message row and a cloud export with matching content.
- A conversation and a contacts entry for a participant identifier.
- A message timestamp and a provider or network record.

Each pair is documented with both source paths. A mismatch may reflect sync, timezone, or a different transport. The examiner does not resolve it by assumption.

### Cloud and Provider Records

A service export may contain messages not present on the device. It may also lack messages that were never synced. Cloud timestamps may be server times. They are separate observations. Access requires lawful authority.

### Legal and Privacy Boundaries

Message content is among the most private data on a phone. An examiner must work only within authorization. A lab exercise must use synthetic conversations or a personal test device. Do not attempt to read another person's messages without lawful authority. Do not attempt to bypass encryption or account protection on a device you do not own.

Cloud messages follow the same boundary. A service account belongs to a person. Access requires the proper legal process. The vault does not provide instructions for unauthorized account access.

### Documentation Requirements

A messaging finding should include the source path, the schema or table name, the query, the application version, the timestamp unit and epoch, the timezone rule, and the status mapping. A recovered row must be labelled as recovered with its validation result. An attachment must be recorded with its hash and link identifier.

### Limits to State

- The acquisition may have excluded message databases or attachments.
- Backup rules may omit application message stores.
- Cloud sync can insert or remove rows.
- Encryption may hide bodies while leaving metadata.
- The examples are synthetic and were not executed for this note.

### Final Review Checklist

A messaging finding should include the source database, the table and column names, the application version, the timestamp unit and epoch, the status mapping, and the attachment link. A recovered row must be labelled as recovered. A display name must be labelled with the table that supplied it.

A message body is text stored by an application. It is not proof of authorship. Keep that limit beside the finding.

### Common Student Errors

The first error is applying one timestamp convention to every messaging store. SMS, MMS, iMessage, and chat applications may use different epochs and units. The second error is reading a status flag as a fact about a person. A delivered flag is a service report. The third error is ignoring group tables. A message addressed to a group may have no single recipient row.

### Closing Note on Scope

This note covers local messaging artifacts. It does not cover the legal process for provider records or the technical details of message encryption. Use path text for those cross-domain subjects. The examiner's task here is narrow. Identify the row, identify the source, describe the fields, and state what cannot be concluded.

### One More Distinction

A message row and its notification preview are separate records. The preview may be truncated. The row may be complete. A preview that survives after the row is deleted supports the conclusion that a notification was created. It is not a full message.

### Practice Reminder

Collect application message databases with their WAL files. A recently received message may be in the WAL. A backup taken at a different time may not include it. Record the collection time with every message set.

### Final Note on Tool Versions

Messaging schemas change often. A parser validated on one application version may miss tables on another. Record the application version and parser version for every result. A zero result from an unvalidated parser is not evidence that no messages exist.

### Closing Note

A message row is a record with fields. The human meaning comes from several records together. Keep the fields visible and the meaning tentative.

### Closing Note on Sources

Always name the store. A row from a native SMS database and a row from a chat application are different records even when the text is identical.

## Summary

Messaging artifacts record text, participants, times, threads, states, and attachments. They come from native services and third-party applications with different schemas. An examiner validates timestamp units and status meanings, checks attachments, and states alternatives before drawing conclusions.

The discipline is to report the row, not the romance. A database holds a body, an identifier, and a number. The human story comes from several sources and remains a hypothesis until it is supported.

## References

- [Android Developers: SMS and MMS provider](https://developer.android.com/reference/android/provider/Telephony.Sms) — Google. Accessed 2026-11-27.
- [Apple Developer documentation](https://developer.apple.com/documentation/) — Apple. Accessed 2026-11-27.
- [SQLite documentation](https://www.sqlite.org/docs.html) — SQLite Consortium. Accessed 2026-11-27.
- [ALEAPP: Android Logs Events And Protobuf Parser](https://github.com/abrignoni/ALEAPP) — Abrignoni and contributors. Accessed 2026-11-27.
- [iLEAPP: iOS Logs, Events, And Plist Parser](https://github.com/abrignoni/iLEAPP) — Abrignoni and contributors. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1, Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
