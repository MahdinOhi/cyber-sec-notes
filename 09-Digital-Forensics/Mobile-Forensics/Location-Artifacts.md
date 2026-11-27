---
title: Location Artifacts
aliases:
  - Mobile Location Forensics
  - GPS and Location History Artifacts
tags:
  - digital-forensics
  - mobile-forensics
  - artifacts
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Module 09
difficulty: advanced
---

# Location Artifacts

> [!info]+ Key idea
>
> Mobile location records come from GPS, Wi-Fi, cellular, and application estimates, each with a different precision and source. A coordinate in a database supports the statement that a service recorded that estimate, not that a person stood at that exact point.

The central habit in location analysis is to keep the source and the uncertainty attached to every coordinate. A coordinate without a source is weak. A coordinate without an accuracy value is weaker. A coordinate attributed to a person without support is an assumption.

Location evidence can place a device near an area at a time. It can corroborate a photograph, a call, or a message. It can also mislead. A Wi-Fi based estimate may be off by hundreds of metres. A cloud record may reflect a different device. A geotag may have been copied from another file. This note explains the sources and limits of mobile location artifacts. Related notes in this domain include [[Media-Files]], [[Mobile-Cloud-Synchronization]], and [[Application-Data]].

## Fundamentals

### Definition and Purpose

A location artifact is any stored value that describes a position, movement, or place associated with a device or account. It may be a coordinate, a place name, a Wi-Fi access point identifier, a cell identifier, or a route.

Location services exist to support maps, weather, ride sharing, and many other applications. The operating system combines several inputs. Applications store results. Cloud services keep longer histories.

### Why Location Artifacts Matter

Location evidence can answer questions about where a device was. It can place a device near a scene, show travel between places, or contradict a stated location. It can also link a photograph to a place.

Location evidence is rarely precise enough to place a person at an exact spot. An examiner must report the stated accuracy of each estimate and the source of the record. A claim about a person requires more than a coordinate.

### Evolution of Location Services

Early phones had no location sensor. A network could estimate the serving cell but kept that information at the provider. The introduction of GPS receivers in phones changed forensics. A device could store coordinates locally.

The next change was assisted positioning. A device could use Wi-Fi access point lists and cell identifiers to get a fast estimate indoors. That improved user experience but made forensic interpretation harder. A coordinate could come from several sources, and the source was not always recorded.

Cloud services then began to keep long location histories. A device might hold only recent fixes while a cloud account held years of data. The examiner now works with device records, file metadata, and provider exports. Each has its own timestamps and uncertainty.

### Key Terms

- GPS means Global Positioning System, a satellite based positioning system.
- GNSS means Global Navigation Satellite System, the general category of satellite positioning.
- Wi-Fi positioning estimates location from nearby access points.
- Cell positioning estimates location from the serving cellular tower.
- Fused location is a system estimate that combines several inputs.
- Accuracy radius is an estimated error distance reported with a coordinate.
- Geotag is a coordinate embedded in a file.
- Significant location refers to places a system considers frequently visited.
- Route is a sequence of positions over time.

### Location Sources and Precision

| Source | Typical precision | Forensic limitation |
|---|---|---|
| GPS in open sky | Several metres | Poor indoors; slow first fix |
| Wi-Fi positioning | Tens to hundreds of metres | Depends on access point database |
| Cell positioning | Hundreds of metres to kilometres | Depends on tower density |
| Fused estimate | Varies | Source may not be recorded |
| User typed place | Exact text, unknown truth | User-controlled |
| Geotag in a file | Depends on origin | May be copied or edited |

## Technical Internals

### How a Device Determines Location

A device may use several inputs. A GNSS receiver computes position from satellite signals. A Wi-Fi scan reports nearby access point identifiers and signal strengths. The cellular modem reports serving cell information. Motion sensors help refine movement between fixes.

