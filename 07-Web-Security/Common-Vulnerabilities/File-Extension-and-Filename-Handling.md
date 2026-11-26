---
title: File Extension and Filename Handling
aliases:
  - Filename Handling
  - File Extension Validation
tags:
  - web-security
  - file-upload
  - input-validation
  - vulnerability
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# File Extension and Filename Handling

> [!info]+ Key idea
>
> A filename from a client is untrusted data, not a safe storage name. It can contain paths, separators, trailing dots, multiple extensions, and unusual characters. Safe handling generates a server-side name and keeps the original name only as display data.

## 1. Fundamentals

### Definition

Filename handling is the process of deciding what name a stored file will have. Extension checking is the process of deciding whether the suffix is acceptable. Both are part of upload and download features.

A filename has two parts in many systems: a base name and an extension separated by a dot. A suffix such as `.png` suggests an image. But the suffix is chosen by the client and is not evidence of content. A name may also contain multiple suffixes, trailing dots, or spaces that different systems treat differently.

### Why names are dangerous

- A name may contain directory separators, turning it into a path.
- A name may contain navigation segments that escape a directory.
- A name with a trailing dot or space may be normalized differently by Windows and web servers, changing the effective extension.
- A name may use mixed case or double extensions to satisfy a naive filter.
- A name may contain characters that break headers, logs, or shell commands if passed to another tool.

### Simple illustrative example

A lab upload feature saves files under the name supplied by the client. A learner submits a name with navigation segments and observes that the file lands outside the upload folder. In another case, a name with a trailing dot is stored with a different effective extension. These examples are illustrative and local.

### Terminology

- Basename: the final component of a path without its directory.
- Suffix or extension: the text after the final dot in a name.
- Normalization: converting a name to a standard form.
- Sanitization: removing or replacing characters that could be dangerous.
- Collision: two different uploads producing the same stored name.

### Importance

Filename handling connects path traversal, upload safety, and content type validation. It appears in [[Path-Traversal]], [[Unsafe-File-Uploads]], [[MIME-Type-Validation]], and [[Secure-Upload-and-Download]].

## 2. Technical internals

### Name interpretation differences

Different layers may interpret the same name differently.

- A web framework may see the raw name from the multipart header.
- The operating system may treat backslashes as separators on Windows.
- A web server may strip trailing dots on Windows.
- A browser may sniff content based on the served extension.
- A shell may interpret special characters if the name is passed to a command.

A safe design avoids passing names between layers entirely by generating a new name on the server.

### Extension parsing

A naive check takes the substring after the last dot. Problems include:

- Multiple suffixes such as `photo.png.txt`.
- Trailing dots such as `photo.png.`.
- Mixed case such as `photo.PNG`.
- No suffix at all.
- Encoded dots in the raw request.

Use a library function that extracts the suffix, normalize it to lower case, and compare against a strict allowlist. Then disregard the original name for storage.

### Generated names

A generated name has these properties:

- It is created with a cryptographically secure random source or a universally unique identifier.
- It has no user-controlled characters.
- It preserves only a fixed, allowed suffix derived from content detection.
- It is unique, and creation fails if a file already exists.

This removes path segments, collisions, and extension confusion in one step.

### Display names

If the original name must be shown to users, store it as data in a database with a maximum length and strict character handling. Render it with output encoding so that it cannot become active content. Never use it in a filesystem path or a shell command.

### Flow diagram

```mermaid
flowchart TD
  A["Client filename received"] --> B["Treat as untrusted text"]
  B --> C["Derive suffix from content detection"]
  C --> D["Generate server side random name"]
  D --> E["Store original name as display data"]
  E --> F["Serve by generated key with fixed type"]
```

The diagram shows that the client name never reaches the storage path. It becomes display metadata only.

## 3. Security analysis

### Threat model

The attacker controls the filename and content. The server uses the filename in a path or response. The attacker wants to escape a directory, change the effective type, or confuse another layer.

### Attack surface

- Upload handlers that use the client name for storage.
- Download handlers that use the client name in headers.
- Export features that build filenames from user data.
- Logging systems that record raw names.
- Any code that passes a name to a shell command.

### Root cause

The root cause is treating a client-supplied name as a safe identifier for a filesystem or response operation.

### Affected components

- Multipart parsers.
- Path construction code.
- Operating system filename rules.
- Web server extension handling.
- Response header generation.

