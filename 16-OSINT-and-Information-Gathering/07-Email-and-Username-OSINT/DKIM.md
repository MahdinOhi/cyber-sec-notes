---
title: DKIM (DomainKeys Identified Mail)
aliases:
  - DKIM
  - DomainKeys Identified Mail
tags:
  - osint
  - email
  - cryptography
  - authentication
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# DKIM (DomainKeys Identified Mail)

> [!info]+ Key idea
>
> DKIM adds a digital signature to a message. A receiver uses a public key published in DNS to check that the signed parts of the message were not changed and that a domain accepted responsibility for sending it.

DKIM stands for DomainKeys Identified Mail. The current specification is RFC 6376. It combines ideas from two earlier systems, DomainKeys and Identified Internet Mail. The goal is to let a receiving server verify two things. First, that specific parts of a message were not altered after signing. Second, that a domain took responsibility for the message by signing it.

DKIM is not encryption. The message content stays readable. DKIM is not a statement that a named person wrote the message. It is a statement that a key controlled by a domain was used to sign it. That distinction matters in OSINT work.

This note uses synthetic domains and documentation address blocks. It does not sign real messages or access private mailboxes.

## Fundamentals

### Why a signature is useful

SMTP was designed without authentication. A message header can claim any From address. A receiver has no built-in way to tell a genuine message from a forged one. SPF added a check on the connecting server. DKIM adds a check that travels with the message.

The signature is placed in a header field named `DKIM-Signature`. It covers a hash of the message body and a selected set of header fields. The signer uses a private key. The domain publishes the matching public key in DNS. A receiver fetches the public key and verifies the signature. If the signature verifies, the receiver knows that the signed content is unchanged and that the key holder signed it.

### The two halves of DKIM

DKIM has a signing side and a verification side.

The signing side runs at the sender. A mail server or a gateway selects header fields to sign. It computes a hash of the body. It builds a signature value with a private key. It inserts the `DKIM-Signature` header.

The verification side runs at the receiver. It reads the signature header. It uses tags in that header to find the public key in DNS. It recomputes the body hash and the header hash. It compares the result with the signature. A match produces a pass result.

```mermaid
flowchart TD
  A["Sender selects headers and body"] --> B["Compute body hash"]
  B --> C["Sign with private key"]
  C --> D["Insert DKIM-Signature header"]
  D --> E["Message travels to receiver"]
  E --> F["Receiver reads signature tags"]
  F --> G["Fetch public key from DNS"]
  G --> H["Recompute hashes and verify"]
```

The diagram shows why DNS is part of DKIM. Without the published key, the receiver cannot verify. The signature header and the DNS record must agree on the selector and the domain.

### A simple conceptual example

A signed message might contain a header like the following. The values are synthetic.

```text
DKIM-Signature: v=1; a=rsa-sha256; c=relaxed/relaxed;
 d=example.test; s=lab2026; h=from:to:subject:date;
 bh=Y2hhbmdlZC1zYW1wbGU=; b=c2lnbmF0dXJlLWV4YW1wbGU=
```

The `d` tag names the signing domain. The `s` tag names the selector. Together they tell the receiver where to look in DNS. The `a` tag names the algorithm. The `bh` tag holds the body hash. The `b` tag holds the signature. The `h` tag lists the signed header fields.

The corresponding DNS record lives at `lab2026._domainkey.example.test`. The underscore in `_domainkey` is part of the name. A query for the domain itself will not find the key.

> [!note]+ DKIM proves integrity since signing
>
> A DKIM pass means signed parts of the message match what was signed. It does not prove that the content is true. It does not prove who typed the message. It does not prove that the mailbox belongs to a named person.

## Technical Internals

### The DKIM-Signature header tags

RFC 6376 defines several tags. The important ones for analysis are listed below.

- `v` is the version. Current signatures use `v=1`.
- `a` is the signing algorithm. Common values are `rsa-sha256` and `rsa-sha1`. SHA-1 is deprecated for new deployments.
- `b` is the signature value encoded in base64.
- `bh` is the hash of the body encoded in base64.
- `c` gives the canonicalisation algorithm for headers and body, separated by a slash.
- `d` is the signing domain. It is also called the author domain in some documents.
- `h` is a colon-separated list of signed header fields.
- `i` is an optional identity within the domain. It is often an address.
- `l` is an optional body length limit. It limits how many bytes of the body are hashed.
- `q` lists query methods. DNS or `dns/txt` is typical.
- `s` is the selector.
- `t` is the signature creation time as Unix seconds.
- `x` is an optional expiration time as Unix seconds.
- `z` is an optional copied header field list for debugging.

