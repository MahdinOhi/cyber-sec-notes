---
title: hashdeep
aliases:
  - hashdeep Audit Mode
  - hashdeep Hashing Suite
tags:
  - digital-forensics
  - evidence-integrity
  - tool
  - hashing
type: tool
category: evidence-analysis
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# hashdeep

> [!info]+ Key idea
>
> hashdeep computes several cryptographic hashes for many files and can audit a directory against a saved hash manifest. In forensics it supports repeatable integrity checks on working copies, with the limits that a matching hash proves sameness, not authenticity.

## 1. Fundamentals

### Definition and purpose

hashdeep is a cross-platform command-line tool from the md5deep project by Jesse Kornblum. It computes message digests for files, optionally recursing through directories. It supports MD5, SHA-1, SHA-256, Tiger, and Whirlpool hashes. The latest release documented by the project is version 4.4.

The tool has two linked purposes. The first is generating a hash manifest for a set of files. The second is audit mode, which compares a directory of files against a saved manifest and reports matches, mismatches, new files, and missing files. Audit mode makes hashdeep more than a digest calculator; it becomes a change-detection tool.

In forensics, hashdeep supports integrity verification of working copies and derived evidence. It does not replace the chain of custody. A matching hash supports the statement that two sets of bytes are identical. It does not prove that collection was correct or that the evidence is authentic. See [[Hash-Verification]] and [[Evidence-Integrity]].

### Why the tool exists

A single-file hash is easy to compute with many tools. A directory tree with thousands of files is harder. hashdeep recurses, records file paths, and produces a manifest that can be re-read later. Audit mode then answers a practical question: has anything changed, appeared, or disappeared?

The tool also lets an analyst compare against a list of known hashes. That can identify known files by digest. In forensic practice this is useful for filtering known system files or known contraband in authorised workflows, but identification by hash is limited to exact byte matches.

### Terminology defined at first use

- Hash or message digest: a fixed-length value computed from data, designed so that different data gives a different value.
- MD5: a 128-bit hash algorithm now considered unsuitable for security decisions. Its use here is historical compatibility only.
- SHA-1: a 160-bit hash algorithm with known collision weaknesses.
- SHA-256: a 256-bit hash algorithm from the SHA-2 family. See [[Cryptographic-Hashing]].
- Tiger and Whirlpool: older hash algorithms supported by the tool.
- Manifest: a saved list of hashes and file paths produced by hashdeep.
- Audit: comparison of files against a manifest.
- Collision: two different inputs producing the same digest.
- Working copy: a verified duplicate of evidence. See [[Original-vs-Forensic-Image-vs-Working-Copy]].

### Supported operating systems and evidence formats

hashdeep builds on Windows, macOS, and Linux from source. Pre-built binaries are available for some platforms from the project releases. It operates on files and directories, not on forensic image formats directly. A forensic image is simply a large file for hashing purposes.

| Input | Use | Note |
|---|---|---|
| Single file | Compute digests | Useful for an image or export |
| Directory tree with `-r` | Produce a manifest | Records relative paths |
| Saved manifest with `-k` | Audit mode | Compare current files to earlier state |
| Standard input | Hash data stream | Advanced use |

### A simple example

An examiner creates a working copy of an evidence folder. They run `hashdeep -r` on the working copy and save the manifest. After analysis they run `hashdeep -a -k manifest.txt -r` on the same folder. If the audit passes, the working copy still matches the manifest. They record both commands and the manifest hash in the case notes.

## 2. Technical internals

### Architecture and components

hashdeep has a small pipeline: file discovery, digest computation, and display. The diagram shows audit mode.

```mermaid
flowchart TD
  A["Directory of files"] --> B["Recursive file walker"]
  B --> C["Digest engine"]
  C --> D["Current hash set"]
  E["Saved manifest"] --> F["Known hash set"]
  D --> G["Comparator"]
  F --> G
  G --> H["Audit passed or failed"]
  H --> I["Discrepancy report"]
```

The walker enumerates files. The digest engine computes selected algorithms. The comparator checks each current file against the known set. Audit passes only when each input file matches exactly one known file and nothing is missing or new. Verbosity controls how much is reported.

### Audit logic

The project documentation states that an audit passes if each input file is matched against exactly one file in the known set. Collisions, new files, and missing files cause failure. `-v` prints counts per category. `-v -v` prints discrepancies. `-v -v -v` prints results for every file examined and every known file.

