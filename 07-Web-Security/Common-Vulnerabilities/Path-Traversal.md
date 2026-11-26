---
title: Path Traversal
aliases:
  - Directory Traversal
  - Dot Dot Slash
tags:
  - web-security
  - path-traversal
  - file-security
  - vulnerability
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Path Traversal

> [!info]+ Key idea
>
> Path traversal happens when an application builds a filesystem path from user input without confining the result to an intended directory. Special path segments such as `..` move upward in the directory tree. The server then reads or writes a file outside the folder the developer intended.

## 1. Fundamentals

### Definition

Path traversal, also called directory traversal, is a vulnerability where user input changes the file path that a server accesses. The input may contain relative navigation segments or absolute paths. The resulting file operation escapes the base directory.

A relative path is interpreted from a starting directory. The segment `..` means "parent directory". A path such as `uploads/../private/note.txt` refers to a file outside `uploads`. An absolute path starts at the filesystem root, such as `/etc/passwd` on Linux or `C:\Windows\win.ini` on Windows.

### Why path traversal exists

Applications often accept a filename to decide which file to serve. Examples include download endpoints, image viewers, template loaders, and log viewers. The developer assumes the filename will name a file inside a known folder. If the application joins that filename to a base directory without checking the result, the assumption fails.

### Simple illustrative example

A lab endpoint serves files from a folder named `public`. It builds a path by concatenating the base directory with a user-supplied name. A learner supplies a name containing parent segments and observes that a file outside `public` is returned. This is illustrative and confined to a local lab.

### Terminology

- Base directory: the folder that the application intends to expose.
- Canonical path: the fully resolved path with navigation segments removed.
- Relative path: a path interpreted from a starting directory.
- Absolute path: a path interpreted from the filesystem root.
- File descriptor: a reference that the operating system uses to access an open file.

### Importance

Path traversal is one of the oldest and most common web vulnerabilities. It appears in the OWASP Top 10 2025 under A01 Broken Access Control and was A01 in 2021. Related notes include [[Arbitrary-File-Read-and-Write]], [[Symbolic-Link-Attacks]], and [[Secure-Upload-and-Download]].

## 2. Technical internals

### Path resolution

Operating systems resolve paths by processing segments in order. A `.` segment refers to the current directory. A `..` segment moves to the parent. A leading slash selects the root. Multiple slashes and trailing slashes are usually collapsed. On Windows, both forward and backslash separators may be accepted.

The crucial point is that normalization happens at the operating system layer when a file is opened. A validation function that inspects the raw string before normalization can disagree with the operating system about which file is opened.

### Request and response flow

```mermaid
flowchart TD
  A["User supplies filename parameter"] --> B["Application joins with base directory"]
  B --> C["Optional string filter"]
  C --> D["Operating system resolves path"]
  D --> E["File opened and read"]
  E --> F["Contents returned to user"]
```

The diagram shows the gap. The filter at step C inspects a string. The resolution at step D produces the real path. Safe code checks the resolved path.

### Encoding layers

A filename may be encoded in a URL with percent escapes. The web framework decodes the URL parameter before the application sees it. If validation happens before decoding, encoded navigation segments pass the check. If validation happens after one decode but a second decode occurs later, the same problem returns. The rule is to validate the exact value that will be used in the file operation, after all decoding.

### Null bytes

Older languages and runtimes treated a null byte as a string terminator, so a check could see one path while the operating system opened another. Modern runtimes generally reject null bytes in paths. Defensive code should still reject them explicitly because legacy components may remain.

### Windows specifics

