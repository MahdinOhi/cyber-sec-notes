---
title: HTTP versus HTTPS
aliases:
  - HTTP vs HTTPS
  - Hypertext Transfer Protocol Secure
tags:
  - web-security
  - web-fundamentals
  - https
  - tls
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# HTTP versus HTTPS

> [!info]+ Key idea
>
> HTTP (Hypertext Transfer Protocol) sends web data in plain text. HTTPS (HTTP Secure) wraps the same HTTP messages inside a TLS (Transport Layer Security) encrypted connection. The difference is not the messages themselves but whether a passive observer can read or change them on the wire.

## 1. Introduction and Fundamentals

The World Wide Web runs on a request and response model. A client, usually a web browser (an application that retrieves and displays web pages), sends a request to a server. The server returns a response. The rules that format this conversation are called a protocol (an agreed set of message formats and behaviors). The protocol at the heart of the web is HTTP, the Hypertext Transfer Protocol.

HTTP was designed in the early 1990s for a research environment where participants trusted each other. Its original design carries no built-in secrecy. Every byte of every request and response travels as readable text. If you run a raw HTTP conversation over a network, any device on the path can read the URLs, headers, cookies, and body. This property is called confidentiality (the guarantee that only authorized parties can read data). HTTP does not provide it.

HTTPS adds that missing property. HTTPS is not a different application protocol. It is ordinary HTTP sent through a TLS connection. TLS is a cryptographic protocol that provides three services: confidentiality (data is encrypted so outsiders cannot read it), integrity (data cannot be changed without detection), and authentication (the client can verify it is talking to the real server). The "S" in HTTPS stands for "Secure" and refers to this TLS layer underneath HTTP.

The practical importance is hard to overstate. Login forms, banking pages, shopping carts, and health records all cross the network. Without HTTPS, a person on the same coffee-shop network could capture a password. With HTTPS, that same person sees only scrambled bytes. Modern browsers mark HTTP pages as "Not secure" and many browser features, such as geolocation and service workers, require HTTPS. Search engines also favor HTTPS pages. HTTPS has moved from an optional feature to a baseline expectation.

A simple analogy helps. HTTP is like sending a postcard. The mail carrier and anyone who handles it can read the message. HTTPS is like sending the same message inside a locked safe, where only the recipient has the key. The message content is identical. The container makes the difference.

Several terms appear throughout this note and the ones that follow. A socket is an endpoint of a network conversation, identified by an IP address and a port number. A port is a numbered channel on a host; HTTP conventionally uses port 80 and HTTPS conventionally uses port 443. Encryption is the process of converting readable data into unreadable data using a mathematical algorithm and a key. A key is a secret value that controls an encryption or decryption algorithm. A certificate is a digital document that binds a cryptographic key to an identity such as a domain name.

## 2. How the Two Protocols Differ

The biggest misconception about HTTPS is that it changes how HTTP works. It does not. The HTTP method, the headers, the status codes, and the body format are the same in both cases. What changes is the transport underneath.

With plain HTTP, the browser opens a TCP (Transmission Control Protocol) connection to the server on port 80 and writes HTTP text directly onto that connection. TCP is a transport protocol that delivers data in order and retransmits lost pieces, but it offers no secrecy.

With HTTPS, the browser first opens a TCP connection to port 443. Then it performs a TLS handshake (a negotiation in which the two sides agree on encryption algorithms and prove identity). Only after the handshake succeeds does the browser write HTTP text into the encrypted TLS channel. The HTTP text is the same as before, but it is encrypted on the wire.

The following diagram shows the layering. Each layer passes data to the one below it.

```mermaid
flowchart TD
  A["Browser application"] --> B["HTTP message"]
  B --> C{"Plain HTTP or HTTPS?"}
  C -->|"Plain HTTP"| D["TCP port 80"]
  C -->|"HTTPS"| E["TLS layer"]
  E --> F["TCP port 443"]
  D --> G["Network"]
  F --> G
  G --> H["Server side reverses the layers"]
```

In the diagram, the browser creates an HTTP message. If the scheme is HTTP, the message goes straight to TCP on port 80. If the scheme is HTTPS, the message first passes through a TLS layer that encrypts it, then travels over TCP on port 443. The server performs the steps in reverse: it strips the TLS encryption, then reads the HTTP message. This symmetry is why developers say that HTTPS is "HTTP over TLS" rather than a new protocol.

The URL scheme reflects the difference. A URL beginning with `http://` tells the browser to use plain HTTP on port 80. A URL beginning with `https://` tells the browser to use HTTPS on port 443. The browser derives the scheme from the URL, so the user often decides which one is used simply by typing or clicking a link.

## 3. Security Analysis

### 3.1 Threats That HTTP Cannot Stop

When data travels in plain text, three classes of attack become practical. Understanding them explains why HTTPS exists.

