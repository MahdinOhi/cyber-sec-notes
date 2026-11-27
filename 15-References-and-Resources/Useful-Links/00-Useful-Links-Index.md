---
title: Useful Links Index
module: References and Resources
category: Useful Links
resource_type: index
difficulty: beginner
status: ACTIVE
last_verified: 2026-11-27
tags:
  - useful-links
  - index
  - navigation
  - verification
url: https://www.cisa.gov/
related_modules:
  - 01-Networking-Fundamentals/
  - 02-System-Security/
  - 03-Network-Security/
  - 04-Cryptography/
  - 05-Linux-and-Ethical-Hacking-Tools/
  - 06-Operating-System-Security/
  - 07-Web-Security/
  - 08-Penetration-Testing/
  - 09-Digital-Forensics/
  - 10-Malware-Analysis/
  - 11-Identity-and-Access-Management/
  - 12-Security-Standards-and-Frameworks/
  - 13-Security-Research-and-Case-Studies/
  - 14-Practical-Labs-and-CTFs/
  - 15-References-and-Resources/
---

# Useful Links Index

> [!info]+ Key idea
>
> This index maps every note in `15-References-and-Resources/Useful-Links/`. Each note records one external resource, its official URL, its access model, and the exact date the link was checked.

## 1. Purpose and Scope

A useful link is not a bookmark. In this vault, a useful link is a verified entry point to an organization, an advisory feed, a threat intelligence service, a dataset, a learning platform, or a small automation script. The folder contains 31 notes. Twenty eight describe external resources. Three describe scripts that help maintain the library itself.

The purpose of the folder is to give the learner a trusted starting point. Cybersecurity students often meet a term in one place and then fail to find the primary source. A vulnerability identifier may appear in a news article, a scanner report, and a classroom slide. The learner needs to know which site defines the identifier, which site scores it, and which site reports whether it is exploited in the wild. This folder answers that question for the most common resources.

The folder does not duplicate the domain modules. For example, the note on MITRE ATT&CK explains where the framework lives and how to retrieve it. The meaning of individual tactics and techniques belongs to `12-Security-Standards-and-Frameworks/`. The note on Digital Corpora explains how to obtain forensic images. The analysis method belongs to `09-Digital-Forensics/`. When a resource note and a domain note overlap, the domain note is authoritative for theory and the resource note is authoritative for access details.

> [!warning]+ Verification rule
>
> A link is recorded as verified only when a direct fetch returned a response on the stated date. A redirect is recorded. A blocked request is recorded as `REVIEW_REQUIRED`. No access model is assumed.

## 2. Record Structure

Every resource note follows the same record shape. The shape makes notes comparable and prevents missing fields. The fields are:

- Name: the official name of the resource.
- Official URL: the address checked on the verification date.
- Organization: the body that operates the resource.
- Category: the section of this index, such as Organizations and Advisories.
- Purpose: the problem the resource solves.
- Main features: the content or services it offers.
- Access requirements: account, licence, or network conditions.
- Free or paid status: stated only when verified from an official page.
- API availability: stated only when an official API page was checked.
- Practical use cases: authorized learning and lab work.
- Limitations: what the resource does not provide.
- Related vault modules: folder paths, not invented note links.
- Last verified date: the date of the direct check.

Frontmatter carries machine readable metadata. The fields are `title`, `module`, `category`, `resource_type`, `difficulty`, `status`, `last_verified`, `tags`, `url`, and `related_modules`. Script notes use `resource_type: script-guide`.

## 3. Verification Standard

Verification is a repeatable process. The checker opens the official URL with a normal browser user agent and follows redirects. It records the final address. It records the HTTP status. If the site blocks the request, the note says so.

```mermaid
flowchart TD
  A["Choose an official source"] --> B["Fetch the exact URL"]
  B --> C{"Response received"}
  C -->|Yes| D["Record status and final address"]
  C -->|Blocked| E["Mark REVIEW_REQUIRED"]
  D --> F["Check access model on official page"]
  F --> G["Write the note with date"]
  E --> G
```

The diagram shows why a blocked request is not treated as a dead link. A service may reject automated clients and still work in a browser. The honest result is a note that reports the block and invites a human check.

Status values follow the learning plan. `ACTIVE` means reachable and checked. `MAINTAINED` means reachable and actively updated. `REVIEW_REQUIRED` means the check was inconclusive. `BROKEN` means the fetch failed. `UNVERIFIED` means no check was performed. The current folder uses `ACTIVE`, `MAINTAINED`, and `REVIEW_REQUIRED`.

## 4. Folder Map

### 4.1 Indexes

| File | Purpose |
|---|---|
| `00-Useful-Links-Index.md` | This navigation note and verification standard. |

### 4.2 Organizations and Advisories

