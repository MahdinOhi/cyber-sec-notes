---
title: Virtual Disk Formats
aliases:
  - VMDK VDI QCOW2 VHD VHDX
  - Virtual Machine Disk Images
  - Hypervisor Disk Formats
tags:
  - digital-forensics
  - file-system-analysis
  - virtualization
  - disk-images
type: architecture
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Disk and File System Structures
difficulty: intermediate
---

# Virtual Disk Formats

> [!info]+ Key idea
>
> A virtual disk is a file that behaves like a disk to a virtual machine. VMDK, VDI, QCOW2, VHD, and VHDX store guest data with different metadata and different forms of sparse allocation. An examiner must resolve the whole image chain, mount read-only, and treat any conversion as a derived artefact.

> [!warning]+ Evidence integrity rule
>
> Never mount original evidence read-write. Opening a virtual disk can update metadata even if no guest file is edited. Work on a verified copy, record the hash before and after, and keep the original chain unchanged. See [[Bitstream-Images]] and [[Raw-Images]] for the underlying image concepts.

---

## 1. Fundamentals: what a virtual disk file is

A virtual machine (VM) needs a storage device. The hypervisor (the software that runs VMs) presents a file on the host as a disk to the guest operating system. That file is a virtual disk image. The guest sees sectors and partitions. The host sees one or more files with a header and a mapping structure.

Two ideas explain most of the differences between formats. The first is sparse allocation. A sparse image does not store zero-filled areas. The host file grows only when the guest writes data. A 100 GB virtual disk may occupy 8 GB on the host at first. Unwritten areas read as zeros. The second idea is copy-on-write. When a snapshot is taken, the original file is left unchanged and a new delta file records later writes. Reading the current state means reading from the delta first and from the parent for older blocks.

The main formats in case work are these.

- VMDK is the VMware format. It is used by VMware Workstation, Fusion, ESXi, and many other tools.
- VDI is the VirtualBox format.
- QCOW2 is the QEMU format. It is common in Linux virtualisation and in KVM-based cloud platforms.
- VHD is the older Microsoft format, also called Virtual PC or VPC format in QEMU documentation.
- VHDX is the newer Microsoft format used by Hyper-V.

### 1.1 Why the format matters to forensics

The format determines where data can hide. A sparse file may leave deleted guest data in host clusters that are no longer referenced. A snapshot may preserve an earlier version of a file. A backing file chain may contain data that is not visible in the current guest view. A compressed cluster may store bytes that a raw read never shows. An examiner who treats a virtual disk as a single flat file can miss all of these.

The format also determines how to mount safely. Some tools can expose the image read-only through a block device. Others extract files without mounting. A conversion to raw is often the simplest safe path, but the converted file is a derived artefact and must be hashed separately.

### 1.2 Terminology

| Term | Meaning |
|---|---|
| Hypervisor | Software that creates and runs virtual machines |
| Guest | The operating system running inside the virtual machine |
| Host | The operating system that runs the hypervisor |
| Sparse or thin image | Image that stores only written areas |
| Fixed or thick image | Image that reserves all space at creation |
| Extent | A file or region that holds part of a virtual disk |
| Descriptor | A small text file describing VMDK extents |
| Backing file | A parent image that supplies unchanged blocks |
| Delta or overlay | A file that stores writes after a snapshot |
| Cluster or block | The unit of allocation inside the image |
| BAT | Block allocation table, used in VHD and VHDX |

### 1.3 A simple example

An analyst receives a QCOW2 file from a KVM host. `qemu-img info` reports a virtual size of 40 GB, a disk size of 6 GB, and a backing file named `base.qcow2`. The analyst realises that two files form one disk. Without the backing file, the guest view would be incomplete. The analyst copies both files, hashes both, and resolves the chain read-only before analysis.

---

## 2. Technical internals: structure of each format

### 2.1 VMDK

A VMDK disk is often a pair of files. The descriptor is a small text file with lines that describe the disk geometry and the extents. A typical extent line begins with `RW`, followed by a sector count, an extent type, and a quoted file name. Common extent types include `SPARSE`, `FLAT`, and `ZERO`. The `RW` means the extent is readable and writable. A `RDONLY` extent is read-only.

