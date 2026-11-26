---
title: MIME Type Validation
aliases:
  - MIME Validation
  - Content Type Validation
tags:
  - web-security
  - file-upload
  - http
  - validation
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# MIME Type Validation

> [!info]+ Key idea
>
> A MIME type describes the nature of a file or HTTP body. The type declared by a client is untrusted. Safe validation inspects the file's content, uses a maintained detection library, and serves uploads with a fixed type chosen by the server.

## 1. Fundamentals

### Definition

MIME stands for Multipurpose Internet Mail Extensions. A MIME type is a label such as `image/png` or `text/html` that describes the kind of content. In HTTP, the `Content-Type` header carries this label. In file uploads, the multipart part includes its own `Content-Type` header supplied by the browser.

Validation means deciding whether the declared or detected type is acceptable for the feature. The key problem is that the declared type is data provided by the client. An attacker can set it to any value.

### Why MIME types matter

Browsers use content types to decide how to render a response. A file served as `text/html` may execute scripts. The same bytes served as `text/plain` are displayed as text. If an attacker controls the content type of an uploaded file, they may cause active content to be interpreted.

Browsers also perform content sniffing (guessing the type from bytes) when the declared type is missing or generic. The `X-Content-Type-Options: nosniff` header tells the browser not to guess.

### Types of MIME check

- Declared type check: reads the client-supplied `Content-Type` header. Weak because the client controls it.
- Extension check: maps a filename suffix to a type. Weak because the filename is client-controlled.
- Magic byte check: inspects the first bytes of the file for a known signature. Stronger but not complete.
- Library detection: uses a maintained library that combines several signals. Strongest practical option.

### Simple illustrative example

A lab upload endpoint accepts any file whose declared type begins with `image/`. A learner submits a harmless text file with that declared type and observes that the application accepts it. This shows that the declared type is not evidence. The example is illustrative and local.

### Importance

MIME validation is a core part of upload defense. It appears in the OWASP File Upload Cheat Sheet and relates to [[Unsafe-File-Uploads]], [[File-Extension-and-Filename-Handling]], and [[Secure-Upload-and-Download]].

## 2. Technical internals

### HTTP and multipart headers

A normal response might contain:

```http
HTTP/1.1 200 OK
Content-Type: image/png
X-Content-Type-Options: nosniff
Content-Length: 2048
```

An upload part might contain:

```http
Content-Disposition: form-data; name="file"; filename="avatar.png"
Content-Type: image/png
```

Both headers are authored by the client. The server must not treat them as facts.

### Magic bytes

Many file formats begin with a signature.

- PNG begins with an eight-byte signature starting with `89 50 4E 47`.
- JPEG begins with `FF D8 FF`.
- PDF begins with `%PDF`.
- GIF begins with `GIF87a` or `GIF89a`.

A validator can compare the first bytes with known signatures. Hexadecimal notation such as `FF D8` represents bytes as base-16 numbers. A polyglot file can satisfy more than one format, so signature checks alone are not sufficient.

### Detection libraries

Maintained libraries parse more of the file and return a detected type. Examples include `python-magic` in Python and `file-type` in Node.js. Using a library is preferred over hand-written byte checks because it handles many formats and updates over time.

### Serving decisions

The server should serve uploads with a fixed type based on the detected format and the purpose of the endpoint. For example, a file detected as PNG can be served as `image/png` from an image endpoint. User-supplied type strings should never be copied into a response header.

### Content sniffing

If a response has no clear content type, a browser may sniff. A file containing HTML markup may be treated as HTML. The `nosniff` header prevents this. It is a browser-side defense and does not replace server-side validation.

### Flow diagram

```mermaid
flowchart TD
  A["Uploaded file bytes"] --> B["Read declared content type"]
  B --> C["Ignore for authorization"]
  A --> D["Detect type from content with library"]
  D --> E{"Detected type allowed?"}
  E -->|No| F["Reject upload"]
  E -->|Yes| G["Store with generated name"]
  G --> H["Serve with fixed server chosen type"]
```

The diagram separates the untrusted declared type from the trusted detection step. The declared type may be logged but should not drive decisions.

## 3. Security analysis

### Threat model

The attacker controls file bytes and declared metadata. The goal is to have the server or browser interpret the file as active content.

### Attack surface

- Upload handlers that trust `Content-Type`.
- Serving endpoints that echo the client type.
- Image processors that accept mislabeled files.
- Browsers that sniff ambiguous content.

### Root cause

