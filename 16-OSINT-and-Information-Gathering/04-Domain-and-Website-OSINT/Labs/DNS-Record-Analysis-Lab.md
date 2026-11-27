---
title: DNS Record Analysis Lab
aliases:
  - DNS Record Lab
tags:
  - osint
  - dns
  - lab
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# DNS Record Analysis Lab

> [!info]+ Key idea
>
> This lab queries the core DNS record types for a domain you own, compares cached answers with authoritative data, and turns the results into a short evidence table. The goal is careful interpretation, not a large collection.

Work through the lab in order. Record every command and every answer with a time. Do not replace an empty answer with a guess.

## Objective

After this lab you can:

1. Query A, AAAA, MX, NS, TXT, CNAME, and SOA records with `dig`.
2. Explain the difference between a recursive answer and an authoritative answer.
3. Compare SOA serial numbers across authoritative servers.
4. Identify a DNSSEC signature and interpret the authenticated data flag.
5. Write a finding that separates observation, source claim, and assessment.
6. State the limits of a single DNS observation.

The research question is narrow: which records does an owned zone publish, and do its authoritative servers agree? Answer that question and stop.

## Difficulty

Beginner to intermediate. You need basic command-line skills and a reading knowledge of DNS. The optional Python part needs basic programming. Expect about 60 to 90 minutes, including reading the outputs.

## Prerequisites

- A domain name that you own or administer. A reserved example domain is fine for reading, but it will not produce live answers.
- A Linux or macOS terminal, or Windows with a POSIX shell such as Git Bash.
- Permission to query the authoritative servers of the domain.
- Basic terms from [[DNS-Records-Overview]].

> [!note]+ Before you start
>
> If you do not own a domain, use a local lab zone on a virtual machine. Do not point this lab at a third-party domain. The commands are read-only, but the scope rule still applies.

## Required Tools

| Tool | Purpose | Installation |
|---|---|---|
| `dig` | DNS queries with full detail | `bind-utils` on Linux, `bind` package on macOS |
| `whois` or RDAP client | Find delegated name servers | Often preinstalled |
| Python 3 | Optional parsing script | Preinstalled on many systems |
| `dnspython` | Optional DNS library | `python -m pip install dnspython` |
| Text editor | Evidence log | Any editor |

No scanner or exploit tool is needed. The lab uses ordinary read-only queries.

## Environment Setup

1. Create a working folder, for example `dns-lab`.
2. Create a file named `evidence.md` in that folder. Use it for commands, times, and answers.
3. Set a shell variable so commands are consistent.

```bash
export LAB_DOMAIN="example.com"
mkdir -p dns-lab
cd dns-lab
```

Replace `example.com` with the domain you own. The `export` command sets a variable for the current shell. `mkdir -p` creates a folder without an error if it exists. `cd` changes into it.

4. Create a virtual environment for the optional Python part.

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install dnspython
```

On Windows, activate with `.venv\Scripts\Activate.ps1` instead of `source`. A virtual environment keeps the lab library separate from other projects.

## Scope and Authorization

> [!warning]+ Scope
>
> Query only a domain you own or administer. Do not attempt zone transfers against any third-party server. Do not scan address ranges. Do not probe hosts discovered in the records. Stop if a query produces an unexpected error and you are unsure why.

Allowed activity: read-only DNS queries, including direct queries to your own authoritative servers. Not allowed: zone transfers outside your own lab, brute-force name guessing on third-party zones, and connection tests to discovered services. Keep raw answers in a local file. Do not publish contact data from registration records.

## Procedure

1. Write the research question at the top of `evidence.md`. Add the date and your timezone.
2. Query each core record type through a recursive resolver. Save all answers.
3. Read the delegated name servers from an RDAP or WHOIS record.
4. Query each authoritative server directly with a non-recursive request.
5. Compare the SOA serial number from each server.
6. Repeat one query with `+dnssec` and record the flags.
7. Check for a wildcard by querying an unlikely name under your domain.
8. Build an evidence table with one row per record type.
9. Write one short finding and one limitation statement.

The order matters. Step 2 shows what most users see. Step 4 shows what the zone says. Without both, a difference between them cannot be interpreted.

## Commands and Code

### Query the core record types

```bash
for TYPE in A AAAA MX NS TXT CNAME SOA; do
  echo "--- $TYPE ---"
  dig +short "$TYPE" "$LAB_DOMAIN"
