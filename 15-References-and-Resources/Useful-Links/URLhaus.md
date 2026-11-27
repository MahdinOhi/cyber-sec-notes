---
title: URLhaus
module: References and Resources
category: Useful Links
resource_type: threat-intelligence
difficulty: intermediate
status: MAINTAINED
last_verified: 2026-11-27
tags:
  - urlhaus
  - abuse-ch
  - malware-urls
  - ioc
  - api
url: https://urlhaus.abuse.ch/
related_modules:
  - 03-Network-Security/
  - 07-Web-Security/
  - 10-Malware-Analysis/
  - 13-Security-Research-and-Case-Studies/
  - 15-References-and-Resources/
---

# URLhaus

> [!info]+ Key idea
>
> URLhaus is an abuse.ch project that tracks web addresses actively distributing malware. It publishes community data feeds, a blocklist, and an API for lookups and submissions.

## 1. Purpose and Scope

URLhaus is operated by abuse.ch. The main site `https://urlhaus.abuse.ch/` returned HTTP 200 on 2026-11-27. The community API documentation at `https://urlhaus.abuse.ch/api/` returned HTTP 200 and was read directly.

The project collects URLs that directly distribute malware. The documentation is explicit about scope. It accepts active malware distribution sites that currently serve a payload. It rejects redirectors and URL shorteners that do not host a payload. It rejects adware and phishing sites because those are not malware downloads in the project's definition.

The data is published in several forms. There are database dumps in CSV and JSON, a DNS Response Policy Zone, a Snort and Suricata ruleset, a host file, a plain text URL list, collected payload metadata, and ClamAV signatures. That makes the resource useful for both learning and practical defensive work.

> [!note]+ Terminology
>
> An indicator of compromise, abbreviated IOC, is an artifact such as a URL, hash, or domain that can indicate malicious activity. URLhaus produces URL based indicators.

## 2. Record

| Field | Value |
|---|---|
| Name | URLhaus |
| Official URL | https://urlhaus.abuse.ch/ |
| Organization | abuse.ch |
| Category | Threat and Malware Intel |
| Purpose | Track and share URLs that actively distribute malware |
| Main features | Web lookup, database dumps, RPZ, IDS ruleset, host file, plain text list, payload CSV, ClamAV signatures, community API |
| Access requirements | Public browsing. Data downloads and API require a free Auth-Key from the abuse.ch authentication portal. |
| Free or paid status | Community API free under fair use principles. A commercial enhanced API is described for commercial needs. No price is quoted here. |
| API availability | Confirmed. Community API documented on the official site. |
| Practical use cases | IOC practice, proxy log comparison, detection engineering, malware URL research |
| Limitations | Narrow scope. Download timing rules must be respected. Anonymous submissions are not accepted. |
| Related vault modules | `03-Network-Security/`, `07-Web-Security/`, `10-Malware-Analysis/`, `13-Security-Research-and-Case-Studies/` |
| Last verified | 2026-11-27 |

## 3. Main Features and Content

The database dumps are generated every five minutes. The documentation states that clients should not fetch them more often than every five minutes. A full dump contains URLs that are actively distributing malware or that were added in the past 90 days. Other dumps cover active sites only or URLs added in the past 30 days. Formats include CSV and JSON.

The DNS Response Policy Zone, abbreviated RPZ, is a DNS firewall dataset. It includes hostnames from malware URLs that are active or were added in the past 48 hours. The documentation states that hostnames in the Tranco Top 1M list are excluded to reduce false positives. The zone is generated every five minutes.

The IDS ruleset supports Snort and Suricata. The documentation states that it includes URLs that are active or were added in the past 10 days. It triggers on the exact URL in an HTTP GET request. A learner in `03-Network-Security/` can read the ruleset format without deploying it.

The plain text URL list contains one URL per line. It is suitable for matching against proxy logs in a lab. The documentation describes it as a low false positive blocklist. The collected payload CSV contains hashes of files served by malicious URLs. The documentation warns that not all payloads are malicious because a site may be cleaned up.

