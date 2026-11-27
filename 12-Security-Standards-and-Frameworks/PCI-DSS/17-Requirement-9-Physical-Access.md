---
title: Requirement 9 — Physical Access
module: Security Standards and Frameworks
category: PCI DSS
difficulty: Intermediate
tags:
  - pci-dss
  - requirement-9
  - physical-security
  - terminals
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - PCI DSS v4.0.1 document library
---

# Requirement 9 — Physical Access

Requirement 9 limits physical access to cardholder data and to the systems that hold it. Logical controls can be perfect and still fail if someone can walk up to a server, a terminal, or a printed report. This note explains the objective, the risk, the technical expectations, and the evidence that supports an assessment. Normative requirement text and testing procedure identifiers are not reproduced.

> [!info]+ Key idea
>
> Physical security controls who can reach devices, media, and documents. Payment terminals need regular inspection because a skimming device can capture card data before any software control sees it.

## Objective

The objective is to restrict physical access to cardholder data. It covers buildings, rooms, servers, terminals, storage media, and documents. The organization must define zones, control entry, record visitors, protect devices, and dispose of media safely.

The requirement also addresses payment terminals directly. A terminal that has been altered can capture account data at the point of read. Regular inspection and inventory are part of the control.

## Risk addressed

Physical attacks are direct. A person who enters a server room can remove a disk, connect a keyboard, or attach a device. A person who reaches a point-of-sale terminal can fit a skimmer over the card slot. Tailgating through a secured door defeats a badge system. A printed report left on a desk can be photographed. A discarded hard drive can be recovered from a waste bin.

Cloud environments shift some physical risk to the provider. The organization no longer controls the data center, but it still controls access to consoles, laptops, and printed information. Shared responsibility does not remove physical controls from the customer's side.

## What the requirement asks for in our own words

At a practical level the organization must do the following.

Define physical access zones. Decide who may enter areas that contain payment systems or data. Use badges, locks, or equivalent controls at entry points.

Control visitors. Require identification, record the visit, assign an escort, and issue a badge that is returned at the end.

Secure servers and network equipment. Place them in locked rooms or cabinets. Restrict access to the people who need it.

Protect payment terminals. Keep an inventory of devices, inspect them for tampering, and train staff to notice added components.

Protect media and documents. Store account data records in controlled locations. Do not leave them unattended in public areas.

Dispose of media safely. Use an approved method to destroy storage devices and documents that contain account data. Record the destruction.

Restrict access to printed output. Collect prints from shared printers promptly. Avoid printing full account numbers where possible.

Apply controls to remote and small sites. A shop with one terminal still needs physical controls appropriate to its size.

## Technical components and interactions

```mermaid
flowchart TD
  A["Site perimeter"] --> B["Reception and visitor log"]
  B --> C["Badge or lock control"]
  C --> D["Server room or cabinet"]
  C --> E["Payment terminal area"]
  D --> F["Access record"]
  E --> G["Terminal inventory and inspection"]
  G --> H["Tamper finding or clean result"]
  F --> I["Periodic review"]
  H --> I
  J["Media and documents"] --> K["Secure storage"]
  K --> L["Approved destruction"]
  L --> M["Destruction record"]
```

The diagram shows three physical paths. People enter through controlled points. Terminals are inventoried and inspected. Media is stored and eventually destroyed. Each path produces a record that supports review.

Physical controls work in layers. A locked building door is less useful if anyone can prop it open. A server cabinet lock is less useful if the key is shared with everyone. A camera is less useful if nobody reviews footage. The layers need to be operated, not merely installed.

## Implementation guidance

1. Walk the site and list every entry point to areas that hold payment systems or data.
2. Define access levels for each area. Remove access from people who no longer need it.
3. Implement visitor logging with identification, escort, and badge return.
4. Lock server rooms and cabinets. Manage keys and codes as controlled items.
5. Create a terminal inventory with serial numbers, locations, and assigned staff.
6. Train staff to inspect terminals for unexpected devices or changes. Schedule formal inspections.
7. Define storage rules for media and documents. Keep them in locked containers when not in use.
8. Establish a destruction process with approved methods and a record.
9. Review badges, visitor logs, and inspection results on a defined cycle.

Terminal inspection deserves attention. A skimmer may be a small device fitted over the card slot or a component inside the terminal. Staff should compare the device with a known image and check for loose parts, unusual cables, or changed seals. A finding should trigger immediate removal from service and investigation. Keep a record of each inspection with the device identifier, date, inspector, and result.

