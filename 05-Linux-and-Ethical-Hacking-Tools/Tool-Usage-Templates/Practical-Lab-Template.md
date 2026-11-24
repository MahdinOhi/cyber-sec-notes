---
title: Practical Lab Template
aliases:
  - Practical Lab Template
  - Lab Exercise Template
tags:
  - template
  - lab
  - linux
  - ethical-hacking
type: template
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Practical Lab Template

> [!info]+ Key idea
> Every lab in this domain uses the same twenty-one sections in the same order, so a learner always knows where to find the goal, the steps, the explanation, the safety rules, and the cleanup. This template preserves that order and fills each section with realistic example text.

> [!warning]+ Authorized scope
> Labs run only on local virtual machines, private ranges such as 192.168.56.0/24, intentionally vulnerable applications, prepared captures, generated hashes, or owned wireless equipment. Never scan public IPs, attack third-party wireless, or use real credentials.

## 1. Purpose of this template

A lab is where theory becomes skill. The template exists to make every lab complete and predictable. A learner should never have to guess what the exercise is for, whether the environment is safe, what the expected result looks like, or how to undo the work afterwards. By forcing twenty-one headings in a fixed order, the template turns those questions into checkboxes.

The order itself carries meaning. The first eight sections define the exercise before anyone types a command. The middle sections carry out the work and record what happened. The last sections explain why it happened, analyse the security meaning, verify success, and clean up. A lab that skips the safety or cleanup section is unfinished, no matter how interesting the steps are.

This template is intentionally strict. The twenty-one sections must appear exactly as named and in exactly the order given in the style guide. You may add subheadings inside a section but you may not rename, merge, reorder, or omit a section. The worked example below shows a short lab that follows the rule fully.

## 2. When to use this template

Use this template for every practical exercise in the domain: Linux command and scripting labs, reconnaissance and scanning labs, packet capture labs, web testing labs, password auditing labs, exploitation labs, and wireless labs. Use it for a single short exercise or a longer multi-part lab; the headings stay the same either way.

Do not use this template for a concept note, a command reference, or a report. A lab produces evidence; a report presents that evidence to a reader. When a lab ends, point the learner to the matching report template such as [[Reconnaissance-Report-Template]] or [[Packet-Analysis-Report-Template]].

## 3. The template structure

The block below is the canonical skeleton. It contains all twenty-one required H2 headings in exact order, each filled with realistic example text for a short Nmap lab on a private network. Keep the headings exactly as written when you create a real lab.

```text
## Lab Title
Lab 03: Host Discovery and Port Scanning on an Isolated Network

## Objective
Discover live hosts and open TCP ports on a local lab VM using Nmap, then
export the result for later analysis.

## Difficulty
Beginner. Assumes basic knowledge of IP addresses and TCP ports.

## Learning Outcomes
After this lab a learner can explain host discovery, run a SYN scan, interpret
port states, and export results to XML.

## Prerequisites
Completion of the Linux command line notes and the Nmap overview. A host VM
and one target VM must be running.

## Required Tools
Nmap 7.95, Ubuntu 24.04 attack VM, a vulnerable target VM, and a text editor.

## Environment
Host-only network 192.168.56.0/24. Attack VM at 192.168.56.10 and target VM
at 192.168.56.20. No bridge to the internet is needed during the exercise.

## Network Topology
Attack VM 192.168.56.10 connects through a host-only virtual switch to target
VM 192.168.56.20. The physical host is not a scan target.

## Safety Requirements
Take a VM snapshot before starting. Scan only 192.168.56.0/24. Do not scan the
host machine, the gateway, or any public address. Stop if the target becomes
unresponsive.

## Initial State
Both VMs are powered on, networking is host-only, and no scan has been run.

## Step-by-Step Procedure
1. Confirm the target responds to a ping from the attack VM.
2. Run a host discovery scan on the lab range.
3. Run a SYN scan against the single target address.
4. Export the result to an XML file in the home directory.

## Commands and Scripts
ping -c 3 192.168.56.20
nmap -sn 192.168.56.0/24
nmap -sS -p 1-1000 192.168.56.20
nmap -sS -p 1-1000 -oX ~/lab03-scan.xml 192.168.56.20

## Expected Output
The ping shows three replies. The discovery scan lists one live host. The SYN
scan lists open ports such as 22 and 80. The XML file exists and is non-empty.

## Technical Explanation
Host discovery uses ICMP and TCP probes to decide whether a host is alive. A
SYN scan sends a SYN packet and watches the reply. A SYN-ACK indicates an open
port, a RST indicates a closed port, and no reply suggests filtering.

## Security Analysis
A SYN scan is quieter than a full TCP connect scan because it does not complete
the handshake, but it still sends many packets and appears in target logs.
Detection and remediation belong in the report that follows this lab.

## Verification
Check the file with ls -l ~/lab03-scan.xml and count hosts with grep. Re-run the
discovery scan to confirm the same host is still present.

## Common Errors
If no host is found, check that both VMs are on the same host-only network. If
a permission error appears, confirm the scan was run with the required privileges.

## Troubleshooting
If the target stops responding, pause the lab, restore the snapshot, and reduce
the scan speed before continuing.

## Cleanup
Remove the generated XML file or move it into the lab evidence folder. Power off
both VMs and restore the pre-lab snapshot if the environment will be reused.

## Knowledge Check
Explain why a SYN scan does not complete the TCP handshake. Name one sign a
defender could use to detect this scan.

## References
Nmap Reference Guide, Nmap Project, https://nmap.org/book/man.html, accessed 2026-11-25.
```

