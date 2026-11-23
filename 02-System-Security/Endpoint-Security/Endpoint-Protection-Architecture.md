---
title: Endpoint Protection Architecture
aliases:
  - EPP Architecture
  - Endpoint Agent Architecture
tags:
  - system-security
  - endpoint-security
  - architecture
  - telemetry
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Endpoint Protection Architecture

> [!info]+ Key idea
>
> An endpoint protection product is a distributed system: a privileged agent on each device collects events and enforces policy, while a management console and cloud backend store data, run analytics, and push decisions back down. Understanding the data path explains both what the product can see and where it can fail.

This note opens the "how it is built" layer of the module. It describes the pieces, the telemetry pipeline, the policy engine, isolation, and the trust boundaries around the agent itself. [[Endpoint-Detection-and-Response]] then concentrates on the detection and investigation workflow.

---

## The distributed-system view

It helps to stop thinking of endpoint security as an app with an icon and start thinking of it as three connected planes.

- The endpoint plane is the agent (also called a sensor or client) running on each device. It observes local activity and enforces policy.
- The management plane is the console where administrators define policy, review devices, and investigate alerts.
- The analytics plane is the backend (cloud service or on-premises server) that stores telemetry, correlates events, and produces detections.

Splitting these matters because each plane has different failure modes. A lost network connection does not stop the agent enforcing cached policy, but it does stop new intelligence reaching it and delays alerts at the console. A compromised console account can push malicious policy to every device. The security of the whole product depends on all three planes, not just the agent.

---

## Components of the endpoint agent

A modern agent is a collection of cooperating components, often running as several processes or services with different privilege levels.

### Sensor and event collectors

The sensor is the part that watches the device. It subscribes to operating-system event sources rather than polling everything, because polling would be slow and miss short-lived events.

On Windows, common sources include:

- Event Tracing for Windows (ETW, a high-speed event logging framework built into the OS), which exposes process, network, and file activity.
- Kernel callbacks, which notify a driver when a process is created or a file is opened.
- A minifilter driver (a filesystem filter driver that sees file operations) for file-system events.
- Windows Security log and PowerShell logging for authentication and script activity.

On Linux, common sources include:

- auditd rules and the kernel audit subsystem for file and process events.
- eBPF (extended Berkeley Packet Filter, a framework for running small verified programs in the kernel) for low-overhead observation of syscalls and network activity.
- `/proc` and `/sys` for process and device state.
- journald and application logs for service events.

The choice of source determines coverage. An agent that only scans files cannot see a credential theft that happens in memory. One that consumes process and network events can see behaviour but must handle enormous event volume.

### Local detection engine

Some analysis runs on the device. This includes signature matching, local heuristics, and behavioural rules that need immediate decisions, such as "block this unsigned binary from executing". Local detection is essential when the device is offline: waiting for a cloud answer would allow the action to complete.

### Policy enforcement points

Enforcement is the agent's ability to stop an action, not merely report it. Typical enforcement points include:

- Execution control: decide whether a program may start ([[Application-Control]]).
- File-system control: block writes to protected paths or quarantine a file.
- Network control: drop a connection or isolate the host ([[Host-Based-Firewalls]]).
- Device control: allow or deny a USB device ([[USB-Security]]).

### Local cache and queue

Events are buffered locally when the backend is unreachable, then forwarded when connectivity returns. The cache has limits; when it fills, the agent must choose between dropping old events and blocking the device. Most products drop old events and raise a health warning, which is why offline time creates investigation blind spots.

### Self-protection

Because the agent is powerful, attackers try to disable it. Self-protection (often called tamper protection) includes:

- Running critical components as a protected service that a standard user cannot stop.
- Requiring authorisation or a cloud check before policy changes are accepted.
- Monitoring its own services and drivers for unexpected changes.
- Signing binaries and verifying updates.

> [!important]+ The agent is a high-value target
>
> An attacker with administrator rights may attempt to stop the sensor, delete its logs, or add an exclusion. Central monitoring that alerts when a device stops reporting is therefore part of the architecture, not an optional extra.

---

## The console and cloud backend

The console is the human interface. Its jobs are:

- Inventory: which devices exist, their OS versions, health, and last check-in.
- Policy management: define rules once and distribute them to groups of devices.
- Alert triage: present detections with supporting evidence and context.
- Investigation: search historical telemetry, build a timeline, and take action.
- Reporting: compliance and coverage views for governance.

