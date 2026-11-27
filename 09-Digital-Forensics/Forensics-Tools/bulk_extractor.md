---
title: bulk_extractor
aliases:
  - bulk extractor
  - BE
tags:
  - digital-forensics
  - forensics-tools
  - disk-forensics
  - feature-extraction
type: tool
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Disk and File System Tools
difficulty: advanced
---

# bulk_extractor

> [!info]+ Key idea
>
> bulk_extractor is a free, file-system-independent scanner that extracts structured features such as e-mail addresses, URLs, IP addresses, and keywords from raw byte streams, together with their offsets. It is current open-source software developed around the Naval Postgraduate School.

This note follows five depth levels: fundamentals, technical internals, forensic analysis, practical implementation, and advanced usage. Outputs shown are illustrative. Code validation is NOT_TESTED because no commands were executed during writing.

> [!warning]+ Derived features are not final evidence
>
> bulk_extractor output is derived evidence. A feature is a pattern found in bytes, not proof of an action. Always trace a feature back to its source offset and source file before reporting it.

---

## 1. Fundamentals: definition, purpose, and terminology

### Tool overview

bulk_extractor scans a digital medium for interesting features without relying on the file system. It applies a set of scanners to the byte stream and writes each feature to a text file with its offset. It also produces histograms that summarize the features found.

The tool is open source and maintained. It is often used in triage because it can find actionable leads quickly in large images. Simson Garfinkel and colleagues at the Naval Postgraduate School are closely associated with its development.

### Purpose and why it exists

Traditional forensics walks a file system and analyzes files one at a time. That approach fails when data is fragmented, deleted, hidden, or stored inside compressed containers. bulk_extractor exists to answer a different question: what interesting strings and structures exist anywhere in this byte stream?

Typical uses include:

- Finding e-mail addresses and e-mail messages in unallocated space.
- Extracting URLs, domains, and IP addresses.
- Finding credit-card-like number patterns with validation.
- Extracting words for password and keyword analysis.
- Scanning compressed streams and embedded documents.
- Producing frequency histograms for triage.

### Importance in cybersecurity

bulk_extractor is valuable in investigations with large or damaged media. It finds evidence that file-system analysis can miss. It is also a good cross-check tool because its results are independent of directory entries.

### Supported operating systems

bulk_extractor runs on Linux and macOS, and builds exist for Windows. The source repository is the authoritative source for current build instructions. Linux distributions may package it.

### Supported evidence formats

bulk_extractor reads raw byte streams. It accepts:

- Raw disk images from DD or similar tools.
- Raw device files with appropriate access.
- Individual files such as documents or archives.
- Memory dumps, treated as raw byte streams.

It does not natively read E01 containers in all versions. Convert a copy if needed and document the conversion.

### Current status and licensing

bulk_extractor is maintained open-source software. It is not a historical tool. The project repository is the authoritative source for version and scanner information.

### Key terminology

- Scanner: a module that looks for a specific feature type.
- Feature file: a text file that lists features found by one scanner.
- Offset: the byte position of a feature in the input.
- Histogram: a count of how often each feature occurs.
- Context: bytes surrounding a feature, often written to a context file.
- Feature recorder: the component that writes features and offsets.

---

## 2. Technical internals: architecture and data structures

### Scanner architecture

bulk_extractor runs multiple scanners over the input. Each scanner is independent and can be enabled or disabled. Some scanners decompress data before scanning. The feature recorder collects results and writes them to a directory chosen by the examiner.

```mermaid
flowchart TD
  A["Raw image or file"] --> B["Read scan blocks"]
  B --> C["Enabled scanners"]
  C --> D["Email scanner"]
  C --> E["URL and domain scanner"]
  C --> F["IP address scanner"]
  C --> G["Credit card scanner"]
  C --> H["Keyword and word scanners"]
  D --> I["Feature recorder"]
  E --> I
  F --> I
  G --> I
  H --> I
  I --> J["Feature files and histograms"]
```

The diagram shows that scanners operate in parallel conceptually and feed a common recorder. Output goes to feature files and histograms. The tool reads input; it does not modify it.

### Feature files and histograms

Each scanner writes a feature file. A line commonly contains the feature value followed by a tab and the decimal byte offset. Histogram files list features with counts. The exact format is stable enough for scripting but should be confirmed for the installed version.

Common feature files include:

