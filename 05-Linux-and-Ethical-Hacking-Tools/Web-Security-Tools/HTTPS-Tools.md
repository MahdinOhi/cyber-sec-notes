---
title: HTTPS Tools and TLS in Web Testing
aliases:
  - HTTPS Tools
  - TLS for Web Testers
tags:
  - web-security
  - https
  - tls
  - tools
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# HTTPS Tools and TLS in Web Testing

> [!info]+ Key idea
>
> HTTPS is HTTP carried inside a TLS connection, which adds encryption, server identity checks, and integrity protection. An intercepting proxy must break and rebuild that connection to show the messages, so installing its certificate authority is a required lab skill.

> [!note]+ Assumed environment
>
> Commands and interface names assume Burp Suite 2025.x on Kali Linux 2025.x or Ubuntu 24.04, with a local intentionally vulnerable application on an isolated host only network. Check your own version because menu names and edition features can change between releases.

## What HTTPS adds to HTTP

Plain HTTP sends readable bytes across the network. Anyone on the path can read them and change them. HTTPS wraps those bytes in Transport Layer Security, usually shortened to TLS. TLS is a cryptographic protocol that provides three things. Confidentiality means a passive observer cannot read the content. Integrity means an active attacker cannot alter the content without detection. Authentication means the client can verify that it is talking to the intended server, because the server presents a digital certificate.

The public key cryptography background belongs in `04-Cryptography/` and the transport theory belongs in `01-Networking-Fundamentals/`. This note explains only what a web tester must understand to configure tools correctly. The application level vulnerabilities live in `07-Web-Security/ (see 07-Web-Security/README.md)`.

> [!note]+ TLS and SSL
>
> People still say SSL for historical reasons, but SSL versions 2 and 3 are obsolete and insecure. Modern systems use TLS 1.2 or TLS 1.3. If a tool option mentions SSL, read it as a legacy name unless the documentation says otherwise.

## How a TLS connection is established

When a browser connects to an HTTPS address, a TCP connection opens first. Then a TLS handshake runs before any HTTP bytes are sent. The client sends a Client Hello containing the TLS versions and cipher suites it supports. The server replies with a Server Hello, its certificate, and the parameters it chose. The client validates the certificate against its trust store. The two sides then agree on symmetric keys, and only then does the first HTTP request travel inside the encrypted tunnel.

A simplified view of the handshake is shown below.

```mermaid
flowchart TD
    A["Browser opens a TCP connection"] --> B["Client Hello lists supported versions"]
    B --> C["Server Hello chooses parameters"]
    C --> D["Server sends its certificate chain"]
    D --> E["Client validates the certificate"]
    E --> F["Both sides derive session keys"]
    F --> G["HTTP request travels inside TLS"]
    G --> H["HTTP response returns inside TLS"]
```

The certificate validation step is the one that matters most for proxy configuration. A browser accepts a certificate only if it chains to a certificate authority that the browser trusts and if the name matches the host. When Burp intercepts, it cannot present the real server certificate because it does not have the server's private key. Instead it generates a fresh certificate for each host, signed by its own locally generated CA. Unless the browser trusts that CA, the handshake fails and a warning appears.

## Why an intercepting proxy breaks HTTPS

A proxy is a man in the middle by design, but a controlled and authorised one. The client connects to the proxy, and the proxy connects to the real server. For plain HTTP, this is invisible because there is no encryption. For HTTPS, the proxy must terminate the client side TLS connection and start a separate TLS connection to the server. This means there are actually two TLS sessions, not one.

PortSwigger documents that Burp generates its own CA certificate the first time it launches and stores that certificate locally. The private key is kept in a user specific location on your computer. Burp then signs a host specific certificate for every site you visit. Installing Burp's CA certificate as a trusted root in your browser makes those generated certificates acceptable, so pages load without warnings and the proxy can display the HTTP messages inside the tunnel.

> [!warning]+ Trust has a real cost
>
> Installing any CA certificate means that whoever holds its private key can impersonate any HTTPS site to that browser. PortSwigger warns about this explicitly. Install it only in a browser used for lab work, keep it separate from your personal browser profile, and remove it when the course or engagement ends. Never install a proxy CA into a browser that handles real banking or personal accounts.

## Installing the intercepting CA certificate

The exact steps depend on the browser. The following workflow assumes Burp Suite Community Edition or Professional on a Linux lab machine, with a local application using HTTPS.

