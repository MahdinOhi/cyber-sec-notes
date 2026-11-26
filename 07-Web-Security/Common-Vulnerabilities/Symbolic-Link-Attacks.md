---
title: Symbolic Link Attacks
aliases:
  - Symlink Attacks
  - Symbolic Link File Vulnerabilities
tags:
  - web-security
  - file-security
  - filesystem
  - vulnerability
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Symbolic Link Attacks

> [!info]+ Key idea
>
> A symbolic link is a filesystem entry that points to another path. A path check can pass while the actual file operation follows the link to a different location. Safe code resolves real paths, refuses to follow links in untrusted directories, and uses operations that fail if a path is already a link.

## 1. Fundamentals

### Definition

A symbolic link, shortened to symlink, is a special file that contains a reference to another path. When an application opens the link, the operating system redirects the operation to the target. The link itself contains no file data.

A symbolic link attack occurs when an attacker places or controls a symbolic link in a directory that the application trusts, and the application then reads or writes through it. The path looks safe, but the real destination is elsewhere.

### Why symlinks matter

Path validation often works on the textual path. It resolves `..` segments and checks containment. That check sees the link path, not the link target. The operating system follows the link when the file is opened. The authorization decision and the file operation therefore concern different files.

### Simple illustrative example

In a lab, a directory contains a symbolic link whose name is an allowed filename but whose target is a file outside the allowed directory. An application that checks the name and then opens it will read the target. An application that resolves the real path first will reject it. This is illustrative and local.

### Terminology

- Link target: the path stored inside a symbolic link.
- Real path: the path after following all links and resolving navigation segments.
- Hard link: a different kind of link that points to the same underlying data, not a path.
- Dangling link: a symbolic link whose target does not exist.
- Following a link: letting the operating system redirect an operation to the target.

### Importance

Symbolic links defeat lexical path checks. They matter in uploads, archive extraction, temporary files, and shared directories. Related notes include [[Path-Traversal]], [[Archive-Extraction-Vulnerabilities]], and [[Temporary-File-Vulnerabilities]].

## 2. Technical internals

### How the operating system follows links

When a process opens a path, the operating system walks each component. If a component is a symbolic link, the kernel replaces it with the target and continues. This happens below the application. A string check in application code cannot see the result unless the application explicitly resolves the path.

### Real path resolution

A real path operation resolves navigation segments and follows links, returning the final canonical path. Python's `Path.resolve()` and Node.js `fs.realpath()` perform this function. A containment check against the real path is meaningful because it reflects what will be opened.

### Race conditions

A time-of-check to time-of-use issue arises when an application resolves a real path, checks it, and later opens the original path. Between the two steps, an attacker with local access can replace the file with a link. The defense is to operate on a file descriptor obtained at the time of the check, or to use open flags that refuse to follow links.

### Open flags

On Linux-like systems, the `O_NOFOLLOW` flag makes an open operation fail if the final component is a symbolic link. Python exposes this through `os.open` with `os.O_NOFOLLOW`. This is useful when writing into directories that other processes can modify.

### Archive links

An archive can contain a symbolic link member. Extraction may create the link, and a later member may write through it. The safest policy for untrusted archives is to reject all link entries, as described in [[Archive-Extraction-Vulnerabilities]].

### Flow diagram

```mermaid
flowchart TD
  A["User provides file name"] --> B["Lexical path check passes"]
  B --> C["Open operation follows symbolic link"]
  C --> D["Real file accessed outside allowed directory"]
  A --> E["Real path resolution first"]
  E --> F{"Real path inside allowed root?"}
  F -->|No| G["Reject"]
  F -->|Yes| H["Open with no follow flag where supported"]
```

The diagram contrasts the flawed and safe sequences. The safe path resolves first and then opens in a way that does not reintroduce the link.

## 3. Security analysis

### Threat model

The attacker can create a symbolic link in a directory the application uses, or supply an archive that contains one. The server has permission to read or write the link target. The attacker wants the application to operate on the target.

### Attack surface

- Upload directories writable by multiple users.
- Temporary directories with predictable names.
- Archive extraction.
- Backup restore operations.
- Any path that is checked lexically and then opened by name.

### Root cause

The root cause is authorizing a path string while the file operation follows links to a different object.

