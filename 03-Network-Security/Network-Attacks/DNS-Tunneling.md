---
title: DNS Tunneling
aliases:
  - DNS Exfiltration Channel
  - DNS Label Encoding
tags:
  - network-security
  - advanced-threats
  - dns
  - detection
type: attack-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# DNS Tunneling

> [!info]+ Key idea
>
> DNS tunneling encodes data in DNS queries and responses. Because DNS is almost always allowed through firewalls, it provides a low-bandwidth but reliable channel for command and control and exfiltration. Detection looks at query volume, label length, entropy, record types, and the behaviour of the hosts making the requests.

> [!note]+ Prerequisites
>
> Read [[DNS]] from the completed networking domain and `[[DNS-Enumeration]]`, `[[Command-and-Control-Traffic]]`, and `[[Tunneling]]` first. RFC 1034 and RFC 1035 define the DNS structures used here. All examples use a lab domain and a lab resolver you control.

---

## 1. Why DNS Is an Attractive Carrier

DNS is designed to resolve names to addresses. It uses UDP port 53 for most queries and TCP port 53 for large responses or zone transfers. Almost every network permits DNS traffic, often to any destination, because applications depend on it.

Three properties make DNS useful as a carrier.

- Ubiquity: both endpoints can usually exchange DNS packets.
- Bidirectional data: a query carries data from the client, and a response carries data from the server.
- Low scrutiny: many organisations log DNS poorly compared with web traffic.

The trade-off is bandwidth. A DNS label is limited to 63 bytes and a full domain name to 255 bytes, so data must be split across many queries. DNS tunneling is therefore suited to commands, keys, and small exfiltration, not bulk transfer.

---

## 2. DNS Message Structure Relevant to Tunneling

A DNS query message contains a header and one or more question records. A response adds answer, authority, and additional records. The fields most relevant to tunneling are:

| Field or structure | Normal purpose | Tunneling use |
|---|---|---|
| Question name (QNAME) | Name being resolved | Carries encoded data in one or more labels |
| Question type (QTYPE) | Requested record type | TXT, CNAME, NULL, or AAAA can carry data in responses |
| Question class | Normally IN | Usually unchanged |
| Answer data (RDATA) | Resolved value | Carries encoded data back to the client |
| Transaction ID | Matches query and response | Used to pair messages |
| EDNS0 options in OPT record | Extends DNS, RFC 6891 | Can carry additional data in some tools |

A domain name is a sequence of labels. Each label begins with a length byte and can contain at most 63 octets. The whole name is at most 255 octets. An attacker who needs to send 100 bytes of data might encode it in base32, producing about 160 characters, and split it into three labels of roughly 53 characters each. Base32 is often chosen over base64 because DNS labels are case-insensitive in traditional DNS and base32 uses a restricted alphabet.

The full name might look like this, using a fictional lab domain:

```text
mfrggzdfmztwq2lknmfwytlpmvsw4zjfmq======.tunnel.lab.local
```

The leftmost label carries data; `tunnel.lab.local` is the attacker-controlled authoritative zone. The resolver forwards queries for that zone to the attacker's server, which decodes the label and responds with data in a TXT record.

---

## 3. How a DNS Tunnel Works

```mermaid
sequenceDiagram
    participant H as "Compromised lab host 192.168.56.10"
    participant R as "Lab resolver 192.168.56.53"
    participant T as "Lab authoritative server 192.168.56.60"
    H->>R: Query MFRGGZDF...tunnel.lab.local TXT
    R->>T: Forward query for the lab zone
    Note over T: Decode label into a short command or data chunk
    T->>R: TXT response with encoded reply
    R->>H: Forward response
    Note over H: Decode reply, then encode next chunk
    H->>R: Query NEXTCHUNK...tunnel.lab.local TXT
    R->>T: Forward next query
    T->>H: More encoded data in response
    Note over T,H: Many queries form a low-bandwidth two-way channel
```

The diagram shows the path through a legitimate resolver. The resolver is not malicious; it is doing its job. That is why detection at the recursive resolver is effective: it sees every query from the client, even when the authoritative server is external.

Two well-known research and testing tools, iodine and dnscat2, implement this pattern. They are mentioned here for terminology only; all lab work should use your own lab domain and a harmless script, not a live external service.

---

## 4. Encoding and Overhead

