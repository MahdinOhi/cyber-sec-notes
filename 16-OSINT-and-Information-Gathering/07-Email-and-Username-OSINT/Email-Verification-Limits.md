---
title: Email Verification Limits
aliases:
  - Limits of Email Verification
  - What Email Checks Cannot Prove
tags:
  - osint
  - email
  - verification
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Email Verification Limits

> [!info]+ Key idea
>
> Email checks can validate syntax, DNS configuration, and mail routing. They cannot prove that a mailbox exists, that a named person controls it, or that an address is currently read.

Students often expect a binary answer to the question "is this email real?" The question is too vague. It mixes several distinct claims. A string can be syntactically valid. A domain can be configured for mail. A server can accept connections. None of those facts proves that a mailbox belongs to a person. This note separates the questions and explains the limits of each method.

All examples use owned infrastructure, reserved domains, or documentation address blocks. Active SMTP tests are described only for a lab server that the reader controls. Do not probe third-party mailboxes.

## Fundamentals

### Four different questions

A careful researcher separates four questions.

1. Syntax. Does the string follow the address grammar?
2. Domain configuration. Does the domain publish sensible DNS records?
3. Mailbox existence. Does a receiving system recognise the local part?
4. Ownership and control. Does a specific person read the mailbox?

Only the first two can be answered from public passive data. The third requires interaction with the receiving system and is often blocked. The fourth usually cannot be answered without the cooperation of the mailbox owner.

> [!warning]+ Verification is not identification
>
> A positive result from any public check says something about a domain or a string. It does not identify a person. Do not report an address as a verified identity.

```mermaid
flowchart TD
  A["Email address"] --> B["Syntax check"]
  A --> C["DNS record check"]
  A --> D["Mailbox existence check"]
  A --> E["Ownership check"]
  B --> F["Answerable passively"]
  C --> F
  D --> G["Requires active probe or provider cooperation"]
  E --> H["Usually not answerable from public sources"]
```

The diagram shows the central limit. Only the first two branches are open to ordinary OSINT. The others need interaction or cooperation.

### Why mailbox existence is hard

Mail servers are not designed to answer public questions about mailbox lists. A public list would help spammers. Most servers disable commands that reveal users. Many use catch-all addresses that accept any local part. Some accept mail for unknown users and then discard it. These designs make a reliable answer impossible from outside.

### What a syntax checker really does

A syntax checker tests grammar. It may reject a missing at sign or an illegal character. It may confirm that a domain has a valid label structure. It does not contact the domain. It does not know whether the domain exists unless it performs a DNS lookup. A syntax result is a low-level fact.

## Technical Internals

### The SMTP dialogue and enumeration commands

SMTP, defined in RFC 5321, includes commands that once helped with verification. The VRFY command asked a server to confirm a mailbox. The EXPN command asked a server to expand a mailing list. Both are now commonly disabled because they leak user information. A response such as "command not implemented" is normal and tells you nothing about the address.

The RCPT TO step offers another signal. A sender states the recipient before sending data. A server may reject an unknown recipient at that point, or it may accept and later discard. A catch-all configuration accepts everything. A greylisting system may give a temporary failure to any new sender. A rate limit may block the probe. For these reasons, a RCPT response is not a reliable verification method.

> [!warning]+ Active probing is out of scope for third parties
>
> Testing mailbox existence against a server you do not own can violate terms and can be logged as reconnaissance. Practise only against a lab server that you control.

### Greylisting, catch-all, and relay behaviour

Greylisting temporarily rejects a message from an unknown source. A legitimate server retries later. A probe that sends once may see a failure and wrongly conclude that the mailbox does not exist. Catch-all acceptance makes the opposite error. The server accepts every local part, so a probe always sees success.

Some domains route all mail through a provider. The provider may hide the organisation's mailbox list. A small organisation may run its own server with different behaviour. These variations explain why a single method cannot produce a universal answer.

### DNS signals and their meaning

