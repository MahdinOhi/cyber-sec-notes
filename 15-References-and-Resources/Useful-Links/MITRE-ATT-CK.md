---
title: MITRE ATT&CK
module: References and Resources
category: Useful Links
resource_type: knowledge-base
difficulty: intermediate
status: MAINTAINED
last_verified: 2026-11-27
tags:
  - attack
  - tactics
  - techniques
  - threat-intelligence
  - mitre
url: https://attack.mitre.org/
related_modules:
  - 03-Network-Security/
  - 08-Penetration-Testing/
  - 10-Malware-Analysis/
  - 12-Security-Standards-and-Frameworks/
  - 13-Security-Research-and-Case-Studies/
  - 15-References-and-Resources/
---

# MITRE ATT&CK

> [!info]+ Key idea
>
> MITRE ATT&CK is a free, globally accessible knowledge base of adversary tactics and techniques based on real world observations. It describes how an attacker behaves, not which code defect was used.

## 1. Purpose and Scope

MITRE ATT&CK is a curated knowledge base operated by The MITRE Corporation. The official site describes it as globally accessible and based on real world observations. The site states that it is used as a foundation for threat models and methodologies in the private sector, in government, and in the security product community. It also states that it is open and available at no charge.

The name is often written as ATT&CK, with an ampersand. It is not an acronym that expands to a phrase in current use. The resource is organised around a simple hierarchy. Tactics are the goals an adversary pursues. Techniques are the methods used to achieve those goals. Sub techniques add detail. Mitigations describe defensive measures. Data components and analytics describe what to collect and how to detect behaviour. Groups, software, and campaigns connect observed activity to real world actors.

The distinction from `[[MITRE-CWE]]` is important. CWE classifies weaknesses in code. ATT&CK classifies behaviour in an operation. A single technique such as phishing can lead to many different weaknesses being exploited after access is gained. A single weakness can be reached through many techniques. The two frameworks answer different questions.

> [!note]+ Version note
>
> This vault records MITRE ATT&CK version 20.1 as current. The official site provides a Version History page. Check it before quoting a version in a report.

## 2. Record

| Field | Value |
|---|---|
| Name | MITRE ATT&CK |
| Official URL | https://attack.mitre.org/ |
| Organization | The MITRE Corporation |
| Category | Organizations and Advisories |
| Purpose | Document adversary tactics and techniques from observed intrusions |
| Main features | Enterprise, Mobile, and ICS matrices, tactics, techniques, mitigations, detections, groups, software, campaigns, data and tools |
| Access requirements | Public website. No account for reading. |
| Free or paid status | Free. The official site states it is open and available at no charge. |
| API availability | Data and tools are published from the official site. A specific API endpoint was not verified for this note. |
| Practical use cases | Threat modelling, detection engineering, red team planning, purple team exercises |
| Limitations | Descriptive, not prescriptive. Coverage varies by platform. Not a severity or compliance framework. |
| Related vault modules | `03-Network-Security/`, `08-Penetration-Testing/`, `10-Malware-Analysis/`, `12-Security-Standards-and-Frameworks/` |
| Last verified | 2026-11-27 |

## 3. Main Features and Content

The verified home page showed three matrices. Enterprise covers traditional and cloud environments. Mobile covers handheld platforms. ICS covers industrial control systems. Each matrix arranges tactics in columns and techniques in rows. This layout is the most recognisable part of ATT&CK.

The tactic list observed on the verification date included Reconnaissance, Resource Development, Initial Access, Execution, Persistence, Privilege Escalation, Stealth, Defense Impairment, Credential Access, Discovery, Lateral Movement, Collection, Command and Control, Exfiltration, and Impact. The list shows that the framework evolves. A learner who memorised an older list will notice new entries. Always read the live matrix.

The technique pages are the core content. Each technique describes the behaviour, lists sub techniques, and explains the procedure. Many pages include Examples that link to reported campaigns. That makes the framework useful for evidence based study rather than abstract discussion.