Key management is part of physical security. A key that is copied freely undermines locks. Keep a register of holders. Recover keys when people leave. Change locks or codes when a key is lost. An electronic badge system gives better records but needs its own administration.

## Media lifecycle and disposal methods

Media includes hard drives, solid state drives, backup tapes, optical discs, universal serial bus drives, memory cards, and any device that can store data. It also includes paper. Each item should have an owner and a lifecycle. When the media is no longer needed, the data must be made unrecoverable.

Deletion from a filesystem is usually not enough. The directory entry is removed, but the content remains until the storage blocks are reused. Overwriting the whole device is stronger. For encrypted storage, destroying the encryption key can make the data unrecoverable, a method often called cryptographic erase. Physical destruction, such as shredding or degaussing where appropriate, is the strongest option for devices that will not be reused.

A destruction record should identify the items, the method, the date, the location, and the person who approved it. When an external vendor performs destruction, keep the certificate. If a batch contains both sensitive and ordinary media, list the sensitive items separately. A vague certificate that says materials were destroyed is weak.

Cloud storage needs a different approach. The organization cannot shred a physical disk in a provider's data center. It should use the provider's deletion features, confirm that versioning and snapshots are included, and understand the provider's stated disposal process. The attestation helps, but the customer still decides what data to place there and when to delete it.

## Terminal lifecycle and tamper response

A payment terminal moves through several states. It is received, inventoried, deployed, used, serviced, moved, and retired. Each state creates an opportunity for tampering. A device that is returned from service should be inspected before it goes back into use. A device moved between sites should be recorded at both ends.

A tamper response procedure should be simple and known to staff. If a device looks altered, stop using it. Do not attempt to remove a suspicious component yourself. Photograph the device if policy allows, isolate it, and report it to the security team. The team decides whether to involve the acquirer, the provider, or a forensic investigator. A replacement device should be available so that payment processing can continue.

Training makes the procedure work. Staff do not need to be security experts. They need to know what normal looks like and what to do when something changes. A short visual guide at each terminal is useful. Include examples of unusual cables, added plastic pieces, and changed seals. Refresher training after an incident keeps attention high.

The device inventory supports the response. It should record the serial number, location, deployment date, and inspection history. If a device cannot be accounted for, treat it as missing and investigate. A terminal that disappears for a day and reappears is a serious event.

## Visitors, contractors, and delivery areas

Visitors are a common path into controlled areas. A visitor log should capture the name, organization, date, time in and out, host, and badge number. An escort should remain with the visitor. A badge issued to a visitor should be returned. Review the log occasionally for entries that are missing times or hosts.

Contractors need a clearer scope than visitors. A contractor may work in a server room for weeks. Give them a defined access period and a named sponsor. Remove access when the work finishes. Include the requirement in the contract so that the vendor cooperates.

Delivery areas deserve attention because goods enter the site there. A delivery person rarely needs access beyond the receiving point. Keep payment systems and records away from loading docks. If equipment is delivered directly to a payment area, require an escort. A package left unattended near a terminal should be challenged.

## Relevant systems

Systems include badge readers, door controllers, locks, safes, cabinets, cameras, visitor management tools, terminal inventory systems, storage facilities, shredding services, and destruction equipment. Printed reports and removable media are also relevant even though they are not technical systems.

Cloud providers and colocation facilities are relevant through contracts and attestations. The organization should understand what physical controls the provider offers and what the organization must add, such as locked cages or controlled console access.

## Evidence to collect

Useful evidence includes a floor plan with access zones, badge access lists, visitor logs, key registers, camera retention settings, server room inspection records, terminal inventory and inspection records, media storage records, destruction certificates, and periodic review results.

Evidence should show operation over time. A visitor log with dates and names is useful. A destruction certificate with a date and a batch identifier is useful. A terminal inspection record that shows clean results and one finding with follow-up is strong. A policy without records is weak.

## How testing works conceptually

An assessor tours the site, observes entry controls, samples badge records and visitor logs, inspects terminals, and reviews destruction records. The assessor may ask staff how they would respond to an unknown person in the payment area. Exact testing procedure identifiers are not reproduced here.

Internal testing can include a controlled tailgating exercise with authorization, a review of a month of visitor records, and a sample terminal inspection. Record findings and close them. Unannounced inspections are more revealing than scheduled ones, but they should be conducted respectfully and within policy.

