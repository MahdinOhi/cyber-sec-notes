---
title: Command-and-Control Traffic
aliases:
  - C2 Traffic
  - Beaconing and TLS Fingerprinting
tags:
  - network-security
  - advanced-threats
  - detection
  - tls
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Command-and-Control Traffic

> [!info]+ Key idea
>
> Command and control, usually shortened to C2, is the communication channel between an attacker and a compromised host. It is usually low-volume, periodic, and deliberately ordinary-looking. Detection relies on beacon timing, destination reputation, TLS fingerprints such as JA3 and JA4, and DNS behaviour.

> [!note]+ Prerequisites
>
> Read [[TLS]], [[DNS]], [[HTTP]], and [[TCP]] from the completed networking domain, plus `[[Advanced-Persistent-Threats]]` and `[[DNS-Tunneling]]`. All examples use a beacon you generate yourself toward a lab server. No external command-and-control infrastructure is contacted.

---

## 1. What C2 Traffic Is

C2 is the channel through which an attacker issues instructions to compromised hosts and receives results. Nearly every multi-stage intrusion needs some form of C2, because the attacker must decide what to do next after initial access.

C2 traffic has three defining properties.

- It is bidirectional in the logical sense: the attacker sends commands and the host returns data, even if the transport is initiated only by the host.
- It is low volume compared with normal user traffic. A beacon may send a few hundred bytes every few minutes.
- It is designed to blend in. Common carriers include HTTPS, DNS, HTTP, and legitimate cloud services.

MITRE ATT&CK maps most C2 techniques to T1071 (Application Layer Protocol) and T1573 (Encrypted Channel), with dynamic destination changes under T1568 (Dynamic Resolution).

---

## 2. Beaconing

### 2.1 The pattern

A beacon is a periodic check-in from a compromised host to the attacker's server. The host asks, in effect, "is there work for me?" The server replies with a command or with "nothing".

A naive beacon has a fixed interval, such as exactly 60 seconds. That is trivially detectable because the inter-arrival times are identical. Real implementations add jitter: a random variation around the base interval. If the base is 60 seconds with 20 percent jitter, intervals fall between 48 and 72 seconds.

Detection therefore looks at the distribution of intervals, not at any single gap. A narrow distribution around a recurring value, especially one that persists for hours, is suspicious. A single fixed value is suspicious. Human-driven traffic has a broad, irregular distribution.

### 2.2 Beacon sequence

```mermaid
sequenceDiagram
    participant H as "Compromised lab host 192.168.56.10"
    participant C as "Lab C2 server 192.168.56.60"
    H->>C: GET /checkin with host identifier
    C->>H: 200 OK, no task
    Note over H: Sleep 60 seconds plus jitter
    H->>C: GET /checkin with host identifier
    C->>H: 200 OK with a harmless lab task
    H->>C: POST /result with task output
    Note over H: Sleep again with same base interval
    H->>C: GET /checkin with host identifier
    Note over C: Regular intervals and identical path form the pattern
```

The diagram shows the essential elements: a fixed path, a stable host identifier, repeated requests, and a sleep period with jitter. In a lab you control both sides, so you can measure the intervals exactly.

### 2.3 Push and pull

- Pull style: the host periodically asks for instructions, as shown above. This works when the host can initiate outbound connections, which is common.
- Push style: the attacker delivers commands through a channel the host maintains, such as a long-lived connection. This reduces latency but creates a persistent flow that is easier to notice.

Most modern C2 uses a pull beacon over HTTPS because it passes through firewalls and proxies.

---

## 3. TLS Fingerprinting: JA3 and JA4

### 3.1 The idea

A TLS client sends a ClientHello message at the start of every TLS connection. That message contains a list of cipher suites, extensions, supported groups, and other parameters. Different software produces different combinations. A fingerprint is a compact value derived from those parameters, allowing a defender to recognise the client implementation without decrypting traffic.

JA3 was created by engineers at Salesforce and is published as an open specification. It computes an MD5 hash from a comma-separated concatenation of the TLS version, accepted cipher suites, extensions, elliptic curves, and elliptic curve point formats in the ClientHello. JA3 is not a secret; it identifies a client implementation in the same way a User-Agent string identifies a browser.