| File | Resource | Main value |
|---|---|---|
| `CISA.md` | Cybersecurity and Infrastructure Security Agency | Alerts, advisories, Known Exploited Vulnerabilities catalog |
| `NIST-NVD.md` | National Vulnerability Database | Searchable vulnerability records and APIs |
| `CVE-Program.md` | CVE Program | Identifier assignment and record governance |
| `MITRE-CWE.md` | Common Weakness Enumeration | Weakness taxonomy and root cause mapping |
| `MITRE-ATT-CK.md` | MITRE ATT&CK | Adversary tactics and techniques |
| `FIRST.md` | Forum of Incident Response and Security Teams | CVSS, EPSS, TLP, and incident response standards |
| `CERT-CC.md` | CERT Coordination Center | Vulnerability coordination and incident response guidance |
| `MSRC.md` | Microsoft Security Response Center | Microsoft advisories and update guide |
| `Cisco-Talos.md` | Cisco Talos | Threat research and vulnerability reports |
| `OpenSSF.md` | Open Source Security Foundation | Open source security projects and guidance |
| `GitHub-Security-Advisories.md` | GitHub Advisory Database | Package vulnerability records |

### 4.3 Threat and Malware Intel

| File | Resource | Main value |
|---|---|---|
| `Exploit-Database.md` | Exploit Database | Public exploit archives and proof of concept material |
| `Packet-Storm.md` | Packet Storm | Security news, advisories, and exploit archives |
| `VirusTotal.md` | VirusTotal | Multi scanner file and URL reputation |
| `AbuseIPDB.md` | AbuseIPDB | IP address abuse reports |
| `URLhaus.md` | URLhaus | Malicious URL and payload tracking |
| `MalwareBazaar.md` | MalwareBazaar | Malware sample repository |
| `Shodan.md` | Shodan | Internet connected device search |
| `Censys.md` | Censys | Internet asset search and certificate data |
| `GreyNoise.md` | GreyNoise | Internet background noise and scanner classification |
| `Google-Project-Zero.md` | Project Zero | In depth vulnerability research |

### 4.4 Labs Datasets and Learning

| File | Resource | Main value |
|---|---|---|
| `NIST-CFReDS.md` | Computer Forensics Reference Data Sets | Forensic reference images |
| `Digital-Corpora.md` | Digital Corpora | Free forensic corpora in cloud storage |
| `DFRWS.md` | Digital Forensics Research Workshop | Research community and conference material |
| `OWASP-Links.md` | OWASP | Web security projects and guides |
| `PortSwigger-Academy-Links.md` | Web Security Academy | Free interactive web security labs |
| `CTF-Platforms.md` | CTF platforms | Practice environments for authorized learners |

### 4.5 Scripts

| File | Script | Main value |
|---|---|---|
| `Python-URL-Checker.md` | URL availability checker | Checks a CSV of links with delays and robots.txt |
| `Broken-Link-Report.md` | Broken link report builder | Turns checker results into a Markdown report |
| `Resource-Metadata-Validator.md` | Metadata validator | Validates frontmatter in resource notes |

## 5. How to Use the Folder

Use the folder in three ways. First, use it as a lookup table during study. When a module names a framework or a vulnerability feed, open the matching note to find the official site. Second, use it as a verification checklist before adding a new resource. Copy the record structure and check every field. Third, use it as a maintenance target. Run the scripts after adding notes so that broken links and missing metadata are found early.

A good study session starts with a question. The learner writes the question, opens the relevant resource note, visits the official page, and records one verified fact in the domain module. The resource note stays focused on access and trust. The domain note holds the explanation.

> [!note]+ Authorized use only
>
> Threat intelligence sites and device search engines are observation tools. Use them within their terms of service. Never probe, scan, or interact with an asset found through these services unless you own it or hold written permission.

## 6. Limitations

The folder is a directory, not a mirror. Content can change between verification dates. An `ACTIVE` status means the URL responded on 2026-11-27. It does not promise that a page, an API field, or a price will remain the same. Some services place parts of their content behind a login. Where that was observed, the note says so. Where it was not observed, the note states only what was checked.

The folder also avoids claims that cannot be sourced. It does not list prices that were not seen on an official page. It does not list API rate limits that were not published. It does not present illustrative output as real output.

## Verification Ledger

The ledger below records the direct check performed for every external resource in this folder. It exists so that a later reader can see what was observed without repeating every fetch. A URL not listed here belongs to a script note, whose references point to programming documentation.

