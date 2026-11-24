---
title: HTTP Analysis in Wireshark
aliases:
  - Wireshark HTTP Analysis
  - Analysing HTTP Traffic with Wireshark
tags:
  - wireshark
  - tools
  - http
  - web
type: tool
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# HTTP Analysis in Wireshark

> [!info]+ Key idea
>
> Wireshark decodes HTTP request lines, status lines, headers, and bodies into named fields such as `http.request.method`, `http.request.uri`, and `http.response.code`. Because HTTP is clear text, those fields let you read a whole web conversation in a prepared lab capture, which is exactly why encrypted transport is necessary.

## Introduction

The Hypertext Transfer Protocol carries web requests and responses. For the protocol background, see `01-Networking-Fundamentals/Protocols/HTTP.md` in the networking fundamentals domain. This note covers the Wireshark-specific work: which fields exist, how to filter them, how to use the statistics windows, and how to automate extraction.

HTTP normally runs over TCP port 80. Wireshark decodes it on that port and also on a configurable list of alternate ports. When an application uses port 8080 or another value, use Analyze, then Decode As, to tell Wireshark to treat that port as HTTP. Without this, the payload appears only as TCP data.

> [!warning]+ Authorized use only
>
> Analyse only local lab web traffic or prepared captures. HTTP frequently carries cookies and credentials in clear text, so use dummy accounts and protect any capture you create.

## HTTP Fields Worth Knowing

Wireshark splits an HTTP message into a request or response line, a set of headers, and an optional body. The most useful fields are listed below.

| Field | Meaning |
|---|---|
| `http.request.method` | Method such as GET, POST, PUT, or DELETE |
| `http.request.uri` | Path and query string requested by the client |
| `http.request.full_uri` | Full URI when available from the request or referer |
| `http.host` | Value of the Host header |
| `http.user_agent` | Client software description |
| `http.cookie` | Cookie header sent by the client |
| `http.referer` | Page that linked to the request |
| `http.content_type` | Media type of the body |
| `http.content_length` | Declared body length |
| `http.response.code` | Numeric status code |
| `http.response.phrase` | Human-readable reason phrase |
| `http.response.code.desc` | Wireshark's description of the status |
| `http.set_cookie` | Set-Cookie header sent by the server |
| `http.file_data` | Decoded response body when Wireshark recognises the type |

Status codes are grouped by their first digit. Codes in the 200 range indicate success, 300 indicate redirection, 400 indicate client error, and 500 indicate server error. The field `http.response.code` is numeric, so range comparisons work naturally.

Wireshark adds generated fields for correlation. `http.request_in` appears in a response and gives the frame number of the request. `http.response_in` appears in a request and gives the reply frame. Two-pass analysis with `-2` improves these references.

```mermaid
flowchart TD
    A["TCP stream on port 80"] --> B["Request line with method and URI"]
    B --> C["Request headers including Host and Cookie"]
    C --> D["Server response with status code"]
    D --> E["Response headers including Set-Cookie"]
    E --> F["Body decoded as file data when recognised"]
    B --> G["Generated request and response frame references"]
```

## Filters That Answer Real Questions

`http` selects every packet Wireshark decoded as HTTP. It is the starting point.

`http.request.method == "GET"` selects GET requests. Replace GET with POST to find form submissions.

`http.request.uri contains "login"` finds requests whose path includes the text. This is useful for locating authentication endpoints in a lab application.

`http.host == "lab.local"` selects requests for a particular virtual host. It works even when several names resolve to the same address.

`http.response.code >= 400` selects all client and server errors. This is the first filter to apply when debugging a failing local application.

`http.response.code == 302` selects redirections. Comparing the Location header with the request URI explains the navigation path.

`http.content_type contains "application/json"` selects JSON responses. The body is then readable in the Packet Details pane or the Follow TCP Stream view.

`http.cookie contains "session"` finds requests carrying a cookie whose text includes the word session. In a lab this demonstrates how session tokens travel in clear text.

