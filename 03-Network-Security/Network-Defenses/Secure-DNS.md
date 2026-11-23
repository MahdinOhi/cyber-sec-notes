---
title: Secure DNS (DNSSEC and Resolver Hardening)
aliases:
  - DNSSEC
  - Secure DNS
  - DNS validation chain
tags:
  - network-security
  - dns
  - dnssec
  - protocols
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Secure DNS

> [!info]+ Key idea
>
> Secure DNS means making Domain Name System (DNS) replies trustworthy and the lookup process private. DNSSEC cryptographically signs DNS data so a resolver can verify its authenticity and integrity, while resolver hardening and encrypted transports reduce spoofing, cache poisoning, and eavesdropping.

> [!important]+ Where this note sits
>
> The DNS protocol and record types are documented in `01-Networking-Fundamentals/Protocols/DNS.md` and linked here as [[DNS]]. This note covers DNSSEC (RFCs 4033-4035), the validation chain, DANE, DNS cookies, and resolver hardening. [[DNS-over-HTTPS]] and [[DNS-over-TLS]] cover transport encryption for DNS, and [[DNS-Monitoring]] covers observation.

---

## 1. What Is Wrong With Plain DNS

DNS was designed in an era of implicit trust. A resolver sends a query and accepts the first plausible reply. The protocol lacks authentication: nothing cryptographically proves that a reply came from the authoritative server or was not changed in transit.

This enables several attacks, covered in Module 2:

- DNS spoofing and cache poisoning ([[DNS-Cache-Poisoning]]). An attacker injects a false reply, causing the resolver to cache a wrong address and redirect users.
- Eavesdropping. Anyone on the path can see which names a user looks up, leaking browsing behaviour.
- Manipulation by a hostile network or resolver.

DNSSEC addresses authenticity and integrity. It does not provide confidentiality; for that, use [[DNS-over-HTTPS]] or [[DNS-over-TLS]].

> [!note]+ DNSSEC does not encrypt
>
> A common misconception is that DNSSEC hides queries. It does not. DNSSEC signs data so it can be verified; the queries and replies remain in plaintext unless an encrypted transport is added. The two technologies are complementary.

---

## 2. DNSSEC Records and Concepts

DNSSEC adds new record types to DNS:

| Record | Name | Purpose |
|---|---|---|
| DNSKEY | DNS public key | The public key used to verify signatures in a zone |
| RRSIG | Resource record signature | Signature over a set of records |
| DS | Delegation signer | Hash of a child's DNSKEY, stored in the parent zone |
| NSEC / NSEC3 | Next secure | Prove that a name or record does not exist (authenticated denial of existence) |
| CD | Checking disabled flag | Tells a resolver not to perform validation itself |

Two operations underpin it:

- Signing. The zone owner signs each record set with a private key (the zone signing key, ZSK) and publishes the signature as an RRSIG record.
- Validation. A resolver uses the corresponding public DNSKEY to verify the RRSIG, confirming the records are authentic and unchanged.

Keys are organized in a hierarchy: a key signing key (KSK) signs the DNSKEY record set, and the ZSK signs ordinary records. The KSK's hash is placed in the parent zone as a DS record, linking trust upward.

---

## 3. The Chain of Trust

DNSSEC validation relies on a chain from a trusted starting point, the root zone's trust anchor, down to the queried record.

```mermaid
flowchart TD
    ROOT["Root trust anchor<br/>root DNSKEY / DS"] -->|"validates DS for .test-like TLD"| TLD["Top-level zone<br/>DNSKEY validates its DS"]
    TLD -->|"validates DS for example.com"| DOM["example.com zone<br/>DNSKEY validates RRSIG"]
    DOM -->|"RRSIG verified with ZSK"| REC["Answer record, e.g. A record"]
    REC --> VAL["Validated answer returned to client"]
    DOM -.->|"NSEC3 proves no such name"| NX["Authenticated negative answer"]
```

Explanation of the chain:

