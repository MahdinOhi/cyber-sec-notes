---
title: TLS Analysis in Wireshark
aliases:
  - Wireshark TLS Analysis
  - Analysing TLS Traffic with Wireshark
tags:
  - wireshark
  - tools
  - tls
  - cryptography
type: tool
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# TLS Analysis in Wireshark

> [!info]+ Key idea
>
> Wireshark decodes TLS records, handshakes, cipher suites, extensions, certificates, and alerts into filterable fields. It cannot read encrypted application data unless you supply session secrets through a key log file, so most useful TLS analysis in a lab is about inspecting the handshake and configuring decryption correctly.

## Introduction

Transport Layer Security provides encryption, authentication, and integrity for network connections. For the protocol theory, see `01-Networking-Fundamentals/Protocols/TLS.md` in the networking fundamentals domain. This note explains what Wireshark can show you and how to work with it, assuming Wireshark 4.x.

TLS runs over TCP, commonly on port 443 for HTTPS. Wireshark recognises TLS on that port and on a configurable list of other ports. A connection begins with a handshake in which the client and server agree on a version and cipher suite, the server presents a certificate, and both sides derive session keys. Application data is then encrypted.

> [!warning]+ Authorized use only
>
> Generate TLS traffic only against services you control in the lab, using self-signed certificates or a local test certificate authority. Never attempt to decrypt traffic from third parties, and never use real private keys or production secrets in exercises.

## TLS Fields Worth Knowing

The record layer is the outer framing. Handshake messages and alerts travel inside records.

| Field | Meaning |
|---|---|
| `tls.record.content_type` | Record type: 20 change cipher spec, 21 alert, 22 handshake, 23 application data |
| `tls.record.version` | Version advertised in the record header |
| `tls.record.length` | Length of the encrypted or plaintext fragment |
| `tls.handshake.type` | Handshake message type, for example 1 Client Hello or 2 Server Hello |
| `tls.handshake.version` | Version negotiated in the handshake |
| `tls.handshake.ciphersuite` | Cipher suite selected by the server |
| `tls.handshake.extensions_server_name` | Server Name Indication, the requested host name |
| `tls.handshake.extensions_supported_group` | Key exchange groups offered by the client |
| `tls.handshake.session_id` | Session identifier for resumption |
| `tls.handshake.certificate` | Certificate data when decoded |
| `tls.alert_message.level` | Alert severity, warning or fatal |
| `tls.alert_message.desc` | Alert description such as bad certificate or handshake failure |

Application data on the wire appears as `tls.app_data`, which is ciphertext. It becomes readable only after decryption is configured.

```mermaid
flowchart TD
    A["TCP stream on port 443"] --> B["TLS record layer"]
    B --> C["Handshake records with Client Hello and Server Hello"]
    B --> D["Alert records"]
    B --> E["Application data records"]
    C --> F["Decoded cipher suite version and SNI"]
    E --> G["Ciphertext until session secrets are supplied"]
```

## Filters That Answer Real Questions

`tls` selects every packet Wireshark decoded as TLS.

`tls.handshake.type == 1` selects Client Hello messages. This is where you read the client's offered versions, cipher suites, and extensions.

`tls.handshake.type == 2` selects Server Hello messages. This reveals the selected cipher suite and version.

`tls.handshake.extensions_server_name contains "lab"` selects Client Hellos requesting a name that includes the text. Server Name Indication is sent in clear text even when encryption is active, which is a useful fact for both analysis and privacy discussions.

`tls.alert_message.desc == "handshake_failure"` selects a specific alert. Other useful descriptions include `bad_certificate`, `certificate_expired`, and `unsupported_protocol`. Alert descriptions are value strings, so quotes are appropriate.

`tls.record.content_type == 23` selects application data records. Without decryption these show ciphertext only.

`tls.handshake.ciphersuite == 0x1301` selects a particular cipher suite by its numeric code. Use the Display Filter Reference or the packet details to find the value for the suite you are studying.

`tls.handshake.version >= 0x0304` selects handshakes using TLS 1.3 or newer, since version 0x0304 represents TLS 1.3. TLS 1.2 is 0x0303.

