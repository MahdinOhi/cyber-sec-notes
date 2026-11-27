---
title: CIS Control 14 — Security Awareness and Skills Training
module: Security Standards and Frameworks
category: CIS Controls
difficulty: Beginner
tags:
  - cis-control-14
  - security-awareness
  - training
  - skills
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.cisecurity.org/controls/cis-controls-list
  - https://www.cisecurity.org/controls/v8-1
---

# CIS Control 14: Security Awareness and Skills Training

> [!info]+ Key idea
>
> CIS Control 14 asks an organization to establish and maintain a security awareness program that influences behavior and builds skills, so the workforce reduces cybersecurity risk.

> [!note]+ Naming note
>
> The file name uses the earlier label "Incident Response." In v8.1, Control 14 is Security Awareness and Skills Training. Incident Response Management is official Control 17 and is covered in [[25-Control-17-Application-Security]].

## Purpose and scope

The official description of Control 14 asks the organization to establish and maintain a security awareness program to influence behavior among the workforce. The goal is a security-conscious and properly skilled workforce that reduces risk.

The Control has two halves. Awareness changes behavior. Skills training builds capability. Awareness alone tells people what not to do. Skills training teaches people how to do the right thing, such as reporting a suspicious message or handling sensitive data.

Version 8 emphasizes skills more than earlier versions. This reflects a shift away from annual checkbox training toward role-based learning.

## Threat scenarios

1. An employee clicks a phishing link because training was a slide deck two years ago.
2. A developer stores a secret in source code because nobody taught a safe alternative.
3. A manager forwards sensitive data to a personal account to work from home.
4. A new hire never receives training and fails to report a suspicious message.
5. An administrator reuses a personal password for a production account.

Technical controls reduce these risks, but people remain part of the attack surface. Control 14 addresses that part directly.

## Program components

| Component | Purpose | Example |
|---|---|---|
| Policy | State expectations | Acceptable use policy |
| Onboarding | Train new staff | First-week module |
| Continuous awareness | Reinforce behavior | Monthly short lessons |
| Role-based training | Build job skills | Secure coding for developers |
| Simulations | Practice recognition | Authorized phishing exercise |
| Reporting | Make reporting easy | Report button and mailbox |
| Measurement | Track outcomes | Report rates and click rates |

A program that only runs annual training misses most of these components.

```mermaid
flowchart TD
  A["Define audience and roles"] --> B["Set behavioral objectives"]
  B --> C["Deliver training"]
  C --> D["Run safe simulations"]
  D --> E["Measure results"]
  E --> F{"Objectives met?"}
  F -->|"no"| G["Adjust content"]
  F -->|"yes"| H["Record evidence"]
  G --> C
  H --> I["Repeat on schedule"]
```

The loop shows that training is iterative. One lesson does not change behavior permanently.

## Technical requirements

The official safeguards group into themes. The table describes them in original words.

| Theme | Requirement in original words | Typical evidence |
|---|---|---|
| Establish | Maintain a security awareness program | Approved program document |
| Update | Update content as threats change | Revision history |
| Onboard | Train new workforce members | Completion records |
| Educate | Train on key threat topics | Course records |
| Role train | Provide role-based skills training | Role curriculum |
| Simulate | Conduct safe simulations | Exercise report |
| Measure | Track program effectiveness | Metrics dashboard |
| Report | Provide a reporting channel | Report logs |

The official document supplies numeric identifiers. This note does not reproduce them.

### Key topics

Awareness content usually covers the following.

- Phishing and social engineering.
- Password and authentication hygiene.
- Data handling and classification.
- Use of approved tools and cloud services.
- Physical security and tailgating.
- Incident reporting.
- Safe use of email and web from Control 9.

Role-based training adds topics such as secure coding, safe administration, and incident handling.

## Implementation steps

1. Identify audiences and roles.
2. Define behavioral objectives for each audience.
3. Build a short onboarding module.
4. Schedule continuous awareness activities.
5. Create role-based curricula.
6. Establish a reporting channel.
7. Run authorized simulations with a support plan.
8. Measure results and adjust content.
9. Record completion and provide evidence to auditors.
10. Review the program annually.

Step 7 needs governance. A simulation without approval can damage trust. Define scope, notify support staff, and provide immediate help to anyone who falls for a simulation.

> [!important]+ No blame culture
>
> The goal is learning and faster reporting, not punishment. A blame culture causes employees to hide mistakes, which makes incidents worse.

## Tools

| Tool category | Example | Role |
|---|---|---|
| Learning platform | LMS | Deliver and track courses |
| Phishing simulation | Approved platform | Run authorized exercises |
| Reporting button | Mail client add-in | Collect user reports |
| Intranet content | Internal site | Reference material |
| Metrics dashboard | Reporting tool | Track outcomes |

## Linux implementation

No system command can deliver awareness. The practical work is data analysis of synthetic training records. The following Python script identifies staff who have not completed required training.

