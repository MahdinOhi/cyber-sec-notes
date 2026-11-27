---
title: Risks Threats Vulnerabilities and Controls
module: Security Standards and Frameworks
category: CIS Controls
difficulty: Beginner
tags:
  - risk-management
  - threat-modeling
  - vulnerability
  - control-selection
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://csrc.nist.gov/pubs/sp/800/30/r1/final
  - https://www.cisecurity.org/controls
---

# Risks Threats Vulnerabilities and Controls

This note explains the vocabulary of risk and shows how that vocabulary guides the choice of CIS safeguards. It is written for a reader who has heard the words but has not yet used them in a risk register.

> [!info]+ Key idea
>
> A threat uses a vulnerability to harm an asset. Risk measures the chance and size of that harm. A control changes the chance or the size. CIS Controls are a prioritized set of controls chosen because they address common attack paths.

## Why the vocabulary matters

Security teams often argue because they use the same word differently. One person calls a missing patch a risk. Another calls it a vulnerability. A third calls the attacker a threat. The disagreement blocks work.

A shared vocabulary fixes this. It separates the actor, the weakness, the asset, and the outcome. Once separated, a team can ask precise questions. Which threat are we worried about? Which asset does it target? Which weakness makes it possible? Which control reduces it?

The CIS Controls use this logic implicitly. The Controls are prioritized because some weaknesses appear in many attacks and some controls stop many paths. Understanding the vocabulary explains why the order exists.

## Assets

An asset is anything of value that needs protection. In the CIS model, asset classes include enterprise assets and software.

Enterprise assets include end-user devices such as laptops and mobile phones, servers, network devices, and non-computing or Internet of Things devices. Cloud environments also hold assets. Software assets include operating systems and applications.

Data is a special asset. It flows between systems and often has value independent of the device that stores it. CIS Control 3 covers data directly. Control 1 and Control 2 cover the devices and software that hold or process data.

### Asset value

Not all assets have the same value. A public web server and a payroll database need different treatment. Value depends on confidentiality, integrity, and availability requirements.

- Confidentiality means that only authorized parties can read the data.
- Integrity means that the data is accurate and has not been changed without permission.
- Availability means that authorized users can access the asset when needed.

These three properties are often called the CIA triad. A control can protect one property while weakening another. Strong encryption can protect confidentiality but complicate recovery. A strict change process can protect integrity but slow emergency patches.

## Threats

A threat is a possible cause of harm. Threats can be people, software, or events.

- External attackers seek access for profit, espionage, or disruption.
- Insiders misuse legitimate access, either deliberately or by accident.
- Malware includes viruses, worms, ransomware, and malicious scripts.
- Supply chain threats enter through vendors, libraries, or service providers.
- Environmental events include fire, flood, and power loss.

Threat actors follow paths. A common path begins with a phishing message, continues with stolen credentials, and ends with unauthorized access to a server. Another path begins with an unpatched public service and ends with remote code execution.

The MITRE ATT&CK knowledge base describes adversary behavior in detail. It is a separate module in this vault. Use it to name behavior precisely. The CIS Controls do not require ATT&CK, but the two work well together. A team can map a safeguard to the tactics it disrupts.

> [!note]+ Threats are not the same as attackers
>
> A threat can be an event without an intelligent actor. A failed disk is a threat to availability. A phishing campaign is a threat with an actor.

## Vulnerabilities

A vulnerability is a weakness that a threat can exploit. Common examples include missing security updates, default credentials, weak configurations, and missing access checks.

Vulnerabilities exist in technology and in processes. A server with an old operating system has a technical vulnerability. A help desk that resets passwords without verifying identity has a process vulnerability. A user who clicks every link has a human vulnerability, although the better term is a behavior that increases risk.

Sources of vulnerability information include vendor advisories, the Common Vulnerabilities and Exposures list, national vulnerability databases, and security researchers. CIS Control 7 asks teams to monitor public and private sources for new information.

### The window of opportunity

Attackers exploit the gap between the appearance of a weakness and its remediation. This gap is often called the window of opportunity. A short window limits exposure.

The window has several phases.

1. A weakness exists in a product.
2. A fix or mitigation becomes known.
3. Attackers learn to exploit it.
4. The organization discovers that it is affected.
5. The organization tests and deploys a fix.

Automation compresses phases four and five. Accurate asset inventory compresses phase four. This is why Control 1 and Control 2 support Control 7. A team cannot patch what it does not know it owns.

## Risk

Risk is the possibility that a threat will exploit a vulnerability and harm an asset. Analysts often describe risk in terms of likelihood and impact.

