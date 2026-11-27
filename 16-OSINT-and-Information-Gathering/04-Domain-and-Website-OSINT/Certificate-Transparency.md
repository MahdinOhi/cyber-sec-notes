---
title: Certificate Transparency
aliases:
  - CT Logs
  - Certificate Transparency Logs
tags:
  - osint
  - pki
  - tls
  - certificates
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Certificate Transparency

> [!info]+ Key idea
>
> Certificate Transparency is a public logging system for Transport Layer Security certificates. It lets anyone see which certificates were issued for a domain, which makes it a strong source for subdomain discovery and a check on unexpected issuance.

This note explains how certificate logs work, what they prove, and how to query them without treating an entry as proof of a live host.

## Fundamentals

### The problem

A certificate authority (CA) is an organisation that issues digital certificates. A certificate binds a name to a public key. If a CA issues a certificate for a name to the wrong party, that party could impersonate the site. Certificate Transparency (CT) was designed to make such mistakes visible. It does not prevent issuance. It creates a public record that domain owners and researchers can inspect. The record is append-only, which means an entry cannot be silently removed after it is added. That property makes the dataset useful as evidence.

The first specification was Request for Comments (RFC) 6962, published in 2013. A revised version appeared in RFC 9162. The system is now a requirement in the certificate ecosystem for publicly trusted certificates.

### What a CT log is

A CT log is an append-only record of certificates. Append-only means new entries can be added but old entries cannot be changed. The log is implemented with a Merkle tree. A Merkle tree is a structure where each parent value is computed from its children. Changing any leaf changes the value at the root. That property makes tampering detectable.

When a CA issues a certificate, it submits the certificate or a preliminary version to one or more logs. The log returns a signed certificate timestamp (SCT). The SCT is a promise that the entry will be included. A certificate presented by a web server usually carries SCTs. Browsers can check them.

### Roles in the system

- A log operator runs the append-only record and publishes its contents.
- A monitor watches logs for entries that matter to a domain it owns.
- An auditor checks that a log behaves correctly.
- A CA submits certificates to logs.
- A relying party, such as a browser, checks SCTs.

An investigator acts as a reader of public logs. No special permission is needed. The logs are designed so that anyone can inspect them. Large logs publish their contents for auditors and search services.

## Technical Internals

### From issuance to log entry

```mermaid
flowchart TD
  A["CA issues certificate"] --> B["CA submits to CT log"]
  B --> C["Log returns signed certificate timestamp"]
  C --> D["Certificate included in log"]
  D --> E["Monitor queries log"]
  E --> F["Investigator finds certificate for domain"]
  F --> G["Names extracted as leads"]
```

The diagram shows the path from issuance to research use. The key point is the last step. A log entry shows that a certificate existed. The investigator must still verify whether a name is in DNS or serves a site.

### Precertificates and final certificates

A CA often submits a precertificate before the final certificate. A precertificate contains the same names and public key but carries a special marker. The log issues an SCT for it. The final certificate then includes that SCT. Log search services may show both entries. An investigator who sees two records for one certificate has not found two incidents. Deduplicate by name and key.

### Names in a certificate

The names covered by a certificate appear in the subject alternative name extension, often shortened to SAN. A SAN may contain several names. It may also contain a wildcard such as `*.example.com`. A wildcard covers one label level, not every level below it. `*.example.com` covers `api.example.com` but not `deep.api.example.com`. Record wildcards as patterns. Do not report them as individual hosts.

### Merkle trees and inclusion proofs

A log stores entries as leaves in a Merkle tree. The root value commits to every leaf. An inclusion proof shows that a specific entry is part of the tree. An auditor can verify the proof using the root. A consistency proof shows that a newer tree includes an older one. These proofs are how the system detects a log that removes or alters entries. An OSINT investigator rarely computes proofs by hand. Search services do it and display the result.

### Log lifecycle

Logs can be disqualified if they misbehave. Browsers then stop trusting their SCTs. A certificate may appear in a log that is no longer trusted. The entry remains public. An investigator should record which log returned the entry. A finding based on an old or disqualified log still shows issuance, but its ecosystem status differs.

## Verification and Analysis

### What an entry proves

A CT entry proves that a log recorded a certificate at a given time. It does not prove that the certificate was used. It does not prove that a host is live. It does not prove that the domain owner authorised the issuance, although most entries are legitimate. It does not prove that the certificate is still valid today.

Use four labels when recording a result.

- Observed: a log service returned the entry.
- Corroborated: two or more log services show the same certificate.
- Verified: the name also resolves in DNS.
- Assessed: an interpretation such as a likely subdomain pattern.

### Common false positives

Wildcard entries are the most common. A certificate for `*.example.com` is one pattern, not a list of hosts. The second is shared infrastructure. A platform may include customer names in a certificate. The third is stale data. A certificate may have expired while its log entry remains. The fourth is duplicate precertificate and final entries.

### Timing

A CT entry has a timestamp from the log. A DNS answer has its own observation time. A web archive snapshot has a third. These are different events. Do not place them on one timeline as if they measured the same thing. A certificate issued before a DNS record appeared may indicate planning. It may also reflect a different service. State the uncertainty.

