---
title: Contacts
aliases:
  - Mobile Contacts Forensics
  - Address Book Forensics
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

# Contacts

> [!info]+ Key idea
>
> A contacts database is a set of records aggregated from several accounts, not a single list written by the user. An examiner must separate the contact name from its source account and from other apps' cached copies before using it as evidence.

Contacts provide names, phone numbers, email addresses, and organization data. They help link a number in a call or message record to a label. But the contacts list on a phone is often a combination of Google, Apple, Exchange, and application sources. A name may come from a cloud account rather than from anything the user typed on that device. This note explains how contacts are stored and interpreted. Related notes in this domain include [[Call-Logs]] and [[Mobile-Cloud-Synchronization]].

## Fundamentals

### Definition and Purpose

A contact record is a structured set of information about a person or organization. It may include a display name, phone numbers, email addresses, postal addresses, a photo, and notes. The operating system aggregates records from multiple accounts into a single view.

The purpose is to let applications resolve a number or address to a label. The forensic value is the mapping. An examiner can use a contacts database to interpret other artifacts.

### Why Contacts Matter

Contacts rarely prove an event by themselves. They support interpretation. A call log with a number becomes more readable when a contacts row supplies a name. A message participant identifier may resolve to an email address. A group of contacts may show an organizational relationship.

Contacts are also evidence of account configuration. A device with a corporate account may hold contacts synchronized from a directory. That fact can be relevant to scope and ownership.

### Evolution of Contacts Storage

Early phones stored contacts in a simple list on the device or on the SIM card. A user typed each entry. There was no aggregation and no cloud sync. A contact record was a local fact.

Smartphones introduced accounts. A Google account or an Apple Account could synchronize contacts from a service. A corporate account could supply a directory. The operating system began to aggregate entries that looked alike. The displayed contact became a view built from several sources.

The forensic consequence is that a contact name on a modern phone may never have been typed on that phone. It may have come from a colleague's shared address book or from a cloud backup restored months earlier. The examiner reports the account source with every contact finding.

SP 800-101 Revision 1, published in May 2014, treats contacts as a standard artifact. It remains the published NIST guide but does not cover modern multi-account aggregation in detail. Current vendor documentation and tool validation are needed.

### Key Terms

- Raw contact is a record from one account source before aggregation.
- Aggregation is the process of combining raw contacts that appear to describe the same person.
- Account type identifies the source service, such as a Google account or an Exchange account.
- Display name is the name shown to the user.
- Contact photo is an image associated with a contact.
- vCard is a standard file format for exchanging contact records.
- Sync adapter is a component that copies account data to and from a service.
- Visible group is a grouping of contacts defined by the user or an account.

### Sources of Contact Records

| Source | What it supplies | Limitation |
|---|---|---|
| Device account | Locally created contacts | May be empty on modern devices |
| Google account | Synced Android contacts | Source is a cloud service |
| iCloud or Apple Account | Synced iOS contacts | Source is a cloud service |
| Exchange or corporate directory | Organization contacts | Controlled by an administrator |
| Messaging applications | Cached sender names | User-controlled or service-supplied |
| SIM card | A small stored list | Often not used on smartphones |

The examiner identifies the source of each record. A contact from a corporate directory is not the same as a contact typed by the device user.

## Technical Internals

### Android Contacts Provider

Android stores contacts in a system provider. The database separates raw contacts from aggregated contacts. A raw contact belongs to one account. A contact row represents the aggregated view. A data table holds individual values such as phone numbers and email addresses, each linked to a raw contact.

This structure matters. A single displayed contact may combine two raw contacts from different accounts. One phone number may come from Google and another from a corporate directory. The display name may come from either source. An examiner who reads only the aggregated table cannot tell where a value came from.

Account information is stored with each raw contact. The account type and account name identify the source. The examiner records these fields. They show that a record was synchronized, not that it was created locally.

### Android Contacts in Detail

The Android contacts provider stores three kinds of records. Raw contacts belong to an account. Data rows hold values such as phone numbers and email addresses. Contact rows represent aggregated views. Aggregation rules combine raw contacts with matching names or numbers.

A data row has a MIME type. Common types include phone, email, name, organization, and photo. The data1 column usually holds the primary value. Other columns hold secondary values such as a phone number type label.

An account type string identifies the source. A Google account type indicates sync from Google. A corporate account type may indicate Exchange. A local account may indicate a device-only record. The account name may hold an email address. These fields help the examiner describe where a record came from.

Aggregation can change. When a new raw contact is added, the system may merge it with an existing contact. The display name may change as a result. A contact row is therefore a current view, not a stable historical record.

