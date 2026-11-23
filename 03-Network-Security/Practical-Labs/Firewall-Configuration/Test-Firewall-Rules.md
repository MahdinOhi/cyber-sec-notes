---
title: Test Firewall Rules Lab
aliases:
  - Firewall Rule Testing Lab
  - Firewall Verification Exercise
tags:
  - network-security
  - firewalls
  - testing
  - verification
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Test Firewall Rules Lab

> [!info]+ Key idea
>
> A firewall rule is only as good as the test that proves it works. In this lab you build a test matrix of allowed and blocked flows, execute it against a lab firewall with `nc`, `curl`, `ping`, `nmap`, and `tcpdump`, and record evidence that each rule behaves as intended — while keeping a console rollback path.

## Title

Testing firewall rules systematically: a test matrix, positive and negative cases, stateful verification, and packet-level evidence.

## Objective

By the end of this lab you will be able to:

1. Design a test matrix that covers allowed flows, denied flows, and edge cases.
2. Execute positive and negative tests with common Linux tools and interpret the results.
3. Verify stateful behaviour, including replies to outbound connections.
4. Capture packets to distinguish a silent drop from an explicit reject.
5. Document a before-and-after ruleset with evidence and roll back safely from the console.

The theory behind this lab is in [[Firewall-Troubleshooting]], [[Firewall-Rules]], and [[Stateful-Inspection]].

## Difficulty

Intermediate. The tests are straightforward; the discipline of recording and interpreting evidence is the real skill.

## Learning Outcomes

After this lab you can explain the difference between a drop and a reject at the packet level, build a repeatable test matrix, verify that an allow rule works for the intended source and only that source, confirm that reply traffic is handled by connection tracking, and produce an evidence-backed test report.

## Prerequisites

- [[Create-Linux-Firewall-Rules]] or [[Configure-Nftables-Lab]] for building rules.
- [[Allow-Selected-Services-Network]] for a service allow list to test.
- [[TCP]] and [[ICMP]] fundamentals from `01-Networking-Fundamentals/`, plus Nmap basics where available.
- Console access to the firewall VM and snapshot capability.

## Required Tools

- `fw-vm` (Ubuntu 24.04 LTS, `192.168.56.20`) with nftables 1.0.x, `mgmt-vm` (`192.168.56.10`), and `test-vm` (`192.168.56.30`).
- A lab service on `fw-vm`: SSH (22), HTTP (8000), and a closed port (23) for negative tests.
- Tools: `nc` (netcat), `curl`, `ping`, `nmap`, `tcpdump`, and `nft`.
- Hypervisor console and snapshot, plus dummy credentials `labuser` / `Lab-Only-Password-123`.

## Lab Environment

> [!warning]+ Isolation and lockout warning
>
> Snapshot the firewall VM (`fw-test-clean`) and keep a console session open. Use only `192.168.56.0/24` and the dummy credentials `labuser` / `Lab-Only-Password-123`. Never test firewall behaviour against public IPs or third-party systems — all targets are lab VMs. Keep the SSH allow for `192.168.56.10` in place before any policy change, and roll back with the console or snapshot if a test unexpectedly breaks access.

The firewall host starts with a permissive ruleset. You will load a known test ruleset, run the matrix, record results, and then change one rule to observe how the results shift — proving that the tests actually detect change.

## Network Topology

```mermaid
flowchart LR
    M["mgmt-vm 192.168.56.10<br/>expected ALLOW"] -->|"SSH, HTTP, ICMP"| F["fw-vm 192.168.56.20<br/>nftables"]
    T["test-vm 192.168.56.30<br/>expected DENY"] -->|"same tests"| F
    F --> C["Capture point on fw-vm<br/>tcpdump"]
    C --> R["Test report matrix"]
    Note["Positive and negative tests use<br/>identical tools from different sources"]
```

The diagram shows the key idea: the tool is the same in both cases, so the only variable is the source address and the rule that matches it.

## IP Addressing Plan

| Role | Address | Tests | Expected result |
|---|---|---|---|
| Management | `192.168.56.10` | SSH 22, HTTP 8000, ping, closed port 23 | allow, allow, allow, deny |
| Test source | `192.168.56.30` | SSH 22, HTTP 8000, ping | deny, deny, allow |
| Firewall host | `192.168.56.20` | local loopback | allow |
| Capture | `fw-vm` `enp0s8` | all inbound packets | evidence |

