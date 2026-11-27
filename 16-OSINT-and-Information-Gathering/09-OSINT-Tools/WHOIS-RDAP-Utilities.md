---
title: WHOIS and RDAP Utilities
aliases:
  - WHOIS Utilities
  - RDAP Utilities
tags:
  - osint
  - tools
  - domains
  - registration
type: tool
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# WHOIS and RDAP Utilities

> [!info]+ Key idea
>
> WHOIS and RDAP utilities query public registration data for domains and network resources. RDAP is the modern replacement for WHOIS. Registration data is a claimed record with limits, not proof of control or identity.

This note covers the utilities and protocols, not the theory of registration. See `[[WHOIS]]` and `[[RDAP]]` for the concepts.

## Purpose and Use Cases

### What the tools do

A WHOIS client sends a text request to a WHOIS server and displays the text reply. An RDAP client sends an HTTP request to an RDAP server and displays structured data, usually JSON. Both return registration information such as registrar, dates, name servers, and status.

### Modern protocol status

ICANN states that RDAP is the replacement for WHOIS. All generic top-level domain registries and registrars are required to provide RDAP service under the gTLD RDAP Profile. As of 28 January 2025, they are no longer required to provide WHOIS service, except for `.com`, `.name`, and `.post`. Prefer RDAP for new work.

RFC 3912 defines WHOIS as a TCP-based text protocol on port 43. The RFC notes that WHOIS lacks internationalisation, access control, integrity, and confidentiality. RFC 7484 defines RDAP and its HTTP-based approach.

> [!warning]+ Boundary
>
> Registration data may contain personal details. Use it for owned or authorised domains. Do not collect or publish private contact data. Respect rate limits and service terms.

## Features

### WHOIS utilities

- Command-line query by domain, IP address, or ASN.
- Plain text output that varies between registries.
- Referral to the authoritative server.

### RDAP utilities

- Structured JSON output.
- A standard bootstrap process to find the authoritative server.
- Internationalisation support.
- HTTP status codes and machine-readable errors.

### Bootstrap

RDAP clients use a bootstrap registry to map a domain suffix or an IP range to the correct server. This avoids guessing a server address. ICANN and IANA publish bootstrap data.

## Architecture and Working Method

### WHOIS transaction

RFC 3912 describes a simple transaction. The client opens a TCP connection to port 43, sends a text query ending with carriage return and line feed, reads the reply until the server closes the connection, then closes its side. The reply is human-readable text.

```mermaid
flowchart TD
  A["Operator enters a domain"] --> B["Client finds the correct server"]
  B --> C["Client sends a text query on port 43"]
  C --> D["Server replies with text"]
  D --> E["Client displays the reply"]
  E --> F["Operator records source and time"]
```

The client finds a server through referral or a local list. A wrong server returns an error or a thin result.

### RDAP transaction

An RDAP client performs an HTTP GET against an RDAP server path such as `/domain/EXAMPLE.COM`. The response is JSON with objects for the registration, entities, events, and links. The status code tells the client whether the query succeeded.

```mermaid
flowchart TD
  A["Operator enters a domain"] --> B["Client maps suffix to RDAP server"]
  B --> C["Client sends an HTTP GET"]
  C --> D["Server returns JSON or an error"]
  D --> E["Client parses structured fields"]
  E --> F["Operator records source and time"]
```

Structured output makes RDAP easier to parse and compare. It also makes gaps visible, because a field that is absent is clearly absent.

### What the data means

A registrar field names the organisation that registered the domain. It does not prove who operates the website. A creation date records registry activity, not the start of a project. Privacy services may replace contact details. Registration data is a claim from a registry or registrar.

## Installation and Dependencies

### WHOIS client

Many systems include a `whois` client. Check with:

```bash
whois --version
```

On some minimal systems, install the package with the operating system package manager. Package names differ by platform. Use the official package repository.

### RDAP client

Use `curl` for simple queries, or a dedicated client such as `icann-rdap` if an official package is available for the platform. `curl` is available on most systems.

### Dependencies

- Network access to port 43 for WHOIS.
- HTTPS access for RDAP.
- `jq` for parsing JSON is helpful but optional.
- No API key for public registration data.

### Common errors

- Port 43 blocked by a local network.
- A WHOIS server that requires a specific query form.
- An RDAP server returning 404 for an unknown object.
- A rate limit response from the server.

## Basic Usage

WHOIS query:

```bash
whois example.com
```

Expected output is a text block with registrar, dates, name servers, and status lines. The exact format depends on the registry.

RDAP query with `curl`:

```bash
curl -sS 'https://rdap.verisign.com/com/v1/domain/example.com'
```

Expected output is a JSON document. Use `jq` to extract fields:

```bash
curl -sS 'https://rdap.verisign.com/com/v1/domain/example.com' | jq '{ldhName, events, status}'
```

`jq` selects the domain name, event dates, and status values. Common errors: a wrong server path returns a 404; a network failure returns a curl error. Limits: this example uses the Verisign RDAP service for `.com`; other suffixes need a different server.

## Commands and Options

| Tool | Command form | Purpose |
|---|---|---|
| WHOIS | `whois DOMAIN` | Query registration data by domain. |
| WHOIS | `whois IP_ADDRESS` | Query network registration data. |
| WHOIS | `whois -h SERVER DOMAIN` | Query a specific server where supported. |
| RDAP | `curl URL` | Query an RDAP endpoint directly. |
| RDAP | `jq FIELD` | Parse returned JSON. |
| Bootstrap | IANA or ICANN bootstrap data | Find the authoritative RDAP server. |

Check `whois --help` on the installed system because options differ between implementations. Do not assume that every flag exists everywhere.

## Output Interpretation

### WHOIS output

Read the registrar, creation date, updated date, expiry date, name servers, and status. A privacy service may appear in contact fields. A thin result may contain only a referral. Record which server answered.

### RDAP output

RDAP objects include events with types such as registration and expiration, entities that describe organisations, and links to related resources. A status value describes a registry state, not a security judgement.

### Corroboration

Registration data alone does not prove ownership. Corroborate with DNS records from `[[DNS-Utilities-OSINT]]` and certificate data. A name server in the registration record should agree with the authoritative DNS records if the domain is active. Disagreement may mean the record is old.

## Recommended Workflow

1. Confirm the domain is owned or in scope.
2. Query RDAP first. Record the server URL and the time.
3. Use WHOIS only when RDAP is unavailable or when a registry still requires it.
4. Record the raw response and the selected fields.
5. Compare name servers with DNS records.
6. Note redaction and privacy services.
7. Treat each field as a registry claim until corroborated.
8. Delete raw responses that contain personal data when the work ends.

## Limitations

- Registration fields can be redacted or inaccurate.
- WHOIS formats vary between registries.
- RDAP coverage varies outside generic top-level domains.
- A creation date does not prove when a website began.
- Rate limits apply to public servers.
- Port 43 may be blocked by local networks.
- A privacy service hides the underlying registrant.

## Privacy, Legal and Ethical Notes

Registration data can contain names, addresses, and email addresses. Do not collect or publish such details for private individuals. Use the data only when it supports the authorised question. Store raw responses with restricted access. ICANN's RDAP pages explain the policy context. [[Privacy-Protection-OSINT]] gives the data minimisation rules. [[Tool-Limits-and-API-Costs]] explains service limits.

## Common Mistakes

- Treating a registrar as the website operator.
- Treating a creation date as the start of an organisation.
- Ignoring redaction and privacy services.
- Using WHOIS when RDAP is available.
- Publishing contact data found in a record.
- Forgetting to record the server and time.

## Protocol History in Detail

WHOIS began as a simple directory service for network users. RFC 954 described an early form. RFC 3912, published in 2004, updated the specification and removed material that no longer applied. It defines a text request on TCP port 43. The RFC is honest about limitations. It says WHOIS has no internationalisation and no strong security mechanisms. It also notes that responses can contain more than one line and that the server closes the connection to mark the end of the reply.

RDAP was developed in the IETF as the replacement. RFC 7484 defines the protocol. RDAP uses HTTP and returns structured data. It supports internationalisation, secure access, and a discovery process for authoritative servers. ICANN states that all generic top-level domain registries and registrars must provide RDAP under the gTLD RDAP Profile. The same page states that WHOIS service is no longer required for those parties as of 28 January 2025, except for `.com`, `.name`, and `.post`.

This history has a practical consequence. A tool built around WHOIS text parsing may break when a registry stops offering WHOIS. RDAP is the better default. Keep WHOIS for cases where a registry still provides it or where RDAP is unavailable.

## Worked Owned-Domain Query

Objective: query registration data for a domain you own and record the result.

1. Write the domain and confirm ownership.
2. Use the IANA or ICANN bootstrap data to find the RDAP server for the suffix.
3. Send one HTTPS query with `curl`.
4. Save the raw JSON response.
5. Extract the domain name, events, status values, and entities with `jq`.
6. Query an authoritative name server with DNS utilities from `[[DNS-Utilities-OSINT]]`.
7. Compare the name servers in the registration record with the DNS answer.
8. Record the server address and the query time.
9. Write one finding about agreement and one about redaction.

Expected output is a saved JSON response and a short comparison note. No captured output is included here. Use a domain you control. Do not publish contact fields from the record.

## Reading Redaction and Status