The operating system may combine these into a fused estimate. An application receives a coordinate, a timestamp, and an accuracy value. The application may store all three or only the coordinate. An examiner who finds a coordinate without an accuracy value has less context.

### GNSS and Positioning Details

A GNSS receiver computes position from signals sent by satellites. It needs signals from several satellites to solve for latitude, longitude, altitude, and time. In open sky, accuracy can be a few metres. Indoors, among tall buildings, or with a weak signal, accuracy degrades.

Assisted GPS uses network data to speed up the first fix. Wi-Fi positioning compares observed access points with a database of known locations. Cell positioning uses the serving tower. Both are less precise than a good GNSS fix.

A location record may carry an accuracy radius. The radius is an estimate, not a guarantee. A fix with a radius of 100 metres means the service believes the true position is likely within that distance. It does not define a hard boundary. An examiner must not treat the circle as certain.

Altitude is less reliable than horizontal position. A barometric sensor can improve it. A record with an altitude should be labelled with its source when known.

### Android Location Records

Android exposes location through system services. Applications with permission can request a location and store the result. The system may keep recent location records in a system database. Applications keep their own records in their databases.

A system record may include latitude, longitude, accuracy, a timestamp, and a source. A source value may indicate GPS, network, or fused. A source value is useful but not always present.

Google Location History may be synced to an account. It may contain a timeline of positions with timestamps and place labels. A cloud export can provide records far beyond the local retention period. Access requires lawful process.

### Android Location in Detail

Android location services may keep a record of recent fixes. The fields can include latitude, longitude, accuracy, a timestamp, and a provider name. A provider name may indicate GPS, network, or fused. A fused provider may not reveal which sensor contributed most.

Applications that hold the fine location permission can request fixes. They may store results in their own databases. A weather application may keep a city. A fitness application may keep a route. A mapping application may keep both current position and search results.

Google Location History may be available through a cloud export. It can contain place labels, activity classifications, and paths. A place label is derived by a service. It does not prove that the user entered the building. An activity label such as walking or driving is a classification, not an observation of a person.

### iOS Location Records

iOS maintains a location database with estimates from GPS, Wi-Fi, and cellular sources. It may store significant locations that the system considers important. Applications store their own location records in their containers.

A system database row may include a coordinate, an accuracy radius, a timestamp, and a source. Some databases store values in formats that need documented conversion. A parser must handle the version used by the device.

iCloud may sync location-related records. A cloud export is a separate source with its own timestamps. The examiner does not assume that a local row and a cloud row describe the same fix.

### iOS Significant Locations and App Records

iOS may keep records of places it considers significant. These can include a coordinate, a time interval, and a visit count. A significant location record supports the conclusion that the system classified a place as Important. It does not prove that the user visited at the exact recorded time.

Applications store their own location data. Some use the system service. Others use their own logic. A ride application may store pickup and drop-off points. A social application may store a shared location. A shared location may be chosen by the user from a list rather than measured by the device.

The iOS location database may be present in a backup with a hashed name. The manifest resolves it. A file system extraction from an unlocked device may show the original file and related tables.

### Geotags in Files

A photograph may contain a coordinate in its metadata. The coordinate may come from the device's location service or from another application that added it. A messaging application may strip metadata from an image. A social application may rewrite it.

A geotag supports the conclusion that the file contains that coordinate. It does not prove where the device was. The file may have been received from another person.

### Wi-Fi and Cell Observation Lists

A device may store lists of nearby Wi-Fi access points or observed cell identifiers. These lists are used to improve positioning. An access point list supports the conclusion that the device observed those identifiers at some time. It does not prove the device's position. The position is inferred from a database held by a service.

Access point names can change. A router may be moved. A service database may be outdated. A cell identifier may be recorded while the device is at the edge of a coverage area. These facts reduce precision.

An examiner who uses an access point list to estimate a location must state that the estimate depends on a third-party database. The estimate is analytical output, not a stored device fact.

