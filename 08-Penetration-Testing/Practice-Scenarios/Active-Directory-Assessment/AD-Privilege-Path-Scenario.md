---
title: Active Directory Privilege Path Scenario
aliases:
  - AD Privilege Path Lab
  - Privilege Path Scenario
tags:
  - penetration-testing
  - scenario
  - active-directory
  - privilege-escalation
type: scenario
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Active-Directory-Assessment
difficulty: advanced
---

# Active Directory Privilege Path Scenario

> [!info]+ Key idea
> In this scenario the learner identifies and explains privilege escalation paths in a fictional domain using read-only relationship data and stops before using any account or crossing any boundary.

> [!warning]+ Authorized labs only
> Perform every action in this note on personal virtual machines, isolated lab networks, CTF platforms, or systems with written permission. Technical reachability never equals authorization. Do not scan, exploit, or alter public systems or third-party infrastructure.

> [!note]+ Platform availability
> Verify availability, account rules, and licensing for every named tool or lab platform before use.

## Scenario Title

Active Directory Privilege Path Scenario. This scenario asks the learner to find privilege paths in a fictional Windows domain. A privilege path is a chain of relationships that could let an account gain rights beyond its intended level. The learner uses read-only directory data to build the chain and explains each link. The scenario does not ask the learner to authenticate as any account or to execute the path.

The lab continues the `lab.local` environment from the earlier Active Directory scenarios. The learner has already inventoried users, groups, hosts, and trusts. This scenario adds the analysis layer. The learner asks questions such as which users are members of privileged groups, which computers hold administrative sessions, and which accounts have service principal names. Each question is answered with a read-only query.

The deliverable is a privilege path map with a written chain of reasoning for each path. The learner must explain preconditions and impact without demonstrating access. This is the safe and professional way to assess privilege because it produces actionable findings without changing the environment.

## Difficulty Level

Advanced. The learner must understand group scopes, nested groups, and the difference between a right and a privilege. The learner must also be comfortable with the concept of a security identifier (a unique value that identifies a user, group, or computer) and how it appears in access tokens. These ideas are introduced in [[Windows-Security-Token-Model]] and [[Active-Directory-Privilege-Escalation-Concepts]].

The tools are not difficult. The challenge is resisting the urge to act on a discovered path. The scenario deliberately includes tempting leads, such as a generic service account with broad membership. The learner records the lead and continues analysis. No password guessing, no ticket requests for other users, and no remote logon belong in this exercise. The cognitive difficulty is high even though the technical actions are read-only.

## Estimated Completion Time

Four to five hours. The learner spends about thirty minutes reviewing the baseline inventory, one hour enumerating group membership and nested groups, one hour examining computer and service account relationships, forty five minutes building the path map, forty five minutes writing findings, and thirty minutes on cleanup. If BloodHound is used with instructor approval, add thirty minutes for collection and review. A learner who has not studied token concepts should read the prerequisite notes first and allow extra time.

## Learning Objectives

After completing this scenario the learner can:

1. Define a privilege path and explain why chains of relationships matter more than isolated facts.
2. Distinguish a right from a privilege and give a Windows example of each.
3. Enumerate nested group membership read-only and explain inheritance of group rights.
4. Identify accounts with service principal names and explain why they are sensitive.
5. Explain how a computer object can be a step in a privilege path without accessing that computer.
6. Build a path diagram with explicit preconditions on each edge.
7. Write a finding that states impact without providing an exploitation recipe for unauthorized use.
8. Recommend hardening that breaks the path and verify it with a read-only check.

Each objective is supported by captured output and a written explanation in the notebook.

## Background Story

Northwind Labs asks the learner to review the privilege design of the fictional `lab.local` domain. The company has grown quickly and administrators have added users to groups to solve short-term problems. The security team suspects that some of those decisions created unintended paths to administrative rights. The learner is asked to map those paths read-only and recommend changes.

The fictional engagement letter authorizes directory reads, group membership enumeration, service principal name queries, and relationship analysis. It prohibits authentication with any account other than the instructor-provided read-only account, remote logon to member servers, and any change to group membership or access control entries. The learner must work from the attacker workstation and the Windows management machine inside the lab.

