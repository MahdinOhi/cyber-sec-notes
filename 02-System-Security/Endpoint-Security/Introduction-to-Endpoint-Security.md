---
title: Introduction to Endpoint Security
aliases:
  - Endpoint Security Basics
  - What Is an Endpoint
tags:
  - system-security
  - endpoint-security
  - introduction
  - detection
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Introduction to Endpoint Security

> [!info]+ Key idea
>
> An endpoint is any device where a user or workload actually does work, such as a laptop, desktop, server, or virtual machine. Endpoint security is the set of controls that protects these devices at the point where attacks most often land, by preventing known bad things, detecting suspicious behaviour, and responding when prevention fails.

This note is the entrance to Module 6. It defines what an endpoint is, explains why endpoints are the main target in modern intrusions, walks through the full stack of endpoint controls, and explains precisely how endpoint products decide that something is malicious. It ends with two small inventory scripts, one in PowerShell and one in Bash, because you cannot protect devices you cannot see.

> [!note]+ Where this fits
>
> This module assumes the vocabulary of [[Threat-Vulnerability-Risk-and-Exploit]], [[Attack-Surface]], [[Defense-in-Depth]], and [[Security-Controls]] from Module 1, and the hardening and patching ideas of [[Introduction-to-System-Hardening]] and [[Patch-Lifecycle]]. If those words are new to you, skim them first.

---

## What an endpoint actually is

The word endpoint (a device that sits at the "end" of a network connection, rather than in the middle of it) is broader than most people expect. In everyday security writing it means any computing device that connects to a network and is used by a person or runs a workload.

Typical endpoints include:

- User devices: laptops, desktop PCs, tablets, and smartphones.
- Workload devices: physical servers, virtual machines, and cloud instances.
- Special-purpose devices: point-of-sale terminals, printers, medical devices, industrial controllers, and thin clients.
- Unmanaged or bring-your-own devices: personally owned phones and laptops that connect to corporate resources.

Security teams sometimes contrast endpoints with network infrastructure. A router, switch, or firewall is usually treated as network equipment because its job is to move traffic. An endpoint is where traffic starts or ends, where files are stored, where applications run, and where a human signs in. That distinction matters because a compromised endpoint is not just a hopping point: it is a place with data, identity, and privileges.

> [!info]+ A useful mental model
>
> Think of a corporate network as a building. Network firewalls are the walls and guarded doors. Endpoints are the desks, filing cabinets, and computers inside. A burglar who gets past the door still has to open a specific drawer to steal something. Endpoint security protects those drawers, and it also notices when someone starts opening drawers at 3 a.m.

---

## Why endpoints are the primary target

Attackers usually want one of a few outcomes: steal data, take over an identity, disrupt operations, or gain a foothold for later. Endpoints are the most practical place to achieve all four. The reasons are structural, not accidental.

- Data lives there. Documents, browser sessions, cached credentials, source code, and local databases sit on endpoints even when the "real" data is in a central system. A laptop with an unlocked session can be more valuable than a server.
- Identity lives there. The browser cookies, OAuth (open authorisation standard) tokens, saved passwords, and domain tickets on a device let an attacker act as the user without cracking a password.
- Endpoints are numerous and diverse. A large organisation may have tens of thousands of endpoints with many operating-system versions and installed applications. Patching and configuring all of them uniformly is hard, so gaps appear.
- Endpoints are exposed to untrusted input. Email attachments, web downloads, USB drives, and collaborating applications all deliver attacker-controlled content straight to an endpoint. The network perimeter cannot inspect encrypted or local activity reliably.
- Users are the predictable element. Phishing (deceptive messages that trick a person into revealing credentials or running something) targets the human at the endpoint. Technical controls at the network layer cannot fully remove human error.
- compromise is a stepping stone. A single endpoint often holds credentials to other systems, making lateral movement (moving from one compromised machine to others) possible.

