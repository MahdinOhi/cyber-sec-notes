---
title: Basic Network Scan Solution
aliases:
  - Basic Scan Walkthrough
tags:
  - penetration-testing
  - solution
  - network-scanning
type: solution
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Solutions
difficulty: beginner
---

# Basic Network Scan Solution

> [!info]+ Key idea
> This walkthrough shows how to plan, run, and interpret a basic authorized network scan in an isolated lab, with every command explained and all output clearly labeled as illustrative.

> [!warning]+ Authorized labs only
> Perform every action in this note on personal virtual machines, isolated lab networks, CTF platforms, or systems with written permission. Technical reachability never equals authorization. Do not scan, exploit, or alter public systems or third-party infrastructure.

> [!note]+ Platform availability
> Verify availability, account rules, and licensing for every named tool or lab platform before use.

## Scenario Recap

This solution matches [[Basic-Network-Scan-Scenario]]. The learner had to discover live hosts and open ports on a small isolated lab segment with written authorization. The scenario asked for host discovery, a TCP port scan, service detection, and a short report. It did not ask for exploitation. Open the scenario note first if you have not read it, because the scope statement there governs every action shown here.

The lab uses `192.168.56.0/24`. The attacker workstation is `192.168.56.10`. The in-scope targets are `192.168.56.20`, `192.168.56.30`, and `192.168.56.40`. Any other address is out of scope. Before running a command, confirm the virtual switch is internal only and that no adapter is bridged to a public network. Record the snapshot names and the session start time in the activity log.

## Prerequisites and Lab Setup

You need Nmap installed on the attacker workstation and a terminal. Install it from the operating system package manager if needed. On a Debian based system the illustrative command is `sudo apt-get install -y nmap`. Confirm the version with `nmap --version`. Record the version because scan output and script names change between releases.

Read the tool help with `nmap --help` before running a scan. The help lists the scan types and timing options. You should be able to state what `-sS`, `-sT`, `-sV`, `-O`, and `-p` do before using them. If a flag is unclear, do not use it. A tester who runs unknown flags is a risk to the engagement.

Finally, write the target list by hand in the activity log. A hand written list is a simple control against scanning the wrong range. Do not rely on memory.

## Validation Approach

The walkthrough follows the same order as the scenario. Each step has a purpose, a command, illustrative output, and an interpretation. The output shown here is illustrative and was not captured from a real run. You must capture your own output in the lab and interpret it yourself. Copying the illustrative output into evidence would be fabrication.

```mermaid
flowchart TD
  A["Confirm scope and isolation"] --> B["Discover live hosts"]
  B --> C["Scan TCP ports on live hosts"]
  C --> D["Detect service versions"]
  D --> E["Verify ambiguous results"]
  E --> F["Record evidence and report"]
```

The diagram shows why order matters. Host discovery narrows the target set. Port scanning finds entry points. Version detection turns port numbers into technologies. Verification removes tool artifacts. Reporting turns facts into a deliverable. Do not skip a stage.

## Step 1: Confirm scope and isolation

### Why this step

Before sending packets you must prove the lab is isolated. A scan that escapes the virtual switch could touch a public system and violate the engagement. The routing table tells you whether a default route exists. This is a read only check.

### Command

```bash
ip route
ip addr show | grep 'inet '
```

### Illustrative output (NOT_TESTED)

```text
default via 192.168.56.1 dev eth0
broadcast 192.168.56.255 dev eth0  scope link
src 192.168.56.10 dev eth0  scope link
```

### Interpretation

The output shows a lab range. In this fictional lab the default route points to an internal lab gateway only. Confirm with the instructor that the gateway has no public uplink. If a public interface appears, stop and do not scan. Record the exact output and the check time in the activity log.

### Common errors and limits

A missing route is not proof of isolation. It may mean the interface is down. Verify the virtual switch setting in the virtualization manager as a second source.

## Step 2: Discover live hosts

### Why this step

Host discovery answers a narrow question. Which of the named addresses respond? Narrowing first avoids a full port scan of dead addresses and reduces log volume. Use a ping sweep against the explicit in-scope list, not the whole subnet.

### Command

```bash
nmap -sn 192.168.56.20 192.168.56.30 192.168.56.40
```

### Illustrative output (NOT_TESTED)

```text
Nmap scan report for 192.168.56.20
Host is up (0.00041s latency).
Nmap scan report for 192.168.56.30
Host is up (0.00038s latency).
Nmap scan report for 192.168.56.40
Host is up (0.00044s latency).
```

### Interpretation

All three named hosts respond. The latencies are sub millisecond, which is typical on a virtual switch. If an address is missing, record it as down and do not probe it further. The host list now becomes the input to the port scan.

