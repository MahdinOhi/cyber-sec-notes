---
title: AVML and DumpIt
aliases:
  - AVML
  - DumpIt
  - Acquire Volatile Memory for Linux
tags:
  - digital-forensics
  - memory-forensics
  - forensics-tools
  - acquisition
type: tool
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Memory Acquisition Tools
difficulty: intermediate
---

# AVML and DumpIt

> [!info]+ Key idea
>
> AVML is a maintained, open-source Linux memory imager that writes LiME-format images and can stream them to remote storage. DumpIt is a historical Windows raw-memory tool whose current availability and maintenance could not be verified; treat it as a legacy tool and prefer a maintained imager for new work.

This note follows the five depth levels used in the digital forensics vault. AVML facts come from the official Microsoft repository and were checked during research. DumpIt facts are presented with explicit uncertainty because the original vendor site no longer serves a product page. Output shown is illustrative. Code validation is `NOT_TESTED` because nothing was executed while writing. Practice only on authorized laboratory systems.

> [!warning]+ Acquisition changes the running system
>
> Memory acquisition requires privilege and reads through kernel interfaces. It can change system state and can fail on locked-down kernels. Record the time, method, tool version, source, and hash. Do not acquire memory from a system without explicit permission.

---

## 1. Fundamentals: Definition, Purpose, and Status

### 1.1 What these tools do

A memory acquisition tool copies random access memory to a file. The file is a snapshot of physical memory at the moment of capture. It is not a disk image and not a logical file copy. Analysis of the snapshot happens later in a tool such as [[Volatility-3]].

AVML stands for Acquire Volatile Memory for Linux. The official repository describes it as a portable volatile memory acquisition tool for Linux, written in Rust, and intended to be deployed as a static binary. It does not need on-target compilation or operating system fingerprinting. DumpIt is the common name of a Windows memory acquisition executable historically associated with Matthieu Suiche and the MoonSols project. This note labels DumpIt as historical because current maintenance and official distribution could not be verified.

### 1.2 Why memory acquisition matters

Memory holds state that storage does not. Running processes, network connections, injected code, command history, and decryption keys may exist only in random access memory. [[Order-of-Volatility]] places memory near the top of the collection priority list. If the system is powered off before capture, that state is lost.

The choice of acquisition tool affects what can later be analyzed. A tool that reads physical memory through a kernel interface may include ranges that a user-space API omits. A tool that compresses or transforms the output changes the file format and the analysis workflow. The examiner documents the method because the analysis tool depends on image characteristics.

### 1.3 Key terminology

- Volatile memory: storage that loses content when power is removed.
- Physical memory: the addressable random access memory of the machine.
- Raw image: a byte-for-byte file of the captured memory.
- LiME format: the output format of the Linux Memory Extractor tool, which AVML uses when compression is not selected.
- Static binary: an executable that carries its dependencies and needs no installed runtime on the target.
- Kernel lockdown: a kernel security feature that restricts privileged access to kernel memory.
- Privilege: the administrative right needed to read physical memory.

### 1.4 Platform and license comparison

| Property | AVML | DumpIt |
|---|---|---|
| Target operating system | Linux | Windows, historically |
| Implementation language | Rust | Not verified from official source |
| Distribution | Static binary releases, source repository | Historical single executable, current source unverified |
| License | MIT license shown in the official repository | Not verified |
| Output | LiME format when uncompressed, compressed variant, raw conversion | Raw memory dump, historically |
| Current maintenance | Repository active with recent commits and tested distribution matrix | Not verified; treat as historical |
| Driver requirement | Uses kernel interfaces, no on-target compilation | Historically required administrator privilege and a driver or privileged interface |

The AVML column is verified from the official repository. The DumpIt column is a cautious summary and must not be treated as a verified specification.

### 1.5 AVML release support

