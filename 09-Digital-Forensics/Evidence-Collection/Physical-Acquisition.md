---
title: Physical Acquisition
aliases:
  - Physical Evidence Acquisition
  - Physical Image Acquisition
tags:
  - digital-forensics
  - evidence-collection
  - concept
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Module 03 Evidence Collection
difficulty: intermediate
---

# Physical Acquisition

> [!info]+ Key idea
>
> Physical acquisition copies a storage device at the sector or bit level, including areas the operating system does not present as files. It captures unallocated space, slack space, and deleted data that logical acquisition would miss.

## 1. Fundamentals: what physical means

Physical acquisition reads a storage device as a sequence of addressable units rather than as a set of files. For a disk, those units are sectors or logical blocks. For flash media, they are pages and blocks translated into a logical address space. The resulting image contains used space, free space, slack space, and often hidden or reserved areas.

This differs from logical acquisition, which asks the operating system for files and directories. A logical copy of a disk captures visible files but skips deleted records in unallocated space. A physical copy preserves those bytes. That is why physical acquisition is the standard choice when deleted data, file carving, or slack space matters. See [[Logical-Acquisition]] for the contrast.

The term is also used in mobile forensics. A physical acquisition of a phone reads the raw flash storage, potentially recovering deleted records that a logical export cannot show. Modern devices often encrypt user data, so a raw read may produce ciphertext without a key. The acquisition is physical in method but limited in usefulness. NIST SP 800-101 Rev. 1, May 2014, is the published mobile guide, with the stated limit that it predates modern devices.

Physical acquisition should not be confused with bitstream acquisition. In practice the terms overlap. Bitstream acquisition specifically means a bit-for-bit copy at the physical layer. Physical acquisition is the broader act of reading the device physically. This vault treats bitstream acquisition as the core form of physical acquisition for disks; see [[Bitstream-Acquisition]].

Physical acquisition is read-only work. The evidence device is attached through a write blocker, and the output image goes to separate media. Never write to the source. This rule is stated in ISO/IEC 27037:2012 and echoed in RFC 3227, which recommends a bit-level copy and warns against analyzing the evidence copy directly.

## 2. Technical internals: how a physical copy is made

A hard disk drive exposes logical block addresses. Each block is commonly 512 bytes or 4096 bytes. A physical image reads every addressable block in order. A write blocker sits between the device and the workstation and permits read commands while rejecting write commands. The imaging tool writes the stream to an image file on a different disk.

A solid-state drive presents logical block addresses through a flash translation layer. The controller maps those addresses to physical flash pages. Wear leveling means the same logical block may map to different physical locations over time. Over-provisioned areas are not exposed through the standard interface. A physical image through the normal interface therefore captures the logical address space, not every physical byte inside the chip. This distinction matters when assessing completeness.

Specialist laboratories sometimes access flash memory directly by removing chips or using test interfaces. These techniques are physical in the strongest sense and can recover data the interface hides. They are specialist procedures with a real risk of damaging the device. They belong in a controlled laboratory with trained staff and are not part of this course's labs. They are mentioned here only so the reader knows the term exists.

Mobile physical acquisition uses device-specific interfaces and boot modes. Some devices permit a raw read through a debug interface. Others require a bootloader-level procedure. Encryption and secure hardware can limit the result. The collector records the device model, operating system version, lock state, interface, and tool version.

Write blockers come in two forms. Hardware blockers operate between the host and the device and enforce read-only behavior below the operating system. Software blockers rely on operating system mount options and driver behavior. Hardware is generally stronger. See [[Hardware-Write-Blockers]] and [[Software-Write-Blockers]].

Verification completes the process. The source hash and image hash are compared. If they match, the image is a faithful copy of the bytes read through the interface. If they differ, the collector records the failure and investigates. Verification cannot prove that the interface exposed all physical storage. See [[Forensic-Acquisition-Verification]].

The diagram shows the physical acquisition path.