## 4. How to fill each section

### 4.1 Sections one through eight: define before acting

Lab Title gives the exercise a short name and number so results can be filed later. Objective is one or two sentences stating the outcome, not the activities. Difficulty names the assumed level and any prior knowledge. Learning Outcomes list two to four abilities the learner should gain, written as actions such as explain, run, interpret, or export.

Prerequisites name the notes the learner must have read and the machines that must be running. Required Tools lists exact tool versions and operating systems. Environment records the network type, the addresses, and whether internet access is needed. Network Topology describes how the machines connect and names which machine is out of scope. These sections prevent the most dangerous lab mistake: starting before the boundary is clear.

### 4.2 Section nine: safety requirements

Safety Requirements is the most important section in the lab. It names the exact address range in scope, the snapshot requirement, the behaviour that should stop the exercise, and the prohibition on public targets. For wireless labs it names the owned access point or prepared capture. For password labs it states that hashes are generated, not real. For web labs it names the local vulnerable application. Never write this section as a general reminder; make it specific to the lab.

### 4.3 Sections ten through thirteen: initial state, steps, commands, output

Initial State describes the world before the first command, so a learner can tell whether the environment is ready. Step-by-Step Procedure is a numbered list of actions in the order they must happen. Commands and Scripts repeats those actions as exact commands, each with a short explanation in the surrounding note. Expected Output describes success in words before showing any illustrative text. If output is shown, label it illustrative unless you captured it yourself.

### 4.4 Sections fourteen through eighteen: explain, analyse, verify, recover

Technical Explanation is the teaching heart of the lab. It explains the mechanism behind the commands: what packets were sent, what the tool inferred, and why the result looks the way it does. Security Analysis explains what the technique means for defence, including detection signals and remediation. Verification gives a concrete check that the lab succeeded, ideally using a second command. Common Errors lists realistic symptoms with causes and fixes. Troubleshooting handles the cases where the environment itself has failed, such as a crashed VM or a lost network adapter.

### 4.5 Sections nineteen through twenty-one: finish well

Cleanup is compulsory and specific. It says what to delete, what to archive, what to power off, and what snapshot to restore. Knowledge Check asks two or three questions that require understanding rather than recall, such as explaining a mechanism or naming a detection signal. References lists five to ten primary sources with the access date 2026-11-25. Do not end a lab without all three.

## 5. Worked example

The excerpt above is already a small filled lab. Its value is in showing how terse each section can be while remaining complete. Notice that the Commands and Scripts section lists four real commands with no invented output, that Safety Requirements names a single private range, that Security Analysis promises detection and remediation in the report, and that Cleanup tells the learner exactly what to remove.

