---
title: File Handling Architecture
aliases:
  - Web File Handling
  - File Upload and Storage Architecture
tags:
  - web-security
  - web-fundamentals
  - architecture
  - files
type: architecture
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# File Handling Architecture

> [!info]+ Key idea
>
> File handling covers how a web application accepts, validates, stores, and serves files. The security rule is to treat every file as hostile data: validate it at the boundary, store it outside the web root with a generated name, and serve it through a controlled handler rather than a direct filesystem path.

## 1. Introduction and Fundamentals

Many applications accept files. A user uploads a profile picture, a report, or a document. The application must decide whether the file is acceptable, where to store it, who may read it, and how to return it later. Each of these decisions creates a security boundary.

Uploaded files are dangerous because they are data supplied by an untrusted party. A file may contain a script disguised as an image. Its name may include path separators that escape the storage directory. Its size may be enormous and exhaust disk space. Its type may be mislabeled so that validation is bypassed.

The architecture should minimize what the application trusts. A generated filename removes user-controlled path characters. Storage outside the web root prevents direct execution by the web server. A controlled download handler applies authorization before returning bytes. Content type checks and size limits reduce abuse.

Key terms include upload (a file sent from client to server), web root (the directory the web server exposes directly), path traversal (using path characters to escape an intended directory), MIME type (a label describing a file's content type), and canonical path (the resolved absolute path with symbolic links and relative parts removed).

## 2. The File Flow

The following diagram shows the stages a file passes through.

```mermaid
flowchart TD
  A["User selects a file"] --> B["Browser sends multipart request"]
  B --> C["Server enforces size limit"]
  C --> D["Validate type and content"]
  D --> E{"Acceptable?"}
  E -->|"No"| F["Reject with error"]
  E -->|"Yes"| G["Generate safe filename"]
  G --> H["Store outside web root"]
  H --> I["Record metadata in database"]
  I --> J["Download handler checks authorization"]
  J --> K["Stream file with safe headers"]
```

In the diagram, the server enforces a size limit before reading the whole body. It validates type and content, generates a safe name, stores the file outside the web root, and records metadata. Later downloads pass through a handler that checks authorization and sets safe response headers.

### 2.1 Upload Transport

Browsers send files using a multipart form body. The framework parses it into file objects with a name, a content type, and bytes. A size limit at the proxy and at the application prevents large uploads from consuming resources.

### 2.2 Validation

Validation should check the declared content type, the file extension, and the actual content. The declared type comes from the client and is not trustworthy. Inspecting the first bytes, often called a magic number check, gives a stronger signal. For images, re-encoding the image with a library removes embedded data and produces a clean result.

### 2.3 Storage

A generated name, such as a random identifier plus a safe extension, avoids path traversal and collisions. The storage directory should be outside the web root so the server cannot execute the file as code. Permissions should allow the application to write but not to execute.

### 2.4 Download and Authorization

A handler maps an identifier to a stored file, checks that the current user may read it, and streams the bytes. It sets a content type and a `Content-Disposition` header to control how the browser handles the response. Direct URLs that map to filesystem paths bypass authorization and are a common mistake.

## 3. Technical Internals

### 3.1 Path Canonicalization

A path such as `uploads/../../etc/passwd` can escape the intended directory if joined naively. The fix is to resolve the path to an absolute canonical form and confirm it starts with the approved base directory. A generated identifier avoids the problem entirely because the client never supplies a path.

### 3.2 Content Type Sniffing

Browsers may guess a content type from bytes. A file served as `text/plain` but containing HTML may be interpreted as HTML by an older browser. The `X-Content-Type-Options: nosniff` header prevents this. Serving user files from a separate origin further reduces impact.

### 3.3 Symbolic Links

A symbolic link is a filesystem entry that points to another path. If an attacker can create one in the upload directory, a server that follows links may read files outside the directory. Resolving links and checking the final path mitigates this.

### 3.4 Temporary Files

Uploads may be written to a temporary directory during parsing. That directory must have restrictive permissions, and files must be removed after processing. Predictable temporary names allow an attacker to overwrite or read files.

## 4. Security Analysis

### 4.1 Threat Model

The attacker controls the filename, content, and size of an upload. They may also request files by identifier or path. Goals include executing code on the server, reading another user's files, overwriting system files, and exhausting storage.

### 4.2 Common Vulnerabilities

Path traversal occurs when user input influences a filesystem path. Unrestricted upload occurs when a script or executable can be stored and reached by the web server. Insecure direct object reference occurs when a download endpoint does not check ownership. Archive extraction can create paths outside the target directory.

### 4.3 Detection and Prevention

Detection includes scanning for writes outside approved directories, alerting on unusual file types, and testing downloads with a different user. Prevention includes generated names, content inspection, size limits, storage outside the web root, authorization on download, and safe response headers.

## 5. Practical Implementation

### 5.1 A Vulnerable and Secure Django Upload

The vulnerable view uses the client's filename directly.

```python
from django.http import HttpResponse
import os

def upload(request):
    f = request.FILES["file"]
    path = os.path.join("/var/www/uploads", f.name)  # Vulnerable: client controls path
    with open(path, "wb") as out:
        for chunk in f.chunks():
            out.write(chunk)
    return HttpResponse("ok")
```

The secure view generates a name and validates size.

```python
from django.http import HttpResponse, JsonResponse
from django.core.files.storage import default_storage
import uuid

def upload(request):
    f = request.FILES["file"]
    if f.size > 5 * 1024 * 1024:
        return JsonResponse({"error": "too large"}, status=400)
    ext = ".png" if f.content_type == "image/png" else ".bin"
    name = uuid.uuid4().hex + ext
    default_storage.save("uploads/" + name, f)
    return JsonResponse({"id": name})
```

Purpose: remove client control over the stored name and bound the size. `uuid.uuid4` generates an unpredictable identifier. The extension is chosen from a validated type, not from the client. `default_storage` writes to configured storage. Dependencies: Django with a storage backend. Expected behavior: a file is stored under a generated name. Security implication: the client cannot choose a path or extension. Common error: trusting `f.name` for the extension. Verification: upload a file named with traversal characters and confirm the stored name is safe.

### 5.2 Safe Download in Express.js

```javascript
const path = require('path');

app.get('/files/:id', requireAuth, async (req, res) => {
  if (!/^[a-f0-9]{32}$/.test(req.params.id)) {
    return res.status(400).json({ error: 'invalid id' });
  }
  const record = await db.findFile(req.params.id, req.user.id);
  if (!record) return res.status(404).end();
  res.setHeader('X-Content-Type-Options', 'nosniff');
  res.setHeader('Content-Disposition', 'attachment');
  res.sendFile(path.join('/srv/lab-files', record.storedName));
});
```

Purpose: validate the identifier, check ownership, and serve with safe headers. The regular expression accepts only a 32-character hex identifier. `db.findFile` scopes the lookup to the current user. The headers prevent sniffing and force download. Dependencies: Express.js. Expected behavior: a user can download only their own files. Security implication: an unscoped database lookup would allow another user's file to be read. Common error: building the path from `req.params.id` without validation. Verification: request another user's file id and confirm 404.

### 5.3 Flask Size Limits

```python
from flask import Flask, request, jsonify

app = Flask(__name__)
app.config["MAX_CONTENT_LENGTH"] = 5 * 1024 * 1024
```

Purpose: reject oversized request bodies before the application reads them. `MAX_CONTENT_LENGTH` makes Flask return a 413 status for large uploads. Dependencies: Flask. Expected behavior: a file larger than five megabytes is rejected. Security implication: a limit at the reverse proxy should also be set. Common error: setting the limit higher at the proxy than at the application, leaving the application exposed. Verification: upload a file just over the limit and confirm rejection.

### 5.4 A Vulnerable and Secure MIME Decision

The vulnerable case trusts the client's declared type and serves the file inline.

```http
Content-Type: text/html
```

The secure case uses a fixed safe type and forces download.

```http
Content-Type: application/octet-stream
X-Content-Type-Options: nosniff
Content-Disposition: attachment; filename="download.bin"
```

Purpose: prevent an uploaded file from being rendered as active content. Security implication: serving untrusted files inline can lead to stored cross-site scripting. Verification: upload a harmless HTML test file and confirm the browser downloads rather than renders it.

## 6. Advanced Topics

### 6.1 Separate File Origins

Serving uploaded files from a dedicated hostname isolates them from the application origin. A script on that origin cannot access the application's cookies, which limits the damage from a stored script. The trade-off is additional DNS and TLS configuration.

### 6.2 Antivirus and Content Scanning

Some systems scan uploads with antivirus engines. Scanning is useful but not sufficient because detections lag new threats. It should be one layer among several, never the sole control.

### 6.3 Object Storage

Cloud object storage provides durability and scaling. Access control moves to bucket policies and signed URLs. A signed URL with a short lifetime limits exposure. Bucket misconfiguration is a common source of public data leaks, so policies need review.

## 7. Common Mistakes and Misconceptions

Trusting the declared content type is a mistake. It is supplied by the client.

Storing uploads in the web root can allow execution. Keep them outside it.

Serving files without authorization exposes another user's data.

Using the original filename invites path traversal and collisions.

Assuming image files are harmless ignores embedded metadata and parser bugs.

## 8. Worked Example: Reviewing an Upload Endpoint

### 8.1 The Checklist

| Stage | Question |
|---|---|
| Transport | Is there a size limit at the proxy and app? |
| Validation | Are type and content checked? |
| Naming | Is the stored name generated by the server? |
| Storage | Is it outside the web root? |
| Metadata | Is ownership recorded? |
| Download | Is authorization checked? |
| Headers | Are nosniff and disposition set? |

### 8.2 A Secure Django Download View

```python
from django.http import FileResponse, Http404

def download(request, file_id):
    record = request.user.files.filter(id=file_id).first()
    if record is None:
        raise Http404()
    response = FileResponse(record.file.open("rb"), content_type="application/octet-stream")
    response["X-Content-Type-Options"] = "nosniff"
    response["Content-Disposition"] = 'attachment; filename="download"'
    return response
```

Purpose: scope the lookup to the current user and stream with safe headers. `request.user.files` enforces ownership. `FileResponse` streams without loading the whole file into memory. Dependencies: Django with a file field. Expected behavior: only owned files are returned. Verification: request another user's id and confirm 404.

> [!important+] Never build a path from client input
>
> Use an identifier, look it up in a trusted database, and derive the real path from the stored record.

## 9. Worked Example: Archive Extraction and Permissions

### 9.1 Why Archives Need Special Care

An archive such as a ZIP file contains names and directory structure. A malicious entry may be named `../../app/settings.py`, which writes outside the extraction directory. Another entry may be a symbolic link pointing to a sensitive path. A safe extraction routine resolves each destination and confirms it stays under the approved base.

```python
import zipfile
import os

def safe_extract(path, dest):
    base = os.path.realpath(dest)
    with zipfile.ZipFile(path) as zf:
        for name in zf.namelist():
            target = os.path.realpath(os.path.join(dest, name))
            if not target.startswith(base + os.sep):
                raise ValueError("unsafe path in archive")
            zf.extract(name, dest)
```

Purpose: reject archive entries that escape the destination directory. `os.path.realpath` resolves symbolic links and relative parts. The prefix check ensures the resolved path stays inside the base. Dependencies: Python 3. Expected behavior: a traversal entry raises an error. Security implication: never extract untrusted archives with a naive loop. Common error: checking the raw name instead of the resolved path. Verification: build a lab archive with a harmless traversal entry and confirm rejection.

### 9.2 Filesystem Permissions

The directory that holds uploads should be writable by the application but not executable. On Linux, a mount option such as `noexec` prevents running code from that filesystem even if a script is placed there. The web server user should not have write access to the application source directory, so an upload flaw cannot overwrite code.

| Control | Benefit |
|---|---|
| Generated filenames | Prevents path control and collisions |
| Storage outside web root | Prevents direct execution |
| noexec mount | Blocks execution even if a script is stored |
| Restrictive ownership | Limits which process can read or write |
| Separate origin | Isolates scripts from application cookies |

### 9.3 Logging File Events

Record the identifier, size, declared type, uploading user, and validation result. Do not log full file contents. Alerts on repeated rejected uploads can reveal scanning activity. Logs also support incident response when a malicious file is discovered.

### 9.4 Retention

Uploaded files should have a retention policy. Old files increase the impact of a breach and may violate privacy obligations. A background job can remove entries past the retention window and delete their database records together.

> [!note+] Validation happens twice
>
> Check at the boundary for quick rejection, and check again before serving or processing. Files can be modified in storage by another process or by a different upload path.

A final consideration is denial of service. A large number of small uploads can fill a disk just as effectively as one large file. Quotas per user and periodic cleanup limit the impact. Monitoring disk usage turns a slow failure into an alert.

These operational controls complement the design controls described earlier and should be reviewed together.

## 10. Summary

File handling requires validation at the boundary, generated names, storage outside the web root, and authorized downloads with safe headers. Path traversal, unrestricted uploads, and insecure direct references are the common failures. Django and Express.js examples show how to generate names, bound size, scope lookups, and set headers. Separate origins and object storage add isolation but require careful access policy.

## References

- [OWASP File Upload Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Django file uploads documentation](https://docs.djangoproject.com/en/5.2/topics/http/file-uploads/) — Django Software Foundation. Accessed 2026-11-26.
- [Express.js res.sendFile documentation](https://expressjs.com/en/4x/api.html#res.sendFile) — Express.js. Accessed 2026-11-26.
- [MDN X-Content-Type-Options](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/X-Content-Type-Options) — Mozilla. Accessed 2026-11-26.
- [OWASP Path Traversal](https://owasp.org/www-community/attacks/Path_Traversal) — OWASP. Accessed 2026-11-26.
