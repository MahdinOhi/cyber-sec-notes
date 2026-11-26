---
title: Secure File Upload Lab
aliases:
  - Secure File Upload Lab
tags:
  - web-security
  - lab
  - secure-coding
  - file-upload
type: lab
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Secure File Upload Lab

> [!info]+ Key idea
>
> A file upload endpoint accepts data that the server may later execute or serve. This lab shows how a permissive upload handler writes attacker-controlled files, and how extension checks, content inspection, and safe storage turn the same endpoint into a controlled input channel.

## Title

Secure File Upload Lab: Controlling Untrusted Files on a Local Server. This lab builds a local Flask upload service. The reader uploads a harmless test file with a misleading name and observes unsafe handling. Then the reader applies a layered defense and repeats the test.

## Objective

The reader will build two upload endpoints. The first saves any uploaded file under its original name in a web-served directory. The second validates the extension, reads the file signature, generates a new random name, stores files outside the web root, and serves them with a download header. The reader will prove that the unsafe endpoint can place a file in a served path and that the secure endpoint cannot.

## Difficulty

Intermediate. The reader needs Python, HTTP, and basic filesystem knowledge. No prior upload exploit experience is required.

## Learning Outcomes

After this lab, the reader can:

1. Describe the threat model of a file upload feature.
2. Explain why trusting the original filename is dangerous.
3. Distinguish extension validation from content validation.
4. Use a file signature (magic bytes) to confirm a file type.
5. Store uploads outside the document root with a generated name.
6. Serve uploaded files with `Content-Disposition: attachment` and a safe MIME type.
7. Apply size limits and reject archive path traversal.
8. Map the flaw to A01 Broken Access Control and A05 Injection in OWASP Top 10 2025.

## Prerequisites

The reader should know:

- HTTP multipart form requests.
- Basic filesystem paths and permissions.
- Python file handling.
- The difference between a filename and file content.

Review [[Unsafe-File-Uploads]], [[MIME-Type-Validation]], [[File-Extension-and-Filename-Handling]], and [[Secure-Upload-and-Download]] before this lab.

## Required Tools

| Tool | Purpose | Why it is safe here |
|---|---|---|
| Docker Engine 24+ | Runs the lab app | Isolated container, loopback only |
| Python 3.11+ | Runs app and tests | No external calls |
| Flask 3.0+ | Accepts multipart uploads | Local service |
| `curl` 8+ | Sends upload requests | Targets `127.0.0.1` |
| `file` 5.45+ | Reads file signatures | Local inspection |
| A browser | Requests uploaded paths | Opens localhost only |

Use a lab virtual machine. Take a snapshot before starting. Use only invented test files.

## Software Versions

The lab was designed with:

- Docker Engine 24.0.7 or newer.
- Python 3.11.8.
- Flask 3.0.3.
- `curl` 8.6.0.
- `file` 5.45 or newer.

The signature bytes for PNG and text are stable across versions. The `file` output wording may differ. Check the reported type rather than the exact sentence.

## Lab Architecture

The lab has two upload routes and two storage directories. One directory is served by the app. The other is private. The diagram shows where files land.

```mermaid
flowchart LR
  C["Test client curl"] --> P["Multipart POST to 127.0.0.1"]
  P --> U{"Which route"}
  U -->|"unsafe"| A["Save with original name in static dir"]
  U -->|"secure"| B["Validate extension and signature"]
  B --> OK{"Checks pass"}
  OK -->|"No"| R["Return 400 and store nothing"]
  OK -->|"Yes"| S["Generate random name in private dir"]
  S --> M["Serve through download route with attachment header"]
  A --> X["File reachable at a public path"]
```

The unsafe path writes into a directory that the app serves. The secure path writes outside that directory and exposes files only through a controlled route. That route adds a download header and a fixed MIME type.

## Environment Setup

Perform these steps in a lab virtual machine.

1. Create a working directory.

```bash
mkdir -p ~/labs/file-upload && cd ~/labs/file-upload
```

The command creates and enters a dedicated folder for lab files.

