---
title: WinPmem and Alternatives
aliases:
  - WinPmem
  - Winpmem
  - Memory Acquisition Tools
tags:
  - digital-forensics
  - forensics-tools
  - memory-forensics
  - acquisition
type: tool
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Memory Tools
difficulty: intermediate
---

# WinPmem and Alternatives

> [!info]+ Key idea
>
> WinPmem is a current open-source physical memory acquisition tool maintained in the Velocidex repository after the Rekall project ended. It creates raw memory dumps on Windows, and several free alternatives exist for labs and incident response.

This note follows five depth levels: fundamentals, technical internals, forensic analysis, practical implementation, and advanced usage. Outputs shown are illustrative. Code validation is NOT_TESTED because no commands were executed during writing.

> [!warning]+ Acquisition changes system state
>
> Loading a memory driver and copying physical memory changes the running system. Acquire memory only under authorization, record the exact time and method, and hash the resulting image immediately. Use a controlled lab for practice.

---

## 1. Fundamentals: definition, purpose, and terminology

### Tool overview

WinPmem is a physical memory acquisition tool. It installs a driver that can read physical memory and writes the result to a raw image file. The tool was originally part of the [[Rekall-Historical]] project and is now maintained separately in the Velocidex WinPmem repository under the Apache 2.0 license.

This note covers WinPmem and the main free alternatives an examiner may encounter. These tools acquire memory. They do not analyze it. Analysis is performed with [[Volatility-3-Tool]], [[MemProcFS]], or another memory platform.

### Purpose and why it exists

Memory is volatile. Power loss or continued system activity destroys state. Acquisition tools exist to capture that state quickly and with minimal alteration. WinPmem is designed to be self-contained so an incident responder can run a single executable on a Windows system.

Typical uses include:

- Acquiring raw physical memory from Windows systems.
- Capturing memory during incident response.
- Producing images compatible with Volatility 3 and other analyzers.
- Acquiring memory in an authorized laboratory for training.

### Importance in cybersecurity

The choice of acquisition tool affects what artifacts survive. A tool that uses a kernel driver may see more physical memory than a user-space API. An examiner must document the method because analysis tools depend on image characteristics.

### Supported operating systems

The Velocidex WinPmem README describes support for Windows 7 through Windows 10 on x86 and x64, with builds compiled using the Windows Driver Kit. Windows XP support may require an older driver kit. Exact current support should be confirmed in the repository. A related tool, Linpmem, exists for Linux.

### Supported evidence formats

| Tool | Output format | Notes |
|---|---|---|
| WinPmem mini executables | Raw memory dump | Self-contained Windows executables |
| WinPmem earlier builds | AFF4 and raw | AFF4 imager may not be updated to the new driver |
| Linpmem | Raw memory dump | Linux counterpart |
| Magnet RAM Capture | Raw memory dump | Free Windows tool |
| Belkasoft Live RAM Capturer | Raw memory dump | Free Windows tool |
| AVML | Raw memory dump | Linux acquisition tool |

Raw dumps are the most compatible input for memory analysis frameworks.

### Current status and licensing

WinPmem is current and maintained in the Velocidex repository. It is Apache 2.0 licensed. The Rekall project, where it began, is discontinued and archived. The alternatives listed here are commonly used free tools. Verify current availability and licensing on each vendor's site before casework.

### Key terminology

- Physical memory acquisition: copying the contents of random access memory.
- Driver: kernel software that provides privileged access to memory.
- Raw dump: a byte-for-byte image of physical memory.
- MmMapIoSpace: a Windows kernel method used to map physical memory.
- Self-contained executable: a single file that needs no installed dependencies.
- Write support: the ability to modify memory, which is disabled in signed WinPmem drivers.

---

## 2. Technical internals: architecture and data structures

### Acquisition architecture

WinPmem loads a driver, reads physical memory through one of several methods, and streams bytes to an output file. The read device interface is used instead of writing the image from kernel code. This allows a more flexible user-space imager, hashing during acquisition, and live analysis on the device.

```mermaid
flowchart TD
  A["Target Windows system"] --> B["Load signed WinPmem driver"]
  B --> C["Select one of three read methods"]
  C --> D["Read physical memory pages"]
  D --> E["User-space imager writes raw file"]
  E --> F["Compute image hash"]
  F --> G["Unload driver automatically"]
  G --> H["Memory image for analysis"]
```

The diagram shows that driver unloading happens after acquisition. The hash is computed on the output file. The memory image is then ready for [[Volatility-3-Tool]] or [[MemProcFS]].

### Read methods

