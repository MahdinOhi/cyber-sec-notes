---
title: USB Security
aliases:
  - USB Device Security
  - BadUSB Defence
tags:
  - system-security
  - endpoint-security
  - usb
  - physical-security
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# USB Security

> [!info]+ Key idea
>
> USB security is about controlling what happens when a device plugs into a physical port. A USB drive can drop malware or copy data; a device that impersonates a keyboard can inject commands; and the port itself can be a path to hardware-level abuse. Defence combines policy, software enforcement, and physical controls.

This note describes the threat at a conceptual level, then shows Windows and Linux policy mechanisms. It stays firmly on the defensive side: the goal is to recognise and block these techniques, not to build them. [[Device-Control]] covers the wider hardware policy framework.

---

## Why USB is a special problem

USB (Universal Serial Bus) is designed for convenience. When a device connects, the host automatically identifies it and loads a driver. That plug-and-play behaviour is useful and dangerous: the host decides what the device claims to be and often trusts it.

Three properties make USB security distinct:

- Physical access matters. Someone must reach the port or hand a device to a user.
- Device identity is weak. Many devices report only a vendor and product identifier, which can be imitated.
- One connector can carry many functions. A single device may present storage, a keyboard, a network adapter, and a serial interface at once.

Because of this, USB attacks bypass many network and application controls. The traffic never crosses the corporate firewall, and the action may look like ordinary typing.

---

## The main USB threat categories

### Malware dropper on removable storage

The classic USB threat is a drive containing malicious files. If the operating system auto-runs content, or if a user opens a file, malware executes.

Modern systems have reduced automatic execution, so attackers rely more on social engineering: a labelled drive left in a lobby, a "salary update" document, or a package delivered to the office. On a lab host, scanning removable drives with anti-malware and restricting execution from them are sensible controls. [[Antivirus]] covers scanning; [[Application-Control]] can block execution from removable paths.

### BadUSB and keyboard impersonation

BadUSB is a class of attack where a device's firmware is reprogrammed so that it presents itself to the host as a different kind of device, most commonly a keyboard. The host sees a trusted human-interface device and accepts keystrokes.

The "Rubber Ducky" concept is a well-known example: a small device that, when plugged in, types a prepared sequence of commands very quickly. Those commands might open a shell, download a payload, or change configuration. Because the input is keystrokes, no malicious file needs to be stored on the device, and file scanning sees nothing.

Defensive implications:

- You cannot rely on antivirus to detect keystroke injection.
- Application control helps if the injected commands try to launch unapproved programs.
- Behavioural detection can notice a shell spawning immediately after a new HID (human interface device) appears.
- Device control that allows only approved device instances can block the unknown device entirely.
- Physical controls stop an attacker from plugging in an unauthorised device at all.

> [!warning]+ Keep this conceptual
>
> Understanding that keystroke injection exists is important for defence. This note deliberately does not provide payloads, scripts, or instructions for building such a device. Any testing must be done with commercial or lab training tools in an isolated VM you own.

### Multi-function and hidden devices

A device can present several interfaces at once. A USB drive with a hidden serial interface may expose a second function after a driver loads. A docking station can contain a network adapter that changes the host's routing. This is why function-level policy, described in [[Device-Control]], matters as much as device-level allow decisions.

### Electrical and physical attacks

Some devices are designed to damage hardware by drawing excessive power or delivering a harmful voltage. Others are simple data blockers or "juice-jacking" modifications of public charging points. Defences include using power-only cables, data blockers, trusted chargers, and physical port controls. These are physical-security concerns as much as IT ones.

---

## Windows USB controls

Windows provides several layers that organisations combine.

### Group Policy for removable storage

Group Policy contains administrative templates under Computer Configuration → Administrative Templates → System → Removable Storage Access. These settings can deny read, write, and execute access to removable disks, and can be scoped by user or computer. This is the standard way to enforce "no USB storage" across a domain.

Microsoft Defender for Endpoint also offers device-control rules that can block removable storage by device instance or class and generate alerts. The `MpCmdRun` command-line tool includes a documented option for validating a device-control policy XML file:

```dos
cd /d "%ProgramFiles%\Windows Defender"

:: Validate a device-control rules policy file (no changes are applied)
MpCmdRun.exe -DeviceControl -TestPolicyXml "C:\Lab\DeviceControlRules.xml" -Rules
```

