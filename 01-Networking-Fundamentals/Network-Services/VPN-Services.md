---
title: VPN Services
aliases:
  - Virtual Private Networks
  - VPN Deployment
tags:
  - networking
  - network-services
  - vpn
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# VPN Services

A virtual private network (VPN) extends a private network across a public one. It lets devices communicate as if they were on the same local network, even when they are physically far apart, by encrypting traffic and tunneling it through an intermediary network.

> [!info]+ Key idea
>
> A VPN service creates encrypted tunnels between endpoints so that data crossing an untrusted network, usually the internet, remains private and appears to originate from the tunnel endpoint. The main deployment choices are site-to-site versus remote access, and full versus split tunneling.

## What a VPN Service Provides

At its core, a VPN gives three things:

- Confidentiality: data inside the tunnel is encrypted, so someone observing the public network cannot read it. The underlying cryptographic ideas are introduced in the cryptography domain of the vault, but only a high-level view is needed here.
- Integrity: the tunnel detects whether data was modified in transit.
- Authentication: the parties prove who they are, so a client does not connect to an impostor and a server does not accept an unauthorized client.

A VPN also changes the apparent origin of traffic. A remote worker's packets emerge from the VPN gateway, which can give them an internal address and let them reach resources that are not exposed to the internet. A consumer VPN can similarly make web traffic appear to come from the VPN provider's location.

> [!note]+ A VPN is not the same as HTTPS
>
> HTTPS protects a single application's connection to a website. A VPN protects all traffic from a device (or a whole network) and routes it through a tunnel. HTTPS helps even without a VPN; a VPN helps even with applications that do not use TLS. They solve different problems and are often used together.

## Tunneling Concepts

Tunneling means wrapping one protocol's packets inside another protocol's packets. The outer packet carries the inner packet across the public network; when it arrives, the wrapper is removed and the original packet continues toward its destination.

A simplified view:

```mermaid
flowchart LR
    A[Client] -->|encrypts original packet| T[VPN tunnel over internet]
    T -->|decrypts| G[VPN gateway]
    G -->|original packet| R[Internal resource]
```

The client places the original packet inside an encrypted tunnel, the tunnel crosses the internet, and the gateway decrypts and forwards the original packet toward the internal resource. Return traffic follows the reverse path.

Two important tunnel modes:

- Tunnel mode: the entire original IP packet, including its header, is encapsulated and encrypted. This is typical for network-to-network and remote-access VPNs, because it hides the original addresses.
- Transport mode: only the payload of the original packet is encrypted, leaving the original header visible. It is used for host-to-host communication where the endpoints themselves are the communicating machines.

Encryption and integrity are provided by symmetric algorithms and message authentication codes once the tunnel is established. Authentication of the parties commonly uses pre-shared keys, certificates, or username-and-password credentials combined with certificates. Key exchange establishes the temporary keys used for the session; the details belong in the cryptography domain.

## Site-to-Site and Remote Access

### Site-to-Site VPNs

A site-to-site VPN connects two fixed networks, such as a company's main office and a branch office. Routers or firewalls at each site establish a persistent tunnel, and devices at either site can reach devices at the other as if they were on one network.

Characteristics:

- The tunnel is between devices, not individual users.
- It is usually always on and carries all traffic between the sites.
- Common in branch-office connectivity and cloud connectivity.
- IPsec is the traditional choice, though other technologies are used.

### Remote Access VPNs

A remote-access VPN connects individual users to a private network from arbitrary locations. A laptop in a hotel or a home network runs VPN client software, authenticates to a gateway, and gains access to internal resources.

Characteristics:

- The tunnel is between a user device and a gateway.
- Users authenticate individually, often with multi-factor authentication integrated through the Identity and Access Management domain systems.
- The client software must handle changes in network, such as moving from Wi-Fi to mobile data.
- Common protocols include SSL/TLS VPNs, OpenVPN, WireGuard, and IPsec-based clients.

## Common VPN Protocols

### IPsec

IPsec (Internet Protocol Security) is a suite of protocols operating at the network layer. It can protect IP packets between hosts, between gateways, or between a host and a gateway. Its main components are AH (Authentication Header) and ESP (Encapsulating Security Payload), plus IKE (Internet Key Exchange) for negotiating keys.

Strengths: mature, widely supported in routers and firewalls, suitable for site-to-site links. Weaknesses: complex to configure, and traversal through NAT requires special handling, as described in [[Network-Address-Translation-Services]].

### OpenVPN

OpenVPN is an open-source VPN that typically uses TLS for authentication and key exchange and a custom protocol for carrying traffic. It can run over UDP (faster) or TCP (more likely to work through restrictive firewalls).

Strengths: flexible, well-established, supports many authentication methods. Weaknesses: it runs in user space, which can be slower than kernel-based alternatives, and configuration can be lengthy.

### WireGuard

WireGuard is a newer VPN protocol designed to be simple and fast. It uses modern cryptography, runs in the kernel on Linux and through efficient implementations elsewhere, and has a small codebase compared with older protocols.

Strengths: high performance, simple configuration, quick connection setup. Weaknesses: it is newer, and while widely adopted, some enterprise features such as complex authentication integrations may require additional tooling.

### SSL/TLS VPNs

