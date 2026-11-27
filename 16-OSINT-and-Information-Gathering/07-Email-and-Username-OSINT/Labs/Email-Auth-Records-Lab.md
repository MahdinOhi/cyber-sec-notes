---
title: Email Authentication Records Lab
aliases:
  - Lab: Email Authentication Records
  - Email Auth Records Exercise
tags:
  - osint
  - email
  - lab
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Email Authentication Records Lab

> [!info]+ Key idea
>
> This lab builds and reads SPF, DKIM, and DMARC records for a reserved or owned lab domain. The goal is to understand what each record says without sending mail or testing a real mailbox.

> [!warning]+ Authorization boundary
>
> Publish records only in a zone you own or keep them as local text files for a reserved domain. Do not alter any DNS zone that belongs to another party. Do not sign or send real messages.

## Objective

The learner will write conceptual SPF, DKIM, and DMARC records, parse them with local code, and explain how the three records work together. The lab applies [[SPF]], [[DKIM]], and [[DMARC]].

By the end of the exercise the learner can:

1. Write a syntactically valid SPF record with a clear default qualifier.
2. Explain where a DKIM public key is published and what the selector does.
3. Write a DMARC record with a policy, an alignment mode, and a report address.
4. Count the DNS lookups that an SPF record may require.
5. Explain why a pass result from one mechanism does not prove mailbox ownership.
6. Identify three common configuration errors from a record alone.

The lab emphasises reading and reasoning. It does not require a live mail server.

## Difficulty

Intermediate. The learner should understand DNS TXT records and basic public key concepts. No cryptography implementation is required. The lab uses a generated key pair only in an optional step.

Time estimate is 90 to 120 minutes. The optional key generation step may add 30 minutes. A learner who is new to DNS should review [[Domain-Identification-Email]] before starting.

## Prerequisites

- A working directory that the learner owns.
- Python 3.11 or later.
- Optional `dnspython` installed in a virtual environment.
- Optional OpenSSL for key generation.
- Read [[SPF]], [[DKIM]], [[DMARC]], and [[MX-Record-Analysis]].

Cross-domain background on public keys is in `04-Cryptography/`. DNS background is in `01-Networking-Fundamentals/` and `04-Domain-and-Website-OSINT/`. Use path text for those references; do not duplicate their explanations here.

## Required Tools

| Tool | Purpose | Notes |
|---|---|---|
| Text editor | Write record files | Any editor |
| Python 3.11 | Parse records | Standard library plus optional library |
| `dig` | Read TXT records | Linux or macOS |
| `Resolve-DnsName` | Read TXT records on Windows | Built in |
| OpenSSL | Optional key generation | Trusted build only |

Install the DNS library if Python queries are needed.

```bash
python3 -m pip install dnspython
```

The command installs a library for DNS queries. It does not execute any query by itself. Use a virtual environment to keep the lab isolated.

## Environment Setup

Create a directory named `email-auth-lab`. Inside it create `records`, `keys`, and `notes`. Choose a domain for the exercise. Use `example.test` if the records are only text files. Use a domain you own only if you intend to publish records in a local or real zone.

Write a scope statement into `notes/scope.txt` before any other file.

```text
Scope: local record files and a reserved or owned lab domain.
No live mail, no third-party zones, no private mailboxes.
```

Write a persona sheet that names the selector and the report address. Keep the report address synthetic. A reserved domain cannot receive reports, which is fine for a text-file exercise.

Prepare a template file with four empty sections labelled SPF, DKIM, DMARC, and Notes. The learner fills each section during the procedure. This structure keeps the final notebook readable.

## Scope and Authorization

The lab is passive and local. Writing a record into a text file is safe. Publishing a record into a zone you own is allowed if it is a lab zone. Modifying a zone you do not own is not allowed under any circumstance.

No message is signed or sent. The optional key generation step creates a key pair that stays in the lab directory. The private key must never leave that directory. It must never be pasted into a notebook or a chat message.

