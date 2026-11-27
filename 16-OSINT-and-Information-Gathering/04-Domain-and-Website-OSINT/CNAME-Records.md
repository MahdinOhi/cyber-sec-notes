---
title: CNAME Records
aliases:
  - CNAME Record
  - Canonical Name Record
tags:
  - osint
  - dns
  - aliases
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# CNAME Records

> [!info]+ Key idea
>
> A CNAME record makes one name an alias of another name. Alias chains reveal service providers, hosting relationships, and forgotten subdomains, but they do not identify an owner by themselves.

This note explains canonical name records, their strict rules, and how to follow an alias chain safely. Examples use owned or reserved domains.

## Fundamentals

### Definition

A CNAME record maps an alias name to a canonical name. CNAME stands for canonical name. The canonical name is the real name that holds the address or other records. When a resolver asks for the address of an alias, it follows the CNAME to the target and then reads the target's records.

The rule is strict. A name that has a CNAME record cannot have any other record at the same name. It cannot also have an A record, a AAAA record, an MX record, or a TXT record. The alias stands for the whole name. This rule is why verification records sometimes fail on names that are aliases. It is also why the zone apex cannot be a CNAME. The apex needs SOA and NS records, so the rule would be broken.

### Ancestor and descendant records

RFC 1034 prohibits a CNAME at a name that has children with other records. A child is a name below it in the tree. If `api.example.com` has an A record, then `example.com` cannot be a CNAME to another name. Following the alias would change the meaning of the child. This rule prevents ambiguity in the tree.

### Why CNAMEs matter in OSINT

Aliases are used constantly. A company may point `www.example.com` to a content delivery network name. A marketing team may point a campaign name to a hosted landing page. A developer may point a test name to a platform hostname. Each alias reveals a relationship between the domain and a provider.

Aliases also matter in subdomain discovery. A discovered alias can lead to a provider host name that appears in certificates and archives. A forgotten alias can point to a service that no longer exists. Defensive teams watch for aliases whose target was removed. That is an authorised self-audit task. Investigators should not attempt to claim or take over such a target on a third-party domain.

> [!note]+ Terminology
>
> The target of a CNAME is called the canonical name. The alias is sometimes called the owner name. A chain is a sequence of aliases ending at a name with address records.

## Technical Internals

### Zone syntax

A CNAME line contains the owner name, TTL, class, type, and target name. For example, `www 3600 IN CNAME cdn.example.net.`. The target ends with a dot so it is absolute. A target without a trailing dot would be interpreted relative to the zone and could point to the wrong name.

The TTL applies to the alias record. The target's records have their own TTL. A resolver may cache both. A change to the target may take time to appear for clients that cached the alias. An investigator who sees an old target should check the TTL before assuming the record is wrong.

### Following a chain

A chain may contain several aliases. The resolver follows each until it reaches a name with the requested record type. A responsible operator keeps chains short. Long chains add lookups and failure points. A circular chain, where aliases point to each other, is a configuration error. A resolver returns a failure after detecting the loop.

```mermaid
flowchart TD
  A["Client asks for www.example.com A"] --> B["Resolver finds CNAME"]
  B --> C["Follow to alias target"]
  C --> D{"Target is another alias"}
  D -->|Yes| C
  D -->|No| E["Read A or AAAA at final name"]
  E --> F["Return alias chain and address"]
```

The diagram shows that a CNAME answer often includes more than one record. The alias chain comes back with the final address. An investigator should record every step. The chain itself is evidence of a relationship.

### CNAME and DNAME

A DNAME record, defined in RFC 6672, aliases an entire subtree rather than one name. A CNAME affects one name. If a zone needs to move all names under a subdomain to another zone, a DNAME is the proper tool. DNAME answers include a synthesized CNAME for each queried descendant. An investigator who sees synthesized aliases should recognise the pattern and look for the DNAME at the parent.

### Wildcards and CNAMEs

A wildcard CNAME such as `*.example.com` can alias every unmatched name to one target. This creates false positives in discovery. A tool that guesses names will see answers for all of them. Check whether a wildcard explains the result before reporting new hosts. Query a random impossible name. If it also resolves, a wildcard is likely active.

## Verification and Analysis

### Record the whole chain

Start with a CNAME query on the alias. Follow each target until the chain ends. Write every name and TTL in order. Then query the final name for A and AAAA records. The chain plus the final address is the observation. A report that lists only the final address loses useful context.

### Check authority

Query the authoritative server for the zone that owns the alias. The target may sit in a different zone operated by a provider. Query that zone separately to check the final address. If the two zones disagree with cached answers, record both. A change of provider can leave cached aliases in circulation.

### Provider identification

A target host name often identifies a content delivery network, cloud platform, or hosted service. This is strong evidence about which provider serves the name. It is not evidence about who controls the domain. A vanity domain can point to a platform name while the customer controls the content. State the provider as an assessment based on the name.

### Detect stale aliases

