---
title: SMB Enumeration
aliases:
  - Server Message Block Enumeration
  - SMB Scanning
tags:
  - scanning
  - enumeration
  - smb
  - windows
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# SMB Enumeration

> [!info]+ Key idea
>
> SMB enumeration queries the Server Message Block service on ports 139 and 445 to learn a host's name, domain, operating system, shared folders, users, and policy settings. It is one of the richest sources of network information and is highly observable, so it belongs in an authorized lab with signing and access control configured deliberately.

## Introduction and purpose

Server Message Block, abbreviated SMB, is a protocol for sharing files, printers, and other resources over a network. It is most associated with Windows, but Samba implements it on Linux and is common on network storage devices. SMB enumeration extracts the information the protocol exposes: the server name, the workgroup or domain, the operating system version, the list of shares, user and group names, and security settings such as whether signing is required.

The purpose in testing is to map identity and data exposure. A share that allows anonymous reads may contain configuration files with credentials. A user list enables targeted password attacks. A machine name and domain help place the host in the network. Each fact narrows the next step.

For defenders, SMB is both valuable and risky. It carries day-to-day file access, but it also leaks more metadata than most protocols. Hardening SMB is a standard part of Windows and Samba security, and enumeration is how you verify that hardening worked.

## Historical development and protocol versions

SMB was created in the 1980s and evolved through several dialects. SMBv1 is old, insecure, and associated with widespread worms; it should be disabled. SMBv2 and SMBv3 are current and add significant changes in framing and security. NetBIOS over TCP/IP uses port 139 and encapsulates SMB sessions, while modern SMB runs directly over TCP on port 445.

Microsoft's MS-SMB and MS-SMB2 specifications document the protocol, and Samba publishes an implementation of the same behaviour. Nmap's SMB NSE scripts and tools such as smbclient implement enough of the protocol to perform enumeration without a full client. The version of SMB in use affects which Nmap scripts work, so record it when a scan reports it.

## Technical internals: how SMB enumeration works

SMB is a request-response protocol with a session layer. A client typically performs these steps during enumeration:

1. Establish a NetBIOS session on port 139, or a direct TCP session on port 445.
2. Negotiate an SMB dialect by sending a negotiate request and reading the server's supported versions.
3. Set up a session, either anonymously or with credentials. A null session uses an empty account and is the classic route to anonymous enumeration.
4. Use the IPC$ special share, which supports remote procedure calls for management functions.
5. Query the server for its name, domain, operating system, share list, and user list through those RPC calls.
6. Read access rights on each share to determine whether anonymous or guest access is allowed.

Nmap's NSE scripts automate these steps. Relevant scripts include `smb-protocols`, which lists supported dialects; `smb-os-discovery`, which reports name, domain, and OS; `smb-enum-shares`, which lists shares and access; `smb-enum-users`, which lists accounts; and `smb-security-mode`, which reports signing and guest access settings. Most are in the `safe` or `default` categories, but some require a credential and can be intrusive if they attempt many logins.

```mermaid
flowchart TD
    A["Port 139 or 445 open"] --> B["Negotiate SMB dialect"]
    B --> C["Set up session, anonymous or credentialed"]
    C --> D{"Session established?"}
    D -->|"No"| E["Record that enumeration is blocked"]
    D -->|"Yes"| F["Query server name and OS"]
    F --> G["List shares via IPC$"]
    G --> H["List users if permitted"]
    H --> I["Assess signing and guest policy"]
    I --> J["Compile evidence"]
```

The diagram shows that enumeration depends on session setup. If the server refuses anonymous sessions, the amount of information available drops sharply, which is the intended effect of hardening.

## Practical: SMB enumeration in the lab

The following uses a target at 192.168.56.10 on a private lab network, with Samba or a Windows lab VM configured for the exercise. Nmap 7.9x and smbclient from the Samba package are assumed. Output is illustrative and not a recording of a specific machine.

Check which SMB dialects are supported:

```bash
sudo nmap -p 445 --script smb-protocols 192.168.56.10
```

Discover name, domain, and operating system:

```bash
sudo nmap -p 445 --script smb-os-discovery 192.168.56.10
```

List shares:

```bash
sudo nmap -p 445 --script smb-enum-shares 192.168.56.10
```

Illustrative output:

```text
PORT    STATE SERVICE
445/tcp open  microsoft-ds

Host script results:
| smb-enum-shares:
|   IPC$ (type: IPC)
|   print$ (type: Disk, accessible by: authenticated users)
|   shared (type: Disk, accessible by: anonymous)
|_  backup (type: Disk, readable by: guest)
```

This is illustrative and not a recording of a specific host. The anonymous and guest access lines are the findings to verify manually.

Check signing and guest policy:

```bash
sudo nmap -p 445 --script smb-security-mode 192.168.56.10
```

Signing disabled means the session is vulnerable to relay and tampering in principle; on a lab host this is a finding to record and then remediate by enabling signing.

Connect with smbclient to verify a share. The `-N` flag suppresses the password prompt for an anonymous attempt:

```bash
smbclient //192.168.56.10/shared -N -L
```

