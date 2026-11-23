---
title: BGP Security Threats
aliases:
  - BGP Hijacking
  - Route Origin Validation
  - RPKI and BGP
tags:
  - network-security
  - bgp
  - routing
  - protocol-attack
type: attack-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# BGP Security Threats

> [!info]+ Key idea
>
> BGP routers choose paths based on information from peers, and classic BGP does not verify that an advertised prefix truly belongs to the advertiser. An attacker or a misconfigured router can announce a prefix they do not own, attract traffic, and black-hole or intercept it. RPKI-based route origin validation and session authentication address different parts of the problem.

## 1. Scope and background

Border Gateway Protocol (BGP, RFC 4271) is the routing protocol that connects autonomous systems (ASes) — networks under separate administrative control, such as an Internet service provider or a large organisation. Each AS announces the IP prefixes it can reach. Routers select paths using attributes such as AS_PATH length and local policy.

Security problems arise because BGP was designed among mutually trusting operators. It historically lacked:

- Verification that an AS is authorised to originate a prefix.
- Verification that the path in an UPDATE is the path the packets will actually take.
- Authentication and integrity protection on the session by default.

[[BGP]] in the fundamentals domain explains normal BGP operation; this note covers the threats and defences.

> [!warning+] Authorised use only
>
> Route announcements affect the Internet. Never advertise prefixes or manipulate routing on systems you do not control. Use a lab with private AS numbers (for example 65001 and 65002) and private address ranges, or a simulator.

## 2. BGP message structure

BGP messages are carried over TCP port 179. The following fields are from RFC 4271; no fields are invented.

| Message / field | Size | Meaning | Security relevance |
|---|---|---|---|
| Marker | 16 bytes | Synchronisation; all ones for unauthenticated messages | Used with authentication schemes |
| Length | 2 bytes | Total message length | Parsing |
| Type | 1 byte | 1 OPEN, 2 UPDATE, 3 NOTIFICATION, 4 KEEPALIVE | Identifies message purpose |
| OPEN: Version, My AS, Hold Time | 1, 2, 2 bytes | Session parameters | Peer identity and timer settings |
| OPEN: BGP Identifier | 4 bytes | Router ID | Used in peer validation |
| UPDATE: Withdrawn Routes | variable | Prefixes no longer reachable | Withdrawals can be abused to remove legitimate routes |
| UPDATE: Path Attributes | variable | ORIGIN, AS_PATH, NEXT_HOP, LOCAL_PREF, MED, communities | AS_PATH length influences path choice; NEXT_HOP can redirect traffic |
| UPDATE: NLRI | variable | Network Layer Reachability Information, the advertised prefixes | The prefix being claimed |
| NOTIFICATION: Error Code/Subcode | 1 byte each | Why a session was closed | Repeated errors reveal misconfiguration or attack |

BGP session establishment uses TCP, so TCP-level protections apply; see [[TCP-Attacks]] for RST injection risks and RFC 2385/RFC 5925 for authentication.

## 3. Main threats

### 3.1 Route hijack

A route hijack occurs when an AS announces a prefix it does not legitimately originate. If the false announcement is more specific (for example a /24 when the real announcement is a /23), routers prefer it because longest-prefix match wins, and traffic flows to the hijacker. The hijacker can then forward traffic (interception), drop it (black hole), or manipulate it.

A hijack can be accidental — a misconfigured router or an incorrect aggregate — or deliberate. Both have the same effect on routing.

### 3.2 Route leak

A route leak is the propagation of routing announcements beyond their intended scope, for example a customer advertising routes learned from one provider to another provider, causing traffic to transit an unintended network. Leaks congest links and can expose traffic to parties that should not see it. Unlike a hijack, the origin of the prefix is legitimate; the problem is the path.

### 3.3 Session attacks

Because BGP runs over TCP, an attacker who can spoof segments may reset a BGP session, causing route churn. TCP MD5 (RFC 2385) and TCP-AO (RFC 5925) authenticate segments. The Generalised TTL Security Mechanism (GTSM, RFC 5082) protects against off-path attacks by requiring packets to have a TTL of 255, which off-path senders cannot normally produce.

## 4. Hijack flow and calculation

```mermaid
flowchart TB
    O["Legitimate origin AS 64500<br/>announces 203.0.113.0/23"] --> R["Internet routing table<br/>prefers /23 path"]
    U["Legitimate users"] -->|"traffic to 203.0.113.5"| O
    X["Attacker AS 64510<br/>announces 203.0.113.0/24"] -->|"more specific prefix"| R
    R -->|"longest-prefix match"| X
    X -->|"option: forward traffic onward"| O
    X -->|"option: drop traffic"| DROP["Black hole"]
```

The diagram shows why specificity matters: both routes exist, but routers choose the /24 because it is a longer match. The attacker either forwards traffic to the real origin (making interception hard to notice) or drops it (causing an outage).

Illustrative calculation using documentation prefixes:

```text
Legitimate announcement: 203.0.113.0/23  (covers 203.0.113.0 - 203.0.113.255)
False announcement:     203.0.113.0/24  (covers 203.0.113.0 - 203.0.113.255)

For destinations in 203.0.113.0/24, the /24 is more specific,
so routers prefer the attacker's path even if its AS_PATH is longer.

AS_PATH manipulation: an attacker can also prepend fake AS numbers to make
a path look longer or shorter, influencing selection without changing the prefix.
```

Note: `203.0.113.0/24` is a documentation range (RFC 5737), used here as a safe illustrative value.