## Common findings

Common findings include a visitor log with no escort field, a badge list that includes former employees, a server room door that does not latch, a terminal inventory that omits a device, no formal terminal inspection records, a box of old drives waiting for disposal, and printed reports with full account numbers left on a desk.

Another pattern is a small site with no physical controls because it is considered too small. A third is a shared key that everyone holds. A fourth is a destruction process with no certificate.

## Remediation

Remediate by fixing the physical defect first. Repair locks, recover badges, remove old access, and secure media. Then fix the process. Add an escort field to the visitor log. Create the terminal inventory. Schedule inspections and record them. Use an approved destruction vendor and retain the certificate.

Track remediation with dates. Re-test after changes. A physical finding that is corrected but not recorded will appear again at the next assessment. A dated record with a photo or a signed certificate is much stronger.

## Practical example: synthetic terminal inspection report

Purpose: summarize synthetic terminal inspection results. Prerequisites: Python 3.8 or later. Installation: no third-party packages. Dependencies: the standard library. All values are invented.

```python
INSPECTIONS = [
    {"device": "POS-01", "result": "clean", "age_days": 20},
    {"device": "POS-02", "result": "tamper suspected", "age_days": 5},
    {"device": "POS-03", "result": "clean", "age_days": 210}
]

def report(items):
    for item in items:
        status = item["result"]
        if status != "clean":
            print(f"{item['device']}: escalate {status}")
        elif item["age_days"] > 180:
            print(f"{item['device']}: inspection overdue")
        else:
            print(f"{item['device']}: ok")

if __name__ == "__main__":
    report(INSPECTIONS)
```

Explanation: the script classifies each synthetic inspection as an escalation, an overdue check, or acceptable. The threshold is a lab value. In a real program the inspection frequency would come from the standard and policy.

Execution: save as `terminal_check.py` and run `python terminal_check.py`. Expected output format: one line per device with a short status. Error handling: a missing field would raise an error. Security considerations: the data is invented and no device is contacted. Limitations: a script cannot detect a skimmer. Testing method: change a synthetic device to clean with a recent date and confirm that it prints ok. Code validation status: NOT_TESTED.

## Operational considerations

Physical controls fail through routine, not through dramatic attacks. A delivery person holds a door open. A contractor borrows a badge. A terminal sits unattended during a busy period. A drive is placed in a recycling box. Good programs make the secure action the easy action. Place a secure disposal bin near the work area. Put the visitor log where staff can see it. Give inspectors a short checklist.

Small sites need a scaled design. A single-shop merchant may not have a reception area or a server room. The equivalent controls might be a locked back office, a visitor register, a terminal checked at opening and closing, and a locked cabinet for records. The standard is about the outcome, not about a particular building. Document what was chosen and why.

Remote work introduces physical risk. An employee who accesses payment systems from home should not leave a notebook with credentials in a public place. Screen privacy, device locking, and secure storage of any printed material become part of the program. The policy should state expectations for remote access.

## Physical security in small and remote environments

A small shop does not need a data center design. It needs a sensible interpretation of the outcome. A locked cabinet for records, a register for visitors, a terminal checked at opening and closing, and a clear rule that customers cannot enter the staff area may be enough. The key is consistency. A control applied only when an assessor is expected is not a control.

Remote employees create a different setting. A person who administers payment systems from home should use a locked room or at least a locked drawer for notes and devices. Screen privacy matters in shared spaces. The device should lock automatically when unattended. Printing account data at home should be prohibited unless there is a controlled reason. The policy should be short and specific so that people can follow it.

Mobile payment acceptance moves the terminal into a public space. A handheld device used at a trade show or a delivery point can be stolen or swapped. Inventory and rapid reporting are important. A device that is lost should be reported immediately so that its credentials can be revoked. The organization should have a replacement process that does not leave staff unable to accept payments for days.

Events and temporary sites need a plan. A seasonal pop-up shop installs a terminal for a short period. The same inventory, inspection, and storage rules apply, scaled to the duration. Record where the device was and who was responsible. Return it to controlled storage when the event ends.

## Questions readers often ask

Does this requirement apply to cloud data centers? The provider handles physical security of its facilities. The organization still controls its own sites, consoles, devices, and documents. Review the provider's attestation and read the scope statement.

