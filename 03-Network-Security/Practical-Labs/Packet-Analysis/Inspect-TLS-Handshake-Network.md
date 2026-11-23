---
title: Inspecting the TLS Handshake
aliases:
  - TLS Handshake Lab
  - TLS Analysis Lab
  - Inspecting TLS 1.3
tags:
  - network-security
  - packet-analysis
  - tls
  - wireshark
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Inspecting the TLS Handshake

> [!info]+ Key idea
>
> TLS (Transport Layer Security) negotiates encryption keys and authenticates a server before application data flows. TLS 1.3 encrypts most of the handshake after ServerHello, so a defender sees a ClientHello and ServerHello in plaintext but much less of the rest than in TLS 1.2.

## Title

Inspecting a TLS 1.3 Handshake with a Local Test Server

## Objective

You will run a TLS server on your own lab VM, connect to it with a local test certificate, and capture the handshake. You will identify the TLS record header, the ClientHello and ServerHello fields, and explain what remains visible to a defender under TLS 1.3 versus TLS 1.2.

## Difficulty

Advanced. You should understand encryption basics and have read [[TLS]] before starting.

## Learning Outcomes

- [ ] Generate a valid TLS 1.3 handshake against a local test server using a self-signed lab certificate.
- [ ] Identify the TLS record header fields and the main ClientHello and ServerHello fields.
- [ ] Explain the visible difference between TLS 1.2 and TLS 1.3 handshakes.
- [ ] Apply display filters for TLS handshake record types and versions.
- [ ] Describe what a defender can and cannot see, including the effect of encrypted SNI concepts.
- [ ] Complete verification and cleanup steps.

## Prerequisites

- [[TLS]] — the primary theory note for the handshake and record layer.
- [[TCP-Three-Way-Handshake]] — TLS runs over a TCP connection.
- [[IP]] and [[OSI-Model]] — encapsulation context.
- Basic OpenSSL command-line use.

## Required Tools

| Tool | Purpose | Assumption |
|---|---|---|
| Wireshark 4.x | Decode TLS records and handshake messages | Installed on the analysis VM |
| `tshark` | Extract TLS fields from PCAP | From the `wireshark` package |
| OpenSSL 3.x | Generate a lab certificate and run a test server/client | Ubuntu 24.04 |
| Local test server | TLS endpoint on TCP/8443 | On the lab server VM |

## Lab Environment

Three VMs on a host-only `192.168.56.0/24` network with no upstream link. The server runs `openssl s_server` with a self-signed certificate created only for this lab. The client connects with `openssl s_client` using the lab name `lab.local`. No public certificate authority, public DNS name, or external TLS service is contacted. Take snapshots and use `labuser` / `Lab-Only-Password-123`.

> [!warning]+ Authorized use only
>
> Connect only to your own lab TLS server with a self-signed lab certificate. Do not connect to or intercept public services, do not scan public IPs, do not capture third-party traffic, and do not bridge the lab to production. Never treat the lab certificate as a production credential.

## Network Topology

```mermaid
flowchart LR
    A["Analysis VM 192.168.56.10<br/>Wireshark"]
    C["Client VM 192.168.56.20<br/>openssl s_client"]
    S["Server VM 192.168.56.30<br/>openssl s_server on TCP/8443"]
    SW["Isolated host-only switch<br/>192.168.56.0/24"]
    P["Prepared PCAP<br/>tls-lab.pcapng"]
    A --- SW
    C --- SW
    S --- SW
    P -.->|"offline study"| A
```

The analysis VM sees the TCP connection and TLS records between the two lab hosts. The prepared PCAP is a saved copy of a comparable lab handshake for offline study.

## IP Addressing Plan

| Device | Role | IP address | Example MAC address | Notes |
|---|---|---|---|---|
| Lab router | Gateway (lab only) | 192.168.56.1 | 02:00:00:00:00:01 | No upstream link |
| Analysis VM | Capture and decode | 192.168.56.10 | 02:00:00:00:00:0A | Static address |
| Client VM | TLS client | 192.168.56.20 | 02:00:00:00:00:14 | Uses `-servername lab.local` |
| Server VM | TLS server | 192.168.56.30 | 02:00:00:00:00:1E | Listens on TCP/8443 |
| Test service | Local TLS endpoint | 192.168.56.30:8443 | — | Self-signed lab certificate |
| Lab network | Isolated segment | 192.168.56.0/24 | — | Host-only, never bridged |