The WinPmem README states that the tool offers three independent reading methods. At least one is expected to work even when kernel-mode rootkits are present. One documented method is MmMapIoSpace, selected with the `-1` option in earlier command forms.

### Driver model

The mini executables contain both 32-bit and 64-bit drivers and load the correct one automatically. The signed binaries have write support disabled, which is an important safety property. Experimental write support exists in source builds but must never be used on evidence.

### Output format

The mini executables produce raw images only. Earlier AFF4-based imagers may not be updated to the new driver. Raw output is preferred because all major memory-analysis tools accept it.

### Limitations in the driver interface

The WinPmem README notes that reading physical addresses above half the maximum unsigned 64-bit value can fail with `STATUS_INVALID_PARAMETER`. This is unlikely with current RAM sizes but is documented.

---

## 3. Forensic analysis: evidence, artifacts, and interpretation

### Observable evidence

The output is a raw memory image. Analysis tools derive processes, network state, and other artifacts from it. The acquisition tool itself provides little context beyond the image and any console messages.

### Recovery mechanisms

Recovery of artifacts happens in the analysis tool, not in WinPmem. WinPmem's role is to preserve bytes. Different read methods can produce slightly different images because memory changes during acquisition.

### Supported conclusions

Reasonable conclusions include:

- A memory image was created at a recorded time with a recorded tool and method.
- The image hash matches the value recorded at acquisition.
- A raw dump of a given size was produced.

### Unsupported conclusions

An acquisition tool cannot prove:

- That the image contains every byte of physical memory.
- That the system state was unchanged during acquisition.
- That artifacts derived later reflect a specific user action.

### Alternative explanations and reliability

Gaps in memory can result from acquisition limits, hardware behavior, or anti-forensic techniques. A failed read method does not prove tampering. State alternatives in reports.

### Correlation

Correlate acquisition time with system logs in `08-Log-Analysis/` and with network evidence in `07-Network-Forensics/`. Compare memory-derived processes with disk artifacts in [[Autopsy]].

---

## 4. Practical implementation: installation, interface, and commands

### Installation and dependencies

Typical steps:

1. Obtain the executable from the official Velocidex WinPmem repository.
2. Verify any published checksum before use.
3. Copy the executable to an authorized test or incident system.
4. Run from an elevated command prompt where required.
5. Write the image to external storage or a separate volume.

Dependencies are minimal because the mini executables are self-contained.

### Interface

WinPmem is command-line driven. Running the executable without arguments prints a short manual. The user supplies an output path and optional method flags.

### Command-line options

Documented examples from the WinPmem README include:

| Invocation | Purpose |
|---|---|
| `winpmem_mini_x64.exe` | Print usage or short manual |
| `winpmem_mini_x64.exe physmem.raw` | Acquire a raw image with the default method |
| `winpmem.exe -1 myimage.raw` | Use the MmMapIoSpace method explicitly |

Other options may exist in specific builds. Confirm with the executable's help output on the target version. Do not assume that a flag is available in every release.

### Practical example: acquiring a raw memory image

Objective: acquire a raw memory dump from an authorized Windows lab system.

Prerequisites: a WinPmem mini executable, administrative privileges, and external storage with enough free space.

```bat
REM Purpose: acquire a raw memory dump with the default method.
REM Install: copy winpmem_mini_x64.exe from the official repository.
REM Syntax: winpmem_mini_x64.exe <output file>
REM Privileges: run from an elevated command prompt.
winpmem_mini_x64.exe C:\acquisition\physmem.raw

REM Purpose: print the built-in usage information.
winpmem_mini_x64.exe
```

The first command writes the raw image. The second prints the short manual. The driver unloads automatically after acquisition according to the README.

#### Example input

An authorized Windows 10 x64 lab system and an external storage path `C:\acquisition\physmem.raw`.

#### Expected output (illustrative, NOT_TESTED)

```text
WinPmem - Physical Memory Acquisition
Writing physical memory to C:\acquisition\physmem.raw
Acquisition complete.
Driver unloaded.
```

Console text varies by build. Treat this as illustrative and never report it as a captured transcript.

#### Output interpretation

Observation: the tool reports completion and driver unloading. Interpretation: a raw image was written. Unsupported conclusion: the image contains all physical memory or is suitable for every analysis plugin.

#### Common errors

- Access denied: the process is not elevated or driver loading is blocked.
- Insufficient space: the output volume cannot hold the image.
- Driver signature blocked: the host policy prevents loading.
- Read method fails: try another documented method after recording the failure.

#### Troubleshooting

Confirm administrative privileges. Check free space. Record the exact console output. Hash the image after acquisition and verify it before analysis.