A domain with no MX record may still accept mail through implicit address fallback, as RFC 5321 permits. A null MX record states that the domain accepts no mail. A valid SPF record authorises senders. A DKIM key record shows that a domain signs messages. A DMARC record publishes a policy. None of these records enumerates local parts.

A DNS TXT record may contain a domain verification token from a service. That token shows that someone configured the domain at some time. It does not show who configured it or whether a mailbox exists.

### Authentication results are domain-level

SPF, DKIM, and DMARC operate on domains. A pass result from any of them describes the domain and the message. It does not describe the local part. A message that passes DMARC may come from a role account that hundreds of people can read. A message that fails DMARC may come from a legitimate vendor with a misconfigured return path. Keep the claim at the domain level.

## Verification and Analysis

### A decision table

| Question | Method | What a positive result means |
|---|---|---|
| Is the string valid | Parser | Grammar accepted |
| Does the domain exist | DNS lookup | Name resolved or records present |
| Does the domain accept mail | MX or null MX check | Routing exists or is explicitly absent |
| Is the local part known | Lab SMTP probe only | The lab server accepted the recipient |
| Does a person control it | Cooperation or authoritative source | Direct evidence from the owner |

The table is a guardrail. A result in one row cannot be moved into another row. Write the row name in the notebook next to each finding.

### Interpreting contradictory results

A syntax check may pass while DNS fails. That can happen with a newly registered domain or a typo. A domain may have valid MX records while a lab probe fails. That can happen because the server uses greylisting or rejects the lab sender. A breach service may report an address while a DNS check shows that the domain no longer exists. That can happen because the breach is historical.

When results conflict, record all of them with dates. Do not pick the result that supports a preferred story. State which claim each result addresses. Most conflicts disappear once the questions are separated.

### False positives and negatives

A false positive occurs when a check suggests success for the wrong reason. A catch-all server accepts an invented local part. A parser accepts a string that no provider allows. A public profile lists an address that no longer works.

A false negative occurs when a check suggests failure for the wrong reason. A server disables VRFY. A resolver returns a cached old answer. A temporary DNS error causes a timeout. Both kinds of error are common. A careful report names the failure mode.

### Confidence and claims

Use high confidence only for the literal record or response observed. Use medium confidence for a statement about mail configuration. Use low confidence for any statement about a mailbox or a person. When a claim cannot be supported, write that it is unknown. Unknown is a valid result.

## Practical Implementation

### Objective

Run passive checks on a reserved or owned address and interpret the results. Then run an active mailbox test only against a local lab server.

### Dependencies

Use Python 3.11 with `dnspython` and the standard library email package.

```bash
python3 -m pip install dnspython
```

The command installs the DNS library. No SMTP library is needed for the passive part.

### Passive check workflow

```python
from email.utils import parseaddr
import dns.resolver

ADDRESS = "lab.user@example.test"

def passive_check(address):
    """Return passive results for an owned or reserved address."""
    display, bare = parseaddr(address)
    syntax_ok = "@" in bare and bare.count("@") == 1
    local, domain = bare.rsplit("@", 1) if "@" in bare else ("", "")
    try:
        dns.resolver.resolve(domain, "MX")
        mx_present = True
    except (dns.resolver.NoAnswer, dns.resolver.NXDOMAIN, dns.resolver.NoNameservers):
        mx_present = False
    return {
        "syntax_ok": syntax_ok,
        "local": local,
        "domain": domain,
        "mx_present": mx_present,
    }

print(passive_check(ADDRESS))
```

The function parses the address, checks for one at sign, and queries MX records. It catches three DNS errors. It returns a dictionary. The output is illustrative because the reserved domain may have no records and no query was executed. The code is labelled NOT_TESTED.

### Local lab SMTP test

For a lab server you control, a controlled conversation can show how the server responds. Use a local address and a local SMTP service. The commands below are a syntax example only.

```text
EHLO lab.local
MAIL FROM:<sender@example.test>
RCPT TO:<lab.user@example.test>
QUIT
```