## Safety Requirements

- Use only the isolated `192.168.56.0/24` network and prepared PCAPs.
- Snapshot all VMs before the lab; restore in cleanup.
- Use only `labuser` / `Lab-Only-Password-123` and a lab-only self-signed certificate.
- Never connect to public TLS services for this lab, never scan public IPs, never intercept third-party traffic, never bridge the lab to production.
- Delete the lab private key during cleanup so it cannot be reused accidentally.

## Initial Configuration

1. On the server VM, create a lab-only certificate and key:
   `openssl req -x509 -newkey rsa:2048 -nodes -keyout lab.key -out lab.crt -days 1 -subj "/CN=lab.local"`.
2. Start the lab TLS server: `openssl s_server -accept 8443 -cert lab.crt -key lab.key -tls1_3 -quiet` (remove `-tls1_3` if you also want to compare TLS 1.2).
3. Confirm it is listening with `sudo ss -ltnp | grep ':8443'`.
4. On the analysis VM, start Wireshark on the lab interface with capture filter `tcp port 8443`.
5. Copy `tls-lab.pcapng` into `~/lab-captures/` and verify with `capinfos tls-lab.pcapng`.

## Step-by-Step Procedure

1. From the client VM, run `openssl s_client -connect 192.168.56.30:8443 -servername lab.local -tls1_3` and press Ctrl+C after the handshake completes.
2. Stop the Wireshark capture and apply the display filter `tls`.
3. Confirm the TCP three-way handshake precedes the TLS records (see the handshake lab in this directory).
4. Click the first TLS record and expand the TLS section. Record the content type, record version, and length.
5. Expand the Handshake Protocol section of the ClientHello. Record the legacy version, client random, cipher suites count, and the Server Name Indication (SNI) extension value `lab.local`.
6. Look for the supported_versions and key_share extensions; these are what negotiate TLS 1.3.
7. Click the ServerHello and confirm it selects TLS 1.3 and a cipher suite; note that in TLS 1.3 the certificate that follows is encrypted and appears as Application Data records.
8. If you also captured a TLS 1.2 run, compare: in 1.2 the Certificate, ServerHelloDone, and ClientKeyExchange messages are visible in plaintext.
9. Open the prepared PCAP and repeat the observations offline.

## Commands

```bash
# On the server: create a lab-only self-signed certificate (valid 1 day)
openssl req -x509 -newkey rsa:2048 -nodes -keyout lab.key -out lab.crt \
  -days 1 -subj "/CN=lab.local"

# On the server: start a TLS 1.3 test listener
openssl s_server -accept 8443 -cert lab.crt -key lab.key -tls1_3 -quiet

# On the client: perform a TLS 1.3 handshake with SNI
openssl s_client -connect 192.168.56.30:8443 -servername lab.local -tls1_3

# Extract TLS handshake fields from the live capture
tshark -r ~/lab-captures/tls-live.pcap -Y tls.handshake -T fields \
  -e frame.number -e tls.record.content_type -e tls.handshake.type \
  -e tls.handshake.version -e tls.handshake.extensions_server_name
```

Purpose and syntax:

- `openssl req -x509` creates a self-signed certificate; `-newkey rsa:2048` generates a 2048-bit key, `-nodes` leaves it unencrypted for the lab, `-days 1` limits validity, and `-subj` sets the common name to the lab name.
- `openssl s_server -accept 8443` listens on TCP port 8443; `-tls1_3` restricts the version for this run.
- `openssl s_client -connect <ip>:<port> -servername lab.local -tls1_3` initiates a handshake and sends SNI; `-servername` does not need public DNS because the address is an IP on the lab network.
- `tshark -Y tls.handshake` filters handshake messages; `-T fields -e <field>` prints the selected fields.
- Field names: `tls.record.content_type` is the record content type; `tls.handshake.type` is the handshake message type (1 ClientHello, 2 ServerHello, 11 Certificate, 20 Finished in TLS 1.3 numbering); `tls.handshake.version` is the version field; `tls.handshake.extensions_server_name` is the SNI value.
- Privileges: OpenSSL commands need none; live capture needs root or `wireshark` group; reading a PCAP needs none.
- Expected errors: `openssl s_client: Can't use SSL_get_servername` is harmless with an IP target; `unable to get local issuer certificate` is expected for a self-signed lab certificate; `tshark: field "tls.handshake.extensions_server_name" isn't valid` means use a current Wireshark version.
- Verification: the Capture should show a TCP handshake, then ClientHello, ServerHello, and encrypted Application Data records for the rest of TLS 1.3.