The story is entirely fictional. No real credentials, real users, or real systems are represented. The learner should treat the limitation on authentication as a hard boundary. The value of the exercise is the reasoning. A tester who proves a path by executing it in a lab may learn less than one who carefully explains each precondition and then verifies the chain with data.

## Lab Architecture

The lab reuses the parent domain controller `dc01.lab.local` at `192.168.56.20`, the member server `srv01.lab.local` at `192.168.56.30`, and the attacker workstation at `192.168.56.10`. The directory contains a small set of fictional users and groups. One group is nested inside another. One user account holds a service principal name for a service on the member server. One computer object has a property that indicates a privileged session relationship in the lab data set, simulated with a group membership rather than a real session capture.

The instructor prepares the lab with benign marker values so the learner can analyze relationships without live session data. No real credential material is present. The domain uses default group scopes. Snapshots exist for all target virtual machines. The virtual switch is internal only.

The lab deliberately avoids any component that would require credential theft to analyze. All relationships are visible through directory attributes and group membership. This design keeps the exercise inside the safety boundary while still teaching the reasoning used in real privilege assessments.

## Required Software

The attacker workstation uses `ldapsearch` for group and attribute queries and Nmap for confirming the host inventory from earlier scenarios. The Windows management machine uses the ActiveDirectory PowerShell module for readable group queries such as `Get-ADGroupMember` and `Get-ADUser -Properties servicePrincipalName`. Both tool sets are read-only in the commands used here.

Optional BloodHound with SharpHound may run with instructor approval. The collector reads many directory objects and writes a JSON file for analysis. It is a legitimate audit tool but it must stay inside the lab. The learner must not run it against any other domain. Because collection creates noticeable directory traffic, the learner records the collection window in the activity log.

Illustrative read-only command:

```powershell
Get-ADGroupMember -Identity "Domain Admins" -Server lab.local -Recursive |
  Select-Object Name,objectClass
```

The `-Recursive` flag expands nested groups. The learner should read `Get-Help Get-ADGroupMember -Full` before use. The cmdlet does not change directory state. The learner captures the output and uses it as one source in the path map.

## Network Topology

All systems share the isolated segment. The learner queries the domain controller for directory data and the member server only for a banner check that confirms its role. No remote logon occurs. The diagram shows the flow of read-only queries and the logical relationships being analyzed.

```mermaid
flowchart TD
  A["Attacker VM 192.168.56.10"] -->|LDAP group queries| B["Domain Controller 192.168.56.20"]
  A -->|PowerShell read cmdlets| C["Windows Management VM"]
  C -->|Read-only cmdlets| B
  A -->|Banner check only| D["Member Server 192.168.56.30"]
  B -->|Group and attribute data| C
```

The learner should read the diagram as a set of allowed query paths. The arrow to the member server is limited to a banner check. Any further interaction with that server would leave the authorized activity list. The logical privilege path is drawn separately in the notebook so it is not confused with network connectivity.

## Scope and Authorization

The fictional engagement letter names the domain controller, the member server, and the management machine as in-scope assets. It authorizes read-only directory queries, group enumeration, attribute reads, and relationship mapping. It prohibits authentication with production-like accounts, password guessing, ticket requests for other principals, remote logon, and modification of access control entries.

The learner must restate the scope in the notebook and list each prohibited action. The prohibition on authentication is the key safety control. A privilege path can be analyzed from directory data because the relationships themselves are stored as attributes. The learner does not need to use an account to describe a path. See [[Allowed-and-Prohibited-Activities]] and [[Technical-Access-vs-Authorization]] for the rules behind this boundary.

Data handling follows [[Data-Handling-and-Privacy]]. Group names and account names are fictional but are treated as sensitive. Evidence stays in the lab. If a query returns an attribute that looks like a secret, the learner stops reading that attribute and narrows the query. The scenario never requires secret material to complete.

## Initial Conditions

