---
title: VPN Technologies Compared
aliases:
  - VPN comparison
  - VPN types
  - Site-to-site and remote access VPNs
tags:
  - network-security
  - vpn
  - comparison
  - protocols
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# VPN Technologies Compared

> [!info]+ Key idea
>
> A virtual private network (VPN) creates an encrypted logical connection over an untrusted network, usually the internet. Several technologies do this in different ways and at different layers: IPsec, SSL/TLS-based VPNs, OpenVPN and WireGuard, MPLS, and dynamic multipoint designs. Choosing among them is a matter of layer, scale, and operational trade-offs.

> [!important]+ Where this note sits
>
> This is the comparison and decision note. Deep protocol mechanics live in [[IPsec]], [[WireGuard]], and [[OpenVPN]], and TLS foundations are in [[TLS]]. [[Network-Encryption]] covers the shared primitives and [[Secure-Remote-Administration]] covers administrative access.

---

## 1. What a VPN Does

Without a VPN, traffic from one private network to another crosses a public network in a form that anyone on the path can read and modify. A VPN fixes this by:

- Encapsulating traffic in an encrypted tunnel between endpoints.
- Authenticating the endpoints so traffic is accepted only from legitimate peers.
- Preserving private addressing, so hosts on separate sites can use private IP ranges and appear to be on one network.

The "virtual" part means the connection is logical, running over an existing physical network. The "private" part means the traffic inside is protected from outsiders.

Two broad uses:

- Site-to-site VPN. Connects two or more fixed networks, typically through dedicated gateway devices. All hosts in each site can communicate.
- Remote-access VPN. Connects individual users to a private network, usually with client software and user authentication.

---

## 2. The Main Technologies

### IPsec

IPsec operates at the network layer and protects IP packets. It uses AH and/or ESP ([[IPsec]]), with IKE for key management. It is the traditional choice for site-to-site VPNs and is supported by nearly all network vendors.

Strengths: transparent to applications, standards-based, mature, strong security with modern settings.
Weaknesses: complex configuration, NAT traversal needs care, firewall rules must permit specific protocols and ports.

### SSL/TLS VPNs

These use Transport Layer Security ([[TLS]]) as the transport, often over TCP 443 or through a browser. Two forms exist:

- SSL VPN portals give users access to specific applications through a web interface, often without a full client.
- Tunnel-mode SSL VPNs use a client to route traffic through a TLS tunnel; OpenVPN ([[OpenVPN]]) is a prominent example.

Strengths: works through most firewalls and proxies because it uses familiar HTTPS ports, simpler deployment for remote users, integrates with web authentication.
Weaknesses: runs at a higher layer so it may not protect all traffic transparently, depends on TLS configuration quality.

### WireGuard

WireGuard is a modern VPN protocol using a minimal codebase and the Noise protocol framework, with modern cryptography ([[WireGuard]]). It uses UDP and a simple public-key model.

Strengths: small and auditable code, fast, simple configuration, modern cryptography, built-in roaming.
Weaknesses: newer than IPsec, fewer vendor integrations, uses a specific key-management model that some compliance frameworks are still adapting to.

### MPLS

Multiprotocol Label Switching (MPLS) is not a cryptographic VPN in the usual sense. It is a carrier technique that forwards traffic using labels rather than IP lookups. An MPLS VPN separates customers' traffic using label separation and routing instances (VRFs, virtual routing and forwarding tables).

Strengths: high performance, traffic-engineering features, provider-managed quality of service.
Weaknesses: it is a trust-based service, not encryption by default; the provider can see traffic. It is a WAN technology rather than an internet VPN.

### DMVPN

Dynamic Multipoint VPN (DMVPN) is a Cisco design that combines generic routing encapsulation (GRE), IPsec, NHRP (Next Hop Resolution Protocol), and multipoint GRE to build scalable hub-and-spoke and spoke-to-spoke VPNs over IP. It is a design pattern built largely on IPsec rather than a separate cryptographic protocol.

Strengths: scales to many sites, supports direct spoke-to-spoke tunnels, reduces hub bandwidth.
Weaknesses: Cisco-centric, operationally complex, shares IPsec's configuration challenges.

---

## 3. Comparison Table

