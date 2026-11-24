---
title: WHOIS and RDAP Command-Line Usage
aliases:
  - whois Command
  - RDAP CLI Tools
tags:
  - linux
  - ethical-hacking
  - reconnaissance
  - whois
  - command-reference
type: tool
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# WHOIS and RDAP Command-Line Usage

> [!info]+ Key idea
>
> The `whois` command sends a port 43 query and prints the server's text response, following referrals automatically, while RDAP is queried from the command line with HTTP tools such as curl against an endpoint discovered through the IANA bootstrap registry.

## The whois command

The standard client on Linux and macOS is `whois`. It connects to the appropriate WHOIS server on TCP port 43, sends a query, and prints the reply. It also knows how to follow referrals: when a registry server returns a pointer to a registrar's server, the client queries the second server and displays the fuller record. This referral handling is the main reason to prefer the real client over a hand-written socket script.

On Ubuntu 24.04 and Kali 2025.x, install or check it with:

```bash
sudo apt update
sudo apt install whois
whois --version
```

Purpose: install and verify the WHOIS client. Prerequisites: administrative rights for installation. Expected output: a version string. Common errors: a package name difference on other distributions, or no network access to the repository. Verification: run `whois -h` or consult `man whois` for the installed option set.

> [!note]+ Check your client's help
>
> Option names and behaviour vary between the Debian and macOS implementations of `whois`. Always check `man whois` or `whois -h` on your system before relying on a specific flag. The examples below use common forms found in the Debian-derived client used by Ubuntu and Kali.

## Basic domain queries

The simplest query takes a domain name:

```bash
whois example.com
```

Purpose: retrieve the registration record for a domain. Syntax: `whois <domain>`. Required privileges: none. Expected output: a text record with registrar, dates, name servers, status, and possibly contact fields. Practical example: query a domain you own to compare the record with what you know. Common errors: a referral message, a rate-limit notice, or sparse output because of redaction. Security implications: the query goes to a registry or registrar server in the clear. Verification: compare with an RDAP response where available.

To query a specific server rather than letting the client choose, use the `-h` (host) option:

```bash
whois -h whois.example-registry.test example.com
```

Purpose: send the query to a chosen WHOIS server. Syntax: `whois -h <server> <query>`. Expected output: whatever that server returns. Common errors: an unreachable server or a server that does not hold the record. Security implications: you are choosing who receives your query, so use trusted servers. This form is useful when following a referral manually or when testing a lab server you operate. The hostname shown is a placeholder.

To suppress referral following and see the raw reply from the first server, many clients support a `-p` (port) option combined with a no-referral flag, but names vary. Check your local manual. The general idea is useful when debugging: seeing the raw referral tells you which server the client would have contacted next.

## Querying addresses and ASNs

The same client accepts IP addresses and autonomous system numbers:

```bash
whois 192.0.2.10
whois AS64500
```

Purpose: retrieve registration data for an address or ASN. Syntax: `whois <address>` or `whois AS<number>`. Expected output: the containing block's registration record, or a notice that no public record exists. Common errors: no record for documentation or private ranges, a referral, or an unsupported ASN format. Use documentation ranges for safe practice and real ranges only within authorized investigation. See [[IP-WHOIS]] and [[ASN-Information]] for interpretation.

## Useful options

Common options in the Debian-derived client include the following, subject to your local manual. The `-h` option selects a server. The `-p` option selects a port, which is rarely needed because the default is 43. The `-a` option follows referrals, which is often the default. The `-d` option requests a brief or verbose variant depending on implementation, and `-r` may disable referral following; confirm locally. The `-I` option in some clients looks up the server for a query without performing the query itself, which is handy for debugging server selection.

Because option semantics differ across implementations, the safest practice is to read `man whois` on the system you are using and test each option against a domain you own.

## Saving and processing output

Redirect output to a file for later analysis:

```bash
whois example.com > /tmp/example-whois.txt
```

Purpose: save a raw WHOIS record. Syntax: standard shell redirection. Expected output: no screen output; the file contains the record. Verification: open the file and confirm it contains a complete record. Security note: the file may contain personal-style strings, so store it appropriately and delete it when done.

Simple text processing helps extract fields:

```bash
grep -i '^registrar:' /tmp/example-whois.txt
grep -iE '^(creation|registry expiry|updated) date:' /tmp/example-whois.txt
```

Purpose: extract registrar and date lines from a saved record. Syntax: `grep -i` for case-insensitive matching, with `-E` for extended patterns. Expected output: matching lines, if the registry uses those exact labels. Common errors: different field names in other registries, or no match because of redaction or thin-registry referral. Verification: inspect the whole file to confirm the labels. For reliable extraction across registries, use RDAP and JSON parsing rather than text matching; see [[Python-Automation-Whois]].

## Querying RDAP from the command line

