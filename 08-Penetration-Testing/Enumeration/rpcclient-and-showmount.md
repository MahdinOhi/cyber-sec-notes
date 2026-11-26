---
title: rpcclient and showmount
aliases:
  - rpcclient Enumeration
  - showmount Enumeration
tags:
  - penetration-testing
  - enumeration
  - rpc
  - nfs
type: tool
status: reviewed
category: Enumeration Tools
difficulty: intermediate
created: 2026-11-26
updated: 2026-11-26
---

# rpcclient and showmount

> [!info]+ Key idea
>
> rpcclient queries Microsoft remote procedure call services over SMB to read domain and server information, while showmount reads the export list of a Network File System server. Each tool answers a narrow question that a general port scan cannot.

> [!warning]+ Authorization boundary
>
> Use both tools only on lab servers, isolated virtual machines, containers, or hosts with written authorization. Do not modify users, shares, or exports. Do not read data from real file systems. Read-only enumeration is the rule here.

---

## 1. Fundamentals

Remote procedure call, or RPC, is a programming pattern that lets one computer ask another to run a function. The caller sends a request with parameters, and the remote service sends back a result. Many Windows and Unix services are built on RPC. [[RPC-Enumeration|RPC enumeration]] explains the model and the common program numbers.

rpcclient is a Samba tool that speaks the Microsoft RPC services used by Windows file and domain servers. It connects over SMB, normally on port 445, and presents an interactive prompt with commands such as `enumdomusers` and `netshareenum`. It is a read-only tool when you use query commands, which is how this note uses it.

showmount is a tool from the NFS utilities package. Network File System, or NFS, is a Unix-style file-sharing protocol. showmount asks the mount daemon which directories a server exports and, optionally, which clients have mounted them. [[NFS-Enumeration|NFS enumeration]] describes the protocol and its access controls.

A tester reaches these tools after a scan shows port 445 or the NFS-related RPC ports open. They add detail to the service inventory. rpcclient can reveal account names and domain policy. showmount can reveal export paths and the hosts allowed to mount them. Both results are configuration facts that feed later analysis.

The tools are old but still relevant. Windows servers continue to expose RPC services, and NFS remains common in Unix and cloud environments. Because the tools are simple and text based, they are easy to record in evidence. Every command and reply can be saved to a file for the report.

---

## 2. Core theory

SMB RPC services are addressed by interface names and UUIDs. rpcclient hides most of that detail behind readable command names. When you type `enumdomusers`, rpcclient calls the appropriate remote interface and prints the returned list. The information returned depends on the account used to bind. An anonymous bind usually returns little; an authenticated lab account returns more. This is why the tester records the identity used for each query.

A domain in this context is a Windows security boundary with a shared account database. A local server that is not part of a domain still has a local account database, and rpcclient may return those accounts instead. The difference matters when interpreting results. An empty domain response does not always mean there are no users; it can mean the target is not a domain controller.

Domain policy values include password length, lockout threshold, and account flags. rpcclient can show these with query commands. This is configuration review. The tester should not attempt to set or change any value, because that would be a modification of the lab system outside a read-only enumeration exercise.

NFS uses RPC port mapping. The portmapper service listens on TCP and UDP port 111 and tells clients which port hosts each RPC program. NFS itself is program 100003, the mount daemon is 100005, and the portmapper is 100000. `rpcinfo -p` queries the portmapper and prints a table of programs, versions, protocols, and ports. That table explains why an NFS server may appear to use several high-numbered ports.

An export is a directory that the NFS server makes available to clients. Each export has an access list and options such as `ro` for read-only or `rw` for read-write. The `root_squash` option maps a client's root user to an unprivileged account on the server. showmount shows the export paths and, in some configurations, the client names allowed to mount them. It does not show file contents.

showmount can be disabled or filtered on a hardened server. A "permission denied" result is therefore a valid measurement of hardening, not a failure of the tester. Record it and move on.

---

## 3. Technical internals

rpcclient syntax has two forms. The interactive form opens a prompt after connecting. The single-command form uses `-c` to run one query and exit. The single-command form is better for evidence because each result is a separate, named output.

