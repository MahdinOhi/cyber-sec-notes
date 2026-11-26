---
title: Red Team vs Blue Team vs Purple Team
aliases:
  - Red Blue Purple Teams
  - Team Colors in Security
tags:
  - penetration-testing
  - methodology
  - fundamentals
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Methodology
difficulty: beginner
---

# Red Team vs Blue Team vs Purple Team

> [!info]+ Key idea
>
> Red teams simulate attackers, blue teams defend and detect, and purple teams combine both to improve detection and response. These colors describe organizational roles, not test knowledge or position. Understanding them clarifies the goal of an engagement.

> [!warning]+ Authorization boundary
>
> Red team work must be authorized and bounded by rules of engagement. Blue team activities occur inside the organization's own systems. Purple team exercises need a written plan and a safe scope. Do not conduct adversarial activity against systems you do not own.

---

## 1. Definition

The team color model comes from military exercises. It describes roles in a security exercise.

A red team simulates the attacker. Its job is to reach objectives using realistic tactics, techniques, and procedures (TTPs, the patterns of behavior attackers use). A red team is measured by whether it reaches the objective and whether it is detected.

A blue team is the defensive side. Its job is to monitor, detect, investigate, and respond. A blue team is measured by how quickly and accurately it detects and contains the red team.

A purple team is not a separate permanent team in most organizations. It is a collaborative exercise where red and blue teams work together. The red team executes specific techniques and the blue team checks whether alerts fire. The goal is improvement, not competition.

> [!note]+ Color is a role, not a box model
>
> Do not confuse team color with [[Black-Box-Testing]], [[White-Box-Testing]], or [[Gray-Box-Testing]]. A red team can operate with any level of knowledge. Color describes who is attacking and defending; the box model describes what the tester knows.

---

## 2. Why the model exists

The model exists to make security testing realistic and measurable. A traditional penetration test produces a list of findings. A red team exercise asks a different question: can a coordinated attacker reach a business objective, and will defenders notice?

The blue team concept ensures that detection is tested, not just prevention. Many organizations have security tools but do not know whether those tools generate useful alerts. A blue team exercise answers that.

The purple team concept fixes a common problem. In a competitive red versus blue exercise, the red team may win and the blue team may learn little. In a purple exercise, the tester explains each action and the defender tunes detection. Both sides improve.

---

## 3. Comparison

| Dimension | Red team | Blue team | Purple team |
|---|---|---|---|
| Primary role | Attack simulation | Defense and detection | Collaboration and improvement |
| Main goal | Reach objectives | Detect and respond | Improve detection coverage |
| Typical output | Attack path and findings | Alerts and incident reports | Detection gaps and tuned rules |
| Success measure | Objective reached | Time to detect and contain | Number of gaps closed |
| Knowledge | Varies | Internal knowledge | Shared knowledge |
| Scope | Written objectives | Own environment | Agreed techniques |

The table shows that each color has a different purpose. A mature organization uses all three over time.

---

## 4. Inputs, outputs, and process

Red team inputs: objectives, rules of engagement, a starting position, and a scope.
Red team outputs: attack narrative, evidence, and objective result.

Blue team inputs: logs, alerts, and incident procedures.
Blue team outputs: detection reports and response notes.

Purple team inputs: a technique list, such as MITRE ATT&CK techniques, and both teams.
Purple team outputs: validated alerts, new detection rules, and a gap list.

```mermaid
flowchart TD
  A["Organizational objective"] --> B["Red team plans attack path"]
  B --> C["Red team executes within scope"]
  C --> D["Blue team monitors and responds"]
  D --> E["Purple team reviews each step"]
  E --> F["Detection gap identified"]
  F --> G["Detection rule improved"]
  G --> C
```

The diagram shows a loop. Improved detection is tested again by the red team. This is the core value of purple teaming.

Decision points include which objectives matter, which techniques are in scope, how much the blue team knows in advance, and how results are shared.

---

## 5. Depth level 1: fundamentals

A beginner can model the roles with a simple lab.

Set up one vulnerable virtual machine and one testing machine on an internal network. Assign roles:

- Red role: the tester enumerates and exploits the lab machine.
- Blue role: the tester reviews logs from the lab machine and tries to identify the red actions.
- Purple role: the tester compares the red actions with the blue evidence and notes gaps.

This single-person exercise teaches all three perspectives. It requires no real organization and no third-party systems.

A simple log review command on a lab Linux machine:

```bash
# Purpose: view recent authentication events in the lab.
sudo tail -n 20 /var/log/auth.log
```

Expected output: recent login events with timestamps and users. Interpretation: red team actions should appear here. Common errors: the file name differs on some distributions. Limitation: not all actions are logged. Defensive relevance: logs are the blue team's main evidence source.

---

## 6. Depth level 2: core theory