### Application Location Stores

Applications store location for many purposes. A weather application may keep a recent city. A fitness application may keep a route. A ride application may keep pickup and drop-off points. A mapping application may keep search results.

A search result is not a location of the device. A user may search for a place far away. An examiner must identify the field meaning before interpreting it. The application database schema and the column name help.

### Timelines and Routes

A route is a sequence of fixes. Each fix has a timestamp and an accuracy. A timeline is built by sorting fixes. Gaps may reflect a device that was off, an application without permission, or data that was cleaned up.

A route supports a statement about recorded movement. It does not prove who carried the device. A device can be in a bag or in a vehicle.

A gap in a route is not evidence of movement by other means. It may reflect a disabled service, an application without permission, a reboot, or a cleanup operation. The examiner records the gap and does not fill it with assumptions.

### Accuracy Semantics

An accuracy value is a statistical estimate produced by the positioning service. It is not a measured error. A fix with a small radius can still be wrong. A fix with a large radius can still be close.

The examiner reports the accuracy value with the coordinate. A location statement should include the radius. "The device was recorded near this point with a reported accuracy of 500 metres" is a careful statement. "The device was at this point" is not.

## Forensic Analysis

### Observable Evidence

Location evidence includes coordinates, accuracy values, timestamps, place labels, source indicators, access point lists, and cell identifiers. Each is an observation with a limit.

A place label may come from a map service and may change over time. A coordinate is a numeric estimate. A timestamp may be a device time or a server time.

### Artifact Creation

A system service writes system location rows. An application writes its own rows when it receives a location. A camera application may write a geotag into a file. A cloud service writes sync records.

The writer affects meaning. A row written by a system service is structural. A label written by an application is user-facing and may be derived from a service.

### Supported and Unsupported Conclusions

A fix with a coordinate and accuracy supports the conclusion that a service recorded that estimate with that uncertainty. It does not prove a person was at the coordinate. A geotag supports the conclusion that the file contains that coordinate. It does not prove the file was created there.

Alternative explanations include stale estimates, cloud sync, copy from another file, search results, and wrong device clock. The examiner states them when they cannot be excluded.

### Reliability and Correlation

A GPS fix with a small accuracy radius is stronger than a Wi-Fi estimate. A structural system record is stronger than a user typed label. A record with a source field is more informative than one without.

Correlation improves findings. A photograph geotag can be compared with a system location fix and a cloud timeline. A call can be compared with a cell identifier record. Each source remains separate.

### A Worked Interpretation

Consider a synthetic case. A location fix shows a coordinate with a reported accuracy of 500 metres at a stored time. A photograph found on the device has an embedded coordinate about two kilometres away. A cloud timeline shows the account near the photograph coordinate at a later time.

Observation one: a system fix with a large accuracy radius exists. Observation two: a file contains a different coordinate. Observation three: a cloud record shows a later position. Interpretation: three records exist with those values. The large accuracy radius means the system fix cannot exclude the photograph location.

Assumption: the device was at the photograph coordinate when the photograph was taken. This is not supported. The photograph may have been received. The geotag may have been copied. The system fix may be stale.

The examiner reports each source separately, includes the accuracy value, and lists alternatives. A conclusion about a person requires independent support.

### Search Results and Device Position

A mapping application may store a searched address. That address is not the device location. A user can search anywhere in the world. A route between two points is not proof that the user travelled it. An examiner reads column names and schema documentation before treating a stored place as a position.

### Command Notes

The Python script filters by accuracy. The threshold is a training choice. A casework threshold must be justified by the question. A rejected fix is still evidence that the service produced an estimate. It is not erased or hidden.

The SQL query uses a numeric timestamp window. The unit must be verified before the window is chosen. A millisecond value against a second range returns nothing. The query reads live rows only.

### Validation Exercise