Because of this, modern defence assumes the perimeter will be crossed eventually. The strategy becomes: reduce what an attacker can do on the device, record what happens there, and react quickly. That is exactly what the endpoint security stack is for.

> [!warning]+ Authorized scope only
>
> Every command in this module is written for a machine you own or are explicitly authorized to administer: a personal VM, an isolated lab network, or a corporate asset under your role. Never run scanning, exploitation, or intrusive testing against systems you do not own or have written permission to test. For labs, use a host-only network, take a snapshot first, and never use a production machine.

---

## The endpoint security stack

Endpoint security is not one product. It is a set of overlapping layers, each covering a different weakness in the ones below it. The table below is the map for the rest of this module.

| Layer | Main job | Where it is covered |
|---|---|---|
| Secure boot and firmware checks | Make sure the device starts with trusted code | [[Endpoint-Protection-Architecture]]; Module 2 [[Secure-Boot-Fundamentals]] |
| OS hardening and patching | Reduce attack surface and fix known flaws | Module 2 and Module 4 (by name in this module) |
| Antivirus / anti-malware | Block known malicious files and suspicious files | [[Antivirus]], [[Anti-Malware]] |
| EDR | Detect and investigate suspicious behaviour, respond | [[Endpoint-Detection-and-Response]] |
| XDR | Correlate endpoint with network, identity, and cloud | [[Extended-Detection-and-Response]] |
| Host intrusion detection | Watch files and logs for signs of change or attack | [[Host-Based-Intrusion-Detection]] |
| Host firewall | Control traffic entering and leaving this one device | [[Host-Based-Firewalls]] |
| Application control | Allow only approved programs to run | [[Application-Control]] |
| Device and USB control | Restrict peripherals and removable storage | [[Device-Control]], [[USB-Security]] |
| Disk encryption | Protect data if the device is lost or stolen | [[Endpoint-Disk-Encryption]] (links to Module 2 [[Disk-Encryption]]) |
| Data loss prevention | Stop sensitive data leaving the device | [[Endpoint-Data-Protection]] |
| Logging and telemetry | Record events so detection and investigation work | [[Host-Logging]], [[Endpoint-Telemetry]] |

The layers divide into three functions:

- Prevention stops an action before it happens: a signature blocks a known virus file, a firewall drops a connection, application control refuses to launch an unapproved binary.
- Detection records and flags an action that looks wrong: a process spawning from a document, a mass file rename, a logon at an unusual hour.
- Response contains and recovers: isolate the device, kill the process, delete or quarantine the file, restore from a known-good image.

A mature endpoint programme needs all three. Prevention alone will eventually miss something. Detection without response produces alerts nobody acts on. The later notes in this module repeatedly return to this prevention-detection-response balance.

```mermaid
flowchart TD
    U["User or workload on the device"] --> INPUT["Untrusted input: email, web, USB, network"]
    INPUT --> PREV["Prevention layer: antivirus, firewall, application control, device control"]
    PREV -->|"Blocked"| SAFE["Threat stopped; event logged"]
    PREV -->|"Missed"| RUN["Code or action executes"]
    RUN --> DET["Detection layer: EDR, HIDS, telemetry, behavioural analytics"]
    DET -->|"Suspicious"| RESP["Response: isolate, kill, quarantine, investigate"]
    DET -->|"Looks normal"| CONT["Activity continues; data still collected"]
    RESP --> REC["Recovery and lessons learned"]
    CONT --> DET
```

The diagram shows why telemetry is drawn as a loop: even when nothing is flagged, collection continues, so an analyst can look back in time after a later discovery.

---

## How endpoint software decides something is malicious

This is the single most important idea in the module. Four terms are used constantly and often mixed together. They are not the same thing, and a good security learner must be able to separate them.

### Signatures