Encoding binary data into DNS labels requires a text-safe representation.

- Base32 uses 32 characters and expands data by a factor of 8/5, about 1.6. It is case-insensitive, which suits traditional DNS.
- Base64 uses 64 characters and expands by 4/3, about 1.33, but relies on case sensitivity and characters that some DNS implementations treat carefully.
- Hexadecimal expands by a factor of 2 and is easy to recognise but inefficient.

The attacker must also add sequence numbers so chunks can be reassembled, and a header that identifies the session. All of this consumes label space. A practical tunnel may carry only 30 to 50 bytes of user data per query. At ten queries per second, that is a few hundred bytes per second, still enough for interactive commands and small files.

Detection can exploit this overhead: the labels are long, contain characters rarely seen in host names, and change rapidly.

---

## 5. Normal and Abnormal Behaviour

Normal behaviour:

- queries for names that correspond to real services and have readable structure;
- label lengths typical of host names, well below 63 bytes;
- a modest number of queries per host per minute;
- NXDOMAIN responses that are rare or explained by user typos;
- common record types such as A, AAAA, MX, and NS, with TXT used for known purposes;
- a stable set of queried domains per host.

Abnormal behaviour:

- many queries to a single domain with long, high-entropy leftmost labels;
- labels close to the 63-byte limit;
- a high ratio of unique subdomains to total queries;
- heavy use of TXT, NULL, or CNAME records for data transfer;
- a high NXDOMAIN rate from one host;
- queries at a near-regular interval, resembling beaconing;
- a host that previously used few DNS queries suddenly generating thousands.

---

## 6. Entropy as a Detection Signal

Shannon entropy measures average unpredictability in a string. For a label of characters, it is calculated as:

```text
H = -sum over characters i of ( p_i * log2(p_i) )
```

where `p_i` is the probability of character i in the label. A readable host name such as `www` has low entropy because only a few letters appear in a predictable pattern. A base32-encoded random payload approaching the 63-byte label limit has much higher entropy because characters are spread across the alphabet.

Entropy alone is not a detector. Legitimate names can be random, and encoded data can be crafted to look ordinary. Combine entropy with label length, query volume, record type, and domain age.

---

## 7. Detection

### 7.1 Wireshark display filters

```text
dns.qry.name.len > 50
dns.qry.name contains "tunnel.lab.local"
dns.qry.type == 16
dns.response.code == 3
```

`dns.qry.type == 16` selects TXT queries. The length filter highlights long names. The NXDOMAIN filter finds failed resolutions. Replace the example domain with your lab zone.

### 7.2 TShark analysis

```bash
# Purpose: list long DNS query names from a lab capture.
tshark -r lab-capture.pcapng -Y 'dns.qry.name' \
  -T fields -e ip.src -e dns.qry.name \
  | awk '{ if (length($2) > 50) print }' | sort | uniq -c | sort -rn
```

The command prints query names longer than 50 characters and counts repeats. It requires only read access to your own capture. Expected output is a ranked list of suspicious long names. Coupled with a high count from one source, this is a strong lead.

### 7.3 Zeek

Zeek's `dns.log` records query names, types, and responses. A script can flag queries with unusually long labels.

```zeek
@load base/protocols/dns

event dns_message(c: connection, is_orig: bool, msg: dns_msg, len: count)
{
    if ( is_orig && |msg$query| > 0 )
    {
        local q = msg$query;
        if ( |q| > 80 )
            NOTICE([$note=Notice::ACTION_NOTE,
                    $msg=fmt("Long DNS query from %s: %s", c$id$orig_h, q),
                    $conn=c]);
    }
}
```

The event signature and record access vary by Zeek version; verify against the installed documentation. The logic is a length threshold, which is a simple but effective first filter. Extend it with an entropy calculation and a per-host count for a production detector.

### 7.4 Suricata

```suricata
alert dns any any -> any any (msg:"LAB Long DNS query name candidate tunnel"; dns.query; content:"tunnel.lab.local"; nocase; sid:1001801; rev:1;)
alert dns any any -> any any (msg:"LAB TXT query to lab tunnel zone"; dns.query; dns.opcode; content:"tunnel.lab.local"; nocase; sid:1001802; rev:1;)
```

