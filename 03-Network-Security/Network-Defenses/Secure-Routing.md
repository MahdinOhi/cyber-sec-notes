---
title: Secure Routing
aliases:
  - Routing Security
  - BGP Security Controls
tags:
  - network-security
  - routing
  - bgp
  - rpki
type: defense-technique
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Secure Routing

> [!info]+ Key idea
>
> Secure routing protects the control plane that decides where packets go. It combines authenticated routing sessions, TTL-based protection, origin validation with RPKI, strict prefix filtering, and control-plane rate limiting so that an attacker cannot impersonate a peer or inject false routes.

## Why the routing control plane is a target

Routers exchange reachability information using protocols such as BGP and OSPF. If an attacker can inject a false route, traffic can be redirected for interception, black-holed for denial of service, or sent through a path that enables further attack. Routing attacks from Module 2 include [[BGP-Security-Threats]] and [[Routing-Protocol-Attacks]]; the defences here are the corresponding controls.

The threat model has several layers:

- An attacker on the peer link can spoof TCP packets to hijack or reset a BGP session.
- A misconfigured or malicious peer can advertise prefixes it does not own, causing a route leak or hijack.
- A remote attacker can flood the router's control plane with packets, starving the routing process of CPU.
- A compromised router can be used to announce false routes throughout the network.

No single control covers all of these. Authentication protects the session, RPKI protects the origin, prefix filtering protects the policy, and control-plane policing protects availability.

## Authenticating the routing session

BGP sessions run over TCP port 179. Without authentication, an attacker who can guess the TCP sequence numbers can inject packets into the session. Two mechanisms are used.

TCP MD5 (RFC 2385) appends an MD5 digest to the TCP segment, keyed by a shared secret. It was the traditional protection for BGP and is still widely deployed. Its weaknesses are significant: MD5 is cryptographically weak, the key is shared by all sessions using that password, and rekeying is disruptive because there is no key identifier to distinguish old from new keys.

TCP Authentication Option (TCP-AO, RFC 5925) replaces RFC 2385. It uses stronger keyed hashes such as HMAC-SHA-1 or HMAC-SHA-256, supports multiple keys with key identifiers, and allows clean rekeying with a `NextKeyID` field. TCP-AO is carried as a TCP option, not appended after the segment, which also makes it easier for middleboxes to handle.

| Field | Purpose |
|---|---|
| Kind | TCP option number 29 for TCP-AO |
| Length | Length of the option |
| KeyID | Identifies the key used for this segment |
| NextKeyID | Signals the key the sender is ready to switch to |
| MAC | Message authentication code over the segment and connection context |

The KeyID and NextKeyID fields are what make rekeying operationally practical: a peer can announce that it is ready to use a new key before actually switching, so both sides can change keys without dropping the session.

Illustrative Cisco IOS configuration for a lab eBGP peer:

```cisco
! Purpose: authenticate a lab BGP session (Cisco IOS 15.x)
router bgp 65001
 neighbor 10.0.0.2 remote-as 65002
 neighbor 10.0.0.2 password Lab-Only-Password-123
 neighbor 10.0.0.2 ttl-security hops 1
!
end
```

The `password` command enables TCP MD5; on platforms that support TCP-AO the equivalent is an AO key chain plus a `neighbor ... ao` command, and the exact syntax varies by release. Check `show running-config | section router bgp` and the vendor configuration guide rather than assuming command names. Verification is `show bgp ipv4 unicast neighbors 10.0.0.2`, which should show the session in Established state and the authentication setting.

> [!warning]+ Access-affecting configuration
>
> Enabling MD5 or TCP-AO on only one side of a BGP session brings the session down immediately, which can remove routes. Configure both peers in a maintenance window, keep console access, snapshot the configuration, and roll back by removing the authentication commands on both ends. Verify with `show bgp summary` and route counts.

## GTSM (TTL security)

RFC 5082 defines the Generalized TTL Security Mechanism, sometimes informally called TTL security. For a directly connected eBGP peer, the sender sets the IP TTL (or IPv6 hop limit) to 255. The receiver accepts packets only if the TTL is 255, or at least 255 minus an allowed hop count. A spoofed packet arriving from several hops away will have a lower TTL and be discarded before it reaches the routing process.

In the common single-hop case the allowed hop count is one, which is what `neighbor 10.0.0.2 ttl-security hops 1` implements in the configuration above. GTSM is cheap, stateless, and highly effective against remote spoofing, but it does not protect against an attacker who is directly on the link. It complements, rather than replaces, TCP-AO. Some internal checklists call this control "GTTL"; the standard name in RFC 5082 is GTSM.

