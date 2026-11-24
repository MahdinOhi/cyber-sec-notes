---
title: Subdomain Enumeration
aliases:
  - Subdomain Enumeration
  - Subdomain Discovery
tags:
  - reconnaissance
  - dns
  - subdomains
  - linux
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Subdomain Enumeration

> [!info]+ Key idea
>
> Subdomain enumeration discovers the names beneath a registered domain. Those names often expose development sites, forgotten services, and alternate entry points that do not appear on the organisation's main website.

> [!warning]+ Authorized use only
>
> Enumerate only domains you own or are explicitly permitted to research. Examples use the synthetic name `lab.example.test` and the private range `192.168.56.0/24`. Never probe a discovered host outside the written scope.

## Introduction

A subdomain is a name that sits below a registered domain in the DNS hierarchy. If `lab.example.test` is the registered domain, then `www.lab.example.test` and `api.lab.example.test` are subdomains. Each one can point to a different host or service.

Subdomain enumeration matters because organisations rarely expose only one name. A main website may be well maintained while a staging site, an old documentation server, or a test application is forgotten. Those secondary names are a common source of findings in security assessments. They are also useful to defenders, because a name that nobody remembers is a name that nobody patches.

The task sounds simple but is surprisingly difficult. DNS has no directory listing of all names in a zone. An observer must infer names from other sources: certificate logs, DNS records, public documents, and word lists. Each source gives a partial view, and the art of enumeration is combining them.

## Why Enumeration Is Hard

The Domain Name System is designed to answer specific questions, not to list everything. A resolver will tell you the address of a name you ask for, but it will not tell you which names exist. A zone transfer would provide the full list, but correctly configured public servers refuse transfers from unauthorised clients.

Because there is no listing, enumeration uses indirect methods. Some methods are passive and never touch the target, such as reading certificate transparency logs. Others are active and send queries to a resolver, such as trying thousands of candidate names. The active form is called a dictionary or brute-force attack on DNS, and it is noisy if done carelessly.

> [!tip]+ Think in terms of candidate generation
>
> Every enumeration method is a way of producing candidate names. Certificate logs produce candidates from history. Word lists produce candidates from common naming patterns. DNS records produce candidates from aliases. The candidates are then validated with a lookup.

## Sources of Subdomain Names

The most productive sources are listed below. Each is covered in more detail in a dedicated note.

- Certificate Transparency logs, which record every issued certificate and the names it contains. See [[Certificate-Transparency]].
- DNS records, especially CNAME entries that reveal aliases and related hosts. See [[DNS-Enumeration-Linux]].
- Zone transfers from a server you control in the lab. A public server should refuse them.
- Public documents, code repositories, and web pages that mention internal names.
- Search engines that index subdomains as separate sites.
- DNS resolvers that support reverse lookup or passive DNS data, where permitted.
- Word-list generation, which tests common names such as www, api, mail, dev, and staging.

A good enumeration run uses several sources and deduplicates the results. The sources disagree in interesting ways: a certificate may exist for a name that no longer resolves, while a DNS record may exist for a name that never had a certificate.

## The Enumeration Workflow

The workflow proceeds from broad collection to validation. Validation is essential because passive sources contain stale and erroneous names.

```mermaid
flowchart TD
    A["Seed domain"] --> B["Collect from certificate logs"]
    B --> C["Collect from DNS records"]
    C --> D["Collect from public documents"]
    D --> E["Generate word-list candidates"]
    E --> F["Deduplicate candidate names"]
    F --> G["Resolve and record responses"]
    G --> H["Mark confirmed and unresolved"]
```

The word-list step should be rate-limited and used only within scope. In a lab, a small custom list is enough to demonstrate the method. On public systems, large-scale brute forcing generates significant DNS traffic and may be treated as abusive even when the domain is yours.

## Practical: Passive Collection

The following commands gather candidate names from sources that do not send packets to the target hosts. The domain is synthetic so that no real infrastructure is involved.

```bash
# Create dated output directory
STAMP=$(date -u +%Y%m%dT%H%M%SZ)
OUT=~/recon-lab/outputs/$STAMP
mkdir -p "$OUT"

# Query a certificate log service for the lab domain
curl -s 'https://crt.sh/?q=lab.example.test&output=json' \
  > "$OUT/certificates.json"

# Perform a zone transfer against the lab authoritative server only
dig @192.168.56.53 lab.example.test AXFR +noall +answer \
  > "$OUT/zone.txt"

# Show how many records each source produced
wc -l "$OUT/certificates.json" "$OUT/zone.txt"
```

The certificate query contacts a third-party log service, not the target. The zone transfer contacts `192.168.56.53`, which is a lab server under your control. Both are acceptable in a learning environment. Expected output is a JSON document and a zone listing; a synthetic domain may produce no certificate records, which is a valid result.

