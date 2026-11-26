---
title: Arbitrary File Read and Write
aliases:
  - Arbitrary File Read
  - Arbitrary File Write
tags:
  - web-security
  - file-security
  - path-traversal
  - vulnerability
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Arbitrary File Read and Write

> [!info]+ Key idea
>
> Arbitrary file read lets an attacker obtain the contents of a file the server can access. Arbitrary file write lets an attacker create or overwrite a file. Both stem from letting user input choose a filesystem path. Write is usually more dangerous because it can change application behavior.

## 1. Fundamentals

### Definition

An arbitrary file read vulnerability allows an attacker to read a file outside the area the application intends to expose. An arbitrary file write vulnerability allows an attacker to create or modify a file outside the intended area. The word arbitrary means the attacker can choose the target within the permissions of the server process.

Read and write are different capabilities. Read exposes secrets. Write changes state. A write into a directory that the application executes can lead to code execution. A write into a configuration file can change how the application behaves on restart.

### How the two arise

Both arise from the same root pattern: a user-controlled value becomes part of a path passed to a file operation. Read operations include download endpoints, renderers, and log viewers. Write operations include upload handlers, export features, cache writers, and temporary file creation.

### Simple illustrative example

A lab application lets users save a profile photo under an uploads folder. The filename comes from the client. If the name contains navigation segments, the file can be written outside uploads. In a separate read feature, the same kind of input can retrieve a file outside a public folder. Both examples are illustrative and local.

### Terminology

- Confined path: a path verified to stay inside an approved directory.
- Overwrite: replacing the contents of an existing file.
- Permissions: operating system rules that decide which processes may read or write a file.
- Atomic write: writing to a temporary file and then moving it into place so that partial files are not exposed.

### Importance

Arbitrary file read appears in the OWASP Top 10 2025 under A01 Broken Access Control. Arbitrary file write can escalate to code execution and is treated as high severity. Related notes include [[Path-Traversal]], [[Unsafe-File-Uploads]], and [[Temporary-File-Vulnerabilities]].

## 2. Technical internals

### Read flow

```mermaid
flowchart TD
  A["User supplies file name"] --> B["Application joins to base directory"]
  B --> C["Resolve path with operating system"]
  C --> D["Open file for reading"]
  D --> E["Return bytes to user"]
```

### Write flow

```mermaid
flowchart TD
  A["User supplies file name and content"] --> B["Application joins to base directory"]
  B --> C["Resolve path with operating system"]
  C --> D["Open file for writing"]
  D --> E["Existing file overwritten or new file created"]
```

The two diagrams are almost identical. The difference is the operation at the end. Because the path handling is the same, a single containment check can protect both.

### File permissions as a boundary

The operating system enforces permissions. Even if path selection is flawed, the process cannot read or write files that its account cannot access. This is why applications should run with a dedicated low-privilege account. Permissions are mitigation, not prevention, because the application often needs access to sensitive files to function.

### Race conditions in writes

A write operation may check that a file does not exist and then create it. Between those steps, another process can change the filesystem state. This is a time-of-check to time-of-use issue. Atomic operations, such as opening with a create-new flag, remove the gap.

### Symbolic links in writes

If a write target is a symbolic link that points outside the base directory, the write follows the link. A containment check on the link path passes, but the real write lands elsewhere. Use real-path checks and avoid following links when writing to untrusted directories. See [[Symbolic-Link-Attacks]].

## 3. Security analysis

### Threat model

The attacker controls a path fragment and, for write, the content. The server process has filesystem access beyond the intended directory. The attacker wants to read secrets or place content in a meaningful location.

### Attack surface

- Download and preview endpoints.
- Upload and import features.
- Export and report generators.
- Cache and temporary file writers.
- Log file selectors.

### Root cause

The root cause is insufficient confinement of a user-influenced path, combined with a process that has broader filesystem access than the feature requires.

### Affected components

- Path-building code.
- File operation functions.
- Web server process account and permissions.
- Application directories and configuration files.

### Prerequisites

1. A user-controlled value reaches a file operation.
2. The resolved path is not confined.
3. The server process has permission on the target.
4. For read, the data is returned; for write, the content is persisted.

### Mechanism