---

## 5. Advanced usage: alternatives and correlation

### Free Windows alternatives

Commonly used free alternatives include Magnet RAM Capture, Belkasoft Live RAM Capturer, and DumpIt. Each produces a raw dump with a different driver or API approach. FTK Imager can also capture memory on Windows. An examiner should test alternatives in a lab and document which method was used.

### Linux acquisition

Linpmem is the Linux counterpart in the Velocidex project. [[LiME]] is a widely used loadable kernel module for Linux memory acquisition. AVML is another Linux acquisition tool. Each requires privileges and produces a raw dump.

### Choosing a method

Method choice depends on operating system, privileges, driver policy, and the tools available. The guiding rules are minimal alteration, documented method, immediate hashing, and compatibility with the analysis tool.

### Large memory and fast acquisition

Large memory images require fast external storage. Acquisition time increases with RAM size and affects how much state changes during capture. Record start and end times.

### Anti-forensic indicators

Rootkits can interfere with memory reads. WinPmem's multiple methods are designed to improve resilience. A failure is a lead, not proof of tampering. Correlate with disk and network evidence.

---

## Evidence-integrity considerations

- Acquire only with authorization and in a documented order of volatility.
- Record evidence identifier, source, collector, date, time, timezone, acquisition method, tool name and version, hash algorithm and value, verification status, storage location, transfer history, and examination history.
- Record the exact executable, command line, and read method used.
- Hash the image immediately after acquisition and verify before analysis.
- Keep the acquisition tool, raw image, working copy, and analytical output separate.
- Never enable experimental write support on evidence.
- A matching hash supports integrity. It does not establish authenticity or prove complete capture.

---

## Limitations

- Acquisition alters the target system.
- Driver loading can be blocked by host policy.
- Raw images are large and slow to write.
- Some builds have documented address-range limits.
- Alternatives differ in output format and reliability.
- Analysis requires a separate tool such as [[Volatility-3-Tool]].

---

## Tool selection and comparative context

WinPmem is one of several memory acquisition tools. The right choice depends on the operating system, privileges, driver policy, and the analysis tool that will consume the image.

| Need | Better fit | Reason |
|---|---|---|
| Open Windows acquisition with documented methods | WinPmem | Self-contained executable with raw output |
| Free Windows alternative with simple workflow | Magnet RAM Capture or Belkasoft Live RAM Capturer | Vendor-supported free tools |
| Linux acquisition via kernel module | [[LiME]] | Build for the exact running kernel |
| Alternative Linux acquisition | Linpmem or AVML | Different kernel and privilege requirements |
| Analysis of the resulting image | [[Volatility-3-Tool]] | Acquisition tools do not analyze memory |

WinPmem is attractive because it is open source, self-contained, and produces raw images that all major analysis frameworks accept. The three documented read methods give an examiner options when one method fails. The signed binaries disable write support, which is an important safety property.

Licensing is simple because the tool is Apache 2.0. The practical cost is that driver loading can be blocked by host security policy. Verify the executable's behavior in an authorized lab before an incident.

A common mistake is treating the acquisition console message as proof of a complete image. The tool reports that it wrote a file. Completeness is a separate question that depends on hardware and kernel behavior. Hash the image immediately and record the method.

Another mistake is enabling experimental write support. Signed binaries have it disabled. Source builds can enable it, but this must never be used on evidence.

---

## Additional worked example: documenting a method choice

Objective: acquire memory using a specific read method and record enough detail for reproducible analysis.

Prerequisites: an authorized Windows lab system, a WinPmem executable, external storage, and elevated privileges.

Procedure:

1. Record the system time and timezone before acquisition.
2. Confirm free space on the destination volume.
3. Run the executable without arguments to capture the built-in usage text.
4. Acquire with the documented default method.
5. If the default fails, repeat on the same authorized system with the documented explicit method.
6. Hash the image and save the console output.

```bat
REM Purpose: capture built-in usage information for the case record.
winpmem_mini_x64.exe > C:\acquisition\winpmem_usage.txt

REM Purpose: acquire a raw image with the default method.
winpmem_mini_x64.exe C:\acquisition\physmem.raw

REM Purpose: compute a hash with a standard Windows utility.
certutil -hashfile C:\acquisition\physmem.raw SHA256
```

The first command saves the usage text. The second acquires memory. The third computes a hash. The explicit method form is documented in the project README and should be used only after confirming the correct flag on the target build.

#### Example input

An authorized Windows 10 x64 lab system with an external destination volume and a WinPmem mini executable.

