---
title: md5deep-Historical
aliases:
  - md5deep Historical Tool
  - md5deep Legacy Invocation
tags:
  - digital-forensics
  - evidence-integrity
  - tool
  - hashing
  - historical-tool
type: tool
category: evidence-analysis
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# md5deep-Historical

> [!info]+ Key idea
>
> md5deep is the original name of the hashdeep tool suite. It computed MD5 digests recursively and compared them against known lists. It is presented here as a historical tool because MD5 is unsuitable for security decisions and current casework should use hashdeep with SHA-256.

## 1. Fundamentals

### Definition and purpose

md5deep was created by Jesse Kornblum as a tool that could compute MD5 digests for many files and recurse through directories. It could also take a list of known hashes and report which input files did or did not match. The project later became the hashdeep suite, which adds more algorithms and an audit mode.

The original tool solved a practical problem in early digital forensics. Investigators needed to hash large evidence sets quickly and compare them with known-file lists. At the time, MD5 was a common default because it was fast and widely supported.

This note is labelled historical for two reasons. First, MD5 has known collision weaknesses and must not be used as a security control. Second, the same program behaves differently when invoked as `md5deep` instead of `hashdeep`. Understanding that difference helps a reader interpret old procedures. See [[hashdeep]] for current practice.

### Why the tool existed

Early forensic hashing workflows used MD5 because tools supported it and case law often referenced it. A recursive tool saved time compared with hashing each file separately. Known-hash comparison helped analysts identify files already seen in other cases or in operating system installations.

The security landscape changed. Research demonstrated practical MD5 collisions, which undermined its use for integrity claims where an adversary might craft data. Modern guidance prefers SHA-256. The learning value of md5deep is historical context and tool evolution, not current use.

### Terminology defined at first use

- MD5: a 128-bit message digest algorithm defined in RFC 1321. It is now considered broken for collision resistance.
- Collision: two different inputs that produce the same digest.
- Recursive hashing: hashing all files under a directory tree.
- Known hash list: a saved set of digests used for comparison.
- Digest: the numeric output of a hash function.
- SHA-256: a stronger hash algorithm from the SHA-2 family.
- Working copy: a verified duplicate of evidence. See [[Original-vs-Forensic-Image-vs-Working-Copy]].

### Supported operating systems and evidence formats

The suite builds on Windows, macOS, and Linux. The historical md5deep invocation operates on files and directories. Pre-built binaries from older releases may not run on modern systems. The project's latest documented release is version 4.4.

| Input | Historical use | Current recommendation |
|---|---|---|
| File or directory | Compute MD5 digests | Use hashdeep with SHA-256 |
| Known hash list | Identify matching files | Use hashdeep audit mode |
| Forensic image file | Hash the whole image | Use SHA-256 with a documented tool |

### A historically typical example

An investigator in the early 2000s created an MD5 manifest of a seized hard drive image and recorded it in the evidence log. A second investigator later hashed the working copy and compared the value. Today the same step should use SHA-256, while the old MD5 value may remain as historical case data.

## 2. Technical internals

### Architecture and components

md5deep and hashdeep share the same code base. The invocation name changes the option set and available features. The diagram shows the historical comparison flow.

```mermaid
flowchart TD
  A["Files or directory"] --> B["File walker"]
  B --> C["MD5 digest engine"]
  C --> D["Computed digests"]
  E["Known hash list"] --> F["Comparator"]
  D --> F
  F --> G["Matching and non-matching files"]
  G --> H["Report to standard output"]
```

The file walker enumerates files. The digest engine computes MD5 values. The comparator checks each digest against a known list. Results go to standard output. Unlike hashdeep audit mode, the historical mode did not enforce the same strict single-match rule.

### Why MD5 is no longer sufficient

MD5 produces a 128-bit value. Research showed that an attacker can construct two different inputs with the same MD5 digest. That breaks the assumption that different data always gives a different digest. In forensics this matters when integrity could be challenged in an adversarial context.

A matching MD5 value for an ordinary working copy is still useful as a change check. It is not strong evidence of authenticity. Report it as a compatibility value, not as the primary integrity control. See [[Evidence-Authenticity]] and [[Cryptographic-Hashing]].