2. Create a `Dockerfile`.

```dockerfile
FROM python:3.11-slim
WORKDIR /app
RUN pip install --no-cache-dir Flask==3.0.3
RUN mkdir -p /app/static/uploads /app/private_uploads
COPY app.py /app/app.py
EXPOSE 5000
CMD ["python", "/app/app.py"]
```

The `RUN mkdir` line creates two directories. The `static/uploads` directory is served directly by Flask. The `private_uploads` directory is not served. This split makes the security difference visible.

3. Build and start the container.

```bash
docker build -t sec-upload-lab .
docker run -d --name upload-lab -p 127.0.0.1:5000:5000 sec-upload-lab
```

The port mapping binds to loopback only. No remote host can reach the service.

4. Create a harmless test file with a misleading name.

```bash
printf 'HELLO LAB DUMMY DATA\n' > payload.txt
printf '\x89PNG\r\n\x1a\nDUMMY' > fake.png
```

The first file is plain text. The second file starts with the PNG signature bytes but is not a real image. These files are safe. They help show that names and signatures can disagree.

5. Confirm the service responds.

```bash
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:5000/health
```

Expected output is `200`.

## Safety Requirements

> [!warning]+ Authorized lab only
>
> Upload only to `127.0.0.1`. Never upload test files to a public service. Use dummy files with no real data.

- Do not upload files that contain real credentials or personal data.
- Keep the container bound to loopback.
- The test files here are inert text. Do not create a working web shell or real executable payload.
- Take a VM snapshot before the first upload.
- Remove the container and image during cleanup.

## Step-by-Step Procedure

1. Start the container. Confirm `/health` returns 200.
2. Read the app file. Find the unsafe route that uses the original filename.
3. Upload `payload.txt` to the unsafe route. Confirm the file appears under a served path.
4. Request the served path with `curl`. Confirm the content is reachable.
5. Upload a file with a double extension such as `notes.txt.png` to the unsafe route. Observe how the original name is kept.
6. Upload the same files to the secure route. Confirm the server rejects the misleading file and accepts valid text only.
7. Inspect the saved name in the private directory. Confirm it is a generated name, not the original name.
8. Request the file through the download route. Confirm the `Content-Disposition: attachment` header.
9. Try a path with `../` in the filename. Confirm the secure route rejects it.
10. Complete Verification and Cleanup.

## Commands and Code

The vulnerable app comes first. Save it as `app.py`.

```python
import os
from flask import Flask, request, jsonify, send_from_directory

app = Flask(__name__)
STATIC_UP = "/app/static/uploads"
PRIVATE_UP = "/app/private_uploads"

@app.get("/health")
def health():
    return {"status": "ok"}

@app.post("/unsafe/upload")
def unsafe_upload():
    f = request.files.get("file")
    if not f:
        return jsonify({"error": "no file"}), 400
    path = os.path.join(STATIC_UP, f.filename)
    f.save(path)
    return jsonify({"saved": f.filename, "path": "/static/uploads/" + f.filename})
```

The unsafe route takes `f.filename` from the request. That name is fully controlled by the client. The code joins it to a served directory and saves. A client can include path separators or a misleading extension. Flask then serves the file as static content. This is the flaw.

The secure additions follow. Append this code to the same file.

