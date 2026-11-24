---
title: Amass Architecture
aliases:
  - Amass Internals
  - Amass Data Model
tags:
  - linux
  - ethical-hacking
  - reconnaissance
  - amass
  - architecture
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Amass Architecture

> [!info]+ Key idea
>
> Amass is not a single scanning loop but a pipeline of cooperating subsystems: a configuration builder, a data-source engine, a DNS resolution engine, a graph database, and output writers, all coordinated so that every discovered fact becomes an evidence-backed node or relationship in one shared asset graph.

## Scope of this note

This note explains how Amass works inside. It assumes you have read [[Amass-Overview]] for the purpose and basic command usage. Here we focus on the internal structure: the major components, the data model they operate on, the order in which they run, and the design choices that explain Amass's strengths and weaknesses. Understanding the architecture makes troubleshooting and automation far easier, because you can reason about which subsystem is responsible when something goes wrong. The companion notes go deeper into specific subsystems: [[Data-Sources]], [[DNS-Resolution-Amass]], [[Subdomain-Discovery]], and [[Asset-Relationships]].

## The big picture

Amass is written in Go, a compiled language with built-in support for concurrency through lightweight threads called goroutines and channels that let them communicate. This choice is not incidental. Reconnaissance involves waiting on many slow, independent network operations: DNS queries, API calls to data providers, and certificate log requests. A design that handled these one at a time would be unbearably slow. Go lets Amass run many of them in parallel while keeping memory use reasonable.

At a high level, a single enumeration run passes through these stages. The command-line interface parses the options you supply. Those options, together with configuration files and environment variables, are merged into a single enumeration configuration. The configuration tells the engine which domains are in scope, which data sources are enabled, which resolvers to use, what rate limits apply, and where to store results. The engine then starts the data-source plugins and the resolution subsystem. Both feed facts into the graph database. Once collection finishes (or is stopped), the output subsystem serializes the graph into the requested formats.

```mermaid
flowchart TD
    CLI["CLI and config files"] --> CFG["Enumeration configuration"]
    CFG --> ORCH["Engine orchestrator"]
    ORCH --> DS["Data source plugins"]
    ORCH --> RES["DNS resolution engine"]
    DS --> EVENTS["Event stream"]
    RES --> EVENTS
    EVENTS --> GRAPH["Graph database"]
    GRAPH --> OUT["Output handlers"]
```

In this diagram, the event stream is the seam between collection and storage. Plugins do not write directly into the database; they emit events that describe what they learned. The database layer consumes those events and updates the graph. This separation means a plugin only needs to know how to produce facts, not how those facts will be stored or exported.

## Component-by-component

### The command interpreter and configuration builder

Amass exposes subcommands such as `enum`, `intel`, and `db`. Each subcommand defines its own flags. When you run a command, the interpreter reads the flags, loads the YAML configuration file if one is specified, applies environment-variable overrides, and builds an enumeration configuration object. Precedence matters: command-line flags usually override configuration-file values, which in turn override defaults. If a setting behaves unexpectedly, check all three places.

The configuration object is the single source of truth for the run. It includes the seed domains, scope rules, blacklists, data-source credentials, resolver list, timing parameters, and output destinations. Because everything flows from it, a mistake here propagates everywhere. This is why [[Configuration-Files]] is worth reading before attempting complex runs.

### The engine orchestrator

The orchestrator starts and stops the worker subsystems and manages their lifecycle. It decides when enumeration is complete, which is subtler than it sounds. Data sources respond at different speeds; some may time out, others may return thousands of records. The orchestrator tracks outstanding work and lets collection run until sources are idle or a limit is reached. It also enforces global limits such as maximum DNS queries, so a run cannot accidentally hammer a resolver unbounded.

### The data-source engine