This logic matters. A duplicate file in the known set can cause a failure even when all content is present, because a match must be unique. An analyst should understand the manifest before interpreting a failure.

### hashdeep versus md5deep

The same program behaves differently when invoked under the names `hashdeep` and `md5deep`. For historical reasons, `hashdeep` supports audit mode and multiple algorithms. `md5deep` uses a different option set focused on MD5. See [[md5deep-Historical]]. Use `hashdeep` for current casework.

### Installation and dependencies

On Debian and Ubuntu, install the `hashdeep` package. On macOS, Homebrew provides it. On Windows, download a release binary or build with a compiler toolchain. From source, the documented steps are `sh bootstrap.sh`, `./configure`, `make`, and `make install`. Installation to the default location normally needs root rights; use `--prefix` for a local install.

### Interface

hashdeep is command-line only. Short options begin with one dash; long options with two.

| Option | Meaning | Forensic relevance |
|---|---|---|
| `-r` | Recurse into directories | Required for a tree manifest |
| `-a` | Audit mode | Compare against known hashes |
| `-k <file>` | Load known hash manifest | Required for audit |
| `-v` / `-vv` / `-vvv` | Increasing report detail | Use more detail when auditing fails |
| `-l` | Use relative paths | Important for portable manifests |
| `-s` | Silent mode | Suppress file names; useful for automation |
| `-c <alg>` | Select algorithm | SHA-256 preferred for casework |
| `-j` | JSON output | Machine-readable manifests |

Options can differ by build. Check `hashdeep -h` or the man page for the installed version.

### Evidence integrity behaviour

hashdeep only reads files. It writes output to standard output unless redirected. Redirect into an output directory, never into the evidence tree. Record the command, tool version, algorithm, and manifest hash.

A matching SHA-256 digest strongly supports the statement that two byte sequences are identical. It does not establish authenticity, provenance, or correct collection. See [[Evidence-Authenticity]].

## 3. Forensic analysis

### Observable evidence

A manifest is a list of digest values and file paths. An audit result is a comparison outcome. These are observations about bytes. They do not tell when a file was created or who created it.

Interpretation follows. If an audit fails, the possible explanations include real change, a path difference, a different algorithm, or a manifest that included files from another scope. Distinguish these before reporting.

### Artifact creation and storage location

The artefacts being hashed are created by systems and applications. hashdeep creates manifests and audit logs as derived output. Keep them in the case record with their own hashes.

### Supported and unsupported conclusions

Supported conclusions include that a file or set of files was byte-identical at two moments, that a file is absent from a compared directory, or that a new file appeared. Unsupported conclusions include authenticity, authorship, and completeness of acquisition.

### Reliability and limitations

- MD5 and SHA-1 have collision weaknesses; prefer SHA-256.
- A hash comparison detects byte changes, not metadata-only changes such as access time.
- Path differences can cause false missing-file reports.
- A duplicate in the known set can fail audit.
- Hashdeep does not recover deleted data.
- Known-hash matching only identifies exact byte matches.

### Correlation

Use hashdeep with [[The-Sleuth-Kit]] and [[Plaso]] when verifying exported files. Use it after [[KAPE]] collection to confirm copied artefacts. Use it in [[Hash-Manifest-Lab]] exercises to teach manifest discipline. See [[Chain-of-Custody-Documentation]].

### Alternative explanations

An audit failure can result from a working copy being modified by a parser, from file system metadata changes, or from an incorrect path base. A hash match to a known file does not prove that the file came from the expected source. State these alternatives.

## 4. Practical implementation

### Preparing an authorised workspace

Use a working copy in a case output tree. Validation status: NOT_TESTED; commands checked against official documentation but not executed here.

```bash
mkdir -p /case/output/hashes
cd /case/working
hashdeep -r -l -c sha256 . > /case/output/hashes/working-manifest.txt
sha256sum /case/output/hashes/working-manifest.txt
```

`-r` recurses. `-l` records relative paths so the manifest is portable. `-c sha256` selects SHA-256. Redirecting output creates the manifest. The last line hashes the manifest itself.

### Running an audit

```bash
cd /case/working
hashdeep -a -k /case/output/hashes/working-manifest.txt -r -l -vv . \
  > /case/output/hashes/audit-result.txt
```

