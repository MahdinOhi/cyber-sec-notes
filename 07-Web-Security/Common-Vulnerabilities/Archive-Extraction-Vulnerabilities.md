---
title: Archive Extraction Vulnerabilities
aliases:
  - Archive Extraction
  - Zip Slip
  - Decompression Bomb
tags:
  - web-security
  - file-security
  - archives
  - vulnerability
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Archive Extraction Vulnerabilities

> [!info]+ Key idea
>
> An archive stores many files and the paths where they belong. If an application extracts an untrusted archive without checking each entry, a member can write outside the destination directory. Archives can also contain symbolic links or compressed data that expands to enormous size. Safe extraction validates every entry and enforces limits.

## 1. Fundamentals

### Definition

An archive is a single file that packages other files and directories. Common formats include ZIP and TAR. Each member has a name that may include a path. Extraction is the process of writing those members to a directory.

An archive extraction vulnerability occurs when the application extracts untrusted members without confining their paths or limiting their size. A member name with parent segments can write outside the target directory. This pattern is often called Zip Slip when it occurs in ZIP files.

### Why archives are risky

An archive is a bundle of filenames. Those filenames come from the attacker. A developer may validate the archive's outer name but forget to validate the names inside. The extraction library writes whatever the member names say.

Two other risks follow:

- A member can be a symbolic link that points outside the destination.
- Compressed data can expand far beyond its compressed size, exhausting disk space or memory. This is called a decompression bomb.

### Simple illustrative example

A lab application lets users upload a ZIP file and extracts it into a temporary directory. A learner creates an archive whose member name contains parent segments and observes that a file appears outside the intended directory. This is illustrative and confined to the lab.

### Terminology

- Member: one file or directory entry inside an archive.
- Zip Slip: extraction that writes a member outside the target directory.
- Decompression bomb: compressed data that expands to a very large size.
- Canonical path: a resolved path with navigation segments removed.
- Symbolic link: a filesystem entry that points to another path.

### Importance

Archive handling appears in upload workflows, backup restore features, plugin installers, and document viewers. It relates to [[Path-Traversal]], [[Symbolic-Link-Attacks]], and [[Unsafe-File-Uploads]].

## 2. Technical internals

### Archive member structure

A ZIP entry stores a filename string and compressed data. A TAR entry stores a name, type flag, size, and other metadata in a header block. The type flag can mark a regular file, a directory, or a symbolic link.

The name may contain:

- Relative navigation segments.
- Absolute paths starting with a slash or drive letter.
- Backslash separators.
- Long paths.
- Unusual characters.

### Extraction flow

```mermaid
flowchart TD
  A["Archive uploaded"] --> B["Open archive with library"]
  B --> C["List members and names"]
  C --> D{"Validate each name and type"}
  D -->|Invalid| E["Reject whole archive"]
  D -->|Valid| F["Compute destination path"]
  F --> G{"Destination inside target and size within limits?"}
  G -->|No| E
  G -->|Yes| H["Write member and count totals"]
```

The diagram places validation before any write. A safe extractor validates all members first, then extracts. Partial extraction on failure can leave a confusing state, so a two-phase approach is preferred.

### Path resolution in extraction

For each member, the application must resolve the destination exactly as the operating system will. The resolved path must be inside the target directory. The check should use real paths so that symbolic links in the destination cannot redirect the write.

### Decompression limits

Limits should cover:

- Total uncompressed bytes across all members.
- Number of members.
- Size of any single member.
- Compression ratio, which can flag a bomb.
- Time allowed for extraction.

These limits prevent a small upload from consuming large resources.

### Symbolic link members

If an archive contains a symbolic link entry, extraction may create a link inside the destination. A later member can then write through that link to a path outside. The safest policy is to reject all symbolic link and special entries in untrusted archives.

## 3. Security analysis

### Threat model

The attacker controls the archive bytes, including member names and types. The server extracts into a directory it trusts. The attacker wants to write outside that directory or exhaust resources.

### Attack surface

- Archive upload endpoints.
- Plugin and theme installers.
- Backup restore features.
- Document preview tools that unpack files.

### Root cause

The root cause is trusting member metadata from an untrusted archive and allowing the extraction library to interpret it without confinement.

### Affected components

- Extraction libraries.
- Application validation logic.
- Filesystem permissions and destination directory.
- Resource limits in the runtime.