> [!warning]+ Zone transfer discipline
>
> Requesting a zone transfer from a server you do not own is an active probe and is logged. Only use `AXFR` against the lab server. If a public server answers, record the finding but do not repeat the request.

## Practical: Validating Candidates

Validation means asking a resolver whether each candidate name has an address. The following script reads candidate names from a file and resolves them with Python's standard library. It generates no custom DNS packets and uses the operating system's configured resolver.

```python
import socket
from pathlib import Path

candidates = Path.home() / "recon-lab" / "outputs" / "candidates.txt"
confirmed = []

for line in candidates.read_text().splitlines():
    name = line.strip()
    if not name:
        continue
    try:
        address = socket.gethostbyname(name)
    except socket.gaierror:
        continue
    confirmed.append((name, address))

out = candidates.with_name("confirmed.txt")
out.write_text("\n".join(f"{n}\t{a}" for n, a in confirmed) + "\n")
print(f"Confirmed {len(confirmed)} names, wrote {out}")
```

`socket.gethostbyname` asks the configured resolver for an IPv4 address. A `socket.gaierror` means the name could not be resolved, which can indicate that it does not exist or that the resolver could not be reached. The script records only successful resolutions. It does not send packets to the resolved addresses, so it stays passive with respect to the target hosts.

Expected output is a tab-separated file of names and addresses. In the lab this should contain the names defined in the local zone, such as `www.lab.example.test` and `api.lab.example.test`. Any address outside `192.168.56.0/24` should be treated as unexpected and checked before further work.

## Working With Word Lists

A word list is a file of candidate labels that are commonly used as subdomains. Generating candidates means combining each word with the seed domain. This is the noisiest enumeration method because it produces many DNS queries.

```bash
# Build a small, deliberately limited lab word list
cat > ~/recon-lab/wordlist.txt <<'EOF'
www
api
dev
test
staging
mail
ftp
admin
EOF

# Generate candidate names without sending queries yet
while read -r WORD; do
  printf '%s.lab.example.test\n' "$WORD"
done < ~/recon-lab/wordlist.txt > ~/recon-lab/outputs/candidates.txt

cat ~/recon-lab/outputs/candidates.txt
```

The list is intentionally short. A real list might contain thousands of entries, but scale brings rate limits and detection risk. In a lab, a short list teaches the method without generating abusive traffic. Cleaning the candidate file matters: remove duplicates and trailing whitespace before passing it to a resolver.

## Comparing and Deduplicating Sources

Different sources produce overlapping lists with different error patterns. A certificate log may contain a name that was issued but never deployed. A DNS zone may contain a name that has no certificate because it is used only internally. A word-list hit may be a wildcard answer rather than a real host. The only reliable way to handle this is to keep the source attached to every candidate and to merge duplicates consciously rather than blindly.

A simple normalisation routine removes the most common sources of duplication. It lowercases names, strips a trailing dot, removes a leading wildcard label, and discards empty values. Without this step, the same name can appear several times and inflate the apparent size of the surface.

```python
from pathlib import Path

path = Path.home() / "recon-lab" / "outputs" / "candidates.txt"
names = set()
for line in path.read_text().splitlines():
    name = line.strip().lower().rstrip(".").lstrip("*.")
    if name:
        names.add(name)

print(f"{len(names)} unique names after normalisation")
Path(path.with_name("candidates-normalised.txt")).write_text(
    "\n".join(sorted(names)) + "\n"
)
```

The script uses only `pathlib`. Lowercasing is safe because DNS names are case-insensitive. Removing a trailing dot matters because some tools emit fully qualified names with a final dot. Stripping a wildcard prefix prevents a log entry such as `*.lab.example.test` from being treated as a literal host.

After normalisation, group names by their evidence. A name seen in two independent sources deserves higher confidence than one seen in a word-list result alone. This confidence label is more useful than a simple true-or-false flag because it guides how much follow-up work is justified.

## Working With Wildcards

A wildcard DNS record answers requests for names that do not have an explicit entry. In a zone with `*.lab.example.test` pointing to an address, a validation script will report that every candidate resolves. That is a false positive: the names do not exist as individual records.

Detecting a wildcard is straightforward. Ask for a name that is very unlikely to exist, such as a random string. If it resolves to the same address as many other candidates, the zone almost certainly has a wildcard. Record that address and exclude it from confirmation unless a name has independent evidence from another source.

Wildcards are not inherently suspicious. They are often used for catch-all web routing or for services that generate subdomains dynamically. The problem they create for enumeration is purely methodological: they break the assumption that a successful resolution proves a distinct host.

## Security Analysis

From an attacker's perspective, each discovered subdomain is another surface to examine. A forgotten staging site may run older software with known weaknesses. A development host may have weaker authentication. A subdomain that points to a third-party service may reveal an integration that was not documented.

