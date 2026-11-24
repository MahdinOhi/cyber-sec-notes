---
title: Amass Data Sources
aliases:
  - Amass Data Source Configuration
  - Amass Plugins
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

# Amass Data Sources

> [!info]+ Key idea
>
> Amass data sources are interchangeable plugins that query specific public providers, such as certificate transparency logs, search engines, DNS archives, and registration databases, and feed their findings into one shared graph, so the quality of a run depends on which sources are enabled, how they are configured, and how their results are filtered.

## Why data sources matter

An enumeration tool is only as good as the information it can reach. Amass does not own a giant database of the internet; instead it knows how to ask many databases the right questions. Each provider it can query is wrapped in a data-source plugin. Some plugins work with no credentials and no cost. Others require a free API key, and a few require a paid subscription. Some are broad and generic; others are narrow but deep.

Understanding data sources in Amass v5 is essential because the major version reworked how sources are configured. Older tutorials that describe dropping API keys into a simple YAML block may not match the current plugin-and-configuration model. Always check the documentation for your installed version, and use `amass -version` before following any procedure.

## The plugin model

Each data source implements a common interface. The engine starts the plugin, gives it the scope rules and any credentials it needs, and receives a stream of events in return. An event might say "I found the name `dev.example.com`" or "this name and that IP address appeared together." Because all plugins speak the same event language, the engine can treat them uniformly. This is the extensibility described in [[Amass-Architecture]].

Plugins are discovered and enabled through configuration. In Amass v5, data sources are installed and managed through the tool's data-source management commands and configuration, rather than by manually editing a single monolithic file. The exact command names vary, so consult `amass -h` and the version-specific documentation. The underlying idea is stable: a set of source definitions, each with a name, a type, optional credentials, and optional filters.

Disabling a source is as important as enabling one. If a provider is slow, returns unreliable data, or is out of scope for your engagement, turning it off improves both speed and signal quality. Note in your report which sources you used, because a result set is only as broad as the sources behind it.

## Families of data sources

### Certificate transparency

Certificate transparency (CT) logs are public, append-only records of TLS certificate issuances. When a certificate authority issues a certificate containing names, those names are published. Amass queries CT logs to harvest subdomains. This family is usually the highest-yield passive source for domain discovery. It cannot tell you whether a host is live, and it only sees names for which certificates were issued. See [[Passive-Enumeration]] for the conceptual role of CT logs.

### Search engines

Search engine sources query public indexes for pages and text that mention the target domain. They can reveal hostnames, documentation references, and sometimes email-style identifiers. Coverage depends on crawler history and on the engine's policies. Many search engines restrict automated access, so Amass supports only those that permit it or that are accessed through supported APIs. Treat results as tips, not facts.

### DNS archives and passive DNS

Passive DNS providers collect DNS observations from many networks and sell or share them. They can reveal historic records, including subdomains no longer in active DNS. This is valuable for tracking infrastructure changes over time. Access levels vary from open to commercial.

### Registration data

WHOIS and RDAP sources supply registration information about domains, IP networks, and autonomous systems. They are especially useful for connecting an IP address to an organization and for identifying the registrar or registry involved. The Whois path in this domain covers the protocols in depth: start with [[WHOIS-Fundamentals]] and [[RDAP]]. In Amass, these sources enrich the graph with ownership context.

### Reputation, hosting, and other specialized sources

Additional plugins may draw from hosting providers, threat-intelligence feeds, or specialized search services. Their availability changes over time as providers alter APIs and terms. A healthy Amass configuration includes several independent sources so that the failure of one does not blind the run.

## Credentials and API configuration

Many sources require an API key. Keys are secrets: they identify you to the provider, are often rate-limited, and may be billed. Treat them carefully.

Store keys only in Amass's configuration in a file with restrictive permissions, never in a script you share or in a version-control repository. On Linux, set the file mode so only your user can read it:

```bash
chmod 0600 ~/.config/amass/config.yaml
```

In the YAML configuration, credentials appear in a section dedicated to data sources. The exact structure differs between major versions, so follow the template your version generates rather than copying an example blindly. A representative shape, illustrative rather than authoritative for every release, is:

```yaml
scope:
  domains:
    - example.com
  excluded:
    - outside.example.net
options:
  max_dns_queries: 1000
datasources:
  api_keys:
    some_provider: "REPLACE_WITH_YOUR_KEY"
```