### Installation and dependencies

Older installations used `sh bootstrap.sh`, `./configure`, `make`, and `make install`. The suite supported several platforms. Current users should install the maintained hashdeep package instead. Running a legacy binary from an untrusted source is not recommended.

### Interface and options

The historical md5deep invocation focused on MD5. Typical options included recursion, known-file comparison, and progress display. The maintained hashdeep invocation adds `-a` audit mode, `-k` known hash file, multiple algorithms via `-c`, verbose levels via `-v`, and JSON output via `-j`.

Because option parsing depends on the invocation name, old documentation can be misleading. Read `md5deep -h` from the installed build and compare with `hashdeep -h` before using a command.

### Evidence integrity behaviour

The tool reads files. It writes to standard output. Redirect output to a case output directory. A manifest or comparison result is derived output. Record the invocation name, version, algorithm, and command line in the case notes.

## 3. Forensic analysis

### Observable evidence

A digest is an observation about the bytes of a file at a moment. A comparison result is an observation about whether that digest appeared in a known list. Neither observation establishes authorship or authenticity.

### Artifact creation and storage location

Artefacts being hashed are created by systems and applications. The tool creates manifests and reports in the output directory. Keep them separate from evidence.

### Supported and unsupported conclusions

A historical md5deep comparison supports a statement that a digest matched a value in a list. It does not support a strong claim that the file is authentic or unmodified by a determined adversary. Current SHA-256 comparisons support stronger sameness claims but still do not prove authenticity.

### Reliability and limitations

- MD5 collision weakness.
- Legacy binary compatibility.
- Different option behaviour under the `md5deep` name.
- No metadata integrity check.
- No recovery of deleted data.
- Known-hash identification is limited to exact matches.

### Correlation

Use current [[hashdeep]] manifests with [[KAPE]] collections and [[FTK-Imager]] exports. For algorithm background, see [[Cryptographic-Hashing]]. For custody records, see [[Chain-of-Custody-Documentation]].

### Alternative explanations

A matching MD5 value can mean identical files or a deliberate collision. A non-match can mean a real change or a different manifest scope. State these alternatives, especially when relying on historical case records.

## 4. Practical implementation

### Historical command form

The command below illustrates the earlier style. It is not recommended for current casework. Validation status: NOT_TESTED; syntax reflects documented historical behaviour and was not executed.

```bash
md5deep -r -l /case/working > /case/output/hashes/legacy-md5.txt
```

`-r` recurses and `-l` uses relative paths. The manifest contains MD5 values and paths. Record it as historical data only.

### Current replacement

```bash
cd /case/working
hashdeep -r -l -c sha256 . > /case/output/hashes/current-sha256.txt
hashdeep -a -k /case/output/hashes/current-sha256.txt -r -l . \
  > /case/output/hashes/audit.txt
```

These lines generate and audit a SHA-256 manifest with the maintained invocation. Use this for current work. See [[hashdeep]] for a full explanation.

### Illustrative legacy manifest

```text
d41d8cd98f00b204e9800998ecf8427e,empty-file.txt
```

This is an illustrative MD5 value for an empty file. It is not captured output. Do not infer case data from it.

### Common errors and troubleshooting

| Symptom | Likely cause | Response |
|---|---|---|
| Unknown option | Using hashdeep flags with md5deep invocation | Check the help for the invoked name |
| Legacy binary will not start | Old build or missing runtime | Use the maintained package |
| Audit-style failure | Historical comparison has different rules | Use hashdeep audit mode |
| Weak integrity claim in report | MD5 described as secure | Revise the wording and add SHA-256 |

### Validation procedure

When reading an old case, record the exact tool name, version, and command. Compare any surviving files with SHA-256 as an additional check. If a historical MD5 value is the only record, state the limitation explicitly.

## 5. Advanced techniques

### Migration of legacy manifests

Convert an old MD5 manifest into a documented historical table. Re-hash available files with SHA-256 and store both values. Do not delete the original MD5 record, because it is part of the case history.

