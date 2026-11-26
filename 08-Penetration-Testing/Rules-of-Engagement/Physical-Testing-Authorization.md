---
title: Physical Testing Authorization
aliases:
  - Physical Security Test Authorization
  - Premises Testing Rules
tags:
  - penetration-testing
  - rules-of-engagement
  - physical-security
  - authorization
type: concept
category: Core Rules of Engagement
difficulty: advanced
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Physical Testing Authorization

> [!info]+ Key idea
>
> Physical testing enters real premises and touches real people and property. It requires separate written authorization that names the site, the areas, the techniques, the times, and the people who may be affected. A network test permission never covers entry to a building.

> [!warning]+ Authorization boundary
>
> Never enter a real facility, tailgate an employee, or handle real access badges without separate written approval. Practice only in a controlled lab that represents a doorway or a reception area.

---

## Why Physical Testing Is a Separate Category

A network test happens through cables and radio signals. A physical test happens in a place where people work. The consequences are different. Entering a building without permission is trespass in many jurisdictions. Following an employee through a door is a security test to the tester and an intrusion to the employee. Placing a device in a meeting room can be seen as planting surveillance equipment. Taking a document from a bin can be theft even when the document is discarded.

Physical safety is also at stake. A tester who moves through a facility without notice may be challenged by security staff or police. A fire door held open can violate safety rules. A test in an industrial area can expose the tester and others to hazards. The authorization therefore includes safety arrangements, a contact who can confirm the test to guards, and a stop procedure that works when the tester cannot use a phone.

Because of these factors, physical testing is governed by a separate document. It does not sit inside a normal penetration test authorization except as a reference. The document names the site, the specific areas, the techniques, the times, the participants, and the safety plan. It is reviewed by legal, facilities, and human resources functions before anyone attempts entry.

---

## Fundamentals: Forms of Physical Testing

### Common techniques

| Technique | Description | Main risk |
|---|---|---|
| Tailgating | Following a person through a controlled door | Confrontation and trespass |
| Badge testing | Using or imitating an access credential | Theft and impersonation issues |
| Lock assessment | Examining a lock without forcing it | Property damage and trespass |
| Observation | Watching a reception or loading area | Privacy and suspicious behavior |
| Waste review | Examining discarded material | Exposure of personal or confidential data |
| Device placement | Leaving a test device in an area | Surveillance concerns |
| Social pretext at a desk | Asking staff for information in person | Human harm and workplace policy |

The table shows why each technique needs explicit approval. A tester cannot assume that permission for observation includes permission for waste review. Each row is a separate activity with its own boundary.

### What the authorization must name

A physical test authorization contains the following elements.

1. Legal names of the client and testing organization.
2. The exact site, including street address and the specific buildings or floors.
3. The areas that are in scope and the areas that are excluded.
4. The techniques permitted, named one by one.
5. The dates, times, and time zone.
6. The identities of the testers, with photographs where the site requires it.
7. A site contact who can confirm the test to guards and reception staff.
8. A safety contact and an emergency procedure.
9. Rules for evidence collection and data handling.
10. Rules for interaction with employees, including what to say if challenged.
11. The stop condition and who can invoke it.
12. The cleanup and restoration plan.

A document that says physical testing is permitted is not usable. The site and the areas must be precise.

---

## Core Theory: Premises as Shared Spaces

### Ownership and control

A building may be owned by one organization, leased by another, and managed by a third. A data center may host many customers in separate cages. An office may share a lobby with other tenants. Permission from one party does not cover the others. The tester identifies who controls each area and obtains permission from that party.

This is the same layered ownership problem seen in [[Third-Party-Infrastructure]], but with physical consequences. A tester who enters a shared lobby is in an area controlled by the building manager. Testing a tenant's office door is a different permission. Testing the building's main entrance is a third. The authorization names each layer.

### Safety and emergency access

Physical tests must not impede safety. Fire exits, emergency routes, and alarm systems are not test targets. A tester must not prop open a fire door or disable an alarm. The site contact confirms the safety rules before the test. The tester carries identification and knows how to respond if an alarm sounds or an evacuation begins.

