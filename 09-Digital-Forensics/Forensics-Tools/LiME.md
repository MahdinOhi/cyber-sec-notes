---
title: LiME
aliases:
  - Linux Memory Extractor
  - LiME Module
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
difficulty: advanced
---

# LiME

> [!info]+ Key idea
>
> LiME, the Linux Memory Extractor, is a current open-source loadable kernel module that captures physical memory on Linux to a local file or over a network connection. It produces raw or LiME-format dumps used by [[Volatility-3-Tool]] and other analysis platforms.

This note follows five depth levels: fundamentals, technical internals, forensic analysis, practical implementation, and advanced usage. Outputs shown are illustrative. Code validation is NOT_TESTED because no commands were executed during writing.

> [!warning]+ Kernel modules alter the system
>
> Loading LiME inserts kernel code into the running system. This changes memory and can trigger security controls. Use it only on authorized systems and record the exact command, time, and kernel version. Practice in a disposable lab.

---

## 1. Fundamentals: definition, purpose, and terminology

### Tool overview

LiME is a Linux Memory Extractor developed by 504ensics Labs. It is a loadable kernel module, often abbreviated LKM, that reads physical memory and writes it to a file or a TCP stream. It is distributed as open source and remains a standard Linux acquisition tool.

LiME is current, not historical. It is an acquisition tool only. Analysis is performed with [[Volatility-3-Tool]], [[MemProcFS]], or another memory framework.

### Purpose and why it exists

Linux memory acquisition is difficult because physical memory is not exposed as a simple file in all configurations. LiME exists to provide a controlled kernel-level read path. It supports local output and network output, which is useful when local storage is unavailable or undesirable.

Typical uses include:

- Acquiring physical memory from a Linux system under authorization.
- Writing dumps to external media or streaming to a collection host.
- Producing raw dumps for Volatility 3 analysis.
- Training in a disposable Linux virtual machine.

### Importance in cybersecurity

Linux systems are common in servers and cloud environments. A reliable acquisition method for Linux memory is essential for incident response. LiME is widely referenced because it is small, open source, and produces compatible output.

### Supported operating systems

LiME targets Linux. It must be compiled for the exact kernel of the target system. Kernel headers matching the running kernel are required. Distribution kernels with unusual configurations may need adjustments.

### Supported evidence formats

| Format | Description |
|---|---|
| `raw` | Plain physical memory bytes with no header |
| `lime` | Memory bytes with a LiME header that records address ranges |
| `padded` | Memory with zero-filled gaps to preserve address alignment |

The LiME format is useful because its header describes which physical address ranges are present. Raw dumps are simpler and widely accepted.

### Current status and licensing

LiME is maintained open-source software from the 504ensics Labs project. The official repository is authoritative for version and build instructions.

### Key terminology

- Loadable kernel module: code that can be inserted into a running kernel.
- Physical memory: the actual random access memory address space.
- Kernel headers: development files needed to build a module for a kernel.
- TCP stream: a network connection used to send the dump to a collector.
- Header: metadata prefix in LiME format that records memory ranges.
- Magic value: a fixed byte pattern that identifies the LiME format.

---

## 2. Technical internals: architecture and data structures

### Module architecture

LiME runs in kernel space. After insertion, it reads physical pages and writes them to the configured destination. The write path can be a local file or a network socket. The module records which address ranges it read.

```mermaid
flowchart TD
  A["Build LiME for target kernel"] --> B["Insert module with parameters"]
  B --> C["Read physical memory pages"]
  C --> D{"Output format"}
  D -->|raw| E["Write plain bytes"]
  D -->|lime| F["Write LiME header then bytes"]
  D -->|padded| G["Write bytes with zero filled gaps"]
  E --> H["Local file or TCP collector"]
  F --> H
  G --> H
  H --> I["Hash the received dump"]
```

The diagram shows the build and insertion path, the format choice, and the output destination. Hashing happens after the dump is complete. The module should be removed after acquisition.

### LiME header structure

The LiME format begins with a header that contains a magic value, a version field, and start and end addresses for a memory range. Multiple headers can appear when memory is not contiguous. The magic value identifies the format. Tools that understand LiME can reconstruct address mapping from these headers.

### Local and network output

For local output, the `path` parameter names a file. For network output, the `path` parameter specifies a TCP destination. A collector process on another host receives the stream and writes it to a file. Network acquisition avoids writing large dumps to the target system.

