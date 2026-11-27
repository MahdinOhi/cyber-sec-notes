---
title: Evidence Transportation
aliases:
  - Transporting Digital Evidence
  - Evidence Shipping Records
tags:
  - digital-forensics
  - chain-of-custody
  - transportation
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Evidence Transportation

> [!info]+ Key idea
>
> Transportation moves evidence between locations while custody continues. A shipment record names the item, the sender, the carrier, the receiver, the seal, and the tracking reference so that the gap in physical presence is covered by documentation.

## 1. Fundamentals: what transportation means in custody

Transportation is the movement of an item from one place to another under documented control. It may be a short walk between rooms or a shipment across countries. The custody rule does not change with distance. A custodian is responsible at every moment, including while the item is in transit.

Transportation creates a special problem. During movement, no local custodian can see the item. The chain relies on packaging, seals, tracking records, and the receiving party's check. The documentation must show who packed the item, who carried it, and who accepted it.

A beginner example: a sealed drive is sent from a field office to a laboratory. The sender records identifier `EX2026-EV-0033`, seal `SEAL-0033`, the courier name, the tracking number, and the dispatch time. The receiver checks the package on arrival, records the seal condition, and signs the receipt. The two records join into one transfer entry spanning the journey.

### Transport versus transfer

Transfer describes a change of custodian. Transport describes movement. They often happen together but not always. An item may be moved within a secure room by the same custodian; that is transport without a change of custodian. An item may change custodian without moving, such as when a file is reassigned on a server; that is transfer without transport. Both need records when custody or condition can change.

## 2. Technical internals: packaging, records, and tracking

A transport record contains the item identifier, case reference, sender, receiver, carrier, tracking number, dispatch and receipt times with timezone, seal numbers, package description, declared value, and condition on arrival. A note may record customs documents for cross-border movement.

### Packaging principles

Pack the item so that ordinary handling cannot damage it. Use a rigid container for fragile media. Fill empty space to prevent movement. Keep the label visible on the outside and place a duplicate label inside. Record the container identifier and link it to the item. If several items travel together, list all of them in the package record.

Seal the package with a numbered seal. Photograph the seal before dispatch. The receiver compares the photograph with the arriving seal. A damaged package should be photographed before it is opened, and the condition recorded. The receiver does not repair the package before documenting it.

### Tracking

A tracking number from a carrier records movement but is not a custody record. It shows where a package was scanned. It does not show who opened it. The custody record must be created by the people responsible for the evidence. Use the carrier record as a supporting source.

For high-value items, two people may accompany the package. Each is named in the record. For routine shipments, a courier may be named as the party in possession during transit. If the courier holds the item, that control is recorded.

### The transport sequence

The diagram shows the messages and checks in a shipment. Each message corresponds to a record.

```mermaid
sequenceDiagram
  participant S as Sending custodian
  participant C as Carrier
  participant R as Receiving custodian
  S->>R: Send shipment notice with identifier and seal
  S->>C: Hand over sealed package
  C->>R: Deliver package with tracking reference
  R->>R: Check seal and photograph condition
  R->>S: Acknowledge receipt or report discrepancy
```

The diagram shows a notice before shipment and an acknowledgement after arrival. These two records frame the transit period. The internal check by the receiver is important: a receipt without a seal check is weak. See [[Evidence-Sealing]] for seal rules and [[Evidence-Transfer]] for handover records.

### Cross-border movement

Cross-border shipments may need customs forms and legal authority. The record should name the documents and the authority. Do not describe how to evade any control. Follow local law and organizational policy. The forensic chain documents the movement; it does not replace legal review.

## 3. Forensic analysis: reading transport records

A transport record is an observation about documented movement. It shows that a sender dispatched a package and that a receiver accepted it. It does not prove that the package was never opened in transit. Seals and tracking records support that statement but have limits.

Interpretation depends on agreement. If the seal number at arrival matches dispatch, the seal appears intact, and the tracking record shows an unbroken route, the reviewer may interpret that no recorded opening occurred. If the hash of the contained image still matches the baseline, the reviewer may interpret that the bits were unchanged after collection. These are separate claims. A tracking record says nothing about bits; a hash says nothing about the package.

A matching hash supports integrity after hashing. It does not prove authenticity or correct collection. A perfectly shipped package can contain the wrong item. Source checks at collection carry that burden.

Alternative explanations belong in the analysis. A tracking gap may mean a scanning failure or an unrecorded stop. A damaged corner may mean rough handling or an attempt to access the contents. A seal mismatch may mean a replacement seal after an inspection or an unrecorded opening. The reviewer should gather the seal register, the package photograph, and the carrier record before concluding.

### Worked scenario: a package with a damaged corner

A receiver accepts a package whose outer box is dented. The seal number matches the dispatch record and appears intact. The receiver photographs the damage before opening the box and writes the observation in the receipt. The receiver opens the package, checks the item identifier, and computes the hash of the drive image. The hash matches the baseline.

