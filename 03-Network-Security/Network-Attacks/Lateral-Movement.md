---
title: Lateral Movement
aliases:
  - East-West Movement
  - Internal Network Spread
tags:
  - network-security
  - advanced-threats
  - active-directory
  - detection
type: attack-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Lateral Movement

> [!info]+ Key idea
>
> Lateral movement is the act of extending access from one compromised host to others inside the same network. It is east-west traffic, not traffic crossing the perimeter, and it usually uses legitimate remote administration services and valid credentials. Detection depends on knowing which hosts normally talk to which, and on correlating endpoint and identity events.

> [!note]+ Prerequisites
>
> Read `[[Credential-Replay]]`, `[[NTLM-Relay-Fundamentals]]`, `[[Kerberos-Attack-Fundamentals]]`, and `[[Advanced-Persistent-Threats]]` first. [[SSH]] and [[TCP]] are used from the completed networking domain. Active Directory design and privileged access policy belong in `11-Identity-and-Access-Management/` (path text; domain empty). All movement here is simulated inside an isolated lab.

---

## 1. Definition and Why It Matters

An attacker who compromises one machine rarely achieves the objective there. Data, privileged accounts, and critical systems usually live on other hosts. Lateral movement is the set of techniques used to reach them.

The phrase east-west traffic describes connections between hosts inside the same security zone, in contrast to north-south traffic, which crosses the network boundary. Perimeter firewalls often see little or no east-west traffic, so lateral movement can proceed unnoticed by perimeter-only monitoring.

Lateral movement is not a single exploit. It is a pattern built from three steps.

1. Discover what exists and where valuable assets are.
2. Obtain credentials or access tokens that work elsewhere.
3. Use a legitimate remote service to execute code or access data on the next host.

Because each step can use normal protocols, detection is a problem of context rather than signatures.

---

## 2. Discovery Inside the Network

Before moving, the attacker maps the environment. Common discovery methods are:

- querying DNS for host names and reverse lookups, described in `[[DNS-Enumeration]]`;
- listing domain computers, users, and groups through directory services;
- inspecting the local ARP cache and routing table to identify neighbouring subnets;
- enumerating local administrators and network shares;
- scanning internal hosts for open administrative ports, using the techniques in `[[Port-Scanning]]`;
- reading configuration files and scripts that contain host names or credentials.

From the defender's view, internal scanning is the noisiest part. A host that connects to many other hosts on many ports in a short time is a strong lead. More subtle attackers use directory queries and existing connections instead of scanning, which is why baselines matter.

---

## 3. Credential Reuse

Lateral movement usually depends on credentials that are valid on more than one host.

- A plaintext password from a file, a browser, or a phishing site can be used with any service that accepts passwords.
- An NTLM hash can be used in pass-the-hash attacks, described in `[[Credential-Replay]]`.
- A Kerberos ticket can be stolen and reused, described in `[[Kerberos-Attack-Fundamentals]]`.
- A local administrator password that is identical across machines allows movement to any of them. This is why local administrator password management is important.
- An SSH private key found on a compromised host can grant access to other servers that trust it.

The root cause is shared or reusable authentication material. If every host had a unique local administrator password and privileged accounts were restricted to dedicated administrative systems, a single compromise would stay contained.

---

## 4. Remote Services Used for Movement

MITRE ATT&CK groups these under Remote Services (T1021). The table lists common services in a Windows and Linux mixed lab.

| Service | Port | Typical use in movement | Defensive observation |
|---|---|---|---|
| SMB / Windows file sharing | TCP 445 | Remote file access, service creation, PsExec-style execution | Type 3 logons, new services, admin share access |
| Remote Desktop Protocol | TCP 3389 | Interactive graphical access | New interactive logons from unusual hosts |
| Windows Remote Management | TCP 5985 / 5986 | Remote PowerShell and command execution | winrm process on target, WMI events |
| WMI over DCOM | TCP 135 plus dynamic ports | Remote query and execution | WmiPrvSE activity, DCOM connections |
| SSH | TCP 22 | Remote shell on Linux and network devices | New sessions, key use, unusual source host |
| RDP through a gateway | 443 | Remote access via gateway | Gateway logs and source correlation |

In a lab, movement can be simulated safely by using these services with lab accounts between VMs you own. The network pattern is identical to a real intrusion, which is what makes it useful for detection practice.

### 4.1 Movement sequence