done
```

The loop runs one query per type. `echo` labels each section. `+short` prints only answers. Expected output is a label followed by zero or more values. An empty section is valid. Record it as "no answer" rather than leaving it blank.

### Check the delegation

```bash
curl -sS "https://rdap.org/domain/$LAB_DOMAIN" | python -m json.tool | head -n 60
dig +short NS "$LAB_DOMAIN"
```

The first command reads registration data in JSON. The second reads the live NS set. Compare the two name server lists. Expected output from the first command is a structured record. If the service returns an error, note it and continue with the DNS list.

### Ask authoritative servers directly

```bash
dig @ns1.example.com "$LAB_DOMAIN" SOA +norecurse
dig @ns2.example.com "$LAB_DOMAIN" SOA +norecurse
```

Replace the server names with the ones from your zone. `+norecurse` prevents the server from answering on behalf of another zone. Expected output includes an SOA record with a serial number and four timers. Compare serials across servers. A difference is an observation about replication state.

### Check DNSSEC

```bash
dig +dnssec "$LAB_DOMAIN" A
dig +short DNSKEY "$LAB_DOMAIN"
dig +short DS "$LAB_DOMAIN"
```

The first command requests signatures. Look in the header for the `ad` flag. The second shows public keys. The third shows the parent's delegation signer record. Expected output varies by zone. An unsigned zone will show no RRSIG or DS. That is a valid result.

### Optional Python check

```python
import dns.resolver
import os

domain = os.environ["LAB_DOMAIN"]
for rtype in ("A", "AAAA", "MX", "NS", "TXT", "CNAME", "SOA"):
    try:
        answer = dns.resolver.resolve(domain, rtype)
        for item in answer:
            print(rtype, item.to_text())
    except (dns.resolver.NoAnswer, dns.resolver.NXDOMAIN):
        print(rtype, "no answer")
