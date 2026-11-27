---
title: NTFS Data Runs and Reparse Points
aliases:
  - NTFS Run Lists
  - NTFS Reparse Points and Links
  - Resident and Non-Resident Attributes
tags:
  - digital-forensics
  - file-system-analysis
  - ntfs
type: architecture
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: NTFS Internals
difficulty: advanced
---

# NTFS Data Runs and Reparse Points

> [!info]+ Key idea
>
> NTFS stores small attribute values inside the MFT record and larger values as run lists that map logical clusters to physical clusters. Reparse points and links redirect name resolution. An examiner who can decode runs and recognise redirection can recover fragmented content and avoid being misled by a path.

> [!warning]+ Evidence integrity rule
>
> Parse a verified working copy. Never write to the evidence image. Record the cluster size, tool version, and every derived file hash. See [[NTFS-File-Record-Attributes]] and [[NTFS-Master-File-Table]] for the surrounding record structure.

---

## 1. Fundamentals: where file content lives

### 1.1 Resident and non-resident values

Inside an MFT record, every attribute begins with a common header. One field in that header says whether the attribute value is resident or non-resident. A resident value is stored directly inside the record. A non-resident value is stored in clusters elsewhere on the volume, and the record holds a run list that maps those clusters.

Small values are normally resident. Timestamps, file names, and flags are always resident. File content may be resident when the file is small enough to fit in the space left in the record. A typical MFT record is 1024 bytes, so only a few hundred bytes remain after the headers. When content grows beyond that space, NTFS moves it to clusters and converts the attribute to non-resident.

This distinction is important for recovery. A resident file can be recovered entirely from an MFT record even if the data area is wiped. A non-resident file may have intact metadata but lost content. An examiner should always check whether `$DATA` is resident before concluding that data is gone.

### 1.2 Clusters and logical cluster numbers

NTFS allocates space in clusters. A cluster is a group of consecutive sectors and is the unit of allocation. The cluster size is recorded in the volume boot record. Common sizes are 4096 bytes, but the examiner must read the value from the image.

A logical cluster number, or LCN, is a cluster address on the volume. A virtual cluster number, or VCN, is an offset within a file measured in clusters. If a file is stored in three separate fragments, its VCNs run from 0 to N, while its LCNs jump to different parts of the disk. The run list is the translation table between them.

### 1.3 Names, links, and redirection

A directory entry maps a name to an MFT record number. Normally there is one name per file. Two mechanisms break that simple model.

A hard link gives a file more than one directory entry. Both names point to the same MFT record. The data has one set of clusters and one set of timestamps. Deleting one name removes only that directory entry; the content remains until the last link is removed.

A reparse point is an object with a special attribute that redirects access. When a program opens a reparse point, the operating system reads the attribute and follows the redirection. Junctions, symbolic links, and volume mount points are reparse points. They can send a path to another directory or another volume.

### 1.4 A simple example

A text file of 60 bytes has a resident `$DATA` attribute. Its content sits in the MFT record. An image file of 5 MB has a non-resident `$DATA` attribute with a run list of three runs. The examiner decodes the runs and reads three separate parts of the volume. A junction named `C:\Users\alice\Documents\Archive` redirects to `D:\Archive`. A program that lists `C:\Users\alice\Documents` sees the junction as a directory, but the content lives on D.

---

## 2. Technical internals

### 2.1 Non-resident attribute header

A non-resident attribute header carries the information needed to interpret the runs. It records the starting and ending VCN of the attribute, the offset of the run list inside the header, and several size fields. The allocated size is the space reserved on disk. The file size is the logical length visible to a program. The initialized size may be smaller than the file size for a file that was extended without writing all bytes. If a compression or sparse flag is set, an additional compression unit field appears.

The examiner should read these fields rather than assume them. An allocated size larger than the file size may indicate slack at the end of a file. An initialized size smaller than the file size means the tail bytes have never been written and may contain old data when read at the raw level.

### 2.2 Run list encoding

A run list is a compact sequence of entries. Each entry starts with a header byte. The low four bits of that byte give the number of bytes used for the run length. The high four bits give the number of bytes used for the run offset. After the header come the length bytes, then the offset bytes.

The length is an unsigned little-endian integer measured in clusters. The offset is a signed little-endian integer measured in clusters and is relative to the starting LCN of the previous run. For the first run, the offset is relative to zero. A zero header byte ends the list. This relative encoding makes run lists compact because most files are only lightly fragmented.

An illustrative run list, not taken from a real case:

```text
11 08 10 21 00 04 F0 00
```

Interpretation of this illustrative list:

1. `11` means one length byte and one offset byte.
2. `08` means the first run is eight clusters long.
3. `10` means the first run starts at LCN 16.
4. `21` means two length bytes and one offset byte.
5. `00 04` means the second run is 1024 clusters long.
6. `F0` is a signed byte equal to minus 16, so the second run starts 16 clusters before the first run, at LCN 0.
7. `00` ends the list.

The resulting file has two fragments: clusters 16 to 23, and clusters 0 to 1023. This example is illustrative and must not be used as a test vector for a parser without verification. The general rule is that the offset is signed and relative to the previous run.

The diagram shows the decoding loop. Each step must be completed before the next run can be resolved.

```mermaid
flowchart TD
  A["Read run header byte"] --> B{"Header is zero"}
  B -->|Yes| C["Stop decoding"]
  B -->|No| D["Read length bytes as unsigned"]
  D --> E["Read offset bytes as signed"]
  E --> F["Add offset to previous LCN"]
  F --> G["Record run length and start LCN"]
  G --> A
```

### 2.3 Compression and sparse attributes

NTFS supports file compression. A compressed attribute has a flag set. Data is compressed in units of 16 clusters, so the unit size depends on the cluster size. With 4096-byte clusters the unit is 64 KiB. Within a compression unit, NTFS may store compressed data followed by a partial run and a sparse tail. The run list therefore contains runs that describe real data and runs that describe holes.

A sparse file has a different flag. Sparse files are logically large but consume little disk space. Holes are represented by runs that have a length but no allocated offset. When a program reads a hole, NTFS returns zeros. An examiner decoding a sparse run must not read neighbouring physical clusters as file content; those clusters may belong to another file.

Forensic implications are significant. A sparse run hides data from a naive raw read. A compressed attribute may contain data that does not appear in a plain string search. File size and allocated size can differ dramatically. Always record both.

### 2.4 Reparse point attributes

A reparse point is marked by a `$REPARSE_POINT` attribute in the MFT record. The attribute contains a tag that identifies the type, a data length, and structured data. Common data includes a substitute name, a print name, and flags. The names are stored as UTF-16LE strings. The substitute name is the path the operating system uses. The print name is the friendly name shown to a user.

The main types in case work are these.

- A junction, also called a directory junction, redirects a directory to another directory on a local volume. Its substitute name usually begins with a device-style prefix followed by a local path.
- A symbolic link can target a file or a directory, on the local machine or a remote server. It can use an absolute or a relative path. Windows creates symbolic links with `mklink`; directory symbolic links use the `/D` option.
- A volume mount point attaches a volume to an empty directory. Its substitute name contains a volume identifier. The `mountvol` command manages these points.
- Hard links are not reparse points. They are extra directory entries pointing to the same MFT record.

### 2.5 Comparing link types

| Type | Reparse point | Target scope | Directory support | Cross-volume |
|---|---|---|---|---|
| Hard link | No | Same volume | Normally no | No |
| Junction | Yes | Local path | Yes | Path must be local |
| Symbolic link | Yes | Local or remote | Yes | Yes |
| Volume mount point | Yes | Volume identifier | Yes | Attaches a volume |
| Shortcut file | No, ordinary file | Any | File that points to target | Yes |

A shortcut file is included in the table because examiners often confuse it with a link. A shortcut is a normal file with its own content and timestamps; it is not a name-resolution redirect in the file system.

### 2.6 Name resolution diagram

The diagram shows what happens when a program opens a path that contains a redirect.

```mermaid
flowchart TD
  A["Program opens path"] --> B["Directory entry gives MFT record"]
  B --> C{"Record has reparse attribute"}
  C -->|No| D["Open the object directly"]
  C -->|Yes| E["Read substitute name"]
  E --> F{"Target is another volume"}
  F -->|Yes| G["Resolve on target volume"]
  F -->|No| H["Resolve local path"]
  G --> I["Record both paths in notes"]
  H --> I
```

An examiner must record both the apparent path and the resolved path. Reporting only one can mislead.

---

## 3. Forensic analysis: observation, interpretation, and limits

### 3.1 Observation

An examiner decodes a run list and finds that a file occupies 12 separate runs across the volume. The file size is 3 MB and the allocated size is 4 MB. A directory named `Backup` is a junction whose substitute name points to `D:\Archive`. Two directory entries, `report.docx` and `copy.docx`, both resolve to MFT record 4211.

### 3.2 Interpretation

The supported interpretation is that the file is fragmented into 12 extents, that the volume has allocated more space than the logical file size, that the `Backup` path redirects to another volume, and that the two names refer to the same file record. Fragmentation is normal on a used volume. A redirect is a configuration fact. Two names for one record mean a hard link exists.