The official README states that release builds are produced for x86-64, AArch64, ARMv7 little-endian hard-float, and legacy ARMv6-compatible big-endian systems. It states that ARMv7 acquisition currently assumes 4096-byte memory pages. The tested distribution matrix covers multiple Ubuntu, CentOS, Red Hat Enterprise Linux, Debian, Oracle Linux, CBL-Mariner, Azure Linux, SUSE Linux Enterprise Server, and AlmaLinux versions. The exact list changes over time, so the examiner reads the current repository before relying on a specific distribution.

### 1.6 DumpIt status statement

The official-looking vendor domain associated with DumpIt redirected to a domain parking page during research. No current product page, license text, or maintenance record was verified. Public materials describe DumpIt as a Windows memory acquisition utility, but this note does not assert a specific version, hash, or behavior as verified fact.

> [!important]+ Tool status
>
> Use AVML for Linux work when its requirements are met. For Windows work, prefer a maintained tool such as WinPmem or another current imager. If an existing case used DumpIt, document the exact executable hash and version string found in the evidence. See [[WinPmem-and-Alternatives]] for maintained alternatives.

---

## 2. Technical Internals: Sources, Formats, and Privileges

### 2.1 AVML acquisition pipeline

The README lists three memory sources: `/dev/crash`, `/proc/kcore`, and `/dev/mem`. Before producing output, AVML validates the source's memory ranges and reads its first chunk, up to 16 MiB. If no source is specified, it tries `/proc/kcore`, then `/dev/crash`, then `/dev/mem` until validation succeeds. The selected source handle and buffered chunk are retained for acquisition. A later read or write failure ends acquisition. The tool does not switch sources after validation.

This design has two forensic consequences. First, the source actually used must be identified in the record. Second, a failure does not silently fall back to a different source mid-image. An examiner who passes `--source` overrides the automatic order and must record that choice.

```mermaid
flowchart TD
  A["Start AVML acquire"] --> B["Validate memory ranges"]
  B --> C["Try proc kcore then dev crash then dev mem"]
  C --> D["Read first chunk up to 16 MiB"]
  D --> E{"Validation succeeded"}
  E -->|No| F["Fail and report"]
  E -->|Yes| G["Retain selected source"]
  G --> H["Stream memory to output"]
  H --> I["Write LiME or compressed format"]
  I --> J["Hash and record outside AVML"]
```

The diagram shows that validation happens before output. Nothing is written from an unvalidated source. The final hash step is performed by the examiner with a separate tool, because AVML does not present itself as an evidence management system.

### 2.2 Output safety rules

The README states that local acquisition and conversion outputs must not already exist. AVML creates them exclusively and refuses existing files, hard links, and destination symlinks. On Unix, only `/dev/null` and `/dev/stdout` are opened for writing without creation or truncation. A failed acquisition can leave a partial local output. The examiner uses a new path or removes that file before retrying.

These rules protect evidence integrity. They prevent accidental overwrite of a previous image. A partial output must never be treated as a complete snapshot. Hash the file only after a successful completion, and record the failure path if it occurs.

### 2.3 AVML formats

When compression is not used, AVML uses the LiME output format. The README states that optional page-level compression uses Snappy. The `convert` subcommand converts between AVML, LiME, and raw formats. The README gives an example that converts an AVML-compressed image to an uncompressed one and another that compresses an uncompressed LiME image with `--source-format lime --format lime_compressed`.

A compressed image is a derived representation. The examiner records the format in the acquisition note and confirms that the analysis tool accepts it. If compatibility is uncertain, convert a working copy to raw and hash the result. Do not convert the only copy of the evidence.

### 2.4 Subcommands and build features

The README lists four subcommands. `acquire` snapshots memory to a local file and optionally uploads it. `convert` converts between AVML, LiME, and raw formats. `upload` uploads an already-acquired file by HTTP PUT or Azure Block Blob. `stream` sends a snapshot directly to remote storage without a local file. Each subcommand is gated by a Cargo feature, and a minimal acquire-only binary can be built with `cargo build --release --no-default-features`.

