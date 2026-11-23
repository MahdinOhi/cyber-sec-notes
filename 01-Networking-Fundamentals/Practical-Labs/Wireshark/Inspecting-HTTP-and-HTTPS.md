---
title: Inspecting HTTP and HTTPS
aliases:
  - HTTP vs HTTPS in Wireshark
  - TLS Decryption Lab
  - Observing Web Traffic
tags:
  - networking
  - wireshark
  - lab
  - http
  - https
  - tls
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Inspecting HTTP and HTTPS

> [!info]+ Key idea
>
> Plain HTTP is readable in a capture because its headers and body travel as text. HTTPS wraps HTTP inside TLS, so Wireshark shows the handshake, certificates in older TLS versions, and encrypted record lengths, but not the page content unless you supply the session keys.

## Objective

By the end of this lab you will compare an HTTP request with an HTTPS connection, explain exactly what remains visible when TLS is used, and decrypt a lab session using TLS key logging.

## Prerequisites

Read these theory notes first:

- [[HTTP]] — how requests and responses are formatted.
- [[HTTPS]] — how TLS protects HTTP.
- [[Application-Layer]] — where web protocols sit in the model.
- [[TCP]] — the reliable transport underneath both protocols.
- [[DNS]] — the lookup that usually happens before a web connection.

You should also be able to follow a TCP stream from the packet list.

## Lab Environment

Use your own machine or a personal VM. For the HTTP part, start a local server as in [[Analyzing-TCP-Three-Way-Handshake]]. For the HTTPS part, use a site you are authorized to access, or run a local HTTPS test server with a self-signed certificate.

> [!warning]+ Authorized use only
>
> Capture only on networks you own or are authorized to monitor. Web traffic often contains personal data. TLS key logging must only be done for applications you control; never attempt to capture another person's session keys or decrypt their traffic.

## Step-by-Step Procedure

### Part A: Readable HTTP

1. Start a local HTTP server with `python3 -m http.server 8000` (or `python -m http.server 8000` on Windows) in a lab folder.
2. In Wireshark, set the capture filter to `tcp port 8000` and start capturing on the loopback interface.
3. Open `http://127.0.0.1:8000/` in a browser or use `curl http://127.0.0.1:8000/`, then stop the capture.
4. Type `http` in the display filter bar and select a request frame. In the packet details pane expand "Hypertext Transfer Protocol". You should see the request line and headers as plain text.
5. Right-click the frame and choose Follow → TCP Stream. The reassembled conversation shows the client request in one colour and the server response in another.

### Part B: Encrypted HTTPS

6. Start a new capture with the filter `tcp port 443`.
7. Visit `https://example.com` or run `curl -v https://example.com`. Stop the capture.
8. Type `tls` in the display filter bar. Look for frames labelled Client Hello, Server Hello, and Application Data.
9. Expand a TLS frame. Notice that after the handshake the payload is labelled "Encrypted Application Data" and the bytes are not readable text. There is no HTTP section.
10. Compare TLS versions. In TLS 1.2 the Certificate handshake message is sent in cleartext, so Wireshark can show the server's certificate details. In TLS 1.3 the Certificate and most later handshake messages are themselves encrypted, so without keys you mainly see Client Hello, Server Hello, and encrypted records. This is an important version difference.

### Part C: TLS key logging in the lab

11. Create an empty file for the keys, for example `C:\labs\tls-keys.log` on Windows or `~/labs/tls-keys.log` on Linux.
12. Set the `SSLKEYLOGFILE` environment variable before launching the application you want to capture. On Linux or macOS use the `export` command; on Windows use PowerShell.
13. With the variable set, launch a fresh browser profile or run `curl` so the new process inherits it. Visit the HTTPS site again while capturing.
14. In Wireshark open Edit → Preferences → Protocols → TLS. In the field "(Pre)-Master-Secret log filename", browse to the key log file and click OK.
15. Wireshark rereads the file. The previously encrypted frames now decode, and a "Decrypted TLS" tab appears in the Follow TCP Stream window showing the HTTP request and response.

The overall flow is shown below.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Web server
    C->>S: TCP SYN, SYN-ACK, ACK
    C->>S: TLS Client Hello
    S->>C: TLS Server Hello, then handshake messages
    Note over C,S: In TLS 1.3 most handshake data is encrypted
    C->>S: Encrypted Application Data
    S->>C: Encrypted Application Data
    Note over C: With SSLKEYLOGFILE,<br/>Wireshark can decrypt this session
```

## Commands and Filters

Lab-only setup commands for key logging:

```bash
# Linux or macOS: set the variable, then launch the app in the same shell
export SSLKEYLOGFILE="$HOME/labs/tls-keys.log"
curl -v https://example.com