The cloud backend behind the console provides capabilities a single device cannot:

- Threat intelligence: fresh indicators (hashes, domains, behaviours) from many customers.
- Correlation: joining events from many devices to see an attack moving laterally.
- Machine-learning models: statistical detectors trained centrally and updated regularly.
- Scalable storage: retaining telemetry far beyond local disk capacity.
- Global reach: receiving events from travellers and remote workers.

This is also why [[Extended-Detection-and-Response]] exists: once a backend can ingest many data types, it can correlate endpoint events with identity, network, and cloud signals.

> [!note]+ Cloud is not magic
>
> A cloud backend does not make a badly configured agent effective. If the agent does not collect process command lines, no amount of analytics can reconstruct a command that was never recorded.

---

## The telemetry pipeline

Telemetry is the data that makes detection and investigation possible. The pipeline has distinct stages, each with its own failure mode.

```mermaid
flowchart LR
    subgraph EP["Endpoint plane"]
        OS["OS event sources: ETW, auditd, eBPF, logs"]
        SEN["Sensor and local detection engine"]
        CACHE["Local buffer and queue"]
        ENF["Enforcement: block, quarantine, isolate"]
        OS --> SEN
        SEN --> CACHE
        SEN --> ENF
    end
    subgraph NET["Transport"]
        TLS["Encrypted channel to backend"]
    end
    subgraph BE["Management and analytics plane"]
        ING["Ingestion and normalization"]
        STORE["Telemetry store and index"]
        POL["Policy engine and rule engine"]
        ANAL["Correlation and analytics"]
        CON["Admin console"]
    end
    CACHE --> TLS --> ING
    ING --> STORE
    ING --> ANAL
    STORE --> ANAL
    STORE --> CON
    CON --> POL
    ANAL --> POL
    POL -->|"Policy and actions flow down"| TLS
    TLS -->|"Decisions and updates"| SEN
```

Reading the diagram: events originate in the operating system, are filtered and buffered by the sensor, and cross an encrypted channel to the backend. The backend normalises them into a common schema, stores them, and feeds analytics. Analysts work through the console, and both the console and analytics feed the policy engine, which sends decisions back down. Enforcement is shown on the endpoint because only the agent can actually block a local action.

### Stage details

1. Collection. The agent subscribes to selected event providers. Selection is a trade-off: more events give better investigations but cost CPU, disk, and bandwidth. [[Host-Logging]] discusses specific event sources.

2. Normalisation. Raw Windows and Linux events have different schemas. The backend converts them into common fields such as process name, parent process, user, path, and destination address. Without normalisation, cross-platform correlation is impractical.

3. Transport. Events are sent over an authenticated, encrypted channel, usually TLS (Transport Layer Security). Certificates authenticate the backend to the agent; mutual authentication can also authenticate the agent to the backend.

4. Ingestion and storage. Events are written to an indexed store. Retention policies decide how long data is kept; short retention saves cost but destroys the ability to investigate old incidents.

5. Analytics. Rules and models evaluate the data, producing alerts with severity and context. This is where signatures, heuristics, and behavioural analysis live.

6. Action. An alert may trigger an automated response (isolate host, kill process) or be queued for a human analyst. The decision is returned to the agent as a policy or action message.

> [!warning]+ Time synchronisation is part of the architecture
>
> If endpoint clocks drift, the order of events in an investigation becomes unreliable. Ensure devices use a trusted time source; see [[Time-Synchronization]] and the time-sync check in the Bash script in [[Introduction-to-Endpoint-Security]]. The later note [[Host-Logging]] covers this in detail.

---

## Policy engine

The policy engine turns administrator intent into decisions the agent can enforce. A useful way to think about it is as a set of questions answered for every action:

- Is this action allowed by configuration? (For example, is this application approved?)
- Is there a threat signal that overrides the default? (A file recently flagged as malicious.)
- Is the device in a special state? (Isolated, offline, in maintenance mode.)
- Who is requesting the action? (A user, a service, or an administrator.)
- Should the decision be logged and reported?

Policy usually has precedence rules: a specific deny overrides a general allow, and a security directive from the console overrides a local setting. Conflicts are a common source of confusion, so mature products provide a tool to show the effective policy on a device. Verification matters: a policy that was "deployed" but not applied is a gap.