If a query is performed against a reserved domain, the answer may be empty. That is a valid result. The learner must not treat an empty answer as permission to probe another domain.

## Procedure

1. Create the lab directories and the scope statement.
2. Write an SPF record for the lab domain using an explicit address from a documentation block.
3. Count the DNS lookups in the record and write the count in the notes.
4. Write a DKIM key record at a synthetic selector.
5. Optionally generate a lab RSA key pair and encode the public part as base64.
6. Write a DMARC record with a monitoring policy and a synthetic report address.
7. Parse each record with a local Python function.
8. Read TXT records with `dig` or `Resolve-DnsName` for the reserved domain and record the result.
9. Compare the written records with the parsed output.
10. Introduce one deliberate error into each record and observe how a parser reports it.
11. Restore the correct records.
12. Write a findings note that states what the records prove and what they do not.
13. Delete keys and files during cleanup.

The deliberate error step is valuable. It teaches that a record can look reasonable and still be invalid. A duplicate SPF record, a DKIM key with an empty public value, and a DMARC record without a policy are good examples.

## Commands and Code

### SPF record

```text
lab.example.test. 300 IN TXT "v=spf1 ip4:192.0.2.10 include:_spf.example.test -all"
```

The record authorises one documentation address and an included domain. The final `-all` fails everything else. The address `192.0.2.10` is in a documentation block defined by RFC 5737. The record is illustrative and is not published.

The lookup count is one for the `ip4` mechanism, which needs no DNS lookup, plus whatever the include requires. An include may need several lookups. A careful analyst counts from the included record, not from the term count.

### DKIM key record

```text
labkey2026._domainkey.lab.example.test. 300 IN TXT "v=DKIM1; k=rsa; p=PUBLICKEYMATERIAL"
```

The selector is `labkey2026`. The name begins with the selector, then `_domainkey`, then the domain. The public key material is a placeholder. A real record would contain base64 data.

```bash
openssl genrsa -out ./keys/lab-private.pem 2048
openssl rsa -in ./keys/lab-private.pem -pubout -out ./keys/lab-public.pem
```

The first command creates a 2048-bit private key. The second derives the public key. Keep the private key in the `keys` directory with restricted access. The commands are labelled NOT_TESTED because they were not executed here.

### DMARC record

```text
_dmarc.lab.example.test. 300 IN TXT "v=DMARC1; p=none; adkim=r; aspf=r; rua=mailto:dmarc@lab.example.test"
```

The record sets a monitoring policy. Alignment is relaxed for both mechanisms. The report address is synthetic. The record is illustrative.

### Parsing records with Python

```python
def parse_tags(text):
    """Split a synthetic DNS policy record into tags."""
    tags = {}
    for part in text.split(";"):
        part = part.strip()
        if "=" in part:
            key, value = part.split("=", 1)
            tags[key.strip()] = value.strip()
    return tags

spf = "v=spf1 ip4:192.0.2.10 -all"
dmarc = "v=DMARC1; p=none; adkim=r; rua=mailto:dmarc@lab.example.test"
print(parse_tags(spf.replace(" ", ";", 1)))
print(parse_tags(dmarc))
```

The function splits a string at semicolons and then at the first equals sign. It stores tags in a dictionary. The SPF string needs a special replacement because its terms are space separated. The output is illustrative because the strings are fixed. The code is labelled NOT_TESTED.

A careful reader will notice that the SPF parser only handles the first space conversion. That is a limitation of this small teaching function. A production parser needs a real SPF library. Record this limitation in the notes.

### Reading TXT records

```bash
dig +short lab.example.test TXT
```

The command requests TXT records. The answer for a reserved domain may be empty. The command is a syntax example and is labelled NOT_TESTED.

```powershell
Resolve-DnsName -Name lab.example.test -Type TXT
```

The cmdlet performs the same lookup on Windows. Inspect the `Strings` property for the record text.

### Optional publishing in a local zone

A learner who controls a DNS zone may publish the records in a subdomain reserved for labs. Use a short time to live so that changes take effect quickly. Confirm that the zone is not used for production mail. After publishing, read the records back with `dig` and compare them with the local files.