Emergency services are another concern. A tester who is found in a restricted area may be reported to police. The site contact must be available to confirm the test quickly. The tester carries a copy of the authorization, or at least an identifier and a phone number that guards can verify. A test with no verification path is unsafe. The tester carries the authorization identifier and the contact number on paper, because a phone battery can fail at the wrong moment.

### Employee experience

Employees who encounter a physical tester may be confused or alarmed. The authorization defines how the tester interacts. A common rule is that the tester identifies themselves immediately if challenged and shows the site contact's details. The tester does not lie to an employee unless the authorization explicitly permits a pretext and legal has approved it. Even then, the deception ends quickly and is followed by a debrief.

---

## Technical Internals: Building a Physical Test Plan

### Site and area definition

Areas are named precisely. Ground floor reception, third floor server room corridor, and loading bay are clear. Entire building is not. Exclusions should include safety systems, other tenants' spaces, and areas with hazardous equipment. A floor plan marked with included and excluded zones is useful, but it is sensitive and must be handled under the data rules. FIRST TLP version 2.0 labels apply. A floor plan is commonly amber or amber plus strict.

### Timing

Physical tests often happen outside normal hours to reduce encounters with staff. That choice has its own risk. A tester alone at night has less support if something goes wrong. The authorization states the times and requires a check-in schedule. A buddy system or a control room contact is common. The test window rules from [[Testing-Windows-and-Scheduling]] apply with the additional safety layer.

### Props and devices

Any prop or device used in the test is listed. A test badge must be clearly marked as a test credential. A simulated device must not transmit on real frequencies that could interfere with systems. A lock picking tool must be used only on locks the client owns and has approved. Nothing is left behind without a documented plan for removal.

### Evidence

Evidence is limited to what supports the finding. A photograph of a door that was left open is enough. A photograph that captures employees or personal documents is not acceptable unless specifically approved and handled under privacy rules. The tester records the time, the location, and the observation. [[Evidence-Management-ROE]] covers storage and labels. A written note is often stronger than a poor photograph because it avoids privacy problems entirely.

---

## Mermaid: Physical Test Authorization Flow

The diagram shows the gates before a physical activity begins.

```mermaid
flowchart TD
  A["Proposed physical activity"] --> B{"Separate written authorization"}
  B -->|No| C["Do not proceed"]
  B -->|Yes| D{"Site and areas named"}
  D -->|No| C
  D -->|Yes| E{"All area owners consent"}
  E -->|No| C
  E -->|Yes| F{"Safety plan approved"}
  F -->|No| C
  F -->|Yes| G{"Site contact reachable"}
  G -->|No| C
  G -->|Yes| H{"Testers named and identified"}
  H -->|No| C
  H -->|Yes| I{"Conduct within limits"}
  I --> J{"Challenge or alarm occurs"}
  J -->|Yes| K["Identify self and follow stop plan"]
  J -->|No| L["Record observation and continue"]
```

The safety and contact gates are unique to physical work. A technical test can pause if a contact is unreachable. A physical test should not begin in that condition.

---

## Legal and Regulatory Context

Trespass law applies to entry onto premises without permission. Burglary and related offenses can apply even when nothing is taken, depending on the jurisdiction and intent. Impersonation law can apply to the use of badges or identities. Privacy law and recording law apply to photographs, audio, and observation of people. Employment law applies to any interaction with staff.

The client's authorization does not automatically remove these risks. A property manager or a different tenant may still complain. A tester should confirm with the client's legal team which laws apply at the site. The tester follows the stricter rule. If local law requires consent for recording, the tester does not record.

### Insurance and indemnity

Professional testing agreements usually address liability. Physical testing can increase it. The tester confirms that insurance covers the activity and that the contract addresses accidental damage. This is not a technical concern, but it belongs in the planning stage because it can change whether the test proceeds. The tester does not sign away basic safety duties through a contract clause.

