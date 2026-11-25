---
title: Boot Rootkits
aliases:
  - Bootkit Rootkits
tags:
  - operating-system-security
  - boot-security
  - malware
  - detection
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Boot Rootkits

A boot rootkit is malware that gains kernel-level privilege during startup and hides its presence. This note covers the topic defensively: how concealment works, how to detect it, and how to prevent it.

> [!info]+ Key idea
>
> A boot rootkit combines early execution with concealment. It runs before security tools and can alter what those tools see, so detection relies on evidence gathered outside the running system.

## 1. Fundamentals: Rootkits and bootkits

A rootkit is malware that hides its presence using privileged access. A bootkit is malware that runs from the boot chain. A boot rootkit has both properties, which makes it a particularly persistent and stealthy threat. It loads early and then conceals files, processes, or network connections. The combination makes it both persistent and difficult to observe. See [[Bootkits]].

The distinction matters for defense. Ordinary malware can often be found with tools inside the operating system. A rootkit may subvert those tools. It can alter the functions they rely on or the data structures they read. A boot rootkit is even harder because it starts before them. It can shape the environment that those tools later depend on, including the kernel data structures they read. See [[Firmware-Persistence]].

> [!note]+ Terminology
>
> "Concealment" means hiding artifacts such as files or processes. "Kernel mode" is the privileged execution level where the kernel runs. "Hook" means intercepting a function to change its behaviour. "Out-of-band analysis" means examining a system from a separate trusted environment.

### 1.1 Historical background

Rootkits first appeared on Unix systems as modified utilities that hid files and processes. Later they moved into the kernel, where they could intercept core functions rather than individual utilities. Boot rootkits appeared when attackers realised that loading before the operating system gave them an advantage. Modern examples target bootloaders, kernels, and firmware. Each layer offers a different balance of persistence and difficulty. See [[Bootkits]].

### 1.2 Defensive scope

This note explains mechanisms at a conceptual level so defenders can recognise them. Understanding the concepts helps in reading incident reports and designing controls. It does not provide instructions for building or deploying rootkits. All procedures are for authorised analysis and hardening. They assume a lab or an incident response engagement with proper authority. See [[Boot-Hardening]].

## 2. Technical internals: Concealment mechanisms

The flowchart below shows how a boot rootkit affects observation with node IDs and quoted labels.

```mermaid
flowchart TD
    A["Boot rootkit loads early"] --> B["Gains kernel level privilege"]
    B --> C["Intercepts system calls or file access"]
    C --> D["Hides files and processes"]
    C --> E["Hides network connections"]
    C --> F["Modifies security tool behavior"]
    D --> G["In-system tools report clean state"]
    E --> G
    F --> G
    G --> H["Out-of-band analysis reveals artifacts"]
```

The rootkit loads early, gains kernel privilege, and intercepts observation functions. In-system tools report a clean state. Out-of-band analysis reveals the artifacts. See [[Boot-Log-Analysis]].

### 2.1 Hooking and interception

A rootkit can intercept functions that list files, processes, or network sockets. When a security tool asks for a process list, the rootkit removes its own entries from the result. This is why a compromised system can appear clean. Detection requires comparing multiple sources of information. A single clean result is not enough. See `06-Operating-System-Security/Process-Security/` for related process analysis topics.

### 2.2 Direct kernel object manipulation

A rootkit may change kernel data structures directly so that its processes are absent from lists. The listing functions still work correctly, but the data they read has been altered. This is harder to detect than a simple hook because the listing functions themselves are unchanged. Memory analysis can reveal discrepancies between structures. Recovery must reach the layer where the infection lives. Treating only the operating system partition leaves the boot component intact. See [[Kernel-Loading]].

### 2.3 Persistence through boot

A boot rootkit persists because it is loaded from a boot component on every start. Reinstalling the operating system may not remove it if the boot component is untouched. This is why recovery must explicitly rebuild the boot chain. Firmware rootkits survive disk replacement. See [[Firmware-Persistence]].

### 2.4 Relationship to Secure Boot

Secure Boot blocks unsigned boot components. A boot rootkit that modifies a signed component breaks its signature and is rejected. A signed vulnerable component can still be abused, which is why revocations matter. Keeping `dbx` current is part of rootkit prevention. See [[Signature-Verification]].

### 2.5 Relationship to measured boot

Measured boot records boot components in PCRs. A modified component changes the measurement. This provides evidence even when the running system hides the change. See [[TPM-Measurements]].

## 3. Security analysis: Defensive model

Defenses fall into three categories.

- Prevention. Secure Boot, signed modules, and write protection stop the rootkit from loading.
- Detection. Integrity baselines, TPM measurements, and out-of-band analysis reveal it.
- Recovery. Rebuilding from trusted media and rotating credentials removes it. See [[Boot-Hardening]].