A record that does not appear after propagation may contain a syntax error. A TXT value with an unescaped semicolon or quote can be rejected by the zone software. A selector name with an underscore is valid for DKIM but may be entered incorrectly. Record the exact error message from the zone tool. Fix one thing at a time and recheck.

Remove the records at cleanup. An SPF record that authorises a documentation address is harmless, but it is still an artefact. A DMARC record with a synthetic report address may cause bounce messages if a real message is ever sent. Do not leave either in place after the lab.

### Counting SPF lookups in practice

The ten-lookup limit is easy to exceed. A record with one `include` may look simple, but the included record may itself contain `a`, `mx`, or `include` terms. Each of those consumes lookups. An `mx` term may consume one lookup to fetch MX records and more to fetch the addresses of those hosts. A learner should follow the chain by hand on paper before writing automation.

Write the chain in the notes as a tree. The root is the domain being evaluated. Each include is a branch. Each `a` or `mx` term is a leaf that may consume more than one lookup. Count leaves and branches. If the total exceeds ten, mark the record as a permerror under RFC 7208. This paper exercise builds intuition that a library will otherwise hide.

Void lookups also count. A term that points to a name that does not exist still consumes a lookup. A record that references a retired provider often accumulates void lookups. This is a common maintenance issue in real domains and a good error to plant in the lab.

### Validating record syntax

A domain should have exactly one SPF record. Two version tokens at the same name cause a permerror. A DMARC record must begin with the version token and include a policy. A DKIM key record with an empty public value marks a revoked key. These are semantic rules that a simple splitter cannot check.

Write a small validation function that checks only these three rules. Keep it local and simple. It should report missing fields rather than trying to evaluate policy. The goal is to learn what validation means, not to build a production validator. Use a maintained library outside the lab.

A useful validation output lists the record name, the problem, and the rule. For example, a duplicate SPF record should report the domain and the number of version tokens found. A DMARC record without a policy should report the missing tag. These messages teach more than a boolean result.

### Handling parser limitations

The teaching parser in this lab splits on semicolons. That works for DMARC and DKIM. It does not work for SPF, whose terms are separated by spaces. The workaround used in the code handles only the first space. A learner should notice that this is incomplete. Record the limitation explicitly.

A production SPF parser must handle mechanisms, qualifiers, CIDR suffixes, macros, and modifiers. It must count lookups according to the specification. It must reassemble TXT string fragments. None of that is attempted here. The lab is about reading records, not about implementing a mail filter.

A good notebook entry names the tool used for each check and the tool's limitation. That practice prevents a student from trusting a result beyond its method. It also makes a later review much faster.

### Comparing the three records

| Record | DNS name | Main field | What it proves |
|---|---|---|---|
| SPF | domain | authorisation list | A source may send for the domain |
| DKIM | selector dot `_domainkey` dot domain | public key | A key is published for that selector |
| DMARC | `_dmarc` dot domain | policy and alignment | The owner's requested handling of failures |

The table reinforces that the records live at different names and answer different questions. A student who confuses the names will query the wrong place and conclude that a record is missing. Always build the full name before querying. A DMARC lookup at the bare domain will return nothing, and that empty answer is easy to misread as a missing policy. Record the full queried name in the notebook for every check so that another reader can repeat the query exactly. A query log with full names is also the fastest way to find a typo when a record seems to be missing. The same log supports a later review because it shows what was asked, not only what was returned. Keep it with the findings note until the lab is closed, then delete it during cleanup. The same discipline applies to the zone file. A copy of a published lab zone can outlive the exercise and confuse a later reader who thinks it is still active. The same applies to a generated key pair. A private key left in a lab directory is a credential even though it protects nothing important. Delete it and confirm deletion. A clean workspace is part of a clean exercise.

## Expected Output

The SPF parser should show a version tag and the mechanisms as separate entries. The DMARC parser should show version, policy, alignment modes, and the report address. The DNS query may return no answer. These outcomes are illustrative because no command was executed here.