| Option or command | Meaning |
|---|---|
| `-U` | Set the username for the SMB session |
| `-N` | Suppress the password prompt |
| `-c` | Run one command and exit |
| `enumdomusers` | List domain or local users |
| `enumdomgroups` | List domain or local groups |
| `querydominfo` | Show domain information |
| `getdompwinfo` | Show domain password policy |
| `netshareenum` | List SMB shares |
| `srvinfo` | Show server information |
| `lookupnames` | Resolve a name to a security identifier |

The output format is plain lines with names and identifiers. A user line may look like `user:[student] rid:[0x451]`. The hexadecimal value is the relative identifier, or RID. Treat these values as data, not as targets for further action in this phase.

showmount options are short.

| Option | Meaning |
|---|---|
| `-e` | Print the export list |
| `-a` | Print clients with current mounts |
| `-d` | Print directories mounted by clients |

`rpcinfo -p host` prints the RPC program table. It is often the first command because it confirms which NFS-related services are reachable.

The diagram shows the order of operations for both tools. Each path starts from an open port and ends with a recorded fact.

```mermaid
flowchart TD
  A["Port 445 open"] --> B["rpcclient anonymous bind"]
  B --> C{"More access needed?"}
  C -->|Yes| D["Bind with authorized lab account"]
  C -->|No| E["Read-only RPC queries"]
  F["Port 111 or NFS ports open"] --> G["rpcinfo program table"]
  G --> H["showmount export list"]
  E --> I["Recorded inventory"]
  H --> I
```

The decision box reminds you that identity controls visibility. Do not bypass that boundary. If the lab rules allow an account, use it; otherwise record the anonymous result.

---

## 4. Practical implementation

The fictional lab contains a Windows VM at `192.168.56.20` and a Linux NFS server at `192.168.56.40`. All output is illustrative and reconstructed for teaching.

### Installation and privileges

On Debian and Ubuntu, install rpcclient with `sudo apt install samba-common-bin` or the full `smbclient` package. Install showmount and rpcinfo with `sudo apt install nfs-common`. No root privileges are needed for read-only queries. Confirm with `rpcclient --help` and `showmount --help`.

### Anonymous RPC queries

```bash
rpcclient -U '' -N -c 'netshareenum' 192.168.56.20
```

Purpose: list SMB shares through an RPC call. `-U ''` requests an anonymous username and `-N` skips the password prompt. `-c` runs one command.

Illustrative output:

```text
netshareenum result: WERR_OK
    IPC$            type: 0x80000003
    Public          type: 0x0
```

Interpretation: the server returned two shares. The type value is a bit field; `0x0` usually means a disk share. If the result is `WERR_ACCESS_DENIED`, record that anonymous RPC access is blocked.

### Authenticated domain queries

```bash
rpcclient -U 'LAB\student' -c 'enumdomusers; enumdomgroups; querydominfo; getdompwinfo' 192.168.56.20
```

Purpose: run several read-only queries with an authorized lab account. The shell prompts for the password. Each command is separated by a semicolon inside the quoted string passed to rpcclient, which is rpcclient's own command separator and not a Mermaid statement.

Illustrative output:

```text
user:[student] rid:[0x451]
user:[teacher] rid:[0x452]
group:[Lab Users] rid:[0x301]
Domain Name: LAB
Password Length: 8
Lockout Threshold: 5
```

Interpretation: two accounts and one group exist in the lab domain, and the password policy is visible. These are configuration facts. Do not run commands that write user attributes or change policy.

### Server information

```bash
rpcclient -U '' -N -c 'srvinfo' 192.168.56.20
```

Purpose: read server-level information such as the server name and platform. Expected output is a short list of fields. Interpretation: compare the reported platform with the OS guess from a port scan. A mismatch is a reason to verify manually.

### RPC program table

```bash
rpcinfo -p 192.168.56.40
```

Purpose: list the RPC programs and ports on the NFS server.

Illustrative output:

```text
program vers proto   port
100000    4   tcp    111  portmapper
100003    4   udp   2049  nfs
100005    3   udp   2049  mountd
```

Interpretation: the portmapper is present, NFS version 4 is available on port 2049, and the mount daemon is registered. This table explains the ports a scan would show.

### NFS export list

```bash
showmount -e 192.168.56.40
```

Purpose: read the export list. Illustrative output:

```text
Export list for 192.168.56.40:
/export/lab-share 192.168.56.0/24
/export/public    *
```

Interpretation: two exports exist. The first is restricted to the lab subnet. The second is exported to every host, which is a configuration fact worth recording. Do not mount either export unless the lab exercise explicitly requires it.

