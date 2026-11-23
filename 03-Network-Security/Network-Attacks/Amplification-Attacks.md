---
title: Amplification Attacks
aliases:
  - Amplification Attacks
  - DDoS Amplification
  - Traffic Amplification
tags:
  - network-security
  - denial-of-service
  - dns
  - reflection
type: attack-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Amplification Attacks

> [!info]+ Key idea
>
> An amplification attack multiplies the volume of traffic sent to a victim by exploiting services that return a much larger response than the request. Combined with source-address spoofing ([[Reflection-Attacks]]), a small number of short requests can generate a large flood at the victim.

> [!warning]+ Authorized use only
>
> Never amplify traffic toward a public or third-party system. Use only lab servers you own (`192.168.56.0/24`) and one or two illustrative packets to your own lab victim. Measure amplification factors from documentation or prepared captures rather than launching real floods.

## What amplification means

Amplification is a multiplier on attack bandwidth. If a request of size R bytes produces a response of size S bytes, the amplification factor is:

Amplification factor = S / R

With reflection ([[Reflection-Attacks]]), the attacker sends R bytes to a reflector but the victim receives S bytes. The attacker's cost is small, and the victim's burden is large.

Examples of protocols that can amplify, when misconfigured:

| Protocol | Transport | Typical Amplification | Why |
|---|---|---|---|
| DNS (open resolver, ANY or large records) | UDP | Often cited in the tens (source-dependent) | Large answer records and DNSSEC signatures |
| NTP (legacy monlist) | UDP | Very high (historical) | Monlist returned many past clients in one response |
| SSDP (UPnP discovery) | UDP | Moderate | Device description responses |
| SNMP (GetBulk) | UDP | High | Large response to a small query |
| Memcached (misconfigured UDP) | UDP | Extremely high (historical) | Large value returned for a tiny get request |

Amplification factors depend on configuration and query type. Do not treat any single number as fixed; measure in a lab or consult current advisories.

## Prerequisites

- [[Reflection-Attacks]] for the spoofed-source mechanism.
- [[IP-Spoofing]] for forging the victim's source address.
- DNS queries and record types, from [[DNS]] and [[DNS-Enumeration]].
- UDP basics, from [[UDP]].
- [[UDP-Flood]] and [[DNS-Amplification]] / [[NTP-Amplification]] in the DoS section.

## Network layer and protocol

Amplification is an application-layer effect delivered over UDP (mostly). It depends on two things:

1. A request/response protocol where the response is much larger than the request.
2. The ability to forge the source address so the response goes to the victim.

### DNS query and response sizes

A minimal DNS query is roughly 30-50 bytes (IP + UDP + DNS header + question). A response with several A records, or a DNSSEC-signed answer, can be hundreds or thousands of bytes. For example, a 40-byte query that produces a 1200-byte answer has an amplification factor of about 30.

### Relevant packet fields (RFC 1035)

| Field | Size (bits) | Relevance to amplification |
|---|---|---|
| ID | 16 | Matches query to response |
| Flags | 16 | RD bit set by clients; AA/RA bits in responses |
| QDCOUNT / ANCOUNT / NSCOUNT / ARCOUNT | 16 each | Larger counts mean more records and bigger responses |
| TTL | 32 (in records) | Controls caching, not size directly |
| RDLENGTH / RDATA | 16 / variable | Carries the answer data that makes responses large |

Attackers choose query types that maximise RDATA, such as ANY (where allowed), TXT records with long strings, or DNSSEC-signed answers.

## Communication flow

```mermaid
sequenceDiagram
    participant Attacker as "Lab attacker 192.168.56.20"
    participant Resolver as "Lab open resolver 192.168.56.53"
    participant Victim as "Lab victim 192.168.56.10"
    Note over Attacker,Victim: "Small request, large response"
    Attacker->>Resolver: "Small DNS query (SRC=victim, ~40 bytes)"
    Resolver-->>Victim: "Large DNS answer (~1200 bytes)"
    Note over Victim: "Receives 30x the bytes the attacker sent"
    loop "Many reflectors and queries"
        Attacker->>Resolver: "More forged small queries"
        Resolver-->>Victim: "More large answers"
    end
    Note over Victim: "Link saturated"
```