`-a` selects audit mode. `-k` loads the manifest. `-vv` reports discrepancies. Expected output for a clean run is a short message such as "Audit passed"; the exact wording depends on version and is not fabricated here. For a changed directory, expect lists of missing, new, or mismatched files.

### Hashing a single forensic image

```bash
hashdeep -c sha256 -c md5 /case/evidence/workstation.E01 \
  > /case/output/hashes/image-digests.txt
```

This computes both digests for one image file. SHA-256 is the primary value; MD5 is included only for compatibility with an older manifest. Never rely on MD5 alone for a security decision.

### Illustrative manifest line

```text
abc123...,relative/path/file.txt
```

This format is illustrative, not captured output. The real manifest contains full digests and paths from the evidence.

### Common errors and troubleshooting

| Symptom | Likely cause | Response |
|---|---|---|
| Audit fails with many missing files | Wrong current directory | Change to the base directory used for the manifest |
| Audit fails with duplicates | Duplicate entries in known set | Review the manifest before concluding |
| Algorithm mismatch | Manifest used different algorithm | Use `-c` matching the manifest or regenerate |
| Permission errors | Unreadable files | Record unreadable paths; do not force access to evidence |
| Paths include absolute prefixes | `-l` not used | Regenerate with relative paths for portability |

### Validation procedure

Re-run the manifest generation twice and compare manifest hashes. Run audit immediately after generation; it should pass. Then deliberately modify a file in a disposable test copy and confirm that audit fails and identifies the file. Record the test in the laboratory, never on evidence.

## 5. Advanced techniques

### Automation

```bash
#!/usr/bin/env bash
set -euo pipefail
cd /case/working
hashdeep -r -l -c sha256 . > /case/output/hashes/manifest-$(date +%Y%m%d).txt
hashdeep -a -k /case/output/hashes/manifest-$(date +%Y%m%d).txt -r -l . \
  > /case/output/hashes/audit-$(date +%Y%m%d).txt
```

The script generates and immediately audits a manifest. Use it in a controlled workspace. Validation status: NOT_TESTED.

### Known-hash filtering

A known-hash list can identify exact copies of operating system files so that an analyst can focus on unique files. The result is only as good as the list. An attacker can alter a file and change its hash. Use this as a triage aid, not a judgement.

### Large-scale manifests

Hashing thousands of large files is I/O bound. Run it on a working drive with enough throughput. Store manifests with case identifiers and dates. A manifest created before analysis and one created after analysis support a statement about what changed during examination.

### Cross-tool comparison

Compare hashdeep output with `Get-FileHash` on Windows or `sha256sum` on Linux for a sample of files. Agreement increases confidence in the command. Disagreement usually means a different algorithm or a changed file.

### Research considerations

Hash algorithms evolve. SHA-256 is a reasonable current choice for integrity manifests. Follow organisational policy and standards. Older manifests using MD5 may still be useful as historical evidence but should not be treated as strong security evidence. See [[Cryptographic-Hashing]].

## Related notes

- [[md5deep-Historical]] —the historical invocation of the same suite.
- [[Cryptographic-Hashing]] —hash algorithm concepts.
- [[Hash-Verification]], [[Evidence-Integrity]], [[Chain-of-Custody-Documentation]].
- [[File-Signature-Tools]] —identifying files before hashing or comparison.

### Designing an integrity workflow

A hash manifest is useful only when it is generated and interpreted according to a clear plan. This section describes a workflow that fits forensic practice.

First, define the object of hashing. Is the manifest for original evidence, a forensic image, a working copy, or derived output? These are different classes of evidence and must not be mixed in one manifest. See [[Original-vs-Forensic-Image-vs-Working-Copy]]. A manifest that combines them makes later interpretation ambiguous.

Second, choose the algorithm. SHA-256 is a reasonable current choice. MD5 may be included for compatibility with an older record but should be labelled as a legacy value. State the algorithm in the manifest name or header. A manifest without an algorithm label is difficult to reuse.

Third, fix the path base. Use `-l` so that relative paths are recorded. Run the command from a consistent base directory. If the base changes, the audit will report every file as missing even though the bytes are unchanged. This is one of the most common audit failures in teaching labs.

