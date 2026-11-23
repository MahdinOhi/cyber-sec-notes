---
title: Security Alert Correlation
aliases:
  - Alert correlation
  - Event correlation
  - SIEM correlation
tags:
  - network-security
  - detection
  - siem
  - monitoring
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Security Alert Correlation

> [!info]+ Key idea
>
> Alert correlation is the process of combining individual security events into a smaller number of meaningful incidents. By linking related alerts by time, host, user, and attack pattern, correlation turns a stream of isolated signals into a coherent story that analysts can act on.

> [!important]+ Where this note sits
>
> [[IDS-Fundamentals]] explains how individual alerts are produced. This note explains what happens after: how the alerts from network sensors ([[Network-Based-IDS]]), host sensors ([[Host-Based-IDS-Network]]), and other sources are combined. [[Network-Security-Monitoring]] places correlation in the wider monitoring architecture, and [[Network-Behavior-Based-Detection]] relies on it heavily.

---

## 1. Why Correlation Is Needed

A single IDS sensor produces alerts in isolation. It might report a port scan, a DNS query, and a TLS connection as three separate events. In reality they may be three steps of one attack. Analysts facing thousands of uncorrelated alerts per day cannot reconstruct these relationships manually.

Correlation addresses three problems:

- Volume. Grouping related events reduces the number of items an analyst must review.
- Context. An alert becomes more or less serious depending on what else happened nearby in time and on the same host.
- Completeness. Some attacks are only visible as a pattern across multiple weak signals, none of which is alarming alone.

> [!note]+ Correlation versus aggregation
>
> Aggregation simply counts identical events, for example "500 failed logins from one address". Correlation is richer: it links different types of events that share entities or follow a pattern. Aggregation is a simple first step; correlation adds relationships and sequence.

---

## 2. Correlation Dimensions

Correlation engines link events using several dimensions.

- Time. Events close together are more likely related. A time window, such as five minutes, is a common parameter.
- Identity. The same source address, destination address, username, host name, or process.
- Asset. The same target system or the same security zone.
- Attack pattern. Events matching different stages of a known sequence, such as reconnaissance then exploitation then installation.
- Session. A shared network session identifier or connection key.
- Geolocation and reputation. Events involving the same known-bad infrastructure.

```mermaid
flowchart LR
    A["IDS: port scan<br/>host 192.168.56.10"] --> C["Correlation engine"]
    B["HIDS: new process<br/>host 192.168.56.10"] --> C
    D["DNS log: long query<br/>host 192.168.56.10"] --> C
    C --> E{"Share host and<br/>5-minute window?"}
    E -->|Yes| F["Single incident:<br/>possible compromise"]
    E -->|No| G["Keep as separate alerts"]
```

The diagram shows three weak signals from different sensors. Alone they might be dismissed; correlated by shared host and time, they become a high-confidence incident.

---

## 3. Correlation Methods

Several techniques are used, from simple to advanced.

- Rule-based correlation. Explicit rules define patterns, such as "if event A and event B occur on the same host within T minutes, create an incident". Transparent and easy to tune.
- Threshold or aggregation correlation. Count events of a type within a window and alert above a limit, such as ten failed logins in five minutes.
- Temporal sequence correlation. Require events in a particular order, which distinguishes an attack chain from unrelated coincidences.
- Statistical correlation. Use anomaly scores or machine learning to find events whose combination is unusual.
- Graph-based correlation. Build a graph of entities and relationships and detect suspicious paths, as described in [[Network-Behavior-Based-Detection]].
- Threat-intelligence enrichment. Attach external information, such as an address being on a known-bad list, to raise severity.

---

## 4. A Concrete Correlation Rule

Consider detecting a brute-force attack that succeeds. The inputs are logs from a host sensor or authentication server. A rule expressed in a vendor-neutral logic form:

```text
IF count(event_type = "authentication_failure", source = S, window = 5m) >= 10
AND event_type = "authentication_success", source = S occurs within 1m after
THEN create incident "Successful brute force from S", severity HIGH
```

Explanation:

- The first line counts failed authentications from one source in a five-minute window.
- The second line requires a success shortly afterwards, which distinguishes a real compromise from a clumsy user typing a wrong password a few times.
- The action creates one incident with high severity rather than eleven separate alerts.

