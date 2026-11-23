---
title: DNS Services
aliases:
  - DNS Service Deployment
  - Name Server Services
tags:
  - networking
  - network-services
  - dns
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# DNS Services

The Domain Name System protocol in [[DNS]] explains how a query is formatted and how resolution works step by step. This note looks at DNS as a service: the different jobs DNS servers perform, how organizations deploy them, how zones are configured, and how the service is hardened and troubleshot.

> [!info]+ Key idea
>
> "DNS server" is not one job. A recursive resolver answers clients by doing the legwork of resolution, while an authoritative server holds the records for a zone. Most organizations run both roles, often split across internal and external views, and the security posture depends on how those roles are exposed.

## Server Roles

DNS software can take on several distinct roles. A single machine may perform more than one, but keeping the roles clear is essential for design and troubleshooting.

### Recursive Resolver

A recursive resolver (often just called a resolver or caching server) accepts questions from clients and does the work of finding the answer. If it does not know the answer from cache, it queries other servers starting at the root, then the top-level domain servers, then the authoritative servers, until it obtains a final answer, which it caches for a time.

Your internet service provider runs resolvers for its customers. So do public providers such as Cloudflare (1.1.1.1) and Google (8.8.8.8). Inside a company, an internal resolver answers queries from company devices and forwards or recurses as needed.

The resolver is the role most often exposed to abuse. A resolver that answers recursive queries from any source on the internet is called an open resolver, and it can be used to amplify denial-of-service traffic. This is covered in [[Common-Network-Service-Misconfigurations]].

### Authoritative Server

An authoritative server holds the actual records for one or more zones (a zone is a portion of the DNS namespace managed as a single unit). When asked about a name in its zone, it answers from its database. It does not need to query anyone else, and it does not recurse for unrelated names.

There are two common authoritative roles:

- Primary (master): the server where the zone file is edited and maintained. Changes are made here.
- Secondary (slave): a server that copies the zone from the primary through a zone transfer. Secondaries provide redundancy and distribute query load.

Zone transfers use TCP and are a service-level concern: an unrestricted zone transfer can leak the entire internal name map, so transfers should be limited to authorized secondary servers.

### Caching Forwarder

A forwarder is a resolver that passes queries to another resolver instead of walking the hierarchy itself. An enterprise often runs internal forwarders that cache results locally and send external queries to an upstream provider. This reduces external bandwidth, speeds up repeated lookups, and gives the organization a single point where it can apply filtering and logging.

> [!note]+ Roles versus software
>
> Popular DNS software such as BIND, Unbound, Knot DNS, and Microsoft DNS can perform several roles. What matters is the configuration: the same program can be a resolver, an authoritative server, or both. Good practice often separates the roles onto different machines or views, because the access rules for each are different.

## Deployment Patterns

### Enterprise DNS

A typical enterprise runs internal DNS for its own devices. The network's DHCP service hands out the address of the internal resolver to clients, as described in [[DHCP-Services]]. That resolver handles internal names (such as `fileserver.corp.example`) and forwards external names to an upstream resolver or resolves them directly.

Internal DNS is closely tied to identity and discovery. Active Directory, for example, depends heavily on DNS to locate domain controllers through SRV records. If internal DNS fails, login and many other functions break even though the internet may still appear reachable by IP.

### Split-Horizon DNS

Split-horizon (also called split-view) DNS serves different answers depending on who asks. An external client querying `www.example.com` receives the public web server address. An internal client asking the same name receives a private address pointing to an internal server.

This is implemented by maintaining separate zone views with rules that match the source address of the query. It is useful for keeping internal structure private and for letting internal users reach internal copies of services. The risk is complexity: a misordered view rule can leak internal records to outsiders, so view matching must be tested carefully.

### Caching Forwarders and Redundancy

Enterprises usually deploy at least two resolvers for redundancy, because almost every application depends on name resolution. Clients are given both addresses through DHCP. If one fails, the other continues answering.

Redundancy also matters for authoritative service. A domain should have at least two authoritative name servers, ideally in different networks or geographic locations. Registries require multiple name servers for a domain, and losing all of them makes the domain unreachable by name.

### Anycast

Large DNS providers use anycast (a routing technique where the same IP address is announced from many locations) to distribute queries to the nearest server. Anycast improves resilience and reduces latency, and it also helps absorb denial-of-service traffic by spreading it across sites. This is a deployment pattern built on routing, not a change to the DNS protocol.

## Zone Files and Records at a Service Level

Zone data is stored in text files called zone files (or in a database for some servers). The administrator edits these files to define the names in a zone.

A simplified zone file looks like this:

```text
$TTL 3600
@   IN SOA  ns1.example.com. admin.example.com. (
        2026112301 ; serial
        7200       ; refresh
        3600       ; retry
        1209600    ; expire
        3600 )     ; negative cache TTL

@       IN NS     ns1.example.com.
@       IN NS     ns2.example.com.
ns1     IN A      192.0.2.10
ns2     IN A      192.0.2.11
www     IN A      192.0.2.80
mail    IN A      192.0.2.25
@       IN MX 10  mail.example.com.
```

Key parts to understand at the service level:

- `$TTL` sets the default time to live (how long other servers may cache these records, in seconds).
- The SOA (start of authority) record identifies the primary server and an administrative contact, and includes a serial number plus timing values.
- The serial number must be increased whenever the zone changes. Secondary servers compare serials to know when to pull a new copy. Forgetting to increment it is a classic operational mistake.
- NS records list the authoritative servers for the zone.
- A records map a name to an IPv4 address; AAAA records map a name to IPv6.
- MX records route email for the domain, with a preference number.
- CNAME records alias one name to another.
- SRV records advertise service locations and are used by protocols such as SIP and by directory services.
- TXT records carry arbitrary text and are used for verification and email security policies such as SPF and DKIM.

