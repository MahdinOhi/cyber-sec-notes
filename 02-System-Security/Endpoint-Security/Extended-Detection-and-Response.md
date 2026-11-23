---
title: Extended Detection and Response
aliases:
  - XDR
  - Extended Detection and Response
tags:
  - system-security
  - endpoint-security
  - xdr
  - correlation
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Extended Detection and Response

> [!info]+ Key idea
>
> Extended Detection and Response (XDR) broadens EDR by correlating telemetry from several security domains, typically endpoint, network, identity, and cloud, in one platform. The potential benefit is seeing an attack as one story instead of four unrelated alerts. The term is also heavily used in marketing, so you must check what a product actually ingests.

This note builds directly on [[Endpoint-Detection-and-Response]]. It defines the domains XDR spans, explains how correlation works, states the benefits and the ambiguities, and shows how to validate coverage with commands on a lab host.

---

## From EDR to XDR

EDR solved a real problem: endpoints needed continuous recording and response. But an intrusion does not respect product categories. A single attack may involve:

- a phishing email (email security),
- a stolen user account (identity),
- an executed script on a laptop (endpoint),
- a connection to an unusual address (network),
- access to a cloud storage resource (cloud).

Each system may raise a small alert that looks harmless alone. Combined, they form a clear attack path. XDR's premise is that one platform holding all the data can spot the path.

> [!note]+ XDR versus SIEM and SOAR
>
> A security information and event management (SIEM) system also collects logs from many sources, but it is usually a general-purpose data lake with rules and dashboards. A security orchestration, automation, and response (SOAR) tool focuses on workflow automation. XDR is typically more opinionated: it assumes particular sources, uses a shared schema, and provides built-in correlation and response. The boundaries between these categories are blurred in practice. Those domains are not written in this vault yet; they are mentioned here as `12-Security-Standards-and-Frameworks/` context rather than linked notes.

---

## The four common XDR domains

### Endpoint

This is the foundation inherited from EDR: process, file, registry, network, and logon events from managed devices. [[Endpoint-Telemetry]] and [[Host-Logging]] describe the sources in detail. Without good endpoint data, XDR becomes a collection of shallow signals.

### Network

Network telemetry may include:

- DNS queries and responses, which often reveal command-and-control domains.
- Flow records (who talked to whom, on which port, and how much data moved).
- Proxy and firewall logs showing web requests and blocks.
- Intrusion-detection alerts from network sensors.

Network data is valuable when an endpoint agent is missing or disabled, because the network still sees the traffic. Its weakness is encryption: without inspection, the content of HTTPS connections is hidden, though destination and volume remain visible. Network security concepts live in `03-Network-Security/` in this vault, mentioned here as path text because that domain is not written yet.

### Identity

Identity signals include:

- Successful and failed logons, with source device and time.
- Privilege escalation and role changes.
- New accounts, especially with administrative rights.
- Impossible travel or unusual sign-in locations.
- Use of legacy authentication protocols.

Identity is often the fastest path to detection. If an account signs in from a device it has never used, followed by endpoint activity on that device, the two signals reinforce each other. Module 1's [[Accountability]] and the planned IAM domain `11-Identity-and-Access-Management/` provide the background.

### Cloud

Cloud telemetry covers control-plane and workload activity:

- Sign-ins to cloud applications and administrative actions.
- Creation of access keys, new roles, or permissive policies.
- Storage access, sharing links, and large downloads.
- Container and workload runtime events.

The cloud dimension matters because an attacker who steals a cloud token may never touch a traditional server. Correlating the token issuance on the identity side with unusual storage access on the cloud side can expose the attack.

```mermaid
flowchart LR
    E["Endpoint telemetry: processes, files, logons"] --> C["Correlation engine with shared schema"]
    N["Network telemetry: DNS, flows, proxy"] --> C
    I["Identity telemetry: sign-ins, role changes"] --> C
    CL["Cloud telemetry: admin actions, storage access"] --> C
    C --> P["Attack-path graph and scoring"]
    P --> A["Fewer, richer alerts"]
    A --> R["Coordinated response across domains"]
```

Reading the diagram: the correlation engine is the centre. Each source must be normalised so an alert can say "user U logged in at host H, then host H contacted domain D, then identity I was used in cloud C". Coordinated response means actions may span domains, for example disabling a user account and isolating a device together.

