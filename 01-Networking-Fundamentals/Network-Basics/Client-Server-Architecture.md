---
title: Client-Server Architecture
aliases:
  - Client Server Model
  - Centralized Network Architecture
tags:
  - networking
  - architecture
  - services
  - security
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Client-Server Architecture

> [!info]+ Key idea
>
> In the client-server model, dedicated server machines provide resources and clients request them. Roles are asymmetric: the server waits and serves, the client asks and consumes. This centralization simplifies management and security but creates a dependence on the server.

[[Network-Devices]] introduced servers as host devices. This note develops the client-server model as an architectural pattern, with its request-response rhythm, examples, strengths, limits, scaling options, and security implications. The alternative pattern is [[Peer-to-Peer-Architecture]].

## Roles and the request-response model

In a client-server architecture, software is divided into two roles.

A client is a program or device that initiates a conversation by sending a request. It typically runs on a user's machine — a browser, an email app, or a file-transfer client.

A server is a program or device that listens for requests, processes them, and returns a response. It usually runs on a more powerful, continuously available machine. The term "server" can mean either the hardware or the software providing the service.

The interaction is a request-response cycle:

1. The server listens on a known address and port for incoming requests.
2. The client opens a connection and sends a request describing what it wants.
3. The server processes the request, often consulting a database or file system.
4. The server returns a response containing the result or an error.
5. The connection may stay open for more requests or close.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: Request (e.g., GET /page)
    S->>S: Process request, read data
    S->>C: Response (page content or error)
```

This model is the foundation of most internet services. When you browse a website, your browser is the client and the web server is the server. The layering and protocols that carry the request are covered in Module 02 and Module 03.

## Servers as centralized resources

The defining feature of the model is centralization. One server holds the data or capability, and many clients draw from it. This has practical benefits:

- A single copy of a file or application serves everyone, avoiding duplication.
- Updates and backups happen in one place.
- Access control is centralized: the server decides who may read or change data.
- The server can enforce consistency, for example by ensuring two users cannot edit the same record at the same time.

Centralization also makes the server a single point of administration and, potentially, a single point of failure.

## Common examples

Web services. A browser requests web pages from a web server using HTTP or HTTPS. Static content and dynamic applications both follow the pattern.

DNS. A client asks a DNS server to translate a hostname into an IP address. The resolver may in turn query other DNS servers, each acting as a client to the next.

DHCP. A device joining a network asks a DHCP server for an IP address, a subnet mask, a default gateway, and DNS server addresses.

File services. Clients read and write files stored on a central file server using protocols such as SMB (Server Message Block) or NFS (Network File System).

Email. Mail clients fetch or send messages through mail servers using protocols such as IMAP, POP3, and SMTP.

Database services. Applications send queries to a database server, which manages data storage, consistency, and access control.

> [!note]+ One machine, many roles
>
> A single physical server can run many services at once — web, DNS, and DHCP, for example. Each service is a separate software process listening on its own port. Ports and sockets are explained in Module 05 in [[Ports-and-Port-Numbers]] and [[TCP-and-UDP-Sockets]].

## Advantages and limitations

Advantages:

- Centralized management, updates, backups, and monitoring.
- Strong, consistent access control and auditing.
- Data consistency is easier to maintain.
- Clients can be simple and inexpensive, because the heavy work happens on the server.

Limitations:

- The server is a single point of failure unless redundancy is added.
- Capacity is finite; many clients at once can overload it.
- The server and its network link can become a bottleneck.
- Centralization concentrates risk: a compromised server can expose all the data it holds.
- Clients depend on network connectivity to the server; offline operation is limited.

## Scaling a client-server system

When demand grows, several strategies are used:

- Vertical scaling adds more power — CPU, memory, storage — to the existing server. It is simple but has a ceiling.
- Horizontal scaling adds more servers. A load balancer distributes client requests across them so no single machine is overwhelmed. See [[Load-Balancers]].
- Caching stores frequently requested data closer to clients, reducing server work. Content delivery networks (CDNs) are a large-scale form of this.
- Replication keeps copies of data on multiple servers for availability and faster local access.
- Clustering groups servers so they appear as one system and can take over for each other on failure.

These patterns are central to modern web architecture and reappear in the web-security domain.

## Security implications

The client-server model concentrates both the opportunity and the risk.

On the server side, the server is a high-value target. Hardening includes removing unnecessary services, applying patches, using least-privilege accounts, encrypting data in transit with TLS, and logging access. Because servers are reachable by many clients, they must validate all input: vulnerabilities such as injection flaws arise when a server trusts client-supplied data.

On the client side, clients can be compromised and used to attack the server or other clients. A botnet of infected clients can overwhelm a server with a denial-of-service attack. This is why rate limiting and authentication matter.

The channel between them matters too. Without encryption, a response can be intercepted or modified in transit. Certificates and TLS address this; they are explored in the cryptography domain.

Finally, centralization aids defenders. A single server produces logs of who requested what, which is invaluable for detection and investigation. Distributed architectures make that visibility harder — one reason the choice of architecture affects security operations.

## Where this leads

Read [[Peer-to-Peer-Architecture]] for the decentralized alternative. [[Network-Architectures]] shows how client-server thinking maps onto hierarchical network design, and Module 05 explains the services that use this model.

## References

- [RFC 1122: Requirements for Internet Hosts — Communication Layers](https://www.rfc-editor.org/rfc/rfc1122)
- [RFC 2616: Hypertext Transfer Protocol — HTTP/1.1](https://www.rfc-editor.org/rfc/rfc2616) (superseded by RFC 9110)
- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
- [RFC 2131: Dynamic Host Configuration Protocol](https://www.rfc-editor.org/rfc/rfc2131)