```

The script sends one query per type. `NoAnswer` means the name exists but has no record of that type. `NXDOMAIN` means the name does not exist. Expected output is a few lines per type. Code in this lab is `NOT_TESTED`; treat the described output as illustrative.

## Expected Output

No captured output is provided here. Your results will depend on your zone. Expect the following shapes.

- A lines contain dotted decimal addresses.
- AAAA lines contain compressed IPv6 addresses.
- MX lines contain a preference and a host name.
- NS and CNAME lines contain host names.
- TXT lines contain quoted strings.
- SOA contains a primary server, a mailbox, a serial, and four numbers.
- Authoritative serials should be equal. A lower value on one server means that server has an older copy.
- A DNSSEC response may include RRSIG records and an `ad` flag if your resolver validates.

Write raw answers into a file before summarising them. Do not retype a value from memory. An empty answer is still evidence.

## Interpretation

Classify each item before writing a conclusion.

- An observed fact is what a command returned at a stated time.
- A source claim is the meaning of a field, such as a creation date or a contact string.
- A corroborated finding appears in two independent sources. For serials, each authoritative server is a separate source.
- An assessment is a conclusion such as "both servers serve the same zone version".

If your recursive and authoritative answers differ, record both. Likely causes include caching, a recent change, and traffic management. Do not choose one explanation without evidence. If one server has a lower serial, say that it serves an older copy. Do not call it an attack or a breach.

A wildcard result is important. If the unlikely name resolves, mark candidate subdomains as unverified. A wildcard answer does not identify a real host.

### A worked example of interpretation

Suppose your A query through a recursive resolver returns one address, and the same query against your authoritative server returns two. A careful note says the recursive resolver returned one address at the stated time, and the authoritative server returned two at the stated time. The assessment says the recursive answer may be incomplete or cached. The limitation says the resolver's cache state was not available. The note does not say the zone is broken.

Suppose the SOA serial on the second authoritative server is lower by a small amount. The note records both serials. The assessment says that server serves an older copy. A second check a few minutes later can show whether it catches up. If it does not, the note records a persistent difference. The cause remains unknown without server logs.

Suppose the DNSKEY query returns a key but the DS query returns nothing. The note records both results. The assessment says the zone publishes a key but has no parent link in that view. The limitation says the parent may publish the record under a different name or the query may have used the wrong zone. Additional checks are needed before a conclusion.

### Evidence table template

| Record type | Recursive answer | Authoritative answer | Time | Agreement |
|---|---|---|---|---|
| A | Recorded | Recorded | Recorded | Yes or no |
| AAAA | Recorded | Recorded | Recorded | Yes or no |
| MX | Recorded | Recorded | Recorded | Yes or no |
| NS | Recorded | Recorded | Recorded | Yes or no |
| TXT | Recorded | Recorded | Recorded | Yes or no |
| SOA serial | Recorded | Recorded | Recorded | Yes or no |

Use one row per type. Add a source column when you query more than one authoritative server. Keep the raw output files referenced by name. A table without raw evidence cannot be checked later.

### Reporting habit

Write the finding in two sentences. The first states the observation. The second states the assessment with a confidence level. For example: both authoritative servers returned the same SOA serial at the stated time. The zone appears consistent across those servers at that time. Then add one sentence of limitations. This short structure keeps the report honest and readable.

## Limitations

- A single answer shows configuration at one moment.
- Recursive resolvers may return cached values.
- A short TTL makes answers unstable.
- Content delivery networks can return different answers by region.
- A missing record type is not proof of a missing service.
- DNSSEC validation depends on the resolver and its trust anchors.
- This lab does not test reachability. No service was contacted beyond DNS.

Write these limits in your report, not only in your notes. A reader needs them beside the finding.

## Cleanup

1. Save `evidence.md` and the raw output files in your study folder.
2. Deactivate the Python virtual environment with `deactivate`.
3. Remove the virtual environment folder if you no longer need it.
4. Unset the shell variable with `unset LAB_DOMAIN`.
5. Do not delete evidence. Evidence is the product of the lab.
6. Check that no API keys or personal contact details appear in saved files.

## Review Questions

1. Why is an authoritative answer stronger evidence than a cached recursive answer?
2. What does a lower SOA serial on one authoritative server suggest?
3. Why can a domain receive email without an MX record?
4. What does the authenticated data flag prove, and what does it not prove?
5. How does a wildcard affect a list of discovered subdomains?
6. Why should an empty answer be recorded rather than omitted?
7. Which step in this lab is direct interaction, and which steps are passive?

## References

- [RFC 1035 — Domain names: implementation and specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF, 1987. Accessed 2026-11-27.
- [RFC 2308 — Negative caching of DNS queries](https://www.rfc-editor.org/rfc/rfc2308) — IETF, 1998. Accessed 2026-11-27.
- [RFC 8499 — DNS terminology](https://www.rfc-editor.org/rfc/rfc8499) — IETF, 2019. Accessed 2026-11-27.
- [ISC BIND 9 documentation hub](https://www.isc.org/bind/) — Internet Systems Consortium. Accessed 2026-11-27.
- [dnspython documentation](https://dnspython.readthedocs.io/) — dnspython project. Accessed 2026-11-27.
- [IANA DNS parameters](https://www.iana.org/assignments/dns-parameters/dns-parameters.xhtml) — IANA. Accessed 2026-11-27.
