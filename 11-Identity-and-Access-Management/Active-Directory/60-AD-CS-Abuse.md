---
title: AD CS Abuse
module: Identity and Access Management
category: Active Directory - Attacks
difficulty: Advanced
tags:
  - active-directory
  - certificates
  - privilege-escalation
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - MITRE ATT&CK T1649
  - Microsoft AD CS
---

# AD CS Abuse

> [!info]+ Key idea
>
> AD CS abuse turns permissive certificate templates into authentication credentials. A template that lets a requester choose a privileged subject can produce a certificate that maps to a domain administrator.

## Introduction

Active Directory Certificate Services can issue certificates used for authentication. If a template is misconfigured, an ordinary user can request a certificate that identifies them as a privileged account. The certificate then acts as a credential for logon or service access.

These attacks are configuration abuses rather than software exploits. The certification authority behaves correctly according to the template. This makes them difficult to detect with signature-based tooling and important to understand through template review.

This note covers prerequisites, mechanism, protocol behavior, impact, indicators, detection sources, mitigations, incident response, and a safe lab exercise. It builds on [[52-AD-CS-Security]] and [[46-Protected-Users]].

> [!warning]+ Authorized lab only
>
> Practice only in an isolated Windows domain with a lab certification authority and synthetic accounts. Never enroll for certificates that map to real privileged identities.

## Prerequisites

1. An AD CS enterprise certification authority in the lab domain.
2. A certificate template with permissive settings, typically requester-supplied subject and broad enrollment rights.
3. A synthetic user with enrollment rights on that template.
4. An authentication mechanism that maps the certificate to a user account, such as smart card logon or certificate-based authentication.
5. Network access to the CA enrollment endpoint.

## Mechanism and Protocol Behavior

A certificate template controls how subject information is populated. When a template is configured to allow the subject in the request, the requester can supply any name. If enrollment rights are broad and the template includes client authentication or smart card logon extended key usage, a user can request a certificate whose subject is a privileged account.

The CA checks that the requester has Enroll rights on the template. It does not necessarily verify that the requester is entitled to act as the supplied subject. If issuance requirements are weak, the CA issues the certificate.

```mermaid
flowchart TD
    A["Template allows subject in request"] --> B["Broad group has Enroll rights"]
    B --> C["Attacker requests cert with privileged subject"]
    C --> D["CA issues certificate"]
    D --> E["Certificate maps to privileged account"]
    E --> F["Attacker authenticates as that account"]
```

The diagram shows the AD attack path from template misconfiguration to privileged authentication. Explain to a learner that each condition is a configuration choice. Removing any one of the dangerous conditions breaks the path.

### Common Template Patterns

- A template allowing the subject in the request with Client Authentication EKU and Enroll granted to Domain Users.
- A template with weak issuance requirements that permit an enrollment agent to request on behalf of another user.
- A template that uses a legacy cryptographic provider with weak keys.
- A template with a long validity period, giving a stolen certificate a long window.

## Impact

A successful abuse can yield domain administrator authentication. The attacker can access domain controllers or perform directory changes as the privileged identity. Because the certificate is a valid credential, logon events appear as normal certificate-based authentication. The attack can provide persistence for the certificate validity period.

## Indicators

- Issuance of a certificate with a subject that does not match the requester's account.
- Certificate requests from a user for a privileged account name.
- Enrollment activity on templates that are not normally used.
- A spike in certificate requests from one host or account.
- Changes to certificate template ACLs or settings.
- Certificate-based logons from hosts that do not normally use smart card or certificate authentication.
- Event 4768 or 4624 entries that show certificate-based authentication for an account with no corresponding interactive logon.

### Relevant Event Sources

- CA Security log events for certificate request and issuance.
- Directory change event 5136 for template modifications.
- Domain controller events for certificate-based logon.
- Client logs for certificate enrollment.

```powershell
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=5136} -MaxEvents 100 |
  Where-Object { $_.Message -match 'pKICertificateTemplate' } |
  Select-Object TimeCreated, Id, Message
```

Purpose: find template modification events on a lab domain controller. Prerequisites: directory service change auditing enabled. Expected output: event records with template distinguished names. Error handling: if no events appear, enable auditing. Limitation: message text varies; adjust the match string for your version.

## Detection Sources