The CTI section covers Groups, Software, and Campaigns. CTI stands for cyber threat intelligence. A group entry summarises reported activity and maps it to techniques. A software entry describes a tool or malware family. A campaign entry ties activity together in time. These sections support `10-Malware-Analysis/` and `13-Security-Research-and-Case-Studies/`.

The Defenses area covers Mitigations, Assets, Detection Strategies, Analytics, and Data Components. This is the part most useful to defenders. It answers what to collect and how to interpret it. The Resources area includes a Get Started guide, learn material, an advisory council, the ATT&CKcon event, data and tools, a frequently asked questions page, version history, updates, and legal and branding guidance.

The data and tools page was checked and returned HTTP 200. It is the correct starting point for structured data.

```mermaid
flowchart TD
  A["Pick an observed behaviour"] --> B["Find the tactic"]
  B --> C["Find the technique"]
  C --> D["Read procedure examples"]
  D --> E["Read mitigations and data components"]
  E --> F["Write a lab detection note"]
```

The diagram shows a study loop. Begin with behaviour, not with a technique name. That keeps the learner from collecting identifiers without understanding.

## 4. Why This Resource Is Useful

ATT&CK gives students a shared language for adversary behaviour. In `08-Penetration-Testing/`, a lab exercise can be mapped to tactics and techniques so that the learner sees the purpose of each step. In `03-Network-Security/`, a detection rule can be traced to a data component rather than to a vendor name.

The resource is also useful because it is evidence based. Each technique entry is tied to reporting. A learner can follow the references and practise source evaluation, which is one of the objectives in the learning plan for this module.

The free access model removes a barrier. The site states clearly that the knowledge base is open at no charge. That makes it suitable for a personal vault with no subscription.

## 5. Practical Use in Authorized Work

1. Open the Enterprise matrix and choose one tactic, for example Credential Access.
2. Select one technique and read the full description.
3. Read the sub techniques and note which ones apply to your lab platform.
4. Read the procedure examples and their references.
5. Read the mitigations and the suggested data components.
6. In your own isolated lab, design a detection idea on paper. Do not run intrusive tooling.
7. Record the technique identifier, the date, and the source page in a study note.
8. Link the note to `03-Network-Security/` or `12-Security-Standards-and-Frameworks/`.

In an authorized engagement, the same process supports coverage mapping for a blue team or scope planning for a red team. Written permission, a defined scope, and rules of engagement are required before any active exercise.

> [!warning]+ Authorized use only
>
> ATT&CK documents behaviour. It is not an instruction to attack systems. Use it to understand and defend, and to plan work only inside an authorized boundary.

## 6. Access Requirements and Cost

The website is public. No account is needed to read matrices, techniques, or groups. The site states that access is free. Structured data is published through the resources area. A learner who wants local copies should use the official downloads and respect the published legal and branding guidance.

Automated access should be gentle. The site is a documentation resource, not a high volume service. Cache pages locally for study and avoid repeated requests.

## 7. API Availability

Data and tools are published from the official resources page, which returned HTTP 200. This note does not claim a general public API endpoint because no single API endpoint was verified during the check. A learner should read the data and tools page to learn the current distribution method before writing code.

## 8. Limitations and Cautions

ATT&CK is a knowledge base, not a compliance standard. It does not tell an organization which controls are mandatory. It does not assign risk scores. Pair it with `[[CISA]]` for current exploitation evidence and with `[[FIRST]]` for scoring standards.

Coverage is uneven. Some platforms and emerging behaviours have thin documentation. A technique entry is a summary of public reporting, not a complete history of an adversary. Absence from the framework does not mean an activity never happened.

The framework changes. New tactics appeared in the matrix observed on 2026-11-27. Version history should be consulted before a report cites a specific release.

## 9. Reliability and Source Type

Primary source knowledge base maintained by MITRE with community input. Verification used a direct fetch of the official home page and the data and tools page. Both returned HTTP 200. The home page content, including the tactic list and free access statement, was read directly.

## 10. Related Vault Modules and Notes