### Prerequisites

1. A user-supplied name reaches a storage path or response header.
2. The application does not generate its own name.
3. The server or browser interprets the name in a meaningful way.

### Mechanism

The attacker chooses a name that the target layer interprets differently from the developer's assumption. The file is stored outside the intended folder or served with an unintended type.

### Impact

- Path traversal through upload names.
- Overwrite of existing files.
- Execution or active content through extension confusion.
- Header injection when a name is copied into a response header.
- Command injection when a name is passed to a shell.

### Detection

Search for uses of `file.name`, `originalname`, or equivalent in path construction. Review response headers that include user-derived names. Add tests with navigation segments, trailing dots, mixed case, and long names.

### Limitations

- Sanitizing a name is weaker than replacing it. A sanitizer must know every dangerous form for every layer.
- A random name requires a mapping to the original name for user workflows.
- Extension checks based only on the name are unreliable; use content detection from [[MIME-Type-Validation]].

## 4. Practical implementation

### Vulnerable Django filename handling

```python
# Lab only. Do not deploy.
from django.http import HttpResponse
from pathlib import Path

def upload(request):
    file = request.FILES["file"]
    target = Path("/srv/lab/uploads") / file.name
    with target.open("wb") as out:
        for chunk in file.chunks():
            out.write(chunk)
    return HttpResponse("saved")
```

The client name becomes the stored name and part of the path.

### Corrected Django filename handling

```python
# Lab-safe: generated name, allowlisted suffix, display name stored separately.
from django.http import HttpResponse, HttpResponseBadRequest
from django.db import connection
import os
import secrets

ALLOWED_SUFFIXES = {".png", ".jpg", ".pdf"}

def upload_safe(request):
    file = request.FILES["file"]
    suffix = os.path.splitext(file.name.lower())[1]
    if suffix not in ALLOWED_SUFFIXES:
        return HttpResponseBadRequest("Suffix not allowed")
    display = os.path.basename(file.name)[:200]
    name = secrets.token_hex(16) + suffix
    target = os.path.join("/srv/lab/uploads", name)
    with open(target, "xb") as out:
        for chunk in file.chunks():
            out.write(chunk)
    with connection.cursor() as cursor:
        cursor.execute(
            "INSERT INTO lab_files (storage_name, display_name) VALUES (%s, %s)",
            [name, display],
        )
    return HttpResponse("saved")
```

The corrected view generates a random name, restricts the suffix, truncates the display name, and uses a parameterized database query. Dependencies are Python 3.11 and Django. Content detection from [[MIME-Type-Validation]] should also be applied before storage.

### Vulnerable Express.js filename handling

```javascript
// Lab only. Do not deploy.
app.post("/upload", upload.single("file"), (req, res) => {
  fs.writeFileSync(`/srv/lab/uploads/${req.file.originalname}`, req.file.buffer);
  res.send("saved");
});
```

### Corrected Express.js filename handling

```javascript
// Lab-safe alternative.
const crypto = require("node:crypto");
const path = require("node:path");
const fs = require("node:fs");

const ALLOWED = new Set([".png", ".jpg", ".pdf"]);

app.post("/upload-safe", upload.single("file"), (req, res) => {
  const suffix = path.extname(req.file.originalname).toLowerCase();
  if (!ALLOWED.has(suffix)) return res.status(400).send("Suffix not allowed");
  const display = path.basename(req.file.originalname).slice(0, 200);
  const name = crypto.randomBytes(16).toString("hex") + suffix;
  const target = path.join("/srv/lab/uploads", name);
  fs.writeFileSync(target, req.file.buffer, { flag: "wx" });
  saveMetadata(name, display);
  res.send("saved");
});
```

The safe handler uses a random name, a strict suffix allowlist, a truncated display name, and a create-new write flag. Dependencies are Node.js 20 or later, Express, and a multipart parser.

### Testing method

1. Prepare harmless files with names containing navigation segments and trailing dots.
2. Submit them to the vulnerable endpoint and observe the stored location or name.
3. Submit them to the corrected endpoint and confirm rejection or safe generated names.
4. Confirm that the display name is stored as data and rendered as text.
5. Label outputs as illustrative.

## 5. Advanced topics

### Unicode and normalization