### iOS Contacts Database

iOS stores contacts in a system database. Modern frameworks refer to contacts, containers, groups, and accounts. A container belongs to an account, such as iCloud or a local account. A contact may belong to one container. Groups can reference contacts across containers.

The database may appear in a backup with a hashed name resolved through the manifest. A file system extraction may show the original path. The schema has changed across versions, so a parser must be version aware.

Contacts may also be cached by messaging and mail applications. These caches are separate from the system store. A cached name may be stale. The examiner states which source supplied each name.

### iOS Contacts in Detail

Modern iOS uses a contacts database with entities for contacts, containers, groups, and accounts. A container belongs to an account. An iCloud container holds contacts synchronized through the service. A local container holds contacts created on the device.

A contact may have multiple phone numbers and email addresses stored in related tables. A photo may be stored as a separate blob or referenced from an image store. Group membership is stored in a join table.

The schema changed when Apple moved from an older address book database to the newer Contacts framework store. A parser must detect the version. A tool that supports only one version may report zero contacts on a device using the other. A zero result must be checked against the actual database files. The examiner lists observed database paths before running a parser. If the parser reports no contacts but a contacts database exists, the parser is not validated for that version. Report the limitation instead of the zero.

A backup may resolve a hashed file name to a contacts database through the manifest. The file name in the backup will not look like a contacts database name. The examiner uses the domain and relative path fields from the manifest. This step is necessary before any query.

A backup may contain the contacts database with a hashed name. The manifest resolves the path. A file system extraction from an unlocked device can show the original file and related images.

### vCard Records

A vCard is a common interchange format. It stores fields such as name, organization, phone numbers, and email addresses. vCards appear as attachments, exported files, and sync payloads. They may also appear in application caches.

A vCard is a portable record. Its presence on a device does not show where it came from. It may have been received in a message, imported from a file, or synced from a service.

### SIM and Device-Only Contacts

A SIM card can hold a small contact list. Modern smartphones rarely use it as the primary store. If a SIM contact appears on a device, it may have been imported into the system contacts database. The source account may indicate a SIM or device account. The examiner records that source before treating the record as a user entry.

Device-only contacts are stored in a local account. They do not sync to a service. A device-only contact supports the conclusion that the record existed on that device. It still does not show who entered it. A restore from a local backup can recreate device-only contacts.

### Photos and Groups

A contact may have an associated photo. The image may be stored in the contacts database, in a separate image store, or only in the cloud. A local cache may hold an image even when the contact record is synced.

Groups organize contacts. A group may be created by the user or supplied by an account. A group membership record shows that a contact was placed in a group. It does not prove who did it or when.

Groups can be supplied by an account. A corporate directory may create groups that the user never edited. A messaging application may create automatic groups from participants. The examiner records the group source when available. A group name alone does not establish a user-created circle.

A contact photo may be cached at a lower resolution than the source. A thumbnail found in an application cache may match a contact photo without being the original file. A hash comparison requires the same image bytes. A visual match is weaker and should be described as such.

### Derived Views and Caches

The operating system and applications create derived contact views. Examples include a frequently contacted list, a recent contacts list, and a search index. These structures are built from the underlying contacts data. They are not independent evidence.

A frequently contacted list may rank by interaction count. That count may come from calls, messages, or both. A recent list may include numbers that are not saved contacts. An examiner who finds a number in a recent list should not assume a contact record exists.

Application caches are another derived source. A messaging application may store a name from a message sender. A mail application may store a name from a header. These caches can be stale. They are useful for linking artifacts but weak as identity evidence.

### Timestamps in Contacts

Contact records may include creation and modification timestamps. These values are often written by the sync process. A contact created on another device may have a local timestamp that reflects the first sync. A modification may reflect a server change rather than a local edit.

The examiner does not treat a contact timestamp as the time a person entered the data. The value is a state record from the database.

## Forensic Analysis

### Observable Evidence

Contact evidence includes display names, phone numbers, email addresses, account types, account names, group memberships, photos, and timestamps. Each is an observation with a limit.

A display name is a label. A phone number is a stored value. An account type identifies a source. A timestamp is a database field with a meaning that depends on sync.

### Artifact Creation

Android raw contacts are created by sync adapters or by the user. Aggregated contacts are created by the system. iOS contacts are created by account sync or by the user. Application caches are created by applications.

The writer affects meaning. A row created by a sync adapter reflects an account record. A row created through the user interface reflects a local action. The database may not distinguish them clearly without account fields.

### Supported and Unsupported Conclusions