These lines represent an SMTP dialogue. They are not executed here. Run them only against a local service in an isolated network. The response tells you about that lab server only. It says nothing about any public mailbox.

### Recording results

| Check | Result | Row in decision table | Limit |
|---|---|---|---|
| Syntax | pass | Syntax | No domain contact |
| MX | none observed | Domain configuration | Reserved domain |
| Mailbox | not tested | Mailbox existence | Not executed |
| Ownership | unknown | Ownership | Needs owner cooperation |

The table prevents a pass in one row from being reported as a pass in another.

## Advanced Considerations

### Automation limits

A tool that claims to verify thousands of addresses is usually doing syntax checks and DNS lookups. Read the documentation. If it performs SMTP probes, check the legal and terms implications. Do not use such a tool on lists of addresses that belong to other people. Cache DNS answers and respect rate limits.

### Researcher privacy and OPSEC

An SMTP probe reveals the sender address and the source IP to the receiving server. Use a lab sender address. Do not use a personal address. Keep the lab network isolated. Do not reuse research credentials.

### Legal and ethical limits

Do not attempt to reset passwords, trigger verification emails, or test login forms for accounts you do not own. Do not collect credentials. Do not use breach data to verify an address belonging to someone else. If a course or client requires such work, it must be in an authorised scope with written permission and a synthetic target.

### Defensive value

An organisation can learn from attempts to enumerate its mail. Mail logs may show repeated VRFY commands or many RCPT failures from one source. These are indicators of reconnaissance. They are not proof of an attack. Rate limiting and disabling VRFY reduce the signal available to an attacker. Catch-all routing reduces enumeration but can increase spam. Document the trade-off.

### Connecting to the rest of the module

This note closes the loop on [[Email-Address-Structure]], [[MX-Record-Analysis]], [[SPF]], [[DKIM]], and [[DMARC]]. It limits claims from [[Public-Email-Exposure]] and [[Public-Account-Discovery]]. [[Account-Enumeration-Risks]] covers the defensive side of probing. [[Breach-Notification-Services]] covers self-checks. Cross-domain verification guidance is in `01-OSINT-Fundamentals/` and `10-Reporting-and-Operational-Security/`.

### Historical verification attempts

Early SMTP implementations often answered VRFY with useful information. Administrators later disabled it because spammers used it to build address lists. EXPN had a similar fate. A student reading an old tutorial may see advice to run VRFY against a public server. That advice is outdated and often ineffective. A modern response may be a polite refusal, a generic error, or no answer at all.

Web-based verification tools appeared later. Some of them only check syntax. Some perform a DNS lookup. A few attempt an SMTP conversation. Their marketing language often overstates what they can know. Read the documentation and the privacy policy. If a tool asks you to upload a list of addresses that belong to other people, do not do it.

### A worked lab scenario

A lab runs a local mail server on an isolated network. The researcher controls both sender and recipient addresses. The server has one real mailbox and a catch-all rule. The researcher sends a test message to the real mailbox and to an invented local part. Both are accepted because of the catch-all rule. The SMTP responses alone cannot distinguish them. The researcher then inspects the local mail store and sees where each message was delivered.

This scenario demonstrates the core limit. Even an active probe on a controlled server can be ambiguous if the server uses catch-all routing. If the lab removes the catch-all rule and disables VRFY, the RCPT response changes. The researcher can compare the two configurations. The lesson is that verification depends on server policy, not on a universal property of addresses.

### Comparing verification methods

| Method | Passive or active | Strongest claim | Weakness |
|---|---|---|---|
| Grammar parser | Passive | String matches the grammar | No server contact |
| DNS lookup | Passive | Domain records exist | No mailbox information |
| MX inspection | Passive | Routing instruction exists | No mailbox information |
| VRFY command | Active | Server answered a question | Usually disabled |
| RCPT test | Active | Server accepted a recipient | Catch-all and greylisting |
| Breach check | Passive but sensitive | Address appeared in a dataset | Not mailbox verification |
| Owner cooperation | Active with consent | Owner confirms control | Requires trust |

