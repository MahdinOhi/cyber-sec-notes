---
title: Firewall Fundamentals
aliases:
  - Firewall Basics
  - Firewall Concepts
tags:
  - network-security
  - firewalls
  - filtering
  - fundamentals
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Firewall Fundamentals

> [!info]+ Key idea
>
> A firewall controls traffic between networks by comparing packets against a policy and allowing, dropping, or logging them. Firewalls come in several types, from simple packet filters to application-aware systems, and every type has strengths and blind spots.

## What a firewall is

A firewall is a device or program that enforces a network policy by examining traffic crossing a boundary. It can be a dedicated appliance, a router with access control lists, a piece of software on a host, or a virtual function in a cloud. The common idea is a policy: a set of rules that say which traffic is permitted and which is not.

The term comes from building construction, where a firewall is a barrier that stops fire spreading between parts of a building. In networking it stops unwanted traffic spreading between zones. NIST SP 800-41 Rev. 1 defines a firewall as a device or application that monitors and controls incoming and outgoing network traffic based on predetermined security rules, establishing a barrier between a trusted and an untrusted network.

Historically, firewalls evolved in stages:

- First generation: packet filters, which examined addresses and ports in each packet independently.
- Second generation: stateful firewalls, which tracked connections and made decisions based on connection state.
- Third generation: application-layer firewalls and proxies, which understood specific protocols.
- Current: next-generation firewalls combining application awareness, intrusion prevention, and identity.

## Where firewalls sit

A firewall can be placed at the internet edge, between internal zones, in front of a data centre, or on an individual host. Placement determines what traffic it sees. A firewall at the edge cannot filter traffic between two hosts on the same internal segment; that requires a firewall or ACL inside, or host-based filtering.

The most useful mental model is that a firewall sits at a trust boundary, as described in [[Security-Zone-Design]]. Traffic crossing the boundary is compared with policy. Traffic that stays inside a zone is not seen by that firewall.

## How a firewall processes a packet

Whatever the product, the basic processing path is similar.

```mermaid
flowchart TD
    A["Packet arrives on an interface"] --> B["Identify interface and direction"]
    B --> C{"Applies to this firewall?"}
    C -->|"no"| Z["Forward or ignore by routing"]
    C -->|"yes"| D["Apply destination NAT if configured"]
    D --> E["Look up connection state entry"]
    E --> F{"Rules evaluated top-down"}
    F -->|"first match: allow"| G["Update state table, forward"]
    F -->|"first match: deny"| H["Drop and log"]
    F -->|"no match"| I["Implicit default action<br/>usually deny"]
    I --> H
    G --> J["Source NAT / routing decision"]
```

The important steps are these. The firewall first knows the arriving interface and direction, because policy is usually written per interface or zone. Destination NAT, if used, may rewrite the destination before filtering, which is why rules must match the translated address (see [[NAT-and-Firewall-Interaction]]). State lookup lets a stateful device recognise a packet as part of an existing connection. Rules are then evaluated in order, with the first matching rule deciding the fate; if nothing matches, an implicit default action applies, usually deny. Finally, source NAT and routing decide where the packet goes.

Understanding this sequence explains most firewall problems. A rule that looks correct in a configuration file may never match because NAT changed the address, because it appears after a broader rule, or because the traffic arrives on a different interface than expected.

## The main types of firewall

| Type | Examines | Strength | Weakness |
|---|---|---|---|
| Packet filtering ([[Packet-Filtering]]) | IP addresses, ports, protocol per packet | Fast, simple | No connection awareness; easily fooled by spoofing |
| Stateless filtering ([[Stateless-Filtering]]) | Same, without state tracking | Predictable, low memory | Must explicitly allow return traffic |
| Stateful inspection ([[Stateful-Inspection]]) | Connections and state | Blocks unsolicited traffic automatically | State table can be exhausted |
| Application-layer ([[Application-Layer-Firewalls]]) | Protocol content | Understands applications | Slower, needs protocol support |
| NGFW ([[Next-Generation-Firewalls]]) | Application, user, content | Rich control and inspection | Complex, expensive |
| WAF ([[Web-Application-Firewalls]]) | HTTP requests | Stops web attacks | Only protects web applications |

Packet filtering and stateful inspection are the foundations; the other types build on them. A next-generation firewall still evaluates addresses and ports before it does application identification.

## What a firewall can and cannot do

A firewall can:

- permit or deny traffic based on header fields, state, application, or user;
- separate zones and enforce a default-deny posture;
- hide internal addresses with [[NAT]];
- log traffic for audit and investigation;
- limit some denial-of-service effects with rate rules.