`http.request.method == "POST" and http.content_length > 0` finds form submissions with a body. Open the packet and inspect the decoded form fields.

`http contains "password"` searches decoded HTTP bytes for the text. It is broader than a named field and can locate values in bodies that Wireshark does not fully decode.

```bash
# All HTTP traffic in a prepared capture
tshark -r lab-http.pcapng -Y "http"

# Requests with method, host and URI
tshark -r lab-http.pcapng -Y "http.request" \
  -T fields -E header=y -E separator=, \
  -e frame.number -e http.request.method -e http.host -e http.request.uri

# Error responses only
tshark -r lab-http.pcapng -Y "http.response.code >= 400" \
  -T fields -e frame.number -e http.response.code -e http.request.uri

# Follow the request and response references with two-pass analysis
tshark -2 -r lab-http.pcapng -Y "http.response_in" \
  -T fields -e frame.number -e http.response_in
```

## Reassembly and the Stream View

HTTP messages often span several TCP segments. Wireshark reassembles them so that a request appears as one logical packet in the list, marked with a note that it is a reassembled PDU. The bytes came from multiple frames, which you can inspect in the reassembled tab of the Packet Bytes pane described in [[Packet-Bytes]].

For a readable dialogue, use [[Follow-TCP-Stream]]. The stream view shows the request and response together with direction colouring. This is usually the quickest way to understand a lab web exchange, while the packet list is better for counting requests and measuring timing.

## HTTP Statistics

Wireshark's Statistics menu includes an HTTP window with several tabs. The packet counter shows totals. The requests tab lists methods and URIs. Load distribution groups requests by server or endpoint. Request sequences show the order in which a client fetched resources.

The hierarchy of these statistics is documented in the User's Guide. They answer questions such as "which resource was requested most often" without writing a filter. TShark equivalents exist for some views, and `tshark -z help` lists the statistics available in your version.

## Prepared PCAP Exercise

1. Start a local web server in a lab directory with `python3 -m http.server 8000 --bind 127.0.0.1`.
2. Start a capture with `tshark -i lo -f "tcp port 8000" -a duration:20 -w lab-http.pcapng`.
3. Request an existing file and then a nonexistent path with `curl` so that one success and one error are recorded.
4. Open the file and apply `http`. Identify the request and response packets.
5. Expand a request and find `http.request.method`, `http.request.uri`, and `http.host`.
6. Apply `http.response.code >= 400` and inspect the reason phrase in the response.
7. Select a packet and open Follow TCP Stream. Confirm that the request and response appear as a continuous dialogue.
8. Run the TShark field extraction commands above and compare with the GUI.

```mermaid
flowchart TD
    A["Local curl request"] --> B["Capture on loopback with tcp port 8000"]
    B --> C["Filter http to isolate decoded messages"]
    C --> D["Read method URI and status code fields"]
    D --> E["Follow stream for the full dialogue"]
    E --> F["Verify with TShark field output"]
```

## Automation with Python

HTTP field extraction is a common automation task. The CSV form is compact and easy to parse.

```python
"""List HTTP requests from a prepared capture using field output."""
import csv
import io
import subprocess

command = [
    "tshark", "-r", "lab-http.pcapng", "-Y", "http.request",
    "-T", "fields", "-E", "header=y", "-E", "separator=,",
    "-e", "frame.number", "-e", "http.request.method",
    "-e", "http.host", "-e", "http.request.uri",
]
result = subprocess.run(command, capture_output=True, text=True, check=True)
rows = list(csv.DictReader(io.StringIO(result.stdout)))

for row in rows:
    print(
        f"{row['http.request.method']} "
        f"http://{row['http.host']}{row['http.request.uri']}"
    )
```

`-E quote=d` can be added to quote all values, which protects fields that contain commas. Always use a CSV parser rather than splitting on commas yourself.

JSON output is better when you need headers and bodies together.

