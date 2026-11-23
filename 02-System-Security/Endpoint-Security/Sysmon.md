---
title: Sysmon
aliases:
  - System Monitor
  - Sysmon Event IDs
tags:
  - system-security
  - endpoint-security
  - windows
  - telemetry
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Sysmon

> [!info]+ Key idea
>
> Sysmon (System Monitor) is a Windows service and boot-start driver that logs detailed system activity to the Windows event log: process creation with command lines and hashes, file creation, registry writes, DNS queries, process injection, and more. It collects evidence but does not analyse it — detections are built by querying its events, as described in [[Behavioral-Detection]] and [[Endpoint-Monitoring]].

## What Sysmon is and why it matters

The Windows Security event log records useful things such as logons, but it is sparse on the details attackers care about: it does not, by default, record the full command line of every process or every file written. Sysmon fills that gap. According to Microsoft's documentation, it logs process creation with full command lines for current and parent processes, hashes of process images, driver and DLL loads, raw disk access, optional network connections, and changes to file creation times.

Two design choices make it especially useful for investigations:

- Every event carries a process GUID in addition to the PID. Windows reuses PIDs, so a GUID lets you follow one process across a long timeline without ambiguity.
- An event includes a logon session GUID where relevant, so you can correlate activity with a specific logon.

Sysmon runs as a protected process, which limits user-mode tampering, and the driver is a boot-start driver, so it can capture activity early in boot. Microsoft is explicit about two limits: Sysmon does not analyse the events it generates, and it does not attempt to hide itself from attackers. It is a telemetry source, not a detection product. See [[Endpoint-Telemetry]] for where telemetry sits in the pipeline.

