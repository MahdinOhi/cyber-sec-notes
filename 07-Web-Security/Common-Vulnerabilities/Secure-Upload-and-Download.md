---
title: Secure Upload and Download
aliases:
  - Secure File Handling
  - Safe Upload and Download
tags:
  - web-security
  - file-upload
  - defense
  - architecture
type: architecture
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Secure Upload and Download

> [!info]+ Key idea
>
> Secure file handling uses an identifier-based design. The client sends a key, not a path. The server maps the key to a stored object, enforces authorization, and serves it with a fixed content type. Uploads are validated by content, stored outside the web root, and cleaned up after processing.

## 1. Fundamentals

### Definition

Secure upload and download is a design pattern that removes user control over filesystem paths. Uploads are accepted with strict limits, verified by content, and stored under generated names. Downloads are addressed by server-generated identifiers that are authorized before the file is read.

This pattern closes several vulnerabilities at once. It removes path traversal because no user path reaches a file operation. It removes extension confusion because the stored name is generated. It removes content type confusion because the response type is fixed.

### Design principles

1. Use indirect references instead of paths.
2. Validate content, not labels.
3. Store outside the web root.
4. Generate names on the server.
5. Authorize every download.
6. Serve with fixed headers.
7. Enforce size and rate limits.
8. Clean up temporary artifacts.

### Simple illustrative example

A lab application lets users upload a document and later download it. After upload, the server returns an identifier such as a random hexadecimal string. The download endpoint accepts only that identifier, looks it up, checks ownership, and streams the bytes with a fixed content type. The user never supplies a filename or path.

### Terminology

- Indirect reference: a key that maps to a server-side object.
- Authorization: the decision about whether the current user may access an object.
- Streaming: sending file bytes incrementally rather than loading everything into memory.
- Content disposition: a header that suggests how the browser should handle a response.

### Importance

This pattern ties together [[Unsafe-File-Uploads]], [[Path-Traversal]], [[MIME-Type-Validation]], [[File-Extension-and-Filename-Handling]], [[Archive-Extraction-Vulnerabilities]], [[Symbolic-Link-Attacks]], and [[Temporary-File-Vulnerabilities]]. It is the practical application of their lessons.

## 2. Technical internals

### Architecture

```mermaid
flowchart TD
  A["Client uploads bytes"] --> B["Multipart parser with size limits"]
  B --> C["Content detection and malware scan"]
  C --> D["Generated name and private storage"]
  D --> E["Metadata record with owner and key"]
  E --> F["Client receives opaque key"]
  F --> G["Download request with key"]
  G --> H["Authorize owner and lookup path"]
  H --> I["Stream bytes with fixed headers"]
```

The diagram shows two flows. Upload ends with a metadata record. Download begins with authorization and ends with controlled headers. The filesystem path never crosses the trust boundary.

### Upload stage details

- Enforce a maximum body size at the reverse proxy and in the framework.
- Limit the number of parts and the number of files per request.
- Detect the type from bytes with a maintained library.
- Reject types that are not needed by the feature.
- Generate a random name and write with create-exclusive semantics.
- Record the original name as display data only.

### Storage stage details

Store files in a directory or object store outside the web root. The storage account should not have permission to execute files. Set a quota per user. Encrypt sensitive stored files at rest where appropriate.

### Download stage details

- Look up the key in a database.
- Verify that the current user owns or is authorized for the object.
- Resolve the stored path and confirm containment.
- Stream the file with a fixed content type and `nosniff`.
- Use `Content-Disposition` with a safe generated download name.

### Headers

```http
HTTP/1.1 200 OK
Content-Type: application/pdf
Content-Disposition: attachment; filename="document-8f3c.pdf"
X-Content-Type-Options: nosniff
Cache-Control: private, no-store
```

The filename in `Content-Disposition` is generated and contains only safe characters. Quoting is required for names with spaces. A user-provided name must never be inserted raw into this header.

## 3. Security analysis

### Threat model

The attacker controls upload bytes and metadata and may attempt to download objects belonging to other users. The server controls storage, authorization, and response headers. The goal is to prevent path influence, type confusion, and unauthorized access.

### Attack surface

- Multipart parsing.
- Content detection.
- Storage path management.
- Authorization queries.
- Response header construction.

### Root cause addressed

The pattern removes the root causes found in earlier notes: user-controlled paths, trust in client metadata, execution-capable storage, and missing authorization.

### Affected components

- Upload and download handlers.
- Database metadata.
- Storage layer and web server configuration.
- Reverse proxy limits.

### Prerequisites for success

1. Every upload receives a generated identifier.
2. Every download performs an authorization check.
3. Storage is outside the web root.
4. Responses use fixed types and anti-sniffing headers.

### Impact of failures

