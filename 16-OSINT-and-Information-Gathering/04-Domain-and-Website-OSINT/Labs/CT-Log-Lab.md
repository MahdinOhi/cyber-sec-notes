---
title: CT Log Lab
aliases:
  - Certificate Transparency Lab
tags:
  - osint
  - certificates
  - lab
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# CT Log Lab

> [!info]+ Key idea
>
> This lab queries public Certificate Transparency logs for a domain you own, extracts and deduplicates names, separates wildcard patterns, and verifies candidate names with DNS.

The lab treats a log entry as evidence of issuance. It does not treat an entry as proof of a live host.

## Objective

After this lab you can:

1. Query a public CT log search service for a domain.
2. Extract names from the `name_value` field.
3. Normalise, deduplicate, and separate wildcard patterns.
4. Verify candidate names with DNS.
5. Record which names are observed, verified, and unverified.
6. Explain the limits of CT data as a source of subdomains.

The research question is: which names appear in public certificate records for a domain I own, and which of those names currently publish DNS records?

## Difficulty

Intermediate. Expect 60 to 90 minutes. The main path uses `curl` and `jq`; the Python path is optional.

## Prerequisites

- A domain you own or administer.
- `curl` and `jq` available in your shell.
- Python 3 for the optional script.
- Reading of [[Certificate-Transparency]] and [[Subdomain-Discovery]].

> [!note]+ Scope of the data
>
> A CT entry shows that a certificate was logged. It does not show that a host is live. Keep that distinction throughout the lab.

## Required Tools

| Tool | Purpose | Installation |
|---|---|---|
| `curl` | Query the log search service | Preinstalled on many systems |
| `jq` | Extract JSON fields | Package manager |
| `sort`, `tr` | Normalise and deduplicate | Built into POSIX shells |
| `dig` | Verify candidate names | `bind-utils` or `bind` |
| Python 3 | Optional query script | Preinstalled |
| Text editor | Evidence log | Any editor |

No scanner or crawler is needed. The lab uses public log queries and read-only DNS checks.

## Environment Setup

1. Create a folder named `ct-lab` with a file named `evidence.md`.
2. Set the domain variable.

```bash
export LAB_DOMAIN="example.com"
mkdir -p ct-lab
cd ct-lab
```

Replace the example with your own domain. Record the date and timezone at the top of the evidence file.

3. Check that the log search service is reachable.

```bash
curl -sS --max-time 30 'https://crt.sh/?q=example.com&output=json' | head -c 400
```

Expected output is the beginning of a JSON array. A slow response is normal. Do not retry rapidly. If the service is unavailable, note it and use another public log search service. Record the service name.

## Scope and Authorization

> [!warning]+ Scope
>
> Query public logs for a domain you own or for an organisational domain in a lawful research task. Do not probe discovered hosts. Do not test logins or look for private paths. Do not use the results to find vulnerable systems. Respect service rate limits.

Allowed: public log queries and DNS verification for names under your domain. Not allowed: port scanning, web crawling of discovered hosts, attempts to access non-public resources, and queries aimed at finding secrets.

## Procedure

1. Write the research question and the time in `evidence.md`.
2. Query a public log search service and save the raw JSON.
3. Extract all values from the `name_value` field.
4. Split values that contain several names and remove whitespace.
5. Normalise names to lowercase without a trailing dot.
6. Separate wildcard patterns from exact names.
7. Deduplicate exact names and keep the source for each.
8. Verify each exact name with DNS.
9. Record all outcomes, including empty answers.
10. Write a finding with a limitations statement.

Do not guess hosts from wildcard patterns. A wildcard is one pattern, not a list of subdomains.

## Commands and Code

### Save the raw response

```bash
curl -sS --max-time 60 "https://crt.sh/?q=$LAB_DOMAIN&output=json" > ct-response.json
python -m json.tool ct-response.json | head -n 80
```

The first command saves one response. The second formats it. Expected output is a JSON array of certificate records. Fields commonly include `common_name`, `name_value`, `logged_at`, and `id`. An empty array means no match in that service's view. A slow response is normal.

### Extract and normalise names

```bash
jq -r '.[].name_value' ct-response.json | tr ',' '\n' | sed 's/^ *//;s/ *$//' | tr '[:upper:]' '[:lower:]' | sort -u > names.txt
```

`jq` selects the name field. `tr` splits comma separated values. `sed` removes surrounding whitespace. The next `tr` lowercases names. `sort -u` removes duplicates. Expected result is a file with one name per line. No terminal output should appear. Check the file with a text editor before continuing.

### Separate wildcards

```bash
grep '^\*' names.txt > wildcards.txt
grep -v '^\*' names.txt > exact-names.txt
```

The first command keeps names beginning with an asterisk. The second keeps the rest. Expected output is no terminal text. Wildcard patterns are recorded as patterns. Do not expand them into host lists.

### Verify with DNS

```bash
while read -r name; do
  answer=$(dig +short A "$name" | tr '\n' ' ')
  echo "$name A $answer"
done < exact-names.txt > dns-check.txt
```

The loop sends one query per exact name. `dig +short` prints answers. `tr` joins multiple answers on one line. Expected result is a file where each line contains a name and its answer. An empty answer field is a valid observation. Use a modest list and do not loop rapidly.

### Optional Python script

```python
import json
import urllib.parse
import urllib.request

domain = "example.com"
params = urllib.parse.urlencode({"q": domain, "output": "json"})
url = "https://crt.sh/?" + params
request = urllib.request.Request(url, headers={"User-Agent": "osint-study/1.0"})
with urllib.request.urlopen(request, timeout=60) as response:
    data = json.load(response)

names = set()
for entry in data:
    for value in entry.get("name_value", "").split("\n"):
        cleaned = value.strip().lower().rstrip(".")
        if cleaned:
            names.add(cleaned)
for name in sorted(names):
    print(name)
```