An alias to a target that no longer publishes an address is a stale alias. For a domain you own, this is worth fixing. For a third party, note it as a configuration observation. Do not attempt to claim the target. Do not connect to it beyond an ordinary read-only lookup. Module 9 covers tool-based checks and their limits.

> [!warning]+ Boundary
>
> Do not attempt subdomain takeover on systems you do not own. Do not register or claim a third party's stale target. Use alias data only for passive documentation or authorised self-audit.

## Practical Implementation

### Query the alias

```bash
dig +short CNAME www.example.com
```

Expected output is the canonical target name. An empty result means no CNAME answer was returned. The name may have an A record instead, or it may not exist.

```bash
dig +short A www.example.com
```

When the name is an alias, this query returns the chain and the final address. Expected output has one CNAME line per hop followed by one or more address lines. Record all lines.

### Follow manually

```bash
dig +short CNAME www.example.com
dig +short CNAME target.example.net
dig +short A target.example.net
```

Each command moves one step along the chain. This is useful when teaching how resolution works. Replace the illustrative target with the name returned by the first query. An empty answer at the last step means the target has no A record. It may still have an AAAA record.

### Python with dnspython

Install `dnspython` in a virtual environment with `python -m pip install dnspython`. The script follows a chain with a limit to avoid loops.

```python
import dns.resolver

def follow(name, limit=8):
    for _ in range(limit):
        try:
            answer = dns.resolver.resolve(name, "CNAME")
        except dns.resolver.NoAnswer:
            print("final name:", name)
            return
        name = str(answer[0].target)
        print("alias to:", name)
    print("chain too long")

follow("www.example.com")
```

The `follow` function queries one CNAME at a time. `answer[0].target` gives the canonical name. The loop stops when no CNAME exists or after eight hops. Expected output lists each hop and the final name. A `NXDOMAIN` exception means a target does not exist. Code in this note is `NOT_TESTED`; treat the described output as illustrative.

## Advanced Topics

### Content delivery and load balancing

Content delivery networks rely on aliases. A customer points a name to a provider host, and the provider controls the addresses. This lets the provider move traffic without asking the customer to edit DNS. The alias TTL is often short. An investigator should not treat one address as permanent. The alias is the stable part of the configuration.

### SaaS and vanity domains

Many hosted services offer vanity domains. The customer's name aliases a platform name. The platform name may appear in certificates for many unrelated customers. An investigator who sees a shared platform name should not infer a relationship between those customers. Shared infrastructure is normal.

### Defensive self-audit

An organisation can inventory its aliases and compare them with known providers. Look for aliases to targets that no longer resolve, chains longer than intended, and aliases created by old projects. Remove stale records after confirming with the owner of each service. Keep the inventory private because it maps external dependencies.

### Chain limits and validation

A long chain increases the chance of failure. Each hop needs a lookup. A resolver will stop after a limit to prevent loops. An investigator who sees a long chain should record the exact length and note it as an operational observation. Avoid calling it a vulnerability without evidence.

### Investigator OPSEC

Alias lookups go through a resolver that can log queries. Use a dedicated research environment for sensitive work. Keep research browsing separate from personal accounts. More guidance is in `10-Reporting-and-Operational-Security/`.

## Alias Behaviour in Detail

When a resolver receives a query for an alias, it does not stop at the first answer. It stores the CNAME and restarts the question at the target name. This continues until it reaches a name with the requested record type. The final answer includes the whole chain. A resolver may return the chain in an order that differs from the zone file. The logical order is always from alias to target.

Each record in the chain has its own TTL. A resolver caches each hop separately. This means a change to the final address can appear before a change to the first alias. It also means an old chain can persist after the zone is corrected. An investigator who sees inconsistent answers should check the TTL of every hop, not just the final address.

CNAME records are not limited to address queries. A query for MX or TXT at an alias also follows the chain. The answer then comes from the target name. This is why a verification record placed on an alias name does not work as expected. The record must be placed at a name that is not an alias.

A CNAME target must be a domain name, not an address. It may point to a name in the same zone or in another zone. If it points inside the same zone, no glue is needed. If it points outside, the resolver must look up the target zone normally. A failure in the target zone makes the alias fail even though the alias record itself is correct.

## Detecting Wildcards and Dangling Targets

A wildcard alias answers for any name that has no explicit record. To test for one on a domain you own, query an impossible name. If an answer comes back, compare it with the answer for a known name. Identical answers suggest a wildcard. Record the test as a configuration check. Do not run this test at scale against third parties.

A dangling alias points to a target that does not exist. The alias record is present, but the final query returns no answer. For a owned domain, this is a maintenance issue. For a third party, it is a configuration observation. Do not attempt to take over the target. Do not register a name that matches the target. Those actions are outside the boundaries of this vault.

A related pattern is an alias to a target that has changed ownership. The alias may still resolve, but to a different service. This can happen when a provider retires a platform and another party registers the old host name. Defensive teams track this risk. An outside investigator cannot confirm it from DNS alone. State what the records show and leave intent unresolved.

