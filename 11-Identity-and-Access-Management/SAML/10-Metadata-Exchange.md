---
title: Metadata Exchange
module: Identity and Access Management
category: SAML
difficulty: Intermediate
tags:
  - saml
  - metadata
  - federation
  - key-rotation
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - OASIS SAML 2.0 Metadata
  - OASIS SAML 2.0 Security and Privacy Considerations
---

# Metadata Exchange

> [!info]+ Key idea
>
> Metadata must move from one party to another through a channel that protects it from modification. The way metadata is exchanged determines how much trust can be placed in the endpoints and keys it contains.

Metadata is useless until each party has the other's copy. In a small deployment an administrator may copy files by hand. In a federation with hundreds of members, metadata is aggregated and signed. This note explains the exchange models, the validity fields, and the operational practices that keep trust current. The document structure itself is in [[05-Metadata]].

## 1. Why the channel matters

Metadata contains public keys and URLs. If an attacker can change either, they can redirect logins to their own system or make the SP verify signatures with the attacker's key. Metadata is therefore a high-value target even though it contains no secrets.

An exchange model must answer three questions.

1. How does a party know that the metadata came from the claimed source?
2. How does a party know that the metadata was not changed in transit?
3. How does a party know that the metadata is still current?

## 2. Exchange models

### 2.1 Manual file exchange

The simplest model. An administrator downloads metadata from the other party's site, checks it through a second channel, and loads it into the local system. This works for a small circle of trust.

The weakness is operational. Metadata has a `validUntil` date. If nobody reloads it, trust breaks when the date passes. Manual exchange also scales poorly.

### 2.2 URL fetch

The SP fetches the IdP's metadata from a URL on a schedule. HTTPS protects the transfer in transit. The SP still needs to decide whether to trust the fetched content. Fetching from the IdP's own authenticated site is a common choice.

A URL fetch does not prove that the site belongs to the IdP named in the metadata. Certificate validation of the HTTPS server helps, but the entity identifier check is separate.

### 2.3 Signed metadata bundle

A federation operator collects metadata from all members, signs the combined `EntitiesDescriptor`, and publishes it. Each participant verifies the operator's signature with a key that was trusted in advance. This model scales well and gives a single revocation point.

The operator's signature covers all entities in the bundle. Inclusion in the bundle means the operator published the record. It does not automatically mean the operator audited the member's security.

### 2.4 Metadata query

A query service returns metadata for one entity on request. A common pattern is to serve metadata at a URL derived from the entity identifier. This avoids distributing a huge bundle to every participant. The response must still be protected, often with a signature or a trusted transport.

## 3. The validity fields

The metadata schema defines two attributes that control freshness.

| Attribute | Applies to | Meaning |
|---|---|---|
| `validUntil` | `EntityDescriptor` or `EntitiesDescriptor` | Time after which the metadata must not be used |
| `cacheDuration` | `EntityDescriptor` or `EntitiesDescriptor` | How long a consumer may cache before refreshing |

`validUntil` is a hard limit. `cacheDuration` is a refresh hint. A consumer should reload before the cache expires and must stop using the metadata when `validUntil` passes.

The diagram shows a typical refresh cycle.

```mermaid
flowchart TD
  A["Load metadata bundle"] --> B["Verify signature or channel"]
  B --> C["Read validUntil and cacheDuration"]
  C --> D["Use metadata for logins"]
  D --> E["Refresh timer expires"]
  E --> A
  C --> F["validUntil passes"]
  F --> G["Stop trusting metadata"]
```

The diagram shows two paths. Normal operation loops through refresh. If the hard expiry passes, the consumer must stop using the metadata until fresh data arrives.

## 4. Key rotation through metadata

Key rotation is the main reason metadata exchange must be reliable. A typical rotation follows these steps.

1. The IdP generates a new signing key pair.
2. The IdP adds the new public key to its metadata while keeping the old key.
3. The updated metadata is published and fetched by all SPs.
4. After a propagation period, the IdP switches to signing with the new key.
5. After all cached metadata has refreshed, the old key is removed.

The overlap period is essential. An SP with old metadata will still accept the old key. An SP with new metadata will accept either key if both are published. Skipping the overlap breaks logins.