QEMU documents several VMDK subformats.

- monolithicSparse stores the descriptor and one sparse extent in one file. This is the QEMU default.
- monolithicFlat stores one flat extent with a separate descriptor. All space is reserved.
- twoGbMaxExtentSparse splits the disk into sparse extents of at most 2 GB.
- twoGbMaxExtentFlat splits the disk into flat extents of at most 2 GB.
- streamOptimized is a compact form used for distribution.

Sparse VMDK extents use grains (small allocation units, commonly 4 KiB) and grain tables. A grain directory points to grain tables, which point to grain data. A grain that has never been written has no entry and reads as zeros. VMware snapshots create delta files with names ending in `-000001.vmdk` and so on. Each delta has a parent link back to an earlier disk. Reading the current state walks the chain from the newest delta to the base.

### 2.2 VDI

VDI is the VirtualBox format. A VDI file starts with a header that includes a signature string, format version, image type, block size, image size, and identifiers for the image and its parent. The image type is normally dynamic or fixed. A fixed image reserves all space. A dynamic image grows as data is written.

A dynamic VDI contains a block map. Each entry in the map says whether a block is present and where it lives in the file. An absent block reads as zeros. Block sizes are commonly 1 MiB, though the header records the value and tools must read it rather than assume it. A VDI snapshot or clone can record a parent UUID. When a parent is present, an absent block in the child is supplied by the parent. This is the same copy-on-write idea as QCOW2, expressed with different fields.

### 2.3 QCOW2

QCOW2 means QEMU Copy On Write version 2. QEMU documentation calls it the most versatile QEMU format. Its header begins with a magic value and records the format version, the virtual size, the cluster size, the location of the L1 table, the refcount table, and snapshot information. The default cluster size is 64 KiB. QEMU allows cluster sizes from 512 bytes to 2 MiB.

Address translation works in two levels. The guest disk is divided into clusters. The L1 table points to L2 tables. Each L2 entry points to a host cluster. An unset L2 entry means the guest cluster is zero or is stored in a backing file. Reference counts track which host clusters are in use. Copy-on-write works by increasing the reference count before a cluster is shared and writing to a new cluster when a shared one must change.

QCOW2 supports several features that matter in forensics.

- Internal snapshots. QEMU stores named snapshots with a numerical ID. A snapshot includes the VM state and a saved view of each writable disk. Sectors are shared between snapshots to save space, so the size of a snapshot is not shown in the snapshot list.
- Backing files. A QCOW2 image can be created over a base image. The `backing_file` and `backing_fmt` options set this. The chain must be resolved to see the full guest disk.
- Compression. Clusters can be compressed with zlib.
- Encryption. The old AES-CBC encryption is deprecated and described by QEMU as flawed. LUKS encryption is the supported modern option.

QEMU also documents raw, qcow, qed, vpc (VHD), VHDX, and several read-only formats. The `compat=1.1` option enables zero clusters and other extensions. A forensic tool should report which compatibility level it sees.

### 2.4 VHD

VHD is the older Microsoft disk format. QEMU calls it `vpc`. It supports fixed and dynamic subformats. A fixed VHD reserves the full space. A dynamic VHD grows as blocks are written. QEMU lists `dynamic` as the default subformat and `fixed` as the alternative.

A dynamic VHD stores a footer at the end of the file with a signature and disk geometry. A copy of the footer appears near the start, followed by a dynamic header and a block allocation table. The BAT maps guest block numbers to file offsets. An unallocated BAT entry means the block reads as zeros. Blocks are commonly 2 MiB. A differencing VHD uses a parent and stores only changed blocks, similar to a QCOW2 overlay.

### 2.5 VHDX

VHDX is the modern Hyper-V format. It supports larger disks and better crash resilience than VHD. QEMU lists dynamic and fixed subformats. Its documented options include block size from 1 MB to 256 MB, with automatic calculation by default, and a log size with a minimum of 1 MB.