### Current mounts

```bash
showmount -a 192.168.56.40
```

Purpose: list clients that currently hold mounts. Many servers disable this query. An empty list or an error is a valid result. Interpretation: do not assume no clients exist; the query may be blocked.

### Common errors and fixes

- `RPC: Port mapper failure`: port 111 is filtered or the portmapper is not running.
- `clnt_create: RPC: Program not registered`: the requested RPC service is not available on that host.
- `NT_STATUS_ACCESS_DENIED`: the account cannot perform that RPC query. Record the limit.
- `showmount: cannot get access list`: the server blocks export listing. Record it.
- Garbled rpcclient output: the target may not be a domain controller. Re-run with `srvinfo` to identify the server role.

### Defensive relevance

Limit anonymous RPC access, disable unused RPC services, and restrict NFS exports to named hosts with read-only options where possible. Enable `root_squash` and filter port 111 and NFS ports at the network boundary. Monitor for repeated RPC queries from a single source. In a test, these controls reduce what the tools return, and that reduction is evidence that the defence works.

---

## 5. Advanced

RPC and NFS data is most useful when combined with other inventory sources. Share names from rpcclient can be compared with the list from [[smbclient-and-enum4linux-ng|smbclient and enum4linux-ng]]. Exports from showmount can be compared with the host's documented file services. Agreement increases confidence; disagreement points to a host that behaves differently for different protocols.

A tester can automate read-only evidence collection with a small script. Keep the target list explicit and the command set narrow.

```bash
#!/usr/bin/env bash
# Illustrative lab-only read-only collector. Targets must be authorized.
set -u
SMB_HOST="192.168.56.20"
NFS_HOST="192.168.56.40"

rpcclient -U '' -N -c 'netshareenum' "$SMB_HOST" > smb-shares.txt 2>&1
rpcinfo -p "$NFS_HOST" > rpc-programs.txt 2>&1
showmount -e "$NFS_HOST" > nfs-exports.txt 2>&1
```

Objective: save three pieces of read-only evidence to files. Dependencies: Bash, Samba client tools, and NFS utilities. Expected output: three text files. Interpretation: error text in a file is still a result and should be preserved. Limitations: no authentication is attempted, so protected data will not appear. Security: the script performs no writes and stores no credentials.

For deeper analysis, compare export access lists with the client addresses seen in `showmount -a`. A mismatch may indicate a stale configuration or an unexpected client. Record the observation as a question, not a confirmed finding, until it is verified. That discipline is the subject of [[Manual-Vulnerability-Verification|manual vulnerability verification]].

Trade-offs: rpcclient gives deep Windows-specific data but depends on account privileges. showmount is quick but can be disabled. rpcinfo is reliable but only lists programs, not configuration. Use each for what it does well, and do not draw conclusions beyond the data returned.

---

## 6. Common mistakes, misconceptions, and test-plan fit

A common mistake is interpreting an empty domain user list as proof that no accounts exist. rpcclient returns different data depending on the identity used and the role of the target. A member server is not a domain controller and may expose only local accounts. Check `srvinfo` first and record the server role before drawing conclusions.

A second mistake is using a command that changes state. rpcclient supports commands that set user attributes and policy values. Those are outside a read-only enumeration exercise. Stick to the query commands listed in this note and state in the test plan that no changes will be made.

A third mistake is treating a visible NFS export as accessible. showmount reads the export list, not the file system. Access depends on the client address, the export options, and user mapping. A tester records the export and, if the lab rules allow, verifies access separately. Do not read file contents during enumeration.

Another mistake is assuming NFS always uses port 2049. With portmapper, the mount daemon and related services may use other ports, which can change after a reboot. `rpcinfo -p` is the reliable way to find the current table. Record the output with a timestamp because the mapping can drift.

A misconception about showmount is that an empty `-a` result means nobody is using the share. Many servers disable that query or return a filtered list. An empty result is a limit of the observation, not a fact about clients.

Version and platform differences matter. SMB RPC behaviour differs between Windows versions and between Samba implementations. Output fields may vary. Record the tool version and the report text exactly, so a reviewer can see what was actually returned.

The tools fit into a staged workflow. A port scan shows 445 or NFS-related ports. rpcclient deepens the Windows view and showmount deepens the Unix view. Results are compared with the share lists from [[smbclient-and-enum4linux-ng|smbclient and enum4linux-ng]] and the export configuration from the asset register. Differences become questions for [[Enumeration-Result-Analysis|enumeration result analysis]].

