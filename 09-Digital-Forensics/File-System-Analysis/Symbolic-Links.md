---
title: Symbolic Links
aliases:
  - Symlinks
  - Symbolic Links Forensics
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

# Symbolic Links

> [!info]+ Key idea
>
> A symbolic link is a file system object that stores the path to another object. When software opens the link, the system resolves the stored path. A link redirects access. It does not copy content, and it does not prove who created the link or when a person used it.

Symbolic links appear in almost every investigation. Applications use them for shared libraries and configuration. Users create them to shorten paths. Attackers use them to redirect access. An examiner must distinguish ordinary use from suspicious use by looking at the target, the location, and the supporting evidence.

This note connects to [[Hard-Links]], [[Files-and-Directories]], and [[File-System-Fundamentals]]. Windows reparse points are related structures.

---

## 1. Fundamentals

### 1.1 Definition

A symbolic link, often called a symlink, is a special file that contains a path string. The path string points to another file or directory. When a program opens the symlink, the operating system follows the stored path and operates on the target.

The symlink itself is a small object. Its content is the target path string only. It does not contain the target data.

### 1.2 Purpose

Symbolic links solve naming and organization problems. A program can be reached through a short path while its real files live elsewhere. A configuration directory can point to a shared location. A user can keep a convenient name for a frequently used folder.

The design also supports versioning. A link named `current` can point to a versioned directory. Changing the link changes which version is used without renaming directories. This pattern is common in software deployment and is usually routine.

### 1.3 Historical context

Unix systems introduced symbolic links as a flexible alternative to hard links. Unlike hard links, a symbolic link can point across file systems and to a path that does not yet exist. Windows gained similar behavior through reparse points and junctions in newer versions.

The details differ by platform. The underlying idea is the same. A stored path is resolved at access time.

### 1.4 Terminology

The target is the object named by the stored path string.

An absolute target begins at the file system root.

A relative target is interpreted from the directory that contains the link.

A dangling link points to a target that does not exist in the current context.

A broken link is another common name for a dangling link.

A reparse point is a Windows structure that can behave like a symbolic link.

### 1.5 A simple example

Consider a link named `notes` in a home directory. Its target string is `/srv/shared/team-notes`. When a user opens `~/notes`, the system reads the string and opens `/srv/shared/team-notes`. The user sees the content of the target.

If the target directory is removed, the link remains. It becomes dangling. Opening it fails. The link itself still contains the path string. A tool that follows links during inventory may report an error for this object. A tool that reads link objects directly still records it.

### 1.6 Why links matter in forensics

Links affect path interpretation. An examiner who sees a file at a path may be seeing the target of a link, not a standalone file. A timeline entry may show activity at the link path while the data lives elsewhere.

Links also matter for access control and execution. A link can redirect a program to a different binary. A link inside a user directory can point to a system location. The meaning depends on the target and on who can write both objects.

### 1.7 Worked example of resolution

Consider a link at `/home/user/notes` with target `../shared/team-notes`. The target is relative. The system resolves it from `/home/user`, producing `/home/shared/team-notes`.

An examiner who reads only the stored string may misunderstand the location. The string must be resolved relative to the link's parent directory. Skipping this step changes the apparent location of the target. Tools that print resolved paths help, but the examiner should be able to perform the resolution by hand.

A second example uses an absolute target. A link with target `/etc/config.conf` always points to that absolute path, regardless of where the link is moved. Moving the link does not change its target.

---

## 2. Technical Internals

### 2.1 Storage on Unix systems

On Unix systems a symbolic link is a distinct file type. The inode records the type and the length of the target string. Short target strings may be stored inside the inode itself. That is why a symlink can report a size equal to the number of characters in the target.

The link has its own timestamps and ownership. Those values describe the link object, not the target. An examiner must record which object a timestamp belongs to.

### 2.2 Storage on NTFS

Windows implements symbolic links through reparse points. A reparse point is a file or directory with a special attribute. The attribute contains a tag and a substitute name. The tag identifies the type, such as a symbolic link or a junction.

