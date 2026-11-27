---
title: Wear Leveling
aliases:
  - Flash Wear Leveling
  - Wear Leveling in SSDs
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

# Wear Leveling

> [!info]+ Key idea
>
> Wear leveling is a controller technique that spreads flash erase cycles across all blocks. It keeps a solid state drive usable longer, but it also moves data between physical locations and makes old copies invisible through the logical interface.

Flash memory wears each time a block is erased. If the same block were erased repeatedly, it would fail early. Wear leveling spreads the work across the drive. The benefit is endurance. The forensic cost is that a logical block address no longer maps to a stable physical location. Old copies may remain in places the host cannot address.

This note explains why wear leveling exists, how it works, and what it means for evidence. It covers dynamic and static wear leveling, the flash translation layer, and the gap between logical and physical views. The practical section gives safe inspection steps. The advanced section covers chip level limits and reporting.

## 1. Fundamentals: Spreading the Work

### 1.1 Definition and purpose

Wear leveling is the process of distributing program and erase cycles evenly across flash blocks. The controller moves data so that heavily used blocks get rest and lightly used blocks take work. The purpose is endurance. A drive that wears evenly lasts longer than one that wears a small area repeatedly.

For forensics, the key consequence is movement. A file written to a logical address may later be stored in a different physical page. The host sees the same logical address. The controller performs the move invisibly. An examiner who reasons about physical locations from logical addresses will be wrong.

### 1.2 Why flash wears

A flash block can be erased a limited number of times. Each erase traps charge in the cell structure and makes the transistor less reliable. When a block passes a threshold, the controller retires it. The number of program and erase cycles varies by cell type and device. Single level cell flash usually lasts longer than multi level cell or triple level cell flash. See [[Flash-Storage]].

```mermaid
flowchart TD
  A["Host writes to LBA 500"] --> B["Controller selects a physical page"]
  B --> C["Wear leveler evaluates block erase counts"]
  C --> D["New data written to a fresh page"]
  D --> E["Mapping table updated"]
  E --> F["Old page marked stale"]
  F --> G["Logical view unchanged"]
```

The diagram shows a write. The controller chooses a physical page based partly on wear. The mapping table changes. The host sees only the logical address. An examiner sees the same logical view.

### 1.3 Dynamic and static wear leveling

Dynamic wear leveling uses blocks that hold changing data. It spreads writes among blocks that are being rewritten. Static wear leveling also moves data that rarely changes, so that cold blocks take their share of erase cycles. Static leveling is more effective but adds internal writes. A drive may use both.

### 1.4 Forensic consequences

Wear leveling creates three forensic effects. First, physical location is not stable. Second, old copies may remain in blocks the host no longer maps. Third, the drive may change internally while idle. A logical image cannot show unmapped pages. An examiner should not claim that a logical image captures everything physically present on the drive.

> [!note]+ Observation and interpretation
>
> A logical block address returning certain bytes is an observation. Saying that those bytes have always been stored in one physical page is an interpretation that wear leveling disproves.

### 1.5 A short history of wear leveling

Wear leveling was invented with the earliest flash products. Engineers noticed that some blocks failed long before others when writes concentrated in one area. The first controllers used simple rotation. Modern controllers use sophisticated algorithms that consider erase counts, data temperature, and spare capacity. The history explains why an examiner cannot assume a simple mapping. The technique has become essential as cell sizes shrank and endurance fell.

### 1.6 Endurance and cell types

Endurance varies with cell type. Single level cell flash tolerates more cycles than multi level cell, triple level cell, or quad level cell flash. A drive with more bits per cell needs more aggressive wear leveling. An examiner may see the cell type in vendor documentation. The value describes design, not the history of a particular file.

### 1.7 The host view versus the device view

The host sees a list of logical blocks from zero upward. The device sees pages and blocks with erase counts. Wear leveling lives entirely in the device view. An image captured through the host interface records the host view. This is why a forensic image cannot answer questions about physical wear history. The examiner states which view was captured.

### 1.8 Why idle devices still change