The ClamAV signature database is updated once per minute. The documentation states that it covers active distribution sites or sites added in the past 48 hours.

```mermaid
flowchart TD
  A["Lab proxy log"] --> B["Extract requested URLs"]
  B --> C["Compare with URLhaus list"]
  C --> D["Check URLhaus entry details"]
  D --> E["Record match and limitations"]
```

The diagram shows a defensive use case. The learner compares logs, not people. Any match is a lead for study, not proof of compromise.

## 4. Why This Resource Is Useful

URLhaus provides high quality URL indicators. In `07-Web-Security/`, a learner can see what a real malware distribution URL looks like and how it is categorised. In `03-Network-Security/`, the same data can be compared with synthetic proxy logs.

The variety of formats teaches detection engineering. A single dataset becomes a DNS blocklist, a network IDS rule, a host file, or an antivirus signature. The learner sees how one intelligence source supports several controls.

The submission policy is educational. It shows that threat intelligence requires discipline. Submitting a redirector or a phishing site would pollute the dataset. That lesson belongs in `13-Security-Research-and-Case-Studies/`.

## 5. Practical Use in Authorized Work

1. Create synthetic proxy logs in your lab with invented URLs.
2. Obtain a free Auth-Key if data download is needed.
3. Download the plain text list no more often than the documented interval.
4. Compare the synthetic log entries against the list with a small local script.
5. Open one real URLhaus entry in the browser for metadata only. Do not visit the malicious URL.
6. Record the match, the source, and the date.
7. Write a note in `03-Network-Security/` describing the detection idea.
8. Never use the list to block production traffic without review.

Do not click a listed URL. Use the intelligence record, not the live site. Any validation must happen in an isolated environment with explicit authorization.

## 6. Access Requirements and Cost

Browsing is public. Data downloads and API calls require an Auth-Key from the abuse.ch authentication portal. The documentation describes the community API as free under fair use principles. It also describes a commercial enhanced API for commercial or for profit needs. This note does not quote a price because none was verified.

Automated submissions require an account. Anonymous submissions are not accepted. The documentation warns that repeated policy violations can lead to account bans.

## 7. API Availability

Confirmed. The community API documentation describes an Auth-Key requirement and an example download endpoint. It also documents a bulk submission endpoint that accepts JSON fields including `anonymous`, `submission`, `url`, `threat`, and `tags`. The documented threat value for malware downloads is `malware_download`.

> [!warning+] Auth-Key handling
>
> Store the Auth-Key in an environment variable. Never place it in a vault note or a public repository. The documentation example shows the key in a URL, but that is for illustration. Prefer safer handling where the API allows it.

## 8. Limitations and Cautions

URLhaus covers direct malware distribution only. It does not cover phishing, adware, or pure redirectors. Use other sources for those categories.

Freshness rules matter. The documentation explains that dumps and RPZ are regenerated every five minutes, and that IDS rules include a 10 day window. A learner should read the documentation before designing a detection pipeline.

A URL in the database may stop serving a payload. The collected payload CSV warns that not all payloads are malicious after cleanup. Treat the data as a snapshot.

## 9. Reliability and Source Type

Primary source threat intelligence project. Verification used direct fetches of the main site and the API documentation. Both returned HTTP 200. API and dataset details were read from the official documentation.

## 10. Related Vault Modules and Notes

- `03-Network-Security/` for detection rules and proxy logs.
- `07-Web-Security/` for malicious web content.
- `10-Malware-Analysis/` for payload context.
- `13-Security-Research-and-Case-Studies/` for IOC discipline.
- `[[MalwareBazaar]]` for sample data from the same organization.
- `[[VirusTotal]]` for URL reputation.
- `[[AbuseIPDB]]` for IP level reports.

## 11. Verification Record

The exact URL `https://urlhaus.abuse.ch/` returned HTTP 200 on 2026-11-27. The API documentation at `https://urlhaus.abuse.ch/api/` returned HTTP 200. Status is `MAINTAINED`.

## Worked Example

