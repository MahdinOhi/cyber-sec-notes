---
title: smbclient and enum4linux-ng
aliases:
  - smbclient Enumeration
  - enum4linux-ng Enumeration
tags:
  - penetration-testing
  - enumeration
  - smb
  - samba
type: tool
status: reviewed
category: Enumeration Tools
difficulty: intermediate
created: 2026-11-26
updated: 2026-11-26
---

# smbclient and enum4linux-ng

> [!info]+ Key idea
>
> smbclient is a Samba client that talks to SMB services, while enum4linux-ng automates SMB and NetBIOS queries to collect shares, users, groups, and policy data. Together they turn an open port 445 into a readable map of Windows-style network resources.

> [!warning]+ Authorization boundary
>
> Run these tools only against a lab Windows machine, a deliberately vulnerable virtual machine, a container, or a system with written permission. Use only credentials created for the lab. Do not attempt to capture, crack, or reuse credentials from systems you do not own.

---

## 1. Fundamentals

Server Message Block, or SMB, is a protocol for sharing files, printers, and named pipes over a network. It originated in the 1980s and was later built into every Windows version. SMB runs directly over TCP on port 445 in modern systems. Older systems also expose it over NetBIOS on port 139. [[SMB-Enumeration|SMB enumeration]] explains the protocol in depth; this note focuses on two practical tools.

smbclient is part of the Samba suite. Samba is an open-source implementation of SMB that lets Unix-like systems share files with Windows clients. smbclient is its command-line client. It can list shares on a remote host, connect to a share, browse directories, and transfer files. For enumeration, the most useful mode is the share list, which answers the question: what resources does this host offer?

enum4linux-ng is a Python tool that queries SMB and NetBIOS services and collects a broad set of facts in one run. The name refers to the older enum4linux Perl script. The "ng" version is a rewrite with structured output and clearer options. It can enumerate shares, users, groups, operating-system information, domain details, and password policy. It is a discovery tool, not an exploitation tool.

Why use both? smbclient gives a direct, trustworthy view of one service. enum4linux-ng gathers many related facts quickly. When they agree, confidence rises. When they disagree, the difference is a clue that one query was blocked or that the host behaves differently for different requests.

A tester uses these tools after a port scan shows 139 or 445 open. Running them against every host in a large range is wasteful and noisy. Target the hosts that actually offer SMB. In an authorized lab, the result is a list of shares and accounts that can be recorded as evidence.

---

## 2. Core theory

SMB uses a client-server conversation. The client first negotiates a protocol dialect, such as SMB 2.1 or SMB 3.1.1. It then authenticates, either with a real account or as an anonymous user. If authentication succeeds, the client can issue operations such as list shares, open a file, or query server information.

An anonymous session is often called a null session. Historically, Windows allowed unauthenticated users to enumerate a surprising amount of information. Modern versions restrict this, but labs and misconfigured systems may still allow it. A tester should try an anonymous query first, then use an explicitly authorized lab account if more access is needed. Never attempt anonymous enumeration outside a permitted test.

A share is a named resource exposed by the server. Common built-in shares include `C$` and `ADMIN$`, which are administrative shares, and `IPC$`, which supports interprocess communication. User-created shares appear with names chosen by the administrator. Each share has a type, such as `Disk` or `IPC`, and a set of access rights. Listing shares does not mean reading their contents; access is checked separately.

NetBIOS is an older naming and session layer that still appears on some networks. It uses UDP port 137 for name service, UDP 138 for datagrams, and TCP 139 for sessions. [[NetBIOS-Enumeration|NetBIOS enumeration]] covers these ports. enum4linux-ng can query this layer to recover a workgroup or domain name and a list of names registered by the host.

Relative identifiers, or RIDs, are numeric suffixes inside Windows security identifiers. RID cycling means asking the server about a sequence of RIDs to discover accounts that were not listed directly. This technique is built into enum4linux-ng. It is a legitimate enumeration method in an authorized test, but it can generate many requests, so use it deliberately and within the agreed test window.

Password policy data reveals rules such as minimum length, lockout threshold, and lockout duration. This is configuration information that a tester records alongside other findings. It is not a credential attack. The goal is to understand the environment, not to guess passwords.

---

## 3. Technical internals