1. Certification authority audit logs for request and issuance events, including requester and subject.
2. Directory service change events for template modifications and ACL changes.
3. Domain controller logon events with certificate-based authentication.
4. Microsoft Defender for Identity or equivalent sensors that model AD CS abuse, where licensed.
5. Endpoint process creation for enrollment tools on unexpected hosts.

> [!note]+ Baseline matters
>
> Build a baseline of normal templates, subjects, and requesters. Anomaly detection works only when you know what normal looks like. Mark approved exceptions for service accounts that legitimately enroll.

## Mitigations

1. Remove `Supply in the request` from templates that allow authentication.
2. Restrict Enroll rights to the smallest group that needs the template.
3. Require an enrollment agent signature or other issuance condition for sensitive templates.
4. Use short validity periods for authentication certificates.
5. Use strong cryptographic providers and key sizes.
6. Restrict access to CA management and web enrollment interfaces.
7. Monitor template changes and certificate issuance. See [[52-AD-CS-Security]].
8. Keep the enterprise CA in tier 0 and protect it like a domain controller. See [[51-Domain-Controller-Security]].

> [!important]+ Audit templates as combinations
>
> No single setting is always dangerous. Review subject control, enrollment rights, EKU, issuance requirements, and validity together. A safe setting in one template can be dangerous when combined with another.

## Incident Response

1. Identify the certificate and template involved from CA logs.
2. Revoke the certificate and confirm revocation checking reaches relying services.
3. Disable or restrict the template by removing Enroll rights.
4. Determine all certificates issued from the template and revoke those that are suspicious.
5. Review logons that used certificates from the template.
6. Check for template changes and identify the account that made them.
7. Investigate the requester host for further compromise.
8. Rotate any privileged account whose identity appeared in a malicious certificate.

## Safe Lab Exercise

Use an isolated domain with a lab enterprise CA. Create a template that allows the subject in the request, grants Enroll to a synthetic user group, and includes Client Authentication EKU. From a synthetic user, request a certificate with a synthetic privileged subject and observe that the CA issues it. Use the certificate for a lab authentication and review the resulting logon event. Enable directory auditing and observe event 5136 when the template is changed. Then harden the template by removing subject control and restricting Enroll rights. Confirm a new request is denied. Document each template setting that contributed to the abuse. Keep all certificate material inside the lab and never export private keys.

## Summary

AD CS abuse exploits permissive templates to obtain certificates that map to privileged accounts. The dangerous combination is requester-supplied subject, broad enrollment rights, and an authentication EKU. Impact can be domain administrator authentication. Detection uses CA logs, directory change events, and certificate-based logon events. Mitigation is careful template design, restricted enrollment, short validity, and monitoring of the tier 0 PKI.

## Advanced Operational Detail

Certificate abuse is configuration abuse. The CA issues what the template permits. Auditing therefore starts with template review and continues with issuance monitoring. A certificate that maps a privileged identity to an ordinary requester is the visible symptom of a template design problem.

### Detection Engineering Notes

Build detection around observable facts rather than assumptions. The following sources are useful in the isolated lab. For each one, collect a baseline first, then generate the lab activity and confirm the expected record appears. Record the exact event text you observe, because field names differ between Windows versions.

1. Review certification authority issuance events for subject and requester mismatches. Collect it centrally where possible and correlate it with the account and source host, not with the event alone.

2. Monitor event 5136 for changes to template objects and ACLs. Collect it centrally where possible and correlate it with the account and source host, not with the event alone.

3. Review certificate-based logon events on domain controllers. Collect it centrally where possible and correlate it with the account and source host, not with the event alone.

4. Collect client enrollment lifecycle logs from lab hosts. Collect it centrally where possible and correlate it with the account and source host, not with the event alone.

5. Build a baseline of templates and their normal requesters. Collect it centrally where possible and correlate it with the account and source host, not with the event alone.


### Incident Response Playbook

Use this playbook only in the lab. A real incident follows an approved organizational procedure with legal and communications involvement.

1. Identify the certificate and template involved. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.

2. Revoke the suspicious certificate and confirm revocation propagation. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.

3. Restrict or disable the template. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.

4. Determine all certificates issued from that template. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.

5. Review logons that used certificates from the template. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.