Junctions and symbolic links differ in scope and in the targets they can reference. A junction usually points to local volumes. A symbolic link can point to remote paths.

### 2.3 Resolution algorithm

When a program opens a path, the system walks each component. If a component is a symbolic link, the system reads the target string. If the target is absolute, resolution restarts at the root. If it is relative, resolution continues from the link's parent.

The system limits how many links it follows in one resolution. This prevents infinite loops. A loop occurs when a chain of links points back to an earlier link.

### 2.4 Relative and absolute targets

Relative targets are portable. A directory tree can be moved without breaking internal links. Absolute targets are precise but fragile. Moving the tree breaks them.

A forensic implication follows. A relative target that works on one machine may point elsewhere on another. An examiner should not assume that a link resolves in an image the same way it resolved on the live system.

### 2.5 Dangling links

A dangling link points to a missing target. Causes include deletion of the target, a moved directory, an unmounted volume, or a path that was never valid.

A dangling link is not automatically suspicious. Software often leaves links behind during updates. An examiner identifies the application that created the link before assigning meaning.

A dangling link can still be useful. Its target string may name a device, a shared folder, or a user directory. That name can guide the examiner to other evidence sources. The link is a lead even when the target is missing.

### 2.6 Comparison with hard links

The table below compares the two link types.

| Property | Symbolic link | Hard link |
|---|---|---|
| What it stores | Path string | Directory entry to same inode |
| Cross-file-system target | Yes | No |
| Target may be missing | Yes | No |
| Own object with timestamps | Yes | No separate object |
| Breaks when target renamed | Yes | No |
| Visible size | Length of target string | Same as target |

The table shows why the two require different analysis methods. See [[Hard-Links]] for the other side.

### 2.7 Collection pipeline

The diagram shows how an examiner moves from a path to a verified target.

```mermaid
flowchart TD
  A["Find link object in image"] --> B["Read stored target string"]
  B --> C{"Target is absolute"}
  C -->|Yes| D["Resolve from root"]
  C -->|No| E["Resolve from link parent directory"]
  D --> F["Find target object"]
  E --> F["Find target object"]
  F --> G{"Target exists"}
  G -->|Yes| H["Record target path and hash"]
  G -->|No| I["Record dangling link and target string"]
  H --> J["State alternatives and limits"]
  I --> J["State alternatives and limits"]
```

The diagram keeps dangling links separate from resolved targets. Both are findings. Neither proves who created the link.

---

## 3. Forensic Analysis

### 3.1 Observation

An observation records the link path, the stored target string, the resolution result, and the tool used. Example: the object at this path is a symbolic link whose target string is this value and whose resolved target exists at this location.

### 3.2 Interpretation

Interpretation assigns meaning. A link in a user directory pointing to a shared folder suggests a convenience arrangement. A link in a startup location pointing to an executable suggests redirection. A dangling link suggests a removed target or a stale configuration.

Interpretation must not claim who created the link. Links are created by software and users. The link alone does not identify the actor.

### 3.3 Supported and unsupported conclusions

Supported conclusions include the following.

- This object is a symbolic link with this target string.
- The target resolves to this path in the image.
- The target exists or does not exist.
- The link has these timestamps.

Unsupported conclusions include the following.

- A named person created the link.
- The link was created to conceal activity.
- The link was used at a specific time by a person.

### 3.4 Artifact creation

Links are created by commands, installers, and applications. Package managers create many links during installation. Desktop environments create links for launchers. Users create links for convenience.

A link may survive the removal of its target. It may be recreated by an application during startup. The examiner identifies the creator where possible.

### 3.5 Reliability and limitations

Reliability depends on correct resolution. A tool that prints the stored string without resolving may mislead. A tool that resolves using the analysis machine's file system may follow a different path than the original system.

Image-level parsing is safer. The examiner resolves paths within the image rather than on the host. Dangling links must be reported as dangling, not silently skipped. A tool that drops dangling links creates a gap that is easy to miss in review.

### 3.6 Alternative explanations

A link pointing to a sensitive path has alternatives. It may be part of a normal installation. It may be a convenience shortcut. It may be created by a script. It may be placed deliberately to redirect access.