A contact row with a name and number supports the conclusion that the device held that mapping at collection time. It does not prove that the user created it. A raw contact with an account type supports the conclusion that the record was associated with that account. It does not prove that the user logged in at a given time.

Alternative explanations include cloud sync, restore from backup, import from a vCard, and application cache. The examiner states them when they cannot be excluded.

### Reliability and Correlation

A raw contact with account fields is more informative than an aggregated display name. A phone number from a synced record is still a stored value. A cached name in a messaging application is weaker than a system contacts record.

Correlation improves findings. A number in a call log can be compared with a contacts row and a provider record. An email address in a message can be compared with a contact entry. Each source remains separate.

### A Worked Interpretation

Consider a synthetic case. A call log row contains a phone number. The contacts database contains one aggregated contact with that number and a display name. The raw contact associated with the number has an account type for a corporate directory.

Observation one: the call log holds the number. Observation two: the contacts database maps it to a display name. Observation three: the raw contact is associated with a corporate account. Interpretation: the device held a mapping from the number to that name through a corporate directory source.

Assumption: the user knew the person. This is not supported. The name may be a directory entry the user never saw. The call may have been placed by another application. The examiner writes the three observations separately.

Now consider that a messaging application also shows the same number with a different name. That name is a cache from the application. The difference is normal. It may reflect a stale cache or a different identifier source. The examiner does not call it tampering.

### Account Configuration as Evidence

The list of accounts configured on a device can be relevant. A corporate account may explain contacts that appear without local entry. A Google account may explain synced records. An examiner records account types and names as configuration observations. Access to an account does not prove that a person used it at a given time.

## Practical Implementation

### Lab Environment

Use a synthetic contacts database from a test device or training set. The following examples do not contact a device.

### Example: Querying Synthetic Android Contacts

```sql
SELECT raw_contacts._id, raw_contacts.account_type,
       data.mimetype, data.data1
FROM raw_contacts
JOIN data ON raw_contacts._id = data.raw_contact_id
ORDER BY raw_contacts._id
LIMIT 30;
```

Purpose: the query joins raw contacts to their data values. Installation: use a SQLite client on a working copy. Expected output: rows with a raw contact identifier, an account type, a MIME type, and a value. Interpretation: the MIME type identifies the kind of value, such as a phone number or an email address. The account type identifies the source. Errors: a missing column means a different schema. Limitations: the query reads live rows only.

Validation status: NOT_TESTED.

### Example: Normalizing Phone Numbers

```python
import re
from pathlib import Path

source = Path.home() / "mobile-lab" / "contacts" / "numbers.txt"
target = Path.home() / "mobile-lab" / "contacts" / "normalized.txt"

original = source.read_text(encoding="utf-8").splitlines()
normalized = [re.sub(r"[^0-9+]", "", number) for number in original if number.strip()]
target.write_text("\n".join(normalized) + "\n", encoding="utf-8")

print(f"Normalized {len(normalized)} numbers")
```

Objective: the script removes formatting characters from synthetic numbers. Dependencies are the Python standard library. Expected output is a count and a derived file. Interpretation: normalized values are for comparison only. The original values must be preserved. Error handling: blank lines are skipped. Limitations: the script does not handle country codes or extensions.

Validation status: NOT_TESTED.

### Command Notes

The SQL example joins raw contacts to data rows. It assumes column names that exist in one Android version. A different version may use different names. The examiner reads the schema before running the query. A missing column is a signal to adapt the query, not a reason to report zero contacts.

The Python example normalizes numbers by removing formatting characters. Normalized values are useful for comparison but must never replace source values. A number with a country code and a national number may normalize to different strings. The examiner records the original and normalized values side by side.

For casework, the contacts database and its WAL file are copied together. The collection is hashed before query. The query is saved with the output.

### Validation Exercise

Create a synthetic contacts database with two raw contacts from different accounts and one aggregated contact. Run the query and confirm that the account types appear. Run the normalization script on numbers with and without formatting. Record any mismatch. This exercise validates the parser before casework.

## Advanced Topics and Limitations

### Deleted Contacts

A deleted contact row may remain in free pages. Recovery is uncertain. A recovered row supports the conclusion that the database once held that value. It does not show when or why it was removed. A sync service may also remove a contact locally while keeping it in the cloud.

### Deleted Contacts in Detail

A deleted contact row may remain in free pages of the database. Recovery is uncertain. A recovered row supports the conclusion that the database once held that value. It does not show when the contact was removed.

A sync service may remove a contact from the device while keeping it in the cloud. A user may delete a contact through the interface. An application may clear its own cached copy. These events can produce similar local results. The examiner lists them as alternatives.