Create a synthetic location table with three fixes from known sources and known accuracy values. Run the query and the filter. Confirm that the known fixes appear with the expected values. Record any mismatch. This exercise validates the parser before casework.

### Time Handling and Clock Drift

A location fix timestamp may come from the device clock, a satellite clock, or a server clock. These may differ. A device with a wrong clock writes wrong local times. A cloud record may be corrected later.

The examiner converts all timestamps to UTC with a documented rule and keeps original values. A timeline is derived output. A mismatch between a device fix and a cloud record may be clock drift rather than a false record.

## Practical Implementation

### Lab Environment

Use synthetic location records created for training. The following examples do not contact a device.

### Example: Filtering Synthetic Location Records

```python
import json
from pathlib import Path

source = Path.home() / "mobile-lab" / "location" / "fixes.json"
target = Path.home() / "mobile-lab" / "location" / "derived" / "filtered.jsonl"

records = json.loads(source.read_text(encoding="utf-8"))
target.parent.mkdir(parents=True, exist_ok=True)

kept = []
for fix in records:
    accuracy = fix.get("accuracy", float("inf"))
    if accuracy <= 100:
        kept.append(fix)

with target.open("w", encoding="utf-8") as out:
    for fix in kept:
        out.write(json.dumps(fix, sort_keys=True) + "\n")

print(f"Kept {len(kept)} of {len(records)} fixes")
```

Objective: the script keeps fixes with reported accuracy of 100 metres or better. Dependencies are the Python standard library. Expected output is a count line and a derived file. Interpretation: the threshold is arbitrary and must be documented. A rejected fix is not false. It is less precise. Error handling: a missing accuracy field defaults to a large value. Limitations: the script does not convert epochs or timezones.

Validation status: NOT_TESTED.

### Example: Querying a Synthetic Location Table

```sql
SELECT latitude, longitude, accuracy, timestamp, source
FROM location_fixes
WHERE timestamp BETWEEN 1700000000 AND 1700086400
ORDER BY timestamp ASC;
```

Purpose: the query returns fixes in a one-day window. Installation: use a SQLite client on a working copy. Expected output: coordinate rows with accuracy, time, and source. Interpretation: the timestamp unit must be verified. A wrong unit returns no rows or an absurd set. Limitations: the query reads live rows only.

Validation status: NOT_TESTED.

## Advanced Topics and Limitations

### Cloud Location History

A cloud service may keep location history long after the device removed it. A cloud export can reveal travel that is absent locally. Its timestamps may be server times. Its source labels may differ from device labels. The examiner treats it as a separate source.

### Anti-Forensic Indicators

Indicators include a location database with a gap during an active period, accuracy values that change abruptly, and geotags that conflict with system fixes. Each has benign explanations such as disabled location services, indoor fixes, and copied files. The examiner reports observations and alternatives.

### Cross-Device Cloud Records

A cloud account may include fixes from several devices. A phone, a tablet, and a watch can all report location to the same account. A cloud timeline may therefore show positions from a device that was not collected. The examiner reports the account context and does not attribute a cloud fix to a particular device without support.

A cloud record may also be retained after a device record is removed. An absence in local storage does not prove that the service has no record. Lawful process is required to request provider records.

### Privacy and Legal Boundaries

Location history is highly sensitive. Use synthetic data in training. Do not examine another person's location history without lawful authority. A cloud account requires the proper legal process. The vault does not provide instructions for unauthorized account access.

### Limits to State

- The reported accuracy determines how strongly a fix can be used.
- Cloud records may come from a different device on the same account.
- A geotag may be copied or edited.
- The examples are synthetic and were not executed for this note.

### Final Review Checklist

A location finding should include the source, the coordinate, the reported accuracy, the timestamp, the timezone rule, and the application or service that wrote the record. A geotag must be labelled with its source file. A cloud fix must be labelled with its account context.

A coordinate is an estimate recorded by a service. It is not proof of a person's position. Keep that limit beside the finding.