### Prerequisites

1. An upload or import feature accepts archives.
2. The application extracts members.
3. Member names and types are not validated.
4. The server process can write to the target location.

### Mechanism

The attacker crafts a member name that resolves outside the destination. The extractor writes the member to that path. Alternatively, the attacker includes a symbolic link entry and writes through it, or supplies a compressed member that expands to a huge size.

### Impact

- Arbitrary file write within the permissions of the server process.
- Overwrite of code or configuration.
- Creation of executable content in served directories.
- Denial of service through disk or memory exhaustion.
- Defeat of upload directory confinement.

### Detection

Review extraction code for calls that write members without a containment check. Add tests with archives containing navigation segments, absolute paths, symbolic links, and large expansion. Monitor disk usage spikes during upload processing.

### Limitations

- Checking only the archive's outer filename is insufficient.
- A lexical path check does not stop symbolic link following.
- Size limits must consider total expansion, not just the compressed file size.

## 4. Practical implementation

### Vulnerable Python extraction

```python
# Lab only. Do not deploy.
import zipfile
from pathlib import Path

def extract(uploaded_path):
    target = Path("/srv/lab/extracted")
    with zipfile.ZipFile(uploaded_path) as archive:
        archive.extractall(target)
```

`extractall` writes each member under the target based on the member name. A name with parent segments can escape.

### Corrected Python extraction

```python
# Lab-safe: validate all members first, then extract with limits.
import zipfile
from pathlib import Path

TARGET = Path("/srv/lab/extracted").resolve()
MAX_TOTAL = 20 * 1024 * 1024

def extract_safe(uploaded_path):
    with zipfile.ZipFile(uploaded_path) as archive:
        members = archive.infolist()
        if len(members) > 200:
            raise ValueError("Too many members")
        total = 0
        for member in members:
            name = member.filename
            if not name or "\x00" in name:
                raise ValueError("Invalid member name")
            destination = (TARGET / name).resolve()
            if TARGET not in destination.parents and destination != TARGET:
                raise ValueError("Member escapes target")
            total += member.file_size
            if total > MAX_TOTAL:
                raise ValueError("Archive too large")
        for member in members:
            data = archive.read(member)
            destination = (TARGET / member.filename).resolve()
            destination.parent.mkdir(parents=True, exist_ok=True)
            destination.write_bytes(data)
```

The corrected function validates every member before writing any data. It rejects names that escape the target, limits member count and total size, and writes only regular data. ZIP entries in this example do not carry executable link semantics in the same way as TAR; for TAR, reject non-regular entries explicitly. Dependencies are Python 3.11; no third-party package is required.

### Corrected TAR handling concept

```python
# Lab-safe: reject link and special entries in untrusted TAR files.
import tarfile

def is_regular(member):
    return member.isfile() or member.isdir()

def safe_tar_extract(tar_path):
    with tarfile.open(tar_path) as archive:
        if not all(is_regular(m) for m in archive.getmembers()):
            raise ValueError("Unsupported member type")
```

The helper rejects symbolic links, hard links, devices, and other special types. Path validation from the previous block must also be applied.

### Corrected Express.js concept

Node.js has no built-in ZIP extractor in the standard library. Use a maintained package and apply the same two-phase validation. The following pseudocode shows the checks in words rather than a specific package API.

```javascript
// Illustrative validation flow, not executable code.
// 1. Open archive with a maintained library.
// 2. For each entry, reject names containing navigation or absolute paths.
// 3. Resolve the destination and confirm it starts with the target plus a separator.
// 4. Reject link and special entry types.
// 5. Sum uncompressed sizes and reject if above the limit.
// 6. Only then write all entries.
```

This block is deliberately not executable because package APIs vary by version. The explanation is the important part: the same rules apply regardless of language.

### Testing method

1. In the lab, create harmless archives with a normal member, a member containing parent segments, and a member with a very large declared size.
2. Submit each to the vulnerable extractor and observe the behavior.
3. Submit each to the corrected extractor and confirm rejection or safe extraction.
4. Label outputs as illustrative. Do not extract untrusted archives on a production host.

## 5. Advanced topics

### Sandboxed extraction

Run extraction in a container with a read-only filesystem except for a dedicated output directory. Even if a path check fails, the process cannot write elsewhere. This is a strong mitigation for complex archive formats.