Policies are typically grouped by device or user. Examples: a policy for servers that forbids interactive logons, a policy for laptops that requires encryption, and a policy for a lab that permits testing tools. [[Application-Control]] and [[Host-Based-Firewalls]] show concrete policy forms.

---

## Isolation

Isolation is the ability to cut a compromised device off while keeping it available for investigation. It is one of the most valuable response actions and one of the easiest to misuse.

Two common forms:

- Network isolation: block most network traffic to and from the device while allowing the security product's own management channel. The machine stays powered on and its memory and disk remain intact for analysis.
- Full isolation: cut all network communication, including the management channel, which means the device must be recovered physically or through a separate path.

Symptoms of a compromised device that justify isolation include active ransomware encryption, a remote-control session, credential theft in progress, or a confirmed implant. Isolating on a hunch is costly: it can stop a user's work and may tip off an attacker who then destroys evidence.

A safe isolation procedure follows a clear sequence:

1. Confirm the alert with additional evidence.
2. Notify the user or service owner if the process allows.
3. Apply isolation, recording who authorised it and when.
4. Preserve volatile data where possible (memory and network connections).
5. Investigate using telemetry and local evidence.
6. Eradicate, rebuild, or restore from a known-good image.
7. Remove isolation only after verification, and monitor closely afterwards.

> [!warning]+ Isolation can break essential services
>
> Isolating a domain controller, a hospital system, or an industrial controller can cause real-world harm. In a lab, practise on a disposable VM. In production, follow an approved incident-response procedure and consider business impact before acting.

---

## Trust boundaries and security of the architecture

The architecture has several trust boundaries worth naming.

- Between the OS kernel and the agent's user-space process: a kernel driver with a bug can crash the whole system, so driver quality and signing matter.
- Between the agent and the backend: the channel must resist interception and impersonation; certificate validation is essential.
- Between the console and the backend: console accounts are powerful; phishing an administrator can be worse than compromising an endpoint. Use separate administrative accounts and multi-factor authentication.
- Between the endpoint and the user: a local administrator can often interfere with the agent, so central health monitoring compensates.
- Between tenants in a cloud service: customer data must be logically separated.

A principle from Module 1 applies directly: complete mediation. Every security-relevant action should pass through a control point that cannot be bypassed. If an attacker can write directly to disk through a path the filesystem filter does not see, the mediation is incomplete.

---

## Failure modes and trade-offs

| Failure | Effect | Mitigation |
|---|---|---|
| Sensor crash or disabled service | No new telemetry; blind endpoint | Health alerts when check-in stops; tamper protection |
| Network outage | Events buffered locally; alerts delayed | Sized local queue; alert on long offline periods |
| Buffer overflow | Old events lost | Tune event volume; increase retention where possible |
| High event volume | CPU and disk cost; user complaints | Filter noisy events; test performance before rollout |
| False positive automation | Legitimate work blocked | Start in audit mode; require human approval for disruptive actions |
| Backend compromise | Bad policy pushed widely | Signed policy, staged rollout, audit logging of admin actions |
| Clock drift | Unreliable timelines | Central time synchronisation |

The recurring trade-off is visibility versus cost. Collecting everything and analysing it centrally gives the best investigations but is expensive. Collecting only a handful of events is cheap but leaves blind spots. Good architecture chooses events based on the threats in [[Endpoint-Threat-Landscape]] and revisits the choice as attacks change.

---

## Practical: verifying agent health

A security control that is not running is not a control. These checks are read-only and intended for a lab VM you own.

### Windows: check the Defender service and status

```powershell
# Check the Microsoft Defender Antivirus service state
Get-Service -Name WinDefend |
    Select-Object Name, Status, StartType |
    Format-Table -AutoSize

# Check protection features and signature age
Get-MpComputerStatus |
    Select-Object RealTimeProtectionEnabled, OnAccessProtectionEnabled,
                  AntivirusSignatureLastUpdated, AMRunningMode
```

Purpose: confirm the anti-malware service is running and that real-time protection is on. `Get-Service` reads service state; `Get-MpComputerStatus` reads the Defender health properties documented by Microsoft. `Select-Object` narrows the output to the fields that matter. `Format-Table -AutoSize` sizes columns to content.

