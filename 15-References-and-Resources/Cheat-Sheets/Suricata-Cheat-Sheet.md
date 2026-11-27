---
title: Suricata Cheat Sheet
module: References and Resources
category: Cheat Sheets
resource_type: cheat-sheet
difficulty: Intermediate
status: ACTIVE
last_verified: 2026-11-27
tags: [cheat-sheet, ids, network-security, suricata, signatures]
url: https://docs.suricata.io/en/latest/
related_modules: ["03-Network-Security", "09-Digital-Forensics", "13-Security-Research-and-Case-Studies"]
---

# Suricata Cheat Sheet

> [!info]+ Key idea
>
> Suricata is a network intrusion detection system that matches traffic against rules and writes structured alerts. It can also run in inline mode to block traffic. Start in alert-only mode on a lab network.

## 1. Topic and purpose

Suricata is an open-source network security tool maintained by the Open Information Security Foundation. It inspects network packets and compares them with a rule set. A rule describes a pattern that may indicate suspicious activity. When traffic matches, Suricata creates an alert.

Suricata can run as an intrusion detection system, shortened to IDS. In IDS mode it observes a copy of the traffic. It can also run as an intrusion prevention system, shortened to IPS. In IPS mode it sits in the traffic path and can drop packets. This cheat sheet focuses on IDS mode in a lab.

The tool supports several rule sources. You can write simple rules yourself or use a published set. In a lab, custom rules are better for learning. You control the traffic and can confirm each alert.

> [!warning]+ Start in IDS mode
>
> Do not enable blocking on a network you rely on. A false positive can stop legitimate traffic. Use a span port or a lab copy of traffic until you trust the rules.

## 2. Prerequisites

- Linux with Suricata installed from the official repository.
- A network interface that can see lab traffic, or a packet capture file.
- A configuration file and a rule file.
- Basic knowledge of TCP, UDP, IP addresses, and ports. See `01-Networking-Fundamentals/`.
- A lab network or a synthetic packet capture.

## 3. Traffic and alert flow

Suricata reads packets from an interface or a capture file. It decodes protocols, then applies rules. Matching rules produce events. Events are written to several log files.

```mermaid
flowchart TD
  A["Packet capture or interface"] --> B["Protocol decoders"]
  B --> C["Rule matcher"]
  C --> D{"Match"}
  D -->|Yes| E["Alert written to fast.log and eve.json"]
  D -->|No| F["Traffic ignored"]
```

The diagram shows the detection path. Decoding comes before matching. A rule that targets an unknown protocol will not fire. Always confirm Suricata decodes the protocol you want to test.

## 4. Command and flag summary

| Command or flag | Syntax | Purpose |
|---|---|---|
| Test configuration | `suricata -T -c suricata.yaml` | Validate config and rules without traffic |
| Live capture | `suricata -c suricata.yaml -i eth0` | Read packets from an interface |
| Offline capture | `suricata -c suricata.yaml -r capture.pcap` | Read a saved packet capture |
| Custom rules | `-S local.rules` | Add a rule file |
| Log directory | `-l /labs/logs` | Choose where logs are written |
| Verbose output | `-v` | Print detailed startup information |
| List keywords | `--list-keywords` | Show available rule keywords |
| Engine analysis | `--engine-analysis` | Show how rules are grouped |

The `-c` flag selects the configuration file. The `-i` flag selects a live interface. The `-r` flag reads a pcap file instead. The `-S` flag adds your own rules. The `-l` flag changes the log directory. Check `suricata --help` for your installed version. Any flag you have not checked is `UNVERIFIED`.

## 5. Rule syntax

A rule has a header and options. The header states the action, protocol, source, source port, direction, destination, and destination port. The options are enclosed in parentheses.

```text
alert tcp any any -> any 80 (msg:"LAB test rule"; content:"GET"; sid:1000001; rev:1;)
```

```text
Generic rule form:
ACTION PROTOCOL SOURCE_ADDR SOURCE_PORT -> DEST_ADDR DEST_PORT (OPTIONS)
```

In this example, `alert` is the action. `tcp` is the protocol. `any any` is the source address and port. The arrow shows direction. `any 80` is the destination. The `msg` option is the alert text. The `content` option is the byte pattern to find. The `sid` is a unique signature id. Use ids above 1,000,000 for local rules. The `rev` is the rule revision.

## 6. Parameters and keywords explained

| Keyword | Meaning |
|---|---|
| `msg` | Text shown in the alert |
| `content` | Byte pattern to search for |
| `sid` | Unique rule identifier |
| `rev` | Revision number |
| `classtype` | Category of the alert |
| `priority` | Severity value |
| `nocase` | Case-insensitive match |
| `depth` | How many bytes to search |
| `offset` | Where to start searching |
| `flow` | Connection direction and state |
| `threshold` | Limit how often an alert fires |