The attacker crafts a path that resolves outside the intended directory. The operating system performs the requested operation. Data is disclosed or content is written.

### Impact

Read impact:

- Disclosure of credentials, keys, and configuration.
- Disclosure of source code.
- Disclosure of operating system files.

Write impact:

- Placement of executable content in a served directory.
- Modification of configuration.
- Overwrite of application data.
- Denial of service through deletion or corruption.

### Detection

Review all file operations for user-influenced arguments. Log the resolved real path for each operation. Alert on writes outside approved directories. File integrity monitoring can detect unexpected changes to configuration and code files.

### Limitations

- Read requires a return channel. Blind read may still be possible through error differences.
- Write may be blocked by permissions even when path handling is flawed.
- Not every writable location is useful to an attacker.

## 4. Practical implementation

### Vulnerable read in Django

```python
# Lab only. Do not deploy.
from django.http import HttpResponse
from pathlib import Path

def read_log(request):
    name = request.GET.get("name", "app.log")
    return HttpResponse(Path("/srv/lab/logs").joinpath(name).read_text())
```

The view reads a log file selected by the user without confinement.

### Corrected read in Django

```python
# Lab-safe: confined read with real path check.
from django.http import HttpResponse, HttpResponseBadRequest
from pathlib import Path

BASE = Path("/srv/lab/logs").resolve()
ALLOWED = {"app.log", "access.log"}

def read_log_safe(request):
    name = request.GET.get("name", "app.log")
    if name not in ALLOWED:
        return HttpResponseBadRequest("Log not allowed")
    target = (BASE / name).resolve()
    if BASE not in target.parents:
        return HttpResponseBadRequest("Path not allowed")
    return HttpResponse(target.read_text(), content_type="text/plain")
```

The corrected view uses an allowlist of names and a real-path containment check. Even if an allowlist entry were changed to include navigation, the containment check would stop it. Dependencies are Python 3.11 and Django.

### Vulnerable write in Express.js

```javascript
// Lab only. Do not deploy.
const fs = require("node:fs");
const path = require("node:path");

app.post("/save", (req, res) => {
  const target = path.join("/srv/lab/uploads", req.body.filename);
  fs.writeFileSync(target, req.body.content);
  res.send("saved");
});
```

The handler writes content to a path built from client input.

### Corrected write in Express.js

```javascript
// Lab-safe: generate names server-side and confine writes.
const crypto = require("node:crypto");
const fs = require("node:fs");
const path = require("node:path");

const BASE = path.resolve("/srv/lab/uploads");

app.post("/save-safe", (req, res) => {
  const extension = path.extname(String(req.body.filename || ""));
  if (![".txt", ".png"].includes(extension)) {
    return res.status(400).send("Extension not allowed");
  }
  const name = crypto.randomUUID() + extension;
  const target = path.resolve(BASE, name);
  fs.writeFile(target, String(req.body.content || ""), { flag: "wx" }, (err) => {
    if (err) return res.status(500).send("Write failed");
    res.send("saved");
  });
});
```

The safe handler ignores the client-supplied name except for its extension, generates a random name, and uses the `wx` flag so that an existing file is never overwritten. Dependencies are Node.js 20 or later and Express.

### Testing method

1. Create a lab directory with an allowed file and a sensitive file outside it.
2. Request the sensitive file through the vulnerable read endpoint and confirm disclosure.
3. Repeat through the corrected endpoint and confirm rejection.
4. Attempt a write outside the upload directory through both endpoints.
5. Label outputs as illustrative. Do not test real systems.

## 5. Advanced topics

### Atomic writes

Write to a temporary file in the same directory and then move it into place with an atomic rename. This prevents partial files from being served and reduces race windows. Temporary files must be created with unique names and restrictive permissions. See [[Temporary-File-Vulnerabilities]].

### Immutable infrastructure

If application code and configuration are immutable and deployed from a pipeline, an arbitrary write to those locations has limited effect because the next deployment replaces them. Writable state should be confined to a data volume with no execution permission.

### Container considerations

A container filesystem can be read-only except for specific mounted volumes. This is a strong mitigation for write flaws. Read flaws still need application controls because configuration and environment data remain readable.

### Trade-offs