### Teaching tool evolution

Use md5deep and hashdeep in a laboratory to demonstrate how algorithm choice and invocation names change results. Generate a synthetic file set, hash it with both algorithms, and introduce a controlled change. See [[Hash-Verification-Lab]].

### Research context

MD5 collisions are a standard example in hash research. Explain the difference between collision resistance and simple change detection. A tool can still be useful for the latter while being unsuitable for the former.

### Reporting

If a legacy report relies on MD5, write a limitation statement. Say that the value supports a sameness check under non-adversarial assumptions. Add a stronger value where evidence is still available.

## Related notes

- [[hashdeep]] —current tool and audit mode.
- [[Cryptographic-Hashing]] —algorithm concepts and weaknesses.
- [[Hash-Verification]], [[Evidence-Authenticity]], [[Chain-of-Custody-Documentation]].

### Reading an old case record that used md5deep

A historical tool note is most useful when it helps a reader handle old evidence. This section describes how to approach a case file whose integrity record contains only md5deep values.

First, locate the original record. It should name the tool invocation, the version, the command line, the date, and the files hashed. If the command line is missing, the record is weak. A digest without a scope statement does not say whether one file, a directory, or an entire image was hashed. Record the missing information as a gap. Do not fill it in by guesswork.

Second, determine whether the input files still exist. If they do, compute SHA-256 values on working copies with a current tool such as [[hashdeep]]. Store the new values beside the historical MD5 values. Do not overwrite the old record. The two values document different moments and different algorithms.

Third, decide what the historical value can still support. An MD5 match between an old record and a current working copy supports a sameness check under non-adversarial assumptions. It does not rule out a crafted collision. In a routine integrity check where no adversary could influence the files, that distinction may be acceptable. In a contested case, it is not. Write the limitation in plain language.

| Historical record element | Interpretive value | Action today |
|---|---|---|
| MD5 value | Legacy sameness check | Add SHA-256 if source exists |
| Tool invocation name | Defines option behaviour | Record exactly as written |
| Version | Fixes known behaviour | Compare with release notes |
| File list | Defines scope | Verify against current inventory |
| Date and examiner | Part of custody record | Preserve unchanged |

Fourth, look for the invocation name. If the record says `md5deep`, the option behaviour differed from `hashdeep`. A procedure written for one name may not apply to the other. Older notes sometimes mix the two. Treat the command line as the authoritative description.

Fifth, write a short assessment. It should say what the historical value shows, what it cannot show, and what additional check was performed. This is more useful than declaring the old record invalid. Old records are part of case history. They should be preserved and explained, not silently replaced.

### Teaching comparison exercise

A laboratory exercise can show the practical difference between the two algorithms without using real evidence. Create a small set of synthetic files. Generate MD5 and SHA-256 manifests. Modify one file in a copy and re-run both. Both algorithms detect the change. This demonstrates that MD5 still works as a simple change detector.

Then explain the different threat model. Collision resistance assumes an adversary can design two inputs with the same digest. In that setting MD5 fails. The exercise shows why a tool can be useful for one purpose and unsuitable for another. See [[Cryptographic-Hashing]].

A second exercise compares invocation names. Run the historical `md5deep` command and the current `hashdeep` command on the same synthetic folder with equivalent intent. Compare option errors and output format. Record the differences. This teaches why tool documentation must name the exact binary.

Do not publish synthetic manifests as if they came from a case. Do not use real personal data in the exercise. Keep the generated files in a disposable directory and remove them when the exercise ends. See [[Hash-Verification-Lab]] for the wider lab method.

### Migration guidance

When an organisation migrates from MD5 manifests to SHA-256, the migration is a process, not a single command. Keep the old manifests. Generate new ones for every file still available. Record which files could not be re-hashed and why. A file that no longer exists retains only its historical value; say so.

Update templates and checklists so that future cases record the algorithm explicitly. This prevents a reader from assuming that an unlabelled digest is MD5 or SHA-256. See [[Evidence-Integrity-Verification-Report-Template]] and [[Chain-of-Custody-Documentation]].