RDAP is an HTTP protocol, so a general HTTP client works. First find the authoritative server from the IANA bootstrap registry, then request the appropriate path.

```bash
curl -s https://data.iana.org/rdap/dns.json -o /tmp/dns-bootstrap.json
python -c 'import json; d=json.load(open("/tmp/dns-bootstrap.json")); print([s for e,s in d["services"] if "com" in e][:1])'
```

Purpose: fetch the IANA domain bootstrap registry and find base URLs for the `com` entry. Prerequisites: `curl` and Python 3.11 or newer. The code loads the JSON registry, searches the services array for an entry containing `com`, and prints the associated URL list. Expected output: a list of base URLs. Common errors: a changed registry layout or no network access. Verification: open the JSON file and inspect the services array. This approach is more robust than hard-coding a registry URL, which can change.

With a base URL, query the domain path and request the RDAP media type:

```bash
curl -s -H 'Accept: application/rdap+json' \
  https://rdap.example-registry.test/v1/domain/example.com \
  -o /tmp/example-rdap.json
python -m json.tool /tmp/example-rdap.json | head -n 40
```

Purpose: fetch and inspect an RDAP domain response. Syntax: `-H` sets the Accept header and `-o` saves the body. Required privileges: none. Expected output: a JSON file whose first lines show `rdapConformance` and `objectClassName`. Common errors: a 404 because the base URL is wrong, a TLS error, or an empty file. Security implications: the query goes to the RDAP server. Verification: confirm the file parses and contains the expected domain. The base URL is a placeholder; obtain the real one from the bootstrap registry.

Other useful paths follow the RFC 9082 pattern: `/ip/<address>`, `/autnum/<asn>`, `/nameserver/<name>`, and `/entity/<handle>`. See [[RDAP]] for the RFC map and [[IP-WHOIS]] and [[ASN-Information]] for interpretation.

## Choosing between WHOIS and RDAP

Use `whois` for a quick human-readable answer, especially when you need to follow registrar referrals in older thin-registry setups. Use RDAP when you need reliable structured data, automation, or consistent fields across registries. RDAP is generally the better choice for scripts because its JSON can be parsed deterministically, whereas WHOIS text requires registry-specific heuristics. Record which method you used, because the two can disagree when one is stale.

## Troubleshooting command-line queries

If a WHOIS query returns a referral only, let the client follow it or query the named server with `-h`. If output is sparse, assume redaction. If a rate-limit message appears, stop and wait; do not retry aggressively. If an RDAP request returns 404, re-check the bootstrap registry rather than guessing a URL. If a parser fails, inspect the actual JSON structure. If the Accept header is ignored, the server may still return RDAP JSON; validate the body. More diagnostics are in [[Limitations-Whois]] and [[Troubleshooting-Harvester]] where tool behaviour overlaps.

## Security and privacy notes

WHOIS sends queries in clear text on port 43, so never include sensitive information in a query. RDAP over HTTPS protects the transport, but the server still sees what you ask. Respect terms of service and rate limits for both. Store saved records where only authorized people can read them, and delete them when the task is complete. Query only domains, addresses, and ASNs within authorized scope.

## Summary

The `whois` command sends a port 43 query and prints the server's text reply, following referrals to registrars and accepting domains, addresses, and ASNs. Its options vary by implementation, so check the local manual. RDAP is queried with HTTP tools against an endpoint discovered from the IANA bootstrap registry, using paths such as `/domain/`, `/ip/`, and `/autnum/` and the `application/rdap+json` media type. Use WHOIS for quick human answers and RDAP for structured automation, and keep queries within authorized scope.

## Worked example: a complete lookup session

A realistic session combines several commands and records each result. Use a domain, address, and ASN that are within your authorized scope.

Start by saving the raw WHOIS record:

```bash
whois example.com > /tmp/example-whois.txt
```

Then extract the fields you care about with case-insensitive matching:

```bash
grep -iE 'registrar:|name server:|creation date:|registry expiry date:|status:' /tmp/example-whois.txt
```

Purpose: pull key fields from a saved record. Expected output: matching lines in whatever order the registry used. Common errors: different labels in another registry, or no matches because of a referral-only response. Verification: read the full file to confirm the labels.

Next discover an RDAP base URL from the IANA registry and query it, as shown earlier. Save the response and inspect it:

```bash
python -m json.tool /tmp/example-rdap.json | grep -E 'objectClassName|eventAction|port43'
```

Purpose: show the object class, event actions, and legacy WHOIS server from an RDAP response. Expected output: matching JSON lines. Common errors: the file is not JSON because the wrong extension was used, or the response is an error page. Verification: confirm `rdapConformance` appears in the file.

Finally, write a short note with the date, the two methods, the source endpoints, and any disagreements. For example, the WHOIS record and RDAP response may list the same name servers but different update times because one source is cached. Recording the discrepancy is more useful than silently choosing one.