SSL/TLS VPNs use the TLS protocol, the same foundation as [[HTTPS]], to carry VPN traffic. Some operate at the transport or network layer with a client; others provide application portal access through a browser, giving users access to specific internal web applications without a full network tunnel.

Strengths: works over familiar HTTPS ports, often easy for users, integrates with web authentication. Weaknesses: browser-based variants provide only application-level access, and the term is used loosely by vendors, so the actual architecture must be understood.

## Split Tunnel and Full Tunnel

This choice determines which traffic goes through the VPN.

### Full Tunnel

All traffic from the client is routed through the VPN gateway, including internet browsing. Internal resources and general web traffic both emerge from the gateway.

Benefits: strong central control, consistent security policy, and the client's real address is hidden from internet sites. Drawbacks: the gateway and its link can become a bottleneck, and latency increases for traffic that would not otherwise need the VPN.

### Split Tunnel

Only traffic destined for the private network goes through the VPN; general internet traffic goes directly from the client.

Benefits: better performance and less load on the gateway. Drawbacks: the client's traffic is subject to two different paths and policies, and the real client address is exposed to internet sites. Security teams often prefer full tunnels for managed devices, while organizations may allow split tunnels to reduce bandwidth costs.

```mermaid
flowchart TD
    C[Remote client] -->|private network traffic| V[VPN tunnel]
    V --> G[VPN gateway]
    G --> R[Internal resources]
    C -->|internet traffic direct in split tunnel| I[Public internet]
```

The diagram shows the two paths in a split-tunnel setup. Private traffic uses the tunnel; other traffic goes straight to the internet. In a full tunnel, the second path would also go through the gateway.

## Deployment Considerations

- Gateway capacity: bandwidth, encryption throughput, and concurrent session limits must match demand.
- Authentication: integrate with directory services and multi-factor authentication where possible. Credentials should not be shared.
- Address planning: the VPN address pool must not overlap with networks the client may need to reach locally or remotely. Overlapping subnets are a common cause of "connected but nothing works" problems.
- Firewall rules: the gateway needs appropriate ports open, and internal resources must permit traffic from the VPN pool. This interacts with NAT rules, discussed in [[Network-Address-Translation-Services]].
- DNS behavior: the VPN should push a DNS server configuration so internal names resolve correctly, connecting to [[DNS-Services]].
- Certificate lifecycle: if certificates are used, issuance, renewal, and revocation must be managed. An expired certificate causes an outage.
- Client management: keeping client software updated and configuration consistent is an operational task in its own right.

## Security Considerations

### Kill Switch

A kill switch is a client feature that blocks network traffic if the VPN tunnel drops unexpectedly. Without it, a client whose tunnel fails may silently continue sending traffic over the insecure local network, exposing data and real addresses. A kill switch should be tested, because an ineffective one gives false assurance.

### DNS Leaks

A DNS leak occurs when a client sends DNS queries outside the tunnel, typically to the local network's resolver, even though other traffic uses the VPN. This can reveal browsing activity and allow local networks to interfere with name resolution. Testing for leaks involves checking which resolver answers queries while the VPN is active. Proper VPN configuration pushes a resolver through the tunnel and, where supported, blocks queries to other resolvers.

### Trust in the Provider

A VPN provider sees a great deal about its users. Even when content is encrypted end to end by HTTPS, the provider can see connection destinations, timing, and volumes, and it controls the DNS resolver if one is pushed. With TLS-inspecting or poorly configured providers, more is exposed. Choosing a provider therefore means evaluating its logging policy, jurisdiction, security practices, and the transparency of its client software. For corporate VPNs, the organization is the operator, so the same analysis becomes an internal governance question.

> [!warning]+ A VPN is not anonymity
>
> A VPN hides traffic from the local network and changes the apparent source address, but it substitutes trust in the VPN operator for trust in the local network. Websites can still identify users through accounts, cookies, and browser fingerprinting. Combining a VPN with other privacy tools requires understanding what each layer does.

### Other Hardening

- Prefer modern protocols and strong cipher suites; disable legacy options.
- Protect the gateway's management interface and patch it regularly.
- Use multi-factor authentication for remote users.
- Log authentication events and connection metadata according to policy.
- Consider the effect of NAT traversal and ALGs on VPN traffic.

## Summary

A VPN service builds encrypted tunnels to carry private traffic over a public network, providing confidentiality, integrity, and authentication. Site-to-site VPNs connect fixed networks; remote-access VPNs connect individual users. IPsec, OpenVPN, WireGuard, and SSL/TLS VPNs are the common protocol families. Full and split tunnels trade control against performance, and safe deployment requires attention to authentication, address planning, DNS, kill switches, DNS leaks, and trust in the operator. The next note covers time synchronization, another service that many security mechanisms quietly depend on.

## References

- [RFC 4301: Security Architecture for the Internet Protocol](https://www.rfc-editor.org/rfc/rfc4301)
- [RFC 7296: Internet Key Exchange Protocol Version 2 (IKEv2)](https://www.rfc-editor.org/rfc/rfc7296)
- [WireGuard: Official documentation](https://www.wireguard.com/)
- [OpenVPN: Documentation](https://openvpn.net/community-resources/)
- [NIST SP 800-77 Rev. 1: Guide to IPsec VPNs](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-77r1.pdf)