A signature is a known, specific pattern associated with a threat. The pattern might be a cryptographic hash (a fixed-length fingerprint) of a malicious file, a distinctive byte sequence inside it, a domain name, or a rule written in a pattern-matching language such as YARA (a tool for describing malware families by textual or binary patterns).

How it works: the product stores a database of signatures and compares each scanned object against that database. If a file's SHA-256 hash equals a known malicious hash, that is a match. If a file contains the byte string that defines a known family, that is a match.

Strengths: fast, deterministic, and easy to explain. A match to a unique hash has an extremely low false-positive rate, and the verdict is reproducible.

Limitations: a signature can only catch what someone has already seen and described. New malware, rewritten variants, and files that change their own bytes (polymorphic or metamorphic malware) can evade a pure signature approach until a new signature is produced. This is why signature databases need constant updates, and why signature scanning alone is not enough.

### Heuristics

A heuristic is a rule of thumb: a characteristic or combination of characteristics that suggests malice without being an exact match. For example, a scanner might flag a program because it is packed (compressed or obfuscated to hide its code), imports functions commonly used for injecting code into another process, and was compiled yesterday.

How it works: instead of comparing against an exact fingerprint, the product evaluates features and applies rules or weights. If enough suspicious features are present, it raises an alert.

Strengths: can spot previously unseen variants and whole families, because it reasons about what the file looks like rather than exactly what it is.

Limitations: more false positives than signatures. Legitimate software can be packed, can inject into processes, and can be new. Heuristics usually operate on the file before or as it executes, so they still miss threats whose intent is only visible at run time.

### Behavioural analysis

Behavioural analysis watches what a program or user does while the system is running, then compares those actions to rules, models, or a learned baseline of normal activity.

How it works: the product observes events such as a document spawning a command shell, a process writing a scheduled task, a sudden burst of file renames (a common ransomware sign), or a process connecting to a rarely contacted address. It chains these events into a story. A single event may be harmless; the sequence is suspicious.

Strengths: can detect unknown malware and "fileless" techniques that leave little or no file to scan, because it judges actions rather than bytes. It is the core idea behind [[Endpoint-Detection-and-Response]].

Limitations: it needs rich event data, time to observe, and careful tuning. Attackers can slow down ("low and slow") to blend into normal activity, and legitimate administrative tools can look exactly like malicious ones. Behavioural detection therefore produces more false positives and needs human investigation.

### Telemetry

Telemetry is the stream of structured event data collected from endpoints: process creation, file and registry changes, network connections, logon events, module loads, and more. It is not a detection method by itself. It is the raw material that signatures, heuristics, and behavioural analytics consume, and the evidence an analyst examines during an investigation.

How it works: an agent or built-in logging facility records events locally, then forwards them (often to a central console or cloud service) where rules and analytics run. Collection, retention, and time synchronisation matter as much as the analytics, because an event that was never recorded or was recorded with the wrong timestamp cannot be used.

Strengths: enables retrospective discovery. If a new indicator appears today, you can search last month's telemetry to find machines that were affected before you knew what to look for.

Limitations: telemetry has volume and privacy costs, can be tampered with by a privileged attacker, and is only as useful as the events chosen for collection.

> [!important]+ The distinction in one paragraph
>
> Signatures match known patterns. Heuristics judge suspicious-looking characteristics. Behavioural analysis judges suspicious actions over time. Telemetry is the data all of these need. If you can state that paragraph from memory, you understand the rest of this module far more easily.

---

## Practical: a first endpoint inventory

Before you can manage endpoints you need a reliable list of them. The two skeletons below are intentionally small and use dummy values only. They are teaching tools, not full products. Run them in your lab; neither should be treated as a production inventory system.

### PowerShell skeleton: Windows endpoint inventory

Purpose: gather a one-page view of a Windows device. Assumed OS: Windows 11 23H2 or Windows Server 2022 with PowerShell 7. Some cmdlets require local administrator rights; the script still runs without them but may return incomplete results.

