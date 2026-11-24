---
title: TLS Certificates in Web Testing
aliases:
  - TLS-Certificates-Web
  - Web Certificates
tags:
  - web-security
  - tls
  - certificates
  - tools
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# TLS Certificates in Web Testing

> [!info]+ Key idea
>
> A TLS certificate binds a hostname to a public key and is signed by a certificate authority that the browser trusts. Understanding certificate fields and validation explains both HTTPS warnings and why an intercepting proxy must install its own CA in the lab browser.

> [!note]+ Assumed environment
>
> Commands and interface names assume Burp Suite 2025.x on Kali Linux 2025.x or Ubuntu 24.04, with a local intentionally vulnerable application on an isolated host only network. Check your own version because menu names and edition features can change between releases.

## What a certificate does

A TLS certificate is a small digitally signed document. Its job is to answer two questions for a browser: who owns this site, and what public key should I use to start an encrypted conversation. The certificate contains the subject name, the public key, a validity period, the name of the issuer, and a signature made by that issuer. The browser checks the signature against a certificate authority it trusts and checks that the name matches the host being visited.

Certificates follow the X.509 standard, which defines the fields and the signing rules. The system of certificate authorities that issues them is called the public key infrastructure. The cryptographic background belongs in `04-Cryptography/` and the transport theory in `01-Networking-Fundamentals/`. This note explains what a web tester needs to read and configure. The web vulnerabilities behind the encryption are in `07-Web-Security/ (see 07-Web-Security/README.md)`.

> [!note]+ Certificate versus key
>
> The certificate is public and is sent to every visitor. The private key is secret and stays on the server. A certificate alone cannot prove identity unless the server can also use the matching private key. An intercepting proxy generates its own key pair and certificate because it cannot obtain the real server's private key.

## The fields you will actually see

Opening a certificate in a browser or with OpenSSL reveals several fields.

The subject contains the common name, which historically held the hostname, and increasingly the organisation and country. Modern validation uses the subject alternative name extension instead of the common name, so a tester should look there for the list of covered hostnames.

The issuer names the certificate authority that signed the certificate. A chain of certificates usually exists: the leaf certificate for the site, one or more intermediate certificates, and a root certificate installed in the browser's trust store.

The validity period has a not-before and a not-after date. A certificate used outside that window triggers a warning.

The public key field describes the algorithm and key size, commonly RSA with 2048 or 3072 bits, or an elliptic curve key. The signature algorithm names the hashing and signing method used by the issuer.

Key usage and extended key usage extensions restrict what the key may do. A certificate intended for a website should have digital signature and key encipherment, and the extended key usage should include server authentication.

## Reading a certificate with OpenSSL

OpenSSL is available on Kali Linux and in most distribution repositories.

```bash
# Connect to a local lab HTTPS service and display its certificate
openssl s_client -connect 127.0.0.1:8443 -servername lab.local </dev/null 2>/dev/null | openssl x509 -noout -text

# Print only the subject, issuer and validity dates
openssl s_client -connect 127.0.0.1:8443 </dev/null 2>/dev/null | openssl x509 -noout -subject -issuer -dates

# Show the hostname list from the subject alternative name extension
openssl s_client -connect 127.0.0.1:8443 </dev/null 2>/dev/null | openssl x509 -noout -ext subjectAltName

# Inspect a saved CA certificate
openssl x509 -in burp-lab-ca.crt -noout -text
```

The `s_client` command opens a TLS connection and prints the handshake details to standard output. The `-connect` flag takes a host and port. The `-servername` flag sets the name used for virtual hosting and validation. Redirecting standard input from `/dev/null` prevents the command from waiting for interactive input. The `x509` command with `-noout` prints selected fields without the encoded certificate.

> [!warning]+ Values depend on your lab
>
> The subject, issuer, and dates shown by these commands depend entirely on the local server and on the Burp installation. Do not copy example values into a report. Record what you actually observed and label teaching examples as illustrative.

## Chain validation and why warnings happen

A browser does not trust a certificate because it looks official. It builds a chain from the leaf certificate to a root in its trust store. At each step it verifies the signature and checks that the issuing certificate is allowed to sign other certificates. It then checks that the hostname matches an entry in the subject alternative name extension and that the current time falls inside the validity period.

A warning appears when any of these checks fails. Common reasons include a self signed leaf certificate with no trusted issuer, a missing intermediate certificate, an expired certificate, a hostname mismatch, and an untrusted root. Each has a different fix. A missing intermediate is fixed on the server by sending the full chain. A hostname mismatch is fixed by reissuing the certificate with the correct name. An untrusted root is fixed by installing the CA in the client trust store, which is exactly what a tester does with Burp's CA in a lab.

The flow below shows the decision.

```mermaid
flowchart TD
    A["Browser receives the leaf certificate"] --> B["Check the validity dates"]
    B --> C["Check hostname against subject alternative name"]
    C --> D["Build a chain to a trusted root"]
    D --> E{"Every check passes"}
    E -->|yes| F["Connection proceeds"]
    E -->|no| G["Browser shows a security warning"]
```

## Installing Burp's intercepting CA