### Common errors and limits

Some hosts block ICMP. A host that does not answer a ping may still be alive. If the letter permits, a TCP probe to a likely open port is a reasonable second check. Keep it to one or two ports.

## Step 3: Scan TCP ports

### Why this step

A port scan finds which transport ports accept connections. The `-sT` flag performs a full TCP connect scan, which is reliable and does not need raw packet privileges. The `-p-` flag tests all 65,535 ports. The explicit host list keeps the scan inside scope.

### Command

```bash
nmap -sT -p- 192.168.56.20 192.168.56.30 192.168.56.40
```

### Illustrative output (NOT_TESTED)

```text
PORT    STATE  SERVICE
22/tcp  open   ssh
80/tcp  open   http
445/tcp open   microsoft-ds
8080/tcp closed http-proxy
```

### Interpretation

The output is consolidated across hosts for illustration. An open port means a service accepted a connection. A closed port means no service is listening. A filtered port would mean a firewall dropped the probe. Record the exact state for each port and host. Do not convert a closed port into a finding.

### Common errors and limits

A full port scan can be slow. If it takes too long, restrict the range to well known ports and record that limitation. Increasing timing aggressively can produce inaccurate results and extra logs.

## Step 4: Detect service versions

### Why this step

Port numbers alone are weak evidence. Version detection probes open ports and reads banners to name the software and release. The `-sV` flag performs this probe. The result turns a port number into a technology that can be checked against advisories later.

### Command

```bash
nmap -sV -sT -p 22,80,445 192.168.56.20 192.168.56.30
```

### Illustrative output (NOT_TESTED)

```text
PORT    STATE SERVICE      VERSION
22/tcp  open  ssh          OpenSSH 8.9p1
80/tcp  open  http         lab-web/1.0
445/tcp open  microsoft-ds Samba 4.x
```

### Interpretation

The versions are clues, not proof. A banner can be changed by an administrator. Record each version with the command that produced it. A version string becomes a finding only after you compare it with a vendor advisory and confirm the product in another way.

### Common errors and limits

If a version line says `unknown`, that is a valid result. Do not guess the product from the port number. Mark it ambiguous and move on.

## Step 5: Verify ambiguous results

### Why this step

Verification separates facts from tool artifacts. If Nmap reports a service that seems unlikely, confirm with an independent command. A `curl` request against an HTTP port is a simple second source. This step prevents false findings from entering the report.

### Command

```bash
curl -sI http://192.168.56.30/ | head -n 5
```

### Illustrative output (NOT_TESTED)

```http
HTTP/1.1 200 OK
Server: lab-web/1.0
Content-Type: text/html
```

### Interpretation

The response confirms an HTTP service and agrees with the Nmap banner. The server header matches the version string. You can now record the web service as confirmed with two sources. If the second source disagreed, you would mark the service ambiguous and exclude it from findings.

### Common errors and limits

A header can be spoofed. Two agreeing tools raise confidence but do not prove the underlying software. State the limit in the report.

## Consolidated Command Reference

| Step | Command | Purpose | Key flags |
|---|---|---|---|
| 1 | `ip route` | Confirm isolation | none |
| 2 | `nmap -sn <targets>` | Discover live hosts | `-sn` no port scan |
| 3 | `nmap -sT -p- <targets>` | Scan all TCP ports | `-sT` connect scan, `-p-` all ports |
| 4 | `nmap -sV -sT -p ...` | Detect versions | `-sV` version probe |
| 5 | `curl -sI http://...` | Confirm HTTP independently | `-I` headers only |

Write one row of this table into your notebook for every command you actually run. A table that does not match your activity log is a sign that you forgot to record a step.

## Findings and Severity

A basic scan usually produces exposure observations rather than vulnerabilities. A verbose `Server` header is information disclosure. An SSH service on a lab host is an exposure, not a finding by itself. Write a finding only when you can state an affected asset, a precondition, an observation, and an impact.

If you assign a CVSS v4.0 score, use the current metric names. The Base vector includes Attack Requirements. User Interaction uses Passive or Active. There is no Scope metric. Read [[CVSS-v4.0]] before scoring. A low severity information disclosure should not be inflated to look important. Business context belongs in a separate sentence.

## Evidence and Reporting

Capture each command output to a named file with `tee`, for example `nmap -sV -sT -p 22,80,445 192.168.56.20 | tee scan-dc-version.txt`. Do not edit the file. Write an interpretation note that names the command, the target, the time, and one sentence of meaning.

The report needs a scope section, a host table, a service table, and a short findings section. The scope section names the three in-scope addresses. The host table lists which addresses responded. The service table lists port, service, version, and evidence file. The findings section contains only verified exposures. State in the limitations that no exploitation was performed.