Registration records often use a privacy service. The displayed contact is then a service, not the registrant. This is normal. A status value such as a registry hold or a transfer lock describes an administrative state. It is not a security rating. An expiration date says when registration must be renewed, not when a website will disappear.

A thin WHOIS result may contain only a referral to another server. Follow the referral when the protocol allows it, and record which server answered last. An RDAP response may include links to related objects. Follow only those needed for the question.

## Self-Check Questions

1. Which protocol did you use first and why?
2. Which server answered your query?
3. What did the event dates show?
4. How did you treat a privacy service?
5. Did the name servers agree with DNS?
6. What did the status values mean?
7. Why did you record the query time?


## Additional Notes and Practice

Registration data is a claim made by a registry or registrar. It is useful because it is structured and public. It is limited because it can be redacted, delegated, or stale. A privacy service replaces contact data by design. A registrar field can change after a transfer. An expiration date can be extended silently. Write the field name and the query time instead of a broad conclusion.

The choice between WHOIS and RDAP is a protocol choice. WHOIS returns human-readable text that varies between servers. RDAP returns structured data with standard status codes. Structured output is easier to store and compare. Use RDAP first and keep WHOIS for cases where it is still offered. [[Domain-Registration]] in Module 4 explains the registration model; use path text for that module.

Bootstrap data matters because it finds the authoritative server. A guessed server can return a thin or wrong result. Record which bootstrap source was used. IANA and ICANN publish the mappings. If a query fails, check the bootstrap mapping before assuming that the domain has no record.

Practice task: query one owned domain through RDAP and, if available, WHOIS. Record the server addresses. Compare the registrar, dates, and name servers. Write one paragraph about agreement and one about fields that differ. Corroborate the name servers with `[[DNS-Utilities-OSINT]]`.


## Closing Practice Notes

Registration data answers a narrow question. It says what a registry or registrar recorded. It does not say who operates a website or when a project began. Write field names and query times instead of broad conclusions. [[Domain-Registration]] in Module 4 explains the registration model; use path text for that module.

RDAP is the modern protocol. It returns structured JSON and standard status codes. WHOIS returns text that varies between servers. Use RDAP first. Keep WHOIS for cases where it is still offered. ICANN policy moved generic top-level domains to RDAP, with limited exceptions. The RFC references in this note give the standards basis.

Bootstrap data finds the authoritative server. A guessed server can return a thin or wrong result. Record the bootstrap source. A privacy service in contact fields is normal. A status value is an administrative state, not a security rating. Corroborate name servers with `[[DNS-Utilities-OSINT]]`.

| Field | Safe interpretation |
|---|---|
| Registrar | Organisation that registered the name |
| Creation date | Registry event, not project start |
| Status | Administrative state |
| Name server | Authoritative server named in the record |

Practice task: query one owned domain through RDAP. Save the raw response. Extract events, status, and name servers. Compare name servers with DNS. Write one paragraph on agreement and one on redaction.


A final reminder about privacy: save only the fields the question needs. A raw registration response can contain contact data that is lawful to query but unnecessary to keep. Delete raw responses after extracting the registrar, dates, status, and name servers. [[Privacy-Protection-OSINT]] explains the data minimisation rule. A short record with a source address is enough for a reviewer to repeat the query.


Record the exact endpoint address used for a query. A registry can operate more than one RDAP service, and an address can change. A note that says only "RDAP" cannot be repeated by a reviewer. Include the suffix, the server address, and the query time in the same line. This is the same discipline used for DNS resolvers in `[[DNS-Utilities-OSINT]]`.


## Key Takeaways

1. RDAP is the modern replacement for WHOIS.
2. WHOIS is a text protocol on port 43; RDAP is HTTP with JSON.
3. Registration fields are claims from registries and registrars.
4. Query RDAP first and corroborate with DNS.
5. Protect personal data in raw responses.

## References

- [RFC 3912 — WHOIS Protocol Specification](https://www.rfc-editor.org/rfc/rfc3912) — IETF. Accessed 2026-11-27.
- [RFC 7484 — RDAP](https://www.rfc-editor.org/rfc/rfc7484) — IETF. Accessed 2026-11-27.
- [ICANN RDAP overview](https://www.icann.org/rdap) — ICANN. Accessed 2026-11-27.
- [IANA RDAP bootstrap registry](https://data.iana.org/rdap/dns.json) — IANA. Accessed 2026-11-27.
- [Verisign RDAP service](https://rdap.verisign.com/com/v1/) — Verisign. Accessed 2026-11-27.
- [curl documentation](https://curl.se/docs/) — curl project. Accessed 2026-11-27.
- [RFC 1035 — Domain names](https://www.rfc-editor.org/rfc/rfc1035) — IETF. Accessed 2026-11-27.
