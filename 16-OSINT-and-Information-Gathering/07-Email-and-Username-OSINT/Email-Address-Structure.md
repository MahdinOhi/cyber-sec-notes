---
title: Email Address Structure
aliases:
  - Email Address Anatomy
  - Local Part and Domain
tags:
  - osint
  - email
  - identity
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Email Address Structure

> [!info]+ Key idea
>
> An email address is a structured identifier made of a local part and a domain part separated by an at sign. Each part follows rules that decide how the address is written, routed, and interpreted by mail systems.

An email address looks simple. A student might read `student@example.edu` as a name plus a school. In technical terms, the address is a compact routing instruction. The part before the at sign identifies a mailbox inside a mail system. The part after the at sign identifies the mail system domain. Mail software reads the two parts in different ways. Understanding that split is the foundation of email OSINT.

This note uses only owned, synthetic, and reserved example domains. The domains `example.com`, `example.org`, and `example.net` are reserved for documentation by RFC 2606. The label `.test` is reserved for testing by RFC 6761. Nothing in this note requires contacting a real person or a private mailbox.

## Fundamentals

### The two visible parts

An address has three visible elements.

- The local part is the text before the at sign. In `alice@example.edu`, the local part is `alice`. It names a mailbox within the domain.
- The at sign is the separator. It is the ASCII character with code 64.
- The domain part is the text after the at sign. In `alice@example.edu`, the domain part is `example.edu`. It names the organisation or mail provider.

The domain part is often called the domain, the host, or the right-hand side. The local part is sometimes called the left-hand side. These terms come from early mail documentation and remain common in RFCs and in mail server configuration files.

### The display name is not part of the address

Mail clients show a friendly display name next to the address. A header may show `Alice Student <alice@example.edu>`. The display name is a human label. It is not part of the addressing grammar. A display name can be changed by anyone who controls the mail client. It is therefore a weak identity clue. The address itself is the routable identifier.

Older messages may show a route in angle brackets, a comment in parentheses, or a phrase before the address. RFC 5322 defines the Internet Message Format and the mailbox grammar that permits these forms. OSINT work usually reduces the header to the bare address before analysis.

### Why structure matters in OSINT

An investigator uses structure for three reasons.

1. Structure tells you which part of the address can be verified through public records. The domain part can be examined through DNS. The local part usually cannot be verified through DNS.
2. Structure tells you where to look for public exposure. A site that publishes an address often publishes both parts as a single string.
3. Structure tells you what a finding means. A valid domain does not prove that a mailbox exists. A plausible local part does not prove that a person owns it.

> [!warning]+ Do not treat an address as proof of identity
>
> An email address is a routing label. People share addresses, abandon them, forward them, and register them under false names. A public address is a lead. It is not proof that a named person controls the mailbox.

### Types of email addresses

Practical work encounters several address categories.

- Personal addresses use a provider domain such as a free webmail service.
- Corporate addresses use an organisation domain. The local part often follows a naming pattern.
- Role addresses name a function rather than a person. Examples include `info@`, `security@`, and `postmaster@`.
- Alias addresses forward to another mailbox. The alias may not have its own login.
- Plus addresses add a tag to the local part. The address `alice+lab@example.edu` typically delivers to `alice@example.edu`. This behaviour is called subaddressing. Different systems implement it in different ways.
- Disposable addresses are created for short-term use. They may stop working after a period.

The local part may contain a dot. The domain may contain a dot. The at sign separates them. In written text, an address may be obfuscated as `alice AT example DOT edu`. Search engines and humans both use obfuscation. An investigator should record the original form and a normalised form separately.

```mermaid
flowchart TD
  A["Full address"] --> B["Display name, optional"]
  A --> C["Angle brackets, optional"]
  A --> D["Local part"]
  A --> E["At sign"]
  A --> F["Domain part"]
  D --> G["Mailbox within a mail system"]
  F --> H["DNS domain and mail exchangers"]
```

The diagram shows that only one segment maps to DNS. The local part stays inside the receiving organisation. This is why public DNS checks can confirm mail infrastructure but not a specific mailbox.

## Technical Internals

### The grammar behind the address

