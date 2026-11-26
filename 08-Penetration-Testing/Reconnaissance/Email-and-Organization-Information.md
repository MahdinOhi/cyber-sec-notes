---
title: Email and Organization Information
aliases:
  - Organizational OSINT
  - Email Format Discovery
tags:
  - penetration-testing
  - reconnaissance
  - osint
  - people
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Reconnaissance Concepts
difficulty: beginner
---

# Email and Organization Information

> [!info]+ Key idea
>
> Public email formats and organization details help a tester understand how an in-scope target is structured. The tester collects patterns and roles, not personal data, and uses the results to scope later technical work.

> [!warning]+ Authorization boundary
>
> Collect only public role-level information that the engagement needs. Do not build lists of private individuals, do not contact staff, and do not test or authenticate to any account. Social engineering needs separate written authorization.

---

## 1. Fundamentals

Organization information describes how a target is structured. It includes department names, team roles, public contacts, office locations, and the products a team maintains. Email information describes how addresses are formed, such as a first name and last name pattern. Both are public in many cases and both are useful to a tester.

Why does organization information matter? Because systems are run by teams. A public job advert that asks for a engineer with a specific skill often reveals the technology in use. A public support page may name a product. A conference talk by a staff member may describe an architecture. These facts guide reconnaissance and later enumeration.

Email format matters because it shows naming conventions. If public addresses follow a pattern, a tester can recognise whether an address is plausible. The tester does not generate address lists for attack. The tester uses the pattern to understand the organization's public identity conventions and to avoid confusion between in-scope and out-of-scope domains.

A legal and ethical line is important. This note covers role-level public information. It does not cover collecting private contact details, tracking individuals, or sending messages. A penetration test with social engineering needs separate authorization under the rules of engagement. A tester who stays within the technical scope should not contact people at all.

The main sources are public web pages, job adverts, public filings, conference material, and the organization's own documentation. A tester uses the same sources an adversary would use. [[Search-Engine-Reconnaissance]] covers query methods. [[Open-Source-Intelligence]] covers the wider method.

The output is an organization profile with two parts. The first part lists departments and products with their sources. The second part records the observed email pattern without a list of individuals. [[Attack-Surface-Mapping]] uses the profile to assign ownership to discovered assets.

---

## 2. Core theory

Organization information follows a hierarchy. A legal entity sits at the top. Beneath it sit divisions, departments, and teams. Each team owns products and services. Those services appear in DNS and certificates. A tester can map a service to a team when public evidence supports the link.

The chain has uncertainty at every step. A job advert may describe a team that was reorganised. A public filing may list a legal entity that does not operate the service. A conference talk may describe a system that has since changed. A tester records dates and states confidence.

Email patterns are a separate inference. A common pattern uses a first name and a last name separated by a dot. Another uses an initial and a last name. Another uses a role name such as a generic support address. A tester observes examples in public pages and states the pattern. A tester does not generate a list of possible addresses.

Generic addresses are useful and low risk. A support address or a security contact is published for the purpose of contact. A tester records it as a public contact point. A tester does not send messages without authorization.

Public filings can reveal entity structure. In many jurisdictions, companies must publish annual reports and director information. Those documents may list subsidiaries and acquisitions. A subsidiary may own a domain that appears in discovery. A tester can explain the relationship with a citation.

Technical public material is especially valuable. A engineering blog may describe a migration. A public architecture diagram may name a provider. A conference talk may describe an internal tool name that later appears as a subdomain. A tester records the source and the date.

```mermaid
flowchart TD
  A["Public source"] --> B["Role and team facts"]
  A --> C["Product and technology facts"]
  A --> D["Email pattern"]
  B --> E["Organization profile"]
  C --> E
  D --> E
  E --> F["Asset ownership hints"]
```

The diagram shows three evidence streams joining a profile. The profile produces ownership hints, not proof. A tester verifies an ownership hint against the scope document.

