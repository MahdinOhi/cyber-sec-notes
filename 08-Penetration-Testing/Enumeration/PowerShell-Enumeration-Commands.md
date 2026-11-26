---
title: PowerShell Enumeration Commands
aliases:
  - PowerShell Enumeration
  - PowerShell Local Enumeration
tags:
  - penetration-testing
  - enumeration
  - powershell
  - windows
type: tool
status: reviewed
category: Enumeration Tools
difficulty: intermediate
created: 2026-11-26
updated: 2026-11-26
---

# PowerShell Enumeration Commands

> [!info]+ Key idea
>
> PowerShell provides built-in cmdlets that read Windows network, process, service, and account state. In a penetration test they produce a local inventory from an authorized lab host without installing extra software.

> [!warning]+ Authorization boundary
>
> Run these commands only on a Windows virtual machine you own, an isolated lab host, or a system with written authorization. Do not collect real credentials, do not read real user data, and do not use remoting to reach systems outside the agreed scope.

---

## 1. Fundamentals

PowerShell is a shell and scripting language built into Windows. A cmdlet, pronounced "command-let", is a small built-in command that follows a verb-noun naming pattern, such as `Get-Service` or `Get-NetIPAddress`. Cmdlets return objects rather than plain text, which makes their output easy to filter and sort.

This note covers native enumeration commands only. It does not cover external scripts, credential harvesting, or memory access to secrets. Those topics belong to later phases and require stronger authorization. The purpose here is to answer basic questions: what interfaces exist, what ports are listening, what services run, what accounts exist locally, and what firewall rules apply.

A tester uses these commands for two reasons. First, they are present on every modern Windows system, so they need no installation and leave fewer artifacts than copying tools onto a host. Second, they reflect what the operating system itself reports, which is a useful cross-check against network scan results from [[Nmap-for-Enumeration|Nmap]]. If a scan shows port 3389 open and `Get-NetTCPConnection` shows a listener on 3389, two independent sources agree.

The commands work in two contexts. On a local lab host you run them at an interactive prompt. Against another lab host you can use PowerShell remoting with `Invoke-Command`, provided the target is in scope and the test plan allows it. Always name the target explicitly so you never sweep a network by accident.

Defensive teams use the same cmdlets for asset inventory and hardening review. That dual use is why PowerShell activity should be logged. A tester should expect script block logging and endpoint telemetry to record these commands in a monitored environment.

---

## 2. Core theory

PowerShell's object pipeline is the key idea. A cmdlet produces objects with properties. You can select properties with `Select-Object`, filter with `Where-Object`, and sort with `Sort-Object`. For example, `Get-NetTCPConnection | Where-Object State -eq Listen` returns only listening sockets. This is more reliable than parsing text because the property names are stable.

Network enumeration reads the TCP and UDP tables. A listening socket means a process has bound a port. The owning process can be found with the `OwningProcess` property and `Get-Process`. This links a port to an executable, which is stronger evidence than a remote banner. [[TCP-Enumeration|TCP enumeration]] and [[UDP-Enumeration|UDP enumeration]] explain the state model behind these tables.

Service enumeration lists installed services and their state. A service may be stopped but still installed, which matters because a startup change could expose it later. Scheduled tasks are similar: they describe code that runs at a future time. Reading them is configuration review. Do not create or modify tasks during enumeration.

Account enumeration on a standalone Windows host uses the local account store. `Get-LocalUser` and `Get-LocalGroupMember` read that store. On a domain-joined host, domain accounts live in Active Directory and require the Active Directory module. [[Active-Directory-Enumeration|Active Directory enumeration]] covers that module; [[Windows-Domain-Enumeration|Windows domain enumeration]] explains the wider domain model.

Firewall rules matter because an open port from a scan may be blocked by a host firewall for some source addresses. `Get-NetFirewallRule` reads the rules, although full detail usually needs an elevated session. Reading rules is enough to understand why a remote scan and a local listener list may differ.

PowerShell remoting uses Windows Remote Management, or WinRM, typically on HTTP port 5985 and HTTPS port 5986. `Invoke-Command` runs a script block on a remote lab host and returns objects. Use it only when the rules of engagement name that host and permit remote execution.

---

## 3. Technical internals

The table below maps common questions to native commands.

| Question | Command |
|---|---|
| What addresses exist? | `Get-NetIPAddress` |
| What routes exist? | `Get-NetRoute` |
| What TCP ports listen? | `Get-NetTCPConnection -State Listen` |
| What UDP endpoints exist? | `Get-NetUDPEndpoint` |
| Which process owns a port? | `Get-Process -Id <OwningProcess>` |
| What services exist? | `Get-Service` |
| What local users exist? | `Get-LocalUser` |
| What groups and members exist? | `Get-LocalGroup`, `Get-LocalGroupMember` |
| What scheduled tasks exist? | `Get-ScheduledTask` |
| What firewall rules exist? | `Get-NetFirewallRule` |
| Is a remote port reachable? | `Test-NetConnection -ComputerName <host> -Port <port>` |

