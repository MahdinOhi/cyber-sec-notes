---
title: Hard Links
aliases:
  - Hardlinks
  - Hard Link Forensics
tags:
  - digital-forensics
  - file-system-analysis
  - links
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: File System Analysis
difficulty: intermediate
---

# Hard Links

> [!info]+ Key idea
>
> A hard link is an additional directory name for the same underlying file object. Two hard links share one inode and one set of content. A hard link is not a copy and not a pointer. Its existence does not show who created it or when a person used it.

Hard links are a core file system feature that is often overlooked. They affect file counts, deletion, timestamps, and the meaning of a path. An examiner who treats each path as a separate file can misread an entire directory tree.

This note connects to [[Symbolic-Links]], [[Inodes]], [[Directory-Entries]], and [[Files-and-Directories]].

---

## 1. Fundamentals

### 1.1 Definition

A hard link is a directory entry that refers to an existing file object. On Unix systems the object is an inode. On NTFS the object is a file record. Creating a hard link adds another name for that object. The content is not duplicated.

The link count records how many names refer to the object. Deleting one name reduces the count. The content remains until the count reaches zero.

### 1.2 Purpose

Hard links support several practical needs. A system can keep two names for the same file without using extra space. Package managers use hard links to share common files between versions. Backup tools use them to represent unchanged files.

Hard links also provide a simple form of redundancy. If one name is deleted, the file remains accessible through the other name.

### 1.3 Historical context

Unix systems used hard links from the beginning. The original file system design separated names from inodes, which made multiple names natural. Windows gained hard links later through NTFS. Both implementations share the core idea even though their metadata structures differ.

### 1.4 Terminology

An inode is the metadata object that describes a file on Unix systems.

A link count is the number of directory entries that refer to an object.

An original name is a term people use for the first name. In technical terms no name is original. All names are equal.

A directory entry is the structure that maps a name to an object identifier.

### 1.5 A simple example

Consider a file named `draft.txt` with a link count of one. A user creates a hard link named `backup.txt`. Both names now refer to the same inode. The link count becomes two.

Editing `draft.txt` changes the content seen through `backup.txt`. Deleting `draft.txt` leaves `backup.txt` working. The data is freed only when the last name is removed.

### 1.6 Why hard links matter in forensics

Hard links change what a path means. Two paths may be the same object. A hash of both paths returns the same value. A timeline may show the same timestamps for both.

Hard links also affect deletion analysis. A deleted name does not necessarily mean the content is gone. Another link may still exist. An examiner who misses the second link may wrongly conclude that data was removed.

### 1.7 Worked example of link count

Consider an inode with a link count of three and names in three directories. An examiner deletes one name in an image. The link count becomes two. The inode still exists and its content is intact.

An examiner who only lists the deleted name may report that the file was deleted. A more accurate statement is that one name was removed while two names remain. That distinction matters in reporting.

---

## 2. Technical Internals

### 2.1 Unix implementation

A directory entry stores a name and an inode number. Several entries can hold the same inode number. The inode holds the link count, timestamps, size, ownership, permissions, and block pointers.

The inode does not store the file name. Names live only in directory entries. That is why all names are equal. There is no authoritative original name.

This has a practical consequence. A report should list all names rather than choosing one as primary. Calling one name the original implies a history that the file system does not record. The examiner uses neutral wording and lets the evidence show the relationship.

### 2.2 NTFS implementation

NTFS file records hold a hard link count in the standard information attribute. Directory entries use index records that reference the file record number. Multiple index entries can point to the same record.

The master file table record may contain multiple file name attributes. Each attribute can represent a name in a different directory. This is how NTFS represents hard links internally.

### 2.3 Constraints

Hard links cannot cross file system boundaries because an inode number is meaningful only within one file system. On many systems a normal user cannot create a hard link to a directory. This prevents cycles in the directory tree.

A hard link cannot point to a missing target. The target object must exist when the link is created. This differs from symbolic links, which can dangle.

The constraint is useful in analysis. A hard link always has a real object behind it. If the object is missing from the image, the link itself cannot be the cause. The object was removed or the image is incomplete.

### 2.4 Deletion semantics

Removing a name decrements the link count. The inode and data stay until the count reaches zero. On NTFS the file record stays until all names are removed and the record is marked free.