A learner has a synthetic proxy log with ten requested URLs. The goal is to practise indicator matching. They obtain a free Auth-Key and read the download rules. They download the plain text URL list once, not repeatedly, and save it with the retrieval time.

They write a small local script that reads the log and the list. The script reports exact matches. Three URLs match. The learner opens one matching entry on the URLhaus site and records its status, tags, and date. They do not visit the malicious URL itself.

The next step is interpretation. The learner writes that a match is a lead. It does not prove that a download succeeded or that a host is compromised. They check the time of the log entry against the date added to URLhaus. If the log entry predates the database entry, that matters. The learner notes it.

The final note cites the URLhaus list with its retrieval time and the single entry page with its status. It cites the lab log as a local observation. The learner adds a sentence about false positives and why the RPZ dataset excludes popular domains.

## Comparison with Related Resources

| Resource | Source type | Best for | Limitation |
|---|---|---|---|
| URLhaus | Malicious URL tracker | Active distribution sites | Narrow submission scope |
| `[[MalwareBazaar]]` | Sample repository | Payload hashes and families | Samples, not URLs |
| `[[VirusTotal]]` | Reputation aggregator | URL reputation | Verdict counts only |
| `[[AbuseIPDB]]` | IP abuse reports | Source address context | Addresses, not URLs |

The table separates URL, sample, reputation, and address data. A single investigation can use all four without confusing them.

## Common Mistakes and Misconceptions

1. Fetching a dataset more often than the documented interval. The documentation says dumps are generated every five minutes. Do not poll faster.
2. Submitting a redirector. The project only accepts URLs that host a payload.
3. Visiting a listed URL to verify it. Use the database record, not the live site.
4. Treating a match as proof of compromise. A URL can be requested without downloading anything harmful.

## Glossary and Source Notes

A payload is a file served by a malicious URL that harms a computer when downloaded and executed. URLhaus tracks the URL, not just the payload. A hash of a payload may appear in the collected payload CSV.

RPZ stands for DNS Response Policy Zone. It is a DNS firewall dataset. The documentation states that popular domains from the Tranco Top 1M list are excluded to reduce false positives.

An IDS ruleset supports Snort and Suricata. The rules trigger on an exact URL in an HTTP GET request. The documented window is ten days for active or recent URLs.

A MISP event is a structured threat intelligence item. The documentation describes a daily MISP feed for URLhaus. A learner should read the official page before configuring a feed.

Citation practice follows the claim. Cite URLhaus for URL records and dataset rules. Cite `[[MalwareBazaar]]` for sample metadata. Cite the lab log as a local observation.

## Practice Exercises

1. Write a synthetic proxy log with five URLs. Define what counts as an exact match.
2. Explain why a URL shortener is out of scope for URLhaus.
3. Compare the RPZ dataset with the plain text list. State the different purposes.
4. List three rules you would follow before submitting a URL.

## Frequently Asked Questions

Is an Auth-Key required? Yes for data downloads and API use. It is free under fair use principles.

Can the site be scraped? No. Use the documented endpoints and datasets.

Are all payloads malicious? The documentation warns that a cleaned up site may serve benign content. Treat the CSV as a snapshot.

## Maintenance Checklist

- Confirm the API page before changing a URL in a script.
- Store the Auth-Key in an environment variable.
- Record the retrieval time with any saved list.
- Respect the documented generation interval.

## Self-Check Questions

1. What kind of URLs does URLhaus accept?
2. Why are redirectors and phishing sites out of scope?
3. What is a payload in the project definition?
4. Why should a dataset not be fetched more often than its generation interval?
5. What is the purpose of the RPZ dataset?
6. Why should a learner read a database entry instead of visiting the URL?
7. What must be true before you submit a URL?
8. Which resource would you use for payload metadata?
## References

- [URLhaus home page](https://urlhaus.abuse.ch/) — abuse.ch. Accessed 2026-11-27.
- [URLhaus community API](https://urlhaus.abuse.ch/api/) — abuse.ch. Accessed 2026-11-27.
- [MalwareBazaar community API](https://bazaar.abuse.ch/api/) — abuse.ch, related source. Accessed 2026-11-27.