```mermaid
flowchart TD
 A["Evidence device"] --> B["Write blocker"]
 B["Write blocker"] --> C["Imaging workstation"]
 C["Imaging workstation"] --> D["Raw image on separate media"]
 D["Raw image on separate media"] --> E["Hash of image"]
 A["Evidence device"] --> F["Hash of source"]
 E["Hash of image"] --> G{"Compare hashes"}
 F["Hash of source"] --> G{"Compare hashes"}
 G{"Compare hashes"} -->|Match|H["Verified image stored"]
 G{"Compare hashes"} -->|Mismatch|I["Record failure and reacquire"]
```

The two hash inputs meet at the comparison. Both are required. A hash of the image alone has no reference. The path from device to blocker to workstation makes the read-only control visible.

## 3. Forensic analysis: supported conclusions and alternatives

A physical image supports a statement about the addressable bytes of the device at acquisition time. It can show deleted file content in unallocated space, remnants in slack space, and data in areas the file system no longer references. These are observations about bytes and locations.

It does not establish who wrote the data or when. Timestamps stored in metadata can be altered or affected by clock drift. RFC 3227 asks collectors to note the difference between system clock and UTC and to record clock drift. A file timestamp is not proof of a person's action.

It does not establish completeness in every case. A solid-state drive may hold copies of data in over-provisioned pages that the interface does not expose. A device with a hardware encryption controller may present only ciphertext. A mobile device with a locked bootloader may refuse a raw read. State these limits in the finding.

Alternative explanations accompany recovered artifacts. A deleted document in unallocated space may be a remnant of an old version, a deliberately planted decoy, or a fragment produced by an application's temporary save behavior. A string in slack space may come from a file that once occupied the cluster or from unrelated binary data. Correlation with file system metadata and other sources strengthens the claim but does not remove all alternatives.

A matching hash is often overread here. It shows that the image matches the bytes read from the source. It does not show that the device was the one involved in the incident. Linkage comes from serial numbers, scene records, and custody entries created during [[Evidence-Identification]].

## 4. Practical implementation: write-blocked imaging

The example below is for a disposable lab device with a hardware write blocker. Validation label: standard Linux utilities; output illustrative.

Identify the device by stable attributes.

```bash
lsblk -o NAME,SIZE,MODEL,SERIAL,ROTA,RO
```

Purpose: list devices with model, serial, rotational flag, and read-only status. `RO` reports 1 if the kernel sees the device as read-only. Expected output: a device table. Interpretation: match the target by model and serial, not by name. Limitation: `RO=0` does not prove the absence of a hardware blocker; verify the blocker separately.

Image the device.

```bash
sudo dd if=/dev/sdX of=/mnt/output/physical_image.raw bs=4M status=progress conv=noerror,sync
```

Purpose: copy every addressable block. `conv=noerror,sync` continues past read errors and pads short reads so offsets stay aligned. Expected output: progress and a final record count. Limitation: `dd` is a low-level tool with no safety check. Confirm the `if` value twice before running. Privileges: root is usually required for block devices.

Record a hash of source and image.

```bash
sudo sha256sum /dev/sdX > /mnt/output/source_hash.txt
sha256sum /mnt/output/physical_image.raw > /mnt/output/image_hash.txt
```

Purpose: create comparison values. Hashing a block device reads every block and can take as long as imaging. Expected output is written to files. Interpretation: values should match. Limitation: a device that changes between imaging and hashing produces a mismatch.

A Python helper computes the image digest in blocks. Validation label: `NOT_TESTED`.

```python
#!/usr/bin/env python3
"""Compute a SHA-256 digest for a physical image file."""
import hashlib
from pathlib import Path

IMAGE = Path("/mnt/output/physical_image.raw")
BLOCK = 65536


def digest(path: Path) -> str:
    """Return the SHA-256 digest of a file read in binary blocks."""
    hasher = hashlib.sha256()
    with path.open("rb") as handle:
        for block in iter(lambda: handle.read(BLOCK), b""):
            hasher.update(block)
    return hasher.hexdigest()


def main() -> None:
    """Print the digest and a short description of the output."""
    print(f"algorithm=sha256")
    print(f"image={IMAGE.name}")
    print(f"value={digest(IMAGE)}")


if __name__ == "__main__":
    main()
```

