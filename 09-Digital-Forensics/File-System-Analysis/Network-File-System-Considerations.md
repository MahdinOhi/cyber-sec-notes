---
title: Network File System Considerations
aliases:
  - Network File System Forensics
  - NFS SMB Forensics
tags:
  - digital-forensics
  - file-system-analysis
  - network
  - smb
  - nfs
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: File System Analysis
difficulty: advanced
---

# Network File System Considerations

> [!info]+ Key idea
>
> A file accessed over a network exists in at least two places: the server and a client view, often with a local cache. Neither side alone shows the full picture. Cached copies, offline files, and sync metadata can preserve versions that the server no longer holds. Timestamps may reflect either clock. That is the main forensic value of client analysis.

Network file systems complicate forensic work because the file system is distributed across machines and over time. A user opens a path on a workstation, but the data may live on a server. The workstation may hold a cached copy. The server may hold logs and a different version.

This note explains the main protocols, the artifacts they create, and how an examiner correlates both sides. Related notes include [[Filesystem-Artifacts]], [[Timeline-Reconstruction]], and [[Alternate-Data-Streams]].

---

## 1. Fundamentals

### 1.1 Definition

A network file system lets a client access files stored on a remote server as if they were local. The client sends requests over a defined network protocol. The server performs operations on its storage and keeps the authoritative copy.

Common examples include Network File System (NFS), Server Message Block (SMB), and Apple Filing Protocol (AFP).

### 1.2 Purpose

Network file systems support shared storage, centralized management, and collaboration across many machines. They also create forensic complexity because state is split across machines and across time.

### 1.3 Historical context

NFS was developed at Sun Microsystems in the 1980s. SMB was developed for DOS and later became central to Windows networking. AFP served classic Mac systems.

Modern versions use different transport and caching behavior. An examiner records the protocol version before choosing analysis methods.

### 1.4 Terminology

A server exports or shares a directory tree.

A client mounts or maps that tree to a local path.

A file handle or file identifier names a remote object. It is not a human-readable path.

Caching stores remote data locally for faster access.

An oplock or lease is a mechanism that coordinates caching between client and server.

Offline files are cached copies that remain available when the server is unreachable. They may preserve older content.

### 1.5 A simple example

Consider a user who opens a document from a mapped drive. The SMB client fetches the file and may cache it locally. The user edits and saves. The server records the write.

An examiner who images only the workstation may find a cached copy with an older timestamp. An examiner who images only the server may miss the cached version. Both sides are needed.

### 1.6 Why network file systems matter in forensics

Network shares are common in enterprises. They hold shared documents and configuration. Client caches can preserve deleted files. Server logs can show access that client artifacts omit.

### 1.7 Distributed state model

A network file operation creates artifacts in several places.

1. The server file system records content and metadata.
2. The server application log records the session.
3. The client cache may hold a copy.
4. The client operating system may record the mount.
5. Memory may hold credentials and handles.

An examiner maps each artifact to its source before interpreting it.

### 1.8 Acquisition planning

Both sides are acquired. The server image includes the shared volume and logs. The client image includes cache and configuration.

Volatile evidence may hold handles and credentials. An examiner follows the order of volatility documented in `03-Evidence-Collection/`.

### 1.9 Network captures

A packet capture can show file operations on the wire. It may reveal protocol versions, endpoints, and timing.

Encrypted transports limit payload visibility. Connection metadata may still be useful. See `07-Network-Forensics/`.

### 2.18 Server-side artifacts

The server holds the authoritative file system. It also holds share configuration and access logs.

An examiner records export or share names and permissions. A permission change may affect interpretation of access.

### 2.19 Client-side artifacts

The client holds mount configuration, cached content, and sync metadata. Application state may hold recent paths.

An examiner records the client machine identity. A cache without a machine identity has limited value.

### 2.20 Identity mapping

An account on the client may map to a different account on the server. Logs on each side may use different identifiers.

An examiner resolves identity through domain records. The resolution is an interpretation. The raw identifier is the observation.

### 3.14 Volatile state

A live system may hold open handles to remote files. A handle can reveal a file that no longer appears in a directory listing.

An examiner records handle evidence with the process and time. It does not identify a person by itself.

### 3.15 Permission changes

A share permission may allow or block access. An examiner records the effective permissions at the time of interest where possible.

A permission record does not prove who changed it. Correlation with logs is required.

### 5.10 Practical workflow

An examiner often follows a sequence on network file system evidence.

