---
title: HTTP Request and Response Lab
aliases:
  - HTTP Request Response Lab
tags:
  - web-security
  - practical-lab
  - http
type: lab
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# HTTP Request and Response Lab

> [!info]+ Key idea
>
> In this lab you send raw HTTP messages to a server you start on your own machine. You read every line of a request and a response. You learn where headers, status codes, and the message body live.

## Title

HTTP Request and Response Lab. A hands-on study of the HTTP message format using `curl`, a Python listener, and loopback addresses only.

## Objective

You will observe a complete HTTP exchange with your own tools. You will build requests by hand, send them to a local server, and read the responses line by line. You will explain the role of the request line, headers, blank line, and body. You will also show that the server's view of a request can differ from what a client thinks it sent.

## Difficulty

Beginner. You need basic command-line skills and a text editor. No prior HTTP experience is required.

## Learning Outcomes

After finishing this lab, you can:

1. Describe the parts of an HTTP request: method, target, version, headers, blank line, and body.
2. Describe the parts of an HTTP response: status line, headers, blank line, and body.
3. Send a request with `curl` and read the result in verbose mode.
4. Use a raw socket to send a hand-written request and inspect what the server receives.
5. Explain why the blank line is required between headers and body.
6. Distinguish a local lab server from a public service and keep all traffic on loopback.

## Prerequisites

- A computer with Python 3.11 or newer.
- `curl` version 8 or newer.
- A terminal and a text editor.
- Basic knowledge of the client-server model.

No packages beyond the Python standard library are required.

## Required Tools

| Tool | Purpose |
|---|---|
| `curl` | Sends HTTP requests and shows raw headers in verbose mode. |
| Python 3.11+ | Runs the local echo server with the standard library. |
| `nc` or `netcat` | Sends a hand-written request over a raw TCP socket, optional. |
| Text editor | Creates the server script and a request file. |

## Software Versions

The commands below were written for Python 3.11, `curl` 8.x, and Windows PowerShell or a POSIX shell. Python 2 is not supported. `curl` 7.x also works, though some flags differ. Record your own versions before you start.

```bash
python --version
curl --version
```

These two commands print the installed versions. You need Python 3 and any recent `curl`. If `python` is not found on Windows, try `py --version`.

## Lab Architecture

The lab has two processes on one machine. The client sends a request to the loopback address. The server reads it and returns a response. No traffic leaves the host.

```mermaid
flowchart LR
  C["Client curl or socket"] --> L["Loopback 127.0.0.1 port 8090"]
  L --> S["Python echo server"]
  S --> R["Response with headers and body"]
  R --> C
```

The client can be `curl` or a raw socket. The loopback address keeps the exchange inside the machine. The echo server returns a short response that contains data from the request, so you can see both directions.

## Environment Setup

Create a working folder and save the server script.

```python
# echo_server.py - local HTTP echo server on 127.0.0.1:8090.
from http.server import BaseHTTPRequestHandler, HTTPServer

class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        body = (
            "method=GET\n"
            "path=" + self.path + "\n"
            "user_agent=" + self.headers.get("User-Agent", "none") + "\n"
        ).encode()
        self.send_response(200)
        self.send_header("Content-Type", "text/plain; charset=utf-8")
        self.send_header("X-Lab-Marker", "local-echo")
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)

    def do_POST(self):
        length = int(self.headers.get("Content-Length", 0))
        body = self.rfile.read(length)
        reply = b"received bytes=" + str(len(body)).encode() + b"\n"
        self.send_response(201)
        self.send_header("Content-Type", "text/plain; charset=utf-8")
        self.send_header("Content-Length", str(len(reply)))
        self.end_headers()
        self.wfile.write(reply)

HTTPServer(("127.0.0.1", 8090), Handler).serve_forever()
```

This script defines two handlers. `do_GET` returns the path and user agent as plain text. `do_POST` reads the number of bytes given by `Content-Length` and reports how many it received. `HTTPServer` binds to `127.0.0.1`, so remote hosts cannot connect.

```bash
python echo_server.py
```

Run the script in one terminal. It blocks while the server listens. Leave it running for the lab.

## Safety Requirements

> [!warning]+ Authorized use only
>
> Send requests only to `127.0.0.1:8090`. Do not scan, probe, or send requests to any host you do not own or have written permission to test. This lab uses dummy data only.

- Keep the server bound to `127.0.0.1`. Never change the bind address to `0.0.0.0`.
- Do not place real names, passwords, or tokens in the request body. Use dummy values such as `user=demo`.
- Stop the server when you finish. A listener left running can be confusing later.
- Do not copy any payload from a public write-up into this lab. Build your own simple requests.

## Step-by-Step Procedure

1. Start the echo server in a terminal with `python echo_server.py`.
2. In a second terminal, send a basic GET request with `curl -v http://127.0.0.1:8090/hello`.
3. Read the verbose output. Find the request line, the request headers, the status line, the response headers, and the body.
4. Add a custom header with `-H "X-Lab: dummy"` and observe that it appears in the request section of the verbose output.
5. Change the method to POST with `-X POST` and add a body with `-d "user=demo&role=student"`.
6. Watch the server terminal. It may print a warning because the handler does not log by default. That is normal.
7. Send a hand-written request through a raw socket to see exactly which bytes the server receives.
8. Compare the raw request with the `curl` request. List every difference you can find.
9. Stop the server with Ctrl+C.

