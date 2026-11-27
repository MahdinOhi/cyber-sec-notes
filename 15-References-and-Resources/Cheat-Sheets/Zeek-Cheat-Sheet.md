---
title: Zeek Cheat Sheet
module: References and Resources
category: Cheat Sheets
resource_type: cheat-sheet
difficulty: Advanced
status: ACTIVE
last_verified: 2026-11-27
tags: [cheat-sheet, network-security, zeek, network-analysis, logs]
url: https://docs.zeek.org/en/latest/
related_modules: ["03-Network-Security", "09-Digital-Forensics", "13-Security-Research-and-Case-Studies"]
---

# Zeek Cheat Sheet

> [!info]+ Key idea
>
> Zeek is a network analysis framework that turns traffic into structured logs and events. It is not a signature scanner by default. Use it to understand what happened on a lab network.

## 1. Topic and purpose

Zeek, formerly called Bro, is an open-source network analysis tool. It watches traffic and writes detailed logs about connections, DNS queries, HTTP requests, TLS handshakes, and files. It also provides a scripting language. You can write scripts that react to events.

The main difference from a signature tool is emphasis. Suricata asks whether traffic matches a rule. Zeek asks what the traffic is. Both are useful. Zeek logs give context that helps you understand alerts.

Zeek is common in security operations centres and research labs. In this vault it supports network security and forensics study. All examples here use synthetic lab traffic.

> [!note]+ Scope
>
> Zeek observes traffic. It does not block traffic. Run it on a lab interface or feed it a packet capture you created.

## 2. Prerequisites

- Linux with Zeek installed from the official repository or source.
- A lab network interface or a synthetic packet capture file.
- Basic knowledge of TCP, UDP, DNS, HTTP, and TLS. See `01-Networking-Fundamentals/`.
- Familiarity with tab-separated text files and basic command-line tools.
- A dedicated log directory for each exercise.

## 3. Architecture and event flow

Zeek reads packets, decodes protocols, and generates events. Scripts subscribe to events. The default scripts write logs. Custom scripts can add notices.

```mermaid
flowchart TD
  A["Packets from interface or pcap"] --> B["Protocol analysers"]
  B --> C["Events"]
  C --> D["Default scripts write logs"]
  C --> E["Custom scripts add notices"]
  D --> F["conn.log dns.log http.log ssl.log"]
```

The diagram shows why Zeek is flexible. The same event stream feeds default logs and your own logic. You do not need to modify the core to add detection.

## 4. Command and flag summary

| Command | Syntax | Purpose |
|---|---|---|
| Live analysis | `zeek -i eth0` | Analyse traffic from an interface |
| Local scripts | `zeek -i eth0 local` | Load the site configuration |
| Offline analysis | `zeek -r capture.pcap` | Analyse a saved capture |
| Load a script | `zeek -r capture.pcap script.zeek` | Add a custom script |
| Set log directory | `zeek -r capture.pcap LogDir=/labs/zeek-logs` | Change output location |
| Print events | `zeek -r capture.pcap -C` | Ignore checksums |
| Parse check | `zeek -a parse script.zeek` | Check script syntax |
| Deployment | `zeekctl deploy` | Apply a production configuration |

The `-i` flag selects an interface. The `-r` flag reads a capture file. A trailing `local` loads the site policy scripts. A trailing script name loads your script. Check `zeek --help` for your installed version. Treat unchecked flags as `UNVERIFIED`.

## 5. Script syntax

Zeek scripts use a language with variables, events, and records. A minimal script prints one line for each HTTP request.

```text
event http_request(c: connection, method: string, original_URI: string,
                   unescaped_URI: string, version: string)
    {
    print fmt("LAB HTTP %s %s", method, original_URI);
    }
```

```text
Generic event form:
event EVENT_NAME(parameters) { BODY }
```

