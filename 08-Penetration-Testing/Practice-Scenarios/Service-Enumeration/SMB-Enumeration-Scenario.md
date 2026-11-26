---
title: SMB Enumeration Scenario
aliases:
  - SMB Enumeration Lab Exercise
tags:
  - penetration-testing
  - practice-scenario
  - service-enumeration
  - smb
type: scenario
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Module 10 Practice Scenarios
difficulty: Intermediate
---

# SMB Enumeration Scenario

This scenario teaches Server Message Block (SMB) enumeration on a local lab network. SMB is a file and printer sharing protocol. It can reveal share names, user lists, and policy details when it is poorly configured. You will use native commands and purpose-built tools inside an isolated lab.

> [!info]+ Key idea
>
> SMB enumeration reads what the service chooses to publish. A share listing is not access to the files. A user list is not a password. Record what the protocol returned and stop before testing access.

Code validation label: NOT_TESTED. Commands were reviewed against official documentation but were not executed in a live lab during writing.

---

## Scenario Title

SMB Share and Policy Enumeration of Lab Host `10.10.40.21`.

SMB runs over TCP port 445 in modern networks. Older systems also used NetBIOS over TCP on ports 137, 138, and 139. The protocol supports authentication but also allows some unauthenticated queries. Those queries are the focus of this exercise.

The lab target is a deliberately misconfigured local server. It publishes information that a hardened server would hide. Authorization AUTH-2026-11-029 covers read-only enumeration. Credential guessing and file access are forbidden.

---

## Difficulty Level

| Attribute | Value |
|---|---|
| Overall difficulty | Intermediate |
| Prior knowledge needed | TCP scanning and service detection |
| New concepts introduced | SMB, NetBIOS, null session, share, SID, security policy |
| Technical risk in lab | Moderate. Misused tools can create many authentication log entries. |

The commands are few. The risk is in scope discipline. A tool flag that lists users is allowed. A flag that tests passwords is not. Read every flag before you run a tool.

---

## Estimated Completion Time

| Activity | Time |
|---|---|
| Review SMB concepts and authorization | 30 minutes |
| Confirm ports and service version | 25 minutes |
| Enumerate shares with `smbclient` | 35 minutes |
| Enumerate policy details with a dedicated tool | 40 minutes |
| Review native Windows commands | 30 minutes |
| Write the service report | 30 minutes |
| Total | About 190 minutes |

Allow extra time for tool output interpretation. SMB tools print many fields. You only need a subset for this exercise.

---

## Learning Objectives

After finishing this scenario you can:

1. Describe what SMB is used for and which ports it commonly uses.
2. Explain what a null session is in concept without using it against a real system.
3. List shares on an authorized lab host with `smbclient`.
4. Identify share types such as disk, print, and IPC.
5. Read user and policy information returned by `enum4linux-ng`.
6. Explain the difference between a share listing and file access.
7. Recognize SMB-related log events from a defensive view.
8. Write a finding that states what was observed without claiming more.

---

## Background Story

Aster Range Academy runs a fictional file server for student projects. The server was configured quickly for a workshop and never hardened. The academy wants to know what an unauthenticated observer can learn. Authorization AUTH-2026-11-029 permits enumeration against 10.10.40.21 only.

Your team must produce a service report. It should list observed shares, any published user or group information, and the security settings the service reveals. It must not include file contents. It must not include guessed passwords.

The instructor has prepared a clean snapshot. The server logs all connection attempts. During review you will see which commands created which log entries.

---

## Lab Architecture

The lab uses a student VM and one SMB server on an isolated switch. The student VM runs Linux tools. A Windows observation VM is available for native commands. The server is a local VM configured to allow unauthenticated enumeration for training.

```mermaid
flowchart TD
  A["Student VM 10.10.40.10"] --> B["Isolated lab switch"]
  B["Isolated lab switch"] --> C["SMB server 10.10.40.21"]
  C["SMB server 10.10.40.21"] --> D["TCP port 445 SMB"]
  C["SMB server 10.10.40.21"] --> E["TCP port 139 NetBIOS"]
  C["SMB server 10.10.40.21"] --> F["Share list and policy data"]
  A["Student VM 10.10.40.10"] --> G["smbclient and enum4linux-ng"]
  H["Windows observation VM 10.10.40.11"] --> B["Isolated lab switch"]
```