### Affected components

- Path validation code.
- File open operations.
- Archive extractors.
- Filesystem permissions on shared directories.

### Prerequisites

1. The attacker can create a link in a directory the application uses.
2. The application checks the link path rather than the real path.
3. The server process can access the link target.

### Mechanism

The attacker creates a symbolic link with an allowed name pointing to a forbidden target. The application validates the name and opens it. The operating system follows the link and accesses the forbidden target.

### Impact

- Arbitrary file read through a link.
- Arbitrary file write to the link target.
- Overwrite of configuration or code when the target is meaningful.
- Defeat of directory confinement.

### Detection

Inspect directories used by the application for unexpected symbolic links. Review code for lexical checks followed by open operations on the original path. Add tests that place a link with an allowed name and confirm that the application rejects it.

### Limitations

- Real path checks are only valid at the instant they run. A local attacker with write access to the directory may still race the operation.
- `O_NOFOLLOW` protects the final component but not intermediate components. Each component in a writable path needs care.
- Windows symbolic links and junctions have different semantics and require platform-specific handling.

## 4. Practical implementation

### Vulnerable Django read

```python
# Lab only. Do not deploy.
from django.http import HttpResponse
from pathlib import Path

BASE = Path("/srv/lab/uploads")

def read_file(request):
    name = request.GET.get("name", "")
    target = BASE / name
    return HttpResponse(target.read_text())
```

The view checks nothing and opens the path directly. A symbolic link inside `uploads` redirects the read.

### Corrected Django read

```python
# Lab-safe: resolve real path and verify containment.
from django.http import HttpResponse, HttpResponseBadRequest
from pathlib import Path

BASE = Path("/srv/lab/uploads").resolve()

def read_file_safe(request):
    name = request.GET.get("name", "")
    if not name or "\x00" in name:
        return HttpResponseBadRequest("Invalid name")
    candidate = (BASE / name).resolve()
    if BASE not in candidate.parents:
        return HttpResponseBadRequest("Path not allowed")
    if candidate.is_symlink():
        return HttpResponseBadRequest("Links not allowed")
    return HttpResponse(candidate.read_text(), content_type="text/plain")
```

The corrected view resolves the real path before the check and explicitly rejects symbolic links. Dependencies are Python 3.11 and Django. In a directory writable by other local users, add an open with `os.O_NOFOLLOW` and operate on the resulting descriptor.

### Vulnerable Express.js write

```javascript
// Lab only. Do not deploy.
const fs = require("node:fs");
const path = require("node:path");

app.post("/write", (req, res) => {
  fs.writeFileSync(path.join("/srv/lab/uploads", req.body.name), req.body.content);
  res.send("saved");
});
```

### Corrected Express.js write

```javascript
// Lab-safe: real path check before writing.
const fs = require("node:fs");
const path = require("node:path");

const BASE = fs.realpathSync("/srv/lab/uploads");

app.post("/write-safe", (req, res) => {
  const candidate = path.resolve(BASE, String(req.body.name || ""));
  if (!candidate.startsWith(BASE + path.sep)) {
    return res.status(400).send("Path not allowed");
  }
  let real;
  try {
    real = fs.realpathSync(candidate);
  } catch {
    real = candidate; // target may not exist yet
  }
  if (real !== candidate && !real.startsWith(BASE + path.sep)) {
    return res.status(400).send("Link target not allowed");
  }
  fs.writeFileSync(candidate, String(req.body.content || ""), { flag: "wx" });
  res.send("saved");
});
```

The safe handler checks both the lexical and real paths and uses a create-new flag to avoid overwriting an existing link. Dependencies are Node.js 20 or later and Express.

### Testing method

1. In the lab, create a symbolic link inside the upload directory that points to a harmless file outside it.
2. Request the link name through the vulnerable endpoint and confirm the target content is returned.
3. Repeat through the corrected endpoint and confirm rejection.
4. Confirm that a normal file still works in the corrected endpoint.
5. Label outputs as illustrative.

## 5. Advanced topics

### Descriptor-based access

Open the file first with safe flags, then validate the descriptor's real path. Because the descriptor is tied to the opened object, a later link swap cannot redirect it. This is the strongest pattern where the runtime supports it.