> [!warning]+ Publish before you switch
>
> Never begin signing with a new key before the new certificate appears in the metadata that SPs have loaded. The result is a total login outage until caches refresh.

## 5. Protecting the metadata store

The local copy of metadata is a trust anchor. Protect it like a security control.

- Store it in a location writable only by the administrator or the automated fetcher.
- Record the source and the time of acquisition.
- Verify signatures when using a bundle.
- Keep the previous version so you can recover from a bad update.
- Alert when `validUntil` is near.
- Log every reload.

An attacker who can write to the metadata store can take over every login without touching application code.

## 6. Failure modes

| Failure | Effect | Mitigation |
|---|---|---|
| Metadata expires over a holiday | All logins fail | Alert before `validUntil` |
| Bundle signature invalid | Metadata rejected | Keep last known good copy and alert |
| New key published too late | Signature validation fails | Follow the overlap procedure |
| Entity identifier changes | Trust configuration breaks | Treat `entityID` as permanent |
| Endpoint URL changes without reload | Responses arrive at unexpected URLs | Update metadata in advance |
| Fetch from an untrusted URL | Attacker controls keys | Verify source and signature |

## 7. Checking freshness in Python

The following snippet reads `validUntil` and `cacheDuration` from a metadata file and reports whether it is expired. It is illustrative and `NOT_TESTED`.

```python
from xml.etree import ElementTree as ET
from datetime import datetime, timezone, timedelta
import re
import sys

root = ET.parse(sys.argv[1]).getroot()
raw = root.get("validUntil")
cache = root.get("cacheDuration")
now = datetime.now(timezone.utc)

if raw:
    until = datetime.fromisoformat(raw.replace("Z", "+00:00"))
    print("validUntil:", until.isoformat(), "expired:", until <= now)
else:
    print("validUntil: absent")

if cache:
    # ISO 8601 durations such as PT48H are parsed here in a minimal form.
    match = re.fullmatch(r"PT(\d+)H", cache)
    print("cacheDuration:", cache,
          "hours:", match.group(1) if match else "unsupported format")
else:
    print("cacheDuration: absent")
```

Purpose: to demonstrate freshness checks before metadata is used.

Prerequisites: Python 3.9 or later and a metadata file.

Installation: none.

Execution: `python check_freshness.py metadata.xml`.

Expected output format: two or three labelled lines with values and status.

Error handling: malformed XML raises `ParseError`. A bad date raises `ValueError`.

Security considerations: the snippet does not verify a metadata signature. Freshness alone does not prove authenticity.

Limitations: the duration parser handles only whole-hour `PTnH` values. Use a proper ISO 8601 duration library in production.

Testing: `NOT_TESTED`.

## 8. Operational guidance

Keep metadata exchange boring. Predictable, documented, and monitored processes are safer than clever ones.

- Use a single trusted source for each federation bundle.
- Automate fetches but review changes to keys.
- Keep a change log of metadata updates.
- Test expiry handling in a lab before production.
- Remove old keys only after the maximum cache duration has passed.

## 9. Relationship to other notes

[[04-Federation-and-Trust]] explains the federation context. [[05-Metadata]] explains the document. [[11-Signing-and-Encryption-Certificates]] covers the keys inside metadata. [[33-Certificate-Management]] covers rotation in more detail. [[39-Metadata-Generation]] shows how to generate metadata in a lab.

## 9. Trust on first use

Every metadata exchange has a first moment. Before that moment, the two parties have no configured trust. The first exchange is therefore the most sensitive step.

A secure first exchange uses two channels. The metadata file travels over one channel, such as HTTPS. A fingerprint of its signing certificate travels over another channel, such as a phone call or a signed email from a known contact. The receiver compares the fingerprint before accepting the file. This defeats an attacker who can intercept only one channel.

Skipping the second channel is a common mistake. Downloading metadata from a URL that looks correct is not enough. A domain that is close to the real one, a compromised website, or a manipulated DNS answer can all deliver an attacker's file. Once that file is accepted, every assertion signed by the attacker's key will pass verification.

The same principle applies to federation bundles. Obtain the operator's signing certificate through a controlled process and pin it. The signature on later bundles then protects the content. If the operator's certificate changes, verify the change through the same controlled process.

