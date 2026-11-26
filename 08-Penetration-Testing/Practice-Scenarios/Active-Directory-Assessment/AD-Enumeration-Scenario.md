---
title: Active Directory Enumeration Scenario
aliases:
  - AD Enumeration Lab
  - Domain Enumeration Scenario
tags:
  - penetration-testing
  - scenario
  - active-directory
  - enumeration
type: scenario
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Active-Directory-Assessment
difficulty: intermediate
---

# Active Directory Enumeration Scenario

> [!info]+ Key idea
> In this scenario the learner enumerates a fictional Windows domain from a local lab attacker machine and builds an evidence-based map of users, groups, hosts, and domain structure without gaining unauthorized access.

> [!warning]+ Authorized labs only
> Perform every action in this note on personal virtual machines, isolated lab networks, CTF platforms, or systems with written permission. Technical reachability never equals authorization. Do not scan, exploit, or alter public systems or third-party infrastructure.

> [!note]+ Platform availability
> Verify availability, account rules, and licensing for every named tool or lab platform before use.

## Scenario Title

Active Directory Enumeration Scenario. This scenario asks the learner to map a fictional Windows domain named `lab.local` from an attacker virtual machine that sits on the same isolated network. The learner must identify domain controllers, enumerate users and groups, discover member hosts, and record every finding with a timestamp and a tool name. The scenario stops at enumeration. It does not ask the learner to authenticate with stolen credentials, to move laterally, or to change domain state. The goal is a verified inventory that can feed a later privilege-path assessment.

Active Directory (a Microsoft directory service that stores objects such as users, computers, and groups and manages authentication through Kerberos and LDAP) is a common identity system in enterprise networks. A tester who cannot list the objects in a domain cannot reason about trust or privilege. This scenario builds that foundation safely.

## Difficulty Level

Intermediate. The learner should already understand TCP port states, DNS records, and the difference between reconnaissance, scanning, and enumeration. The learner should be comfortable with a Linux command line and with reading structured text output. No prior Active Directory administration experience is required because the scenario explains each directory concept when it first appears. A learner new to Microsoft directory services should read [[Active-Directory-Enumeration]] and [[Windows-Domain-Enumeration]] before starting.

The difficulty comes from interpretation, not from tool complexity. Many enumeration commands produce large, noisy output. The learner must decide which lines are facts and which are artifacts. For example, a service principal name (a Kerberos identifier that binds a service to an account) can reveal a host name even when DNS is incomplete. Recognizing that requires care rather than advanced skill.

## Estimated Completion Time

Three to four hours for a first attempt. The time includes roughly thirty minutes of lab setup and snapshot verification, one hour of network and port enumeration, one hour of directory-specific enumeration with `ldapsearch` and `enum4linux-ng`, thirty minutes of correlation and note taking, and thirty minutes for the report and cleanup. A learner who has completed the network scanning and service enumeration scenarios may finish in about two hours. A learner who must install and configure the lab tools should reserve extra time. The estimate assumes the isolated lab is already built and that snapshots exist.

## Learning Objectives

After completing this scenario the learner can:

1. Explain what Active Directory stores and why enumeration matters before any deeper assessment.
2. Identify a domain controller using DNS service records and port patterns.
3. Use `ldapsearch` to query a directory over LDAP (a protocol for reading and writing directory entries) and interpret the returned entries.
4. Use `enum4linux-ng` to collect SMB (a file-sharing protocol) and domain information and separate reliable output from noise.
5. Distinguish authenticated enumeration from anonymous enumeration and explain why each produces different data.
6. Correlate users, groups, and host names into a single inventory.
7. Record evidence with tool names, timestamps, and target addresses.
8. Describe defensive controls that reduce directory exposure.

Each objective maps to a task in the sections below. The learner should tick an objective only after writing the corresponding observation into the lab notebook with supporting output.

## Background Story