This behavior affects recovery. A deleted name may still be recoverable through another link. A record with a zero count may hold intact metadata until it is reused.

### 2.5 Timestamps and hard links

All hard links share one set of metadata. Changing content through one name updates the modification time seen through every name. There is no separate timestamp for each link.

This is a key difference from symbolic links, which have their own timestamps. See [[Symbolic-Links]].

### 2.6 Comparison with symbolic links

The table below compares the two types.

| Property | Hard link | Symbolic link |
|---|---|---|
| shares inode or record | Yes | No |
| Cross-file-system target | No | Yes |
| Target may be missing | No | Yes |
| Separate timestamps | No | Yes |
| Effect of deleting one name | Count decreases | Target unaffected |
| Stored content | None beyond name | Path string |

### 2.7 Detection pipeline

The diagram shows how an examiner discovers hard links in an image.

```mermaid
flowchart TD
  A["Parse directory entries"] --> B["Group entries by object identifier"]
  B --> C{"More than one name"}
  C -->|No| D["Single-name object"]
  C -->|Yes| E["List all names for object"]
  E --> F["Compare link count with name count"]
  F --> G{"Counts agree"}
  G -->|Yes| H["Record hard link set"]
  G -->|No| I["Investigate deleted or missing names"]
  H --> J["Hash object and state limits"]
  I --> J["Hash object and state limits"]
```

The diagram shows a useful check. The recorded link count should match the number of live names. A mismatch suggests deleted names or metadata damage.

---

## 3. Forensic Analysis

### 3.1 Observation

An observation records the object identifier, every name, the link count, and the hash of the content. Example: inode number this value has three directory entries with these names and a link count of three.

### 3.2 Interpretation

Interpretation assigns meaning. Multiple names for one object show that the same content is reachable through several paths. A link count higher than the number of names suggests a deleted name.

Interpretation must not claim who created the links. Link creation is an operation performed by software on behalf of a user or process. The link alone does not identify the actor.

### 3.3 Supported and unsupported conclusions

Supported conclusions include the following.

- These names refer to the same object.
- The link count has this value.
- The content has this hash.
- One name is absent from the live directory tree.

Unsupported conclusions include the following.

- A named person created the link.
- The link was created to hide content.
- The file was used through a specific name at a specific time.

### 3.4 Artifact creation

Hard links are created by commands and applications. Software installation is the most common source. Backup systems and deduplication tools also create them.

A link can be created and removed quickly. The directory entry may survive after removal. A forensic examiner finds evidence of the link in the directory structure. A removed entry may still hold the old name and object number until the space is reused. That residual entry is a useful source when the link count suggests a missing name. It is a fragile source because directory space is reused often.

### 3.5 Reliability and limitations

Reliability depends on correct grouping by object identifier. A tool that lists paths without resolving object identifiers will treat hard links as separate files. That produces duplicate results in reports.

Another limitation is name recovery. Deleted directory entries may no longer be present. The link count can reveal that they existed but not their names.

### 3.6 Alternative explanations

Multiple names have several explanations. A package manager may have created them. A backup tool may have created them. A user may have created one for convenience. A tool may have created them during a migration.

A link count mismatch also has alternatives. A name may have been deleted. Metadata may be inconsistent. An acquisition tool may have missed a directory.

### 3.7 Correlation

Hard link findings combine with other evidence. A link count mismatch can be compared with journal events in [[Timeline-Reconstruction]]. A shared object can be compared with process artifacts in `06-Memory-Forensics/`. Use path text for other domains.

### 3.8 Common mistakes

The first mistake is treating two hard links as two copies. The second is ignoring the link count. The third is assuming the first name found is the original. The fourth is confusing hard links with symbolic links. The fifth is claiming that link creation shows intent by a person.

### 3.9 Worked scenario

An examiner finds two paths with identical content hashes. The first path is in a user directory. The second is in a temporary folder. A tool that groups by inode reports that both names refer to the same object.

The examiner records the object identifier, both names, the link count, and the hash. Timestamps are shared and are recorded once.

The interpretation is limited. The same object is reachable through both paths. Possible explanations include a package installation, a temporary working copy created as a hard link, and a deliberate arrangement.

The examiner does not conclude that a person used the temporary path. Other evidence is needed.

---

## 4. Practical Implementation

### 4.1 Linux commands