smbclient's share-list mode uses a local hostname or IP address and a UNC path of the form `//host`. The `-N` flag suppresses the password prompt and performs an anonymous attempt. The `-p` flag selects the port. The `-W` flag sets the workgroup or domain name when it is known. The `-A` flag reads credentials from a file, which reduces accidental exposure of a password on the command line.

enum4linux-ng groups its options by task. The most commonly used ones are listed below.

| Option | Purpose |
|---|---|
| `-A` | Run all enumeration checks |
| `-u` | Supply a username |
| `-p` | Supply a password |
| `-U` | Enumerate users |
| `-G` | Enumerate groups |
| `-S` | Enumerate shares |
| `-P` | Enumerate password policy |
| `-I` | Enumerate workgroup or domain information |
| `-O` | Enumerate operating-system information |
| `-r` | Perform RID cycling |
| `-oJ` | Write results to a JSON file |

Flag sets vary between versions. Check `enum4linux-ng -h` on your system before using an option that is not in this table.

The following diagram shows how the two tools fit into an SMB enumeration workflow. Each stage produces evidence used by the next.

```mermaid
flowchart TD
  A["Port 445 or 139 open"] --> B["Anonymous share list with smbclient"]
  B --> C{"Access denied?"}
  C -->|Yes| D["Retry with authorized lab account"]
  C -->|No| E["Record share list"]
  D --> E
  E --> F["enum4linux-ng user and group queries"]
  F --> G["Policy and OS information"]
  G --> H["Correlated SMB inventory"]
```

The decision box is the key part. An anonymous failure is not a dead end; it is a result. The tester records it, then uses an authorized account if the lab rules allow. The final inventory feeds [[Active-Directory-Enumeration|Active Directory enumeration]] when a domain is present.

---

## 4. Practical implementation

The fictional lab host is `192.168.56.20`, a Windows virtual machine on an isolated network. All output below is illustrative and reconstructed for teaching. No real credentials or captured data appear.

### Installation and privileges

On Debian and Ubuntu, install smbclient with `sudo apt install smbclient`. Install enum4linux-ng from its official repository with `python3 -m pip install enum4linux-ng` inside a virtual environment. Both tools run as a normal user; no root privileges are required. Confirm with `smbclient --version` and `enum4linux-ng -h`.

### Listing shares anonymously

```bash
smbclient -L //192.168.56.20 -N -p 445
```

Purpose: request a share list without supplying credentials. `-L` lists shares, `-N` skips the password prompt, and `-p 445` targets modern SMB over TCP.

Illustrative output:

```text
Sharename       Type      Comment
---------       ----      -------
ADMIN$          Disk      Remote Admin
C$              Disk      Default share
IPC$            IPC       Remote IPC
Public          Disk      Lab file share
```

Interpretation: four shares exist. `Public` is a non-default share and is the interesting result. Seeing a share in a list does not prove read access, so the next step would be an authorized connection test. Administrative shares are normal on Windows and are not findings by themselves.

### Connecting with a lab account

```bash
smbclient //192.168.56.20/Public -U 'LAB\student' -W LAB -p 445
```

Purpose: connect to the `Public` share using a credentials created for the lab. The shell will prompt for the password, which keeps it out of the command history. Once connected, the prompt changes to `smb: \>`.

Inside the session, a directory listing is enough for enumeration:

```text
smb: \> ls
  .                                   D        0  Thu Nov 26 10:00:00 2026
  ..                                  D        0  Thu Nov 26 10:00:00 2026
  readme.txt                          N       42  Thu Nov 26 09:30:00 2026
```

Interpretation: the share is readable and contains one text file. A tester records this as demonstrated read access. Do not download or copy data unless the rules of engagement explicitly allow it. In a lab, reading a single known text file is a safe way to confirm access.

### Broad enumeration with enum4linux-ng

```bash
enum4linux-ng -A -oJ lab-smb 192.168.56.20
```

Purpose: run the full check set and write a JSON report. `-A` enables all enumeration checks, and `-oJ lab-smb` writes `lab-smb.json`. Keep this file with your evidence.

Illustrative excerpt:

```text
[+] Enumerating shares
    IPC$    IPC
    Public  Disk
[+] Enumerating users
    LAB\student
    LAB\administrator
[+] Password policy
    Minimum password length: 8
    Lockout threshold: 5
```

Interpretation: the tool confirms the share list and adds user names and policy values. Treat the user list as a lead to verify with another method, because NetBIOS and RID responses can be incomplete. The password policy is configuration data, not a vulnerability finding on its own.