When a deliberate error is introduced, the parser may still produce output. That is a useful result. It shows that a simple parser does not validate semantics. A parser can split a malformed record into tags without noticing that the policy is missing or that two SPF records exist. Validation requires a purpose-built library or careful manual review.

The findings note should contain three short conclusions. First, each record lives at a different name in DNS. Second, the records describe domain-level policy. Third, none of them enumerates a mailbox. Those conclusions are the learning outcome.

## Interpretation

SPF authorises senders. The record says which sources may send for the domain. It does not say that an address exists. A pass result would describe a transaction, not a person. The lab record uses a documentation address so that no real infrastructure is implied.

DKIM stores a public key at a selector. The selector is a name chosen by the operator. There is no directory of selectors, so a researcher cannot discover all keys from DNS alone. A key record proves that a key is published. It does not prove that a specific message was signed by that key unless a signature is checked.

DMARC ties SPF and DKIM to the visible From domain. A monitoring policy requests reports without changing delivery. That is a safe starting point for a real deployment. The report address in this lab is synthetic and cannot receive reports.

Together the three records illustrate layered control. Each layer answers a different question. None answer who owns a mailbox. Write that sentence in the findings note.

## Limitations

No message is signed or delivered in this lab. The parser does not validate SPF lookup counts or DMARC policy semantics. The DKIM public key is a placeholder unless the optional step is run. A reserved domain returns no live DNS records, so the learner cannot observe propagation.

All code and output are illustrative and labelled NOT_TESTED. No live command was executed. A learner who publishes records in a real zone must verify them with the zone operator and remove them at cleanup.

The lab does not cover DMARC report parsing. That is introduced in [[DMARC]] with a synthetic XML sample. It does not cover receiver behaviour, which varies by provider.

## Cleanup

1. Delete the private key file first, then the public key file.
2. Delete all record files and the notes directory.
3. If records were published in a zone you own, remove them and verify removal with a query.
4. Remove any virtual environment created only for this lab.
5. Confirm the notebook contains no key material and no real address.
6. Record the cleanup date.

Key deletion comes first because a private key is the most sensitive artefact. Confirm deletion rather than assuming it. A lab key left in a directory may be reused by mistake.

## Review Questions

1. At which DNS name is an SPF record published, and at which name is a DKIM key published?
2. What does the qualifier `-all` mean in an SPF record?
3. Why can a short SPF record still consume many DNS lookups?
4. What is a selector, and why is there no directory of selectors?
5. What does a DMARC policy of `none` request from receivers?
6. Why does a DMARC report address at a reserved domain not receive reports in this lab?
7. What did the deliberate error step teach about a simple parser?
8. State one claim that none of the three records can support.

## References

- [RFC 7208 — Sender Policy Framework](https://www.rfc-editor.org/rfc/rfc7208) — IETF. 2014. Accessed 2026-11-27.
- [RFC 6376 — DomainKeys Identified Mail Signatures](https://www.rfc-editor.org/rfc/rfc6376) — IETF. 2011. Accessed 2026-11-27.
- [RFC 7489 — Domain-based Message Authentication, Reporting, and Conformance](https://www.rfc-editor.org/rfc/rfc7489) — IETF. 2015. Accessed 2026-11-27.
- [RFC 8301 — Cryptographic Algorithm and Key Usage Update to DKIM](https://www.rfc-editor.org/rfc/rfc8301) — IETF. 2018. Accessed 2026-11-27.
- [RFC 5737 — IPv4 Address Blocks Reserved for Documentation](https://www.rfc-editor.org/rfc/rfc5737) — IETF. 2010. Accessed 2026-11-27.
- [RFC 6761 — Special-Use Domain Names](https://www.rfc-editor.org/rfc/rfc6761) — IETF. 2013. Accessed 2026-11-27.
- [OpenSSL documentation](https://docs.openssl.org/) — OpenSSL Project. 2026. Accessed 2026-11-27.