Several ideas support the model.

Attack objectives. A red team works toward a specific goal, such as reaching a file server. This differs from a finding-based test, which aims to discover as many weaknesses as possible.

Tactics, techniques, and procedures. MITRE ATT&CK organizes attacker behavior into tactics (goals such as initial access) and techniques (methods). A purple team uses this structure to plan exercises.

Detection coverage. The set of techniques an organization can detect. Purple teaming measures this coverage directly.

Assume breach. A red team often starts with an internal position, assuming the perimeter has already been crossed. This tests internal detection and segmentation. See [[Internal-vs-External-Penetration-Testing]].

Feedback loop. Improvement comes from repeating exercises. A single exercise gives a snapshot; regular exercises show progress.

---

## 7. Depth level 3: technical internals

Red team internals include attack path planning. A tester chains small steps: initial access, execution, persistence, privilege escalation, and lateral movement. Each step maps to MITRE ATT&CK techniques. The tester selects steps that are likely to succeed and that test interesting controls.

Blue team internals include log sources. Endpoint logs record process creation. Network logs record connections. Identity logs record logons. Security information and event management (SIEM, a system that collects and correlates logs) combines these. A blue team writes detection rules that match suspicious patterns.

Purple team internals include atomic testing. A specific technique is executed in a controlled way, such as creating a harmless test process on a lab endpoint. The defender checks whether an alert appears. If not, the rule is tuned and the test repeats.

Evidence management matters for all colors. Actions are recorded with timestamps so the timeline can be reconstructed. See [[Evidence-Collection]].

---

## 8. Depth level 4: practical implementation in a lab

Exercise: a single-machine purple team drill.

Step 1, red action. From the tester machine, make a harmless connection to the lab server:

```bash
# Purpose: generate a network event for the blue team to detect.
nc -zv 192.168.110.10 22
```

Expected output: a connection succeeded message. Interpretation: this is a simple reconnaissance signal. Common errors: connection refused means the port is closed. Limitation: one connection is low fidelity. Defensive relevance: repeated connections may indicate scanning.

Step 2, blue action. Review lab logs and identify the event. Note the timestamp and source address.

Step 3, purple action. Compare. Did the log show the event? Could a rule detect it? Write one detection idea, such as alerting on many connection attempts from one source in a short time.

Step 4, document the gap and the proposed rule. State the lab scope.

> [!important]+ Harmless actions only
>
> Use only benign connections and test processes in your own lab. Do not deploy persistence or capture credentials. The goal is detection practice, not real compromise.

---

## 9. Depth level 5: advanced practice

At an advanced level, red team engagements are objective-based and long-running. A tester may spend weeks building a path while staying undetected. Rules define forbidden actions such as ransomware deployment or data destruction.

Blue team maturity is measured by mean time to detect and mean time to respond. Purple teaming tunes rules to reduce these values.

Automation supports purple teaming. Frameworks can execute a list of techniques and check for alerts automatically. The tester reviews results to avoid false confidence.

Threat intelligence informs technique selection. If a threat actor group is known to use certain techniques, the purple team tests those first. This links to [[Threat-Modeling-for-Penetration-Testers]].

Reporting differs by color. Red reports focus on the attack path and objective. Blue reports focus on detection and response. Purple reports focus on gaps closed and rules improved. A combined report gives the fullest picture.

---

## 10. Common mistakes, decision points, and completion criteria

Common mistakes:

- Treating a red team exercise as a finding-count exercise.
- Running red team activity without a stop procedure.
- Forgetting to include the blue team in a purple exercise.
- Assuming a tool alert equals detection coverage.
- Ignoring the human response process.

Decision points:

- What is the objective?
- Should the blue team know in advance?
- Which techniques are in scope?
- What is forbidden even in the lab?

Completion criteria for this note:

1. Define each team color.
2. Explain why purple teaming improves detection.
3. Name one log source for the blue team.
4. Describe a safe single-machine drill.

---

## 11. Connection to Module 01

This note develops the organizational-role idea from [[Types-of-Penetration-Testing]]. It relates to [[Black-Box-Testing]], [[Internal-vs-External-Penetration-Testing]], [[Threat-Modeling-for-Penetration-Testers]], [[Post-Exploitation-Phase]], and [[Professional-Ethics-and-Legal-Responsibilities]]. The MITRE ATT&CK framework is in the References.

---

## References

- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE. Accessed 2026-11-26.
- [NIST Special Publication 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST, 2008. Accessed 2026-11-26.
- [Penetration Testing Execution Standard](https://www.pentest-standard.org/) — PTES contributors. Accessed 2026-11-26.
- [CISA Red Team and Blue Team Exercises](https://www.cisa.gov/cybersecurity-exercises) — CISA. Accessed 2026-11-26.
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — NIST. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
