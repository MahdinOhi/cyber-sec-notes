---
title: Censys
module: References and Resources
category: Useful Links
resource_type: asset-search
difficulty: intermediate
status: MAINTAINED
last_verified: 2026-11-27
tags:
  - censys
  - asset-discovery
  - certificates
  - attack-surface
  - api
url: https://censys.com/
related_modules:
  - 03-Network-Security/
  - 08-Penetration-Testing/
  - 11-Identity-and-Access-Management/
  - 16-OSINT-and-Information-Gathering/
  - 15-References-and-Resources/
---

# Censys

> [!info]+ Key idea
>
> Censys is an internet asset search platform with strong host and certificate data. Its documentation describes a Platform, an Attack Surface Management module, and documented APIs.

## 1. Purpose and Scope

Censys is a commercial security company that operates an internet asset search platform. The address `https://censys.io/` redirected to `https://censys.com/` during verification. The canonical address returned HTTP 200. The documentation site `https://docs.censys.com/` returned HTTP 200 and was read directly.

The documentation describes a wide product. There is a Censys Platform with search, collections, report building, and datasets. There is an Attack Surface Management module, abbreviated ASM, that inventories assets and risks. There are Platform APIs, an ASM API, and a Data Downloads API. The documentation also describes an opt out process for data collection.

For a learner, Censys is useful as a second source alongside `[[Shodan]]`. It is especially strong for certificates and host history. That makes it relevant to `11-Identity-and-Access-Management/` as well as network security.

> [!note]+ Canonical address
>
> Use `https://censys.com/` in new notes. The older `censys.io` address still redirects, but a canonical citation is clearer.

## 2. Record

| Field | Value |
|---|---|
| Name | Censys |
| Official URL | https://censys.com/ |
| Organization | Censys, Inc. |
| Category | Threat and Malware Intel |
| Purpose | Search internet hosts, certificates, web properties, and attack surface data |
| Main features | Platform search, CenQL query language, certificate dataset, host dataset, collections, ASM module, APIs and SDKs |
| Access requirements | Web platform with accounts. API access uses credentials. Some features require paid plans. |
| Free or paid status | Documentation describes Free and Starter users plus Enterprise plans. No price is quoted here. |
| API availability | Confirmed. Platform API, ASM API, and Data Downloads API documented. |
| Practical use cases | Asset inventory of owned ranges, certificate research, exposure study, threat hunting education |
| Limitations | Commercial access model. Credit based entitlements. Observation data is not live proof. |
| Related vault modules | `03-Network-Security/`, `08-Penetration-Testing/`, `11-Identity-and-Access-Management/`, `16-OSINT-and-Information-Gathering/` |
| Last verified | 2026-11-27 |

## 3. Main Features and Content

The Platform documentation lists datasets by type. Host data, certificate data, web property data, TLS data, historical data, and JARM fingerprints are documented. A JARM fingerprint is a TLS server fingerprint used to group similar systems.

The query language is called Censys Query Language, abbreviated CenQL. The documentation has a dedicated language page, a query assistant, and a converter for legacy search queries. That is useful for a learner because it shows how a search language evolves.

The certificate endpoints are notable. The documentation describes retrieving a certificate by its SHA-256 fingerprint, retrieving raw PEM format, and retrieving up to 1,000 certificates in one call. A web property is identified by a hostname and port joined with a colon. A host is identified by IP address.

The ASM module covers inventory assets, certificate assets, domain assets, host assets, web entities, and risks. The documentation describes CVE risks and dangling DNS risks. That connects asset discovery to vulnerability context in `[[NIST-NVD]]`.

The documentation includes an opt out page for data collection. That is important for ethical study. A learner should understand that internet scanning has policy implications.

```mermaid
flowchart TD
  A["Owned domain or IP range"] --> B["Censys host and certificate lookup"]
  B --> C["Review observed services and certificates"]
  C --> D["Compare with the intended inventory"]
  D --> E["Write an exposure note"]
```