### Container and permission design

Make upload directories owned by the application process and not writable by other users. In a container, mount them as dedicated volumes. Removing local write access from other principals removes the ability to plant links in the first place.

### Windows differences

Windows supports symbolic links and junctions with different privileges and behavior. Cross-platform code should use a platform-specific library and should test both environments. A check that works on Linux may not transfer directly.

### Trade-offs

Rejecting all symbolic links can break legitimate workflows that use links. For public upload directories, that is usually acceptable. Where links are required, resolve and confine each target before use.

> [!note]+ Related notes
>
> Path rules in [[Path-Traversal]], archive entries in [[Archive-Extraction-Vulnerabilities]], temp files in [[Temporary-File-Vulnerabilities]], and safe delivery in [[Secure-Upload-and-Download]].

### Worked link trace (illustrative)

The following lab setup uses a harmless link. No real file outside the lab is read.

```text
allowed path: /srv/lab/uploads/report.txt
link target:  /srv/lab/private/secret.txt
```

An application checks that the requested name is `report.txt` and that it is inside the upload directory. Both checks pass on the textual path. The operating system follows the link when the file is opened and reads the private file. The application never sees the target.

A safe application resolves the real path first.

```text
resolved path: /srv/lab/private/secret.txt
containment check: fail
action: reject
```

The difference is which path the decision used. The real path is the only one that reflects the file that will be opened.

### Race conditions in detail

A real-path check is valid only at the moment it runs. If another process can modify the directory, it can replace a regular file with a link after the check and before the open. The gap is small but repeatable. The defense is to open the file first with flags that refuse to follow links, then validate the descriptor. A descriptor refers to the object that was opened, so a later replacement of the name cannot redirect it.

Intermediate components matter too. A no-follow flag on the final component does not protect a directory earlier in the path. Keep all directories in the path outside the control of other users.

### Platform differences

Linux and macOS symbolic links are path references. Windows symbolic links and junctions have different semantics and different privilege requirements. A junction can redirect a directory component rather than a file. Cross-platform code should use a maintained library that handles both systems and should test on each target platform.

### Detection and monitoring

Inspect directories used by the application for unexpected links. A periodic job can list link entries and alert on any that were not created by the application. Review code for lexical checks followed by opens by name. Add tests that plant a harmless link with an allowed name and confirm rejection.

### Common mistakes

- Checking the name and opening the original path.
- Resolving the path but then closing and reopening by name.
- Assuming a no-follow flag protects the whole path.
- Allowing symbolic link entries in untrusted archives.
- Running the web process in a directory writable by other local users.
- Ignoring Windows junctions.

### Defense summary

Resolve real paths and verify containment, reject link entries in untrusted input, use no-follow open flags where supported, and keep application directories under exclusive control. Operate on descriptors rather than names once a file is opened.

> [!note]+ Related notes
>
> Path rules in [[Path-Traversal]], archive entries in [[Archive-Extraction-Vulnerabilities]], temp files in [[Temporary-File-Vulnerabilities]], and safe delivery in [[Secure-Upload-and-Download]].

### Link types and their behaviour

A symbolic link stores a path. When the operating system resolves it, the stored path replaces the link name. A relative link is interpreted from the directory that contains the link. An absolute link starts at the filesystem root. Both can escape an allowed directory.

A hard link is different. It points to the same underlying data as another name and cannot refer to a path that does not exist. Hard links cannot cross filesystems. They can still confuse an application that assumes a name uniquely identifies a file. On Windows, junctions redirect directory components and behave similarly to symbolic links for path resolution.

### Race-resistant patterns

The strongest pattern opens the file first with a flag that refuses to follow a final link, then validates the descriptor. The descriptor stays tied to the object that was opened. A later change to the name cannot redirect it. Where the language does not expose that flag, use a private directory that no other principal can write to. Removing write access removes the ability to plant a link.

### Interaction with archives and uploads

An uploaded archive may contain a link entry. A permissive extractor creates it, and a later member writes through it. Reject link entries from untrusted archives. An upload feature that accepts a client filename may allow an attacker to replace a previously uploaded file with a link. Generate names and use exclusive creation so that an existing entry causes an error rather than being reused.

### Detection and forensics