The diagram shows two client machines. Only the Linux student VM performs enumeration in this scenario. The Windows VM is used to demonstrate native commands during the review. Keeping one active scanner reduces noise.

---

## Required Software

| Software | Purpose | Availability and licence status on 2026-11-26 |
|---|---|---|
| Nmap | Confirm SMB ports and version | Free for end users under NPSL. Verified 2026-11-26 from official legal notice. |
| `smbclient` | List shares | Free open-source tool from the Samba project. Confirm package name. |
| `enum4linux-ng` | Structured SMB enumeration | Free open-source tool. Confirm current repository and maintenance status before use. |
| Windows VM | Native `net view` demonstration | Licensed Windows lab image. Confirm your institution's licence terms. |

`enum4linux-ng` is a community tool. Its availability and maintenance can change. Verify the official repository on 2026-11-26 before relying on it. If it is unavailable, use `smbclient` and native commands instead. Record which tool you used.

---

## Network Topology

| Host | Address | Role |
|---|---|---|
| Student VM | 10.10.40.10 | Enumeration workstation |
| Windows observation VM | 10.10.40.11 | Native command demonstration |
| SMB server | 10.10.40.21 | Target |
| Isolated network | 10.10.40.0/24 | No internet gateway |

Confirm that 10.10.40.21 is the assigned target. A neighbouring student VM may also run SMB. Scanning it would be out of scope.

Confirm the server snapshot with the instructor before starting. Previous classes may have changed share permissions. A clean snapshot makes results reproducible.

---

## Scope and Authorization

> [!warning]+ Authorization boundary
>
> Enumerate only 10.10.40.21. Do not open files, copy data, guess passwords, or modify shares. Do not enumerate other hosts on the segment.

Authorization AUTH-2026-11-029 states:

- Authorized assets: SMB services on 10.10.40.21.
- Authorized actions: port confirmation, share listing, and unauthenticated policy queries.
- Authorized window: the practical session.
- Prohibited actions: password guessing, file reads, file writes, share changes, and scanning other hosts.
- Data handling: do not copy any file content into your notes.
- Emergency stop: instructor can halt activity.

The prohibition on file reads is strict. A share listing tells you a share exists. It does not authorize you to list its files. If you accidentally request a directory listing, stop and report it to the instructor.

---

## Initial Conditions

Confirm these before you begin:

1. Your VM has address 10.10.40.10.
2. `smbclient` is installed and reports its version.
3. The target VM is at the clean snapshot.
4. The target connection log is enabled.
5. Your evidence folder exists.

If a tool is missing, install it from your distribution package manager. Do not download an executable from an unknown site. Community security tools are sometimes bundled with unwanted code. Package managers provide traceable sources.

---

## Starting Information

```text
Engagement: ATR-2026-029
Client: Aster Range Academy (fictional)
Target: 10.10.40.21 SMB services
Scanner: 10.10.40.10
Authorization: AUTH-2026-11-029
Deliverable: SMB service report
```

The brief names the host and protocol. It does not name the shares. You must discover them from the service.

---

## Reconnaissance Tasks

A short protocol note helps here. Modern SMB runs directly over TCP on port 445. Older SMB relied on NetBIOS name service on UDP port 137, datagram service on UDP port 138, and session service on TCP port 139. A host may expose all of these. In this lab port 445 is the main listener. Port 139 may also answer. A tester who only checks port 445 can miss legacy behaviour. Record which ports actually answered rather than assuming the modern default.

Share types matter when you read the listing. A disk share maps to a directory tree. A print share represents a printer queue. The IPC share supports named pipes used for remote administration. An administrative share is a special share that some systems create for each disk volume. Seeing an administrative share does not mean it is accessible to you. The listing only reports that the share exists.

Confirm the ports and service first.

```bash
nmap -sT -sV --max-rate 100 -p 139,445 10.10.40.21
```

Purpose: confirm SMB ports and service information. Expected output shows ports 139 and 445 with states and version detail. This output is illustrative, not captured from a real run. A filtered result means the service is not reachable. Check the VM state before you interpret it.

List shares with `smbclient`. The `-L` flag requests a share list. The `-N` flag suppresses the password prompt by sending no password. Use it only in this authorized lab.