The diagram shows a defensive workflow. The learner checks only assets they control. The final note compares observation with intent.

## 4. Why This Resource Is Useful

Censys complements Shodan. A learner can compare the two sources for the same owned IP and see that they index different data. That teaches source diversity.

The certificate dataset is useful in identity studies. In `11-Identity-and-Access-Management/`, a student can learn how certificates are observed in the wild and how a fingerprint can link hosts. That is a practical extension of certificate theory.

The documentation is unusually transparent. It lists access tiers, credits, research access, and opt out policy. A learner can study the access model itself as an example of a modern security data service.

## 5. Practical Use in Authorized Work

1. Open the documentation and read the platform overview.
2. Identify the certificate, host, and web property datasets.
3. Choose a domain or IP range you own.
4. Look up one host and one certificate.
5. Record the observed services and certificate fingerprint.
6. Compare with the intended configuration in your lab inventory.
7. Write an exposure note in `03-Network-Security/` with the source and date.
8. Do not pivot to hosts you do not own.

Use the API only after reading the current credit model. Keep queries small. Cache results locally with the retrieval date.

## 6. Access Requirements and Cost

The documentation describes Free and Starter users and Enterprise plans. Credits are used for certain API endpoints. Some endpoints do not cost credits, such as several account and collection operations. This note does not quote a price or a credit allowance because those should be read on the official access tier page at the time of use.

An account is required for platform and API access. API credentials must be stored securely in environment variables.

## 7. API Availability

Confirmed. The documentation lists the Platform API, the ASM API, and the Data Downloads API. The Platform API covers global host, certificate, and web property lookups, search queries, aggregates, DNS resolution history, and host enrichment. The documentation also lists SDKs and a current API version page.

> [!warning]+ Access tiers
>
> Endpoint availability depends on the account tier. Check the Feature and Data Access Tiers page before writing a script. Do not assume an endpoint is available on a free account.

## 8. Limitations and Cautions

Censys is a commercial service. Some learning use may require a paid plan. A learner on a free account should focus on documentation and limited lookups.

Observed data is not current state. A certificate or service may have changed. Record the observation time and cite the platform page.

Searching an asset is not authorization to test it. Use owned ranges and follow the terms of service. The opt out documentation is a reminder that asset owners have rights.

## 9. Reliability and Source Type

Vendor operated search platform with detailed public documentation. Verification used direct fetches of the old domain, the canonical domain, and the documentation site. The old domain redirected to the canonical address. Status is `MAINTAINED`.

## 10. Related Vault Modules and Notes

- `03-Network-Security/` for exposure review.
- `08-Penetration-Testing/` for authorized scoping.
- `11-Identity-and-Access-Management/` for certificate context.
- `16-OSINT-and-Information-Gathering/` for source evaluation.
- `[[Shodan]]` for comparison.
- `[[GreyNoise]]` for noise classification.
- `[[NIST-NVD]]` for CVE context in ASM risks.

## 11. Verification Record

On 2026-11-27, `https://censys.io/` returned HTTP 200 and redirected to `https://censys.com/`. The canonical address and `https://docs.censys.com/` returned HTTP 200. Status is `MAINTAINED`.

## Worked Example

A learner owns a lab domain and wants to see what the internet observes about it. They open the Censys documentation and read the platform overview. They identify the host, certificate, and web property datasets. They look up one host by IP address and record the observed ports and services.

They then retrieve a certificate by its SHA-256 fingerprint and read the issuer and validity dates. That connects the asset view to `11-Identity-and-Access-Management/` theory. The learner writes a note stating what the certificate record proves: that a certificate with that fingerprint was observed. It does not prove that the current service still uses it.

The learner compares the observation with the lab configuration. One service appears that was not expected. They record it as a study finding. They do not probe it from an external host. The final note cites the documentation for field meanings and the platform page for the observation, with the access date.

