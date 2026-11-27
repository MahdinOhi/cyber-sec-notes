---
title: AD CS Security
module: Identity and Access Management
category: Active Directory - Security
difficulty: Advanced
tags:
  - active-directory
  - certificates
  - pki
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - Microsoft AD CS
  - MS-CERT
---

# AD CS Security

> [!info]+ Key idea
>
> Active Directory Certificate Services issues certificates that can grant authentication rights. A misconfigured certificate template can let an ordinary user obtain a certificate that impersonates a privileged identity, so templates and CA access are tier 0 concerns.

## Introduction

Active Directory Certificate Services, abbreviated AD CS, is Microsoft's public key infrastructure role. It issues X.509 certificates to users, computers, and services. Those certificates support smart card logon, code signing, secure email, web client authentication, and many other functions.

Because certificates can be used for authentication, AD CS is part of the identity plane. An attacker who can abuse a certificate template may obtain credentials that are as powerful as a domain administrator password. This note explains the architecture, the security model, and the configuration mistakes that lead to compromise. It builds on [[51-Domain-Controller-Security]] and connects to the attack note [[60-AD-CS-Abuse]].

> [!warning+] Tier 0 PKI
>
> Treat the enterprise certification authority and its templates as tier 0 assets. A flaw in a template can affect every user and computer in the forest.

## Architecture

### Certification Authority

A certification authority, abbreviated CA, issues certificates and signs them with its private key. In an AD CS deployment, a root CA may be offline and an issuing or subordinate CA stays online to serve requests. The enterprise CA integrates with Active Directory.

### Certificate Templates

A certificate template defines the settings for a class of certificate. It controls the subject name, validity period, key usage, extended key usage, cryptographic provider, enrollment rights, and issuance requirements. Templates are stored in the directory and replicated to domain controllers.

### Enrollment

A client requests a certificate from the CA. The request includes a public key and identifying information. The CA evaluates the request against the template, checks the requester's rights, and issues a certificate if all conditions are met.

```mermaid
flowchart TD
    A["Client requests certificate"] --> B["CA loads template from directory"]
    B --> C{"Requester has enrollment rights?"}
    C -->|no| D["Request denied"]
    C -->|yes| E{"Issuance requirements met?"}
    E -->|no| D
    E -->|yes| F["CA signs and issues certificate"]
    F --> G["Client stores certificate with private key"]
```

The diagram shows the enrollment flow. Explain to a learner that the template is the policy: if the template allows a dangerous combination, the CA will issue a dangerous certificate to anyone who meets its conditions.

## Why AD CS Is a High-Value Target

Certificates can provide authentication without a password. A certificate with client authentication extended key usage can be presented to services that map it to an account. If the certificate subject can be controlled by the requester, an attacker may obtain a certificate that maps to a privileged account.

Common abuse paths include the following.

- A template that allows the requester to supply the subject name. An ordinary user requests a certificate with a domain administrator subject and uses it for authentication.
- A template that grants enrollment rights to too broad a group.
- A template with dangerous extended key usage combined with weak issuance requirements.
- An CA whose private key is stored where an attacker can extract it.
- A web enrollment endpoint that is exposed and poorly protected.

## Key Template Settings

Subject name and subject alternative name, abbreviated SAN, are central. A template can either build the subject automatically from directory attributes or allow the requester to supply it. The setting `Supply in the request` is dangerous when combined with broad enrollment rights, because the requester can choose a privileged identity.

Enrollment rights decide who can request the certificate. Grant Enroll to the narrowest group that needs it.

Issuance requirements add approval steps. A template can require an authorized signature or an enrollment agent. These controls raise the cost of abuse but add operational complexity.

Extended key usage, abbreviated EKU, defines what the certificate may be used for. Client Authentication EKU allows the certificate to be used for authentication. Code Signing EKU allows signing code. Any EKU that grants identity or code execution capability deserves careful review.

Certificate validity period should be short for authentication certificates. A long-lived certificate gives an attacker a long window if it is stolen.

Cryptographic settings matter. Use strong key sizes and modern providers. Avoid legacy cryptographic service providers.

> [!important]+ Review the combination, not one setting
>
> A setting may be safe alone and dangerous in combination. Broad enrollment rights plus requester-supplied subject plus Client Authentication EKU is a classic dangerous combination. Audit templates as whole policies.

## Auditing Templates

### Listing Templates with Enrollment Rights

```powershell
Get-ADObject -Filter {objectClass -eq 'pKICertificateTemplate'} -Properties * |
  Select-Object Name, msPKI-Enrollment-Server, msPKI-Certificate-Name-Flag, msPKI-Key-Usage
```