The first rule matches queries to the lab zone. The second is a sketch for record-type inspection; confirm the exact Suricata DNS keywords and option names in your version before using it. Test any rule with `suricata -T` and a PCAP replay.

### 7.5 Analytics at the resolver

The recursive resolver is the best observation point. Useful measures per client over a window are:

- total queries and distinct query names;
- mean and maximum label length;
- Shannon entropy of the leftmost label;
- ratio of TXT, NULL, and CNAME queries;
- NXDOMAIN rate;
- query interval regularity.

---

## 8. Prevention and Mitigation

1. Force all clients to use the organisation's recursive resolver and block direct outbound DNS to other addresses. This is the single most effective control.
2. Log all DNS queries and responses centrally with client identity. See `[[DNS-Monitoring]]` in the planned `03-Network-Defenses/` module.
3. Apply response policy zones or similar filtering to sinkhole known malicious domains.
4. Alert on the analytics described in section 7.5, using baselines per host group.
5. Restrict unusual record types where they are not needed, particularly NULL and unnecessary TXT traffic.
6. Use DNSSEC to protect the integrity of name resolution, but understand that DNSSEC does not prevent tunneling over a legitimately resolved domain.
7. Apply egress filtering so a compromised host cannot reach an arbitrary authoritative server.
8. Combine DNS detection with endpoint detection, because the process generating the queries is the best source of context.
9. Encrypt DNS with DNS over TLS or DNS over HTTPS where appropriate, but note that this moves the visibility point to the resolver or the encrypted proxy; it does not remove the need for monitoring.
10. Tune detection carefully to avoid false positives from software that legitimately uses long names.

---

## 9. Safe Lab Example

Assumed versions: Ubuntu 24.04 resolver and authoritative server, Windows 11 23H2 client, Zeek 6.x, Suricata 7.x, Wireshark 4.x, Python 3.11+. Networks `192.168.56.0/24` with lab domain `tunnel.lab.local`.

1. Snapshot all VMs and confirm the lab has no external DNS access.
2. Configure the lab resolver to forward `tunnel.lab.local` to your lab authoritative server.
3. Write a harmless Python script that encodes a short lab-only message in base32, splits it into labels, and queries them as `TXT` records. Keep each label under 63 bytes.
4. Capture the queries at the client and at the resolver. Run the TShark command in section 7.2 and confirm long names appear.
5. Compute the Shannon entropy of the generated labels and compare with normal lab host names. Record the difference.
6. Load the Zeek script and Suricata rule, replay the capture, and confirm an alert and notice.
7. Apply a resolver policy that refuses TXT queries for the lab zone, repeat the script, and confirm the channel stops. Restore the policy afterwards.
8. Clean up: remove the zone, scripts, captures, and rules, then restore snapshots.

No real data or external domain is used. The encoded message is a short string you invent.

---

## 10. Limitations

- DNS tunneling is slow, so it is unsuitable for large exfiltration but effective for commands and small secrets.
- Encrypted DNS moves visibility from the network to the resolver or client; plan monitoring accordingly.
- Entropy and length thresholds create false positives for legitimate generated names.
- An attacker who controls a legitimate-looking domain can evade reputation-based detection.
- Detection at the resolver requires full query logging, which has privacy implications that must be governed.

---

## References

- [RFC 1034: Domain Names - Concepts and Facilities](https://www.rfc-editor.org/rfc/rfc1034) — IETF, November 1987. Accessed 2026-11-23.
- [RFC 1035: Domain Names - Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF, November 1987. Accessed 2026-11-23.
- [RFC 6891: Extension Mechanisms for DNS (EDNS(0))](https://www.rfc-editor.org/rfc/rfc6891) — IETF, April 2013. Accessed 2026-11-23.
- [MITRE ATT&CK, Application Layer Protocol: DNS, T1071.004](https://attack.mitre.org/techniques/T1071/004/) — MITRE, current. Accessed 2026-11-23.
- [Cisco, DNS tunneling detection guidance](https://www.cisco.com/c/en/us/about/security-center/dns-tunneling.html) — Cisco, current. Accessed 2026-11-23.
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark, current. Accessed 2026-11-23.
- [Zeek Documentation](https://docs.zeek.org/en/master/) — Zeek, current. Accessed 2026-11-23.
- [Suricata User Guide](https://docs.suricata.io/en/latest/) — Suricata, current. Accessed 2026-11-23.