Some filesystems normalize Unicode characters. Two names that look different to a user may map to the same file. Generated names avoid this issue entirely. If display names are compared, normalize them with a library and define a clear policy.

### Long names and reserved names

Filesystems limit name length. Windows reserves certain device names. A generated hexadecimal name avoids both problems. Display names should be truncated before storage.

### Shell safety

If a filename must be passed to an external tool, pass it as a separate argument, never inside a shell string. Use the argument-array form of process execution so that no shell parsing occurs.

### Trade-offs

Generated names require a lookup table and can make manual file inspection harder. The benefit is that an entire class of name-based attacks disappears. This is a favorable trade in public applications.

> [!note]+ Related notes
>
> Path confinement in [[Path-Traversal]], upload storage in [[Unsafe-File-Uploads]], content checks in [[MIME-Type-Validation]], and delivery in [[Secure-Upload-and-Download]].

### Worked filename cases (illustrative)

The following table lists harmless filenames and how a safe handler treats them. No file is written outside a lab directory.

| Client filename | Risk | Safe outcome |
|---|---|---|
| `avatar.png` | None | Stored as a random name ending in `.png` |
| `../../notes.txt` | Path traversal in the name | Rejected or treated as display text only |
| `photo.png.txt` | Double extension confusion | Suffix from content detection decides storage |
| `photo.PNG` | Case mismatch in naive filters | Normalised to lower case then checked |
| `photo.png.` | Trailing dot changes effective type on Windows | Rejected as display text or normalised |
| `C:\temp\photo.png` | Windows separator in name | Basename extracted or rejected |
| `report` | No suffix | Rejected unless content detection supplies one |

The safe handler does not try to repair these names. It generates a new one. The original name is kept only as a display string with a length limit and is rendered with output encoding.

### Encoding and character sets

Filenames arrive inside multipart headers or URL parameters. They may contain percent-encoded bytes, Unicode characters, or control characters. Different systems decode them at different stages. A generated name avoids the problem entirely because it uses only hexadecimal characters and a fixed suffix.

Unicode normalization is another source of inconsistency. Two names that look different can normalize to the same filesystem entry. Generated names bypass this. If display names are compared for uniqueness, normalize them with a library and define a clear policy.

### Reserved names and length limits

Filesystems impose maximum name lengths and reserve certain device names on Windows. A long or reserved client name can cause errors or unexpected behaviour. A generated hexadecimal name of fixed length avoids both. Display names should be truncated before storage and never used in a path.

### Shell and command boundaries

A filename passed to an external tool is dangerous if it is interpolated into a shell string. Always pass arguments as separate values in an argument array so that no shell parsing occurs. Where a tool accepts a filename as a path, verify that the tool does not interpret leading dashes as options. Use an explicit path prefix or a `--` separator supported by the tool.

### Detection and testing

Search for request fields used in path construction. Add tests with each row of the table above. Confirm that no test case writes outside the storage directory and that the stored name contains only generated characters. Confirm that display names render as plain text.

### Common mistakes

- Sanitizing by removing `..` once instead of generating a name.
- Allowing the client to choose the storage directory.
- Using the declared extension without content detection.
- Inserting a raw filename into a `Content-Disposition` header.
- Passing a filename into a shell command string.
- Assuming Linux behaviour applies on Windows.

### Defense summary

Generate names on the server, restrict the suffix with content detection, store the original name as data, and render it with output encoding. Combine with containment checks from [[Path-Traversal]] and safe storage from [[Unsafe-File-Uploads]].

> [!note]+ Related notes
>
> Path confinement in [[Path-Traversal]], upload storage in [[Unsafe-File-Uploads]], content checks in [[MIME-Type-Validation]], and delivery in [[Secure-Upload-and-Download]].

### Filename metadata in responses

A download response often suggests a filename through a content disposition header. The value must be generated or heavily constrained. A client-supplied name can contain quotes, line endings, or encoded characters that change header parsing. Use a generated name with only safe characters and quote it. If the original name is needed, store it as data and render it as plain text in the page, not in a header.

### Storage mapping

A generated storage name needs a mapping to a user-facing name. Store both in a database. The storage name is used in paths and headers. The display name is used in the interface with output encoding. Keep them in separate fields so that future code cannot confuse them.

### Reserved and problematic names