6. Rotate credentials for any affected privileged account. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.


### Common Mistakes and Misconceptions

- Reviewing a single setting instead of the full template combination.

- Granting enrollment rights to a broad group on an authentication template.

- Allowing long validity periods for authentication certificates.

- Assuming revocation is immediate everywhere.

- Storing private keys outside the lab.

- Ignoring the CA because it seems like infrastructure rather than identity.


### Additional Lab Exercises

#### Exercise 1

Create a deliberately permissive template in the lab and request a certificate with a synthetic privileged subject. Use only synthetic identities, keep captures inside the lab, and label any command output as illustrative unless you executed it yourself.

#### Exercise 2

Use the certificate for a lab authentication and review the logon event. Use only synthetic identities, keep captures inside the lab, and label any command output as illustrative unless you executed it yourself.

#### Exercise 3

Harden the template and confirm the same request is denied. Use only synthetic identities, keep captures inside the lab, and label any command output as illustrative unless you executed it yourself.


### Closing Perspective

The technique described in this note is one step in a chain. An attacker needs discovery, access, and a path to the target. Removing any one step breaks the chain. Defensive work is therefore layered: reduce what a low-privilege account can learn, protect credentials on endpoints, restrict where privileged identities can be used, and monitor for the anomalies that remain. Practice the entire chain in the lab so that the defensive controls are understood in context rather than as isolated settings.

## Consolidating Certificate Template Abuse

To finish this topic, consolidate what has been covered into a reusable mental model for AD CS abuse. The model has four parts: the mechanism, the evidence it leaves, the controls that stop it, and the recovery steps when it succeeds. Each part is useful on its own, but the value comes from moving between them during an investigation or a design review.

### Mechanism in Summary Form

The following statements capture the technical core. Read each one and explain it in your own words before moving on. If a statement cannot be explained clearly, return to the relevant section earlier in this note.

1. A template defines subject control, enrollment rights, EKU, issuance requirements, and validity.

2. Requester-supplied subject plus broad enrollment plus client authentication EKU is dangerous.

3. The CA issues certificates according to the template, so the attack is configuration abuse.

4. A malicious certificate can map a privileged identity to an ordinary requester.

5. Template changes are visible as directory changes.

6. Revocation and short validity limit the damage after detection.


### Evidence and Verification Checklist

Evidence is only useful when it is collected deliberately. The following checks turn the mechanism into observable facts. Run each one in the isolated lab, record what you see, and compare the result with the expected behavior described in this note. Do not assume a value from documentation alone; Windows versions differ in event text and field names.

1. Inventory templates and record enrollment rights and EKU values.

2. Find templates that allow the subject in the request.

3. Review CA issuance events for subject and requester mismatches.

4. Confirm event 5136 for template changes in the lab.

5. Verify revocation checking on a lab relying service.


### Response and Recovery Sequence

When the control fails, work in a fixed order. Preserve evidence first, because a cleanup action can overwrite the record that explains the incident. Identify the source and scope before removing access. Then restore configuration from a known baseline and verify that the system returns to the expected state. The sequence below is a teaching example; a real incident follows the organization's approved procedure.

1. Identify the certificate and template from CA logs.

2. Revoke the certificate and confirm revocation reaches relying services.

3. Restrict the template and review all certificates issued from it.

4. Review logons that used certificates from the template.

5. Rotate credentials for affected privileged accounts.


### The Transferable Lesson

Certificate abuse is a reminder that identity infrastructure is only as safe as its configuration. The CA does not distinguish a legitimate requester from an attacker when the template permits the request. Review templates as complete policies and monitor both changes and issuance.

Keep this model with the lab notes. Revisit it when studying related notes in this category, because the same four-part structure applies to most identity attacks and controls. The goal is not to memorize steps but to recognize the shape of a problem quickly and know which evidence to seek.

## Additional Worked Scenarios

The following scenarios apply the ideas in this note to small, complete problems. Each one uses the isolated lab and synthetic identities only. Work through them in order, because later scenarios build on the habits formed in earlier ones. Write down the evidence you collected and the decision you made; the written record is as valuable as the commands.

### Scenario 1: Permissive Template

Setup. A lab template allows requester-supplied subject and client authentication EKU. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Request a certificate with a synthetic privileged subject and use it for a lab logon. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. The certificate maps an ordinary requester to a privileged identity. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### Scenario 2: Issuance Evidence