```bash
# All TLS traffic in a prepared capture
tshark -r lab-tls.pcapng -Y "tls"

# Client Hello details
tshark -r lab-tls.pcapng -Y "tls.handshake.type == 1" \
  -T fields -E header=y -E separator=, \
  -e frame.number -e tls.handshake.extensions_server_name \
  -e tls.handshake.version -e tls.handshake.ciphersuite

# Alerts only
tshark -r lab-tls.pcapng -Y "tls.alert_message" \
  -T fields -e frame.number -e tls.alert_message.level -e tls.alert_message.desc
```

## Decrypting TLS Traffic

Wireshark cannot derive session keys from the traffic alone when modern key exchange is used. You must supply secrets recorded by the client or server. The supported mechanism in Wireshark 4.x is a key log file produced by applications that support `SSLKEYLOGFILE`.

The key log file contains lines with labels such as `CLIENT_RANDOM` for TLS 1.2 and `CLIENT_HANDSHAKE_TRAFFIC_SECRET`, `SERVER_HANDSHAKE_TRAFFIC_SECRET`, and `CLIENT_TRAFFIC_SECRET_0` for TLS 1.3. Wireshark reads this file and decrypts records whose secrets it recognises.

In the graphical application, open Edit, then Preferences, then Protocols, then TLS, and set the key log file path in the appropriate field. In TShark, set the same preference for one run:

```bash
# Decrypt a lab capture using a key log recorded during the session
tshark -r lab-tls.pcapng \
  -o tls.keylog_file:/home/lab/sslkeys.log \
  -Y "http" -T fields -e http.request.method -e http.request.uri
```

The `-o` option overrides a preference temporarily; TShark does not save the change. Once the secrets are supplied, decrypted HTTP appears as normal and the HTTP filters from [[HTTP-Analysis-Wireshark]] work on the inner traffic.

Older guidance suggests decrypting with an RSA private key. That works only for cipher suites using static RSA key exchange, which is absent from TLS 1.3 and uncommon in modern TLS 1.2 configurations. Do not assume it will work; prefer the key log method for lab traffic you generate yourself.

> [!note]+ What decryption does not do
>
> Decryption requires the exact secrets for that session. A key log from a different connection will not help. Also, being able to decrypt your own lab traffic demonstrates why key material must be protected in real systems.

## Prepared PCAP Exercise

This exercise generates its own TLS traffic with a self-signed certificate and a key log, so no third-party traffic is involved.

1. Generate a self-signed certificate for a lab name such as `lab.local` using OpenSSL in a lab directory.
2. Start a local TLS server that supports a key log, or use a lab client such as `curl` with `SSLKEYLOGFILE` set to a file you control.
3. Start a capture with `tshark -i lo -f "tcp port 8443" -a duration:20 -w lab-tls.pcapng`.
4. Make one request to the local server, accepting the self-signed certificate only because this is your lab.
5. Confirm that the key log file contains entries.
6. Open the capture without decryption and apply `tls.handshake.type == 1`. Read the Server Name Indication and offered cipher suites.
7. Decrypt with `-o tls.keylog_file:...` and confirm that HTTP fields appear.
8. Compare the number of packets before and after decryption; decryption changes interpretation, not the packet count.

```bash
# Generate a self-signed lab certificate and key
openssl req -x509 -newkey rsa:2048 -nodes -days 1 \
  -keyout lab.key -out lab.crt -subj "/CN=lab.local"

# Capture TLS traffic on a local test port
tshark -i lo -f "tcp port 8443" -a duration:20 -w lab-tls.pcapng

# Inspect the Client Hello without any secrets
tshark -r lab-tls.pcapng -Y "tls.handshake.type == 1"
```

The OpenSSL command creates a one-day certificate for a lab-only name. It must never be used outside the isolated environment. The capture filter limits recording to the chosen lab port.

## Automation with Python

A Python script can summarise the handshake from TShark's JSON output, which is useful for comparing client configurations.

