---
title: Garbage Collection
aliases:
  - SSD Garbage Collection
  - Flash Block Reclamation
tags:
  - digital-forensics
  - disk-forensics
  - ssd
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Encryption and Limitations
difficulty: advanced
---

# Garbage Collection

> [!info]+ Key idea
>
> Garbage collection is the background process that reclaims flash blocks by copying valid pages elsewhere and erasing the old block. It runs at the drive's discretion and can erase deleted data without any visible action from the user.

Garbage collection explains why deleted data can disappear from a solid state drive even after the file system has only marked space free. TRIM tells the drive which pages are stale. Garbage collection later reclaims the blocks that contain them. The user sees nothing. The examiner sees clean logical space.

This note explains the process, its timing, and its forensic effects. It covers the relationship with TRIM and wear leveling, the role of over-provisioning, and the limits of observation. The practical section shows safe checks on lab systems. The advanced section covers background activity and reporting.

## 1. Fundamentals: Reclaiming Flash Blocks

### 1.1 Definition and purpose

Garbage collection is the process of reclaiming flash blocks that contain stale pages. Because flash must be erased a whole block at a time, the controller cannot erase a single page. It chooses a block, copies the pages that are still valid into a new block, and erases the old block. The purpose is to keep a supply of free pages for future writes.

The forensic consequence is erasure at a time chosen by the drive. A file deleted minutes before imaging may survive. A file deleted days earlier may be gone. The image alone rarely says which.

### 1.2 Why flash needs reclamation

Flash programming is page granular, but erasing is block granular. When data changes, the controller writes the new version to a fresh page and marks the old page stale. Over time, blocks fill with a mix of valid and stale pages. The controller needs clean blocks for new writes. Garbage collection converts mixed blocks into clean ones. See [[Flash-Storage]].

```mermaid
flowchart TD
  A["Block with valid and stale pages"] --> B["Controller copies valid pages out"]
  B --> C["Erase the whole block"]
  C --> D["Block becomes free"]
  D --> E["Available for future writes"]
  A --> F["Stale pages lost permanently"]
```

The diagram shows the reclaim cycle. Valid pages are copied out. The whole block is erased. Stale pages are lost. An examiner cannot read them through the logical interface after this step.

### 1.3 Foreground and background operation

Garbage collection may run in the foreground when the drive needs space immediately, or in the background when the device is idle. Background operation is especially important for forensics. A drive connected to a powered system may clean stale blocks without any user action. The examiner records whether the device was live.

### 1.4 Trigger and timing

The trigger depends on the number of free blocks and the drive's policy. A drive with plenty of over-provisioning may delay collection. A nearly full drive may collect aggressively. Wear state also matters. The examiner cannot predict exactly when a particular block was reclaimed from the image alone.

> [!note]+ Observation and interpretation
>
> A clean free area supports the statement that the logical view holds clean bytes. It does not prove that garbage collection ran or that a person tried to remove data.

### 1.5 A short history of block reclamation

Garbage collection was part of flash design from the beginning. Early flash cards hid the process completely. As drives grew and performance mattered, controllers became more sophisticated. Modern drives decide when to collect based on free space, wear, and idle time. An examiner who knows this history treats collection as normal behaviour. It is not a feature added to defeat forensics.

### 1.6 Why the process is invisible

The host sends logical addresses. The controller maps them to physical pages. Collection changes the mapping without changing the logical view. The operating system has no way to observe the physical work. An image taken through the host interface records only the result. This invisibility is why an examiner cannot read collection timing from an image.

### 1.7 Garbage collection versus secure erase

A secure erase is an explicit command asking the device to remove all user data. Garbage collection is routine maintenance. Both can leave the logical view clean. The image alone may not distinguish them. A claim that a person secure erased a drive needs logs or tool artifacts. A clean image is consistent with ordinary maintenance.

### 1.8 The examiner's practical response

The best response is to image early and record the device state. A short interval between deletion and acquisition gives remnants a better chance of survival. A long interval gives the controller time to reclaim blocks. The examiner cannot undo past collection. An honest statement of timing is the useful result.

## 2. Technical Internals: The Reclaim Cycle

### 2.1 Identifying valid pages