```bash
# Show the link count and inode number for a file
stat --printf='inode=%i links=%h size=%s\n' file.bin
```

Purpose: read link count and object identifier. Installation: coreutils. Syntax: `stat --printf=FORMAT FILE`. `%i` is the inode number, `%h` is the link count. Privileges: none. Expected output: one formatted line. Interpretation: a count above one means multiple names exist. Limitation: the command does not list the other names.

```bash
# Find all hard links to a given inode within a directory tree
find working/recovered -inum 12345 -printf '%p\n'
```

Purpose: list every name that shares an inode. Installation: GNU find. Syntax: `find PATH -inum NUMBER -printf FORMAT`. Privileges: none for a working copy. Expected output: one line per name. Interpretation: replace the number with the value from `stat`. Limitation: the search is limited to the given tree.

### 4.2 PowerShell

```powershell
# Show link type and target information for a file
Get-Item -Path 'C:\Lab\file.bin' | Select-Object FullName, LinkType, Target
```

Purpose: inspect Windows file link information. Installation: built into PowerShell. Syntax: `Get-Item -Path PATH | Select-Object FIELDS`. Privileges: none. Expected output: a table with link fields. Interpretation: hard links may show no link type because they are ordinary names for the same record. Limitation: dedicated forensic tools are better for enumerating all names.

### 4.3 Python: grouping by inode

This script groups files by device and inode and reports objects with multiple names.

```python
#!/usr/bin/env python3
"""Group files by device and inode to find hard links."""
from collections import defaultdict
from pathlib import Path

SOURCE = Path("working/recovered")

def main():
    groups = defaultdict(list)
    for path in sorted(SOURCE.rglob("*")):
        if path.is_file():
            stat = path.stat()
            groups[(stat.st_dev, stat.st_ino)].append(str(path.relative_to(SOURCE)))
    for key, names in groups.items():
        if len(names) > 1:
            print(key, len(names))
            for name in names:
                print("  ", name)

if __name__ == "__main__":
    main()
```

Objective: find all names that share one object. Dependencies: Python 3 standard library. Installation: none. Execution: `python3 hardlink_groups.py`. Expected output: object identifiers with name lists. Interpretation: each group is one file with several names. Error handling: unreadable files stop the run. Limitation: device and inode are meaningful only within one file system. Code validation: NOT_TESTED.

### 4.4 Python: hashing grouped files

A hash confirms that grouped names share content.

```python
#!/usr/bin/env python3
"""Hash one representative of each hard-link group."""
import hashlib
from pathlib import Path

SOURCE = Path("working/recovered")
CHUNK = 1024 * 1024

def sha256_file(path):
    digest = hashlib.sha256()
    with path.open("rb") as handle:
        for block in iter(lambda: handle.read(CHUNK), b""):
            digest.update(block)
    return digest.hexdigest()

def main():
    seen = set()
    for path in sorted(SOURCE.rglob("*")):
        if not path.is_file():
            continue
        stat = path.stat()
        key = (stat.st_dev, stat.st_ino)
        if key in seen:
            continue
        seen.add(key)
        print(sha256_file(path), stat.st_nlink, path.name)

if __name__ == "__main__":
    main()
```

Objective: pair each unique object with its hash and link count. Dependencies: Python 3 standard library. Installation: none. Execution: `python3 hash_hardlinks.py`. Expected output: hash, count, and name lines. Interpretation: the link count may exceed the number of live names. Code validation: NOT_TESTED.

### 4.5 Python: comparing count and names

A mismatch between link count and visible names suggests deleted names.

```python
#!/usr/bin/env python3
"""Compare recorded link counts with visible names."""
from collections import defaultdict
from pathlib import Path

SOURCE = Path("working/recovered")

def main():
    names = defaultdict(list)
    counts = {}
    for path in sorted(SOURCE.rglob("*")):
        if path.is_file():
            stat = path.stat()
            key = (stat.st_dev, stat.st_ino)
            names[key].append(path.name)
            counts[key] = stat.st_nlink
    for key, visible in names.items():
        if counts[key] > len(visible):
            print(key, "recorded", counts[key], "visible", len(visible))

if __name__ == "__main__":
    main()
```