Windows accepts both `/` and `\` as separators in many application programming interfaces. Drive letters and universal naming convention (UNC) paths add more forms. Cross-platform code must handle both separator styles or reject separators entirely in user input.

### Symbolic links

A symbolic link, or symlink, is a filesystem entry that points to another path. Even a correctly normalized path can lead outside the base directory if a symlink inside that directory points elsewhere. This is covered in [[Symbolic-Link-Attacks]].

## 3. Security analysis

### Threat model

The attacker controls a value that becomes part of a filesystem path. The server has access to files outside the intended directory. The attacker wants to read or write a file that should not be exposed.

### Attack surface

- Download endpoints that accept a filename.
- Image and document viewers that accept a path.
- Template and theme loaders.
- Backup and export features.
- Log viewers that accept a log name.
- Any path stored in a database and later used in a file operation.

### Root cause

The root cause is treating a user-supplied path fragment as trusted and failing to verify that the final resolved path stays inside an approved root.

### Affected components

- Application path-building code.
- Web framework parameter decoding.
- Operating system path resolution.
- File system permissions.

### Prerequisites

1. A user-controlled value reaches a file operation.
2. The value can include navigation segments or an absolute path.
3. The application does not confine the resolved path.
4. The server process has permission to access the target file.

### Mechanism

The attacker supplies a path fragment containing navigation segments. The application joins it to a base directory. The operating system resolves the combined string. The resolved path points outside the base directory. The file operation succeeds and the data is returned or overwritten.

### Impact

- Reading configuration files and secrets.
- Reading source code and credentials.
- Writing files into unexpected locations, which can lead to code execution in some frameworks.
- Disclosure of operating system files.
- Defeat of access controls that assume the file is inside a safe folder.

### Detection

Review code for path construction with string concatenation. Search for `open`, `read`, `send_file`, `sendFile`, and similar calls whose argument contains a request parameter. Add runtime checks that log the resolved path and flag any path outside the approved root.

### Limitations

- Blocking the literal string `..` is incomplete because of encoding and separator variants.
- A path check that uses string prefixes can be fooled by a sibling directory with a similar name.
- A correct lexical check still does not handle symlinks; use a real-path check as well.

## 4. Practical implementation

### Vulnerable Django example

```python
# Lab only. Do not deploy.
from django.http import HttpResponse
from pathlib import Path

BASE = Path("/srv/lab/public")

def download(request):
    name = request.GET.get("file", "")
    data = (BASE / name).read_bytes()
    return HttpResponse(data, content_type="application/octet-stream")
```

The view joins the base directory with a user-supplied name. Parent segments can move the resolved path outside `BASE`.

### Corrected Django example

```python
# Lab-safe: resolve then verify containment.
from django.http import HttpResponse, HttpResponseBadRequest
from pathlib import Path

BASE = Path("/srv/lab/public").resolve()

def download_safe(request):
    name = request.GET.get("file", "")
    if not name or "\x00" in name:
        return HttpResponseBadRequest("Invalid name")
    candidate = (BASE / name).resolve()
    if BASE not in candidate.parents:
        return HttpResponseBadRequest("Path not allowed")
    if not candidate.is_file():
        return HttpResponseBadRequest("Not a file")
    data = candidate.read_bytes()
    return HttpResponse(data, content_type="application/octet-stream")
```

The corrected view resolves both the base and the candidate, then checks containment using the parent relationship. This handles navigation segments and absolute paths. A real-path check also resolves symlinks. Dependencies are Python 3.11 and Django.

### Vulnerable Express.js example

```javascript
// Lab only. Do not deploy.
const express = require("express");
const fs = require("node:fs");
const path = require("node:path");

app.get("/download", (req, res) => {
  const data = fs.readFileSync(path.join("/srv/lab/public", req.query.file));
  res.send(data);
});
```

`path.join` removes navigation segments but does not confine the result to the base directory. A path with enough `..` segments still escapes.

### Corrected Express.js example

```javascript
// Lab-safe: verify containment after resolution.
const BASE = path.resolve("/srv/lab/public");