- `03-Network-Security/` for detection and monitoring.
- `08-Penetration-Testing/` for authorized exercise planning.
- `10-Malware-Analysis/` for software entries.
- `12-Security-Standards-and-Frameworks/` for framework comparison.
- `13-Security-Research-and-Case-Studies/` for campaign analysis.
- `[[MITRE-CWE]]` for code level weaknesses.
- `[[CISA]]` for exploited vulnerability evidence.
- `[[FIRST]]` for CVSS and EPSS.

## 11. Verification Record

The exact URL `https://attack.mitre.org/` returned HTTP 200 on 2026-11-27. The page title was "MITRE ATT&CK". It displayed Enterprise, Mobile, and ICS matrices, a tactic list that included Stealth and Defense Impairment, and a statement that the resource is free. The data and tools page returned HTTP 200. Status is `MAINTAINED`.

## Worked Example

A learner wants to understand a reported intrusion. The public report says that an attacker gained access through a stolen account and then moved to other systems. The learner opens the ATT&CK matrix and finds the tactic named Valid Accounts under Initial Access. The technique page describes the use of legitimate credentials. That matches the report.

The learner then looks for the next step. The report mentions remote service use on internal hosts. The learner finds a Lateral Movement technique and reads the procedure examples. Each example links to a report. The learner follows one linked report and compares it with the original. That is source evaluation in practice.

For defence, the learner opens the mitigations and data components. The question is not which tool to buy. The question is what evidence would reveal the behaviour. The learner writes a short detection idea: compare authentication events with unusual remote service connections. The idea is recorded in `03-Network-Security/` with the technique identifier and the date.

The final note states clearly that ATT&CK described behaviour. It did not prove that the attacker used a specific tool, and it did not assign severity. Those statements belong to other sources.

A second example uses the CTI section. The learner opens a group entry and reads the mapped techniques. The learner checks one technique against a campaign entry. This shows how the framework connects actors, software, and behaviour without claiming that one actor always uses one method.

## Comparison with Related Resources

| Resource | Source type | Best for | Limitation |
|---|---|---|---|
| ATT&CK | Behaviour knowledge base | Tactics and techniques | Not a compliance framework |
| `[[MITRE-CWE]]` | Weakness taxonomy | Root cause in code | Not adversary behaviour |
| `[[CISA]]` | Government advisory | Current exploited vulnerabilities | Not behaviour mapping |
| `[[FIRST]]` | Standards body | Severity scoring | Not detection guidance |

The table separates what was exploited from how it was used. A single incident needs both views to be understood.

## Common Mistakes and Misconceptions

1. Treating the matrix as a checklist to complete. An adversary does not use every tactic. The matrix is a map, not a script.
2. Assuming a group always uses the same technique. ATT&CK records observed behaviour. It does not predict every operation.
3. Confusing a data component with a log source. A data component describes a type of information. A log source is where an organization collects it.
4. Ignoring version history. New tactics appeared in the observed matrix. A note should name the version or the check date.

## Practice Exercises

1. Choose one technique from the Initial Access tactic. Write a plain English description without copying the page.
2. Find one mitigation and one data component for that technique. Explain how they relate.
3. Compare one group entry with one software entry. State what kind of claim each makes.
4. Map a CTF lab step to a technique. Explain why the mapping is approximate.

## Maintenance Checklist

- Check version history before quoting a release number.
- Re-read the matrix when new tactics appear.
- Record the technique identifier and the verification date in study notes.
- Use the official data and tools page for structured data.
- Keep behaviour notes separate from weakness notes.

## References

- [MITRE ATT&CK home page](https://attack.mitre.org/) — The MITRE Corporation. Accessed 2026-11-27.
- [ATT&CK data and tools](https://attack.mitre.org/resources/attack-data-and-tools/) — The MITRE Corporation. Accessed 2026-11-27.
- [MITRE CWE home page](https://cwe.mitre.org/) — The MITRE Corporation, framework comparison. Accessed 2026-11-27.