1. Identify shares, mounts, and protocol versions.
2. Image server and client with write protection.
3. Parse server file system and permissions.
4. Parse client cache and mount configuration.
5. Read logs from both systems.
6. Hash copies and group by content.
7. Normalize timestamps with clock tolerance.
8. Correlate with network and memory evidence.
9. Write findings with alternatives.

Each step produces a record that another examiner can repeat.

### 5.11 Limits of distributed evidence

Neither side alone is complete. A server may lack a cached version. A client may lack a server log.

An examiner states which sources were available. Conclusions are limited to those sources.

---

---

## 2. Technical Internals

### 2.1 NFS architecture

NFS uses remote procedure calls (RPC). Versions 2 and 3 are largely stateless. The server does not keep a per-client session state.

Clients use file handles to name objects. A handle may remain valid after a rename.

Attribute caching lets a client reuse metadata without contacting the server. That can hide recent server changes. An examiner who trusts client metadata alone may misread the timeline.

NFS version 4 is stateful. It adds sessions, delegations, and stronger identity handling. That changes which logs exist.

### 2.2 SMB architecture

SMB operates over TCP, commonly on port 445. SMB2 and SMB3 introduced improved authentication, performance, and encryption options.

A client establishes a session and connects to a share. Names are resolved through the server.

Opportunistic locks and leases let a client cache data. The server can break a lock when another client needs access.

### 2.3 Client-side caching

Windows uses Offline Files, also called Client Side Caching (CSC). Cached files live under a system directory. A database tracks state and synchronization.

Cache entries may remain after the original is deleted. An examiner may recover content from the cache even when the server copy is gone.

The cache database is structured and may be partially written. An examiner uses dedicated parsers.

A cache entry may be marked for deletion while content remains. An examiner reads raw entries rather than relying on the live view.

### 2.16 Cache policies

Organizations may configure cache behavior. A policy can disable caching for sensitive shares.

An examiner records policy where available. Absence of cached content may reflect policy, not user behavior.

### 2.4 Sync clients

Cloud and enterprise sync clients maintain local copies and metadata. Some use placeholder files that fetch content on access.

Sync metadata may record deletion, conflict, or version history. A local placeholder may have no content while the server holds the file.

### 2.5 Mount artifacts

Clients record mounted shares in configuration or registry entries. These records show which server paths were accessed.

A mount record does not prove that a person accessed a file. It shows configuration only. Access requires separate evidence.

### 2.6 Credentials and handles

Authentication material may exist in memory. File handles may appear in process structures.

An examiner handles credential material carefully. Its presence does not show who used it or when.

A live acquisition may capture handles that a disk image cannot. The examiner records the acquisition method and its limits.

### 2.17 Timestamp sources on the client

A cached file may carry the server timestamp copied at fetch time. The client may add its own timestamps for cache creation and modification.

An examiner records each field by name. A single combined time would hide the distinction.

### 2.7 Timestamps in distributed systems

A client and server have separate clocks that may drift apart. A cached file may carry the server timestamp, the client timestamp, or a sync timestamp.

An examiner records which source produced each value. Clock drift between machines needs a tolerance.

### 2.8 Comparison table

The table below compares common network file systems.

| Property | NFS v3 | NFS v4 | SMB |
|---|---|---|---|
| Session state | Stateless | Stateful | Stateful |
| Caching model | Attribute caching | Delegations | Oplocks and leases |
| Common log source | Server syslog | Server logs | Windows event logs |
| Client cache | Varies | Varies | Offline Files |

### 2.9 Analysis sequence

The diagram shows how an examiner correlates sources.

```mermaid
flowchart TD
  A["Identify shares and mounts"] --> B["Image server storage"]
  A --> C["Image client workstation"]
  B --> D["Parse server file system"]
  C --> E["Parse client cache"]
  D --> F["Read server logs"]
  E --> G["Read mount and sync metadata"]
  F --> H["Normalize timestamps"]
  G --> H["Normalize timestamps"]
  H --> I["Correlate and report with limits"]
```

The diagram keeps server and client paths separate until normalization. Merging them too early hides clock differences.

---

## 3. Forensic Analysis

### 3.1 Observation

An observation records the share name, server path, client path, source machine, exact offset or record, and raw timestamp.

### 3.2 Interpretation

Interpretation correlates copies across systems. A cached file with a different timestamp may be an older version or a copy from another clock. A server log entry may show access at a time near a client event.

Interpretation must not claim who accessed the file. Logs and caches record operations by accounts and processes.

### 3.3 Supported and unsupported conclusions

Supported conclusions include the following observations and interpretations.

- This client was configured to mount this share.
- This cached copy exists at this client location.
- The server file system contains this file.
- These timestamps differ by this amount.