### Targeted checks to reduce noise

```bash
enum4linux-ng -S -I -O 192.168.56.20
```

Purpose: enumerate shares, domain information, and operating-system details only. Targeted checks are faster and less intrusive than `-A`. Use them when you already know which facts you need or when the test window is short.

### Common errors and fixes

- `Connection refused`: SMB is not listening on that port. Confirm with a port scan.
- `NT_STATUS_ACCESS_DENIED`: anonymous access is disabled. Record the result and use a lab account if permitted.
- `tree connect failed: NT_STATUS_BAD_NETWORK_NAME`: the share name is wrong or the share no longer exists.
- enum4linux-ng returns an empty user list: the host restricts anonymous account queries. Try an authorized account or another enumeration source.
- Very slow RID cycling: reduce scope or skip it; it can produce many requests.

### Defensive relevance

Defenders should disable SMBv1, require SMB signing where possible, restrict anonymous enumeration, and disable NetBIOS over TCP/IP when it is not needed. On Windows, monitor network share access events such as event 5140 and logon events such as event 4624 with logon type 3. Repeated share-list requests from one source are a useful detection signal. A tester should expect these alerts in a well-monitored environment and record them as evidence of detection coverage.

---

## 5. Advanced

At enterprise scale, manual SMB enumeration feeds into domain analysis. User and group names recovered here become inputs to [[Windows-Domain-Enumeration|Windows domain enumeration]] and [[Active-Directory-Enumeration|Active Directory enumeration]]. Share names become targets for access-control review. Password policy values become part of a configuration assessment.

Automation should stay conservative. A script can call smbclient for a known list of hosts and store share lists in separate files, then a reviewer reads them. Avoid unbounded loops over large subnets; they are slow, noisy, and likely outside the agreed scope. The following example keeps the target list explicit.

```bash
#!/usr/bin/env bash
# Illustrative lab-only SMB share collector. Targets must be authorized.
set -u
while read -r HOST; do
  [ -z "$HOST" ] && continue
  smbclient -L "//${HOST}" -N -p 445 > "shares-${HOST}.txt" 2>&1
done < lab-smb-hosts.txt
```

Objective: collect anonymous share lists for hosts in a small, explicit file. Dependencies: Bash and smbclient. Structure: one output file per host. Expected output: text files containing either share lists or access-denied messages. Interpretation: an access-denied message is a valid result and should be recorded, not deleted. Limitations: no authentication is attempted, so protected shares will not appear. Security: no credentials are stored or transmitted beyond the lab target.

Structured output from enum4linux-ng is easier to correlate than plain text. A tester can merge JSON reports from several hosts and compare share names or policy values across the estate. Differences often reveal misconfigurations, such as one host that still allows anonymous access while others do not.

Trade-offs: smbclient is precise but narrow. enum4linux-ng is broad but can return unverified data. Always confirm a consequential finding with a second method before reporting it. This habit connects directly to [[Manual-Vulnerability-Verification|manual vulnerability verification]] and reduces the risk of recording a false positive.

---

## 6. Common mistakes, misconceptions, and test-plan fit

The most common mistake is treating a share listing as a vulnerability. Listing a share only shows that the server advertises it. Access depends on the credentials used and the share's access control list. A tester records the listing as an observation and tests access separately, within the lab boundary. [[SMB-Enumeration|SMB enumeration]] separates these two questions clearly.

A second mistake is using real credentials in a lab tool. Credentials typed on a command line can appear in shell history and process listings. Prefer an interactive password prompt or a lab-only credentials file that is deleted afterwards. Never reuse a production password in a lab, even if the account name looks harmless.

A third mistake is assuming that an empty user list means there are no users. SMB enumeration often depends on the identity used. Anonymous queries may return nothing while an authenticated query returns many accounts. The empty result is still useful because it tells you that anonymous account enumeration is blocked.

RID cycling deserves care. It can produce many requests and may look like brute-force activity in monitoring. Use it only when the test plan allows it, keep it short, and record the time window. A noisy query that exceeds the agreed rate is a process error even if the tool works correctly.

Another mistake is believing that every `ADMIN$` or `C$` share is a finding. These shares are default on Windows and are protected by administrative permissions. Their presence is normal. A finding requires evidence of unintended access or a configuration weakness, not merely the existence of a default share.