RFC 5322 defines the `addr-spec` production. The simplified form is `local-part@domain`. RFC 5321, the Simple Mail Transfer Protocol specification, defines the mailbox and domain used during delivery. The two RFCs are related but not identical. RFC 5322 describes messages. RFC 5321 describes transfer.

The local part has two valid forms.

- A dot-string is a sequence of atoms separated by dots. An atom uses letters, digits, and a small set of permitted special characters. The permitted characters include `! # $ % & ' * + - / = ? ^ _ \` { | } ~`. The dot cannot be the first or last character in a dot-string, and consecutive dots are not allowed.
- A quoted-string is text inside double quotation marks. Quoting allows characters such as spaces and the at sign inside the local part. A quoted local part is rare in ordinary use.

The domain part is usually a domain name made of labels separated by dots. RFC 5321 also permits an address literal in brackets, such as `[192.0.2.10]`. Address literals are used in special testing and in some legacy systems. They are not typical in public addresses.

### Case sensitivity and a common misconception

RFC 5321 states that the local part of a mailbox is case sensitive. A strict server may treat `Alice@example.edu` and `alice@example.edu` as different mailboxes. In practice, most major providers treat the local part as case insensitive. Domain names are case insensitive under DNS rules.

This gap between specification and practice causes errors. An investigator should not assume that changing case creates a new identity. Nor should an investigator assume that case is always irrelevant. The safe approach is to record the exact string observed and a lowercased comparison string. Treat any conclusion about case as a property of the specific provider, not a universal rule.

### Internationalised addresses

Traditional email addresses use ASCII. Many users want addresses in their own script. The IETF developed a set of standards called EAI, short for Email Address Internationalisation. RFC 6531 defines SMTPUTF8, an SMTP extension that carries UTF-8 in addresses and headers. RFC 6532 covers UTF-8 in header fields. RFC 6533 covers message format.

An internationalised local part may contain non-ASCII characters. An internationalised domain uses Unicode labels. DNS stores the domain in Punycode, an ASCII form beginning with `xn--`. A user may see a Unicode domain while a mail server sees the Punycode form. An investigator should record both forms when a non-ASCII address appears.

Display spoofing is a real concern. Two Unicode characters may look alike but have different code points. This is called a homograph attack. A visual comparison is not enough. Normalise with a Unicode library and inspect the code points before drawing a conclusion.

### What the domain part reveals

The domain part points to a DNS zone. That zone may publish mail exchanger records. Those records name the servers that accept mail for the domain. The domain may also publish authentication records. Those records describe which servers are allowed to send mail for the domain. The notes on [[MX-Record-Analysis]], [[SPF]], [[DKIM]], and [[DMARC]] explain these records in detail.

A domain can be a provider domain or a custom domain. A person who uses a custom domain controls DNS. A person who uses a provider domain does not control provider-wide DNS. This difference matters. A custom domain may reveal registration data through RDAP. A provider domain will not reveal data about the individual mailbox.

> [!note]+ Reserved domains in learning material
>
> RFC 2606 reserves `example.com`, `example.org`, and `example.net` for documentation. RFC 6761 reserves `.test` for testing. Use these names in labs. Do not send mail to them and do not assume that any mailbox exists there.

### Plus addressing and parsing pitfalls

Subaddressing is a useful privacy tool. A user can give a different plus address to each service. When an address leaks, the user knows which service leaked it. Supporting servers strip the plus tag before delivery. Some servers reject plus tags. Some counting and filtering rules treat the tag as part of the local part.

Parsing is a common source of mistakes. A regular expression that splits on the first at sign fails for quoted local parts. A regex that allows only letters and digits fails for valid addresses. Use a standard library parser instead. The Python `email` package parses headers. The `email_validator` package performs stricter checks when installed, but a syntax check still does not prove that a mailbox exists.

## Verification and Analysis

### Separate three different questions

Students often mix three questions that have different answers.

1. Is the string syntactically valid? A parser can answer this.
2. Does the domain exist and accept mail? DNS and SMTP behaviour can answer this.
3. Does a specific person control the mailbox? Public sources usually cannot answer this.