Some classic commands remain useful because they are available even in restricted shells: `netstat -ano`, `whoami /all`, `net localgroup`, `net share`, and `query user`. Their output is text, so it is easier to paste into evidence but harder to filter.

The diagram shows how local commands build an inventory that can be compared with remote scan results.

```mermaid
flowchart TD
  A["Authorized Windows lab host"] --> B["Network configuration cmdlets"]
  A --> C["Listening port cmdlets"]
  A --> D["Service and task cmdlets"]
  A --> E["Local account cmdlets"]
  B --> F["Local system inventory"]
  C --> F
  D --> F
  E --> F
  F --> G["Compare with remote scan results"]
```

The final comparison step is where enumeration becomes analysis. Agreement between local and remote views raises confidence. Disagreement usually means a firewall, a bound address, or a service that started after the scan.

---

## 4. Practical implementation

All examples run on a fictional Windows lab VM named `LAB-WIN-01` at `192.168.56.20`. Output is illustrative and reconstructed for teaching. No real accounts, hostnames, or data appear.

### Session context and privileges

Open PowerShell as a normal user first. Many read commands work without elevation. Check your identity with `whoami /all`. Some firewall and event commands need an elevated session; run those only if the lab permits it.

Check the execution policy with `Get-ExecutionPolicy`. Organisations often restrict scripts. Do not attempt to bypass that control. If a script is needed, use an approved method agreed in the test plan.

### Network configuration

```powershell
Get-NetIPAddress | Select-Object InterfaceIndex, IPAddress, PrefixLength, AddressState
Get-NetRoute | Select-Object DestinationPrefix, NextHop, InterfaceIndex
Resolve-DnsName lab.local
```

Purpose: read addresses, routes, and DNS answers. Expected output is a table of objects. Interpretation: multiple addresses on one host may mean VPNs, virtual adapters, or containers. Record all of them because a service may bind to only one.

### Listening ports and owning processes

```powershell
Get-NetTCPConnection -State Listen |
  Select-Object LocalAddress, LocalPort, OwningProcess |
  Sort-Object LocalPort
```

Purpose: list TCP listeners. Illustrative output:

```text
LocalAddress  LocalPort OwningProcess
------------  --------- -------------
0.0.0.0       22        4120
0.0.0.0       80        2244
127.0.0.1     3306      3388
```

Interpretation: `0.0.0.0` means all interfaces, while `127.0.0.1` means loopback only. A loopback-only database cannot be reached from another lab host unless a proxy or port forward exists. This explains why a remote scan might not show port 3306 even though the service runs locally.

To identify a process:

```powershell
Get-Process -Id 2244 | Select-Object Id, ProcessName, Path
```

Interpretation: the path shows which executable owns the listener. Record it as evidence. Do not stop or modify the process.

### UDP endpoints

```powershell
Get-NetUDPEndpoint | Select-Object LocalAddress, LocalPort, OwningProcess
```

Purpose: list UDP sockets. Expected output resembles the TCP table. Interpretation: a UDP socket does not mean a request will be answered, because UDP services may ignore malformed probes. Compare with the remote UDP scan result carefully.

### Services and scheduled tasks

```powershell
Get-Service | Select-Object Name, Status, StartType | Sort-Object Name
Get-ScheduledTask | Select-Object TaskName, State | Sort-Object TaskName
```

Purpose: list installed services and tasks with their state. Interpretation: a stopped service with `StartType` set to `Automatic` may start after a reboot. Record it as configuration data, not as a running service. Do not change startup types.

### Local accounts and groups

```powershell
Get-LocalUser | Select-Object Name, Enabled, LastLogon
Get-LocalGroup | Select-Object Name
Get-LocalGroupMember -Group 'Administrators' | Select-Object Name, PrincipalSource
```

Purpose: read the local account store and the membership of the built-in Administrators group. Illustrative output:

```text
Name     Enabled LastLogon
----     ------- ---------
student  True    11/26/2026 9:14:00 AM
Guest    False
```

Interpretation: the list is a fact about the lab host. Do not attempt to authenticate with these names elsewhere. Do not read password hashes or secrets.

### Reachability test

```powershell
Test-NetConnection -ComputerName 192.168.56.10 -Port 80
```

Purpose: test TCP reachability to a named lab host. Expected output includes `TcpTestSucceeded : True` or `False`. Interpretation: `False` may mean a closed port, a firewall, or a wrong address. Combine with a scan result before concluding.