1. Start Burp Suite and confirm that the Proxy listener is active, usually on 127.0.0.1 port 8080.
2. Open Burp's browser from the Proxy Intercept tab. This browser is already configured to work with Burp and needs less manual setup.
3. With an external browser instead, visit the in browser interface at `http://burpsuite` or `http://127.0.0.1:8080` while the proxy is active.
4. Download the CA certificate from that page. Save it with a clear name such as `burp-lab-ca.crt` in a dedicated lab folder.
5. In Firefox, open Settings, go to Privacy and Security, choose View Certificates, open the Authorities tab, and import the file. Trust it for websites.
6. In Chrome on Linux, open Settings, go to Privacy and Security, then Security, then Manage certificates, and import the certificate into the Authorities store. Chrome on Linux uses the system trust store in many distributions, so the operating system certificate tool may be needed.
7. Restart the browser so the new trust setting takes effect.
8. Visit any HTTPS page in the lab and check that no security warning appears. In Burp's Proxy HTTP history, confirm that the request is visible as a normal HTTP message.

The official PortSwigger documentation notes that these steps are only necessary when using an external browser. Burp's browser is preconfigured, which is the recommended path for a beginner. The documentation also warns that if you install a trusted root certificate, an attacker with the private key could intercept your TLS connections even when the proxy is not running, so a unique certificate is generated per installation.

> [!tip]+ Verify rather than assume
>
> A green padlock is not proof that the certificate is installed correctly for your proxy site. Open the certificate details in the browser and check that the issuer is Burp's local CA. Then check Burp's HTTP history for the same request. Both must agree.

## Certificate related tools on the command line

OpenSSL is installed on Kali Linux and most distribution repositories. It is useful for inspecting certificates without a browser.

```bash
# Show the subject, issuer, validity dates and names of a lab server certificate
openssl s_client -connect 127.0.0.1:8443 -servername lab.local </dev/null 2>/dev/null | openssl x509 -noout -subject -issuer -dates -ext subjectAltName

# Display a downloaded CA certificate in readable form
openssl x509 -in burp-lab-ca.crt -noout -text

# Compute a fingerprint to compare two copies of a certificate
openssl x509 -in burp-lab-ca.crt -noout -fingerprint -sha256
```

The `s_client` command opens a TLS connection and prints the handshake details. `-connect` takes the host and port. `-servername` sets the name used for virtual hosting and name validation. The `x509` command reads a certificate file; `-noout` suppresses the encoded copy, `-subject` and `-issuer` print the names, `-dates` prints validity, and `-ext subjectAltName` prints the hostname list. The `-fingerprint` option produces a short hash used to confirm that two files are identical.

> [!warning]+ Expected output varies
>
> The exact subject and issuer strings depend on the lab server and on the Burp installation. Do not copy values from a textbook into a report. Record the values you actually observe and label any teaching example as illustrative.

Another useful command is curl with explicit certificate options.

```bash
# Use a specific CA file for one request only
curl --cacert burp-lab-ca.crt https://lab.local:8443/

# Show the TLS details of a request
curl -v https://lab.local:8443/
```

The `--cacert` flag tells curl to trust that single file for the request. This is safer than modifying the system wide trust store. The `-v` flag prints the certificate verification result and the negotiated TLS version.

## Edition specific capabilities

The proxy and its certificate handling are available in Burp Suite Community Edition. PortSwigger's official comparison lists HTTP and HTTPS proxying with history, the essential manual tools, and the demo Intruder in Community. Automated vulnerability scanning, Burp Collaborator, full Intruder, saved project files, the global search function, and the automatic content discovery features are Professional capabilities. Certificate installation itself is not edition dependent, so the steps above work in both.

The "Explain selected text" feature in the message editor is marked Pro only in the official documentation. Do not rely on it when writing instructions for a Community user. Likewise, generating a scanner report is a Pro workflow and is documented as such in the getting started guide.

## Security analysis

From a defensive viewpoint, TLS protects data in transit but says nothing about the application behind it. An application can be fully HTTPS and still contain SQL injection, broken access control, or cross site scripting. Testers sometimes waste time looking for TLS weaknesses when the real issue is in a parameter. Concentrate on the application unless the scope explicitly includes transport configuration.

Common TLS configuration problems in a lab include expired certificates, hostnames missing from the subject alternative name list, weak protocol versions, and mixed content where an HTTPS page loads scripts over plain HTTP. Browsers report these, and Burp's Proxy history shows mixed content requests as separate entries. Detection is straightforward with a browser and with `openssl s_client`. Mitigation means using current TLS versions, valid certificates that cover the hostname, and consistent HTTPS across every resource.

The proxy itself introduces a risk that must be managed. Its CA private key is stored on the tester's machine. If that machine is compromised, an attacker could issue certificates trusted by the lab browser. Keep the lab browser profile isolated, restrict local access, and delete the CA from the trust store after the exercise.

## Advanced considerations