All addresses are private lab addresses; the closed port 23 has no service listening, which lets you distinguish firewall drops from application refusals.

## Safety Requirements

- Snapshot before loading any ruleset and confirm you can restore it from the console.
- Never point `nc`, `curl`, `ping`, or `nmap` at a public IP or a system you do not own.
- Keep testing bounded: single connections and short scans, no flooding or stress tools.
- Keep the SSH allow rule for `192.168.56.10` in every ruleset you load.
- Use only the private `192.168.56.0/24` range and the dummy credentials `labuser` / `Lab-Only-Password-123`.
- Record the exact command and output for each test so results are reproducible.

## Initial Configuration

Save the baseline and prepare the test ruleset:

```bash
# Purpose: preserve the known-good ruleset and start a lab service.
sudo nft list ruleset > ~/test-before.txt
python3 -m http.server 8000 --bind 192.168.56.20 &
```

The HTTP server provides a lab service on TCP 8000. Expected: `Serving HTTP on 192.168.56.20 port 8000`. Verify from `mgmt-vm` with `curl -s http://192.168.56.20:8000/` before filtering.

Load the test ruleset (see Scripts), then confirm SSH from `mgmt-vm` still works before running the rest of the matrix.

## Step-by-Step Procedure

1. Run the baseline tests with the permissive ruleset and record results — all connections should succeed.
2. Load the test ruleset with `nft -c -f` then `nft -f`. Keep the console open.
3. Run the test matrix from `mgmt-vm`: SSH, HTTP, ping, and closed port 23. Record each result.
4. Run the same tests from `test-vm`. Record each result.
5. Capture packets on `fw-vm` during one allowed and one denied test: `sudo tcpdump -i enp0s8 -w ~/fw-tests.pcap 'tcp port 22 or tcp port 8000 or icmp'`.
6. Analyse the capture: for a denied SYN, confirm there is no SYN/ACK; for an allowed SYN, confirm SYN/ACK and the completed handshake.
7. Verify stateful behaviour: from `fw-vm`, run `curl -s http://192.168.56.80` to a lab host and confirm the reply is accepted by the established/related rule without an explicit inbound allow.
8. Change one rule — for example remove the HTTP allow — and re-run the HTTP tests. Confirm the test matrix detects the change. Re-load the ruleset afterwards.
9. Save results as a table with expected and actual columns and note any mismatch.
10. Restore the baseline ruleset and confirm connectivity returns.

## Commands

| Command | Purpose | Syntax and key flags | Privileges | Expected output / errors |
|---|---|---|---|---|
| `nc -vz HOST PORT` | Test TCP reachability | `-v` verbose, `-z` zero-I/O | User | `succeeded` or `timed out`/`refused` |
| `curl -s -o /dev/null -w "%{http_code}" URL` | Test HTTP and print status | `-s` silent, `-o` discard, `-w` format | User | `200` or `000` on failure |
| `ping -c 2 HOST` | Test ICMP | `-c` count | User | 2 replies or 100% loss |
| `nmap -sT -p 22,8000 HOST` | Confirm port states | `-sT` connect scan, `-p` ports | User | `open`, `closed`, or `filtered` |
| `tcpdump -i IFACE -w FILE FILTER` | Capture evidence | `-i` interface, `-w` file | `sudo` | Packet count on exit |
| `tshark -r FILE -Y FILTER` | Read the capture | `-r` read, `-Y` display filter | User | Matching packets |
| `nft -c -f FILE` / `nft -f FILE` | Validate and load rules | `-c` check, `-f` file | `sudo` | No output on success |
| `ssh -o ConnectTimeout=5 labuser@HOST` | Test SSH with a short timeout | `-o ConnectTimeout` bounds the wait | User | shell prompt or `Connection timed out` |

Verification: every test row must have an expected and actual result; any mismatch triggers investigation with `nft list ruleset` and the capture before proceeding.

## Scripts

The test ruleset `~/test-rules.nft`:

```nft
#!/usr/sbin/nft -f
# Authorized lab use only: ruleset under test.
table inet testfw {
    chain input {
        type filter hook input priority 0; policy drop;
        iif "lo" accept
        ct state established,related accept
        ct state invalid drop
        ip saddr 192.168.56.10 tcp dport 22 ct state new counter accept
        ip saddr 192.168.56.10 tcp dport 8000 ct state new counter accept
        ip protocol icmp icmp type echo-request accept
        log prefix "LAB-TEST-DROP " counter drop
    }
    chain forward {
        type filter hook forward priority 0; policy drop;
    }
    chain output {
        type filter hook output priority 0; policy accept;
    }
}
```

Explanation: SSH and HTTP are allowed only from `192.168.56.10`; ICMP is allowed from anywhere for diagnostics; all other inbound traffic is logged and dropped. OUTPUT remains ACCEPT so the host can initiate connections. Validate with `nft -c -f ~/test-rules.nft` and load with `nft -f ~/test-rules.nft`. Expected: SSH and HTTP from `mgmt-vm` work; the same tests from `test-vm` fail; ping works from both.

Test matrix template (fill in the Actual column with your results):

| ID | Source | Test | Expected | Packet-level signature |
|---|---|---|---|---|
| T1 | `192.168.56.10` | `nc -vz 192.168.56.20 22` | allow | SYN/ACK then ACK |
| T2 | `192.168.56.10` | `curl http://192.168.56.20:8000/` | allow | HTTP 200 |
| T3 | `192.168.56.10` | `ping -c 2 192.168.56.20` | allow | ICMP echo reply |
| T4 | `192.168.56.10` | `nc -vz 192.168.56.20 23` | deny | no reply (silent drop) |
| T5 | `192.168.56.30` | `nc -vz 192.168.56.20 22` | deny | no SYN/ACK |
| T6 | `192.168.56.30` | `curl http://192.168.56.20:8000/` | deny | no SYN/ACK |
| T7 | `192.168.56.30` | `ping -c 2 192.168.56.20` | allow | ICMP echo reply |
| T8 | `fw-vm` | `curl http://192.168.56.80` | allow | outbound SYN, reply via conntrack |

Rule order for the INPUT chain:

| Order | Match | Verdict | Test that exercises it |
|---|---|---|---|
| 1 | loopback | accept | local processes |
| 2 | established,related | accept | T8 replies |
| 3 | invalid | drop | malformed packets (no test) |
| 4 | mgmt, TCP 22, NEW | accept | T1 |
| 5 | mgmt, TCP 8000, NEW | accept | T2 |
| 6 | ICMP echo request | accept | T3, T7 |
| 7 | any | log + drop | T4, T5, T6 |

## Expected Output

Illustrative results (Ubuntu 24.04 tools, lab ruleset loaded):

```text
T1 mgmt -> fw  nc 22        : succeeded
T2 mgmt -> fw  curl 8000    : 200
T3 mgmt -> fw  ping         : 2 received, 0% packet loss
T4 mgmt -> fw  nc 23        : timed out
T5 test -> fw  nc 22        : timed out
T6 test -> fw  curl 8000    : 000
T7 test -> fw  ping         : 2 received, 0% packet loss
T8 fw -> lab web            : page body received
```

Illustrative Wireshark/TShark evidence for T5:

```text
No.  Time     Source            Destination       Protocol  Info
1    0.000   192.168.56.30     192.168.56.20     TCP       51000 > 22 [SYN]
2    0.003   192.168.56.30     192.168.56.20     TCP       51000 > 22 [SYN] Retransmission
```

The absence of a SYN/ACK and the presence of retransmissions show a silent drop. If you see RST instead, the packet was rejected by the host rather than dropped by the firewall — investigate rule verdicts.

## Packet-Level Explanation

The table compares the packet signatures of a drop and a reject, which your capture should distinguish.

| Aspect | Silent drop (this lab) | Explicit reject | Application refusal |
|---|---|---|---|
| Firewall verdict | `drop` | `reject with icmp type port-unreachable` | n/a |
| Reply to SYN | none | ICMP port unreachable | TCP RST |
| Wireshark view | SYN retransmissions | ICMP error after SYN | RST after SYN/ACK |
| `nc` result | `timed out` | `connection refused` or unreachable | `refused` |
| Information leaked | none | port is known to be filtered/closed | service exists but refuses |