A fictional training company, Northwind Labs, has built a small Windows domain in an isolated virtual network for a security course. The company asks the learner to act as an authorized tester. The written engagement letter lists exactly one in-scope network segment and three named domain hosts. The letter excludes all other systems and forbids any change to domain objects. The goal of the engagement is to produce an inventory that the company can use to harden its identity configuration.

The story is narrow. No real organization is involved. All addresses and names are fictional and `lab.local` is used only inside the lab. The learner plays a tester new to directory services. The domain controller address is known from the build sheet. Everything else must be discovered.

This framing matters for safety. A real engagement begins with written authorization and a defined scope. Practicing that discipline in a lab builds the habit. Every action must be traceable to the scope statement.

## Lab Architecture

The lab runs on a single host machine with virtualization software. Three virtual machines connect to an internal-only virtual switch. The first machine is the attacker workstation, a Linux distribution such as Kali or a Debian system with enumeration tools installed. The second machine is a Windows Server domain controller for `lab.local` with the Directory Services role installed. The third machine is a Windows member server joined to the domain. An optional fourth machine is a Windows client joined to the domain.

The virtual switch is internal only and the target segment has no route to the internet. This prevents accidental public scans. The learner verifies isolation before starting. Snapshots of all target virtual machines must exist before the first command, and the domain controller snapshot must include its directory state.

The domain uses a single site and a single domain controller. The server runs DNS and LDAP over port 389 and secure LDAP over port 636. SMB is available on port 445. Kerberos is available on port 88. Remote procedure call (a mechanism for a program to request a service from another program on a network) is available on port 135. These ports define the enumeration surface. The learner should confirm them with a scan rather than assume them from the build sheet.

## Required Software

On the attacker workstation the learner needs Nmap for port and service discovery, `dig` and `nslookup` for DNS queries, OpenLDAP utilities for `ldapsearch`, and `enum4linux-ng` for SMB and domain enumeration. Optional tools include PowerShell with the ActiveDirectory module on a Windows management host and BloodHound with SharpHound for relationship mapping. The learner should install tools from the operating system package manager or from official project repositories only.

Installation example on a Debian-based attacker machine (illustrative commands, run only in the lab):

```bash
sudo apt-get update
sudo apt-get install -y nmap dnsutils ldap-utils enum4linux-ng
```

The learner must check each tool's help output before use. For example, `ldapsearch -H` shows the connection syntax and `-b` selects the search base. Running a tool without reading its help is a common source of false findings. The member server and domain controller need no extra software beyond a default domain installation. All tools used here have legitimate administrative purposes. The learner uses them only against the fictional in-scope hosts.

## Network Topology

The isolated network uses the address range `192.168.56.0/24`. The attacker workstation is `192.168.56.10`. The domain controller and DNS server is `192.168.56.20` with host name `dc01.lab.local`. The member server is `192.168.56.30` with host name `srv01.lab.local`. An optional Windows client is `192.168.56.40`. No default gateway is required for the target segment.

```mermaid
flowchart TD
  A["Attacker VM 192.168.56.10"] -->|DNS and LDAP queries| B["Domain Controller 192.168.56.20"]
  A -->|SMB and RPC queries| C["Member Server 192.168.56.30"]
  A -->|SMB queries| D["Optional Client 192.168.56.40"]
  B -->|DNS service records| A
  C -->|Domain membership| B
  D -->|Domain membership| B
```

The diagram shows that the attacker talks directly to each in-scope host and that member machines depend on the domain controller. The learner should read the diagram as a map of allowed conversations. Every arrow represents a query that the engagement letter permits. The attacker never contacts an address outside `192.168.56.0/24`. If a tool tries to reach an external update service, the learner must stop it and configure the tool for offline use.

## Scope and Authorization

Before any technical action the learner must read and accept the fictional engagement letter stored in the lab folder. The letter names the scope as the three addresses `192.168.56.20`, `192.168.56.30`, and `192.168.56.40` inside the isolated network. It authorizes passive observation, DNS queries, TCP and UDP scanning, service banners, and anonymous or unauthenticated directory queries. It prohibits authentication with real accounts, modification of directory objects, denial of service, and any contact with systems outside the named addresses.