### Build requirements

The module must be built against the target kernel's headers. Building on a different kernel version usually fails. This is the most common practical obstacle.

---

## 3. Forensic analysis: evidence, artifacts, and interpretation

### Observable evidence

The output is a memory dump. Its internal header, if LiME format, records address ranges. The dump is input to analysis tools that derive processes, network state, and other artifacts.

### Recovery mechanisms

LiME reads physical pages. Gaps can occur because not all physical addresses are accessible. The `padded` format preserves gaps as zero-filled regions so address alignment is maintained.

### Supported conclusions

Reasonable conclusions include:

- A memory dump was acquired at a recorded time on a recorded kernel.
- The dump has a recorded hash and size.
- The dump uses a specific format with specific address ranges.

### Unsupported conclusions

LiME output alone does not prove:

- That every physical page was captured.
- That system state was unchanged during acquisition.
- That artifacts derived later reflect a specific user action.

### Alternative explanations and reliability

Missing ranges can result from hardware mapping or module limitations. Kernel changes during acquisition can create inconsistencies. State alternatives and correlate with other evidence.

### Correlation

Correlate acquisition time with logs in `08-Log-Analysis/`. Compare memory-derived processes with disk artifacts in [[Autopsy]]. Compare network artifacts with captures in `07-Network-Forensics/`.

---

## 4. Practical implementation: installation, interface, and commands

### Installation and dependencies

Typical steps:

1. Clone the official LiME repository on a build host or the target.
2. Install kernel headers that exactly match the running target kernel.
3. Build the module with the provided makefile.
4. Confirm the resulting `.ko` file.
5. Prepare a destination file or a network collector.

Dependencies include `make`, a compiler, and matching kernel headers.

### Interface

LiME has no interactive interface. It is configured through module parameters passed at insertion time. The key parameters are `path` and `format`.

### Command-line options

Commonly documented parameters include:

| Parameter | Purpose |
|---|---|
| `path=<file>` | Write the dump to a local file |
| `path=tcp:<port>` | Stream the dump to a TCP collector in supported builds |
| `format=raw` | Produce a raw dump without a header |
| `format=lime` | Produce a LiME-format dump with headers |
| `format=padded` | Produce a dump with zero-filled gaps |

Parameter support varies by version. Confirm with the repository documentation before use.

### Practical example: local acquisition in LiME format

Objective: acquire a Linux memory image in LiME format on an authorized lab system.

Prerequisites: root privileges, a compiled module matching the running kernel, and a destination with sufficient space.

```bash
# Purpose: confirm the running kernel version before building.
uname -r

# Purpose: build the LiME module for the running kernel.
# Install: matching kernel headers and build tools are required.
make -C /path/to/lime/src

# Purpose: insert the module and acquire a LiME-format dump.
# Syntax: insmod <module> "path=<file> format=lime"
# Privileges: root is required.
insmod /path/to/lime/src/lime.ko "path=/mnt/acq/mem.lime format=lime"

# Purpose: remove the module after acquisition.
rmmod lime

# Purpose: hash the resulting dump.
sha256sum /mnt/acq/mem.lime
```

The first command records the kernel version. The second builds the module. The third inserts it and writes a dump. The fourth removes the module. The fifth hashes the output.

#### Example input

An authorized Linux lab host running a kernel for which matching headers and a compiled LiME module are available, with an external mount at `/mnt/acq`.

#### Expected output (illustrative, NOT_TESTED)

```text
LiME was successfully inserted.
Dump written to /mnt/acq/mem.lime
```

The exact messages vary by version and kernel. Treat this text as illustrative.

#### Output interpretation

Observation: the module inserted, a dump was written, and a hash was computed. Interpretation: a memory image exists for analysis. Unsupported conclusion: the image is complete or that no anti-forensic activity occurred.

#### Common errors

- Module build fails: kernel headers do not match the running kernel.
- Insert fails: the kernel forbids unsigned modules or the module was built for another version.
- Write fails: the destination is read-only or out of space.
- Empty dump: configuration or access issues prevented reading memory.

#### Troubleshooting

Confirm `uname -r` matches the headers used. Check `dmesg` for module errors after a failed insertion. Verify destination space and permissions. Hash every successful dump.

