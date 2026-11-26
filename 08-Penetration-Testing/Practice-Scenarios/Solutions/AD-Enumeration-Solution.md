---
title: Active Directory Enumeration Solution
aliases:
  - AD Enumeration Walkthrough
tags:
  - penetration-testing
  - solution
  - active-directory
  - enumeration
type: solution
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Solutions
difficulty: intermediate
---

# Active Directory Enumeration Solution

> [!info]+ Key idea
> This walkthrough builds a verified Active Directory inventory from DNS, LDAP, and SMB queries in an authorized lab and explains why each query comes before the next.

> [!warning]+ Authorized labs only
> Perform every action in this note on personal virtual machines, isolated lab networks, CTF platforms, or systems with written permission. Technical reachability never equals authorization. Do not scan, exploit, or alter public systems or third-party infrastructure.

> [!note]+ Platform availability
> Verify availability, account rules, and licensing for every named tool or lab platform before use.

## Scenario Recap

This solution matches [[AD-Enumeration-Scenario]]. The learner had to map the fictional `lab.local` domain from an attacker workstation without authenticating as a user or changing directory state. The scenario asked for DNS records, port confirmation, anonymous LDAP queries, SMB enumeration, and a correlated inventory.

The domain controller is `dc01.lab.local` at `192.168.56.20`. The attacker workstation is `192.168.56.10`. Only the named domain hosts are in scope. Confirm isolation and snapshots before starting. Read the scenario letter first.

## Prerequisites and Lab Setup

You need Nmap, `dig`, `ldapsearch`, and `enum4linux-ng` installed. Record versions. You should know how to derive a base distinguished name from a domain name. For `lab.local` the base is `DC=lab,DC=local`.

Read [[Active-Directory-Enumeration]], [[LDAP-Enumeration]], and [[DNS-Reconnaissance]] before starting. Understand that LDAP is a protocol for reading directory entries and that anonymous bind means no credentials are supplied. A refusal is a hardening observation, not an empty directory.

## Validation Approach

The method follows a dependency chain. DNS identifies the server. A port scan confirms the service. LDAP reads the directory. SMB adds host and share detail. Correlation joins the results. The diagram shows the order.

```mermaid
flowchart TD
  A["DNS SRV lookup"] --> B["Confirm LDAP port 389"]
  B --> C["Anonymous LDAP search"]
  C --> D["SMB enumeration"]
  D --> E["Correlate into inventory"]
  E --> F["Report findings and limits"]
```

Do not authenticate with any account. The lab is designed to finish anonymously. If a query refuses, record the refusal and continue.

## Step 1: Find the LDAP server with DNS

### Why this step

A service record maps a service name to a host. Querying `_ldap._tcp.lab.local` tells you which host advertises LDAP. This is more reliable than guessing from the domain name.

### Command

```bash
dig @192.168.56.20 +short SRV _ldap._tcp.lab.local
```

### Illustrative output (NOT_TESTED)

```text
0 100 389 dc01.lab.local.
```

### Interpretation

The record names `dc01.lab.local` on port 389. Record the raw line. This identifies the domain controller and confirms that DNS publishes the directory service.

### Common errors and limits

If the query returns nothing, confirm the resolver address and the zone name. Do not guess a server.

## Step 2: Confirm LDAP and related ports

### Why this step

A service record says what should exist. A port scan says what is actually reachable. Confirm LDAP and the related domain ports before attempting directory queries. This prevents wasted time and out of scope probing.

### Command

```bash
nmap -sV -sT -p 53,88,135,389,445,636 192.168.56.20
```

### Illustrative output (NOT_TESTED)

```text
PORT    STATE SERVICE      VERSION
53/tcp  open  domain       Microsoft DNS
88/tcp  open  kerberos-sec Microsoft Windows Kerberos
389/tcp open  ldap         Microsoft Windows Active Directory LDAP
445/tcp open  microsoft-ds Windows Server SMB
636/tcp open  ldapssl      Microsoft Windows LDAP over TLS
```

### Interpretation

The host offers DNS, Kerberos, LDAP, SMB, and secure LDAP. Record the version strings. Port 389 confirms the service advertised by DNS. Do not probe other ports.

### Common errors and limits

A filtered port may mean a firewall. Record the state rather than assuming the service is absent.

## Step 3: Query the directory anonymously

### Why this step

