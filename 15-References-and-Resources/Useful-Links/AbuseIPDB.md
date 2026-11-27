---
title: AbuseIPDB
module: References and Resources
category: Useful Links
resource_type: reputation-service
difficulty: intermediate
status: REVIEW_REQUIRED
last_verified: 2026-11-27
tags:
  - abuseipdb
  - ip-reputation
  - fail2ban
  - api
  - threat-intelligence
url: https://www.abuseipdb.com/
related_modules:
  - 03-Network-Security/
  - 06-Operating-System-Security/
  - 13-Security-Research-and-Case-Studies/
  - 15-References-and-Resources/
---

# AbuseIPDB

> [!info]+ Key idea
>
> AbuseIPDB collects reports about IP addresses that have been observed in abusive activity. Its API supports lookups, reporting, and blacklist generation with published daily limits.

## 1. Purpose and Scope

AbuseIPDB is a community driven database of IP abuse reports. The main site `https://www.abuseipdb.com/` did not produce a verifiable response to automated checks on 2026-11-27. A direct fetch returned HTTP 403 and a separate fetch timed out. The official API documentation at `https://docs.abuseipdb.com/` returned HTTP 200 and was read in full. Because the main site could not be confirmed by these tools, the status is `REVIEW_REQUIRED`. A human browser check is needed before citing the web interface.

The documentation provides a clear picture of the service. Users submit reports about an IP address with categories and a comment. Other users query the address and receive an abuse confidence score. The score is a calculated evaluation based on reports. The documentation warns that whitelisting should not be used as a basis for action and that the confidence score is the better signal.

The service is commonly integrated with Fail2Ban. The documentation includes a configuration example that reports blocked addresses automatically. That makes AbuseIPDB practical for defensive lab work on a host you own.

> [!warning]+ Verification limitation
>
> The main web interface returned HTTP 403 to an automated client and timed out on another attempt. The documentation site was reachable. Do not treat the main site as verified until a human opens it in a browser.

## 2. Record

| Field | Value |
|---|---|
| Name | AbuseIPDB |
| Official URL | https://www.abuseipdb.com/ |
| Organization | AbuseIPDB |
| Category | Threat and Malware Intel |
| Purpose | Collect and query community reports of IP address abuse |
| Main features | IP lookup, abuse confidence score, reporting, blacklist, check-block, bulk report, Fail2Ban integration |
| Access requirements | Web interface requires browser access. API requires a developer key from an account dashboard. |
| Free or paid status | A free standard API tier with daily limits is documented. Paid subscriptions raise limits and unlock blacklist options. |
| API availability | Confirmed. Official APIv2 documentation was reachable and describes endpoints and rate limits. |
| Practical use cases | Log triage, defensive blocklists, authorized lab reporting practice |
| Limitations | Community reports can be wrong. Main site blocked automated verification. Blacklist use can disrupt legitimate traffic. |
| Related vault modules | `03-Network-Security/`, `06-Operating-System-Security/`, `13-Security-Research-and-Case-Studies/` |
| Last verified | 2026-11-27 |

## 3. Main Features and Content

The documentation lists several endpoints. The CHECK endpoint accepts one IPv4 or IPv6 address and an optional `maxAgeInDays` parameter. The documented default is 30 days, with a range from 1 to 365. A `verbose` flag adds the reports array. The documentation states that the reports array is limited to 10,000 elements.

The REPORTS endpoint returns paginated report history for one address. The `perPage` parameter ranges from 1 to 100 with a default of 25. The documentation marks this endpoint as open beta and says it may change without notice.

The BLACKLIST endpoint returns a list of highly reported addresses. The documentation states a hard minimum confidence of 25 percent and recommends a range of 75 to 100 percent for denial of service decisions. It warns that lists must be updated or flushed because report values decay over time. It also notes that AbuseIPDB is not responsible for dropped connections from legitimate sources.

The REPORT endpoint submits a report. At least one category is required. The documentation says to strip personally identifiable information before reporting. It provides test addresses for rate limit practice.

The CHECK-BLOCK endpoint accepts a network in Classless Inter-Domain Routing notation. The documented standard tier limit is up to a /24 network and 30 days of history. Exceeding a parameter limit returns HTTP 402.