The letter also defines a test window and an emergency stop contact. In the fictional exercise the window is any time the learner is alone with the lab. The emergency stop is to power off the virtual switch. The learner should write the scope statement at the top of the notebook and initial it. This habit mirrors the guidance in [[Scope-Definition]] and [[Technical-Access-vs-Authorization]]. Technical access to a host does not grant permission to test it. Only the letter does.

The learner must also respect data handling rules from [[Data-Handling-and-Privacy]]. Although the directory contains only fictional accounts, the learner should treat each user name as sensitive and avoid copying it into public notes or shared repositories. Evidence stays inside the lab folder. If the learner is unsure whether an action is in scope, the safe choice is to stop and ask.

## Initial Conditions

The attacker workstation is powered on with a static address of `192.168.56.10` and a working network interface. The domain controller and member server are powered on and joined to `lab.local`. Snapshots exist for all target machines. The learner has read the engagement letter and has verified that the virtual switch is internal only. No credentials are provided. The learner should not attempt to guess or obtain credentials during this scenario.

The lab build sheet gives two starting facts: the domain name is `lab.local` and the domain controller address is `192.168.56.20`. Everything else must be discovered. The learner should confirm the attacker machine can reach the domain controller with a simple connectivity check such as a single ICMP echo request. If ICMP is blocked, that is a useful observation and not a failure. The learner then proceeds to port scanning.

Before starting, record the snapshot names and the current date and time in the notebook. This creates a chain of custody that will matter during cleanup. The learner should also confirm that no other virtual machine on the host is running a service that listens on the lab addresses. Cross-contamination between labs is a frequent source of confusing results.

## Starting Information

The learner starts with the domain name `lab.local`, the domain controller address `192.168.56.20`, and the network range `192.168.56.0/24`. The learner also knows that the member server is named `srv01` from the build sheet, but its address must be confirmed through DNS. No user names, passwords, or group names are provided. The scenario expects the learner to derive those from anonymous queries.

A useful first step is to query DNS for the domain controller's service records. A service record (a DNS record that maps a service name to a host and port) such as `_ldap._tcp.lab.local` reveals the LDAP server. A command such as `dig +short SRV _ldap._tcp.lab.local` returns the target host name and port. The learner should write the raw output into the notebook before interpreting it. The interpretation is that the domain advertises an LDAP service on the returned host.

The learner resists jumping to exploitation. Enumeration quality determines the value of every later phase. A missed group can hide a privilege path. Starting information is thin so the learner practices disciplined discovery.

## Reconnaissance Tasks

Reconnaissance in this scenario is limited to the isolated network and to information the lab itself provides. The learner begins with DNS. Run `dig @192.168.56.20 lab.local AXFR` to attempt a zone transfer. A zone transfer is a DNS mechanism that copies the entire zone from a primary server to a secondary server. In a lab it may be allowed or refused. Either result is evidence: a successful transfer lists many records, while a refusal shows that the server restricts transfers to authorized secondaries.

Next the learner queries specific record types. Use `dig @192.168.56.20 +short A srv01.lab.local` to resolve the member server address. Use `dig @192.168.56.20 +short SRV _ldap._tcp.lab.local` and `dig @192.168.56.20 +short SRV _kerberos._tcp.lab.local` to identify service hosts. Use `dig @192.168.56.20 +short PTR 20.56.168.192.in-addr.arpa` for a reverse lookup of the domain controller. Each command should be recorded with its output.

Use `nmap -sn 192.168.56.0/24` for host discovery and confirm only expected addresses respond. Any unexpected responder is out of scope until the letter is amended. Write a short paragraph listing the live hosts and explaining why DNS and Nmap agree or disagree.

Finally the learner checks timing and logging awareness. In a real engagement, reconnaissance creates DNS logs. The learner should note in the report that directory queries can be logged by the domain controller. This is a defensive observation and it supports the detection section of the final report.

## Enumeration Tasks