Must every door have a badge reader? No. The standard asks for appropriate access restrictions. A locked cabinet can be sufficient for a small environment. The control should match the risk and be documented.

How often should terminals be inspected? The standard and program rules define expectations. Many organizations inspect at defined intervals and whenever a device is moved or serviced. Record each inspection.

Does a camera satisfy the requirement? A camera helps after the fact but does not prevent entry. Use it with access control and review. An unreviewed camera is a weak control.

## Limitations and trade-offs

This note does not quote normative requirement text or testing procedure identifiers. The inspection threshold in the example is synthetic. The current standard decides what is expected for terminals, media, and access records.

Physical controls can inconvenience staff. A badge check at every door slows movement. The right approach is to place controls where they matter and explain the reason. A control that everyone bypasses provides no assurance.

Physical controls should be reviewed together with logical controls. A badge list that includes a person whose network account was disabled shows a gap between the two processes. A server room that is locked but has a network socket in a public corridor shows a gap between physical and network design. A joint review once a year catches these mismatches.

The inspection example is synthetic and its threshold is a lab value. A script cannot identify a skimming device. It is a record keeper that highlights overdue checks for a human inspector. A real terminal inspection should follow the device vendor's guidance and the current standard. A finding should be handled by qualified personnel, not by laboratory experimentation on a live device.

Physical security evidence is often simple. A signed visitor register, a dated key register, a terminal inspection log, and a destruction certificate can tell a complete story. Keep them together by site so that an assessor can sample one location at a time. A single well-organized site record is more useful than a folder of undated photographs from many locations.

Review physical controls when staff roles change. A person who no longer works in the payment area should return their badge and key. A manager who approves visitor access should still be responsible for it. A small quarterly check of badge holders and key holders prevents slow accumulation. Include remote sites and temporary locations in the same review.

Record the result of each terminal inspection in the device inventory rather than in a separate notebook. A single record that shows the device, its location, the last inspection, and the next due date is easy to sample. It also makes it obvious when a device has moved without an update. A control that lives in one place is easier to maintain than one split across several systems.

## A short case study

A fictional shop with two payment terminals reviews its physical controls. The manager keeps the terminals behind the counter. At closing, staff compare each device with a reference photograph and record the serial number and result. One evening a staff member notices a plastic piece that does not match the photograph. The terminal is taken out of service, isolated, and reported. The vendor replaces it. The record shows the finding, the date, and the resolution.

The shop also keeps a visitor register for the back office. A delivery person signs in, is escorted to the receiving point, and signs out. A badge is returned. Old drives from a previous server are stored in a locked box until a destruction vendor collects them. The destruction certificate is filed with the inventory record.

At the assessment, the evidence is modest but complete. There is no camera system and no badge reader. The control relies on locked doors, a register, trained staff, and records. The assessor accepts the design because it fits the size of the site and produces evidence of operation. The lesson is that physical security is not defined by expensive equipment. It is defined by controlled access and recorded behaviour.

## Handling a suspected tamper event

A suspected tamper event should follow a short sequence. Stop using the device. Do not handle an added component. Photograph the device if policy allows. Isolate it from the network where possible. Notify the security coordinator and the provider. Preserve the terminal inventory record and the inspection history. Decide with the acquirer whether a forensic investigation is needed.

The organisation should have a replacement available so that payments can continue. Staff should know who to call. A rehearsal once a year keeps the sequence familiar. After the event, update the training material with what was learned. An event is a good test of the program, not only a crisis.

## Related requirements and notes

Requirement 7 covers logical access. Requirement 9 also connects to terminal device standards from the PCI SSC family, described in [[03-PCI-SSC-and-Related-Standards]]. See also [[08-Compensating-Controls-and-Customized-Approach]] for handling a constraint that prevents a control.

## References

- [PCI SSC Document Library](https://www.pcisecuritystandards.org/document_library/) — PCI Security Standards Council. Accessed 2026-11-27.
- [PCI Data Security Standard](https://www.pcisecuritystandards.org/standards/pci-dss/) — PCI Security Standards Council. Accessed 2026-11-27.
- [PCI PTS Point of Interaction](https://www.pcisecuritystandards.org/standards/pts-point-of-interaction-poi/) — PCI Security Standards Council. Accessed 2026-11-27.
- [NIST SP 800-53 Revision 5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [PCI SSC Glossary](https://www.pcisecuritystandards.org/glossary/) — PCI Security Standards Council. Accessed 2026-11-27.