JA4 is a newer family of fingerprints from FoxIO. It is designed to be human-readable and more robust than JA3. A JA4 TLS fingerprint encodes attributes such as the TLS version whether SNI is present, the number of cipher suites, the number of extensions, and the first ALPN value, followed by hashes of the sorted cipher and extension lists. The exact format is documented in the project's specification; consult it rather than relying on memory when implementing detection.

### 3.2 What fingerprints detect

- A non-browser client connecting to a web service on port 443, such as a script using a programming language's TLS library.
- A change in the TLS client used by a host, for example a workstation that has always used a browser suddenly using a different fingerprint.
- A known malware family fingerprint shared across multiple compromised hosts.

Fingerprints are leads, not proof. Many legitimate tools share a fingerprint, and a client can deliberately imitate another. Always correlate with destination, timing, and endpoint context.

### 3.3 JA3 and JA4 in tools

Zeek can compute JA3 hashes with the `JA3` framework and record them in `ssl.log`. Suricata supports a `ja3` keyword in rules when TLS logging is enabled. TShark can compute JA3 with the `-z ja3` statistics option in recent versions. Verify availability in your installed versions before relying on a command.

---

## 4. Domain Generation Algorithms

A domain generation algorithm, usually shortened to DGA, produces many domain names algorithmically using a seed and the current date or a counter. The attacker registers a small subset of the possible names. A compromised host tries names until one resolves, allowing the attacker to change infrastructure without hard-coding a single address.

Signals of DGA activity include:

- a large number of NXDOMAIN responses from one host;
- queried names with high entropy or unnatural character distributions;
- names that change daily or follow a predictable sequence;
- many hosts querying the same set of previously unseen names;
- low TTL values and short-lived registrations for the domains that do resolve.

Not every random-looking name is malicious. Content delivery networks and software update services also generate names. Combine DNS signals with endpoint and flow evidence.

---

## 5. Normal and Abnormal Behaviour

Normal behaviour:

- a browser connects to a small set of services with regular human-driven timing;
- update agents check in on a schedule, but from known hosts to known domains;
- DNS queries correspond to names the user or an installed application needs;
- the TLS fingerprint of a host matches its role, such as a browser on a workstation.

Abnormal behaviour:

- a host contacts the same destination at a near-regular interval for hours with small payloads;
- a workstation uses a TLS fingerprint associated with a scripting language;
- many NXDOMAIN responses followed by a successful resolution;
- a new domain with no history receiving traffic from several hosts;
- a long-lived HTTPS session that never loads a web page;
- beacon traffic that resumes after a server restart with the same host identifier.

---

## 6. Detection

### 6.1 Wireshark and TShark

```text
http.request.uri contains "/checkin"
dns.response.code == 3
tls.handshake.type == 1
```

The first filter finds a lab beacon path. The second finds NXDOMAIN responses, which support DGA detection. The third shows ClientHello messages for fingerprinting.

```bash
# Purpose: measure beacon intervals from a lab capture.
tshark -r lab-capture.pcapng \
  -Y 'http.request.uri contains "/checkin"' \
  -T fields -e frame.time_epoch -e ip.src \
  | awk '{if (prev) print $2, $1 - prev; prev=$1}'
```

The command extracts timestamps for beacon requests and prints the gap from the previous request. It needs only read access to your capture. Expected output is a list of source addresses and intervals. A tight cluster of intervals with small jitter is the beacon signature. With HTTPS you must rely on flow timestamps or server logs instead.

### 6.2 Zeek

Zeek's `ssl.log`, `http.log`, and `dns.log` cover all three detection surfaces. A script that reports NXDOMAIN counts per host illustrates DGA detection.

```zeek
@load base/protocols/dns

global nx_counts: table[addr] of count &default=0 &create_expiry=10min;

event dns_message(c: connection, is_orig: bool, msg: dns_msg, len: count)
{
    if ( is_orig && msg$rcode == 3 )
    {
        nx_counts[c$id$orig_h] += 1;
        if ( nx_counts[c$id$orig_h] == 25 )
            NOTICE([$note=Notice::ACTION_NOTE,
                    $msg=fmt("Twenty-five NXDOMAIN responses for %s", c$id$orig_h),
                    $conn=c]);
    }
}
```

The exact DNS event signature varies by Zeek version; verify against the installed documentation. The logic counts name-not-found responses per host and alerts at a threshold.

### 6.3 Suricata