Purpose: list certificate templates in the lab directory. Prerequisites: domain read rights and the Active Directory module. Expected output: a table of template names and attributes. Use this as an inventory starting point. Common error: the attribute names differ across versions; inspect one template with `Get-ADObject -Identity` if needed. Limitation: this does not show the ACL; review the ACL separately.

### Checking a Template ACL

```powershell
$dn = (Get-ADObject -Filter {Name -eq 'LAB User Auth'}).DistinguishedName
(Get-Acl "AD:$dn").Access |
  Select-Object IdentityReference, ActiveDirectoryRights
```

Purpose: show who can modify or enroll in a lab template. Prerequisites: read rights. Expected output: a table of trustees and rights. Look for broad groups with `GenericAll` or `Write` on the template. Enrollment rights are often held by groups such as Domain Users in default configurations; verify whether that is intended.

### Finding Dangerous Subject Settings

```powershell
Get-ADObject -Filter {objectClass -eq 'pKICertificateTemplate'} -Properties msPKI-Certificate-Name-Flag |
  Where-Object { $_.'msPKI-Certificate-Name-Flag' -match 'SUPPLY_SUBJECT_IN_REQ' } |
  Select-Object Name
```

Purpose: identify lab templates that allow the subject to be supplied in the request. Prerequisites: domain read rights. Expected output: a list of template names. Investigate each result for enrollment rights and EKU. The flag name shown is a conceptual label; confirm the exact numeric flag value in Microsoft documentation for your version before relying on a filter.

## Hardening AD CS

1. Inventory all templates and CA servers in the forest.
2. Remove enrollment rights from broad groups where not required.
3. Avoid `Supply in the request` for templates that allow authentication.
4. Combine dangerous settings only with issuance requirements such as an enrollment agent signature.
5. Restrict access to CA management interfaces and web enrollment.
6. Store the CA private key on a hardware security module where the threat model requires it.
7. Keep the offline root CA truly offline and protected.
8. Monitor template changes and certificate issuance events.
9. Disable weak cryptographic providers and enforce strong key lengths.
10. Review certificate auto-enrollment scope.

## Monitoring AD CS

Enable auditing on the CA and in the directory. Useful sources include the following.

- Security log on the CA for certificate service requests and issuance.
- The `Microsoft-Windows-CertificateServicesClient-Lifecycle-System/Operational` log on clients.
- Directory change event 5136 for template modifications.
- CA audit events for issuance, denial, and template changes.
- Microsoft Defender for Identity or equivalent sensors where licensed, for AD CS abuse detection.

Alert on the following.

1. A new template created or an existing template modified.
2. Enrollment rights granted to an unexpected group.
3. Issuance of a certificate with a privileged subject to an unexpected requester.
4. A spike in certificate requests from a single host.
5. Access to the CA private key or backup.

## Relationship to Other Controls

AD CS sits inside the tier 0 boundary. It interacts with the following.

- Tiered administration, because PKI is identity infrastructure. See [[45-Tiered-Administration]].
- Protected Users, because certificate mapping can bypass some password-based controls. See [[46-Protected-Users]].
- Domain controller hardening, because enterprise CAs often run on or near domain controllers. See [[51-Domain-Controller-Security]].
- Attack techniques described in [[60-AD-CS-Abuse]].

## Incident Response

If certificate abuse is suspected, identify the certificate and its template, determine who requested it, and revoke it. Take the template offline by removing enrollment rights or disabling it. Review other certificates issued from the same template. Check for directory changes to the template and for CA access by unexpected accounts. Determine whether the certificate was used for authentication by reviewing logon events that show certificate-based authentication. Preserve CA logs and directory change logs before making changes.

> [!note]+ Revocation propagation
>
> Revoking a certificate does not immediately stop all uses. Check revocation checking configuration and short validity periods as part of recovery planning.

## Safe Lab Exercise

Build an isolated domain with a lab enterprise CA and two synthetic templates: a safe template that builds the subject from directory attributes and a deliberately dangerous copy that allows the subject in the request. Grant Enroll to a synthetic user group on both. Request a certificate from each and observe the resulting subject and EKU. Review directory event 5136 when the template is modified. Create a detection query that lists changes to template ACLs. Then harden the dangerous template by removing broad enrollment rights and requiring an issuance condition, and confirm an ordinary user can no longer obtain the certificate. Use only synthetic accounts and keep all certificate material inside the lab. Do not export or share private keys.

## Summary