The root cause is treating client-supplied type metadata as authoritative and allowing the response type to be influenced by user input.

### Affected components

- Multipart parsers.
- Validation logic.
- Detection libraries.
- Response header generation.
- Browser rendering behavior.

### Prerequisites

1. An upload endpoint accepts user files.
2. Type decisions use client metadata.
3. Uploaded files are served from an origin that can run active content.

### Mechanism

The attacker declares a harmless type while supplying content that the browser or server will interpret as active. If the application trusts the declaration, the file is accepted and later served in a way that enables interpretation.

### Impact

- Stored cross-site scripting when HTML or SVG is served as an image.
- Execution of server-side scripts when a mislabeled file is stored in an executable path.
- Bypass of upload restrictions.
- Content confusion that defeats downstream processing controls.

### Detection

Review code for copying request-provided content types into responses. Check that validation uses content detection. Add tests that submit a file with a mismatched declared type and confirm rejection or safe handling.

### Limitations

- Magic bytes can be forged. A file can begin with a valid image signature and contain other content after it.
- Detection libraries can have bugs and may not cover every format.
- Type validation does not replace storage confinement. See [[Unsafe-File-Uploads]].

## 4. Practical implementation

### Vulnerable Django validation

```python
# Lab only. Do not deploy.
from django.http import HttpResponse

def upload(request):
    file = request.FILES["file"]
    if file.content_type.startswith("image/"):
        save_file(file)
        return HttpResponse("accepted")
    return HttpResponse("rejected", status=400)
```

The check uses the client-provided content type. An attacker can declare any value.

### Corrected Django validation

```python
# Lab-safe: detect type from content and fix serving type.
from django.http import HttpResponse, HttpResponseBadRequest
import magic  # python-magic

ALLOWED = {
    "image/png": ".png",
    "image/jpeg": ".jpg",
}

def upload_safe(request):
    file = request.FILES["file"]
    header = file.read(2048)
    file.seek(0)
    detected = magic.from_buffer(header, mime=True)
    if detected not in ALLOWED:
        return HttpResponseBadRequest("File type not allowed")
    save_file_safely(file, ALLOWED[detected])
    return HttpResponse("accepted")
```

The corrected view reads a header buffer, detects the type with `python-magic`, and maps it to an allowed extension. Dependencies are Python 3.11, Django, and `python-magic`, which requires the system library `libmagic`. Read the first bytes then seek back so the file can be saved.

### Safe serving in Django

```python
# Lab-safe: never echo the uploaded type.
from django.http import HttpResponse

def serve_image(request, key):
    data = load_by_key(key)
    return HttpResponse(data, content_type="image/png",
                        headers={"X-Content-Type-Options": "nosniff"})
```

The response type is fixed from server-side knowledge. The `nosniff` header stops browser guessing.

### Vulnerable Express.js validation

```javascript
// Lab only. Do not deploy.
app.post("/upload", upload.single("file"), (req, res) => {
  if (req.file.mimetype.startsWith("image/")) {
    res.send("accepted");
  } else {
    res.status(400).send("rejected");
  }
});
```

The `mimetype` field comes from the multipart part header.

### Corrected Express.js validation

```javascript
// Lab-safe: detect from bytes and fix the response type.
const FileType = require("file-type");

app.post("/upload-safe", upload.single("file"), async (req, res) => {
  const type = await FileType.fromBuffer(req.file.buffer);
  if (!type || !["image/png", "image/jpeg"].includes(type.mime)) {
    return res.status(400).send("File type not allowed");
  }
  res.send("accepted");
});

app.get("/image/:key", (req, res) => {
  const data = loadByKey(req.params.key);
  res.set("Content-Type", "image/png");
  res.set("X-Content-Type-Options", "nosniff");
  res.send(data);
});
```

Dependencies are Node.js 20 or later, Express, a multipart parser, and `file-type`. The serving handler sets a fixed type and the anti-sniffing header.

### Testing method

1. Create a harmless text file and copy its bytes with an image declared type.
2. Submit it to the vulnerable endpoint and confirm acceptance.
3. Submit it to the corrected endpoint and confirm rejection.
4. Confirm that the serving endpoint always sends the fixed type.
5. Label outputs as illustrative.

## 5. Advanced topics

### Polyglot files

A polyglot satisfies two formats at once, such as a file that is both a valid image and a valid archive. Content detection may report the image type while a downstream tool processes the archive. The defense is to avoid processing uploaded content with powerful tools when possible, and to run any processor with strict limits and low privileges.