Eavesdropping is the unauthorized reading of traffic. An attacker who controls a router, a wireless access point, or any device on the network path can copy the bytes. On a shared wireless network, this can be as simple as running a packet capture tool. Passwords, session cookies, and personal data are then available to the attacker.

Tampering is the modification of traffic in transit. Because plain HTTP has no integrity protection, an attacker can change a response before it reaches the browser. They could inject advertising scripts, rewrite a downloaded file, or change the recipient account number in a bank transfer form. The browser has no way to detect the change.

Impersonation is pretending to be the server. An attacker can redirect traffic to a fake server that looks like the real site. Without a way to verify identity, the browser happily sends credentials to the fake server. This is the fundamental problem that certificates solve in HTTPS.

### 3.2 What HTTPS Actually Protects

HTTPS protects data between the browser and the server. It does not make the server itself trustworthy. If a legitimate website has a bug, HTTPS still carries the harmful result of that bug to the browser. It also does not hide the destination hostname from every observer. During the TLS handshake, the server name is transmitted in a field called Server Name Indication, and the IP address is visible in the network packet. HTTPS hides the URLs, headers, and body, but not the fact that a connection happened or roughly where it went.

HTTPS also does not stop attacks that happen at the endpoints. A compromised browser extension, a keylogger on the user's machine, or a malicious server all operate outside the protected channel. Students often overestimate HTTPS; it secures the pipe, not the people at either end.

### 3.3 Downgrade Attacks

If both HTTP and HTTPS are available, an attacker may try to force the browser onto the weaker protocol. A downgrade attack is an attempt to make a secure connection fall back to an insecure one. For example, a user types `example.com`, the server redirects to `https://example.com`, and an attacker strips that redirect so the user stays on HTTP. This attack is one reason HSTS (HTTP Strict Transport Security, a header that tells browsers to use HTTPS only) exists, and it is covered in `[[HSTS]]`.

## 4. Practical Implementation

This section shows safe, local ways to observe the difference between HTTP and HTTPS. All examples target localhost or a site you control. Never point interception tooling at systems you do not own or have written permission to test.

### 4.1 Observing Plain HTTP with curl

The `curl` command transfers data using a URL. It is installed by default on most Linux and macOS systems and is available on Windows. The following command requests a page from a local test server.

```bash
curl -i http://127.0.0.1:8000/
```

Purpose: display the raw HTTP response, including headers. The `-i` flag tells curl to include the response headers in the output. The address `127.0.0.1` is the loopback address, which points to your own machine, so this command stays in a lab. Expected output is a status line such as `HTTP/1.1 200 OK`, a set of headers, and the response body, all in readable text. Because the connection is plain HTTP, a tool such as Wireshark placed on the loopback interface could read every byte. Common errors include "Connection refused" when no server is listening on port 8000. Verification: start a local server with `python3 -m http.server 8000` before running curl.

### 4.2 Observing HTTPS Certificate Details

The `openssl` tool is a command-line toolkit for cryptography. The `s_client` subcommand connects to a TLS server and reports the handshake details. This is a safe inspection command; it only reads public information.

```bash
openssl s_client -connect example.com:443 -servername example.com </dev/null 2>/dev/null | openssl x509 -noout -subject -issuer -dates
```

Purpose: connect to a TLS server and print the certificate's subject, issuer, and validity dates. The `-connect` flag gives the host and port. The `-servername` flag sets Server Name Indication so the server returns the correct certificate. The redirect `</dev/null` closes standard input immediately so the command does not wait. The pipe sends the certificate to `openssl x509`, which prints selected fields. `-noout` suppresses the raw encoded certificate. `-subject` shows who the certificate belongs to. `-issuer` shows who signed it. `-dates` shows the validity window. Expected output is three lines of text describing the certificate. This is illustrative; actual values depend on the live server and change over time. Common errors include "Connection timed out" on networks that block outbound port 443. Verification: compare the issuer against a known certificate authority. A deeper treatment is in `[[X.509-Certificates]]` and `[[Certificate-Validation]]`.

### 4.3 Redirecting HTTP to HTTPS in a Web Server

A site should accept plain HTTP only long enough to redirect to HTTPS. The following Nginx configuration does that. Nginx is a web server and reverse proxy.

```nginx
server {
    listen 80;
    server_name example.com;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name example.com;
    ssl_certificate     /etc/ssl/certs/example.com.crt;
    ssl_certificate_key /etc/ssl/private/example.com.key;
}
```

Purpose: send every HTTP request to the HTTPS version of the same URL. The first block listens on port 80 and returns a 301 (Moved Permanently) status to the HTTPS address. The variable `$host` preserves the hostname and `$request_uri` preserves the path and query. The second block listens on port 443 with `ssl` enabled and points to the certificate and private key files. Dependencies: Nginx installed and a valid certificate. Security implication: the private key file must be readable only by the server process; anyone who reads it can impersonate the site. Common error: forgetting the `ssl` parameter on port 443 causes Nginx to speak plain HTTP. Verification: run `curl -i http://127.0.0.1/` in a lab and confirm the 301 response.