The `-L` option lists shares on the server rather than entering a particular share. If anonymous listing succeeds, the exposure is confirmed. Use only dummy credentials in the lab; see [[Service-Enumeration]] for the scope rules on authentication attempts.

List users if the configuration permits it:

```bash
sudo nmap -p 445 --script smb-enum-users 192.168.56.10
```

Review a script before running it:

```bash
nmap --script-help smb-enum-users
```

The help text lists categories and arguments. Avoid scripts that attempt many authentications unless the engagement explicitly permits it.

## Security analysis: exposure, detection, and mitigation

SMB enumeration can disclose user names and readable shares, both of which directly enable further attacks. The attack surface is the combination of reachable SMB ports, permissive session settings, anonymous or guest access, missing signing, and stale accounts. SMBv1 adds known weaknesses and should never be enabled.

Detection comes from Windows event logs and Samba logs. Failed null sessions, access to IPC$ from an unfamiliar host, and a burst of share or user enumeration requests are visible events. A network IDS can alert on Nmap's SMB script traffic because the request sequence is distinctive. Enabling audit policies for logon and object access makes the lab a useful detection training ground.

Mitigation is well defined. Disable SMBv1. Require signing on both server and client where-compatible. Disable guest access and null sessions. Restrict share permissions to the accounts that need them and remove unnecessary shares. Apply the principle of least privilege to service accounts. Keep Samba or Windows patched. On a Linux Samba server, the `map to guest` and `restrict anonymous` settings control much of this behaviour; verify the running configuration after changing it.

> [!warning]+ Authorized use only
>
> Enumerate SMB only on local VMs, private ranges such as 192.168.56.0/24, 10.0.0.0/24, and 172.16.0.0/16, intentionally vulnerable lab images, or systems with written permission. Never enumerate shares or users on third-party systems. Use dummy accounts and synthetic data only.

> [!important]+ Confirm before reporting
>
> An NSE script's share list is a lead. Confirm anonymous or guest access with smbclient and record the exact command and response. A share that appears in a list may still be denied when read is attempted.

## Advanced: hardening verification and automation

SMB enumeration is a good verification tool for hardening work. Apply a change such as disabling guest access, then repeat `smb-security-mode` and `smb-enum-shares` to confirm the exposed settings changed. This before-and-after pattern is more convincing than reading a configuration file because it measures the live service.

Automation parses NSE script output from Nmap's XML. Each script appears as a `script` element with an `id` and a text body that contains the share or user details. A Python script can extract these into a report table and compare successive scans to detect a newly added share. Keep credentials out of command lines where possible, because process listings on a shared machine can expose them; use environment variables or a credential file with restrictive permissions.

Detection engineering uses the lab server's logs. Enable Samba logging at a level that records connection and share access events, run the enumeration scripts, and confirm that the log shows the sequence. Write an alert for anonymous IPC$ access from a source outside an allowlist and test whether normal lab traffic triggers it.

Failure scenarios include a host that blocks port 445 but answers on 139, a server that requires signing which Nmap scripts cannot satisfy anonymously, and a firewall that drops the session setup. Each outcome should be recorded with the evidence, because "no shares listed" may mean either a hardened host or a blocked probe.

## Common mistakes and misconceptions

Believing that an empty share list proves safety is wrong; it may mean the probe was blocked. Believing that SMB means Windows is wrong; Samba on Linux is common. Treating a user list as proof of weak passwords is wrong; it only supplies names for a separate test. Forgetting SMBv1 is a critical mistake from a security standpoint; it should be disabled everywhere.

Another error is running user-enumeration scripts that attempt many logins on a production system, which can lock accounts. In a lab the risk is contained, but scope approval is still required.

## Summary

SMB enumeration uses ports 139 and 445 to extract a host's name, domain, operating system, shares, users, and security settings. Nmap's SMB NSE scripts automate dialect negotiation, session setup, and RPC queries, and smbclient verifies findings manually. The technique is highly observable, so it must stay in authorized scope. Mitigation centres on disabling SMBv1, requiring signing, and removing anonymous access. Verification after hardening and careful log analysis turn enumeration into a defensive tool. See `01-Networking-Fundamentals/Protocols/` for NetBIOS and SMB background, and continue with [[SSH-Enumeration]].

## Worked example: from a port to a configuration finding

A full SMB enumeration session in the lab illustrates how separate facts combine. A SYN scan reports port 445 open. `smb-protocols` reports dialects SMB2 and SMB3 and confirms that SMB1 is absent, which is the desired state. `smb-os-discovery` reports a host name, a domain, and a kernel version. `smb-security-mode` reports that signing is not required and that guest access is enabled. `smb-enum-shares` lists a `public` share accessible to anonymous users. `smbclient //192.168.56.10/public -N -L` confirms the anonymous listing.

Each fact has a different role. The dialect list establishes which protocol features are in play. The host name and domain place the machine in the network. Signing policy affects resistance to relay attacks. Guest access and the share list establish data exposure. The manual smbclient check turns a script result into a confirmed observation. The report should keep the facts separate rather than collapsing them into a single statement, because the remediation for each is different.