Privacy shapes the work. A tester records roles and patterns, not personal identities. A tester avoids collecting home addresses, phone numbers, or private profiles. Data handling rules in the rules of engagement module apply to every public source.

---

## 3. Technical internals

Public pages expose organization facts in structured and unstructured forms. A team page lists names and roles. A job advert lists required skills and a department. A support page lists product names. A legal notice lists an entity and an address. A tester extracts the relevant field and records the source.

Email addresses on public pages are often rendered in plain text or in a simple obfuscated form. A tester reads the visible pattern. A tester does not de-obfuscate data beyond reading a public page. A tester records the pattern type and the domain suffix. A suffix that matches the in-scope domain is relevant. A suffix that belongs to a provider is a dependency.

Public certificates may reveal organization fields. A certificate subject may include an organization name. A tester reads the field as a lead. A certificate may use a privacy registration service, so the field may be absent.

Registration data may reveal an organization name when not redacted. A tester records it as a lead. [[WHOIS-and-Registration-Information]] explains redaction. A tester does not infer ownership from a redacted field.

Domain naming conventions can reflect team structure. A subdomain prefix may match a product name seen in a job advert. A tester records the match as evidence of ownership. A tester verifies through the client's scope statement before testing the asset.

Time matters. An organization profile built from old sources may be wrong. A tester records a date for every fact. A fact older than the agreed freshness window is labelled as historical. A tester prefers recent sources.

Data minimization is a technical habit. A tester stores only the fields needed to answer a requirement. If the requirement is to identify which team runs a service, the tester stores the team name and source. The tester does not store a full staff directory.

```mermaid
flowchart TD
  A["Public page"] --> B["Extract role or product"]
  B --> C["Record source and date"]
  C --> D["Minimize stored fields"]
  D --> E["Organization profile"]
```

The diagram shows minimization before storage. A tester keeps the useful field and discards the rest. This protects privacy and keeps the evidence store small.

---

## 4. Practical implementation

Use an owned organization page and domain. The workflow builds a role-level profile.

1. Write the requirement list, such as which team owns a public service.
2. Read the owned organization page and record department names.
3. Read one public job advert and record the technology skills mentioned.
4. Read one public support page and record product names.
5. Observe public email addresses and note the pattern type only.
6. Query DNS for subdomains that match product names.
7. Store each fact with a source and a date.

```bash
# Verify a product-named subdomain on the owned domain.
dig portal.lab.example.test A +noall +answer

# Read a public page from the owned host.
curl -sS https://lab.example.test/about
```

The first command verifies a candidate name. The second reads a public page from the owned host. Both stay inside the authorized boundary. The second command is active and creates a log entry on the owned host.

Expected output from the DNS query is an answer or a negative status. Expected output from the page request is HyperText Markup Language. A tester extracts only the needed fields. A tester does not store the full page unless it is evidence for a specific claim.

Interpretation is conservative. A technology skill in a job advert is a lead about technology in use. A product name on a page is a lead about a service. A matching subdomain raises confidence. A tester states the sources for each link.

Common errors include treating an old job advert as current, storing personal data, and assuming that a product name proves ownership. Record the date and minimize the data.

Limitations include private teams, re-organisations, and region-specific pages. A tester states that the profile is a public view. A tester does not claim it is complete.

Defensive relevance is practical. An organisation can review its public pages for excessive detail, keep job adverts focused, and remove internal system names from public documentation. These steps reduce the organization picture available to an adversary.

---

## 5. Advanced practice

Enterprise work uses organization information for asset ownership. A discovery run produces a list of names. The profile suggests which team owns each name. The tester adds an owner column to the inventory. The client can then route findings to the right team. A tester states when the owner is inferred rather than confirmed.

Acquisition history needs careful handling. A public filing may list a subsidiary that owns a domain. The domain may be in scope if the client names it. A tester does not add it based on the filing alone. The filing explains a relationship but does not change the authorization.

Correlation joins people-level and technical sources. A job advert names a technology. A certificate log reveals a hostname with the same technology name. A header confirms the product. Three sources now support a technology fact. [[Reconnaissance-Data-Correlation]] explains the scoring.