Record formats and the resolution algorithm belong in [[DNS]]. The service-level concern is that records are configuration data: they must be accurate, their TTLs must be chosen deliberately, and changes must be replicated to all authoritative servers.

> [!tip]+ TTL planning
>
> A long TTL reduces query load but makes changes slow to propagate, because caches keep the old value. A short TTL makes changes fast but increases load. A common practice is to lower the TTL shortly before a planned migration, make the change, then raise it again afterward.

## Redirection and Failover Use Cases

DNS is often used as a traffic-management tool because it can return different addresses for the same name.

- Load distribution: a name can have multiple A records, and resolvers cycle through them, spreading clients across several servers. This is simple but coarse, because it does not account for server health.
- Geographic routing: authoritative servers can return different addresses based on the resolver's location, directing users to a nearby site.
- Failover: if a primary site fails, the DNS records can be changed to point at a backup site. The speed of failover is limited by TTL values and by how quickly caches expire.
- Redirection during maintenance: changing a record can move users to a holding page while work is performed.

Dedicated load balancers, described in [[Load-Balancers]], provide finer-grained control and health checks. DNS-based redirection is often used in combination with them, for example to route users to the nearest data center where a load balancer then distributes the load.

## DNS Service Hardening

### Restrict Recursion

A resolver should answer recursive queries only from authorized clients. On a public authoritative server, recursion should be disabled entirely. This single setting prevents the server from being used as an open resolver for amplification attacks.

### Rate Limiting

Response rate limiting (RRL) caps the number of responses a server sends to a source, reducing its usefulness as a DDoS amplifier. It is especially relevant for authoritative servers reachable from the internet.

### DNSSEC

DNSSEC (DNS Security Extensions) adds cryptographic signatures to DNS records, allowing a resolver to verify that answers are authentic and were not modified in transit. It is defined across RFC 4033, 4034, and 4035.

At the service level, DNSSEC involves:

- Signing zones with keys and publishing the signed records.
- A chain of trust from the root down through signed delegations.
- Validating resolvers that check signatures before trusting answers.

DNSSEC provides integrity and authentication, not confidentiality; DNS queries and answers are still visible on the wire. It also adds operational complexity, particularly around key rollover, so it must be deployed carefully.

### Response Policy Zones

A Response Policy Zone (RPZ) is a mechanism where a resolver consults a special zone to rewrite or block answers. Organizations use it to prevent clients from resolving known malicious domains, a form of DNS-level filtering. It turns the resolver into a policy enforcement point.

### Access Control and Logging

Authoritative servers should restrict zone transfers to known secondaries. Management interfaces should be locked down and authenticated. Query logging, where appropriate, supports investigation, though it raises privacy considerations and must be handled according to policy.

> [!warning]+ DNS is a high-value target
>
> Because nearly every network action begins with a name lookup, compromising or disabling DNS is powerful. Attacks include cache poisoning, DNS hijacking, tunneling of data through DNS queries, and volumetric attacks against DNS servers. Defenses must combine hardening of the service with monitoring of query patterns.

## Common Failures

- Wrong serial number: secondary servers never pick up zone changes, so they keep serving stale data.
- Syntax errors in a zone file: the server may refuse to load the zone or drop records, causing partial resolution failures.
- Exposed recursion: the server becomes an open resolver and contributes to amplification attacks.
- Misordered views: split-horizon rules leak internal answers to external clients or serve the wrong view to internal users.
- TTL mistakes: a very long TTL prevents a needed change from taking effect for hours or days.
- Single resolver: if the only internal DNS server fails, name resolution stops across the organization even though IP connectivity remains.
- Missing glue records: if the name servers for a zone are inside the zone itself and their addresses are not provided as glue at the parent, resolution can fail.
- Firewall rules blocking UDP 53 or, for large responses and transfers, TCP 53.

Troubleshooting usually starts with checking whether the failure is in resolution (the resolver cannot find the answer) or in authority (the authoritative server is returning a wrong or stale answer). Tools such as `dig` let you query a specific server directly and inspect the response, which isolates which role is at fault.

## Summary

DNS as a service separates into recursive resolvers, authoritative servers, and forwarders, each with different jobs and exposure. Enterprises deploy internal resolvers, often with split-horizon views and redundancy, and use zone files as configuration data. DNS also enables redirection and failover, though TTLs limit how fast changes propagate. Hardening means restricting recursion, rate limiting, DNSSEC validation, careful zone-transfer control, and monitoring. The next note applies the same service-level lens to DHCP.

## References

- [RFC 1034: Domain Names - Concepts and Facilities](https://www.rfc-editor.org/rfc/rfc1034)
- [RFC 1035: Domain Names - Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035)
- [RFC 4033: DNS Security Introduction and Requirements](https://www.rfc-editor.org/rfc/rfc4033)
- [RFC 4034: Resource Records for the DNS Security Extensions](https://www.rfc-editor.org/rfc/rfc4034)
- [RFC 4035: Protocol Modifications for the DNS Security Extensions](https://www.rfc-editor.org/rfc/rfc4035)
- [ISC BIND 9 Administrator Reference Manual](https://downloads.isc.org/isc/bind9/cur/9.19/doc/arm/html/index.html)