Allowlists restrict flexibility but remove the path from the trust path. Generated names prevent overwrite but require a database mapping to original names. The cost is small compared with the risk of unrestricted writes.

> [!note]+ Related notes
>
> Path mechanics in [[Path-Traversal]], uploads in [[Unsafe-File-Uploads]], links in [[Symbolic-Link-Attacks]], temporary files in [[Temporary-File-Vulnerabilities]], and safe design in [[Secure-Upload-and-Download]].

### Worked read and write traces (illustrative)

The following traces use local lab directories. No real file outside the lab is accessed.

```http
GET /read?name=public.txt HTTP/1.1
Host: lab.example.local
```

The application joins the name to a base directory and returns the bytes. A name containing parent segments changes the resolved path in the vulnerable version. The operating system opens a file outside the base, and the content is returned.

```http
HTTP/1.1 200 OK
Content-Type: text/plain

Sensitive lab value.
```

A corrected endpoint rejects the name before opening anything.

```http
HTTP/1.1 400 Bad Request
Content-Type: text/plain

Path not allowed
```

For writes, the request body carries both a name and content.

```http
POST /save HTTP/1.1
Content-Type: application/json

{"name":"../outside.txt","content":"lab marker"}
```

The vulnerable handler writes outside the upload directory. The corrected handler ignores the supplied name except for its extension, generates a random name, and opens with a create-new flag. An existing file is never overwritten.

### Read versus write severity

Read discloses information that already exists. Write changes the system. Write is usually considered more severe because it can create executable content or modify configuration. A write into a directory that the web server executes can lead to code execution. A write into a configuration file can change behaviour after restart. A write into a user's home directory can be a stepping stone to further access.

The two capabilities are not independent. A read flaw can reveal a path that makes a write flaw useful. A write flaw can place a file that a read flaw later exposes. Fix both together by confining every path.

### Atomic writes and their importance

An atomic write avoids exposing partial files. The application writes to a unique temporary file in the same directory and then moves it into place with a single rename. If the process crashes mid-write, the final path still holds the old version. This pattern also reduces race windows because the final name is created only when the content is complete.

Temporary files used in this pattern need unique names and restrictive permissions, as described in [[Temporary-File-Vulnerabilities]]. The move should stay inside the same filesystem so that it is atomic.

### Permission boundaries as mitigation

Run the application under a dedicated account with narrow filesystem permissions. It should be able to read application code and write only to a specific data directory. If a path flaw appears, the process cannot reach files outside those permissions. This is mitigation rather than prevention, because the application often needs to read some sensitive configuration. Still, it limits the blast radius considerably.

Containers can make the filesystem read-only except for mounted volumes. This is a strong mitigation for write flaws. Read flaws remain possible because configuration and environment data are still present.

### Common mistakes

- Joining user input to a base directory and assuming the result stays inside it.
- Checking the path before decoding the parameter.
- Using a string prefix check without a trailing separator.
- Resolving the path but opening the original string.
- Overwriting an existing file instead of using create-new semantics.
- Allowing a client name to decide the storage location.
- Giving the web process write access to code directories.

### Defense summary

Use an identifier for every stored object. When a name is unavoidable, resolve the path, verify containment against a resolved base, reject links, generate a server-side name, and open with exclusive creation. Combine this with narrow process permissions and atomic writes. The complete design is in [[Secure-Upload-and-Download]].

> [!note]+ Related notes
>
> Path rules in [[Path-Traversal]], uploads in [[Unsafe-File-Uploads]], links in [[Symbolic-Link-Attacks]], temporary files in [[Temporary-File-Vulnerabilities]], and safe handling in [[Secure-Upload-and-Download]].

### Distinguishing read and write primitives

A read primitive returns bytes. Its value depends on which files are readable by the process and whether the response channel exposes them. A write primitive changes bytes. Its value depends on where the write lands and what the system does with that location. Both are dangerous, but write usually offers more paths to escalation.

A write into a directory that the web server executes can place active content. A write into a configuration file can change behaviour after restart. A write into a temporary directory can be combined with a link attack described in [[Symbolic-Link-Attacks]]. A write into a log file can be combined with log injection. Treat every write sink as high severity until confinement is proven.

### Designing a safe file service