When you adapt the example, change the tool and target but keep the shape. For a password lab, Initial State mentions a generated hash file and Safety Requirements forbids real credentials. For a wireless lab, Environment names an owned access point and Network Topology identifies the capture file instead of a live radio link. The headings never change.

A short Mermaid flowchart can help in the Technical Explanation section when the lab has several stages. For example, a capture workflow might move from interface to filter to capture file to display filter to finding. Keep labels short and quoted, and never put a semicolon inside a node. Use a diagram only when it clarifies the sequence; do not add one for decoration.

## 6. Common mistakes to avoid

The most frequent error is omitting or reordering a section, which breaks the domain convention and confuses a learner who expects a fixed layout. The second is writing an empty placeholder such as a bracketed instruction instead of real example content. The third is skipping Safety Requirements or Cleanup. The fourth is presenting invented output as if it were captured. The fifth is choosing a public target in an example. Every one of these is caught by the validation pass, so avoid them at the drafting stage.

## 7. Safety and ethics reminder

A lab is an authorized exercise only because its boundary is explicit. State that boundary at the top of the note and repeat it in Safety Requirements. Remind the reader that a snapshot is a safety device, not a convenience. Where the lab demonstrates an attack, include detection and remediation in the Security Analysis section and point to the matching report template such as [[Vulnerability-Assessment-Report-Template]] or [[Exploit-Analysis-Report-Template]]. Never encourage a learner to extend a lab beyond its stated range.

## Adapting the twenty-one sections to different lab categories

The headings never change, but their content shifts with the category of the lab. In a Linux command lab, Environment describes a single VM and Network Topology may be a short statement that no second machine is needed. In a reconnaissance lab, Environment names the private range and Network Topology names both the attack VM and the target VM with their addresses. In a wireless lab, Environment names the owned access point and the capture interface, and Network Topology identifies whether the exercise uses live radio or a prepared file.

Security Analysis is the section that changes most across categories. In a command lab it explains how a permission or process mechanism protects the system. In an attack lab it names the log entries a defender would see and the control that would have prevented the action. In a password lab it explains why a slow salted hash resists the demonstrated attack. In a packet lab it explains what an observer could infer from the captured traffic. Writing this section from the defender's point of view keeps every lab balanced.

Knowledge Check should ask questions that require transfer rather than recall. A good question asks the learner to predict what would change if the target were patched, if the network range were different, or if a control were enabled. A weak question asks for a definition that is already written in Technical Explanation. Cleanup must be specific to the artefacts the lab created, such as capture files, hash files, sessions, or generated reports.

## Pre-save validation checklist

Count the H2 headings in the fenced template block and confirm there are twenty-one and that they match the required order exactly. Check that Safety Requirements names an authorized range or a prepared artefact, and that Cleanup names concrete files or snapshots. Verify that Commands and Scripts contains real commands with language identifiers and that Expected Output describes success in words. Confirm that no section is empty, that no placeholder text remains, and that every reference entry ends with Accessed 2026-11-25.

## References

- Kali Linux Documentation — Offensive Security, current. https://www.kali.org/docs/. Accessed 2026-11-25.
- Nmap Reference Guide — Nmap Project, current. https://nmap.org/book/man.html. Accessed 2026-11-25.
- OWASP Web Security Testing Guide — OWASP, current. https://owasp.org/www-project-web-security-testing-guide/. Accessed 2026-11-25.
- MITRE ATT&CK — MITRE, current. https://attack.mitre.org/. Accessed 2026-11-25.
- Wireshark User Guide — Wireshark Foundation, current. https://www.wireshark.org/docs/wsug_html_chunked/. Accessed 2026-11-25.
- Hashcat documentation — Hashcat Project, current. https://hashcat.net/wiki/. Accessed 2026-11-25.
- Metasploit Framework Documentation — Rapid7, current. https://docs.metasploit.com/. Accessed 2026-11-25.
- Linux man-pages project — Linux Kernel Organization, current. https://www.kernel.org/doc/man-pages/. Accessed 2026-11-25.
