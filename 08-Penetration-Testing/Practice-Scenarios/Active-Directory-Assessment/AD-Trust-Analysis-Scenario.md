---
title: Active Directory Trust Analysis Scenario
aliases:
  - AD Trust Lab
  - Domain Trust Scenario
tags:
  - penetration-testing
  - scenario
  - active-directory
  - trust
type: scenario
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Active-Directory-Assessment
difficulty: advanced
---

# Active Directory Trust Analysis Scenario

> [!info]+ Key idea
> In this scenario the learner maps trust relationships inside a fictional multi-domain lab and explains how trust direction and transitivity affect attack paths without crossing any trust boundary.

> [!warning]+ Authorized labs only
> Perform every action in this note on personal virtual machines, isolated lab networks, CTF platforms, or systems with written permission. Technical reachability never equals authorization. Do not scan, exploit, or alter public systems or third-party infrastructure.

> [!note]+ Platform availability
> Verify availability, account rules, and licensing for every named tool or lab platform before use.

## Scenario Title

Active Directory Trust Analysis Scenario. This scenario asks the learner to analyze trust relationships in a fictional two-domain forest. A trust is an agreement between domains that allows users in one domain to access resources in another under defined conditions. The learner must discover the trusts, record their direction and transitivity, and explain what access each trust could enable. The scenario is analytical. It does not ask the learner to cross a trust or to authenticate as another user.

The lab extends the single-domain environment from [[AD-Enumeration-Scenario]] by adding a second domain. The learner already knows how to enumerate a directory. This scenario adds the concept of a forest (a group of domains that share a schema, configuration, and global catalog) and the trust links that connect domains. Trust analysis is a core skill because many real compromises spread through relationships rather than through a single vulnerable host.

The deliverable is a trust map and a written explanation of each link. The learner must use only read-only queries and must never attempt to use a trust to reach a resource. This keeps the exercise safe while teaching the reasoning that a professional tester applies.

## Difficulty Level

Advanced within the Active Directory group. The learner must already be comfortable with LDAP queries and domain concepts from the previous scenario. The new material is conceptual: trust direction, transitivity, and the difference between a forest trust and a domain trust. These ideas are abstract and easy to reverse in a report. The learner should read [[Trust-Relationship-Analysis]] and [[Active-Directory-Privilege-Escalation-Concepts]] before starting.

Tool complexity stays moderate. The main commands are PowerShell read operations such as `Get-ADTrust` and LDAP searches against the configuration naming context. The difficulty lies in interpretation. A trust arrow that points from domain A to domain B does not mean that B trusts A in the same way. Confusing inbound and outbound direction is the most common error. The scenario repeatedly asks the learner to state direction in words before drawing it.

## Estimated Completion Time

Three to five hours. Setup and snapshot verification take about thirty minutes. Extending the lab with a second domain and creating the trust takes about forty five minutes if the instructor has not prebuilt it. Directory queries and trust discovery take about one hour. Building and checking the trust map takes one hour. Report writing and cleanup take forty five minutes. A learner using a prebuilt forest can finish in roughly two and a half hours. Extra time should be reserved for reading the Microsoft trust documentation, because the terminology is precise.

## Learning Objectives

After completing this scenario the learner can:

1. Define a domain trust and explain why trusts exist.
2. Distinguish inbound trust from outbound trust and state the access implication of each.
3. Explain transitive trust and describe how it widens access across a forest.
4. Compare a parent-child trust with a forest trust using a lab example.
5. Use `Get-ADTrust` and LDAP queries against the configuration container to discover trusts read-only.
6. Draw a trust map that shows direction and scope.
7. Explain how a trust can create an attack path without demonstrating the path.
8. Recommend hardening measures such as trust filtering and selective authentication.

Each objective is assessed through the trust map and the written explanation. The learner should not proceed to a later objective before the previous one is supported by captured output.

## Background Story

Northwind Labs expands its fictional training environment. The company adds a subsidiary domain named `sub.lab.local` and joins it to the same forest as `lab.local`. The business reason is administrative separation: the subsidiary manages its own users and computers while sharing applications with the parent domain. The security team wants to understand what the new trust exposes. The learner is asked to produce a trust analysis as part of a authorized internal assessment.

The engagement letter is updated. It now names both domains and their domain controllers as in-scope assets. It authorizes read-only directory queries and DNS lookups in both domains. It prohibits authentication with any account, cross-domain resource access, and any change to trust configuration. The learner must work from the attacker workstation in the parent domain and query the subsidiary domain over the existing network path.