Likelihood asks how probable the event is. Impact asks how large the loss would be. A risk with high likelihood and low impact may deserve less attention than a low-likelihood, high-impact risk. A mature program also considers urgency and regulatory consequences.

NIST SP 800-30 Revision 1 provides a formal risk assessment method. It is historical guidance in the sense that the publication dates from 2012, but it remains a widely cited source. Use official publications for exact procedures.

### A simple risk model

```mermaid
flowchart TD
  A["Threat actor"] --> B["Threat event"]
  C["Vulnerability"] --> B
  B --> D["Affected asset"]
  D --> E["Impact"]
  F["Existing controls"] --> B
  G["Control strength"] --> F
```

The diagram shows that controls act on the event. A strong control reduces the chance that the event reaches the asset. Inventory and configuration controls reduce the number of exploitable weaknesses. Monitoring controls shorten detection time. Recovery controls reduce impact after the event.

## Control selection

A team selects controls by matching them to risk. The process has several steps.

1. Identify assets and their value.
2. Identify threats that could affect them.
3. Find vulnerabilities that those threats can use.
4. Estimate likelihood and impact.
5. Choose controls that reduce either factor.
6. Record residual risk.
7. Verify that the controls work.

The CIS Controls simplify this process. They give a starting set of controls that address common threats. A team can adopt the starting set and then add controls for its own risks. This is the purpose of Implementation Groups.

### Prioritization

Prioritization asks which control to implement first. Useful questions include the following.

- How many assets does the control protect?
- How many attack paths does it break?
- How difficult is it to implement?
- What side effects does it create?
- Does it produce evidence that can be measured?

CIS applies a similar logic when ordering the Controls. Inventory comes first because it enables many later controls. Asset management is a prerequisite for software management, vulnerability management, and incident response.

## Mapping controls to threats

A useful exercise is to take one attack path and list the controls that interrupt it. The table uses a synthetic phishing-to-ransomware scenario.

| Stage of the attack | Relevant CIS Control | Role of the control |
|---|---|---|
| Attacker sends a message | 9: Email and Web Browser Protections | Filter and detect malicious mail |
| User opens a link | 14: Security Awareness and Skills Training | Reduce the chance of a click |
| Malicious code runs | 10: Malware Defenses | Block execution |
| Code spreads to other hosts | 13: Network Monitoring and Defense | Detect lateral movement |
| Data is stolen or encrypted | 3: Data Protection, 17: Incident Response | Limit loss and respond |
| Systems are restored | 11: Data Recovery | Recover trusted state |
| Lessons are learned | 18: Penetration Testing, 16: Application Software Security | Test and improve |

The table is analytical. It does not claim that one control fully covers a stage. Most stages need several safeguards.

## Practical risk-register example

The following Python script calculates a simple risk score from synthetic data. It sorts risks so a team can see which need attention first.

```python
#!/usr/bin/env python3
"""Prioritize a synthetic risk register by likelihood times impact."""
from typing import Dict, List

RISKS: List[Dict[str, object]] = [
    {"id": "R-01", "likelihood": 4, "impact": 5, "control": "Control 7"},
    {"id": "R-02", "likelihood": 2, "impact": 4, "control": "Control 11"},
    {"id": "R-03", "likelihood": 5, "impact": 2, "control": "Control 14"},
]

def score(risk):
    return int(risk["likelihood"]) * int(risk["impact"])

def prioritize(items):
    return sorted(items, key=score, reverse=True)

if __name__ == "__main__":
    for risk in prioritize(RISKS):
        print(f"{risk['id']} score={score(risk):2d} owner={risk['control']}")
```

Purpose. The script turns two subjective ratings into an ordered list. Prerequisites. Python 3.8 or newer. Dependencies. Standard library only. Installation. None. Explanation. Each risk has an identifier, a likelihood, and an impact. The product forms a score. Sorting descending places the largest score first. Execution. Save as `risk_sort.py` and run `python3 risk_sort.py`. Expected output. `R-01 score=20`, then `R-03 score=10`, then `R-02 score=8`. Error handling. The example assumes integer fields. A production version should validate ranges. Security considerations. Synthetic data only. No network calls. Limitations. Multiplying two numbers creates false precision. Real programs use qualitative scales and expert review. Validation. Change R-02 impact to 5 and confirm its score becomes 10. Code status: NOT_TESTED.

## Advanced considerations

Risk assessment is a human activity supported by tools. Automation helps collect data, but judgment decides what matters. Common advanced issues include the following.