## RPKI and origin validation

Resource Public Key Infrastructure (RPKI) binds IP address prefixes to the autonomous systems authorised to originate them. A network operator publishes a Route Origin Authorisation (ROA) in a repository. Validators fetch the repository data, verify the signatures, and produce a set of validated prefix-origin pairs. Routers fetch that set from a validator over the RPKI-to-Router protocol (RTR, RFC 6810) and use it to classify received routes (RFC 6811).

| Validation state | Meaning | Common policy |
|---|---|---|
| Valid | Prefix and origin AS match a ROA | Accept, may prefer |
| Invalid | Prefix matches a ROA but origin AS differs, or prefix is too specific | Reject |
| Not found | No ROA covers the prefix | Accept, possibly with lower preference |

```mermaid
flowchart TD
    A["Operator creates ROA<br/>prefix + allowed origin AS"] --> B["RPKI repository"]
    B --> C["Validator fetches and verifies certificates"]
    C --> D["Router fetches VRPs over RTR"]
    E["BGP route received from peer"] --> F{"Compare prefix and origin AS with VRPs"}
    F -->|"match"| G["Valid - accept"]
    F -->|"conflict"| H["Invalid - reject by policy"]
    F -->|"no covering ROA"| I["Not found - accept with lower local preference"]
    D --> F
```

The diagram shows the data flow from ROA creation to a routing decision. The router does not talk directly to the global repository; it consumes a validated set from a local validator. That means validator availability matters: if the RTR connection drops, the router eventually loses its validated set and validation states change. Monitor validator health and RTR session state.

A representative validator command:

```bash
# Purpose: show validated prefix-origin pairs from a lab RPKI validator (Ubuntu 24.04)
routinator vrps --format csv | head -5
```

Expected output (illustrative, Routinator 0.14) is CSV lines with ASN, prefix, max length, and TA, for example `AS65001,10.0.0.0/24,24,test-ta`. An empty result set means the validator has no data yet, which makes every route "not found" and silently disables the protection. Treat an empty set as an alarm condition.

On the router, `show bgp rpki summary` (syntax varies) shows validator connections and VRP counts, and `show bgp ipv4 unicast 10.0.0.0/24` shows the validation state of a specific route. Enforcement policy is implemented with route maps that set local preference for valid routes and drop invalid ones.

BGPsec (RFC 8205) goes further by cryptographically signing each AS in the path, so a receiver can verify that the entire AS path was authorised. Deployment remains limited because it requires every AS on the path to sign updates and routers to perform signature verification at scale. RPKI origin validation is the practical first step and is widely deployed; BGPsec is the longer-term path validation goal.

## Prefix filtering and route leaks

Origin validation does not stop a legitimate AS from announcing a prefix it learned from a neighbour, which is a route leak. Prefix filtering and AS-path policy remain necessary:

- Accept from a customer only prefixes they are authorised to announce, using an explicit prefix list.
- Announce to a provider only your own prefixes and those of your customers, never everything learned from another provider.
- Apply bogon filters so private and reserved ranges are never accepted from an external peer.
- Set a maximum prefix count per peer so an accidental full-table announcement from a small peer is rejected.
- Filter by AS path where policy permits, rejecting paths that include your own AS.

Illustrative IOS skeleton:

```cisco
! Purpose: basic ingress prefix filter for a lab eBGP peer (Cisco IOS 15.x)
ip prefix-list LAB-IN seq 10 permit 10.0.0.0/24
ip prefix-list LAB-IN seq 20 deny 0.0.0.0/0 le 32
!
router bgp 65001
 neighbor 10.0.0.2 prefix-list LAB-IN in
 neighbor 10.0.0.2 maximum-prefix 50
```

The prefix list permits one expected prefix and denies everything else. `maximum-prefix 50` tears down the session if the peer sends more than 50 prefixes, which protects memory but also creates an outage, so choose the limit from observed counts. Verification: `show ip prefix-list LAB-IN`, `show bgp ipv4 unicast neighbors 10.0.0.2 received-routes`, and logs for prefix-limit events.

> [!warning]+ Access-affecting configuration
>
> Applying a prefix list or maximum-prefix limit to a live peer can remove legitimate routes and isolate the network. Keep console access, snapshot the configuration, count received routes first with `show bgp ... received-routes`, and roll back by removing the filter from the neighbour.

## Control-plane protection

Routing protocols compete with data traffic for the router's CPU and memory. Control Plane Policing (CoPP) rate-limits traffic destined to the router itself, including BGP, OSPF, SSH, and ICMP. A typical policy permits known peer addresses at a high rate, rate-limits everything else, and drops the excess. ACLs should restrict TCP 179 to known peers, and logging should record drops.