> [!warning]+ A running system cannot always be trusted to report its own state
>
> Use a trusted boot device or a second machine for analysis. Treat the running system as an untrusted source of information. Compare what the operating system reports with what an external tool sees.

### 3.1 Threat summary

| Technique | Effect | Detection | Mitigation |
|---|---|---|---|
| Call hooking | Hidden files and processes | Cross-view comparison | Kernel protection |
| Object manipulation | Missing process entries | Memory analysis | Signed modules |
| Boot persistence | Reinfection after reboot | Boot component hashing | Secure Boot |
| Firmware persistence | Survives disk replacement | Firmware measurement | Hardware root of trust |

### 3.2 Real-world pattern

A common investigation starts with suspicious network traffic that no local tool can attribute to a process. The traffic is visible at the network layer but absent from host process listings. This mismatch was the clue that led to memory analysis. Analysts boot from trusted media and find a modified kernel module. The running system had hidden the module from its own module list. See [[Bootkits]].

## 4. Practical implementation: Detect boot rootkits

### 4.1 Linux integrity checks

```bash
# Hash kernel and boot files
sha256sum /boot/vmlinuz-* /boot/initrd.img-*

# List loaded modules from the running kernel
lsmod

# Check for unsigned modules where enforcement is active
journalctl -b -k --no-pager | grep -i "module\|signature" | head -30
```

Purpose and options. `sha256sum` produces hashes. `lsmod` lists modules. The journal search finds signature messages. No root is needed for most checks. Expected output includes hashes, a module list, and kernel messages. Compare with a baseline from a trusted build of the same version. A comparison against a different version produces meaningless differences. A common error is assuming `lsmod` is reliable on a compromised system; use out-of-band analysis. See [[Kernel-Loading]].

### 4.2 Windows boot inspection

```powershell
# Confirm Secure Boot and TPM
Confirm-SecureBootUEFI
Get-TPM

# List boot entries
bcdedit /enum all
```

Purpose and options. These commands report boot state and configuration. Reading needs no elevation. Expected output includes a Boolean, TPM status, and boot entries. Review for unexpected options. A boot entry added outside a change record is a review trigger. See [[Windows-Secure-Boot]].

### 4.3 Out-of-band principle

Boot from trusted media and inspect the disk as a read-only device. Hash boot components and compare with a baseline. Review firmware variables and boot entries. This avoids relying on tools that may be subverted. See [[Bootkits]].

> [!note]+ Authorised use only
>
> Analyse only systems you own or are authorised to examine. Use a lab machine for hands-on work. Do not test rootkit techniques on any production system.

## 5. Advanced topics: Kernel protection

Modern kernels include protections against rootkits. Linux module signing prevents unsigned modules. Kernel lockdown restricts interfaces that allow kernel memory modification. Windows driver signing and Hypervisor-protected Code Integrity move validation into an isolated environment. These controls raise the cost of a rootkit. They are most effective when combined with boot verification and measured evidence. See [[Signature-Verification]].

Memory analysis compares kernel structures from a captured image. Discrepancies between process lists and thread structures can reveal hidden processes. This is a specialist technique used in incident response. It requires training and careful evidence handling. See [[Boot-Log-Analysis]].

Research topics include hardware-based kernel integrity monitoring, attestation of runtime state, and formal verification of kernel protections. Each tries to detect or prevent the privileged manipulation that rootkits depend on. See [[TPM-Attestation]].

### 5.1 Recovery guidance

Rebuild from trusted media. Verify every boot component against a known-good source. Do not reuse boot files from the suspect system. Update firmware if persistence may be below the operating system. Use a verified vendor image and confirm the version after flashing. A reflash without verification can reintroduce a compromised image. Rotate credentials from a trusted device. Assume that credentials used on the compromised machine were exposed. See [[Firmware-Persistence]].

## More depth: Defensive techniques in detail

### 5.2 Cross-view detection

Cross-view detection compares what different tools report. A rootkit may hide a process from one interface but not from another. Comparing a process list from a library call with a list built from raw kernel structures can reveal a discrepancy. The same idea applies to files, modules, and sockets. No single source should be trusted when a rootkit is suspected. Collect the different views at the same time, because a rootkit may change its behaviour between checks. See [[Boot-Log-Analysis]].

### 5.3 Trusted boot for analysis

Booting from trusted media changes the trust model. The suspected operating system never runs, so its malware cannot interfere with the analysis. The suspected disk is mounted as data, not as a running system. This prevents startup code from executing during analysis. Its boot components can be hashed and examined without interference from malware that would run at startup. This is the most reliable way to inspect a boot rootkit. Keep a collection of trusted recovery media for this purpose. Verify the media before use so it cannot become a source of infection. See [[Bootkits]].

### 5.4 Integrity baselines