### 3.3 Unsupported conclusions

- Fragmentation does not prove an attack or an attempt to hide data.
- A junction does not prove that a user intended to conceal anything. Administrators create junctions for storage layout reasons.
- A hard link does not prove which name was created first.
- A sparse run does not prove that data was deliberately hidden; sparse files are common for databases and virtual disks.

### 3.4 Alternative explanations

- A run list that looks unusual may result from a resize, a defragmentation, or a snapshot restore.
- Allocated size greater than file size may be ordinary slack from a previous larger version.
- A junction may have been created by an installer.
- A symbolic link may point to a network share that is unavailable during examination, making the target appear empty.
- A hard link count may be stale after an unclean shutdown.

### 3.5 Forensic value

Run lists allow recovery of fragmented files that carving tools miss. They show which clusters a file once occupied, which helps when data has been partially overwritten. Sparse and compressed attributes explain why a large file consumes little space. Reparse points explain path behaviour and can reveal that an examiner is looking at the wrong volume. Hard links reveal that content has multiple names, which matters when reporting where a file was found.

### 3.6 Reliability

Run decoding is reliable when the cluster size is correct and the MFT record is intact. Damaged records produce incomplete lists. Reparse data is reliable for the recorded substitute name, but the target may no longer exist. A path string in a reparse point does not prove that the target was ever present or accessible. Always test whether the target resolves and record the result.

---

## 4. Practical implementation: decoding and querying

All commands and code are labelled `NOT_TESTED`. Output shown is illustrative. Run on a working copy in an authorised laboratory.

### 4.1 The Sleuth Kit: inspect attributes and runs

```bash
fls -r -p derived-raw.img | grep -i 'Archive'
istat derived-raw.img <inode-number>
icat derived-raw.img <inode-number> > working/extracted-file.bin
```

Purpose. `fls` lists directory entries with inodes and paths. `istat` prints the record metadata and, in many versions, a summary of the data runs. `icat` extracts the content by following the runs, including fragmentation.

Expected output (illustrative). `istat` prints timestamps, the record number, and a list of extents with starting LCN and length. `icat` writes the recovered bytes to a working file.

Limitation. A damaged run list leads to a partial extraction. Compare the extracted file hash with another tool where possible. Never let `icat` write into the evidence directory.

### 4.2 Windows: query reparse points and links

```powershell
fsutil reparsepoint query "C:\Users\alice\Documents\Archive"
dir /AL /S C:\Users\alice
mklink /J TestJunction C:\Temp
fsutil hardlink list C:\Users\alice\report.docx
```

Purpose. `fsutil reparsepoint query` prints the tag and substitute name for a reparse point. `dir /AL` lists reparse points and junctions on a volume. `mklink /J` creates a junction; use it only in a disposable lab, never on evidence. `fsutil hardlink list` shows every path that resolves to the same file.

Expected output (illustrative). The query prints a tag value, a data length, and a substitute name such as `\??\D:\Archive`. The `dir` output marks entries with `<JUNCTION>` or `<SYMLINKD>`. The hardlink list prints two or more full paths.

Warning. These commands act on the live system. Run them against a mounted working copy where possible, and verify the image hash afterwards. Creating links is a lab-only demonstration.

### 4.3 Python: decode an illustrative run list

Objective: decode a run list into a list of start and length pairs.

Dependencies: Python 3.8 or newer, standard library only.

Code labelled `NOT_TESTED`:

```python
def decode_runs(raw):
    runs = []
    position = 0
    previous_lcn = 0
    while position < len(raw):
        header = raw[position]
        position += 1
        if header == 0:
            break
        length_size = header & 0x0F
        offset_size = header >> 4
        length = int.from_bytes(raw[position:position + length_size],
                                "little", signed=False)
        position += length_size
        offset_bytes = raw[position:position + offset_size]
        position += offset_size
        delta = int.from_bytes(offset_bytes, "little", signed=True) if offset_size else 0
        previous_lcn += delta
        runs.append((previous_lcn, length))
    return runs

example = bytes.fromhex("110810210004F000")
for start, length in decode_runs(example):
    print(f"start LCN {start}, length {length} clusters")
```

Explanation. `header & 0x0F` extracts the low nibble for the length size. `header >> 4` extracts the high nibble for the offset size. `int.from_bytes` converts the byte slices to integers; `signed=True` is used for the offset because it is a two's complement value. A sparse run has `offset_size` zero and a delta of zero; this simplified decoder would report such a run at the current LCN and is not a complete sparse implementation.