A dangling link has alternatives. The target may have been deleted by routine cleanup. The target may be on a volume not included in the image. The link may never have been valid.

### 3.7 Correlation

Link findings combine with other evidence. A link time can be compared with the super timeline. A link target can be compared with process artifacts in `06-Memory-Forensics/`. A link to a network location can be compared with network evidence in `07-Network-Forensics/`. Use path text for other domains.

### 3.8 Common mistakes

The first mistake is treating the stored string as the resolved path. The second is ignoring relative targets. The third is skipping dangling links. The fourth is confusing link timestamps with target timestamps. The fifth is claiming that a link shows intent by a person.

### 3.9 Worked scenario

An examiner finds a link in a user startup directory. The stored target is an executable in a temporary folder. The target file exists in the image and is identified as a script.

The examiner records the link path, the target string, the resolved path, and hashes both objects. The link timestamps are recorded separately from the target timestamps.

The interpretation is limited. The link would redirect execution to the target when the startup directory is processed. Possible explanations include a legitimate application launcher, a leftover from an installation, and a deliberately placed redirect.

The examiner does not conclude that a person created the link for malicious purposes. Correlation with logs, process artifacts, and timeline events is required.

### 3.10 Reliability of timestamps

A symbolic link has its own timestamps. They describe the link object. They do not describe the target or the use of the link. An access time on a link may record when resolution happened, but many systems do not update it reliably.

The examiner records link timestamps in a separate field. Mixing them with target timestamps creates a timeline that appears precise but is wrong.

---

## 4. Practical Implementation

### 4.1 Linux listing

```bash
# List symbolic links with their targets in a directory tree
find working/recovered -type l -printf '%p -> %l\n'
```

Purpose: show link paths and stored target strings. Installation: GNU find. Syntax: `find PATH -type l -printf FORMAT`. `%p` is the path, `%l` is the target string. Privileges: none for a working copy. Expected output: one line per link. Interpretation: targets may be relative. Limitation: this does not resolve targets against the image.

### 4.2 PowerShell listing

```powershell
# List symbolic links and their targets on Windows
Get-Item -Path 'C:\Lab\*' -Force | Where-Object { $_.LinkType } | Select-Object FullName, LinkType, Target
```

Purpose: enumerate links and reparse points. Installation: built into PowerShell. Syntax: `Get-Item -Path PATH -Force | Where-Object { $_.LinkType }`. Privileges: elevation may be required. Expected output: path, link type, and target. Interpretation: link types include symbolic links and junctions. Limitation: requires NTFS and appropriate privileges.

### 4.3 Python: link inventory

This script lists links and reads their targets from a working directory.

```python
#!/usr/bin/env python3
"""Inventory symbolic links and their stored target strings."""
from pathlib import Path

SOURCE = Path("working/recovered")

def main():
    for path in sorted(SOURCE.rglob("*")):
        if path.is_symlink():
            target = path.readlink()
            print(f"{path.relative_to(SOURCE)}\t{target}")

if __name__ == "__main__":
    main()
```

Objective: collect link paths and target strings. Dependencies: Python 3 standard library. Installation: none. Execution: `python3 link_inventory.py`. Expected output: path and target pairs. Interpretation: `readlink` returns the stored string, not the resolved path. Error handling: dangling links still return a string. Limitation: no resolution against the image. Code validation: NOT_TESTED.

### 4.4 Python: resolving targets safely

This script resolves targets relative to the link's parent without following links on the host.

```python
#!/usr/bin/env python3
"""Resolve link targets textually within a working directory."""
from pathlib import Path

SOURCE = Path("working/recovered")

def resolve(link):
    target = Path(link.readlink())
    if target.is_absolute():
        return target
    return (link.parent / target).resolve(strict=False)

def main():
    for path in sorted(SOURCE.rglob("*")):
        if path.is_symlink():
            print(f"{path.relative_to(SOURCE)} -> {resolve(path)}")

if __name__ == "__main__":
    main()
```