Certificate pinning is a defence in which an application refuses a certificate that does not match a hardcoded expectation. Mobile applications frequently use it. When pinning is active, installing the Burp CA is not enough and the request fails inside the application despite a trusted CA. The official Burp documentation has a dedicated mobile testing section for this situation. In a beginner lab, pick applications that do not pin certificates.

HTTP Strict Transport Security, usually shortened to HSTS, tells a browser to use HTTPS only for a host for a period of time. It does not prevent a proxy with a trusted CA from reading traffic, because the proxy presents a valid certificate chain from the browser's point of view. It does prevent downgrade attempts that rely on plain HTTP.

TLS 1.3 reduces the number of round trips in the handshake and encrypts more of the handshake itself. This changes what a packet capture reveals, but it does not change what a proxy can see after termination. When debugging with Wireshark, remember that the proxy to server leg and the browser to proxy leg are separate sessions and need separate decryption keys.

## Common HTTPS lab failures and fixes

Several failures appear repeatedly in beginner labs. recognising the pattern saves a great deal of time.

The first pattern is a certificate warning in the browser. This almost always means the Burp CA is not trusted by that browser profile, or that the browser was not restarted after import. Check the issuer shown in the warning. If it names Burp, the problem is local trust. If it names the application, the lab server may be using a self signed certificate that you also need to trust, or the hostname may not match the certificate.

The second pattern is that HTTP requests appear in Burp but HTTPS requests do not. This means the browser is not sending HTTPS traffic through the listener. Confirm the proxy settings in the external browser, including both HTTP and HTTPS proxy fields. Many browsers have separate settings, and filling in only one leaves secure traffic going direct. Burp's own browser avoids this problem entirely.

The third pattern is that the browser loads the page but Burp shows an error in the Dashboard or the alert box. Read the error text before changing settings. Common causes include a listener bound to the wrong interface, another service already using port 8080, and a proxy rule that rewrites the Host header incorrectly.

The fourth pattern appears after importing the CA into the operating system but not into Firefox. Firefox maintains its own certificate store on many distributions and does not always use the system store. Import the certificate inside Firefox itself.

A table of symptoms and likely causes follows.

| Symptom | Likely cause | First check |
|---|---|---|
| Certificate warning names Burp | CA not trusted in this browser | Certificate authorities list |
| No HTTPS entries in history | HTTPS proxy setting missing | Browser proxy configuration |
| Connection refused in browser | Listener not running or wrong port | Burp Proxy settings |
| Page loads but requests are missing | Traffic bypassing the proxy | Loopback and proxy exceptions |
| Certificate name mismatch | Wrong hostname or missing alternative name | Certificate subject alternative name |

## Comparing tools for TLS work

Different questions call for different tools. A browser answers whether a certificate is accepted. OpenSSL answers what the certificate contains. Curl answers whether a specific trust configuration works for one request. Wireshark answers what happened on the wire. Burp answers what the HTTP message says after decryption.

When a TLS problem appears, start at the layer closest to the symptom. If the browser shows a warning, inspect the certificate in the browser. If the browser accepts but the application rejects, use curl with an explicit CA file to isolate the trust store. If curl also fails, inspect the certificate fields with OpenSSL. If everything succeeds at the message layer but the application still behaves strangely, capture packets and compare the two TLS sessions created by the proxy.

This layered method prevents the most common mistake in TLS debugging, which is changing several settings at once and never knowing which one helped.

## Cleanup

After the exercise, remove Burp's CA certificate from the browser trust store, close the lab browser profile, and stop the proxy listener. On a shared machine, delete the downloaded certificate file. Leave the virtual machine in its snapshot state so the trust change does not leak into other work.

## Where to go next

Continue with [[Certificate-Installation]] for a step by step lab workflow, [[TLS-Certificates-Web]] for the certificate fields in detail, and [[Proxy-Burp]] for how the listener fits into Burp.

## References

- [Installing Burp's CA certificate](https://portswigger.net/burp/documentation/desktop/external-browser-config/certificate) — PortSwigger, updated 2026-11-23. Accessed 2026-11-25.
- [Burp Suite Community Edition vs Professional](https://portswigger.net/burp/communitydownload) — PortSwigger, current. Accessed 2026-11-25.
- [Burp Proxy documentation](https://portswigger.net/burp/documentation/desktop/tools/proxy) — PortSwigger, current. Accessed 2026-11-25.
- [TLS 1.3, RFC 8446](https://www.rfc-editor.org/rfc/rfc8446) — IETF, 2018. Accessed 2026-11-25.
- [OWASP Transport Layer Protection Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Transport_Layer_Protection_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP, current. Accessed 2026-11-25.
