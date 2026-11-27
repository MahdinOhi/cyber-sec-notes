---
title: Requirement 2 — Secure Configurations
module: Security Standards and Frameworks
category: PCI DSS
difficulty: Intermediate
tags:
  - pci-dss
  - requirement-2
  - hardening
  - configuration
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - PCI DSS v4.0.1 document library
---

# Requirement 2 — Secure Configurations

Requirement 2 asks the organization to configure every system component securely. A network boundary can be perfect and still fail if a server inside it has a default password, an unnecessary service, or a weak encryption setting. This note explains the objective, the risk, the technical expectations, and the evidence that supports an assessment. Normative requirement text and testing procedure identifiers are not reproduced.

> [!info]+ Key idea
>
> Secure configuration means that systems start from a known secure baseline, that exceptions are justified, and that drift is detected. A configuration standard without enforcement is only a document.

## Objective

The objective is to apply secure configurations to all system components. A system component includes servers, workstations, network devices, terminals, databases, applications, and cloud instances that are in scope. The configuration must be defined, applied, and maintained.

The requirement also expects an accurate inventory. An organization cannot configure what it does not know it has. The inventory lists components, owners, operating systems, and locations. It becomes the sample frame for configuration checks and the evidence that no system was forgotten.

## Risk addressed

Default settings are built for ease of setup, not for security. A device may ship with a default administrator password that is published in a manual. A service may listen on every interface when the application needs only one. A database may allow remote connections from any address. A file share may be readable by everyone. A web server may expose directory listings.

Attackers scan for these conditions at scale. A single weak host inside the payment environment can provide a foothold. Misconfiguration is also a common cause of data exposure without an attacker. A storage bucket set to public can expose records to the internet. A debugging setting left enabled can write sensitive values to logs. A weak protocol setting can downgrade a connection.

## What the requirement asks for in our own words

At a practical level the organization must do the following.

Maintain an inventory of system components in scope. Record the owner, role, operating system, and location of each component.

Define secure configuration standards. Create a baseline for each major technology, based on vendor guidance and recognized hardening practices. The baseline should cover accounts, services, protocols, file permissions, logging, and cryptographic settings.

Apply the standards to new and existing systems. A baseline that applies only to new builds leaves old systems exposed. Plan remediation for existing components.

Remove or disable unnecessary functionality. Turn off services, accounts, and features that are not needed for the system's purpose. Remove default accounts where possible and change default credentials.

Control changes. Require approval for configuration changes and record them. Re-check critical settings after changes to prevent drift.

Protect stored authentication credentials. Configure systems so that passwords are stored using a strong one-way function with a unique salt rather than in readable form.

Use strong settings for security functions. Disable deprecated protocols and weak ciphers. Enable logging and time synchronization where the environment depends on them.

## Technical components and interactions

```mermaid
flowchart TD
  A["Approved baseline"] --> B["Build or image pipeline"]
  B --> C["New system"]
  A --> D["Drift check"]
  D --> E["Existing system"]
  E --> F["Exception record"]
  F --> G["Approved or rejected"]
  G --> H["Remediation ticket"]
  H --> D
  C --> I["Inventory and evidence"]
  E --> I
```

The diagram shows a baseline feeding two paths. New systems receive the baseline through an image or build pipeline. Existing systems are checked against the baseline regularly. Exceptions are recorded and either approved with an expiry or sent for remediation. Both paths produce inventory and evidence.

The configuration standard should be specific enough to check. A statement that systems must be hardened is not checkable. A statement that a particular service must be disabled on a named platform is checkable. The best standards combine a rule, a check command, and an expected result.

## Implementation guidance

1. Build the inventory from discovery, not from memory. Include cloud instances, containers, terminals, and network devices.
2. Choose a baseline source. Vendor hardening guides and recognized community benchmarks are common starting points. Review them before adoption rather than applying them blindly.
3. Adapt the baseline to the application. Document each deviation with a reason and an owner.
4. Automate deployment through images or configuration management. Manual hardening does not scale and drifts quickly.
5. Remove default credentials. Create unique accounts and disable or rename built-in administrator accounts where the platform allows it.
6. Disable unnecessary services and protocols. A service that nobody uses should not be running.
7. Configure password storage with a salted one-way function. Never store a readable password in an application database.
8. Add configuration checks to the deployment pipeline and to a scheduled job. Record results with dates.
9. Review exceptions on a defined cycle. Remove exceptions that are no longer needed.

