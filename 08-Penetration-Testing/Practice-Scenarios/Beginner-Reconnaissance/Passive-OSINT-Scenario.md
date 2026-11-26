---
title: Passive OSINT Scenario
aliases:
  - Passive OSINT Lab Exercise
tags:
  - penetration-testing
  - practice-scenario
  - reconnaissance
  - osint
type: scenario
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Module 10 Practice Scenarios
difficulty: Beginner
---

# Passive OSINT Scenario

This scenario teaches the first phase of an assessment: collecting information without sending probing traffic to a target. You work with a fictional, locally hosted dataset. The goal is to build a factual picture of an organization before any active step begins.

> [!info]+ Key idea
>
> Passive reconnaissance uses information that already exists. It answers what is publicly known about a target before the tester sends a single crafted packet. Correct sourcing and honest confidence levels matter more than speed.

Code validation label: NOT_TESTED. The commands below were reviewed against official documentation but were not executed in a live lab during writing.

---

## Scenario Title

Passive Open-Source Intelligence Collection Against a Fictional Lab Organization.

Open-source intelligence (OSINT) means information collected from sources that are available without special access. In this exercise the source is a lab dataset that simulates public material. You are not browsing the real internet. You are reading a controlled copy of fictional documents that the lab instructor prepared.

The exercise uses the reserved `example` top-level domain. The Internet Assigned Numbers Authority (IANA) reserves `.example` for documentation and training. No query in this scenario should leave your isolated network.

---

## Difficulty Level

| Attribute | Value |
|---|---|
| Overall difficulty | Beginner |
| Prior knowledge needed | Basic file handling, one text editor, curiosity about DNS and web pages |
| New concepts introduced | OSINT, passive collection, source reliability, data correlation, confidence rating |
| Technical risk in lab | Very low. No exploitation and no service stress |

The difficulty sits at beginner level because no exploit is required. The challenge is reasoning, not tooling. You will read slowly and record carefully. Many students rush this phase and then misread the target. A careful beginner outperforms a fast one here.

If you have completed [[Introduction-to-Reconnaissance]] and [[Passive-vs-Active-Reconnaissance]], you already know the vocabulary used below. Those notes explain the phase in theory. This scenario applies the theory.

---

## Estimated Completion Time

| Activity | Time |
|---|---|
| Read the authorization brief and dataset index | 20 minutes |
| Collect facts from each source | 60 minutes |
| Correlate facts into an attack surface worksheet | 40 minutes |
| Rate confidence and write the summary | 30 minutes |
| Review with a peer or instructor | 20 minutes |
| Total | About 170 minutes |

Time varies with reading speed. A student who is new to DNS may need more time for the registry extract. Keep notes as you go. Reconstructing a forgotten source later costs more than writing it down now.

---

## Learning Objectives

After finishing this scenario you can:

1. State the difference between passive and active reconnaissance in one sentence each.
2. Explain why passive collection normally comes first in a professional assessment.
3. Read a fictional registration extract and identify the facts it supports.
4. Extract host names from a local web cache without probing any live system.
5. Record each fact with its source and a confidence level.
6. Correlate two independent sources before calling a fact confirmed.
7. Build a simple attack surface worksheet from collected facts.
8. Explain why personal data found during OSINT must be handled carefully.

Each objective maps to a task below. If you cannot explain a concept to a classmate, revisit the relevant note before continuing.

---

## Background Story

Aster Range Academy is a fictional training organization. It runs a small internal network for student projects. The academy leadership wants a practice assessment of that network. They have given your team a written authorization letter with the reference AUTH-2026-11-021. The letter permits passive collection between 09:00 and 17:00 on the exercise day. It forbids any scan or connection to systems outside the lab.

The instructor hands your team a folder named `osint-pack`. It contains an offline registration extract, an exported web cache of public pages, a certificate log export in JSON format, and a staff directory page that the academy published itself. Every person and organization in the folder is fictional. The data was created for this course.