The diagram shows the size asymmetry. The query is small; the answer is large. With many reflectors and high query rates, the victim's link saturates even though the attacker sends relatively little data.

## Normal versus abnormal flow

Normal DNS queries are small and their responses are proportionate. Abnormal signs:

- A host sending many queries for record types known to produce large answers (ANY, large TXT).
- A victim receiving large responses to queries it never sent.
- Open resolvers answering queries from arbitrary source addresses.
- A sudden ratio shift where response bytes greatly exceed request bytes at a server.

## Attack mechanism

1. Find misconfigured services that answer anyone and produce large responses (open DNS resolvers, legacy NTP, SSDP, SNMP, memcached).
2. Craft small requests that trigger maximum-size replies.
3. Forge the victim's source address ([[IP-Spoofing]]) so replies go to the victim.
4. Send many requests across many reflectors.
5. The victim receives multiplied traffic and suffers denial of service.

This is a refinement of [[Reflection-Attacks]]: reflection hides the attacker, amplification multiplies the bandwidth.

## Security weakness and root cause

The root causes are:

- Unauthenticated source addresses in IP (RFC 791), which BCP 38 (RFC 3704) would fix at network edges.
- Services that respond to unauthenticated requests with large payloads, such as open DNS resolvers and legacy NTP monlist.
- Lack of response rate limiting at reflectors.

## Impact

- Large volumetric floods with modest attacker resources.
- Victim link saturation and service outages.
- Collateral impact on reflectors and shared upstream links.
- Difficulty of attribution because traffic arrives from many legitimate servers.
- Historic incidents have reached hundreds of Gbit/s, demonstrating the scaling risk (see CISA/US-CERT advisories).

## Detection methods

- At reflectors: monitor for queries with source addresses outside expected client ranges, and for high rates of ANY or large-answer queries.
- At the victim: detect large responses to requests never sent.
- Track the request-to-response byte ratio per server.
- NetFlow and upstream telemetry to spot distributed response floods.
- Confirm BCP 38 compliance of upstream providers to reduce spoofed traffic.
- Response Rate Limiting (RRL) metrics on DNS servers.

Lab capture filters:

```bash
# At the victim: capture large DNS responses
sudo tcpdump -i eth0 -n 'udp src port 53'

# At the reflector: capture queries with their source addresses
sudo tcpdump -i eth0 -n 'udp dst port 53'
```

Wireshark display filters: `dns.flags.response == 1` to see responses and `dns.qry.type == 255` for ANY queries (type 255). Use Statistics > Packet Lengths to compare query and response sizes in a prepared capture.

## Prevention and mitigation

- Deploy BCP 38 / RFC 3704 ingress and egress filtering so spoofed packets cannot travel.
- Close open resolvers: restrict recursion to authorized clients and disable or limit `ANY` queries where appropriate.
- Disable legacy features such as NTP monlist; patch and configure NTP servers to restrict queries.
- Implement Response Rate Limiting (RRL) on authoritative DNS servers.
- Restrict SSDP, SNMP, and memcached to trusted networks; never expose them to the internet.
- Use anycast and scrubbing services at potential victims ([[DDoS-Mitigation]]).
- Maintain upstream relationships so Flowspec filters can be applied quickly during an incident.
- Monitor for misconfigured services in your own address space with regular scans (authorized only).

## Authorized lab example

This lab illustrates the size ratio using a lab open resolver and a prepared capture; it does not launch a flood. Assume Ubuntu 24.04 with `dig` and Scapy, lab resolver `192.168.56.53`, and lab victim `192.168.56.10`.

