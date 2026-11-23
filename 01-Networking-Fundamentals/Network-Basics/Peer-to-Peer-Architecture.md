---
title: Peer-to-Peer Architecture
aliases:
  - P2P Architecture
  - Decentralized Network Architecture
tags:
  - networking
  - architecture
  - p2p
  - security
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Peer-to-Peer Architecture

> [!info]+ Key idea
>
> In a peer-to-peer (P2P) architecture, each participating device — called a peer — acts as both client and server. Resources are distributed across the peers rather than centralized in one machine, which improves resilience but complicates management and security.

[[Client-Server-Architecture]] described the centralized model. This note presents the decentralized alternative: peers that both request and provide resources. Understanding both patterns lets you recognize which one a real system uses and why.

## Peers as both client and server

In a P2P network, there is no fixed distinction between client and server. Every participating machine, called a peer or node, can request data from others and can supply data to others. When peer A downloads a file from peer B, A acts as a client for that exchange while B acts as a server. In another exchange, the roles reverse.

This symmetry is the defining property. It is the opposite of the client-server model, where roles are fixed and servers are dedicated. Because peers contribute resources, the total capacity of the system grows as more peers join — a property called scalability through participation.

```mermaid
flowchart LR
    A["Peer A"] <--> B["Peer B"]
    A <--> C["Peer C"]
    B <--> D["Peer D"]
    C <--> D
    C <--> A
```

Each two-way arrow represents a relationship where either peer may request or supply data. There is no central server in this picture.

## Decentralized resource sharing

The core idea is that peers share their own resources — files, bandwidth, or processing power — with the group. Instead of downloading one copy of a large file from a single server, a peer downloads different pieces from many other peers that already have them. Those peers, in turn, may be downloading other pieces. The network as a whole distributes the work.

This makes efficient use of resources that would otherwise sit idle, especially the upload bandwidth of ordinary users. It also removes the need for a powerful central server and its associated bandwidth costs.

## Examples

BitTorrent is the best-known example. A peer downloading a file divides it into small pieces and downloads different pieces from many other peers. Once a peer has a complete piece, it makes that piece available to others. People who have the whole file and continue sharing are called seeders; those still downloading are leechers. The swarm is the set of all peers sharing a particular file.

Early file-sharing systems such as Napster and Gnutella popularized P2P in the late 1990s and early 2000s. Napster actually used a central index (a hybrid design), while Gnutella was more fully decentralized. These systems are historically important but are associated with widespread copyright infringement; the technology itself is neutral and has legitimate uses.

Other examples include some peer-assisted content delivery systems, distributed computing projects that use idle machines, blockchain and cryptocurrency networks where peers maintain a shared ledger, and voice/video systems that connect participants directly.

## Bootstrap, trackers, and DHT

A new peer has a practical problem: how does it find other peers? Pure P2P networks still need some way to start.

Trackers. BitTorrent originally used central trackers — servers that keep a list of peers participating in each swarm. A new peer contacts the tracker, which returns a list of other peers to connect to. The tracker holds no file data, but it is a central point that can be shut down or censored.

Distributed Hash Tables (DHT). A DHT is a decentralized system that distributes the job of storing information about which peer has which data across the peers themselves. There is no central index. Protocols such as Kademlia let a peer locate others through a series of lookups. Modern BitTorrent clients use DHT to operate without trackers.

Bootstrap nodes. A peer needs an initial contact to join the DHT. These are well-known nodes provided by the software or learned from earlier sessions. This is a small seed of centralization in an otherwise distributed system.

> [!note+] Hybrid reality
>
> Many "P2P" systems are hybrids. They use central servers for discovery, authentication, or indexing while using peer-to-peer connections for the actual data transfer. This pragmatic mix trades some decentralization for reliability and findability.

## Advantages and limitations

Advantages:

- Resilience: there is no single central server whose failure stops the system.
- Scalability: more peers bring more capacity, so the system can handle growth well.
- Efficient use of distributed bandwidth and storage.
- Resistant to censorship or shutdown because no single point controls the network.

Limitations:

- Peers are unreliable: they join and leave at any time (called churn), which complicates consistency.
- Discovery can be slow, and bootstrapping still needs some initial contact.
- Performance varies with peers' connections and willingness to share.
- Management, updates, and enforcement are difficult without a central authority.
- Legal and ethical concerns arise when P2P is used to share copyrighted material without permission.

## Security risks

P2P networks have a distinct risk profile.

Malware distribution is a major concern. Because files come from untrusted peers, attackers have used P2P networks to spread infected files. There is no central authority vetting content.

Privacy exposure is common. Peers can often see the IP addresses of others in the swarm. Without care, a user's downloading activity can be observable. Encryption of the transport helps, but does not hide participation completely.

Poisoning and Sybil attacks. An attacker can inject fake or corrupted pieces (content poisoning), or create many fake identities (a Sybil attack) to influence the network, for example to map other peers or bias routing.

Free-riding. Some peers download without sharing, reducing the overall health of the network. Systems use incentives such as tit-for-tat to discourage this.

Evasion and legal risk. Because P2P can be hard to monitor and control, it is sometimes used for unauthorized activity. Organizations often block P2P traffic at the network edge because it consumes bandwidth and can bypass controls. Defensive measures include deep packet inspection, egress filtering, and policy enforcement.

> [!warning]+ Authorized use only
>
> This note describes P2P as an architectural pattern. Use these technologies only for legitimate purposes and content you have the right to share. The security techniques discussed are for understanding and defending networks, not for unauthorized activity.

## Where this leads

Compare with [[Client-Server-Architecture]] and read [[Network-Architectures]] for how these models influence real network design. [[Bandwidth-Throughput-Latency-and-Jitter]] explains why P2P's use of many uplinks can be efficient but also noisy.

## References

- [RFC 1122: Requirements for Internet Hosts — Communication Layers](https://www.rfc-editor.org/rfc/rfc1122)
- [BEP 3: The BitTorrent Protocol Specification](https://www.bittorrent.org/beps/bep_0003.html)
- [BEP 5: DHT Protocol](https://www.bittorrent.org/beps/bep_0005.html)
- [Maymounkov and Mazieres, Kademlia: A Peer-to-peer Information System Based on the XOR Metric](https://pdos.csail.mit.edu/~petar/papers/maymounkov-kademlia-lncs.pdf)
