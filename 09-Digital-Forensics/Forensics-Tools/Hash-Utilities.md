---
title: Hash Utilities
aliases:
  - Command Line Hash Tools
  - md5sum and sha256sum
  - Checksum Utilities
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
difficulty: beginner-to-intermediate
---

# Hash Utilities

> [!info]+ Key idea
>
> Command-line hash utilities turn the bytes of a file into a fixed-length digest and compare that digest with a saved value later. In forensics they provide the practical integrity check that links an evidence item to a recorded number. Use SHA-256 for new work and treat MD5 and SHA-1 as legacy compatibility values only.

This note describes the utilities themselves: their syntax, output format, verification mode, and evidence-integrity workflow. It does not repeat hash algorithm theory in [[Cryptographic-Hashing]], the audit-mode workflow in [[hashdeep]], the historical md5deep invocation in [[md5deep-Historical]], or the custody documentation rules in [[Hash-Verification]]. Read those notes for the concepts that sit behind the commands shown here.

---

## 1. Fundamentals

### What a hash utility does

A hash utility reads data and computes a message digest (a fixed-length number derived from the data). The same input always produces the same digest. A small change to the input produces a large, unpredictable change to the digest. The utility does not encrypt the data and it cannot reconstruct the original bytes from the digest.

In forensic practice the digest acts as a compact fingerprint of a file or an image. An examiner records the digest when an item is received, and computes it again at a later point. If the two values match, the examiner can state that the bytes examined later were identical to the bytes measured earlier. That statement is about sameness of bytes. It is not a statement about where the bytes came from or whether a person acted on them. See [[Evidence-Integrity]] and [[Evidence-Authenticity]].

### The utility family

Most Unix-like systems provide a set of small programs, one per algorithm. Each program reads files and prints a digest. GNU coreutils provides `md5sum`, `sha1sum`, `sha224sum`, `sha256sum`, `sha384sum`, `sha512sum`, and `b2sum` (BLAKE2). The GNU coreutils manual, version 9.12, describes these standalone programs as a legacy interface to the newer `cksum` utility, which can select algorithms through `cksum --algorithm`, including SHA-2, SHA-3, and BLAKE2b. Many installed systems still expose the standalone names, so both forms appear in procedures. Check the installed version before relying on a specific option.

| Utility | Common location | Digest | Status in new work |
|---|---|---|---|
| `md5sum` | GNU coreutils | MD5, 128 bit | Legacy compatibility only |
| `sha1sum` | GNU coreutils | SHA-1, 160 bit | Legacy compatibility only |
| `sha224sum` | GNU coreutils | SHA-224 | Acceptable, less common |
| `sha256sum` | GNU coreutils | SHA-256 | Preferred default |
| `sha384sum`, `sha512sum` | GNU coreutils | SHA-2, longer | Acceptable |
| `b2sum` | GNU coreutils | BLAKE2 | Acceptable where policy allows |
| `cksum --algorithm` | Recent GNU coreutils | Several, selectable | Current unified interface |
| `shasum -a 256` | Perl `shasum`, common on macOS | Selectable SHA family | Common cross-platform choice |
| `md5`, `shasum` | BSD and macOS base systems | MD5 or SHA family | Check default algorithm |
| `Get-FileHash` | PowerShell, built in | Default SHA-256 | Preferred on Windows |
| `certutil -hashfile` | Windows built in | Selectable | Alternative on Windows |
| `openssl dgst -sha256` | OpenSSL | Selectable | Useful where OpenSSL is present |

Tool availability and defaults vary by operating system and version. The table describes common arrangements, not a guarantee for a particular machine. Record the utility name and version in the case notes.

### Terms defined at first use

- Digest: the numeric output of a hash function, usually written in hexadecimal.
- Manifest: a saved text file that pairs digests with file paths.
- Check mode: an operation that re-reads files listed in a manifest and reports agreement or disagreement.
- Untagged output: a line containing the digest, a mode flag, and the file path.
- Tagged output: a line that names the algorithm and the file, such as `SHA256(file)= digest`.
- Mode flag: a character in untagged output that marks binary or text input mode.
- Collision: two different inputs that produce the same digest.
- Working copy: a verified duplicate of evidence used for examination. See [[Original-vs-Forensic-Image-vs-Working-Copy]].