Your task is to describe what an outsider could learn about the academy from those sources alone. You must not contact the academy systems. You must not use live search engines. You must not try to log in to anything. The exercise tests discipline as much as observation.

---

## Lab Architecture

The lab uses one student machine and one local web server that serves the dataset. Both sit on an isolated internal network. The host machine has no route to the internet during the exercise. Your browser and command line both read from the local server.

```mermaid
flowchart TD
  A["Student VM 10.10.20.10"] --> B["Isolated lab switch"]
  B["Isolated lab switch"] --> C["Dataset server 10.10.20.30"]
  B["Isolated lab switch"] --> D["Local DNS resolver 10.10.20.53"]
  C["Dataset server 10.10.20.30"] --> E["Folder osint-pack"]
  E["Folder osint-pack"] --> F["Registration extract and web cache"]
  E["Folder osint-pack"] --> G["Certificate log JSON export"]
```

The diagram shows four components. The student virtual machine (VM) is your workstation. The isolated switch is a virtual network with no internet gateway. The dataset server serves static files over HTTP on port 8080. The local DNS resolver answers only for the lab zone and forwards nothing. The `osint-pack` folder holds the artifacts you will read.

The isolation matters. If a command accidentally targets a real address, the missing gateway stops the traffic. Isolation is a safety net, not a replacement for authorization. Always work as if the safety net were absent.

---

## Required Software

| Software | Purpose | Availability and licence status on 2026-11-26 |
|---|---|---|
| `curl` | Fetch local web pages and headers | Preinstalled on most Linux systems. Permissive licence. Verify package version in your distribution. |
| `grep`, `sort`, `uniq` | Search and organize text | Standard Unix utilities. Verify availability on Windows through WSL or Git Bash. |
| `jq` | Parse JSON certificate log export | Free open-source tool. Confirm package availability in your package manager. |
| A text editor | Write the worksheet | Any local editor. No licence concern. |
| Firefox or Chromium | Read cached pages | Free browser. Confirm current terms from the vendor before relying on it. |

No exploit framework is needed. Do not install a scanner for this scenario. Installing tools you do not use adds noise and risk.

The lab dataset is supplied by the instructor. It is fictional. Do not copy real personal data into it. If you replace the dataset with your own material, remove all real names, addresses, and phone numbers first.

---

## Network Topology

| Host | Address | Role |
|---|---|---|
| Student VM | 10.10.20.10 | Workstation used for collection |
| Dataset server | 10.10.20.30 | Serves `osint-pack` on TCP port 8080 |
| Local DNS resolver | 10.10.20.53 | Authoritative for `academy.range.example` only |
| Isolated network | 10.10.20.0/24 | No default gateway, no internet route |

The address range 10.0.0.0 to 10.255.255.255 belongs to the private address space defined in RFC 1918. Private addresses are not routable on the public internet. Using them keeps the exercise local.

The domain `academy.range.example` uses the reserved `.example` suffix. It will never resolve to a real organization. Any DNS answer you see comes from the lab resolver. Confirm this before you begin by checking your resolver setting on the student VM.

---

## Scope and Authorization

> [!warning]+ Authorization boundary
>
> Work only inside 10.10.20.0/24 and only with the files in `osint-pack`. Do not query public DNS, public search engines, or any system outside the lab. Technical reach does not create permission.

The fictional authorization letter AUTH-2026-11-021 states:

- Authorized activity: reading the supplied dataset, querying the lab DNS resolver, and recording observations.
- Authorized window: 09:00 to 17:00 on the exercise day.
- Authorized assets: the dataset server, the lab resolver, and the provided folder.
- Prohibited activity: port scanning, login attempts, credential guessing, and any connection outside the lab.
- Escalation contact: the exercise instructor, listed in the lab handbook.
- Emergency stop: the instructor may pause the exercise at any time. Students must stop all activity immediately.

Your worksheet must include the authorization reference. A finding without a valid authorization reference is not a professional finding. It is an unsupported claim.