An LDAP search reads objects that the server allows an anonymous observer to see. The `-x` flag selects simple authentication with no credentials. The base sets the root of the tree. The filter selects user objects and returns two attributes.

### Command

```bash
ldapsearch -x -H ldap://192.168.56.20 -b "DC=lab,DC=local" "(objectClass=person)" sAMAccountName displayName
```

### Illustrative output (NOT_TESTED)

```text
dn: CN=admin_carla,CN=Users,DC=lab,DC=local
sAMAccountName: admin_carla
displayName: Carla Admin

dn: CN=labuser,CN=Users,DC=lab,DC=local
sAMAccountName: labuser
```

### Interpretation

The anonymous bind succeeded and returned two accounts. Record the raw output. This is evidence of information disclosure. Do not attempt to authenticate as either account.

### Common errors and limits

If the server returns an error about invalid credentials, the anonymous bind is refused. Record that as a hardening observation.

## Step 4: Enumerate SMB information

### Why this step

SMB enumeration adds machine and share detail that LDAP may not show. The `-A` flag requests all checks that need no credentials. Redirect output to a file because it is long. Read the file rather than the screen.

### Command

```bash
enum4linux-ng -A 192.168.56.20 | tee enum4linux-dc01.txt
```

### Illustrative output (NOT_TESTED)

```text
[+] Server: DC01
[+] Workgroup: LAB
[-] User list: Access denied
[+] Share: NETLOGON
```

### Interpretation

The server name and workgroup are confirmed. The user list was refused. The NETLOGON share is visible. Record each line with its category: confirmed, refused, or ambiguous. Do not treat the refused user list as an empty directory.

### Common errors and limits

Repeated lines are not repeated findings. Record each unique fact once.

## Step 5: Verify a user with a second source

### Why this step

A single LDAP result is one source. Repeating the query confirms stability. You may also read a single attribute with a narrower filter. This prevents a tool artifact from becoming a finding.

### Command

```bash
ldapsearch -x -H ldap://192.168.56.20 -b "DC=lab,DC=local" "(sAMAccountName=labuser)" sAMAccountName
```

### Illustrative output (NOT_TESTED)

```text
dn: CN=labuser,CN=Users,DC=lab,DC=local
sAMAccountName: labuser
```

### Interpretation

The same account appears again. Mark the user as confirmed by two queries. Record both evidence files. Do not expand to other attributes that the exercise does not need.

### Common errors and limits

A narrow filter creates less log volume and cleaner evidence. Prefer it over a wildcard search.

## Consolidated Command Reference

| Step | Command | Purpose | Key flags |
|---|---|---|---|
| 1 | `dig @<dc> +short SRV _ldap._tcp.<domain>` | Find LDAP host | `+short` |
| 2 | `nmap -sV -sT -p ... <dc>` | Confirm ports | `-sV` version |
| 3 | `ldapsearch -x -H ... -b ...` | Read directory | `-x` simple bind |
| 4 | `enum4linux-ng -A <dc>` | SMB detail | `-A` all safe checks |
| 5 | narrow `ldapsearch` | Verify a user | focused filter |

Keep one evidence file per command. Write interpretation notes separately.

## Findings and Severity

Write findings for verified exposure. Anonymous LDAP read is an information disclosure finding. A refused user list is a positive control and not a finding. A verbose banner is a low severity exposure.

Each finding names the domain controller, the precondition of network access, the observation, the impact on reconnaissance effort, the evidence reference, and a CVSS v4.0 Base vector with justification. Read [[CVSS-v4.0]] before scoring. State that no authentication or directory change occurred.

## Evidence and Reporting

Capture raw output with `tee`. Do not edit captured files. Write notes with command, target, time, and interpretation. The report contains scope, a DNS table, a port table, a directory object table, findings, and limitations.

The limitations section states that no account was used, no exploitation occurred, and results apply to the lab snapshot from a specific date. Read [[Findings-Structure]] and [[Testing-Limitations]].

## Remediation and Verification

For anonymous LDAP read, recommend requiring authenticated binds and restricting network access to the domain controller. Verify after remediation with the same `ldapsearch -x` command and confirm a refusal. Verify SMB null sessions with the same `enum4linux-ng -A` command and confirm access denied.

Verification is read only and repeatable. Do not change directory objects during verification.

## Cleanup

