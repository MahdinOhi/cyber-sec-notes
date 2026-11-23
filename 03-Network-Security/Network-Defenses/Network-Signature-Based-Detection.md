---
title: Network Signature-Based Detection
aliases:
  - Network signatures
  - NIDS signatures
  - Signature matching on the wire
tags:
  - network-security
  - detection
  - signatures
  - ids
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Network Signature-Based Detection

> [!info]+ Key idea
>
> Network signature-based detection identifies attacks by matching packet content and structure against predefined patterns called signatures. It is the fastest and most precise detection method for known threats, and it is the engine behind tools such as Snort and Suricata.

> [!important]+ Scope and overlap
>
> `02-System-Security/Endpoint-Security/Signature-Based-Detection.md` explains signature concepts for antivirus and host malware detection. This note is specifically about signatures applied to network traffic: rule syntax, protocol matching, and packet-level fields. Read [[IDS-Fundamentals]] for the pipeline these signatures feed into.

---

## 1. What Is a Network Signature

A network signature is a formal description of a pattern in network traffic. At its simplest it is a byte string that appears in an attack payload. In practice a signature combines several conditions: the protocol, the direction, the addresses and ports, the connection state, and one or more content matches at specific positions.

For example, a signature for a particular scanning tool might look for a distinctive string in the TCP payload of a request to port 80. A signature for a DNS tunneling tool might look for unusually long, high-entropy labels in a DNS query name. A signature for a known exploit might match a specific sequence of bytes that forms the malicious code.

The strength of signatures is precision. When a well-written signature fires, it is usually a real event, so the false-positive rate ([[IDS-False-Positives]]) is low. The weakness is that a signature can only describe something someone has already recognized. A new, unknown attack has no signature until a researcher writes one, which is the false-negative problem in [[IDS-False-Negatives]].

---

## 2. The Anatomy of a Snort or Suricata Rule

Snort and Suricata share a rule syntax that is the de facto standard for network signatures. A rule has two parts: a rule header and rule options in parentheses.

```text
alert tcp any any -> any 443 (msg:"Example test"; sid:1000001; rev:1;)
```

The header comes before the parenthesis:

- `alert` is the action. Other actions include `drop`, `reject`, `pass`, and `log`.
- `tcp` is the protocol. Common values are `tcp`, `udp`, `icmp`, and `ip`. Suricata also accepts application protocols such as `http`, `dns`, `tls`, and `ssh`.
- `any any` is the source address and port.
- `->` is the direction. `->` means source to destination; `<-` would reverse it; `<>` means either direction.
- `any 443` is the destination address and port.

The options, separated by semicolons, refine the match:

- `msg` is the alert text.
- `sid` is the signature identifier, a unique number. `rev` is the revision, incremented when a rule is changed.
- `content` matches a byte string; `nocase` makes it case-insensitive; `depth` and `offset` limit where it is searched.
- `flow` restricts matching by connection state and direction.
- `pcre` applies a Perl-compatible regular expression.
- `classtype` and `priority` categorize and rank the event.
- `reference` links to external documentation such as a CVE (Common Vulnerabilities and Exposures, a catalog of known vulnerabilities).

---

## 3. Worked Example: Detecting a Suspicious DNS Query

Here is the rule introduced in [[IDS-Fundamentals]], examined in full detail.

```text
alert udp any any -> any 53 (msg:"Suspicious long DNS query"; \
    content:"|01 00|"; depth:2; \
    pcre:"/(?:[a-z0-9-]{40,}\.){2,}[a-z]{2,}$/i"; \
    classtype:protocol-command-decode; \
    sid:1000001; rev:1;)
```

Field by field and motion by motion:

1. `alert udp any any -> any 53` selects UDP packets sent to port 53 (DNS) from any source.
2. `msg:"Suspicious long DNS query"` sets the text shown in the alert.
3. `content:"|01 00|"; depth:2;` looks for the two raw bytes `0x01 0x00` within the first two bytes of the payload. The pipe characters denote hexadecimal bytes. These bytes are a common prefix in a crafted DNS query header, and `depth:2` limits the search so the match must occur right at the start.
4. `pcre:"/(?:[a-z0-9-]{40,}\.){2,}[a-z]{2,}$/i"` applies a regular expression. It asks for at least two labels of forty or more characters followed by a short top-level domain, a pattern typical of data being encoded into DNS names. The trailing `i` means case-insensitive.
5. `classtype` groups the event for reporting.
6. `sid:1000001; rev:1;` uniquely identifies and versions the rule.

Why both `content` and `pcre`? The `content` match acts as a fast pre-filter: the engine looks for a short fixed string cheaply before running the expensive regular expression. This ordering is a key performance technique in signature engines.

---

## 4. Worked Example: Detecting a Web Attack

This rule looks for a classic SQL injection pattern in a web request.

```text
alert http any any -> any 80 (msg:"WEB SQL injection attempt in URI"; \
    flow:established,to_server; \
    http.uri; content:"'"; content:"OR"; distance:0; \
    nocase; pcre:"/'\s*or\s+1\s*=\s*1/i"; \
    sid:1000040; rev:1;)
```

Explanation:

- `alert http` uses the HTTP application-layer parser, so `http.uri` refers to the normalized request path rather than raw bytes.
- `flow:established,to_server;` ensures the packet belongs to an established connection and travels from client to server; this avoids matching server responses that echo the same text.
- `http.uri;` sets the inspection buffer to the URI.
- `content:"'"` finds a single quote, a common way to break out of a SQL string.
- `pcre` matches the recognizable `OR 1=1` tautology with flexible spacing.
- The `sid` and `rev` identify the rule.

In a lab, you would generate this traffic with a harmless request against a local test server, then confirm the alert appears in `eve.json`. Never test against a web server you do not own.

---

## 5. How Matching Works Internally

Understanding the engine helps you write fast rules.

1. Protocol identification. The decoder determines the protocol and extracts buffers such as the payload, HTTP URI, or DNS query name.
2. Fast pattern selection. The engine picks the most distinctive fixed string from each rule (often the longest `content` with the most unique bytes). These strings are compiled into a pattern-matching data structure, frequently based on the Aho-Corasick algorithm, which finds many patterns in a single pass over the data.
3. Candidate checking. When a fast pattern matches, the engine evaluates the rest of that rule's options, such as `pcre`, `flow`, and `depth`.
4. Alert generation. If all conditions pass, an alert event is produced.

```mermaid
flowchart TD
    P["Packet arrives"] --> D["Decode and extract buffers"]
    D --> F{"Fast pattern<br/>found?"}
    F -->|No| X["No match"]
    F -->|Yes| E["Evaluate remaining rule options"]
    E --> A{"All options<br/>pass?"}
    A -->|Yes| AL["Generate alert"]
    A -->|No| X
```

The practical lesson is to include a good fixed-string `content` in every rule and place expensive operations like `pcre` after it. A rule made only of regular expressions forces the engine to run the expensive check on every packet, which can overwhelm a sensor.

---

## 6. Normalization and Evasion

Signature matching depends on the sensor and the target seeing the same data. Attackers exploit differences.

- Fragmentation. Splitting a payload across IP fragments can hide a pattern from a sensor that does not reassemble. Defenders enable IP defragmentation in the pre-processor.
- TCP segmentation. Sending data in small segments with overlapping sequence numbers can make the sensor reconstruct a different stream than the target. Defenders configure stream reassembly policies to match the target operating system.
- Encoding. Using URL encoding (for example `%41` for the letter A) or changing case can defeat a naive string match. Defenders use normalized buffers such as `http.uri` and the `nocase` option.
- Encryption. Transport Layer Security ([[TLS]]) hides payloads entirely. Defenders rely on metadata signatures, such as certificate fingerprints or TLS handshake characteristics, and on host sensors ([[Host-Based-IDS-Network]]).

Each of these is a reason signatures are only one technique. [[Stateful-Protocol-Analysis]] adds protocol-aware checks that are harder to evade with simple tricks.

> [!warning]+ Lab-only testing
>
> Reassemble and test fragmentation or evasion traffic only against prepared captures or isolated virtual machines with private addresses such as `192.168.56.0/24`. These techniques are studied to defend against them, not to use on third-party systems.

---

## 7. Tuning Signatures

A newly installed signature set generates noise because it was written for a general audience. Tuning adapts it to your environment.

- Disable rules for services you do not run. A rule for a database you have cannot protect anything and only consumes CPU.
- Add `pass` rules or suppressions for known-good traffic, such as an authorized vulnerability scanner.
- Restrict broad rules to the relevant address ranges. Change `any any -> any 80` to `any any -> 10.0.0.10 80` if only one web server matters.
- Raise the revision number when you modify a rule so changes are tracked.
- Review rules after every signature-set update, because vendors may reintroduce previously suppressed rules.

These steps are the day-to-day work of [[Detection-Engineering]] and are essential for keeping [[IDS-False-Positives]] manageable.

---

## 8. Strengths and Limitations Summary

| Aspect | Signature detection |
|---|---|
| Known attacks | Excellent, precise |
| Unknown or zero-day attacks | Poor without a matching rule |
| False positives | Low when rules are well scoped |
| Speed | High with good fast patterns |
| Encrypted traffic | Limited to metadata |
| Maintenance | Continuous rule updates and tuning required |

Network signature detection is therefore best used as one layer: fast and precise for the known, supplemented by anomaly and behaviour detection for the unknown, as described in [[Anomaly-Based-Detection]] and [[Network-Behavior-Based-Detection]].

---

## References

- Suricata Documentation Team. *Suricata Rules: An Introduction*. Open Information Security Foundation, current. https://docs.suricata.io/en/latest/rules/intro.html. Accessed 2026-11-23.
- Suricata Documentation Team. *Suricata User Guide*. Open Information Security Foundation, current. https://docs.suricata.io/. Accessed 2026-11-23.
- Snort Project. *Snort 3 Rule Writing Guide*. Cisco Talos, current. https://docs.snort.org/rules/. Accessed 2026-11-23.
- Cisco Talos. *Snort Rule Documentation and Rule Actions*. Cisco, current. https://www.snort.org/documents. Accessed 2026-11-23.
- Scarfone, K. and Mell, P. *NIST Special Publication 800-94: Guide to Intrusion Detection and Prevention Systems (IDPS)*. NIST, February 2007. https://doi.org/10.6028/NIST.SP.800-94. Accessed 2026-11-23.
- Roesch, M. *Snort: Lightweight Intrusion Detection for Networks*. USENIX LISA, 1999. https://www.usenix.org/legacy/events/lisa99/roesch.html. Accessed 2026-11-23.