Automation can collect public pages for role-level fields. A script stores the page title, the relevant line, and the source URL. It must minimize data and avoid storing personal details. [[Reconnaissance-Automation]] describes the design. A script must respect the site's terms and rate limits.

Trade-offs involve detail and privacy. A richer profile improves asset ownership mapping. A richer profile also collects more personal data. A tester collects the minimum that answers the requirement. A tester deletes anything not needed.

> [!important]+ People rule
>
> Record roles and patterns. Do not record private identities. Do not contact or authenticate as anyone. Separate authorization is required for social engineering.

---

## Extended discussion: email patterns without misuse

Understanding an email pattern has a narrow technical purpose. It helps a tester recognise which domain suffix an organisation uses for public contact and whether a discovered address belongs to an in-scope domain. That is the extent of the legitimate use in a technical assessment.

A tester observes patterns from pages the organisation published for public reading. Examples include a support page, a security contact page, and a public conference biography. The tester writes the pattern type, such as a role name or a name pattern, and the domain suffix. The tester does not write a list of generated addresses. Generating such a list would add no value to a technical scope and would create unnecessary privacy risk.

The distinction between a role address and a personal address matters. A role address such as a support contact is intended for public use. A personal address on a biography page is public but tied to an individual. A tester records the domain suffix and the role for the first case. A tester records only the pattern type for the second case. No individual is named in the evidence store.

A tester also checks whether public addresses use the same suffix as the in-scope domain. A different suffix may indicate a hosted mail service. That is a dependency. A tester records it without probing the provider. A tester does not attempt to verify whether any address exists, because verification would require interaction with a mail system.

Data retention follows the engagement rules. A tester stores the minimum pattern information and deletes raw page copies when the claim is recorded. A report states that role-level public information was reviewed. A report does not include personal contact details.

Defensive advice follows the same logic. An organisation can publish role addresses and avoid exposing internal naming conventions. It can review public biographies for internal system details. It can keep a clear separation between public contact addresses and internal identity systems. These steps reduce unnecessary exposure without harming communication.

---

## Guided lab exercise

The objective is to build a role-level organization profile for an owned domain. Prerequisites are an owned public page, an owned job advert or announcement, and a DNS query tool. Store minimal fields in a table.

Follow these steps. First, read the owned about page and record department names. Second, read one owned announcement and record any technology or product name. Third, observe a public contact address and record only the pattern type and domain suffix. Fourth, query DNS for a subdomain that matches a product name. Fifth, write a profile paragraph with sources and dates. Sixth, mark each fact as confirmed or inferred.

Expected observations include a few department names, one or two technology mentions, a public contact pattern, and possibly a matching subdomain. Some facts may be old. All of these outcomes are normal.

Interpretation stays at role level. State which facts are confirmed. State which are inferred. State that no individual was recorded. Do not generate addresses or contact anyone.

Cleanup is read-only. Delete raw page copies after the profile is written. Keep the minimal table as evidence. Restore nothing.

## Depth checkpoints

At the fundamentals level, the reader should be able to explain why organization facts guide technical work. At the core theory level, the reader should be able to describe the entity to team to service chain. At the internals level, the reader should be able to minimise public data while storing a claim. At the practical level, the reader should be able to build a role-level profile for an owned domain. At the advanced level, the reader should be able to assign ownership hints while respecting privacy.

## Field reference

### What this note is for

email and organization information supports one part of reconnaissance: build a role-level profile of an in-scope organisation. The tester applies it to public pages about the target and owned documentation. It does not replace authorization, verification, or judgement. It produces observations that enter the evidence store with a source and a date. An observation is a record of what a source returned. A claim is an interpretation of that record. Keep the two apart.

### Sources and dependencies