```suricata
alert http any any -> $EXTERNAL_NET any (msg:"LAB Repeated checkin beacon path"; flow:established,to_server; http.uri; content:"/checkin"; nocase; threshold:type both, track by_src, count 10, seconds 600; sid:1001701; rev:1;)
```

The threshold rule fires after ten check-in requests from one source in ten minutes. For JA3 matching, Suricata rules can use `ja3.hash` when TLS logging is enabled; confirm the keyword and configuration in your version before deploying.

### 6.4 Correlation

The strongest detection combines:

- interval analysis over hours, not minutes;
- destination reputation and domain age;
- JA3 or JA4 fingerprint consistency across hosts;
- DNS NXDOMAIN volume and name entropy;
- endpoint process information showing which program opened the connection.

---

## 7. Prevention and Mitigation

1. Apply egress filtering so hosts can reach only approved destinations. This is the most direct control against unknown C2.
2. Monitor DNS centrally, log all queries and responses, and alert on NXDOMAIN volume and entropy. See `[[DNS-Monitoring]]` in the planned `03-Network-Defenses/` module.
3. Use threat intelligence for domains, IPs, and JA3 hashes, but treat matches as leads.
4. Deploy endpoint detection so the process behind a beacon can be identified.
5. Use TLS inspection only under a clear governance policy; otherwise rely on metadata and fingerprints.
6. Enforce MFA and reduce initial access, because C2 appears only after a foothold. See `11-Identity-and-Access-Management/` (path text).
7. Build baselines of normal destinations and TLS fingerprints per host group.
8. Practice incident response for beacon findings, including isolating the host and preserving evidence.
9. Block direct outbound access from endpoints that should only use a proxy.

---

## 8. Safe Lab Example

Assumed versions: Ubuntu 24.04 beacon client and lab server, Zeek 6.x, Suricata 7.x, Wireshark 4.x and TShark 4.x. Network `192.168.56.0/24`, no external connectivity.

1. Snapshot the VMs and confirm isolation.
2. Write a small Python script that sends a harmless HTTP GET to `http://192.168.56.60/checkin` every 60 seconds with 20 percent jitter. Use a lab-only identifier.
3. Run the client for ten minutes and capture the traffic.
4. Run the TShark command in section 6.1 and confirm a tight interval distribution. Verify that your analysis would flag this and not a normal browsing baseline you also capture.
5. Load the Suricata threshold rule and Zeek script, replay the capture, and confirm an alert and notice.
6. Repeat the beacon over HTTPS using a lab certificate and observe that the HTTP URI is no longer visible; use timestamps and TLS metadata instead.
7. Check whether your Zeek and Suricata versions expose JA3, and record the fingerprint of the lab client. Compare it with the fingerprint of a browser on the same host.
8. Clean up: stop the script, remove the rules, delete captures, and restore snapshots.

Only lab infrastructure is contacted. Do not use a real C2 service or any external domain.

---

## 9. Limitations

- A beacon with long, highly random jitter can hide inside normal traffic for a long time.
- Encrypted C2 hides paths and payloads, leaving only timing and metadata.
- JA3 and JA4 can be imitated or changed by an attacker; they are not identities.
- DGA detection has false positives from legitimate generated domains.
- Flow baselines must be maintained as applications change, or detections become stale.

---

## References

- [MITRE ATT&CK, Application Layer Protocol, T1071](https://attack.mitre.org/techniques/T1071/) — MITRE, current. Accessed 2026-11-23.
- [MITRE ATT&CK, Encrypted Channel, T1573](https://attack.mitre.org/techniques/T1573/) — MITRE, current. Accessed 2026-11-23.
- [MITRE ATT&CK, Dynamic Resolution, T1568](https://attack.mitre.org/techniques/T1568/) — MITRE, current. Accessed 2026-11-23.
- [JA3 specification and tooling](https://github.com/salesforce/ja3) — Salesforce, current. Accessed 2026-11-23.
- [JA4 specification and tooling](https://github.com/FoxIO-LLC/ja4) — FoxIO, current. Accessed 2026-11-23.
- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF, August 2018. Accessed 2026-11-23.
- [Zeek Documentation](https://docs.zeek.org/en/master/) — Zeek, current. Accessed 2026-11-23.
- [Suricata User Guide](https://docs.suricata.io/en/latest/) — Suricata, current. Accessed 2026-11-23.