The data-source engine is a plugin framework. Each plugin wraps one external provider: a certificate transparency log, a search engine, a DNS archive, a reputation service, or a WHOIS/RDAP lookup. Plugins implement a common interface, so the engine can start them uniformly, pass them the same scope rules, and consume the same event format from each. Some sources require API keys; others are open. Some are passive in the strict sense; others involve a query to a third party that is not the target. The engine does not care about those distinctions; it simply runs the plugins that are enabled and collects their output.

Plugin results are filtered through scope rules before entering the graph. A scope rule might say, for example, that only names ending in `example.com` are in scope. This filtering happens early so that a broad source returning millions of records does not flood the database with irrelevant data. Details are in [[Data-Sources]].

### The DNS resolution engine

The resolution engine takes candidate names and resolves them using DNS resolvers. It is responsible for more than a simple lookup. It detects wildcard DNS, where any subdomain query returns a valid address, because such zones can produce enormous numbers of meaningless results. It follows canonical name chains (CNAME records, which alias one name to another). It groups resolved addresses into networks and queries reverse DNS where appropriate. It also handles retries and timeouts so that a single slow resolver does not stall the run. The full mechanics are in [[DNS-Resolution-Amass]].

### The graph database

The graph database is the heart of Amass. Instead of storing a flat list of names, it stores nodes and edges. A node can represent a domain, a subdomain, an IP address, a network block, an autonomous system, or an entity such as a company. An edge describes the relationship: resolves-to, belongs-to, shares-certificate-with, and so on. Each node can carry multiple sources of evidence, meaning the database remembers which data source reported it and when.

This model has a practical benefit. If a subdomain was found by a certificate log and later confirmed by DNS, the graph records both facts on one node. If two subdomains resolve to the same IP, the graph links them through that address even if no source ever named them together. Analysts can then ask questions that a flat list cannot answer, such as "which of our discovered subdomains share infrastructure with an out-of-scope brand?" That kind of relationship analysis is the subject of [[Asset-Relationships]].

Amass versions have used different database backends, including embedded key-value stores and support for external databases. The current line favors a local store that keeps each run's data in its own directory, which is why the `-dir` option matters for keeping engagements separate.

### Output handlers

Output handlers read from the graph and write files. Because they read the finished graph rather than intercepting raw plugin output, all formats are consistent with one another: the JSON export and the text export describe the same underlying data. Handlers support plain text name lists, structured JSON, CSV, and graph serialization formats. See [[Output-Formats-Amass]].

## The data model in detail

Understanding the node-and-edge model helps you interpret exports and design automation. Consider a concrete, fully fictional example within an authorized lab domain. Suppose Amass learns the following facts:

- The certificate transparency log contains a certificate for `dev.lab.example`.
- DNS resolution shows `dev.lab.example` points to `192.0.2.10`.
- WHOIS/RDAP data shows `192.0.2.10` is part of network `192.0.2.0/24`, registered to an entity.
- A subdomain brute-force guess confirms `api.lab.example` also resolves to `192.0.2.10`.

The resulting graph has nodes for the two subdomains, the IP address, the network, and the entity. Edges connect each subdomain to the IP (resolves-to), the IP to the network (member-of), and the network to the entity (registered-to). The `dev` subdomain additionally carries a certificate-log evidence record.

```mermaid
flowchart LR
    DEV["dev.lab.example"] --> IP["192.0.2.10"]
    API["api.lab.example"] --> IP
    IP --> NET["192.0.2.0/24"]
    NET --> ENT["Example Entity"]
    CERT["Certificate log evidence"] --> DEV
```

This diagram makes clear why a graph export can be more informative than a name list. The two subdomains are connected indirectly through a shared address, a relationship that emerges only when all observations are combined.

## Event flow and ordering

During a run, events arrive asynchronously. A certificate plugin may return a batch of names while the DNS engine is still working through earlier candidates. Amass handles this with a queue: discovered names are added to a work list, and resolution workers pull from it. This creates a cascading effect, where one discovery leads to another. A name found in a certificate triggers a DNS lookup; that lookup reveals an IP; the IP triggers reverse DNS and network lookups; those may reveal more names. This cascade is why a small seed can produce a large graph, and why rate limiting matters.