```powershell
# Endpoint inventory skeleton - dummy lab data only
# Run in an elevated PowerShell on a Windows 11 23H2 lab VM

# 1. Define a small output object we can export later.
$inventory = [ordered]@{}

# 2. Hostname of the machine, from the computer system WMI class.
$inventory.Hostname = (Get-CimInstance Win32_ComputerSystem).Name

# 3. Operating system caption and build, from the OS WMI class.
$os = Get-CimInstance Win32_OperatingSystem
$inventory.OS = $os.Caption
$inventory.Build = $os.BuildNumber

# 4. Local IPv4 addresses that are not loopback (127.x.x.x).
$inventory.IPs = (Get-NetIPAddress -AddressFamily IPv4 |
    Where-Object { $_.IPAddress -ne '127.0.0.1' } |
    Select-Object -ExpandProperty IPAddress) -join ', '

# 5. Whether Microsoft Defender reports real-time protection enabled.
#    Get-MpComputerStatus needs the Defender module and admin rights.
$defender = Get-MpComputerStatus -ErrorAction SilentlyContinue
$inventory.RealTimeProtection = if ($defender) {
    $defender.RealTimeProtectionEnabled
} else {
    'Unknown - Defender status unavailable'
}

# 6. BitLocker volume protection state (if the cmdlet is available).
$bitlocker = Get-BitLockerVolume -ErrorAction SilentlyContinue
$inventory.Encryption = if ($bitlocker) {
    ($bitlocker | ForEach-Object {
        "$($_.MountPoint)=$($_.ProtectionStatus)"
    }) -join '; '
} else {
    'BitLocker cmdlet unavailable'
}

# 7. Count of enabled local accounts, using the local users module.
$inventory.LocalUsers = (Get-LocalUser |
    Where-Object { $_.Enabled -eq $true } |
    Measure-Object).Count

# 8. Print the result as a readable table.
[pscustomobject]$inventory | Format-List
```

Line-by-line explanation:

- Line 2 is a comment; PowerShell treats `#` as a comment marker, so nothing after it executes.
- Line 5 creates an ordered dictionary. `[ordered]` keeps the fields in the order you write them, which makes the output predictable.
- Line 8 uses `Get-CimInstance` (a cmdlet that reads management information through Windows Management Instrumentation) to fetch the computer system object, then takes its `Name` property, the hostname.
- Line 11 stores the operating system object so both caption and build can be read without querying twice.
- Lines 12-13 read `Caption` (for example "Microsoft Windows 11 Pro") and `BuildNumber` (for example "22631").
- Lines 16-19 get all IPv4 addresses, filter out the loopback address, keep only the `IPAddress` property, and join the results with a comma. The backtick at the end of line 16 continues the command on the next line.
- Line 22 calls `Get-MpComputerStatus` and suppresses errors; without elevation this can fail, so the next lines handle a missing result.
- Lines 23-27 write the real-time protection value when available, or a clear "Unknown" string otherwise. An inventory should never silently report `$null` as if it were a healthy answer.
- Line 30 tries `Get-BitLockerVolume`; on editions without BitLocker the cmdlet is missing, so errors are suppressed.
- Lines 31-37 format each volume as `MountPoint=ProtectionStatus`, for example `C:=On`, joined with semicolons.
- Line 40 counts enabled local accounts. `Measure-Object` with no arguments returns a count of objects.
- Line 43 converts the ordered dictionary to a custom object and displays it as a list.

Example output (illustrative, on a lab VM):

```text
Hostname           : LAB-WIN-01
OS                 : Microsoft Windows 11 Pro
Build              : 22631
IPs                : 192.168.56.12
RealTimeProtection : True
Encryption         : C:=On
LocalUsers         : 3
```

Possible errors and what they mean:

- `Get-MpComputerStatus : Access is denied` means the shell is not elevated. Reopen PowerShell as administrator.
- `The term 'Get-BitLockerVolume' is not recognized` means the BitLocker module is not installed or the edition does not support it. That is a valid finding, not a script bug.
- `Get-LocalUser : The term is not recognized` on older Windows means the LocalAccounts module is unavailable; use `Get-WmiObject Win32_UserAccount` as a legacy fallback.

Security implication: this script only reads data. It does not change configuration. Its value is that it gives you a repeatable baseline; run it before and after hardening and compare. Verification is simply that the output contains non-empty values for Hostname, OS, and IPs.

> [!warning]+ Do not export real secrets
>
> A real inventory tool can collect far more than this, including serial numbers and user names. Treat the output as sensitive data: store it in an access-controlled location and do not paste it into public channels. The values above are invented.

### Bash skeleton: Linux endpoint inspection

Purpose: produce a compact snapshot of a Linux host. Assumed OS: Ubuntu 24.04 LTS. All commands are read-only and work as a normal user, though some fields are more complete with `sudo`.

```bash
#!/usr/bin/env bash
# Linux endpoint inspection skeleton - dummy lab data only
# Run on an Ubuntu 24.04 lab VM; read-only commands

# 1. Print a section heading for readability.
echo "=== Linux endpoint inspection ==="

# 2. Show the hostname.
echo "Hostname: $(hostname)"

# 3. Show kernel and distribution information.
echo "Kernel: $(uname -sr)"
if [ -r /etc/os-release ]; then
    # 4. Source the file so PRETTY_NAME becomes a variable.
    . /etc/os-release
    echo "OS: $PRETTY_NAME"
fi

# 5. List non-loopback IPv4 addresses from 'ip'.
echo "IPv4 addresses:"
ip -4 -brief address show scope global | awk '{print $1, $3}'

# 6. Report whether the firewall is active (ufw on Ubuntu).
if command -v ufw >/dev/null 2>&1; then
    echo "Firewall (ufw): $(sudo ufw status | head -n 1)"
else
    echo "Firewall: ufw not installed"
fi

# 7. Report the audit daemon status if systemctl is available.
if command -v systemctl >/dev/null 2>&1; then
    echo "auditd: $(systemctl is-active auditd 2>/dev/null || echo not-found)"
fi

# 8. Count listening TCP sockets with ss.
echo "Listening TCP sockets: $(ss -lnt | tail -n +2 | wc -l)"

# 9. Report the time source, because log timestamps depend on it.
echo "Time sync: $(timedatectl show -p NTP --value 2>/dev/null || echo unknown)"

echo "=== end of report ==="
```

Line-by-line explanation:

- Line 1 is the shebang (the interpreter directive telling the shell to run this file with Bash).
- Line 2 is a comment.
- Line 5 prints a heading so the output is easy to scan.
- Line 8 prints the output of `hostname`, placed inside `$( )` so its result becomes part of the echo text.
- Line 11 prints `uname -sr`, which gives the kernel name and release (for example `Linux 6.8.0-45-generic`).
- Line 12 tests that `/etc/os-release` exists and is readable before using it.
- Line 14 sources (reads and executes in the current shell) that file, which defines variables such as `PRETTY_NAME`.
- Line 15 prints the friendly distribution name.
- Line 19 uses `ip -4 -brief address show scope global` to list only IPv4 interfaces with global addresses, then `awk` keeps the interface name and address columns.
- Line 22 checks whether `ufw` is installed using `command -v`, discarding both standard output and errors with `>/dev/null 2>&1`.
- Line 23 runs `sudo ufw status` and keeps only the first line with `head -n 1`, which reads `Status: active` or `Status: inactive`.
- Line 27 checks for `systemctl`, then line 28 reports whether `auditd` is active. The `|| echo not-found` supplies a fallback if the service does not exist.
- Line 31 counts listening TCP sockets from `ss -lnt`. `tail -n +2` removes the header line, and `wc -l` counts the rest.
- Line 34 asks `timedatectl` whether network time synchronisation is enabled; this matters because all endpoint logs rely on accurate clocks.
- Line 36 prints an end marker so you can tell the script finished cleanly.