Hardening can break payment applications. A legacy terminal may require a service that the baseline disables. The correct response is a documented exception with a compensating control, not an unverified claim that the baseline is fully applied. Keep exceptions small and specific. A blanket exception for a whole platform defeats the purpose.

## Inventory design and discovery

A configuration program stands on the inventory. If the inventory is incomplete, checks cover only the systems somebody remembered. Discovery should use multiple sources. Network scanning finds devices that respond. Cloud APIs list instances and storage. Directory services list accounts and computers. Configuration management databases list known assets. Billing records may reveal cloud services that engineering forgot. A single source is never enough.

Each inventory record should have a stable identifier, a business owner, a technical owner, a role, a zone, and a status such as active, retired, or pending. Link the record to the configuration standard that applies. When a system changes role, the applicable standard may change. A web server that becomes a database server needs a different baseline.

The inventory also supports change control. When a new system is requested, the request should create an inventory entry before the system is built. The build then applies the baseline associated with that entry. This order prevents the common pattern where a server appears in production and is added to the inventory months later.

Reconciliation is a useful habit. Once a month, compare discovery results with the inventory. Investigate unknown devices. Investigate inventory entries that no longer respond. Retired systems should be removed or clearly marked, because an assessor who samples a stale entry will find nothing to examine.

## Password storage and authentication settings

A custom application that stores passwords must use a strong one-way function with a unique salt. A salt is a random value added to the password before hashing so that identical passwords produce different stored values. A slow function such as bcrypt, scrypt, or Argon2 makes offline guessing expensive. A fast general-purpose hash is a poor choice for passwords because an attacker with a stolen database can test billions of guesses.

Never store a password in readable form. Never place a password in a configuration file that is readable by application users. Use a secrets manager or an environment variable injected at runtime. Rotate credentials that may have been exposed. Restrict access to the credential store and log every read.

Operating system and device settings matter as much as application code. Disable guest accounts. Rename or disable built-in administrators where the platform permits. Require authentication before any management interface is available. Disable protocols that transmit credentials in readable form. Restrict remote administration to named accounts and controlled paths.

Service accounts need special care. They often hold broad permissions and never expire. Give each service a unique identity. Limit where it can log in. Rotate its credential on a defined schedule. Record the owner, because an orphaned service account is a common finding.

## Change control and drift management

Configuration changes should be requested, approved, applied, and verified. The request should name the system, the setting, the reason, and the expected effect. Approval should come from the owner and from security when the setting affects a control. Application should happen through automation where possible. Verification should compare the result with the expected state.

Drift occurs when the running state no longer matches the approved state. It is detected by scheduled checks. A check can be a script that reads settings, a configuration management platform that reports compliance, or a cloud policy service that flags deviations. The important property is that the check runs without a human asking for it and produces a dated record.

When drift is found, decide whether it is unauthorized or an approved emergency change. An emergency change should be recorded after the fact with a reason and a retroactive approval. A change that nobody can explain should be reverted. Track the time to correction. A short correction time is a better sign than a perfect score on one day.

Drift also happens through images. A virtual machine launched from an old image starts with old settings. Keep image versions current and tag each system with the image it used. When an image is updated, plan a rollout for existing systems. Retire old images so they cannot be used by accident.

## Special environments

Virtualization adds a management layer. The hypervisor controls all guest systems, so its configuration is critical. Management interfaces should be on a separate network with strong authentication. Default accounts should be removed. Guest systems should not be able to reach the management plane. An attacker who compromises the hypervisor controls every payment system hosted on it.

Containers add another layer. The host operating system, the container runtime, and the images all have settings. Images should come from a trusted source and be scanned for known issues. Containers should run with the minimum privileges required. Secrets should be injected at runtime rather than baked into an image. The host should not expose a management socket to containers.

Cloud instances combine these ideas. The image defines the initial state. Identity roles define what the instance can do. Security groups define network access. Storage permissions define what data it can read. All four must be configured correctly. A hardened image with an overly broad role is not secure.

## Relevant systems

Nearly every in-scope system has a configuration. Servers and workstations need operating system and application settings. Databases need authentication, network, and audit settings. Network devices need secure management protocols and account controls. Payment terminals need controlled configuration and restricted interfaces. Cloud instances need image hardening, identity roles, and storage permissions. Containers need image provenance and runtime settings.