Version differences matter. The original enum4linux and enum4linux-ng accept different option sets and format output differently. Record which version you used. Confirm an option with `-h` before relying on it, especially `-N`, which has had different meanings across versions.

The tools fit into a staged workflow. A port scan shows 445 open. smbclient confirms the service and lists shares. enum4linux-ng adds users, groups, and policy. If a domain is present, the account facts feed [[Windows-Domain-Enumeration|Windows domain enumeration]] and [[Active-Directory-Enumeration|Active Directory enumeration]]. Any candidate weakness then goes through [[Manual-Vulnerability-Verification|manual vulnerability verification]] before it is reported.

In a test plan, state whether anonymous enumeration is in scope and whether an account will be supplied. State that no data will be copied and no objects will be modified. This makes the boundary explicit for both the tester and the client.

Defensively, the key controls are disabling SMBv1, requiring signing, restricting anonymous access, and monitoring network share access. A tester should expect these controls and treat a blocked query as a positive signal about the environment rather than an obstacle.

---

## 7. Worked lab exercise

This exercise targets the fictional lab Windows VM `192.168.56.20`. The assumption is that a port scan showed 445 open. The objective is to produce a share list, an account list from an authorized bind, and a password policy observation, then explain what each result does and does not prove.

Step one: run `smbclient -L //192.168.56.20 -N -p 445` and save the output. Expected observation is a table with `ADMIN$`, `C$`, `IPC$`, and a non-default share. This proves the server advertises those shares. It does not prove read access.

Step two: run `enum4linux-ng -A -oJ lab-smb 192.168.56.20` and keep `lab-smb.json` with the evidence. Expected observation is a section for shares, users, groups, and policy. Record which sections are empty. Empty sections are observations about the identity used, not proof that the objects do not exist.

Step three: connect to the non-default share with `smbclient //192.168.56.20/Public -U 'LAB\student' -W LAB` and run `ls` only. Expected observation is a directory listing. This demonstrates read access with a lab account. Do not copy files.

Step four: compare the two share lists. If they disagree, write down both results with the identity that produced each. A disagreement is a research question, not an error to hide.

Debrief questions: why is `C$` not a finding by itself? What changes when you move from an anonymous bind to an authenticated bind? How would you state the password policy observation in one sentence? Which result needs a second source before it can be reported?

Evidence handling: store command text and output together. Record the tool version and the date. Do not include any real password. Keep the JSON report as the structured record.

Cleanup: exit the smbclient session, remove any lab credentials file you created, and restore the snapshot if the exercise changed the host. Verification of any candidate weakness belongs in [[Manual-Vulnerability-Verification|manual vulnerability verification]].

---

## 8. Summary of key points

SMB enumeration answers a small set of questions with two complementary tools. smbclient is the precise instrument: it lists shares and connects to a named share with a chosen identity. enum4linux-ng is the broad instrument: it collects users, groups, policy, operating-system details, and domain information in one pass. Neither tool proves access or vulnerability on its own.

The identity used for a query determines what is visible. Anonymous results are often sparse. Authenticated results are richer but must use credentials created for the lab. Record the identity with every observation. A share list without an identity label cannot be interpreted later.

Default administrative shares are normal. A non-default share is a lead worth checking, but access still requires a separate test. Account names and policy values are configuration data. They become useful when compared across hosts or across time.

Every observation should be written as an observation. "The server listed a share named Public" is a fact. "The share is insecure" is a conclusion that needs evidence of unintended access. Keeping the two separate prevents false findings and supports a clean review.

The workflow continues with domain analysis when a domain exists and ends with manual verification before any report is written. Cleanup restores the lab to its starting state.

---

## References

- [smbclient Manual Page](https://www.samba.org/samba/docs/current/man-html/smbclient.1.html) — Samba Project. Official flag and syntax reference. Accessed 2026-11-26.
- [Samba Documentation](https://www.samba.org/samba/docs/) — Samba Project. SMB protocol and configuration background. Accessed 2026-11-26.
- [enum4linux-ng Repository](https://github.com/cddmp/enum4linux-ng) — cddmp. Official tool README and option list. Accessed 2026-11-26.
- [MS-SMB2: Server Message Block (SMB) Protocol Versions 2 and 3](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-smb2/) — Microsoft. Official protocol specification. Accessed 2026-11-26.
- [NIST SP 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. 2008. Authorized testing guidance. Accessed 2026-11-26.
