---
title: Krebs on Security
module: References and Resources
category: Websites
resource_type: website
difficulty: Beginner
status: ACTIVE
last_verified: 2026-11-27
tags:
  - websites
  - investigative-reporting
  - cybercrime
  - ransomware
  - data-breaches
url: https://krebsonsecurity.com/
related_modules:
  - 03-Network-Security
  - 07-Web-Security
  - 08-Penetration-Testing
  - 13-Security-Research-and-Case-Studies
  - 16-OSINT-and-Information-Gathering
---

# Krebs on Security

Krebs on Security is an independent security news site written by journalist Brian Krebs. It publishes original investigations into cybercrime, data breaches, fraud, and the people behind malicious operations. The site is one of the most cited sources in security reporting because it frequently links to primary documents such as court filings, indictments, and company statements. See also [[Review-Krebs-on-Security]].

> [!info]+ Key idea
>
> Use this site for reported facts, named actors, and timelines. It is investigation and news, not a tutorial library and not official documentation.

## Record at a glance

| Field | Value |
|---|---|
| Name | Krebs on Security |
| Official URL | https://krebsonsecurity.com/ |
| Owner or publisher | Brian Krebs, independent journalist |
| Main topics | Data breaches, ransomware, cybercrime groups, fraud, vulnerabilities, patch cycles |
| Content type | Original investigative reporting and news analysis |
| Technical depth | Beginner to intermediate; technical detail without step-by-step labs |
| Publication frequency | Multiple posts per week; observed posts dated November 2026 |
| Target audience | Security practitioners, journalists, executives, and informed general readers |
| Access | Free; advertising supported; no paywall observed |
| Reliability assessment | High for reported facts; verify linked primary documents when precision matters |
| Related vault modules | `03-Network-Security/`, `07-Web-Security/`, `08-Penetration-Testing/`, `13-Security-Research-and-Case-Studies/`, `16-OSINT-and-Information-Gathering/` |
| Last verified | 2026-11-27 by direct fetch |

## What the site is and why it exists

The site publishes reporting that connects technical events to real people and organizations. A vulnerability is interesting to a engineer. A vulnerability that was exploited against hospitals, who paid, and which group did it is a story. Krebs on Security specializes in that second layer.

The reporting style is direct. A post usually opens with the news, then walks through evidence. The evidence often includes a PDF of an indictment, a screenshot of a website, a quote from a named researcher, or a statement from the company involved. That makes the site useful for learning how an investigation is assembled. A beginner can watch the author separate what is confirmed from what is alleged.

The site is written by one reporter with occasional help from named sources. That is a strength and a limitation. The voice is consistent. The scope is narrower than a large newsroom. You should not expect coverage of every vulnerability or every conference talk.

## Main topics covered

The category list shown on the site gives a reliable map of the coverage. Recurring categories include Data Breaches, Ransomware, Spam Nation, Web Fraud 2.0, SIM Swapping, Security Tools, Time to Patch, Internet of Things (IoT), DDoS-for-Hire, Pharma Wars, Employment Fraud, Tax Refund Fraud, Target: Small Businesses, and Russia's War on Ukraine. Two categories are especially useful for students. "How to Break Into Security" covers careers and learning paths. "A Little Sunshine" covers positive stories and useful tools.

Posts observed on the homepage during verification show the range. "CTO of 'RansomwareHelp' Indicted for Wire Fraud" (November 20, 2026) described a company that claimed to use proprietary cryptography but allegedly paid attackers for decryption keys. "Attackers Used Optimizely to A/B Test Malware on Top Websites" (November 17, 2026) described a third-party JavaScript compromise that reached many large sites and discussed Content Security Policy (a browser rule that limits which sources may load scripts). "Who Runs the Ransomware Group Qilin?" (November 11, 2026) traced a ransomware administrator through forum records. "Microsoft Fixes Nearly 1,100 Security Vulnerabilities" (November 10, 2026) summarized a Patch Tuesday release.

Other observed posts covered residential proxy networks, a botnet made of Android TV boxes, a critical PHP flaw, the ShinyHunters extortion group, and United Kingdom sanctions against a cryptocurrency processor. That mix shows the site's center of gravity. It follows money, identity, and infrastructure abuse.

## How the site is organized

The homepage lists recent posts with dates and comment counts. Each post has a short title, a lead paragraph, and a longer body. A "Continue reading" link opens the full article. A sidebar lists recent posts and the full category archive. A search box and a mailing list are available.

The archive is the most useful part for study. Category pages group old stories by subject. If you want to understand ransomware affiliate programs, the Ransomware category gives a chronological series. If you want to understand how breach notification fails, the Data Breaches category gives many case studies. Reading a category in order teaches more than reading random headlines.

Comments are open on most posts. They can be useful when readers add technical corrections. Treat them as unverified commentary. The article itself is the reported product.

## How to use it in cybersecurity study

Use the site in four ways.

1. Build case studies. Pick one incident and follow every related post. Record the actor, the entry point, the impact, and the response. Feed that into your own notes in `13-Security-Research-and-Case-Studies/`.
2. Learn source discipline. When the author links an indictment or an advisory, open it. Compare the primary document with the article. Note where the article adds interpretation.
3. Track the patch cycle. Posts in the Time to Patch category show how vendors disclose and how exploitation follows. Connect that to vulnerability management practice.
4. Practice attribution reasoning. The Qilin post shows how handles, forum applications, and operational security mistakes can identify a person. Treat that as open-source intelligence (OSINT, the collection of information from public sources), not as proof in a court.

Do not use the site as your only source for a CVE (a publicly disclosed vulnerability identifier) detail or a software version. Go to the vendor advisory or the National Vulnerability Database for that. The site reports those facts; it does not maintain them.

## Reliability assessment