The reviewer now has three sources. The photograph shows damage to the outer box. The seal check shows the closure was unchanged. The hash shows the bits were unchanged. The reviewer may interpret that the package suffered rough handling without opening. The reviewer may not claim that no one tried to open it, because a determined attempt may leave no visible mark. The report states the observations and the limit.

In the variant where the seal number differs, the receiver should not accept the package as normal. The receiver photographs it, records the discrepancy, and seeks an explanation from the sender. The item may still be examined if procedure allows, but the discrepancy must remain in the record. A hash match would show the bits are unchanged; it would not explain the seal.

## 4. Practical implementation: creating a shipment record

The Python example below builds a shipment record with fictional role labels and checks that the tracking reference is present.

Objective: produce a consistent shipment entry that can be appended to the case file.

Dependencies: Python 3 and the standard library.

```python
from datetime import datetime, timezone

def make_shipment(evidence_id, seal_number, sender, receiver,
                  carrier, tracking):
    if not tracking:
        raise ValueError("tracking reference is required")
    return {
        "evidence_id": evidence_id,
        "seal_number": seal_number,
        "sender": sender,
        "receiver": receiver,
        "carrier": carrier,
        "tracking": tracking,
        "dispatch_utc": datetime.now(timezone.utc).isoformat(),
        "receipt_utc": "not yet recorded",
        "condition_on_arrival": "pending",
    }

def format_shipment(record):
    return "\n".join(f"{key}: {value}" for key, value in record.items())

if __name__ == "__main__":
    entry = make_shipment(
        "EX2026-EV-0033", "SEAL-0033",
        "Field custodian (fictional role)",
        "Laboratory custodian (fictional role)",
        "Training courier (fictional)", "TRACK-TRAIN-0001",
    )
    print(format_shipment(entry))
```

Code structure: `make_shipment` requires a tracking reference and raises `ValueError` if it is missing. It records dispatch time in UTC and leaves receipt fields pending. `format_shipment` prints each field on its own line. The main block uses fictional values only.

Execution: save as `make_shipment.py` and run `python make_shipment.py`. Expected output is a list of field and value lines ending with `condition_on_arrival: pending`. Interpretation: the dispatch half of the record is complete. The receiver must add receipt time and condition on arrival.

Error handling: the raised `ValueError` prevents a shipment record without tracking. Limitation: the script does not verify the seal number against a register and does not record customs documents. Validation status: NOT_TESTED.

Evidence integrity implication: the shipment record is documentation, not an integrity check. Compute and record a hash before dispatch if the item is a digital image. The receiver should recompute it and compare. A match supports integrity; it does not prove the package was handled correctly.

## 5. Advanced practice: transport at scale and across domains

Large incidents may ship dozens of packages. A central register lists each package with its items, seals, and tracking references. Dispatch and receipt entries are matched by identifier. A package that has no receipt entry after a expected date is flagged.

Digital transportation happens without physical movement. Copying an image to another site is a transport of data. The record names the source path, the destination path, the transfer method, and the accounts used. A hash of the destination confirms the copy is complete. Access logs at both sites record the event.

Cross-domain work adds context. A memory image analysed in `06-Memory-Forensics/` or a capture from `07-Network-Forensics/` follows the same transport rules. The identifier belongs to this chain; the content is handled elsewhere. Do not repeat full explanations from those domains.

Encrypted evidence may travel locked. The record states the power state and that contents were not accessed. A key sent by a separate channel needs its own access record. The package record should not contain key material.

Research topics include tamper-indicating packaging and chain-of-custody for remote evidence transfers. These improve the record but do not remove the need for a named receiver. The core rule stays: document every movement and check it on arrival.

## Further depth: preparing a package for shipment

Preparation is where most transport errors begin. Follow a fixed order. Confirm the item identifier against the register. Photograph the item and its label. Place the item in the container with an internal copy of the label. Close the container and apply a numbered seal. Photograph the seal. Write the package record with the seal number and the time. Only then hand the package to the carrier.

Write the receiver's details on the outside of the package, not on the seal. The carrier needs an address; the seal is a custody control. If the package includes a digital copy, include a printed manifest listing each file and hash. The manifest is derived output and belongs in the case file as well.

On arrival, reverse the order. Check the outer condition and photograph it. Check the seal number and appearance. Open the container and compare the internal label with the external label. Check each item against the manifest. Compute hashes if the record calls for it. Write the receipt entry before the item enters storage. A receiver who accepts a package without these checks inherits any problem that occurred in transit.

Discrepancies should stop the process. If a seal number differs, record it and seek an explanation. If an item is missing from the manifest, record that fact. Do not quietly correct the manifest. A late correction note is better than an altered document.

## Transport modes and their risks

Hand carriage gives the carrier direct control. It is suitable for small, high-value items. The record names the carrier and the route. A second person may accompany the item to reduce risk.

Courier shipment uses a commercial or internal service. The package is sealed and tracked. The courier may hold the item for hours or days. The record names the service and the tracking reference. The receiver checks the seal on arrival.

Inter-site transfer between laboratories may involve several custodians. Each handover needs an entry. A package that passes through three sites has three custody periods, not one. The register should show all of them.