Objective: show resolved target paths. Dependencies: Python 3 standard library. Installation: none. Structure: absolute targets are returned unchanged. Relative targets are joined to the parent. Execution: `python3 resolve_links.py`. Expected output: arrow-separated paths. Interpretation: resolution is textual and does not prove the target exists in the image. Error handling: missing targets are allowed. Limitation: `resolve` uses host semantics. Code validation: NOT_TESTED.

### 4.5 Python: detecting dangling links

```python
#!/usr/bin/env python3
"""Report symbolic links whose targets are missing."""
from pathlib import Path

SOURCE = Path("working/recovered")

def main():
    for path in sorted(SOURCE.rglob("*")):
        if path.is_symlink() and not path.exists():
            print(path.relative_to(SOURCE), path.readlink())

if __name__ == "__main__":
    main()
```

Objective: find dangling links. Dependencies: Python 3 standard library. Installation: none. Execution: `python3 dangling_links.py`. Expected output: path and target pairs. Interpretation: a dangling link may reflect deletion, a missing volume, or an invalid original target. Code validation: NOT_TESTED.

### 4.6 Validation

Validate link findings by reading the raw file system structure. Confirm that the stored string matches what the tool reports. Confirm that resolution uses the image context. Record the tool and version.

---

## 5. Advanced Analysis

### 5.1 Automation at scale

A pipeline inventories every link in an image, resolves targets, and flags links that point outside expected directories. Flagged links go to review. The pipeline records the target string and the resolution result separately.

### 5.2 Cross-source correlation

A link creation time can be compared with a super timeline. A link target can be compared with process and module artifacts. A link to a removable volume can be compared with mount records.

### 5.3 Anti-forensic indicators

Indicators include links in startup locations pointing to temporary paths, chains of links that obscure the final target, links whose targets were deleted, and links created at unusual times. These are observations. They do not identify who created them.

### 5.4 Encrypted and cloud evidence

Encrypted volumes may hide link targets until mounted. Cloud sync clients may not preserve links or may convert them. An examiner records which links survived acquisition.

### 5.5 Research and validation

Platform behavior changes. Windows link types differ across versions. A tool that works on one version may miss another. Validation against lab samples is required.

An examiner builds a small test set with absolute links, relative links, dangling links, and junctions. The tool is run against the set. The output is compared with the known structures. Only after that comparison is the tool used on case evidence. The test results belong in the case record.

### 5.6 Additional limitations

A link is a pointer, not a log. It shows where access would go. It does not show that access occurred. It does not show who created it. These limits are central to interpretation.

### 5.7 Reporting

A report states the link path, stored target, resolved target, timestamps, tool and version, and alternatives. It separates the link object from the target object. It never claims that a link proves a person's intent.

The method section names the acquisition tool, the file system, and the tool used to resolve paths. It states whether resolution happened inside the image. A reader cannot judge a link finding without that information.

### 5.9 Comparison with shortcuts

A desktop shortcut is not a symbolic link. A shortcut is a file with its own format that an application interprets. A symbolic link is a file system object that the operating system resolves before the application sees the path.

The distinction matters in forensics. A shortcut contains fields such as an icon location and a working directory. A symbolic link contains only a path string. A tool that treats a shortcut as a link will miss the extra fields.

### 5.10 Limits of the stored string

The stored string is a claim about where access should go. It is not proof that the target existed when the link was created. It is not proof that the target was ever opened. A target may be replaced while the link stays unchanged.

An examiner therefore reports three things separately. The string is an observation. The resolution is an interpretation that depends on context. The use of the link is a separate question that requires other evidence.

### 2.8 Windows reparse point structure

A Windows reparse point stores data in an attribute of the file record. The attribute begins with a tag value that identifies the type. A substitute name field holds the path that the system uses instead of the original path. A print name field may hold a display form.

Common tags include those for symbolic links, junctions, mount points, and other redirections. An examiner reads the tag before interpreting the path. Two links with different tags may behave differently even if their strings look similar.

Reparse data can be resident or non-resident. Small data fits inside the master file table record. Larger data uses separate clusters. A tool that only reads resident attributes may miss a large reparse point.