The cascade also explains a common misconception. Amass does not simply query a list of possible subdomains once and stop. It iteratively expands from whatever it learns. Active brute-force guessing, described in [[Subdomain-Discovery]], is one input to this expansion, not the whole process.

## Concurrency and resource use

Because many workers run at once, Amass can consume significant CPU, memory, and network bandwidth on large engagements. Each concurrent DNS query allocates a small amount of memory and opens a socket; multiply that by hundreds of workers and the totals add up. The configurable query-rate limits exist to keep this under control. On a small lab VM, start with conservative limits and increase them only if you observe headroom. Running Amass at maximum concurrency on an underpowered system is a reliable way to exhaust file descriptors or trigger resolver timeouts, which look like mysterious "no results" problems.

## Design trade-offs

Every architecture makes trade-offs, and knowing them clarifies Amass's behavior.

The graph model is powerful but heavier than a flat list. It requires more memory and produces exports that are harder to read casually. For a quick answer, a simple lister may feel faster, but it cannot express relationships. The plugin model is extensible but uneven: a misbehaving third-party plugin or a changed provider API can degrade results, and availability of free sources varies over time. The cascade approach increases coverage but also noise, especially in zones with wildcards or shared certificates; robust filtering is therefore essential rather than optional.

Another trade-off involves authority. Passive sources report what they observed, which may be stale. A certificate log entry proves a certificate was issued at some point, not that the host is live today. The graph stores evidence with timestamps so you can judge recency, but the analyst must still verify. Amass deliberately separates "we saw a record" from "we contacted the host," and its modes reflect that separation.

## Security and detection considerations

From the target's point of view, passive enumeration is invisible: the queries go to third parties, not to the target. Active DNS resolution generates queries to the authoritative name servers for the domain, which are often operated by the organization or its DNS provider. Those queries can appear in resolver logs. Direct connections to discovered hosts, if enabled, appear in web-server and firewall logs. A defender who monitors DNS query volume for their zones can sometimes detect aggressive subdomain enumeration as a spike in NXDOMAIN (non-existent domain) responses. This is a reason to keep active rates modest even when authorized.

Engine hardening matters too. Because Amass reads configuration files and plugins, run it from a trusted directory with files you control, and verify downloaded binaries by checksum. A malicious configuration could redirect resolvers or exfiltrate the data you collect.

## Extending the architecture

Advanced users can write custom data-source plugins in Go, implement new output handlers, or embed the Amass engine as a library in a larger tool. The plugin interface is designed for this, and the project's source is the authoritative guide. Embedded use is powerful because it lets an organization build a continuous attack-surface-monitoring service that reuses Amass's proven collection logic while adding internal data sources. That path requires Go proficiency and is beyond basic usage, but it follows naturally from understanding the component boundaries described here.

## Relationship to the rest of the recon path

The architecture described here underpins every other Amass note. [[Passive-Enumeration]] and [[Active-Enumeration]] differ mainly in which plugins and resolution behaviors are enabled. [[Data-Sources]] details the plugin layer. [[DNS-Resolution-Amass]] zooms into the resolver subsystem. [[Subdomain-Discovery]] explains one class of events that feeds the engine. [[Asset-Relationships]] explains what the graph lets you do with the results. [[Configuration-Files]] shows how to steer all of it, and [[Automation-Amass]] shows how to drive it programmatically.

## Summary

Amass is best understood as an event-driven pipeline built around a graph database. Configuration defines the run; plugins and DNS workers produce events; the graph turns events into a connected model of the attack surface; output handlers export that model. The Go concurrency model makes the pipeline fast, while the graph model makes the results rich. The cost is complexity and a need for careful filtering and rate control. With this mental model, the remaining notes in the path become applications of one coherent design rather than a bag of unrelated commands.

## Why the event-driven design matters in practice