Management systems are also relevant. A configuration management platform, a mobile device management service, or an endpoint management console can push settings to many systems. Those platforms need their own secure configuration. A compromised management console can undo years of hardening.

## Evidence to collect

Useful evidence includes the system inventory, configuration standards, image definitions, configuration management code, exports of settings from sampled systems, exception records with approvals, change tickets, and automated check results with dates.

Evidence should show both the standard and its application. A hardening document alone is weak. Pair it with an export from a sample host and a check result that compares the host with the standard. Where an exception exists, show the approval and the compensating measure.

## How testing works conceptually

An assessor examines the inventory and standards, interviews the system owners, inspects sampled configurations, and may run checks. The assessor might ask to see a built-in administrator account disabled, a deprecated protocol turned off, or a service removed. Exact testing procedure identifiers are not reproduced here.

An internal team can perform the same checks continuously. A scheduled script that compares host settings with the standard produces dated evidence. A deployment pipeline that fails a build when a weak setting appears prevents new drift. These records are stronger than a pre-assessment scramble.

## Common findings

Common findings include an incomplete inventory, a configuration standard that is too general to check, default credentials on a device, unnecessary services running, weak protocol settings, readable password storage in a custom application, exceptions with no approval or expiry, and a build image that does not match the written standard.

A recurring pattern is drift after an incident. An engineer changes a setting to restore service and never restores the baseline. Another pattern is an exception that was created for a temporary test and left in place. A third is a cloud instance launched from an old image that predates the current standard.

## Remediation

Remediation begins by correcting the sampled system. Then fix the source. If many systems share the same weakness, update the image or the configuration management code. If the problem is an exception, record it properly or remove it. If the inventory is wrong, run discovery again.

Track remediation by root cause. A single host with a weak setting is a local fix. Twenty hosts with the same setting are a process failure. The second case needs a pipeline change and a check that prevents recurrence. Record the completion date and verify with a fresh scan or export.

## Practical example: checking a synthetic baseline

Purpose: demonstrate a configuration check against a synthetic baseline file. Prerequisites: Python 3.8 or later. Installation: no third-party packages. Dependencies: the standard library. All settings are invented.

```python
BASELINE = {
    "guest_account": "disabled",
    "legacy_protocol": "disabled",
    "remote_debug": "disabled"
}

OBSERVED = {
    "guest_account": "disabled",
    "legacy_protocol": "enabled",
    "remote_debug": "disabled"
}

def compare(baseline, observed):
    for key, expected in baseline.items():
        actual = observed.get(key, "missing")
        if actual != expected:
            print(f"{key}: expected {expected}, found {actual}")

if __name__ == "__main__":
    compare(BASELINE, OBSERVED)
```

Explanation: the baseline defines the desired state for three settings. The observed dictionary represents a sampled host. The comparison prints only mismatches. In a real program the observed values would come from a configuration export, and the baseline would be version-controlled. The script does not change any system.

Execution: save as `config_check.py` and run `python config_check.py`. Expected output format: one line for the setting that does not match. Error handling: a missing setting is reported as missing rather than causing a failure. Security considerations: the script reads invented values and makes no network calls. Limitations: real settings are nested and platform-specific, and a single value rarely proves a secure configuration. Testing method: add a synthetic setting that matches and confirm that it produces no line. Code validation status: NOT_TESTED.

## Operational considerations

Configuration work is most effective when it is continuous. Nightly checks produce a trend. A monthly report shows how many systems drifted and how quickly they were corrected. A metric that matters is the time from drift to remediation, not merely the number of compliant hosts on one day.

Images need a lifecycle. An image that is three versions behind carries old settings and old packages. Schedule image rebuilds and retire old versions. Keep a record of which image each in-scope system uses. When a vulnerability affects an image, the record tells you which hosts to patch.

Terminals deserve special handling. They often run a locked-down operating system and accept configuration only through a management tool. Changes should be controlled and tested before rollout. A terminal that can be reconfigured by anyone with physical access undermines the baseline.

## Evidence quality and assessor expectations

An assessor wants to see a chain from standard to system. The chain starts with the approved baseline and its version. It continues to the inventory that says which systems the baseline applies to. It ends with sampled exports that show the settings on real systems. If any link is missing, the assessor cannot conclude that the control works across the environment.