The domain controller and member server are powered on and healthy. Snapshots exist. The attacker workstation has the tools installed. The Windows management machine has the ActiveDirectory module and a read-only lab account supplied by the instructor. The learner has completed the inventory from [[AD-Enumeration-Scenario]] and has a list of users, groups, and hosts.

The lab contains fictional marker values that represent privilege relationships. The learner does not know which accounts are involved at the start. The instructor provides one hint: at least one group is nested and at least one user account has a service principal name. The learner must find them through queries.

Before starting, the learner records snapshot names and confirms the virtual switch is isolated. The learner also opens a blank path map section in the notebook with columns for edge, source, target, precondition, and evidence file. This structure keeps analysis organized from the first query.

## Starting Information

The learner starts with the domain name, the controller address, and the baseline inventory from the previous scenario. The learner knows that the domain uses default group scopes. No account passwords are provided, and none are needed. The instructor hint about nested groups and service principal names is the only extra information.

A useful first query lists all groups and their scopes with `Get-ADGroup -Filter * -Server lab.local | Select-Object Name,GroupScope`. The learner identifies which groups can contain other groups. Global groups and domain local groups have different nesting rules, and the learner should state the rule in plain language before interpreting results. The official Microsoft documentation on group scopes is the authority.

The learner then lists users with service principal names using `Get-ADUser -Filter {servicePrincipalName -like "*"} -Properties servicePrincipalName -Server lab.local`. The output includes account names and service identifiers. The learner records each identifier and the host name it references. No attempt is made to request a ticket or authenticate to that service. The observation is recorded because a service account can be a step in a path when it holds broad group membership.

## Reconnaissance Tasks

Reconnaissance repeats a narrow version of the earlier inventory. The learner confirms that the domain controller and member server are alive with a host discovery command limited to the two in-scope addresses. The learner then checks DNS names and banners with `nmap -sV -sT -p 88,135,389,445 192.168.56.20` and `nmap -sV -sT -p 135,445 192.168.56.30`. The purpose is to confirm that the directory and file-sharing services are present, not to find new vulnerabilities.

The learner reviews the baseline inventory and writes a short paragraph that lists the known users, groups, and hosts. Any discrepancy between the baseline and the current directory is recorded with a timestamp. A discrepancy may mean the lab changed between sessions, which affects reproducibility. If the lab changed, the learner restores the snapshot and repeats the check.

The learner also records the tool versions and the current date. This supports the later report and satisfies the evidence standard. Reconnaissance here is a calibration step. It ensures that every later query targets the intended lab state.

## Enumeration Tasks

Enumeration collects the raw material for paths. The learner runs the nested group query from the starting information section and captures the result. For each group the learner writes the direct members and the members inherited through nesting. The `-Recursive` flag in PowerShell expands nesting, while an LDAP query can show the raw `member` and `memberOf` attributes. Using both sources helps the learner see the difference between a direct link and an inherited one.

An illustrative LDAP query for membership is:

```bash
ldapsearch -x -H ldap://192.168.56.20   -b "DC=lab,DC=local"   "(cn=Domain Admins)" member memberOf
```

The learner records every distinguished name returned. A distinguished name is the full path to an object in the directory. The learner converts each into a readable account or group name and writes both forms into the notebook. Keeping the raw form prevents transcription errors.

Next the learner queries service principal names and computer objects. The learner looks for accounts whose service principal name references the member server. The learner also lists computer objects and their group membership. In the lab, a computer object may be a member of a group that grants a right. The learner records the relationship as a possible edge in the path map.

The learner then collects security identifier related attributes where available, such as `objectSid`, and writes them into the notebook as raw values. The learner explains that a token (a temporary object that describes the security context of a process) contains the user identifier and group identifiers, and that access checks compare those identifiers to access control entries. No token is captured from a process. The explanation is conceptual and based on directory data.

## Vulnerability Analysis Tasks

The learner converts relationships into candidate paths. A candidate path is a sequence of edges such as a user who belongs to a nested group that is a member of a privileged group, combined with an account that holds a service principal name on a sensitive host. Each edge must have a precondition. For example, the edge from group membership to a right has the precondition that the user authenticates and receives a token containing that group identifier.