```python
#!/usr/bin/env python3
"""Find synthetic training completion gaps by role."""
from typing import Dict, List

RECORDS: List[Dict[str, object]] = [
    {"user": "alice", "role": "operator", "completed": True},
    {"user": "bob", "role": "operator", "completed": False},
    {"user": "carol", "role": "developer", "completed": True},
]

REQUIRED = {"operator", "developer", "admin"}

def gaps(records):
    missing = {role: [] for role in REQUIRED}
    for record in records:
        if not record["completed"]:
            missing.setdefault(str(record["role"]), []).append(str(record["user"]))
    return {role: users for role, users in missing.items() if users}

if __name__ == "__main__":
    for role, users in gaps(RECORDS).items():
        print(f"{role}: {', '.join(users)}")
```

Purpose. The script produces a synthetic gap list for follow-up. Prerequisites. Python 3.8 or newer. Dependencies. Standard library only. Installation. None. Explanation. `REQUIRED` names roles with a training obligation. `gaps` collects users whose `completed` flag is false. Execution. Save as `training_gaps.py` and run `python3 training_gaps.py`. Expected output. `operator: bob`. Error handling. The example assumes well-formed records. Security considerations. Use synthetic names. Real training records are personal data. Limitations. The script does not measure behavior change. Completion is a weak proxy for learning. Validation. Add a second incomplete developer and confirm both names appear. Code status: NOT_TESTED.

## Windows implementation

PowerShell can read a synthetic CSV of completion records.

```powershell
# Summarize synthetic training completion records.
$rows = Import-Csv -Path .\training.csv
$rows | Group-Object role, completed |
  Select-Object Name, Count |
  Format-Table -AutoSize
```

Use a synthetic CSV in a lab. Do not store real personal training data in a public folder.

## Cloud implementation

Cloud learning platforms can enforce assignment by group. A synthetic assignment record follows.

```json
{
  "course": "phishing-basics",
  "audience": "all-staff",
  "frequency": "annual",
  "role_override": {"developers": "secure-coding"},
  "completion_target": 0.95,
  "owner": "security-awareness-team"
}
```

Use real platform settings for production.

## Verification and monitoring

Verification asks whether people can apply what they learned. Completion rates show attendance, not behavior. Better signals include the rate of user-reported phishing and the time to report.

Monitoring should track four metrics.

1. Completion rate by role.
2. Report rate for suspicious messages.
3. Simulation click rate.
4. Time from receipt to report.

A falling click rate is useful. A rising report rate may be even better because it means people are engaging.

## Common mistakes

- Treating annual training as the whole program.
- Using fear-based content that causes disengagement.
- Running simulations without approval.
- Ignoring role-specific skills.
- Measuring only completion.

## Limitations

Training cannot compensate for poor technical controls. A well-trained user can still be fooled by a convincing message. Control 9 filters exposure, and Control 17 handles incidents.

## Related controls

Control 9 provides email and browser defenses. Control 13 monitors behavior. Control 16 trains developers in secure practices. Control 17 defines reporting and response.

Read [[17-Control-09-Email-Protection]], [[25-Control-17-Application-Security]], and [[26-Control-18-Security-Awareness-Training]] in this domain.

## Advanced awareness program design

### Behavioral objectives

A training program should state what people will do differently. "Understand phishing" is not behavioral. "Report a suspicious message within ten minutes using the report button" is behavioral.

Behavioral objectives make measurement possible. A click rate and a report rate can be tracked. Completion rate cannot show behavior change.

### Audience segmentation

Different roles need different content. All staff need reporting basics. Developers need secure coding. Administrators need safe elevation practices. Finance staff need payment fraud awareness.

Segmentation avoids wasting time. A developer does not need a basic password lesson if the organization requires a stronger course. A new hire needs the basics.

### Simulation governance

A simulation needs a plan.

1. Define the audience and scenario.
2. Obtain approval from program owners.
3. Notify support and incident staff.
4. Set a stop condition.
5. Run the exercise.
6. Provide immediate help to anyone who needs it.
7. Report results without naming individuals for punishment.

The sixth step matters. A person who fails a simulation may feel embarrassed. A supportive response builds trust and improves reporting.

### Metrics that matter

Useful metrics include the following.

- Percentage of reported messages that are truly suspicious.
- Median time to first report.
- Click rate in authorized simulations.
- Completion rate by role.
- Number of policy exceptions requested after training.

A low report rate can mean disengagement or a lack of reporting channel. Investigate before drawing conclusions.

### Sustaining the program

Awareness decays. A single annual module does not last. Short, frequent messages work better. Real examples from the organization, with details removed, are more memorable than generic content.

## References

- [The 18 CIS Critical Security Controls](https://www.cisecurity.org/controls/cis-controls-list) — Center for Internet Security. Accessed 2026-11-27.
- [CIS Controls Version 8.1](https://www.cisecurity.org/controls/v8-1) — Center for Internet Security. Accessed 2026-11-27.
- [CISA Security Awareness guidance](https://www.cisa.gov/resources-tools/resources/security-awareness) — Cybersecurity and Infrastructure Security Agency. Accessed 2026-11-27.
- [NIST SP 800-50](https://csrc.nist.gov/pubs/sp/800/50/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [Python csv documentation](https://docs.python.org/3/library/csv.html) — Python Software Foundation. Accessed 2026-11-27.