### Restricted read-only remoting

```powershell
Invoke-Command -ComputerName LAB-WIN-02 -ScriptBlock {
  Get-NetTCPConnection -State Listen | Select-Object LocalPort, OwningProcess
}
```

Purpose: run a read-only query on a second lab host through WinRM. Use this only when `LAB-WIN-02` is named in the authorization. The script block contains only a listing command. Expected output is the same table shape as the local command. Interpretation: remote results reflect the target's state, not your workstation's.

### Common errors and fixes

- `Access is denied`: the command needs elevation. Use an elevated lab session if permitted.
- `The term 'Get-NetTCPConnection' is not recognized`: the host is older or the module is missing; use `netstat -ano`.
- `WinRM cannot complete the operation`: remoting is disabled or blocked. Record the limit.
- Empty group membership: the group has no local members, or the query needs elevation.
- DNS resolution fails: use the IP address and record the naming gap.

### Defensive relevance

Enable PowerShell script block logging, module logging, and transcription where appropriate. Monitor `Get-LocalUser` and `Get-NetTCPConnection` sequences from unexpected accounts. Restrict WinRM to management hosts. These controls make enumeration visible and connect to [[Privilege-Escalation-Detection|privilege escalation detection]] in later phases.

---

## 5. Advanced

PowerShell output becomes more useful when exported for comparison. A tester can save selected objects to CSV and diff them against a baseline taken before a change. This is configuration monitoring, not exploitation.

```powershell
# Illustrative lab-only inventory export. Run on an authorized host.
$inventory = Get-NetTCPConnection -State Listen |
  Select-Object LocalAddress, LocalPort, OwningProcess
$inventory | Export-Csv -Path 'lab-listeners.csv' -NoTypeInformation
```

Objective: save all TCP listeners to a CSV file. Dependencies: built-in PowerShell modules only. Structure: one object per listener with three properties. Expected output: a file named `lab-listeners.csv`. Interpretation: compare two exports from different dates to spot new listeners. Error handling: if export fails, check the path and permissions. Limitations: no process names are resolved, so add `Get-Process` if needed. Security: the file contains no credentials.

Correlation across sources is the advanced skill. Compare local listeners with remote Nmap results, then compare service names with installed package inventories. Differences reveal host firewall rules, loopback-only services, or stale documentation. Feed the differences into [[Enumeration-Result-Analysis|enumeration result analysis]] for interpretation.

Trade-offs: native cmdlets are trustworthy because they read operating-system state, but they only work once you already have access to the host. Remote scans cover many hosts but may be filtered. Use both, and state which source produced each fact in the report. That distinction is part of [[Evidence-and-Screenshots|evidence and screenshot]] discipline.

---

## 6. Common mistakes, misconceptions, and test-plan fit

A common mistake is treating a listener as an accessible service. `Get-NetTCPConnection` shows sockets bound on the local host. A remote client may still be blocked by a host firewall or a network ACL. Compare the local list with a remote scan from [[Nmap-for-Enumeration|Nmap]] before concluding that the service is reachable from another host.

A second mistake is ignoring the bind address. A socket on `127.0.0.1` is loopback-only. It cannot be reached from another machine without a proxy or forward. Recording only the port number loses this distinction, so always capture `LocalAddress` in the evidence.

A third mistake is assuming that cmdlets work in every PowerShell edition. Windows PowerShell 5.1 and PowerShell 7 may load different modules, and some cmdlets are absent on older Windows builds. Record the edition with `$PSVersionTable` and use classic commands such as `netstat -ano` as a fallback.

Another mistake is reaching for remoting before local enumeration is complete. `Invoke-Command` produces results from the target, but it also creates log entries and requires WinRM to be enabled. Confirm the target is named in the authorization and that remote execution is permitted. Do not loop over a subnet.

A misconception about privileges is that elevation is always required. Many read cmdlets work as a normal user. Elevated sessions are needed for some firewall and event queries. Use elevation only when the lab or the test plan permits it, and record when it was used.

A further misconception is that object output is automatically safe to export. A CSV of listener data may include paths to internal applications. Keep evidence inside the approved storage location and follow the data-handling rules in `Rules-of-Engagement/`.

The commands fit after a port scan and before deeper analysis. They answer local questions that a remote scan cannot. Output feeds [[Windows-Domain-Enumeration|Windows domain enumeration]] when a domain is present and [[Enumeration-Result-Analysis|enumeration result analysis]] when the inventory is assembled. For Linux hosts, [[Linux-System-Enumeration|Linux system enumeration]] covers the equivalent native commands.

In a test plan, state which hosts may be queried, whether remoting is allowed, and which data will be exported. State that no services, tasks, accounts, or firewall rules will be changed. This keeps the exercise reversible and easy to review.

