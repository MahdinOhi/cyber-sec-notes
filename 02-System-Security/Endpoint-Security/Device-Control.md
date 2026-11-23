---
title: Device Control
aliases:
  - Peripheral Device Policy
  - Device Control Policy
tags:
  - system-security
  - endpoint-security
  - devices
  - mdm
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Device Control

> [!info]+ Key idea
>
> Device control governs which hardware may connect to an endpoint and what that hardware may do. It covers USB storage, printers, docking stations, network adapters, and other peripherals. The goal is to stop a malicious or accidental device from becoming an entry point or an exfiltration path.

This note explains the policy model, the role of 802.1X network access control, mobile device management (MDM), printing, and docking stations. [[USB-Security]] zooms in on the USB threat specifically.

---

## Why hardware needs policy

Endpoints accept a remarkable variety of hardware: keyboards, storage drives, printers, cameras, network adapters, Thunderbolt devices, and docking stations. Each connection is a trust decision the operating system usually makes automatically.

Risks include:

- A removable drive drops malware onto the host or copies sensitive data away.
- A malicious device pretends to be a keyboard and injects commands (see [[USB-Security]]).
- A rogue network adapter or docking station changes the device's network path.
- An unmanaged printer retains copies of sensitive documents.
- A personal device connects to the corporate network and bridges it to an untrusted one.

Device control is the set of rules that turns "anything plugged in is trusted" into "only approved devices with approved functions are trusted".

> [!note]+ Device control versus application control
>
> [[Application-Control]] decides what software may run. Device control decides what hardware may attach and be used. Both are needed: blocking a USB drive's storage function still matters even if the laptop would block any executable on it.

---

## The device-control policy model

A useful policy answers four questions about each device.

1. Identification: what is this device? Attributes include vendor and product identifiers, serial number, device class, and, on some buses, a unique instance identifier.
2. Classification: which policy group does it belong to? Examples: corporate-approved storage, keyboard and mouse, printer, unknown device.
3. Authorization: is the device allowed, blocked, or allowed only with a warning? Decisions may depend on the user, the host, the location, and the time.
4. Function control: which capabilities are permitted? A device can be allowed as a keyboard but blocked as storage, which is important for devices with multiple functions.

Rules are commonly expressed as allow, block, or quarantine. Some products also support "allow for read only" or "allow until a date", which is useful for contractors.

An effective policy starts with a classification inventory:

- Approved device classes needed for work, such as keyboards and headsets.
- Approved storage devices, ideally issued by the organisation with known serial numbers.
- Approved printers and docking stations by model.
- Everything else: denied by default.

```mermaid
flowchart TD
    D["Device connects"] --> ID["Read identifiers and device class"]
    ID --> C{"Matches an approved class or serial?"}
    C -->|"Yes"| F["Apply function policy: allow storage, keyboard, etc."]
    C -->|"No"| Q{"Exception request approved?"}
    Q -->|"Yes"| T["Temporary allow with expiry and owner"]
    Q -->|"No"| B["Block and log an alert"]
    F --> LOG["Record decision in endpoint telemetry"]
    T --> LOG
    B --> LOG
```

The diagram shows two often-forgotten elements: function-level control (a device may be partly allowed) and logging (a blocked device is an event worth knowing about).

---

## Windows device control building blocks

Windows offers several mechanisms that organisations combine:

- Group Policy device installation settings can restrict which device drivers may be installed, for example requiring administrator approval for devices that lack a matching policy.
- Device setup classes group devices by function, which lets policy target "printers" or "network adapters" rather than a single model.
- Microsoft Defender for Endpoint includes device control features that can block specific device classes or instances and generate alerts.
- MDM policies (discussed below) deliver similar settings to cloud-managed devices.

Before writing policy, you need to see what is attached. `Get-PnpDevice` lists devices known to Windows.

```powershell
# List connected USB devices with status and class
Get-PnpDevice -PresentOnly |
    Where-Object { $_.Class -in @('USB', 'DiskDrive', 'Printer') } |
    Select-Object Status, Class, FriendlyName, InstanceId |
    Format-Table -AutoSize
```