## Commands and Code

```bash
curl -v http://127.0.0.1:8090/hello
```

The `-v` flag prints the conversation. Lines beginning with `>` are request bytes. Lines beginning with `<` are response bytes. Expect `GET /hello HTTP/1.1` in the request and `HTTP/1.1 200 OK` in the response.

```bash
curl -v -H "X-Lab: dummy" http://127.0.0.1:8090/headers
```

The `-H` flag adds a header. `X-Lab` is a custom name. The server does not act on it, but the verbose output proves it was sent. Headers are name-value pairs separated by a colon and a space.

```bash
curl -v -X POST -d "user=demo&role=student" http://127.0.0.1:8090/submit
```

`-X POST` selects the POST method. `-d` adds a body encoded as form data. `curl` sets `Content-Type: application/x-www-form-urlencoded` and computes `Content-Length` for you.

```powershell
# Windows PowerShell raw socket request.
$client = [System.Net.Sockets.TcpClient]::new("127.0.0.1", 8090)
$stream = $client.GetStream()
$text = "GET /raw HTTP/1.1`r`nHost: 127.0.0.1:8090`r`nConnection: close`r`n`r`n"
$bytes = [System.Text.Encoding]::ASCII.GetBytes($text)
$stream.Write($bytes, 0, $bytes.Length)
$buffer = New-Object byte[] 4096
$count = $stream.Read($buffer, 0, $buffer.Length)
[System.Text.Encoding]::ASCII.GetString($buffer, 0, $count)
$client.Close()
```

This PowerShell snippet opens a TCP connection and writes an HTTP request as text. The sequence `CRLF CRLF` after the headers marks the end of the header block. The server then reads the request. `Connection: close` tells the server to close the socket after the response. Read each line and match it to the parts explained earlier.

```python
# Optional: print the request headers the server actually sees.
# Add this line inside do_GET before send_response.
print("PATH:", self.path, "UA:", self.headers.get("User-Agent"))
```

This line prints the parsed path and user agent in the server terminal. It helps you confirm that the server's view matches what `curl` sent.

## Expected Output

The following text is illustrative. It shows the shape of the verbose output, not captured evidence from this machine.

```text
> GET /hello HTTP/1.1
> Host: 127.0.0.1:8090
> User-Agent: curl/8.x
> Accept: */*
>
< HTTP/1.1 200 OK
< Content-Type: text/plain; charset=utf-8
< X-Lab-Marker: local-echo
< Content-Length: 64
<
method=GET
path=/hello
user_agent=curl/8.x
```

The `>` lines are the request. The `<` lines are the response. A single blank line separates headers from the body. The exact `Content-Length` and user agent depend on your tools.

For the POST request, expect a status line with `201 Created` and a body such as `received bytes=22`. Count the bytes yourself to confirm.

## Technical Explanation

HTTP is a text protocol in its classic form. A request begins with a request line that has three fields: method, request target, and version. The method says what the client wants. The target names the resource. The version tells the server which rules apply.

Headers follow the request line. Each header is a name, a colon, and a value. Headers carry metadata such as the host, the client software, accepted content types, and authentication data. A blank line ends the header block. The blank line is not optional. The parser uses it to know where headers stop and the body begins.

A response has the same structure in a different order. The status line contains the version, a numeric status code, and a reason phrase. Codes in the 2xx range mean success. Codes in the 4xx range mean the client made an error. Codes in the 5xx range mean the server failed. Headers follow, then a blank line, then the body.

`curl` in verbose mode prints the bytes it sends and receives. That makes it a teaching tool, not only a request utility. A raw socket shows the same bytes without `curl` adding anything. Comparing the two teaches which parts a tool generates for you.

`Content-Length` tells the receiver how many body bytes to read. If it is wrong, the receiver may wait for more data or read part of the next message. This matters for request smuggling, which is covered in [[HTTP-Request-Smuggling-Concepts]].

### Deeper Look at Message Framing

HTTP/1.1 is line oriented. The request line and each header end with carriage return followed by line feed. A blank line then marks the boundary before the body. This simple framing rule is why a hand-written socket request works. If you omit the blank line, the server keeps waiting for headers. If you send two blank lines too early, the server treats the following text as a body. Try both mistakes in the local server and watch what happens. These experiments teach more than memorizing the format.

The `Content-Length` header gives the exact body size in bytes. The receiver reads that many bytes and then considers the message complete. If the value is too small, leftover bytes are interpreted as the start of the next message. If it is too large, the receiver waits for data that never arrives, and the connection appears to hang. This is the origin of request smuggling when two systems disagree about framing. See [[HTTP-Request-Smuggling-Concepts]] for the concept and [[HTTP-Request-Smuggling]] for the attack.