```mermaid
sequenceDiagram
    participant A as "Attacker-controlled VM 192.168.56.20"
    participant D as "Domain controller 192.168.56.30"
    participant F as "File server 192.168.56.40"
    participant W as "Workstation 192.168.56.50"
    A->>D: Query directory for computer names and groups
    D->>A: List of lab hosts
    A->>F: SMB connection using captured lab hash or ticket
    F->>A: Session established, type 3 logon logged
    A->>F: Read staged data and locate admin share
    A->>W: WinRM or RDP attempt using same credential
    W->>A: Session established
    Note over D,W: Each hop looks legitimate in isolation
    Note over A: Correlation across hosts reveals the path
```

The diagram shows why host-centric logging misses movement. Each destination sees an ordinary login. Only correlation across hosts and time reveals that one identity is appearing in many places.

---

## 5. Normal and Abnormal Behaviour

Normal behaviour:

- management systems connect to servers on administrative ports from a known subnet;
- users log on to their own workstations, not to each other's workstations;
- backup systems access many hosts on a schedule;
- administrative tools connect to a limited set of targets from a jump host.

Abnormal behaviour:

- a workstation connecting to many other workstations on ports 445, 3389, 5985, or 22;
- a user account authenticating to hosts it has never used before;
- a privileged account authenticating from a workstation rather than an administrative host;
- a new service installed on a remote host by an unexpected source;
- a host that begins acting as a client of administrative services it does not normally use;
- a chain of logons where the same account moves from host to host in minutes.

---

## 6. Prerequisites, Root Cause, and Impact

Prerequisites are a foothold on one host, a credential or token valid elsewhere, and network reach to the next host.

Root causes include:

- shared local administrator passwords across machines;
- over-privileged user accounts;
- flat networks with few trust boundaries;
- lack of egress and east-west filtering;
- insufficient separation between user and administrative identities.

Impact includes access to data on additional hosts, privilege escalation to domain-level control, deployment of ransomware or other payloads across the estate, and long-term persistence that survives removal of the original foothold.

---

## 7. Detection

### 7.1 Windows logs

- Event 4624 with Logon Type 3 on the destination host indicates a network logon. Record the source address and account.
- Event 4624 with Logon Type 2 or 10 indicates an interactive or remote interactive logon, typical of RDP.
- Event 4648 records explicit credentials, often seen before a movement hop.
- Event 4688 records process creation; look for remote execution utilities started by unusual parents.
- Event 7045 records service installation, which is common in PsExec-style movement.
- Sysmon event 1 provides command-line detail for process creation.

### 7.2 Wireshark and TShark

Packet capture is useful on a lab segment or a monitored host, but in a large network flow logs scale better.

```text
tcp.port == 445 || tcp.port == 3389 || tcp.port == 5985 || tcp.port == 22
```

```bash
# Purpose: list administrative connection pairs from a lab capture.
tshark -r lab-capture.pcapng \
  -Y 'tcp.flags.syn == 1 && tcp.flags.ack == 0 && (tcp.port == 445 || tcp.port == 3389 || tcp.port == 5985)' \
  -T fields -e ip.src -e ip.dst -e tcp.dstport | sort | uniq -c
```

The filter selects TCP SYN packets, which mark new connection attempts, to administrative ports. `sort | uniq -c` counts repeated pairs. It requires read access to your capture. A single source initiating many new connections to different internal destinations is the movement shape.

### 7.3 Zeek

Zeek's `conn.log` is the natural source for east-west analysis.

```zeek
@load base/protocols/conn

global admin_ports = { 445/tcp, 3389/tcp, 5985/tcp, 22/tcp };

event new_connection(c: connection)
{
    if ( c$id$orig_h in 192.168.56.0/24 &&
         c$id$resp_h in 192.168.56.0/24 &&
         c$id$resp_p in admin_ports &&
         c$id$orig_h != 192.168.56.30 )
    {
        NOTICE([$note=Notice::ACTION_NOTE,
                $msg=fmt("Internal admin connection %s -> %s:%s",
                         c$id$orig_h, c$id$resp_h, c$id$resp_p),
                $conn=c]);
    }
}
```

The script flags internal connections to administrative ports, excluding an expected management host. Verify set and subnet syntax against your Zeek version. In production you would feed this into a graph of normal relationships rather than alerting on every connection.

### 7.4 Suricata

```suricata
alert tcp $HOME_NET any -> $HOME_NET 445 (msg:"LAB Workstation to workstation SMB"; flow:to_server; sid:1001301; rev:1;)
alert tcp $HOME_NET any -> $HOME_NET 3389 (msg:"LAB Workstation to workstation RDP"; flow:to_server; sid:1001302; rev:1;)
```