1. The resolver starts with a trust anchor: the authenticated DNSKEY of the root zone.
2. It validates the root's signature over the DS record for the top-level domain (TLD) zone.
3. It uses that DS to validate the TLD's DNSKEY, then the TLD's signature over the DS for the next zone.
4. At the target zone, it validates the DNSKEY and then the RRSIG over the answer record.
5. If every step passes, the answer is authentic. If a name does not exist, NSEC or NSEC3 records provide a signed proof of non-existence.

> [!note]+ Why the chain matters
>
> An attacker who controls one server cannot forge the chain unless they can also break the signatures higher up, which requires the corresponding private keys. This is what makes cache poisoning far harder against a validating resolver. The root trust anchor is distributed to resolvers and updated through a defined process.

---

## 4. DANE

DNS-based Authentication of Named Entities (DANE, RFC 6698) uses DNSSEC to bind a certificate or public key to a name. The TLSA record stores a hash of the expected certificate or public key.

A client that trusts DNSSEC can check the TLSA record before accepting a TLS certificate, providing an additional or alternative trust path to the public certificate-authority system. DANE is used with SMTP ([[Secure-Email-Transport]]) and can be used for other TLS services.

Example TLSA record (illustrative):

```text
_443._tcp.lab.example.test. 3600 IN TLSA 3 1 1 3A7F...
```

Fields:

- `_443._tcp` indicates the service port and transport.
- `TLSA` is the record type.
- The first number is the usage (3 means DANE-EE, certificate usage for the end entity, no CA required).
- The second is the selector (1 means subject public key info).
- The third is the matching type (1 means SHA-256 hash).
- The long hexadecimal value is the hash.

DANE only works when the DNS chain is validated; without DNSSEC, an attacker who can forge DNS replies could also forge the TLSA record.

---

## 5. DNS Cookies

DNS cookies (RFC 7873) are a lightweight mechanism to protect against spoofing and amplification. The client and server derive small tokens from a shared secret and include them in queries and responses.

- A valid server cookie lets the server treat the client as legitimate, allowing it to respond to more queries and apply rate limits more selectively.
- An invalid or missing cookie signals that the source address may be spoofed, so the server can respond with a small "bad cookie" reply containing a fresh cookie instead of a full answer.

This is particularly useful for authoritative servers defending against amplification attacks ([[Amplification-Attacks]]), because it makes it harder to use the server to reflect traffic to a victim. Cookies are not a replacement for DNSSEC: they protect the transaction, not the authenticity of the data.

---

## 6. Resolver Hardening

Even without full DNSSEC deployment, resolvers can be hardened.

- Use a validating resolver that performs DNSSEC validation and returns SERVFAIL when validation fails.
- Restrict recursion to authorized clients so the resolver cannot be abused for amplification. Open resolvers are a serious abuse vector.
- Implement response rate limiting (RRL) to reduce amplification.
- Use source port randomization and transaction ID randomization, making cache poisoning harder.
- Disable or limit dangerous features such as `k` rtt and glue fetching where not needed.
- Keep resolver software patched; DNS implementations have had serious vulnerabilities.
- Separate recursive and authoritative roles onto different servers where possible.
- Monitor DNS logs and queries ([[DNS-Monitoring]]) for anomalies such as tunneling (long, random names) or unusual query volumes.

BIND configuration excerpt enabling validation and restricting recursion (Ubuntu 24.04, BIND 9.18+):

```text
options {
    directory "/var/cache/bind";
    recursion yes;
    allow-recursion { 192.168.56.0/24; localhost; };
    dnssec-validation auto;
    rate-limit { responses-per-second 10; };
    listen-on { 192.168.56.53; };
};
```

Explanation:

- `recursion yes` with `allow-recursion` restricts recursive queries to the lab network, preventing abuse as an open resolver.
- `dnssec-validation auto` enables DNSSEC validation using the built-in root trust anchor, which is updated automatically.
- `rate-limit` configures response rate limiting to reduce amplification potential.
- `listen-on` binds the service to a specific lab address.