A periodic job can enumerate link entries in application directories and compare them with an expected list. An unexpected link is an incident indicator. File integrity monitoring can detect a regular file replaced by a link. Keep logs of the real path used for sensitive operations so that an investigation can reconstruct what was accessed.

### Verification checklist

1. The application resolves real paths before authorization.
2. Link entries in untrusted archives are rejected.
3. Upload names are generated and created exclusively.
4. Application directories are not writable by other principals.
5. A test plants a harmless link and confirms rejection.
6. Windows behaviour is tested on a Windows host.

### Common mistakes revisited

- Checking the textual path and opening by name.
- Resolving once and then reopening later.
- Assuming a no-follow flag protects directory components.
- Ignoring junctions on Windows.
- Treating a link inside an allowed directory as safe.

### Historical background of link attacks

Symbolic links were introduced to make filesystems flexible. A link could point to a file in another location without duplicating data. Multi-user systems soon showed that a predictable path in a shared directory could be replaced by a link, causing a privileged program to write somewhere unintended. Runtime libraries added helpers that create unique files with exclusive creation and no-follow behaviour.

Web applications inherited the problem through uploads, temporary files, and archive extraction. A link placed inside an allowed directory can redirect a file operation outside it. The fix is the same as in the original setting: resolve real paths, refuse to follow links where possible, and keep directories under exclusive control.

### Worked lab exercise with a harmless link

A learner creates a private directory and a public directory in the lab. A harmless symbolic link in the public directory points to a file in the private directory. A vulnerable Django view reads the link name and returns the private file. The corrected view resolves the real path and rejects it.

The learner then repeats the exercise with a write operation and confirms that the corrected handler fails safely. An archive containing a link entry is submitted to a permissive extractor and then to a hardened extractor. The hardened extractor rejects the entry. The Express.js version repeats the read case with real path resolution.

All files are dummy lab files. Output is labelled illustrative. No real system is accessed.

### Operational guidance

Audit application directories for unexpected links and alert on any that were not created by the application. Keep upload and temporary directories owned by the application process. Do not grant write access to other local users. In containers, mount these directories as dedicated volumes with restrictive settings.

Review archive extraction code to ensure that link entries are rejected for untrusted input. Review write handlers to ensure that they use exclusive creation and do not follow existing links.

### Trade-offs

Rejecting all links can break legitimate archives and workflows. For public upload features that is acceptable. Where links are genuinely needed, resolve each target and confine it to the destination before creating it. That requires more code and careful testing on each platform.

### Residual risk and review cadence

A real-path check can be raced if another principal can write the directory. The durable mitigation is exclusive control of application directories. Verify ownership and permissions on each deployment rather than assuming the container image is correct.

Audit application directories for unexpected links on a fixed schedule. Treat any link that the application did not create as an incident indicator. Review archive extraction code at the same time to confirm that link entries remain rejected.

### Final note

A symbolic link makes the textual path and the accessed object different things. Security decisions must concern the object. Resolve real paths, refuse links in untrusted input, and keep directories under exclusive control. The harmless lab link in this note demonstrates the mismatch without touching any file outside the test directory.

## References

- [CWE-59: Improper Link Resolution Before File Access](https://cwe.mitre.org/data/definitions/59.html) — MITRE. Accessed 2026-11-26.
- [CWE-22: Improper Limitation of a Pathname to a Restricted Directory](https://cwe.mitre.org/data/definitions/22.html) — MITRE. Accessed 2026-11-26.
- [Python pathlib documentation](https://docs.python.org/3/library/pathlib.html) — Python Software Foundation. Accessed 2026-11-26.
- [Python os documentation: open flags](https://docs.python.org/3/library/os.html#os.open) — Python Software Foundation. Accessed 2026-11-26.
- [Node.js fs documentation](https://nodejs.org/api/fs.html) — Node.js contributors. Accessed 2026-11-26.
- [Linux man page: open(2)](https://man7.org/linux/man-pages/man2/open.2.html) — Linux man-pages project. Accessed 2026-11-26.
- [OWASP File Upload Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Microsoft Learn: Symbolic Links and Junctions](https://learn.microsoft.com/en-us/windows/win32/fileio/symbolic-links-and-junctions) — Microsoft. Accessed 2026-11-26.