```text
# Wireshark display filters for TLS analysis
tls                                       # all TLS records
tls.handshake.type == 1                   # ClientHello
tls.handshake.type == 2                   # ServerHello
tls.handshake.type == 11                  # Certificate (visible in TLS 1.2)
tls.handshake.type == 20                  # Finished
tls.handshake.version == 0x0304           # TLS 1.3 legacy field shows 0x0303; check supported_versions
tls.handshake.extensions_server_name      # frames carrying an SNI extension
tcp.port == 8443                          # the lab TLS service
```

Note the subtlety: in TLS 1.3 the handshake `version` field in ClientHello and ServerHello is set to the legacy value `0x0303` for compatibility; the real version is negotiated in the `supported_versions` extension. Do not conclude a connection is TLS 1.2 just because the legacy field says so. Check the extension instead.

## Scripts

This Python script reads a PCAP with Scapy and lists ClientHello SNI values and handshake type numbers. It is read-only and does not decrypt anything.

```python
#!/usr/bin/env python3
# Read-only TLS ClientHello summary from a lab capture.
from scapy.all import rdpcap, TCP, Raw

for pkt in rdpcap("tls-lab.pcapng"):
    if TCP not in pkt or Raw not in pkt:
        continue
    data = bytes(pkt[Raw].load)
    if len(data) < 5 or data[0] != 22:      # 22 = TLS handshake record
        continue
    if data[5] == 1:                        # ClientHello
        sni = b"lab.local" in data
        print(f"ClientHello from {pkt[TCP].sport}: SNI lab.local present={sni}")
```

Explanation: TLS record content type 22 marks a handshake record; byte 5 of the record is the handshake message type, where 1 is ClientHello. The script checks for the lab name in the raw bytes as a simple demonstration, not a full TLS parser. Run with `python3 tls_ch.py`. For a robust parse use Wireshark or a dedicated TLS library; the raw check can produce false positives because arbitrary bytes may match.

## Expected Output

Illustrative packet list for a TLS 1.3 handshake:

| No. | Time | Source | Destination | Protocol | Info |
|---|---|---|---|---|---|
| 1 | 0.000 | 192.168.56.20 | 192.168.56.30 | TCP | 52010 → 8443 [SYN] |
| 2 | 0.002 | 192.168.56.20 | 192.168.56.30 | TLSv1.3 | Client Hello (SNI=lab.local) |
| 3 | 0.004 | 192.168.56.30 | 192.168.56.20 | TLSv1.3 | Server Hello |
| 4 | 0.005 | 192.168.56.30 | 192.168.56.20 | TLSv1.3 | Application Data (encrypted) |
| 5 | 0.006 | 192.168.56.20 | 192.168.56.30 | TLSv1.3 | Application Data (encrypted) |

Wireshark labels record 4 as Application Data even though it contains encrypted handshake messages, because after ServerHello the TLS 1.3 handshake is encrypted. This is the key observable difference from TLS 1.2.

## Packet-Level Explanation

The TLS record layer wraps every message. RFC 8446 defines the fields below for the plaintext record header.

| Field | Size (bytes) | Meaning |
|---|---|---|
| Content Type | 1 | 20 change_cipher_spec, 21 alert, 22 handshake, 23 application_data |
| Legacy Record Version | 2 | `0x0301` to `0x0303` for compatibility; TLS 1.3 uses `0x0303` |
| Length | 2 | Length of the encrypted or plaintext fragment, maximum 2^14 bytes |
| Fragment | variable | The protected payload |