The learner assigns a preliminary severity to each candidate path using CVSS v4.0. The learner should note that CVSS scores a vulnerability, not an attacker narrative. A path that requires an authenticated foothold has a different Attack Vector and Attack Requirements than a remote unauthenticated flaw. The learner reads [[CVSS-v4.0]] and [[Vulnerability-Prioritization]] before scoring. If a path depends entirely on normal administrative design, the learner does not assign a vulnerability score. Instead the learner records it as an exposure to review.

Threat context comes from MITRE ATT&CK techniques that describe privilege escalation and account manipulation. The learner records technique identifiers as references for defensive planning. The learner does not perform the techniques. This distinction is important because ATT&CK is a knowledge base of adversary behavior used by defenders.

Manual verification requires two independent sources for each edge. A nested group membership confirmed by PowerShell is checked again with LDAP. A service principal name confirmed by PowerShell is checked with an LDAP attribute query. If the two sources disagree, the edge is marked unverified. The learner follows [[Manual-Vulnerability-Verification]] and [[False-Positives-VA]] to keep the path map clean.

## Exploitation Validation Tasks

The learner does not exploit any path. Validation means confirming that the map reflects the directory and that each edge has a clear precondition. The learner repeats each membership query once and compares the output to the captured evidence. The learner then removes all credentials and account names from a copy of the map and asks whether the logic still makes sense. If the chain only works because of an assumed password, it is not a valid path from directory data.

Where the instructor provides a benign marker, the learner reads it to confirm the intended relationship. For example, a test group may be named to indicate that it simulates a privileged session relationship. The learner records that the lab uses a simulation and does not claim a real session was observed. Honesty about simulation keeps the report accurate.

The learner writes a short statement that no authentication, ticket request, remote logon, or directory modification occurred. This statement appears in the report under limitations and in the activity log. It makes the safety boundary visible to a reviewer. The principle is drawn from [[Demonstrating-Access-vs-Impact]] and [[Safe-Lab-Simulations]].

The section ends with a reproducibility check. A second learner should be able to rebuild the path map from the notebook and the evidence files. Any step that depends on undocumented instructor action is flagged.

## Privilege Analysis Tasks

The learner analyzes each edge in detail. For a nested group edge the learner explains that group inheritance happens at token creation. When a user logs on, the domain controller builds a token that contains the user identifier and the identifiers of all groups, including nested groups. Access checks use that token. The learner states that no new right is created by nesting; the inherited group already had the right.

For a service principal name edge the learner explains that the identifier pairs a service class with a host name. An account with such an identifier may be used by a service and may hold permissions on that host. The learner notes the precondition that the account can be used to obtain a service ticket in a real environment. The scenario does not obtain a ticket. The learner records the edge as sensitive configuration, not as a proven compromise.

For a computer object edge the learner explains that computer accounts are principals in the directory and can be members of groups. A computer account with group membership inherits the associated rights when a service runs in that computer context. The learner states this in plain language and cites the directory attribute that supports it.

The learner then ranks paths by the sensitivity of the target right and by the strength of the preconditions. A path that needs an authenticated user in a low privilege group may still matter if the target right is broad. A path that needs administrative rights to begin is usually not interesting because the attacker already has what the path provides. This reasoning is the heart of privilege analysis and is described in [[Privilege-Boundary-Analysis]] and [[Horizontal-vs-Vertical-Privilege-Escalation]].

## Evidence Collection Tasks

Evidence includes captured group queries, service principal name queries, attribute searches, and the path map. The learner saves each output to a named file. PowerShell output is saved with `Out-File`. LDAP output is saved with `tee`. Files are never edited after capture. Interpretation goes into a separate note that cites the file name.

The path map is written as both a Mermaid diagram and a table. The table columns are source, edge, target, precondition, evidence file, and verification status. This table becomes the main artifact. A reviewer can check any edge by opening the named file. The learner marks each edge as verified by two sources or unverified.

