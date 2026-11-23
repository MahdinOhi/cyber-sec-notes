---
title: Heartbleed
aliases:
  - CVE-2014-0160
  - OpenSSL heartbeat bug
tags:
  - cryptography
  - attacks
  - implementation
  - memory-disclosure
type: attack-technique
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Heartbleed

> [!info]+ Key idea
>
> Heartbleed was a memory disclosure bug in OpenSSL's implementation of the TLS heartbeat extension. A missing bounds check let an attacker send a heartbeat request claiming a large payload length while supplying only a tiny payload, causing the server to return up to 64 kilobytes of adjacent process memory. That memory could contain private keys, passwords, and session data. It was not a break of TLS or RSA.

> [!note]+ Attack class
>
> This is an implementation bug, specifically a buffer over-read, not a mathematical or protocol design weakness. The cryptography was fine; the code read past the end of a buffer and leaked whatever was next in memory.

## Definition and overview

The TLS heartbeat extension, defined in RFC 6520, lets a connected party send a short message and have it echoed back to confirm that the connection is alive. The request contains a one-byte payload type, a two-byte payload length, the payload itself, and padding. The receiver is supposed to copy exactly the declared number of payload bytes back into a response.

Heartbleed, catalogued as CVE-2014-0160, occurred because vulnerable OpenSSL versions trusted the declared length without checking it against the actual amount of data received. An attacker could declare a length of, say, 65535 bytes while sending only one byte of payload. The server's response routine would copy 65535 bytes from memory starting at the payload buffer, including 65534 bytes that did not belong to the heartbeat message. Those bytes came from nearby process memory.

Because TLS servers often keep sensitive material in the same process, a single request could return fragments of private keys, user credentials, cookies, or other connections' data. Repeated requests could walk through memory and accumulate a large amount of information.

## History

Heartbleed was discovered independently in 2014 by Neel Mehta of Google and the security company Codenomicon, which named the bug and ran a public disclosure site. It affected OpenSSL 1.0.1 through 1.0.1f and was introduced by a change in 2012 that added heartbeat support. The bug was fixed in OpenSSL 1.0.1g, released in April 2014.

The disclosure caused a major global response. A large fraction of HTTPS servers used OpenSSL, and many needed emergency patching, reissuance of certificates, and revocation of keys. Because the bug left no trace in normal logs, operators could not tell whether keys had been stolen, so the safe assumption was that every affected key was compromised.

Heartbleed became a case study in the danger of memory-unsafe languages and the importance of bounds checking, fuzzing, and code review in cryptographic libraries. It also showed the operational difficulty of responding to a bug that silently exposes private keys.

## Target and affected systems

The target is any TLS endpoint running a vulnerable OpenSSL version with heartbeat support enabled:

- HTTPS servers using OpenSSL 1.0.1 through 1.0.1f.
- Other TLS services built on the same library, including mail, VPN, and messaging servers.
- Client applications linking a vulnerable OpenSSL version, which could also be attacked by a malicious server.
- Embedded devices and appliances that bundled a vulnerable version and were rarely updated.

Systems using other TLS libraries, or OpenSSL versions without the bug, were not affected. The attack did not depend on the cipher suite, the certificate authority, or the protocol version beyond support for heartbeat.

## Conditions required for the attack

The attack needs:

- A vulnerable implementation that does not validate the heartbeat payload length against the received data.
- An established TLS connection, because heartbeat messages are exchanged within a session.
- The ability to send a crafted heartbeat request with a length larger than the actual payload.
- The goal of recovering useful data, which depends on what sensitive material happens to be in adjacent memory at that moment.

The bug is deterministic: the server reliably returns the extra bytes. What is random is which secrets happen to be in the leaked region. This is why attackers often made many requests.

## Attacker capabilities and prerequisites

The attacker needs only a normal network connection to the vulnerable service and knowledge of the heartbeat message format. No credentials, no keys, and no privileged position are required. The attack can be carried out with a small script and is easy to automate across many hosts.

The attacker does not need to break encryption. It asks the server to leak plaintext memory, which may include the very keys used to establish encryption. This is a straightforward memory disclosure, not cryptanalysis.

## Technical and mathematical foundation

There is no mathematical weakness in Heartbleed. The technical foundation is the heartbeat message structure and the memory layout of the process.

A heartbeat request has the following conceptual structure, shown with illustrative field sizes:

```text
HeartbeatMessage:
  type: 1 byte
  payload_length: 2 bytes
  payload: payload_length bytes
  padding: at least 16 bytes
```

In the vulnerable code, the server allocated a response buffer using the attacker-supplied payload_length and then copied payload_length bytes from the request payload pointer. If the actual payload was shorter, the copy read beyond the end of the received message into adjacent heap memory. The response then contained the legitimate payload followed by whatever bytes were in memory after it.

The relevant failure is a missing bounds check. In safe terms, the code should have verified that the declared length was not larger than the length of the received record before copying. It did not.

Why this is catastrophic for cryptography: TLS servers keep the private key, session ticket keys, and sometimes plaintext credentials in process memory. A heap over-read does not care about cryptographic protections. It simply returns bytes. The mathematical strength of RSA or elliptic curves is irrelevant when the key is copied out of memory in plaintext.

This is why implementation attacks occupy a separate category from mathematical attacks in this module. Related implementation issues are covered in [[Insecure-Error-Handling]] and [[Hardcoded-Cryptographic-Secrets]].