### 4.4 A Vulnerable and a Secure Form Action

Developers must also avoid sending form data over HTTP. The first HTML example is vulnerable because the form submits to an `http://` address.

```html
<!-- Vulnerable: credentials cross the network in plain text -->
<form action="http://example.com/login" method="post">
  <input type="text" name="username">
  <input type="password" name="password">
  <button type="submit">Log in</button>
</form>
```

The secure alternative uses an absolute HTTPS address and relies on the server to redirect any stray HTTP requests.

```html
<!-- Secure: credentials are encrypted by TLS -->
<form action="https://example.com/login" method="post">
  <input type="text" name="username">
  <input type="password" name="password">
  <button type="submit">Log in</button>
</form>
```

The `method="post"` attribute places the values in the request body rather than the URL, which keeps them out of browser history and server logs, but it does not encrypt them. Only HTTPS provides encryption. Verification: use browser developer tools, specifically the Network tab, to confirm the request scheme is `https`.

## 5. Advanced Topics

### 5.1 HSTS and the Limits of Redirects

A server redirect protects users who type the HTTP address, but only if the attacker cannot interfere with that first request. HSTS closes this gap. With HSTS, the server sends a `Strict-Transport-Security` response header that instructs the browser to use HTTPS for that host for a specified period. On later visits, the browser upgrades the request before it leaves the machine. A preload list goes further by shipping hard-coded HTTPS-only domains inside the browser. The full mechanism is in `[[HSTS]]`.

### 5.2 Mixed Content

A page loaded over HTTPS that references a script, image, or stylesheet over HTTP contains mixed content (a mix of secure and insecure resources). Browsers block most active mixed content such as scripts because an attacker could replace the script and take over the page. Passive mixed content such as images may be upgraded or blocked depending on the browser. Mixed content is a common reason an HTTPS page still behaves insecurely. Verification: check the browser console for mixed-content warnings.

### 5.3 TLS Versions and Modern Configuration

HTTPS is only as strong as the TLS version and settings it uses. Old versions such as SSL (Secure Sockets Layer, the predecessor to TLS) 2.0, SSL 3.0, TLS 1.0, and TLS 1.1 are deprecated because they contain known weaknesses. Current guidance is to enable TLS 1.2 and TLS 1.3 only. TLS 1.3, specified by RFC 8446 and, as of July 2026, by RFC 9846 which obsoletes RFC 8446, removes several obsolete features and encrypts more of the handshake. These versions are examined in `[[TLS-1.2-Handshake]]` and `[[TLS-1.3-Handshake]]`.

## 6. Common Mistakes and Misconceptions

Assuming HTTPS means the website is safe is the most frequent mistake. HTTPS proves that you reached a server with a valid certificate for that hostname. It says nothing about whether the site is honest, well coded, or free of vulnerabilities.

Believing that HTTP is fine for internal networks is another mistake. Internal networks are not automatically trustworthy. An attacker who gains a foothold can sniff internal HTTP traffic just as easily as external traffic.

Leaving HTTP open indefinitely on a site that also serves HTTPS is risky. Every plain HTTP request is a chance for a downgrade attack. Prefer a permanent redirect plus HSTS.

Confusing TLS with SSL is common in conversation. SSL is the obsolete older protocol. TLS is its modern replacement. People still say "SSL certificate" informally, but the protocol in use today is TLS.

## 7. Summary

HTTP sends readable messages. HTTPS sends the same messages through a TLS connection that supplies confidentiality, integrity, and authentication. The two use different default ports, 80 and 443. HTTPS protects data in transit but not the endpoints, and it requires correct configuration to be effective. Redirects plus HSTS prevent downgrade to plain HTTP. Modern deployments enable only TLS 1.2 and TLS 1.3. With this foundation, the next notes examine the TLS architecture, handshakes, and certificate system in detail.

## References

- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) — IETF. 2022. Accessed 2026-11-26.
- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF. 2018. Accessed 2026-11-26.
- [RFC 9846: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc9846) — IETF. July 2026. Obsoletes RFC 8446. Accessed 2026-11-26.
- [RFC 6797: HTTP Strict Transport Security (HSTS)](https://www.rfc-editor.org/rfc/rfc6797) — IETF. 2012. Accessed 2026-11-26.
- [HTTPS](https://developer.mozilla.org/en-US/docs/Glossary/HTTPS) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [Transport Layer Security](https://developer.mozilla.org/en-US/docs/Web/Security/Transport_Layer_Security) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [curl documentation](https://curl.se/docs/manpage.html) — curl Project. Accessed 2026-11-26.
- [OpenSSL s_client documentation](https://docs.openssl.org/master/man1/openssl-s_client/) — OpenSSL Project. Accessed 2026-11-26.