The `d` tag is the domain that claims responsibility. It may differ from the visible From domain. DMARC uses that relationship when checking alignment.

### The DNS key record

The public key is stored as a TXT record at `selector._domainkey.domain`. A typical synthetic record is shown below.

```text
lab2026._domainkey.example.test. 3600 IN TXT "v=DKIM1; k=rsa; p=PUBLICKEYMATERIAL"
```

The `v` tag identifies the record version. The `k` tag names the key type. The `p` tag holds the base64-encoded public key. An empty `p` value means that the key has been revoked. The `h` tag may restrict which hash algorithms are allowed. The `s` tag may restrict the service type. The `t` tag may set flags such as `y` for testing mode.

A long RSA key may be split across several quoted strings in the TXT answer. Verification software joins them. An analyst reading raw output must do the same.

### Canonicalisation

Email headers and bodies can change in transit. A mail server may reflow a line, change case in a domain, or add whitespace. DKIM tolerates some of these changes through canonicalisation.

Simple canonicalisation makes almost no changes. It treats the message as it was signed. Relaxed canonicalisation reduces header names to lowercase, unfolds continuation lines, and compresses whitespace. It also ignores trailing whitespace on body lines and reduces multiple empty lines at the end.

The `c` tag records the choice. A signature with `c=relaxed/relaxed` is more robust against ordinary mail server changes than one with `simple/simple`. A student should note the canonicalisation mode when interpreting a failure.

### Body hash and header hash

The signer computes a hash of the body after canonicalisation. It stores the result in `bh`. The receiver recomputes the hash from the received body. If the body changed, the hashes differ and verification fails.

The signer then hashes selected header fields. The fields are those listed in `h`. The signature value `b` covers that header hash and the body hash. All headers in `h` must be present at verification. Adding a signed header at the end is allowed when the signer listed it. Changing a signed header breaks the signature.

The `l` tag creates a subtle weakness. It limits the body bytes covered by the hash. Content appended after the limit is not protected. A message with a small `l` value deserves extra scrutiny.

### Algorithms and key strength

The original DKIM specification allowed RSA with SHA-1 and SHA-256. RFC 8301 tightened key requirements. It recommends RSA keys of at least 2048 bits and discourages SHA-1. RFC 8463 adds support for Ed25519 keys. Ed25519 gives strong security with short keys. Adoption varies by provider.

When reading a signature, check both the algorithm and the key length where visible. A weak key does not automatically mean malicious activity. It may be a legacy configuration. State the observation and avoid a claim of compromise.

### Multiple signatures and third-party senders

A message may carry several `DKIM-Signature` headers. Each may be from a different domain. This happens when a message passes through several systems that each sign it. A receiver may verify any or all of them.

Third-party senders complicate interpretation. A university may let a ticketing system send mail using the university domain. The signature may carry the vendor's `d` value or the university's value depending on configuration. A pass result shows that some domain took responsibility. It does not show which human sent the message.

## Verification and Analysis

### What a pass means and what it does not

A DKIM pass supports three narrow statements. The signed headers and body are unchanged since signing. The public key at the named selector verified the signature. The signing domain accepted responsibility at the time of signing.

It does not prove that the From domain matches the signing domain. It does not prove that the message is authentic in a broader sense. A compromised authorised server can sign malicious messages. A domain owner can sign a message that later proves false. Treat DKIM as an integrity and responsibility signal.

### Common failure causes

Broken signatures are common and often benign.

- A mailing list may add a subject prefix or a footer. Both change signed content.
- A forwarder may re-encode MIME parts. That changes the body hash.
- A gateway may rewrite links. That changes the body.
- A selector key may have been rotated. The old signature no longer verifies.
- The DNS record may be missing or malformed.
- A message may be delayed past the `x` expiration time.

Before treating a failure as suspicious, consider these ordinary causes. Record the failure reason if the mail system provides one.

### Selector discovery as a lead

Selectors are not standardised names. Operators choose them. Common patterns include a year, a service name, or a short label. A researcher cannot list all selectors for a domain from DNS alone. There is no wildcard lookup. A discovered selector is a lead. It may reveal which mail provider a domain uses. It does not reveal all keys.