```python
"""Summarise HTTP requests and responses from TShark JSON output."""
import json
import subprocess

command = [
    "tshark", "-r", "lab-http.pcapng", "-Y", "http", "-T", "json"
]
result = subprocess.run(command, capture_output=True, text=True, check=True)
packets = json.loads(result.stdout)

for packet in packets:
    http = packet["_source"]["layers"].get("http", {})
    frame = packet["_source"]["layers"].get("frame", {})
    method = http.get("http.request.method")
    code = http.get("http.response.code")
    if method:
        print(
            f"frame {frame.get('frame.number')}: "
            f"request {method} {http.get('http.request.uri', '')}"
        )
    elif code:
        print(
            f"frame {frame.get('frame.number')}: "
            f"response {code} {http.get('http.response.phrase', '')}"
        )
```

Because a packet is either a request or a response, the script checks which fields are present. Missing keys are handled by `get`, so the loop does not fail on an unusual message.

## Security Analysis

HTTP in clear text exposes several things an attacker would want. Credentials submitted in a POST body, session cookies in request headers, and sensitive data in responses can all be read directly from a capture. The demonstration in a lab is a powerful argument for HTTPS.

Session hijacking becomes possible when a cookie is observed and replayed. In a lab you can copy a cookie value from the stream view and show that the application accepts it. The remediation is to use HTTPS with secure cookies and to expire sessions.

Traffic manipulation is visible when a request is modified in transit. Without integrity protection, a clear-text response can be altered. Wireshark cannot tell you that a change was malicious, but comparing the request and response bodies can reveal unexpected content.

Detection of suspicious HTTP activity in a prepared capture includes long URIs, unusual methods, repeated error responses, and large uploads. The statistics windows and field filters above provide the evidence. Remediation belongs to web application configuration and transport encryption, which are studied in `07-Web-Security/` and [[TLS-Analysis-Wireshark]].

> [!note]+ Sensitive data handling
>
> A capture of a local vulnerable application may contain real-looking tokens even though the accounts are dummies. Delete captures and exported streams after the lab and store them in a restricted directory while working.

## Common Errors

If `http` returns nothing, the port may be non-standard. Use Decode As on the TCP port, or check that the capture actually contains payload bytes rather than only a handshake.

If a request appears truncated, check whether the snapshot length cut the payload. The Frame node field `frame.cap_len` confirms this.

If a body looks like gibberish, it may be compressed or binary. Wireshark decodes common content encodings, but not every application format. Inspect the raw bytes in [[Packet-Bytes]].

If response references are missing, rerun with `tshark -2` on the file. Generated correlation fields require a second pass.

## Performance Notes

Extracting fields with `-T fields` is much faster than printing full dissections. Apply a narrow display filter first, and consider slicing a large file with `editcap` before detailed work. Follow TCP Stream on a very large conversation can produce a large view; use the direction controls to reduce it.

## Summary

Wireshark decodes HTTP methods, URIs, headers, status codes, and bodies into filterable fields. Use `http.request` and `http.response.code` filters, the statistics windows, and Follow TCP Stream to understand a lab conversation. Automate with TShark field or JSON output, and treat every captured cookie or credential as sensitive.

## Worked Example: Analysing One Request and Response

Open a prepared capture containing a request to a local server and follow its TCP stream. The client's first line contains the method, path, and HTTP version. In a lab using `python3 -m http.server`, a GET request for a file appears with a path such as `/index.html`.

Read the request headers. Host identifies the virtual host, User-Agent identifies the client, and Accept describes what the client can process. If the application uses sessions, a Cookie header carries a token that would allow an observer to impersonate the user. This is the clearest demonstration of why HTTP needs transport encryption.

The response begins with a status line. Code 200 means success; code 404 means the path did not exist. Response headers include Server, Content-Type, and Content-Length. A Set-Cookie header shows the server issuing state to the client.

Now return to the packet list and apply `http.response.code >= 400`. If the lab captured a request to a missing path, the error response appears. Expand `http.response.code.desc` to see the reason phrase. Compare the frame number of the error with the request that caused it using `http.request_in`.