## 10. Refresh scheduling

A metadata refresh job should run more often than `cacheDuration` and well before `validUntil`. A common pattern is to fetch halfway through the cache duration and alert when the remaining validity falls below a threshold.

The fetch should write to a staging file. Validate the staged file completely, including signature, expiry, and policy checks. Only then replace the active file with an atomic rename. A login that reads the file during the swap sees either the old complete version or the new complete version, never a partial one.

Keep the last known good version. If a fetch fails or a new bundle is invalid, continue with the previous copy until its `validUntil` passes. At that point, fail closed and alert. Continuing beyond `validUntil` means trusting information the publisher has declared stale.

Log every refresh with the source, time, result, and fingerprint of the signing certificate. This log is the evidence needed during an incident.

## 11. Detecting malicious changes

An attacker who can modify metadata gains control of trust. Detecting that requires comparing new metadata with what was known before.

The strongest signal is a change to a signing certificate. Certificate changes are rare and planned. Any change that was not announced should stop the load and trigger verification through a second channel.

Endpoint changes deserve attention too. A new ACS URL may be legitimate, but it may also redirect assertions to an attacker. Compare new endpoints against the previous version and review additions.

Entity identifier changes are almost never legitimate. An identifier is a permanent name. A document that changes it is a new entity, and it should not silently replace the old one.

A useful automated check reports the following differences: added or removed keys, added or removed endpoints, changed validity dates, and changed role descriptors. Review each difference before accepting the update.

## 12. Operational failure case

Consider a synthetic failure. A federation operator republishes a bundle with a corrected `validUntil`. An SP fetches it, validates the signature, and loads it. Ten minutes later, logins begin to fail.

Investigation shows that the new bundle accidentally omitted one IdP. The SP had replaced its active metadata file, so the IdP was no longer trusted. The signature was valid and the expiry was correct. Every automated check passed because none of them compared the entity list with the previous version.

The fix is a policy rule that blocks updates removing an entity unless an administrator approves. This illustrates an important point. Signature validation proves who published the bundle. It does not prove that the content is correct for your deployment.

## 13. Scaling metadata distribution

At small scale, each party fetches a single file. At large scale, that file may be large and change often. Parsing it on every login is wasteful. Parse once, cache the parsed representation, and refresh on a schedule.

A query service reduces the size of each lookup. A consumer asks for one entity and receives one descriptor. The response must be protected, either by a signature or by a trusted transport. A query service also introduces a runtime dependency, so keep a local cache of recent responses.

Some federations combine both. The bundle provides the list of entities and their keys. The query service provides fresh details for a specific entity. Use the bundle for startup and the query service for updates. This design survives a temporary query outage.

## 14. Learning checklist

You should now be able to do the following.

1. Explain why the first metadata exchange needs two channels.
2. Describe a safe refresh schedule.
3. Explain staging and atomic replacement.
4. Name three changes that deserve review.
5. Describe why a valid signature does not prove correct content.
6. Compare a full bundle with a query service.
7. Explain when to fail closed on expired metadata.

## 15. Study questions and answers

Question one: why is metadata exchange a security process rather than a configuration task? Answer: because metadata contains the keys that define trust. Anyone who can modify it can make an SP accept assertions from an attacker. The file is public, but its integrity is critical.

Question two: what does a signature on a metadata bundle prove? Answer: that the holder of the signing key published that exact content. It does not prove that the content is correct for your deployment. A bundle can be signed and still omit an entity you need.

Question three: how should the first metadata file be obtained? Answer: through two channels. Download or receive the file over one channel, and verify a fingerprint of its signing key over a different channel. This prevents an attacker who controls only one channel from substituting the file.

Question four: what is the difference between `validUntil` and `cacheDuration`? Answer: `validUntil` is a hard expiry after which the metadata must not be used. `cacheDuration` is a hint about how long a consumer may keep a copy before refreshing. A consumer should refresh before the cache expires and must stop at the hard expiry.

Question five: why is key rotation done with overlap? Answer: because different SPs refresh at different times. If the IdP publishes the new key while keeping the old one, both old and new metadata copies work. Removing the old key too early breaks logins at SPs that have not refreshed.