---

## 5. Advanced usage: network acquisition and correlation

### Network streaming

Streaming to a TCP collector avoids writing large dumps to the target. A collector listens on a chosen port and writes the stream to a file. The analyst must hash the received file and document both endpoints. Use an isolated network for this workflow.

### Cross-source correlation

LiME dumps feed [[Volatility-3-Tool]] plugins such as `linux.pslist`, `linux.pstree`, `linux.bash`, `linux.malfind`, `linux.ip.Addr`, and `linux.ip.Link`. Compare derived artifacts with disk evidence and logs.

### Large memory and performance

Large dumps take time and storage. Network streaming can be slower than local writes but reduces target modification. Record start and end times.

### Encrypted evidence and anti-forensics

Encrypted content appears as opaque bytes. Kernel-level anti-forensic techniques can interfere with reads. A partial dump is still useful but must be labeled as partial.

### Emerging techniques

LiME remains a standard Linux acquisition method. Alternatives such as AVML and Linpmem may fit different kernels or policies. Validate any tool on a disposable system before casework.

---

## Evidence-integrity considerations

- Acquire only under authorization and record the order-of-volatility decision.
- Record evidence identifier, source, collector, date, time, timezone, acquisition method, tool name and version, hash algorithm and value, verification status, storage location, transfer history, and examination history.
- Record the exact kernel version, module build, and insertion parameters.
- Hash the dump immediately and verify before analysis.
- Keep the module, raw dump, working copy, and analytical output separate.
- Do not write acquisition output to the evidence system unless necessary; prefer external or network output.
- A matching hash supports integrity. It does not establish authenticity or complete capture.

---

## Limitations

- Module must be built for the exact running kernel.
- Loading a module alters system state.
- Unsigned-module policies can block insertion.
- Some physical ranges may be unavailable.
- Network streaming requires a controlled collector.
- Analysis requires a separate framework.

---

## Tool selection and comparative context

LiME is a Linux memory acquisition tool with specific requirements. It is not the only option. Selection depends on kernel version, module policy, and output destination.

| Need | Better fit | Reason |
|---|---|---|
| Linux acquisition with address-range metadata | LiME | LiME format records memory ranges |
| Linux acquisition with a modular driver | Linpmem | Separate Velocidex project |
| Windows acquisition | [[WinPmem-and-Alternatives]] | Different operating system |
| Analysis of a Linux dump | [[Volatility-3-Tool]] | Verified Linux plugins |
| Alternative analysis view | [[MemProcFS]] | Virtual file system model |

LiME requires building a module for the exact running kernel. This is its greatest strength and its greatest obstacle. A module built against mismatched headers will fail to insert. Verify the kernel release before building.

Licensing is not a constraint. LiME is open source. The practical cost is the need for root privileges and matching build tools.

A common mistake is writing the dump to the target system's own storage. This changes the system and can overwrite evidence. Prefer external media or a network collector.

Another mistake is ignoring module policy. Some kernels refuse unsigned modules. Do not bypass security controls on evidence systems without authorization and documentation.

---

## Additional worked example: network acquisition to a collector

Objective: stream a memory dump from an authorized Linux lab host to a collector on another host.

Prerequisites: root privileges, a compiled LiME module, an isolated network, and a collector with sufficient storage.

Procedure:

1. Confirm the kernel release and record it.
2. Start a listener on the collector host and prepare an output file.
3. Insert the LiME module with a TCP destination in an authorized lab.
4. Wait for the transfer to complete.
5. Remove the module from the target.
6. Hash the received dump on the collector.

```bash
# On the collector host: receive the stream into a case file.
nc -l 4444 > /cases/case001/mem_network.lime

# On the target lab host: insert the module with a TCP destination.
insmod /path/to/lime.ko "path=tcp:4444 format=lime"

# After removal, hash the received dump on the collector.
sha256sum /cases/case001/mem_network.lime
```

The first command listens on an isolated collector. The second inserts the module with a network destination. The third hashes the received file. The exact TCP parameter format must be confirmed from the installed version's documentation.

#### Example input

An authorized Linux lab host, an isolated network, and a collector with enough free storage.

#### Expected output (illustrative, NOT_TESTED)

```text
Connection accepted from 192.0.2.10
Transfer complete
```

This text is illustrative. Real messages depend on the tools used.

