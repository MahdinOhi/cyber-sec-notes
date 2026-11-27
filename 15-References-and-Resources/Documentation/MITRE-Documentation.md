---
title: MITRE Documentation
module: References and Resources
category: Standards Documentation
resource_type: official-documentation
difficulty: Beginner to Intermediate
status: ACTIVE
last_verified: 2026-11-27
tags:
  - references
  - official-documentation
  - mitre
  - attack
  - cwe
  - threat-intelligence
url: https://attack.mitre.org/
related_modules:
  - "08-Penetration-Testing"
  - "09-Digital-Forensics"
  - "10-Malware-Analysis"
  - "12-Security-Standards-and-Frameworks"
  - "13-Security-Research-and-Case-Studies"
  - "15-References-and-Resources"
---

# MITRE Documentation

> [!info]+ Key idea
>
> MITRE publishes the ATT&CK knowledge base of adversary behaviour and the CWE catalogue of software weaknesses. This note explains how to navigate both sources and how to connect them to detection, testing, and vulnerability study.

> [!important]+ Knowledge base, not a law
>
> ATT&CK describes what adversaries do. CWE describes how software fails. Neither tells you that a specific control is mandatory. Their value is a shared vocabulary that lets teams discuss behaviour precisely.

## Introduction

MITRE is a nonprofit organization that operates federally funded research and development centers. In cybersecurity, its best-known public resources are MITRE ATT&CK, MITRE CWE, the CVE Program, and CAPEC. These resources are used in threat intelligence, detection engineering, penetration testing, vulnerability management, and security education.

MITRE ATT&CK is a curated knowledge base of adversary tactics and techniques. A tactic is the goal of a step, such as gaining initial access. A technique is the method used to reach that goal. A sub-technique adds a more specific method. A procedure is a real-world example of a technique being used. This structure lets an analyst describe an intrusion in a standard way.

MITRE CWE is a catalogue of software and hardware weaknesses. A weakness is a flaw that can lead to a vulnerability. For example, an unchecked input length is a weakness, while a specific exploitable flaw in a specific product is a vulnerability. Keeping those two ideas separate is essential.

## Reference record

| Field | Value |
|---|---|
| Official organization | MITRE and the MITRE ATT&CK and CWE programmes |
| Documentation name | MITRE ATT&CK, MITRE CWE, CVE Program, CAPEC |
| Official URL | https://attack.mitre.org/ |
| Purpose | Provide public, structured knowledge about adversary behaviour and software weaknesses |
| Main sections | ATT&CK matrices, tactics, techniques, sub-techniques, groups, software, campaigns, mitigations; CWE views and categories; CVE records |
| Important technical topics | Initial access, execution, persistence, lateral movement, exfiltration, detection, weakness taxonomy, vulnerability classification |
| Version information | ATT&CK uses version numbers; the vault records v20.1 as current; CWE uses release dates and versions |
| Target audience | Threat analysts, detection engineers, penetration testers, vulnerability analysts, students |
| Recommended starting point | Open the ATT&CK Enterprise matrix, choose one tactic, then read one technique page in full |
| Related vault modules | `08-Penetration-Testing`, `09-Digital-Forensics`, `10-Malware-Analysis`, `12-Security-Standards-and-Frameworks`, `13-Security-Research-and-Case-Studies`, `15-References-and-Resources` |
| Known limitations | Large and detailed; version changes move identifiers; not a control framework |
| Last verified | 2026-11-27 |

## MITRE ATT&CK

### Structure

ATT&CK is organized into matrices. The Enterprise matrix covers traditional corporate systems and cloud. The Mobile matrix covers mobile platforms. The Industrial Control Systems matrix covers operational technology. Each matrix lists tactics across the top and techniques underneath.

The tactic names are short and memorable. Reconnaissance, Resource Development, Initial Access, Execution, Persistence, Privilege Escalation, Defense Evasion, Credential Access, Discovery, Lateral Movement, Collection, Command and Control, Exfiltration, and Impact appear in the Enterprise matrix. A learner does not need to memorize all of them. Reading one intrusion report and mapping each step to a tactic is a better exercise.

A technique page contains an identifier, a name, a description, sub-techniques, procedures, mitigations, detection guidance, and references. The identifier format uses `T` followed by digits for techniques and a dotted suffix for sub-techniques. Identifiers can change between versions, so cite the version as well as the identifier.

The pages for groups, software, and campaigns connect techniques to real actors and tools. This is where threat intelligence work happens. An analyst who reads a report about an intrusion can look up the named group and see the techniques MITRE associates with it.

### Version information

The vault records MITRE ATT&CK v20.1 as current. The version-specific address `https://attack.mitre.org/versions/v20/` was fetched successfully on 2026-11-27, and the general site `https://attack.mitre.org/` was also reached. A learner should always note the version used when writing a mapping, because technique identifiers and contents can change.

