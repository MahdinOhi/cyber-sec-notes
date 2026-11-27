---
title: Log Integrity
aliases:
  - Log Integrity Controls
  - Log Tamper Evidence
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

# Log Integrity

> [!info]+ Key idea
>
> Log integrity is the property that a record has not changed since it was written. Forensic practice establishes it with preservation, hashing, access control, and forwarding, while admitting that a matching hash proves only that two copies are identical.

## 1. Fundamentals

### Definition and purpose

Log integrity means that a log record reflects what a source wrote and has not been altered since. The purpose is to let an investigator rely on the sequence and content of records. A log that can be edited without detection is weak evidence, because an attacker could remove traces or insert misleading entries.

Integrity is not the same as authenticity. Authenticity asks whether the record genuinely came from the claimed source at the claimed time. Integrity asks only whether the record changed after it was created. A hash can show integrity between two points in time, assuming the algorithm is sound. It cannot prove that the original record was truthful, complete, or produced by the claimed source. [[Evidence-Integrity]] and [[Evidence-Authenticity]] explain this distinction for digital evidence generally.

This note describes controls that protect logs and methods that test integrity. [[Log-Tampering-Indicators]] covers signs of alteration. [[Log-Rotation]] and [[Log-Retention]] cover the operational side of keeping records.

### Why logs are attractive targets

Logs record actions that an attacker may want to hide. An intruder who gains administrative access may delete authentication records, clear an event log, or edit a file. A defender who notices a gap may not know whether the gap is deletion or a logging failure. Good integrity design reduces the chance that an attacker can alter records and increases the chance that an attempt will be detected.

Attackers also insert false records. A fabricated log line can point an investigation toward an innocent party. Integrity controls such as authenticated transport reduce this risk. A forensic analyst should treat any log as a claim that must be assessed against source configuration and independent records, not as an unquestionable transcript of events.

The order of controls matters. A log that is forwarded immediately to a protected collector survives deletion of the local copy. A log that is hashed only at acquisition cannot show whether it was edited before acquisition. A design that combines forwarding, restricted access, and scheduled hashing gives an investigator both a surviving copy and a history of changes. Each control covers a different stage of the threat.

### Terminology defined at first use

- Hash: a fixed-length value computed from data, used to detect changes.
- Append-only: a storage mode that allows new records but not editing of old ones.
- WORM (write once, read many): storage that cannot be rewritten after writing.
- Digital signature: a cryptographic value that proves who signed data and that it did not change.
- Forwarding: sending records to another system as they are created.
- Chain of custody: the documented history of an evidence item.
- Non-repudiation: evidence that prevents a party from plausibly denying an action.

### A simple example

A server forwards its authentication logs to a collector as records are created. An attacker later deletes the local log file. The collector still holds the records, so the investigation can continue. The investigator hashes the collector export at acquisition and again during analysis. A matching hash shows the export did not change in the analyst's hands. The local deletion remains visible as a gap, which is a separate observation.

## 2. Technical internals

### Threats to log integrity

Threats fall into three groups. Records may be deleted, altered, or inserted. Each leaves different traces.

```mermaid
flowchart TD
  A["Log record at source"] --> B["Local storage"]
  B --> C["Forwarding channel"]
  C --> D["Collector storage"]
  D --> E["Acquisition export"]
  E --> F["Working copy"]
  B --> G["Deletion risk"]
  B --> H["Editing risk"]
  C --> I["Injection risk"]
  D --> J["Collector alteration risk"]
```

The diagram marks where risks arise. Local storage is vulnerable to a host compromise. The forwarding channel is vulnerable to injection if it is not authenticated. The collector is vulnerable if an attacker gains access there. The acquisition export and working copy are protected by hashing and custody records. Each stage needs its own control.

### Hashing as an integrity control

A cryptographic hash maps data to a fixed-length value. A change to the data produces a different value. Common algorithms include SHA-256 (Secure Hash Algorithm 256-bit) and SHA-3. An investigator computes a hash at acquisition and records it with the evidence identifier. Recomputing later detects changes.

Hashing detects changes after the hash was taken. It does not show whether the file was complete or correct when the hash was taken. A matching hash supports integrity, not authenticity or correctness of collection. This limitation is stated in [[Hash-Verification]] and must be repeated in reports.

Hash choice matters. SHA-256 is widely supported and remains appropriate for forensic manifests. Older algorithms such as MD5 (Message Digest 5) and SHA-1 are collision-prone and should not be used as the sole integrity control. A collision allows two different inputs to produce the same value, which weakens the guarantee. Some legacy systems still report MD5 values; those can be recorded for compatibility but should not replace a modern hash.

A manifest should list the evidence identifier, file name, size, algorithm, hash value, acquisition time, timezone, and tool version for each item. The manifest itself should be hashed and stored with the custody record. Without those fields, a hash is just a number with no clear link to an item.

### Append-only and WORM storage

An append-only design allows records to be added but not modified. It may be implemented in software, in a file system, or in storage hardware. WORM storage prevents rewriting once data is written. These controls reduce the opportunity for alteration but do not remove it if an attacker gains privileged access to the storage system.

