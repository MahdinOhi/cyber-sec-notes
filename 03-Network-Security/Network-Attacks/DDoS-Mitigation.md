---
title: DDoS Mitigation
aliases:
  - DDoS Defence
  - DDoS Response
  - DDoS Scrubbing
tags:
  - network-security
  - denial-of-service
  - mitigation
  - bgp
type: defense-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# DDoS Mitigation

> [!info]+ Key idea
>
> DDoS mitigation combines several layers: stop forged traffic near its source, absorb what arrives with Anycast and content delivery networks, filter or rate-limit close to the victim, and keep the application resilient. The right tool depends on whether the bottleneck is bandwidth, packets per second, state, or application work.

## 1. Mitigation strategy

There is no single DDoS defence. The practical strategy is to push filtering as far from the victim as possible while keeping local controls for attacks that stay within capacity. [[DDoS-Detection]] explains how an incident is recognised; this note explains the response options.

The main mechanisms are:

- Source-side filtering: anti-spoofing so forged packets never become reflection traffic.
- Traffic absorption: extra capacity, Anycast, and content delivery networks.
- Traffic cleaning: scrubbing centres that separate legitimate from attack traffic.
- Local controls: ACLs, rate limits, connection limits, SYN cookies, and application quotas.
- Routing controls: BGP Flowspec and remotely triggered blackholing to push filters upstream.

> [!warning+] Access-affecting changes
>
> Firewall rules, rate limits, and route changes can disconnect legitimate users, including your own management access. Take a snapshot or configuration backup, know the rollback command, and apply changes first in a lab using private ranges.

## 2. Where filtering happens

```mermaid
flowchart LR
    B["Bots"] --> ISP["Attacker ISP<br/>anti-spoofing should drop forged packets"]
    ISP --> TRANSIT["Transit providers / upstream filters"]
    TRANSIT --> ANY["Anycast scrubbing network"]
    ANY --> CLEAN["Clean traffic returned to origin"]
    ANY --> DROP["Attack traffic dropped"]
    CLEAN --> EDGE["Origin edge: ACLs and rate limits"]
    EDGE --> APP["Application: WAF and quotas"]
```

Each box is a control point. The earlier a packet is dropped, the less capacity is consumed downstream, but earlier filtering requires cooperation from parties outside the victim's organisation. Later controls are under the victim's control but only see traffic that has already crossed the link.

## 3. Rate limiting

A rate limit caps how much traffic of a certain type is accepted, dropping or shaping the excess. Most implementations use a token bucket: tokens are added at a fixed rate up to a maximum burst, and each packet or request consumes a token.

Illustrative token-bucket calculation:

```text
Rate = 1000 requests/minute = 16.67 requests/second
Bucket capacity (burst) = 50 requests
A client sending 200 requests in 10 seconds:
  tokens available = 16.67 x 10 + 50 = ~217 -> all 200 pass
A client sending 200 requests in 1 second:
  tokens available = 16.67 x 1 + 50 = ~67 -> 133 dropped
```

The burst value allows short legitimate spikes while still bounding sustained load. Setting it too low hurts real users; setting it too high lets a burst exhaust resources.

Cisco IOS example using MQC policing on a lab interface:

```cisco
class-map match-any LAB-RATE-CLASS
 match access-group name LAB-RATE-ACL
!
ip access-list extended LAB-RATE-ACL
 permit tcp any any eq 80
!
policy-map LAB-RATE-POLICY
 class LAB-RATE-CLASS
  police 1000000 50000 exceed-action drop
!
interface GigabitEthernet0/0
 service-policy input LAB-RATE-POLICY
```

Purpose: limit inbound HTTP traffic to 1 Mbps with a 50,000-byte burst, dropping excess. `class-map` selects traffic via the ACL; `police` enforces the rate; `service-policy input` applies it. Privileges: privileged configuration mode. Warn: access-affecting; a wrong ACL can drop all web traffic. Rollback: `no service-policy input LAB-RATE-POLICY` on the interface. Verify with `show policy-map interface GigabitEthernet0/0` and check drop counters.

## 4. Anycast and scrubbing

Anycast means advertising the same IP prefix from many locations. Attack traffic is routed to the nearest scrubbing centre by normal Internet routing, so no single site absorbs the whole flood. Each centre filters traffic and forwards only clean flows to the origin, often through a tunnel.

A scrubbing centre uses several stages: stateless filters for obviously forged or unwanted traffic, protocol checks such as SYN validation, rate limits, and application-layer inspection. Capacity is the key advantage: a provider may have many terabits per second of aggregate filtering, far more than an individual organisation.

Trade-offs: Anycast routing can shift during an attack, causing brief disruptions; clean traffic must be returned securely so an attacker cannot bypass the scrubbing path; and the provider must know which traffic is legitimate, which requires a good baseline.

## 5. Content delivery networks and edge protection

A content delivery network (CDN) places cached copies of content near users and absorbs requests at the edge. For application-layer floods, this both increases capacity and serves many requests without touching the origin. Defensive features commonly include:

- Caching rules that make expensive content cheap to serve.
- Per-client and per-AS rate limits.
- Bot challenges for suspicious clients.
- Origin validation so attackers cannot bypass the CDN and connect directly to the origin address.

Origin protection is critical: if the origin IP is discoverable, an attacker can ignore the CDN. Firewalls should accept application traffic only from the CDN's address ranges (a configuration detail developed in [[Firewall-Rules]]).

## 6. Upstream filtering and routing controls

### 6.1 Ingress filtering

RFC 2827 recommends that Internet providers drop packets whose source address is not valid for the interface they arrive on. If widely deployed, reflection and amplification attacks cannot start. This is the most structural defence but depends on industry-wide cooperation.

### 6.2 Remotely triggered blackholing