app.get("/download-safe", (req, res) => {
  const name = String(req.query.file || "");
  if (!name || name.includes("\0")) {
    return res.status(400).send("Invalid name");
  }
  const candidate = path.resolve(BASE, name);
  if (candidate !== BASE && !candidate.startsWith(BASE + path.sep)) {
    return res.status(400).send("Path not allowed");
  }
  fs.readFile(candidate, (err, data) => {
    if (err) return res.status(404).send("Not found");
    res.type("application/octet-stream").send(data);
  });
});
```

The safe handler resolves the candidate and checks that it starts with the base directory plus a separator. The separator matters because `/srv/lab/publicity` starts with the string `/srv/lab/public` but is not inside it. For symlink safety, use `fs.realpath` before the containment check. Dependencies are Node.js 20 or later and Express.

### Testing method

1. Create a lab directory with a public file and a private file outside it.
2. Request the public file through both endpoints and confirm success.
3. Request a name with navigation segments through the vulnerable endpoint and confirm the private file is returned.
4. Repeat through the corrected endpoint and confirm rejection.
5. Label outputs as illustrative. Do not test paths on systems you do not own.

## 5. Advanced topics

### Allowlist of identifiers

The strongest defense avoids paths entirely. Assign each downloadable file an identifier and store the real path in a database. The client sends the identifier. The application looks up the path and serves it. User input never becomes a path fragment.

### Interaction with uploads

An upload feature may write files whose names come from the client. If that name contains navigation segments, the write can escape the upload directory. Filename handling is covered in [[File-Extension-and-Filename-Handling]] and safe upload design in [[Unsafe-File-Uploads]].

### Archives and links

Archive extraction can recreate traversal paths inside a zip or tar file. Symlinks inside an archive can point outside the extraction directory. These cases are covered in [[Archive-Extraction-Vulnerabilities]] and [[Symbolic-Link-Attacks]].

### Trade-offs

Real-path checks require the target to exist, which can complicate error handling. They also add a filesystem call. The cost is small compared with the protection. Use lexical checks for early rejection and real-path checks for final authorization.

> [!note]+ Related notes
>
> Read and write impact in [[Arbitrary-File-Read-and-Write]], inclusion in [[Local-and-Remote-File-Inclusion]], symlinks in [[Symbolic-Link-Attacks]], and safe handling in [[Secure-Upload-and-Download]].

### Worked request and response trace (illustrative)

The following lab trace shows a download endpoint backed by a public directory. All paths are local lab paths. No real file outside the lab is read.

```http
GET /download?file=notes.txt HTTP/1.1
Host: lab.example.local
```

The application joins `notes.txt` to the base directory and reads it. The response is normal.

```http
HTTP/1.1 200 OK
Content-Type: application/octet-stream

Public lab note.
```

A name containing repeated parent segments changes the resolved path. The application joins it to the same base, but the operating system resolves the segments upward and reaches a file outside the public directory. The response then contains that file's content. The string filter, if any, saw a different path from the one the operating system opened.

A corrected endpoint returns a uniform rejection.

```http
HTTP/1.1 400 Bad Request
Content-Type: text/plain