In a test plan, name the hosts that may be queried and confirm that read-only RPC and export queries are permitted. State the time window for RID cycling if it is used. State that no exports will be mounted and no files will be read unless separately authorized.

Defensively, restrict anonymous RPC, disable unused services, lock exports to named hosts, and enable root squashing. A tester should treat a blocked query as a hardening observation. After a change, repeat the same commands to confirm the new behaviour.

---

## 7. Worked lab exercise

This exercise uses the fictional Windows lab VM `192.168.56.20` and the fictional NFS server `192.168.56.40`. The objective is to identify server roles, list shares and exports, and explain what each result proves.

Step one: run `rpcclient -U '' -N -c 'srvinfo' 192.168.56.20`. Expected observation is a short set of server fields. This tells you whether the target is likely a domain controller or a member server, which changes how you interpret later account lists.

Step two: run `rpcclient -U '' -N -c 'netshareenum' 192.168.56.20` and save the output. Expected observation is a share table. This proves the RPC interface returned share names to an anonymous bind. It does not prove access rights.

Step three: run the authenticated query with the lab account shown earlier. Expected observation is a user list, a group list, and policy values. Record the identity used. Do not run any command that writes user attributes.

Step four: run `rpcinfo -p 192.168.56.40`. Expected observation is a program table containing portmapper and NFS entries. This explains which ports a scan would show.

Step five: run `showmount -e 192.168.56.40`. Expected observation is a list of export paths and client addresses. This proves the mount daemon advertised those exports. It does not prove that a client can read them.

Debrief questions: why does server role change the interpretation of an empty user list? What is the difference between a share listing and share access? Why can NFS ports change after a reboot? Which result would you verify with a second source before reporting?

Evidence handling: save each command with its output, record tool versions and the date, and include no real credentials. Cleanup: exit any interactive session and restore the snapshot if the lab host changed.

---

## 8. Summary of key points

rpcclient and showmount cover two different protocol families. rpcclient reads Microsoft RPC services over SMB and returns server information, share lists, account lists, and policy values. showmount reads the NFS export list and, where permitted, current mounts. rpcinfo supplies the RPC program table that explains NFS port use.

Both tools answer "what is offered?" rather than "what can I do?" A listed share is not proof of access. An exported path is not proof that a client can read it. Access depends on identity, network location, and server configuration. Record what the tool returned and stop there.

Roles matter. A domain controller and a member server return different account data. A server that blocks export listing is not necessarily broken. These limits are part of the observation and should appear in the evidence.

Read-only operation is the rule. Do not set user attributes, change policy, or mount exports during enumeration. Keep the command set small, the target list explicit, and the evidence complete. Feed any candidate weakness into manual verification before reporting it.

---

## 9. Final operator notes

Keep the two protocol families separate in your notes. An RPC result and an NFS result may come from the same lab network, but they answer different questions and require different verification. A single mixed table is harder to review than two short sections.

Record the exact command string with each result, including the identity used. A share list from an anonymous bind and one from a lab account are different observations. Without the identity label, a reviewer cannot interpret either.

When a query is blocked, write the error text rather than paraphrasing it. The precise message often tells you whether the problem was authentication, a missing RPC program, or a filtered port. This is faster than repeating the query with different flags.

End every session by closing interactive prompts and removing temporary files. Restore the lab snapshot if the exercise changed the host. A clean lab is a sign of a controlled test.

---

## References

- [rpcclient Manual Page](https://www.samba.org/samba/docs/current/man-html/rpcclient.1.html) — Samba Project. Official command reference. Accessed 2026-11-26.
- [showmount Manual Page](https://linux.die.net/man/8/showmount) — Linux man-pages. Official export listing options. Accessed 2026-11-26.
- [rpcinfo Manual Page](https://linux.die.net/man/8/rpcinfo) — Linux man-pages. Official RPC program table reference. Accessed 2026-11-26.
- [RFC 1813: NFS Version 3 Protocol Specification](https://www.rfc-editor.org/rfc/rfc1813) — RFC Editor. 1995. NFS and mount protocol background. Accessed 2026-11-26.
- [NIST SP 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. 2008. Authorized testing guidance. Accessed 2026-11-26.
