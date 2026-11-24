---
title: Amass Overview
aliases:
  - OWASP Amass
  - Amass Tool Guide
tags:
  - linux
  - ethical-hacking
  - reconnaissance
  - amass
  - osint
type: tool
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Amass Overview

> [!info]+ Key idea
>
> Amass is an open-source tool that maps an organization's external attack surface by collecting domain names, subdomains, IP addresses, and the relationships between them from many public data sources, then probing DNS and network services to verify and expand what it finds. It answers the question: what does the internet see when it looks at this organization?

> [!warning]+ Authorized use only
>
> Every example in this note uses domains you own or are explicitly authorized to test, such as `example.com`, `lab.example`, or private ranges like `192.168.56.0/24`. Never point Amass at systems you do not have permission to assess. Certificate transparency logs, search engines, and DNS are public, but active resolution and probing generate traffic that can be logged by the target and by your internet service provider.

## Why this note exists

Reconnaissance is the first phase of a structured security assessment. Before you can test a system, you need to know what systems exist. Organizations rarely have a single, tidy list of everything they expose. Over years of mergers, cloud migrations, forgotten development servers, and acquisitions, an organization accumulates a long tail of subdomains and external assets. Some of those assets are unknown to the people defending them. Amass exists to build that inventory from the outside in, using the same public information that an attacker would use.

This overview is the entry point for the Amass path in this domain. It covers the tool from first principles and then walks through installation, dependencies, architecture, command-line use, configuration, workflows, output, troubleshooting, performance, automation, limitations, and alternatives. Deeper mechanics are split into separate notes: [[Amass-Architecture]], [[Passive-Enumeration]], [[Active-Enumeration]], [[Data-Sources]], [[DNS-Resolution-Amass]], [[Subdomain-Discovery]], [[Asset-Relationships]], [[Configuration-Files]], [[Output-Formats-Amass]], [[Automation-Amass]], and [[Troubleshooting-Amass]]. Read this note first, then follow the ones that match the task in front of you.

## Fundamental concepts

To understand Amass you need a small vocabulary. A domain name is a human-readable label that maps to an IP address through the Domain Name System (DNS, the distributed directory service that translates names like `www.example.com` into addresses like `192.0.2.10`). A subdomain is any name below a registrable domain: `mail.example.com`, `dev.example.com`, and `a.b.example.com` are all subdomains of `example.com`. An asset is anything on the external attack surface that can be inventoried: a domain, a subdomain, an IP address, a network block, an autonomous system (AS, a collection of IP networks under one routing policy, identified by a number such as AS64500), or a TLS certificate.

The external attack surface is the sum of all digital assets reachable from the public internet. Amass collects these assets in two broad ways. Passive collection reads data that other parties have already published, such as certificate transparency logs (public append-only records of every TLS certificate issued by participating certificate authorities), search engine indexes, and DNS archive databases. Active collection sends queries that touch the target or its authoritative DNS servers, such as DNS lookups, DNS zone transfer attempts, and direct connections to discovered hosts. The distinction matters for stealth, speed, and legal authorization, and it is explored fully in [[Passive-Enumeration]] and [[Active-Enumeration]].

Amass organizes results as a graph rather than a flat list. A graph is a data structure made of nodes (entities such as `example.com` or `192.0.2.10`) and edges (relationships such as "resolves to" or "shares a certificate with"). This graph model is what makes Amass more than a subdomain lister: it can show that a forgotten subdomain points into an IP block belonging to a cloud provider, which in turn is registered to the same organization. That relationship view is covered in [[Asset-Relationships]].

## Purpose and real-world use