> [!note]+ Navigator
>
> The ATT&CK Navigator is a web tool for building visual layers over the matrices. It is useful for coverage exercises: mark which techniques your lab can detect, then review the gaps. It is an official MITRE tool linked from the ATT&CK site.

## MITRE CWE

CWE at `https://cwe.mitre.org/` was fetched successfully on 2026-11-27. It provides a hierarchy of weakness types. A CWE entry has an identifier, a name, a description, relationships to other weaknesses, applicable platforms, consequences, and examples.

The hierarchy matters. A broad class such as Improper Input Validation contains more specific weaknesses. A learner can start from a broad class and drill down, or start from a known weakness and find its parent. The views section offers alternate groupings, such as a view organized by architectural concept.

CWE is closely related to the CVE Program. A CVE record names a specific vulnerability in a specific product. The CWE field in a CVE record places that vulnerability in a weakness class. This connection lets an analyst move from one incident to a pattern. If several CVEs share a CWE, the organization has a repeated development problem, not just several isolated bugs.

CAPEC, the Common Attack Pattern Enumeration and Classification, describes attack patterns. Where CWE describes a weakness, CAPEC describes how an attacker might exploit a class of weakness. CAPEC is useful for testers who need structured attack ideas.

## Important technical topics

### Tactics and techniques

ATT&CK tactics answer the question "why did the attacker do this step?" Techniques answer "how did they do it?" This separation is the core of the framework. A single tool can appear in many techniques because the same tool supports many goals. A single tactic can be reached by many techniques.

A learner in `08-Penetration-Testing` should use ATT&CK to describe the steps of an authorized test. This does not turn a lab into a real attack. It gives the learner a precise vocabulary for the report.

### Detection and mitigation

Each ATT&CK technique includes detection ideas and mitigation guidance. Detection guidance describes what data sources can reveal the technique, such as process creation logs, network flows, or authentication events. This connects directly to `09-Digital-Forensics` and log analysis work.

Mitigation guidance describes defensive measures. A learner in `12-Security-Standards-and-Frameworks` should compare ATT&CK mitigations with the controls in `[[CIS-Documentation]]` and `[[NIST-Publications]]`. ATT&CK is behaviour driven. The other frameworks are control driven. Combining them gives both a threat view and a defensive view.

### Weakness taxonomy

CWE teaches precision about software failure. A beginner often says "the application has a bug". CWE encourages a more exact statement: the application mishandles a particular kind of input in a particular context. That precision improves code review and reporting.

### Threat intelligence structure

ATT&CK groups and software entries show how analysts organize reports. A learner in `13-Security-Research-and-Case-Studies` can use the structure as a template for reading an incident report. Identify the steps, map them to tactics, and note which techniques are observed rather than assumed.

## Navigating the documentation

The following diagram shows a route from an observation to a structured mapping.

```mermaid
flowchart TD
  A["Observe an event or read a report"] --> B["Identify the tactic"]
  B --> C["Find candidate techniques"]
  C --> D["Open the technique page"]
  D --> E["Check sub-techniques and procedures"]
  E --> F["Review detection guidance"]
  F --> G["Record the version and technique ID"]
  G --> H["Map to a vault module"]
```

The final two steps are often skipped by beginners. Recording the version matters because identifiers move. Mapping to a module gives the work a purpose. A technique observed in a lab log belongs in forensic notes. A technique used in an authorized test belongs in penetration testing notes.

A practical navigation sequence starts with the Enterprise matrix. Choose Initial Access. Read the technique list. Open one technique, such as a phishing-related technique, and read the full page including detection and references. Then search CWE for a weakness connected to the same scenario.

```text
https://attack.mitre.org/
https://attack.mitre.org/versions/v20/
https://cwe.mitre.org/
```

## Important pages for practical implementation

| Page | What it gives you | When to use it |
|---|---|---|
| `https://attack.mitre.org/` | Matrices and navigation entry point | Starting any ATT&CK task |
| Enterprise matrix | Tactics and techniques for corporate and cloud systems | Mapping an intrusion or a lab exercise |
| Technique pages | Identifiers, procedures, mitigations, detection | Reading one behaviour in depth |
| Groups and software pages | Actor and tool associations | Threat intelligence study |
| ATT&CK Navigator | Visual coverage layers | Gap analysis exercises |
| `https://cwe.mitre.org/` | Weakness hierarchy and views | Classifying a code flaw |
| CVE Program pages | Specific vulnerability records | Connecting a product flaw to a weakness class |

## Practical example

A learner analysing a local authentication log might see repeated failed sign-ins followed by a successful sign-in from a new address. That pattern suggests a credential access technique. Open the ATT&CK Enterprise matrix, navigate to Credential Access, and find the matching technique. Read the detection guidance and note the data sources it recommends. Compare those sources with the logs available in the lab.

```text
1. Describe the observation in one sentence
2. Choose the tactic
3. Select a technique and record its ID
4. Read detection guidance
5. Note which recommended data sources exist in the lab
```

The output is a short mapping with a version and an identifier. This is not fabricated command output. It is a documentation workflow whose result depends on your own lab.