This session produces a small, defensible artifact: raw records, extracted fields, and a summary that states where each fact came from. It is the command-line equivalent of the evidence discipline used throughout this module.

## Differences between clients

The `whois` implementation on Debian-derived systems is not identical to the one on macOS or other Unix variants. Options such as `-h`, `-p`, and referral flags differ in name and meaning. If a command from a tutorial fails, check `man whois` on your own system. The underlying protocol is standardized by RFC 3912, but the client interface is not.

For RDAP there is no single standard client; you use a general HTTP tool or a library. That flexibility is useful but means you must construct URLs correctly and set the Accept header. The IANA bootstrap registries remove the guesswork about which server to ask.

## Common mistakes and misconceptions

One mistake is assuming the first WHOIS response is the complete record. Thin registries return a referral that the client normally follows. Another is hard-coding an RDAP base URL; use the bootstrap registry. A third is treating a 404 from RDAP as proof the domain does not exist; it may mean the wrong endpoint.

## Knowledge check

1. Which port does the WHOIS client contact? Answer: TCP port 43.
2. What does the `-h` option commonly do? Answer: selects a specific WHOIS server; confirm in your local manual.
3. What is the RDAP media type? Answer: application/rdap+json.
4. Where do you find an authoritative RDAP base URL? Answer: the IANA bootstrap registry for the resource type.
5. Why save raw responses? Answer: so findings can be traced to a source and re-examined later.

## Key terms and study notes

Client: a program that sends a query and displays the response.
Referral: a response pointing to another server that holds fuller data.
Port 43: the TCP port defined by RFC 3912 for WHOIS.
Server list: the built-in or maintained mapping from query type to server used by a WHOIS client.
HTTP client: a general tool such as curl used to send RDAP requests.
Base URL: the prefix of an RDAP endpoint to which a query path is appended.
Query path: the standardized suffix such as /domain/name defined by RFC 9082.
Accept header: an HTTP header requesting the application/rdap+json media type.
Bootstrap registry: an IANA-published JSON file mapping resources to RDAP servers.
Redirect: an HTTP response directing a client to another location, which curl may need to follow.
Stdout and stderr: the two output streams used by command-line tools, useful for separating results from diagnostics.
Redirection: shell syntax that sends output to a file rather than the screen.

Command-line fluency is a multiplier for every other skill in this domain. Being able to save a raw response, extract a field, and validate a file means you can reproduce a result and share it precisely. It also makes troubleshooting easier, because you can compare the client's behaviour with a direct query and see where the difference arises.

A useful habit is to keep two files for every lookup: the raw response and a short summary that records the command, the endpoint, the date, and your interpretation. The raw file is authoritative; the summary is an aid. If they disagree later, the raw file wins. This is the same evidence discipline used in the reporting templates from Module 9.

Remember that the command line is also an authorization boundary. A loop that queries thousands of domains is easy to write and may violate provider terms or data-protection rules. Keep queries focused on authorized resources, respect rate limits, and stop when a provider asks you to.

## Quick reference: common commands

| Task | Command family | Notes |
|---|---|---|
| Domain record | whois example.com | Client follows referrals by default |
| Specific server | whois -h server query | Confirm flag in local manual |
| Address record | whois 192.0.2.10 | Returns the containing block |
| ASN record | whois AS64500 | Private ASNs have no public record |
| Save output | whois example.com > file | Raw response becomes evidence |
| Filter fields | grep -i pattern file | Labels differ between registries |
| Fetch bootstrap | curl -s https://data.iana.org/rdap/dns.json | One registry per resource type |
| RDAP query | curl with Accept header | Base URL from bootstrap, not guessed |
| Validate JSON | python -m json.tool file | Confirms the file parsed correctly |

This table is a memory aid, not a replacement for the local manual. Option names vary between client implementations, and RDAP endpoints change, so always confirm both against your environment. The habit worth keeping is the workflow: discover the endpoint, query, save, validate, and record the source.

## References

- [whois(1) manual page](https://linux.die.net/man/1/whois) — Linux man-pages project, current. Accessed 2026-11-25.
- [RFC 3912: WHOIS Protocol Specification](https://www.rfc-editor.org/rfc/rfc3912) — L. Daigle, IETF, September 2004. Accessed 2026-11-25.
- [RFC 9082: RDAP Query Format](https://www.rfc-editor.org/rfc/rfc9082) — S. Hollenbeck, A. Newton, IETF, June 2021. Accessed 2026-11-25.
- [RFC 7480: HTTP Usage in RDAP](https://www.rfc-editor.org/rfc/rfc7480) — A. Newton, B. Ellacott, N. Kong, IETF, March 2015. Accessed 2026-11-25.
- [IANA RDAP Registries](https://data.iana.org/rdap/) — IANA, current. Accessed 2026-11-25.
- [curl Documentation](https://curl.se/docs/) — curl project, current. Accessed 2026-11-25.