The story is fictional and entirely local. No external organization is represented. The learner should treat the updated letter as the authority for the expanded scope. If a query reaches a host not named in the letter, the learner stops. This habit prevents accidental scope creep in real engagements.

## Lab Architecture

The lab now has two domain controllers. `dc01.lab.local` at `192.168.56.20` hosts the parent domain. `dc02.sub.lab.local` at `192.168.56.21` hosts the subsidiary domain. Both run DNS and LDAP. A member server in the parent domain stays at `192.168.56.30`. The attacker workstation remains at `192.168.56.10`.

The forest root is `lab.local`. The subsidiary domain is a child domain in the same forest, so a two-way transitive parent-child trust is created automatically when the child domain is promoted. The learner must discover this rather than assume it. Optionally the instructor can create an external trust with a third standalone domain to show a non-transitive relationship. That optional domain must also be listed in the engagement letter before it is queried.

All virtual machines connect to the same internal-only virtual switch. Snapshots of both domain controllers must exist before the trust is created and again after the forest is stable. The learner verifies that no adapter provides a route to a public network. The lab uses fictional names and addresses only. The domain controllers run default Windows Server domain services without internet connectivity.

## Required Software

The attacker workstation keeps the tools from the previous scenario: Nmap, `dig`, `ldapsearch`, and `enum4linux-ng`. This scenario adds a Windows management machine with the ActiveDirectory PowerShell module, or a Linux tool such as `ldapsearch` pointed at the configuration naming context. A graphical tool such as BloodHound is optional for visualizing relationships but must be used with instructor approval because it performs many read operations quickly.

On the Windows management machine the learner uses `Get-ADTrust -Filter *` to list trusts and `Get-ADForest` and `Get-ADDomain` to show forest and domain properties. These cmdlets are read-only and are part of a normal administrator toolkit. The learner must run them with a lab account supplied by the instructor and must not reuse that account elsewhere. Installation of the Remote Server Administration Tools is described in official Microsoft documentation. The learner should confirm the module with `Get-Module -ListAvailable ActiveDirectory`.

Illustrative command to list trusts read-only:

```powershell
Get-ADTrust -Filter * -Server lab.local | Select-Object Name,Direction,TrustType,Transitive
```

The learner should read the cmdlet help with `Get-Help Get-ADTrust -Full` before using it. Understanding the parameter set prevents accidental writes. No command in this scenario changes directory state.

## Network Topology

The two domain controllers share the isolated segment. DNS delegation on the parent domain points to the subsidiary controller for `sub.lab.local`. The attacker queries both controllers directly. The trust relationship is a logical link between directories, not a physical cable. The diagram shows both the network path and the logical trust.

```mermaid
flowchart TD
  A["Attacker VM 192.168.56.10"] -->|LDAP and DNS| B["Parent DC dc01.lab.local 192.168.56.20"]
  A -->|LDAP and DNS| C["Child DC dc02.sub.lab.local 192.168.56.21"]
  B -->|Parent-child two-way transitive trust| C
  C -->|Trust back to forest root| B
  B -->|DNS delegation| C
```

The learner should read the double arrows as a two-way trust. Each direction must be recorded separately in the trust map. The DNS delegation arrow explains how the attacker resolves names in the child domain. The network arrows from the attacker show that all queries stay inside the isolated segment. No arrow leaves the lab.

## Scope and Authorization

The updated fictional engagement letter names four in-scope assets: the attacker workstation, the parent domain controller, the child domain controller, and the parent member server. It authorizes DNS queries, LDAP reads, PowerShell read cmdlets, and trust discovery. It prohibits cross-domain authentication, use of trust to access resources, modification of trust objects, and queries to any domain outside the forest.

The learner writes the scope at the top of the notebook and lists the prohibited actions underneath. The prohibition on cross-domain authentication is especially important. Trust analysis can be done entirely by reading directory metadata. A tester who starts authenticating across a trust has changed the nature of the exercise and may violate the letter. The learner should consult [[Scope-Definition]] and [[In-Scope-and-Out-of-Scope-Assets]] when writing the scope section.

Data handling rules from [[Data-Handling-and-Privacy]] still apply. The directory contents are fictional, but the learner should not publish them. Evidence stays in the lab folder. If the instructor adds an external trust to a third domain, the letter must be amended before that domain is queried. An unamended scope is a hard stop.