In this illustrative configuration, `scope.domains` lists the authorized root domain, `scope.excluded` removes an out-of-scope name, `options.max_dns_queries` caps DNS work, and `datasources.api_keys` holds provider credentials. The placeholder string must never be committed to a repository. Replace it with a real key obtained from the provider under terms you accept, and keep the file private. Verify the real structure with the documentation for your version before relying on it.

> [!warning]+ Never share keys or leaked data
>
> Do not place real API keys in notes, screenshots, or shared scripts. Do not use credentials obtained from leaked databases. If a key is exposed, revoke it with the provider immediately. Use dummy values in all learning material.

## Scope filtering of source output

A broad data source can return names far outside your target. A certificate covering multiple brands, or a search query matching unrelated text, can pull third-party domains into your results. Amass applies scope rules before those events enter the graph. Two mechanisms matter:

- Inclusion rules define what is accepted, typically root domains and their subdomains.
- Exclusion rules, also called blacklists, remove specific names even if a source reports them.

Filtering is both a correctness control and an authorization control. An out-of-scope result must be discarded, not merely ignored in the report. When you run with multiple root domains, verify that each is authorized and that no shared infrastructure causes scope creep. The configuration mechanics are expanded in [[Configuration-Files]].

## Choosing sources for a task

Different goals call for different source mixes. For a quiet first pass, enable only passive sources that need no credentials, such as certificate transparency, and disable anything that contacts the target. For a deep domain-mapping exercise, enable every source you are entitled to use and accept the additional noise. For continuous monitoring, choose a small, stable set of fast sources so the job completes reliably on a schedule.

Document your selection. A result set that says "we found 40 subdomains" is far more useful when it also says "using certificate transparency and two DNS sources over a 24-hour window." Without that context, a reader cannot judge coverage.

## Reliability and rate limits

Public providers are not infinitely available. Free tiers impose request limits, services change endpoints, and some block traffic they consider abusive. Symptoms include authentication errors, repeated timeouts, and suddenly empty results from a source that used to work. Verbose output is your friend: it shows which plugin is failing. When a source is unreliable, disable it, note the gap, and consider an alternative provider. Do not respond to a rate limit by hammering the service harder; that risks a ban and is poor practice.

Caching can reduce load. If your version or a companion tool caches provider responses, use it with sensible expiry so repeated runs do not re-query identical data. Respect any Expires or cache headers a provider supplies.

## Security and privacy considerations

Data sources often hold personal information about registrants and contacts. Accessing that data, even through Amass, brings privacy obligations. Modern registration data is heavily redacted following data-protection rules, and RDAP responses include notices about why fields are hidden. Do not try to circumvent redaction. Do not assemble dossiers on individuals from recon data. Focus on assets and infrastructure, which is what an attack-surface assessment needs.

There is also a supply-chain angle. A data-source plugin is code that runs on your machine and sends queries on your behalf. Use plugins shipped with the official tool or ones you have reviewed. A malicious plugin could exfiltrate your API keys or the target list. Verify tool binaries by checksum and keep configuration files private.

## Defensive use

Defenders can use the same source model to understand external exposure. Run passive sources against owned domains and review what appears. If certificate logs reveal a hostname nobody recognizes, investigate it. If a DNS archive shows an old address range still associated with the organization, check whether the range is still controlled. This is attack-surface management in practice, and it uses no active probing.

## Troubleshooting data sources

When results are unexpectedly thin, work through a short checklist. Confirm the tool version, because configuration changed across majors. Confirm that sources are actually enabled. Confirm credentials are correct and not expired. Confirm scope rules are not too restrictive; an overly broad exclusion can silently drop everything. Run with verbose output and read which plugins respond. Test one source at a time to isolate a failing provider. More general diagnostics are in [[Troubleshooting-Amass]].

## Performance tuning

More sources mean more coverage but longer runs and more noise. A practical tuning approach is to establish a baseline with a small set of reliable sources, measure run time and result quality, then add one source at a time and observe the effect. Watch API quotas and local resource use. If a particular source dominates run time without adding unique findings, leave it disabled for routine runs and enable it only for periodic deep dives.

## Alternatives and complementary approaches

If Amass's source set does not cover a need, other tools specialize in particular families. Certificate-transparency search sites give a direct view of CT data. Dedicated DNS-history services offer deeper archives. theHarvester, covered in the next path, has its own set of search-engine and public-data modules and is stronger on email-oriented discovery. The right practice is to combine tools and compare results, since each has blind spots.

## Summary

Data sources are the eyes of Amass. They are plugins that query specific public providers and emit events into the shared graph. Coverage depends on which sources are enabled, whether credentials are configured, how scope rules filter the output, and how reliable the providers are at the time of the run. Treat keys as secrets, results as leads, and privacy as a real obligation. With the source layer understood, you can explain exactly where each finding came from, which is the mark of a defensible reconnaissance report.