---

## Detailed Site Assessment

Before the authorization is written, the client and tester conduct a site assessment. This is a planning activity, not a test. It identifies the layers of control and the people who manage them.

### Areas to assess

- Perimeter boundaries such as fences, gates, and external doors.
- Reception and visitor management, including sign in procedures and badge issuance.
- Controlled doors, card readers, and locks on the floors in scope.
- Server rooms, network closets, and other restricted areas.
- Loading bays, waste storage, and delivery points.
- Shared areas such as lobbies, elevators, and parking structures.
- Safety systems including fire exits, alarms, and evacuation routes.
- Camera coverage and monitoring arrangements.
- Security staff posts and response procedures.

For each area, the assessment records the owner, the control in place, the observation that would demonstrate a weakness, and the permission needed. Areas owned by other parties are marked excluded. Safety systems are always excluded from manipulation.

### People to identify

The assessment names the people who will be involved. This includes the site contact, the safety contact, the security manager, the facilities manager, and the person who can confirm the test to police if needed. The tester records phone numbers in the communication plan under the agreed classification. A physical authorization with no reachable contact is not usable. Each contact is confirmed before the activity, not assumed from a previous engagement.

The assessment also identifies employees who are excluded from interaction. This may include staff on leave, staff with specific medical or safety needs, and members of human resources or legal who should not be drawn into a test. The target group for any in person pretext is defined here.

### Recording the assessment

The assessment is recorded under the data rules. A floor plan may be sensitive. FIRST Traffic Light Protocol version 2.0 provides labels. Red restricts information to named individuals. Amber restricts sharing to need to know within the organization and its clients. Amber plus strict restricts it to the organization. Green allows community sharing. Clear allows public release. Site diagrams are commonly amber plus strict because they reveal internal layouts. The tester does not include them in a general report. Access to the assessment record is limited to named people.

---

## Detailed Technique Boundaries

Each technique needs a written boundary. The following examples show how to express them.

### Observation

Observation is permitted from public or approved positions within the listed area. The tester records only what can be seen without interacting with people. Long term observation is limited by the authorization. Photographs are taken only when the documentation states that they are allowed and when no person or personal document appears in frame.

### Tailgating

Tailgating is permitted only if the authorization explicitly names it and the site agrees to the risk. A tester never physically blocks a door or forces entry. If a person holds a door open, the tester follows only within the approved area and identifies themselves if challenged. Many organizations exclude tailgating entirely because of the safety and trust implications. The tester accepts that exclusion without argument.

### Credential testing

A test badge is issued by the client and clearly marked. The tester does not use a real employee badge or copy one without explicit permission. A credential test ends at the reader. The tester does not use a successful read to access areas beyond the approved list. This is the physical equivalent of demonstrating access without expanding access.

### Waste review

Waste review is permitted only for containers located in the listed area and designated by the client. The tester does not remove material from the site without a documented plan. Anything collected is handled as confidential data and returned or destroyed on the schedule in the authorization. Waste review frequently exposes personal data, so the tester records categories rather than content wherever possible.

### Device placement

A test device is approved by name and purpose. It does not transmit on operational frequencies, record audio where consent is required, or remain after the exercise. The site contact tracks its location. The tester confirms removal before leaving. If a device cannot be recovered, that is an incident and is reported immediately.

---

## Operational Checklist

1. Confirm the separate authorization is signed and current.
2. Confirm the site and areas against the written list.
3. Confirm every technique against the allowed list.
4. Confirm the time and the check in schedule.
5. Confirm the site contact and safety contact are reachable.
6. Confirm tester identities and any required credentials.
7. Confirm that safety systems are excluded.
8. Confirm evidence rules and data labels.
9. Conduct the activity within the listed areas.
10. Stop and identify on any challenge or alarm.
11. Restore the area and remove all test items.
12. Record observations and deviations.

The list is short enough to use on site. It converts the authorization into behavior under pressure.

---

## Review and Improvement