The controller consults the flash translation layer to see which pages are still mapped. A mapped page is valid. An unmapped or TRIMmed page is stale. The controller chooses a block with many stale pages because copying fewer valid pages is cheaper. The choice is internal and invisible to the host. See [[SSD-Architecture]].

### 2.2 Copying valid pages

Valid pages are read and written to a different block. The mapping table is updated. The old block can then be erased. During this process, the logical view remains consistent. The host sees the same data at the same logical addresses. Only the physical placement changed.

### 2.3 Erasing the block

Erasing removes charge from all cells in the block. The erase adds wear, so the controller tracks the block's count. A heavily worn block may be retired. The erased block joins the free pool. The stale pages are now physically gone. Ordinary recovery cannot restore them.

### 2.4 Interaction with TRIM

TRIM marks pages invalid earlier than normal overwrite would. This gives garbage collection more stale pages to reclaim. A deleted file may be trimmed and then reclaimed during the next idle period. The two processes are distinct. TRIM is a host command. Garbage collection is a device action. See [[SSD-TRIM]].

### 2.5 Interaction with wear leveling

Wear leveling decides where new data goes. Garbage collection decides which blocks to clean. Together they move data constantly. A logical block address may have several physical histories. An examiner should not infer physical position from a logical address. See [[Wear-Leveling]].

### 2.6 Over-provisioning and spare capacity

The drive reserves extra flash beyond the reported logical range. This space gives garbage collection room to copy valid pages. More over-provisioning usually makes collection smoother. The spare area is not visible in a logical image. Old copies may remain there for a time. An examiner cannot claim that a logical image covers all physical copies.

### 2.7 Block selection policy

The controller chooses blocks with the most stale pages because they are cheapest to reclaim. It also considers erase counts to avoid wearing one block too much. The policy is internal. The host cannot request a particular block. An examiner should not assume that the oldest data is erased first. Collection follows the controller's rules, not a simple timeline.

### 2.8 Write amplification

Copying valid pages means writing more data than the host requested. This is called write amplification. A drive with many stale pages may copy a lot before erasing. The effect matters for endurance and performance. For forensics, it means data may be relocated repeatedly before it is finally erased. Old physical copies can exist for a while.

### 2.9 Mapping table updates

Every collection operation changes the mapping table. The controller keeps versions for recovery after power loss. A raw dump may show several mappings for one logical address. Choosing the current one needs controller specific knowledge. This is specialist work. A logical image avoids the problem by showing only the final host view.

### 2.10 The role of TRIM in collection

TRIM increases the number of stale pages. Without TRIM, the controller only learns that a page is stale when the host overwrites its address. With TRIM, stale status arrives at deletion. Collection then has more work available during idle periods. The two features amplify each other's effect on deleted data.

## 3. Forensic Analysis: What Can Be Known

### 3.1 Observable evidence

The examiner observes the logical bytes in an image. Clean free space, intact deleted files, and fragments are all possible. The timing of garbage collection is not recorded in the image. A report should state what is present without claiming when the drive reclaimed blocks.

### 3.2 Why deleted recovery fails

Deleted recovery needs old bytes. Garbage collection erases blocks containing stale pages. Once erased, the bytes are gone from the logical and physical view available to the host. This is a main reason deleted recovery is not guaranteed on SSDs. See [[Deleted-Data-Recovery]].

### 3.3 Supported and unsupported conclusions

| Observation | Supported conclusion | Unsupported conclusion |
|---|---|---|
| Free space reads as zeros | Logical view holds zeros | Garbage collection definitely ran |
| Deleted file intact | Pages were still mapped at image time | Collection never happens on this drive |
| Wear count high | Device reports significant use | A specific file was erased |
| Fragment found in free space | A remnant survived in the logical view | It was never moved physically |

The table shows the narrow claims supported by device evidence.

### 3.4 Alternative explanations

Clean space may result from TRIM, garbage collection, secure erase, or a region never used. A surviving file may result from delayed collection or from a drive that does not support TRIM. The examiner lists alternatives before drawing a conclusion. Uncertainty is stated.

### 3.5 Correlation with other sources