Purpose: enumerate present devices so you can build a realistic inventory. `Get-PnpDevice` reads the Plug and Play device tree; `-PresentOnly` excludes historical devices. `Where-Object` filters to three relevant classes. `Select-Object` chooses fields: `Status` shows `OK` or `Error`, `Class` groups the device, `FriendlyName` is human-readable, and `InstanceId` is a stable identifier used in policies.

Privileges: normal user can read; administrative rights may be needed for full identifiers. Illustrative output (lab VM):

```text
Status Class     FriendlyName              InstanceId
------ -----     ------------              ----------
OK     USB       USB Root Hub              USB\ROOT_HUB30\4&1A2B3C
OK     DiskDrive Lab USB Drive             USBSTOR\DISK&VEN_LAB&PROD_DRIVE\7&ABC
OK     Printer   Lab Laser Printer         SWD\PRINTENUM\{...}
```

Possible errors: `Get-PnpDevice : The term is not recognized` on older PowerShell versions; use `Get-WmiObject Win32_PnPEntity` as a legacy fallback. Security implication: an unexpected `DiskDrive` with a `USBSTOR` instance ID could be an unapproved storage device. Verification: compare the list with your approved-device inventory and investigate unknowns.

To inspect driver packages that the system would install automatically:

```powershell
# List third-party printer drivers installed on the lab machine
Get-PrinterDriver |
    Where-Object { $_.Manufacturer -notlike '*Microsoft*' } |
    Select-Object Name, Manufacturer, DriverVersion
```

Purpose: driver inventory matters because device control often fails at the driver layer. `Get-PrinterDriver` lists installed printer drivers; the filter removes Microsoft's own ones. Expected output: names, manufacturers, and versions. Possible errors: an empty result means only built-in drivers are present. Verification: cross-check against the approved printer list.

> [!warning+] Do not delete drivers blindly
>
> Removing a driver can break printing for users. In a lab, record the driver name and use the documented removal cmdlet only after a snapshot. The commands above are read-only.

---

## 802.1X and network access control

Device control is not only about local peripherals; it also includes deciding whether a device may join the network at all. IEEE 802.1X is a standard for port-based network access control.

The roles are:

- Supplicant: the device that wants to connect.
- Authenticator: the switch or wireless access point that controls the port.
- Authentication server: usually a RADIUS (Remote Authentication Dial-In User Service) server that validates credentials.

The flow is: the supplicant presents credentials, the authenticator forwards them to the RADIUS server, and the port is authorised only if validation succeeds. Common authentication methods use EAP (Extensible Authentication Protocol) with certificates, such as EAP-TLS, which provides strong mutual authentication.

Why this belongs in endpoint security:

- It prevents an unknown device from getting network access, even if it is physically plugged in.
- Certificate-based authentication ties access to a managed identity rather than a password.
- It supports segmentation: a compliant managed device gets one network, a guest device gets another.

Limitations: 802.1X requires infrastructure and careful certificate management. Devices without a supplicant, such as some printers and industrial equipment, need an exception process, often using MAC-based bypass, which is weaker. The network side of this topic belongs in `03-Network-Security/` in this vault; it is mentioned here as path text because that domain is not written yet. Microsoft's Network Policy Server documentation is listed in the references.

---

## Mobile device management

Mobile device management (MDM) is software that enrols devices and applies policy remotely. Although the name emphasises mobile phones, MDM also manages laptops and tablets.

Typical MDM capabilities relevant to device control:

- Enrolment and inventory: know which devices are managed and their compliance state.
- Policy delivery: require encryption, screen lock, and a minimum OS version.
- Conditional access integration: allow corporate resources only from compliant devices.
- Selective wipe: remove corporate data from a personally owned device without erasing personal content.
- App and peripheral policy on supported platforms: restrict camera, storage, or specific device classes.

Assumed context: a cloud MDM service such as Microsoft Intune, managed through its console. Because console procedures vary and change, no console commands are shown here; instead, verify compliance from the device side where possible.

```powershell
# On a Windows device, list MDM-related management information
Get-CimInstance -Namespace 'root\cimv2\mdm\dmmap' -ClassName 'MDM_DeviceStatus' -ErrorAction SilentlyContinue |
    Select-Object -First 5
```

Purpose: check whether the device exposes MDM management classes. This is a read-only probe; on many systems the namespace requires elevation or returns nothing, which is a valid result. Possible errors: `Invalid namespace` means the device is not MDM-managed or the class is unavailable in that version. Security implication: an unenrolled device is not receiving device policy, so it is a gap. Verification: confirm enrolment through the organisation's MDM console rather than relying on the local probe alone.