After the exercise, compare the activity record with the authorization. Did the tester remain inside the listed areas? Was every technique on the allowed list? Did any evidence capture too much? Did the site contact respond quickly? The answers are recorded and used for the next engagement. A deviation is reported even when no harm occurred.

A common improvement is to narrow the area list. A test that covers one floor usually produces better observations than one that covers a whole building. Another improvement is a shorter check in interval. A tester who checks in every fifteen minutes is easier to locate if something goes wrong. A third improvement is a pre written statement for challenges. The tester can show it to a guard or receptionist without improvising.

### Lessons for the lab

A lab with a single interior door can model most of this discipline. Write an authorization, assign a site contact, practice the challenge response, capture a written observation, and restore the room. Then review the exercise as if it happened in a real facility. The absence of real consequences makes it easier to focus on the process.

---

## Worked Scenarios

### Scenario one: the shared lobby

A client authorizes testing of its office floor. The tester arrives at the building lobby, which is managed by a different company. The tester does not test the lobby entrance because it is outside the client's control. The test begins at the office floor door, which is listed. This respects the layered ownership rule.

### Scenario two: the challenged tester

A receptionist challenges the tester. The tester stops, identifies themselves, and calls the named site contact. The contact confirms the test. The receptionist is informed and the activity continues or ends according to the plan. The event is recorded. This is the correct handling of a routine challenge.

### Scenario three: the fire door

The tester finds a fire door that is propped open. This could be a security finding, but the tester must not close it as part of the test because that could interfere with safety arrangements. The tester records the observation and reports it to the site contact. Facilities staff decide what to do.

### Scenario four: the photographed document

A tester photographs a desk to show that documents are left unattended. The photograph includes a page with personal data. The tester deletes the photograph, records the observation in words instead, and reports the data capture as a near miss. Privacy protection takes priority over evidence quality.

---

## Five Depth Levels Applied to Physical Testing

1. Fundamentals. Physical testing needs separate authorization because it involves premises and people.
2. Core theory. Shared ownership, safety, and employee experience create duties beyond technical scope.
3. Technical internals. The document names sites, areas, techniques, times, identities, contacts, evidence rules, and cleanup.
4. Practical implementation. Verify every gate, carry identification, check in, stop on challenge, and capture minimal evidence.
5. Advanced practice. Programs use dedicated control rooms, pre-issued test credentials, safety officers, and formal debriefs.

---

## Practical Implementation in an Authorized Lab

### Exercise: model a doorway in a lab

1. Create a controlled area in a lab using a room with a door you own.
2. Write a physical test authorization naming the room, the door, the technique, and the time.
3. Assign one person as the site contact and one as the tester.
4. Place a clearly marked test badge in the lab.
5. The tester attempts the approved activity while a supervisor observes.
6. The supervisor challenges the tester at a chosen moment.
7. The tester identifies themselves and calls the site contact.
8. Record the observation and the response.
9. Restore the room and remove all test items.
10. Review what would have gone wrong in a real facility.

### Illustrative authorization extract

The following is fictional and contains no real site data.

```text
Site: Lab room A, isolated training area
In scope: the single interior door of Lab room A
Excluded: all other rooms, all exterior doors, all safety equipment
Technique: observation of door closure only
Time: 2026-11-26 14:00 to 14:30 local
Tester: named lab participant
Site contact: named lab supervisor
Stop condition: any challenge from the supervisor
Evidence: written note only, no photographs of people
```

This extract shows the level of detail required. A real authorization adds legal names, insurance confirmation, and provider or property owner consent.

### Troubleshooting

- A person challenges the tester. Stop, identify, and contact the site contact.
- An alarm sounds. Stop and follow the site's safety procedure.
- The site contact is unreachable. Do not begin, or stop if already underway.
- Evidence captures a person or personal data. Delete it and record the observation in words.
- A prop or device cannot be removed. Report it immediately and do not leave the site until resolved.

---

## Advanced Practice: Physical Programs