- Common cause failure. Several controls may depend on the same identity system. If that system fails, all of them fail together.
- Control drift. A control that worked at deployment may stop working after a configuration change.
- Coverage gaps. A control may apply to servers but not to cloud workloads.
- Residual risk acceptance. Leaders may accept risk when the cost of a control exceeds the benefit. This decision should be recorded.
- Evidence quality. A screenshot proves a setting at one moment. Continuous monitoring proves a trend.

## Common mistakes

- Listing threats without assets.
- Calling every weakness a critical vulnerability.
- Choosing controls because a vendor recommends them.
- Ignoring the people and process parts of a control.
- Treating a risk score as an objective fact.

## Limitations

The risk model in this note is deliberately simple. It does not cover advanced topics such as threat modeling with STRIDE, attack trees, or quantitative loss modeling. It also does not replace an organization's formal risk method. The CIS Controls assume that a team has some risk process, and CIS RAM is one published option.

## Related notes

Read [[03-Security-Control-Fundamentals]] for control types. Read [[07-Implementation-Groups]] for prioritization. Read [[08-CIS-Controls-Assessment]] for measurement. Read [[15-Control-07-Continuous-Monitoring]] for vulnerability management and [[22-Control-14-Incident-Response]] for response.

## Working with risk in practice

### Turning a threat into a testable statement

A threat such as "attackers may steal data" is too broad to act on. A testable statement names the actor, the asset, the weakness, and the outcome. For example: an external actor uses a stolen employee credential to read a customer export from a cloud store because multi-factor authentication is not enforced.

That statement supports several actions. Control 5 reviews the account. Control 6 restricts the permission. Control 8 supplies the access log. Control 13 watches for unusual downloads. A risk register entry can link all of them.

A useful register field is the attack path. The path describes the sequence from initial access to impact. When a path is written down, a team can place controls at several points. When it is not, teams tend to pile controls at the perimeter.

### Qualitative versus numeric scoring

Risk registers often use a five-by-five grid. It is easy to use and easy to misunderstand. A score of 20 sounds precise but comes from two subjective judgments. The value lies in the conversation, not the arithmetic.

Qualitative scales work better for many organizations. Labels such as low, medium, high, and critical are supported by written definitions. A high risk might mean that a common threat can reach sensitive data with little effort. A critical risk might mean active exploitation is known.

A hybrid approach uses numeric scores for sorting and qualitative labels for decisions. The score orders the list. The label and narrative explain why. A report should never present the score alone.

### Residual risk and acceptance

After a control is implemented, risk remains. This residual risk must be stated. A common mistake is to record only the planned treatment and assume the risk disappeared.

Risk acceptance is a decision by an accountable owner. It should name the risk, the reason for acceptance, the compensating controls, and a review date. Acceptance without a review date is effectively permanent.

A synthetic example follows. A legacy lab device cannot support modern authentication. The owner accepts the risk because the device holds no sensitive data. Compensating controls place it on an isolated network and log all access. Review is scheduled in six months. This is a defensible decision. "We do not have time" is not.

### Control effectiveness versus control presence

Presence means a control exists. Effectiveness means it achieves the objective. A firewall is present if a rule set exists. It is effective if traffic is actually filtered as intended.

Assessment should test both. Presence is easy to check with a document or configuration export. Effectiveness needs a test. A synthetic test packet, a deliberate failed login, or a restore exercise provides evidence of behavior.

The distinction explains why a tool can report compliance while an incident still occurs. The tool checked presence. The attacker tested effectiveness.

### Linking risk to the CIS Controls

The Controls provide a ready-made treatment library. When a risk names a threat and a weakness, a team can ask which Controls interrupt that path. The answer is usually several.

The table shows a synthetic mapping.

| Risk theme | Primary Controls | Supporting Controls |
|---|---|---|
| Stolen credentials | 5, 6, 16 | 8, 13 |
| Unpatched public service | 7, 12 | 1, 2, 13 |
| Ransomware spread | 9, 10, 11 | 12, 13, 17 |
| Data leakage by insider | 3, 6 | 8, 13 |
| Provider breach | 15 | 3, 8, 17 |

The mapping is analytical. It helps a learner see structure. Official mapping documents should be used for authoritative alignment.

## References

- [NIST SP 800-30 Revision 1](https://csrc.nist.gov/pubs/sp/800/30/r1/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [NIST Glossary](https://csrc.nist.gov/glossary) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [CIS Controls](https://www.cisecurity.org/controls) — Center for Internet Security. Accessed 2026-11-27.
- [CIS RAM](https://learn.cisecurity.org/cis-ram-v2-2) — Center for Internet Security. Accessed 2026-11-27.
- [MITRE ATT&CK](https://attack.mitre.org/) — The MITRE Corporation. Accessed 2026-11-27.