## Initial Conditions

Both domain controllers are powered on and healthy. The forest root and child domain are already established with a parent-child trust. The attacker workstation has network connectivity to both controllers. The instructor supplies a read-only lab account on the Windows management machine if PowerShell cmdlets are used. The learner has completed [[AD-Enumeration-Scenario]] and has a baseline inventory of the parent domain.

Snapshots exist for both domain controllers before any query. The learner records the snapshot identifiers. The virtual switch is internal only and no public route exists. The learner should verify DNS resolution of both domain names with `nslookup` before starting directory queries. If the child domain does not resolve, the learner checks delegation rather than guessing an address.

The learner begins with a clean notebook section titled Trust Analysis. The section should contain the date, the scope statement, and the names of both domains. No credentials are recorded in the notebook. This applies even though a lab account is supplied for PowerShell, because writing credentials into notes encourages unsafe habits.

## Starting Information

The learner starts with the forest root name `lab.local`, the child domain name `sub.lab.local`, and the two controller addresses `192.168.56.20` and `192.168.56.21`. The learner knows from the story that the child domain was recently added. The learner does not know the trust type, direction, or transitivity. Those must be discovered.

A useful starting query against a Windows domain controller is `Get-ADTrust -Filter * -Server sub.lab.local`, which returns trust objects visible from that domain. An equivalent LDAP approach searches the configuration naming context with a filter for `objectClass=trustedDomain`. The learner should run the query against both controllers and compare. A trust object seen from one side may show a different direction than the same trust seen from the other side. That comparison is the core of the exercise.

The learner should also query `Get-ADForest -Server lab.local` and `Get-ADDomain -Server sub.lab.local` to capture the forest name and the parent domain of the child. These facts confirm the relationship assumed in the story. If they disagree with the story, the story is wrong and the directory is right. The learner records the directory as authoritative.

## Reconnaissance Tasks

Reconnaissance focuses on DNS because trusts depend on name resolution. The learner queries `dig @192.168.56.20 +short NS sub.lab.local` to find the delegation. The learner then queries `dig @192.168.56.20 +short SRV _ldap._tcp.dc._msdcs.sub.lab.local` to locate the child domain controller through the parent resolver. These two commands show whether the forest publishes the child domain correctly.

The learner also checks reverse DNS for both controller addresses with `dig +short -x 192.168.56.20` and `dig +short -x 192.168.56.21`. Consistent forward and reverse records help confirm host identity. Inconsistencies are recorded as observations, not assumed to be vulnerabilities. DNS hygiene matters because trust relationships use names rather than addresses.

The learner performs a limited Nmap scan of both controllers on ports 53, 88, 135, 389, 445, and 636 to confirm that the services needed for trust operation are present. The learner does not scan the whole range again because the previous scenario already established the host list. Repeating a broad scan wastes time and creates extra logs. Narrow scans show discipline.

The reconnaissance section ends with a paragraph that explains why name resolution is a prerequisite for trust analysis. The learner should state that a trust link is expressed as a name and that an attacker who can influence DNS could mislead a service. This is a conceptual point and does not require any active test.

## Enumeration Tasks

Enumeration discovers the trust objects. On the Windows management machine the learner runs the illustrative command shown earlier and captures the output. A typical result contains a trust name, a direction value such as `Both`, a trust type such as `ParentChild`, and a boolean for transitivity. The learner writes each field into the trust map with a source note that says `Get-ADTrust` on the queried domain controller.

From Linux the learner can search the configuration container. An illustrative LDAP query is:

```bash
ldapsearch -x -H ldap://192.168.56.20   -b "CN=Configuration,DC=lab,DC=local"   "(objectClass=trustedDomain)" name trustDirection trustType
```

The base `CN=Configuration` holds forest-wide configuration data. The filter selects trust objects. The attributes show the partner name, the direction code, and the trust type. Direction codes are numeric in LDAP. A value of three usually means two-way, while one means inbound and two means outbound. The learner should verify codes against official Microsoft documentation rather than trusting memory. If the documentation is unavailable offline, the learner records the raw number and avoids interpreting it.

The learner repeats the query on the child controller and compares. A two-way trust appears from both sides. A one-way trust appears as inbound from one side and outbound from the other. This comparison is the most important enumeration task in the scenario. The learner must not collapse both views into a single line without explaining the perspective.