The learner captures tool versions and the date in a separate metadata note. The learner also records the read-only account name only as a role label such as instructor-provided read-only account, never as a literal credential. No password or token appears anywhere in the evidence set.

The learner checks the evidence folder for accidental secrets. If a broad query returned an attribute that should not be retained, the learner deletes the file and reruns a narrower query. This control follows [[Evidence-Management-ROE]]. The learner also verifies that every finding in the report cites at least one evidence file. An uncited finding is removed.

## Reporting Tasks

The report contains scope, method, path inventory, analysis, findings, recommendations, and limitations. The path inventory uses the table built during evidence collection. The analysis explains token creation and group inheritance in plain language so a non-specialist reader can follow the chain. The learner should read [[Technical-Summary]] and [[Findings-Structure]] before drafting.

Findings are written only for verified weaknesses. A finding about nested privileged group membership states the affected group, the accounts involved by role label, the precondition of an authenticated session, the potential impact of broader rights, the evidence file, and a CVSS v4.0 Base vector with justification. The report does not include commands that would execute the path. It includes only the read-only queries used to discover it.

Recommendations are specific and verifiable. For a nested group issue the learner recommends removing unnecessary membership and then reissuing the same membership query to verify the change. For a service principal name issue the learner recommends using a dedicated account with minimal rights and verifying the account's group membership read-only. Each recommendation includes a verification method.

The limitations section states that no authentication, ticket request, remote logon, or modification occurred and that all relationships were derived from directory data. It also states that the lab uses simulated relationships where applicable. The executive summary uses business language and avoids claiming compromise. The learner ends with a peer review checklist drawn from [[Quality-Checklist]].

## Expected Observations

A correctly prepared lab produces illustrative output similar to the following. Actual names and values depend on the build and must not be copied into evidence.

```text
# Get-ADGroupMember -Identity "Domain Admins" -Server lab.local -Recursive
Name          objectClass
svc_backup    user
admin_carla   user
helpdesk_adm  group

# Get-ADUser -Filter {servicePrincipalName -like "*"} -Properties servicePrincipalName
Name        servicePrincipalName
svc_backup  HTTP/srv01.lab.local
```

The learner interprets this as a service account that is a member of a privileged group through nesting and holds a service principal name for the member server. The path edge is recorded with a precondition that the account can be used in an authenticated context. The learner does not treat the observation as proof that the account is compromised.

```text
# ldapsearch -x -H ldap://192.168.56.20 -b "DC=lab,DC=local" "(cn=helpdesk_adm)" member
member: CN=admin_carla,CN=Users,DC=lab,DC=local
```

This confirms the nested link from a second source. The learner now marks the nested edge as verified. If the two sources disagreed, the edge would be marked unverified and excluded from findings. Consistency across sources is the expected and required observation.

## Hints

If `Get-ADGroupMember -Recursive` returns fewer names than expected, check that the group scope allows nesting and that the query targets the domain controller. If LDAP membership output uses distinguished names that are hard to read, write both the raw value and the converted name in the notebook. If a service principal name query returns nothing, confirm that the filter syntax matches the cmdlet's expected form and that the account actually has the attribute in this lab build.

If a path seems to require a password, stop. That is a sign the analysis has crossed from directory data into credential access. The scenario does not need it. Remove that edge and continue with relationships that are visible read-only. If the instructor's marker values are unclear, ask for clarification rather than guessing. A guessed edge is worse than a missing one.

When writing the report, keep the phrase possible path rather than successful attack. The learner did not execute anything. Precision in language protects the integrity of the report and keeps it inside the safety boundary.

## Common Mistakes

The first mistake is executing a discovered path to prove it. That violates scope and teaches the wrong lesson. The second mistake is confusing a right with a privilege. A right is an authorization to perform an action such as logging on interactively. A privilege is an ability such as loading a device driver. The learner should state which one an edge conveys.

A third mistake is assigning a CVSS score to normal administrative design. A group that grants administrative rights is not a vulnerability by itself. A fourth mistake is using one source for an edge. Two independent sources are required. A fifth mistake is including executable attack commands in the report. The report contains discovery queries only.