### Choosing an algorithm

Use SHA-256 for new casework. It is specified in NIST FIPS 180-4 and is widely supported. SHA-512 is also acceptable when an organisation requires a longer digest. MD5 is defined in RFC 1321 and has known collision weaknesses. SHA-1 has similar weaknesses. Keep MD5 and SHA-1 values when an older case record or an external system requires them, but label them clearly as legacy values and add a SHA-256 value whenever the source still exists. The old value may remain useful as a simple change check in a non-adversarial setting, but it should not carry the weight of a strong integrity claim. See [[md5deep-Historical]] for the history of this transition.

A CRC checksum, such as the POSIX `cksum` default, detects accidental corruption only. It is not a cryptographic integrity control. Do not present a CRC value as a forensic hash.

### A simple example

An examiner receives a raw image. They compute its SHA-256 digest and write the resulting line into a manifest stored outside the evidence directory. Later, after all analysis is complete, they run the same utility in check mode against the manifest. The utility reports that the file passes. The examiner records the command, the utility version, and the check result. That record supports the statement that the image bytes did not change during the examination. It does not support a claim that the image was collected correctly.

---

## 2. Technical internals

### What the utility actually reads

A hash utility streams the file in blocks and updates an internal state for each block. Memory use stays small even for a large image. The digest depends on file content only. The file name, timestamps, permissions, and directory position are not part of the digest. A manifest line records a path as plain text beside the digest, but that path is a label, not hashed data. Record metadata separately in the evidence record.

When a path points to a symbolic link, the utility normally opens and hashes the target content. A manifest built from a tree that contains symbolic links should state how links were handled. Device files and special files can behave unexpectedly: reading an infinite stream, such as a terminal or certain device nodes, may never finish. For evidence work, hash regular files and stable forensic images, never a live device that can change while it is read.

A file that changes during hashing produces a digest of a mixture of old and new bytes. This is a time-of-check to time-of-use problem. Hash a stable copy rather than a live system. For memory evidence, the captured file becomes the stable object. See [[Memory-Acquisition]].

### Untagged output format

The standalone GNU utilities use untagged output by default. The verified coreutils 9.12 manual describes the line as the digest, a space, a flag indicating binary or text input mode, and the file name. Text mode is marked with a space, so a text-mode line shows two spaces between digest and path. Binary mode is marked with an asterisk, so a binary-mode line shows a space, an asterisk, and then the path. On systems such as GNU that do not distinguish binary and text input, the flag does not change the digest; it only labels the line.

If a file name contains a backslash, newline, or carriage return, coreutils starts the line with a backslash and escapes the problematic characters. This keeps the manifest unambiguous. The `--zero` option ends each line with a NUL byte instead of a newline and disables name escaping. Support for `--zero` depends on the installed version, and the coreutils manual states that `--zero` output is not supported by check mode. Do not combine the two.

### Tagged output format

Tagged output writes the algorithm name into the line, in the form `SHA256(file name)= digest`. The `--tag` option selects this format for the standalone utilities. This format is useful in a case record because it removes ambiguity: a reader can see which algorithm produced a value without consulting a separate note. The coreutils manual states that check mode can auto-detect the algorithm when presented with tagged lines. That makes a mixed-algorithm manifest practical, although a case should still prefer one strong algorithm for new work.

### Check mode logic

Check mode reads a manifest line by line, computes the digest of the named file, and compares the two values. By default it writes one status line per valid entry. After all checks, any failure produces a warning on standard error. An exit status of zero means success; a nonzero status means a failure occurred. The verified coreutils document lists these conditions for a nonzero exit: a listed file cannot be opened or read, a computed digest disagrees with the recorded value, or no valid line was found.