The learner also lists domain controllers in each domain with `Get-ADDomainController -Filter *` or an LDAP query for computer objects with the domain controller attribute. Knowing the controller list helps the learner understand which server holds the trust object. In a single-controller domain the answer is simple, but the method generalizes to larger forests.

## Vulnerability Analysis Tasks

The learner evaluates what the discovered trusts expose. A two-way transitive parent-child trust means that, under normal configuration, authentication can flow across the boundary. The security question is not whether the trust exists but which principals are allowed to use it and which resources are shared. The learner records this as a design observation rather than a vulnerability by default.

Potential weaknesses in a lab trust configuration include overly broad authentication, missing selective authentication, and SID filtering disabled. SID filtering is a security setting that removes certain security identifiers from authentication tokens crossing a trust. Selective authentication is a setting that requires explicit permission on each resource in the trusting domain. The learner should explain each setting in plain language and note whether the lab enables it. If the configuration cannot be read with available tools, the learner records that as a limitation.

The learner assigns preliminary CVSS v4.0 scores only to concrete weaknesses, not to the existence of a trust. Under CVSS v4.0 the Attack Requirements metric captures conditions in the environment beyond the vulnerable component. A trust-related weakness often has a non-default Attack Requirements value because it needs a foothold in a specific domain. The learner should read [[CVSS-v4.0]] and [[CVSS-Metric-Groups-and-Calculation]] before scoring. The report states the score with a short justification.

Threat context is added by consulting MITRE ATT&CK for techniques that abuse trust relationships. The learner records relevant technique identifiers as references, not as actions. ATT&CK describes adversary behavior for defensive planning. Reading it does not authorize performing the behavior. The learner also checks whether any observed product version appears in the CISA Known Exploited Vulnerabilities catalog, without quoting a fixed entry count.

Manual verification requires two sources for each trust claim. A trust direction confirmed only by `Get-ADTrust` is supported by one source. The learner adds the LDAP configuration query as a second source. If the two disagree, the learner notes the conflict and does not draw a firm conclusion. This is the same rigor applied in [[Manual-Vulnerability-Verification]].

## Exploitation Validation Tasks

This scenario does not include exploitation. Validation is limited to confirming that the trust map is accurate. The learner repeats the trust queries from both domains once and confirms the same direction values. The learner then draws the trust map from memory without looking at the output and compares it to the captured data. A mismatch reveals a misunderstanding that must be corrected before reporting.

If the instructor provides a benign marker such as a documented trust attribute value, the learner may read it to confirm interpretation. The learner never authenticates across the trust and never accesses a resource in the other domain using the trust. This boundary separates analysis from access and matches the principle in [[Demonstrating-Access-vs-Impact]] that impact must be assessed without expanding access.

The learner documents a negative result if a planned check cannot be performed safely. For example, if selective authentication cannot be read without administrative rights, the learner writes that the setting was not reviewed and marks the related finding as unverified. An honest negative result improves report credibility. A fabricated result destroys it.

The scenario closes with a reproducibility note. The learner writes the exact commands, the domain controllers queried, and the tool versions. A second learner should be able to rebuild the trust map from the notebook alone. That is the practical definition of a validated analytical result.

## Privilege Analysis Tasks

The learner analyzes what privileges could cross the trust. The main concept is that a trust does not automatically make a user an administrator in the other domain. Instead it allows authentication, and resource permissions decide access. The learner states this explicitly to avoid the common error of equating trust with administrative control.

The learner reads group membership in both domains read-only and looks for groups whose names suggest cross-domain roles, such as a group that contains users from the parent domain. The learner records names and counts but does not use them. If a group contains a user from the other domain, that is a lead for a later privilege assessment. The lead is written as a question, not a claim.

Service principal names are examined next. A service principal name can indicate an account that runs a service and may be targeted in a real attack. The learner records the account name and the host name from the service principal name and notes that no action is taken. This prepares for [[AD-Privilege-Path-Scenario]] without solving it.

Finally the learner compares the trust settings to the principle of least privilege. If a forest-wide trust allows authentication that the business does not need, the learner recommends selective authentication or a restricted trust scope. The recommendation is written in business language. The learner should read [[Privilege-Boundary-Analysis]] for the general method and [[Trust-Relationship-Analysis]] for the domain-specific view.

## Evidence Collection Tasks