A log file marked append-only can still be deleted if the attacker has the right permissions. Forwarding to a separate system with restricted access is stronger. The best design combines several controls rather than relying on one.

File permissions are part of this design. A log file writable by a service account can be altered by anyone who compromises that service. Restricting write access to the logging component reduces the attack surface. An investigator should record the permissions observed at acquisition, because they help assess how much weight the log deserves. A file that was world-writable is weaker evidence than one writable only by a protected service.

Access to the log store should itself be logged. A record showing who read or exported a log helps reconstruct custody. If that access log is missing, the investigator should say so. The absence does not prove tampering, but it reduces the ability to rule it out.

### Signing and authenticated transport

A digital signature binds a record or a batch of records to a signing key. A verifier with the public key can detect changes and confirm the signer. Signing is common in high-assurance environments. It requires key management, which can itself fail.

Authenticated transport prevents an unauthorized party from injecting records into a forwarding channel. Syslog over TLS (Transport Layer Security) and authenticated HTTP (Hypertext Transfer Protocol) ingestion are common examples. Without authentication, a log collector may accept fabricated messages from any host that can reach it.

### Sequence numbers and chaining

Some log systems attach a sequence number to each record. A gap in numbering suggests deletion or loss. A more advanced design hashes each record together with the previous hash, forming a chain. Altering one record breaks the chain. Verifying a chain requires the original records and the algorithm, which may not be available to an investigator. When available, it strengthens integrity claims; when absent, its absence is not proof of weakness.

Sequence numbers must be interpreted with the log's lifecycle. A service restart may reset a counter. A rotation may start a new file with a fresh sequence. A collector may renumber records during ingestion. An investigator should check the configuration and the rotation boundaries before calling a gap suspicious. Comparing the sequence with the file's own header, if one exists, helps distinguish a real gap from a new segment.

## 3. Forensic analysis

### Observed evidence

Integrity observations include file hashes, sequence gaps, file modification times, collector records of receipt, and time-service events. Each is a fact about the evidence store, not necessarily about the underlying events.

A file modification time that changes during an investigation is an observation. An interpretation might be that another process wrote to the file. An assumption would be that an attacker did it. The analyst records the observation and lists alternatives.

### Artifact creation and storage location

Hashes and manifests are derived artifacts. They belong in the case notes and must be protected. A hash stored in the same location as the evidence offers little protection if an attacker can alter both. Keep custody records separately where practical.

Derived tables from parsed logs are also subject to integrity control. Hash them at creation and record the parser version. A reviewer who recomputes the parse should get the same output. [[Forensic-Documentation]] explains how to record the method.

### Recovery method

To verify integrity, the analyst recomputes the hash of an acquired file and compares it with the value recorded at acquisition. If they match, the file has not changed since acquisition. If they differ, the analysis stops and the discrepancy is documented. The analyst must not silently use the changed file.

To detect prior tampering, the analyst looks for sequence gaps, inconsistent timestamps, and records that contradict other sources. A gap is a lead, not proof. Recovering deleted records may be possible from backups or from a collector copy. Any recovered record is derived evidence and must be validated.

### Supported and unsupported conclusions

A matching hash supports the statement that the file is unchanged since the hash was computed. It does not prove that the file contains every record the source wrote. It does not prove that the records are truthful.

A sequence gap supports the statement that numbering is not continuous. It does not prove deletion. Explanations include a service restart, a rotation boundary, transport loss, and deliberate removal. [[Missing-Log-Analysis]] describes how to reason about gaps.

File timestamps require similar care. A modification time that falls during the incident may look like tampering, but it may reflect ordinary rotation. A creation time that is later than the earliest record may reflect a copy operation rather than a new file. The analyst should compare file metadata with the record contents and with the rotation schedule. [[File-Timestamps]] explains how file system times are set.

An integrity finding should name the exact check performed. Saying "the log was verified" is too vague. Saying "the SHA-256 value of the exported file matched the acquisition manifest dated 2026-11-27" is precise and reviewable.

### Alternative explanations and reliability

Alteration may be malicious or accidental. A log file may be truncated by a disk-full condition. A collector may drop records during an outage. An application may rewrite a file during rotation. Each alternative has a different signature, and the analyst checks configuration and operational records.

Reliability depends on the controls that were active. A log forwarded over an authenticated channel to a restricted collector is stronger than a local file on the source host. A signed record with a verified key is stronger than an unsigned one. The report should describe the controls that actually existed and the period during which they were active.

A control that was installed after the incident does not protect records from before it. Check change records for the logging system itself. An upgrade that introduced forwarding may explain why older records exist only locally and newer records exist in both places.

### Correlation

Integrity findings are often corroborated across sources. A record in a collector that is absent locally suggests local deletion. A sequence gap in both sources suggests an upstream logging failure. A timestamp that contradicts an independent source suggests a clock problem or an edited record. [[Event-Correlation]] describes the general method.

Corroboration may also weaken a suspicion. If a local file has a gap but the collector has continuous records covering that time, the more likely explanation is local loss after forwarding, not a gap in logging. The analyst should record both observations and explain which source is more complete. A conclusion based on only one source is weaker than one that accounts for both.

