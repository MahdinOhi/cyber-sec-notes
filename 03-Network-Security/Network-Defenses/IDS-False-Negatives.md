---
title: IDS False Negatives
aliases:
  - False negative alerts
  - Missed detections
  - Detection gaps
tags:
  - network-security
  - detection
  - evasion
  - ids
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# IDS False Negatives

> [!info]+ Key idea
>
> A false negative is a real attack that the IDS did not detect. False negatives are dangerous because they create a false sense of safety: the system is quiet, but an attack is in progress. Understanding how they occur is the key to building layered detection that closes gaps.

> [!important]+ Where this note sits
>
> [[IDS-False-Positives]] covers the opposite failure. [[Detection-Engineering]] explains how to validate that rules actually fire, and [[IDS-IPS-Deployment]] covers the placement and coverage decisions that determine what a sensor can see at all.

---

## 1. What a False Negative Is

A false negative occurs when malicious activity happens but no alert is produced. In the confusion-matrix vocabulary:

|  | Actually benign | Actually attack |
|---|---|---|
| Alert produced | False positive | True positive |
| No alert | True negative | False negative |

A false negative is not the same as the absence of evidence. It means the evidence existed but the system failed to interpret it. This distinction matters: a quiet IDS may mean "no attack" or may mean "the attack was missed", and only validation tells you which.

> [!warning]+ Silence is not safety
>
> The most dangerous state in detection is a sensor that is healthy-looking but blind. A misconfigured SPAN port, an expired rule set, or an encrypted payload can all produce zero alerts while an attack proceeds. Sensor-health monitoring is therefore part of false-negative prevention.

---

## 2. Root Causes

False negatives arise at every stage of the detection pipeline ([[IDS-Fundamentals]]).

- Collection gaps. The sensor is not on the path the traffic took. This is the most common and most overlooked cause. A SPAN port that was never configured, a tap on the wrong link, or traffic that stays inside a single host means the sensor never sees the attack.
- Encryption. A network sensor cannot read Transport Layer Security ([[TLS]]) payloads, so a signature looking for a plaintext string inside an HTTPS request will never match.
- No signature exists. A new or customized attack has no published rule. Signature systems ([[Network-Signature-Based-Detection]]) are inherently behind the attacker.
- Evasion. The attacker fragments packets, changes encoding, or exploits normalization differences so the sensor reconstructs different data from the target.
- Wrong thresholds. An anomaly system ([[Anomaly-Based-Detection]]) with too-high a threshold ignores real deviations.
- Normalization failure. The sensor fails to parse a protocol, so protocol-aware rules never evaluate.
- State table limits. Under load, the sensor may drop packets or evict connection state, losing the ability to detect stateful violations ([[Stateful-Protocol-Analysis]]).
- Rule disabled or mis-scoped. A rule was turned off during tuning, suppressed too broadly, or restricted to the wrong address range.
- Software or configuration faults. A crashed detection engine, a bad update, or a wrong configuration produces no alerts.

---

## 3. Evasion Techniques That Cause False Negatives

Attackers deliberately engineer false negatives. Understanding the techniques is essential for defending against them. All study of these techniques belongs in an isolated lab.

- Fragmentation. Splitting a malicious payload across IP fragments can hide a pattern from a sensor that does not reassemble fragments. Defenders enable defragmentation.
- Overlapping TCP segments. Sending segments with conflicting overlapping data can make the sensor reassemble a harmless stream while the target reassembles the malicious one. Defenders tune stream reassembly to match target behaviour.
- Encoding and case changes. URL-encoding characters or changing case defeats naive string matches. Defenders use normalized buffers such as `http.uri` and `nocase`.
- Traffic shaping. Sending data slowly or in small pieces can stay below anomaly thresholds and avoid pattern detection.
- Encryption. Carrying the attack inside a TLS tunnel hides the payload. Defenders use metadata analysis and host sensors ([[Host-Based-IDS-Network]]).
- Protocol conformance. Using a legitimate protocol sequence (for example, logging in with valid stolen credentials) produces no protocol violation, defeating stateful analysis. Defenders rely on behaviour and identity signals.

```mermaid
flowchart LR
    A["Attacker crafts traffic"] --> B{"Does sensor<br/>see it?"}
    B -->|No| C["Collection gap<br/>false negative"]
    B -->|Yes| D{"Can sensor<br/>parse it?"}
    D -->|No| E["Normalization gap<br/>false negative"]
    D -->|Yes| F{"Does a rule<br/>match?"}
    F -->|No| G["Signature or threshold gap<br/>false negative"]
    F -->|Yes| H["Alert produced"]
```