Dated evidence is important. A configuration export with no timestamp could have been taken at any time. An automated check result with a date and a system name is better. A series of results over several months is better still, because it shows operation over time. An exception record should include the approval date and the review date. A signed document with no dates is a weak artifact.

Sampling deserves preparation. Make sure the sample frame includes every zone and technology. If payment terminals exist in two regions, include both. If cloud and on-premises systems coexist, include both. If a service provider manages some systems, request exports from the provider rather than assuming they are covered by the customer's evidence. A sample that avoids a difficult area will be noticed.

A good internal rehearsal is to ask a colleague who is not involved in the program to reconstruct the control from the evidence folder. If they cannot answer which systems are covered, which standard applies, and when the last check ran, the evidence is not yet ready.

## Questions readers often ask

Does this requirement apply to every device? It applies to in-scope system components. Scope decides which devices those are. A corporate laptop with no access to the payment environment may be out of scope. A laptop used by an administrator to manage payment servers is likely in scope.

Are community benchmarks mandatory? No specific benchmark is required by this note. A benchmark is a useful starting point. The organization must show that its baselines are secure for its environment.

Can an exception be permanent? An exception should be reviewed and time-limited. A long-lived exception may be better handled through a customized approach with proper documentation.

Does encryption of disks satisfy configuration requirements? It is one setting among many. A fully encrypted disk with a default administrator password is not securely configured.

## Limitations and trade-offs

This note does not quote normative requirement text or testing procedure identifiers. The settings in the example are generic illustrations. The standard is technology neutral. An equivalent control that achieves the same outcome can be valid.

Aggressive hardening can affect availability. A payment terminal that stops processing transactions during a busy period is a real business harm. Test changes in a lab that mirrors production, roll out in stages, and keep a documented rollback plan. The goal is a secure configuration that the business can operate, not a theoretical ideal.

A configuration program should also record why a setting matters. A rule with no explanation is hard to maintain when the person who wrote it leaves. A short rationale attached to each baseline item turns the document into training material and helps an assessor understand the design.

The illustrative settings in the code example are not a baseline for any real product. Do not apply them to a live terminal or server. A real baseline should be derived from vendor documentation and tested in a lab. An engineer should never apply a copied hardening script to a live terminal without validation. Keep the validation result with the baseline record. A baseline that was tested on one product version may not be safe on the next. Record the version, the test date, and the person who approved the result. The standard does not require a particular benchmark or tool. It asks for secure configuration of in-scope components, and the organization chooses how to demonstrate that outcome.

## A short case study

A fictional payment company builds a new application server from an image that was approved the previous year. The image disables a legacy protocol and removes a guest account. During deployment, an engineer manually enables the legacy protocol to connect an old reporting tool and does not record the change. A scheduled check compares the running configuration with the image definition and flags the difference the next morning. The engineer opens a ticket, the tool owner confirms that the reporting tool was retired, and the setting is restored.

A month later an assessor samples the server. The evidence folder contains the image definition, the deployment record, the drift alert, the ticket, and the re-check result. The story is complete. The temporary change did not become a permanent gap.

The same company has a terminal that cannot run the standard agent. The inventory marks it as a specialized platform. An exception record explains the reason, lists the alternative controls, and sets a review date. The assessor sees a considered decision rather than an omission. Both examples show that the quality of a configuration program is measured by how it handles exceptions and drift, not by how clean the baseline looks on paper.

## Related requirements and notes

Requirement 1 controls paths between systems. Requirement 5 relies on a hardened platform for malware protection. Requirement 6 addresses how software is developed and changed. Requirement 10 uses configuration to enable logging. See also [[09-Requirement-1-Network-Security-Controls]], [[14-Requirement-6-Secure-Systems-and-Software]], and [[34-File-Integrity-Monitoring]].

## References

- [PCI SSC Document Library](https://www.pcisecuritystandards.org/document_library/) — PCI Security Standards Council. Accessed 2026-11-27.
- [PCI Data Security Standard](https://www.pcisecuritystandards.org/standards/pci-dss/) — PCI Security Standards Council. Accessed 2026-11-27.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks/) — Center for Internet Security. Accessed 2026-11-27.
- [NIST SP 800-70 Revision 4](https://csrc.nist.gov/pubs/sp/800/70/r4/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [PCI SSC Glossary](https://www.pcisecuritystandards.org/glossary/) — PCI Security Standards Council. Accessed 2026-11-27.