---

## How correlation actually works

Correlation is not magic; it is joining data on common entities.

1. Normalisation: events from different products are mapped to common fields, such as user, device, process, destination, and timestamp. Without this step, a "source IP" in one tool and an "IP address" in another cannot be compared.
2. Entity resolution: the system decides that `LAB-WIN-01`, `192.168.56.12`, and a device identifier all refer to the same machine. Identity resolution links a username to a person or service account.
3. Time alignment: all timestamps must be synchronised. [[Time-Synchronization]] and [[Host-Logging]] explain why. A few minutes of clock skew can break a sequence.
4. Graph building: events are connected into relationships. A process belongs to a device, a logon belongs to a user, a connection belongs to a process.
5. Scoring and rules: the system looks for patterns across the graph, such as a user authenticating on two devices at once, or a device contacting a domain that another device contacted minutes earlier.
6. Alerting: the result is presented as one incident with supporting evidence from multiple sources.

The quality of steps 1-3 determines whether the sophisticated steps work. Most failed XDR deployments fail here, not in the analytics.

---

## Benefits, stated carefully

When the required data is actually present and well normalised, XDR can deliver:

- Better signal quality: a pattern spanning several domains is more specific than a single event, so false positives can fall.
- Faster investigation: context from other domains is already in one place, reducing time spent switching tools.
- Broader visibility: attacks that never place a file on disk can be seen through identity and network signals.
- Coordinated response: a single action can contain an incident across several systems.
- Retrospective analysis: central retention allows hunting across domains after a new technique is learned.

> [!tip]+ A simple test of value
>
> Ask a vendor to demonstrate one detection that requires two different data sources and show the raw events that produced it. If they can only show a single-source alert relabelled as XDR, the "extended" part is thin.

---

## Marketing ambiguity and how to cut through it

XDR is a vendor-defined term, not a standard with a fixed minimum requirement. This causes real confusion.

Common sources of ambiguity:

- A product may call itself XDR while ingesting only endpoint data plus one optional connector.
- "Open XDR" may mean it accepts third-party data, or simply that it has an API.
- Some platforms require additional licences for the very connectors that justify the XDR name.
- Native integrations may be much richer than generic connectors that receive only a subset of fields.
- The word "extended" is sometimes applied to products that are really EDR with extra dashboards.

Questions to ask when evaluating a claim:

1. Which data sources are ingested by default, and which require extra licences?
2. For each source, which specific fields arrive (for example, full process command lines or just process names)?
3. Can the product show a detection that would be impossible with only one source?
4. Can it take action in each domain, or only display alerts?
5. What is the retention period per source, and can it be changed?
6. How are timestamps synchronised and how are entity identities resolved?
7. Is data export possible, and at what cost?

The practical answer is to treat XDR as a set of capabilities to verify, not a badge to trust.

---

## Practical: validating local signals that feed XDR

These read-only commands show the kinds of identity and network data an XDR platform would ingest. Assumed OS: Windows 11 23H2 and Ubuntu 24.04. Values are invented.

### Windows: recent logon events

```powershell
# Query successful and failed interactive logons from the Security log
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id      = 4624, 4625
    StartTime = (Get-Date).AddHours(-4)
} -ErrorAction SilentlyContinue |
    Select-Object -First 10 TimeCreated, Id, ProviderName |
    Format-Table -AutoSize
```

Purpose: Event ID 4624 records a successful logon and 4625 a failed one. `Get-WinEvent` reads the Security log, the filter selects the two IDs over the last four hours, `Select-Object -First 10` limits output, and `Format-Table` presents three useful fields.

Privileges: administrator rights are normally needed to read the Security log. Expected output (illustrative, lab VM):

```text
TimeCreated          Id  ProviderName
-----------          --  ------------
11/23/2026 09:12:44  4624 Microsoft-Windows-Security-Auditing
11/23/2026 09:13:01  4625 Microsoft-Windows-Security-Auditing
```

Possible errors: `No events were found` if logon auditing is not configured; `Access is denied` if not elevated. Security implication: repeated 4625 events followed by a 4624 may indicate password guessing. Verification: correlate the timestamp with endpoint process activity in the EDR console.

### Windows: current network connections