### Streaming and quotas

Large archives should be extracted with streaming and a per-request disk quota. Track usage by user account so that repeated uploads cannot exhaust shared storage. Clean up partial output on failure.

### Supply chain concerns

Archives are a common way to deliver plugins and updates. Verify a digital signature before extraction. Signature verification establishes that the archive came from a trusted publisher; path validation still protects against a compromised publisher archive.

### Trade-offs

Rejecting symbolic link entries may break legitimate archives that use links. For public upload features, that break is acceptable. If links are required, resolve each link target and confine it to the destination before creating it.

> [!note]+ Related notes
>
> Path rules in [[Path-Traversal]], links in [[Symbolic-Link-Attacks]], upload storage in [[Unsafe-File-Uploads]], and temporary cleanup in [[Temporary-File-Vulnerabilities]].

### Worked archive member trace (illustrative)

The following lab archive contains two harmless members. No real file is written outside the lab directory.

```text
member 1 name: docs/readme.txt   size: 120 bytes
member 2 name: ../../outside.txt size: 40 bytes
```

A permissive extractor writes the first member inside the target and the second outside it. The path in the second member is not validated; the library trusts the archive. A safe extractor validates every name before writing any member and rejects the whole archive because the second name escapes.

```text
validation result: member 2 escapes target
action: reject archive, write nothing
```

A third case contains a symbolic link member followed by a regular file whose path goes through that link. Even if both names look contained, the write lands outside. This is why untrusted archives should reject link entries entirely.

### Decompression limits in detail

A small compressed member can expand to a very large size. The declared uncompressed size in a TAR header or a ZIP directory is useful for a pre-check, but it is supplied by the archive author and may lie. Enforce limits during streaming as well as before extraction. Track total bytes written, number of members, and the largest single member. Reject when any limit is exceeded and remove partial output.

Compression ratio is a useful signal. An extremely high ratio often indicates a bomb. It is not a proof, because highly repetitive text compresses well. Use ratio as an additional check, not the only one.

### Two-phase extraction

A safe extractor works in two phases. Phase one lists members, validates names, rejects special types, and sums declared sizes. Phase two writes members only if phase one succeeded. This avoids a half-extracted directory when a later member is invalid.

The destination directory should be created with restrictive permissions and should be private to the request. A shared directory allows one user's extraction to interfere with another's. Use a generated directory name and remove it after processing.

### Format differences

ZIP entries carry names and compression data. ZIP does not generally carry symbolic links in the same way as TAR, though some implementations support Unix modes. TAR has an explicit type flag for links, devices, and directories. Always reject non-regular entries in untrusted TAR archives. Other archive formats have their own metadata; treat every format-specific feature as suspicious until proven safe.

### Common mistakes

- Validating only the outer archive filename.
- Extracting with a one-line convenience function.
- Checking names lexically without resolving them.
- Allowing symbolic link entries.
- Trusting the declared uncompressed size.
- Leaving partial output after a failed extraction.
- Extracting into a directory that is served by the web server.

### Defense summary

Validate all members first, reject names that escape the target, reject link and special entries, enforce size and count limits, extract into a private directory, and clean up. For high-risk workflows, run extraction in a container with a read-only filesystem except for the output directory.

> [!note]+ Related notes
>
> Path rules in [[Path-Traversal]], links in [[Symbolic-Link-Attacks]], upload storage in [[Unsafe-File-Uploads]], and temp cleanup in [[Temporary-File-Vulnerabilities]].

### Designing the extraction boundary

Treat extraction as a parser boundary. Raw archive bytes enter one helper. The helper lists members, validates names and types, applies size limits, and returns a safe list of entries. Only then does a second function write files. This separation makes it easy to test the validation logic independently of the filesystem.

The helper should reject any name that is absolute, contains a drive letter, contains a navigation segment, or resolves outside the target. It should reject special entry types. It should cap member count, total size, and per-member size. A single error type lets callers map all failures to a uniform response.

### Quotas and cleanup

Assign a disk quota per user or per request. Track bytes written during extraction and stop when the quota is reached. Create the destination directory with a generated name and restrictive permissions. Remove it after processing, even on error. A periodic sweep removes abandoned directories from interrupted requests.

### Trusted versus untrusted archives