## 5. Normal versus abnormal flow

Normal BGP behaviour shows stable announcements from known origins, paths that change slowly, and session uptime measured in weeks or months. Abnormal behaviour includes:

- A new, more specific prefix appearing from an unexpected AS.
- A prefix origin changing to an AS that has no relationship with the address holder.
- Sudden path changes, route withdrawals, or a spike in UPDATE messages.
- Sessions flapping (repeatedly going down and up).
- Traffic arriving from unexpected peers or next hops.

## 6. Impact

- Traffic interception, enabling espionage or manipulation of unencrypted communications.
- Black holes and outages for the affected prefix.
- Route leaks that overload links and degrade service for unrelated networks.
- Loss of confidence in routing and, in severe cases, widespread Internet disruption.
- Misattribution: the victim's traffic appears to come from the hijacker's infrastructure.

## 7. Detection

- Route origin validation using RPKI: compare each received prefix's origin AS with a signed Route Origin Authorisation (ROA). Results are valid, invalid, or unknown.
- Monitoring services and route collectors that alert on new more-specific prefixes or origin changes.
- Router telemetry: UPDATE counts, session state changes, and unexpected next hops.
- Data-plane checks: latency changes, loss, or unexpected paths from looking glasses.
- GTSM and authentication failures in logs.

Illustrative validation summary:

```text
Prefix 203.0.113.0/24 received from AS 64510
ROA says 203.0.113.0/23 may be originated by AS 64500 only
Result: INVALID -> the more-specific /24 from 64510 should be rejected or deprioritised
```

## 8. Prevention and mitigation

- Deploy RPKI route origin validation (RFC 6811, RFC 6480) so invalid origins are rejected. This stops origin hijacks but not path manipulation by a legitimate origin.
- Filter prefixes at peering edges: accept only the prefixes a peer is authorised to announce, and reject bogons and your own prefixes from customers.
- Set maximum-prefix limits per peer to limit damage from leaks or misconfiguration.
- Authenticate BGP sessions with TCP-AO (RFC 5925) or, where unsupported, TCP MD5 (RFC 2385), and use GTSM (RFC 5082).
- Apply route leak protections such as checking AS_PATH for unexpected customer-provider relationships where supported.
- Monitor continuously and maintain a contact list for peer operators.

Illustrative Cisco IOS configuration for a lab router:

```cisco
router bgp 65001
 neighbor 192.168.56.2 remote-as 65002
 neighbor 192.168.56.2 password Lab-Only-Password-123
 neighbor 192.168.56.2 ttl-security hops 1
 neighbor 192.168.56.2 maximum-prefix 100 90
 !
ip prefix-list LAB-BOGONS seq 10 deny 10.0.0.0/8 le 32
ip prefix-list LAB-BOGONS seq 20 permit 0.0.0.0/0 le 32
router bgp 65001
 neighbor 192.168.56.2 prefix-list LAB-BOGONS in
```

Purpose: authenticate the session with a lab-only MD5 password, enable GTSM with `ttl-security hops 1`, cap received prefixes, and filter obviously invalid ranges on input. Privileges: privileged configuration mode. Warn: a TTL or prefix-list mismatch will prevent the session from coming up; take a backup and verify with `show ip bgp summary` and `show ip bgp neighbors`. Prefer TCP-AO where both platforms support it, because MD5 is considered legacy.

## 9. Engineering depth and current practice

RPKI origin validation is now widely deployed by large networks and effectively prevents the simplest hijacks — an AS announcing a prefix it does not own. It does not validate the AS_PATH, so a determined attacker who controls a legitimate origin can still manipulate paths; BGPsec (RFC 8205) was designed to address path validation but adoption is limited because of deployment and performance costs. Route leaks remain primarily an operational problem solved by filtering and peer cooperation. The practical lesson is that routing security is a shared responsibility: your own filters protect others from your mistakes, while RPKI validation protects you from theirs. Monitoring and fast response remain necessary because no standard fully prevents misconfiguration.

## 10. Related notes

- [[BGP]], [[Routing-Tables]], [[Default-Routes]] — fundamentals domain background.
- [[Routing-Protocol-Attacks]] — internal gateway protocol threats.
- [[TCP-Attacks]] — TCP session risks for BGP.
- [[IP-Spoofing]] — forged source addresses relevant to session attacks.
- [[Secure-Routing]] — planned Module 3 defence detail.

## References

- [RFC 4271: A Border Gateway Protocol 4 (BGP-4)](https://www.rfc-editor.org/rfc/rfc4271) — IETF, 2006. Accessed 2026-11-23.
- [RFC 6811: BGP Prefix Origin Validation](https://www.rfc-editor.org/rfc/rfc6811) — IETF, 2013. Accessed 2026-11-23.
- [RFC 6480: An Infrastructure to Support Secure Internet Routing](https://www.rfc-editor.org/rfc/rfc6480) — IETF, 2012. Accessed 2026-11-23.
- [RFC 5082: The Generalized TTL Security Mechanism (GTSM)](https://www.rfc-editor.org/rfc/rfc5082) — IETF, 2007. Accessed 2026-11-23.
- [RFC 5925: The TCP Authentication Option](https://www.rfc-editor.org/rfc/rfc5925) — IETF, 2010. Accessed 2026-11-23.
- [Cisco IOS Security Configuration Guide](https://www.cisco.com/) — Cisco Systems, current. Accessed 2026-11-23.