Configuration may show whether TRIM was enabled. Logs may show deletion or maintenance events. A second image taken earlier may show data that is now gone. Agreement across sources supports a statement about change. The cause of that change still needs care. See `06-Operating-System-Security/` and `08-Log-Analysis/`.

### 3.6 Reporting garbage collection effects

A report states the device type and the observed pattern. It lists normal controller behaviour as an explanation for clean space. It does not claim deliberate wiping without additional evidence. It avoids statements about when a block was reclaimed. These limits keep the report accurate.

### 3.7 Surviving remnants

Not all stale pages are reclaimed at once. A deleted file may survive if its blocks have not been chosen. An examiner who finds it should record the byte range and validate the content. The finding shows survival, not why it survived. A later image may no longer contain it.

### 3.8 Partial erasure

A block may be reclaimed while a copy elsewhere survives. A file may be partially recoverable. The examiner records what was recovered and what was not. A partial file supports a narrow statement about content. A claim about the whole file is not supported.

### 3.9 Two images and change

Two images of the same device taken at different times may differ. A region holding data in the first and clean in the second is consistent with collection. The comparison is a fact. The cause is an interpretation. Both images need separate identifiers and hashes. The report names which image supports each finding.

### 3.10 Collection and carving

Carving searches logical bytes. Collection removes stale pages from the logical view. A failed carve does not prove that a file never existed. The examiner states the device type and the signature set. A successful carve shows that remnants survived to acquisition time. See [[File-Carving]].

### 3.11 Forensic value of a negative result

A negative result is still a result. It tells the examiner that no recoverable remnant was found in the examined image. That narrows the questions that can be asked. A report should state the range searched and the method. A reader can then judge whether the search was broad enough. A bare statement that nothing was found is less useful.

### 3.12 Layer discipline

A byte in the image, a logical address, and a physical page are three different things. A finding should name the layer it came from. A carved file is an image fact. A wear value is a device fact. A claim about physical erasure needs evidence beyond both. Layer discipline prevents a report from sounding more certain than the evidence allows.

## 4. Practical Implementation: Safe Inspection

### 4.1 Lab only rule

All commands below assume a disposable lab device or a prepared image. Do not run maintenance commands on evidence. Write output to a separate working directory.

> [!warning]+ Safety boundary
>
> Commands that trigger trimming or maintenance can destroy remnants. Use query commands only on lab devices and never on evidence.

### 4.2 Reading device identity

```bash
# Purpose: read model and firmware from a lab SSD.
# Install: smartmontools provides smartctl; root privileges required.
sudo smartctl -i /dev/sdX
```

Expected output includes model and firmware. Interpretation records them. A common error is using the wrong device path. The limitation is that identity does not reveal past collection events.

### 4.3 Checking free space on a prepared image

```python
# Objective: estimate the fraction of zero bytes in a free region.
# Dependencies: Python 3 standard library only.
from pathlib import Path

def zero_ratio(path: str, offset: int, length: int) -> float:
    with Path(path).open("rb") as handle:
        handle.seek(offset)
        data = handle.read(length)
    return data.count(0) / len(data) if data else 0.0

print(round(zero_ratio("lab_ssd.raw", 2097152, 65536), 4))
```

A high ratio is consistent with reclaimed or trimmed space. It does not prove the cause. Error handling should catch `OSError`. Validation status: NOT_TESTED.

### 4.4 Observing change between images

An examiner can hash two images taken at different times. The hashes will differ if the logical view changed. A block by block comparison can show which ranges changed. The comparison is a fact. The cause may be normal use or background maintenance. The report keeps them separate.

### 4.5 Windows device status

```powershell
# Purpose: list physical disks on a lab Windows system.
Get-PhysicalDisk | Select-Object FriendlyName,MediaType,HealthStatus
```

Expected output lists devices. Interpretation records the media type. A common error is running without elevation. The limitation is that controller activity is not visible.

### 4.6 A chunked free space scan

The Python example reads one region. This version scans several regions of a larger lab image. It is read-only.