Example output (illustrative, on a lab VM):

```text
=== Linux endpoint inspection ===
Hostname: lab-ubuntu-01
Kernel: Linux 6.8.0-45-generic
OS: Ubuntu 24.04.1 LTS
IPv4 addresses:
enp0s8 192.168.56.11/24
Firewall (ufw): Status: active
auditd: active
Listening TCP sockets: 3
Time sync: yes
=== end of report ===
```

Possible errors and how to react:

- `ip: command not found` means the `iproute2` package is missing; install it on a lab machine with `sudo apt install iproute2`.
- `sudo: a password is required` when running unattended means the account cannot use passwordless sudo; either run interactively or remove the `sudo` from the firewall line and accept a partial result.
- An empty `IPv4 addresses` section is normal on an isolated host-only VM with no address assigned yet; check `ip -4 address show` in full.

Verification: run the script twice. Host-specific fields should stay the same; if `Listening TCP sockets` changes while no service was started, investigate.

---

## Common mistakes and limitations

- Assuming one tool covers everything. Antivirus, EDR, and a host firewall overlap but are not interchangeable; later notes explain each gap.
- Treating an alert as a confirmed incident. Behavioural and heuristic detections need validation; false positives are expected.
- Collecting telemetry without a retention or review plan. Logs that nobody ever searches have little value.
- Ignoring coverage gaps. An endpoint without an agent, encryption, or logging is a blind spot, and attackers look for those first.
- Confusing prevention with detection. A blocked file still produced an event worth recording.
- Forgetting that privileged attackers can disable or tamper with local agents; tamper protection and central monitoring exist for this reason.

---

## Where to go next

The remaining notes in this module build the stack in the order shown in the table above: [[Endpoint-Threat-Landscape]], [[Endpoint-Protection-Architecture]], then the detection technologies [[Antivirus]], [[Anti-Malware]], [[Endpoint-Detection-and-Response]], and [[Extended-Detection-and-Response]]. The supporting controls follow in [[Host-Based-Intrusion-Detection]], [[Host-Based-Firewalls]], [[Application-Control]], [[Device-Control]], [[USB-Security]], [[Endpoint-Disk-Encryption]], [[Endpoint-Data-Protection]], and [[Host-Logging]]. Module 8 provides the full hands-on versions of the inventory ideas sketched here.

---

## References

- [MITRE ATT&CK](https://attack.mitre.org/) — The MITRE Corporation, ongoing (accessed as the current Enterprise matrix). Accessed 2026-11-23.
- [NIST SP 800-61 Revision 2: Computer Security Incident Handling Guide](https://csrc.nist.gov/pubs/sp/800/61/r2/final) — National Institute of Standards and Technology, 2012. Accessed 2026-11-23.
- [NIST SP 800-53 Revision 5 Update 1: Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — National Institute of Standards and Technology, 2020, updated. Accessed 2026-11-23.
- [CIS Controls Version 8](https://www.cisecurity.org/controls/v8) — Center for Internet Security, 2021. Accessed 2026-11-23.
- [Microsoft Learn: Get-MpComputerStatus (Defender)](https://learn.microsoft.com/en-us/powershell/module/defender/get-mpcomputerstatus) — Microsoft, updated 2025. Accessed 2026-11-23.
- [Microsoft Learn: Windows Firewall documentation](https://learn.microsoft.com/en-us/windows/security/operating-system-security/network-security/windows-firewall/) — Microsoft, current. Accessed 2026-11-23.
- [Ubuntu Server Documentation: Firewall (ufw)](https://documentation.ubuntu.com/server/how-to/security/firewalls/) — Canonical, current. Accessed 2026-11-23.