A result for question two says nothing about question three. A domain with valid MX records can have millions of possible local parts. Only the domain owner knows which mailboxes exist.

### Observed fact, source claim, and assessment

Good notes separate evidence layers.

- An observed fact is a string copied from a page. Example: a conference page lists `speaker@example.edu`.
- A source claim is what the page asserts. Example: the page says this is the speaker's contact address.
- A corroborated finding appears when two independent pages list the same address for the same person and role.
- An analytical assessment is a judgement. Example: the address is likely a work address because it uses the organisation domain and appears on an official staff page.
- An unverified assumption is a guess. Example: the local part is probably formed from the first name and surname. Record it as a hypothesis.

Never promote a pattern guess into a fact. Naming conventions change. People join and leave organisations. A mailbox can be reassigned.

### False positives and ambiguity

Common local parts create false positives. `admin`, `info`, and `john` appear on many domains. A search for a local part alone returns many unrelated people. A search for a full address is more precise but still not proof of ownership.

Forwarding creates another ambiguity. An address may belong to a shared team mailbox. A single named person may not read it. A message to `security@example.edu` reaches a queue, not an individual. Similarly, a personal address may be managed by a family member or an assistant.

Historical records create a time problem. An address on an archived page may be valid in 2019 and abandoned in 2026. Record the capture date. When a source has no date, state that the time of validity is unknown.

### Confidence language

Use simple confidence terms and define them in the report.

- High confidence means two or more independent public sources agree and the source is authoritative.
- Medium confidence means one credible source or several weak sources that agree.
- Low confidence means a single weak source, an old source, or a pattern-based inference.

An email address found on an official organisation staff page is high confidence for "this address is published by the organisation." It is not high confidence for "this person checks it daily." The claim must be scoped precisely.

## Practical Implementation

### Objective and scope

This section demonstrates local analysis of addresses that you own or that come from reserved documentation domains. The goal is to parse and classify strings without contacting any third party. No live mail server is queried.

### Dependencies and installation

Python 3.11 or later is sufficient for the first example. The standard library `email` package needs no installation. The stricter `email_validator` package is optional. Install it only if needed.

```bash
python3 -m pip install email-validator
```

The command installs a package into the current Python environment. Use a virtual environment in a lab to avoid changing the system installation. The package validates syntax and deliverability syntax rules. It does not prove mailbox ownership.

### Parsing a header with the standard library

```python
from email.utils import parseaddr

samples = [
    "Alice Student <alice@example.edu>",
    "bob.smith+lab@example.org",
    "Role Account <security@example.net>",
]

for raw in samples:
    display, address = parseaddr(raw)
    if "@" not in address:
        print(f"skip: {raw!r} is not a bare address")
        continue
    local, domain = address.rsplit("@", 1)
    print(f"display={display!r} local={local!r} domain={domain!r}")
```

The code calls `parseaddr`, which separates a display name from an address. It splits the remaining address at the last at sign. Using `rsplit` avoids an error if a quoted local part contains an at sign. The loop prints the three parts for each sample. The output is illustrative because it depends only on the fixed list in the code.

Expected shape of the first line is shown below. The text is a description of program output, not captured live output.

```text
display='Alice Student' local='alice' domain='example.edu'
```

Common errors include a missing at sign, an empty display name, and Unicode characters. The code handles a missing at sign with a skip message. A parser would still accept some strings that no real server supports. Syntax validity is not deliverability.

### Normalising for comparison

```python
from email.utils import parseaddr

def normalise(raw):
    """Return a comparison form for a synthetic or owned address."""
    _, address = parseaddr(raw)
    if "@" not in address:
        return None
    local, domain = address.rsplit("@", 1)
    return local.lower(), domain.lower()

a = normalise("Alice+lab@Example.EDU")
b = normalise("alice@example.edu")
print(a, b)
print("same after tag removal:", a[0].split("+", 1)[0] == b[0] and a[1] == b[1])
```

The function lowercases both parts. It removes a plus tag only for the comparison step. The code makes the assumption that the server uses standard subaddressing. That assumption is not verified. The note prints the comparison result without contacting any server.

### Recording structure in a source table

A lab notebook should keep a small table for each address.