Not every archive needs the same treatment. An archive produced by your own build pipeline and verified by signature may be safe. An archive uploaded by a user is not. Keep two separate paths. The trusted path may allow links if the workflow needs them. The untrusted path should reject them. Never let a user-supplied flag select the trusted path.

### Detection signals

Alert on archive members with navigation segments, absolute paths, or link types. These are rare in legitimate uploads and common in hostile archives. Track the compression ratio of processed archives. A very high ratio may indicate a bomb, though repetitive text can also produce it. Combine signals rather than relying on one.

### Verification checklist

1. All members are validated before any write.
2. Names that escape the target are rejected.
3. Link and special entries are rejected for untrusted input.
4. Size, count, and depth limits are active.
5. Extraction uses a private generated directory.
6. Cleanup runs on success and failure.

### Common mistakes revisited

- Using a convenience extraction function on user input.
- Validating the archive name but not member names.
- Trusting declared sizes without streaming checks.
- Extracting into a served directory.
- Leaving partial output after rejection.

### Historical background of archive flaws

Archive formats were designed to bundle files with their paths. Extraction tools trusted those paths. Researchers showed that a member name containing parent segments could write outside the destination directory. The pattern became known as Zip Slip when it appeared in ZIP handling across many languages.

A second class of flaws involved special members such as symbolic links. A link entry could be created inside the destination and a later member could write through it. A third class involved compressed data that expanded to an enormous size, exhausting disk or memory. Modern guidance addresses all three: validate paths, reject special entries, and enforce limits.

### Worked lab exercise for safe extraction

A learner creates three harmless lab archives. The first contains normal files. The second contains a member with parent segments. The third declares a very large uncompressed size. A permissive extractor writes the first and third and escapes with the second. A hardened extractor validates all members first and rejects the second and third without writing anything.

The learner then creates an archive with a link entry and confirms that the hardened extractor rejects it. The exercise is repeated with a TAR file and a check that rejects non-regular entries. All archives are harmless and output is labelled illustrative.

### Operational guidance

Wrap extraction in a single helper that validates before writing. Create a private destination directory with a generated name and restrictive permissions. Apply disk quotas and remove the directory after processing. Log rejection reasons internally and alert on navigation segments or link entries, which are rare in legitimate uploads.

Keep trusted and untrusted pipelines separate. A signed archive from the build system may use different rules from a user upload. Never let a request flag select the trusted path.

### Trade-offs

Rejecting link entries breaks archives that legitimately use them. For public upload features that is acceptable. Where links are required, resolve and confine each target before creating it. Streaming extraction with quotas adds code but prevents a small upload from consuming large resources.

### Residual risk and review cadence

The residual risk is a new archive format or a new member type that the validation helper does not recognise. Maintain the helper so that unknown formats are rejected by default rather than passed to a permissive library.

Review the helper when a compression library is upgraded. Add a case to the lab corpus for each new member type discovered in research. Confirm that link and special entries remain rejected for untrusted input after every change.

### Final note

An archive is a set of instructions to a filesystem, not a passive container. Validate all members before writing any of them, reject special entries, and enforce limits during streaming. The lab archives in this note are harmless, but they exercise the same control points that a hostile archive would target.

## References

- [OWASP File Upload Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [CWE-22: Improper Limitation of a Pathname to a Restricted Directory](https://cwe.mitre.org/data/definitions/22.html) — MITRE. Accessed 2026-11-26.
- [CWE-409: Improper Handling of Highly Compressed Data](https://cwe.mitre.org/data/definitions/409.html) — MITRE. Accessed 2026-11-26.
- [Python zipfile documentation](https://docs.python.org/3/library/zipfile.html) — Python Software Foundation. Accessed 2026-11-26.
- [Python tarfile documentation](https://docs.python.org/3/library/tarfile.html) — Python Software Foundation. Accessed 2026-11-26.
- [Snyk: Zip Slip vulnerability research](https://security.snyk.io/research/zip-slip-vulnerability) — Snyk. Accessed 2026-11-26.
- [PortSwigger Web Security Academy: File upload vulnerabilities](https://portswigger.net/web-security/file-upload) — PortSwigger. Accessed 2026-11-26.
- [Node.js fs documentation](https://nodejs.org/api/fs.html) — Node.js contributors. Accessed 2026-11-26.