### Common Student Errors

The first error is dropping the accuracy value. A coordinate without accuracy cannot be weighed. The second error is treating a searched place as a device position. A user can search anywhere. The third error is attributing a cloud fix to the collected device when several devices share the account.

### Closing Practice Note

Location evidence works best as corroboration. A fix with a large radius can support a broad area. It cannot support a doorway. A geotag can support a place. It cannot support a person. The examiner writes the strongest statement the data allows and stops there.

### One More Distinction

A fix recorded by the device and a fix recorded by a cloud service can describe the same moment with different values. One may use a device clock. The other may use a server clock. One may use GPS. The other may use Wi-Fi. Report both with their sources. Do not select one as correct without evidence.

### Closing Reflection

Location analysis rewards modest claims. A broad area at a rough time is often all the data supports. A precise point at an exact second is rarely supported by a phone. The examiner who writes the modest claim is more credible than one who overstates.

### Practice Reminder

Document the accuracy value for every coordinate. If no accuracy value exists, say so. A coordinate with no accuracy is still evidence that a service stored a position. It is weak evidence of where the device actually was.

### Final Note on Tool Versions

Location parsers depend on platform schemas and on service formats. A parser validated on one iOS version may miss tables on another. Record the platform version and parser version. A zero result must be checked against the database files before it is reported.

### Final Note on Corroboration

A location claim is strongest when several independent sources agree. A device fix, a file geotag, and a cloud record that point to the same broad area support a careful statement. A single cloud record from a shared account supports much less. State the sources behind every claim.

### Final Note on Retention

Local location records may be short lived. A cloud service may keep them for years. A missing local record does not prove that no location was recorded. The examiner states whether cloud records were requested and what was received.

### Closing Note on Interpretation

A location record is a statement by a service about a position. It is not a statement by a person. The examiner reports the service statement with its uncertainty and leaves the person question to other evidence.

### Closing Note on Reporting

Write the coordinate with its accuracy and source in the same sentence. A reader should never need to search another section to find the uncertainty. A report that separates those facts invites the reader to forget one of them.

### Closing Note on Method

Record the method that produced each location value. A GPS fix, a Wi-Fi estimate, and a geotag are different observations. A reader cannot weigh the evidence without knowing the method.

### Closing Note on Time

Write the stored time and the converted time together. A converted UTC value without its original is hard to check. A timeline is useful only when each entry can be traced back to a stored field.

### Closing Note on Uncertainty

State the accuracy value in every location finding. A coordinate without uncertainty invites an exact claim that the data cannot support. The examiner's job is to describe what the service recorded, not to promise precision.

### Closing Note on Alternatives

List alternatives for every location claim. A fix may be stale. A geotag may be copied. A cloud record may come from another device. The alternatives are not guesses. They are known behaviors of the systems that create location records.

## Summary

Location artifacts record estimates from several technologies. An examiner reads the accuracy and source with each coordinate, identifies the writer, and correlates across device, file, and cloud sources. A coordinate supports a claim about a recorded estimate, not a claim about a person's exact position.

## References

- [Android Developers: Location APIs](https://developer.android.com/training/location) — Google. Accessed 2026-11-27.
- [Apple Developer: Core Location](https://developer.apple.com/documentation/corelocation) — Apple. Accessed 2026-11-27.
- [GPS.gov](https://www.gps.gov/) — US Space Force and DOT. Accessed 2026-11-27.
- [SQLite documentation](https://www.sqlite.org/docs.html) — SQLite Consortium. Accessed 2026-11-27.
- [ALEAPP: Android Logs Events And Protobuf Parser](https://github.com/abrignoni/ALEAPP) — Abrignoni and contributors. Accessed 2026-11-27.
- [iLEAPP: iOS Logs, Events, And Plist Parser](https://github.com/abrignoni/iLEAPP) — Abrignoni and contributors. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1, Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
