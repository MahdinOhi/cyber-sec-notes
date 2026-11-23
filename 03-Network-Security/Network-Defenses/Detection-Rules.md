---
title: IDS Detection Rules
aliases:
  - Detection rules
  - Snort rules
  - Suricata rules
tags:
  - network-security
  - detection
  - rules
  - ids
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# IDS Detection Rules

> [!info]+ Key idea
>
> Detection rules are the instructions an IDS follows to decide what is suspicious. A good rule is precise, fast, and documented: it matches the intended activity without matching harmless traffic, and it can be validated and maintained over time.

> [!important]+ Where this note sits
>
> [[Network-Signature-Based-Detection]] introduces rule syntax and packet matching. This note focuses on the practical craft of writing, testing, organizing, and maintaining rules, which is the day-to-day work of [[Detection-Engineering]]. [[IDS-False-Positives]] and [[IDS-False-Negatives]] describe the two failure modes rules must balance.

---

## 1. The Rule as a Contract

Think of a detection rule as a contract with three clauses:

1. Selection. Which traffic does this rule apply to? Protocol, addresses, ports, direction, and state.
2. Match. What specific condition indicates suspicion? Content, regular expressions, protocol fields, or thresholds.
3. Output. What happens on a match? Alert, drop, log text, classification, and identifier.

A rule that is too broad in clause 1 creates false positives; one that is too narrow creates false negatives. A rule whose match in clause 2 is expensive slows the sensor. Clause 3 must provide enough information for an analyst to understand the alert later.

---

## 2. Syntax Review With a Complete Example

Suricata and Snort rules share a structure. Here is a fully annotated rule that detects a possible command-and-control beacon pattern in HTTP traffic.

```text
alert http $HOME_NET any -> $EXTERNAL_NET any ( \
    msg:"MALWARE Possible HTTP beacon to rare host"; \
    flow:established,to_server; \
    http.user_agent; content:"Mozilla/5.0 (compatible; LabAgent)"; nocase; \
    http.header_names; content:"|0d 0a|Host|0d 0a|"; \
    threshold:type both, track by_src, count 20, seconds 300; \
    classtype:trojan-activity; priority:2; \
    reference:url,example.invalid/beacon-analysis; \
    sid:1000060; rev:2;)
```

Field by field:

- `alert http` — action and application protocol.
- `$HOME_NET any` — source network variable and any port. Variables such as `$HOME_NET` are defined in the configuration so rules stay portable.
- `-> $EXTERNAL_NET any` — direction and destination.
- `msg` — the alert text, kept descriptive.
- `flow:established,to_server;` — only established client-to-server traffic.
- `http.user_agent; content:...; nocase;` — inspect the normalized user-agent header for a specific string.
- `http.header_names; content:"|0d 0a|Host|0d 0a|";` — look for the carriage-return line-feed bytes around the Host header, checking header structure.
- `threshold:...` — alert at most a set number of times per source in a window, reducing repetition.
- `classtype` and `priority` — categorization and severity.
- `reference` — a link for analyst context. The `.invalid` domain is intentionally a non-routable example.
- `sid:1000060; rev:2;` — unique identifier and revision.

> [!note]+ Variables
>
> `$HOME_NET` and `$EXTERNAL_NET` are defined in the Suricata configuration (typically `suricata.yaml`). Defining your lab range, such as `192.168.56.0/24`, as `$HOME_NET` lets you reuse rules across environments by changing one file. Local rules commonly use identifiers in the 1,000,000+ range to avoid colliding with vendor rules.

---

## 3. Rule Writing Principles

Several principles separate good rules from noisy or slow ones.

1. Include a fast pattern. Every rule should have at least one `content` match with a distinctive fixed string. The engine uses this to pre-filter packets before running expensive checks. See [[Network-Signature-Based-Detection]] for the matching internals.
2. Scope tightly. Replace `any` with specific addresses, ports, and directions wherever possible.
3. Use connection state. Add `flow` conditions so replies and unrelated packets are ignored.
4. Use normalized buffers. Prefer `http.uri` and `dns.query` over raw payload matching; they are decoded and case-normalized.
5. Put cheap checks first. Place `content` matches before `pcre` regular expressions.
6. Control alert volume. Use `threshold` or `detection_filter` for rules that can fire repeatedly.
7. Document everything. Use a comment line above the rule and meaningful `msg` and `reference` fields.
8. Increment `rev` on every change so history is traceable.

---

## 4. Organizing Rules

Rule files should be organized and version-controlled.

- Separate local rules from vendor or community rule sets so updates do not overwrite your work.
- Group rules by purpose in separate files: local-web.rules, local-dns.rules, local-lab.rules.
- Keep a manifest that lists each rule, its purpose, its author, and the date it was added.
- Use a version-control system to track changes and enable rollback.
- Define a numbering scheme for `sid` values to avoid duplicates.

A local rules file might begin with comments:

```text
# Local detection rules - lab network 192.168.56.0/24
# Maintainer: lab-team
# Format: action proto src -> dst (options)
# sid range 1000000-1000999 reserved for local rules

alert udp any any -> any 53 (msg:"LAB Long DNS label"; \
    pcre:"/(?:[a-z0-9-]{40,}\.){2,}[a-z]{2,}$/i"; \
    sid:1000001; rev:1;)
```

Text after `#` is a comment and is ignored by the engine. Clear header comments turn a rule file into self-documentation.

---

## 5. Testing Rules

Testing has two layers: syntax validation and behavioural validation.

Syntax validation checks that the file parses:

```bash
sudo suricata -T -c /etc/suricata/suricata.yaml -v
```

Purpose: test configuration and all loaded rules without capturing traffic. `-T` enables test mode, `-c` selects the configuration, and `-v` shows details. Run as root. Expected output ends with a configuration-loaded success message. Common errors include a missing semicolon, an unknown keyword, or a duplicate `sid`, each reported with a file and line.

Behavioural validation confirms the rule fires on intended traffic and stays quiet on benign traffic:

1. Start Suricata on a lab interface or replay a prepared capture.
2. Generate the target traffic from a host in your lab range, or replay a capture with `tcpreplay`.
3. Search `eve.json` for the rule's `signature_id`.
4. Generate similar but benign traffic and confirm no alert appears.

```bash
jq -r 'select(.alert.signature_id == 1000001) | .alert.signature' \
    /var/log/suricata/eve.json | sort | uniq -c
```

Explanation: `jq` selects alerts whose signature identifier is 1000001 and counts them. A positive count after the test confirms the rule fired. Repeating after benign traffic should leave the count unchanged.

> [!warning]+ Never test against third parties
>
> Use isolated virtual machines, containers, or prepared captures on private ranges such as `192.168.56.0/24`. Do not generate malicious-looking traffic toward public addresses or systems you do not own. Replaying a capture you made in your own lab is the safest approach.

---

## 6. The Rule Lifecycle

A rule is not finished when it is written. It follows a lifecycle:

```mermaid
flowchart LR
    W["Write rule<br/>scoped, documented"] --> T["Test syntax<br/>suricata -T"]
    T --> B["Behavioural test<br/>malicious and benign"]
    B --> D["Deploy in alert-only mode"]
    D --> M["Monitor volume<br/>and accuracy"]
    M --> U{"Needs tuning?"}
    U -->|Yes| W
    U -->|No| K["Keep / promote to drop<br/>if high confidence"]
```

The loop back to "Write rule" is important: tuning is normal, and a rule rarely gets everything right on the first attempt. Promotion from alert to drop should only happen for rules with a proven low false-positive rate, as described in [[IPS-Fundamentals]].

---

## 7. Common Rule Mistakes

| Mistake | Consequence | Fix |
|---|---|---|
| `content` without a fast distinctive string | Slow sensor | Add a longer, unique byte pattern |
| No `flow` condition | Matches replies and unrelated packets | Add `flow:established,to_server;` |
| Matching raw payload instead of normalized buffer | Misses encoded variants | Use `http.uri`, `dns.query`, and `nocase` |
| Overly broad address scope | False positives | Restrict to relevant networks |
| Regular expression before `content` | Wasted CPU | Reorder so `content` runs first |
| No `threshold` on a repeating rule | Alert flood | Add `threshold` or `detection_filter` |
| Duplicate `sid` | One rule silently not loaded | Maintain a numbering registry |
| No `rev` increment | Changes invisible in reports | Always bump the revision |

---

## 8. From Rules to Detection Engineering

Writing individual rules is a skill; running a detection programme is a discipline. [[Detection-Engineering]] covers the broader practice: translating threat models into detection coverage, validating against attacker techniques, measuring effectiveness, and maintaining rules as infrastructure and threats change. Rules are the atoms; detection engineering is the craft of building a coherent detection system from them.

> [!warning]+ Change control
>
> On a production sensor, deploy rule changes through a review and change-control process. Keep a rollback path, and remember that changing an IPS rule from alert to drop can affect real traffic. All examples here assume a lab.

---

## References

- Suricata Documentation Team. *Suricata Rules: An Introduction and Rule Options*. Open Information Security Foundation, current. https://docs.suricata.io/en/latest/rules/. Accessed 2026-11-23.
- Suricata Documentation Team. *Suricata User Guide: Command Line Options*. Open Information Security Foundation, current. https://docs.suricata.io/en/latest/command-line-options.html. Accessed 2026-11-23.
- Snort Project. *Snort 3 Rule Writing Guide*. Cisco Talos, current. https://docs.snort.org/rules/. Accessed 2026-11-23.
- Scarfone, K. and Mell, P. *NIST Special Publication 800-94: Guide to Intrusion Detection and Prevention Systems (IDPS)*. NIST, February 2007. https://doi.org/10.6028/NIST.SP.800-94. Accessed 2026-11-23.
- Zeek Project. *Zeek Documentation*. Zeek, current. https://docs.zeek.org/en/master/. Accessed 2026-11-23.