The `flow` keyword makes rules more precise. A value of `established,to_server` matches traffic from a client after a TCP handshake. This reduces false positives. The `nocase` keyword ignores case. The `depth` and `offset` keywords limit the search area.

## 7. Practical examples in an authorized lab

### Example A: validate a simple rule

```bash
# Write a local rule file for a lab exercise.
cat > /labs/local.rules <<'EOF'
alert tcp any any -> any 80 (msg:"LAB HTTP GET observed"; content:"GET"; sid:1000001; rev:1;)
EOF

# Test the configuration and rules.
suricata -T -c /etc/suricata/suricata.yaml -S /labs/local.rules -v
```

If the test passes, Suricata prints a success message. A parse error names the line that failed.

### Example B: replay a synthetic capture

```bash
# Read a packet capture you created in your lab.
suricata -c /etc/suricata/suricata.yaml -S /labs/local.rules \
  -r /labs/traffic.pcap -l /labs/suri-logs
```

Use a capture from your own lab traffic. Do not publish captures that contain real credentials.

### Example C: inspect alerts

```bash
# Show the fast alert log.
cat /labs/suri-logs/fast.log

# Show part of the structured event log.
head -n 5 /labs/suri-logs/eve.json
```

Each line in `fast.log` contains a timestamp, an alert message, and the addresses. `eve.json` contains one JSON object per event with more detail.

## 8. Output format and interpretation

`fast.log` is a simple text log. One line per alert. It includes the action, signature id, message, protocol, source, and destination. It is easy to read but limited.

`eve.json` is the main structured log. Each line is a JSON object. Event types include alert, flow, dns, http, tls, and stats. Use `jq` to query it.

```bash
# Count alerts by signature in a lab log.
jq -r 'select(.event_type=="alert") | .alert.signature' /labs/suri-logs/eve.json | sort | uniq -c
```

`stats.log` records packet and decoder counters. Check it to confirm Suricata is seeing traffic. Zero packets there means a capture or interface problem, not a rule problem.

## 9. Common errors

| Error or symptom | Likely cause | Fix |
|---|---|---|
| Config test fails | Syntax error in yaml | Read the first error line |
| Rule parse error | Missing semicolon or bad option | Check the rule text |
| No alerts on live interface | Interface sees no traffic | Check span port or promiscuous mode |
| No alerts on pcap | Rule does not match traffic | Inspect the capture first |
| `sid` warning | Duplicate id | Choose a unique local id |
| High false positive count | Rule too broad | Add `flow` and more `content` |
| `eve.json` missing | Output disabled | Check the yaml outputs section |

## 10. Troubleshooting

Run `suricata -T` first. It catches syntax errors before you process traffic. Next check `stats.log` for packet counts. If counts are zero, fix capture or interface settings. If counts are high but alerts are zero, inspect the traffic with tcpdump or Wireshark. Confirm the protocol and payload are present.

Then test the rule in isolation. Use a capture with a known GET request. A simple rule should fire. If it does, add keywords one at a time. This method tells you which option caused the failure.

## 11. Security considerations

- Run in IDS mode until you trust your rules.
- Keep rule sets updated from official sources only.
- Limit local rule ids to your allocated range.
- Logs contain addresses and payload details. Store them securely.
- Use synthetic captures in exercises. Do not share captures with real data.
- If you enable IPS, test each rule in a lab first.

## 12. Limitations

Suricata sees what the interface gives it. Encrypted traffic hides payload content. Rules only match known patterns. A signature-based system misses new attacks. High traffic rates need tuning and hardware planning. False positives are common with broad rules. Alert volume does not equal risk.

## 13. A repeatable learning workflow

1. Create a capture of simple lab traffic.
2. Write one local rule with a unique sid.
3. Validate the configuration with `-T`.
4. Replay the capture with `-r`.
5. Read `fast.log` and confirm one alert.
6. Query `eve.json` with `jq`.
7. Add a `flow` keyword and compare results.
8. Save the rule and a short explanation of what it matched.

## 14. Key terms

An IDS is a system that detects suspicious traffic. An IPS is a system that can also block traffic. A rule is a pattern that describes traffic of interest. A signature id is a unique number for a rule. A decoder parses a protocol. A span port copies traffic to a monitoring interface.

A false positive is an alert for benign traffic. A false negative is a missed detection. A pcap is a saved packet capture. Structured output means each event has named fields. Use these terms when you write a detection note.

## 15. Study questions