ClientHello carries, among other fields: legacy version (2 bytes), a 32-byte random, a session ID, a list of cipher suites, compression methods, and extensions. Extensions of interest include server_name (SNI), supported_versions (which carries the real TLS 1.3 value `0x0304`), and key_share (the client's ephemeral public key). ServerHello selects a version, cipher suite, and its own key share. The Certificate, CertificateVerify, and Finished messages complete authentication and key confirmation.

```mermaid
sequenceDiagram
    participant C as Client 192.168.56.20
    participant S as Server 192.168.56.30
    C->>S: TCP SYN, SYN-ACK, ACK
    C->>S: ClientHello (random, suites, SNI, key_share, supported_versions)
    S->>C: ServerHello (selected version, suite, key_share)
    Note over C,S: remaining handshake messages encrypted
    S->>C: Encrypted Extensions, Certificate, CertificateVerify, Finished
    C->>S: Certificate, CertificateVerify, Finished
    Note over C,S: Application data protected with traffic keys
```

A defender sees the TCP connection, the ClientHello, and the ServerHello in plaintext. In TLS 1.2 the server's certificate and much of the handshake are visible, which helps identify the service. In TLS 1.3 those messages are encrypted, so defenders rely more on SNI (when present and not replaced by Encrypted Client Hello), destination IP and port, certificate data obtained by active probing where authorized, and traffic characteristics such as packet sizes and timing. Abnormal signs include an unexpected SNI value, a self-signed certificate in a production context, a very unusual cipher-suite list, or TLS to an unexpected destination. Mitigation and detection are covered further in [[Network-TLS-Deployment]] and [[Secure-Web-Transport]]; none of the defensive controls are configured here because this lab is observational.

## Security Analysis

TLS protects confidentiality and integrity but leaves metadata visible. That metadata is enough for defenders to inventory encrypted services and spot anomalies, yet it is also enough for attackers to map a network without decrypting traffic. The limitation of passive TLS analysis is that it cannot see inside the encrypted handshake or application data, and encrypted SNI eliminates one of the few remaining identifiers. Treat TLS metadata as one input alongside endpoint logs and DNS data, not as complete evidence.

## Verification

1. In Wireshark, apply `tcp.port == 8443` and confirm the TCP handshake precedes the TLS records.
2. Apply `tls.handshake.type == 1` and confirm the ClientHello contains SNI `lab.local` and a supported_versions extension showing TLS 1.3.
3. Confirm the ServerHello is followed by records labelled Application Data, not plaintext Certificate messages, in the TLS 1.3 run.
4. Compare with the prepared PCAP and note any difference in visible handshake messages.

## Troubleshooting

- No TLS records appear: confirm the capture filter is `tcp port 8443` and that the client connected to the lab server address.
- Wireshark labels the traffic TLSv1.2 despite `-tls1_3`: check the supported_versions extension, since the legacy version field is `0x0303` in TLS 1.3.
- `openssl s_client` reports a self-signed certificate error: this is expected; do not disable verification on any non-lab connection.
- Server does not start: port 8443 may be in use; check with `ss -ltnp` and choose another lab port.
- `s_client` hangs: press Ctrl+C; the handshake output is still printed.

## Cleanup

1. Stop the Wireshark capture, then stop `openssl s_server` with Ctrl+C on the lab server.
2. Delete the lab private key and certificate: `rm ~/lab.key ~/lab.crt` on the server VM (they are valid for one day and lab-only).
3. Remove the temporary live capture if no longer needed: `rm ~/lab-captures/tls-live.pcap`.
4. Restore all VMs to the pre-lab snapshot.
5. Confirm no test server is running with `pgrep -a openssl`.

## Questions

1. Why do ClientHello and ServerHello set the legacy version field to `0x0303` in TLS 1.3?
2. Which extension carries the actual TLS version in TLS 1.3?
3. Why does Wireshark label post-ServerHello TLS 1.3 handshake messages as Application Data?
4. What can a defender still learn from a TLS 1.3 handshake without decrypting it?
5. What is the effect of encrypted SNI on passive TLS monitoring?

## References

- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — E. Rescorla, IETF, August 2018, Accessed 2026-11-23.
- [RFC 5246: The Transport Layer Security (TLS) Protocol Version 1.2](https://www.rfc-editor.org/rfc/rfc5246) — T. Dierks, E. Rescorla, IETF, August 2008, Accessed 2026-11-23.
- [RFC 9325: Recommendations for Secure Use of TLS and DTLS](https://www.rfc-editor.org/rfc/rfc9325) — K. Bhargavan, A. Delignat-Lavaud, C. Cremers, et al., IETF, November 2022, Accessed 2026-11-23.
- [Wireshark Display Filter Reference: TLS](https://www.wireshark.org/docs/dfref/t/tls.html) — Wireshark Team, current, Accessed 2026-11-23.
- [OpenSSL s_client documentation](https://docs.openssl.org/master/man1/openssl-s_client/) — OpenSSL project, current, Accessed 2026-11-23.
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark Team, current 4.x, Accessed 2026-11-23.