Mature organizations run physical assessments as part of a broader red team program. A control room coordinates the activity. Testers carry pre-issued credentials marked as test items. The site contact and a safety officer are available throughout. Check-in times are frequent. Rules of engagement include explicit stop signals that work without a phone, such as a coded phrase. The program reviews each exercise and updates the authorization template.

These programs also separate demonstration from expansion. A tester who gets through one door records that fact. The tester does not then roam the building. Expanding to a second area requires a written change and a new safety assessment. This is the same principle as in post-exploitation work: demonstrate access without expanding it. A tester who reaches one room and then explores the next floor has crossed a boundary even if both floors belong to the same company.

### Coordination with defenders

The security team may be briefed in advance or may be left unaware to measure response. Both choices are valid, but they must be written in the authorization. If defenders are unaware, a verified stop path is even more important. The tester must be able to end the exercise quickly if a real incident occurs. Detection and remediation remain part of the exercise. [[Incident-Handling-During-Testing]] covers the response side.

---

## Review and Improvement

After the exercise, review every gate. Was the area list accurate? Did the site contact respond quickly? Did any evidence capture too much? Was the stop condition used? The answers feed the next authorization. A challenge that was handled well is a positive observation. A challenge that escalated shows a gap in the communication plan.

### Lessons for the lab

A lab exercise should always end with the area restored and all test items removed. Practice the challenge response until it is automatic. The tester should be able to identify themselves, name the site contact, and stop without hesitation. This is the physical equivalent of the emergency stop procedure in technical testing.

---

## Defensive Relevance and Detection

A physical test measures controls that software cannot. It shows whether staff challenge strangers, whether doors close properly, and whether guards respond to an unusual event. The tester records which observations were detected and how quickly. The client uses this to improve training and facilities. Any observation that involved an employee is discussed with the site contact before it appears in a report.

The tester must not evade monitoring or hide the activity from safety staff. Doing so destroys the measurement and may breach the rules. Detection and remediation belong in the exercise. [[Communication-and-Escalation]] explains the contact structure that makes it safe.

---

## Common Mistakes and Misconceptions

- Treating a building pass as permission to test the building.
- Testing an area owned by a different tenant.
- Propping open a fire door or disabling an alarm.
- Photographing people or documents without approval.
- Entering without a reachable site contact.
- Continuing after a challenge instead of identifying yourself.
- Leaving a test device behind without a removal plan.
- Assuming that verbal permission from a guard is sufficient.
- Treating a general building access pass as approval for a physical assessment.
- Testing a camera or alarm as if it were an ordinary network service.
- Leaving a marked test badge behind because it seemed harmless.

---

## Summary

Physical testing requires separate written authorization that names the site, areas, techniques, times, testers, contacts, safety rules, evidence limits, and cleanup. Shared ownership and safety duties constrain every action. Stop on a challenge or alarm, capture minimal evidence, and restore the area. A lab with a single door can teach the discipline safely. Related rules are in [[Social-Engineering-Authorization]] and [[Emergency-Stop-Procedures]]. The physical boundary is the most visible one, so a tester who respects it builds trust that carries into every other part of the engagement. Identify yourself on challenge, restore the area, and remove every test item before leaving. A test that ends with a room changed or a badge behind has not ended cleanly.

## Related Notes

- [[Social-Engineering-Authorization]]
- [[Testing-Boundaries]]
- [[Evidence-Management-ROE]]
- [[Emergency-Stop-Procedures]]
- [[Data-Handling-and-Privacy]]

## References

- [Technical Guide to Information Security Testing and Assessment, NIST SP 800-115](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. September 2008. Accessed 2026-11-26.
- [NIST SP 800-53 Revision 5 — Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST. Accessed 2026-11-26.
- [ISO/IEC 27001 — Information Security Management Systems](https://www.iso.org/standard/27001) — ISO. Accessed 2026-11-26.
- [Traffic Light Protocol version 2.0](https://www.first.org/tlp/) — FIRST. August 2022. Accessed 2026-11-26.
- [Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework) — NIST. February 2024. Accessed 2026-11-26.