Published signing practices were once described by an ADSP record. That mechanism was experimental and is rarely used now. Do not rely on it. Read the actual key records instead.

### Key rotation and revocation

Keys should be rotated periodically. A good operator publishes a new key at a new selector, signs with it, and then removes the old key after all in-flight messages are delivered. An empty `p` value in a key record marks revocation.

A student who finds several key records for a domain should not assume compromise. Multiple selectors are normal during rotation and for different services. The observation is neutral. Only a dated change in the absence of a planned rotation becomes interesting.

### Confidence language

High confidence applies to the literal tags in the signature header and the literal key record from DNS. Medium confidence applies to a provider inference from a selector name or key record comment. Low confidence applies to any claim about a person. Always scope the statement to the domain and the message observed.

## Practical Implementation

### Objective

Inspect a synthetic DKIM key record and generate a lab key pair. All work is local or uses reserved domains. No real message is signed or sent.

### Dependencies and installation

Install OpenSSL for key generation and `dnspython` for DNS queries. Use a virtual environment.

```bash
python3 -m pip install dnspython
```

The command installs the DNS library. OpenSSL is usually present on Linux and macOS. On Windows, use a trusted build or the Windows Subsystem for Linux in a lab.

### Generating a lab key pair

```bash
openssl genrsa -out lab-dkim-private.pem 2048
openssl rsa -in lab-dkim-private.pem -pubout -out lab-dkim-public.pem
```

The first command creates a 2048-bit RSA private key and writes it to a file. The second derives the public key. Keep the private key in the lab only. Never publish it. The generated files are lab artefacts for a domain you own. The commands are labelled NOT_TESTED because they were not executed here.

### Reading a public key into DNS format

```bash
openssl rsa -in lab-dkim-public.pem -pubin -outform DER | base64 -w0
```

The command converts the public key to DER and encodes it in base64. The resulting string would be placed in the `p` tag of a TXT record at `selector._domainkey.lab.example.test`. The `-w0` flag prevents line wrapping on GNU base64. On macOS, use `base64` without that flag. The output is not shown because no key was generated here.

### Querying a key record

```python
import dns.resolver

def dkim_key(selector, domain):
    """Return the DKIM key record for an owned or reserved domain."""
    name = f"{selector}._domainkey.{domain}"
    try:
        answers = dns.resolver.resolve(name, "TXT")
    except (dns.resolver.NoAnswer, dns.resolver.NXDOMAIN):
        return None
    for answer in answers:
        text = "".join(part.decode() if isinstance(part, bytes) else part
                       for part in answer.strings)
        if text.startswith("v=DKIM1"):
            return text
    return None

record = dkim_key("lab2026", "example.test")
print(record)
```

The function builds the selector name and queries TXT records. It joins multiple string fragments. It returns the record that begins with the DKIM version token. The print output is illustrative. If the reserved domain has no key record, the function returns `None`. The code is labelled NOT_TESTED.

### Parsing a signature header locally

```python
def parse_dkim_header(header):
    """Split a synthetic DKIM-Signature header into tags."""
    body = header.split(":", 1)[1]
    parts = []
    for chunk in body.split(";"):
        chunk = chunk.strip()
        if chunk and "=" in chunk:
            key, value = chunk.split("=", 1)
            parts.append((key.strip(), " ".join(value.split())))
    return dict(parts)

sample = "DKIM-Signature: v=1; a=rsa-sha256; d=example.test; s=lab2026"
print(parse_dkim_header(sample))
```

The code splits the header at the first colon, then at semicolons. It collapses whitespace inside values. It stores tag names and values in a dictionary. This is a demonstration for a fixed synthetic string. It does not verify a signature. Verification requires a cryptographic library and the public key.

### Expected output and errors

A successful query returns a TXT record containing `v=DKIM1`. A missing answer means the selector does not exist or the domain is reserved. A permerror in a mail system may indicate a malformed record. A temperror indicates a temporary DNS problem. Record the exact message from the tool.

## Advanced Considerations

### Automation limits

A collector that checks DKIM records must know the selector. There is no directory of selectors. Automated discovery relies on observed signature headers from real messages, which raises privacy concerns. Keep automation to domains you own or to synthetic lab data. Cache DNS answers and respect rate limits.

Parsing signature headers at scale is fragile. Headers may be folded across lines. Tags may appear in any order. Values may contain escaped characters. Use a maintained library for production work instead of a hand-written splitter.

### Defensive self-audit

