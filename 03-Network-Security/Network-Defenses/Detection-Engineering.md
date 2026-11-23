---
title: Detection Engineering
aliases:
  - Detection engineering
  - Detection as code
  - SOC detection development
tags:
  - network-security
  - detection
  - engineering
  - siem
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Detection Engineering

> [!info]+ Key idea
>
> Detection engineering is the discipline of designing, building, testing, and maintaining detection logic as a managed engineering product. It turns threat knowledge into validated rules and analytics that reliably find malicious behaviour while staying tunable and understandable.

> [!important]+ Where this note sits
>
> [[Detection-Rules]] covers how to write an individual rule; [[Network-Signature-Based-Detection]] covers the matching engine. This note covers the programme around those rules: requirements, coverage, testing, deployment, measurement, and continuous improvement. [[Alert-Correlation]] and [[Network-Security-Monitoring]] are key parts of the resulting system.

---

## 1. What Detection Engineering Adds

Writing a rule is easy. Knowing which rules to write, proving they work, keeping them accurate as the network changes, and showing that they cover real threats is hard. Detection engineering applies software-engineering practices to that problem.

Its core ideas are:

- Detections are code. They are version-controlled, reviewed, tested, and deployed through a pipeline.
- Detections have requirements. They exist to cover a specific threat or technique, not because someone copied a rule from the internet.
- Detections are validated. Every rule is tested against both malicious and benign traffic before and after deployment.
- Detections are measured. Their precision, coverage, and cost are tracked like any other system.

This mindset is a response to a common failure mode: a rule set that grows for years, contains hundreds of untested and noisy rules, and whose authors no longer understand what each rule does.

---

## 2. The Detection Engineering Lifecycle

```mermaid
flowchart TD
    R["1. Requirement from<br/>threat model or intelligence"] --> D["2. Design detection<br/>choose data and logic"]
    D --> W["3. Write rule or analytic<br/>as version-controlled code"]
    W --> T["4. Test against malicious<br/>and benign lab data"]
    T --> P["5. Deploy via pipeline<br/>alert-only first"]
    P --> M["6. Measure and tune<br/>precision and coverage"]
    M --> V{"7. Still valid?"}
    V -->|No| R
    V -->|Yes| K["Maintain and review<br/>on a schedule"]
```

Each stage is described below.

1. Requirement. A detection starts with a question: which threat, technique, or behaviour are we trying to find? Sources include the threat model, incident lessons, threat-intelligence reports, and frameworks such as MITRE ATT&CK.
2. Design. Choose which telemetry can reveal the behaviour and what logic will detect it. This is where you decide between a signature, an anomaly model, or a correlation rule, drawing on [[Network-Signature-Based-Detection]], [[Anomaly-Based-Detection]], and [[Alert-Correlation]].
3. Write. Implement the logic as code: a Suricata rule in a rules file, a Zeek script, or a SIEM query. Store it in version control with comments and metadata.
4. Test. Validate syntax with `suricata -T -c`, then confirm the rule fires on known malicious lab traffic and stays quiet on benign traffic. This catches both false negatives ([[IDS-False-Negatives]]) and false positives ([[IDS-False-Positives]]) before deployment.
5. Deploy. Push through an automated pipeline, initially in alert-only mode. Promote to blocking only after the rule proves accurate.
6. Measure. Track how often the rule fires, how often it is true, and how much compute it consumes.
7. Maintain. Review on a schedule and whenever the environment or threat changes; retire rules that no longer add value.

---

## 3. Requirements and Coverage

A detection without a stated requirement is hard to evaluate. A good requirement names:

- The threat or technique, ideally tied to a framework identifier.
- The data source needed, such as DNS logs or TLS metadata.
- The expected behaviour on detection, such as an alert of a given severity.
- The acceptable false-positive level.
- A test case that represents the behaviour.

Coverage is then measured by asking which important techniques have a detection and which do not. A coverage matrix maps techniques to detection rules and highlights gaps. A gap can mean "no telemetry", "no rule", or "rule exists but is untested", and each needs a different fix.

> [!note]+ Threat-informed development
>
> Using attacker-behaviour frameworks helps avoid building detections for rare, low-impact techniques while missing common ones. It also communicates intent: a rule labelled with the technique it covers is easier for the next engineer to maintain.

---

## 4. Detection as Code

Treating detections as code brings familiar practices.

- Version control. Every rule has a history; changes can be reviewed and reverted.
- Peer review. A second engineer checks logic, scope, and performance before deployment.
- Automated testing. A pipeline runs syntax checks and replays test captures, failing the build if a rule stops firing or starts matching benign data.
- Continuous deployment. Approved changes reach sensors automatically and consistently.
- Metadata. Each detection records its author, purpose, data source, severity, test cases, and review date.

A minimal metadata block above a rule might look like this:

```text
# sid: 1000001
# purpose: Detect long encoded DNS labels (possible DNS tunneling)
# technique: Command and Control - DNS (ATT&CK-style mapping)
# data source: Suricata DNS / Zeek dns.log
# tests: lab/dns_tunnel_positive.pcap, lab/dns_benign_negative.pcap
# owner: lab-detection-team; review: 2027-05-23
alert udp any any -> any 53 (msg:"Suspicious long DNS query"; \
    content:"|01 00|"; depth:2; \
    pcre:"/(?:[a-z0-9-]{40,}\.){2,}[a-z]{2,}$/i"; \
    sid:1000001; rev:1;)
```

The comments do not affect the engine. They make the rule understandable months later and connect it to its test data.

---

## 5. Testing Methodology

Testing is what separates engineering from guesswork.

Syntax testing confirms the rule parses:

```bash
sudo suricata -T -c /etc/suricata/suricata.yaml -v
```

Positive testing confirms the rule fires. Replay a prepared capture containing the malicious behaviour and check for the alert:

```bash
sudo suricata -c /etc/suricata/suricata.yaml -r /lab/dns_tunnel_positive.pcap
jq -r 'select(.alert.signature_id == 1000001)' /var/log/suricata/eve.json
```

Explanation: `-r` tells Suricata to read a packet capture file instead of a live interface; `jq` filters the event file for alerts with the rule's signature identifier. A result confirms the rule matched.

Negative testing confirms the rule stays quiet. Replay a capture of ordinary traffic and confirm no alert with that identifier appears. This catches false positives before they reach production.

> [!warning]+ Lab-only test data
>
> Build test captures in an isolated lab with private ranges such as `192.168.56.0/24`, or use synthetic traffic generators that do not target real systems. Never replay attack traffic toward public addresses. Store positive and negative captures alongside the rule so the test is reproducible.

---

## 6. Metrics and Improvement

Detection engineering measures both effectiveness and cost.

- Precision: true positives divided by all alerts. Low precision means analyst time is wasted ([[IDS-False-Positives]]).
- Recall or coverage: the fraction of known test cases the detection set catches. Low recall means missed attacks ([[IDS-False-Negatives]]).
- Mean time to detect in exercises.
- Alert volume and its trend over time.
- Performance cost: CPU and memory consumed by the rule set, and packet loss on sensors.
- Maintenance health: how many rules are reviewed on schedule and how many are stale.

Improvement is an iterative loop: use incident lessons and coverage gaps to write new detections, tune noisy ones narrowly, and retire rules that no longer cover a relevant threat.

---

## 7. Organizing the Team and Process

A detection engineering function typically separates responsibilities:

- Threat research identifies behaviours worth detecting.
- Detection development writes and tests the logic.
- Platform engineering maintains the sensors, pipelines, and data collection.
- SOC analysts consume the alerts and provide feedback on precision and usefulness.

Feedback from analysts is essential. If a rule consistently produces alerts that analysts close as benign, that is a signal to tune or retire it. Without a feedback loop, rule sets decay.

> [!tip]+ Start small
>
> An organization beginning detection engineering should not try to cover every technique at once. Start with a handful of high-value detections, build the testing and deployment pipeline around them, and expand once the process works. The pipeline is the durable asset; individual rules come and go.

---

## 8. Common Pitfalls

- Copying rules without understanding them, leading to noise and unmaintainable logic.
- No test data, so nobody knows whether a rule still works after a change.
- Deploying directly to production without review or alert-only staging.
- Chasing every alert with a new rule instead of fixing telemetry gaps.
- Ignoring performance until a sensor drops packets under load.
- No retirement process, so obsolete rules accumulate forever.

Each pitfall is a process problem, not a tooling problem, which is why the discipline matters more than any single product.

---

## 9. Relationship to the Rest of Security

Detection engineering sits between threat understanding and incident response. It consumes threat intelligence and architecture knowledge, produces the rules and analytics that sensors run, and feeds high-quality alerts into the response process. It depends on the collection and placement decisions in [[IDS-IPS-Deployment]] and [[Network-Security-Monitoring]], the rule mechanics in [[Detection-Rules]], and the correlation logic in [[Alert-Correlation]].

> [!warning+] Authorized environments
>
> All development and testing happen in labs you own, with prepared captures or isolated virtual machines. Production deployment follows organizational change control, and inline blocking is enabled only for well-validated detections with a rollback path.

---

## References

- Scarfone, K. and Mell, P. *NIST Special Publication 800-94: Guide to Intrusion Detection and Prevention Systems (IDPS)*. NIST, February 2007. https://doi.org/10.6028/NIST.SP.800-94. Accessed 2026-11-23.
- Suricata Documentation Team. *Suricata User Guide and Rules Documentation*. Open Information Security Foundation, current. https://docs.suricata.io/. Accessed 2026-11-23.
- Zeek Project. *Zeek Documentation*. Zeek, current. https://docs.zeek.org/en/master/. Accessed 2026-11-23.
- MITRE. *MITRE ATT&CK Framework*. MITRE, current. https://attack.mitre.org/. Accessed 2026-11-23.
- Security Onion Solutions. *Security Onion Documentation*. Security Onion, current. https://docs.securityonion.net/. Accessed 2026-11-23.
- Microsoft. *Detection engineering and threat hunting guidance*. Microsoft Learn, current. https://learn.microsoft.com/en-us/security/. Accessed 2026-11-23.