```python
"""Summarise TLS Client Hello fields from a prepared capture."""
import json
import subprocess

command = [
    "tshark", "-r", "lab-tls.pcapng",
    "-Y", "tls.handshake.type == 1", "-T", "json",
]
result = subprocess.run(command, capture_output=True, text=True, check=True)
packets = json.loads(result.stdout)

for packet in packets:
    layers = packet["_source"]["layers"]
    tls = layers.get("tls", {})
    frame = layers.get("frame", {})
    print(
        f"frame {frame.get('frame.number')}: "
        f"SNI {tls.get('tls.handshake.extensions_server_name', '-')}, "
        f"version {tls.get('tls.handshake.version', '-')}, "
        f"cipher {tls.get('tls.handshake.ciphersuite', '-')}"
    )
```

The field names are those used by the display filter reference, so the same script works across Wireshark versions that keep those names.

A second script applies a key log and checks whether decryption succeeded by looking for HTTP fields.

```python
"""Verify that a key log enabled TLS decryption in a lab capture."""
import subprocess

command = [
    "tshark", "-r", "lab-tls.pcapng",
    "-o", "tls.keylog_file:/home/lab/sslkeys.log",
    "-Y", "http", "-T", "fields", "-e", "http.request.method",
]
result = subprocess.run(command, capture_output=True, text=True, check=True)
methods = [line.strip() for line in result.stdout.splitlines() if line.strip()]

if methods:
    print(f"decryption worked, found {len(methods)} HTTP methods")
else:
    print("no HTTP fields found, check the key log path and session")
```

This check is deliberately simple: if HTTP fields appear after decryption, the secrets matched the captured session. If not, the path may be wrong, the file may be empty, or the session used different secrets.

## Security Analysis

TLS analysis in a lab supports several learning goals.

Weak versions are visible in `tls.handshake.version`. A connection negotiating TLS 1.0 or 1.1 should be flagged for remediation, because those versions are deprecated. The displayed value uses the hexadecimal form, so 0x0301 means TLS 1.0 and 0x0303 means TLS 1.2.

Weak cipher suites can be identified by comparing the selected suite with a current policy. Cipher suite codes are registered values, so look them up rather than guessing.

Certificate problems appear through alerts or decoded certificate fields. A self-signed certificate in a lab is expected; in production it would be a trust failure. Expired certificates produce an alert description that can be filtered.

Server Name Indication leaks the requested host name to an observer even when the rest of the handshake is protected. This is a real privacy consideration and motivates techniques such as encrypted client hello, which are beyond this note.

Downgrade attempts may show a Client Hello offering only old versions or a mismatch between offered and selected versions. Detect this in a prepared lab capture by comparing `tls.handshake.version` across the two hello messages.

> [!note]+ Detection and remediation
>
> Detection of weak TLS is a matter of inspecting handshake fields at scale, often with a script like the one above. Remediation is server configuration: disable old versions, prefer modern cipher suites, install valid certificates, and monitor alerts. Apply these ideas only to systems you own.

## Common Errors

If TLS packets decode as TCP data, the port may be non-standard. Use Decode As on the TCP port.

If decryption fails, check the key log path, confirm the file has entries, and verify that the capture contains the handshake for that session. A key log recorded after the connection will not contain the needed secrets.

If RSA key decryption does not work, the session almost certainly used an ephemeral key exchange. This is expected with TLS 1.3 and most modern TLS 1.2 configurations.

If alerts appear as opaque numbers, enable the appropriate value strings or read the description field from the tree. Different Wireshark versions label alerts slightly differently.

## Performance Notes

TLS dissection is moderately expensive because certificates and extensions are parsed. Filter to handshake messages when you only need version and cipher information. Decryption adds work, so apply a display filter for the inner protocol rather than decrypting and printing everything.

## Summary

Wireshark exposes TLS record types, handshake messages, cipher suites, extensions such as Server Name Indication, certificates, and alerts. Application data stays encrypted unless you supply a key log from your own lab session. Use display filters for handshake analysis, `-o tls.keylog_file` for decryption, and JSON output for automation.

## Worked Example: Reading a Handshake Step by Step

Open a prepared capture of a connection to your own lab TLS server. Apply `tls.handshake.type == 1` and select the Client Hello. The record layer shows content type 22, meaning handshake. Inside it, the handshake type is 1. The version field reflects the highest version the client offers. The cipher suite list is long; Wireshark shows each registered suite by name and code.