| File name | Content |
|---|---|
| `email.txt` | E-mail addresses found |
| `url.txt` | URLs found |
| `domain.txt` | Domain names found |
| `ip.txt` | IP addresses found |
| `ccn.txt` | Credit-card-like numbers that passed validation |
| `wordlist.txt` | Words extracted from text |
| `histogram.txt` | Summary counts by scanner |

### Offset preservation

Offsets are central to forensic use. An offset lets the examiner extract surrounding bytes from the original image using a tool such as [[The-Sleuth-Kit]] or a simple byte read. Without the offset, a feature is an unattributed string.

### Decompression and embedded data

Some scanners recognize compressed streams and scan their decompressed content while preserving the original offset mapping. This is why bulk_extractor can find features inside archives and documents that a raw string search would miss.

### Validation logic

Scanners apply validation to reduce false positives. The credit-card scanner uses pattern and checksum rules. URL and e-mail scanners apply syntax checks. Validation reduces noise but does not eliminate it.

---

## 3. Forensic analysis: evidence, artifacts, and interpretation

### Observable evidence

The observable output is a set of feature files, histograms, and optional context files. Each entry records a pattern and an offset. The pattern is an observation about bytes. It is not an action by a person.

### Recovery mechanisms

bulk_extractor does not recover files in the carving sense. It extracts features. For file recovery use [[PhotoRec]], [[Foremost]], or [[Scalpel]]. bulk_extractor complements those tools by providing leads and context.

### Supported conclusions

Reasonable conclusions include:

- A specific string pattern occurs at a specific byte offset.
- A feature occurs with a given frequency in the image.
- A feature appears in allocated or unallocated areas, if the examiner maps the offset.

### Unsupported conclusions

bulk_extractor output alone does not prove:

- That a person sent or received an e-mail.
- That a machine visited a URL.
- That a credit-card number was used fraudulently.
- That a feature was created at a particular time.

### Alternative explanations and reliability

An e-mail address can come from a received message, a cached page, a contact list, or random text. A URL can appear in a document without being visited. Always report alternatives. Reliability depends on scanner validation and the nature of the input.

### Correlation

Map features back to files with [[The-Sleuth-Kit]] and [[Autopsy]]. Correlate IP addresses and domains with network evidence in `07-Network-Forensics/`. Correlate words with keyword lists from case intelligence.

---

## 4. Practical implementation: installation, interface, and commands

### Installation and dependencies

Typical steps:

1. Clone or download the official source repository.
2. Install build dependencies such as a C++ compiler and required libraries.
3. Build and install according to the project instructions.
4. Run the tool with a help option to confirm version and scanner names.

Dependencies vary by version and platform. The repository documentation is authoritative.

### Interface

bulk_extractor has no graphical interface. It runs from the command line and writes an output directory. Progress messages appear on standard output. Configuration is through command-line options and scanner selection.

### Command-line options

Commonly documented options include:

| Option | Purpose |
|---|---|
| `-o <dir>` | Set output directory |
| `-x <scanner>` | Disable a named scanner |
| `-e <scanner>` | Enable a named scanner |
| `-E` | Enable all available scanners |
| `-b <size>` | Set scan block size where supported |
| `-j <n>` | Set worker count where supported |
| `-w` | Write feature files where supported |
| `-Z` | Write context data where supported |
| `-h` | Show help |

Scanner names and option availability are version-specific. Run the help command on the installed version and record the exact output in the case notes.

### Practical example: scanning an image

Objective: extract features from a verified raw image into a dedicated output directory.

Prerequisites: bulk_extractor installed, a verified working copy, and sufficient free space for feature files.

```bash
# Purpose: scan a raw image and write all feature files.
# Install: build from the official source repository.
# Syntax: bulk_extractor -o <outdir> <image>
# Privileges: read access to the image, write access to the output directory.
bulk_extractor -o /cases/case001/bulk /evidence/working_copy.raw

# Purpose: list the generated feature files with sizes.
ls -lh /cases/case001/bulk

# Purpose: inspect the first e-mail features found.
head -n 20 /cases/case001/bulk/email.txt
```

The first command runs the scan. The second lists outputs. The third previews the e-mail feature file. The tool reads the image and writes only to the output directory.

#### Example input

A verified raw image containing an e-mail address in unallocated space and several web URLs in allocated files.