| Option | Effect in check mode | Forensic use |
|---|---|---|
| `-c`, `--check` | Enter check mode | Verify a saved manifest |
| `--status` | Suppress normal output; use exit status | Automation and scripts |
| `--quiet` | Suppress OK lines; still report failures | Clean review output |
| `--warn` | Warn about improperly formatted lines | Diagnose a damaged manifest |
| `--strict` | Exit nonzero if any line is invalid | Reject a partially corrupt manifest |
| `--ignore-missing` | Skip files that are absent | Verify a subset of a larger list |
| `-b`, `-t` | Force binary or text mode flag | Match an older manifest convention |

A failure is not automatically evidence of tampering. Before interpreting a failed check, verify the current directory, the path base, the algorithm, and the integrity of the manifest itself. A mismatch can also result from a copied line that was truncated during transcription.

### Platform differences

The same digest value can appear in several output formats. A manifest produced by one utility is not generally readable by another.

| Platform | Typical command | Output character |
|---|---|---|
| Linux GNU coreutils | `sha256sum file` | `digest  file` |
| GNU with tag option | `sha256sum --tag file` | `SHA256(file)= digest` |
| macOS and BSD | `shasum -a 256 file` | digest and path line |
| Windows PowerShell | `Get-FileHash -Algorithm SHA256 file` | Object with Algorithm, Hash, Path |
| Windows certutil | `certutil -hashfile file SHA256` | Hex text with header lines |
| OpenSSL | `openssl dgst -sha256 file` | `SHA256(file)= digest` |

Microsoft documentation states that `Get-FileHash` uses SHA-256 by default and accepts SHA1, SHA256, SHA384, SHA512, and MD5. Its output is an object with Algorithm, Hash, and Path fields. That object cannot be passed directly to GNU check mode. Convert it deliberately, or keep separate manifests per platform and record the producing tool.

### Performance considerations

Hashing is limited mainly by input and output speed. A large forensic image may take minutes or longer. Run the operation on stable storage with enough throughput, and let it finish before analysis begins. Do not interrupt a hash of evidence and then record a partial result. Keep the manifest outside the directory being hashed. A manifest written into the hashed tree becomes a new file that changes the tree and complicates later comparison.

The workflow below shows where the utility sits in an evidence-integrity process. The hash step brackets examination: one run before analysis and one after.

```mermaid
flowchart TD
  A["Identify the evidence item"] --> B["Assign an identifier"]
  B --> C["Create a verified working copy"]
  C --> D["Compute SHA-256 digest"]
  D --> E["Write manifest outside the evidence tree"]
  E --> F["Run analysis on the working copy"]
  F --> G["Compute SHA-256 digest again"]
  G --> H{"Do the digests match"}
  H -->|Yes| I["Record pass and continue"]
  H -->|No| J["Stop and investigate the change"]
  I --> K["Archive manifest commands and versions"]
```

The diagram shows that hashing happens at two moments. The first digest fixes the state before analysis. The second checks that analysis did not alter the examined copy. A mismatch stops the workflow until the cause is understood. Both manifests belong in the case record with the command lines that produced them.

---

## 3. Forensic analysis

### Observable evidence

A digest is an observation about bytes. When a utility reports that two digests match, the observation is that the recomputed value equals the recorded value. When it reports a failure, the observation is that the values differ or that a file could not be read. Neither observation describes a person, a time of action, or the origin of the data.

Interpretation follows separately. A passing check supports the statement that the same bytes were present at both moments. An examiner may interpret that as evidence that analysis did not alter the working copy. The assumption that the working copy was derived from the correct source is a different claim. It depends on the acquisition record, not on the digest. State the three levels distinctly in a report.

### Artifact creation and storage location

Hash utilities create no artefacts on the examined system. They read files and write text to standard output or to a redirected file. The manifest is derived output. It belongs in an output directory with its own hash and with a record of the command, utility version, algorithm, and base directory. The original evidence, forensic image, and working copy remain separate classes. See [[Evidence-Classification]] for the class model and [[Original-vs-Forensic-Image-vs-Working-Copy]] for the handling rules.

### Supported and unsupported conclusions

Supported conclusions include: the digests of named files at a stated time, agreement or disagreement between two digests, and detection of a file that is absent from a compared tree. A passing check supports byte sameness under the stated algorithm and scope.