Objective: produce a digest without loading the image into memory. Dependencies: Python 3.11 standard library. Installation: none. Structure: `digest` reads fixed blocks. Execution: `python3 image_digest.py`. Expected output: three lines. Error handling: a missing image raises an error. Evidence-integrity implications: the image is opened read-only. Limitations: the script does not compare with a stored value and does not record tool version; add those in notes.

## 5. Advanced topics: flash translation, encryption, and specialist methods

Flash translation is the main advanced limit for solid-state media. The controller maps logical addresses to physical pages and moves data during garbage collection. An image through the standard interface captures a logical view at one moment. It may not preserve stale copies that exist in physical pages. A collector should record the device model and any observed TRIM behavior. The disk forensics module covers these mechanisms in depth at `04-Disk-Forensics/`.

Encryption changes the meaning of a physical image. A full-disk encrypted volume produces high-entropy bytes that look random. The image is still a faithful copy, but analysis of file system structures is impossible without the key. Key material may exist in memory, which is why live acquisition can be more valuable than a perfect physical image. NIST SP 800-86, August 2006, is historical guidance that describes the integration of forensic techniques into incident response; present it as historical, not current practice.

Specialist chip-level methods can bypass the standard interface. They require disassembly, specialist readers, and careful handling. The risk of physical damage is real. These methods are mentioned as a category only. They must be performed by trained personnel in a controlled laboratory under explicit authorization. This note does not provide a procedure.

Bad sectors and degraded media require a different approach. A tool may read some blocks repeatedly and fail on others. The image still has value, but the hash will differ from any clean baseline. Record the error count and the affected ranges. Do not claim a clean image when read errors occurred.

Large-scale physical acquisition uses hardware imagers with built-in verification. They read faster than general-purpose workstations and compute hashes during imaging. The operator still records device identifiers, tool version, algorithm, and verification status for each device. Automation removes typing errors but must not hide the record.

### Device identification and chain of custody

Physical acquisition creates an image that must be tied to the exact device examined. The tie is built from the model, serial number, capacity, and interface recorded during [[Evidence-Identification]]. A photograph of the device label adds support. The image identifier is then linked to that device identifier in the acquisition record. A hash of the image alone cannot make that link.

If the device has no visible serial, the record states that limitation and uses other anchors: a custody label assigned at the scene, a storage location, and a photograph. A reviewer can then see how the image was linked. A silent assumption of identity is a common defect that weakens an otherwise perfect image.

Chain of custody continues through imaging. The device enters the workstation under a documented transfer entry. It leaves with a new entry. The write blocker and workstation are named in the record. The image gets its own identifier and storage location. These entries are separate from the image hash and neither replaces the other. See [[Evidence-Transfer]].

### Read errors and partial images

A device with bad sectors may fail some reads. An imaging tool can stop at the first error or continue and pad the affected area. Continuing usually preserves more evidence. Padding keeps later byte offsets aligned so file system structures remain interpretable. The resulting image is partial in a documented way.

The record must state the number of read errors and the affected ranges. A tool that logs errors to a file should have that log preserved with the image. A hash of a partial image will still match the bytes that were read, but it will not match any earlier clean baseline if one existed. Do not hide errors to make verification appear clean.

Alternative explanations for a mismatch include a changed source, an incomplete read, a wrong device, and a misconfigured tool. Investigate before reacquiring. A second attempt with the same mistake repeats the failure and adds another undocumented image.

### When physical acquisition is not the answer

Physical acquisition is not always the best choice. An encrypted device may yield ciphertext that no tool can analyze without a key. A locked mobile device may refuse a raw read. A cloud account has no physical interface. In each case a logical export or a memory capture may produce more usable evidence. See [[Logical-Acquisition]] and [[Live-vs-Dead-Acquisition]].

Time and cost also matter. A large physical image may take hours to acquire and hash. If volatile data is at risk, that time is better spent capturing memory first. Prioritization, covered in [[Evidence-Prioritization]], places the methods in a defensible order.