If you discover something that looks like real personal data, stop reading that file. Notify the instructor. Do not copy it into your notes. This rule protects both you and the people who might be named.

---

## Initial Conditions

Before you start, confirm these conditions:

1. Your VM has the address 10.10.20.10 and can reach 10.10.20.30 on port 8080.
2. Your resolver is set to 10.10.20.53. A query for `academy.range.example` returns a lab answer.
3. The folder `osint-pack` is available through the local web server at `http://10.10.20.30:8080/osint-pack/`.
4. You have a blank worksheet file with columns for fact, source, date, and confidence.
5. No other student has changed the dataset. The instructor confirms a clean snapshot.

If any condition fails, fix it before collecting data. A broken resolver produces empty answers that look like missing records. That is a classic beginner error.

---

## Starting Information

The instructor gives you this short brief. It is the only starting fact you receive.

```text
Engagement: ATR-2026-021
Client: Aster Range Academy (fictional)
Target label: academy.range.example
Authorization: AUTH-2026-11-021
Sources permitted: local osint-pack folder and lab DNS resolver only
Deliverable: attack surface worksheet plus one page summary
```

The brief deliberately withholds the host list. You must discover names from the sources. Do not ask the instructor for the answer. The point of the exercise is to practice discovery.

---

## Reconnaissance Tasks

Passive reconnaissance is a reading exercise. You collect facts without changing the target. In a real engagement, sources would include public web pages, registration data, and certificate logs. Here those sources are local copies. The method is identical. Only the address changes.

Start by listing the dataset. The command below asks the local server for a directory listing. It creates no log entry on any public service.

```bash
curl -s http://10.10.20.30:8080/osint-pack/ | grep -oE 'href="[^"]+"'
```

Purpose: list files served from the dataset folder. Installation: `curl` is present on most Linux distributions. Privileges: none. The `-s` flag keeps progress messages out of the output. The `grep` expression extracts link targets. Expected output is a list of file names such as `registry-extract.txt`, `web-cache/`, and `cert-log.json`. This output is illustrative, not captured from a real run.

Next, read the registration extract. Do not assume it is complete. Registration data often hides personal details behind privacy services. A blank field is not proof that the field is unused.

```bash
curl -s http://10.10.20.30:8080/osint-pack/registry-extract.txt
```

Purpose: display the fictional registration record. Expected output includes a registrant organization, a creation date, and name server names. Interpret each line as a claim from one source. Mark the claim as medium confidence until a second source supports it.

Now examine the exported web pages. The local cache contains HTML files that the academy published. Search them for host names and email addresses.

```bash
curl -s http://10.10.20.30:8080/osint-pack/web-cache/index.html | grep -iE 'academy|contact|@'
```

Purpose: find references to names and contact details in a cached page. The `-i` flag ignores case. The `-E` flag enables extended regular expressions. Expected output shows lines containing the academy name or an address. Treat every hit as a lead, not a confirmed fact.

Finally, parse the certificate log export. Certificate transparency (CT) is a public system that records certificates issued for domain names. The lab exports a fictional CT log as JSON.

```bash
curl -s http://10.10.20.30:8080/osint-pack/cert-log.json | jq -r '.[].leaf_cert.all_domains[]'
```

Purpose: list domain names recorded in the fictional certificate log. Dependency: `jq` must be installed. Expected output is one domain name per line. Some names may not appear in the web cache. Those names are useful leads for the next phase.

For each fact you collect, write four things: the fact, the exact source file or query, the date, and a confidence level. Use high confidence only when two independent sources agree. Use low confidence for a single unverified lead.

---

## Enumeration Tasks

Enumeration is usually an active phase. In this beginner scenario you only prepare for it. You will not probe services. Instead, you sort your passive findings into categories that an active scan could later test.

Create four groups in your worksheet:

1. Domain names found in the certificate log.
2. Host names found in cached web pages.
3. Name servers found in the registration extract.
4. Contact or organizational details found in public pages.