The table shows that no passive method reaches mailbox existence. It also shows that active methods need authorisation. A report should say which row produced each finding.

### Common mistakes and corrections

The first mistake is reporting a syntax pass as a verified address. The second is treating an MX record as proof that a specific inbox exists. The third is using a single SMTP response as proof. The fourth is ignoring the time of observation. The fifth is confusing a breach notification with account ownership.

Correct each mistake by narrowing the claim. Write what was checked, what the response was, and what remains unknown. A sentence such as "mailbox existence was not determined" is a strong result because it is honest. A sentence such as "the address is real" is weak because it hides the method.

### Deep dive: why a catch-all changes everything

A catch-all mailbox accepts mail for any local part at a domain. From the outside, every address looks valid. A student who tests five invented local parts and sees five acceptances may conclude that all five belong to real people. That conclusion is wrong. The server accepted them because of a domain-wide rule.

Catch-all routing is often chosen for practical reasons. An organisation may want to receive mail at addresses that were never published. It may want to catch typos. It may use a legacy system that forwards everything. The configuration is not suspicious by itself. It simply removes the signal that a probe would otherwise use.

The opposite configuration also causes errors. A server that rejects unknown recipients gives a clean signal only if the rejection is truly about the local part. A server may reject because of rate limiting, greylisting, a blocked sender IP, or a temporary failure. A careful experiment changes one variable at a time. Send from a clean lab address, wait between attempts, and repeat before interpreting a result.

### Deep dive: DNS answers and caching

A DNS answer is a snapshot shaped by caching. A resolver may hold an older MX record for the remaining time to live. If a domain migrated providers recently, two researchers can see different answers. Both answers are correct for their resolver at their time. Record the resolver address and the time.

An authoritative answer is stronger than a cached one. A tool can request that the authoritative flag be shown in the response. When the flag is absent, the answer came from a cache. This does not make it wrong. It means the information may be older than the query. For a time-sensitive claim, note the difference.

A negative answer also has a lifetime. A resolver may cache the fact that a name has no MX record. A domain can publish a record later, but the resolver will keep returning no answer until the negative cache expires. A student who repeats a query immediately may see the same old result and assume the domain is unchanged.

### Writing an honest verification section

A report section on verification should contain four parts. First, list the checks that were performed and the tools used. Second, list the results exactly as observed. Third, state what each result supports. Fourth, state what remains unknown. This structure prevents a result from being promoted beyond its meaning.

A sample sentence follows. A passive MX lookup for the reserved domain returned no answer, and the code labelled NOT_TESTED because it was not executed in this environment. That sentence is precise about the method, the result, and the validation status. It does not claim that the domain cannot receive mail. It also leaves room for a later check with a different resolver, which may return a different answer after a configuration change or a cache expiry.

## References

- [RFC 5321 — Simple Mail Transfer Protocol](https://www.rfc-editor.org/rfc/rfc5321) — IETF. 2008. Accessed 2026-11-27.
- [RFC 5322 — Internet Message Format](https://www.rfc-editor.org/rfc/rfc5322) — IETF. 2008. Accessed 2026-11-27.
- [RFC 7208 — Sender Policy Framework](https://www.rfc-editor.org/rfc/rfc7208) — IETF. 2014. Accessed 2026-11-27.
- [RFC 7489 — Domain-based Message Authentication, Reporting, and Conformance](https://www.rfc-editor.org/rfc/rfc7489) — IETF. 2015. Accessed 2026-11-27.
- [RFC 2606 — Reserved Top Level DNS Names](https://www.rfc-editor.org/rfc/rfc2606) — IETF. 1999. Accessed 2026-11-27.
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) — OWASP Foundation. 2026. Accessed 2026-11-27.
- [dnspython documentation](https://www.dnspython.org/docs/2.7.0/) — dnspython project. 2026. Accessed 2026-11-27.