Unsupported conclusions include authenticity, authorship, correct collection, and the absence of deliberate manipulation. A matching digest does not show that an image came from the device named in the label. A digest cannot reveal when a file was created. A hash of current bytes says nothing about deleted data that was never captured. See [[Evidence-Authenticity]] and [[Forensic-Soundness]].

### Reliability and limitations

- MD5 and SHA-1 have collision weaknesses; prefer SHA-256.
- The digest covers content bytes, not file name, size, timestamps, or permissions.
- A check from a different base directory reports false missing files.
- A manifest edited by hand can contain transcription errors.
- A hash cannot detect a change that occurred before the first hash was taken.
- A hash of an encrypted container verifies the container, not the plaintext inside.
- A known-hash match identifies identical bytes, not provenance.
- A digest cannot confirm that all relevant files were collected. See [[Missing-Log-Analysis]] for the related collection problem.

### Correlation

Use hash utilities at each evidence boundary. Compare source and image digests during acquisition with [[Forensic-Acquisition-Verification]]. Verify exported files with [[hashdeep]] when a whole-tree audit is needed. Confirm that a file parsed by [[Plaso]] or [[ExifTool]] is the same file that was hashed, by recording the path and digest together. Use [[Cryptographic-Hashing]] for the algorithm background and [[Event-Correlation]] for the method of linking independent evidence sources.

### Alternative explanations

A failed check has several explanations: a genuine content change, a wrong current directory, a different algorithm, a damaged manifest, a renamed or moved file, or a file created by an analysis tool in the same directory. A passing check also has limits: the manifest may cover only a subset of files, or the same wrong file may have been hashed twice. List the alternatives before writing a finding. A disciplined output directory removes several of these ambiguities at once.

---

## 4. Practical implementation

### Installation and privileges

GNU coreutils is present on most Linux distributions. On macOS, `shasum` is commonly available and GNU utilities may be installed through Homebrew with different names. PowerShell includes `Get-FileHash` on Windows, macOS, and Linux. No elevated rights are needed to hash a readable file. Elevated rights may be needed to read a raw device through a write blocker, but the examiner should follow the acquisition procedure rather than improvise device access.

All commands below are illustrative and were not executed in the preparation of this note. Validation status: NOT_TESTED. Check the installed version's help before using them in casework.

### Hashing one file

```bash
sha256sum /case/evidence/IMG-001.raw > /case/output/hashes/IMG-001.sha256
```

The command computes the SHA-256 digest of one raw image and writes the result to a manifest in a case output directory. The manifest line contains the digest and the supplied path. Expected output is one line. The exact digest depends on the image and must never be invented. Record the utility version beside the command.

### Producing tagged output

```bash
sha256sum --tag /case/evidence/IMG-001.raw > /case/output/hashes/IMG-001.tagged.sha256
```

The `--tag` option writes the algorithm name into the line, in the form `SHA256(file)= digest`. This avoids ambiguity when a case folder holds manifests from different algorithms. Confirm that the installed version supports `--tag` with `sha256sum --help`.

### Verifying a manifest

```bash
cd /case/evidence
sha256sum -c /case/output/hashes/IMG-001.sha256
```

Check mode reads the manifest and recomputes the digest of each listed path. The current directory must match the base used when the manifest was created. Expected output is one status line per valid entry. A nonzero exit status indicates a failure. Use `--status` in scripts so that the exit code alone drives the decision, and `--quiet` when only failures should appear.

### Recursive hashing of a directory tree

The standalone hash utilities do not recurse. Recursion comes from a companion utility such as `find`. The form below uses `find` with `-exec` and a plus terminator, which passes many paths to one hash invocation.

```bash
cd /case/working
find . -type f -exec sha256sum {} + > /case/output/hashes/working-before.sha256
sha256sum /case/output/hashes/working-before.sha256 > /case/output/hashes/working-before.self.sha256
```

The first line changes to the tree base so that recorded paths are relative. The second line hashes every regular file in the tree. The third line hashes the manifest itself, which supports a later claim that the manifest was not edited. The output file is written outside the hashed tree, so it does not appear in its own listing. A path with spaces is handled safely because `find` passes each path as a separate argument.