```python
import secrets
from pathlib import Path
from werkzeug.utils import secure_filename

ALLOWED = {"txt", "csv"}
MAX_BYTES = 1024 * 1024

def allowed_extension(filename):
    return "." in filename and filename.rsplit(".", 1)[1].lower() in ALLOWED

def looks_like_text(stream):
    head = stream.read(64)
    stream.seek(0)
    return b"\x00" not in head and b"<?php" not in head.lower()

@app.post("/secure/upload")
def secure_upload():
    f = request.files.get("file")
    if not f or not f.filename:
        return jsonify({"error": "no file"}), 400
    if not allowed_extension(f.filename):
        return jsonify({"error": "extension not allowed"}), 400
    if not looks_like_text(f.stream):
        return jsonify({"error": "content check failed"}), 400
    f.stream.seek(0, os.SEEK_END)
    size = f.stream.tell()
    f.stream.seek(0)
    if size > MAX_BYTES:
        return jsonify({"error": "file too large"}), 400
    token = secrets.token_hex(16)
    saved = token + ".txt"
    f.save(os.path.join(PRIVATE_UP, saved))
    return jsonify({"id": token, "bytes": size})

@app.get("/secure/download/<token>")
def secure_download(token):
    if len(token) != 32 or any(c not in "0123456789abcdef" for c in token):
        return jsonify({"error": "bad token"}), 400
    path = os.path.join(PRIVATE_UP, token + ".txt")
    return send_from_directory(
        PRIVATE_UP, token + ".txt",
        mimetype="text/plain",
        as_attachment=True,
        download_name="upload.txt"
    )
```

The `allowed_extension` function uses an allowlist. Only `txt` and `csv` pass. The `secure_filename` import is available for cases where a name must be kept, but this route does not use the original name at all. The `looks_like_text` function reads the first 64 bytes. It rejects a null byte and a PHP open tag. A null byte often signals a binary file disguised as text. The check is simple and clear. Real systems use a maintained library for deep inspection. The size check reads the stream length without loading the whole file. The `secrets.token_hex` function generates a random name that the attacker cannot guess. The download route validates the token before building a path. That step stops path traversal. The `send_from_directory` call sets a fixed MIME type and forces a download with `as_attachment=True`. Forcing a download stops a browser from rendering uploaded HTML.

Note a deliberate limit. `secure_filename` is imported but not used because a generated name is stronger. In code you write, remove the unused import.

The test commands follow. Upload the text file to the unsafe route.

```bash
curl -s -F "file=@payload.txt" http://127.0.0.1:5000/unsafe/upload
```

The `-F` flag creates a multipart form request. The response gives a path. Request that path.

```bash
curl -s http://127.0.0.1:5000/static/uploads/payload.txt
```

The dummy text appears. This proves the file is served.

Upload the PNG-signature file to the secure route.

```bash
curl -s -F "file=@fake.png" http://127.0.0.1:5000/secure/upload
```

The response is an error about the extension. The file is not stored.

Rename the text file to a permitted name with a false signature and try again.

```bash
cp payload.txt notes.txt
curl -s -F "file=@notes.txt" http://127.0.0.1:5000/secure/upload
```

The response contains an `id` token and byte count. Store the token for the next command.

```bash
curl -s -D - -o /dev/null "http://127.0.0.1:5000/secure/download/TOKEN_HERE"
```

Replace `TOKEN_HERE` with the returned id. The `-D -` flag prints response headers. Confirm the `Content-Disposition: attachment` header and `text/plain` MIME type.

Test path traversal.

```bash
curl -s -F "file=@payload.txt;filename=../escape.txt" http://127.0.0.1:5000/secure/upload
```

The secure route generates its own name. The `../` text never reaches the filesystem path. The upload still succeeds under a random name. That is safe. If you want a stricter design, reject any filename that contains a slash.

## Expected Output

The following output is illustrative. It was not captured from a live run.

Unsafe upload response:

```json
{"path": "/static/uploads/payload.txt", "saved": "payload.txt"}
```

Request to the served path:

```text
HELLO LAB DUMMY DATA
```

Secure upload of `fake.png`:

```json
{"error": "extension not allowed"}
```

Secure upload of `notes.txt`:

```json
{"id": "9f2c...64hexchars", "bytes": 21}
```

Download response headers, abbreviated:

```http
HTTP/1.1 200 OK
Content-Disposition: attachment; filename=upload.txt
Content-Type: text/plain
```

The id in real output is 32 hexadecimal characters. It is shortened here for readability.

## Technical Explanation

A file upload is a trust boundary. The client chooses the bytes, the name, and the declared type. The server must not trust any of those values. The classic failure is saving the original name into a directory that the web server serves. If the server also executes files with certain extensions, an attacker can place code on the server. Even without execution, serving attacker HTML can cause stored XSS in the application's origin.