| Resource | Checked address | Result on 2026-11-27 |
|---|---|---|
| CISA | `https://www.cisa.gov/` | HTTP 200. Current news and operational information present. |
| NIST NVD | `https://nvd.nist.gov/` | HTTP 200. API endpoint returned JSON. |
| CVE Program | `https://www.cve.org/` | HTTP 200. API record returned JSON. |
| MITRE CWE | `https://cwe.mitre.org/` | HTTP 200. Catalogue and version notice present. |
| MITRE ATT&CK | `https://attack.mitre.org/` | HTTP 200. Matrices and free access statement present. |
| FIRST | `https://www.first.org/` | HTTP 200. Standards and member count present. |
| CERT/CC | `https://www.cert.org/` | HTTP 200, redirected to `https://www.sei.cmu.edu/divisions/cert/`. |
| MSRC | `https://msrc.microsoft.com/` | HTTP 200, redirected to `https://www.microsoft.com/en-us/msrc/`. |
| Cisco Talos | `https://talosintelligence.com/` | HTTP 200 on first fetch, timeout on a later fetch. |
| OpenSSF | `https://openssf.org/` | HTTP 200. Project catalogue present. |
| GitHub Advisories | `https://github.com/advisories` | HTTP 200. Advisory counts present. |
| Exploit Database | `https://www.exploit-db.com/` | HTTP 200. |
| Packet Storm | `https://packetstormsecurity.com/` | HTTP 200, redirected to `https://packetstorm.news/`. |
| VirusTotal | `https://www.virustotal.com/gui/home/upload` | HTTP 200. |
| AbuseIPDB | `https://www.abuseipdb.com/` | HTTP 403 and timeout. Documentation reachable. |
| URLhaus | `https://urlhaus.abuse.ch/` | HTTP 200. |
| MalwareBazaar | `https://bazaar.abuse.ch/` | HTTP 200. |
| Shodan | `https://www.shodan.io/` | HTTP 200. |
| Censys | `https://censys.io/` | HTTP 200, redirected to `https://censys.com/`. |
| GreyNoise | `https://www.greynoise.io/` | HTTP 200. |
| Project Zero | `https://googleprojectzero.blogspot.com/` | HTTP 200, redirected to `https://projectzero.google/`. |
| NIST CFReDS | `https://cfreds.nist.gov/` | HTTP 200 with a short text body. |
| Digital Corpora | `https://digitalcorpora.org/` | HTTP 200 with full page text. |
| DFRWS | `https://www.dfrws.org/` | HTTP 200, redirected to `https://dfrws.org/`. |
| OWASP | `https://owasp.org/` | HTTP 200. |
| PortSwigger Academy | `https://portswigger.net/web-security` | HTTP 200. |
| CTF platforms | `https://ctftime.org/`, `https://www.hackthebox.com/`, `https://tryhackme.com/`, `https://overthewire.org/wargames/` | All HTTP 200. |
| Beginner CTF probe | A play subdomain for a popular beginner CTF | DNS resolution failed. Excluded from the note. |

The ledger shows three patterns. First, redirects are common. A site may move to a canonical address and still respond at the old one. Record both addresses. The canonical address belongs in frontmatter. Second, blocking is not the same as failure. AbuseIPDB rejected an automated client but publishes reachable documentation. Third, partial content is possible. CFReDS returned a title and little text because the portal relies on scripts.

## Common Mistakes and Misconceptions

1. Treating a redirect as a broken link. A 200 response with a different final address means the resource moved. Record both addresses. The canonical address belongs in frontmatter.
2. Treating HTTP 403 as proof of closure. Many services reject automated clients. The honest status is `REVIEW_REQUIRED`, not `BROKEN`.
3. Assuming a free tier from a public home page. A public page does not prove that an API is free. Check the official API documentation.
4. Assuming an API exists because data is downloadable. A CSV download is not an application programming interface. Record only verified endpoints.
5. Confusing source types. A government alert, a vendor advisory, and a community blog carry different weight. Classify the source before quoting it.
6. Reusing an old version number. Standards and lists change. State the version and the date checked.

## Practice Exercises

1. Pick one resource from the ledger. Open it in a browser and compare what you see with the note. Record any difference.
2. Choose two resources that cover similar ground, such as CISA and NVD. Write a table that states what each one provides.
3. Take a CVE identifier from a current alert. Trace it through the CVE Program, NVD, and CISA. Write three sentences that cite each source.
4. Run `[[Python-URL-Checker]]` against a synthetic CSV of five URLs. Compare the output with the ledger.
5. Add a new resource to the folder using the record structure. Validate it with `[[Resource-Metadata-Validator]]`.

## Maintenance Checklist

- Re-check every URL at a regular interval, such as once per month.
- Record the exact address and the outcome in the ledger.
- Mark blocked sites as `REVIEW_REQUIRED` and ask a human to confirm.
- Update frontmatter when a canonical address changes.
- Do not change a status to `ACTIVE` without a fresh fetch.
- Keep the reference sections at the end of every note.

## 7. References

- [CISA home page](https://www.cisa.gov/) — Cybersecurity and Infrastructure Security Agency. Accessed 2026-11-27.
- [NVD home page](https://nvd.nist.gov/) — NIST. Accessed 2026-11-27.
- [CVE Program home page](https://www.cve.org/) — The MITRE Corporation and CVE Sponsors. Accessed 2026-11-27.
- [MITRE ATT&CK](https://attack.mitre.org/) — The MITRE Corporation. Accessed 2026-11-27.
- [FIRST home page](https://www.first.org/) — Forum of Incident Response and Security Teams. Accessed 2026-11-27.
- [OWASP home page](https://owasp.org/) — OWASP Foundation. Accessed 2026-11-27.

## References

- [RFC Editor](https://www.rfc-editor.org/) — IETF. Accessed 2026-11-27.
- [OWASP](https://owasp.org/) — OWASP Foundation. Accessed 2026-11-27.
- [NIST](https://www.nist.gov/) — NIST. Accessed 2026-11-27.