Learners also forget preconditions. An edge without a precondition is not analyzable. Finally, some learners treat a simulated lab marker as a real observation. The report must say when a relationship is simulated.

## Cleanup Instructions

The learner closes all directory connections and logs off the Windows management machine. No group membership, access control entry, or account property was changed, so the directory should match the snapshot. The learner restores the domain controller and member server snapshots and records the snapshot names and restore time. The attacker workstation evidence folder is retained for grading.

The learner verifies restoration with one read-only group query and confirms the expected membership. If the instructor created marker values for the exercise, the instructor removes them after the session. The learner records that removal. The learner must not clear event logs on any target. Log deletion is prohibited and would undermine the activity log.

Temporary files that contain broad directory output are deleted if they include unintended attributes. The virtual switch remains internal only. The learner confirms that no adapter is bridged to a public network. The cleanup note states that no authentication or modification occurred. Cleanup follows [[Cleanup-and-Restoration]].

## Discussion Questions

1. Why does a nested group inherit rights without creating a new right of its own?
2. What is the difference between a right and a privilege in Windows, and which one does group membership usually convey?
3. Why is a service principal name sensitive even when no ticket is requested during the assessment?
4. How does the precondition on an edge change the severity of a path?
5. Why should a report include discovery queries but not commands that execute a path?
6. What evidence would convince a reviewer that a path is real without demonstrating access?
7. Which hardening change breaks the most paths in this lab, and how would the learner verify that change read-only?

## Further Learning Resources

The learner should read [[Active-Directory-Privilege-Escalation-Concepts]], [[Privilege-Boundary-Analysis]], [[Windows-Security-Token-Model]], [[Horizontal-vs-Vertical-Privilege-Escalation]], and [[User-and-Group-Enumeration-PE]]. The baseline scenario [[AD-Enumeration-Scenario]] and the related [[AD-Trust-Analysis-Scenario]] provide context. [[SUID-and-SGID-PE]] and [[Windows-Services-PE]] offer cross-platform comparisons of privilege mechanisms.

Official Microsoft documentation on group scopes, tokens, and service principal names is the primary reference. MITRE ATT&CK provides defensive context. FIRST CVSS v4.0 documentation supports scoring. The learner should also review [[Scope-Definition]] and [[Evidence-Collection]]. Rebuilding the lab with different group membership is a safe way to practice. The learner must use fresh snapshots and instructor approval before changing the lab.

## Cross-References

- Concepts: [[Active-Directory-Privilege-Escalation-Concepts]], [[Privilege-Boundary-Analysis]], [[Windows-Security-Token-Model]]
- Method: [[Horizontal-vs-Vertical-Privilege-Escalation]], [[User-and-Group-Enumeration-PE]], [[Demonstrating-Access-vs-Impact]]
- Baseline: [[AD-Enumeration-Scenario]], [[AD-Trust-Analysis-Scenario]]
- Tools: [[PowerShell-Enumeration-Commands]], [[LDAP-Enumeration]]
- Quality: [[Manual-Vulnerability-Verification]], [[Evidence-Collection]]

## References

- [Active Directory Domain Services Overview](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview) - Microsoft. Accessed 2026-11-26.
- [Group Policy Overview](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/gpupdate) - Microsoft. Accessed 2026-11-26.
- [MITRE ATT&CK T1098: Account Manipulation](https://attack.mitre.org/techniques/T1098/) - MITRE. Accessed 2026-11-26.
- [NIST Special Publication 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) - NIST. 2008. Accessed 2026-11-26.
- [CVSS v4.0 Specification](https://www.first.org/cvss/v4.0/) - FIRST. 2023. Accessed 2026-11-26.
- [MITRE CVE Program](https://www.cve.org/) - MITRE. Accessed 2026-11-26.
- [MITRE CWE](https://cwe.mitre.org/) - MITRE. Accessed 2026-11-26.
- [BloodHound Documentation](https://bloodhound.readthedocs.io/) - BloodHound Community. Accessed 2026-11-26.