Digital transport moves data over a network. The item is a file, not a box. The record names the source path, destination path, and accounts. A hash of the destination confirms the copy. Access logs at both ends record the event. A network transfer does not remove the need for a custody record.

## Worked case: a customs inspection

A package crosses a border and is opened by customs officers. The receiver sees that the outer seal is broken and a customs notice is inside. The seal number differs from dispatch. The receiver photographs the package before opening it further.

The receiver records the observation. The customs notice names the agency, the date, and the reason for inspection. A replacement seal has a new number. The receiver checks that the item identifier inside the package matches the manifest. The hash of the contained image matches the baseline.

The reviewer evaluates the chain. The dispatch and receipt records are separated by a documented third-party inspection. The seal change is explained by the notice. The item and hash checks support that the contents were unchanged. The reviewer states that the package was opened by a third party under the documented authority. The reviewer does not claim that no other access occurred, because no record can completely rule that out.

The case shows why a receiver should not silently replace documentation. The customs notice became part of the chain. Without it, the seal change would have appeared unexplained. A future shipment should include a plan for third-party inspection and a clear instruction to preserve any notice.

## Review checklist for transport records

Ask these questions about a shipment before you treat it as complete.

1. Are dispatch and receipt both present? A one-sided shipment leaves the transit period undocumented.
2. Is the seal number recorded at both ends? Matching numbers support that the closure was unchanged on arrival.
3. Is the package condition recorded? Damage should be photographed before the package is opened.
4. Is the carrier named? A tracking number alone does not identify who held the item.
5. Is the tracking reference present? It supports the route but does not replace a custody record.
6. Are all items listed in the package manifest? A package with several items needs a list inside and outside.
7. Were third-party inspections documented? A customs notice belongs in the case file.
8. Are digital transfers logged with paths and accounts? Copying an image between sites is transport of data.
9. Was a hash compared on arrival? A match supports integrity of the data; it does not prove the route was correct.
10. Are customs and legal documents present for cross-border movement? Follow local law and policy.

## Planning a shipment

Plan before packing. Confirm the receiving site and the person who will accept the package. Confirm that the receiver has authority to hold the item. Share the shipment notice before dispatch so the receiver expects the package.

Prepare the container. Use a rigid outer box for fragile media. Fill empty space to prevent movement. Place a copy of the item label inside the package. Seal the closure with a numbered seal and photograph it. Write the package record before handing the item to the carrier.

On arrival, work in the same order. Photograph the outer condition first. Check the seal number and appearance. Open the container and compare internal and external labels. Check each item against the manifest. Compute hashes where the record calls for it. Write the receipt entry before the item enters storage.

If anything differs, stop. Photograph and record the discrepancy. Contact the sender and seek an explanation. Do not quietly correct the manifest. A late note that records the decision is better than an altered document. A hash match helps assess the data; it does not resolve a package discrepancy.

## Review questions

1. Why is a carrier tracking number not a custody record?
2. Name four fields that belong in a shipment record.
3. What should a receiver do before opening a damaged package?
4. How does transport of a digital image differ from shipment of a physical item?
5. Why should a third-party inspection notice be kept in the case file?

A notice kept in the file explains a seal change. Without it, the change would appear unexplained to a reviewer. The notice is a source that supports interpretation.

The transport record is part of the chain, not a courier receipt. A carrier may record that a package moved between cities. The custody record must record who was responsible for the item at each point. When the two disagree, the custody record controls the forensic statement. See [[Chain-of-Custody-Log-Template]] for the sequence.

## Common misconceptions

| Misconception | Correction |
|---|---|
| A tracking number is a custody record | It shows scans, not who held or opened the item. |
| A sealed package cannot be opened in transit | Seals deter and show opening; they do not make it impossible. |
| Transport always changes custodian | Movement within one custodian's control is possible. |
| A hash match proves correct shipping | It supports integrity of bits; it does not prove the route. |
| Receivers may fix a manifest silently | Record discrepancies and add a note with the reason. |

## Summary

Document every movement with sender, carrier, receiver, seal, tracking reference, and times. Pack and seal in a fixed order and photograph the seal. Check condition and seal on arrival before accepting. A matching hash supports integrity after hashing; it does not prove authenticity or correct collection. Record discrepancies rather than correcting them silently. A package record frames a period when no local custodian can see the item, so the quality of that record matters more than the distance travelled.

## References

- [ISO/IEC 27037:2012: Guidelines for identification, collection, acquisition and preservation of digital evidence](https://www.iso.org/standard/44381.html) — ISO/IEC. 2012. Accessed 2026-11-27.
- [NIST SP 800-86: Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [NIST FIPS 180-4: Secure Hash Standard](https://csrc.nist.gov/pubs/fips/180-4/final) — NIST. August 2015. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/final) — NIST. September 2020. Accessed 2026-11-27.
- [Python documentation: datetime — Basic date and time types](https://docs.python.org/3/library/datetime.html) — Python Software Foundation. Accessed 2026-11-27.