### Content disarm

For document formats that legitimately contain active features, a disarm service can rebuild the document without macros or scripts. This is an additional layer after type validation.

### Browser defenses

The `nosniff` header and a restrictive Content Security Policy reduce the impact of active content. These are described in the browser security domain. They do not replace server-side checks.

### Trade-offs

Detection libraries add a dependency and processing cost. Hand-written signature checks are smaller but fragile. Use a maintained library and keep it updated.

> [!note]+ Related notes
>
> Upload fundamentals in [[Unsafe-File-Uploads]], names in [[File-Extension-and-Filename-Handling]], archives in [[Archive-Extraction-Vulnerabilities]], and serving design in [[Secure-Upload-and-Download]].

### Worked type-mismatch trace (illustrative)

The following lab request declares an image type but carries text bytes. No real host is contacted.

```http
POST /upload HTTP/1.1
Host: lab.example.local
Content-Type: multipart/form-data; boundary=lab

--lab
Content-Disposition: form-data; name="file"; filename="note.txt"
Content-Type: image/png

plain text bytes
--lab--
```

A validator that trusts the declared type accepts the file. A validator that detects the type from bytes sees text and rejects it. The difference is not the file content; it is which metadata the decision used.

A served response shows the other half of the problem.

```http
HTTP/1.1 200 OK
Content-Type: text/html
X-Content-Type-Options: nosniff

<html><body>lab markup</body></html>
```

If this response came from an uploaded file whose type was chosen by the client, a browser could interpret it as active content. Serving with a fixed type and the anti-sniffing header prevents that.

### Signature checks in detail

A magic byte check reads the first bytes of a file and compares them with known signatures. PNG begins with an eight-byte sequence starting with hexadecimal `89 50 4E 47`. JPEG begins with `FF D8 FF`. PDF begins with the ASCII text `%PDF`. GIF begins with `GIF87a` or `GIF89a`.

A signature check is better than a declared type but still incomplete. A file can begin with a valid signature and contain different content later. A polyglot can satisfy two formats at once. A detection library that parses more of the file is preferred. For high-risk formats, re-encoding with a trusted library produces a clean output whose structure the application controls.

### Sniffing behaviour

A browser may sniff content when the declared type is missing or generic. The `X-Content-Type-Options: nosniff` header disables this. It is supported by modern browsers and should be set on every response that carries user-influenced content. It is a browser-side defense, so it does not replace server validation. An attacker using a non-browser client is unaffected.

### Detection and testing

Add tests that submit each allowed format with the wrong declared type, and each disallowed format with an allowed declared type. Assert that decisions follow detected content. Add a test that confirms the serving endpoint ignores any client-supplied type parameter. Record the detected type in internal logs with a correlation identifier so that suspicious patterns can be reviewed.

### Common mistakes

- Reading only the declared type from the multipart header.
- Mapping the file extension to a type and stopping there.
- Copying a client-supplied type into a response header.
- Serving SVG as an image without considering that SVG can contain script.
- Relying on a browser header instead of server configuration.
- Forgetting to set anti-sniffing headers on error responses that include user data.

### Defense summary

Detect type from bytes with a maintained library, compare against a strict allowlist, store with a generated name outside the web root, and serve with a fixed type and anti-sniffing header. Treat SVG and HTML-like formats as active content or reject them for untrusted uploads.

> [!note]+ Related notes
>
> Upload fundamentals in [[Unsafe-File-Uploads]], names in [[File-Extension-and-Filename-Handling]], archives in [[Archive-Extraction-Vulnerabilities]], and delivery in [[Secure-Upload-and-Download]].

### Type allowlists by feature

Different features need different types. An avatar upload may allow only two image formats. A document upload may allow only PDF. A generic attachment feature may allow more, but should still reject active formats such as HTML, SVG, and script-like content. Define the allowlist per feature rather than globally.

Where SVG is required, treat it as active content. Serve it from a separate origin with no cookies and a restrictive content security policy. This reduces the impact of embedded script. If that isolation is not available, reject SVG for untrusted uploads.

### Detection library limitations

A detection library identifies common formats by structure. It may not detect a deliberately malformed file, and it may report a format that a downstream tool interprets differently. Use detection as one control among several. Store outside the web root, serve with fixed headers, and process with low privileges.

### Error handling

Return the same message for a wrong type and a malformed file. Do not include the detected type or parser details. Log the detected type internally with a correlation identifier. A pattern of mismatches may indicate an automated test or an attack.

### Testing matrix