Question six: what is a staging file and why is it useful? Answer: it is a temporary location for a newly fetched metadata file. The consumer validates it there before replacing the active file. This prevents a partial or invalid file from being used during a login.

Question seven: when should a consumer fail closed? Answer: when the active metadata has passed `validUntil` and no valid replacement is available. Continuing to use stale metadata means trusting information the publisher marked as expired.

Question eight: what change in metadata deserves the most scrutiny? Answer: a change to a signing certificate. Such changes are planned and rare. An unexpected change should stop the update and trigger verification through a second channel.

Question nine: why compare new metadata with the previous version? Answer: because a valid signature does not catch content that is correct for the publisher but wrong for your deployment. An accidentally removed IdP is a common example.

Question ten: what does a query service trade away? Answer: it reduces the size of each lookup and simplifies clients, but it adds a runtime dependency. Keep a local cache so a temporary query outage does not block logins.

## Additional technical reference

The following tables collect the terms and configuration points that appear most often in this note. Use them as a review aid after reading the explanation above.

| Term or field | Meaning |
|---|---|
| `Bootstrap` | First acquisition of trust information |
| `Two channels` | File plus out-of-band fingerprint check |
| `Bundle` | Signed collection of entities |
| `Query service` | Returns one entity on request |
| `Staging file` | Validated temporary copy |
| `Atomic replacement` | Swap without partial reads |
| `Refresh` | Scheduled metadata reload |
| `Fail closed` | Stop using metadata when it expires |
| `CacheDuration` | Refresh hint |
| `validUntil` | Hard expiry |

| Common mistake | Correct approach |
|---|---|
| Downloading metadata from one channel only | Verify a fingerprint on a second channel |
| Replacing the active file directly | Validate in staging first |
| Removing an entity without review | Add a policy check |
| Ignoring expiry alerts | Automate monitoring |

## Additional study questions

Answer each question in your own words before reading the answer.

1. Why is the first exchange sensitive?

   Answer: There is no prior trust relationship.

2. How do two channels help?

   Answer: An attacker must control both to substitute the file.

3. What does a bundle signature prove?

   Answer: Who published it, not that it is correct for you.

4. When should metadata be refreshed?

   Answer: Before cacheDuration and well before validUntil.

5. What is staging?

   Answer: Validating a new file before replacing the active one.

6. When should a consumer fail closed?

   Answer: When metadata is expired and no valid replacement exists.

7. Which change deserves most scrutiny?

   Answer: A change to a signing certificate.

8. Why compare versions?

   Answer: To catch accidental removals or unexpected additions.

9. What does a query service trade away?

   Answer: It adds a runtime dependency.

10. Why keep the last known good copy?

   Answer: To survive a bad update or temporary outage.

11. How should refresh be logged?

   Answer: With source, time, result, and certificate fingerprint.

12. Why is metadata change management like code review?

   Answer: Changes to keys and endpoints affect trust.

## Advanced topics

### Threat analysis

The exchange process is a trust boundary. An attacker who controls the channel can replace keys or endpoints. Two-channel bootstrap and signature verification defend against this.

Stale metadata is a risk. An expired key may remain trusted, or a revoked entity may continue to work. Refresh before expiry and fail closed at `validUntil`.

Malicious changes such as an unexpected key or removed entity are hard to detect with signature checks alone. Compare each new version with the previous one and review differences.

Availability is also a concern. A query service that is down can block logins if no local cache exists. Keep the last known good copy.

### Implementation patterns

Implement refresh as a pipeline. Fetch to a staging location. Validate schema, signature, expiry, and policy. Compare with the previous version. Replace the active file atomically.

Alert on expiry, signature failures, key changes, and entity removals. Keep a change log with sources and fingerprints.

Use short cache durations that still tolerate outages. Choose a refresh interval well inside the cache duration.

For large federations, load a signed bundle at startup and use a query service for updates. Cache query results locally.

Write down the bootstrap procedure. An undocumented first exchange cannot be audited.

### Troubleshooting guide

If metadata loads fail, check the signature first. An invalid signature means the source or the pinned key changed.