## More Command Guidance

`dig +short CNAME name` gives the target. `dig CNAME name` gives TTL and flags. `dig A name` shows the chain plus the final address. Use `dig @server name CNAME +norecurse` to check the authoritative zone. Replace `server` with a name from the NS set of the zone that owns the alias.

Python's standard library can also reveal the final name. `socket.getaddrinfo` returns the canonical form in some results, but it does not expose the chain. Use `dnspython` when the chain matters. Store the output with the query command so a reviewer can repeat it.

When writing a report, describe an alias in one sentence. Say that the alias name resolved to the target name at the stated time. Add the final address in a second sentence if it was observed. Do not say that the alias name is hosted by the provider unless you mean the final target. Precision here prevents a reader from confusing a customer name with a provider name.

## Historical Background and Detailed Examples

CNAME records were part of the original DNS design. The strict rule about other records came from the need for a single answer for a name. Later standards added DNAME to handle subtrees, but the basic alias has not changed. This stability is useful. An old explanation of CNAME is still accurate today.

One example is a marketing name that aliases a hosted landing page. The alias points to a platform host name. A certificate log shows a certificate for the marketing name. The two facts agree that the name was used for a public page. Neither proves who created it or when the campaign ended.

A second example is a wildcard alias. A student tests a random name under the domain and receives an address. A naive tool reports a new subdomain. The correct finding is that a wildcard CNAME is configured. The student records the wildcard rule rather than a list of invented hosts.

A third example is a chain with three hops. The first two hops belong to the domain owner. The third hop points to a provider. The final address belongs to the provider's network. The report lists all three hops. It describes the provider as the operator of the final target, not as the owner of the domain.

## Evidence Table Example

| Step | Name queried | Answer type | Answer | TTL |
|---|---|---|---|---|
| 1 | Alias name | CNAME | First target | Recorded |
| 2 | First target | CNAME | Second target | Recorded |
| 3 | Second target | A | Final address | Recorded |

Use one row per step. Add a column for the server that answered. Do not skip a step even if the answer seems obvious. A reviewer should be able to replay the chain from the table.

## Worked Investigation Scenario

### Question and scope

The reader owns a domain and asks which external providers are visible through its aliases. Only passive DNS lookups are allowed. No connection is made to a target host.

### Collection and analysis

The investigator lists the known names of the domain from an internal inventory. For each name, a CNAME query returns either a target or no answer. Three names return targets. Two targets belong to a content delivery network. One target belongs to a hosted form service. The investigator records each answer with the query time and the answering server.

Two names return no CNAME. A follow-up A query shows addresses for one of them. The other returns no answer. The investigator records the empty result rather than deleting the row. A random test name under the domain also returns no answer, so a wildcard is unlikely.

### Reporting

The report lists three aliases and their targets. It describes the providers as assessments based on the target names. It states that no third-party system was contacted beyond DNS. It states that the empty answer is an observation with an unknown cause. Limitations note that alias targets can change with a short TTL.

## Limitations and Common Mistakes

- A CNAME cannot coexist with other records at the same name.
- The zone apex cannot be a CNAME.
- A wildcard alias creates false subdomains in discovery.
- A chain can be stale without being malicious.
- A shared target does not link unrelated customers.
- A circular chain is a configuration error.
- An alias proves a relationship, not ownership.

An alias is a small record with a wide reach. It can connect a domain to a provider, a platform, or a forgotten project. Record the full chain and the time. The chain is often more informative than the final address. A target name changes more often than the alias itself does, so keep both.

## Related Notes

- [[DNS-Records-Overview]] places CNAME among the other record types.
- [[A-Records]] and [[AAAA-Records]] provide the final address in a chain.
- [[TXT-Records]] explains records that cannot sit on an alias name.
- [[Subdomain-Discovery]] covers wildcard false positives.
- [[DNS-Record-Analysis-Lab]] traces aliases in practice.

## References

- [RFC 1034 — Domain names: concepts and facilities](https://www.rfc-editor.org/rfc/rfc1034) — IETF, 1987. Accessed 2026-11-27.
- [RFC 1035 — Domain names: implementation and specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF, 1987. Accessed 2026-11-27.
- [RFC 1912 — Common DNS operational and configuration errors](https://www.rfc-editor.org/rfc/rfc1912) — IETF, 1996. Accessed 2026-11-27.
- [RFC 6672 — DNAME redirection in the DNS](https://www.rfc-editor.org/rfc/rfc6672) — IETF, 2012. Accessed 2026-11-27.
- [RFC 8499 — DNS terminology](https://www.rfc-editor.org/rfc/rfc8499) — IETF, 2019. Accessed 2026-11-27.
- [IANA DNS parameters](https://www.iana.org/assignments/dns-parameters/dns-parameters.xhtml) — IANA. Accessed 2026-11-27.