```python
# Objective: sample zero byte ratios across several regions.
# Dependencies: Python 3 standard library only.
from pathlib import Path

def ratio(path: str, offset: int, length: int) -> float:
    with Path(path).open("rb") as handle:
        handle.seek(offset)
        data = handle.read(length)
    return data.count(0) / len(data) if data else 0.0

for offset in (1048576, 2097152, 3145728, 4194304):
    print(offset, round(ratio("lab_ssd.raw", offset, 65536), 4))
```

High ratios are consistent with reclaimed space. Error handling should catch `OSError`. Validation status: NOT_TESTED.

### 4.7 Saving tool output

Each tool result should be saved with the image identifier, tool name, version, and time. A reader can then reproduce the check. A conclusion about device behaviour is an interpretation. A byte ratio is an observation. Keeping them apart is a recurring habit in this module.

### 4.8 Avoiding maintenance commands

No examiner should run a command that trims, discards, or optimizes evidence. Such commands can destroy the remnants under examination. Query commands are safe. The difference is a matter of flags and intent. Reading the command before execution prevents an irreversible mistake.

### 4.9 Comparing with a magnetic disk image

A learner can compare two prepared images from which a file was deleted. On a magnetic disk, the old content often remains. On an SSD, it may be gone. The comparison shows that recovery depends on the medium. Use synthetic images from trusted sources. Record the tool versions and the byte offsets of any surviving fragments.

### 4.10 Documenting what was not done

A record should state which maintenance commands were not run. It should also state that the device was connected through a write blocker. These notes help a reviewer understand that the examiner avoided destructive actions. A short preventions section is as useful as a steps section.

## 5. Advanced: Background Activity and Reporting

### 5.1 Idle state and maintenance

A drive may perform collection while the host is idle. An evidence disk left connected to a powered system can change. The examiner should record connection state and time. A write blocker prevents host writes but does not stop internal controller activity. This is a device limit, not a procedure failure.

### 5.2 Power loss and consistency

A drive may lose power during collection. It uses journaling and caches to keep the mapping consistent. The logical view after restart may show old or new data. An examiner should not treat a power loss event as proof of tampering. The report states the observed state.

### 5.3 Encrypted drives

Garbage collection moves ciphertext like any other data. With a key, the examiner sees the effect in the decrypted copy. Without one, the result is high entropy space. Collection does not bypass encryption. See [[Encrypted-Volumes]].

### 5.4 Large scale handling

Fleet cases need prompt imaging of SSDs. The examiner records device type and acquisition time. Work queues flag devices likely to have lost deleted data. Automation must avoid maintenance commands. Tool versions are logged. Images are hashed before storage.

### 5.5 Research and standards

Collection algorithms are vendor specific. Examiners rely on vendor documentation, interface standards, and peer reviewed research. NIST SP 800-86 from August 2006 is old and should be read as historical guidance. SWGDE and ENFSI publish practice guidance, and DFRWS publishes research. Verify device claims against current documentation.

### 5.6 Reporting uncertainty

A report should state that collection timing is not observable from the image. It should list normal device behaviour as an explanation for missing data. It should avoid claims about intent. Uncertainty is the accurate representation of the evidence.

### 5.7 Collection in enterprise storage

Enterprise arrays perform their own reclamation. A host logical block may map to several physical devices. The array controller manages stale pages across them. An examiner receives an image through the array interface. Claims about a particular physical drive are not supported. The provider's export process becomes part of the evidence chain.

### 5.8 Collection and snapshots

A snapshot may preserve an earlier state of a volume. A file lost to collection in the current volume may exist in a snapshot. An examiner checks for snapshots before concluding that content is gone. Snapshots are separate evidence products. See `05-File-System-Analysis/` for file system level snapshots.

### 5.9 Training on a disposable SSD

A learner can delete synthetic files on a disposable SSD and image it at intervals. Comparing free space shows how collection changes the logical view over time. Use only synthetic data. Never run the experiment on a host with real files. The exercise makes the timing limit concrete.

### 5.10 Preserving the original view

The first image is the preserved record. Later images show a different state. The examiner hashes and stores each separately. A report states which image supports each finding. A change between images is a finding. The cause is an interpretation that needs support from configuration or logs.

### 5.11 Collection and encryption interaction