Illustrative details in this paragraph are examples, not a recording of a specific host. Record the actual values from your lab.

## Null sessions and IPC$

A null session is a session established without credentials. Historically, Windows allowed anonymous access to the IPC$ share, which supports remote procedure calls for management functions. Those calls could enumerate users, shares, and trust relationships. Modern Windows restricts null sessions by default, and Samba has configuration settings that control the same behaviour.

The IPC$ share is not a normal file share. It is a logical resource used for inter-process communication over the network. Enumeration scripts connect to it to issue management queries. A server that refuses null sessions still allows authenticated users to enumerate, so the amount of information available depends on the policy for anonymous access.

Verifying a null session in the lab means attempting an anonymous connection and observing whether it succeeds. The `smbclient -N` option suppresses the password prompt, which produces the anonymous attempt. A success is a finding; a refusal means the setting is working. Record the exact command and reply.

## SMB signing and relay resistance

Signing adds a cryptographic integrity check to SMB messages. When signing is required, an attacker who can intercept and relay a connection cannot modify the messages without detection. When signing is optional or disabled, relay attacks become feasible in principle, which is why a missing signing requirement is a configuration finding even though enumeration itself is read-only.

Nmap's `smb-security-mode` script reports whether signing is enabled and whether it is required. There is a practical nuance: a server may support signing but not require it, which leaves negotiation open downgrade. Record both fields. The remediation is to require signing on the server and, in a Windows domain, to enforce it through policy. After the change, repeat the script and confirm that the reported state changed.

## User enumeration and account policy

Listing users is a separate question from listing shares. A user list supplies candidate names for password testing, which is a different activity with different authorization requirements. This domain stops at recording that user enumeration was possible. It does not guess passwords.

A server that permits anonymous user listing is misconfigured relative to a reasonable policy. The remediation is to restrict anonymous access to the RPC calls that provide account information. Verify by repeating `smb-enum-users` after the change; the result should no longer return names. In a Windows environment the relevant policy is the restriction of anonymous access; in Samba the configuration controls access to the SAMR and LSARPC interfaces.

## Extended detection and remediation

Windows event logs record logon events, including anonymous or null sessions, and access to IPC$. Samba logs connections and share access at a configurable level. In the lab, enable detailed logging and then run each enumeration script separately, noting which log entries each produces. This builds a mapping from tool action to defender signal.

A practical alert combines an unusual source address with anonymous IPC$ access or a burst of share enumeration requests. Test it against ordinary lab file access to measure false positives. Network telemetry adds a second signal: a single source opening many SMB sessions in a short interval is distinct from normal workstation behaviour.

Remediation verification is a loop. Disable guest access, require signing, restrict anonymous RPC, remove unnecessary shares, and disable SMB1. After each change, repeat the corresponding Nmap script and record the before-and-after output. A change that does not alter the live probe result has not taken effect, often because the service was not reloaded.

## Advanced: automation and cross-domain links

Nmap XML records each NSE script as an element with an identifier and a text body. A Python script using `xml.etree.ElementTree` can extract the share and security-mode results into a table and flag any host with anonymous access or signing disabled. Keep the raw script output beside the table because the text body contains detail that a summary can lose.

Integration with the web-security domain is possible when a lab host exposes both SMB and web services. A share containing web configuration files can reveal the application's database settings, which changes the focus of web testing. Record only the fact that the file was readable; do not reproduce secrets in the report. Use synthetic configuration values in the lab.

Failure scenarios are worth practising deliberately. A host that blocks port 445 but answers on 139 exercises NetBIOS session enumeration. A host requiring signing may refuse the anonymous setup that scripts rely on. A firewall that drops session setup produces ambiguous results. Each case should be recorded as an observation with the evidence, not dismissed as a failed scan.

## Common mistakes extended

Believing that SMB enumeration requires Windows is wrong; Samba is common on Linux and network appliances. Treating a share list as proof of read access is wrong; confirm with smbclient. Assuming SMB1 is acceptable because it appears in a scan is wrong; it should be disabled. Running user enumeration that attempts many logins on a production system can lock accounts. Forgetting to verify after a configuration change leaves a false sense of security.

## References

- [Nmap Scripting Engine documentation](https://nmap.org/book/nse.html) — Nmap Project, current. Accessed 2026-11-25.
- [MS-SMB2 specification](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-smb2/) — Microsoft, current. Accessed 2026-11-25.
- [Samba documentation](https://www.samba.org/samba/docs/) — Samba Team, current. Accessed 2026-11-25.
- [MITRE ATT&CK T1087: Account Discovery](https://attack.mitre.org/techniques/T1087/) — MITRE, current. Accessed 2026-11-25.
- [MITRE ATT&CK T1135: Network Share Discovery](https://attack.mitre.org/techniques/T1135/) — MITRE, current. Accessed 2026-11-25.
- [Microsoft guidance on SMB security](https://learn.microsoft.com/en-us/windows-server/storage/file-server/smb-security-hardening) — Microsoft, current. Accessed 2026-11-25.