Feature gating matters in labs with strict supply-chain rules. A smaller binary has a smaller attack surface. The examiner records which build was used.

### 2.5 Privilege and kernel restrictions

The README states that if the kernel feature kernel lockdown is enabled, AVML cannot acquire memory. Kernel lockdown restricts access to kernel memory from user space even for privileged processes. No workaround is described here. A locked-down host may need a different collection method, such as a hypervisor-level snapshot, subject to authorization.

AVML needs enough privilege to open the selected source. It does not need on-target compilation. Running it as root is typical on a Linux lab system, but the exact privilege depends on source permissions. The examiner records the account and the source used.

### 2.6 DumpIt internals, with uncertainty

Public descriptions of DumpIt present it as a single Windows executable that writes a raw memory dump and requires administrator privileges. Some accounts describe a driver or privileged physical memory interface. These statements could not be verified from an official source during research. They are included only as historical context. Do not rely on them for a report. If DumpIt appears in legacy documentation, verify the exact executable by hash and test behavior in an isolated, authorized virtual machine before any case use.

### 2.7 Installation and build

Prebuilt AVML releases are published in the project repository. Building from source requires Rust and a musl target for a static binary. The README gives an Ubuntu example using `musl-dev`, `musl-tools`, and `musl`, then rustup, then the x86_64 musl target.

```bash
# Illustrative build sequence from the official README. NOT_TESTED.
sudo apt-get install musl-dev musl-tools musl
curl https://sh.rustup.rs -sSf | sh -s -- -y
rustup target add x86_64-unknown-linux-musl
cargo build --release --target x86_64-unknown-linux-musl

# Minimal acquire-only build.
cargo build --release --target x86_64-unknown-linux-musl --no-default-features
```

Explanation. The first line installs musl libraries. The second installs Rust through rustup. The third adds the static target. The fourth builds a full-featured binary. The fifth builds only the acquire capability. Record the resulting binary hash and the tool version.

---

## 3. Forensic Analysis: Observation and Interpretation

### 3.1 Separating layers

> [!note]+ Observation and interpretation
>
> Observation: AVML completed and produced `snapshot.lime` of a recorded size; an independent SHA-256 value was written to the case manifest. Interpretation: the file is a snapshot produced by that binary from that source at that time. Unsupported conclusion: the snapshot contains every byte of physical memory or proves what a user did. Hardware and kernel behavior limit both claims.

### 3.2 Observable evidence

The examiner can observe the tool version, the selected source, the command line, the output format, the output file size, the hash, the start and end times, and any error text. AVML's validation behavior means the source is a meaningful observation. A run that selected `/proc/kcore` is not equivalent to one that selected `/dev/mem`.

### 3.3 Supported conclusions

A successful acquisition supports a statement that a tool captured a memory image at a recorded time. A matching hash supports integrity of the file after capture. A raw image accepted by [[Volatility-3]] supports later analysis of structures present in the snapshot. Each conclusion names the tool and the method.

### 3.4 Unsupported conclusions

An image does not prove completeness. Some physical ranges may be unavailable. Kernel lockdown may have blocked acquisition entirely. A tool that fails to capture does not prove that memory was empty. A hash does not prove authenticity. A DumpIt historical dump does not prove that the executable was trustworthy unless its hash is known from a reliable record.

### 3.5 Alternative explanations

A missing process in an image may mean the process ended before capture, the tool could not read that range, or the analysis tool lacks the correct symbol table. A small image may reflect compression, a partial output left by a failed run, or a highly compressed source. The examiner lists alternatives before drawing a conclusion. See [[Memory-Forensic-Limitations]].

### 3.6 Correlation

Memory findings become stronger when correlated with disk and network evidence. A process list can be compared with executable files on disk. Network connections in memory can be compared with [[Full-Packet-Capture]] or firewall logs. Command history can be compared with [[DNS-Logs]]. [[Event-Correlation]] describes the general method. All sources must be placed on a common timezone.

---

## 4. Practical Implementation: Authorized Lab Workflows