Unsupported conclusions include the following.

- A named person opened the file at the recorded time.
- The cached copy was created deliberately.
- The server copy was replaced to conceal activity.

### 3.4 Artifact creation

Mounts create client configuration entries. Access may create cache entries. Server logs record sessions and operations.

Sync clients add local metadata. Each source writes on its own clock.

### 3.5 Reliability and limitations

Reliability depends on acquiring both sides. A missing server image limits what the cache can prove. A missing client image hides cached copies and local metadata.

Cache databases may be partial. Timestamps need normalization. An examiner states which sources were available.

### 3.6 Alternative explanations

A cached copy has alternatives. It may come from normal offline access. It may be a stale version. It may be a sync conflict.

A missing server file has alternatives. It may have been deleted, moved, or never synced.

### 3.7 Correlation

Correlation uses path text for other domains. Server logs belong in `08-Log-Analysis/`. Network captures belong in `07-Network-Forensics/`. Memory artifacts belong in `06-Memory-Forensics/`.

### 3.8 Common mistakes

The first mistake is imaging only one side. The second is treating a cached timestamp as the original event time. The third is ignoring clock drift. The fourth is claiming that a mount proves access by a person.

### 3.9 Worked scenario

A user worked on a document stored on a file server. The server copy was later deleted. The examiner finds a cached copy on the workstation.

The examiner records the share path, cache location, hashes, and timestamps from both systems. Server logs are reviewed.

Interpretation is limited. A cached version exists. Possible explanations include normal offline caching, a sync conflict, and a copy retained by the client.

The examiner does not say who deleted the server copy or when a person acted.

---

## 4. Practical Implementation

### 4.1 Windows commands

```powershell
# List mapped network drives on a working copy of a system
Get-SmbMapping | Select-Object LocalPath, RemotePath, Status
```

Purpose: identify mapped shares. Installation: built into PowerShell. Syntax: `Get-SmbMapping | Select-Object FIELDS`. Privileges: none for local query. Expected output: local and remote paths. Interpretation: a mapping shows configuration. Limitation: it does not prove file access.

### 4.2 Linux commands

```bash
# Show mounted network file systems
mount | grep -E 'nfs|cifs|smb'
```

Purpose: list network mounts. Installation: standard utilities. Syntax: `mount | grep PATTERN`. Privileges: none. Expected output: mount lines with server and options. Interpretation: mount options reveal caching behavior. Limitation: only reflects current state.

### 4.3 Python: inventory of cached files

This script inventories a prepared cache directory with hashes and times.

```python
#!/usr/bin/env python3
"""Inventory cached network files with size, time, and hash."""
import csv
import hashlib
from pathlib import Path

SOURCE = Path("working/client-cache")
OUTPUT = Path("reports/cache-inventory.csv")
CHUNK = 1024 * 1024

def sha256_file(path):
    digest = hashlib.sha256()
    with path.open("rb") as handle:
        for block in iter(lambda: handle.read(CHUNK), b""):
            digest.update(block)
    return digest.hexdigest()

def main():
    rows = []
    for path in sorted(SOURCE.rglob("*")):
        if path.is_file():
            stat = path.stat()
            rows.append({
                "path": str(path.relative_to(SOURCE)),
                "size": stat.st_size,
                "mtime": int(stat.st_mtime),
                "sha256": sha256_file(path),
            })
    OUTPUT.parent.mkdir(parents=True, exist_ok=True)
    with OUTPUT.open("w", newline="", encoding="utf-8") as handle:
        writer = csv.DictWriter(handle, fieldnames=list(rows[0]))
        writer.writeheader()
        writer.writerows(rows)
    print(f"Wrote {len(rows)} rows")

if __name__ == "__main__":
    main()
```

Objective: build a repeatable cache inventory. Dependencies: Python 3 standard library. Installation: none. Execution: `python3 cache_inventory.py`. Expected output: a count and a CSV file. Interpretation: times describe the cached copy. Error handling: unreadable files stop the run. Limitation: no cache database parsing. Code validation: NOT_TESTED.

### 4.4 Python: comparing client and server hashes

```python
#!/usr/bin/env python3
"""Find files whose content matches across client cache and server export."""
import hashlib
from pathlib import Path

CLIENT = Path("working/client-cache")
SERVER = Path("working/server-export")
CHUNK = 1024 * 1024

def sha256_file(path):
    digest = hashlib.sha256()
    with path.open("rb") as handle:
        for block in iter(lambda: handle.read(CHUNK), b""):
            digest.update(block)
    return digest.hexdigest()

def main():
    server = {sha256_file(p) for p in SERVER.rglob("*") if p.is_file()}
    for path in sorted(CLIENT.rglob("*")):
        if path.is_file() and sha256_file(path) in server:
            print(path.relative_to(CLIENT))

if __name__ == "__main__":
    main()
```