Evidence consists of captured PowerShell output, LDAP output, DNS output, and the trust map. The learner saves each command output to a named file in the lab folder. PowerShell output can be saved with `Out-File`, for example `Get-ADTrust -Filter * -Server lab.local | Out-File trust-parent.txt`. The learner must not edit the file after capture. Interpretation goes into a separate note.

The trust map is drawn as a Mermaid diagram in the notebook and also written as a table with columns for source domain, target domain, direction, type, transitivity, and evidence file. Including both a diagram and a table helps different readers. The diagram shows relationships at a glance. The table supports precise checking.

Each evidence note records the query target and a one sentence interpretation. For example, a note for the parent trust query says that the parent domain reports a two-way transitive parent-child trust with the child domain. A note for the child query says that the child reports the same trust from its perspective. Timestamps are added in the note using the shell date command, not inside the captured file.

The learner verifies that no captured file contains a password or token. PowerShell cmdlets used here are read-only and should not produce secrets, but a broad LDAP search might return attributes that the learner did not intend. If that happens, the learner deletes the file and reruns a narrower query. This is a data-handling control from [[Evidence-Management-ROE]].

## Reporting Tasks

The report contains a scope section, a trust inventory, an analysis of direction and transitivity, a risk discussion, and recommendations. The trust inventory uses the table built during evidence collection. Each row cites an evidence file. The analysis section explains inbound and outbound direction in words before showing the diagram.

Findings are limited to verified weaknesses. If selective authentication is not enabled and the business requires separation, the learner writes a finding with a precondition that the tester has an authenticated foothold in one domain. The learner must state that no cross-domain access was attempted. The severity uses a CVSS v4.0 Base vector with a justification for Attack Requirements. The learner reads [[Severity-Classification]] and [[CVSS-Scoring-in-Reports]] before writing.

The executive summary explains that the two domains are connected by a parent-child trust and that the main risk is unintended access through that link if resource permissions are broad. It avoids claiming compromise. The summary also states that analysis was read-only. This reassures the reader about safety and scope.

A limitations section records anything that could not be verified, such as settings that require administrative rights. The learner also notes that results apply to the lab snapshot from a specific date. The report ends with a remediation table that maps each finding to an owner action and a verification method. Verification methods should be read-only checks that can be repeated after remediation, such as reissuing the same trust query.

## Expected Observations

A correctly built forest produces illustrative output similar to the following. Actual values depend on the lab build and must not be copied into evidence.

```text
# Get-ADTrust -Filter * -Server lab.local
Name              Direction  TrustType    Transitive
sub.lab.local     Both       ParentChild  True

# Get-ADTrust -Filter * -Server sub.lab.local
Name              Direction  TrustType    Transitive
lab.local         Both       ParentChild  True
```

Both views show a two-way transitive parent-child trust. The learner interprets this as mutual authentication allowed by policy, with transitivity extending the relationship to other domains in the forest. The learner should not interpret it as mutual administrative control. If an optional external trust exists, it should show a non-transitive type and a different direction value.

```text
# dig @192.168.56.20 +short NS sub.lab.local
dc02.sub.lab.local.
```

This confirms delegation. The learner writes a paragraph that connects the DNS result to the trust result and explains why both are needed. A mismatch between the two would suggest a configuration error worth reporting as an availability concern rather than a security exploit.

## Hints

If `Get-ADTrust` returns nothing, confirm that the ActiveDirectory module is loaded and that the server parameter names the correct domain controller. A common mistake is querying the attacker workstation instead of a domain controller. If LDAP trust queries return no objects, check the base distinguished name and confirm that the configuration container path is correct. The path starts with `CN=Configuration` followed by the forest root components.

If direction codes from LDAP are unclear, use the PowerShell output as the readable source and keep the raw LDAP output as supporting evidence. Do not guess a code meaning. If two controllers report different directions, remember that each reports from its own perspective. Inbound from one side is outbound from the other. Write both views in the map.

If the instructor adds an external trust, verify that it appears in the engagement letter before querying the third domain. If it does not, stop. When writing the report, keep trust facts separate from risk judgments. A fact is what the directory returned. A judgment is what could happen if an attacker gains a foothold. Mixing them confuses readers.

## Common Mistakes

The most frequent mistake is reversing trust direction. A tester who writes that the child trusts the parent when the trust is two-way has oversimplified. The learner must state direction from a named perspective. The second mistake is treating a trust as administrative access. A trust permits authentication, while resource permissions decide what happens next.