Encryption does not stop collection. The controller moves ciphertext like any other data. With a key, the examiner sees a decrypted working copy after decryption. Without one, collection and encryption both produce unreadable space. The examiner records the presence of encryption before interpreting clean areas. See [[Encrypted-Volumes]].

### 5.12 Common reporting phrases

Useful phrases include "no recoverable remnant was found in the examined image" and "clean free space is consistent with normal controller behaviour." Phrases to avoid include "the user wiped the disk" and "the file was erased at a specific time." The first set stays within the evidence. The second set makes claims the image cannot support.

### 5.13 Scope of the explanation

An examiner explains collection to help a reader understand missing data. The explanation is not a conclusion about the case. It is context. A report should place it in a limits section rather than a findings section. That structure tells the reader how much weight to give it.

### 5.14 Summarising the mechanism in a report

A short description helps. The controller copies valid pages from a block, erases the block, and updates the mapping. Stale pages are lost. The host sees no change. This brief explanation gives a reader enough background to understand the limits. It should be followed by the specific observations from the case.

### 5.15 Why collection is not concealment

An examiner should not treat collection as an anti-forensic act. It is normal device maintenance. The same clean space appears on drives that were never touched by a person with hostile intent. A claim of concealment needs separate evidence. See [[Anti-Forensic-Concepts]].

### 5.16 The value of early acquisition

Because collection runs in the background, time is the examiner's main constraint. An early image captures a state closer to the event. A late image may show only the result of maintenance. The examiner records the acquisition time and the device state. A reader can then judge how much time the controller had to act. This is a small note with a large effect on interpretation.

### 5.17 Distinguishing absence from erasure

A clean region shows absence in the current logical view. It does not show that erasure happened at a known time. The region may never have held data, or the data may have been removed long ago. The examiner says what is present now. A claim about past content needs other evidence. This habit keeps the finding within the image.

## 6. Common Mistakes and Misconceptions

- Treating clean free space as proof of wiping.
- Assuming collection timing can be read from the image.
- Ignoring background activity on powered devices.
- Running maintenance commands on evidence.
- Claiming that a logical image includes spare areas.
- Confusing TRIM with garbage collection.
- Treating a missing file as proof it never existed.

## 7. How This Note Fits the Module

This note explains garbage collection. [[SSD-Architecture]] and [[Flash-Storage]] cover the device and medium. [[SSD-TRIM]] and [[Wear-Leveling]] cover related processes. [[Deleted-Data-Recovery]] explains failed recovery. [[Disk-Forensic-Limitations]] covers boundaries.

## 8. Summary

Garbage collection reclaims flash blocks by copying valid pages and erasing the old block. It runs at the drive's discretion and can erase deleted data without user action. Timing is not visible in a logical image. Clean space has several explanations. The examiner records device type and observed patterns, states alternatives, and avoids claims about intent or exact timing.

## Practical Reflections on Garbage Collection

Garbage collection shows that a storage device is an active system. It does not wait for instructions. It performs maintenance according to its own policy. An examiner who treats the disk as passive storage will misread clean free space as evidence of a deliberate act. The drive's own behaviour is a simpler explanation.

The timing problem is central. The same deletion may leave a recoverable file or nothing, depending on what the controller did afterward. No image records that decision. The examiner reports what survived and states the timing limit. A careful negative result is still useful because it narrows the question.

The practical response is speed and documentation. Image early, keep the device state recorded, and work only on copies. These steps do not defeat collection. They preserve the best available view of the logical state. That is what the evidence can provide.

## References

- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) - National Institute of Standards and Technology. August 2006. Historical guidance. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) - Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [ENFSI](https://enfsi.eu/) - European Network of Forensic Science Institutes. Accessed 2026-11-27.
- [DFRWS](https://dfrws.org/) - Digital Forensics Research Workshop. Accessed 2026-11-27.
- [Flash memory research via DFRWS](https://dfrws.org/) - Digital Forensics Research Workshop. Accessed 2026-11-27.
- [smartmontools Documentation](https://www.smartmontools.org/) - smartmontools project. Accessed 2026-11-27.
- [The Sleuth Kit Documentation](https://www.sleuthkit.org/sleuthkit/docs.php) - Brian Carrier. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) - National Institute of Standards and Technology. Accessed 2026-11-27.