Defensively, enable script block logging and restrict WinRM to management hosts. The commands in this note are common enough that a baseline of normal administrative use can be established. Deviation from that baseline is a useful detection signal.

---

## 7. Worked lab exercise

This exercise runs on the fictional Windows lab VM `LAB-WIN-01`. The objective is to build a local inventory and compare it with a remote Nmap result from the same network.

Step one: record context with `whoami /all` and `$PSVersionTable`. Expected observation is an identity and a version table. This tells a reviewer which privileges and edition produced the rest of the output.

Step two: list addresses and routes with `Get-NetIPAddress` and `Get-NetRoute`. Expected observation is at least one lab address and a default route. Record all interfaces, including virtual ones.

Step three: list listeners with `Get-NetTCPConnection -State Listen | Select-Object LocalAddress, LocalPort, OwningProcess`. Expected observation is a table. Note which entries bind to `0.0.0.0` and which bind to `127.0.0.1`.

Step four: resolve one interesting process with `Get-Process -Id <OwningProcess>`. Expected observation is a process name and path. This links a port to software, which a remote banner cannot do reliably.

Step five: list local users and groups with `Get-LocalUser` and `Get-LocalGroupMember -Group 'Administrators'`. Expected observation is a short account list. Do not use these names on other systems.

Step six: compare with a saved Nmap output for the same host. Expected observation is agreement on ports bound to `0.0.0.0` and disagreement on loopback-only ports. Explain each difference in one sentence.

Debrief questions: which result depends on elevation? Which result would a remote scan miss? Why is the process path stronger evidence than a banner? How would you present a disagreement between the two sources without calling it a failure?

Evidence handling: save transcripts in the approved folder, include no secrets, and record the host name and date. Cleanup: close the session and restore the snapshot if anything changed.

---

## 8. Summary of key points

Native PowerShell cmdlets give a reliable local view of a Windows lab host. Network cmdlets show addresses, routes, and DNS. Socket cmdlets show which ports listen on which addresses and which process owns them. Service and task cmdlets show what runs now and what runs later. Local account cmdlets show users and groups. Firewall cmdlets explain why a remote view may differ.

The power of the approach comes from object output and from local truth. A remote banner is a claim by a service. A local listener list is a statement by the operating system. When the two agree, confidence is high. When they disagree, the explanation is usually a firewall, a bind address, or a timing difference.

Edition and privilege matter. Record the PowerShell version and whether the session was elevated. Use classic commands as a fallback when a cmdlet is missing. Keep remoting inside the named scope and avoid loops over subnets.

The data is evidence, so handle it carefully. Save it in the approved location, include no secrets, and label each result with the host and date. Do not change services, tasks, accounts, or rules during this phase. Any candidate weakness moves to manual verification before it reaches a report.

---

## 9. Final operator notes

Before any local enumeration session, confirm that the host name in your notes matches the host you are actually on. A tester working in several virtual machines can easily run a command in the wrong window. Record `hostname` and the primary address at the start of each evidence file. This small step prevents a surprising class of reporting errors.

When exporting results, use a file name that includes the host and the date. A generic name such as `output.csv` becomes ambiguous after several sessions. Include the command text in a neighbouring file so a reviewer can see how the data was produced.

Remember that a local view is a snapshot. A service may start or stop between two commands. If results seem inconsistent, repeat the specific query rather than rewriting earlier evidence. Keep both observations with timestamps.

Finally, the purpose of local enumeration is to answer questions that cannot be answered remotely. If a fact adds nothing to the inventory or to a decision, do not collect it. Restraint is both efficient and respectful of the data-handling rules in the rules of engagement.

---

## References

- [Get-NetTCPConnection](https://learn.microsoft.com/en-us/powershell/module/nettcpip/get-nettcpconnection) — Microsoft Learn. Official cmdlet reference. Accessed 2026-11-26.
- [Get-LocalUser](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.localaccounts/get-localuser) — Microsoft Learn. Official local account cmdlet reference. Accessed 2026-11-26.
- [Test-NetConnection](https://learn.microsoft.com/en-us/powershell/module/nettcpip/test-netconnection) — Microsoft Learn. Official reachability test reference. Accessed 2026-11-26.
- [About Windows Remote Management](https://learn.microsoft.com/en-us/windows/win32/winrm/about-windows-remote-management) — Microsoft Learn. WinRM architecture and ports. Accessed 2026-11-26.
- [PowerShell Logging and Security](https://learn.microsoft.com/en-us/powershell/scripting/security/security-considerations) — Microsoft Learn. Official logging and security guidance. Accessed 2026-11-26.
- [NIST SP 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. 2008. Authorized testing guidance. Accessed 2026-11-26.