The architecture described above is not academic; it explains behaviours you will observe in real runs. Understanding the event stream, for example, clarifies why Amass can print a subdomain before it has verified that the name resolves. The data-source plugin emitted a name event, the output writer received it through the graph, and the resolution engine may still be working on it. A name appearing early is therefore not a confirmed live host. This is the same distinction between observation and confirmation that runs through the whole recon path.

The cascading work queue explains another observed behaviour: a run that starts slowly can suddenly accelerate. Early on, only the seed domain exists in the queue. As sources report names and resolution reveals addresses, new work is added, and the queue grows. Analysts who mistake the slow start for a hang often stop a run prematurely. Verbose output shows the queue and worker activity, so give a passive run time before intervening.

The graph model explains why two exports from the same run never contradict each other. The text writer and the JSON writer both read the finished graph, so a name in one is a node in the other. What differs is detail. This is why exporting multiple formats in a single run is efficient, and why re-running collection just to get a second format is wasteful.

## A concrete trace through the pipeline

Imagine a single fact entering the system: a certificate transparency plugin sees a certificate covering `dev.lab.example`. The plugin emits an event containing the name, its own identifier, and a timestamp. Scope rules check that the name ends in the authorized root `lab.example`; it does, so the event is accepted. The graph database creates a node for `dev.lab.example` and attaches the certificate source as evidence.

The resolution engine picks up the name from the work queue and queries the resolver pool. An answer of `192.0.2.10` comes back. A second event is emitted describing a resolves-to relationship, and the graph gains an IP address node and an edge. A registration lookup on the containing network adds a network node and an organization entity. Later, a brute-force guess confirms `api.lab.example` points to the same address, creating a second name node connected through the shared IP.

An analyst exporting JSON can now reconstruct this sequence from the evidence records, or export GraphML and see two names joined at one address. If the certificate source had been disabled, the graph would be smaller and the analyst would know to state that limitation in the report. The architecture therefore supports both technical analysis and honest documentation.

## Common mistakes and misconceptions

A common misconception is that Amass stores one flat table that all commands read. In reality, the graph is the shared state, and each subcommand interacts with it differently. Confusing this leads people to expect `intel` output to look like `enum` output, which it does not.

Another mistake is assuming that every plugin behaves identically. The common interface standardizes the shape of events, not the reliability or coverage of the provider behind them. A free source with intermittent availability contributes less than a stable one, and the engine has no way to compensate for a provider that simply has no data.

A third misconception is that more concurrency always means a better run. The engine can be pushed past the point where resolvers and provider APIs remain reliable, at which point error rates rise and results get worse. Tune one setting at a time and watch verbose output.

## Knowledge check

1. What are the five main subsystems of Amass? Answer: configuration builder, data-source engine, DNS resolution engine, graph database, and output handlers.
2. What is the event stream? Answer: the channel through which plugins report facts to the database without knowing how storage works.
3. Why does Amass use Go? Answer: its concurrency model suits many simultaneous slow network operations.
4. What does the graph preserve that a name list cannot? Answer: relationships and multiple pieces of evidence per node.
5. Why does a run sometimes accelerate midway? Answer: discovered names create new work in a cascading queue.
6. What is the risk of excessive concurrency? Answer: resolver overload, rate limiting, and false negatives.

## References

- [Amass Documentation](https://owasp-amass.github.io/docs/) — OWASP Amass contributors, current. Accessed 2026-11-25.
- [Amass Source Repository](https://github.com/owasp-amass/amass) — OWASP Amass contributors, version 5.1.3, 2026-10-25. Accessed 2026-11-25.
- [The Go Programming Language: Goroutines and Channels](https://go.dev/tour/concurrency/1) — Go authors, current. Accessed 2026-11-25.
- [RFC 1035: Domain Names - Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF, November 1987. Accessed 2026-11-25.
- [RFC 1918: Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918) — IETF, February 1996. Accessed 2026-11-25.
- [MITRE ATT&CK: Active Scanning (T1595)](https://attack.mitre.org/techniques/T1595/) — MITRE, current. Accessed 2026-11-25.