> [!note]+ BYOD and privacy
>
> Managing personally owned devices raises legal and privacy questions. Work-profile separation, selective wipe, and transparent policy are important. See [[Endpoint-Threat-Landscape]] for the BYOD risk discussion.

---

## Printing and docking stations

### Printing

Printers are often overlooked endpoints. They process sensitive documents, may store copies on internal disks, and can be network-reachable.

Device-control considerations:

- Restrict installation of printer drivers to administrators.
- Prefer approved network printers over local USB printers where practical.
- Disable or monitor USB printing on high-security hosts, because it can bypass network printing controls.
- Configure secure release (the user authenticates at the printer) for sensitive output.
- Include printers in patching and inventory programmes.

A read-only inspection command on Windows is shown above (`Get-PrinterDriver`). On Linux, `lpstat -p` lists configured printers and `lpstat -v` shows their devices.

### Docking stations

Docking stations consolidate several connections: power, display, network, USB, and sometimes Thunderbolt or PCIe. They matter because one plug changes the device's hardware and network environment.

Risks:

- A malicious dock can act as a network adapter and redirect traffic.
- Thunderbolt and similar buses can allow direct memory access by attached devices; OS-level protections and firmware settings matter.
- A dock in a shared workspace may be swapped or tampered with.
- USB hubs in docks can hide the identity of downstream devices.

Controls include issuing known docks to users, disabling unused high-speed external buses where feasible, requiring device approval for new hardware, and monitoring for changes in network interface or routing when a dock connects. [[USB-Security]] covers the bus-level attack concepts.

---

## Limitations and common mistakes

- Allowing entire device classes without function control. This permits a multi-function device to use its storage even when you only wanted a keyboard.
- Ignoring driver installation. Blocking a device but allowing its driver to install still changes the system.
- No exception process. Users will bypass controls if the approved path is too slow.
- Forgetting printers and docks in the inventory. They are endpoints too.
- Assuming 802.1X solves everything. It controls network access, not local USB activity.
- Treating MDM as all-powerful. Not every setting is available on every platform.

---

## Advanced considerations

- Device attestation: some platforms can cryptographically verify a device's identity, which is stronger than matching a serial number that can be spoofed.
- Time-bound rules: contractor devices can be allowed with an expiry date and an owner, then automatically revoked.
- Location-aware policy: a device may be allowed at a corporate site but not in a public space, if the product supports it.
- Integration with EDR: device events should reach the central telemetry store so an analyst can see "unknown storage device connected" alongside process activity.
- User education: technical controls are weakened if users lend badges, share docks, or plug in found drives. Short, practical training helps.
- Firmware-level protections: for Thunderbolt and PCIe, secure-boot-like device authentication and OS settings can reduce direct-memory-access risk. Verify platform-specific support.

---

## Where to go next

Continue with [[USB-Security]] for the specific USB threats and controls, [[Endpoint-Data-Protection]] for data-leak rules that interact with device policy, and [[Extended-Detection-and-Response]] for the value of combining device and identity signals. [[Application-Control]] remains the complementary execution control.

---

## References

- [Microsoft Learn: Network Policy Server](https://learn.microsoft.com/en-us/windows-server/networking/technologies/nps/nps-top) — Microsoft, current. Accessed 2026-11-23.
- [Microsoft Learn: Windows client management / MDM](https://learn.microsoft.com/en-us/windows/client-management/mdm/) — Microsoft, current. Accessed 2026-11-23.
- [Microsoft Learn: Get-PnpDevice](https://learn.microsoft.com/en-us/powershell/module/pnpdevice/get-pnpdevice) — Microsoft, current. Accessed 2026-11-23.
- [Microsoft Learn: Device Control in Microsoft Defender for Endpoint](https://learn.microsoft.com/en-us/defender-endpoint/device-control-overview) — Microsoft, current. Accessed 2026-11-23.
- [CIS Controls Version 8](https://www.cisecurity.org/controls/v8) — Center for Internet Security, 2021. Accessed 2026-11-23.
- [NIST SP 800-53 Revision 5 Update 1: Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — National Institute of Standards and Technology, 2020, updated. Accessed 2026-11-23.