The `event` keyword declares an event handler. The parameters describe the connection and request. The `print` statement writes output. The `fmt` function builds a formatted string. This script is illustrative. Confirm event signatures against the documentation for your Zeek version.

## 6. Parameters and settings explained

| Setting | Example | Meaning |
|---|---|---|
| `Log::default_rotation_interval` | `1hr` | How often logs rotate |
| `LogDir` | `/labs/zeek-logs` | Directory for log files |
| `Site::local_nets` | `{ 192.168.56.0/24 }` | Networks considered local |
| `HTTPS::ports` | `{ 443/tcp }` | Ports treated as HTTPS |
| `Notice::mail_dest` | empty | Where notices are sent |

The `Site::local_nets` setting matters. It tells Zeek which addresses are inside your network. Many scripts use it to decide direction. Set it before you interpret results.

## 7. Practical examples in an authorized lab

### Example A: analyse a synthetic capture

```bash
# Create a log directory and analyse a capture from your own lab.
mkdir -p /labs/zeek-logs
zeek -r /labs/traffic.pcap local LogDir=/labs/zeek-logs

# List the logs that were created.
ls -1 /labs/zeek-logs
```

Expected files include `conn.log`, `dns.log`, and `http.log`. Some files may be absent if the traffic did not contain that protocol.

### Example B: read connection logs

```bash
# Show selected columns from conn.log.
zeek-cut ts uid id.orig_h id.orig_p id.resp_h id.resp_p service < /labs/zeek-logs/conn.log
```

`zeek-cut` selects named columns from a Zeek log. The header lines start with `#`. The tool skips them automatically.

### Example C: run a custom script

```bash
# Save the http_request script from section 5 as /labs/lab-http.zeek.
# Then run it against the capture.
zeek -r /labs/traffic.pcap /labs/lab-http.zeek
```

The printed lines appear on the terminal. This confirms that the event fired. Use this method to learn event names before you build complex logic.

## 8. Output format and interpretation

Zeek logs are tab-separated files. The first lines begin with `#` and describe the columns. Each following line is one event or connection. `conn.log` records each connection with addresses, ports, bytes, and duration.

`dns.log` records queries and answers. `http.log` records methods, hosts, URIs, and status codes. `ssl.log` records TLS versions and certificate details. `files.log` describes transferred files. `notice.log` holds notices raised by scripts. `weird.log` holds unusual protocol behaviour.

A connection with bytes sent but none received may be a scan. A DNS query for a long random name may be suspicious. Both need context. Treat each observation as a clue, not a conclusion.

## 9. Common errors

| Error or symptom | Likely cause | Fix |
|---|---|---|
| Empty log directory | Capture has no traffic | Check the pcap file |
| Script parse error | Missing braces or wrong event name | Fix syntax and recheck |
| No `dns.log` | Capture has no DNS | Generate lab DNS traffic |
| Checksum warnings | Capture offloading | Use `-C` for analysis only |
| `permission denied` on interface | Need elevated rights | Run with proper privileges in the lab |
| Missing columns | Wrong `zeek-cut` names | Read the `#fields` header |
| No notices | Script not loaded | Add the script name to the command |

## 10. Troubleshooting

First confirm the capture contains traffic with tcpdump or Wireshark. If it does, run Zeek without `local` to isolate default behaviour. Then add `local`. If a custom script fails, run the parse check. Read the first error line.

For interface capture, confirm the interface name. Check that your user can capture packets. Checksum warnings are common with hardware offloading. The `-C` flag disables checksum validation, which is acceptable for offline analysis of a lab capture.

## 11. Security considerations

- Analyse captures from your own lab only.
- Logs contain addresses, host names, and sometimes URLs with tokens. Store them securely.
- Do not publish raw logs without review.
- Keep a separate log directory per exercise to avoid mixing results.
- Set `Site::local_nets` correctly before drawing conclusions about direction.

## 12. Limitations