A drive may perform wear leveling while the host is idle. Background tasks move cold data and reclaim blocks. An SSD connected to a powered system can change internally even without user writes. This is one reason examiners image promptly and record whether the device was live. See [[Garbage-Collection]].

## 2. Technical Internals: The Translation Layer

### 2.1 The flash translation layer

The flash translation layer, or FTL, maps logical block addresses to physical pages. It records which pages are valid, stale, or free. When the host writes, the FTL chooses a page and updates the map. When wear leveling moves data, the FTL updates the map again. The host never sees these changes. See [[SSD-Architecture]].

### 2.2 Erase counts and block selection

The controller tracks an erase count for each block. When it needs a free page, it prefers blocks with lower counts. It may also move cold data out of a low count block so that the block can take more writes. The decision is internal. The host cannot request a specific physical page.

### 2.3 Cold and hot data

Hot data changes often. Cold data rarely changes. Without static wear leveling, cold data could sit in fresh blocks forever while hot data wears other blocks. Static leveling periodically moves cold data to worn blocks and frees the fresh ones. A file that the user never touched may have been moved many times by the controller.

### 2.4 Over-provisioning and spare blocks

The drive reserves capacity beyond the reported logical range. Spare blocks replace failing blocks and give wear leveling room to work. A logical image does not include spare blocks. Old data may remain in them. Chip level access would be needed to read them. An examiner should not claim that an image covers every physical copy. See [[Hidden-Data]].

### 2.5 Interaction with TRIM and garbage collection

TRIM marks pages invalid. Garbage collection erases blocks with invalid pages. Wear leveling chooses where new data goes. The three processes work together. A deleted file may be trimmed, its block reclaimed, and the reclaimed block assigned to unrelated data. The original content is then gone from the logical view and possibly from the physical media. See [[SSD-TRIM]] and [[Garbage-Collection]].

### 2.6 Wear indicators

Some drives expose a wear leveling count or a percentage used through self monitoring data. An examiner can read these values on a lab device. A high value suggests extensive use. It does not identify which files were written or who wrote them. It also does not prove that data is missing. The value is a device fact.

### 2.7 Mapping table versions

The mapping table may be stored in several copies. The controller updates one copy and keeps older versions for recovery after power loss. An examiner reading raw flash may find several mappings for the same logical address. Choosing the current one requires understanding the controller's versioning scheme. This is a specialist problem. See [[Flash-Storage]].

### 2.8 Hot and cold classification

The controller decides which data is hot and which is cold based on write activity. A file that changes often is hot. A file that never changes is cold. The controller may move cold data into worn blocks to free fresh ones for hot data. A user's untouched file may therefore move many times. The movement is invisible at the logical layer.

### 2.9 Bad block replacement

When a block wears out, the controller retires it and substitutes a spare. The logical address continues to work. The mapping table records the substitution. An examiner cannot tell from the logical image that a replacement happened. Self monitoring data may report a count of retired blocks. That count describes the device, not a specific file.

### 2.10 Over-provisioning levels

Manufacturers reserve a portion of flash as over-provisioning. More spare capacity gives wear leveling and garbage collection more room. Enterprise drives often reserve more than consumer drives. A logical image never includes this space. An examiner should not claim that a complete physical copy was obtained from a logical acquisition.

## 3. Forensic Analysis: Logical and Physical Views

### 3.1 What the image shows

A logical image shows the bytes the controller returned for each logical address at acquisition time. It does not show erase counts, physical page locations, or unmapped pages. A file's apparent position in the image says nothing about where it was physically stored.

### 3.2 Why old copies may survive

Wear leveling moves valid data to new pages. The old page becomes stale but is not erased immediately. Until garbage collection reclaims its block, the old bytes may physically remain. A normal logical image cannot read them. Specialist chip level methods might, but with major limits. See [[Flash-Storage]].

### 3.3 Supported and unsupported conclusions