Illustrative output (lab VM):

```text
Name      Status  StartType
----      ------  ---------
WinDefend Running Automatic

RealTimeProtectionEnabled OnAccessProtectionEnabled AntivirusSignatureLastUpdated
------------------------- ------------------------- ------------------------------
True                      True                      11/22/2026 06:10:00
```

Possible errors: `Get-Service : Cannot find any service with service name 'WinDefend'` on a machine where Defender was removed or replaced by a third-party product; `Access is denied` if the shell is not elevated for the status cmdlet. Security implication: `AMRunningMode` values such as `Passive` mean another product is the primary antivirus, which changes what you can expect from alerts. Verification: re-run after a reboot to confirm `StartType` remains `Automatic`.

### Linux: check the audit daemon and a security agent service

```bash
# Confirm auditd is active and enabled at boot
systemctl is-active auditd
systemctl is-enabled auditd

# If an EDR agent package is installed, show its service status
# Replace 'example-edr' with your lab product's real service name
systemctl status example-edr --no-pager | head -n 12
```

- `systemctl is-active` prints `active`, `inactive`, or `unknown` for the current state.
- `systemctl is-enabled` shows whether the service starts at boot.
- `systemctl status` prints a human-readable status; `--no-pager` prevents the output from opening a scrollable pager.
- `head -n 12` keeps the output short.

Illustrative output (lab VM):

```text
active
enabled
● example-edr.service - Example EDR Sensor (lab only)
     Loaded: loaded (/etc/systemd/system/example-edr.service; enabled)
     Active: active (running) since Mon 2026-11-23 08:15:02 UTC; 2h ago
```

Possible errors: `Unit auditd.service could not be found` means the audit package is not installed; `inactive` means logging is not happening. Security implication: an agent that is active but not enabled will disappear after reboot. Verification: check that the service is both active and enabled, then confirm events reach the console.

---

## Advanced considerations

- Kernel versus user-space observation: kernel-level collection sees more and is harder to tamper with, but a faulty driver can destabilise the host. eBPF reduces this risk by running verified programs in a restricted environment.
- Event filtering at source: dropping noise on the device saves bandwidth but can remove the one event that mattered. Archive a broader set locally if storage allows.
- Rollout discipline: deploy to a pilot group, watch performance and false positives, then expand in stages. A bad signature pushed to every device at once can stop a business.
- Privacy and governance: endpoint telemetry can reveal personal activity. Define what is collected, who can view it, and for how long, and align with local law and organisational policy.
- Multi-agent conflict: running two products that both hook the same OS interfaces can cause performance problems and missed events. Choose a primary sensor deliberately.

---

## Where to go next

Continue with [[Endpoint-Detection-and-Response]] for the investigation workflow, [[Host-Logging]] for the specific event sources, and [[Extended-Detection-and-Response]] for correlation beyond the endpoint. [[Windows-Defender-Architecture]] and [[Linux-Endpoint-Security]] in the second half of this module give platform-specific depth.

---

## References

- [Microsoft Learn: Overview of Microsoft Defender for Endpoint](https://learn.microsoft.com/en-us/defender-endpoint/) — Microsoft, current. Accessed 2026-11-23.
- [Microsoft Learn: Get-MpComputerStatus (Defender)](https://learn.microsoft.com/en-us/powershell/module/defender/get-mpcomputerstatus) — Microsoft, updated 2025. Accessed 2026-11-23.
- [Microsoft Learn: Windows Firewall documentation](https://learn.microsoft.com/en-us/windows/security/operating-system-security/network-security/windows-firewall/) — Microsoft, current. Accessed 2026-11-23.
- [NIST SP 800-61 Revision 2: Computer Security Incident Handling Guide](https://csrc.nist.gov/pubs/sp/800/61/r2/final) — National Institute of Standards and Technology, 2012. Accessed 2026-11-23.
- [NIST SP 800-207: Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final) — National Institute of Standards and Technology, 2020. Accessed 2026-11-23.
- [Sysmon documentation (Windows Sysinternals)](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) — Microsoft, current. Accessed 2026-11-23.
- [auditd(8) manual page](https://man7.org/linux/man-pages/man8/auditd.8.html) — Linux man-pages project, current. Accessed 2026-11-23.