The first defense is an extension allowlist. An allowlist names the extensions the application truly needs. A denylist that blocks `.php` or `.jsp` fails because attackers use alternate extensions, case changes, or trailing dots. The allowlist should compare a lowercase value from `rsplit('.', 1)`. A filename with no dot fails. A filename such as `notes.txt.png` fails because the last extension is `png`. That is the safe behavior for this lab.

The second defense is content inspection. A filename is a label, not a fact. The bytes decide the real type. File signatures, often called magic bytes, are fixed byte sequences at the start of common formats. A PNG file starts with an eight-byte sequence. A JPEG file starts with different bytes. Checking the signature catches a file renamed from an executable to `.txt`. This lab uses a simple text check because the lab accepts text only. Production systems should use a maintained detection library and treat the result as a hint, not proof.

The third defense is storage outside the web root. The web root is the directory a server exposes to clients. If uploads land there, a direct URL may reach them. Storing in a private directory breaks that path. Files leave only through a route that the application controls. That route can apply access control, logging, and safe headers.

The fourth defense is a generated filename. A random token removes attacker control over the saved name. It also stops collisions and path traversal. The token should come from a cryptographically secure generator such as `secrets.token_hex`. A predictable counter is not enough because it lets an attacker guess other users' files.

The fifth defense is safe delivery. The `Content-Disposition: attachment` header tells the browser to download rather than render. Rendering is dangerous for HTML and SVG files. A fixed MIME type stops the browser from sniffing a different type. The `X-Content-Type-Options: nosniff` header reinforces that decision. Together these steps reduce stored XSS risk.

Size limits are the sixth defense. Without a limit, an attacker can fill the disk. A large upload also consumes memory if the framework buffers it. Check the size after reading the stream length. Reject values above a clear threshold.

Archive files add a separate risk. A ZIP archive can contain entries with `../` in their paths. Extracting such an archive can write outside the target folder. This lab does not extract archives. If a future feature does, each entry path must be checked after resolution. See [[Archive-Extraction-Vulnerabilities]] for depth.

In OWASP Top 10 2025, unsafe uploads can map to more than one category. When the flaw lets a user write where they should not, A01 Broken Access Control applies. When uploaded content becomes executable code, A05 Injection applies. This lab shows both views. In OWASP Top 10 2021, broken access control was also A01, so that number did not change.

Content-type confusion is a related failure. A client can declare `Content-Type: image/png` while sending an HTML file. If the server echoes that declared type, the browser may render HTML in the application's origin. That enables stored XSS. The server must derive the type from the bytes, not the request header. The `nosniff` header stops the browser from reinterpreting a declared type.

Double extensions are another trick. A name such as `invoice.html.txt` ends in `.txt` and passes an allowlist. Some older servers execute the file based on an earlier extension in the chain. The safe response is to ignore the original name entirely, as this lab does. Store by token and serve by token. Then no extension from the client ever reaches a path or a response header.

## Security Analysis

The threat model has an unauthenticated client who controls a multipart upload. The asset is the server filesystem and the browser sessions of other users who view uploaded content.

The attack surface is the upload route, the storage directory, and the delivery route. Each has a distinct check.

The root cause of the found issue is trusting client-supplied metadata. The prerequisite is an endpoint that saves files under a served path with the original name. The mechanism is name and type confusion. The impact in this lab is that dummy content is reachable at a guessed URL. In a real deployment the impact could be code execution or stored XSS.

Detection starts with a harmless file that has a false extension. Upload it and try to fetch it. If the server serves it under the original name, the design is unsafe. Check the response headers for a forced download. Check whether the saved name changed.

Prevention uses layered controls. Extension allowlist, content inspection, random names, private storage, safe delivery headers, and size limits. Each control stands alone. If one fails, others still hold. This is defense in depth.

Mitigation after discovery follows a clear order. Stop writing to the served directory. Move existing files to private storage. Add validation to the upload route. Add the download route with safe headers. Add regression tests. Deploy. Re-run the upload tests.