For each group, answer these questions:

- Which source produced the item?
- Does a second source confirm it?
- Is the item a name, an address, or a person?
- Would an active scan of this item be inside the written scope?

The last question is the most important. A name may be interesting and still be out of scope. Write the scope answer before you write any technical note. Professional testers do this in the opposite order only by mistake.

You may use the lab resolver to check that a discovered name resolves. That read-only query is allowed by the authorization letter. Do not sweep through every name at high speed. One query per name is enough.

---

## Vulnerability Analysis Tasks

At this stage you have no scan results. You cannot claim a vulnerability exists. You can only identify questions that later phases should answer. Write those questions, not conclusions.

Examples of valid questions include:

- Do the name servers in the registration extract still answer for the zone?
- Do the certificate names match names seen in cached pages?
- Does any cached page expose an email format that suggests a naming pattern?

Examples of invalid conclusions include:

- The academy uses weak passwords.
- The web server is outdated.
- The name server is misconfigured.

Each invalid conclusion assumes evidence you do not have. Scoring in this exercise rewards restraint. If you must guess, label the line as a hypothesis and explain what evidence would confirm it.

---

## Exploitation Validation Tasks

There is no exploitation in this scenario. Passive OSINT does not involve interacting with a target service in a way that changes state. Record that fact in your worksheet under a short heading named "No exploitation performed".

This is not a gap in the exercise. It is the correct outcome. Many professional engagements produce a reconnaissance report with no exploitation at all. The report is still useful because it defines the visible attack surface.

If a classmate claims to have "exploited" a cached web page, ask what state changed. If nothing changed, the correct word is "read". Precise language prevents confusion later.

---

## Privilege Analysis Tasks

Privilege analysis is not applicable here. You hold no account on any system. You have not gained access. There is no user identity, group membership, or token to examine.

Write one sentence in your worksheet stating that no privilege boundary was crossed. That sentence protects you from a common reporting error. Students sometimes describe passive discovery as if it were access. It is not access. Reading a public page is not the same as holding an account.

---

## Evidence Collection Tasks

Evidence in a passive scenario is the source material and your notes. Save the raw output of each command in a text file. Do not edit the raw output. Add a separate notes file for your interpretation.

Use a clear directory layout:

```text
evidence/
  01-registry-extract.txt
  02-cert-log-domains.txt
  03-web-cache-hits.txt
  notes.md
```

Purpose of this layout: keep observation separate from interpretation. A reviewer can open a raw file and verify your claim. If you only keep your conclusions, nobody can check your work.

Record the exact command used for each artifact. Include the date and the authorization reference. If you took a screenshot, store it with a descriptive name such as `dns-lab-resolver-answer.png`. Do not store screenshots of unrelated windows. Extra personal data in a screenshot creates a privacy problem.

Mark every output file as illustrative if you created it from a lab dataset rather than capturing a live run. Honesty about origin is part of evidence quality.

---

## Reporting Tasks

Write a one-page summary with these parts:

1. Engagement reference and authorization reference.
2. Sources used, listed by name.
3. Facts confirmed by two sources.
4. Facts supported by one source, listed as unverified leads.
5. Questions for the next phase.
6. A short statement that no active scan or exploit was run.

Keep the tone neutral. Say "the registration extract lists two name servers" rather than "the academy has poor security". The first sentence is a fact. The second is an unsupported judgement.

Include a short confidence table:

| Confidence | Meaning |
|---|---|
| High | Two independent lab sources agree |
| Medium | One source, and the item is plausible |
| Low | Single indirect reference or inferred naming pattern |

Peer-review your summary. Ask a classmate to pick one claim and find its source. If they cannot, rewrite the claim.

---

## Expected Observations

A correct submission shows a small set of host names with clear sourcing. You should see a few names in the certificate log export. You should see name servers in the registration extract. Some names will overlap. Overlap increases confidence.