```bash
smbclient -L //10.10.40.21 -N
```

Purpose: request an unauthenticated share list. Privileges: none. Expected output includes a list of share names with types such as Disk, Print, and IPC. This output is illustrative. The IPC share supports inter-process communication. It is common and is not by itself a vulnerability.

If the command asks for a password, press Enter to send an empty response. If access is denied, record the denial. A refusal is a valid hardening result.

Review [[SMB-Enumeration]] for protocol background. For share listing context, see [[smbclient-and-enum4linux-ng]].

---

## Enumeration Tasks

Structured tools collect more fields than `smbclient`. Use `enum4linux-ng` with read-only options.

```bash
enum4linux-ng -A -oJ smb-enum 10.10.40.21
```

Purpose: collect unauthenticated SMB information and write JSON output. The `-A` flag selects all safe queries. The `-oJ` flag writes JSON. Expected output includes server information, share data, and any published user list. This output is illustrative. Verify the exact flags in the tool help before running it because community tools change between versions.

Read the JSON with `jq` so you can select specific fields.

```bash
jq '.shares, .users' smb-enum.json
```

Purpose: display share and user sections from the tool output. Dependency: `jq`. Expected output is structured data. This output is illustrative. If a section is empty, say so. Do not invent values.

Use `rpcclient` for a focused read of policy information if the tool is installed.

```bash
rpcclient -U '' -N 10.10.40.21 -c 'srvinfo; getdominfo'
```

Purpose: query server and domain information with an empty username. The `-N` flag sends no password. Expected output includes server name and domain details. This output is illustrative. The semicolons here are shell command separators inside a quoted argument, not Mermaid syntax. Do not use commands that change settings.

On the Windows observation VM, demonstrate the native view.

```powershell
net view \\10.10.40.21
```

Purpose: list shares using a built-in Windows command. Privileges: none. Expected output is a share list. This output is illustrative. Use this for comparison only. Do not map a drive or open a file.

---

## Vulnerability Analysis Tasks

SMB enumeration results are observations. A weakness requires a tested configuration and an impact.

Valid notes include:

- The service returned a share list without authentication.
- The IPC share is present.
- A user list was returned by one tool.

Invalid notes include:

- The server can be compromised because it lists shares.
- All shares are writable.
- The user list gives passwords.

Each invalid note assumes untested access. If you want to test a share's write permission, that needs a new authorization and a separate scenario. In this exercise, state what the protocol published and stop.

A full walkthrough of this lab is in [[SMB-Enumeration-Solution]]. Read it only after you have written your own report.

Share permissions are separate from share visibility. A server can publish a name while denying your session access. The listing is still useful because it shows that the resource exists. Write the distinction in your report.

The defensive view is worth stating here. Windows security logs record remote logon events and object access events. Repeated connections from one address to port 445 can indicate enumeration. Network monitoring can also detect a burst of different named pipe requests. None of those signals alone proves malice. A legitimate administrator may produce the same pattern. That is why a tester records timing and source in the engagement log. Context turns a signal into an explanation.

---

## Exploitation Validation Tasks

No exploitation is authorized or performed. Share listing and policy queries are read operations. They create log entries but do not change data.

Record "no exploit executed" in your notes. If a tool reports that anonymous access to a share is possible, do not connect to that share. Record the tool's statement as an observation. Access testing belongs in a later exercise with written permission.

---

## Privilege Analysis Tasks

Not applicable in depth, but there is one point to record. You connected with an empty username and no password. That is an anonymous context. It is not the same as an authenticated user account.

Write one sentence stating that no credentials were supplied. Add a sentence stating that no file was opened. These two lines prevent a reviewer from assuming you had authenticated access.

---

## Evidence Collection Tasks

Save raw tool output before interpreting it.

```text
evidence/
  nmap-smb.txt
  smbclient-shares.txt
  enum4linux.json
  rpcclient-info.txt
  net-view.txt
  smb-report.md
```

Add a header comment to each text file with the command, target, date, and authorization reference. For JSON output, keep the original file unchanged and write interpretation in the report.

Mark all output as illustrative if it came from the lab dataset. Never present invented share names as captured evidence. Do not paste real file content into evidence files.

---

## Reporting Tasks

Write the report with these parts:

1. Authorization reference and scope.
2. Ports and service information observed.
3. Shares returned, with their types.
4. Any user or policy information returned.
5. Tools used and the flags that mattered.
6. Limitations and next steps.

Add a short defensive section. SMB enumeration appears in logs as repeated connections to port 445 and IPC share access from one source. Host firewalls can restrict port 445 to trusted addresses. Disabling unnecessary SMBv1 and requiring authentication reduces published information. State these options without claiming they are already deployed.

Peer-review by asking a classmate to match one share name to the raw output. If they cannot, fix the report.

Add a short note on tool reliability. Community enumeration tools change between versions. A flag that produced JSON in one release may produce plain text in another. Record the tool version and the exact command you used. If a tool produced no output, say so instead of treating silence as a hardened setting. A single tool is one observer. Where two tools agree, confidence increases. Where they disagree, write both results.

---

## Expected Observations

A correct submission shows the two SMB ports. It shows a share list with at least one disk share and the IPC share. It may show a user list or policy details depending on the tool version.

You should see at least one refused or empty query. That is normal. A hardened setting in a lab often produces partial results.

You should not see file contents, passwords, or a severity score. If your report has any of those, remove them and revisit the scope.

---

## Hints

Read tool help before using a new flag. Community tools vary between releases.

Use `-N` only in the lab. It suppresses the password prompt and sends no password.

Distinguish a share listing from a share connection. Listing asks the server for names. Connecting opens a session to a share.

Record refusals exactly. A denial is a result, not a failure.

Keep the Windows VM passive. It demonstrates native output but should not map drives.

---

## Common Mistakes

Testing passwords after a user list appears. That is credential guessing and is out of scope.

Opening a file to "confirm" a share is readable. That is file access.

Scanning neighbouring hosts because they also show port 445. Scope names one address.

Treating the IPC share as a critical finding. It is a standard component.

Copying tool output without a header. Evidence without a header is not traceable.

Skipping the limitations section. Enumeration output is what the service chose to publish, not the full truth.

---

## Cleanup Instructions

1. Save all evidence files.
2. Close any SMB sessions using `smbclient` exit or Ctrl-D.
3. Disconnect any mapped drives on the Windows VM if you used them for demonstration.
4. Ask the instructor to reset the target snapshot.
5. Confirm no enumeration tool is still running.
6. Do not publish the report outside the course.

```powershell
Get-SmbConnection
```

Purpose: list active SMB connections from a Windows machine. Privileges: none. Expected output is empty after cleanup. This output is illustrative.

---

## Discussion Questions

1. What is the difference between a share listing and file access?
2. Why does the IPC share appear on many SMB servers?
3. How does an anonymous context differ from an authenticated account?
4. What log events did your queries create on the target?
5. Why is a user list not a password list?
6. How would you harden SMB based on these observations?
7. What changes if the target is part of a Windows domain?

---

## Further Learning Resources

- [[SMB-Enumeration]] — protocol and enumeration theory.
- [[smbclient-and-enum4linux-ng]] — tool reference.
- [[SMB-Enumeration-Solution]] — instructor walkthrough, read after your own report.
- [[NetBIOS-Enumeration]] — legacy name service background.
- [[False-Positives-and-False-Negatives]] — interpreting partial results.
- `06-Operating-System-Security/` — Windows access control background.

---

## References

- [MS-SMB2 — Server Message Block (SMB) Protocol Versions 2 and 3](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-smb2/) — Microsoft. Accessed 2026-11-26.
- [RFC 1001 — Protocol Standard for a NetBIOS Service on a TCP/UDP Transport](https://www.rfc-editor.org/rfc/rfc1001) — IETF. 1987. Accessed 2026-11-26.
- [Samba Documentation — smbclient](https://www.samba.org/samba/docs/current/man-html/smbclient.1.html) — Samba Project. Accessed 2026-11-26.
- [enum4linux-ng repository](https://github.com/cddmp/enum4linux-ng) — Community project. Availability and maintenance verified from the official repository on 2026-11-26. Accessed 2026-11-26.
- [Nmap Reference Guide](https://nmap.org/book/man.html) — Nmap Project. Accessed 2026-11-26.
- [NIST SP 800-115 — Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. 2008. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Current release. Accessed 2026-11-26.