Krebs on Security is independent reporting, not vendor documentation and not peer-reviewed research. Its authority comes from original work. The site frequently publishes documents that can be checked elsewhere. That is a strong reliability signal.

Three habits raise confidence further. First, name the author. The reporting is attributable to one journalist. Second, show the evidence. Indictments, statements, and screenshots appear in the text. Third, separate fact from allegation. Legal stories use words such as "charged" and "allegedly" carefully.

The limits are real. A single reporter cannot verify everything. Some stories rely on anonymous sources, and those claims cannot be checked until documents appear. Reporting can be updated as a story develops. The site is not a formal index, so older posts can be hard to find without the category pages or a search engine.

> [!note]+ Source type
>
> Classify this site as independent investigative journalism. It is not official, not peer-reviewed, and not a tutorial site. Some posts include opinion, but the core value is reported fact with linked evidence.

## Strengths

- Original reporting that you will not find in aggregated news feeds.
- Strong links to primary material such as court documents and vendor statements.
- Clear explanations of criminal business models, including ransomware affiliates and proxy services.
- Long memory. Old posts remain useful as historical records of incidents.
- Free access with no registration observed.
- Writing is plain and readable for a beginner.

## Limitations and cautions

- Coverage reflects one reporter's interests. Absence of a story is not evidence that nothing happened.
- Technical detail stops short of reproducible steps. You will not get command lines or exploit code.
- Legal claims are allegations until a court rules. Do not compress "charged with" into "guilty of" in your notes.
- The site discusses active attacks and malicious services. Reading is safe. Visiting linked malicious infrastructure is not.
- Advertising appears on the page. Keep it distinct from editorial content.
- Dates matter. A post from 2026 may describe a service that no longer exists.

## Practical example of careful use

Suppose a post reports that a company was charged with fraud for handling ransomware payments. A careful student records three layers. The first layer is the court document. The second layer is the reporter's description of the document. The third layer is the comment thread. Only the first layer is primary evidence. The second layer is a useful guide to the evidence. The third layer is unverified opinion. Writing those layers down prevents a common error, which is treating a news article as the original source.

## Related vault modules

Paths below point to other modules in the vault and are written as text.

- `03-Network-Security/` for proxy networks, botnets, and supply chain attacks.
- `07-Web-Security/` for JavaScript supply chain issues and Content Security Policy.
- `08-Penetration-Testing/` for the ethics boundary around offensive work.
- `13-Security-Research-and-Case-Studies/` for incident timelines and actor profiles.
- `16-OSINT-and-Information-Gathering/` for public-source attribution methods.

Related notes in this domain include [[Review-Krebs-on-Security]] and [[00-Website-Index]].

## Prerequisites and vocabulary

Three terms make the reporting easier to read. An indictment is a formal charge issued by a grand jury in the United States. A plea is a defendant's response to a charge. An affiliate program is an arrangement where partners earn a share of extortion payments. OSINT means open-source intelligence, information gathered from public sources. A leak is data published without authorization. OPSEC means operational security, the practices that hide an actor's identity.

The site uses these terms in ordinary prose. A small glossary prevents a beginner from misreading a legal paragraph.

## Source layering in practice

Every investigative post can be read as three layers.

| Layer | What it is | How to treat it |
|---|---|---|
| Primary document | Indictment, advisory, filing | Evidence you can check |
| Reported account | The author's description | A guide to the evidence |
| Community comment | Reader discussion | Unverified opinion |

When you write a case note, cite the first layer. Use the second layer to understand it. Ignore the third unless a named person adds a correction.

## Worked example: an actor profile note

Take "Who Runs the Ransomware Group Qilin?" Write six lines. Line one records the date and title. Line two states the group and its activity. Line three lists each identifier used to connect the administrator to an earlier identity. Line four names the sources for those identifiers, such as a cyber intelligence platform or a forum record. Line five states what the post proves and what it suggests. Line six records the legal status as of the reading date. Put the note in `13-Security-Research-and-Case-Studies/` and link the OSINT method to `16-OSINT-and-Information-Gathering/`.

That structure keeps a strong story from becoming a stronger claim than the evidence supports.

## Comparison with similar sources

| Source | Strength | Caveat |
|---|---|---|
| Krebs on Security | Original investigation with documents | Single reporter |
| [[The-Record]] | Fast government and nation-state news | Briefs can be shallow |
| [[Bleeping-Computer]] | Technical detail and tutorials | Mixed with commerce |

One incident often appears on all three. Read the news first, the investigation second, and the technical note third.

## Common mistakes

- Writing "guilty" when the post says "charged."
- Treating an anonymous source as a documented fact.
- Visiting a malicious site linked in an article from a normal browser.
- Assuming that a group name proves a single person controls it.
- Copying a screenshot caption without opening the original image context.
- Forgetting that a story may be updated after publication.

## Study exercises

1. Choose one post and mark every claim that has a linked document.
2. Write a four-line timeline from one investigation.
3. Compare one post with an official indictment. List three details the article added.
4. Write a paragraph on why careful legal language matters in a security note.

## Note maintenance guidance

Category names are stable. Article titles are not. Keep the category map and the source layering table. Do not freeze a headline list. Re-check the address and the category archive on a later date before adding new examples.

## Verification status

The address `https://krebsonsecurity.com/` was fetched directly on 2026-11-27 and returned the site homepage with November 2026 articles. Status is `ACTIVE`. No publisher metadata was invented. The owner is identified from the site's own "About the Author" navigation and long-standing public record.

## References

- [Krebs on Security](https://krebsonsecurity.com/) — Brian Krebs. Accessed 2026-11-27.
- [Krebs on Security homepage, observed articles](https://krebsonsecurity.com/) — Brian Krebs. Accessed 2026-11-27.