#### Output interpretation

Observation: a dump was received and hashed. Interpretation: a memory image exists on the collector. Unsupported conclusion: the transfer was complete or unmodified. Compare size and hash with tool records.

#### Error handling

If the connection fails, confirm the collector is listening and the network is isolated. If the transfer stops early, treat the dump as partial. Record partial status in the report.

---

## Reporting and documentation checklist

Record the following for each LiME acquisition.

- The target kernel release and distribution.
- The collector, date, time, and timezone.
- The module source and build method.
- The insertion parameters including path and format.
- Whether output was local or networked.
- The collector endpoint where a network was used.
- The image hash algorithm and value.
- Module removal confirmation.
- Any partial or failed transfers.
- The analysis tool that will consume the image.

This record explains why the dump has a particular format and address coverage.

---

## Common workflow sequence

A LiME acquisition follows a fixed order. Confirm authorization. Record the kernel release. Build the module against matching headers. Prepare the destination. Insert the module with documented parameters. Confirm output. Remove the module. Hash the image. Verify before analysis.

The module changes kernel state. Report the acquisition as an event with a time and method. Do not present the resulting image as a perfect representation of the system before acquisition.

Format choice affects later analysis. A raw dump is the simplest input and is accepted by most frameworks. The LiME format adds headers that describe address ranges, which helps when memory is not contiguous. The padded format preserves alignment by filling gaps with zeros. An examiner who chooses LiME format should confirm that the analysis tool understands it, or convert a copy to raw while documenting the conversion.

Network acquisition has its own integrity concerns. The collector receives a stream, not a verified file. Hash the received file immediately and compare its size with the tool's report. Record the collector's identity and the network path. Use an isolated network so that memory content is not exposed to unintended listeners.

Kernel-level acquisition can encounter anti-forensic interference. A module may read a manipulated view of memory, or some ranges may be unavailable. A partial dump is still useful, but it must be labeled partial. State what could not be captured rather than implying a complete image.

A LiME dump is input, not a conclusion. The analysis stage decides what processes, connections, and artifacts can be reconstructed. Verified Linux plugins such as `linux.pslist`, `linux.pstree`, `linux.bash`, `linux.malfind`, `linux.ip.Addr`, and `linux.ip.Link` give a starting point. Compare derived artifacts with disk evidence in [[Autopsy]] and with logs in `08-Log-Analysis/`.

Kernel version alignment is worth repeating because it causes most failures. The module must be built against headers for the exact kernel release reported by `uname -r` on the target. A module built for a different release will usually fail to insert. Record the release string exactly, including any distribution suffix.

If insertion fails, read the kernel message buffer for the reason. Common causes include version mismatch, unsigned-module policy, and missing symbols. Each has a different response. Do not disable security controls on an evidence system without authorization and a recorded decision.

---

A successful acquisition should be followed by an immediate analysis readiness check. Confirm that the image size is plausible for the target's installed memory and that the chosen format can be read by the analysis tool. A dump that cannot be parsed is of little value, and discovering that late in an investigation is costly.

---

When several acquisitions are performed, keep each dump and its hash in a separate directory. Do not overwrite an earlier dump with a later one. The two images may differ because memory changed between attempts, and both can be useful when reconstructing the timeline of the acquisition.

---

## Related notes

- [[Volatility-3-Tool]] — analysis of Linux memory images with verified plugins.
- [[WinPmem-and-Alternatives]] — Windows acquisition tools and alternatives.
- [[Volatility-3-Tool]] — analysis of Linux memory images.
- [[MemProcFS]] — alternative analysis platform.
- [[Memory-Acquisition-Workflow]] — acquisition principles.
- [[Linux-Memory-Architecture]] — Linux memory structures.
- [[Evidence-Integrity]] — governing rules for acquisition.

For topics outside this domain, use path text: `06-Operating-System-Security/`, `08-Log-Analysis/`.

---

## References

- [LiME Linux Memory Extractor](https://github.com/504ensicsLabs/LiME) — 504ensics Labs. Accessed 2026-11-27.
- [LiME documentation](https://github.com/504ensicsLabs/LiME/blob/master/doc/README) — 504ensics Labs. Accessed 2026-11-27.
- [Volatility 3 Documentation](https://volatility3.readthedocs.io/en/latest/) — Volatility Foundation. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