Zeek cannot inspect encrypted payloads. TLS logs show metadata, not contents. It depends on protocol analysers. Unknown protocols produce limited logs. Long captures consume disk space quickly. Scripts need maintenance when protocol behaviour changes. Zeek describes traffic; it does not decide whether traffic is malicious.

## 13. A repeatable learning workflow

1. Create a small capture with DNS and HTTP traffic in your lab.
2. Set `Site::local_nets` for the lab network.
3. Run Zeek in offline mode with `local`.
4. List the logs and note which ones exist.
5. Read `conn.log` with `zeek-cut`.
6. Read `dns.log` and identify one query.
7. Run the custom script and confirm the event fires.
8. Write a short summary of what the logs show.

## 14. Key terms

An event is a named occurrence that scripts can handle. A log is a structured record of observed activity. A protocol analyser parses one protocol. A notice is a message raised by a script. A pcap is a packet capture file. `zeek-cut` is a tool that selects log columns.

A connection is a conversation between two endpoints. A field is one named column in a log. A script is a file of Zeek language code. An offloaded checksum is a checksum calculated by hardware. Use these terms in a network analysis report.

## 15. Study questions

Question: How does Zeek differ from a signature IDS? Answer: Zeek produces descriptive logs and events. A signature IDS matches known patterns and produces alerts. They answer different questions.

Question: Why set `Site::local_nets`? Answer: It defines which addresses are local. Many scripts use it to decide direction and scope.

Question: What does `zeek-cut` do? Answer: It prints selected columns from a Zeek log. It reads the header to find field names.

Question: Why start with offline analysis? Answer: A capture is repeatable. You can run the same analysis many times while learning.

Question: What can `ssl.log` tell you without decryption? Answer: It shows the TLS version, cipher, and certificate metadata. It does not show encrypted content.

## 16. Summary

Zeek turns traffic into readable logs and events. Start with a small capture from your own lab. Learn the main logs before writing scripts. Use `zeek-cut` to explore fields. Add custom event handlers only when you understand the event stream. Zeek works best next to a signature tool. Together they give both context and alerts.

## 18. Common mistakes and how to avoid them

A learner often reads a cheat sheet too quickly. The Zeek topic rewards slow reading. Write down what each command does before you run it. Predict the result. Then compare your prediction with the real result. That habit turns a list of steps into understanding.

- Mistake 1. Running commands without knowing the target. Write the lab scope first.
- Mistake 2. Copying a flag without reading its meaning. Look up every flag once.
- Mistake 3. Trusting tool output as proof. Verify a result with a second method.
- Mistake 4. Using real data in a practice exercise. Use synthetic values only.
- Mistake 5. Skipping the error section. Read the error before you change settings.
- Mistake 6. Forgetting to clean up. Remove lab files, containers, and sessions.
- Mistake 7. Ignoring version differences. Check the installed version before you script.
- Mistake 8. Treating the tool as the goal. The goal is to understand the underlying idea.

Each mistake has a simple fix. Slow down. Write notes. Use a lab you control. These habits apply to Zeek and to every other tool in this vault.

## 19. Verifying your work in a lab

Use this checklist when you practise Zeek. It keeps the exercise safe and repeatable.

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

The Zeek material connects to several other parts of the vault. The theory lives in `04-Cryptography/`, `07-Web-Security/`, or `11-Identity-and-Access-Management/` depending on the subject. The practical side connects to `08-Penetration-Testing/`, `09-Digital-Forensics/`, and `14-Practical-Labs-and-CTFs/`. Read the related note when a term in this cheat sheet is unclear. A cheat sheet is a quick reminder. It is not a full explanation.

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

- [Zeek Documentation](https://docs.zeek.org/en/latest/) — Zeek project. Accessed 2026-11-27.

Related vault paths: `03-Network-Security/`, `09-Digital-Forensics/`, `15-References-and-Resources/Cheat-Sheets/Suricata-Cheat-Sheet.md`.