From TShark, extract the same fields:

```bash
tshark -n -r lab-http.pcapng -Y "http" \
  -T fields -E header=y -E separator=, \
  -e frame.number -e http.request.method -e http.request.uri \
  -e http.response.code -e http.response_in
```

The table should show one row for the request and one for the response, with a frame reference linking them.

## HTTP/2 and Non-Standard Ports

Wireshark decodes HTTP/2 differently from HTTP/1.1. HTTP/2 is binary and multiplexes many logical streams over one TCP connection, so the familiar request line is replaced by header blocks. The dissector exposes fields such as `http2.headers.method` and `http2.headers.path`. Follow HTTP/2 Stream is available in newer versions. If a lab uses a browser against a modern local server, expect HTTP/2 or clear-text h2c rather than plain text.

Applications often run HTTP on non-standard ports. In a lab, a service on port 8080 or 8000 will appear as TCP Data until you use Decode As. The same applies to a reverse proxy listening on an unusual port. Always check the top-level protocol line before filtering on `http`.

Chunked transfer encoding splits a body into pieces with length prefixes. Wireshark reassembles them, so the decoded body looks continuous. A discrepancy between Content-Length and observed bytes may indicate a streaming response or a malformed message.

## Common Mistakes

Filtering on `tcp.port == 80` when you want decoded HTTP is a common mistake. The filter selects packets on that port whether or not they carry HTTP. Use `http` for decoded messages.

Assuming every response has a body is another. Redirections and error responses may have very short bodies. Check `http.content_length`.

Treating a captured cookie as a harmless string is a mistake in a security lab. It is a credential. Use dummy accounts and delete captures after the exercise.

Finally, forgetting that compression hides readable content leads to confusion. A gzip-encoded response appears as binary in the byte view even though Wireshark may decode some encodings. Inspect Content-Encoding in the headers.

## Further Practice

Use the prepared capture `lab-http.pcapng` for these exercises.

1. List all request URIs with `tshark -n -r lab-http.pcapng -Y "http.request" -T fields -e http.request.uri`. Identify which requests fetched the same resource more than once.
2. Count responses by status code using a Python counter over `http.response.code`. Compare the result with the HTTP statistics window described in [[Statistics-Wireshark]].
3. Follow one stream and identify every header that carries state, such as Cookie or Set-Cookie. Explain what an observer could do with those values if the connection were not encrypted.

Record method, URI, and status together. A URI alone does not tell you whether the operation succeeded.

## Version and Compatibility Notes

HTTP/2 fields use the `http2` prefix and differ substantially from HTTP/1.1. Confirm which version a lab server negotiated by checking the protocol column or the ALPN value in the TLS handshake before choosing filters. The examples in this note apply to HTTP/1.1.

The dissector's port list is a preference stored per profile. If a lab service runs on an unusual port, use Decode As as described in [[Protocol-Dissection]], and record the profile in your report.

Value strings such as `http.response.phrase` can be reworded between releases. The numeric `http.response.code` is more stable and is the preferred field in scripts.

## References

- [Wireshark User's Guide, HTTP Statistics and Following Protocol Streams](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark Foundation, online edition 5.1.0, Wireshark 4.x assumed. Accessed 2026-11-25.
- [Display Filter Reference, HTTP](https://www.wireshark.org/docs/dfref/h/http.html) — Wireshark Foundation, current. Accessed 2026-11-25.
- [tshark(1) manual page](https://www.wireshark.org/docs/man-pages/tshark.html) — Wireshark Foundation, current. Accessed 2026-11-25.
- [RFC 9110, HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) — IETF, 2022. Accessed 2026-11-25.
- [RFC 9112, HTTP/1.1](https://www.rfc-editor.org/rfc/rfc9112) — IETF, 2022. Accessed 2026-11-25.
- [Wireshark SampleCaptures wiki](https://gitlab.com/wireshark/wireshark/-/wikis/SampleCaptures) — Wireshark Foundation, current. Accessed 2026-11-25.