## Worked example: tuning a source set for a lab domain

Suppose you are mapping a lab domain you own and want a reproducible source configuration. The goal is not maximum noise but a small set of sources whose outputs you can explain. Start with a baseline of three key-free families: a certificate transparency source, one DNS-oriented source, and registration data. Run each in isolation with verbose output and record what it contributes.

```bash
amass enum -passive -d lab.example -v -o /tmp/cert-source.txt
```

In practice you select a single source through configuration or a source-specific command, because the exact flag differs between major versions. The important part is the method: run one source, inspect its output, and note whether it produced names you can verify. Repeat for each source. A spreadsheet with columns for source name, credential required, number of unique names, and notable findings makes the comparison explicit.

Now add one API-backed source. Obtain a key legitimately, place it in the protected configuration, and rerun the single-source test. Compare the unique names against the baseline. If the new source adds nothing for this domain, note that and leave it disabled for routine runs. If it adds several names, investigate each and decide whether it is worth the quota cost. This evidence-driven approach is better than enabling everything by default.

Document the final set in your notes with the date, because source availability changes. A result set from a run with three sources is not directly comparable to one from a run with eight, and a reader needs to know that.

## Understanding source disagreements

Sources will disagree. A certificate may list a name that DNS no longer resolves. A DNS archive may show an address different from the current one. A search engine may mention a hostname that no source confirms. These disagreements are information, not errors. They point to changes over time: a certificate issued but never deployed, an address migration, or a page that referenced a name that was retired.

The right response is to record all observations with timestamps and then decide which is most current. Live DNS resolution usually outranks a historic record when the question is "what exists now." A recent certificate outranks an old one when the question is "what did the organization recently intend to publish." A source that reports a name only once should be labelled weaker than one corroborated by two independent providers.

```mermaid
flowchart TD
    A["Source reports a name"] --> B{"Corroborated by another source?"}
    B -->|"yes"| C["Raise confidence"]
    B -->|"no"| D["Keep as single-source lead"]
    C --> E{"DNS resolution current?"}
    D --> E
    E -->|"yes"| F["Strongest observation"]
    E -->|"no"| G["May be historic or stale"]
```

This diagram shows a simple confidence ladder. It is a reasoning aid, not an automated score; the analyst still decides how to phrase each finding.

## Common mistakes and misconceptions

A frequent mistake is assuming that more enabled sources always produce better results. Beyond a point, extra sources add duplicate findings and noise, consume quota, and lengthen runs. The goal is coverage you can explain, not the largest possible number.

Another misconception is that a source failing silently is the same as a source finding nothing. They are different. Verbose output distinguishes them. A provider that returns an authentication error contributes zero findings, and a report that ignores that error overstates coverage.

A third mistake is treating personal-style data from a source as a verified fact. Registration and search sources may publish contact strings. They are observations of public text, not proof of an active account or affiliation. Keep the analysis focused on assets.

## Knowledge check

1. What is a data-source plugin? Answer: a module that queries one provider and emits facts in a common event format.
2. Why test sources in isolation? Answer: to attribute findings and detect failures before a combined run.
3. What should you do when a source is rate-limited? Answer: slow down or disable it and note the coverage gap; never try to evade the limit.
4. What does a shared certificate between domains imply? Answer: co-appearance on a certificate, not common ownership.
5. Why document the enabled source set? Answer: result coverage depends on it and changes over time.

## References

- [Amass Documentation](https://owasp-amass.github.io/docs/) — OWASP Amass contributors, current. Accessed 2026-11-25.
- [Amass Source Repository](https://github.com/owasp-amass/amass) — OWASP Amass contributors, version 5.1.3, 2026-10-25. Accessed 2026-11-25.
- [Certificate Transparency](https://certificate.transparency.dev/) — Certificate Transparency community, current. Accessed 2026-11-25.
- [MITRE ATT&CK: Search Open Technical Databases (T1596)](https://attack.mitre.org/techniques/T1596/) — MITRE, current. Accessed 2026-11-25.
- [RFC 7484: Finding the Authoritative Registration Data (RDAP) Service](https://www.rfc-editor.org/rfc/rfc7484) — IETF, March 2015. Accessed 2026-11-25.
- [General Data Protection Regulation (Regulation 2016/679)](https://eur-lex.europa.eu/eli/reg/2016/679/oj) — European Union, 2016. Accessed 2026-11-25.