For each allowed type, test a valid file, a file with the wrong declared type, a truncated file, a file with trailing data, and a polyglot built in the lab. Assert that only the valid file is accepted. For each response endpoint, assert that the content type is fixed and that the anti-sniffing header is present.

### Verification checklist

1. No decision uses the client-supplied content type.
2. Detection runs on bytes before storage.
3. The allowlist is per feature and rejects active formats.
4. Serving headers are fixed.
5. Errors are uniform.
6. Dependency versions of the detection library are tracked.

### Common mistakes revisited

- Accepting a declared type because it matches an allowlist.
- Serving an uploaded file from a static path.
- Trusting a browser to guess correctly.
- Allowing script-like formats for convenience.
- Ignoring trailing data after a valid header.

### Historical background of content type handling

Early browsers relied on declared content types and file extensions to decide how to display a response. Attackers learned that a file served with an active type could execute script. Browsers then added sniffing to guess types when declarations were missing or wrong. Sniffing introduced a new risk because a file intended as text could be interpreted as HTML. The anti-sniffing header was added so servers could disable the behaviour.

On the server side, upload handlers initially trusted the type declared in the multipart header. Content detection libraries were introduced to inspect bytes instead. The current guidance combines both sides: detect types from bytes, store safely, serve with fixed types, and set the anti-sniffing header.

### Worked lab exercise for type decisions

A learner creates a local Django upload endpoint that detects types from bytes. A text file declared as an image is rejected. A valid image is accepted and stored under a generated name. A download endpoint serves the image with a fixed type and the anti-sniffing header. The learner inspects the response headers and records them as illustrative output.

The learner repeats the exercise in Express.js with a byte-based detection library. A truncated image is rejected. A file with trailing data after a valid header is examined and rejected by the strict schema. The learner then removes the anti-sniffing header and observes that the response still has the correct type, noting that the header is an additional browser-side control rather than the primary one.

### Operational guidance

Define type allowlists per feature. An avatar feature should not accept documents. A document feature should not accept active formats. Keep the detection library updated and track its version. Add tests for each allowed type and for common mismatches. Review error messages so that they do not reveal detection details.

### Trade-offs

Strict detection may reject files that are valid but unusual. Re-encoding images creates clean output but changes bytes. Rejecting SVG removes a useful format but avoids active content. Document these decisions and provide an alternative workflow where the format is genuinely needed.

### Threat model summary

The asset is the browser's interpretation of served content. The attacker controls file bytes and declared metadata. The entry points are upload parts and download responses. The assumption that fails is that a declared type describes the bytes.

The threat actor may be any uploader. The attacker's capability is mislabelling a file or constructing one that satisfies two formats. The impact is active content execution or bypass of an upload restriction.

The defender's controls are byte-based detection, per-feature allowlists, generated storage names, fixed response types, and the anti-sniffing header. Active formats receive additional isolation or are rejected.

Verification evidence includes a mismatch matrix with declared and detected types, header captures showing fixed values, and a record of the detection library version. Keep the matrix in the release suite.

### Residual risk and review cadence

Detection libraries can misidentify crafted files. Treat detection as one control and keep storage and serving controls independent of it. Review the allowlist when a feature changes and reject active formats by default.

Confirm the anti-sniffing header on every response that carries user-influenced content, including error responses. Add a header check to the release suite so that a future middleware change cannot remove it.

## References

- [MDN Web Docs: MIME types](https://developer.mozilla.org/en-US/docs/Web/HTTP/Basics_of_HTTP/MIME_types) — Mozilla. Accessed 2026-11-26.
- [MDN Web Docs: X-Content-Type-Options](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/X-Content-Type-Options) — Mozilla. Accessed 2026-11-26.
- [OWASP File Upload Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [CWE-434: Unrestricted Upload of File with Dangerous Type](https://cwe.mitre.org/data/definitions/434.html) — MITRE. Accessed 2026-11-26.
- [python-magic documentation](https://github.com/ahupp/python-magic) — python-magic contributors. Accessed 2026-11-26.
- [file-type npm package](https://www.npmjs.com/package/file-type) — Sindre Sorhus and contributors. Accessed 2026-11-26.
- [RFC 6838: Media Type Specifications and Registration Procedures](https://www.rfc-editor.org/rfc/rfc6838) — IETF. Accessed 2026-11-26.
- [PortSwigger Web Security Academy: File upload vulnerabilities](https://portswigger.net/web-security/file-upload) — PortSwigger. Accessed 2026-11-26.