Design rules:

- Permit management and routing peers explicitly before applying a general rate limit.
- Measure legitimate control-plane traffic before setting thresholds.
- Monitor drops after deployment; a limit that is too low causes session flaps.
- Apply the same protection to IPv4 and IPv6 control planes.

## Putting the controls together

The controls described here protect different parts of the system, so deployment order matters. A practical sequence is:

1. Establish a baseline: record existing sessions, received route counts, and current policies.
2. Secure the session with TCP MD5 or TCP-AO on both peers, during a maintenance window.
3. Add GTSM on single-hop eBGP peers.
4. Restrict peers to expected addresses with ACLs and add control-plane policing.
5. Deploy a validator, verify the VRP set is non-empty, and observe validation states without dropping anything.
6. Apply origin validation policy, beginning with lower local preference for invalid routes before rejecting them.
7. Apply prefix lists and maximum-prefix limits using the baseline counts.

| Control | Threat addressed | Failure mode if misapplied |
|---|---|---|
| TCP-AO or MD5 | Session spoofing and reset | Session down on one side only |
| GTSM | Remote spoofed packets | Legitimate multi-hop peer rejected |
| RPKI validation | Prefix hijack by wrong origin | Valid routes dropped if VRP data is stale |
| Prefix lists | Leaks and unexpected announcements | Legitimate prefixes filtered |
| Maximum-prefix | Route table exhaustion | Session torn down by a legitimate spike |
| CoPP | Control-plane denial of service | Session flaps from dropped hello packets |

Monitoring should include session state, received prefix counts, validation state distribution, VRP counts from each validator, and CoPP drop counters. A sudden change in any of these is a security signal as well as an availability signal. [[Network-Anomaly-Detection]] covers the broader detection approach.

## Validation state stability

RPKI validation is only as fresh as the validator's data. When a router loses its RTR connection, it keeps the last received VRP set for a period and then expires it. Once the set expires, routes that were "valid" become "not found", and a policy that treats "not found" less favourably will change path selection across the network. A validator that appears healthy but has an empty or stale repository produces the same effect silently.

Operators therefore monitor three things separately: validator process health, RTR session state on every router, and the count and age of VRPs. A sudden drop in the count of valid routes is an alarm, not a curiosity. ROA changes also take time to propagate through repository publication and validator refresh cycles, so a planned origin change must be staged: publish the new ROA first, wait for validators to refresh, and only then move the announcement to the new origin. Reversing that order creates a window in which the route is classified invalid and may be rejected by other networks.

## Detection and verification checklist

1. Confirm BGP sessions are authenticated on both peers and show Established.
2. Confirm GTSM is applied to single-hop eBGP peers.
3. Confirm validators are reachable over RTR and the VRP set is non-empty.
4. Confirm invalid routes are rejected and not-found routes are accepted by policy.
5. Confirm prefix lists match the documented authorisations.
6. Confirm CoPP does not drop legitimate peer traffic under normal load.

## References

- [RFC 2385: Protection of BGP Sessions via the TCP MD5 Signature Option](https://www.rfc-editor.org/rfc/rfc2385) — IETF, August 1998. Accessed 2026-11-24.
- [RFC 5925: The TCP Authentication Option](https://www.rfc-editor.org/rfc/rfc5925) — IETF, June 2010. Accessed 2026-11-24.
- [RFC 5082: The Generalized TTL Security Mechanism (GTSM)](https://www.rfc-editor.org/rfc/rfc5082) — IETF, December 2007. Accessed 2026-11-24.
- [RFC 6811: BGP Prefix Origin Validation](https://www.rfc-editor.org/rfc/rfc6811) — IETF, January 2013. Accessed 2026-11-24.
- [RFC 6810: The Resource Public Key Infrastructure (RPKI) to Router Protocol](https://www.rfc-editor.org/rfc/rfc6810) — IETF, January 2013. Accessed 2026-11-24.
- [RFC 6480: An Infrastructure to Support Secure Internet Routing](https://www.rfc-editor.org/rfc/rfc6480) — IETF, February 2012. Accessed 2026-11-24.
- [RFC 8205: BGPsec Protocol Specification](https://www.rfc-editor.org/rfc/rfc8205) — IETF, September 2017. Accessed 2026-11-24.
- [Cisco: BGP Configuration Guide, IOS 15.x](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/iproute_bgp/configuration/15-mt/irg-15-mt-book.html) — Cisco, IOS 15.x. Accessed 2026-11-24.