## Remediation and Verification

For a verbose banner finding, recommend removing or genericizing the header. Verify after remediation with the same `curl -I` command and confirm the value changed. For an unnecessary open port, recommend disabling the service or restricting it with a host firewall. Verify with the same Nmap port command and confirm the state changed to filtered or closed.

A verification step must be read only and repeatable. Avoid recommending a rebuild of the host for a header issue. The smallest change that removes the risk is the best recommendation.

## Cleanup

Close terminal sessions and stop any running scan. Remove temporary files that are not part of the evidence set. The instructor restores the virtual machine snapshots. Record the snapshot names and restore time. Do not clear logs on any target. Confirm the virtual switch is still internal only and write the cleanup note.

## Common Pitfalls

Scanning the whole subnet is the most common error because it may include out of scope hosts. Trusting a banner as proof of software is the second. Using a CVSS v3 vector in a v4.0 report is the third. Forgetting to record tool versions is the fourth. Running an aggressive timing template and getting inaccurate port states is the fifth.

Learners also write findings that claim compromise from an open port. An open port is exposure, not compromise. Keep language precise.

## Discussion Questions

1. Why does host discovery come before port scanning?
2. What does a filtered port state mean, and how does it differ from closed?
3. Why is a banner not proof of the underlying software?
4. Which step in this walkthrough prevents false findings?
5. How would the report change if one target were out of scope?

## Why the Method Works

A network scan assessment works because each observation narrows the next question. You start with an authorization boundary, then collect facts, then interpret those facts, and only then decide what to report. The target `192.168.56.20` is in a lab, so every fact you collect is reproducible. In a real engagement the same order protects the client from unnecessary traffic and protects you from claims you cannot support.

The first principle is that a tool output is not a conclusion. Nmap, a proxy, or a directory query returns data shaped by its own logic. A scanner may report a finding because a version string matched a rule. A proxy may show a request because the browser sent it. Your job is to state what the tool observed, compare it with a second source, and then decide whether a finding exists. This habit is the difference between a list of tool output and a professional assessment.

The second principle is that order creates evidence. A host discovery scan narrows the address set, a port scan narrows the service set, and version detection narrows the advisory set. When you follow that order, a reviewer can retrace your reasoning. When you skip a step, the report contains gaps that the reader must fill with assumptions. Assumptions are not evidence.

The third principle is that the smallest sufficient action is the best action. In the lab you can repeat a command, but in a real engagement every request creates logs and may affect service. A narrow query that answers the question is better than a broad sweep that produces noise. Prefer focused commands, record them precisely, and stop when the question is answered.

These three principles explain why this walkthrough uses native commands and read only checks. The lab is deliberately designed so you never need credential access, destructive payloads, or out of scope activity to reach a correct conclusion. If you feel that a step requires one of those, you have chosen the wrong method rather than found a necessary action.

## Command Flags in Detail

Before you run a command you should be able to explain every flag. The table below lists the flags used most often in this walkthrough. Keep a similar table in your own notebook and add a row for any new flag you use.

| Flag | Meaning and why it matters |
|---|---|
| `-sn` | Ping sweep without port scan; finds live hosts |
| `-sT` | Full TCP connect scan; reliable without raw packet rights |
| `-sV` | Version probe; turns a port number into a technology |
| `-p-` | All TCP ports; use only when time allows |
| `-I` | Header only request; avoids downloading a body |

Read the manual page for each tool before relying on its output. A flag that is harmless in one context can be intrusive in another. For example, a version probe sends extra packets and a broad port range increases scan time. In the lab these effects are small. On a production network they may matter.

A closed port and a filtered port are different states. A closed port has no listener. A filtered port was dropped by a device. Neither is a vulnerability. Report states, not interpretations of states.

Another detail is output format. Tools change their output between releases. Record the tool version with every evidence set. If a reviewer runs a newer version and sees different formatting, the version record explains the difference. Never rewrite captured output to make it look cleaner. Put interpretation in a separate note instead.

Finally, remember that a command is evidence only when it is tied to a target and a time. Write the full command line, the target address, and the session time into the activity log. A command without those details cannot be reproduced by a reviewer.

## Troubleshooting and False Signals

Things will not always go as expected. The lab may be misconfigured, a service may be stopped, or a tool may return an unfamiliar error. The correct response is to record the observation and investigate within the activity list. Do not guess and do not broaden the scope.

If a host does not answer, check that the virtual machine is powered on and that the address matches the letter. If a scan is slow, reduce the port range and record the limitation. If a version line says unknown, keep it unknown.