You should not see a complete network map. Passive sources rarely reveal internal addresses. If your worksheet contains a full list of internal services, you have either been given the answer or used an out-of-scope source. Stop and check.

You should see at least one item you cannot confirm. That is normal. Real reconnaissance always contains uncertainty. A report that claims perfect certainty is usually a report where the student ignored conflicting data.

---

## Hints

Read the JSON export with `jq` before you read the web cache. Certificate names often point to subdomains that the public pages forgot to mention.

When a name appears twice, write down both sources. The duplicate is more valuable than the name itself because it raises confidence.

If a command returns nothing, check the URL and the resolver first. An empty result is not evidence that a record is missing.

Do not translate a name into an assumption. A host called `mail` suggests a mail service but does not prove the service is running or that it is vulnerable.

---

## Common Mistakes

Claiming a vulnerability from a name. A name is a lead. A vulnerability needs a tested mechanism and an observed result.

Using live public sources out of habit. Your browser autocomplete and search bar may reach the internet. Disable them or stay in the command line for this exercise.

Forgetting the authorization reference. A worksheet without it is not traceable to permission.

Copying personal data into notes. The fictional dataset should contain no real people. If you find something that looks real, report it and move on.

Treating a blank DNS answer as proof. The lab resolver may be misconfigured. Verify the resolver address before you interpret silence.

Rushing to the "interesting" part. The boring step of recording sources is what makes the report defensible.

---

## Cleanup Instructions

Passive work leaves few artifacts, but clean up anyway:

1. Close browser tabs that point to the local dataset server.
2. Delete temporary files you created outside your evidence folder.
3. Keep your evidence folder for grading. Do not delete it.
4. Restore the student VM snapshot if the instructor asks for a reset.
5. Confirm that your DNS resolver setting is unchanged if you modified it.
6. Do not publish the worksheet outside the course. It describes a fictional target, but it still names a lab scope.

```powershell
Get-ChildItem C:\labs\atr-2026-021\evidence | Select-Object Name,Length
```

Purpose: list evidence files on a Windows student machine. Privileges: none. Expected output is the five files listed above with their sizes. This output is illustrative.

---

## Discussion Questions

1. Why does passive collection normally come before active scanning? Give two reasons.
2. What is the difference between a fact and a hypothesis in your worksheet?
3. Which of your findings had the highest confidence, and why?
4. How would your method change if the authorization allowed public sources but not active scans?
5. What privacy risk arises when OSINT includes personal names?
6. Why is `.example` used instead of a real domain in a training lab?
7. If two sources disagree about a name server, what should you record?

---

## Further Learning Resources

- [[Introduction-to-Reconnaissance]] — defines the reconnaissance phase and its goals.
- [[Passive-vs-Active-Reconnaissance]] — compares the two approaches in detail.
- [[Open-Source-Intelligence]] — explains OSINT sources and process.
- [[Reconnaissance-Documentation]] — guidance on recording findings.
- `05-Linux-and-Ethical-Hacking-Tools/` — command-line basics for `curl` and text tools.
- `01-Networking-Fundamentals/` — DNS and HTTP background for the record types in this lab.

Do not read a solution note for this scenario. The beginner exercises are designed so that the reasoning stays with you.

---

## References

- [RFC 2606 — Reserved Top Level DNS Names](https://www.rfc-editor.org/rfc/rfc2606) — IETF. 1999. Accessed 2026-11-26.
- [RFC 1918 — Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918) — IETF. 1996. Accessed 2026-11-26.
- [NIST SP 800-115 — Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. 2008. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide — Information Gathering](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Current release. Accessed 2026-11-26.
- [Certificate Transparency](https://www.certificate-transparency.org/) — The Certificate Transparency Project. Accessed 2026-11-26.
- [curl Documentation](https://curl.se/docs/) — curl Project. Accessed 2026-11-26.
- [jq Manual](https://jqlang.github.io/jq/manual/) — jq Project. Accessed 2026-11-26.