The BULK-REPORT endpoint accepts a CSV file. The CLEAR-ADDRESS endpoint deletes reports from your own account only.

```mermaid
flowchart TD
  A["Collect logs from your own lab host"] --> B["Extract candidate IP address"]
  B --> C["Query the CHECK endpoint"]
  C --> D["Read confidence score and reports"]
  D --> E["Decide whether to report"]
  E --> F["Record evidence and date"]
```

The diagram keeps the learner on the defensive path. Reporting is based on observed logs. The final product is a note, not an automatic block on a shared network.

## 4. Why This Resource Is Useful

AbuseIPDB turns scattered log lines into shared signal. A learner in `03-Network-Security/` can take a repeated failed login source from a lab firewall log and check whether others have reported it. That is a realistic triage habit.

The published documentation is unusually detailed. It states daily limits by tier. The documented standard tier allows 1,000 CHECK requests, 100 REPORTS requests, 5 BLACKLIST requests, 1,000 REPORT requests, 100 CHECK-BLOCK requests, 5 BULK-REPORT requests, and 5 CLEAR-ADDRESS requests per day. The documents also describe HTTP 429 responses and useful response headers such as `Retry-After`, `X-RateLimit-Limit`, `X-RateLimit-Remaining`, and `X-RateLimit-Reset`. These are observed facts from the official documentation.

The security guidance is educational. The documentation recommends passing the API key in a header rather than a query string because server logs may record query parameters. That is a good lesson in secret handling.

## 5. Practical Use in Authorized Work

1. Confirm the service in a browser because automated verification was inconclusive.
2. Read the official API documentation.
3. Create an account only if you intend to use the API.
4. Store the key in an environment variable, for example `ABUSEIPDB_KEY`.
5. Query one address from your own lab log with the CHECK endpoint.
6. Record the confidence score, the report count, and the date.
7. Report an address only when the logs support it and no personal data is included.
8. Write a cautious note in `03-Network-Security/` with sources.

Never submit addresses based on guesses. Do not use the blacklist as an automatic deny rule on a production network without review. False positives can block legitimate users.

## 6. Access Requirements and Cost

Web access is the only requirement for reading the public pages. API access requires a developer key obtained from an account dashboard, as stated in the documentation. A free standard tier is documented with the daily limits listed above. Paid subscriptions raise limits and unlock certain blacklist filters. This note does not quote a subscription price because no price was verified.

> [!important]+ Key handling
>
> Use `Key: <token>` as an HTTP header. Do not place the key in a URL. Do not write it into a vault note. The documentation explicitly warns about log leakage.

## 7. API Availability

Confirmed. The APIv2 documentation describes endpoints, parameters, error format, rate limits, and HTTPS requirements. All API requests must use HTTPS. The documentation states that HTTP requests are redirected with a 302 response.

Rate limits are daily and endpoint specific. The service returns HTTP 429 when a limit is reached. A script should read the response headers and back off.

## 8. Limitations and Cautions

Reports are contributed by users. A report can be inaccurate or malicious. Treat the confidence score as a signal, not a fact. Combine it with your own logs.

The main site blocked automated verification. That does not mean it is unavailable to a human. It does mean this note cannot confirm the current web interface layout.

Blacklist use has real consequences. The documentation itself warns about decay and legitimate traffic. Use it as an input to a review process, not as an unattended firewall rule.

## 9. Reliability and Source Type

Community database with vendor documentation. Verification used direct fetches of the main site, which returned HTTP 403 and a timeout, and the documentation site, which returned HTTP 200. Status is `REVIEW_REQUIRED`.

## 10. Related Vault Modules and Notes

- `03-Network-Security/` for log triage.
- `06-Operating-System-Security/` for Fail2Ban style defences.
- `13-Security-Research-and-Case-Studies/` for infrastructure context.
- `[[GreyNoise]]` for background scanner noise.
- `[[Shodan]]` for asset context.
- `[[Censys]]` for certificate and asset context.

## 11. Verification Record

On 2026-11-27, `https://www.abuseipdb.com/` returned HTTP 403 to an automated fetch and timed out on a separate attempt. The documentation at `https://docs.abuseipdb.com/` returned HTTP 200. All API facts in this note come from that documentation. Status is `REVIEW_REQUIRED`.