Objective: detect possible deleted names. Dependencies: Python 3 standard library. Installation: none. Execution: `python3 link_count_check.py`. Expected output: objects with a surplus count. Interpretation: the surplus may represent deleted names or a copy that did not preserve counts. Code validation: NOT_TESTED.

---

## 5. Advanced Analysis

### 5.1 Automation at scale

A pipeline groups every object by identifier, records all names, hashes content, and compares link counts with name counts. Objects with a surplus are flagged for journal review. The pipeline records the tool version with each result.

### 5.2 Cross-source correlation

A link count change can be compared with journal events. A shared object in a user directory and a system directory can be compared with process artifacts. A hard link created during installation can be compared with software logs.

### 5.3 Anti-forensic indicators

Indicators include a high link count with few visible names, names in unexpected directories, and objects shared between user and system locations. These are observations. They do not identify who created them.

### 5.4 Encrypted and cloud evidence

Encrypted volumes hide objects until mounted. Cloud sync clients may not preserve hard links. A synced folder may contain separate copies instead. An examiner records which behavior occurred.

### 5.5 Research and validation

File systems change how they represent multiple names. NTFS file name attributes and ext directory entries require different parsers. A tool must be validated against lab samples for each file system.

### 5.6 Additional limitations

A hard link is a name, not an event. It shows that an object has several paths. It does not show when a person used any path. It does not show which name was created first. These limits shape interpretation.

### 5.7 Reporting

A report states the object identifier, all names, the link count, the hash, and the tool and version. It separates observation from interpretation. It never claims that a hard link proves a person's intent.

### 2.8 Multiple file name attributes on NTFS

NTFS represents a hard link through additional file name attributes inside one master file table record. Each file name attribute holds a name, a parent directory reference, and a set of timestamps. The standard information attribute holds another set of timestamps for the record as a whole.

This structure creates an important nuance. The timestamps in different file name attributes can differ. They may reflect the time each name was created. The standard information timestamps reflect changes to the object. An examiner records both and does not assume they match.

A record can hold file name attributes for names in several directories. When one name is deleted, the corresponding attribute is removed. The record remains as long as another name exists. This is why NTFS analysis should enumerate all file name attributes rather than reading only the first.

### 2.9 Link counts after deletion

The link count in a master file table record or inode is updated when names are added or removed. A record with a count of one has a single live name. A record with a count of zero may be pending deletion. A record whose count is higher than the number of visible names suggests that names were removed.

The count is metadata and can be inconsistent. File system damage, interrupted operations, or tools that edit metadata directly can produce mismatches. An examiner treats a mismatch as a lead. The journal or change log may explain it.

### 2.10 Hard links and file recovery

Hard links affect recovery in a useful way. If a name is deleted but another name remains, the object is still live. Content is not in unallocated space. It can be read directly through the surviving name.

This changes the recovery strategy. An examiner checks link counts before carving. A carved copy of the same content is weaker evidence than a live object reached through a surviving name. The live object preserves metadata that carving loses.

### 3.10 Reliability of link analysis

Link analysis depends on grouping by object identifier. A tool that lists paths only will report duplicates as separate objects. A tool that groups correctly reveals the relationship.

The second dependency is complete directory parsing. A directory that was damaged or not included in the image may hold one of the names. The examiner states which volumes and directories were available.

The third dependency is metadata consistency. A link count that disagrees with the name list is a finding, not an error to ignore. It may point to deleted names or to metadata manipulation.

### 3.11 Worked scenario with alternatives

Consider an object with a link count of four but only two visible names. Both names are in user directories. One is a document with a recent modification time. The other is in a folder used by a synchronization client.

The examiner records the object identifier, the two names, the count of four, and the content hash. A search of directory entries finds no other live names. A journal review may reveal two deleted names.

The interpretation is limited. The object had more names at some point. Two names are no longer visible. Possible explanations include normal cleanup by the synchronization client, a user who removed names, and an application that recreated the object.

The examiner does not conclude that a person tried to hide the file. Correlation with the journal and with application behavior is required.

### 3.12 Ownership and permissions

All hard links share ownership and permissions because those fields belong to the object. Changing permissions through one name changes them for every name. An examiner should not expect different access rules for different paths.

This matters in access control incidents. A path may appear to be in a protected directory while sharing an object with a writable location. The effective protection is the object's permission set, not the directory name. The examiner records both the object permissions and the path locations.