Solid-state behavior further limits the value. Wear leveling and TRIM mean the logical image may not include stale physical copies. A collector who needs chip-level access needs a specialist laboratory. State that limit rather than implying the image captured every byte the device ever stored.

### Interface-specific considerations

Different interfaces change how a physical read is performed. A serial advanced technology attachment device connects directly to a workstation through a write blocker. A universal serial bus device may need a blocker that supports that interface. A non-volatile memory express device uses a different protocol and may require a compatible enclosure. The collector records the interface and the blocker model. A blocker that does not support the device is not a control.

A device with a hardware encryption controller may present ciphertext even through a raw read. The image is physical in method but unreadable without a key. Record that observation. Do not describe the image as a successful acquisition of user data when it contains only encrypted bytes.

Some mobile devices expose raw storage only through a manufacturer-specific mode. The exact mode, tool version, and device state are part of the record. A locked bootloader or an unknown passcode can prevent acquisition. State the limit and consider a logical export instead. NIST SP 800-101 Rev. 1, May 2014, discusses these categories but predates modern devices.

### An imaging workflow checklist

A short checklist reduces operator error. Confirm authorization and scope. Record the device reference, model, serial, capacity, and interface. Photograph the device and label when allowed. Attach a verified write blocker. Confirm the kernel sees the device as read-only. Check free space on the destination. Image with a recorded tool and version. Hash source and image. Compare values. Record read errors. Store the image in a separate location with its manifest. Create a working copy for analysis.

Each checklist item has a field in the acquisition record. If an item cannot be completed, write why. A checklist with silent gaps gives a false impression of completeness.

The final step is a custody entry. The device returns to storage or moves to the next custodian. The image gets its own storage entry. These entries are separate from the technical record. See [[Evidence-Transfer]] and [[Evidence-Storage]].

### Reporting a physical acquisition

The report states what was acquired, by whom, when, with which tool and blocker, and what the verification result was. It states the identifier chain from device to image to working copy. It states the limits: hidden physical areas, encryption, read errors, and any scope restriction. It separates observations from conclusions.

A typical observation: "The SHA-256 value of the image matched the value computed from the device at acquisition." An interpretation: "The image is a faithful copy of the addressable bytes read through the interface." A limit: "The method cannot expose hidden physical pages on a solid-state device." Those three sentences together are defensible. A single sentence claiming a perfect copy is not.

Alternative explanations belong beside any mismatch. A different value may indicate a changed source, an incomplete read, a wrong device, or a comparison of different objects. State the alternatives and the evidence that supports one. See [[Forensic-Acquisition-Verification]].

### Device state at arrival

The state of a device when it reaches the workstation is an observation worth recording. Is it powered on or off? Is a cable attached? Is there visible damage or a tamper seal? Are ports or enclosures modified? A collector who records these details before attachment gives a reviewer the context for the image. A device that arrived powered on and was powered off before imaging has a different history from one that arrived off.

Clock state also belongs here. If the device can report a time, record it with the timezone and the collector's UTC time. A difference is an observation, not proof of tampering. Clock drift and incorrect settings are common. Record the measured difference and use it when interpreting timestamps later.

## Summary

Physical acquisition copies addressable storage rather than files. It preserves unallocated space, slack space, and deleted data. Write protection and hashing are the core controls. The method has real limits on solid-state media, encrypted devices, and devices whose interface hides storage. Findings must state those limits and offer alternative explanations. The workflow connects to [[Bitstream-Acquisition]], [[Forensic-Disk-Imaging]], and [[Write-Blockers]].

## References

- [Guidelines for Evidence Collection and Archiving (RFC 3227)](https://www.rfc-editor.org/rfc/rfc3227) — D. Brezinski and T. Killalea, IETF. February 2002. Accessed 2026-11-27.
- [ISO/IEC 27037:2012: Guidelines for identification, collection, acquisition and preservation of digital evidence](https://www.iso.org/standard/44381.html) — ISO/IEC. 2012. Accessed 2026-11-27.
- [NIST SP 800-86: Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1: Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