| Observation | Supported conclusion | Unsupported conclusion |
|---|---|---|
| Wear indicator high | Drive reports significant use | A specific file was overwritten |
| File content intact at LBA | Bytes exist at that logical address | The file was always stored there |
| Free space clean | Logical view holds clean bytes | Wear leveling erased old copies |
| Device reports static leveling | The controller can move cold data | It moved a particular file |

The table shows the narrow claims supported by device evidence.

### 3.4 Alternative explanations

A moved logical address may result from wear leveling, garbage collection, or normal rewriting. A high wear count may result from years of ordinary use. Clean free space may result from TRIM. The examiner lists alternatives before drawing a conclusion about cause or intent.

### 3.5 Correlation with other evidence

Wear information becomes useful with other sources. A high count plus a short ownership period may raise a question. A low count plus missing data may point elsewhere. File system metadata and logs provide a different layer. Agreement across sources supports a statement. The examiner keeps the layers separate.

### 3.6 Reporting wear effects

A report states the device type and the observed wear information if available. It states that logical addresses do not reveal physical history. It avoids claims about where a file was stored or when it was moved. These limits statements keep the report within the evidence.

### 3.7 Wear leveling and deleted data

A deleted file's pages may be marked stale. Wear leveling may later copy other data into those blocks. The old bytes are then gone. A normal logical image shows the current data. An examiner should not expect to find the deleted file. The timing depends on drive activity. See [[Deleted-Data-Recovery]].

### 3.8 Wear leveling and carving

Carving searches logical bytes for file signatures. Wear leveling can leave old physical pages unmapped, so carving cannot see them. A carved file found in an image survived in the logical view. A failed carve does not prove that no file existed. The examiner states the limits. See [[File-Carving]].

### 3.9 Device age and evidence expectations

A new drive with low wear may retain more old data because it has not needed aggressive reclamation. An old, heavily used drive may have rewritten many blocks. The examiner can record wear information as context. It does not determine what happened to a specific file. Treating it as a direct answer would overstate the evidence.

### 3.10 Distinguishing causes of missing data

Missing data may result from wear leveling, TRIM, garbage collection, overwriting, or encryption. The examiner lists these alternatives. A logical image usually cannot distinguish them. A report should say what was observed and what remains uncertain. This honesty is more useful than a confident but unsupported cause.

### 3.11 Repeatability of findings

A second image taken later may differ from the first. The difference may reflect background wear leveling. The examiner records both images and hashes. Findings are tied to a specific image. A claim that a file was present at a given time needs evidence beyond a later image. This practice keeps time claims within their limits.

### 3.12 Physical claims and their evidence

A claim about physical location needs chip level evidence and a reconstructed mapping. A claim about logical content needs only the image. The examiner labels each. A reader can then see the basis for each statement. Mixing the two produces a report that sounds precise but cannot be checked.

## 4. Practical Implementation: Safe Inspection

### 4.1 Lab only rule

All commands below assume a disposable lab device or a prepared image. Do not change device settings on evidence. Write output to a separate working directory.

> [!warning]+ Safety boundary
>
> Some self monitoring commands can trigger background activity. Use read-only forms on lab devices only.

### 4.2 Reading self monitoring data

```bash
# Purpose: read self monitoring attributes from a lab SSD.
# Install: smartmontools package; root privileges required.
sudo smartctl -a /dev/sdX
```

Expected output includes attributes such as wear leveling count or percentage used. Interpretation treats them as device reported values. A common error is treating a healthy value as proof of intact data. The limitation is that attribute names vary by vendor.

### 4.3 Listing device information

```bash
# Purpose: list device model and rotational status on a lab system.
lsblk -o NAME,MODEL,ROTA,TRAN
```

Expected output identifies non-rotational devices. Interpretation records the model. A common error is trusting the rotational flag for unusual devices. The limitation is that the command does not reveal wear.

### 4.4 A Python wear record parser sketch

This example reads a small text record of wear values and reports them. It is read-only and uses synthetic data.

```python
# Objective: parse a synthetic wear record for reporting practice.
# Dependencies: Python 3 standard library only.
text = "wear_leveling_count=1234,percentage_used=12"
fields = dict(item.split("=", 1) for item in text.split(","))
for key, value in fields.items():
    print(key, value)
```