#### Expected output (illustrative, NOT_TESTED)

```text
WinPmem - Physical Memory Acquisition
Writing physical memory to C:\acquisition\physmem.raw
Acquisition complete.
Driver unloaded.
```

This text is illustrative. Console messages vary by build.

#### Output interpretation

Observation: a file was written and the driver unloaded. Interpretation: an image exists for analysis. Unsupported conclusion: every physical page was captured or the image is authentic.

#### Error handling

If acquisition fails, record the error before trying another method. If the destination fills, stop and use a larger volume. If driver loading is blocked, record the policy and do not bypass it on evidence systems.

---

## Reporting and documentation checklist

Record the following for each memory acquisition.

- The system identity, operating system, and kernel or build number.
- The collector, date, time, and timezone.
- The exact executable name and source repository.
- The tool version and any published checksum.
- The command line and read method used.
- The destination path and storage location.
- The image hash algorithm and value.
- The order-of-volatility decision and why memory was collected.
- Any error messages and method changes.
- The analysis tool that will receive the image.

This record connects the raw image to a defensible acquisition event.

---

## Common workflow sequence

A memory acquisition follows a fixed order. Confirm authorization. Decide where memory fits in the order of volatility. Prepare external storage. Record system identity and time. Run the acquisition tool. Hash the image immediately. Verify the hash before analysis. Document the method. Hand the image to the analysis stage.

Imaging memory changes the system. The report should state that acquisition occurred and when. It should not claim that the captured state represents the system before acquisition.

Method selection deserves a note in the report. WinPmem offers multiple read methods because some fail under specific conditions. If the default method was used, say so. If an explicit method was chosen after a failure, record both attempts with their times. A change of method can change which physical pages are captured, and that matters when the examiner is comparing artifacts across images.

Alternatives are not interchangeable. Magnet RAM Capture, Belkasoft Live RAM Capturer, DumpIt, and FTK Imager use different drivers and access paths. A tool that works on one system may fail on another. Validate the chosen tool on an authorized lab system that matches the target operating system where possible. Keep a record of the validation so that the method choice is defensible.

Finally, remember that acquisition is only the first half of memory forensics. A raw image has little meaning until a framework reconstructs structures from it. Use [[Volatility-3-Tool]] or [[MemProcFS]] for that work, and preserve the original image so that new methods can be applied later.

---

## Extended discussion: acquisition method as a documented decision

Memory acquisition is not a neutral copy. The method used determines which pages can be read and how much the target system changes. That is why the method belongs in the case record, not just in the analyst's memory.

WinPmem's multiple read methods exist because no single approach works in every situation. Kernel-mode rootkits can interfere with one path while leaving another usable. A method that fails on one system may succeed on another. An examiner should try the documented default first, record the result, and only then change method. Each attempt belongs in the log.

The signed binaries disable write support. This is a deliberate safety choice. Source builds can enable experimental write capability for learning about rootkit behavior, but that capability must never be used on evidence. Its presence in documentation is a reason for caution, not an invitation.

Alternatives such as Magnet RAM Capture and Belkasoft Live RAM Capturer may be simpler for some responders. They are still acquisition tools with their own drivers and their own effects on the system. A laboratory should validate its chosen tools before an incident, using a disposable system that matches the target operating system.

Finally, the image must be hashed immediately after acquisition. A hash computed minutes later could describe a file that was moved, copied, or modified. The acquisition log, the hash, and the image form one record. Keep them together.

---

## Related notes

- [[Rekall-Historical]] — discontinued project where WinPmem began.
- [[Volatility-3-Tool]] — primary analysis platform for raw dumps.
- [[MemProcFS]] — alternative analysis tool.
- [[LiME]] — Linux acquisition module.
- [[Memory-Acquisition-Workflow]] — acquisition principles and order of volatility.
- [[Evidence-Integrity]] — governing rules for acquisition records.

For topics outside this domain, use path text: `03-Network-Security/`, `06-Operating-System-Security/`, `08-Log-Analysis/`.

---

## References

- [Velocidex WinPmem repository](https://github.com/Velocidex/WinPmem) — Velocidex and contributors. Apache 2.0. Accessed 2026-11-27.
- [Velocidex Linpmem repository](https://github.com/Velocidex/Linpmem) — Velocidex and contributors. Accessed 2026-11-27.
- [Google Rekall repository](https://github.com/google/rekall) — Rekall contributors. Archived 2020-10-18. Historical context. Accessed 2026-11-27.
- [Volatility 3 Documentation](https://volatility3.readthedocs.io/en/latest/) — Volatility Foundation. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