> [!warning]+ Access-affecting change
>
> Misconfiguring `allow-recursion` can break name resolution for clients or turn your server into an open resolver. Test from an authorized lab client and verify with an external-style test only against your own host. Take a configuration backup before reloading BIND.

---

## 7. Verification Commands

Check DNSSEC validation with `dig`:

```bash
dig +dnssec lab.example.test A @192.168.56.53
```

Explanation:

- `+dnssec` requests DNSSEC records (RRSIG) in the response.
- `A` queries the address record.
- `@192.168.56.53` sends the query to your lab resolver.

In the answer, look for the `ad` (authenticated data) flag in the flags line, which indicates the resolver validated the answer, and for RRSIG records. An ` SERVFAIL` response with `+dnssec` can indicate a validation failure, which is the secure behaviour when data cannot be verified.

On Windows 11 23H2 / Server 2022, inspect configured DNS servers:

```powershell
Get-DnsClientServerAddress -AddressFamily IPv4 |
    Select-Object InterfaceAlias, ServerAddresses
```

Explanation: `Get-DnsClientServerAddress` lists the DNS server addresses configured on each network interface; `-AddressFamily IPv4` limits output to IPv4; `Select-Object` narrows the columns. This verifies which resolver a host uses, an important step before testing DNSSEC or encrypted DNS. Run in PowerShell; no elevation is required for reading.

To set a lab resolver on Windows (access-affecting):

```powershell
Set-DnsClientServerAddress -InterfaceIndex 4 -ServerAddresses 192.168.56.53
```

This changes the resolver for interface index 4. Verify the index with `Get-NetAdapter` first, and know how to revert to DHCP with `Set-DnsClientServerAddress -InterfaceIndex 4 -ResetServerAddresses`.

---

## 8. Limitations and Common Errors

- Partial deployment. DNSSEC only protects zones that are signed and resolvers that validate. Many zones remain unsigned.
- Operational complexity. Key rollover, DS updates, and trust anchor maintenance require care; a mistake can make a zone unresolvable.
- No confidentiality. DNSSEC does not hide queries; use encrypted transports for that.
- Validation failures. A misconfigured signed zone produces SERVFAIL for validating resolvers, appearing as an outage.
- Clock issues. DNSSEC signatures have validity periods; incorrect clocks cause validation failures.

> [!note]+ Deployment reality
>
> DNSSEC deployment has grown but is still incomplete. Many organizations validate on their resolvers but do not sign their own zones. Encrypted DNS transports are more widely deployed than DNSSEC for privacy, but they do not replace the authenticity that DNSSEC provides.

---

## References

- Arends, R. et al. *RFC 4033: DNS Security Introduction and Requirements*. IETF, March 2005. https://www.rfc-editor.org/rfc/rfc4033. Accessed 2026-11-23.
- Arends, R. et al. *RFC 4034: Resource Records for the DNS Security Extensions*. IETF, March 2005. https://www.rfc-editor.org/rfc/rfc4034. Accessed 2026-11-23.
- Arends, R. et al. *RFC 4035: Protocol Modifications for the DNS Security Extensions*. IETF, March 2005. https://www.rfc-editor.org/rfc/rfc4035. Accessed 2026-11-23.
- Hoffman, P. and Schlyter, J. *RFC 6698: The DNS-Based Authentication of Named Entities (DANE) Transport Layer Security (TLS) Protocol: TLSA*. IETF, August 2012. https://www.rfc-editor.org/rfc/rfc6698. Accessed 2026-11-23.
- Eastlake, D. *RFC 7873: Domain Name System (DNS) Cookies*. IETF, April 2016. https://www.rfc-editor.org/rfc/rfc7873. Accessed 2026-11-23.
- Internet Systems Consortium. *BIND 9 Administrator Reference Manual*. ISC, current. https://bind9.readthedocs.io/. Accessed 2026-11-23.
- Microsoft. *Get-DnsClientServerAddress and Set-DnsClientServerAddress*. Microsoft Learn, current. https://learn.microsoft.com/en-us/powershell/module/dnsclient/. Accessed 2026-11-23.