Real values must come from a trusted tool, not from a fabricated string. Error handling should catch malformed input. Validation status: NOT_TESTED.

### 4.5 Windows storage information

```powershell
# Purpose: list physical disks on a lab Windows system.
Get-PhysicalDisk | Select-Object FriendlyName,MediaType,HealthStatus
```

Expected output lists devices. Interpretation records the media type. A common error is running without elevation. The limitation is that detailed wear values need vendor tools.

### 4.6 Recording a self monitoring report

A self monitoring report contains many attributes. The examiner saves the raw output with the tool name, version, and time. A reader can then see which values were observed. A conclusion about device use is an interpretation. The raw report is the evidence. A later report can be compared with it.

### 4.7 A Python wear trend sketch

This example compares two synthetic wear values across two time points. It is read-only and uses supplied data.

```python
# Objective: compute change between two recorded wear values.
# Dependencies: Python 3 standard library only.
earlier = 1000
later = 1234
print("increase:", later - earlier)
```

Real values must come from trusted tool output. Error handling should validate that inputs are integers. Validation status: NOT_TESTED.

### 4.8 Why wear values need context

A wear count alone says little. The same value may reflect years of normal use or months of heavy writing. The examiner records the device model and any ownership information. A claim about intensity needs a time span. A claim about a specific file is not supported by a device counter.

### 4.9 Evidence from multiple drives

A case may involve several SSDs. Each has its own wear behaviour. The examiner records wear values per device identifier. A group average hides individual differences. A drive with unusual wear may warrant separate analysis. The report lists each device rather than merging them.

### 4.10 Avoiding destructive checks

No practical query reveals the exact physical history of a file. An examiner should resist the temptation to run maintenance commands to "see what changes." Such commands can erase remnants. Only documented read-only queries belong in evidence handling. Experiments belong on disposable lab disks.

## 5. Advanced: Chip Level Limits and Reporting

### 5.1 Chip off acquisition

A laboratory may remove flash chips and read them directly. This can expose pages the controller no longer maps. The result is raw data that must be reassembled using the FTL mapping and error correction. The method is slow, risky, and outside routine casework. An examiner should not claim that it is a standard option.

### 5.2 Reconstructing the mapping

A raw dump does not place pages in logical order. The examiner must find the mapping table and apply error correction. Stale copies may conflict with current pages. Choosing the right copy requires understanding the controller's rules. This is an active research area. See [[Flash-Storage]].

### 5.3 Encryption and wear leveling

Encrypted data is moved by wear leveling like any other data. The ciphertext for a logical address may appear in several physical pages over time. Without a key, the examiner sees random bytes. With a key, the logical view decrypts normally. Wear leveling does not help bypass encryption. See [[Encrypted-Volumes]].

### 5.4 Large scale handling

Fleet cases need device records. The examiner records model, firmware, reported wear, and acquisition time. Images are processed promptly because background maintenance continues. Work queues track wear flagged devices for special handling. Automation must avoid commands that change device state.

### 5.5 Research and standards

Wear leveling algorithms are vendor specific. Examiners rely on vendor documentation, interface standards, and peer reviewed research. NIST SP 800-86 from August 2006 is old and should be read as historical guidance. SWGDE and ENFSI publish practice guidance, and DFRWS publishes research. Verify device claims against current documentation.

### 5.6 Reporting uncertainty

A report should state that physical history is not observable from a logical image. It should list wear leveling as one explanation for data movement. It should avoid claims about when a file was written or moved. Uncertainty is the accurate representation of the evidence.

### 5.7 Wear leveling in enterprise arrays

Enterprise storage may add another layer. An array can spread data across many drives. A logical volume presented to a host may map to physical blocks on several devices. The array controller manages wear and spare capacity. An examiner receives an image through the array interface. Claims about a specific physical device are not supported by that image.

### 5.8 Wear leveling and virtual disks