### 2.9 Link loops and depth limits

A chain of symbolic links can form a loop. For example, link A points to B and link B points to A. A program that follows the chain without a limit would never finish. Operating systems therefore cap the number of links followed during one resolution.

An examiner may encounter a loop in an image. The finding is a structural observation. A loop may come from an application bug, a stale configuration, or a deliberate arrangement. It does not by itself show who created the links.

Deep chains also matter. A target that is several links away may be hard to spot in a directory listing. An examiner resolves the full chain and records each step. A chain may cross several directories and volumes. Each hop is a separate observation in the report.

### 2.10 Links and mount points

A directory symbolic link differs from a mount point. A mount point attaches a volume at a directory. A symbolic link redirects a path to another path. Both can make a directory appear to contain content stored elsewhere.

The distinction matters for acquisition. A volume mounted at a point may need to be imaged separately. A symbolic link to another volume does not include that volume's data. An examiner records mount points and links separately in the evidence inventory.

### 3.11 Worked scenario with alternatives

Consider a link in a user profile whose target is a directory on a removable drive. The drive is not present in the image. The link is dangling in the acquired evidence.

The examiner records the stored string and the resolved path. The link timestamps are recorded. The target directory is reported as not present in the evidence set.

The interpretation is limited. The link would have pointed to the removable drive when that drive was attached. Possible explanations include a deliberate arrangement by the user, an application configuration, and a leftover from a removed device.

The examiner does not conclude that a person used the drive at a specific time. Correlation with mount records, logs, and timeline events is required. If the drive was never imaged, the report states that limitation.

### 4.7 Python: hashing link targets

A hash ties a resolved target to exact bytes for the report.

```python
#!/usr/bin/env python3
"""Hash the resolved targets of symbolic links."""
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
    for path in sorted(SOURCE.rglob("*")):
        if path.is_symlink() and path.is_file():
            print(sha256_file(path), path.readlink(), path.name)

if __name__ == "__main__":
    main()
```

Objective: pair each link's stored target with a content hash. Dependencies: Python 3 standard library. Installation: none. Execution: `python3 hash_link_targets.py`. Expected output: hash, target string, and link name. Interpretation: a dangling link is skipped because it has no file content. Code validation: NOT_TESTED.

### 4.8 Validation of link findings

An examiner validates link findings with three checks. First, confirm the stored string by reading the raw structure. Second, resolve the target within the image rather than on the host. Third, record whether the target exists and hash it if it does.

A mismatch between two tools is recorded and explained. Tool versions belong in the case notes.

### 5.8 Additional investigative considerations

Links often appear in chains of evidence. A link may explain why a process accessed a path that does not appear in a directory listing. A link may explain why a file appears in two locations. A link may connect a user directory to a shared storage area. A link may also hide the true location of a file from a quick directory review. In both cases the examiner records both the link path and the resolved path.

The examiner treats the link as a structural fact. Facts about use come from other sources. A report that combines the two must keep them separate.

---

## Summary

A symbolic link stores a path string that the system resolves at access time. Links may be absolute or relative, valid or dangling. They have their own timestamps and ownership. Resolution must happen in the image context. Links provide leads, not proof of who acted. Record the link, the target, and alternatives.

---

## References

- [Linux man page: symlink](https://man7.org/linux/man-pages/man7/symlink.7.html) — Linux man-pages project. Accessed 2026-11-27.
- [Python pathlib documentation](https://docs.python.org/3/library/pathlib.html) — Python Software Foundation. Accessed 2026-11-27.
- [Microsoft Learn: Symbolic Links](https://learn.microsoft.com/en-us/windows/win32/fileio/creating-symbolic-links) — Microsoft. Accessed 2026-11-27.
- [File System Forensic Analysis](https://www.sleuthkit.org/book/) — Brian Carrier. Addison-Wesley. Accessed 2026-11-27.
- [The Sleuth Kit Documentation](https://www.sleuthkit.org/sleuthkit/documentation.php) — Brian Carrier and contributors. Accessed 2026-11-27.
- [NIST SP 800-86](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