#### Expected output (illustrative, NOT_TESTED)

```text
bulk_extractor version ...
Scanning: /evidence/working_copy.raw
Output directory: /cases/case001/bulk

email.txt
url.txt
ip.txt
wordlist.txt
histogram.txt
```

A feature line might look like this:

```text
user@example.com	0x00000000002f4a10
```

The address and offset are illustrative. Never report them as real findings.

#### Output interpretation

Observation: feature files were created and one e-mail address appears with an offset. Interpretation: the pattern exists at that byte position. Unsupported conclusion: the address belongs to a specific person or was used in a specific message. Map the offset to a file before drawing conclusions.

#### Common errors

- No output directory specified: the tool refuses to run or writes to an unexpected location.
- Permission denied: the output directory is not writable.
- Unknown scanner name: the scanner list differs in this version.
- Very large output: broad scanners on large images produce many feature files.

#### Troubleshooting

Run the help command to confirm scanner names. Start with default scanners, then enable additional ones. Check free space. Keep a hash manifest of feature files as derived output.

---

## 5. Advanced usage: automation, correlation, and limits

### Targeted scanner selection

Enable only scanners relevant to the question. Disabling unneeded scanners reduces time and noise. For example, an investigation focused on web activity might emphasize URL, domain, and IP scanners.

### Scripting and parsing

Feature files are tab-separated and easy to parse. Python scripts can group features by offset, cross-reference histograms, and generate lead lists. Treat script output as further derived evidence and validate it.

### Timelines and cross-source correlation

bulk_extractor does not produce timelines. Correlate feature offsets with file-system timelines built in [[Autopsy]] and with network logs in `07-Network-Forensics/`. A URL feature near a browser history artifact is a lead.

### Large-scale processing

Large images need fast storage and careful scanner selection. Run separate output directories per image. Keep the input image immutable. Document version and options for reproducibility.

### Encrypted evidence and anti-forensics

Encrypted data rarely yields meaningful features. A low feature count does not prove that nothing is hidden. Anti-forensic techniques can scatter or encode strings. State these limits in reports.

---

## Evidence-integrity considerations

- Scan verified working copies only.
- Record evidence identifier, source, collector, date, time, timezone, acquisition method, tool name and version, hash algorithm and value, verification status, storage location, transfer history, and examination history.
- Keep the image, feature output, and parsed reports separate.
- Preserve feature files as derived evidence with their own hashes.
- A matching hash supports integrity. It does not establish authenticity.
- Map every reported feature to an offset and source before interpretation.
- State alternatives and uncertainty for every feature.

---

## Limitations

- Features are patterns, not proof of action.
- No native E01 support in all versions.
- False positives occur despite validation.
- Encrypted data yields few features.
- No file recovery or timeline generation.
- Scanner names and options vary by version.

---

## Tool selection and comparative context

bulk_extractor answers a different question from most forensic tools. It does not ask "which files are here." It asks "what structured strings exist in these bytes." That makes it a triage and cross-check tool.

| Need | Better fit | Reason |
|---|---|---|
| Structured strings with offsets across all bytes | bulk_extractor | Scanners ignore file-system structure |
| Recover whole files by signature | [[PhotoRec]] or [[Scalpel]] | Carving reconstructs files |
| File-system context and metadata | [[Autopsy]] | Ingest modules parse files and artifacts |
| Deep memory structures | [[Volatility-3-Tool]] | Plugins reconstruct OS objects |
| Keyword search inside files | [[The-Sleuth-Kit]] or [[Autopsy]] | File-aware search provides context |

bulk_extractor is strongest when metadata is damaged or absent. It is also useful as an independent cross-check because it does not rely on the same parsers as file-system tools. Agreement between a feature offset and a file in [[Autopsy]] increases confidence.

A common mistake is treating a feature as a completed action. An e-mail address in a byte stream is a pattern. It does not prove that a message was sent or received. A URL does not prove a visit. Report features with offsets and alternatives.

Another mistake is enabling every scanner on a very large image without a storage plan. Feature files can be large. Enable only scanners relevant to the investigative question, and keep the output directory separate from the evidence.

Licensing is not a constraint. The tool is open source. The cost is that results require careful interpretation and mapping back to source files.

---

## Additional worked example: mapping a feature to a source file

Objective: take an IP address feature from bulk_extractor output and determine which file contains it.