A virtual disk file on a host SSD is subject to the host's wear leveling. The guest sees its own logical blocks. The host maps them to physical pages that move over time. An examiner analysing the guest image sees the guest view. The host view is a separate layer. See `06-Operating-System-Security/`.

### 5.9 Training with wear data

A learner can record self monitoring values from a disposable lab SSD before and after a period of synthetic writes. The change shows how counters track use. The learner should avoid drawing conclusions about specific files from the counters. This exercise teaches the difference between device facts and file facts.

### 5.10 Preserving the original image

A logical image is the only practical record of the host view. The examiner preserves it with a hash. Any chip level work is separate and uses a distinct record. A report states which record supports each finding. This separation prevents a reader from treating a derived reconstruction as the preserved evidence.

### 5.11 Language matters in reports

An examiner should say that a logical address returned certain bytes. That is a statement the image supports. A statement that the bytes were written at a certain time or stored in a certain page needs more evidence. Wear leveling makes the second kind of claim especially risky. Clear wording keeps the work accurate. A reviewer who understands the limits can then combine the finding with other evidence. A reviewer who does not may assume more than the image proves. This is why limits statements are part of the finding, not an afterthought. They tell the reader how far the evidence reaches. A short limits section prevents a long correction later. The effort spent on precise wording is small compared with the cost of an unsupported claim. The same habit applies to every technical finding in the case. It is a general forensic discipline, not a special rule for flash. A careful examiner applies it even when the answer seems obvious. That is what makes the work defensible to another person. The reader does not need to trust the examiner's confidence. They need to see the evidence and its stated limits written clearly in the final report for every reader.

## 6. Common Mistakes and Misconceptions

- Treating logical addresses as physical locations.
- Assuming old copies remain readable through the interface.
- Treating wear indicators as proof of data loss.
- Claiming that wear leveling caused a specific deletion.
- Believing a logical image covers spare blocks.
- Treating chip off recovery as routine.
- Ignoring TRIM and garbage collection when explaining missing data.

## 7. How This Note Fits the Module

This note explains wear leveling. [[SSD-Architecture]] and [[Flash-Storage]] cover the device and medium. [[SSD-TRIM]] and [[Garbage-Collection]] cover related processes. [[Deleted-Data-Recovery]] explains failed recovery. [[Disk-Forensic-Limitations]] covers the boundaries.

## 8. Summary

Wear leveling spreads flash erase cycles across all blocks. It extends drive life but moves data between physical pages invisibly. A logical address does not reveal physical history. Old copies may remain unmapped and outside a logical image. Wear indicators describe device use, not file history. The examiner records device facts, limits claims to the logical view, and treats chip level recovery as a specialist boundary.

## Practical Reflections on Wear Leveling

Wear leveling is a good example of a mechanism that protects data by moving it. The drive lasts longer, but the examiner loses a stable physical reference. A logical address is a service, not a location. Remembering that distinction prevents many wrong claims about where evidence was stored.

The practical response is to work with what the image provides. Logical bytes, file system metadata, and device reported wear values are all useful. None of them reveals physical history. A report that says what was observed and stops there is accurate. A report that adds a physical location or a movement time goes beyond the evidence.

Wear leveling also explains why two images of the same SSD can differ without user action. Background maintenance continues while the device is powered. An examiner records the acquisition state and time. A reader can then understand the difference as device behaviour rather than tampering.

## References

- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) - National Institute of Standards and Technology. August 2006. Historical guidance. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) - Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [ENFSI](https://enfsi.eu/) - European Network of Forensic Science Institutes. Accessed 2026-11-27.
- [DFRWS](https://dfrws.org/) - Digital Forensics Research Workshop. Accessed 2026-11-27.
- [Flash-Storage and FTL research via DFRWS](https://dfrws.org/) - Digital Forensics Research Workshop. Accessed 2026-11-27.
- [smartmontools Documentation](https://www.smartmontools.org/) - smartmontools project. Accessed 2026-11-27.
- [The Sleuth Kit Documentation](https://www.sleuthkit.org/sleuthkit/docs.php) - Brian Carrier. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) - National Institute of Standards and Technology. Accessed 2026-11-27.