Close connections and stop tools. The instructor restores the snapshot. Record snapshot name and time. Do not clear domain controller logs. Confirm isolation and write the cleanup note.

## Common Pitfalls

Using a wrong base distinguished name is the most common mistake. Treating access denied as an empty directory is the second. Authenticating with a guessed account is the third and is prohibited. Scanning hosts outside the letter is the fourth.

Learners also forget to derive the base from DNS and instead guess it. Derive facts rather than guessing. Finally, some learners write findings from a single tool. Use two sources.

## Discussion Questions

1. Why does DNS come before LDAP queries?
2. What does a refused anonymous bind tell you?
3. How do you derive a base distinguished name from a domain name?
4. Why must a null session result be classified as refused or confirmed?
5. Which control reduces anonymous directory exposure?

## Why the Method Works

A Active Directory enumeration assessment works because each observation narrows the next question. You start with an authorization boundary, then collect facts, then interpret those facts, and only then decide what to report. The target `192.168.56.20` is in a lab, so every fact you collect is reproducible. In a real engagement the same order protects the client from unnecessary traffic and protects you from claims you cannot support.

The first principle is that a tool output is not a conclusion. Nmap, a proxy, or a directory query returns data shaped by its own logic. A scanner may report a finding because a version string matched a rule. A proxy may show a request because the browser sent it. Your job is to state what the tool observed, compare it with a second source, and then decide whether a finding exists. This habit is the difference between a list of tool output and a professional assessment.

The second principle is that order creates evidence. DNS identifies the directory server, a port scan confirms the protocol, an LDAP query reads objects, and SMB enumeration adds host detail. When you follow that order, a reviewer can retrace your reasoning. When you skip a step, the report contains gaps that the reader must fill with assumptions. Assumptions are not evidence.

The third principle is that the smallest sufficient action is the best action. In the lab you can repeat a command, but in a real engagement every request creates logs and may affect service. A narrow query that answers the question is better than a broad sweep that produces noise. Prefer focused commands, record them precisely, and stop when the question is answered.

These three principles explain why this walkthrough uses native commands and read only checks. The lab is deliberately designed so you never need credential access, destructive payloads, or out of scope activity to reach a correct conclusion. If you feel that a step requires one of those, you have chosen the wrong method rather than found a necessary action.

## Command Flags in Detail

Before you run a command you should be able to explain every flag. The table below lists the flags used most often in this walkthrough. Keep a similar table in your own notebook and add a row for any new flag you use.

| Flag | Meaning and why it matters |
|---|---|
| `+short` | Return only the answer from dig |
| `-x` | Select simple authentication in ldapsearch |
| `-b` | Set the base distinguished name |
| `-A` | Request all safe checks in enum4linux-ng |

Read the manual page for each tool before relying on its output. A flag that is harmless in one context can be intrusive in another. For example, a version probe sends extra packets and a broad port range increases scan time. In the lab these effects are small. On a production network they may matter.

A refused anonymous bind is a hardening result, not an empty directory. A null session failure is not proof of no shares. Repeated tool lines are not repeated findings.

Another detail is output format. Tools change their output between releases. Record the tool version with every evidence set. If a reviewer runs a newer version and sees different formatting, the version record explains the difference. Never rewrite captured output to make it look cleaner. Put interpretation in a separate note instead.

Finally, remember that a command is evidence only when it is tied to a target and a time. Write the full command line, the target address, and the session time into the activity log. A command without those details cannot be reproduced by a reviewer.

## Troubleshooting and False Signals

Things will not always go as expected. The lab may be misconfigured, a service may be stopped, or a tool may return an unfamiliar error. The correct response is to record the observation and investigate within the activity list. Do not guess and do not broaden the scope.

If a query returns nothing, check the resolver and the base name. If LDAP refuses, record the refusal. If SMB output is long, save it and filter within the file.

A false signal is a result that looks meaningful but is not. A repeated banner line is not two findings. A refused query is not an empty result. A service name from a port number is not proof of software. A default route is not proof of internet access. Each of these errors turns a careful assessment into a misleading report. When you see one of these patterns, write what actually happened instead of what you expected.

Another common source of error is state drift between sessions. If you split the assessment across two days, the lab may have been reset. Compare the current output with your earlier baseline before continuing. If they disagree, restore the documented snapshot and repeat the observation. Record that you did so.