Prerequisites: bulk_extractor output for a working-copy image, the image, and [[The-Sleuth-Kit]] installed.

Procedure:

1. Read the `ip.txt` feature file and select an IP address with its offset.
2. Convert the decimal offset to a file-system address if needed.
3. Use file-system listing tools to identify the file covering that address.
4. Extract that file with `icat` and confirm the address inside it.
5. Record the feature, offset, source file, and hash.

```bash
# Purpose: show selected IP features with their offsets.
grep -n "203.0.113" /cases/case001/bulk/ip.txt

# Purpose: extract a small byte range around an illustrative offset.
dd if=/evidence/working_copy.raw bs=1 skip=495134256 count=256 \
  of=/cases/case001/feature_context.bin status=none

# Purpose: hash the context file as derived evidence.
sha256sum /cases/case001/feature_context.bin
```

The first command finds candidate features. The second reads 256 bytes around an illustrative offset. The third hashes the context file. The decimal offset must come from the feature file, not from this example.

#### Example input

An `ip.txt` file containing an IP address at a recorded decimal offset, and a raw image covering that offset.

#### Expected output (illustrative, NOT_TESTED)

```text
42:203.0.113.10	495134256
```

The address and offset are illustrative placeholders. Never report them as captured evidence.

#### Output interpretation

Observation: a feature line contains an address and offset. Interpretation: the pattern exists at that byte position. Unsupported conclusion: the system communicated with that address. Mapping to a source file and corroborating with logs is required.

#### Error handling

If the offset falls in unallocated space, no source file can be named. If the byte range is unreadable, confirm the image size and offset units. Record whether the feature was allocated or unallocated.

---

## Reporting and documentation checklist

Record the following for each bulk_extractor run.

- The image path, size, and hash algorithm and value.
- The tool version and enabled scanners.
- The output directory and its hash manifest.
- The exact feature files referenced in the report.
- Feature values together with their decimal offsets.
- Whether each reported feature was allocated or unallocated.
- The source file mapping for each reported feature.
- Cross-checks with [[Autopsy]] or [[The-Sleuth-Kit]].
- Alternative explanations for each feature.
- Explicit statement that features are derived evidence.

This checklist keeps feature extraction from becoming unsupported assertion.

---

## Common workflow sequence

A bulk_extractor examination follows a repeatable sequence that keeps derived evidence under control.

1. Define the question and choose scanners that can answer it.
2. Verify the working-copy image hash.
3. Create an output directory on a separate volume.
4. Run the scan with documented options and record the command line.
5. Preserve the full feature directory and hash its files.
6. Review histograms to find dominant features.
7. Select specific features and map them to offsets.
8. Determine whether each feature is allocated or unallocated.
9. Correlate mapped features with file-system and log evidence.
10. Report features with offsets, alternatives, and explicit uncertainty.

The sequence matters because feature extraction is easy to run and easy to overinterpret. A histogram shows frequency, not importance. A frequent domain can be a legitimate service or a command-and-control endpoint. Frequency becomes meaningful only after mapping and correlation.

Keep the complete feature directory even when only a few features are reported. Another examiner may need to check a feature that was initially ignored. The directory is small compared with the image and is valuable as a reproducible record.

Feature files are also useful for negative findings. If a specific address or domain does not appear, the report can say that no matching pattern was found by the enabled scanners. It must not say that the address was never used. Scanners can miss encoded, compressed, or encrypted patterns, and the input capture may be incomplete. This distinction between "not found" and "did not occur" is a core forensic habit.

---

## Related notes

- [[Autopsy]] — file-system context for feature offsets.
- [[The-Sleuth-Kit]] — mapping offsets to files and blocks.
- [[PhotoRec]] — file recovery by signature.
- [[File-Signatures]] — patterns used by carving and scanners.
- [[Memory-Strings]] — similar feature extraction from memory.
- [[Evidence-Integrity]] — rules for derived evidence.

For topics outside this domain, use path text: `07-Network-Forensics/`, `08-Log-Analysis/`.

---

## References

- [bulk_extractor source repository](https://github.com/simsong/bulk_extractor) — Simson Garfinkel and contributors. Accessed 2026-11-27.
- [bulk_extractor project documentation](https://github.com/simsong/bulk_extractor/blob/master/README.md) — bulk_extractor contributors. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