Enumeration begins with port and service discovery. Run `nmap -sV -sT -p 53,88,135,139,389,445,636 192.168.56.20` against the domain controller and a narrower scan against the member server. Read the service names and versions carefully. Port 389 with a service name of `ldap` and a Microsoft product string confirms the directory service. Port 445 with `microsoft-ds` confirms SMB.

Next the learner queries LDAP anonymously. Use the following illustrative command, replacing the base distinguished name with the one discovered from DNS and the domain name:

```bash
ldapsearch -x -H ldap://192.168.56.20 -b "DC=lab,DC=local" "(objectClass=person)" sAMAccountName displayName
```

The `-x` flag selects simple authentication, which in this lab means an anonymous bind because no credentials are supplied. `-H` gives the LDAP URL. `-b` sets the base distinguished name, which is the root of the directory tree. The filter `(objectClass=person)` selects user objects. The final arguments are attributes to return. If the server denies anonymous binds, the learner records the refusal and explains that the domain is configured to require authentication, which is a positive hardening finding.

The learner then runs `enum4linux-ng -A 192.168.56.20` to collect SMB and domain information. The `-A` flag requests all checks that do not require credentials. The output includes a server list, share list, and user list where permitted. The learner must mark each line as confirmed, refused, or ambiguous. For example, a user list returned by a null session is confirmed only if the tool reports success. A blank list with an error message is a refusal, not an empty directory.

If PowerShell is available on a Windows management host, the learner may use `Get-ADUser -Filter * -Server lab.local` with an authorized lab account supplied by the instructor. These commands are read-only. The learner must not reuse the account outside the lab.

The section ends with correlation. The learner merges the DNS host names, the Nmap service inventory, the LDAP user list, and the SMB share list into one table. Each row carries a source column so a reviewer can trace it back to a tool. This table is the main deliverable of the enumeration phase.

## Vulnerability Analysis Tasks

Vulnerability analysis in this scenario means evaluating the exposure revealed by enumeration, not exploiting it. The learner reviews the inventory and asks which facts weaken the domain's security posture. Common observations in this lab include anonymous LDAP reads, SMB null sessions, verbose banners that disclose a Windows build number, and DNS zone transfers that succeed without authorization.

For each observation the learner assigns a preliminary severity using CVSS v4.0 (a standard method for scoring vulnerability severity). The learner should read [[CVSS-v4.0]] before scoring. Under CVSS v4.0 the Base score uses the new Attack Requirements metric, and User Interaction uses Passive or Active values. Scope is retired and impact is split into Vulnerable System and Subsequent System metrics. A learner who uses an old CVSS v3 template will produce an invalid vector. The scenario asks for a CVSS-B (Base) vector only, because environmental context is added later in the full assessment scenarios.

The learner also checks threat context. Query the CISA Known Exploited Vulnerabilities catalog for any version string found in banners. The catalog entry count changes daily, so the learner must not quote a fixed number. If a product version appears in the catalog, the learner records the catalog identifier and the date checked. The learner may also consult EPSS (a score that predicts the probability of exploitation) to rank findings, while remembering that a score is a prediction and not proof of exploitability.

Manual verification is required. If Nmap reports an open LDAP port, the learner confirms with `ldapsearch`. If the tool reports a null session, the learner confirms with `smbclient -L //192.168.56.20 -N` where `-N` suppresses the password prompt. A finding stays unverified until two independent observations agree. This discipline is described in [[Manual-Vulnerability-Verification]] and prevents scanner noise from entering the report.

The learner writes a short paragraph that separates exposure from vulnerability. An open port is exposure. Anonymous read of the entire directory is a weakness. A weakness becomes a finding only when the learner can state the impacted asset, the precondition, and the potential consequence in business terms.

## Exploitation Validation Tasks

This scenario does not ask the learner to exploit the domain. Exploitation validation is represented by careful confirmation that a reported weakness is real and bounded. The learner may perform a harmless read-only check that proves an anonymous query returns data, such as repeating the `ldapsearch` command once and confirming the same entries. That repetition is a validation step, not an attack. It demonstrates that the result is stable and not a tool artifact.