Objective: find cached copies that match server content. Dependencies: Python 3 standard library. Installation: none. Execution: `python3 compare_shares.py`. Expected output: matching paths. Interpretation: a hash match means identical bytes. Code validation: NOT_TESTED.

### 4.5 Validation

Validate findings by parsing both sides with dedicated tools. Record tool versions and image hashes. Normalize timestamps before comparison.

---

## 5. Advanced Analysis

### 5.1 Automation at scale

Enterprises may have many clients. A pipeline inventories caches and server exports, hashes content, and groups copies by hash. Each result carries the source machine.

### 5.2 Cloud sync evidence

Cloud sync clients create local metadata and placeholders. A deleted cloud file may remain in local version history.

An examiner records provider and client version. Provider behavior changes with updates.

### 5.3 Cross-source correlation

Correlation combines server logs, client caches, network captures, and memory artifacts. Use path text for other domains. Never duplicate their explanations here.

### 5.4 Anti-forensic indicators

Indicators include cache clearing, missing server logs, and timestamps that differ sharply between copies. These are observations. They do not identify who acted.

### 5.5 Research and validation

Protocol behavior changes. An examiner validates parsers against lab shares with known content and versions.

### 5.6 Additional limitations

Network file systems create distributed evidence. Neither side is complete. Timestamps come from multiple clocks. State these limits.

### 5.7 Reporting

A report states share paths, client paths, source machines, raw timestamps with clock notes, hashes, tools, and alternatives. It separates observation from interpretation. It never claims that an artifact proves when a person acted.

The method section records both images, their hashes, protocol versions, tool versions, and the normalization rule for time. A reader needs this context to judge a correlation.

### 5.12 Share configuration evidence

Share configuration shows which paths were exposed and to whom. It does not show that a file was accessed.

An examiner records configuration as context. Access findings come from logs, caches, and file metadata.

### 5.13 Version history in sync clients

Some sync clients retain version history. A deleted or changed file may be recoverable from local history.

An examiner checks client metadata for version records. The provider and client version belong in the notes.

### 5.14 Offline cache limitations

Offline caching is often limited by policy or disk quota. A file may never have been cached.

An examiner avoids concluding that a file was not accessed from the absence of a cache entry. That conclusion is not supported.

### 5.15 Cross-machine correlation

A file may pass through several machines. An examiner groups copies by hash and orders them by normalized time.

The ordering shows states and locations. It does not identify a person who moved the file.

### 2.10 NFS file handles

A file handle is an opaque identifier for a remote object. A client stores handles after resolving a path.

A handle may remain valid after a rename. An examiner should not treat a handle as a path. Resolving a handle requires server-side metadata.

A handle may outlive the path it named. That makes it useful but hard to interpret. The examiner records the handle value and source.

### 2.11 NFS attribute caching

A client may cache file attributes to reduce network traffic. During the cache lifetime, the client may show stale metadata.

An examiner who reads client metadata may see a size or time that differs from the server. The difference is not proof of manipulation.

### 2.12 NFS delegations

NFS version 4 supports delegations. A server may let a client act on a file without contacting the server for each operation.

A delegation can explain why server logs lack entries for activity that occurred on a client. An examiner records delegation state where available.

### 2.13 SMB sessions and trees

An SMB session authenticates a client. A tree connect grants access to a share.

Log entries may record session setup and tree connect separately from file operations. An examiner correlates them by session identifier.

### 2.14 Oplocks and leases

An oplock lets a client cache data. The server can break the oplock when another client requests access.

Oplock events in logs may mark contention. They do not identify a person.

### 2.15 Offline files structure

Windows Offline Files stores cached content under a system directory. A database records which files are cached and their state.

An examiner parses the database and the content files. The structure is version dependent. A tool must be validated for the Windows version in use.

### 2.16 Sync conflict artifacts

A sync conflict occurs when client and server copies diverge. The client may create a copy with a modified name. That copy is a local artifact.

An examiner treats conflict copies as evidence of divergence. They do not show who caused the divergence.

### 2.17 Placeholder files

A sync client may create a placeholder that contains metadata but no file content. Accessing it downloads the file.

An examiner checks whether a local file actually has content. A small placeholder is not evidence that the original file was small.

### 3.10 Reliability of cached evidence

Cached evidence is useful but bounded. A cache may be cleared by policy. A cache may hold only recent versions.