Purpose: `-DeviceControl -TestPolicyXml` checks that a rules policy file is valid before deployment. `-Rules` identifies the file as a rules policy; `-Groups` would identify a groups policy. Privileges: elevated Command Prompt. Expected output: a validation result. Possible errors: a parse error means the XML is malformed. Security implication: testing policy syntax prevents a broken policy from disabling legitimate devices across the fleet. Verification: review the output and then deploy through the documented management channel.

### Inspect present USB devices

```powershell
# Show present USB and storage devices with their instance IDs
Get-PnpDevice -PresentOnly |
    Where-Object { $_.Class -in @('USB', 'DiskDrive') } |
    Select-Object Status, Class, FriendlyName, InstanceId |
    Format-Table -AutoSize

# Read any local removable-storage policy values that are set
Get-ItemProperty -Path 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\RemovableStorageDevices' `
    -ErrorAction SilentlyContinue |
    Format-List
```

Explanation:

- `Get-PnpDevice` enumerates Plug and Play devices; `-PresentOnly` excludes devices no longer connected.
- `Where-Object` filters to USB and disk-drive classes. `DiskDrive` entries with a `USBSTOR` instance identifier are removable storage.
- `Select-Object` chooses status, class, name, and the stable `InstanceId` used by policies.
- The second command reads the registry path where local removable-storage policy may be stored. Reading is harmless; an empty result simply means no local policy is set there.

Privileges: the device listing works for normal users; reading some registry keys may require elevation. Illustrative output (lab VM):

```text
Status Class     FriendlyName       InstanceId
------ -----     ------------       ----------
OK     USB       USB Root Hub       USB\ROOT_HUB30\4&1A2B3C
OK     DiskDrive Lab USB Drive      USBSTOR\DISK&VEN_LAB&PROD_DRIVE\7&ABC
```

Possible errors: `The term 'Get-PnpDevice' is not recognized` on older PowerShell; use WMI as a fallback. Security implication: an unexpected `USBSTOR` device after a user returns from lunch may be worth investigating. Verification: compare against the approved-device inventory.

> [!warning+] Disabling a device can remove storage you are using
>
> Windows can disable a device through Plug and Play cmdlets, but doing so to the wrong instance can detach a drive that holds your working data. In a lab, confirm the instance ID twice and take a snapshot before any state-changing command. This note deliberately shows only read-only commands.

---

## Linux USB controls with USBGuard

USBGuard is an open-source Linux framework that implements device allowlisting and blocklisting. Its own documentation describes it as protecting against rogue USB devices such as BadUSB by using device attributes. It relies on the Linux kernel's USB device-authorisation feature.

Core concepts:

- A daemon enforces policy and exposes an IPC interface.
- A rule language describes which devices are allowed, blocked, or rejected.
- The command-line tool interacts with the running daemon.
- `generate-policy` creates a starting policy from currently connected devices, which is the safe way to begin.

Assumed OS: Ubuntu 24.04 LTS with the `usbguard` package installed. All identifiers below are invented.

```bash
# 1. Check that the daemon is running
sudo systemctl status usbguard --no-pager | head -n 10

# 2. Generate a baseline policy from currently attached, trusted devices
sudo usbguard generate-policy > /tmp/lab-usbguard.rules

# 3. Review the generated rules before installing them
cat /tmp/lab-usbguard.rules | head -n 10

# 4. Install the policy as the daemon's rule file
sudo install -m 0600 -o root -g root /tmp/lab-usbguard.rules /etc/usbguard/rules.conf

# 5. Restart the daemon so it loads the policy
sudo systemctl restart usbguard

# 6. List currently connected devices and their authorization state
sudo usbguard list-devices

# 7. Watch for device events in real time (press Ctrl+C to stop)
sudo usbguard watch
```

Line-by-line explanation:

- Line 2 confirms the enforcement daemon is active. An inactive daemon means policy is not enforced.
- Line 5 generates rules from the devices currently attached. Run this while only trusted devices are connected; otherwise you will approve something unwanted.
- Line 8 lets you inspect the rules. Each rule typically contains an action such as `allow` and attributes such as vendor and product identifiers, a serial, and a device class.
- Line 11 installs the file with root ownership and `0600` permissions so ordinary users cannot edit the policy.
- Line 14 restarts the daemon to load the new rules.
- Line 17 lists connected devices with an identifier and an authorisation state such as `allow` or `block`.
- Line 20 shows live events, which is useful when testing a newly attached lab device.

Possible errors: `usbguard: command not found` means the package is not installed; `Permission denied` means you forgot `sudo`; `Unable to connect to the daemon` means the service is not running. Security implication: a policy generated while an untrusted device is attached will trust that device. Verification: attach a known test device and confirm it is blocked, then remove it and confirm the event appears in `usbguard watch`.

Per-device decisions can be made at runtime:

```bash
# Allow a specific device by its current numeric identifier
sudo usbguard allow-device 12