Look at the extensions. Server Name Indication contains the name the client expects, which is visible even without decryption. Supported groups list the key exchange methods. Signature algorithms list what the client will accept. These fields describe client policy and are useful when comparing two lab client configurations.

Apply `tls.handshake.type == 2` and inspect the Server Hello. It selects one cipher suite and one version from the offered set. If the selected version is older than expected, investigate the server configuration.

Apply `tls.handshake.type == 11` for the Certificate message. In the lab the certificate is self-signed with a name such as `lab.local`. Confirm that the subject matches what you generated. Never treat a self-signed certificate as valid outside the lab.

Now apply `tls.record.content_type == 23`. These are application data records, shown as ciphertext. Confirm that no amount of display filtering makes them readable; that requires the key log described earlier.

## TLS 1.3 Versus TLS 1.2 in the Tree

TLS 1.3 changed the handshake substantially. Many messages that were visible in TLS 1.2 are encrypted after the Server Hello, so the tree shows fewer named handshake messages. The version value for TLS 1.3 is 0x0304. Session tickets and key update messages may appear.

In TLS 1.2, a static RSA cipher suite allowed decryption with the server private key. That is not possible with modern ephemeral key exchange, and TLS 1.3 removed static RSA entirely. Any lab exercise that assumes RSA-key decryption must use a deliberately configured TLS 1.2 server, and even then it is better to use a key log.

Alert records contain one or two bytes describing severity and description. A fatal alert terminates the connection. Common descriptions include handshake failure, bad certificate, and certificate expired. Filtering on `tls.alert_message` is the fastest way to find why a lab client rejected a server.

## Common Mistakes

Expecting application data to be readable without secrets is the first mistake. It is not, and no display filter changes that.

Assuming the key log from one session works for another is the second. Each connection has unique secrets.

Using a public certificate authority or a real private key in a lab is a mistake. Generate a local self-signed certificate and delete it afterwards.

Finally, trusting Server Name Indication as proof of identity is a mistake. It is a client-supplied hint. The certificate and its validation are the evidence, as covered in the cryptography domain.

## Further Practice

Use the prepared capture `lab-tls.pcapng` and your own lab key log for these exercises.

1. Apply `tls.handshake.type == 1` and record the offered version and Server Name Indication. Compare with `tls.handshake.type == 2` to see what the server selected.
2. Apply `tls.alert_message` and, if any alerts are present, look up the description field. Explain which side terminated the connection.
3. Run TShark with and without `-o tls.keylog_file` and confirm that application data becomes readable only when the correct secrets are supplied.

Record the key log path and the Wireshark version in your notes. Decryption depends on both.

## Version and Compatibility Notes

TLS field names are stable in the 4.x series, but the way TLS 1.3 messages appear in the tree differs from TLS 1.2 because more of the handshake is encrypted. Do not expect the same message set for both versions.

The preference key for the key log file is `tls.keylog_file` in current builds. Check the TLS preferences page in your version if a command-line override appears not to work. Older documentation may use a different protocol prefix.

RSA private key decryption is limited to static RSA key exchange, which is not available in TLS 1.3 and uncommon in modern TLS 1.2. Prefer the key log method for traffic you generate in the lab.

## References

- [Wireshark User's Guide, TLS and Decryption](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark Foundation, online edition 5.1.0, Wireshark 4.x assumed. Accessed 2026-11-25.
- [Display Filter Reference, TLS](https://www.wireshark.org/docs/dfref/t/tls.html) — Wireshark Foundation, current. Accessed 2026-11-25.
- [tshark(1) manual page](https://www.wireshark.org/docs/man-pages/tshark.html) — Wireshark Foundation, current. Accessed 2026-11-25.
- [Wireshark TLS wiki](https://gitlab.com/wireshark/wireshark/-/wikis/SSL) — Wireshark Foundation, current. Accessed 2026-11-25.
- [RFC 8446, The Transport Layer Security Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF, 2018. Accessed 2026-11-25.
- [RFC 5280, Internet X.509 Public Key Infrastructure Certificate Profile](https://www.rfc-editor.org/rfc/rfc5280) — IETF, 2008. Accessed 2026-11-25.