The diagram maps each evasion or gap to the pipeline stage where it causes a miss. Each "No" branch is a distinct false-negative mechanism requiring a distinct fix.

---

## 4. Detecting the Misses: Validation

You cannot prove an IDS works by looking at a quiet console. You must generate known malicious traffic in a controlled environment and confirm alerts appear. This is called validation, testing, or "canary" testing.

Steps:

1. Choose a representative attack for each critical rule family.
2. Generate the traffic in an isolated lab using private ranges such as `192.168.56.0/24`. Prepared packet captures replayed with `tcpreplay` are ideal because no live target is needed.
3. Confirm the expected alert appears in `eve.json` or Zeek logs.
4. Record the result as evidence that the detection path works end to end.
5. Repeat after rule updates, configuration changes, or sensor upgrades.

A simple check that a specific rule loads and fires:

```bash
sudo suricata -T -c /etc/suricata/suricata.yaml -v
grep -i "long DNS query" /var/log/suricata/suricata.log
```

Explanation: the first command validates configuration and rule syntax (test mode, `-T`, with verbose output `-v`). The second searches the Suricata log for a rule by its message text, confirming it was loaded. Loading is necessary but not sufficient; you must still generate matching traffic to confirm it fires.

> [!note]+ Illustrative output
>
> A successful load check prints a line containing the rule message with its signature identifier, for example `1000001` for a rule named "Suspicious long DNS query". Exact formatting depends on the Suricata version.

---

## 5. Layered Defences Against False Negatives

No single detection method covers everything. The defence is layering:

| Gap | Layer that helps |
|---|---|
| No signature for new attack | Anomaly ([[Anomaly-Based-Detection]]), behaviour ([[Network-Behavior-Based-Detection]]) |
| Encrypted payload | Host sensors ([[Host-Based-IDS-Network]]), TLS metadata analysis |
| Evasion via fragmentation | Normalization and stateful analysis ([[Stateful-Protocol-Analysis]]) |
| Sensor cannot see traffic | Better placement and multiple sensors ([[IDS-IPS-Deployment]]) |
| Attack looks legitimate | Identity, behaviour correlation ([[Alert-Correlation]]) |
| Rule misconfigured | Validation and detection engineering ([[Detection-Engineering]]) |

A mature programme accepts that any one sensor will miss some attacks and designs coverage so that the misses do not line up. This is the same defence-in-depth principle described in [[Network-Defense-in-Depth]].

---

## 6. Measuring Detection Coverage

Useful metrics for false-negative risk include:

- Rule coverage: which attack techniques in a framework such as MITRE ATT&CK have a corresponding detection.
- Test pass rate: the fraction of lab validation tests that produced the expected alert.
- Time to detect in controlled exercises.
- Visibility coverage: the fraction of network segments and encrypted sessions the sensors can actually inspect.
- Sensor health: packet loss, dropped events, and state-table evictions.

Low values in these metrics signal false-negative risk even when alert volume looks normal.

---

## 7. Trade-off With False Positives

Reducing false positives can increase false negatives. Suppressing a noisy rule, narrowing its address scope, or raising a threshold all reduce noise but may create a hole. The aim is not to eliminate either failure but to manage both:

- Tune narrowly, so exceptions remove only the specific benign case.
- Validate after every tuning change to catch newly introduced misses.
- Keep multiple overlapping detection methods so that a gap in one is covered by another.

This balance is explored from the opposite direction in [[IDS-False-Positives]] and is the central challenge of [[Detection-Engineering]].

> [!warning]+ Authorized testing only
>
> Replay captures and generate test traffic only in isolated labs you own. Never send crafted attack traffic to public addresses or systems you do not control. Fragmentation and evasion tests can disrupt poorly configured equipment, so keep them inside a snapshot-protected lab network.

---

## References

- Scarfone, K. and Mell, P. *NIST Special Publication 800-94: Guide to Intrusion Detection and Prevention Systems (IDPS)*. NIST, February 2007. https://doi.org/10.6028/NIST.SP.800-94. Accessed 2026-11-23.
- Suricata Documentation Team. *Suricata User Guide: Command Line Options*. Open Information Security Foundation, current. https://docs.suricata.io/en/latest/command-line-options.html. Accessed 2026-11-23.
- Zeek Project. *Zeek Documentation*. Zeek, current. https://docs.zeek.org/en/master/. Accessed 2026-11-23.
- MITRE. *MITRE ATT&CK Framework*. MITRE, current. https://attack.mitre.org/. Accessed 2026-11-23.
- Cisco Systems. *Cisco IPS and NGIPS Documentation*. Cisco, current. https://www.cisco.com/c/en/us/support/security/ips-sensor-software/products-installation-and-configuration-guides-list.html. Accessed 2026-11-23.