Failures can produce traversal, execution, cross-site scripting through served content, and broken access control when one user reads another's file. The last issue is often called insecure direct object reference in API contexts.

### Detection

Write tests that attempt cross-user downloads with a valid key belonging to another user. Confirm rejection. Add tests that submit files with misleading declared types. Confirm content-based rejection. Monitor for files written outside the storage root.

### Limitations

- The pattern needs a database record for every file.
- Generated names reduce usability unless display names are stored and shown.
- Content detection is not perfect; storage confinement remains essential.

## 4. Practical implementation

### Vulnerable combined example in Django

```python
# Lab only. Do not deploy.
from django.http import HttpResponse
from pathlib import Path

def upload(request):
    file = request.FILES["file"]
    (Path("/srv/lab/webroot") / file.name).write_bytes(file.read())
    return HttpResponse("saved")

def download(request):
    name = request.GET.get("name", "")
    data = (Path("/srv/lab/webroot") / name).read_bytes()
    return HttpResponse(data, content_type=request.GET.get("type", "application/octet-stream"))
```

The upload uses the client name in the web root. The download uses a client path and a client content type. Both halves are unsafe.

### Corrected combined example in Django

```python
# Lab-safe upload and download with indirect references.
from django.http import HttpResponse, HttpResponseBadRequest, HttpResponseForbidden
from django.db import connection
import magic
import os
import secrets

ALLOWED_TYPES = {"application/pdf": ".pdf", "image/png": ".png"}
STORAGE = "/srv/lab/private-store"

def upload_safe(request):
    file = request.FILES["file"]
    if file.size > 5 * 1024 * 1024:
        return HttpResponseBadRequest("Too large")
    detected = magic.from_buffer(file.read(2048), mime=True)
    file.seek(0)
    if detected not in ALLOWED_TYPES:
        return HttpResponseBadRequest("Type not allowed")
    key = secrets.token_hex(16)
    stored = key + ALLOWED_TYPES[detected]
    target = os.path.join(STORAGE, stored)
    with open(target, "xb") as out:
        for chunk in file.chunks():
            out.write(chunk)
    with connection.cursor() as cursor:
        cursor.execute(
            "INSERT INTO lab_files (key_value, stored_name, owner_id, media_type) "
            "VALUES (%s, %s, %s, %s)",
            [key, stored, request.user.id, detected],
        )
    return HttpResponse(key)

def download_safe(request, key):
    with connection.cursor() as cursor:
        cursor.execute(
            "SELECT stored_name, owner_id, media_type FROM lab_files WHERE key_value = %s",
            [key],
        )
        row = cursor.fetchone()
    if row is None:
        return HttpResponseBadRequest("Unknown key")
    stored_name, owner_id, media_type = row
    if owner_id != request.user.id:
        return HttpResponseForbidden("Not allowed")
    target = os.path.join(STORAGE, stored_name)
    data = open(target, "rb").read()
    response = HttpResponse(data, content_type=media_type)
    response["X-Content-Type-Options"] = "nosniff"
    response["Content-Disposition"] = f'attachment; filename="{stored_name}"'
    response["Cache-Control"] = "private, no-store"
    return response
```

Dependencies are Python 3.11, Django, and `python-magic`. The upload detects the type from bytes, generates a key, writes outside the web root with exclusive creation, and stores metadata with a parameterized query. The download authorizes the owner and serves a fixed media type. For large files, replace `read()` with streaming.

### Corrected combined example in Express.js

```javascript
// Lab-safe equivalent with opaque keys and fixed headers.
const crypto = require("node:crypto");
const path = require("node:path");
const fs = require("node:fs");
const FileType = require("file-type");

const STORAGE = path.resolve("/srv/lab/private-store");
const ALLOWED = new Set(["application/pdf", "image/png"]);

app.post("/upload-safe", upload.single("file"), async (req, res) => {
  const type = await FileType.fromBuffer(req.file.buffer);
  if (!type || !ALLOWED.has(type.mime)) {
    return res.status(400).send("Type not allowed");
  }
  const key = crypto.randomBytes(16).toString("hex");
  const extension = type.mime === "image/png" ? ".png" : ".pdf";
  const stored = key + extension;
  fs.writeFileSync(path.join(STORAGE, stored), req.file.buffer, { flag: "wx" });
  saveMetadata(key, stored, req.user.id, type.mime);
  res.send(key);
});

app.get("/download-safe/:key", (req, res) => {
  const record = loadMetadata(req.params.key);
  if (!record) return res.status(400).send("Unknown key");
  if (record.ownerId !== req.user.id) return res.status(403).send("Not allowed");
  res.set("Content-Type", record.mediaType);
  res.set("X-Content-Type-Options", "nosniff");
  res.set("Content-Disposition", `attachment; filename="${record.storedName}"`);
  fs.createReadStream(path.join(STORAGE, record.storedName)).pipe(res);
});
```