## Target audience and prerequisites

ATT&CK suits learners who know basic system and network concepts. CWE suits learners who have seen a simple code vulnerability. A complete beginner should start with `02-System-Security` and `07-Web-Security` material before attempting a full matrix exercise. Detection engineers and analysts benefit most from the detection guidance. Developers benefit most from CWE.

## Reliability and limitations

MITRE documentation is a curated primary source for its own frameworks. It does not claim to be complete. Not every real behaviour has a technique entry, and not every technique has a known procedure. Version changes can rename or retire identifiers. A mapping written against an older version may not match the current site.

ATT&CK is not a compliance framework. Passing a control assessment does not mean all ATT&CK techniques are covered. CWE is not a vulnerability database. It classifies weaknesses without naming affected products. Use the CVE Program pages for product-specific records.

## Recommended starting point

Open the ATT&CK Enterprise matrix and read the tactic names in order. Then read one technique page from Initial Access and one from Credential Access. Note the identifiers and the version. Next open CWE and search for a weakness you already understand, such as a buffer-related or input-validation weakness. Compare the level of detail. This exercise teaches the difference between behaviour knowledge and weakness knowledge.

## Related vault notes

- [[CIS-Documentation]] — control guidance that complements behaviour mapping.
- [[NIST-Publications]] — formal risk and incident response guidance.
- [[00-Documentation-Index]] — the entry point for this folder.

Use path text for modules outside this domain. Write `08-Penetration-Testing/` as a folder reference rather than an Obsidian wiki link.

## Reading an ATT&CK technique page

A technique page is denser than a matrix view. It begins with an identifier and a name. The description states the behaviour in general terms. Sub-techniques list more specific variants. Procedures give observed examples, often linked to a group or a reported campaign. Mitigations describe defensive actions. Detection guidance lists data sources and analytic ideas. References point to primary reporting.

A learner should read the page in that order and ask one question at each step. What is the general behaviour? Which variant matches what I observed? Is there a reported example that looks similar? Which data sources would reveal it? Which mitigations would reduce it? This turns a long page into a structured analysis.

The distinction between observed and possible is important. A procedure entry describes something reported by a source. It does not mean every actor uses that method, and it does not mean the technique is only used in that way. Detection guidance is a starting point, not a guaranteed rule. A local log may not contain the recommended data source.

Version context belongs in every mapping. Record the ATT&CK version and the technique identifier together. If a mapping is moved to a newer version, check whether the identifier still exists and whether the sub-techniques changed. This is the same discipline used with RFC numbers in `[[RFC-Index]]`.

## Common mistakes in ATT&CK mapping

The first mistake is mapping a whole incident to one tactic. An intrusion usually contains many steps. A phishing message may lead to execution, persistence, discovery, and exfiltration. Each step deserves its own mapping. A single label loses the sequence that makes the incident understandable.

The second mistake is confusing a tool with a technique. A legitimate administrative tool may support several techniques. The technique describes the goal and method, not the name of the program. Map the behaviour, then note the tool as a procedure detail.

The third mistake is ignoring sub-techniques. A broad technique can cover very different behaviours. Two incidents that share a technique may have little in common at the sub-technique level. A report that stops at the parent level is less useful than one that drills down.

The fourth mistake is treating ATT&CK as a compliance framework. There is no certificate for covering every technique. Coverage exercises are useful because they reveal gaps in visibility, but they are not audits. Combine the result with control guidance from `[[CIS-Documentation]]` and risk guidance from `[[NIST-Publications]]`.

The fifth mistake is mixing up the neighbouring MITRE resources. CWE classifies weaknesses in code. CVE names specific vulnerabilities in products. CAPEC describes attack patterns. ATT&CK describes adversary behaviour. A learner who keeps those four purposes separate will find threat and vulnerability material much easier to navigate.

## Questions learners ask

Is ATT&CK a list of attacks to run in a lab? No. It is a knowledge base of adversary behaviour. It supports defensive analysis, threat intelligence, and structured reporting. Penetration testers use it to describe their authorized work, not to choose targets.

Do I need to memorize every technique? No. Learn the tactics and a few techniques in each. Then practise looking up the rest when a report or a lab requires it. The purpose of the framework is shared vocabulary, not memorization.

What is the difference between CWE and CVE? CWE names a kind of weakness in software. CVE names a specific vulnerability in a specific product. One weakness class can contain many product vulnerabilities. Use CWE to understand a development pattern and CVE to track an affected product.

How current is the version information in this note? The vault records ATT&CK v20.1 as current as of 2026-11-27. The version-specific page was fetched on that date. Check the site again before using identifiers in a new report, because version changes can move technique entries.

## References

- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE. Accessed 2026-11-27.
- [MITRE ATT&CK v20](https://attack.mitre.org/versions/v20/) — MITRE. Accessed 2026-11-27.
- [MITRE CWE](https://cwe.mitre.org/) — MITRE. Accessed 2026-11-27.