If the engagement letter explicitly permits a proof of concept, the instructor may provide a benign marker object in the directory, such as a test user with a clearly fictional name. The learner reads that marker through LDAP and records it. The learner does not create, modify, or delete objects. The marker exists only to show that read access works. This approach follows the principle in [[Safe-Validation-in-Labs]] of demonstrating access without expanding it.

The learner avoids credential theft entirely. No password guessing, ticket extraction, hash capture, or token manipulation belong here. The scenario is about inventory, not access. This boundary protects the learner from unsafe habits on a real network.

The final validation task is a reproducibility check. The learner writes the exact commands, target addresses, and tool versions into the notebook. A second learner should be able to repeat each step and obtain the same result. If a command cannot be repeated because the lab state changed, the learner notes the dependency and restores the snapshot before repeating. Reproducibility is a core requirement of [[Reproduction-Steps]] and [[Evidence-and-Screenshots]].

## Privilege Analysis Tasks

The learner analyzes privilege only at the level visible through anonymous enumeration. Group membership is the main source of information. Use `ldapsearch` with a filter for group objects and the `member` attribute to list group members. In a typical lab the Domain Admins group contains a small number of accounts, while Domain Users contains many. The learner records the names and counts but does not attempt to use any account.

The learner then explains what each group means. Domain Admins is a security group whose members have broad administrative rights across the domain. Enterprise Admins has rights across all domains in a forest (a collection of domains that share a common schema and trust). Domain Users is the default group for all domain accounts. Understanding these distinctions prepares the learner for [[AD-Privilege-Path-Scenario]] without revealing that scenario's solution.

The learner also examines service principal names from LDAP output. A service principal name pairs a service class with a host name and a realm. In a lab, an account that holds a service principal name for the domain controller may indicate a service account. The learner records the observation and flags it as a lead for a later assessment. No action is taken on the lead. This is the difference between analysis and access.

Finally the learner checks whether anonymous enumeration itself creates a privilege concern. If the directory reveals group membership and host names to an unauthenticated observer, that is information disclosure. The learner describes the risk as reconnaissance enablement: an attacker with network access could plan a targeted attack with less effort. The report should state this in business language rather than as a technical curiosity.

## Evidence Collection Tasks

Evidence in this scenario is text. The learner captures raw command output into files inside the lab folder and writes a short interpretation next to each file. Use `tee` to save output while keeping it visible, for example `nmap -sV -sT -p 53,88,135,389,445,636 192.168.56.20 | tee nmap-dc01.txt`. The learner must not edit the captured file. If a comment is needed, it goes into a separate note.

Each evidence file must have a name that identifies the target and the tool. Each note entry must contain the date, the exact command, the target address, and one sentence of interpretation. The learner should record tool versions with `nmap --version` and `ldapsearch -Vv` so a reviewer can judge output format changes. Timestamps can be added with the shell `date` command written into the note, not injected into the evidence file.

The learner captures screenshots only where text cannot express the observation, such as a graphical directory tool view. Screenshots must show the tool title bar and the target address so they can be attributed. No personal data appears because the domain is fictional. The learner stores evidence in a folder named with the scenario and the date.

Evidence quality is judged by traceability. A reviewer should be able to answer three questions from the evidence set: what was queried, what came back, and what the tester concluded. If any question cannot be answered, the learner repeats the task and recaptures the output. This standard is described in [[Evidence-Collection-PE]] and [[Evidence-Collection]].

## Reporting Tasks

The learner writes a short report with four parts. The first part restates the scope and authorization using the fictional engagement letter. The second part lists the live hosts and open ports in a table. The third part lists directory objects discovered, grouped into users, groups, and hosts. The fourth part contains findings with severity, evidence file names, and remediation suggestions.