| Workflow step | Command consideration | Record to keep |
|---|---|---|
| Generate manifest | `-r -l -c sha256` | Command, version, base directory |
| Store manifest | Write to output directory | Manifest hash and storage path |
| Audit later | `-a -k manifest` | Audit output and result |
| Handle failure | Use `-vv` for discrepancies | List of missing, new, changed |
| Re-verify | Repeat generation | Comparison of manifest hashes |

Fourth, interpret failure carefully. An audit fails when a file changed, when a file is new, when a file is missing, or when the known set contains duplicates. Verbose output distinguishes these. Do not report all failures as evidence tampering. A parser can create a new file in a working directory; that is expected if the manifest was made before analysis.

Fifth, keep the audit record. Save the console output with the case notes. A simple "audit passed" statement without the command, version, and manifest hash is weak documentation. A reader cannot reproduce it.

### Known-file comparison

Hashdeep can compare files against a list of known digests. This is useful for identifying exact copies of operating system files so that an analyst can focus on unique data. The limits are important. A known-hash match identifies identical bytes, not provenance. An attacker can alter a file and change its digest. A legitimate update can change a system file and remove a match.

Use known-file comparison as a triage aid. Record the source of the known list, its date, and its hash. Do not report a match as proof that a file came from a trusted source. See [[Evidence-Authenticity]].

### Common audit failures and their causes

Audit failures are often operational rather than evidentiary. The most common cause is running the audit from a different base directory than the one used to create the manifest. Relative paths then point to different locations. The second cause is an algorithm mismatch. A manifest made with SHA-256 cannot be audited with a command that assumes another algorithm. The third cause is a duplicate entry in the known set; the audit requires exactly one match per file.

| Failure pattern | Likely cause | First check |
|---|---|---|
| All files missing | Wrong current directory | Compare base paths |
| All files new | Manifest loaded from wrong file | Check `-k` path |
| Mismatches only | Files changed | Inspect timestamps and logs |
| Duplicate errors | Repeated known entries | Review manifest |
| Parse error | Wrong algorithm or format | Re-run with `-c` |

A fourth cause is a file created by the analysis itself. A manifest generated before parsing will audit as failed after a parser writes output into the same directory. Keep output directories separate from hashed evidence directories.

A robust workflow:

1. Define which evidence class the manifest covers.
2. Choose SHA-256 and record it.
3. Use `-l` for relative paths.
4. Run from a fixed base directory.
5. Store the manifest outside the hashed tree.
6. Hash the manifest itself.
7. Audit with `-a -k` from the same base directory.
8. Use `-vv` when the audit fails.
9. Archive the console output.

Consider a working copy audited after a metadata parser ran in the same folder. The parser created a report file. The audit reports one new file. The correct interpretation is that analysis created output, not that evidence was altered. A separate output directory prevents this confusion entirely. See [[Evidence-Integrity]].

### Final review point

A hash manifest is a statement about bytes at a moment. It is strongest when the algorithm, base directory, invocation, and manifest hash are recorded. It says nothing about how the bytes were acquired. Use it to detect change, to compare copies, and to document that analysis did not alter a working set. Do not use it to claim authenticity or correct collection. A passing audit is one control in a chain of custody, not the whole chain. See [[Chain-of-Custody-Documentation]] and [[Evidence-Authenticity]].

### One more verification scenario

Consider a case where a working copy is hashed before examination, examined with several parsers, and hashed again at the end. The first manifest and the second manifest should match if every tool wrote only to separate output directories. A difference means either the working copy changed or the base directory differed between runs. The audit output distinguishes new files from changed files. A new file in the working directory is usually a tool report that was written to the wrong place. A changed file is more serious and must be investigated before any finding is issued.

The lesson is that manifests are most useful when they bracket an examination. A manifest before and a manifest after turn the claim "we did not alter the evidence" into a testable statement. Record both hashes and both audit results in the case notes. See [[Evidence-Preservation-Strategy]].

## References

- [hashdeep/md5deep Repository](https://github.com/jessek/hashdeep) — Jesse Kornblum. Accessed 2026-11-27.
- [NIST FIPS 180-4, Secure Hash Standard](https://csrc.nist.gov/pubs/fips/180-4/upd1/final) — NIST. Accessed 2026-11-27.
- [RFC 1321, The MD5 Message-Digest Algorithm](https://www.rfc-editor.org/rfc/rfc1321) — IETF. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006, historical guidance. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