An organisation can list its selectors from its mail configuration. For each selector, it should confirm that the record exists, uses a strong algorithm, and contains the expected key. It should also confirm that obsolete selectors are removed after rotation. A record that still points to an old key is a maintenance issue.

Check whether the `d` domain aligns with the visible From domain. A mismatch may cause DMARC failure even when DKIM passes. Fixing that requires coordination with the sending service.

### Operational security

Never publish a private key. Store lab keys in a restricted directory. Delete them during cleanup. Use a dedicated research profile for any web tool. Do not upload a private message to a public analyser if it contains personal data. Synthetic messages are safer for learning.

### Privacy and ethics

DKIM verification is usually passive from the researcher's point of view. Reading a DNS key record reveals little about a person. Analysing a message someone else received does raise privacy issues. Use messages you generated in a lab. Do not collect mail from private accounts.

### Connecting to the rest of the module

DKIM complements [[SPF]] and is combined with them by [[DMARC]]. [[MX-Record-Analysis]] covers incoming mail routing. [[Domain-Identification-Email]] explains how to find the domain. [[Email-Verification-Limits]] explains why a signature is not mailbox verification. [[Email-Auth-Records-Lab]] gives practice with all three record types. Cross-domain cryptography background is in `04-Cryptography/`.

### Comparing DKIM with SPF

Students often ask which control is better. The question has no single answer because the controls protect different things.

| Question | SPF answers | DKIM answers |
|---|---|---|
| Which servers may send for a domain | Yes, from a DNS policy | Not directly |
| Was the message body changed in transit | No | Yes, through the body hash |
| Which domain accepted responsibility | The envelope domain | The signing domain in `d` |
| Does the check survive forwarding | Often no | Usually yes unless content is altered |
| Is a visible From domain checked | No | Only through DMARC alignment |

The table shows why DMARC exists. Neither SPF nor DKIM alone connects the result to the address a user sees. A strong configuration uses all three.

### A worked interpretation scenario

A synthetic message carries a signature with `d=news.example.test` and `s=weekly2026`. The visible From domain is `example.test`. The signature verifies against a key record at `weekly2026._domainkey.news.example.test`.

What can be said? The message body and listed headers were unchanged after signing. The domain `news.example.test` accepted responsibility. The signing domain is a subdomain of the From domain. Under relaxed DKIM alignment, this supports DMARC alignment. Under strict alignment, it does not.

What cannot be said? The note cannot say that a named person sent the message. It cannot say that the From address is a real mailbox. It cannot say that the content is true. It cannot say that `example.test` authored the text, because the signer was a subdomain that might be operated by a vendor. Keeping these boundaries clear is the mark of careful analysis.

### Common mistakes in student reports

The first mistake is calling DKIM encryption. It is a signature, not a confidentiality control. The second mistake is reporting a signature pass as proof of authorship. The third mistake is assuming that one selector covers all mail from a domain. A domain may use several selectors for several services.

The fourth mistake is treating a failed signature as evidence of an attack. Ordinary mail processing breaks signatures often. The fifth mistake is ignoring the `l` tag. A partial body hash leaves appended content unverified. Check for that tag before claiming that the whole message is intact.

## References

- [RFC 6376 — DomainKeys Identified Mail Signatures](https://www.rfc-editor.org/rfc/rfc6376) — IETF. 2011. Accessed 2026-11-27.
- [RFC 8301 — Cryptographic Algorithm and Key Usage Update to DKIM](https://www.rfc-editor.org/rfc/rfc8301) — IETF. 2018. Accessed 2026-11-27.
- [RFC 8463 — A New Cryptographic Signature Method for DKIM: Ed25519](https://www.rfc-editor.org/rfc/rfc8463) — IETF. 2018. Accessed 2026-11-27.
- [RFC 5863 — DKIM Development, Deployment, and Operations](https://www.rfc-editor.org/rfc/rfc5863) — IETF. 2011. Accessed 2026-11-27.
- [RFC 7208 — Sender Policy Framework](https://www.rfc-editor.org/rfc/rfc7208) — IETF. 2014. Accessed 2026-11-27.
- [RFC 7489 — Domain-based Message Authentication, Reporting, and Conformance](https://www.rfc-editor.org/rfc/rfc7489) — IETF. 2015. Accessed 2026-11-27.
- [OpenSSL documentation](https://docs.openssl.org/) — OpenSSL Project. 2026. Accessed 2026-11-27.