A safe file service exposes two operations: store an object under a generated key and retrieve an object by key. Neither operation accepts a path. The service owns the storage directory and creates names internally. Authorization is checked on retrieval. This design removes the input that makes traversal possible.

### Atomic replacement

Where a file must be updated, write to a new temporary file and rename it into place. The rename is a single operation on the same filesystem. Readers see either the old file or the new file, never a partial write. Set permissions on the temporary file before the rename so that the final file never has broad permissions.

### Detection and logging

Log the requested key, the resolved path, the operation, and the result. Alert on resolved paths outside the storage root. Monitor for writes to code or configuration directories. File integrity monitoring provides a second signal for changes that bypass application logging. Keep logs free of file content.

### Verification checklist

1. No user field becomes part of a path.
2. Reads are confined to a resolved base directory.
3. Writes use generated names and exclusive creation.
4. Replacement uses rename from a temporary file.
5. The process account has narrow permissions.
6. A cross-user retrieval test fails.

### Common mistakes revisited

- Treating a read flaw as low severity because credentials are not obvious.
- Allowing overwrite when create-new was intended.
- Resolving a path after the file is opened.
- Giving the web process write access to code directories.
- Logging file content instead of metadata.

### Historical background of file access flaws

Applications have accepted filenames since the earliest web forms. Early flaws involved a download endpoint that joined user input to a directory. The fix was to reject parent segments. That fix failed under encoding and on different platforms with different separators. The durable approach is to resolve the path and verify containment against a resolved base, or to remove paths from user control entirely.

Write flaws followed a similar history. Upload handlers used client names and wrote into served directories. Attackers placed files with meaningful extensions in executable paths. Guidance moved storage outside the web root, generated names, and used exclusive creation.

### Worked lab exercise for read and write

A learner creates a public directory and a private file outside it. A vulnerable Django read endpoint returns the private file when given a crafted name. The corrected endpoint uses an allowlist of names and a real-path containment check. The learner confirms rejection.

For writes, the learner submits a name containing parent segments to a vulnerable Express.js handler and confirms that a file appears outside the upload directory. The corrected handler generates a name and uses a create-new flag. The learner forces a collision with an existing file and confirms that the write fails safely. All files are dummy lab files and output is labelled illustrative.

### Operational guidance

Treat file operations as security events and log the resolved path and decision. Alert on paths outside the approved root. File integrity monitoring can catch changes to code and configuration directories. Run the application under a low-privilege account so that a failed check does not grant broad access.

Review read and write handlers together because they often share path-building code. A fix applied to one leaves the other exposed. A shared helper that resolves and confines paths for both removes the inconsistency.

### Trade-offs

Allowlists restrict which files a feature can serve. Generated names require a metadata table. The cost is small compared with the risk of unrestricted file access. Where users genuinely need to choose file names, treat the chosen name as display data and never as a path.

### Residual risk and review cadence

File access code tends to be reused in new features. Review each new feature that stores or serves a file and confirm that it uses the shared containment helper. A single custom path join can recreate the flaw.

Review process permissions on each deployment. A broader account than intended turns a small validation gap into a large disclosure. Keep the account narrow and verify the effective permissions in the deployed environment.

## References

- [CWE-22: Improper Limitation of a Pathname to a Restricted Directory](https://cwe.mitre.org/data/definitions/22.html) — MITRE. Accessed 2026-11-26.
- [CWE-73: External Control of File Name or Path](https://cwe.mitre.org/data/definitions/73.html) — MITRE. Accessed 2026-11-26.
- [OWASP Path Traversal](https://owasp.org/www-community/attacks/Path_Traversal) — OWASP. Accessed 2026-11-26.
- [Python pathlib documentation](https://docs.python.org/3/library/pathlib.html) — Python Software Foundation. Accessed 2026-11-26.
- [Node.js fs documentation](https://nodejs.org/api/fs.html) — Node.js contributors. Accessed 2026-11-26.
- [OWASP Cheat Sheet Series: File Upload](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [PortSwigger Web Security Academy: File Path Traversal](https://portswigger.net/web-security/file-path-traversal) — PortSwigger. Accessed 2026-11-26.
- [Django documentation: file uploads](https://docs.djangoproject.com/en/stable/topics/http/file-uploads/) — Django Software Foundation. Accessed 2026-11-26.