```powershell
# List established TCP connections with owning process IDs
Get-NetTCPConnection -State Established |
    Select-Object LocalAddress, LocalPort, RemoteAddress, RemotePort, OwningProcess |
    Format-Table -AutoSize
```

Purpose: `Get-NetTCPConnection` shows active connections. The selected fields reveal which remote address a process is talking to; `OwningProcess` can be mapped to a process name with `Get-Process -Id <PID>`.

Privileges: normal user for basic output; some fields require elevation. Expected output (lab VM):

```text
LocalAddress  LocalPort RemoteAddress RemotePort OwningProcess
------------  --------- ------------- ---------- -------------
192.168.56.12 51234     192.168.56.5  443        7240
```

Possible errors: an empty list if the VM is isolated; permission warnings for other users' processes. Security implication: an unexpected remote address, especially one not associated with a known service, is worth investigating. Verification: repeat the command after stopping a lab service and confirm the connection disappears.

### Linux: DNS lookups from the journal

```bash
# Show recent resolver activity if systemd-resolved is in use
journalctl -u systemd-resolved --since "1 hour ago" --no-pager | tail -n 15
```

- `journalctl -u systemd-resolved` filters to the DNS resolver service.
- `--since "1 hour ago"` limits the time window.
- `--no-pager` prints directly rather than opening a pager.
- `tail -n 15` keeps the newest lines.

Illustrative output (lab VM):

```text
Nov 23 10:02:11 lab-ubuntu-01 systemd-resolved[612]: Transaction 42123 for <lab-update.lab>
```

Possible errors: no output if a different resolver is used; `No journal files were found` if logging is disabled. Verification: compare observed domains with an approved list for the host.

---

## Limitations and common mistakes

- Buying the label instead of verifying the data. Always test with a known cross-domain scenario.
- Assuming every connector has equal fidelity. Generic syslog ingestion is weaker than a purpose-built integration.
- Ignoring retention costs. Storing all domains for months can be expensive; choose deliberately.
- Forgetting that response actions in one domain can break another. Disabling an account may stop a critical service.
- Treating XDR as a replacement for fundamentals. Patching, hardening, and good application control still reduce the number of incidents.
- Neglecting privacy and legal review when collecting identity and cloud data.

---

## Advanced considerations

- Data-fidelity tiers: high-value fields (command lines, process lineage, token details) usually require native agents or APIs. Budget for them explicitly.
- Cloud-native XDR: some platforms are strongest in one domain; a cloud-focused product may have shallow endpoint coverage. Map strengths to your actual risks.
- Identity as the new perimeter: because tokens can be used from anywhere, many organisations prioritise identity signals over network location. Zero-trust principles, if a dedicated note is written in later modules, will expand on this; otherwise see `12-Security-Standards-and-Frameworks/` as path text.
- Automation governance: define which cross-domain actions require human approval. A bad automated action at XDR scale can affect many systems at once.
- Measuring value: track mean time to detect and mean time to respond before and after deployment, using the same incident types. Anecdotes are not evidence.

---

## Where to go next

Revisit [[Endpoint-Detection-and-Response]] for the endpoint workflow, then read [[Host-Logging]] and [[Endpoint-Telemetry]] for the data foundation. Module 8 labs give hands-on practice with endpoint evidence. For the governance context, standards material is planned in `12-Security-Standards-and-Frameworks/`.

---

## References

- [NIST SP 800-207: Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final) — National Institute of Standards and Technology, 2020. Accessed 2026-11-23.
- [NIST SP 800-61 Revision 2: Computer Security Incident Handling Guide](https://csrc.nist.gov/pubs/sp/800/61/r2/final) — National Institute of Standards and Technology, 2012. Accessed 2026-11-23.
- [MITRE ATT&CK](https://attack.mitre.org/) — The MITRE Corporation, ongoing. Accessed 2026-11-23.
- [CIS Controls Version 8](https://www.cisecurity.org/controls/v8) — Center for Internet Security, 2021. Accessed 2026-11-23.
- [Microsoft Learn: Get-WinEvent](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.diagnostics/get-winevent) — Microsoft, current. Accessed 2026-11-23.
- [Microsoft Learn: Get-NetTCPConnection](https://learn.microsoft.com/en-us/powershell/module/nettcpip/get-nettcpconnection) — Microsoft, current. Accessed 2026-11-23.
- [journalctl manual page](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html) — systemd project, current. Accessed 2026-11-23.