Dependencies are Node.js 20 or later, Express, a multipart parser, and `file-type`. The download handler streams the file and sets fixed headers.

### Testing method

1. Upload a harmless allowed file through the vulnerable endpoint and note that its client name is used.
2. Upload the same file through the corrected endpoint and note the generated key.
3. Request another user's key through the corrected download endpoint and confirm rejection.
4. Confirm that response headers are fixed and include the anti-sniffing directive.
5. Label outputs as illustrative. Keep all testing inside the lab.

## 5. Advanced topics

### Object storage and signed URLs

Object storage services can hold uploaded files with generated keys. Downloads use short-lived signed URLs issued after authorization. The application never opens a local file path for user content. This scales well and removes execution risk.

### Malware scanning pipeline

For high-risk environments, move uploads to a queue and scan them before marking them available. Store files in a quarantined bucket until scanning completes. Only authorized, scanned objects are exposed through downloads.

### Distributed considerations

In multiple application instances, metadata must be shared through a database or cache. Storage must be shared through object storage or a network filesystem. A local private directory works only for a single instance.

### Trade-offs

Indirect references require a database lookup on every download and a record for every upload. That cost buys strong confinement and clean authorization. It is the preferred design for public applications.

> [!note]+ Related notes
>
> Upload risks in [[Unsafe-File-Uploads]], type checks in [[MIME-Type-Validation]], names in [[File-Extension-and-Filename-Handling]], archives in [[Archive-Extraction-Vulnerabilities]], links in [[Symbolic-Link-Attacks]], and temp files in [[Temporary-File-Vulnerabilities]].

### Worked end-to-end trace (illustrative)

The following lab trace shows both halves of the pattern. All keys and hosts are local lab values. No real service is contacted.

```http
POST /upload-safe HTTP/1.1
Host: lab.example.local
Content-Type: multipart/form-data; boundary=lab

--lab
Content-Disposition: form-data; name="file"; filename="notes.txt"
Content-Type: application/pdf

%PDF-1.4 lab dummy
--lab--
```

The server detects the type from bytes, generates a key, writes outside the web root, and stores metadata.

```http
HTTP/1.1 200 OK
Content-Type: text/plain

9c1f2a...
```

The download uses the key.

```http
GET /download-safe/9c1f2a... HTTP/1.1
Host: lab.example.local
```

The server looks up the record, checks the owner, and streams the bytes with fixed headers.

```http
HTTP/1.1 200 OK
Content-Type: application/pdf
Content-Disposition: attachment; filename="9c1f2a....pdf"
X-Content-Type-Options: nosniff
Cache-Control: private, no-store
```

No client-supplied path or type appears in either exchange.

### Why authorization belongs in the download path

A generated key prevents path attacks but does not prevent one user from reading another's file if keys are guessable or shared. The download handler must check ownership or permission on every request. This is an object-level authorization decision. In API terms it is a broken object level authorization risk if omitted. Derive the user identity from a verified session or token, never from a request parameter.

Keys should be generated with a cryptographically secure random source and be long enough that guessing is impractical. A sequential integer is not appropriate. If a human-readable reference is needed, display it separately from the storage key.

### Streaming and range requests

Large files should be streamed rather than read into memory. A streamed response holds a descriptor and writes chunks to the socket. Close the descriptor when the stream finishes or the client disconnects. Range requests, which let a client ask for part of a file, need careful handling. Validate the range values and cap them before reading. An unbounded range can force the server to process a large file repeatedly.

### Storage architecture choices

- A private directory works for a single application host. Use generated names and restrictive permissions.
- Object storage works for distributed systems. Use generated keys and issue short-lived signed URLs after authorization.
- A database can hold small files as binary data. This simplifies backup and authorization but increases database size.

Each choice keeps user content out of the executable path. Choose based on scale and operational capability rather than convenience alone.

### Verification checklist

1. Confirm that no request field is used in a filesystem path.
2. Confirm that type decisions come from bytes.
3. Confirm that stored names are generated.
4. Confirm that storage is outside the web root.
5. Confirm that every download checks authorization.
6. Confirm that response headers are fixed and include anti-sniffing.
7. Confirm that temporary artifacts are removed.
8. Confirm that a cross-user download test fails.

### Common mistakes

- Serving uploads directly from a static route.
- Trusting a content type supplied by the client.
- Using the original filename as the download name in a header without encoding.
- Forgetting authorization because the key looks unguessable.
- Leaving scanned files in a quarantine directory forever.
- Allowing executable formats in an upload allowlist.