### Privacy and Scope

Contact records are personal data. Use synthetic contacts in training. Do not examine another person's contacts without lawful authority. A cloud account requires the proper legal process. The vault does not provide instructions for unauthorized account access.

### Cross-Source Correlation

Useful pairs include a contact number and a call log address, a contact email and a message participant, and a contact photo and a social application avatar. Each comparison uses stored values and records the source. A mismatch may reflect formatting or a stale label.

### Documentation Requirements

A contact finding should include the source database path, the schema version, the raw contact identifier, the account type and name, the field name, and the stored value. A display name should be labelled with its source table. A normalized number should be labelled as derived.

A contact finding should not stand alone as identity evidence. It should be tied to the artifact it helps interpret. A call log row with a name from a contacts database is a clear statement. A name without a source is not.

### Limits to State

- The acquisition may not include the system contacts database.
- A contact may originate from a cloud account rather than the device.
- Cached names in other applications may be stale.
- The examples are synthetic and were not executed for this note.

### Final Review Checklist

A contact finding should include the source database, the raw contact identifier, the account type and name, the field name, and the stored value. A normalized number must be labelled as derived. A display name must be labelled with its source table.

A contact row is a mapping. It is not proof of identity or authorship. Keep that limit visible.

### Common Student Errors

The first error is reading the aggregated contact without checking raw contacts. The account source disappears in the aggregated view. The second error is treating a cached name in a messaging application as a current contact. It may be stale. The third error is assuming that a contact timestamp records when a person entered the data. Sync often writes those values.

### Closing Practice Note

Contacts are often used as a lookup table rather than as a finding. That is a valid use. The examiner should still record the lookup source. A call log row with a name from a contacts database is a clear statement. A call log row with a bare name and no source is not.

### One More Distinction

A contact label in a call log and a label in the contacts database may differ. The call label is a snapshot. The contacts label is current state. Neither is the correct name in every context. Report both with their sources.

### Closing Reflection

Contacts work best as a bridge between identifiers and labels. A bridge is useful only when its endpoints are clear. The raw contact, the account, and the field give the endpoints. Without them, a name is just a string.

### Practice Reminder

A contact database may be synced while the device is connected. A contact added during examination changes the evidence. Isolate the device when appropriate and record the collection time. A later comparison with a cloud export should state that sync may have continued.

### Final Note on Tool Versions

Contact schemas changed when platforms moved to account-based aggregation. A parser built for the older schema may return zero contacts on a newer device. Record the platform version and the parser version. Check the database files directly before accepting a zero result.

### Final Note on Corroboration

A contact name is a label used by many other artifacts. It gains strength when the same mapping appears in a backup, a cloud export, and a device database. It loses strength when only a single cached copy exists. The examiner states the number and type of sources behind each mapping.

### Closing Note on Aggregation

Aggregation hides origin. A displayed contact may combine values from several accounts. The raw contact rows reveal the origin. An examiner uses them whenever the source matters to the finding.

### Closing Note on Account Context

Record the account type with every synced contact. It tells the reader where the record came from. A contact from a corporate directory and a contact created on the device carry different implications. The stored name may be identical. The origin is what matters.

### Closing Note on Negative Results

A zero contact result should trigger a path check. List the database files present. If a contacts database exists and the parser returns nothing, the parser is likely unsupported for that version. Report the limitation rather than the zero.

## Summary

Contacts are aggregated records from several accounts. An examiner reads raw contacts and account fields before using a display name. A contact row supports a mapping claim, not a claim about who entered it or when. Correlation with calls and messages gives the mapping context.

The practical rule is to ask where a name came from. A name from a local raw contact, a corporate directory, a cloud sync, and an application cache all mean different things. The stored value is the same. The source is what gives it meaning.

## References

- [Android Developers: Contacts Provider](https://developer.android.com/guide/topics/providers/contacts-provider) — Google. Accessed 2026-11-27.
- [Apple Developer: Contacts framework](https://developer.apple.com/documentation/contacts) — Apple. Accessed 2026-11-27.
- [SQLite documentation](https://www.sqlite.org/docs.html) — SQLite Consortium. Accessed 2026-11-27.
- [ALEAPP: Android Logs Events And Protobuf Parser](https://github.com/abrignoni/ALEAPP) — Abrignoni and contributors. Accessed 2026-11-27.
- [iLEAPP: iOS Logs, Events, And Plist Parser](https://github.com/abrignoni/iLEAPP) — Abrignoni and contributors. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1, Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