A VHDX file has headers at the beginning and the end with a signature. A metadata region describes the disk. A block allocation table maps 2 MiB blocks, though the configured block size can differ. Each BAT entry carries a state. QEMU documents states such as a payload block that is not present and a payload block that is zero. The `block_state_zero` option controls whether new blocks are written as explicit zero blocks. When set to off, parsers may return arbitrary data for absent blocks, so an examiner should not convert such an image casually. A log records metadata changes so a crash does not corrupt the structure.

### 2.6 Sparse allocation across formats

All five formats can be sparse. The details differ, but the forensic pattern is the same. The host file is smaller than the virtual size. The host file system may have holes, which are ranges that occupy no disk blocks and read as zeros. Guest data that was written and later deleted may still sit in host clusters that the image no longer references. Recovering it requires host-level unallocated-space analysis, not guest-level file carving.

The opposite risk also exists. A sparse image may appear to contain only a few gigabytes, but the guest may have written sensitive data into clusters that are now unreferenced. An examiner who copies only the visible file still copies those clusters because copying a file copies its allocated blocks. An examiner who converts to raw and compresses may preserve only referenced data.

### 2.7 Image chain diagram

The diagram shows how a current guest view is assembled from a chain. Read requests go from the newest layer towards the base. A block found in a delta overrides the same block in the parent.

```mermaid
flowchart TD
  A["Guest read request"] --> B{"Block in newest delta"}
  B -->|Yes| C["Return delta block"]
  B -->|No| D{"Block in parent"}
  D -->|Yes| E["Return parent block"]
  D -->|No| F{"Block in base image"}
  F -->|Yes| G["Return base block"]
  F -->|No| H["Return zeros"]
```

The order of lookup is critical. If an examiner opens only the delta, recent writes are visible but older data is missing. If the examiner opens only the base, recent writes are missing. The chain must be complete and correctly ordered before any conclusion about the guest disk is drawn.

---

## 3. Forensic analysis: value, observation, and limits

### 3.1 Observation

An examiner receives a VMDK descriptor, two extent files, and a snapshot delta. The tool reports the virtual size, the host file sizes, and a parent link. The examiner records each file name, size, and hash. The observed facts are the file names, sizes, hashes, and reported links. Nothing yet is said about when a guest file was changed.

### 3.2 Interpretation

The supported interpretation is that the guest disk is the composition of the chain, read from newest to oldest. If a guest file exists only in the delta, it was written after the snapshot point. If an older version exists in the parent, the chain preserves a previous state. That is a statement about image layers, not about a person's actions.

### 3.3 Unsupported conclusions

- The virtual size does not equal the amount of data stored.
- A snapshot timestamp does not prove when a user acted. It records when the snapshot was taken, in the hypervisor's timezone and clock.
- A file absent from the current view may still exist in a parent or in unreferenced host clusters.
- A sparse file's host size does not show how much data the guest once wrote.

### 3.4 Alternative explanations

- A missing parent may have been deleted, leaving a broken chain.
- A delta may have been committed into the parent, or discarded.
- The hypervisor may store configuration in a separate file such as a VMX or OVF descriptor.
- The disk may be encrypted, so the file holds ciphertext.
- The guest may use dynamic disks or logical volumes inside the virtual disk, adding another mapping layer.

### 3.5 Forensic value of snapshots

Snapshots are among the most valuable artefacts in virtualisation cases. They can preserve a system state before an incident, a clean baseline, or a moment during an attack. They can also mislead. A snapshot list shows names and dates but not the exact share of sectors. Snapshot state files can contain RAM, CPU registers, and device state. That makes them similar to memory images and subject to the same volatility rules. Acquire the running state first if the VM is still on, following the order of volatility documented in [[Order-of-Volatility]].

### 3.6 Reliability and correlation

Reliability is high for the structure of the image when a mature tool reads it. Reliability falls when chains are long, files were copied without their metadata, or formats were converted. Correlate the virtual disk with host-level records: hypervisor logs, VM configuration files, host file timestamps, and any backup copies. Correlate guest artefacts with the snapshot list to place a file in a layer. State the timezone used for every timestamp.

---

## 4. Practical implementation: safe inspection and mounting

All commands below are labelled `NOT_TESTED`. Output shown is illustrative. Run them on copies in an authorised laboratory. Write derived files to a separate working directory.