If logins fail after a refresh, compare the new metadata with the old. An accidentally removed entity or key is a common cause.

If failures are intermittent, check cache timing. A stale copy may still be in use on some servers.

If a query service is slow, check the local cache. A missing cache makes the service part of every login path.

If expiry alerts fire, renew the bundle before `validUntil`. Continuing past expiry means trusting stale information.

### Extended review questions

1. Why two channels at bootstrap? Answer: To defeat an attacker on one channel.
2. What does a bundle signature prove? Answer: Who published it.
3. What does validUntil control? Answer: Hard expiry.
4. What does cacheDuration control? Answer: Refresh timing.
5. Why stage a fetch? Answer: To validate before use.
6. When do you fail closed? Answer: When metadata is expired with no replacement.
7. Which change needs most review? Answer: A signing certificate change.
8. Why compare versions? Answer: A valid bundle can still be wrong for you.
9. What does a query service trade away? Answer: It adds a runtime dependency.
10. Why keep the last good copy? Answer: To survive a bad update.
11. What should be logged? Answer: Source, time, result, and fingerprint.
12. Why document bootstrap? Answer: To allow audit and recovery.

## Final review: metadata exchange

This final section consolidates the operational view of metadata exchange. It is written for a reader who has finished the earlier sections and wants a compact checklist before applying the material in a lab.

### Threat summary

The main risks in this area are forged or altered messages, replay of captured messages, misrouting to the wrong endpoint, and leakage of sensitive values. Each risk has a matching control. Signatures and pinned keys address forgery. Time windows, request linkage, and replay caches address replay. Exact comparison of endpoint and audience values addresses misrouting. Encryption and careful logging address leakage. A deployment is secure only when all four families of control are present, because a gap in one family is not compensated by strength in another.

### Implementation summary

Use a maintained library for protocol handling. Keep configuration in metadata and keep stable rules in code. Centralize validation so every endpoint applies the same checks. Store all cross-request state in a shared expiring store. Load keys and endpoints at startup and refresh them on a schedule with a staging file and an atomic swap. Emit metrics for successes and for each validation failure reason. These habits make failures visible and reduce the chance that a change introduces a silent gap.

### Verification summary

Test the happy path, then test each rejection condition. A negative test should assert that no session was created, not merely that the request returned. Include cases with malformed XML, wrong keys, wrong issuers, wrong audiences, expired times, missing request linkage, and replayed identifiers. Keep synthetic identities and isolated systems for all testing. Never use production accounts or credentials in a lab.

### Final review questions

1. Why protect metadata integrity? Answer: It contains the keys and endpoints that define trust.
2. What is two-channel bootstrap? Answer: File on one channel, fingerprint verified on another.
3. What does a bundle signature prove? Answer: Who published the content.
4. Why stage a fetch? Answer: To validate before replacing the active file.
5. What is atomic replacement? Answer: A swap that never exposes a partial file.
6. When do you fail closed? Answer: When metadata is expired and no valid replacement exists.
7. Which change needs most review? Answer: A signing certificate change.
8. Why compare versions? Answer: A valid bundle can still be wrong for your deployment.
9. What does a query service trade away? Answer: It adds a runtime dependency.
10. Why keep the last good copy? Answer: To survive a bad update.
11. What should be logged? Answer: Source, time, result, and certificate fingerprint.
12. Why document bootstrap? Answer: To allow audit and recovery.

## References

- [OASIS SAML 2.0 Metadata](https://docs.oasis-open.org/security/saml/v2.0/saml-metadata-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Security and Privacy Considerations](https://docs.oasis-open.org/security/saml/v2.0/saml-sec-consider-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS SAML Metadata Schema](https://docs.oasis-open.org/security/saml/v2.0/saml-schema-metadata-2.0.xsd) — OASIS. 12 September 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Core](https://docs.oasis-open.org/security/saml/v2.0/saml-core-2.0-os.pdf) — OASIS. 17 March 2005. Accessed 2026-11-27.
- [OASIS Approved Errata for SAML 2.0](https://docs.oasis-open.org/security/saml/v2.0/sstc-saml-approved-errata-2.0.html) — OASIS. 1 May 2012. Accessed 2026-11-27.