| Technology | Layer | Typical transport | Crypto basis | Common use | Complexity |
|---|---|---|---|---|---|
| IPsec | Network (3) | ESP (IP 50), UDP 500/4500 | AES, IKEv2, DH | Site-to-site, remote access | High |
| SSL/TLS VPN | Transport (4)/Session | TCP 443 or UDP | TLS 1.3 | Remote access | Medium |
| OpenVPN | Transport | UDP 1194 or TCP 443 | TLS + AES/ChaCha | Remote access, site-to-site | Medium |
| WireGuard | Network (3) | UDP 51820 | Noise, ChaCha20, Curve25519 | Both, modern deployments | Low |
| MPLS VPN | Layer 2/3 label switching | Provider network | Usually none (trust-based) | Carrier WAN | Provider-managed |
| DMVPN | Network design | GRE + IPsec | IPsec | Large hub-and-spoke | High |

> [!note]+ Layer is a design choice
>
> Lower-layer VPNs (IPsec, WireGuard) protect all applications invisibly. Higher-layer ones (SSL VPNs) are easier to reach through firewalls and integrate with user authentication. The right choice depends on whether you need transparent network extension or controlled application access.

---

## 4. MPLS Is Not Encryption

This is a frequent misconception. MPLS separates traffic by labels and virtual routing tables, so one customer's packets do not mix with another's. But unless the provider adds encryption, the traffic is not confidential from the provider or from someone with access to the provider's network.

```mermaid
flowchart LR
    S1["Site A"] -->|"IPsec / WireGuard tunnel<br/>encrypted end-to-end"| P["Public internet"]
    P --> S2["Site B"]
    S1 -.->|"MPLS: labelled, separated,<br/>but not necessarily encrypted"| M["Provider MPLS cloud"]
    M -.-> S2
```

The diagram contrasts an encrypted internet tunnel with an MPLS path. MPLS offers separation and service guarantees, not the same confidentiality as cryptography. For sensitive traffic over a provider network, encryption is often layered on top.

---

## 5. Choosing a Technology

Decision factors:

- Scope. Need all traffic between two offices? IPsec or WireGuard. Need web-based access to one application? SSL VPN portal.
- Firewall environment. Restrictive firewalls that allow only HTTPS favour TLS-based VPNs on TCP 443.
- Scale. Many sites favour DMVPN or a hub-and-spoke design; a small number of sites can use simple tunnels.
- Performance. WireGuard and IPsec with hardware acceleration are fast; high-throughput backbone links may use MPLS.
- Operations. Prefer the simplest technology the team can operate securely. WireGuard's simplicity is a real advantage; a misconfigured complex IPsec deployment is a security risk.
- Compliance. Some frameworks have specific requirements or established guidance for IPsec; check before choosing a newer protocol.

> [!tip]+ Layering
>
> VPNs are one control among many. They protect data in transit but do not replace firewalls, access control, or monitoring. [[Network-Defense-in-Depth]] explains why multiple controls are needed.

---

## 6. Security Considerations

Across all VPN technologies, the same principles apply:

- Strong authentication of peers, using certificates or robust keys.
- Modern encryption with AEAD ciphers and forward secrecy.
- Proper key management: rotation, revocation, and secure storage.
- Split tunnelling decisions. Full tunnelling sends all traffic through the VPN; split tunnelling sends only selected traffic, reducing load but allowing the user's other traffic to bypass corporate controls.
- Monitoring. VPN gateways are high-value targets; log authentication and configuration changes and alert on anomalies ([[Network-Security-Monitoring]]).
- Patch management. VPN concentrators are internet-facing and must be kept current.

> [!warning]+ Configuration is the weak point
>
> VPN technologies use sound cryptography, but implementations fail through weak pre-shared keys, disabled certificate validation, outdated firmware, and overly permissive policies. The individual protocol notes detail these pitfalls.

---

## References

- Kent, S. and Seo, K. *RFC 4301: Security Architecture for the Internet Protocol*. IETF, December 2005. https://www.rfc-editor.org/rfc/rfc4301. Accessed 2026-11-23.
- Donenfeld, J. A. *WireGuard: Next Generation Kernel Network Tunnel*. NDSS Symposium, 2017. https://www.wireguard.com/papers/wireguard.pdf. Accessed 2026-11-23.
- OpenVPN Inc. *OpenVPN Documentation*. OpenVPN, current. https://openvpn.net/community-resources/. Accessed 2026-11-23.
- Cisco Systems. *DMVPN Configuration and Design Guide*. Cisco, current. https://www.cisco.com/c/en/us/products/security/dmvpn/index.html. Accessed 2026-11-23.
- IETF. *RFC 3031: Multiprotocol Label Switching Architecture*. IETF, January 2001. https://www.rfc-editor.org/rfc/rfc3031. Accessed 2026-11-23.
- Rescorla, E. *RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3*. IETF, August 2018. https://www.rfc-editor.org/rfc/rfc8446. Accessed 2026-11-23.