A third mistake is authenticating across the trust during a read-only analysis. This violates scope and changes the lab state. A fourth mistake is quoting a fixed count of CISA KEV entries. The catalog changes daily. A fifth mistake is scoring the existence of a trust as a vulnerability. A trust is a design choice. Only a misconfiguration combined with a precondition becomes a finding.

Learners also forget to verify results from both domains. A single view can hide direction details. Finally, some reports present a trust diagram without an evidence table, which makes review impossible. The learner should include both.

## Cleanup Instructions

The learner closes all directory connections and stops any collection tool. No trust object was created or changed by the learner, so the directory should already match the snapshot. The learner restores both domain controller snapshots to be certain. snapshot names and restore time go into the cleanup note. The learner verifies that the trust still has the expected direction after restore with one read-only query.

The attacker workstation keeps its evidence folder. Temporary files that contain broad LDAP output are deleted if they include unintended attributes. The Windows management machine is logged off so the lab account is not left in a session. No credentials are written to disk outside the lab. The learner must not clear event logs on either controller. Log deletion is prohibited and would destroy evidence of the exercise.

If the instructor created an external trust for the exercise, the instructor removes it after the session. The learner records that removal in the cleanup note. The virtual switch remains internal only. The learner confirms that no virtual machine has a bridged adapter before leaving the lab. Cleanup practice follows [[Cleanup-and-Restoration]].

## Discussion Questions

1. Explain the difference between a two-way trust and mutual administrative control. Why are they not the same?
2. A trust is transitive. What does that imply for a domain that is not directly connected to the attacker's starting domain?
3. Why must the learner query both domains when mapping a trust?
4. How does selective authentication reduce the risk created by a trust, and what is the operational cost?
5. What is SID filtering, and why should a tester avoid changing it during an assessment?
6. Which part of a trust finding belongs in the executive summary, and which part belongs in the technical appendix?
7. How would the trust map change if the child domain were in a separate forest with an external trust instead of a parent-child trust?

## Further Learning Resources

The learner should read [[Trust-Relationship-Analysis]], [[Active-Directory-Privilege-Escalation-Concepts]], [[Windows-Domain-Enumeration]], and [[LDAP-Enumeration]] for the underlying concepts. [[AD-Enumeration-Scenario]] provides the baseline inventory method. [[AD-Privilege-Path-Scenario]] continues the assessment by examining privilege paths that trusts can enable. The walkthrough [[AD-Enumeration-Solution]] is the related solution note; there is no separate solution for this scenario, so the learner should self-review against the Expected Observations section.

Official Microsoft documentation on Active Directory trusts, `Get-ADTrust`, and forest design is the primary reference. MITRE ATT&CK provides defensive context for trust abuse techniques. NIST SP 800-115 describes the assessment process. The learner should also review [[Scope-Definition]] and [[Testing-Limitations]] to improve the report. Rebuilding the lab with a one-way trust is a safe way to practice direction interpretation. The learner should only do so with instructor approval and fresh snapshots.

## Cross-References

- Concepts: [[Trust-Relationship-Analysis]], [[Active-Directory-Privilege-Escalation-Concepts]], [[Windows-Domain-Enumeration]]
- Prior work: [[AD-Enumeration-Scenario]]
- Next step: [[AD-Privilege-Path-Scenario]]
- Tools: [[LDAP-Enumeration]], [[PowerShell-Enumeration-Commands]]
- Method: [[Scope-Definition]], [[Evidence-Collection]], [[Manual-Vulnerability-Verification]]

## References

- [Active Directory Domain Services Overview](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview) - Microsoft. Accessed 2026-11-26.
- [Kerberos Authentication Overview](https://learn.microsoft.com/en-us/windows-server/security/kerberos/kerberos-authentication-overview) - Microsoft. Accessed 2026-11-26.
- [Group Policy Overview](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/gpupdate) - Microsoft. Accessed 2026-11-26.
- [MITRE ATT&CK Framework](https://attack.mitre.org/) - MITRE. Accessed 2026-11-26.
- [NIST Special Publication 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) - NIST. 2008. Accessed 2026-11-26.
- [CVSS v4.0 Specification](https://www.first.org/cvss/v4.0/) - FIRST. 2023. Accessed 2026-11-26.
- [RFC 1035: Domain Names - Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035) - IETF. 1987. Accessed 2026-11-26.
- [BloodHound Documentation](https://bloodhound.readthedocs.io/) - BloodHound Community. Accessed 2026-11-26.