Chunked transfer encoding provides another way to frame a body without knowing its size in advance. Each chunk begins with a size line, followed by data and a terminating blank line. A zero-length chunk ends the body. Modern servers prefer `Content-Length` for simple responses, but proxies still need to understand both forms.

### Method Semantics

A method describes the intended operation. GET retrieves a representation and must not change server state. HEAD returns headers without a body. POST submits data that may change state. PUT replaces a resource at a known location. DELETE removes a resource. PATCH applies a partial change. Safe methods are GET and HEAD. Idempotent methods are GET, HEAD, PUT, and DELETE. Repeated execution of an idempotent method produces the same state as one execution.

These properties are not enforced by HTTP itself. The application must honor them. A GET that deletes a record breaks caching, prefetching, and crawler behavior, and it can be triggered by an image tag. A PUT that creates a new resource on each call is not idempotent. Check your own endpoints against these definitions during design review.

### Status Code Families

Status codes are grouped by the first digit. The 1xx family is informational. The 2xx family means the request succeeded. The 3xx family means redirection. The 4xx family means the client made an error. The 5xx family means the server failed. Learn the common codes: 200, 201, 204, 301, 302, 304, 400, 401, 403, 404, 405, 429, 500, and 503. See [[HTTP-Status-Codes]] for the full treatment.

A security reviewer reads status codes as behavior clues. A 403 on an unauthenticated request may mean authorization works. A 200 on a resource that should be hidden is a finding. A 500 with a stack trace in the body is information disclosure. Test with a local server and compare your expectations with the observed codes.

### Self-Check Questions

1. What marks the end of the header block? A blank line, which is two CRLF sequences.
2. What happens if `Content-Length` is too large? The receiver waits for missing bytes.
3. Which methods are safe? GET and HEAD.
4. What does a 3xx code tell the client? The resource is elsewhere.
5. Why must GET not change state? It can be triggered by links, images, and prefetching.

## Security Analysis

HTTP messages are the input to a server. Every header and every body byte is untrusted until the server validates it. Several security issues start with message structure:

- A header that the application trusts but that the client can set freely may change behavior. See [[HTTP-Headers]] and [[Host-Header-Injection]].
- A wrong `Content-Length` or conflicting transfer encoding can desynchronize a proxy and a server. See [[HTTP-Request-Smuggling]].
- A response header can tell the browser to enforce security rules. Missing or weak headers leave the page exposed. See [[Security-Headers-Lab]].
- Sensitive data in a URL may leak through logs and referrers. Prefer a body or a header for secrets.

The lab keeps all traffic on loopback so you can experiment safely. The same message format applies on a public network, where an observer can read every byte unless TLS is used. That is why HTTPS is the default for real sites.

## Verification

Check that you completed the lab:

1. The verbose output contains a request line with `GET`, a path, and `HTTP/1.1`.
2. The response contains `HTTP/1.1 200 OK` and the header `X-Lab-Marker: local-echo`.
3. The custom `X-Lab` header appears in the request section when you add it.
4. The POST response reports a byte count equal to the length of your body.
5. The raw socket request produces a response, proving that the blank line was correct.
6. The server process never bound to a non-loopback address.

If all six points hold, you can explain an HTTP exchange from first principles.

## Troubleshooting

| Problem | Likely cause | Fix |
|---|---|---|
| `Connection refused` | Server not running or wrong port | Start `echo_server.py` and confirm port 8090. |
| Server hangs after POST | Missing or wrong `Content-Length` | Use `-d` so `curl` sets it for you. |
| Raw socket returns nothing | Header block not ended with a blank line | Send two CRLF pairs after the last header. |
| Garbled raw response | Wrong text encoding | Use ASCII or UTF-8 bytes, not Unicode escaping. |
| Port already in use | Another process holds 8090 | Change both the server and client to another port. |

## Cleanup

1. Press Ctrl+C in the terminal running `echo_server.py`.
2. Close any socket client connections you opened.
3. Delete the dummy request file if you created one.
4. Confirm no listener remains with a command such as `netstat -ano | findstr 8090` on Windows.
5. Keep your notes about the message format. Delete no learning notes.

## Review Questions

1. What are the three fields of an HTTP request line?
2. Why is the blank line between headers and body required?
3. Which part of the response tells the client whether the request succeeded?
4. Why does `curl -v` show lines beginning with `>` and `<`?
5. What does `Content-Length` tell the receiver?
6. Why must the lab server bind to `127.0.0.1`?
7. How does a response header carry a security instruction to the browser?

## References

- [RFC 9112: HTTP/1.1](https://www.rfc-editor.org/rfc/rfc9112) — Internet Engineering Task Force. Accessed 2026-11-26.
- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) — Internet Engineering Task Force. Accessed 2026-11-26.
- [HTTP Messages](https://developer.mozilla.org/en-US/docs/Web/HTTP/Messages) — Mozilla (MDN Web Docs). Accessed 2026-11-26.
- [curl documentation](https://curl.se/docs/manpage.html) — curl project. Accessed 2026-11-26.
- [Python http.server](https://docs.python.org/3/library/http.server.html) — Python Software Foundation. Accessed 2026-11-26.
