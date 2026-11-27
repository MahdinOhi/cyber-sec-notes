---
title: nslookup and host
aliases:
  - nslookup Command
  - host Command
tags:
  - osint
  - tool
  - dns
type: tool
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# nslookup and host

> [!info]+ Key idea
>
> `nslookup` and `host` are simpler DNS clients than `dig`. They answer quick questions about names and addresses with less output. Use them for fast checks and use `dig` when the full response structure matters.

DNS lookups are a daily task in OSINT work. Two older tools remain widely installed. `nslookup` provides both a one-shot mode and an interactive session. `host` provides a compact one-shot answer. Neither replaces `dig`, which exposes the complete response; see [[dig-Command]]. This note explains when each tool is useful, how to read its output and where its limits lie. It supports the record-type material in [[DNS-Records-Overview]] and the reverse lookup work in [[Reverse-DNS-OSINT]].

## 1. Fundamentals: definition, purpose and importance

`nslookup` is a DNS query program that originated in early Unix networking. It can run once with arguments or enter an interactive prompt where the user changes servers and query types. `host` is a simpler program from the BIND suite that prints short answers.

The purpose of both tools is quick verification. An analyst may want to know the address of a hostname, the name behind an address or which mail servers a domain uses. These questions need a short answer, not a full protocol trace. `nslookup` and `host` provide that.

Why do these tools matter in OSINT? They are available on many systems without extra installation. They work in minimal environments where `dig` may be absent. They are easy to read in a report because the output is short. They also help a learner see DNS concepts in action before moving to more detailed tools.

Terminology. Interactive mode means the tool stays open and accepts commands one at a time. A default server is the resolver the tool uses when none is specified. A query type is the record type requested, such as A, MX or PTR. A reverse lookup asks for a name given an address. An authoritative answer comes from a name server that holds the zone data.

A basic `nslookup` query:

```bash
nslookup example.test
```

Expected output names the server that answered and lists one or more addresses. Common errors include a timeout and an `NXDOMAIN` response.

A basic `host` query:

```bash
host example.test
```

Expected output is one line per address record. Common errors include a refused query and a missing resolver configuration.

## 2. Technical internals: modes, options and output

`nslookup` has two modes. In non-interactive mode, the user supplies the name and optional server on the command line. In interactive mode, the user types commands such as `set type=MX` and then enters names one at a time. The interactive mode keeps state, so a later query may use a server or type chosen earlier. This is convenient for exploration but risky in scripts, because state is easy to forget.

`host` is strictly one-shot. Its most useful options select a record type with `-t`, choose a server with the server argument, request verbose output with `-v`, and ask for all classes with `-a`. The tool prints the queried name, the record type and the answer values. It does not show the authority or additional sections in the detail that `dig` does.

Reverse lookups work in both tools. `nslookup` accepts an address directly. `host` accepts an address directly and prints the PTR name. Both rely on the in-addr.arpa or ip6.arpa naming scheme described in [[Reverse-DNS-OSINT]].

Server selection is a common source of confusion. By default both tools use the resolver configured on the local system. That resolver may apply its own policy or caching. To ask a specific server, pass the server address. To ask an authoritative server directly, the analyst must know its address, which can be found with an NS query from [[dig-Command]].

The following flowchart shows how to choose a tool.

```mermaid
flowchart TD
  A["DNS question"] --> B{"Need full response detail"}
  B -->|Yes| C["Use dig"]
  B -->|No| D{"Need interactive exploration"}
  D -->|Yes| E["Use nslookup interactive"]
  D -->|No| F["Use host"]
```

The diagram is a practical guide. Start simple and move to `dig` when the short answer is not enough.

## 3. Verification and analysis: reliability and false positives

Both tools return the view of the resolver they queried. A cached answer may differ from the authoritative data. A split-horizon configuration may return internal addresses to some clients. An empty answer with a success status means the name exists but the requested record type is absent.

Common false positives include treating an address returned by a public resolver as the site's only address, assuming that a mail exchange hostname is owned by the domain operator, and reading a PTR name as proof of identity. A shared hosting address may serve hundreds of unrelated sites. See [[Hosting-Providers]] and [[CDN-Identification]] for the infrastructure context.

Corroboration is simple. Repeat the query against a second resolver. Repeat with `dig` to see the authority section. Compare mail exchange records with email authentication records in `07-Email-and-Username-OSINT/`. Compare addresses with ownership data in [[IP-Ownership]]. Record the server address with each answer.

Confidence labels apply. Observed fact: a resolver returned a value at a stated time. Source claim: the zone administrator published the record. Corroborated finding: two resolvers agree. Analytical assessment: the service likely uses a third-party provider. Unverified assumption: the provider owns the address. Avoid the last one.

Ethical boundaries. Public DNS queries are acceptable. Bulk enumeration of names to find hidden services is outside the passive-first approach and may be outside scope. Do not use DNS answers to locate private individuals. Keep query rates low.

## 4. Practical implementation: commands and code

Examples use an owned or authorized domain. All output shown is illustrative and was not captured in this environment. Commands are `NOT_TESTED`.

One-shot `nslookup` query:

```bash
nslookup example.test
```

Expected output lists the answering server and the addresses. Common errors include a timeout and a non-existent domain message.