`urlencode` builds the query safely. `urlopen` performs one request. The set removes duplicates. `rstrip` removes a trailing dot. Expected output is sorted names, one per line. A timeout means the service was slow. Code in this lab is `NOT_TESTED`; treat the described output as illustrative.

## Expected Output

No captured output is fabricated here. Expect the following shapes.

- The raw JSON is an array of certificate records.
- The name list contains exact names and wildcard patterns.
- A wildcard looks like an asterisk and a dot followed by a domain.
- Exact names may include the registered domain and subdomains.
- The DNS check file contains one line per name, with an address or an empty answer.
- A name may appear several times in the JSON because of renewals. Deduplication removes repeats.

Do not delete names with empty DNS answers. They are historical leads.

## Interpretation

Use four labels in the evidence log.

- Observed means a log service returned the name.
- Corroborated means two log services returned the same name.
- Verified means DNS returned an answer for the name at the stated time.
- Pattern means the entry is a wildcard and no host list was inferred.

A certificate entry proves issuance at a logged time. It does not prove that a service was deployed. A name verified in DNS is a currently published name. A name with no DNS answer may have been retired or never used. Both outcomes are normal.

### Worked example of a wildcard

Suppose the log returns `*.example.com` and no exact subdomains. The note records one wildcard pattern. It does not list guessed names. The limitation says a wildcard covers one label level and does not identify hosts. A passive DNS source would be needed to find names that matched it.

### Worked example of duplicate entries

Suppose the JSON contains three records for the same name with different serial numbers. The note records that renewals produced three certificates. The deduplicated name list contains one entry. The report counts distinct names separately from certificate entries. Mixing the two counts would overstate discovery.

### Evidence table template

| Name | Source | Log time | DNS result | Label |
|---|---|---|---|---|
| Exact name | Named service | Recorded | Address returned | Verified |
| Exact name | Named service | Recorded | No answer | Observed |
| Wildcard pattern | Named service | Recorded | Not applicable | Pattern |

Add a column for a second log service when you use one. Keep the raw JSON file referenced by name.

### Extra depth on name extraction

The `name_value` field is the richest part of a log record. It can hold one name or several names separated by newline characters. Some services also fill the `common_name` field. That field is legacy and may contain only one name. Prefer `name_value` for discovery and record `common_name` separately if it differs.

A name may appear with a leading asterisk. That is a wildcard pattern. A name may also appear with a trailing dot. Remove the trailing dot before deduplication, because `example.com` and `example.com.` are the same name. Lowercase everything because DNS names are case insensitive. Keep the original values in the raw file so the normalisation can be checked.

A service may return the same certificate many times. Each renewal produces a new entry with a new serial number. The name set may not change. Count distinct names after normalisation. If you also want to count certificates, count distinct serial numbers. State which count you are reporting.

### Extra depth on verification

DNS verification sends one query per name. A result with an address confirms that the name publishes a record at that time. A result with no answer is not proof that the name is false. A certificate can exist for a planned name. A name can be retired after certification. Keep the name in the historical section of the table.

Check for a wildcard before interpreting many empty answers. Query one unlikely name under your domain. If it returns an address, a wildcard may be active. Mark the set as uncertain and record the wildcard test. On a domain you own, an authorised zone export gives the definitive list of current names.

### Reporting habit

Write the finding in three sentences. First, state how many distinct names were found in the log service. Second, state how many were verified in DNS. Third, state how many wildcard patterns were recorded. Add one limitation sentence about coverage and the meaning of a log entry. Do not include guessed hosts.

## Limitations

- Log search services have incomplete coverage.
- A certificate may be logged but never deployed.
- An expired certificate remains in the log.
- Wildcards are patterns, not hosts.
- Renewals create duplicate entries.
- DNS verification shows one moment and may be cached.
- The lab does not test reachability or content.
- Resolution through a recursive resolver may return a cached answer from before a recent DNS change.

## Cleanup

1. Keep `evidence.md`, `ct-response.json`, `names.txt`, `wildcards.txt`, `exact-names.txt`, and `dns-check.txt`.
2. Unset the shell variable with `unset LAB_DOMAIN`.
3. Check saved files for accidental personal data.
4. Close browser tabs used for log searches.
5. Do not delete evidence. It is the product of the lab.

## Review Questions

1. What does a CT log entry prove?
2. Why is a wildcard not a list of subdomains?
3. Why do renewals create duplicate entries?
4. What is the difference between an observed name and a verified name?
5. Why should an empty DNS answer be kept in the log?
6. How would a second log service improve the finding?
7. Why must the lab avoid probing discovered hosts?

## References

- [RFC 6962 — Certificate Transparency](https://www.rfc-editor.org/rfc/rfc6962) — IETF, 2013. Accessed 2026-11-27.
- [RFC 9162 — Certificate Transparency version 2.0](https://www.rfc-editor.org/rfc/rfc9162) — IETF, 2021. Accessed 2026-11-27.
- [Certificate Transparency project](https://certificate.transparency.dev/) — CT project. Accessed 2026-11-27.
- [crt.sh certificate search](https://crt.sh/) — Sectigo. Accessed 2026-11-27.
- [RFC 1035 — Domain names: implementation and specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF, 1987. Accessed 2026-11-27.
- [ISC BIND 9 documentation hub](https://www.isc.org/bind/) — Internet Systems Consortium. Accessed 2026-11-27.