Assumptions: Windows 11 or Windows Server 2019 and later (Microsoft's current documented support), administrator rights for install and configuration changes, and PowerShell 5.1 or 7 for the queries.

> [!note]+ De-duplication
>
> This note explains Sysmon's configuration and events. The Windows event-log channels, auditing policy, and general `wevtutil` / `Get-WinEvent` usage are covered in [[Windows-Event-Logs]]. General log collection and retention are in [[Host-Logging]] and Module 2's [[Logging-and-Auditing]].

## Installation and configuration

```powershell
# Requires: elevated Command Prompt or PowerShell; Sysmon.zip extracted to C:\Lab\Sysmon
# Purpose: install Sysmon with a configuration file and accept the EULA non-interactively
cd C:\Lab\Sysmon
.\sysmon64.exe -accepteula -i C:\Lab\Sysmon\config.xml

# Verify installation and log presence
Get-Service -Name Sysmon64 | Select-Object Name, Status, StartType
Get-WinEvent -ListLog 'Microsoft-Windows-Sysmon/Operational' |
  Select-Object LogName, IsEnabled, RecordCount
```

`sysmon64.exe -i <configfile>` installs the service and driver with the given configuration; `-accepteula` avoids the interactive prompt. `Get-Service` confirms the service is Running. `Get-WinEvent -ListLog` confirms the Operational channel exists and is enabled. On current Windows versions events are stored in `Applications and Services Logs/Microsoft/Windows/Sysmon/Operational`; older systems used the System log. Neither install nor uninstall requires a reboot.

Other documented command-line options:

| Option | Effect |
|---|---|
| `-i [configfile]` | Install service and driver; optionally apply a configuration file |
| `-c [configfile]` | Update configuration of an installed Sysmon; with no file, dump current configuration |
| `-c --` | Restore default configuration |
| `-m` | Install the event manifest (done implicitly on install) |
| `-s` | Print the full configuration schema |
| `-u [force]` | Uninstall service and driver; `force` continues even if components are missing |
| `-? config` | Show configuration help, including the current schema version |

Updating a configuration with `-c` avoids a full uninstall/reinstall. To remove Sysmon completely, run `.\sysmon64.exe -u` from an elevated shell; verify with `Get-Service`. Take a restore point before changing configuration on a production system.

If installation fails with "access denied", you are not elevated. If the service installs but no events appear, check that the configuration has event filters and that the Operational log is enabled. Errors in the configuration file are reported at install or update time; fix the XML and reapply with `-c`.

## Configuration structure

A Sysmon configuration is XML with a root `<Sysmon>` element carrying a `schemaversion` attribute (independent of the binary version), global configuration entries, and an `<EventFiltering>` section containing per-event filters.

```xml
<!-- Illustrative reduced Sysmon configuration — lab use only -->
<Sysmon schemaversion="4.82">
  <HashAlgorithms>SHA256,IMPHASH</HashAlgorithms>
  <EventFiltering>
    <!-- Log driver loads except those signed by Microsoft or Windows -->
    <DriverLoad onmatch="exclude">
      <Signature condition="contains">microsoft</Signature>
      <Signature condition="contains">windows</Signature>
    </DriverLoad>

    <!-- Log all process creation, with one noisy path excluded -->
    <ProcessCreate onmatch="exclude">
      <Image condition="is">C:\Lab\NoisyTool\helper.exe</Image>
    </ProcessCreate>

    <!-- Log DNS queries only for a specific suspicious pattern -->
    <DnsQuery onmatch="include">
      <QueryName condition="contains">lab-malicious.test</QueryName>
    </DnsQuery>
  </EventFiltering>
</Sysmon>
```

`HashAlgorithms` chooses the hashes recorded for images: MD5, SHA1, SHA256, IMPHASH, or `*` for all. IMPHASH (a hash of the imported function list) helps group variants. `onmatch="exclude"` means "log everything except matching events"; `onmatch="include"` means "log only matching events." Within a filter, tags with the same field name act as OR, and tags with different field names act as AND. Conditions include `is`, `is not`, `contains`, `begin with`, `end with`, `excludes`, `image`, and more. You can name a rule with a `name` attribute so that the matched rule appears in the event, which makes tuning much easier. A `RuleGroup` lets you set `groupRelation="and"` or `"or"` across fields. Obtain the current schema and field names with `sysmon64.exe -s` rather than guessing them from older examples.

### SwiftOnSecurity-style configuration concepts

A widely used community configuration popularised by SwiftOnSecurity follows a clear philosophy: collect broad, high-value coverage while filtering known noise, rather than collecting everything. Its characteristic ideas are:

- Include filters for high-signal events such as process creation and file creation, with a long list of specific exclusions for known-good activity.
- Aggressive filtering of noisy but low-value events, especially image loads and process access, to keep volume manageable.
- Careful handling of paths in user-writable locations, which is where malware commonly lands.
- Named rules and documented comments so an analyst can see why an event was kept.
- Frequent updates as Windows changes: a configuration that was clean last year can become noisy after an update.

The principle to take away is the tuning discipline, not a particular file. Never copy a community configuration into production without reading its exclusions and testing it in a lab. An exclusion that the author needed in their environment may be an attacker's hiding place in yours. See [[Heuristic-Detection]] and [[Behavioral-Detection]] for how false-positive management works in general.

## Important event IDs

| ID | Name | What it records | Security use |
|---|---|---|---|
| 1 | ProcessCreate | New process: image, command line, parent, GUID, hash | The core execution record; find unusual parents and encoded commands |
| 2 | FileCreateTime | A process changed a file's creation time | Detects timestomping used to disguise a dropped file |
| 3 | NetworkConnect | TCP/UDP connection with process, IPs, ports, hostnames | Disabled by default; attribute traffic to a process |
| 4 | ServiceStateChanged | Sysmon service started or stopped | Detects an attacker disabling the telemetry source |
| 5 | ProcessTerminate | Process exited | Completes process timelines |
| 6 | DriverLoad | Driver loaded, with signature and hash | Finds unsigned or unusual drivers ([[Rootkit-Detection]]) |
| 7 | ImageLoad | DLL or module loaded into a process | Disabled by default; very high volume — filter carefully |
| 8 | CreateRemoteThread | A process created a thread in another process | Process injection (ATT&CK T1055) |
| 9 | RawAccessRead | Reads via the `\\.\` device path | Disk access that bypasses normal file auditing |
| 10 | ProcessAccess | One process opened another | LSASS access for credential dumping (ATT&CK T1003) |
| 11 | FileCreate | A file was created or overwritten | Malware drops, persistence files, ransom notes |
| 12 | RegistryEvent (object) | Registry key or value created/deleted | Detects new autostart keys |
| 13 | RegistryEvent (value set) | Registry value modified, including numeric values | Detects Run-key and service-config changes ([[Persistence-Detection]]) |
| 14 | RegistryEvent (rename) | Key or value renamed | Evasion and configuration changes |
| 15 | FileCreateStreamHash | Named stream created, with hashes | Browser "mark of the web" and hidden payloads |
| 16 | ServiceConfigurationChange | Sysmon configuration changed | Detects tampering with detection logic |
| 17/18 | PipeEvent | Named pipe created / connected | Interprocess communication used by malware |
| 19/20/21 | WmiEvent | WMI filter, consumer, and binding registered | WMI event-subscription persistence |
| 22 | DnsQuery | DNS query by a process, success or failure | Finds command-and-control domain lookups |
| 23 | FileDelete | File deleted and archived to `ArchiveDirectory` (default `C:\Sysmon`) | Recovers deleted malware; directory can grow large |
| 24 | ClipboardChange | Clipboard contents changed | Rarely enabled: high privacy impact, little detection value |
| 25 | ProcessTampering | Process image change such as hollowing or "herpaderp" | Detects process-hiding techniques |
| 26 | FileDeleteDetected | File deleted, without saving a copy | Lower-volume alternative to ID 23 |
| 27/28/29 | FileBlock / FileExecutableDetected | Sysmon blocked executable creation or shredding, or detected a new executable | Blocking and alerting on new PE files |
| 255 | Error | Sysmon internal error | Monitor for agent health failures |

The events requested in this module's assignment — 1, 3, 11, 13, 22, 23, 24, and 25 — are highlighted above. Note that Event ID 3 is optional and disabled by default, and Event ID 24 captures clipboard content, so enabling it has a significant privacy cost ([[Endpoint-Telemetry]] discusses privacy trade-offs).

## Querying Sysmon events

PowerShell offers two useful filtering approaches: `-FilterHashtable` (simple, fast, field-based) and `-FilterXPath` (precise XML-level filtering).

### Filter by event ID with a hashtable

```powershell
# Requires: elevated PowerShell; Sysmon installed
# Purpose: list the 20 most recent process-creation events
Get-WinEvent -FilterHashtable @{
    LogName = 'Microsoft-Windows-Sysmon/Operational'
    Id      = 1
} -MaxEvents 20 |
  Select-Object TimeCreated, Id, ProviderName, Message |
  Format-List
```

`LogName` selects the Sysmon channel, `Id` selects Event ID 1, and `-MaxEvents` limits the result. `Message` contains the rendered event description. If the log does not exist, you get a clear error; verify with `Get-WinEvent -ListLog *sysmon*`.

### Extract specific fields with XPath

```powershell
# Requires: elevated PowerShell; Sysmon installed
# Purpose: show time, user, image, and command line for recent Event ID 1 records
$xpath = '*[System[EventID=1]]'
$events = Get-WinEvent -LogName 'Microsoft-Windows-Sysmon/Operational' `
                       -FilterXPath $xpath -MaxEvents 50
foreach ($e in $events) {
    $xml = [xml]$e.ToXml()
    $data = @{}
    foreach ($d in $xml.Event.EventData.Data) { $data[$d.Name] = $d.'#text' }
    [pscustomobject]@{
        Time        = $e.TimeCreated
        User        = $data.User
        Image       = $data.Image
        CommandLine = $data.CommandLine
        Parent      = $data.ParentImage
    }
} | Format-Table -Wrap -AutoSize
```

The XPath string filters events at the source: `System[EventID=1]` matches the system section of each event. `[xml]$e.ToXml()` parses the event payload; the inner loop copies each named field into a dictionary, so fields can be accessed by name regardless of their order in the XML. The final object gives a compact table with the fields an analyst actually reads.

Illustrative output:

```text
Time                 User      Image                       CommandLine
----                 ----      -----                       -----------
11/23/2026 10:14:02  LABVM\labuser C:\Windows\System32\powershell.exe powershell -enc JAB4...
11/23/2026 10:15:40  LABVM\labuser C:\Lab\labupdater.exe     C:\Lab\labupdater.exe --check
```

If fields appear empty, your Sysmon schema version may use different field names — inspect one raw event with `$events[0].ToXml()` and adjust. If `Get-WinEvent` returns nothing, confirm events exist with a plain `Get-WinEvent -FilterHashtable @{LogName='Microsoft-Windows-Sysmon/Operational'} -MaxEvents 5`. Querying a large log without a time filter can be slow; add `StartTime` and `EndTime` to the hashtable.

### Verify the configuration actually applied

```powershell
# Requires: elevated shell
& 'C:\Lab\Sysmon\sysmon64.exe' -c
```

With no configuration file, `-c` dumps the active configuration. Compare it with the file you intended to deploy. If Sysmon was installed with default settings, you will see a minimal configuration with SHA1 hashing and no network monitoring — the Microsoft documentation notes that installing with no config means no network monitoring.

## Advanced considerations

- Event volume drives design. Enabling Event ID 7 (image loads) or unfiltered Event ID 10 (process access) on every workstation can overwhelm a SIEM; filter by process name and use them during targeted hunts instead.
- Event ID 23 archives deleted files to `C:\Sysmon` by default. The directory is protected by a system ACL, but it can grow without bound; monitor its size and consider Event ID 26 where archiving is unnecessary.
- Sysmon forwards nothing by itself. You need Windows Event Forwarding, an EDR agent, or a SIEM collector to get the events off-host — see [[Endpoint-Monitoring]].
- Correlate with native logs: Sysmon process creation plus Windows Security logon events ([[Windows-Event-Logs]]) lets you attribute a process to a user session and a logon type.
- Sysmon for Linux exists as a separate Microsoft project; it uses the Linux audit subsystem rather than the Windows driver and has a different event set. Do not assume Windows event IDs transfer directly.
- Attackers may try to stop Sysmon or change its configuration. Alert on Event ID 4 and 16, and monitor the service state; a silent agent looks like a quiet host.

## Summary

Sysmon supplies the fine-grained endpoint telemetry that Windows does not provide by default: process command lines and hashes, file and registry changes, DNS queries, injection indicators, and deletion events. Install it with `sysmon64.exe -i config.xml`, update with `-c`, and shape volume with include/exclude filters in a tuned XML configuration. Query events with `Get-WinEvent` using hashtables or XPath, and always verify the deployed configuration and event flow. Sysmon collects evidence; building detections from it is the job of [[Behavioral-Detection]] and [[Endpoint-Monitoring]].

## References

- [Sysmon - Sysinternals](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) — Microsoft (Mark Russinovich and Thomas Garnier), updated 2026-09-10. Accessed 2026-11-23.
- [Get-WinEvent](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.diagnostics/get-winevent) — Microsoft Learn, current. Accessed 2026-11-23.
- [SwiftOnSecurity Sysmon configuration](https://github.com/SwiftOnSecurity/sysmon-config) — SwiftOnSecurity, current. Accessed 2026-11-23.
- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE, current. Accessed 2026-11-23.
- [Windows Event Forwarding](https://learn.microsoft.com/en-us/windows/security/threat-protection/use-windows-event-forwarding-to-assist-in-intrusion-detection) — Microsoft Learn, current. Accessed 2026-11-23.
- [Sysmon for Linux](https://github.com/microsoft/SysmonForLinux) — Microsoft, current. Accessed 2026-11-23.