An alternative uses NUL-delimited paths for unusual file names:

```bash
cd /case/working
find . -type f -print0 | xargs -0 sha256sum > /case/output/hashes/working-before.sha256
```

The `-print0` and `-0` pair protects file names containing spaces, tabs, or newlines. Use this form when the tree contains unusual names. Both forms produce untagged lines that can be checked later from the same base directory.

### Legacy MD5 and SHA-1 compatibility

```bash
sha256sum /case/evidence/IMG-001.raw > /case/output/hashes/IMG-001.sha256
md5sum /case/evidence/IMG-001.raw > /case/output/hashes/IMG-001.md5
```

Compute both values when an older system or an existing case record uses MD5. Label the MD5 file as a legacy compatibility value. Do not replace the SHA-256 manifest with the MD5 manifest. If a reader sees only an unlabelled digest, they cannot know which algorithm produced it. See [[md5deep-Historical]] for guidance on reading old records.

### macOS and Perl shasum

```bash
shasum -a 256 /case/working/photo.jpg > /case/output/hashes/photo.sha256
shasum -a 1 /case/working/photo.jpg > /case/output/hashes/photo.sha1
```

The `-a` option selects the algorithm. The default for `shasum` is SHA-1, so always state the algorithm explicitly. Confirm the available values with `shasum --help` on the installed system.

### Windows PowerShell

```powershell
Get-FileHash -LiteralPath 'C:\case\evidence\IMG-001.raw' -Algorithm SHA256 |
  Select-Object Algorithm, Hash, Path |
  Format-List
```

The cmdlet returns an object with Algorithm, Hash, and Path fields. `-LiteralPath` treats the string exactly as typed, which avoids wildcard interpretation. Microsoft documents SHA-256 as the default algorithm. To save a portable text line, convert the object deliberately and record the chosen format, because the default object display is not a GNU manifest.

### OpenSSL alternative

```bash
openssl dgst -sha256 /case/working/photo.jpg
```

OpenSSL prints a tagged-style line. It is useful when OpenSSL is already part of the toolchain. Record the OpenSSL version, because output wording can change between releases.

### Illustrative output

```text
digest  relative/path/file.txt
SHA256(relative/path/file.txt)= digest
```

These lines are illustrative, not captured output. Real digests come from the files under examination. Do not copy illustrative values into a case record.

### Common errors and troubleshooting

| Symptom | Likely cause | Response |
|---|---|---|
| Every file reported missing | Wrong current directory | Change to the manifest base directory |
| One file fails, others pass | Content changed or wrong file selected | Inspect the path and re-hash a working copy |
| Parse error on a manifest line | Damaged or hand-edited line | Use `--warn` and reconstruct from a clean run |
| Check passes but list seems short | Manifest scope too narrow | Rebuild the manifest over the intended tree |
| New file appears in audit | Analysis wrote output into the hashed tree | Keep output in a separate directory |
| Command not found | Utility name differs by platform | Use the documented alternative for that system |

### Validation procedure

Generate the manifest twice on the same unchanged input and compare the manifest hashes. Run check mode immediately after generation; it should pass. In a disposable laboratory copy, change one byte in one file and confirm that check mode fails and names that file. Never perform this test on evidence. Record the utility name, version, algorithm, command, base directory, manifest hash, and check result. See [[Hash-Verification]] for the custody record that surrounds these steps.

---

## 5. Advanced techniques

### Bracketing an examination

A strong integrity workflow hashes a working copy before analysis and again after analysis. If the two manifests agree, the examiner can state that no content changed during the examination. The script below performs both runs and saves each manifest outside the examined tree.

```bash
#!/usr/bin/env bash
set -euo pipefail
BASE=/case/working
OUT=/case/output/hashes
cd "$BASE"
find . -type f -exec sha256sum {} + > "$OUT/working-before.sha256"
sha256sum "$OUT/working-before.sha256" > "$OUT/working-before.self.sha256"
sha256sum -c "$OUT/working-before.sha256" --quiet
```