> [!warning]+ Boundary
>
> CT logs are public. Use them to document names and issuance. Do not use discovered names to hunt for vulnerable systems or private data. Do not probe hosts beyond authorised DNS verification.

## Practical Implementation

### Query crt.sh with curl

`curl` transfers data using a URL. The crt.sh service searches public CT logs.

```bash
curl -sS 'https://crt.sh/?q=example.com&output=json' | python -m json.tool | head -n 80
```

The `q` parameter holds the domain. `output=json` selects structured output. Expected result is a JSON array of certificate entries with fields such as `common_name`, `name_value`, and `logged_at`. An empty array means the service has no matching entry. A slow response is normal. Wait before retrying.

### Extract names with jq

```bash
curl -sS 'https://crt.sh/?q=example.com&output=json' | jq -r '.[].name_value' | tr ',' '\n' | sort -u
```

`jq` selects the `name_value` field. `tr` splits values that contain commas. `sort -u` removes duplicates. Expected output is one name per line. Lines beginning with an asterisk are wildcards. Keep them in a separate group. Code in this note is `NOT_TESTED`; treat the described output as illustrative.

### Python example

The script below queries a public log search service and prints unique names. It uses only the standard library.

```python
import json
import urllib.parse
import urllib.request

def query(domain):
    params = urllib.parse.urlencode({"q": domain, "output": "json"})
    url = "https://crt.sh/?" + params
    request = urllib.request.Request(url, headers={"User-Agent": "osint-study/1.0"})
    with urllib.request.urlopen(request, timeout=30) as response:
        return json.load(response)

def main():
    data = query("example.com")
    names = set()
    for entry in data:
        for value in entry.get("name_value", "").split("\n"):
            if value:
                names.add(value.strip())
    for name in sorted(names):
        print(name)

if __name__ == "__main__":
    main()
```

`urlencode` builds a safe query string. `urlopen` performs one request. The set removes duplicates. `split` handles entries with several names. Expected output is sorted names, one per line. A timeout means the service was slow. An `HTTPError` with status 429 means too many requests. Stop and wait. Do not retry rapidly.

### Verify a name

```bash
dig +short A api.example.com
```

A result confirms that the name currently publishes an address. An empty result does not invalidate the certificate entry. Record both facts separately.

## Advanced Topics

### Monitoring for an organisation

A domain owner can watch CT logs for new certificates. A certificate for an unauthorised name is an early warning of a problem. Many commercial and open source monitors exist. Set up monitoring only for domains you control. Investigate an unexpected entry internally before publishing anything.

### Combining CT with passive DNS

CT shows issuance. Passive DNS shows answers. A name that appears in both is stronger evidence of a real service. A name that appears only in CT may be planned, retired, or unused. A name that appears only in DNS may predate CT coverage. The two sources are complementary.

### Automation limits

Public CT search services have rate limits and slow responses. Cache results and query once per investigation. Do not poll a service repeatedly. Use an official application programming interface if one is published for your use case. Record the service name and query time with every result.

### Investigator OPSEC

CT queries go to a public search service. That service can log requests. Use a dedicated research profile. Keep research activity separate from personal accounts. More guidance is in `10-Reporting-and-Operational-Security/`.

## Reading Certificate Fields

A public certificate contains several fields that matter to an investigator. The subject holds the common name, an older field that may contain one name. The subject alternative name extension holds the modern list of covered names. The issuer field names the certificate authority. The validity period has a not-before and a not-after time. The subject public key information field holds the public key. The serial number identifies the certificate within the authority's system. Extensions can mark the certificate as a CA certificate or set usage constraints.

A name in the subject alternative name extension is the strongest evidence of coverage. The common name is legacy and may be absent or misleading. Always read the extension. A certificate for a platform host may list many customer names. Those names do not prove that the customers share infrastructure in a meaningful way. They show that the same certificate covers them.

Validity times are different from log timestamps. The validity period is set by the authority. The log timestamp records when the entry was accepted. An entry can be logged before the not-before time. A certificate can expire while the log entry remains. Keep all three times distinct in an evidence table.

## Log Search Services in Detail

Public search services index CT logs and expose web interfaces or application programming interfaces. A service may return a simple list of names or a rich JSON object. Coverage differs because each service may index a different set of logs. An investigator who needs completeness should query more than one service. Record the service name with the result.

A response may include an entry for a precertificate and another for the final certificate. Compare the name set and the public key to decide whether they represent one issuance. A service may list the same name many times across renewals. A renewal is a new certificate for an existing name. Count distinct names separately from distinct certificates.

Search parameters matter. An exact domain query returns entries for that name. A wildcard query may match subdomains depending on the service. A query for a registered domain may also return unrelated names that happen to contain the same text. Filter results by suffix and by exact match before reporting them.

## Verification and Confidence

Build confidence in stages. A name from one log service is an observed lead. The same name from two services is corroborated as a logged name. A name that resolves in DNS is verified as a currently published name. A name whose certificate is presented by a server during an authorised test is verified as a served name. Each stage needs its own record.