An examiner states which cache locations were examined. A negative finding is limited to those locations.

### 3.11 Worked scenario with alternatives

Consider a mapped drive where a spreadsheet was edited. The server copy was later replaced. The client cache holds an intermediate version.

The examiner records share and cache paths, hashes from both systems, and timestamps from both clocks. Logs are reviewed for session events.

Interpretation is limited. An intermediate version exists. Possible explanations include offline editing, a sync conflict, and a local copy that was never uploaded.

The examiner does not say who edited the file or when a person acted.

### 3.12 Clock relationships

Client and server clocks may differ. An examiner estimates drift from authentication logs or time synchronization records.

A tolerance is applied before ordering events. Events closer than the tolerance are treated as simultaneous within tolerance.

### 3.13 Deleted share data

A file deleted on the server may remain in a client cache. A file deleted on the client may remain on the server.

An examiner checks both. A file present in only one location is a finding with alternatives.

### 3.16 Log correlation

Server logs may record the account that opened a file. Client logs may record the local process.

An examiner correlates them by time and file name. A match supports a relationship. It does not by itself identify a person.

### 3.17 Share enumeration

An examiner enumerates all shares on the server. A share that is not mapped may still be accessed by a client.

The list of shares is configuration evidence. Access requires logs or content evidence.

### 4.7 Python: group copies by hash

```python
#!/usr/bin/env python3
"""Group cached and server files by SHA-256."""
import hashlib
from collections import defaultdict
from pathlib import Path

ROOTS = [Path("working/client-cache"), Path("working/server-export")]
CHUNK = 1024 * 1024

def sha256_file(path):
    digest = hashlib.sha256()
    with path.open("rb") as handle:
        for block in iter(lambda: handle.read(CHUNK), b""):
            digest.update(block)
    return digest.hexdigest()

def main():
    groups = defaultdict(list)
    for root in ROOTS:
        for path in sorted(root.rglob("*")):
            if path.is_file():
                groups[sha256_file(path)].append(str(path))
    for digest, paths in groups.items():
        if len(paths) > 1:
            print(digest, len(paths))

if __name__ == "__main__":
    main()
```

Objective: find identical content across sources. Dependencies: Python 3 standard library. Installation: none. Execution: `python3 group_shares.py`. Expected output: hash and count lines. Interpretation: identical bytes do not prove copying direction. Code validation: NOT_TESTED.

### 4.6 Python: comparing timestamps across sources

```python
#!/usr/bin/env python3
"""Compare client and server timestamps for matching file names."""
from pathlib import Path

CLIENT = Path("working/client-cache")
SERVER = Path("working/server-export")

def main():
    client = {p.name: p.stat().st_mtime for p in CLIENT.rglob("*") if p.is_file()}
    server = {p.name: p.stat().st_mtime for p in SERVER.rglob("*") if p.is_file()}
    for name in sorted(set(client) & set(server)):
        delta = client[name] - server[name]
        print(f"{name} delta_seconds={delta:.0f}")

if __name__ == "__main__":
    main()
```

Objective: quantify timestamp differences. Dependencies: Python 3 standard library. Installation: none. Execution: `python3 compare_times.py`. Expected output: names and deltas. Interpretation: a delta may reflect clock drift or caching. Code validation: NOT_TESTED.

### 5.8 Common errors

A frequent error is treating cached timestamps as original event times. Another is ignoring clock drift. A third is imaging only the client or only the server.

### 5.9 Reporting detail

A report states share paths, client paths, source machines, raw timestamps with clock notes, hashes, tools, and alternatives. It states that neither side alone is complete and that no artifact proves a person's action.

---

## Summary

Network file systems split state between server and client. Caches and offline files may preserve versions the server no longer holds. Image both sides, normalize timestamps, and hash copies. Correlate with logs and other domains. Never treat a mount or a cache as proof of a person's action. Server and client evidence are correlated only after time normalization.

---

## References

- [NIST SP 800-86](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [Microsoft Learn: SMB](https://learn.microsoft.com/en-us/windows-server/storage/file-server/file-server-smb-overview) — Microsoft. Accessed 2026-11-27.
- [RFC 7530: Network File System Version 4](https://www.rfc-editor.org/rfc/rfc7530) — Internet Engineering Task Force. Accessed 2026-11-27.
- [RFC 1813: NFS Version 3](https://www.rfc-editor.org/rfc/rfc1813) — Internet Engineering Task Force. Accessed 2026-11-27.
- [File System Forensic Analysis](https://www.sleuthkit.org/book/) — Brian Carrier. Addison-Wesley. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