A second example uses the ASM documentation. The learner reads the list of risk types, including CVE risks and dangling DNS risks. They explain how a CVE risk connects to `[[NIST-NVD]]` and how a DNS risk differs from a host vulnerability.

## Comparison with Related Resources

| Resource | Source type | Best for | Limitation |
|---|---|---|---|
| Censys | Commercial asset search | Hosts and certificates | Credit based access |
| `[[Shodan]]` | Asset search | Service banners | Different dataset |
| `[[GreyNoise]]` | Noise classifier | Scanner behaviour | Not assets |
| `[[NIST-NVD]]` | National database | Vulnerability scores | Not asset observations |

The table shows why two asset search sources are useful. They index different data. A learner should cite each separately.

## Common Mistakes and Misconceptions

1. Assuming an endpoint is available on a free account. Access tiers differ. Read the tier page.
2. Treating an observed certificate as current. It is a record of an observation at a time.
3. Searching a host you do not own and then probing it. Search is not permission.
4. Using the old domain in a new citation. Use the canonical address.

## Glossary and Source Notes

CenQL is the Censys Query Language. The documentation includes a language page, a query assistant, and a converter for legacy queries. A learner should write queries in the documented syntax rather than guessing.

A web property is identified by a hostname and a port joined with a colon. A host is identified by its IP address. A certificate is identified by its SHA-256 fingerprint.

JARM is a TLS server fingerprint. The documentation lists JARM fingerprints as a dataset. A fingerprint groups servers with similar TLS behaviour. It does not prove identity.

Credits are the units used to charge some API calls. The documentation has separate pages for free and starter users and for enterprise organizations. Some account endpoints do not cost credits.

The documentation includes an opt out page for data collection. That is an important policy document. A learner should understand that asset owners have options.

Citation practice follows the claim. Cite the documentation for field meanings and access rules. Cite the platform observation for what was seen. Include the access date.

## Practice Exercises

1. Read the platform dataset list. Name four datasets and state what each contains.
2. Explain the difference between a host ID and a certificate ID.
3. Find the opt out documentation and summarize its purpose.
4. Write a four line rule set for using asset search on systems you own.

## Frequently Asked Questions

Is there a free tier? The documentation describes Free and Starter users. Exact entitlements are on the tier page.

Does the old domain still work? It redirected to the canonical address during verification.

Can a learner use the API without an account? No. API access uses credentials.

Is a JARM fingerprint a vulnerability? No. It is a grouping feature of TLS behaviour.

## Maintenance Checklist

- Confirm the canonical address and documentation at regular intervals.
- Re-read the tier page before changing a script.
- Store API credentials in environment variables.
- Record the access date with every observation note.

## Self-Check Questions

1. What is the canonical address after the redirect from the older domain?
2. Name three datasets described in the documentation.
3. How is a host identified and how is a certificate identified?
4. What does a JARM fingerprint group together?
5. Why must a learner check the feature and data access tier page?
6. How does an observed certificate differ from a currently active certificate?
7. What is the purpose of the opt out documentation?
8. Which other asset search resource could you compare with Censys?
## Review Questions and Answers

Question: Which address belongs in frontmatter? Answer: The canonical `https://censys.com/`. The older domain redirects.

Question: How is a certificate identified? Answer: By its SHA-256 fingerprint. A host is identified by its IP address.

Question: What is a JARM fingerprint? Answer: A TLS server fingerprint used to group similar behaviour. It is not a vulnerability.

Question: Why read the access tier documentation? Answer: Endpoint availability depends on the account tier. A script may fail on a free account.
## References

- [Censys home page](https://censys.com/) — Censys, Inc. Accessed 2026-11-27.
- [Censys documentation](https://docs.censys.com/) — Censys, Inc. Accessed 2026-11-27.
- [Censys data access tiers](https://docs.censys.com/docs/data-access-tiers-entitlements.md) — Censys, Inc. Listed in the official documentation. Accessed 2026-11-27.
- [Shodan home page](https://www.shodan.io/) — Shodan, comparison source. Accessed 2026-11-27.