### 4.1 AVML local acquisition

Objective. Capture memory from a disposable Linux virtual machine to a local LiME-format file, then hash it independently.

Prerequisites. An authorized Linux VM, a prebuilt AVML binary with a recorded hash, root access, and a separate directory for output. Confirm that kernel lockdown is not active.

```bash
# Confirm the binary and record its version where supported.
sha256sum ./avml
./avml --help

# Capture an uncompressed LiME-format image.
sudo ./avml acquire output.lime

# Capture with Snappy compression.
sudo ./avml acquire --compress output.lime.compressed

# Independently hash the result after successful completion.
sha256sum output.lime
```

Explanation. The first commands establish the tool identity. `acquire output.lime` writes an uncompressed image in LiME format. `--compress` produces the compressed variant. The final `sha256sum` is an independent integrity record. The output path must not already exist, according to the README.

Expected output. AVML reports progress and completes. No captured output is reproduced here. Interpretation: completion and a hash record support integrity, not completeness.

Error handling. If acquisition fails, a partial file may remain. Use a new path or remove the partial file in the lab before retrying. Record the failure.

### 4.2 AVML streaming without local disk

The README describes `stream` for hosts where writing a snapshot locally is undesirable. Two documented destinations are Azure Block Blob Storage and a remote TCP listener.

```text
# On the collector host.
nc -l 9000 > snapshot.lime

# On the target host.
avml stream tcp collector.example.com:9000
```

The code block uses the `text` tag because it shows a paired procedure across two hosts rather than a single executable script. Explanation. The collector listens on TCP port 9000 and writes incoming bytes to a file. The target streams the snapshot to that listener. The README warns that this path has no TLS. Pair it with an SSH tunnel or stunnel when confidentiality and integrity are needed. Record the collector's hash of the received file.

### 4.3 Conversion and upload

```bash
# Decompress an AVML-compressed image.
avml convert ./compressed.lime ./uncompressed.lime

# Compress an uncompressed LiME image.
avml convert --source-format lime --format lime_compressed ./uncompressed.lime ./compressed.lime

# Upload an existing snapshot by HTTP PUT.
avml upload put ./output.lime https://collector.example.invalid/snapshot.lime
```

Explanation. The first command produces an uncompressed image for tool compatibility. The second produces a compressed LiME image. The third uploads a previously captured file. The URL is illustrative and not a real service. Each operation creates or transfers a derived object, so hash the result and record the destination.

### 4.4 Azure upload pattern

The README shows a secure host generating a SAS URL with `az storage blob generate-sas`, then the target running `avml acquire --sas-url ${SAS_URL} --delete output.lime`. The `--delete` option removes the local file after upload. For forensic work, think carefully before using it. Deleting the local copy removes the only locally verifiable object. Prefer keeping a local copy when storage permits, or verify the uploaded object independently.

### 4.5 DumpIt safe lab use

Because current availability and behavior are unverified, no command syntax is asserted here. If a legacy DumpIt executable is available in an isolated lab, the safe approach is:

1. Record the executable's SHA-256 hash and any version string it prints.
2. Run it only on a disposable authorized Windows virtual machine.
3. Capture the resulting raw file to a separate directory.
4. Hash the file with an independent tool.
5. Attempt to load the image in [[Volatility-3]] using an appropriate symbol table.
6. Document that the tool is historical and that its internal method was not verified.

Do not use an unverified executable on production evidence. Some legacy memory tools trigger antivirus heuristics because of their privileged access. That is an observation about compatibility, not proof of malice.

### 4.6 Illustrative record

The following is an illustrative record, not captured output.

```text
Tool: avml
Version: <from binary>
Source selected: /proc/kcore
Command: avml acquire output.lime
Output: output.lime
SHA256: <computed independently>
Start and end times: <recorded with timezone>
Kernel lockdown: not active
```

Interpretation. These are the fields needed for a defensible acquisition record. A real report quotes actual values.

---

## 5. Advanced: Automation, Correlation, and Limits