```bash
# 1) Measure a normal query and a large-answer query against your lab resolver
dig @192.168.56.53 lab.example.internal A +noall +stats
dig @192.168.56.53 lab.example.internal ANY +noall +stats

# 2) Capture the exchange for size comparison
sudo tcpdump -i eth0 -n -w /tmp/amplification-lab.pcap 'host 192.168.56.53 and port 53'

# 3) Illustrative Scapy sketch: ONE forged small query toward the lab resolver
sudo python3 -c "from scapy.all import IP, UDP, DNS, DNSQR, send; \
send(IP(src='192.168.56.10', dst='192.168.56.53')/UDP(sport=53000, dport=53)/DNS(id=0x1234, rd=1, qd=DNSQR(qname='lab.example.internal', qtype=255)))"

# 4) Compare query and response sizes in the saved capture
tcpdump -n -r /tmp/amplification-lab.pcap 'udp and host 192.168.56.53' | head -20
```

Purpose: `dig ... +stats` reports message sizes (for example "msg size" fields), letting you compute the amplification factor from a lab resolver. tcpdump saves the exchange. The Scapy sketch sends one query with a forged victim source and `qtype=255` (ANY) to illustrate the trigger; keep it to one packet and never point it at external servers. Step 4 reads the capture so you can compare the query and response byte counts.

Packet-level explanation: the request is `IP[src=victim, dst=resolver]/UDP[dport=53]/DNS[qtype=ANY]`; the reply is `IP[src=resolver, dst=victim]/UDP[srcport=53]/DNS[large answer]`. The size difference visible in the capture is the amplification factor in action.

Expected output (illustrative): `dig` shows a small query size and a larger reply size; the capture shows a short query packet followed by a longer response packet to the victim. Errors: "communications error ... timed out" means the lab resolver is not answering; "refused" means recursion or ANY queries are restricted, which is the correct hardened behaviour. Verification: compute S/R from the captured byte counts and record it as a lab observation, not a universal constant.

## Limitations and misconceptions

- Amplification factors vary widely by protocol, configuration, and query type; figures in advisories are illustrative, not guaranteed.
- Many legacy amplification vectors (NTP monlist, memcached UDP) have been largely remediated on the public internet, but open resolvers remain a concern.
- Amplification requires source spoofing; BCP 38 reduces it when widely deployed.
- It is a volumetric attack and is distinct from state-exhaustion attacks such as [[SYN-Flood]].

## Relationship to the rest of this module

Amplification is the multiplier built on [[Reflection-Attacks]] and [[IP-Spoofing]]. It connects to [[DNS-Amplification]], [[NTP-Amplification]], [[DNS-Attacks]], [[UDP-Flood]], [[DDoS-Detection]], and [[DDoS-Mitigation]]. DNS record structure is in [[DNS-Enumeration]] and [[DNS]].

## References

- [US-CERT Alert TA14-017A: UDP-Based Amplification Attacks](https://www.us-cert.gov/ncas/alerts/TA14-017A) — US-CERT/CISA, 2014. Accessed 2026-11-23.
- [US-CERT Alert TA14-013A: DNS Amplification Attacks](https://www.us-cert.gov/ncas/alerts/TA14-013A) — US-CERT/CISA, 2014. Accessed 2026-11-23.
- [RFC 3704: Ingress Filtering for Multihomed Networks (BCP 38)](https://www.rfc-editor.org/rfc/rfc3704) — IETF, 2004. Accessed 2026-11-23.
- [RFC 1035: Domain Names - Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF, 1987. Accessed 2026-11-23.
- [MITRE ATT&CK: Network Denial of Service (T1498)](https://attack.mitre.org/techniques/T1498/) — MITRE, current. Accessed 2026-11-23.
- [ISC BIND 9 Administrator Reference Manual](https://kb.isc.org/docs/bind-9-administrator-reference-manual) — Internet Systems Consortium, version 9.x. Accessed 2026-11-23.