A firewall cannot:

- stop an attacker using legitimate credentials on legitimate ports;
- repair an unpatched service that is allowed through;
- inspect encrypted payloads unless it terminates or sees decryption;
- protect hosts that never send traffic through it;
- replace monitoring, patching, or good authentication.

This is why NIST presents firewalls as one component of a broader security policy, alongside [[Network-Defense-in-Depth]].

## Policy concepts

A firewall policy is a set of rules describing allowed traffic. Two design philosophies exist.

- Default allow: permit everything unless explicitly denied. This is convenient but unsafe, because new services and new vulnerabilities are allowed by default.
- Default deny: deny everything unless explicitly permitted. This is the recommended posture, because the permitted set is visible and reviewable.

Most real policies are mostly default deny with a small allowlist and a few explicit deny rules for logging or to override a broad allow. Explicit deny rules are useful because they generate clear log entries, while an implicit deny often does not.

Rules have fields such as source, destination, protocol, port, action, and direction. Evaluation is top-down: the first matching rule wins. [[Firewall-Rule-Ordering]] covers this in detail, including the common mistake of placing a broad allow above a specific deny.

## A first practical example

On Ubuntu 24.04, UFW is a friendly front end for iptables or nftables. A minimal host policy is:

```bash
# Purpose: establish a default-deny host policy with SSH (Ubuntu 24.04)
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow from 192.168.56.0/24 to any port 22 proto tcp comment 'lab SSH'
sudo ufw enable
sudo ufw status verbose
```

Explanation: the defaults set the posture, the third rule permits SSH only from the management subnet, and `ufw enable` activates the policy. `ufw status verbose` shows numbered rules and defaults. Without the SSH rule, enabling UFW over a remote session disconnects you.

> [!warning]+ Access-affecting rule set
>
> Always allow your current management path before enabling a firewall policy. Keep console access or a VM snapshot, and remember the rollback `sudo ufw disable`. Never test this on a machine you can only reach remotely without a console.

Test the policy with a permitted and a denied flow:

```bash
# Purpose: verify the UFW policy from lab hosts
# From the management VM (192.168.56.x):
ssh labuser@<lab-host-ip>
# From a host outside the allowed subnet:
nc -vz -w 3 <lab-host-ip> 22
```

The first should succeed, the second should fail or time out. Check `sudo ufw status numbered` and system logs for denied attempts.

## State and the implicit deny

Two concepts recur in every firewall note. State means the device remembers connections, so it can allow replies automatically. Implicit deny means traffic that matches no rule is dropped. Stateful inspection combines them: a connection begins with a NEW packet that must match an allow rule; subsequent packets match the state entry and are allowed without re-evaluating the whole rule set. This is the subject of [[Stateful-Inspection]].

## Types by deployment

Firewalls are also classified by where they run.

- Network-based firewalls ([[Network-Based-Firewalls]]) protect many hosts at a network boundary.
- Host-based firewalls ([[Host-Based-Firewalls]]) protect a single machine and travel with it.
- Web application firewalls protect HTTP services specifically.

Using both network and host firewalls is an example of layering: an attacker who bypasses one still meets the other.

## Verification and limitations checklist

1. Identify which interface and direction the traffic uses.
2. Determine whether NAT changes the address before filtering.
3. List the rules in evaluation order and find the first match.
4. Confirm the state table has an entry for allowed connections.
5. Generate test traffic from a host you control and check counters and logs.
6. Confirm that unmatched traffic hits the default deny.

## References

- [NIST SP 800-41 Rev. 1: Guidelines on Firewalls and Firewall Policy](https://doi.org/10.6028/NIST.SP.800-41r1) — NIST, September 2009. Accessed 2026-11-23.
- [RFC 791: Internet Protocol](https://www.rfc-editor.org/rfc/rfc791) — IETF, September 1981. Accessed 2026-11-23.
- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793) — IETF, September 1981. Accessed 2026-11-23.
- [Ubuntu Server Guide: Firewall](https://documentation.ubuntu.com/server/how-to/security/firewall/) — Canonical, current. Accessed 2026-11-23.
- [nftables Wiki: Main Page](https://wiki.nftables.org/wiki-nftables/index.php/Main_Page) — nftables project, current. Accessed 2026-11-23.
- [pfSense Documentation: Firewall](https://docs.netgate.com/pfsense/en/latest/firewall/) — Netgate, current. Accessed 2026-11-23.