AD CS issues certificates that can grant authentication rights, making it a tier 0 service. Security depends on the template: subject control, enrollment rights, issuance requirements, EKU, validity, and cryptography combine to decide who can obtain a powerful certificate. Inventory templates, restrict enrollment, avoid requester-supplied subjects for authentication certificates, monitor changes and issuance, and respond by revoking certificates and disabling dangerous templates.

## Advanced Operational Detail

A certification authority is an identity issuer. Treat template configuration as code that grants capability. Review every template as a combination of subject control, enrollment rights, extended key usage, issuance requirements, and validity. A change to any one of those fields can alter who can obtain a powerful certificate.

### Detection Engineering Notes

Build detection around observable facts rather than assumptions. The following sources are useful in the isolated lab. For each one, collect a baseline first, then generate the lab activity and confirm the expected record appears. Record the exact event text you observe, because field names differ between Windows versions.

1. Enable certification authority auditing and review request and issuance events. Collect it centrally where possible and correlate it with the account and source host, not with the event alone.

2. Monitor event 5136 for changes to certificate template objects and their ACLs. Collect it centrally where possible and correlate it with the account and source host, not with the event alone.

3. Review certificate-based logon events on domain controllers for unexpected subjects. Collect it centrally where possible and correlate it with the account and source host, not with the event alone.

4. Inventory client lifecycle logs for enrollment activity from unusual hosts. Collect it centrally where possible and correlate it with the account and source host, not with the event alone.

5. Use a licensed identity threat detection product in production where available; in the lab, rely on the native logs. Collect it centrally where possible and correlate it with the account and source host, not with the event alone.


### Incident Response Playbook

Use this playbook only in the lab. A real incident follows an approved organizational procedure with legal and communications involvement.

1. Identify the certificate and template from the certification authority logs. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.

2. Revoke the certificate and confirm revocation checking reaches relying services. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.

3. Disable or restrict the template by removing enrollment rights. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.

4. Determine all certificates issued from the same template. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.

5. Review logons that used certificates from the template. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.

6. Rotate credentials for any privileged account whose identity appeared in a malicious certificate. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.


### Common Mistakes and Misconceptions

- Reviewing one template setting without considering the others.

- Granting Enroll to Domain Users on a template that allows authentication.

- Leaving the subject supplied by the requester on an authentication template.

- Using long validity periods for authentication certificates.

- Storing the CA private key where an administrator can export it casually.

- Assuming revocation is instantaneous across all relying services.


### Additional Lab Exercises

#### Exercise 1

Create a lab template with requester-supplied subject and weak enrollment rights, then request a certificate with a synthetic privileged subject. Use only synthetic identities, keep captures inside the lab, and label any command output as illustrative unless you executed it yourself.

#### Exercise 2

Harden the template and confirm the same request is denied. Use only synthetic identities, keep captures inside the lab, and label any command output as illustrative unless you executed it yourself.

#### Exercise 3

Review event 5136 for the template change and document each field that contributed to the abuse. Use only synthetic identities, keep captures inside the lab, and label any command output as illustrative unless you executed it yourself.


### Closing Perspective

The technique described in this note is one step in a chain. An attacker needs discovery, access, and a path to the target. Removing any one step breaks the chain. Defensive work is therefore layered: reduce what a low-privilege account can learn, protect credentials on endpoints, restrict where privileged identities can be used, and monitor for the anomalies that remain. Practice the entire chain in the lab so that the defensive controls are understood in context rather than as isolated settings.

## Consolidating PKI Security

To finish this topic, consolidate what has been covered into a reusable mental model for AD CS security. The model has four parts: the mechanism, the evidence it leaves, the controls that stop it, and the recovery steps when it succeeds. Each part is useful on its own, but the value comes from moving between them during an investigation or a design review.

### Mechanism in Summary Form

The following statements capture the technical core. Read each one and explain it in your own words before moving on. If a statement cannot be explained clearly, return to the relevant section earlier in this note.

1. A certification authority issues credentials, so it belongs in tier 0.

2. A template is a policy that combines subject control, enrollment rights, EKU, issuance requirements, and validity.

3. Requester-supplied subject combined with broad enrollment and client authentication EKU is dangerous.

4. Short validity periods limit the window for a stolen certificate.

5. Template changes are directory changes and can be monitored through event 5136.

6. Revocation must reach relying services to be effective.


### Evidence and Verification Checklist

Evidence is only useful when it is collected deliberately. The following checks turn the mechanism into observable facts. Run each one in the isolated lab, record what you see, and compare the result with the expected behavior described in this note. Do not assume a value from documentation alone; Windows versions differ in event text and field names.

