---
title: Shodan
module: References and Resources
category: Useful Links
resource_type: asset-search
difficulty: intermediate
status: MAINTAINED
last_verified: 2026-11-27
tags:
  - shodan
  - asset-discovery
  - banner-grabbing
  - osint
  - api
url: https://www.shodan.io/
related_modules:
  - 03-Network-Security/
  - 05-Linux-and-Ethical-Hacking-Tools/
  - 08-Penetration-Testing/
  - 16-OSINT-and-Information-Gathering/
  - 15-References-and-Resources/
---

# Shodan

> [!info]+ Key idea
>
> Shodan is a search engine for internet connected devices. It indexes service banners, not web page content, so it can reveal exposed services and misconfigurations.

## 1. Purpose and Scope

Shodan is a search engine that crawls the internet and indexes the response banners of network services. The public site `https://www.shodan.io/` returned HTTP 200 on 2026-11-27. The developer documentation at `https://developer.shodan.io/api` returned HTTP 200 and was read directly.

A banner is the text a service returns when a client connects. It can include a server name, a version string, or protocol details. Shodan stores these banners with IP address, port, organisation, and location data. A learner can search with filters such as product, port, country, or organisation.

The ethical line is essential. Searching Shodan is observation. Interacting with a discovered host beyond a normal browser lookup is not automatically authorized. This note teaches defensive use: understanding exposure, checking your own lab, and writing careful reports.

> [!warning]+ Authorization boundary
>
> A device appearing in Shodan is not an invitation to test it. Only assess systems you own or have explicit written permission to test. Do not use results to target third parties.

## 2. Record

| Field | Value |
|---|---|
| Name | Shodan |
| Official URL | https://www.shodan.io/ |
| Organization | Shodan |
| Category | Threat and Malware Intel |
| Purpose | Search internet connected devices by service banner and metadata |
| Main features | Web search, filters, facets, host lookup, monitor, images, maps, REST API, command line client |
| Access requirements | Web interface available. API use requires an account and API key. On demand scanning requires a paid plan. |
| Free or paid status | Free account tier exists. Paid plans add scan credits and advanced filters. No price is quoted here. |
| API availability | Confirmed. REST API documented with a base URL of `https://api.shodan.io`. |
| Practical use cases | Exposure assessment of your own lab, banner analysis, OSINT education |
| Limitations | Data is a snapshot. Banners can be stale or misleading. Not a vulnerability scanner. |
| Related vault modules | `03-Network-Security/`, `05-Linux-and-Ethical-Hacking-Tools/`, `08-Penetration-Testing/`, `16-OSINT-and-Information-Gathering/` |
| Last verified | 2026-11-27 |

## 3. Main Features and Content

The web search supports a query syntax with filters. The documentation gives an example of finding Apache web servers in Germany with a query such as `apache country:DE`. Filters can be combined with uppercase AND and OR and parentheses on some plans. The documentation lists a filters endpoint that returns the current filter names.

Facets provide counts across a property. The documentation shows examples with organisation and operating system facets. A `count` endpoint returns totals without host results and, according to the documentation, does not consume query credits. That is useful for learning scope without spending quota.

The host lookup endpoint accepts an IP and returns all services found for that host. The documented parameters include `history` and `minify`. The example response structure includes IP address, organisation, hostnames, ports, and banner data.

The API also exposes network alerts. A learner can create an alert for an IP range they own and observe changes. That is a defensive use case. The documentation states that on demand scanning requires a paid API plan, and that internet wide scanning by request is restricted to researchers and companies with an enterprise data licence.

```mermaid
flowchart TD
  A["List IPs you own in the lab"] --> B["Shodan host lookup"]
  B --> C["Review exposed ports and banners"]
  C --> D["Compare with intended configuration"]
  D --> E["Write an exposure note"]
```

The diagram keeps the exercise on owned assets. The learner compares observation with intent. That is the core of exposure management.

## 4. Why This Resource Is Useful

Shodan makes exposure visible. A learner in `03-Network-Security/` can see what an internet facing service reveals before an attacker does. That is a practical lesson in banner hygiene.

The data teaches OSINT discipline. A search result is an observation with a timestamp. It is not proof of current state and not proof of vulnerability. The learner must phrase findings carefully.

The API is a useful automation exercise. It teaches key handling, query credits, and faceted data. Use it with an owned IP range and low request volume.

## 5. Practical Use in Authorized Work

1. List the public IP addresses of a lab you control.
2. Look up one address in the Shodan web interface.
3. Record the ports, banners, and last update time.
4. Compare with the lab's intended configuration.
5. If something unexpected appears, treat it as a study finding, not an incident.
6. Use the count endpoint to see how a filter changes totals.
7. Write a note in `03-Network-Security/` with the query and date.
8. Never probe a host discovered by a general search.

If the lab is not internet facing, use Shodan only for documentation study. The resource is still useful as an example of indexed banner data.

## 6. Access Requirements and Cost

The website is public. An account is needed for API access. The documentation shows an API key in request URLs. Store that key in an environment variable, not in a note.

Paid plans add scan credits and advanced query features. The documentation states that on demand scans require a paid API plan. This note does not quote a price because none was verified.

## 7. API Availability

Confirmed. The documented base URL is `https://api.shodan.io`. Endpoints include host information, count, search, facet listing, filter listing, ports, protocols, on demand scanning, and network alerts. The documentation explains that some search requests consume query credits. The count endpoint does not consume credits according to the documentation.

> [!important]+ Key exposure
>
> The documentation example places the key in the URL. That is legacy convention. Prefer a client library or header based handling where supported, and never commit the key to a repository.

## 8. Limitations and Cautions