An organisation can ask its provider to advertise a more specific route for the victim address pointing to a null interface, so all traffic to that address is dropped upstream. This protects the rest of the network but also takes the victim offline — useful as a last resort. RFC 3882 describes using BGP to block denial-of-service traffic.

### 6.3 BGP Flowspec

BGP Flowspec (RFC 5575) distributes traffic-filtering rules over BGP. A rule can describe a match — source or destination address, protocol, ports, packet length — and an action such as drop or rate-limit. The victim's network can advertise a rule to its providers, which install it at their edge, stopping attack traffic before it crosses the link.

Illustrative Flowspec rule in a vendor-neutral style (concept only, not a complete configuration):

```text
match {
  destination 192.168.56.10/32;
  protocol udp;
  destination-port 53;
  packet-length > 1000;
}
then {
  rate-limit 1000000;
}
```

Purpose: match large UDP/53 packets aimed at one lab address and rate-limit them to 1 Mbps. This illustrates the structure of a Flowspec rule; actual syntax differs by vendor and must be verified on the target platform. Privileges: BGP configuration rights. Warn: a broad rule can drop legitimate DNS. Rollback requires withdrawing the route. Verify with provider feedback and traffic counters.

## 7. Local host and application controls

- SYN cookies and SYN backlog tuning ([[Connection-Exhaustion]]).
- Firewall session limits and conntrack sizing ([[Resource-Exhaustion]]).
- Web application firewall rules, caching, and per-user quotas ([[Application-Level-DoS]]).
- IP reputation and blocklists, used cautiously because bot addresses change and shared addresses can punish innocent users.
- Graceful degradation: serve a static page or disable expensive features during an incident.

Illustrative Linux nftables rate limit for a lab web port:

```bash
sudo nft add table inet labfilter
sudo nft 'add chain inet labfilter input { type filter hook input priority 0; policy accept; }'
sudo nft 'add rule inet labfilter input tcp dport 80 limit rate 100/second burst 200 packets drop'
```

Purpose: drop HTTP packets exceeding 100 per second with a burst of 200. Privileges: root. Expected output: no output on success; list rules with `sudo nft list ruleset`. Warn: access-affecting and applies to all sources; remove with `sudo nft delete table inet labfilter` during cleanup. Verify with controlled lab traffic and counter inspection.

## 8. Illustrative end-to-end bandwidth plan

All numbers are invented lab examples.

```text
Victim link: 1 Gbps; baseline legitimate traffic: 150 Mbps
Observed attack: 2.4 Gbps (DNS amplification + direct bots)

Step 1: CDN absorbs 900 Mbps of HTTP traffic at the edge.
Remaining at origin: 1.5 Gbps -> still above 1 Gbps link.
Step 2: Upstream provider installs Flowspec rule dropping large UDP/53.
Reflection component: 1.2 Gbps removed.
Remaining: 300 Mbps (150 legitimate + 150 direct bot traffic).
Step 3: Local rate limit drops 120 Mbps of direct bot traffic.
Arriving legitimate: ~150 Mbps -> service restored.
```

The example shows why layers are combined: no single step was sufficient.

## 9. Response process and validation

1. Detect and classify the attack ([[DDoS-Detection]]).
2. Confirm the bottleneck: bandwidth, pps, state, or application.
3. Choose the earliest effective control point.
4. Apply the change with a rollback ready and record the time.
5. Verify with counters, flow data, and application health checks.
6. Remove temporary controls after the attack and write a post-incident report.

Common mistakes: blocking a protocol the business needs, applying a rule to the wrong interface, forgetting that CDN origin addresses must remain allowed, and leaving emergency blackholes in place after the incident.

## 10. Engineering depth and trade-offs

The core trade-off is precision versus speed. Broad filters act quickly but risk collateral damage; precise filters need analysis time. Automation shifts this balance by translating a validated detection into a provider API call within seconds, but a wrong automated rule can cause an outage faster than a human operator could. Organisations therefore use approval gates for high-impact actions such as blackholing. Another consideration is cost: always-on scrubbing is expensive, so many organisations use on-demand diversion triggered by detection. Testing the entire path — detection, provider notification, route change, clean return — before an incident is essential, because routing convergence and provider processes introduce delays that no local configuration can remove.

## 11. Related notes

- [[DDoS-Detection]] — the detection side of the response loop.
- [[DoS-Fundamentals]], [[Distributed-Denial-of-Service]] — attack context.
- [[SYN-Flood]], [[DNS-Amplification]], [[HTTP-Flood]] — attacks and their specific mitigations.
- [[BGP]] and [[Routing-Tables]] — fundamentals domain background for Flowspec and blackholing.
- [[Firewall-Rules]], [[Network-Defense-in-Depth]] — planned Module 3 implementation detail.

## References

- [RFC 5575: Dissemination of Flow Specification Rules](https://www.rfc-editor.org/rfc/rfc5575) — IETF, 2009. Accessed 2026-11-23.
- [RFC 2827: Network Ingress Filtering](https://www.rfc-editor.org/rfc/rfc2827) — IETF, 2000. Accessed 2026-11-23.
- [RFC 3882: Configuring BGP to Block Denial-of-Service Attacks](https://www.rfc-editor.org/rfc/rfc3882) — IETF, 2004. Accessed 2026-11-23.
- [RFC 4987: TCP SYN Flooding Attacks and Common Mitigations](https://www.rfc-editor.org/rfc/rfc4987) — IETF, 2007. Accessed 2026-11-23.
- [CISA: DDoS guidance and resources](https://www.cisa.gov/) — CISA, current. Accessed 2026-11-23.
- [Cisco IOS Security Configuration Guide](https://www.cisco.com/) — Cisco Systems, current. Accessed 2026-11-23.