Amass is used in three main settings. During authorized penetration testing, it builds the scope list that feeds later scanning and enumeration. During defensive security, it is run continuously to discover shadow IT (technology deployed outside the organization's normal approval process) so the defender can bring it under management before an attacker finds it. During academic and personal learning, it teaches how much information is exposed about an organization through entirely public channels.

A typical outcome is a list of subdomains, some of which point to development environments, staging servers, or old services that were never decommissioned. Those forgotten assets are frequently the weakest link because they sit outside normal patching and monitoring. Finding them is legitimate reconnaissance when you own them or have written permission. The same capability in the wrong hands is why defenders run Amass themselves.

## History, maintainers, and project status

Amass began as a project led by Jeff Foley and was long hosted under the OWASP umbrella as OWASP Amass. It is written primarily in Go, a compiled language well suited to concurrent network work. The project has gone through several major versions. Version 3 introduced the graph database and the modern data-source model. Version 4 refined the engine and plugin architecture. Version 5, the current major line at the time of writing, reworked the data-source system and configuration format and is published under the `owasp-amass/amass` GitHub organization. The latest stable release verified while preparing this note is version 5.1.3, published on 2026-10-25.

The official website is the OWASP project page, the source repository is `github.com/owasp-amass/amass`, and the documentation is hosted at `owasp-amass.github.io/docs`. Because the tool is actively developed, command flags and configuration keys can change between major versions. Always check `amass -h` and the version-specific documentation before relying on a command in a real assessment. Where this note mentions version-sensitive behavior, it assumes Amass 5.x and says so explicitly.

> [!important]+ Version awareness
>
> Amass 4.x and 5.x differ in configuration file names, data-source setup, and some command flags. Instructions for one major version may not work on the other. Record your installed version with `amass -version` before following any tutorial, and prefer the documentation matching that version.

## Installation

Amass can be installed in several ways. Use the method that fits your lab. All commands below are run in a terminal on Ubuntu 24.04 or Kali 2025.x unless stated otherwise.

The simplest method on a fresh Kali installation is the package manager:

```bash
sudo apt update
sudo apt install amass
amass -version
```

This installs a version from the distribution repository, which may lag behind the latest upstream release. To get the current version, download a precompiled binary from the official GitHub releases page. The following example fetches the Linux AMD64 archive for version 5.1.3, verifies it against the published SHA-256 checksum, and installs it:

```bash
cd /tmp
wget https://github.com/owasp-amass/amass/releases/download/v5.1.3/amass_linux_amd64.tar.gz
wget https://github.com/owasp-amass/amass/releases/download/v5.1.3/amass_checksums.txt
sha256sum -c amass_checksums.txt --ignore-missing
tar -xzf amass_linux_amd64.tar.gz
sudo install -m 0755 amass_linux_amd64/amass /usr/local/bin/amass
amass -version
```

In this block, `wget` downloads the files, `sha256sum -c` checks the archive against the publisher's checksum (so you know the binary was not tampered with), `tar -xzf` extracts the archive, and `install` copies the binary into a directory on the system path with executable permission. The `--ignore-missing` flag tells the checksum tool to skip files listed in the checksum file that you did not download. Verify checksums whenever you install security tooling, because a compromised reconnaissance tool is a way for an attacker to learn everything you are investigating.

If you have Go installed (version 1.21 or newer is advisable for current releases), you can build from source:

```bash
go install github.com/owasp-amass/amass/v5/...@latest
```

The `go install` command downloads, compiles, and places the binary in your Go binary directory, which must be on your PATH. Building from source is the most transparent option because you can read every line of code, but it is slower and requires more disk space.

### Dependencies

Amass is largely self-contained because Go binaries statically link most libraries. Practical dependencies are a working DNS resolver (for active enumeration), outbound HTTPS access (for data-source APIs), and an internet connection. A local installation of Docker is optional and useful for running the companion Amass database or for containerized workflows. Python is not required to run Amass, but it is used for the automation examples in [[Automation-Amass]]. On some systems you may need `ca-certificates` for TLS trust. Each API-based data source needs its own credentials, which are stored in the configuration described in [[Configuration-Files]].

## Architecture at a glance

Internally, Amass is a set of cooperating subsystems. The command interpreter parses your options and builds an enumeration configuration. The data-source engine queries external providers for names and relationships. The resolution subsystem performs DNS lookups against resolvers you configure, with logic to detect wildcard DNS (a DNS configuration where any queried subdomain returns an address, which can generate huge numbers of false results). The graph database stores assets as nodes and their relationships as edges. The output subsystem exports the graph into the format you request.

```mermaid
flowchart TD
    CLI["Command line options"] --> CFG["Enumeration configuration"]
    CFG --> DS["Data source engine"]
    CFG --> RES["DNS resolution subsystem"]
    DS --> GRAPH["Asset graph database"]
    RES --> GRAPH
    GRAPH --> OUT["Output writers"]
    OUT --> FILES["Text, JSON, CSV, GraphML"]
```

The diagram shows the flow from command-line input to files on disk. Both the data-source engine and the DNS resolution subsystem feed the same graph, which is why a subdomain first seen in a certificate and later confirmed by DNS appears as one node with multiple pieces of evidence. The details are in [[Amass-Architecture]].

## Command-line basics

Amass is organized into subcommands. The general shape of a command is `amass <subcommand> [options]`. The subcommands you will use most are `enum` for enumeration, `intel` for gathering data-source information, and `db` for interacting with the stored graph. Checking help is the first habit to build:

```bash
amass -h
amass enum -h
amass intel -h
```

Each of these prints the available options and a short description. The `-h` (help) flag works at every level and is the safest way to confirm syntax for your installed version.

The `-version` (or `amass -version`) flag reports the exact build. The `-v` flag increases verbosity and can be repeated for more detail, which is useful when a data source is failing silently. The `-d` flag supplies a root domain to enumerate. Multiple domains can be supplied with a comma-separated list or repeated flags, depending on version; check help for your build.

The most basic authorized enumeration against a domain you own looks like this:

```bash
amass enum -d example.com
```

Purpose: run a standard enumeration against `example.com`, combining passive and active techniques. Syntax: `amass enum -d <domain>`. Required privileges: none for passive work, but a normal unprivileged user is safest; root is not needed. Expected output: subdomains printed to standard output, one per line, as they are discovered. Practical example: use your own registered domain or a domain provided by your lab instructor. Common errors: no results because the domain has little public presence, or DNS failures if your resolver is misconfigured. Security implications: active enumeration touches the target's DNS servers, so only run it with permission. Verification: cross-check a few results with `dig` or `host` (tools from the networking fundamentals path) and confirm they resolve.

To restrict the run to passive sources only, which generates no traffic to the target, use the `-passive` flag:

```bash
amass enum -passive -d example.com
```

This is the right mode for initial learning and for assessments where you have not yet been authorized for active testing. It reads only third-party data. To write results to a file rather than the screen, use `-o` (output) followed by a path:

```bash
amass enum -passive -d example.com -o /tmp/amass-passive.txt
```

The `-o` flag writes the discovered names to the named file while suppressing the on-screen list. This is convenient for building an input list for later stages. More output options, including JSON and graph formats, are covered in [[Output-Formats-Amass]].

## Important options in detail

Amass has many options, and the exact set varies by version. The following are conceptually stable and worth understanding.

The `-d` (domains) option sets a root domain. Amass treats this as the seed from which subdomains are grown. The `-df` (domains file) option reads a list of root domains from a file, one per line, which is better for large engagements. The `-b` (blacklist) option excludes specified domains or subdomains from results, useful for avoiding third-party domains that share a certificate with your target but are not in scope.

The `-passive` flag disables active enumeration and uses only data sources. The `-active` flag, where supported, emphasizes direct interaction with discovered assets. The `-norecursive` flag stops Amass from expanding beyond the seed domain into related domains, which keeps results focused.

The `-r` (resolvers) option supplies a file of DNS resolver IP addresses, one per line. Using your own trusted resolvers improves reliability and avoids depending on a single system resolver. The `-max-dns-queries` option (name may differ by version) limits query rate to reduce load and avoid triggering rate limits. The `-timeout` option controls how long Amass waits for a slow source.

The `-o` option selects an output file, and `-oJ`, `-oC`, or format-specific flags in various versions choose JSON or CSV output. Because flag names have changed between releases, always confirm with `amass enum -h`. The principle is constant: decide early whether you want a simple name list or a rich graph export, because it affects what you can do later.

The `-config` option points to a YAML configuration file that controls data sources, scopes, and credentials. This is the subject of [[Configuration-Files]]. The `-dir` option sets the directory where Amass stores its working data and output, which is important when running multiple engagements so their graphs do not mix.

## Common workflows

A disciplined recon workflow moves from quiet to noisy and from broad to focused.

First, define scope in writing. List the domains you are allowed to test and note any exclusions. Second, run passive enumeration to collect what is already public:

```bash
amass enum -passive -d example.com -o /tmp/passive.txt
```

Third, review and filter the results. Remove obvious false positives and out-of-scope domains. Fourth, if you have authorization for active testing, run active enumeration with controlled resolver settings and rate limits. Fifth, verify interesting findings by hand with DNS queries and, where permitted, a light connection check. Sixth, export results in a structured format and feed them into the reporting template from Module 9. Seventh, record what you did, when, and under what authorization.

A second workflow is continuous monitoring. A defender runs passive enumeration on a schedule (for example, a weekly cron job) and diffs the results against the previous week. New subdomains appearing in certificate logs can reveal a service that was deployed without going through the normal change process. This defensive use is one of the strongest arguments for learning Amass: the tool that maps your attack surface for you is the same tool an attacker would use.

## Output formats

By default, Amass prints discovered names to standard output. With `-o` it writes them to a text file. Depending on version and flags, it can also produce JSON (machine-readable records with evidence and relationships), CSV (spreadsheet-friendly rows), and graph formats such as GraphML or DOT that preserve the node-and-edge structure. The choice depends on the next step. A plain list is ideal for feeding into another tool. JSON is ideal for Python automation. A graph export is ideal for visual analysis of how assets relate. See [[Output-Formats-Amass]] for concrete examples and parsing guidance.

## Troubleshooting and performance

Common problems include no results from passive mode (the domain simply may not appear in public sources), DNS timeouts during active mode (a misconfigured or overloaded resolver), and authentication failures from API-backed data sources (missing or expired keys). Each has a diagnostic path in [[Troubleshooting-Amass]]. Performance tuning revolves around resolver count, query rate, and the number of enabled data sources. More resolvers and more sources increase coverage but also increase load and the chance of rate limiting. Start small, measure, and scale up.

> [!tip]+ Start passive, stay patient
>
> Passive enumeration can appear slow because it waits on many independent data sources. That waiting is normal and is far less noisy than active scanning. Give it time before assuming it is broken, and use the verbosity flag to watch which sources are responding.

## Automation

Amass can be driven from Bash or Python. A simple scheduled job might run passive enumeration weekly, store timestamped output, and email a diff to the security team. A Python script can invoke Amass as a subprocess and parse its JSON output into a structured inventory. In larger environments, Amass is used as a Go library so that its engine can be embedded in a custom tool. All of these patterns are developed in [[Automation-Amass]].

## Security limitations

Amass cannot discover assets that leave no trace in any public source and do not respond to DNS queries. A host that exists only on an internal network, or a subdomain that is never referenced in certificates, logs, or DNS, will not appear. Passive mode cannot confirm that a discovered name is currently alive, because it does not contact the target. Active mode can confirm DNS resolution but still does not prove a service is reachable on a particular port; that is the job of scanning tools covered in Module 3.

Amass also cannot tell you whether an email address is a real, monitored account, and it does not verify credentials. Any contact addresses it surfaces through data sources are observations of public records, not proof of identity or deliverability. Treat them as leads to validate through proper channels, never as verified facts about a person.

Rate limits and API policies imposed by data providers can reduce coverage without warning. Legal and terms-of-service constraints vary by provider and jurisdiction. Authorized scope is a hard boundary: discovering an out-of-scope domain does not grant permission to test it.

## Alternatives and complementary tools

No single tool sees everything. theHarvester, covered in the next path of this module, is stronger at finding email addresses and names from search engines and public sources. Certificate transparency search tools such as crt.sh focus narrowly on certificates. Subfinder and findomain specialize in fast subdomain discovery. DNS dumpster and securityTrails provide web-based views of DNS history. Nmap, covered in its own path, is the right tool for confirming which ports and services are actually reachable once Amass has given you a target list. A mature recon practice combines several tools and treats disagreements between them as prompts for manual verification.

## Summary

Amass turns scattered public records and DNS observations into an organized map of an organization's external assets. It is most powerful when you understand the difference between passive and active collection, when you treat its graph as a set of leads rather than confirmed truths, and when you run it only within a defined, authorized scope. The rest of this path unpacks each of those ideas in detail.

## References

- [OWASP Amass Project](https://owasp.org/www-project-amass/) — OWASP, current. Accessed 2026-11-25.
- [Amass Documentation](https://owasp-amass.github.io/docs/) — OWASP Amass contributors, current. Accessed 2026-11-25.
- [Amass Source Repository](https://github.com/owasp-amass/amass) — OWASP Amass contributors, version 5.1.3, 2026-10-25. Accessed 2026-11-25.
- [MITRE ATT&CK: Gather Victim Network Information (T1590)](https://attack.mitre.org/techniques/T1590/) — MITRE, current. Accessed 2026-11-25.
- [MITRE ATT&CK: Search Open Technical Databases (T1596)](https://attack.mitre.org/techniques/T1596/) — MITRE, current. Accessed 2026-11-25.
- [RFC 1035: Domain Names - Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF, November 1987. Accessed 2026-11-25.
- [Certificate Transparency](https://certificate.transparency.dev/) — Certificate Transparency community, current. Accessed 2026-11-25.