Limitations matter. Signature checks are not proof. A crafted file can carry a valid signature and harmful content deeper in the file. Random names stop guessing but not authorized misuse. Access control must still decide who may download a file. This lab uses no authentication, so a real system must add it.

Residual risk remains. Malware scanning is out of scope here. A production service should scan uploads with an updated engine. Quarantine and delayed publication reduce risk further.

## Verification

Perform these checks before finishing.

1. Upload `notes.txt` to `/secure/upload`. Confirm status 200 and a 32-character token.
2. Confirm the saved filename in `/app/private_uploads` equals the token plus `.txt`. Use `docker exec upload-lab ls /app/private_uploads`.
3. Confirm no file with the original name appears in `/app/static/uploads`.
4. Download by token. Confirm status 200 and an attachment header.
5. Send a file with extension `.png`. Confirm status 400 and no stored file.
6. Send a file larger than `MAX_BYTES`. Confirm status 400. Generate one with a loop in the shell if needed.
7. Send a filename containing a slash. Confirm the generated name contains no slash.
8. Confirm the response never echoes the original filename for the secure route.

Record each result in a table with input, expected status, actual status, and pass or fail.

> [!note]+ Evidence quality
>
> All output shown above is illustrative. It was not captured from a live run. Write your own observed output and label it as captured.

## Troubleshooting

Problem: Flask returns 413 for a large upload.
Solution: Flask has a request size limit. Configure `MAX_CONTENT_LENGTH` to a value that matches your intended limit. Confirm the limit you want before changing it.

Problem: The `file` command reports "ASCII text" for the PNG-signature file.
Solution: The test file has only a signature and a few bytes. That is enough to show the extension check. Create a fuller dummy file if you want a clearer signature result.

Problem: The download route returns 404.
Solution: The token may be wrong or the file was stored with a different name. List the private directory inside the container. Confirm the token string exactly.

Problem: `send_from_directory` sends the wrong MIME type.
Solution: Check that you pass `mimetype="text/plain"`. Confirm `as_attachment=True` is set.

## Cleanup

Run these commands when the lab is complete.

```bash
docker stop upload-lab
docker rm upload-lab
docker rmi sec-upload-lab
rm -rf ~/labs/file-upload
```

These commands stop and remove the container, delete the image, and remove the working directory and dummy files. Revert the virtual machine snapshot if you used one. Confirm no lab container remains.

## Review Questions

1. Why is the original filename untrusted?
2. What is the difference between an extension check and a content check?
3. What are magic bytes, and what can they prove? What can they not prove?
4. Why store uploads outside the web root?
5. How does a random name stop path traversal?
6. Why force a download with `Content-Disposition: attachment`?
7. What extra risk do archive files introduce?
8. Which OWASP Top 10 2025 categories can apply to an unsafe upload?

## References

- [OWASP File Upload Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OWASP Unrestricted File Upload](https://owasp.org/www-community/vulnerabilities/Unrestricted_File_Upload) — OWASP. Accessed 2026-11-26.
- [Flask Documentation: File Uploads](https://flask.palletsprojects.com/en/stable/patterns/fileuploads/) — Pallets Projects. Accessed 2026-11-26.
- [Werkzeug Documentation: secure_filename](https://werkzeug.palletsprojects.com/en/stable/utils/#werkzeug.utils.secure_filename) — Pallets Projects. Accessed 2026-11-26.
- [Python secrets Documentation](https://docs.python.org/3/library/secrets.html) — Python Software Foundation. Accessed 2026-11-26.
- [MDN: Content-Disposition](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Disposition) — Mozilla. Accessed 2026-11-26.
- [MDN: X-Content-Type-Options](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/X-Content-Type-Options) — Mozilla. Accessed 2026-11-26.
- [OWASP Top 10 2025: A01 Broken Access Control](https://owasp.org/Top10/2025/A01_2025-Broken_Access_Control/) — OWASP. Accessed 2026-11-26.