The useful sources are organisation pages, job adverts, public filings, and conference material. Each source has an operator and a policy. Record the operator beside an observation. Where a source requires an account, use an assessment account and keep keys out of the evidence store. Where a source is derived, label it as derived. A derived source repeats data published elsewhere. It is useful for breadth but weak for confirmation. A source that requires a key should be enabled only when the engagement needs it. Record which sources were enabled during a run.

### Standard procedure

The procedure has six steps. First, write the requirement list. Second, read owned public pages for departments. Third, read one public announcement for technology names. Fourth, observe public contact patterns without storing identities. Fifth, query DNS for matching product names. Sixth, store facts with sources and dates. Keep raw responses. Write a claim after the observation, not before it. If a step fails, record the failure and continue with another source. Do not turn a failed step into a negative claim. A negative claim needs a successful query that returned an empty or negative answer. An error is not an empty answer.

### Reading the output

An observation has several layers. The first layer is the raw response, which is stored unchanged. The second layer is the parsed field, such as a department name, a product name, an email pattern type, and a source. The third layer is the claim, which states what the field supports. The fourth layer is the confidence level. A tester who skips a layer loses the ability to review the claim later. A claim must fit the evidence. A name in a log is an issuance claim. A name in DNS is a resolution claim. They are not the same claim. A value in a header is a claim made by a server. A value in a signed certificate is a stronger claim. State which kind supports the sentence.

### Error handling

Errors fall into groups. an old advert may be stale, a page may be regional, a product name may be generic, and a contact pattern may be custom. A rate limit response means the source asked for a slower pace. Stop the run. A timeout means no response arrived in time. Repeat once through a different resolver or endpoint and record both attempts. A refusal means the server declined the request. Record it. A parse error means the format changed. Keep the raw response and adjust the parser. None of these errors proves that a target asset is absent. A tester writes a limitation, not a negative finding.

### Limits

Every method has limits. private teams, reorganisations, and region-specific pages. State the limit in the working note. A statement that sounds complete but is not is worse than a statement with a clear gap. A reader of the report should be able to see where the evidence ends. A limited observation is still useful. It becomes one piece of a larger picture when another source confirms it.

### Defensive application

The same method helps a defender. review public pages for internal detail and publish role addresses where possible. A defensive team can repeat the observation on its own assets and compare the result with the official inventory. Differences reveal shadow assets and stale records. A tester can recommend that repetition as a remediation item. The recommendation stays general. It does not depend on an unauthorised action. The defender sees the same public data an adversary sees and can act on it first.

### Self-check

A reader should be able to answer five questions. What question does email and organization information answer? Which sources supply the evidence? Which step in the procedure produces the raw response? Which error would stop the run? Which limit must be stated in the report? A reader who can answer these is ready to use the method in an authorised lab. A reader who cannot should return to the fundamentals section before continuing.

### Cross reference

See [[Open-Source-Intelligence]] and [[Search-Engine-Reconnaissance]].

## Common mistakes

- Building lists of personal addresses.
- Contacting staff during a technical test.
- Treating an old advert as current.
- Assuming a product name proves ownership.
- Storing more data than the requirement needs.

## Defensive perspective

Review public pages for internal system details. Keep job adverts focused on skills rather than architecture. Publish role addresses instead of personal ones where possible. Maintain an accurate map of which team owns each public service. These steps improve both privacy and incident response.

## References

- [ATT&CK Technique: Gather Victim Identity Information](https://attack.mitre.org/techniques/T1589/004/) — MITRE ATT&CK. Accessed 2026-11-26.
- [ATT&CK Technique: Gather Victim Org Information](https://attack.mitre.org/techniques/T1589/) — MITRE ATT&CK. Accessed 2026-11-26.
- [NIST Special Publication 800-115, Technical Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. Final. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Current release. Accessed 2026-11-26.
- [RFC 1035: Domain names, implementation and specification](https://www.rfc-editor.org/rfc/rfc1035) — RFC Editor. November 1987. Accessed 2026-11-26.
- [RFC 5322: Internet Message Format](https://www.rfc-editor.org/rfc/rfc5322) — RFC Editor. October 2008. Accessed 2026-11-26.