> [!note]+ Related notes
>
> Upload risks in [[Unsafe-File-Uploads]], type checks in [[MIME-Type-Validation]], names in [[File-Extension-and-Filename-Handling]], archives in [[Archive-Extraction-Vulnerabilities]], links in [[Symbolic-Link-Attacks]], and temp files in [[Temporary-File-Vulnerabilities]].

### Historical background of file handling guidance

Early web applications commonly stored uploads directly in the web root and served them from static paths. This was simple and convenient. It also meant that an uploaded script could be executed by the web server. Guidance then moved toward extension filtering, which attackers bypassed with case changes and double extensions. The next step was storing uploads outside the web root and serving them through an application handler that set a fixed content type.

Modern guidance adds two more ideas. First, client metadata should not influence storage names or response types. Second, every download is an authorization decision, not just a file lookup. Together these changes convert an upload feature from a risky surface into a controlled object store. The pattern is now standard in large applications and cloud deployments.

### Worked lab exercise for the full pattern

A learner builds a local Django application with an upload endpoint and a download endpoint. The upload endpoint detects type from bytes, generates a key, writes outside the web root, and stores an owner field. The download endpoint looks up the key, checks the owner, and streams the bytes with fixed headers. The learner confirms that a valid round trip works.

The learner then tests four hostile cases. A file with a misleading declared type is rejected by content detection. A cross-user key is rejected by authorization. A path-like key is rejected because the lookup finds no record. An oversized body is rejected at the edge. Each case is recorded with its status code and the layer that stopped it.

The exercise is repeated in Express.js with a multipart parser and a byte-based detection library. Output is labelled illustrative. No public service is contacted. The learner finishes by confirming that the temporary staging file is removed after the request completes.

### Operational considerations

Uploaded objects accumulate. Define a retention policy and delete objects that are no longer needed. Keep metadata consistent with storage so that orphaned files can be found and removed. Encrypt sensitive objects at rest and restrict access to the storage account. Rotate credentials used by the application to access storage.

Monitor download patterns. A single user requesting many keys in a short time may be enumerating identifiers. Rate limit downloads and alert on unusual volume. Because keys are random, enumeration is slow, but a high request rate can still reveal objects that the user is authorized to see.

### Trade-offs and design choices

A private directory is simplest for one host. Object storage scales across many hosts but adds a network dependency and a signing workflow. A database blob simplifies authorization but increases database size and backup cost. Choose based on scale, not novelty. All three options keep user content out of the executable path, which is the essential property.

### Threat model summary

The asset is user data and the application's execution path. The attacker controls upload bytes and may attempt to access another user's object. The entry points are upload and download endpoints. The assumption that fails is that an opaque key is sufficient protection.

The threat actor may be any authenticated user. The attacker's capability is submitting files and requesting keys. The impact of a failure is code execution, disclosure of another user's data, or active content served to visitors.

The defender's controls are content detection, generated storage names, private storage, object-level authorization, and fixed response headers. Quotas and retention policies limit resource abuse and long-term exposure.

Verification evidence includes a round-trip test, a cross-user rejection test, a header inspection, and a cleanup check. Keep these tests in the release suite so that a future change cannot quietly weaken the boundary.

### Residual risk and review cadence

Object-level authorization is the control most often forgotten in a file service. A generated key reduces guessing but does not make a key private. Review every download path for an ownership check and add a cross-user test to the release suite.

Review retention and quota settings quarterly. Orphaned objects are a disclosure risk and an availability cost. Confirm that cleanup jobs run and that metadata matches stored objects.

### Final note

The pattern succeeds because it removes the two values an attacker most wants to control: the storage path and the response type. Both become server decisions. Authorization then protects the object behind the key. Verify all three properties in tests, because a future change can weaken any one of them without changing the visible behaviour of the happy path.

## References

- [OWASP File Upload Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OWASP Top 10 2025: A01 Broken Access Control](https://owasp.org/Top10/2025/A01_2025-Broken_Access_Control/) — OWASP. Accessed 2026-11-26.
- [Django file uploads documentation](https://docs.djangoproject.com/en/stable/topics/http/file-uploads/) — Django Software Foundation. Accessed 2026-11-26.
- [Express res.sendFile documentation](https://expressjs.com/en/api.html#res.sendFile) — Express contributors. Accessed 2026-11-26.
- [MDN Web Docs: Content-Disposition](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Disposition) — Mozilla. Accessed 2026-11-26.
- [MDN Web Docs: X-Content-Type-Options](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/X-Content-Type-Options) — Mozilla. Accessed 2026-11-26.
- [python-magic documentation](https://github.com/ahupp/python-magic) — python-magic contributors. Accessed 2026-11-26.
- [PortSwigger Web Security Academy: File upload vulnerabilities](https://portswigger.net/web-security/file-upload) — PortSwigger. Accessed 2026-11-26.