From a defender's perspective, enumeration is a way to audit your own exposure. The goal is to find every public name, decide whether it should exist, and assign an owner. Names that nobody claims are candidates for removal.

Detection of adversarial enumeration is difficult when it uses public sources. Active word-list attacks are more visible: a resolver or authoritative server sees a burst of queries for names that do not exist. Monitoring DNS query volume and the ratio of nonexistent answers can reveal this pattern. Rate limiting reduces the effect.

## Legal and Operational Risks

Subdomain enumeration can reveal assets owned by third parties. A name may point to a cloud service or a content delivery network rather than to infrastructure the organisation controls. Those systems are out of scope unless explicitly included. Record the observation and stop.

Operational risk is concentrated in the word-list step. A large list sent at high speed can overload a resolver and looks like an attack. Use small lists, low rates, and an explicit time window in the lab. On any system you do not own, obtain written permission that specifically mentions DNS enumeration.

## Recording Enumeration Evidence

Every candidate should be stored with its source, the time it was observed, and the result of validation. A plain list of names loses the information needed to judge reliability. A simple tab-separated file with columns for name, source, address, and confidence is enough for most exercises and can be imported into a spreadsheet or a Python script.

Confidence can be expressed with three labels. Confirmed means the name resolved and an address was recorded. Unresolved means the source mentioned the name but no address was obtained. Wildcard means the resolution is probably the result of a catch-all record. Keeping these labels separate prevents a wildcard result from being mistaken for a real host later.

## Limitations

No enumeration method is complete. A subdomain that has never been published in a certificate, document, or word list will not be found. A name that uses a very unusual label will not appear in a standard list. A split-horizon DNS setup can hide internal names from an outside observer entirely.

Results also go stale. A name in a certificate log may no longer resolve, and a name in DNS may be removed shortly after a scan. Record the time of each observation so that later changes can be detected rather than mistaken for earlier errors.

## Common Errors

One error is treating a wildcard DNS record as confirmation that every candidate exists. A wildcard answers for any name in the zone, so a naive validation script will report thousands of false positives. Compare answers: if many unrelated names resolve to the same address, suspect a wildcard.

A second is forgetting to normalise names. Certificate logs may return a wildcard entry such as `*.lab.example.test`, and different sources may use different capitalisation. Strip wildcard prefixes and lowercase names before deduplicating.

A third is following a discovered name into active scanning without checking scope. Discovery is observation. Scanning is interaction. Keep the two separate.

## Scope Discipline During Enumeration

Enumeration has a habit of producing surprises. A subdomain may resolve to an address owned by a content delivery network, a cloud provider, or a company acquired by the target. None of those facts automatically places the address in scope. The safe rule is that a discovered name is evidence for further research, not permission to scan.

Record each finding with four fields: the name, the source, the resolved address, and an ownership note. The ownership note can be provisional, such as "third-party provider, verify". When the scope is later reviewed, that note makes it easy to decide which names may be probed. Without it, a later session may treat every discovered name as fair game.

This discipline also helps with reporting. A professional report distinguishes confirmed in-scope assets from observations that were intentionally not tested. That distinction demonstrates control and prevents a reader from assuming that every listed item was scanned.

## Advanced Considerations

At scale, enumeration is continuous and correlated. Results are stored with sources and timestamps, and new names are compared with an approved inventory. A name that appears without a corresponding deployment record becomes an alert. The automation is covered in [[Reconnaissance-Automation]] and the reporting format in [[Reconnaissance-Reporting]].

Another advanced topic is permutation generation. If `api-prod.lab.example.test` exists, related names such as `api-dev` and `api-staging` may also exist. Generating permutations from confirmed names is more effective than a generic word list, but it increases query volume and should be rate-limited carefully.

## Knowledge Check

- Why does DNS not provide a list of all names in a zone?
- Which source is most reliable for historical hostname discovery and why?
- How can a wildcard DNS record mislead validation?
- What is the difference between discovery and scanning in this context?

## References

- [Nmap Reference Guide](https://nmap.org/book/man.html) — Nmap Project, current. Accessed 2026-11-25.
- [RFC 1035: Domain Names, Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF, 1987. Accessed 2026-11-25.
- [RFC 6962: Certificate Transparency](https://www.rfc-editor.org/rfc/rfc6962) — IETF, 2013. Accessed 2026-11-25.
- [OWASP Amass Project](https://github.com/owasp-amass/amass) — OWASP, current. Accessed 2026-11-25.
- [MITRE ATT&CK: Gather Victim Domain Information T1589](https://attack.mitre.org/techniques/T1589/) — MITRE, current. Accessed 2026-11-25.
- [dig Manual](https://linux.die.net/man/1/dig) — Linux man-pages, current. Accessed 2026-11-25.
- [Python socket Documentation](https://docs.python.org/3/library/socket.html) — Python Software Foundation, current. Accessed 2026-11-25.
