---
title: Windows Defender Architecture
aliases:
  - Microsoft Defender Antivirus Architecture
tags:
  - operating-system-security
  - windows-security
  - endpoint-security
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Windows Defender Architecture

> [!info]+ Key idea
> Microsoft Defender Antivirus combines a kernel-mode file system filter, a user-mode scan engine, signature and heuristic analysis, cloud reputation and AMSI scripting inspection into one layered endpoint protection system.

## 1. Fundamentals

Microsoft Defender Antivirus is the built-in antivirus and endpoint protection component of Windows. It is often called Windows Defender in earlier documentation. Its job is to prevent, detect and remediate malicious software on the host.

The product has several layers. A kernel-mode filter observes file and process activity. A user-mode service performs scanning and analysis. Signature definitions identify known threats. Heuristics and machine learning models identify suspicious patterns. Cloud-delivered protection provides fast reputation checks. Script scanning uses the Antimalware Scan Interface, shortened to AMSI.

These layers work together rather than independently. A file being written to disk can be scanned by the filter, checked against definitions, submitted for a cloud reputation decision and later scanned again when executed. This multiplication makes simple evasion harder.

Defender also includes exploit protection and attack surface reduction rules, which are covered in [[Exploit-Protection]] and [[Attack-Surface-Reduction]]. Those features share the same management and reporting infrastructure.

> [!note+] Key idea
> Defender is not a single scanner. It is a set of sensors and decision engines that feed a common policy and reporting layer. Understanding the parts helps explain which configuration controls which behaviour.

## 2. Technical Internals

The main user-mode process is MsMpEng.exe, the antimalware service executable. It hosts the scan engine, loads signature definitions and coordinates scans. It runs with high privilege and is protected by tamper protection, which prevents malware from disabling it through registry changes.

The kernel component is a file-system minifilter. It registers callbacks for file creation, modification and execution. When a file is opened or written, the filter can ask the user-mode engine to scan it before allowing access. This is how Defender blocks a malicious executable at the moment it is created or launched.

AMSI is a scripting interface used by PowerShell, Windows Script Host, JavaScript and other interpreters. Before a script runs, the interpreter passes its content to AMSI, which asks the registered antimalware product to inspect it. Defender can detect malicious script content even when it is obfuscated because analysis happens on the decoded content presented by the interpreter. [[PowerShell-Logging]] covers complementary logging.

Cloud-delivered protection sends reputation queries to Microsoft servers. A file that is not yet in local definitions can be checked quickly against a global reputation database. This reduces the window between a new threat appearing and local protection updating. It requires network access and privacy considerations.

Signature definitions contain detection patterns for known malware. They are updated frequently. Heuristics examine behaviour and structure to find unknown threats. Machine learning models use features extracted from files to classify them. Each approach has different false-positive characteristics.

Network inspection system components examine network traffic for exploit patterns. Firewall integration allows Defender to block connections based on reputation. These features connect to [[Windows-Firewall-OS]].

```mermaid
flowchart TD
    A["File created or executed"] --> B["Kernel minifilter intercepts"]
    B --> C["MsMpEng scan engine receives request"]
    C --> D["Local signature definitions checked"]
    D --> E["Heuristic and machine learning analysis"]
    E --> F["Cloud reputation query if enabled"]
    F --> G{"Threat decision"}
    G --> H["Block and remediate"]
    G --> I["Allow and record event"]
    J["Script submitted through AMSI"] --> C
```

The diagram shows that file and script paths converge on the same engine. The kernel filter handles files and AMSI handles scripts.

## 3. Security Analysis

Defender's layered design is strong because no single detection method must be perfect. A known threat is caught by signatures. An unknown threat may be caught by heuristics or cloud reputation. A malicious script is caught through AMSI even if it never writes an executable file.

The main risk is configuration drift or interference. Malware and attackers try to disable real-time protection, add exclusions, or stop updates. Tamper protection reduces the success of registry-based attempts. Monitoring configuration changes and exclusions is important.

A second risk is exclusions. An exclusion tells Defender not to scan a path, file type or process. Attackers add exclusions to hide their tools. A broad exclusion such as a whole user profile can create a large blind spot. Exclusions should be narrow and justified.

A third risk is dependence on updates. Signature and engine updates matter. A machine that cannot reach update services falls behind quickly. Monitor update status and last signature age.

A fourth risk is false positives. Heuristics and machine learning can flag legitimate software. Organizations use a quarantine review process to avoid disrupting business while still responding to genuine threats.

> [!warning]+ Exclusions are blind spots
> An exclusion disables detection for the matching path or process. Review exclusions regularly and treat any new exclusion on a server as a potential attack indicator.

## 4. Practical Implementation

These commands inspect Defender state. They are read-only.

```powershell
Get-MpComputerStatus | Select-Object AMServiceEnabled, AntivirusEnabled, RealTimeProtectionEnabled, AntivirusSignatureLastUpdated
```

Get-MpComputerStatus returns Defender status. Select-Object prints service state, antivirus state, real-time protection state and the last signature update. This is the fastest health check. No parameters change state.

```powershell
Get-MpPreference | Select-Object DisableRealtimeMonitoring, ExclusionPath, ExclusionProcess, ExclusionExtension
```

Get-MpPreference reads Defender configuration. Select-Object prints real-time monitoring state and three exclusion lists. Unexpected exclusions deserve investigation. This command is read-only.

```powershell
Get-MpThreatDetection | Select-Object -First 10 ThreatID, Resources, InitialDetectionTime
```