Do not collapse these stages. A report that says a subdomain is active based only on a log entry has skipped verification. A report that says a certificate was logged is accurate and useful. The narrower claim is better.

## Historical Background and Detailed Analysis

Certificate Transparency grew out of concerns about certificate authority mistakes. A widely reported misissuance in 2011 showed that the existing system had no public record. The first RFC appeared in 2013. Browser requirements followed. The result is a large public dataset that is now a standard OSINT source.

The log records certificates, not websites. That distinction is central. A certificate can be issued for a name that is never configured. A site can run without a certificate on the name an investigator queries. A certificate can be revoked later. The log keeps the historical entry. A report should say that a certificate was logged, not that a site existed.

Precertificates add another layer. A CA submits a precertificate, receives an SCT, and then issues the final certificate. Search services may show both. Deduplicate by the public key and the name set rather than by entry count. If a report says two certificates were found, verify that they are actually different.

Wildcards need careful handling. A wildcard certificate covers one label level. It does not list the hosts that use it. An investigator cannot infer subdomains from a wildcard beyond the pattern itself. Record the pattern and move on. A passive DNS source may reveal actual names that match it.

## Worked Scenario

### Question and scope

A student owns a domain and asks which names appear in public certificate records. The scope allows reading public log search services and verifying names with DNS for that domain only.

### Collection

The student queries a public CT search service and stores the raw JSON. Names are extracted from the `name_value` fields. Wildcard entries are separated. Duplicate entries are removed. A second search service returns the same core names. The student records agreement between the two services.

### Verification

Each non-wildcard name is checked with `dig`. Four names return addresses. Two return no answer. The student records all outcomes with times. The wildcard pattern is recorded separately as a pattern, with no attempt to guess hosts.

### Reporting

The report lists the names found in logs, the names verified in DNS, and the names with no answer. It states that log entries prove issuance at a stated time. Limitations note that log coverage and search service coverage are incomplete. The report does not claim that unverified names are live hosts.

## Comparing CT With Other Sources

CT is one of four common passive sources for domain mapping. Registration data gives dates and delegation. DNS gives current answers. Certificate logs give names that were certified. Web archives give names that appeared in public pages. Each source has a different time base and a different blind spot.

A name in CT but not in DNS may be planned, retired, or internal. A name in DNS but not in CT may use no public certificate or predate logging. A name in an archive but not in either may have been removed years ago. None of these patterns is suspicious on its own. An investigator describes the combination and states what would be needed to resolve the gap.

For an owned domain, an authoritative zone export settles which names exist now. For a third party, the investigator must stay with public data and accept the limits. Report the limits next to the finding. A reader should never have to guess how complete the collection was.

## Evidence Table Example

| Name | Source | Log service | Log time | DNS result | Status |
|---|---|---|---|---|---|
| A subdomain | CT log | Named service | Recorded | Address returned | Verified |
| A wildcard pattern | CT log | Named service | Recorded | Not applicable | Pattern |
| A retired name | CT log | Named service | Recorded | No answer | Historical |

Fill one row per unique name. Add a column for the certificate issuer if it is relevant. Keep the raw JSON in a separate file and reference its name in the table. This makes the finding reproducible.

## Limitations and Common Mistakes

- A log entry proves issuance, not use.
- Wildcards are patterns, not host lists.
- Precertificate and final entries can duplicate one certificate.
- Search services have incomplete coverage and rate limits.
- An expired certificate remains in the log.
- A name may exist before CT coverage began.
- Do not probe discovered hosts without authorisation.

Certificate logs are a record of the public key infrastructure, not a directory of live services. Used carefully, they reveal names that other sources miss. Used carelessly, they produce lists of patterns and stale entries. Keep issuance, DNS publication, and service operation as separate findings. Each one has a different timestamp and a different source. A report that keeps them apart stays accurate even when a name later changes or disappears from public DNS entirely. Add the log service name to every entry so another person can repeat the query.

## Related Notes

- [[Subdomain-Discovery]] uses CT as one passive source.
- [[TLS-Certificate-Inspection]] examines a certificate presented by a server.
- [[DNS-Records-Overview]] explains DNS verification.
- [[CT-Log-Lab]] applies queries to an owned domain.
- [[Historical-DNS]] compares certificate timing with DNS history.

## References

- [RFC 6962 — Certificate Transparency](https://www.rfc-editor.org/rfc/rfc6962) — IETF, 2013. Accessed 2026-11-27.
- [RFC 9162 — Certificate Transparency version 2.0](https://www.rfc-editor.org/rfc/rfc9162) — IETF, 2021. Accessed 2026-11-27.
- [Certificate Transparency project](https://certificate.transparency.dev/) — CT project. Accessed 2026-11-27.
- [crt.sh certificate search](https://crt.sh/) — Sectigo. Accessed 2026-11-27.
- [RFC 5280 — Internet X.509 certificate profile](https://www.rfc-editor.org/rfc/rfc5280) — IETF, 2008. Accessed 2026-11-27.
- [Google Certificate Transparency project](https://github.com/google/certificate-transparency-go) — Google. Accessed 2026-11-27.