# Block a device without rejecting it from the system
sudo usbguard block-device 13

# Reject a device (stronger removal from the system)
sudo usbguard reject-device 14
```

- `allow-device` authorises the device identified by the number shown in `list-devices`.
- `block-device` marks it unauthorised.
- `reject-device` removes it more forcefully, depending on kernel support.
- These changes are temporary unless written into the rule file; use `append-rule` to persist an approved device.

> [!warning]+ Lockout risk
>
> If your keyboard and mouse are not covered by the generated policy, you can lose input control immediately after restarting the daemon. Generate the baseline while your real input devices are attached, and keep a recovery path such as a second console or a VM snapshot.

---

## Physical and procedural controls

Software controls are only part of USB security. Physical measures include:

- Port locks or port covers on high-value workstations.
- Disabling unused USB ports in firmware or through device policy.
- Issuing approved, serialized storage devices and forbidding personal ones.
- Using data blockers or charge-only cables when charging devices on untrusted power.
- Secure storage of spare devices and disposal procedures for failed drives.
- Clear reporting procedures for found drives and for lost or stolen devices.

User awareness matters: staff should know never to plug in a found drive, never to use an unlabelled cable, and how to request an approved device quickly. A slow exception process encourages workarounds.

---

## Limitations and common mistakes

- Relying on antivirus alone. It cannot see keystroke injection.
- Allowing all human-interface devices. That is exactly what BadUSB exploits.
- Generating a USBGuard policy with a questionable device attached.
- Forgetting that a device can have multiple functions.
- Ignoring physical access. Software cannot protect a port someone can reach if policy is weak.
- No logging. Blocked device attempts are valuable indicators and should reach central telemetry.

---

## Advanced considerations

- Device identity strength: vendor and product IDs can be spoofed. Serial numbers are better but not cryptographic. Attestation-capable devices are stronger.
- Threat modelling: decide which assets are worth protecting from physical attack. A receptionist PC and a design workstation with source code have different risk profiles.
- Integration with EDR: a new HID device followed by a shell spawning is a high-value behavioural signal; ensure device events are collected.
- Dual-boot and live USB: an attacker with physical access may boot another operating system to bypass host controls. Secure boot and firmware passwords help; see [[Secure-Boot-Fundamentals]] in Module 2.
- Data remanence: retired USB drives should be wiped or destroyed according to policy; see [[Backup-Security]] and the storage topics in Module 2.
- Lab practice: build a test plan with a known harmless device, verify block and allow behaviour, and record the exact policy used. Module 8 labs provide a structured setting for this.

---

## Where to go next

Revisit [[Device-Control]] for the full hardware policy model, [[Endpoint-Data-Protection]] for rules that stop data leaving via USB, and [[Endpoint-Threat-Landscape]] for where USB fits in an attack path. [[Application-Control]] is the complementary execution control.

---

## References

- [USBGuard official site](https://usbguard.github.io/) — USBGuard project, current. Accessed 2026-11-23.
- [USBGuard rule language documentation](https://usbguard.github.io/documentation/rule-language.html) — USBGuard project, current. Accessed 2026-11-23.
- [Microsoft Learn: Use the command line to manage Microsoft Defender Antivirus](https://learn.microsoft.com/en-us/defender-endpoint/command-line-arguments-microsoft-defender-antivirus) — Microsoft, updated 2026. Accessed 2026-11-23.
- [Microsoft Learn: Get-PnpDevice](https://learn.microsoft.com/en-us/powershell/module/pnpdevice/get-pnpdevice) — Microsoft, current. Accessed 2026-11-23.
- [CIS Controls Version 8](https://www.cisecurity.org/controls/v8) — Center for Internet Security, 2021. Accessed 2026-11-23.
- [NIST SP 800-53 Revision 5 Update 1: Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — National Institute of Standards and Technology, 2020, updated. Accessed 2026-11-23.