Training should include the reason for the change, not just the new command. An examiner who understands why MD5 is weak is less likely to reintroduce it for convenience.

### Handling mixed legacy and modern manifests

Some case folders contain both md5deep and hashdeep manifests. They must not be merged into one table without an algorithm column. A digest value alone does not say which algorithm produced it. Add an explicit algorithm field to every row. Keep the original manifests unchanged.

A second issue is invocation name. A file named `md5deep` in an old procedure may refer to a binary that behaved differently from modern `hashdeep`. Record the name as written. If the binary still exists, run its help and record the output. Do not assume that a modern flag works with the historical invocation.

| Manifest field | Why it matters | Risk if omitted |
|---|---|---|
| Algorithm | Defines comparison semantics | MD5 and SHA-256 values confused |
| Invocation name | Defines option behaviour | Modern flags assumed incorrectly |
| Version | Fixes known behaviour | Reproducibility lost |
| Base directory | Defines relative paths | False missing files |
| Date | Places value in custody timeline | Historical context lost |

A third issue is scope. A legacy manifest may cover only one directory rather than an entire image. Without a scope statement, a reader may treat the manifest as complete. Record what was hashed.

When migrating records:

1. Inventory every legacy manifest.
2. Record algorithm, invocation, version, and date where available.
3. Re-hash surviving files with SHA-256.
4. Store new values beside old ones, never instead of them.
5. Mark files that cannot be re-hashed.
6. Update templates to require an algorithm field.
7. Train examiners on why the change matters.

Consider an old case where only an MD5 value survives for a forensic image, and the image no longer exists. The value can still be compared with a newly acquired copy if one is obtainable. A match supports sameness under non-adversarial assumptions. It cannot strengthen into a claim of authenticity. State that limitation clearly. See [[Evidence-Authenticity]].

### Closing guidance

The historical label is not a judgement about the people who used the tool. It is a statement about what current casework should rely on. Old MD5 records are part of the case history and should be preserved exactly as written. New records should use SHA-256 with an explicit algorithm field. When both exist, present them side by side with their dates and explain that the older value provides a weaker sameness check. This approach respects the record without overstating what it proves. A reader should finish this note able to explain why a tool can be useful for change detection and unsuitable for adversarial integrity claims. See [[Cryptographic-Hashing]] and [[Hash-Verification]].

### One more historical scenario

Consider an old case where the only integrity record is a line in a logbook: an MD5 value and a file name, with no tool version and no date. That record is weak but not worthless. It supports a limited sameness check if the file still exists. It does not tell you the scope of the original hash operation or whether the value was copied correctly into the logbook. The examiner should transcribe it exactly, note the missing fields, and add a SHA-256 value from the current copy. The report should not upgrade the old value into a stronger claim. Preserving the weakness is part of accurate reporting. See [[Evidence-Handling-Errors]].

### Why precision in wording matters

Writers sometimes say that an old MD5 value proves the evidence was not changed. That sentence is too strong. A digest can show that two byte sequences are identical at the moment they are compared. It cannot show that nobody with the ability to influence the data created a collision. In an ordinary desktop examination this distinction may have little practical effect. In a dispute where an adversary controlled the file, it matters a great deal. Write the weaker, accurate statement and let the reader decide how much weight it carries.

Precision also helps when an old record is incomplete. If the tool version and command line are missing, say that they are missing. Do not reconstruct them from memory. A record that says "unknown command, MD5 only, date unrecorded" is more useful than a confident guess. It tells the next examiner exactly what cannot be verified. This habit applies to every tool note in the vault, not only to historical ones. See [[Forensic-Documentation]].

## References

- [hashdeep/md5deep Repository](https://github.com/jessek/hashdeep) — Jesse Kornblum. Accessed 2026-11-27.
- [RFC 1321, The MD5 Message-Digest Algorithm](https://www.rfc-editor.org/rfc/rfc1321) — IETF. Accessed 2026-11-27.
- [NIST FIPS 180-4, Secure Hash Standard](https://csrc.nist.gov/pubs/fips/180-4/upd1/final) — NIST. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006, historical guidance. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