A baseline records expected hashes for kernel images, modules, and boot files. It should be created at build time from trusted sources. Compare the baseline with the suspect disk. A difference identifies the modified component. Baseline management requires discipline: update only after approved changes and record the reason. A stale baseline produces false positives and loses credibility. Analysts then ignore it, which defeats the purpose. See [[Firmware-Integrity-Monitoring]].

### 5.5 Kernel self-protection

Modern kernels include defences that target the privileges a rootkit needs. These controls operate at different layers and are most effective together. Module signing blocks unsigned modules. Kernel lockdown limits user-space access to kernel memory. Both must be enabled; a kernel that permits unsigned modules undermines Secure Boot. Security module policies restrict what privileged processes may do. Windows uses driver signing and isolated code integrity. These controls address the privilege a rootkit needs. They reduce the attack surface but do not remove the need for boot integrity checks. See [[Signature-Verification]].

### 5.6 Firmware-level rootkits

A rootkit in firmware runs before every operating system control, including module signing and kernel lockdown. It can therefore bypass controls that would stop a kernel rootkit. It can modify the kernel as it loads, so the kernel that starts is not the one stored on disk. Detection depends on measurement and comparison with trusted firmware images. Endpoint tools cannot inspect firmware from inside the operating system reliably. Recovery requires a verified firmware reflash. Disk replacement alone does not help because the malware lives outside the disk. See [[Firmware-Persistence]].

### 5.7 Limits of in-system tools

A rootkit with kernel privilege can change what any tool in the same system sees. Security agents, log collectors, and file integrity tools are all affected. An agent may report success while its own function calls are being intercepted. This is why organisations use out-of-band collection and centralised logging. A log shipped to a remote server before compromise may be the only trustworthy record. Centralised collection removes the dependency on local tools. See [[Boot-Log-Analysis]].

### 5.8 Common misconceptions

A common misconception is that a clean antivirus scan proves no rootkit is present. A rootkit can hide from the scan because it controls the functions the scanner uses. Another is that reinstalling the operating system always removes it. A boot or firmware rootkit may survive below the reinstalled operating system. A third is that kernel mode access guarantees security. A compromised kernel can bypass its own protections and hide the fact that it has done so. See [[Boot-Security-Comparison]].

### 5.9 Review checklist

Enable Secure Boot and signature enforcement throughout the boot chain and into module loading. Record boot component hashes. Preserve logs centrally. Use trusted media for analysis. Compare multiple information sources during investigations. Rebuild all boot layers during recovery, including firmware where persistence cannot be ruled out.  See [[Boot-Hardening]].

## Case study: Hidden module found by cross-view analysis

### Background

A server showed unexplained outbound connections. Local process and module lists looked normal. The security team suspected a rootkit.

### What happened

Analysts captured memory with a trusted tool and compared the loaded module list inside the kernel with the list visible to `lsmod`. One module appeared in the memory structures but not in the tool output. They booted from trusted media and found an unsigned module file in the boot directory. The module had been loaded early and modified the listing functions to hide itself. It also altered the network socket list, which explained the invisible traffic.

### Response and lesson

The team rebuilt the server from trusted media, enabled module signing enforcement, and added boot file hashes to their baseline. They also trained analysts to compare multiple sources when a rootkit is suspected. The rebuild procedure was expanded to include firmware verification because the team could not initially rule out firmware persistence. They also added a cross-view check to their standard investigation checklist. The incident shows that a single tool's output is not enough when the kernel itself is compromised. See [[Kernel-Loading]] and [[Firmware-Integrity-Monitoring]].

A rootkit that controls kernel behaviour can mislead every tool running in the same system, which is why responders compare multiple independent sources.

Rebuilding every affected boot layer, including firmware where needed, is the only reliable recovery path.

Cross-view comparison is the practical defence against concealment.

## Related notes

- [[Bootkits]] — early execution malware.
- [[Firmware-Persistence]] — deeper persistence.
- [[Kernel-Loading]] — module signing and boot.
- [[Signature-Verification]] — verification of code.
- [[Measured-Boot]] — evidence of boot state.
- [[Boot-Hardening]] — defenses.

## References

- [MITRE ATT&CK: Rootkit](https://attack.mitre.org/techniques/T1014/) — MITRE. Accessed 2026-11-25.
- [Linux kernel documentation: module signing](https://www.kernel.org/doc/html/latest/admin-guide/module-signing.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [Linux kernel documentation: kernel lockdown](https://www.kernel.org/doc/html/latest/admin-guide/kernel-parameters.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [Microsoft Learn: Hypervisor-protected Code Integrity](https://learn.microsoft.com/en-us/windows/security/operating-system-security/system-security/device-guard/hvci) — Microsoft. Accessed 2026-11-25.
- [UEFI Specification 2.10](https://uefi.org/specifications) — UEFI Forum. Accessed 2026-11-25.
- [NIST SP 800-147B: BIOS Protection Guidelines for Servers](https://doi.org/10.6028/NIST.SP.800-147B) — NIST. Accessed 2026-11-25.