In a SIEM this would be implemented with its own query or rule language. The logic is the same regardless of product. The underlying events might come from Windows Event Logs, Linux authentication logs, or a network IDS alert; the correlation layer is source-agnostic.

> [!tip]+ Reducing false positives through correlation
>
> Requiring a success after the failures makes the rule far more specific than alerting on failures alone. This is a general pattern: correlation can reduce [[IDS-False-Positives]] by demanding multiple corroborating signals instead of weakening a single rule.

---

## 5. Correlation in Security Onion Style Architectures

Security Onion is a freely available distribution that bundles several detection and analysis tools. A typical flow illustrates where correlation sits in practice.

```mermaid
flowchart TD
    TAP["Network TAP / SPAN"] --> S["Suricata<br/>signature alerts"]
    TAP --> Z["Zeek<br/>connection and protocol logs"]
    H["Host logs / Sysmon"] --> L["Log collector"]
    S --> ES["Central log store / SIEM"]
    Z --> ES
    L --> ES
    ES --> C["Correlation and<br/>analysis layer"]
    C --> D["Dashboards, cases,<br/>and incident queue"]
```

Explanation of the stages:

1. Network traffic is captured through a tap or SPAN port and fed to both Suricata and Zeek.
2. Suricata produces precise signature alerts; Zeek produces detailed structured logs of connections, DNS, HTTP, and TLS.
3. Host events, such as Windows Sysmon data, are collected separately.
4. All sources land in a central store where correlation rules and analyst queries operate.
5. The results appear as cases or incidents rather than raw alerts.

This combination is powerful because the strengths of each tool compensate for the others: Suricata's precision, Zeek's context, and host logs' attribution. [[Network-Security-Monitoring]] covers the telemetry side in more depth.

---

## 6. Challenges

Correlation is valuable but difficult.

- Clock skew. If sensors disagree about the time, events cannot be linked accurately. Use synchronized Network Time Protocol (NTP).
- Identifier mismatch. The same host may appear as an IP address in one log and a host name in another. Asset inventory and normalization help.
- Over-correlation. Linking too aggressively can merge unrelated events into a misleading incident.
- Under-correlation. Linking too narrowly misses relationships, effectively producing false negatives ([[IDS-False-Negatives]]).
- Rule maintenance. Correlation rules must be updated as the environment and threats change.
- Data volume. Retaining enough telemetry for correlation over long windows is expensive.

> [!warning]+ Garbage in, garbage out
>
> Correlation cannot repair poor input. If sensors have coverage gaps or rules generate excessive noise, correlation will simply combine bad data. Fix collection and tuning first; see [[IDS-IPS-Deployment]] and [[IDS-False-Positives]].

---

## 7. Operational Guidance

1. Ensure time synchronization across all sensors and log sources.
2. Normalize common fields such as addresses, host names, and users before correlating.
3. Start with a small set of high-value correlation rules, such as brute-force-then-success and scan-then-exploit.
4. Tune windows and thresholds against your environment to avoid noise.
5. Preserve the original alerts alongside the incident so analysts can drill down to evidence.
6. Measure how many incidents correlation creates, how many are true, and whether it reduced analyst workload.
7. Review and update correlation logic regularly, especially after infrastructure changes.

---

## References

- Scarfone, K. and Mell, P. *NIST Special Publication 800-94: Guide to Intrusion Detection and Prevention Systems (IDPS)*. NIST, February 2007. https://doi.org/10.6028/NIST.SP.800-94. Accessed 2026-11-23.
- Security Onion Solutions. *Security Onion Documentation*. Security Onion, current. https://docs.securityonion.net/. Accessed 2026-11-23.
- Zeek Project. *Zeek Documentation*. Zeek, current. https://docs.zeek.org/en/master/. Accessed 2026-11-23.
- Suricata Documentation Team. *Suricata Eve JSON Output*. Open Information Security Foundation, current. https://docs.suricata.io/en/latest/output/eve/eve-json-output.html. Accessed 2026-11-23.
- MITRE. *MITRE ATT&CK Framework*. MITRE, current. https://attack.mitre.org/. Accessed 2026-11-23.
- Microsoft. *Correlation rule reference in Microsoft Sentinel*. Microsoft Learn, current. https://learn.microsoft.com/en-us/azure/sentinel/correlation-rule-reference. Accessed 2026-11-23.