When a command fails, capture the error. Do not suppress standard error in evidence files. An error message often explains the failure and becomes part of the interpretation. A clean looking evidence file that hides a failure is worse than a messy one that tells the truth.

## Defensive View and Retest

Every technique in this walkthrough has a defensive counterpart. Understanding that side helps you write recommendations that an administrator can actually apply.

Require authenticated LDAP binds, restrict network access to domain controllers, and review directory audit logs. Anonymous exposure enables reconnaissance for an attacker.

A good recommendation names three things. It names the affected asset, the change that removes the risk, and a read only check that proves the change worked. Without the asset the owner cannot find it. Without the change the note is advice rather than a task. Without the check nobody can verify completion.

The retest is a separate authorized activity. Even in a lab you should write a short retest note that lists the checks you will repeat. A retest uses the same harmless commands as the original assessment. It does not use new access or new payloads. After anonymous binds are disabled, the same ldapsearch command should return a refusal. After null sessions are blocked, the same enumeration command should report access denied.

The executive summary should not contain the retest details. It should say that remediation was recommended and that verification is planned. The technical appendix carries the exact checks. This separation keeps the summary readable for a manager while preserving detail for an engineer.

Finally, report limitations honestly. State what was not tested, which accounts were not used, and which settings could not be read. A short limitations section builds more trust than an aggressive claim that everything was checked.

## Evidence Quality Checklist

Before you finish, check the evidence set against this list. A reviewer will apply the same questions.

- Does every finding cite a raw file that exists in the evidence folder?
- Does every raw file name the target, the tool, and the topic?
- Does every interpretation note state the command, the target, and the time?
- Is there exactly one measured result per evidence file?
- Are tool versions recorded somewhere in the package?
- Are session values, tokens, and credential-like strings absent from the report?
- Is the activity log complete for the Active Directory enumeration work on `192.168.56.20`?
- Does the limitations section match what the evidence actually shows?

If any answer is no, fix the package before delivering the report. A single uncited claim can cause a reviewer to doubt the whole assessment. A small, clean evidence set is stronger than a large folder of unexplained output.

Keep the original captured files unchanged. If you need to annotate, write a separate interpretation note. If you need to redact a value, create a redacted copy and keep the original inside the lab. This preserves the chain of custody for the Active Directory enumeration observations.

## Worked Severity Example

Severity is where many learners overstate results. Use a fixed routine. First state the affected asset. Second state the precondition. Third state the observation. Fourth state the impact. Only then choose a CVSS v4.0 Base vector.

An anonymous directory read has a precondition of network access and an observation that entries were returned. The impact is disclosure of account and group data. State that no authentication was used.

Remember the current CVSS v4.0 rules. Attack Requirements is a Base metric. User Interaction uses Passive or Active values. Scope is retired, and impact is split between the vulnerable system and subsequent systems. Do not reuse a vector from an older report without checking it against the current specification.

Write the justification in words next to the vector. A vector alone does not tell a reader why each metric was chosen. If a metric depends on a lab condition that would not exist in production, say so. Business context is separate from the technical score. A low severity finding on a critical business system may deserve earlier attention than a medium finding on an isolated test host.

This routine keeps the Active Directory enumeration findings proportional. It also makes them useful. An administrator can read the precondition and understand exactly when the issue matters. That is more valuable than a dramatic label with no supporting detail.

## Cross-References

- Matching scenario: [[AD-Enumeration-Scenario]]
- Concepts: [[Active-Directory-Enumeration]], [[LDAP-Enumeration]], [[Windows-Domain-Enumeration]]
- Tools: [[LDAP-and-SNMP-Utilities]], [[smbclient-and-enum4linux-ng]], [[dig-and-nslookup-and-host]]

## References

- [Active Directory Domain Services Overview](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview) - Microsoft. Accessed 2026-11-26.
- [LDAP Overview](https://learn.microsoft.com/en-us/windows/win32/adsi/ldap-provider) - Microsoft. Accessed 2026-11-26.
- [RFC 1035: Domain Names - Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035) - IETF. 1987. Accessed 2026-11-26.
- [Nmap Reference Guide](https://nmap.org/book/man.html) - Nmap Project. Accessed 2026-11-26.
- [NIST Special Publication 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) - NIST. 2008. Accessed 2026-11-26.
- [CVSS v4.0 Specification](https://www.first.org/cvss/v4.0/) - FIRST. 2023. Accessed 2026-11-26.