Question: Why validate with `-T` first? Answer: It catches rule and config errors before you spend time on traffic capture.

Question: What does `sid` do? Answer: It identifies a rule uniquely. Alert logs use it to name the source of an alert.

Question: Why add `flow:established,to_server`? Answer: It limits the rule to client-to-server traffic in an established connection. This reduces false positives.

Question: What is the value of `eve.json`? Answer: It gives structured events that you can query and feed to other tools.

Question: Why check `stats.log`? Answer: It shows whether Suricata saw any packets. Zero packets means the problem is capture, not rules.

## 16. Summary

Suricata turns rules into alerts over observed traffic. Start with a simple local rule and a capture you created. Validate before you run. Confirm alerts in both the text and JSON logs. Add precision with flow and content keywords. Keep the system in detection mode in a lab until you understand each alert. Detection engineering is about reducing noise while keeping coverage.

## 18. Common mistakes and how to avoid them

A learner often reads a cheat sheet too quickly. The Suricata topic rewards slow reading. Write down what each command does before you run it. Predict the result. Then compare your prediction with the real result. That habit turns a list of steps into understanding.

- Mistake 1. Running commands without knowing the target. Write the lab scope first.
- Mistake 2. Copying a flag without reading its meaning. Look up every flag once.
- Mistake 3. Trusting tool output as proof. Verify a result with a second method.
- Mistake 4. Using real data in a practice exercise. Use synthetic values only.
- Mistake 5. Skipping the error section. Read the error before you change settings.
- Mistake 6. Forgetting to clean up. Remove lab files, containers, and sessions.
- Mistake 7. Ignoring version differences. Check the installed version before you script.
- Mistake 8. Treating the tool as the goal. The goal is to understand the underlying idea.

Each mistake has a simple fix. Slow down. Write notes. Use a lab you control. These habits apply to Suricata and to every other tool in this vault.

## 19. Verifying your work in a lab

Use this checklist when you practise Suricata. It keeps the exercise safe and repeatable.

1. Confirm the lab is isolated from production networks.
2. Write the scope in plain text and keep it beside you.
3. Check the tool version and record it.
4. Create synthetic input before you run a command.
5. Run the smallest useful example first.
6. Read the output line by line and explain each field.
7. Change one setting and observe the difference.
8. Force one error and read the message.
9. Record the command, the output, and your conclusion.
10. Delete temporary files and restore the lab to its starting state.

The tenth step matters as much as the first. A clean lab gives the same result next time. If you skip cleanup, a later exercise may fail for reasons you cannot see. Keep a short journal with a date, a command, and one sentence of interpretation.

## 20. Where this fits in the wider course

The Suricata material connects to several other parts of the vault. The theory lives in `04-Cryptography/`, `07-Web-Security/`, or `11-Identity-and-Access-Management/` depending on the subject. The practical side connects to `08-Penetration-Testing/`, `09-Digital-Forensics/`, and `14-Practical-Labs-and-CTFs/`. Read the related note when a term in this cheat sheet is unclear. A cheat sheet is a quick reminder. It is not a full explanation.

Standards and reference material live in `15-References-and-Resources/Documentation/`. Use those notes when you need the exact wording of a specification. Use this cheat sheet when you need the command syntax at hand. Keeping the two roles separate makes both more useful.

## 21. Quick reference checklist

| Check | What to look for |
|---|---|
| Scope | Only lab targets are listed |
| Version | Tool version is recorded |
| Input | Synthetic data is used |
| Syntax | Flags match the installed version |
| Output | Every field is understood |
| Error | One failure case was tested |
| Cleanup | Files and sessions are removed |

Print this table or copy it into your lab journal. Tick each row before you finish a session. A missed row is usually the cause of a confusing result later.

## 22. Self-test questions

Question: What is the first thing to check before running a tool? Answer: Confirm the target is inside your lab scope.

Question: Why record the tool version? Answer: Flags and defaults change. A command from a guide may not match your installation.

Question: Why use synthetic data? Answer: It avoids exposing real credentials or personal information.

Question: What should you do with an unfamiliar flag? Answer: Read the help output and write down its meaning before using it.

Question: Why test a failure case? Answer: Error messages teach the limits of the tool and help you troubleshoot later.

Question: What makes a cheat sheet useful? Answer: It is short enough to scan and accurate enough to trust. Both come from verification.


## References

- [Suricata Documentation](https://docs.suricata.io/en/latest/) — Open Information Security Foundation. Accessed 2026-11-27.

Related vault paths: `03-Network-Security/`, `09-Digital-Forensics/`, `15-References-and-Resources/Cheat-Sheets/Zeek-Cheat-Sheet.md`.