For an allowed SYN from `192.168.56.10` to port 22, the firewall accepts it and the host returns SYN/ACK, so the client completes the handshake. For T5 the SYN matches no allow rule and hits `log prefix "LAB-TEST-DROP " counter drop`, so no reply is sent; the client retransmits until timeout. For T8, the outbound SYN is allowed by OUTPUT ACCEPT; its reply matches `ct state established,related` on INPUT, so a separate inbound allow rule is unnecessary. This is the defining behaviour of a stateful firewall and is why the test matrix includes an outbound case.

## Security Analysis

Testing matters because a rule can be syntactically valid yet semantically wrong — for example allowing the wrong source or using UDP where TCP is required. The root cause this lab addresses is unverified configuration: without positive and negative tests, a firewall may be either too permissive or too restrictive without anyone noticing.

Strengths of a matrix approach include repeatability and clear evidence of both allowed and denied traffic. Limitations include coverage: a small matrix cannot prove every possible packet combination, and tools like `nc` only test the paths you think to include. Automated regression testing of rulesets is the natural extension for a production environment. Operationally, always test from at least two sources — one permitted and one not — and always capture packets for at least one denied flow so you can prove the verdict rather than infer it from a command's output. Combine testing with the audit in [[Audit-Firewall-Rules-Network]] for a complete assurance cycle.

## Verification

- All eight matrix rows have recorded expected and actual results matching the table.
- T1 and T2 succeed only from `192.168.56.10`; T5 and T6 fail from `192.168.56.30`.
- T3 and T7 succeed, confirming the ICMP rule works for both sources.
- T8 succeeds via connection tracking with no explicit inbound rule.
- `tcpdump` evidence shows SYN/ACK for allowed flows and retransmissions without SYN/ACK for denied flows.
- Removing the HTTP allow rule causes T2 to fail, proving the test detects rule changes; reloading restores it.
- The catch-all drop counter increases by the number of denied test packets.
- After restoring `~/test-before.txt`, `nft list ruleset` matches the baseline and SSH still works.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `nc` says refused instead of timed out | Service not listening or RST from host | Check `ss -lntp` on `fw-vm` and the rule verdicts |
| Every test fails after loading rules | SSH allow missing or wrong source | From console run `nft -f ~/test-before.txt` and correct the rules |
| Ping fails from all sources | ICMP rule missing or wrong type | Add `ip protocol icmp icmp type echo-request accept` |
| T8 reply is dropped | `established,related` rule missing | Add it near the top of the INPUT chain |
| Capture shows no packets | Wrong interface or capture filter | Check `ip link show` and use a simpler filter such as `tcp` |
| Drop counter does not increase | Tests not reaching firewall | Verify source IPs and that the ruleset is loaded |

## Cleanup

1. Stop the HTTP server with Ctrl-C and remove `~/fw-tests.pcap` if not needed for a report.
2. From the console, restore the baseline: `sudo nft delete table inet testfw` then `sudo nft -f ~/test-before.txt`, or restore the snapshot.
3. Confirm `nft list ruleset` matches `~/test-before.txt` and SSH from `mgmt-vm` still works.
4. Delete `~/test-rules.nft`, `~/test-before.txt`, and the test matrix file if not needed for a report.
5. Shut down the VMs and restore the `fw-test-clean` snapshot on the firewall VM.

## Questions

1. Why include both positive and negative tests in a firewall test matrix?
2. What packet-level difference distinguishes a drop from a reject?
3. Why does test T8 prove stateful behaviour?
4. What is the value of deliberately changing a rule and re-running the tests?
5. Why must all test targets be lab VMs rather than public addresses?

## References

- [NIST SP 800-41 Rev. 1: Guidelines on Firewalls and Firewall Policy](https://doi.org/10.6028/NIST.SP.800-41r1) — NIST, 2009. Accessed 2026-11-23.
- [nftables wiki](https://wiki.nftables.org/wiki-nftables/index.php/Main_Page) — netfilter project, current. Accessed 2026-11-23.
- [Nmap documentation: Port scanning basics](https://nmap.org/book/man-port-scanning-basics.html) — Nmap project, current. Accessed 2026-11-23.
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark, current. Accessed 2026-11-23.
- [RFC 792: Internet Control Message Protocol](https://www.rfc-editor.org/rfc/rfc792) — IETF, 1981. Accessed 2026-11-23.