| Field | Example value | Why it matters |
|---|---|---|
| Raw string | `Alice Student <alice@example.edu>` | Preserves the exact observation |
| Normalised address | `alice@example.edu` | Enables comparison across sources |
| Local part | `alice` | No public DNS record exists for this part |
| Domain part | `example.edu` | Can be checked through DNS |
| Source URL | recorded separately | Supports later verification |
| Capture time | recorded separately | Limits time-based claims |
| Confidence | medium | Reflects source quality |

The table separates what was seen from what was inferred. That habit prevents a student from overstating a finding.

### Shell check of a domain part

```bash
dig +short example.com MX
```

The command asks a recursive resolver for MX records of a reserved documentation domain. The `+short` flag keeps the answer compact. The expected output may be empty because reserved domains are not configured for real mail. An empty answer is a valid result. It does not mean the command failed. This command is a syntax demonstration and is labelled NOT_TESTED because it was not executed here.

## Advanced Considerations

### Automation limits

Bulk parsing is easy. Bulk interpretation is not. A script that extracts thousands of addresses from pages will also extract false positives. Obfuscated addresses, old contact pages, and mailing list footers all add noise. Deduplicate by normalised address. Keep the original string for audit.

Rate limits matter when collecting pages. Respect `robots.txt` and service terms. A search engine query is not a substitute for a targeted API. Do not automate logins or attempt to bypass access controls.

### Operational security for the researcher

Use a dedicated research browser profile. Keep it separate from personal accounts. Do not use a personal email address to register on sites during a lab. Create a synthetic identity for practice. The note on [[Synthetic-Identity-Workflows]] explains a safe workflow. Store notes locally and record source URLs and timestamps.

Avoid typing a private person's address into third-party tools that report back to the data subject. Some services send notifications when an address is queried. That action can reveal your interest. Use owned or synthetic addresses when learning a tool.

### Privacy and minimisation

Collect only the address string needed for the research question. Do not collect passwords, private messages, or account contents. Do not attempt to reset a password or trigger a verification email for an account you do not own. Those actions are enumeration and harassment in many contexts. If a task requires testing such behaviour, run it against a local lab server that you control.

Address structure knowledge supports privacy defence too. A user can use plus addressing to see which service leaked an address. A user can use a custom domain with aliases to separate roles. A user can avoid putting a primary address on public pages. These steps reduce unwanted correlation.

### Where this note connects

The domain part leads directly to DNS records. See [[Domain-Identification-Email]] for how to identify the responsible domain. See [[MX-Record-Analysis]] for mail routing. The authentication records are covered in [[SPF]], [[DKIM]], and [[DMARC]]. Exposure and reuse are covered in [[Public-Email-Exposure]] and [[Username-Reuse]]. The limits of what an address can prove are discussed in [[Email-Verification-Limits]]. Cross-domain background on DNS lives in `04-Domain-and-Website-OSINT/` and in `01-Networking-Fundamentals/`.

## References

- [RFC 5321 — Simple Mail Transfer Protocol](https://www.rfc-editor.org/rfc/rfc5321) — IETF. 2008. Accessed 2026-11-27.
- [RFC 5322 — Internet Message Format](https://www.rfc-editor.org/rfc/rfc5322) — IETF. 2008. Accessed 2026-11-27.
- [RFC 2606 — Reserved Top Level DNS Names](https://www.rfc-editor.org/rfc/rfc2606) — IETF. 1999. Accessed 2026-11-27.
- [RFC 6761 — Special-Use Domain Names](https://www.rfc-editor.org/rfc/rfc6761) — IETF. 2013. Accessed 2026-11-27.
- [RFC 6531 — SMTP Extension for Internationalized Email](https://www.rfc-editor.org/rfc/rfc6531) — IETF. 2012. Accessed 2026-11-27.
- [RFC 1035 — Domain Names, Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF. 1987. Accessed 2026-11-27.
- [Python email.utils documentation](https://docs.python.org/3/library/email.utils.html) — Python Software Foundation. 2026. Accessed 2026-11-27.
- [Google Search Central documentation](https://developers.google.com/search/docs) — Google. 2026. Accessed 2026-11-27.