## 4. Practical implementation

### Acquisition principles

Hash the log file at acquisition. Record the identifier, source, collector, time, timezone, method, tool, and version. Set the original read-only. Work on a copy. Rehash at the end of the examination. Document every transfer in the custody record.

### Command examples

Compute a SHA-256 hash on Linux.

```bash
sha256sum case01/auth.log
```

Purpose: produce a hash for the acquisition record. Expected output: a hexadecimal value and the file name. Interpretation: the value is a baseline. Limitations: it detects later changes only.

Compute a hash in PowerShell.

```powershell
Get-FileHash -Algorithm SHA256 "C:\cases\case01\auth.log" | Format-List
```

Purpose: produce the same baseline on Windows. Expected output: path, algorithm, and hash. Interpretation: record all three. Limitations: the tool must be available in the environment.

Verify a hash later.

```bash
sha256sum -c case01/notes/original-hash.txt
```

Purpose: compare the current file with a stored hash. Expected output: an OK or FAILED line. Interpretation: OK means unchanged since the hash file was created. Limitations: the hash file itself must be protected.

Check for sequence gaps with Python.

```python
numbers = []
with open("case01/derived/sequence.txt") as handle:
    for line in handle:
        if line.strip().isdigit():
            numbers.append(int(line))
gaps = [(a, b) for a, b in zip(numbers, numbers[1:]) if b != a + 1]
print("records:", len(numbers), "gaps:", gaps[:10])
```

Objective: find breaks in a sequence of record numbers. Dependencies: Python 3 standard library. Expected output: record count and a list of gaps. Interpretation: a gap is a lead. Error handling: non-numeric lines are skipped. Evidence implications: save the output as a derived artifact and hash it. Limitations: a restart may legitimately reset the numbering.

### Workflow summary

1. Identify the logging controls that were active during the period.
2. Acquire raw logs and hash them immediately.
3. Record custody details and set originals read-only.
4. Work on copies and hash derived outputs.
5. Check sequence numbers and file times for anomalies.
6. Compare with collector copies, manifests, and independent sources.

7. List alternative explanations for each anomaly.
8. Rehash originals at the end and report any change together with the custody entries that explain it.

A reviewer should be able to repeat every integrity check from the notes alone. Keep the acquisition manifest, the hash values, the tool version, and the custody records together so that each claim in the finding can be traced to a specific check and a specific file.

## 5. Advanced techniques

### Automation of integrity checks

An organisation can compute hashes on a schedule and store them centrally. The history of hashes shows when a file changed. This is more useful than a single hash taken after an incident. An investigator should request such history when available. The storage of the hash history needs its own protection.

### Signed logs and verification

Where records are signed, an investigator should verify the signature chain and record the keys used. A broken signature may indicate alteration or a key rotation. Check the key management records before reporting tampering. Verification is a derived result and must be documented.

Signature verification also depends on time. A signature made with a key that was valid at signing time but later revoked may still be valid historically. The investigator should use the key state relevant to the record, not only the present state. Certificate and key records belong in the case notes when signature evidence is cited.

### Large-scale processing

At scale, integrity is checked against manifests produced during ingestion. An index may not preserve enough information to verify individual records. Preserve the raw store and the manifest. Sampling supports triage, but a final integrity claim needs the complete set.

### Cloud and third-party logs

Cloud providers control the storage and integrity of their audit logs. An investigator can export records and hash the export, but cannot verify the provider's internal controls. The provider's documentation and attestation reports describe those controls. State this dependence in the report. [[Cloud-Audit-Logs]] covers the source-specific details.

### Anti-forensic indicators

An attacker may clear a log, edit selected records, or change a clock to make edits look natural. Signs include sequence gaps, contradictory timestamps, and file times that do not match record content. [[Log-Tampering-Indicators]] develops this analysis. A single sign is a lead; multiple consistent signs strengthen the case but still require alternative explanations.

A subtle form of manipulation is selective deletion of a short window. The remaining sequence appears continuous if the source renumbers records after deletion. Detecting this requires a second source or an independent count, such as a collector receipt total. An investigator should seek such counts whenever a finding depends on completeness.

> [!warning]+ Integrity limit
>
> A matching hash proves that two copies are identical. It does not prove that the record is authentic, complete, or truthful. State those limits in every finding that relies on a hash.

## References

- [NIST SP 800-92](https://csrc.nist.gov/pubs/sp/800/92/final) — NIST. September 2006. Historical guidance. Accessed 2026-11-27.
- [RFC 5424: The Syslog Protocol](https://www.rfc-editor.org/rfc/rfc5424) — IETF. Accessed 2026-11-27.
- [RFC 5246: The Transport Layer Security Protocol Version 1.2](https://www.rfc-editor.org/rfc/rfc5246) — IETF. Accessed 2026-11-27.
- [NIST FIPS 180-4: Secure Hash Standard](https://csrc.nist.gov/pubs/fips/180-4/upd1/final) — NIST. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST SP 800-86](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
- [Python documentation](https://docs.python.org/3/) — Python Software Foundation. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