## Worked Example

A learner operates a lab host with an ssh service. The firewall log shows repeated failed logins from one address. The learner opens the official API documentation and reads the CHECK endpoint description. They obtain a developer key and store it in an environment variable. They never place the key in a note or a URL.

They query the source address with `maxAgeInDays` set to 30. The response contains a confidence score, a usage type, and a report count. The learner writes these into a table with the log timestamp. They do not block the address. They write a sentence saying that the score is a signal based on other users' reports.

The learner then reads the blacklist documentation. They note the hard minimum of 25 percent and the recommendation of 75 to 100 percent for denial of service decisions. They also note the warning about report decay. They write a lab rule: any list must be refreshed or flushed, never installed permanently.

The final note cites the API documentation for every claim about fields and limits. It cites the lab log as a local observation. It states that the main site was not verifiable by automated tools and that a human check is needed.

## Comparison with Related Resources

| Resource | Source type | Best for | Limitation |
|---|---|---|---|
| AbuseIPDB | Community abuse reports | IP level reputation | Reports can be wrong |
| `[[GreyNoise]]` | Noise classifier | Scanner behaviour | Different question |
| `[[Shodan]]` | Asset search | Device exposure | Not abuse reports |
| `[[Censys]]` | Asset search | Hosts and certificates | Not abuse reports |

The table separates an abuse report from a behaviour label and an asset record. A source address can appear in all three with different meanings.

## Common Mistakes and Misconceptions

1. Treating the confidence score as proof of malicious activity. It is calculated from user reports.
2. Installing the blacklist as a permanent firewall rule. The documentation warns that values decay.
3. Placing the key in a URL. The documentation recommends the header because server logs may record query strings.
4. Reporting an address from a guess. Reports should be based on observed logs and must strip personal data.

## Glossary and Source Notes

An abuse confidence score is an evaluation of how abusive an address is, based on reports. It is non binary. The documentation states that a whitelist flag should not be used as a basis for action.

A usage type is a string describing the general use of an address, such as a data centre or a mobile ISP. The documentation lists several values. Geolocation, usage type, ISP, and domain information come from IPinfo.

A blacklist is a list of highly reported addresses. The documentation states a hard minimum of 25 percent confidence. Custom thresholds are a subscriber feature.

The check block endpoint accepts a network in CIDR notation. The standard tier limit is up to a /24 and 30 days. Exceeding a limit returns HTTP 402.

Rate limits are daily and endpoint specific. The documentation lists values by tier. HTTP 429 is returned when a limit is reached. Headers such as `Retry-After` and `X-RateLimit-Remaining` help a client back off.

Citation practice follows the source. Cite the official API documentation for field names, limits, and security advice. Cite `[[GreyNoise]]` for a different classification. Do not claim that the main web interface was verified.

## Practice Exercises

1. Read the CHECK endpoint documentation. List four fields and explain each in your own words.
2. Write a safe shell command that uses an environment variable for the key. Do not send it.
3. Explain why a permanently installed blocklist is risky.
4. Describe what personal data must be stripped before a report.

## Frequently Asked Questions

Does the API use HTTP or HTTPS? The documentation requires HTTPS and states that HTTP requests are redirected.

Can the key be passed in a query string? The documentation says it can, but recommends a header because query strings may be logged.

What happens at the daily limit? The service returns HTTP 429. Read the response headers.

Why is the main site marked `REVIEW_REQUIRED`? Because automated fetches returned a 403 and a timeout. The documentation site was reachable.

## Maintenance Checklist

- Confirm the main site in a browser before citing its pages.
- Re-read the API documentation before changing a script.
- Store the key in an environment variable.
- Record the daily limit as a snapshot from the documentation.

## References

- [AbuseIPDB main site](https://www.abuseipdb.com/) — Automated fetch HTTP 403 and timeout. Accessed 2026-11-27.
- [AbuseIPDB APIv2 documentation](https://docs.abuseipdb.com/) — AbuseIPDB. Accessed 2026-11-27.
- [GreyNoise home page](https://www.greynoise.io/) — Comparison source. Accessed 2026-11-27.