Each finding follows the structure in [[Findings-Structure]]. It states the title, the affected asset, the precondition, the observation, the impact, the evidence reference, the severity with a CVSS v4.0 vector, and the remediation. For example, a finding about anonymous LDAP read would name the domain controller, note that no credentials were required, explain that directory data was disclosed, and recommend requiring authenticated binds and restricting network access to LDAP.

The executive summary uses plain language. It says that the tester mapped the domain from an unauthenticated position and that configuration changes would reduce exposure. It does not claim compromise. The report stays focused on verified facts and business impact.

The learner ends with a limitations section. It states that no authenticated testing was performed, that exploitation was out of scope, and that results apply only to the lab snapshot from a specific date. Limitations are a sign of rigor, not weakness. See [[Testing-Limitations]] for guidance. The report is peer reviewed by a second learner who checks that every claim has an evidence reference.

## Expected Observations

A correctly configured lab typically produces the following observations, shown as illustrative example output. Actual output depends on the build and should not be copied into evidence.

```text
# dig +short SRV _ldap._tcp.lab.local
0 100 389 dc01.lab.local.

# nmap -sV -sT -p 53,88,135,389,445,636 192.168.56.20
PORT    STATE SERVICE      VERSION
53/tcp  open  domain       Microsoft DNS
88/tcp  open  kerberos-sec Microsoft Windows Kerberos
135/tcp open  msrpc        Microsoft Windows RPC
389/tcp open  ldap         Microsoft Windows Active Directory LDAP
445/tcp open  microsoft-ds Windows Server SMB
636/tcp open  ldapssl      Microsoft Windows LDAP over TLS
```

The learner should interpret this as a domain controller that advertises directory, authentication, and file-sharing services. The SRV record agrees with the LDAP port. If `dig AXFR` is refused, the learner records that as a positive control. If `ldapsearch` returns entries, the learner notes the exact attributes returned. If `enum4linux-ng` reports a null session failure, the learner records the refusal and does not treat it as an empty directory.

The key expected observation is consistency. DNS, Nmap, and LDAP should point to the same host. A mismatch usually means a typo in the base name or a tool run against the wrong address. Recheck scope rather than calling it a vulnerability.

## Hints

If DNS queries return nothing, confirm the resolver address with `cat /etc/resolv.conf` and query the domain controller explicitly with `dig @192.168.56.20`. Lab resolvers often point to the host machine instead of the domain controller. If `ldapsearch` returns an error about invalid credentials, add `-x` and confirm that no password flag is present. If the base distinguished name is wrong, derive it from the domain name by converting `lab.local` into `DC=lab,DC=local`.

If `enum4linux-ng` output is very long, redirect it to a file and search within the file rather than reading it all on screen. Use `grep -i` to find lines about users, groups, or shares. If a port appears filtered, check that the virtual machine is powered on and that the virtual switch is internal only. If a scan returns a host that is not in scope, stop and do not probe it further.

When in doubt, use a narrow LDAP filter. It is easier to interpret and creates fewer logs.

## Common Mistakes

The first common mistake is treating a refused query as proof that no data exists. A refusal means the server requires stronger credentials. The learner must record the refusal and move on. The second mistake is using an old CVSS v3 vector in a CVSS v4.0 report. CVSS v4.0 removes Scope and adds Attack Requirements. The third mistake is copying inventory data from the build sheet into evidence as if it were discovered. Evidence must come from a tool run against the target.

A fourth mistake is scanning outside the named addresses. In a virtual lab this may reach the host machine or a public address through a misconfigured adapter. The learner must verify isolation before scanning. A fifth mistake is attempting authentication or credential access during an enumeration-only scenario. That crosses the engagement boundary and destroys the learning goal. A sixth mistake is writing findings without a precondition statement. A weakness that has no precondition cannot be evaluated.

Finally, learners skip the correlation table. Without it, the report becomes a list of tool dumps. Correlation is where enumeration turns into knowledge.

## Cleanup Instructions