The script sets a fixed base directory, writes a manifest, hashes the manifest, and runs a quiet check. The check should pass immediately after generation. Validation status: NOT_TESTED. In real use, repeat the check after analysis and compare the two manifest hashes.

### Cross-tool comparison

For a sample of files, compute digests with two independent utilities, such as `sha256sum` and `Get-FileHash`, or `sha256sum` and [[hashdeep]]. Agreement increases confidence in the command and the record. Disagreement usually means a different algorithm, a changed file, or a comparison of different paths. Document the comparison rather than assuming one tool is correct. See [[Tool-Output-Evaluation-Lab]] for the general evaluation method.

### Known-hash filtering

A digest can be compared with a list of known values to identify exact copies of common files. This is a triage aid only. A match identifies identical bytes, not a trusted source. An attacker can change a file and change its digest, and a legitimate update can remove a match. Use [[hashdeep]] audit mode when the task is a directory-wide comparison, and record the source and date of any known-hash list.

### Large-scale processing

Hashing many large files is input and output bound. Store manifests with case identifiers, dates, algorithms, and base directories in the file name or header. Keep one manifest per evidence class; do not mix original evidence, images, working copies, and derived output in a single list. A mixed manifest makes later interpretation ambiguous. See [[Evidence-Classification]].

### Encrypted and cloud evidence

A hash of an encrypted container verifies the container file. It says nothing about the plaintext inside, which is not directly observable until the container is decrypted with documented keys. Cloud exports arrive as files and are hashed like any other file. Record the export method and provider, because the digest protects the exported file and not the provider's source record. See [[Cloud-Evidence-Collection]] and [[Encrypted-Volumes]].

### Anti-forensic limits

A matching digest cannot reveal deliberate manipulation that happened before the first measurement. It cannot detect a crafted collision in a weak algorithm, which is one reason to prefer SHA-256. It cannot show that a file was selected for hashing from a complete set. For those questions, combine hashing with collection records, parser logs, and cross-source agreement. See [[Anti-Forensic-Concepts]] and [[Evidence-Preservation-Strategy]].

### Reporting rule

Write the result as an observation, not a conclusion. A good statement names the utility, version, algorithm, path base, and comparison result. It says that the computed digest matched or did not match the saved value. It does not say that the evidence is authentic or that the collection was correct. That discipline keeps a reliable technical check from being overstated in a report. See [[Forensic-Documentation]].

## Related notes

- [[Cryptographic-Hashing]] — algorithm concepts and weaknesses.
- [[Hash-Verification]] — custody rules around digest comparison.
- [[hashdeep]] — recursive manifests and audit mode.
- [[md5deep-Historical]] — why MD5 is now a compatibility value.
- [[Evidence-Classification]] and [[Original-vs-Forensic-Image-vs-Working-Copy]] — evidence classes.
- [[Forensic-Acquisition-Verification]] — source and image comparison.

## References

- [md5sum invocation, GNU Coreutils Manual 9.12](https://www.gnu.org/software/coreutils/manual/html_node/md5sum-invocation.html) — GNU Project. Accessed 2026-11-27.
- [sha2 utilities, GNU Coreutils Manual 9.12](https://www.gnu.org/software/coreutils/manual/html_node/sha2-utilities.html) — GNU Project. Accessed 2026-11-27.
- [cksum output modes, GNU Coreutils Manual 9.12](https://www.gnu.org/software/coreutils/manual/html_node/cksum-output-modes.html) — GNU Project. Accessed 2026-11-27.
- [cksum common options, GNU Coreutils Manual 9.12](https://www.gnu.org/software/coreutils/manual/html_node/cksum-common-options.html) — GNU Project. Accessed 2026-11-27.
- [Get-FileHash, PowerShell Documentation](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/get-filehash) — Microsoft. Accessed 2026-11-27.
- [NIST FIPS 180-4, Secure Hash Standard](https://csrc.nist.gov/pubs/fips/180-4/upd1/final) — NIST. Accessed 2026-11-27.
- [RFC 1321, The MD5 Message-Digest Algorithm](https://www.rfc-editor.org/rfc/rfc1321) — IETF. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006, historical guidance. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