PortSwigger documents that Burp generates a CA certificate the first time it launches and stores it locally. The private key is kept in a user specific location on the tester's machine. Burp then generates a host specific certificate for each visited site and signs it with that CA. Installing the CA into the lab browser's trust store makes those generated certificates acceptable.

The workflow is as follows.

1. Start Burp and confirm that the Proxy listener is active, usually on 127.0.0.1 port 8080.
2. Open Burp's browser from the Proxy Intercept tab. This browser is already configured and is the simplest option.
3. For an external browser, visit `http://burpsuite` or `http://127.0.0.1:8080` through the proxy.
4. Download the CA certificate and save it with a clear name in a lab folder.
5. Import it into the Authorities store of the lab browser. Firefox often keeps its own store, while Chrome on Linux may use the system store depending on the distribution.
6. Restart the browser.
7. Visit a local HTTPS page and confirm no warning appears.
8. In Burp HTTP history, confirm that the request is visible as a normal HTTP message.

> [!warning]+ Trust is powerful
>
> A trusted CA can issue certificates for any hostname. PortSwigger warns that an attacker with the private key could intercept TLS connections without obvious detection. Install the CA only in an isolated lab browser profile, keep the key protected, and remove the CA after the exercise.

## Certificate problems as security findings

From a defensive viewpoint, certificate configuration is part of transport security. Common issues in a lab include expired certificates, hostnames missing from the subject alternative name list, weak signature algorithms, self signed certificates in production, and inconsistent HTTPS across resources.

Detection is straightforward with a browser and OpenSSL. A tester records the exact warning text, the certificate fields, and the affected hostname. Mitigation means using a current certificate from a trusted authority, covering every hostname, keeping the chain complete, and enforcing HTTPS across the whole application.

Certificate transparency logs are another area. Public certificates are recorded in append only logs, and missing or suspicious entries can indicate misissuance. This is an advanced topic beyond a beginner lab.

## Edition specific capabilities

Certificate generation and installation are not edition dependent. Burp Suite Community Edition includes the intercepting proxy and its CA handling. PortSwigger's official comparison lists HTTP and HTTPS proxying with history, the essential manual tools, and the demo Intruder in Community. Automated scanning, Burp Collaborator, full Intruder, saved project files, the global search function, and automatic content discovery are Professional features. Do not assume that a Community installation can scan for certificate issues automatically; inspect the headers and certificate manually.

## Advanced topics

Certificate pinning makes an application reject a certificate that does not match an expected key or certificate. It defeats a proxy even when the CA is trusted. Mobile applications use it frequently. PortSwigger's documentation has a dedicated mobile testing section for this situation. In a beginner lab, choose applications that do not pin.

HTTP Strict Transport Security tells a browser to contact a host only over HTTPS for a stated time. It defends against scheme downgrade attacks but does not stop a proxy whose CA is trusted.

TLS 1.3 encrypts more of the handshake than earlier versions, so a packet capture reveals less. A proxy still sees the HTTP messages after terminating the connection. When using Wireshark, remember that the browser to proxy and proxy to server legs are separate TLS sessions.

Wildcard certificates cover a single label level, such as `*.lab.local`, but not the apex domain or deeper subdomains. A tester checking hostname coverage should include both forms.

Certificate revocation tells a browser that a certificate should no longer be trusted. Online Certificate Status Protocol and certificate revocation lists are the traditional mechanisms, though browser support varies. An advanced tester may check revocation behaviour as part of a transport review.

## Troubleshooting checklist

When HTTPS does not appear in Burp, work through a short list. Confirm that the listener is running and that the browser proxy settings include HTTPS, not only HTTP. Confirm that the CA is in the correct trust store for that exact browser profile. Confirm that the browser was restarted after import. Confirm that the lab server is actually HTTPS and note its port. Check the alert box in Burp for handshake errors rather than guessing.

When a page loads but shows a warning, read the issuer in the warning. If it names Burp, the CA trust is missing. If it names the application, the lab server's own certificate is the issue.

## Common mistakes

A common mistake is importing the CA into the system store and then testing with a browser that keeps a separate store. Another is installing the certificate while the browser is open and not restarting. A third is assuming that a green padlock means the proxy is not involved; a trusted Burp CA produces a perfectly valid looking padlock.

## Cleanup

Remove the Burp CA from the lab browser trust store, close the browser profile, stop the listener, delete the downloaded certificate file, and restore the virtual machine snapshot. Remove the CA especially on shared machines.

## Standards and history

X.509 certificates were originally designed for directory services before becoming the basis of the web's public key infrastructure. RFC 5280 defines the modern certificate and chain validation rules. TLS 1.2 and TLS 1.3 then define how certificates are used during a handshake. A tester does not need to memorise the RFC, but knowing where the rules live prevents repeating common myths, such as the idea that a common name alone is sufficient for hostname validation.

The web public key infrastructure has also changed practice over time. Certificate authorities must follow validation requirements, certificate transparency logs record issued certificates, and browsers increasingly require short validity periods. These changes affect what a tester sees when inspecting a certificate.

## A full inspection exercise