### 4.1 qemu-img info

Purpose: report format, virtual size, actual disk size, cluster size, and backing file.

Installation: install the QEMU utilities with the platform package manager. On Debian and Ubuntu the package is `qemu-utils`. On Windows, QEMU binaries are available from the official project.

Syntax and example:

```bash
qemu-img info --backing-chain evidence-copy.qcow2
```

Explanation. The `info` subcommand reads metadata only. The `--backing-chain` flag follows the chain and reports every layer. Expected output (illustrative) lists `image:`, `file format: qcow2`, `virtual size: 40G`, `disk size: 6.2G`, `cluster_size: 65536`, and `backing file: base.qcow2`. An error such as "backing file not found" means the chain is incomplete; stop and recover the missing file before analysis.

Forensic relevance. The reported disk size is the host allocation. The virtual size is what the guest sees. Both belong in the notes, with the tool version.

### 4.2 qemu-img check

Purpose: check image consistency and report leaks or corrupt clusters.

```bash
qemu-img check evidence-copy.qcow2
```

Explanation. `check` reports allocation errors and may offer a repair option. Repair writes to the file, so run `check` without repair on evidence copies. Expected output (illustrative) ends with `No errors were found`. A leak report means clusters are referenced incorrectly; treat the image as unreliable until the cause is understood.

### 4.3 Read-only exposure with qemu-nbd

Purpose: expose an image as a network block device without allowing writes.

```bash
sudo modprobe nbd
sudo qemu-nbd --connect=/dev/nbd0 --read-only --format=qcow2 evidence-copy.qcow2
sudo mount -o ro /dev/nbd0p1 /mnt/evidence-view
```

Explanation. `modprobe nbd` loads the kernel module. `qemu-nbd --connect` attaches the image to a device node. The `--read-only` flag prevents guest writes. `--format` avoids format autodetection, which is safer when file names are misleading. The `mount -o ro` command mounts the first partition read-only. On a GPT disk the partition device may differ; list partitions first with a read-only tool. Cleanup requires `sudo umount /mnt/evidence-view` and `sudo qemu-nbd --disconnect /dev/nbd0`.

Expected output is normally silent on success. A "permission denied" error means the account lacks privilege. A "device busy" error means a previous connection was not disconnected.

### 4.4 Read-only file access with guestmount

Purpose: mount a guest filesystem through libguestfs without booting the guest.

Installation: install `libguestfs-tools` on a Debian or Ubuntu forensic workstation.

```bash
guestmount --add evidence-copy.qcow2 --inspector --ro --mount /mnt/guest-view
```

Explanation. `--add` names the image, `--inspector` asks libguestfs to find the operating system and partitions, `--ro` forces read-only access, and `--mount` sets the mount point. Unmount with `guestunmount /mnt/guest-view`. Expected output is silent on success. A common error is a missing appliance or insufficient privileges; check the libguestfs documentation for the installed version.

### 4.5 Conversion to raw

Purpose: create a flat, widely supported copy for carving and timeline tools.

```bash
qemu-img convert -p -f qcow2 -O raw evidence-copy.qcow2 derived-raw.img
```

Explanation. `-p` shows progress, `-f` sets the source format, `-O raw` sets the output format, and the last argument is the output path. The output must go to a working directory, never over the evidence. The raw file is a derived artefact. Record its own hash and keep the command in the notes.

For VMDK, VDI, VHD, and VHDX the same command works with the matching `-f` value. QEMU accepts `vmdk`, `vdi`, `vpc` for VHD, and `vhdx`. Expected output (illustrative) is a progress line followed by no errors. A "backing file not found" error again means an incomplete chain.

### 4.6 Extracting without mounting

Tools such as 7-Zip can open some VMDK, VHD, and VHDX files and extract files without mounting. This avoids kernel mounts but still reads image metadata. Use the extracted files as derived artefacts and hash them. Extraction loses slack space and deleted data, so it is not a substitute for full image analysis.

### 4.7 A short Python integrity check

Objective: confirm that a copied chain has not changed.

Code labelled `NOT_TESTED`:

```python
import hashlib
from pathlib import Path

def sha256_file(path):
    h = hashlib.sha256()
    with Path(path).open("rb") as handle:
        for block in iter(lambda: handle.read(1024 * 1024), b""):
            h.update(block)
    return h.hexdigest()

for name in ["base.qcow2", "delta.qcow2"]:
    print(name, sha256_file(name))
```

Explanation. The function reads in chunks and returns a SHA-256 value. The loop prints one value per file in the chain. Store these values with the case record. Compare them after every examination session.

---

## 5. Advanced: chains, encryption, automation, and limits

### 5.1 Automating chain resolution

A large case may contain dozens of snapshots. A script can call `qemu-img info --backing-chain` for each image, parse the parent links, and build a directed graph. The graph shows which files are bases and which are overlays. Store the graph with hashes. If a parent is missing, the graph has a dangling node and the examiner must decide whether a partial recovery is still useful. State that decision explicitly.

### 5.2 Correlation with host artefacts

Virtual disks live on a host file system, so host artefacts matter. Host file timestamps can show when an image was copied or changed. Hypervisor logs can show when a VM started, stopped, or snapshotted. VM configuration files can show which disk was attached to which controller. Correlate these with guest timestamps, but keep the timezones separate. Never claim that a host timestamp proves a guest user action.

### 5.3 Encrypted evidence

QCOW2 can use LUKS encryption. Some VMs use guest-level full-disk encryption such as BitLocker or LUKS inside the virtual disk. These are different layers. QEMU-level encryption protects the host file; guest-level encryption protects the guest disk. A hash of an encrypted host file is stable but not informative about guest content. Obtain the passphrase or recovery key through lawful means and document its source. Decrypt to a derived working copy and hash that separately.

### 5.4 Anti-forensic indicators

- A snapshot deleted from the hypervisor may still leave files on the host.
- A delta committed into its parent removes the visible layer but may leave the original delta in unallocated host space.
- A sparse image may hide data in unreferenced host clusters.
- A converted image may discard zero blocks, changing the byte-level representation.
- A descriptor may point to an unexpected extent, redirecting analysis to a benign file.

### 5.5 Large-scale processing

For many VMs, convert to raw once, hash the raw file, and run all later tools against that derived copy. Keep the original chain untouched. Use a manifest keyed by VM name and disk number. Record the order of lookup for every chain. Store raw copies on a separate analysis volume with enough free space, since a 40 GB virtual disk becomes a 40 GB raw file regardless of sparse allocation.

### 5.6 Limitations

- Format details change between versions. Read the tool output rather than relying on remembered offsets.
- Some formats have several subformats with different extent layouts.
- A broken chain produces an incomplete guest view.
- Mounting tools may update metadata even in read-only mode if a bug exists. Verify with a hash.
- Host-level encryption or cloud storage can prevent direct access to the underlying file.
- Snapshot state files may contain RAM, and RAM acquisition rules apply.

### 5.7 Research status

QEMU publishes current format documentation for the version shown on its documentation site. The descriptions in this note follow that documentation. The deprecated AES-CBC encryption in QCOW2 is a historical feature and should not be used for new evidence handling. Recheck the official docs before relying on a flag such as `block_state_zero`, because defaults can change between releases.

---

## References

- [QEMU Disk Images documentation](https://www.qemu.org/docs/master/system/images.html) — QEMU Project Developers. Accessed 2026-11-27.
- [QEMU qemu-img manual](https://www.qemu.org/docs/master/tools/qemu-img.html) — QEMU Project Developers. Accessed 2026-11-27.
- [libguestfs documentation](https://libguestfs.org/) — Red Hat and contributors. Accessed 2026-11-27.
- [VirtualBox VDI format documentation](https://www.virtualbox.org/) — Oracle. Accessed 2026-11-27.
- [VMware VMDK format documentation](https://developer.vmware.com/) — VMware. Accessed 2026-11-27.
- [Microsoft VHDX format specification](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-vhdx/) — Microsoft. Accessed 2026-11-27.
- [Microsoft VHD format specification](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-vhd/) — Microsoft. Accessed 2026-11-27.
- [NIST SP 800-86: Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