Shodan data is not live. A result shows what a crawler observed at a time. A host may have changed since then. Always record the timestamp.

A banner is not a vulnerability. A version string may be wrong, hidden behind a proxy, or intentionally misleading. Use `[[NIST-NVD]]` and vendor advisories for vulnerability facts.

Search access is not authorization. The terms of service and local law apply. Use the resource for education and for assets you control.

## 9. Reliability and Source Type

Vendor operated search engine and documentation. Verification used direct fetches of the site and developer documentation. Both returned HTTP 200. API structure was read from the official documentation.

## 10. Related Vault Modules and Notes

- `03-Network-Security/` for exposure review.
- `05-Linux-and-Ethical-Hacking-Tools/` for command line context.
- `08-Penetration-Testing/` for authorized scoping.
- `16-OSINT-and-Information-Gathering/` for source evaluation.
- `[[Censys]]` for a second asset search source.
- `[[GreyNoise]]` for scanner noise comparison.
- `[[CISA]]` for exposure guidance.

## 11. Verification Record

The exact URL `https://www.shodan.io/` returned HTTP 200 on 2026-11-27. The API documentation at `https://developer.shodan.io/api` returned HTTP 200. Status is `MAINTAINED`.

## Worked Example

A learner owns one public lab address. They look up the address in Shodan and record the ports, banners, organisation, and last update time. The goal is exposure review, not discovery of someone else's system. They compare the recorded services with the lab inventory. One unexpected port appears. They write it as a study finding and plan to check the local configuration.

They then use the count endpoint with a filter for port 22. The response gives a total without host results. The learner notes that the documentation says this call does not consume query credits. That is a useful fact when a learner wants to explore filters without spending quota.

Next they open the filter list endpoint documentation and read the current filter names. They do not guess filters. They choose one and repeat the count. The final note cites the API documentation for endpoint behaviour and the web lookup for the observation. It includes the access date.

A second example studies banners. The learner reads a banner from the documentation example and identifies the server name and version string. They explain why a version string is not proof of a vulnerability. That connects to `[[NIST-NVD]]`, where scores require a confirmed product and version.

## Comparison with Related Resources

| Resource | Source type | Best for | Limitation |
|---|---|---|---|
| Shodan | Asset search | Service banners and ports | Snapshot data |
| `[[Censys]]` | Asset search | Certificates and host history | Credit based access |
| `[[GreyNoise]]` | Noise classifier | Scanner behaviour | Not device data |
| `[[NIST-NVD]]` | National database | Vulnerability scores | Not observations |

The table shows why Shodan answers a different question from a vulnerability database. It reports what was seen. A database reports what is known about a flaw.

## Common Mistakes and Misconceptions

1. Assuming a result is current. The last update time matters.
2. Treating a banner as proof of a vulnerability. It is a string returned by a service.
3. Probing a host found in a general search. That is outside the authorized boundary.
4. Placing an API key in a URL in a shared note. Use an environment variable.

## Glossary and Source Notes

A banner is the text a service returns when a client connects. It may include a product name and version. Shodan indexes banners with IP, port, organisation, and location data.

A facet is a summary of values for a property. The API supports facets such as organisation and operating system. A count response can return facets without host results.

A filter is a query term such as a port or country. The documentation gives an example combining a product term with a country filter. Filter availability is listed through an endpoint.

On demand scanning is a paid feature described in the documentation. Internet wide scanning by request is restricted to researchers and companies with an enterprise data licence. A learner should not assume access to either.

Citation practice follows the claim. Cite the API documentation for endpoint rules. Cite the web lookup for an observation and include the access date. Cite `[[CISA]]` for guidance on reducing exposure.

## Practice Exercises

1. Look up one address you own. Record ports and banners with the access time.
2. Run a count query with one filter. Explain what the total means.
3. Read the filter list documentation. Choose one filter and describe it.
4. Write a paragraph explaining why a search result is not authorization to test.

## Frequently Asked Questions

Is there a free account? The site has an account model. API use requires a key. Paid plans add scan credits and filters.

Does a count call consume credits? The documentation states that the count method does not consume query credits.

Can internet wide scanning be requested? The documentation says access is restricted to researchers and companies with an enterprise licence.

Is a key safe in a URL? The documentation example uses a URL parameter. Prefer safer handling where supported and never store a key in a note.

## Maintenance Checklist

- Confirm the site and documentation URLs at regular intervals.
- Re-read the credit rules before a scripted exercise.
- Record the access date with every observation.
- Keep all lookups on addresses you own.

## Self-Check Questions

1. What is a service banner?
2. Why is a banner not proof of a vulnerability?
3. What does the count endpoint return and why is it useful?
4. How would you describe a facet?
5. Why must a learner stay on addresses they own?
6. What access is required for on demand scanning according to the documentation?
7. Why is the last update time important in a result?
8. Which resource would you use to check a vulnerability suggested by a banner?
## Review Questions and Answers

Question: What is a banner? Answer: The text a network service returns on connection. Shodan indexes it with metadata.

Question: Why is a banner not proof of a vulnerability? Answer: It is a string. A score requires a confirmed product and version in `[[NIST-NVD]]`.

Question: Why use the count endpoint? Answer: It returns totals and facets without host results. The documentation says it does not consume query credits.

Question: Why restrict lookups to addresses you own? Answer: Searching is observation. Probing a result without permission crosses the authorization boundary.
## References

- [Shodan home page](https://www.shodan.io/) — Shodan. Accessed 2026-11-27.
- [Shodan API documentation](https://developer.shodan.io/api) — Shodan. Accessed 2026-11-27.
- [Censys documentation](https://docs.censys.com/) — Censys, comparison source. Accessed 2026-11-27.