Path not allowed
```

The error does not reveal whether the failure came from the name check or the containment check. Uniform errors reduce information leakage during testing.

### Normalization order and encoding layers

A request parameter passes through several decoding stages. The web server decodes the URL path and query. The framework may decode form encoding again. Application code may call an unquote helper. Each stage can turn an encoded separator or dot into a real one. Validation must run on the final value that reaches the file operation.

If validation runs earlier, an encoded navigation segment passes. If validation runs later but the file operation decodes again, the same problem returns. The practical rule is to decode exactly once at a known boundary, then resolve and authorize the path. Do not pass the original encoded value into a file call.

### Windows and cross-platform issues

Windows accepts both forward slashes and backslashes as separators in many interfaces. A validator that only looks for forward slashes misses the other form. Windows also reserves device names and treats trailing dots and spaces specially. A path that is harmless on Linux may resolve differently on Windows. Cross-platform code should reject separators in user input entirely and use a generated name for storage.

Universal naming convention paths begin with a double backslash and refer to network resources. A filter that checks only for a leading slash misses them. A containment check on the resolved real path handles them because the operating system resolves them to a location outside the base.

### Common mistakes

- Blocking the literal `..` without decoding.
- Checking that the path starts with the base string. A sibling directory with a similar prefix passes.
- Forgetting the separator after the base, so `/data/publicity` matches `/data/public`.
- Resolving the path but then opening the original string.
- Ignoring symbolic links inside the base directory.
- Allowing absolute paths because they are easier to construct.
- Returning detailed errors that reveal which check failed.
- Using the client filename as the storage name in an upload feature.

### Defense summary

Use an identifier when possible. The client sends a key, the server looks up a stored path, and the user never supplies a path fragment. When a path must be accepted, resolve it with a standard library, verify containment against a resolved base, reject symbolic links, and use a fixed set of allowed names if the feature permits. Pair this with a process account that has access only to the application directories.

> [!note]+ Related notes
>
> Read and write impact in [[Arbitrary-File-Read-and-Write]], inclusion in [[Local-and-Remote-File-Inclusion]], links in [[Symbolic-Link-Attacks]], and safe design in [[Secure-Upload-and-Download]].

### Historical background of path traversal

Path traversal was one of the first web vulnerabilities to be widely documented. Early web servers served files from a directory and allowed user input to select the file. Developers quickly learned that parent segments could escape that directory. Filters that removed the literal sequence were bypassed with encoding, and filters that decoded once were bypassed with double encoding.

The history shows a clear pattern. Textual filters fail because the operating system resolves paths after the filter runs. The durable fix is to resolve the path and verify containment against a resolved base. Modern frameworks provide safe file-serving helpers, but a custom path join can still bypass them.

### Worked lab exercise for containment checks

A learner creates a public directory and a private file outside it. A Django endpoint joins a request parameter to the public directory. The learner requests a normal file and confirms success. The learner then requests a name with parent segments and observes that the vulnerable version returns the private file.

The corrected endpoint resolves both the base and the candidate, then checks containment using the parent relationship. The learner repeats the request and confirms rejection. The learner then places a symbolic link inside the public directory and repeats again, confirming that a real-path check rejects it.

The exercise is repeated with an Express.js route. The learner tries a sibling directory whose name starts with the base string. This case demonstrates why a separator must be included in the containment check. All files are dummy lab files and output is labelled illustrative.

### Operational guidance

Treat every file operation as a security-relevant event. Log the requested name, the resolved path, and the decision. Alert on resolved paths outside the approved base. Keep the application process account narrow so that a failed check does not automatically grant access to the whole filesystem.

Review upload and download features together. They often share path-building code. A fix applied only to downloads leaves uploads exposed. A shared helper that resolves and confines paths for both operations removes the inconsistency.

### Research and trade-offs

Research on path handling emphasises real-path checks and identifier-based design. An identifier removes the path from user control entirely. Real-path checks are a practical fallback when a path must be accepted. The trade-off is an extra filesystem operation and the need to handle paths that do not yet exist. The cost is minor compared with the risk of unrestricted file access.

### Threat model summary

The asset is data outside the intended directory. The attacker controls a path fragment. The entry point is a download, preview, or import field. The assumption that fails is that joining a name to a base directory keeps the result inside that directory.

The threat actor may be any user who can supply a name. The attacker's capability is choosing separators, navigation segments, and encodings. The impact is disclosure of secrets or, for write operations, modification of files.

The defender's controls are resolved-path containment checks, real-path validation, generated names, and narrow process permissions. An identifier-based design removes the path from user control entirely.

Verification evidence includes tests with navigation segments, encoded forms, sibling directories with similar prefixes, and symbolic links. Record which check stopped each case and keep the tests in the regression suite.

### Residual risk and review cadence

A real-path check is only valid at the instant it runs on a path that other processes can change. Keep application directories under exclusive control so that the check cannot be raced. Where that is not possible, operate on an opened descriptor rather than on a name.

Review every file operation when a new feature is added. Confirm that the shared containment helper is used and that no code path builds a path from a request field. Re-run the traversal corpus after framework upgrades.

## References

- [OWASP Path Traversal](https://owasp.org/www-community/attacks/Path_Traversal) — OWASP. Accessed 2026-11-26.
- [CWE-22: Improper Limitation of a Pathname to a Restricted Directory](https://cwe.mitre.org/data/definitions/22.html) — MITRE. Accessed 2026-11-26.
- [Python pathlib documentation](https://docs.python.org/3/library/pathlib.html) — Python Software Foundation. Accessed 2026-11-26.
- [Node.js path documentation](https://nodejs.org/api/path.html) — Node.js contributors. Accessed 2026-11-26.
- [Django documentation: send_file utilities](https://docs.djangoproject.com/en/stable/ref/request-response/) — Django Software Foundation. Accessed 2026-11-26.
- [OWASP File Upload and Path Traversal guidance](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [PortSwigger Web Security Academy: Directory traversal](https://portswigger.net/web-security/file-path-traversal) — PortSwigger. Accessed 2026-11-26.
- [RFC 3986: Uniform Resource Identifier Generic Syntax](https://www.rfc-editor.org/rfc/rfc3986) — IETF. Accessed 2026-11-26.