These rules flag internal workstation-to-workstation administrative traffic. They will be noisy where peer-to-peer tools are legitimate, so define `$HOME_NET` and host groups carefully and tune with a baseline. Validate with `suricata -T` and a lab PCAP replay.

### 7.5 Correlation

The most effective detection combines:

- identity logs showing where an account authenticated;
- flow logs showing which hosts connected;
- endpoint logs showing what process initiated the connection;
- a baseline of normal host-to-host relationships.

A graph view helps: when an account appears on a host it has never used, and that host then initiates new connections, the path becomes visible.

---

## 8. Prevention and Mitigation

1. Implement segmentation and microsegmentation so workstations cannot reach each other's administrative ports. See `[[Internal-Network-Segmentation]]` and `[[Microsegmentation]]` in the planned `03-Network-Defenses/` module.
2. Use a privileged access workstation model and restrict where administrative accounts can log on.
3. Deploy a local administrator password solution so each machine has a unique local admin password.
4. Remove local administrator rights from ordinary users.
5. Enable Credential Guard, LSA Protection, and Protected Users on Windows systems.
6. Enforce MFA for remote access services, especially RDP and VPN.
7. Disable unused remote services and restrict the rest to management subnets with firewalls.
8. Prefer [[SSH]] keys with passphrases and central key management on Linux hosts.
9. Centralise and correlate identity, endpoint, and network logs with synchronised time.
10. Hunt regularly for the abnormal patterns in section 5.
11. Apply patches to internet-facing and internal systems to remove initial footholds.

---

## 9. Safe Lab Example

Assumed versions: Windows Server 2022 domain controller, two Windows 11 23H2 clients, Ubuntu 24.04 capture VM, Zeek 6.x, Suricata 7.x. Network `192.168.56.0/24`; lab account `labuser` / `Lab-Only-Password-123`.

1. Snapshot all VMs and confirm host-only networking.
2. Establish a baseline: capture normal traffic for a few minutes with no simulated movement.
3. From one lab client, connect to the second lab client over SMB using the lab account, then over WinRM. These are legitimate operations in your own lab.
4. Capture the traffic and run the TShark command in section 7.2. Compare the result with the baseline.
5. Load the Zeek script and Suricata rules and confirm notices and alerts for the simulated hops.
6. Check Windows event 4624 on the destination and record logon type, source address, and account.
7. Apply a firewall rule on the destination allowing administrative ports only from a management host, then repeat. Confirm the connection is blocked. Record the rollback command before applying the rule.
8. Clean up: remove the firewall rule, delete the lab account if temporary, restore snapshots, and delete captures.

> [!warning]+ Access-affecting changes
>
> Blocking administrative ports can cut your own management access. Add a rule allowing your management VM first, keep console access, and prepare a rollback command. Never simulate movement involving hosts or accounts outside your lab.

---

## 10. Limitations

- Flow visibility is required; a perimeter-only sensor cannot see east-west movement.
- Encrypted protocols hide payload content, so detection relies on endpoints, metadata, and timing.
- Legitimate administration can look identical to movement; baselines and change records are essential.
- A single stolen credential that is used only once may not cross a threshold, so cross-account correlation is needed.
- Heavy internal scanning is easier to detect than patient, low-volume discovery using directory queries.

---

## References

- [MITRE ATT&CK, Lateral Movement, TA0008](https://attack.mitre.org/tactics/TA0008/) — MITRE, current. Accessed 2026-11-23.
- [MITRE ATT&CK, Remote Services, T1021](https://attack.mitre.org/techniques/T1021/) — MITRE, current. Accessed 2026-11-23.
- [Microsoft Learn, Event 4624: An account was successfully logged on](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4624) — Microsoft, current. Accessed 2026-11-23.
- [Microsoft Learn, Local Administrator Password Solution](https://learn.microsoft.com/en-us/windows-server/identity/laps/laps-overview) — Microsoft, current. Accessed 2026-11-23.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls for Information Systems and Organizations](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST, 2020. Accessed 2026-11-23.
- [Zeek Documentation](https://docs.zeek.org/en/master/) — Zeek, current. Accessed 2026-11-23.
- [Suricata User Guide](https://docs.suricata.io/en/latest/) — Suricata, current. Accessed 2026-11-23.
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark, current. Accessed 2026-11-23.