### 5.1 Automation with explicit parameters

Use `--source` in automation so the selected source is deterministic. Capture the command line and standard error into the case record. Always verify the output with an independent hash. A silent partial output is a known risk after failure, and automation can hide it unless the exit status is checked.

### 5.2 Remote acquisition and chain of custody

Streaming reduces local storage needs but moves the evidence across a network. Record both endpoints, the transfer time, the transport protection, and a hash computed at the destination. A TCP stream without TLS is not authenticated. In an investigation, unencrypted transport can create doubt about integrity. An SSH tunnel or stunnel is preferable when policy allows.

### 5.3 Large-scale and multi-host collection

AVML's static binary makes it suitable for many Linux hosts. A minimal acquire-only build reduces dependencies. For fleet collection, plan destination capacity, naming conventions, and hashing before deployment. Each image needs a unique evidence identifier that links back to the host and the operator.

### 5.4 Correlation with other sources

Memory images answer different questions from disk images. A process tree in memory can be compared with a process creation event in a Windows log. A network connection object can be compared with [[Suricata]] alerts or [[Zeek]] logs. Injected code indicators can be compared with file system artifacts. See [[Network-Connection-Analysis]] and [[Code-Injection-Indicators]]. Every comparison must account for timezones and clock drift.

### 5.5 Anti-forensic considerations

An attacker with privilege may hide processes, unload modules, or tamper with memory before acquisition. A snapshot taken after such action will not show them. Absence of an artifact is weak evidence. The examiner states what the tool could observe and what it could not. [[Anti-Forensic-Concepts]] in the disk module collects related indicators.

### 5.6 Handling legacy tools

When a historical tool appears in an old case, preserve the executable, record its hash, and describe the uncertainty. Do not assume that a named tool behaves as current documentation says. If the original vendor site is gone, state that explicitly. Compare the legacy output with a modern reacquisition only when the system still exists and authorization covers it. A new image is a separate object, not a correction of the old one.

### 5.7 Limitations summary

- AVML cannot acquire when kernel lockdown is enabled, according to the README.
- AVML does not switch memory sources after validation; a later failure ends acquisition.
- A failed acquisition can leave a partial local output.
- Compression changes the format; confirm analysis tool compatibility.
- The ARMv7 build assumes 4096-byte pages.
- AVML does not manage evidence metadata or chain of custody.
- DumpIt current status, license, platform support, and behavior are unverified here.
- No memory image proves completeness or human action by itself.

> [!important]+ Reporting rule
>
> Name the tool, version, executable hash, target operating system, selected source, command line, output format, start and end times with timezone, output hash, and verification result. State uncertainty about legacy tools explicitly.

---

## References

- [AVML repository README](https://github.com/microsoft/avml) — Microsoft. Accessed 2026-11-27.
- [AVML license](https://github.com/microsoft/avml/blob/main/LICENSE) — Microsoft. MIT license shown in repository metadata. Accessed 2026-11-27.
- [kernel_lockdown manual page](https://man7.org/linux/man-pages/man7/kernel_lockdown.7.html) — Linux man-pages project. Accessed 2026-11-27.
- [LiME repository](https://github.com/504ensicsLabs/LiME) — 504ensicsLabs. Referenced by the AVML README as its output format basis. Accessed 2026-11-27.
- [Volatility 3 documentation](https://volatility3.readthedocs.io/en/latest/) — Volatility Foundation. Accessed 2026-11-27.
- [Velocidex WinPmem repository](https://github.com/Velocidex/WinPmem) — Velocidex. Accessed 2026-11-27.
- [SWGDE 17-F-002-2.1 Best Practices for Computer Forensic Acquisitions](https://www.nist.gov/osac/standards-library/swgde-17-f-002-21) — SWGDE, OSAC Registry. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
- [MoonSols historical domain](https://www.moonsols.com/) — Domain redirected to a parking page during research. DumpIt support unverified. Accessed 2026-11-27.