### 4.6 Python: grouping by file name attributes on an exported listing

When only a text listing is available, an examiner can group by object identifier strings. This script reads a prepared listing and finds repeated identifiers.

```python
#!/usr/bin/env python3
"""Find repeated object identifiers in a prepared listing."""
from collections import defaultdict
from pathlib import Path

LISTING = Path("reports/fls-output.txt")

def main():
    groups = defaultdict(list)
    for line in LISTING.read_text(encoding="utf-8", errors="replace").splitlines():
        parts = line.split()
        if len(parts) < 3:
            continue
        identifier, name = parts[1], parts[-1]
        groups[identifier].append(name)
    for identifier, names in groups.items():
        if len(names) > 1:
            print(identifier, len(names), names)

if __name__ == "__main__":
    main()
```

Objective: find object identifiers that appear more than once. Dependencies: Python 3 standard library. Installation: none. Execution: `python3 group_listing.py`. Expected output: identifier, count, and name lists. Interpretation: a repeated identifier may represent a hard link or a parser artifact. Verify against raw records. Error handling: short lines are skipped. Limitation: the format depends on the tool that produced the listing. Code validation: NOT_TESTED.

### 4.7 Python: reporting link count surplus

This script compares a recorded count with the number of names found for each object.

```python
#!/usr/bin/env python3
"""Report objects whose recorded count exceeds visible names."""
from collections import defaultdict
from pathlib import Path

SOURCE = Path("working/recovered")

def main():
    names = defaultdict(int)
    recorded = {}
    for path in sorted(SOURCE.rglob("*")):
        if path.is_file():
            stat = path.stat()
            key = stat.st_ino
            names[key] += 1
            recorded[key] = stat.st_nlink
    for key, visible in sorted(names.items()):
        if recorded[key] > visible:
            print(f"inode={key} recorded={recorded[key]} visible={visible}")

if __name__ == "__main__":
    main()
```

Objective: locate objects with possible deleted names. Dependencies: Python 3 on a Unix-like system. Installation: none. Execution: `python3 count_surplus.py`. Expected output: inode and count lines. Interpretation: a surplus suggests deleted names or metadata inconsistency. Code validation: NOT_TESTED.

### 4.8 Validation of link findings

An examiner validates link findings with three checks. First, group by object identifier with a second tool. Second, confirm the link count from the raw metadata structure. Third, hash one representative and compare it with the other names.

A mismatch is recorded, not hidden. The report states which tool produced each result.

### 5.8 Additional investigative value

Hard links can connect evidence across directories. A file found in a user folder may be linked to a file in a system folder. That connection can explain how the same content appears in two places with identical metadata.

Hard links can also explain timeline patterns. Two paths with the same modification time may not represent two writes. They may be two names for one write. A timeline that lists both as separate events overstates activity.

### 5.9 Limits of interpretation

A hard link is a structural relationship. It shows that names share an object. It does not show why the relationship exists. It does not show which name was used. It does not show who created either name.

The examiner reports the structure and then looks for other evidence to answer questions about use. This discipline keeps structural facts separate from claims about people.

---

## Summary

A hard link is an additional name for the same file object. All names share content, timestamps, and metadata. The link count records how many names exist. Deleting one name leaves the object intact. Group by object identifier, hash the object, and state alternatives. A link does not prove who acted.

---

## References

- [Linux man page: link](https://man7.org/linux/man-pages/man2/link.2.html) — Linux man-pages project. Accessed 2026-11-27.
- [Python os.stat documentation](https://docs.python.org/3/library/os.html#os.stat) — Python Software Foundation. Accessed 2026-11-27.
- [Microsoft Learn: Hard Links](https://learn.microsoft.com/en-us/windows/win32/fileio/hard-links-and-junctions) — Microsoft. Accessed 2026-11-27.
- [File System Forensic Analysis](https://www.sleuthkit.org/book/) — Brian Carrier. Addison-Wesley. Accessed 2026-11-27.
- [The Sleuth Kit Documentation](https://www.sleuthkit.org/sleuthkit/documentation.php) — Brian Carrier and contributors. Accessed 2026-11-27.
- [ext4 Documentation](https://www.kernel.org/doc/html/latest/filesystems/ext4/) — The Linux Kernel Organization. Accessed 2026-11-27.
- [NIST SP 800-86](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