Windows reserves names such as CON, PRN, and NUL. Some filesystems treat names that differ only by case as identical. A trailing dot or space may be stripped. A generated hexadecimal name avoids all of these. If a display name must be compared for uniqueness, normalize it with a library and define the rules explicitly.

### Testing matrix

Test each of these through the upload path: a navigation segment, an absolute path, a double extension, mixed case, a trailing dot, a backslash separator, a very long name, a Unicode name, and an empty name. Confirm that none affects the stored path. Confirm that each is displayed as text after truncation and encoding.

### Verification checklist

1. No client name reaches a filesystem path.
2. Suffixes come from content detection, not the name.
3. Display names are truncated and encoded.
4. Generated names are unique and created exclusively.
5. Response headers use generated names.
6. No name is passed to a shell command string.

### Common mistakes revisited

- Sanitizing once and reusing the original value elsewhere.
- Treating a basename as automatically safe.
- Trusting an extension as evidence of content type.
- Inserting a raw name into a header.
- Forgetting Windows reserved names.

### Historical background of filename handling

Early upload handlers saved files under the name supplied by the browser. That name could contain paths, separators, and confusing extensions. Developers added filters that removed parent segments. Attackers responded with encoded separators, mixed case, trailing dots, and double extensions. The pattern repeated across platforms and languages.

The reliable fix changed the question. Instead of asking whether a client name is safe, the application generates its own name. The client name becomes display metadata with a length limit and output encoding. This removes path separators, reserved names, and extension confusion in one step.

### Worked lab exercise for name handling

A learner creates a local upload endpoint that stores files under generated names. A table of client names includes a navigation segment, a double extension, mixed case, a trailing dot, a backslash separator, and a very long string. For each case, the learner confirms that the stored name is generated and that only an allowed suffix from content detection is used.

The learner then inspects a download response and confirms that the content disposition header uses the generated name. A display name stored separately is rendered as text in the page. The exercise is repeated in Express.js. All files are harmless and output is labelled illustrative.

### Operational guidance

Keep storage names and display names in separate database fields. Document this convention so that future code cannot use the display name in a path. Restrict the characters in generated names to a fixed alphabet. Use exclusive creation so that an existing entry causes an error rather than being overwritten.

Audit download headers for raw client data. A filename inserted into a header can contain quotes or line endings. Use a generated value and quote it. If the original name must be suggested, normalize it to a safe character set before use.

### Trade-offs

Generated names require a lookup table and make manual file inspection harder. Display names preserve usability. The extra database field is a small cost for removing an entire class of name-based attacks. For small systems, a file rename that includes an identifier can serve the same purpose.

### Residual risk and review cadence

Generated names remove most filename risk, but display names still cross into headers and pages. Keep that path separate from storage and review it for encoding errors. A name rendered without output encoding can become active content even though it never touched a filesystem path.

Review the upload and download code together on a fixed schedule. Confirm that display names are truncated, encoded, and never used in a header without quoting. Confirm that generated names remain the only values that reach paths.

### Final note

A filename is a label written by the client. It is useful for display and useless as an authorization input. Generate the name that the application uses, keep the original name as data, and verify that no path in the system is built from the display field. The test matrix in this note is a compact check that the separation still holds after a code change.

## References

- [OWASP File Upload Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [CWE-22: Improper Limitation of a Pathname to a Restricted Directory](https://cwe.mitre.org/data/definitions/22.html) — MITRE. Accessed 2026-11-26.
- [CWE-434: Unrestricted Upload of File with Dangerous Type](https://cwe.mitre.org/data/definitions/434.html) — MITRE. Accessed 2026-11-26.
- [Python os.path documentation](https://docs.python.org/3/library/os.path.html) — Python Software Foundation. Accessed 2026-11-26.
- [Node.js path documentation](https://nodejs.org/api/path.html) — Node.js contributors. Accessed 2026-11-26.
- [Django file uploads documentation](https://docs.djangoproject.com/en/stable/topics/http/file-uploads/) — Django Software Foundation. Accessed 2026-11-26.
- [Unicode Standard Annex 15: Unicode Normalization Forms](https://www.unicode.org/reports/tr15/) — Unicode Consortium. Accessed 2026-11-26.
- [PortSwigger Web Security Academy: File upload vulnerabilities](https://portswigger.net/web-security/file-upload) — PortSwigger. Accessed 2026-11-26.