A false signal is a result that looks meaningful but is not. A repeated banner line is not two findings. A refused query is not an empty result. A service name from a port number is not proof of software. A default route is not proof of internet access. Each of these errors turns a careful assessment into a misleading report. When you see one of these patterns, write what actually happened instead of what you expected.

Another common source of error is state drift between sessions. If you split the assessment across two days, the lab may have been reset. Compare the current output with your earlier baseline before continuing. If they disagree, restore the documented snapshot and repeat the observation. Record that you did so.

When a command fails, capture the error. Do not suppress standard error in evidence files. An error message often explains the failure and becomes part of the interpretation. A clean looking evidence file that hides a failure is worse than a messy one that tells the truth.

## Defensive View and Retest

Every technique in this walkthrough has a defensive counterpart. Understanding that side helps you write recommendations that an administrator can actually apply.

Host firewall rules and service inventory both help. An administrator can compare the scan result with the documented inventory and investigate any unexpected listener. Logging connection attempts on the lab gateway would make the scan visible to a defender.

A good recommendation names three things. It names the affected asset, the change that removes the risk, and a read only check that proves the change worked. Without the asset the owner cannot find it. Without the change the note is advice rather than a task. Without the check nobody can verify completion.

The retest is a separate authorized activity. Even in a lab you should write a short retest note that lists the checks you will repeat. A retest uses the same harmless commands as the original assessment. It does not use new access or new payloads. After a service is disabled, the same port scan should show the port closed or filtered. After a header change, the same header request should show the new value.

The executive summary should not contain the retest details. It should say that remediation was recommended and that verification is planned. The technical appendix carries the exact checks. This separation keeps the summary readable for a manager while preserving detail for an engineer.

Finally, report limitations honestly. State what was not tested, which accounts were not used, and which settings could not be read. A short limitations section builds more trust than an aggressive claim that everything was checked.

## Evidence Quality Checklist

Before you finish, check the evidence set against this list. A reviewer will apply the same questions.

- Does every finding cite a raw file that exists in the evidence folder?
- Does every raw file name the target, the tool, and the topic?
- Does every interpretation note state the command, the target, and the time?
- Is there exactly one measured result per evidence file?
- Are tool versions recorded somewhere in the package?
- Are session values, tokens, and credential-like strings absent from the report?
- Is the activity log complete for the network scan work on `192.168.56.20`?
- Does the limitations section match what the evidence actually shows?

If any answer is no, fix the package before delivering the report. A single uncited claim can cause a reviewer to doubt the whole assessment. A small, clean evidence set is stronger than a large folder of unexplained output.

Keep the original captured files unchanged. If you need to annotate, write a separate interpretation note. If you need to redact a value, create a redacted copy and keep the original inside the lab. This preserves the chain of custody for the network scan observations.

## Worked Severity Example

Severity is where many learners overstate results. Use a fixed routine. First state the affected asset. Second state the precondition. Third state the observation. Fourth state the impact. Only then choose a CVSS v4.0 Base vector.

A verbose HTTP header on a lab host has a precondition that the attacker can send a request and an observation that a version string is returned. The impact is reduced reconnaissance effort. That supports a low severity finding, not a claim of code execution.

Remember the current CVSS v4.0 rules. Attack Requirements is a Base metric. User Interaction uses Passive or Active values. Scope is retired, and impact is split between the vulnerable system and subsequent systems. Do not reuse a vector from an older report without checking it against the current specification.

Write the justification in words next to the vector. A vector alone does not tell a reader why each metric was chosen. If a metric depends on a lab condition that would not exist in production, say so. Business context is separate from the technical score. A low severity finding on a critical business system may deserve earlier attention than a medium finding on an isolated test host.

This routine keeps the network scan findings proportional. It also makes them useful. An administrator can read the precondition and understand exactly when the issue matters. That is more valuable than a dramatic label with no supporting detail.

## Cross-References

- Matching scenario: [[Basic-Network-Scan-Scenario]]
- Method: [[Nmap-for-Enumeration]], [[TCP-Port-States]], [[Scanning-Techniques-Concepts]]
- Reporting: [[Findings-Structure]], [[CVSS-v4.0]]

## References

- [Nmap Reference Guide](https://nmap.org/book/man.html) - Nmap Project. Accessed 2026-11-26.
- [NIST Special Publication 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) - NIST. 2008. Accessed 2026-11-26.
- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793) - IETF. 1981. Accessed 2026-11-26.
- [MITRE ATT&CK T1046: Network Service Discovery](https://attack.mitre.org/techniques/T1046/) - MITRE. Accessed 2026-11-26.
- [CVSS v4.0 Specification](https://www.first.org/cvss/v4.0/) - FIRST. 2023. Accessed 2026-11-26.