## Attack mechanism

The mechanism is to exploit the length mismatch and collect memory.

```mermaid
flowchart LR
    A["Attacker sends heartbeat with declared length 65535"] -->|"only 1 byte payload present"| S["Vulnerable server"]
    S -->|"copies 65535 bytes from buffer"| M["Payload plus adjacent memory"]
    M -->|"heartbeat response"| A
    A -->|"repeat many times"| D["Collect keys and secrets from memory"]
```

The diagram shows that the response contains far more than the request. The extra bytes are the disclosure. Because the server echoes them as if they were the payload, no special decoding is needed.

## Step-by-step conceptual demonstration

In an authorized local lab using a deliberately vulnerable test service or a simulated function:

1. Establish a TLS connection to the local test server.
2. Send a heartbeat request declaring a payload length much larger than the payload actually supplied.
3. Observe that the response contains the original payload followed by extra bytes.
4. Repeat the request several times and compare the extra bytes, noting that they vary because different memory regions are read.
5. In a simulated demonstration, place a labeled marker string in memory near the buffer and observe that the marker appears in the leaked response, proving the over-read without using real keys.
6. In a corrected implementation, the server checks the declared length against the received length and rejects or ignores the malformed request, so no extra bytes are returned.

All keys and data should be generated for the lab. The point is to demonstrate the over-read, not to collect real secrets.

## Impact

- Theft of server private keys, allowing complete impersonation and decryption of traffic.
- Theft of user credentials, session cookies, and tokens present in server memory.
- Exposure of other users' data if their connections were handled in the same process.
- Exposure of session ticket keys, which can decrypt resumed sessions.
- Large-scale incident response costs, including certificate reissuance, revocation, and password resets.

Because vulnerable servers left no distinctive log entries, the true extent of data theft in any given incident was often unknowable.

## Detection

- Scan for the vulnerable heartbeat behavior using a tool that sends a crafted heartbeat and checks whether extra data is returned, but only against systems you are authorized to test.
- Check OpenSSL versions against the affected range 1.0.1 through 1.0.1f.
- Review package inventories and software bills of materials to find bundled vulnerable libraries, especially in appliances.
- Look for unusual outbound data volumes from a server, though this is a weak signal because the bug produces no normal log entries.
- After the fact, assume compromise if the service was vulnerable and internet-reachable during the exposure window.

## Prevention

- Update OpenSSL to a fixed version, at minimum 1.0.1g or a current supported release.
- Recompile and restart affected services so the patched library is actually loaded.
- Validate all length fields against the actual received data before any memory copy.
- Prefer memory-safe languages or rigorously reviewed parsing code for security-critical protocols.
- Use fuzzing and bounds-checking sanitizers during library development.
- Maintain an accurate inventory of cryptographic libraries, including statically linked copies in embedded devices.

## Mitigation and incident response

Heartbleed response has a standard sequence:

1. Patch the library and restart services to stop further leakage.
2. Treat the server private key as compromised, generate a new key pair, and obtain a new certificate.
3. Revoke the old certificate so clients stop trusting it.
4. Invalidate session tickets and active sessions, since session keys may have leaked.
5. Force password resets or re-authentication for users whose credentials may have been in memory.
6. Review logs and other evidence for signs of exploitation, while accepting that the bug itself was not logged.
7. Search the organization for other vulnerable instances, especially appliances and internal services.

Skipping key replacement is dangerous because evidence of compromise is unavailable.

## Current relevance and practicality

Heartbleed was fixed in 2014, and current OpenSSL versions are not vulnerable. It remains relevant in two ways. First, some embedded devices and unmaintained appliances still shipped vulnerable versions for years after disclosure, and isolated instances may still exist. Second, it is a permanent case study in how a small implementation error in a cryptographic library can defeat all the mathematics around it.

The attack is not practical against a patched, current TLS stack. Its educational value is in the distinction between mathematical security and implementation security, a theme shared with [[Lucky-Thirteen]] and the other implementation attacks in this module.

## Related attacks

- [[Lucky-Thirteen]] is another implementation-level TLS flaw, a timing side channel rather than a memory bug.
- [[Bleichenbacher-Attack]] and [[ROBOT-Attack]] leak information through behavior rather than memory.
- [[Insecure-Key-Storage]] and [[Hardcoded-Cryptographic-Secrets]] are other ways private keys escape.
- [[Side-Channel-Attacks]] is the broader category of non-mathematical information leakage.

## References

- Codenomicon. "The Heartbleed Bug." 2014. https://heartbleed.com/. Accessed 2026-11-24.
- NIST. "CVE-2014-0160 Detail." National Vulnerability Database, 2014. https://nvd.nist.gov/vuln/detail/CVE-2014-0160. Accessed 2026-11-24.
- Seggelmann, R., Tuexen, M. and Williams, M. "RFC 6520: Transport Layer Security (TLS) and Datagram Transport Layer Security (DTLS) Heartbeat Extension." IETF, 2012. https://www.rfc-editor.org/rfc/rfc6520. Accessed 2026-11-24.
- OpenSSL Project. "OpenSSL Security Advisory, 7 April 2014." 2014. https://www.openssl.org/news/secadv/20140407.txt. Accessed 2026-11-24.
- Durumeric, Z. et al. "The Matter of Heartbleed." ACM Internet Measurement Conference, 2014. https://doi.org/10.1145/2663716.2663755. Accessed 2026-11-24.