Interactive `nslookup` session:

```text
$ nslookup
> server 1.1.1.1
> set type=MX
> example.test
> exit
```

The `server` command changes the resolver. `set type` changes the record type. Each command changes state for later queries. Expected output after the query is a list of mail exchangers.

`host` query for a specific record type:

```bash
host -t MX example.test
```

The `-t` flag selects the record type. Expected output is one line per mail exchanger. Common errors include an unsupported type name and an empty answer.

`host` reverse query using a documentation address:

```bash
host 203.0.113.10
```

The address belongs to the documentation range RFC 5737. Expected output is a PTR name or a not-found message.

Ask a specific server:

```bash
host example.test 8.8.8.8
```

The final argument selects the resolver. Expected output may differ from the local resolver's answer.

A short shell loop can compare two resolvers without aggressive querying:

```bash
for server in 1.1.1.1 8.8.8.8; do
  echo "Server: $server"
  host -t A example.test "$server"
done
```

The objective is to detect differences between resolvers. The loop runs twice only. Expected output is two short blocks. Common errors include a blocked resolver and a timeout. Limit the loop to a small number of servers.

## 5. Advanced: automation, OPSEC and enterprise self-audit

Automation should prefer `host` or `dig` over interactive `nslookup`, because state in interactive mode is hard to reproduce. Record the server address, query type, timestamp and exact output. Use a timeout so a slow resolver cannot stall a workflow.

Multi-source workflows use these tools for quick checks before deeper analysis. A mail exchange answer leads to email authentication records in another module. An address answer leads to [[IP-Ownership]]. A name server answer leads to registration data in [[WHOIS]].

Operational security follows the usual rule. Queries go to the selected resolver. Direct queries to authoritative servers may be logged by the operator. Use a research network and low rates.

Enterprise self-audit uses these tools to verify public records. Check that address records point to intended services, that mail exchangers are correct, and that old records are removed. A common failure is a stale mail exchanger that still receives mail.

Common mistakes and misconceptions. An interactive session carries state between queries. A short answer hides the authority section. A cached answer may be old. A success status does not guarantee a record exists. State these limits in reports.

## Supplementary discussion

### Interactive versus one-shot use

Interactive mode is useful when exploring a zone by hand. The user can change server and type between queries without retyping options. The risk is that state persists. A later query may silently use a server chosen earlier. For anything that will be recorded in a report, use one-shot commands with every option visible.

`host` is the opposite. Every invocation is self-contained. That makes it better for scripts and for evidence records. It shows less detail, so move to `dig` when the authority section matters.

### Choosing the right tool

| Question | Best tool | Reason |
|---|---|---|
| Quick address check | host | Short answer |
| Explore several record types | nslookup interactive | Stateful convenience |
| Full response structure | dig | Shows all sections |
| Script automation | dig or host | Predictable output |
| Reverse lookup | host or dig -x | Both handle arpa names |

### A longer worked case

An analyst verifies an owned domain. A `host` query returns one address. An `nslookup` interactive session with the type set to MX returns two mail exchangers. The analyst then realizes the session still has a custom server set from an earlier query. To remove doubt, the analyst repeats the MX query with `host -t MX` and with `dig`, using the default resolver. All three agree.

The report records the one-shot results and notes that the interactive result was discarded because its server state was uncertain. This is a good example of preferring reproducibility over convenience.

### Defensive perspective

Verify public DNS records from more than one tool. A difference may indicate caching or a tool-specific parsing behaviour. Keep records simple and avoid relying on interactive state for operational decisions.

For a public-facing service, confirm that the address records and mail exchangers match the intended configuration. A stale mail exchanger can cause delivery failures. A missing address record can break access.

## Glossary
- Interactive mode: A session that accepts commands one at a time and keeps state.
- One-shot query: A single invocation with all options visible.
- Query type: The record type requested, such as A or MX.
- Default server: The resolver used when none is specified.
- Reverse lookup: A query that maps an address to a name.
- Timeout: A failure caused by a server not answering in time.

## Review questions
1. Which tool is better for scripts?

   Answer: host or dig, because one-shot commands have no hidden state.
2. What is a risk of interactive mode?

   Answer: State such as a chosen server persists into later queries.
3. When should an analyst move to dig?

   Answer: When the full response structure matters.

## References

- [RFC 1035 — Domain names — implementation and specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF. Accessed 2026-11-27.
- [ISC BIND 9 — host manual](https://bind9.readthedocs.io/en/latest/manpages.html) — Internet Systems Consortium. Accessed 2026-11-27.
- [ISC BIND 9 — nslookup manual](https://bind9.readthedocs.io/en/latest/manpages.html) — Internet Systems Consortium. Accessed 2026-11-27.
- [RFC 5737 — IPv4 Address Blocks Reserved for Documentation](https://www.rfc-editor.org/rfc/rfc5737) — IETF. Accessed 2026-11-27.
- [ICANN — DNS explained](https://www.icann.org/en/system/files/files/dns-explained-25sep15-en.pdf) — ICANN. Accessed 2026-11-27.
- [Linux man page — nslookup(1)](https://man7.org/linux/man-pages/man1/nslookup.1.html) — Linux man-pages project. Accessed 2026-11-27.