Setup. CA logs are enabled before the request. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Identify the requester and subject in the issuance event. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. The mismatch is recorded in the CA log. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### Scenario 3: Template Change

Setup. Directory auditing is enabled on template objects. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Modify the template and locate event 5136. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. Configuration abuse is visible as a directory change. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### Scenario 4: Remediation

Setup. Enrollment rights are restricted and subject control removed. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Repeat the request and confirm denial. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. The combination of controls breaks the attack path. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### How to Use These Scenarios

After completing all scenarios for certificate abuse, write a one-page summary that answers four questions. What was the mechanism? What evidence revealed it? Which control prevented or limited it? What would you do first in an incident? If you cannot answer a question without looking back, revisit that part of the note. The purpose is fluency, not memorization.

## Study Questions with Guidance

Question one asks why a certificate can be more powerful than a password. The answer is that it is a portable credential that maps to an identity and can be used for authentication without a password. Question two asks why template combinations matter more than individual fields. The answer is that a field is dangerous only in combination with others, such as subject control plus broad enrollment plus client authentication. Question three asks why revocation must be verified. The answer is that a revoked certificate still works if relying services do not check revocation data.

For each question, point to the lab evidence that demonstrates the answer. Show the issued certificate's subject, the requester in the CA log, and the template change event. Then describe the control that would prevent the same result in a production environment.

## Reference Checklist

Keep the following artifacts as study evidence. The template inventory showing subject control and enrollment rights. The CA issuance event with requester and subject. The event 5136 record for the template modification. The denial result after hardening. These four artifacts cover cause, effect, detection, and remediation. Keep all certificate material inside the lab and delete private keys during cleanup.

## Final Consolidation

Template design is security policy. Review each template as a whole rather than as a list of independent fields. The dangerous pattern is consistent: requester control over the subject, enrollment rights granted broadly, and an extended key usage that permits authentication. Removing any one condition breaks the path.

Monitoring has two halves. Directory events reveal template changes; certification authority logs reveal issuance. A subject that does not match the requester is the visible symptom, but the cause is in the template. Investigate both halves before changing configuration.

After an incident, revoke the certificate, restrict the template, review all related issuance, and rotate affected identities in that order. Verify that revocation reaches relying services. Keep all certificate material inside the lab and never use real privileged identities in exercises.

## Closing Note

AD CS abuse succeeds when configuration grants more capability than the requester should have. Treat templates as identity policy, review them regularly, and monitor both changes and issuance. In the lab, the exercise is complete only when the abuse path is demonstrated and then broken by a documented hardening change.

## Last Reminder

Keep every exercise inside the isolated domain. Certificate material from a lab is still a credential, and the habit of handling it carefully is part of the learning objective.

## Final Reminder

Never share private keys or export certificate material from the lab. Review template combinations as a whole, since one permissive field is rarely dangerous alone but can complete an abuse path when combined with others.

## One More Check

Confirm the revocation status of the lab certificate after the exercise. A revoked certificate that still authenticates is a finding about the relying service, not about the CA.

## References

- [MITRE ATT&CK: Certificates T1649](https://attack.mitre.org/techniques/T1649/) — MITRE. Accessed 2026-11-27.
- [Microsoft: Active Directory Certificate Services](https://learn.microsoft.com/en-us/windows-server/identity/ad-cs/active-directory-certificate-services-overview) — Microsoft. Accessed 2026-11-27.
- [Microsoft: Certificate Templates](https://learn.microsoft.com/en-us/windows-server/identity/ad-cs/certificate-templates) — Microsoft. Accessed 2026-11-27.
- [Microsoft: AD CS Security](https://learn.microsoft.com/en-us/windows-server/identity/ad-cs/certificate-services-security) — Microsoft. Accessed 2026-11-27.
- [Microsoft: Audit Certification Services](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/audit-certification-services) — Microsoft. Accessed 2026-11-27.
- [CISA: Securing Active Directory](https://www.cisa.gov/resources-tools/resources/securing-active-directory) — CISA. Accessed 2026-11-27.
- [BloodHound Community Edition](https://bloodhound.specterops.io/) — SpecterOps. Accessed 2026-11-27.