Cleanup restores the lab to its starting state and removes all test artifacts. The learner first stops every running enumeration tool and closes terminal sessions that hold connections. The learner then deletes temporary files from the attacker workstation that are not part of the evidence set. Evidence stays in the lab folder for grading. The learner must not clear logs on the domain controller. Log deletion is prohibited by the engagement letter and by the safety rules of this vault.

Next the learner restores the snapshots of the domain controller and the member server taken before the scenario. Restoring a snapshot returns directory state and configuration to the baseline. The learner verifies restoration by repeating one DNS query and confirming the expected record. The attacker workstation may be kept as is or restored from its own snapshot. The virtual switch remains internal only.

The learner writes a cleanup note listing the snapshot names, restore time, and a statement that no domain object was modified. The note completes the chain of custody. Cleanup is detailed in [[Cleanup-and-Restoration]].

## Discussion Questions

1. Why does a tester enumerate a domain before analyzing privilege paths? What would be missed if the tester skipped this step?
2. How does an anonymous LDAP query differ from an authenticated one in the data returned and in the logs created?
3. A DNS zone transfer succeeds in the lab. What control should the administrator add, and how would the tester verify the control after remediation?
4. Why must a finding include a precondition? Give an example from this scenario.
5. Explain the difference between information disclosure and privilege escalation using an observation from the lab.

## Further Learning Resources

The learner should read [[Active-Directory-Enumeration]], [[Windows-Domain-Enumeration]], and [[LDAP-Enumeration]] for directory concepts. [[SMB-Enumeration]] and [[NetBIOS-Enumeration]] explain the protocol side of `enum4linux-ng` output. [[PowerShell-Enumeration-Commands]] and [[LDAP-and-SNMP-Utilities]] cover tool syntax in more depth. For the next step in the assessment, see [[AD-Trust-Analysis-Scenario]] and [[AD-Privilege-Path-Scenario]], which build on the inventory produced here. The matching walkthrough is [[AD-Enumeration-Solution]], which the learner should open only after completing the tasks.

For standards, consult the Microsoft Active Directory documentation, the Nmap reference guide, and NIST SP 800-115. The learner should also review [[Scope-Definition]] and [[Evidence-Collection]]. Repeating the scenario after disabling anonymous binds is a safe way to learn verification.

## Cross-References

- Directory concepts: [[Active-Directory-Enumeration]], [[Windows-Domain-Enumeration]], [[LDAP-Enumeration]]
- SMB side: [[SMB-Enumeration]], [[NetBIOS-Enumeration]], [[smbclient-and-enum4linux-ng]]
- Tools: [[Nmap-for-Enumeration]], [[LDAP-and-SNMP-Utilities]], [[PowerShell-Enumeration-Commands]]
- Method: [[Scope-Definition]], [[Evidence-Collection]], [[Findings-Structure]]
- Adjacent scenarios: [[AD-Trust-Analysis-Scenario]], [[AD-Privilege-Path-Scenario]]
- Walkthrough: [[AD-Enumeration-Solution]]

## References

- [Active Directory Domain Services Overview](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview) - Microsoft. Accessed 2026-11-26.
- [Kerberos Authentication Overview](https://learn.microsoft.com/en-us/windows-server/security/kerberos/kerberos-authentication-overview) - Microsoft. Accessed 2026-11-26.
- [LDAP Overview](https://learn.microsoft.com/en-us/windows/win32/adsi/ldap-provider) - Microsoft. Accessed 2026-11-26.
- [Nmap Reference Guide](https://nmap.org/book/man.html) - Nmap Project. Accessed 2026-11-26.
- [MITRE ATT&CK T1046: Network Service Discovery](https://attack.mitre.org/techniques/T1046/) - MITRE. Accessed 2026-11-26.
- [NIST Special Publication 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) - NIST. 2008. Accessed 2026-11-26.
- [CVSS v4.0 Specification](https://www.first.org/cvss/v4.0/) - FIRST. 2023. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/latest/) - OWASP. Accessed 2026-11-26.
- [RFC 1035: Domain Names - Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035) - IETF. 1987. Accessed 2026-11-26.