1. Inventory templates and record their enrollment rights and EKU values.

2. Find templates that allow the subject in the request.

3. Review CA issuance events for subject and requester mismatches.

4. Confirm event 5136 fires when a lab template is modified.

5. Verify revocation checking on a lab relying service.


### Response and Recovery Sequence

When the control fails, work in a fixed order. Preserve evidence first, because a cleanup action can overwrite the record that explains the incident. Identify the source and scope before removing access. Then restore configuration from a known baseline and verify that the system returns to the expected state. The sequence below is a teaching example; a real incident follows the organization's approved procedure.

1. Identify the certificate and template from CA logs.

2. Revoke the certificate and verify revocation propagation.

3. Restrict the template and review all certificates issued from it.

4. Review logons that used the certificate.

5. Rotate credentials for any affected privileged identity.


### The Transferable Lesson

PKI abuse is configuration abuse. The CA follows the template, so the security review must focus on template design. Treat every issuance-capable setting as a grant of identity, and monitor both template changes and issuance patterns.

Keep this model with the lab notes. Revisit it when studying related notes in this category, because the same four-part structure applies to most identity attacks and controls. The goal is not to memorize steps but to recognize the shape of a problem quickly and know which evidence to seek.

## Additional Worked Scenarios

The following scenarios apply the ideas in this note to small, complete problems. Each one uses the isolated lab and synthetic identities only. Work through them in order, because later scenarios build on the habits formed in earlier ones. Write down the evidence you collected and the decision you made; the written record is as valuable as the commands.

### Scenario 1: Dangerous Template

Setup. A template allows requester-supplied subject and broad enrollment. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Request a certificate with a synthetic privileged subject and observe issuance. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. The CA follows the template; the design is the vulnerability. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### Scenario 2: Hardened Template

Setup. The same template is hardened by removing subject control. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Repeat the request and confirm denial. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. Removing one dangerous condition breaks the abuse path. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### Scenario 3: Change Monitoring

Setup. Directory auditing is enabled for template objects. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Modify a template in the lab and find event 5136 with the subject account. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. Template changes are detectable directory changes. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### Scenario 4: Revocation Test

Setup. A lab certificate is revoked. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Check whether a relying service honors the revocation. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. Revocation is only useful when it reaches the services that validate certificates. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### How to Use These Scenarios

After completing all scenarios for AD CS security, write a one-page summary that answers four questions. What was the mechanism? What evidence revealed it? Which control prevented or limited it? What would you do first in an incident? If you cannot answer a question without looking back, revisit that part of the note. The purpose is fluency, not memorization.

## Final Consolidation

Certificate services sit at the intersection of cryptography and identity. A review that checks only the CA server configuration misses the templates, which are the actual policy that decides who receives a usable credential. Keep a template inventory with fields for subject control, enrollment rights, EKU, issuance requirements, validity, and cryptography. Review it on a fixed schedule and after every change.

In an incident, the order of actions matters. Identify the certificate and the template first, revoke the certificate second, restrict the template third, and rotate affected identities last. Cleaning identities before the template leaves the issuance path open. Verify that revocation reaches the services that rely on the certificates, because a revocation list that is not checked provides no protection.

Practice both the abuse and the defense in the lab with synthetic accounts. Never export or share private keys, and never enroll a certificate that maps to a real privileged identity outside the lab.

## References

- [Microsoft: Active Directory Certificate Services](https://learn.microsoft.com/en-us/windows-server/identity/ad-cs/active-directory-certificate-services-overview) — Microsoft. Accessed 2026-11-27.
- [Microsoft: Certificate Templates](https://learn.microsoft.com/en-us/windows-server/identity/ad-cs/certificate-templates) — Microsoft. Accessed 2026-11-27.
- [Microsoft: AD CS Security Considerations](https://learn.microsoft.com/en-us/windows-server/identity/ad-cs/certificate-services-security) — Microsoft. Accessed 2026-11-27.
- [MS-CERT: Certificate Template Extensions](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-cert/) — Microsoft. Accessed 2026-11-27.
- [Microsoft: Auditing Certification Authority](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/audit-certification-services) — Microsoft. Accessed 2026-11-27.
- [MITRE ATT&CK: AD CS Abuse](https://attack.mitre.org/techniques/T1649/) — MITRE. Accessed 2026-11-27.
- [CISA: Securing Active Directory](https://www.cisa.gov/resources-tools/resources/securing-active-directory) — CISA. Accessed 2026-11-27.