# Windows PowerShell
$env:SSLKEYLOGFILE = "C:\labs\tls-keys.log"
curl.exe -v https://example.com
```

The variable must be set before the application starts, because the TLS library reads it at startup. The file is written as the session progresses. Keep it private: it contains secrets for the captured sessions.

Capture filters in BPF syntax:

```text
tcp port 80                           # record plain HTTP traffic
tcp port 443                          # record HTTPS traffic
tcp port 80 or tcp port 443           # record both web protocols
```

Display filters in Wireshark syntax:

```text
http                                  # show decoded HTTP packets
http.request.method == "GET"          # show GET requests
http.request.method == "POST"         # show POST requests
http.response.code == 200             # show successful responses
http.host == "example.com"            # show requests for one host
tls                                   # show all TLS packets
tls.handshake.type == 1               # Client Hello
tls.handshake.type == 2               # Server Hello
tls.handshake.type == 11              # Certificate message, mainly TLS 1.2
tls.record.content_type == 23         # Application Data records
```

TLS handshake type values include 1 for Client Hello, 2 for Server Hello, 11 for Certificate, 16 for Client Key Exchange, and 20 for Finished. Content type 23 marks application data records.

## Expected Observations

For plain HTTP, a request frame shows a readable section like:

```text
GET / HTTP/1.1
Host: 127.0.0.1:8000
User-Agent: curl/8.0
Accept: */*
```

The response shows `HTTP/1.1 200 OK` followed by headers such as `Content-Type` and `Content-Length`. Because [[HTTP]] sends this as text, both the details pane and the bytes pane reveal it directly.

For HTTPS, the packet list shows a TCP handshake followed by TLS frames. The Info column includes labels such as `Client Hello (SNI=example.com)` and `Server Hello`. Server Name Indication, or SNI, is a TLS extension that reveals the requested hostname in the Client Hello even though the page content is encrypted. Later frames show only `Application Data` with a length in the Info column. Expanding the TLS record shows the version and length, but the payload bytes look random.

After key logging is configured, the same capture shows additional decoded lines and the Follow TCP Stream window includes a decrypted view with readable HTTP. This works only for sessions whose secrets were written to the key log file. It does not break TLS in general, and it will not decrypt traffic from applications that ignore the environment variable, from sites using pinned keys, or from captures taken before the keys existed.

> [!note]+ What key logging does and does not do
>
> `SSLKEYLOGFILE` is a debugging feature supported by common TLS libraries such as OpenSSL, NSS, and those used by major browsers. It records the session secrets of applications you run. It is not an attack on the remote server, and it cannot recover sessions where you did not control the client.

## Explanation of Results

Plain [[HTTP]] has no confidentiality. Every header and every byte of the body travels as cleartext, so anyone who can capture the packets can read it. That is exactly what you saw in Part A, and it is why the web moved to encryption.

[[HTTPS]] runs HTTP inside a TLS (Transport Layer Security) session. TLS first authenticates the server with a certificate and negotiates shared secret keys, then encrypts records using a symmetric cipher. Because the HTTP data is encrypted, Wireshark cannot decode it without those keys; it can only report record lengths and handshake metadata. The visible Server Name Indication is a known privacy leak of traditional TLS, which newer designs such as encrypted SNI aim to reduce.

The version difference in step 10 matters for analysis. TLS 1.2 sends the server certificate in the clear, which is why old captures reveal issuer names and validity dates without keys. TLS 1.3 encrypts almost all handshake messages after Server Hello, so an unkeyed capture is much less informative.

Key logging supplies the negotiated secrets to Wireshark so it can decrypt records offline. This is legitimate for traffic generated by your own applications in a lab, because you own both the capture and the keys. It connects directly to the cryptography concepts used by [[HTTPS]].

## Learning Outcomes

- [ ] Read a plain HTTP request and response in the details pane and TCP stream.
- [ ] Identified TLS Client Hello, Server Hello, and Application Data records.
- [ ] Explained why HTTPS content is not visible without session keys.
- [ ] Described the TLS 1.2 versus TLS 1.3 difference in certificate visibility.
- [ ] Decrypted a lab HTTPS session using `SSLKEYLOGFILE`.

## References

- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) — the current HTTP specification.
- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — current TLS, including encrypted handshake messages.
- [Wireshark Wiki: TLS](https://wiki.wireshark.org/TLS) — TLS display filters and decryption instructions.
- [Wireshark Wiki: TLS decryption and key log setup](https://wiki.wireshark.org/TLS) — how the `SSLKEYLOGFILE` secrets are used to decrypt a captured session.
- [Wireshark User Guide: TLS](https://www.wireshark.org/docs/wsug_html_chunked/) — official decryption preferences and protocol details.