Get-MpThreatDetection lists detected threats. Select-Object limits output and prints identifier, affected resources and detection time. The output depends on what the machine has encountered. This is safe.

```powershell
Get-MpThreat | Select-Object ThreatName, SeverityID, IsActive
```

Get-MpThreat lists threat records. Select-Object prints name, severity and whether the threat is active. This helps distinguish remediated from active detections.

```powershell
Get-Command Get-MpPreference -Syntax
```

Get-Command prints syntax for Get-MpPreference so you can confirm parameters before scripting.

```powershell
Get-Service -Name WinDefend | Select-Object Name, Status, StartType
```

Get-Service checks the Defender service. Select-Object prints name, status and start type. A stopped service on a protected machine is a warning sign.

> [!important]+ No configuration changes
> Do not use Set-MpPreference in this exercise. Changing exclusions or disabling protection weakens the host. Practise only in a disposable virtual machine.

## 5. Advanced Topics

Tamper protection prevents changes to key Defender settings through registry edits and some command-line tools. It protects real-time protection, cloud-delivered protection and definition updates. Administrators must use supported management interfaces such as Group Policy or Intune to change settings.

Defender for Endpoint extends the consumer product with endpoint detection and response telemetry. It adds detailed process, network and file events and behavioural detections. This belongs to the EDR family described in `06-Operating-System-Security/Process-Security/EDR-Telemetry.md` by path text.

ASR rules and exploit protection are configured through the same preference store. Attack Surface Reduction blocks specific behaviours such as Office spawning child processes or scripts executing from email attachments. Exploit protection applies mitigations such as DEP and control-flow guard to individual programs. See [[Attack-Surface-Reduction]] and [[Exploit-Protection]].

Researchers study evasion techniques. Attackers use packed binaries, living-off-the-land scripts, memory-only payloads and signed binaries to avoid detection. Defenders respond with behavioural detection, AMSI, memory scanning and cloud reputation. This cycle is a central theme in endpoint security research.

For detection engineering, Defender events appear in the Microsoft-Windows-Windows Defender operational log and in the Security log for some actions. Correlating a Defender detection with process creation and network connection events produces a complete picture of an incident.

## 6. Detection Path Worked Example

A user opens a document received by email. The application writes a temporary copy to disk. The Defender minifilter sees the file creation and asks the scan engine to inspect it. The engine checks local signatures, applies heuristics and may query cloud reputation. If the document is known malicious, the file is quarantined before the application can use it.

If the file passes the initial scan but contains a malicious macro, the next layer matters. When the macro interpreter starts, AMSI passes the script content to the engine before execution. The engine can detect obfuscated script content that was not visible in the document scan. A block at this stage stops execution even though the file itself looked harmless.

If the macro launches a child process to download a payload, Attack Surface Reduction rules evaluate that behaviour. A rule that blocks Office applications from creating child processes stops the chain. If the payload reaches disk, the minifilter scans it again. If it tries to inject code into another process, behavioural rules may block it. This layering is why defenders describe Defender as a set of sensors rather than a single scanner.

Cloud reputation shortens the window for new threats. A file that is not yet in local signatures can be checked against a global database in a fraction of a second. This requires network access. Organizations that block outbound connectivity to Microsoft services lose this layer and depend on signature updates alone.

Tamper protection guards the configuration. Without it, malware could set an exclusion for its own directory or disable real-time monitoring through registry edits. With it, those changes are rejected. Administrators must use supported management interfaces to make legitimate changes.

## 7. Health Monitoring

Monitor three questions. Is real-time protection enabled. Are signatures current. Are exclusions expected. Get-MpComputerStatus answers the first two and Get-MpPreference answers the third. A service that is stopped or a signature set that is weeks old is a higher risk than a missed detection.

Detections appear in Get-MpThreatDetection and in the Defender operational log. Review active threats first, then look at remediated ones for patterns. A repeated detection of the same family on many hosts suggests a common delivery source.

> [!note]+ Lab verification
> Microsoft provides a safe test file for detection verification. Use it only in a disposable virtual machine and remove it afterwards. Do not use real malware for this exercise.

## Summary

Microsoft Defender Antivirus layers a kernel minifilter, the MsMpEng scan engine, signatures, heuristics, cloud reputation and AMSI. Tamper protection guards the configuration. Exclusions and update status are the main operational risks, and ASR plus exploit protection extend the same platform.

## Cross-Links

- [[Attack-Surface-Reduction]] configures behaviour-blocking rules.
- [[Exploit-Protection]] applies process mitigations.
- [[PowerShell-Logging]] complements AMSI script inspection.
- EDR concepts: `06-Operating-System-Security/Process-Security/EDR-Telemetry.md`.

## References

- [Microsoft Defender Antivirus overview](https://learn.microsoft.com/en-us/microsoft-365/security/defender-endpoint/microsoft-defender-antivirus-overview) — Microsoft. 2026. Accessed 2026-11-25.
- [Antimalware Scan Interface](https://learn.microsoft.com/en-us/windows/win32/amsi/antimalware-scan-interface-portal) — Microsoft. 2026. Accessed 2026-11-25.
- [Tamper protection](https://learn.microsoft.com/en-us/microsoft-365/security/defender-endpoint/tamper-protection) — Microsoft. 2026. Accessed 2026-11-25.
- [Get-MpComputerStatus](https://learn.microsoft.com/en-us/powershell/module/defender/get-mpcomputerstatus) — Microsoft. 2026. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. 2020. Accessed 2026-11-25.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — CIS. 2026. Accessed 2026-11-25.