Expected output (illustrative): two lines showing start LCN 16 with length 8, and start LCN 0 with length 1024. This is the illustrative run list from section 2.2.

Errors and limits. The decoder does not validate the header or handle compression units. It is a teaching example, not a forensic parser. Use a maintained library for case work. The `example` bytes are illustrative and not from a real file.

Evidence-integrity implication. The script reads only a byte string supplied by the examiner. It writes no files. Its output is analytical output.

### 4.4 Recording findings

For each file of interest, record the MFT record number, the resident status, the file size, the allocated size, the run list, and the decoded extents. For each redirect, record the apparent path, the tag, the substitute name, the print name, and whether the target resolved. These fields make the finding reproducible.

---

## 5. Advanced: fragmentation, anti-forensics, and scale

### 5.1 Fragmentation analysis at scale

A timeline tool can ingest extent lists and show which files occupied a cluster at different times. This helps answer questions about overwritten data. Build a map from LCN to file record for each snapshot of the volume. Compare maps across snapshots to see which file took over a cluster. State that the map reflects the examined states, not every state in the past.

### 5.2 Sparse and compressed evidence

Virtual disk files, database files, and sparse images frequently use sparse attributes. An examiner who reads only logical file size may overstate how much data exists. An examiner who reads raw clusters may include stale data from a previous allocation. Record sparse and compressed flags explicitly and explain how the content was extracted.

### 5.3 Reparse points as anti-forensic indicators

- A symbolic link that redirects a user folder to an unexpected volume.
- A junction inserted into a path that an examiner is likely to search.
- A mount point that hides a volume from a casual directory listing.
- A hard link that gives a malicious file an innocuous second name.
- A reparse tag that a tool does not recognise, which may be vendor-specific or deliberately unusual.

These indicators require corroboration. Many are legitimate configuration choices.

### 5.4 Encrypted evidence

NTFS compression and BitLocker encryption are different layers. BitLocker encrypts the volume at rest; NTFS compression works inside the decrypted volume. A run list from an encrypted volume cannot be read until the volume is unlocked. Decrypt to a derived working copy and hash it. Do not confuse a compressed run with an encrypted region.

### 5.5 Automation and correlation

For large volumes, export run lists for all non-resident `$DATA` attributes into a structured file. Index by MFT record and by LCN. Resolve every reparse point and store both paths. Join the result with file timestamps and the USN journal. See [[LogFile-and-USNJrnl]]. A match between a run extent and a journal entry strengthens a conclusion about which file occupied a cluster at a given time.

### 5.6 Limitations

- Run lists change when a file is rewritten or defragmented.
- An unclean shutdown may leave inconsistent allocation state.
- Relative offsets make manual decoding error prone.
- Sparse and compressed runs need special handling that a simple decoder lacks.
- Reparse targets may be offline or removed.
- Hard link counts can be stale.
- Alternate data streams have their own run lists; see [[Alternate-Data-Streams]].

### 5.7 Research status

Run list encoding is documented by the Linux-NTFS project and in standard forensic texts. Reparse point tags are documented by Microsoft for each link type. Check a maintained implementation before relying on a specific tag value, because new tags are added over time. Verify the cluster size from the image rather than assuming 4096 bytes.

---

## References

- [NTFS documentation](https://ftp.samba.org/pub/linux-ntfs/ntfsdocs/) — Linux-NTFS project. Accessed 2026-11-27.
- [Microsoft Learn: Reparse Points](https://learn.microsoft.com/en-us/windows/win32/fileio/reparse-points) — Microsoft. Accessed 2026-11-27.
- [Microsoft Learn: Hard Links and Junctions](https://learn.microsoft.com/en-us/windows/win32/fileio/hard-links-and-junctions) — Microsoft. Accessed 2026-11-27.
- [Microsoft Learn: Symbolic Links](https://learn.microsoft.com/en-us/windows/win32/fileio/symbolic-links) — Microsoft. Accessed 2026-11-27.
- [Microsoft Learn: fsutil reparsepoint](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/fsutil-reparsepoint) — Microsoft. Accessed 2026-11-27.
- [The Sleuth Kit documentation](https://www.sleuthkit.org/sleuthkit/documentation.php) — Brian Carrier and The Sleuth Kit contributors. Accessed 2026-11-27.
- [NTFS.com: NTFS compression and sparse files](https://www.ntfs.com/ntfs-compression.htm) — NTFS.com. Accessed 2026-11-27.
- [Brian Carrier, File System Forensic Analysis](https://www.sleuthkit.org/carrier/) — Addison-Wesley. Accessed 2026-11-27.