A useful lab exercise inspects three certificates and compares them.

The first is the lab server's own certificate. Open it in the browser and with OpenSSL. Record the subject, issuer, validity dates, subject alternative names, and signature algorithm. Check that the hostname you browsed appears in the alternative name list.

The second is Burp's generated certificate for that host, seen through the proxy. It should have the same subject hostname but a different issuer, naming Burp's local CA. This difference is the visible proof that the proxy terminated TLS and created a new session.

The third is Burp's CA certificate, downloaded from the in browser interface. Its issuer and subject are usually the same because it is self signed. Its fingerprint identifies this particular Burp installation.

Comparing the three makes the whole interception model concrete. The tester can then explain why the browser trusts the proxy certificate and why removing the CA from the trust store restores the warning.

## Certificate problems in context

Not every certificate warning has the same meaning. A self signed lab certificate is expected and can be trusted manually. An expired certificate is an operational failure. A hostname mismatch may indicate a configuration error or an attempt to impersonate a site. A chain with a missing intermediate may still work in some browsers that can fetch it, which makes the problem easy to miss.

A tester should record the warning text, the observed certificate fields, and the hostname used. That is enough to describe the issue without guessing.

## Limits of certificate testing

A certificate check says nothing about the application behind the connection. An application can have a valid certificate and still contain every common web vulnerability. Certificate inspection is a transport layer activity and should not be confused with application testing.

A certificate that passes all checks may still be misissued. Certificate transparency logs help detect that, but reading them is an advanced topic. Similarly, a certificate that fails in a browser may fail because of local trust configuration rather than because the server is wrong.

## Quick reference summary

Read the subject alternative name for hostnames, the issuer for trust, the validity dates for expiry, and the signature algorithm for strength. A proxy presents its own certificate signed by its local CA. Installing that CA makes the browser accept the generated certificates. Removing it restores warnings. Certificate inspection is a transport layer activity and says nothing about application security.

## Final consolidation

The material in this note can be reduced to a small set of habits that are worth repeating. certificate inspection is most useful when it is applied deliberately to a question that has been written down in advance. A tester who knows what they are trying to learn from a request is far less likely to waste time on random variations, and far more likely to notice the one response that matters.

The first habit is to keep a baseline. Capture a clean request before changing anything and preserve it in a separate tab or file. Every later experiment should be compared with that baseline, not with the most recent result. This prevents a slow drift in which each test is compared with a previously modified message and the original question is forgotten.

The second habit is to change one variable at a time. Whether the variable is a header, a parameter, a method, or a configuration setting, a single change makes the outcome attributable. If two things change together, the result cannot be interpreted and the test must be repeated. This feels slow at first but is faster overall because it avoids repeating ambiguous experiments.

The third habit is to record the result immediately. A short line with the timestamp, the request number, the change, and the observation is enough. It takes seconds to write and saves the much longer task of reconstructing a session from memory. It also becomes the raw material for the findings section of the report.

The fourth habit is to validate anything a tool reports. An automated result, a highlighted difference, or a statistical score is a lead rather than a conclusion. Replay the exact request by hand, read the full response, and confirm that the difference is caused by the change that was made. State clearly in the report what was observed and what is only suspected.

The fifth habit is to clean up. Disable rules, restore scope, close the lab browser profile, delete captured credentials, and return the virtual machine to its snapshot. Remove the CA certificate from the browser trust store when the course ends. These steps protect the next exercise and are especially important on a shared machine.

Edition awareness is part of the same discipline. Community Edition supplies the manual toolkit, while Professional adds automation, scanning, out of band testing, project files, search, and extensions. A lab instruction that assumes a Professional feature will fail for a Community user, so state the edition explicitly whenever a workflow is described.

Finally, keep the purpose in view. The objective is understanding how an application behaves when untrusted input changes, not collecting screenshots. A note or a report is successful when a reader can explain the mechanism, reproduce the observation, and describe the fix. If an explanation cannot be given in plain language, the work is not finished yet.

## Where to go next

## Where to go next

Read [[HTTPS-Tools]], [[Certificate-Installation]], [[Proxy-Burp]], and [[Troubleshooting-Burp]]. Transport theory is in `01-Networking-Fundamentals/`.

## References

- [Installing Burp's CA certificate](https://portswigger.net/burp/documentation/desktop/external-browser-config/certificate) — PortSwigger, updated 2026-11-23. Accessed 2026-11-25.
- [Managing CA certificates in Burp](https://portswigger.net/burp/documentation/desktop/tools/proxy/manage-certificates) — PortSwigger, current. Accessed 2026-11-25.
- [Burp Suite Community Edition vs Professional](https://portswigger.net/burp/communitydownload) — PortSwigger, current. Accessed 2026-11-25.
- [Public Key Certificates, RFC 5280](https://www.rfc-editor.org/rfc/rfc5280) — IETF, 2008. Accessed 2026-11-25.
- [OWASP Transport Layer Protection Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Transport_Layer_Protection_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-25.
- [OpenSSL documentation](https://docs.openssl.org/master/) — OpenSSL project, current. Accessed 2026-11-25.
