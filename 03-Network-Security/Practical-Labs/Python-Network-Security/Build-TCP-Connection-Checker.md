---
title: "Lab: Build a TCP Connection Checker"
aliases:
  - TCP Checker Lab
  - Python TCP Connection Checker
tags:
  - network-security
  - python
  - lab
  - tcp
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Lab: Build a TCP Connection Checker

> [!info]+ Key idea
>
> A TCP connection checker answers a simple but vital question: is a service listening on this port right now? By attempting a full TCP three-way handshake from Python's `socket` module, you get a definitive open/closed result, and you learn directly what SYN, SYN-ACK, and ACK mean on the wire.

> [!warning]+ Authorized checking only
>
> Check ports ONLY on hosts you own in `192.168.56.0/24`, such as your lab VM 192.168.56.20. Never run this against public addresses or systems you do not own. Repeated connection attempts to someone else's service can be interpreted as an attack.

## Title

Build a TCP Connection Checker: Sockets, the Three-Way Handshake, and Threaded Scanning

## Objective

You will write a complete Python program that uses the standard-library `socket` module to attempt TCP connections to a list of ports on your own lab host, report which are open, and log results with the `logging` module. You will add simple threading for speed, explain the three-way handshake that underlies each check, and capture the traffic in Wireshark to see your own SYN packets.

## Difficulty

Intermediate. You need Python basics and a solid grasp of TCP from `[[TCP]]` in `01-Networking-Fundamentals/`; see also [[Port-Scanning]] in this domain.

## Learning Outcomes

After completing this lab you will be able to:

- Explain how `socket.connect()` triggers the TCP three-way handshake.
- Use Python's `socket` module with timeouts to test whether a port is open.
- Interpret the OS behaviour on success (connected) and failure (refused / timed out).
- Add threading with `concurrent.futures` to check many ports efficiently.
- Capture and interpret your own SYN/SYN-ACK/ACK packets in Wireshark.
- Apply the tool only to authorised lab hosts and explain the legal boundary.

## Prerequisites

- Python 3.11+ and a venv (as in previous Python labs).
- A lab VM you own at 192.168.56.20 with SSH (22) running and an unused port such as 9999 to observe a refusal.
- `tcpdump` or Wireshark to capture the handshake on your own traffic.
- Understanding of TCP flags and the three-way handshake.

## Required Tools

| Tool | Purpose | Assumed version |
|---|---|---|
| Python 3.11 | Runtime | 3.11+ |
| `socket`, `logging`, `concurrent.futures` | Standard-library modules | bundled |
| `tcpdump` / Wireshark | Observe your own handshake | 4.99x / 4.x |
| Lab target VM | Host with known open port | Ubuntu 24.04 |

No third-party Python packages are required; this lab deliberately uses only the standard library, satisfying the requirement to use standard-library logging.

## Lab Environment

- Scanner VM: Ubuntu 24.04, 192.168.56.10, host-only network.
- Target VM you own: 192.168.56.20, SSH on port 22 open, port 9999 closed.
- Capture interface `enp0s8` on the scanner to watch its own outgoing SYNs and replies.
- All addresses in private range 192.168.56.0/24; no production connectivity.

## Network Topology

```mermaid
sequenceDiagram
    participant SC as Your checker (192.168.56.10)
    participant TG as Your target (192.168.56.20)
    SC->>TG: SYN to port 22
    TG->>SC: SYN-ACK
    SC->>TG: ACK (handshake complete -> open)
    SC->>TG: SYN to port 9999
    TG->>SC: RST (no listener -> closed)
```

The diagram shows two checks: an open port completes the handshake; a closed port gets a TCP RST (reset) from the target. A filtered port would instead produce no reply and the client would time out.

## IP Addressing Plan

| Device | Interface | IP address | Purpose |
|---|---|---|---|
| Scanner VM | enp0s8 | 192.168.56.10 | Runs connection checker and capture |
| Target VM | host-only | 192.168.56.20 | Only authorised target |
| Open port | target | 192.168.56.20:22 | Expected open (SSH) |
| Closed port | target | 192.168.56.20:9999 | Expected closed |
| Scan scope | — | 192.168.56.20 only | Never expand beyond lab |

All addresses private. The checker's target list is fixed to the lab host.

## Safety Requirements

> [!warning+] Connect only to your own services
>
> Use 192.168.56.20 only. Do not point the checker at public IPs, shared services, or anything you do not administer. A connect scan leaves connection attempts in logs; on systems you do not own this is unauthorised activity.

- Confirm the target VM is yours and reachable before running.
- Keep port lists small and timeouts short so you do not flood even your own lab.
- Do not use this as a covert scanner; the educational goal is understanding TCP behaviour.
- Capture only your own scanner-to-target traffic; do not capture unrelated network traffic.
- Take a snapshot of the lab VMs before starting, as usual.

## Initial Configuration

1. Verify the target and its known ports from your own VM:

```bash
ping -c 2 192.168.56.20
```

Expected output: two replies. Errors: unreachable → check target power and host-only network.

2. Prepare the venv and workspace:

```bash
mkdir -p ~/netsec-python/tcp-checker && cd ~/netsec-python/tcp-checker
python3 -m venv venv && source venv/bin/activate
python -m pip install --upgrade pip
```

No packages to install; the script uses only the standard library.

3. Start a capture of your scanner's own traffic (run in one terminal, leave it running):

```bash
sudo tcpdump -i enp0s8 -c 40 -nn 'tcp and host 192.168.56.20' -w tcp-handshake.pcap
```

Purpose: record TCP packets between your scanner and target. Flags: `-i enp0s8` selects interface; `-c 40` stops after 40 packets; `-nn` disables name resolution; `'tcp and host 192.168.56.20'` is a capture filter; `-w` writes the file. Privileges: root. Expected output: `listening on enp0s8 ...`.

## Step-by-Step Procedure

1. Write the checker script `tcp_checker.py`:

```python
#!/usr/bin/env python3
"""TCP connection checker for an authorised lab host only.

Uses Python's standard-library socket to attempt full TCP handshakes.
Run with: python tcp_checker.py 192.168.56.20
"""
import argparse
import logging
import socket
from concurrent.futures import ThreadPoolExecutor

logging.basicConfig(level=logging.INFO, format="%(levelname)s: %(message)s")
TIMEOUT = 1.0                       # seconds to wait for each connection
PORTS = [21, 22, 23, 80, 443, 3389, 9999]   # small, lab-only port list

def check_port(host, port):
    """Return (port, 'open'|'closed'|'filtered') for one TCP port."""
    with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as sock:
        sock.settimeout(TIMEOUT)
        try:
            sock.connect((host, port))   # triggers SYN, SYN-ACK, ACK
            return port, "open"
        except ConnectionRefusedError:
            return port, "closed"        # target replied with RST
        except (socket.timeout, TimeoutError):
            return port, "filtered"      # no reply within timeout
        except OSError as exc:
            logging.debug("port %d OS error: %s", port, exc)
            return port, "filtered"

def main():
    parser = argparse.ArgumentParser(description="Check TCP ports on your lab host")
    parser.add_argument("host", help="authorised lab host, e.g. 192.168.56.20")
    args = parser.parse_args()
    host = args.host
    if not host.startswith("192.168.56."):
        logging.error("Refusing to scan outside the lab range 192.168.56.0/24")
        return
    logging.info("Checking %d TCP ports on %s", len(PORTS), host)
    with ThreadPoolExecutor(max_workers=5) as pool:
        results = list(pool.map(lambda p: check_port(host, p), PORTS))
    print(f"{'PORT':<8} STATE")
    for port, state in sorted(results):
        print(f"{port:<8} {state}")

if __name__ == "__main__":
    main()
```

Line-by-line explanation of the important parts:

- `import socket` brings in the standard-library networking interface; `from concurrent.futures import ThreadPoolExecutor` provides a simple thread pool.
- `TIMEOUT = 1.0` bounds how long each connection waits, keeping the lab scan quick and gentle. `PORTS` is a small fixed list; note 9999 is expected closed.
- `check_port()` creates a TCP socket with `socket.socket(socket.AF_INET, socket.SOCK_STREAM)` — IPv4 and TCP. The `with` statement ensures the socket closes automatically.
- `sock.settimeout(TIMEOUT)` makes blocking operations fail after one second.
- `sock.connect((host, port))` is the key call: the operating system sends a SYN, waits for SYN-ACK, and replies with ACK. If it returns, the handshake succeeded and the port is open.
- `ConnectionRefusedError` means the target sent a TCP RST — no service is listening, so the port is closed. `socket.timeout` means no reply arrived — the port may be filtered by a firewall. `OSError` catches other network errors conservatively as filtered, with a debug log.
- The `if not host.startswith("192.168.56.")` check is a guardrail: the script refuses targets outside the lab range, a simple scope control.
- `ThreadPoolExecutor(max_workers=5)` runs up to five checks in parallel; `pool.map` applies `check_port` to every port and collects results. Threading speeds up scans where many ports time out.
- `logging.info` records progress using the required standard-library logging module.

2. Run the checker against your own host:

```bash
python tcp_checker.py 192.168.56.20
```

Expected illustrative output:

```text
INFO: Checking 7 TCP ports on 192.168.56.20
PORT     STATE
21       closed
22       open
23       closed
80       open
443      closed
3389     closed
9999     closed
```

3. Try a forbidden target to see the guardrail work:

```bash
python tcp_checker.py 8.8.8.8
```

Expected output: `ERROR: Refusing to scan outside the lab range 192.168.56.0/24` and no packets sent. This demonstrates that scope control is built into the tool.

4. Stop the `tcpdump` capture (Ctrl+C) and inspect the handshake:

```bash
tcpdump -r tcp-handshake.pcap -nn -c 12
```

Expected illustrative output:

```text
IP 192.168.56.10.50000 > 192.168.56.20.22: Flags [S], seq 1000
IP 192.168.56.20.22 > 192.168.56.10.50000: Flags [S.], seq 2000, ack 1001
IP 192.168.56.10.50000 > 192.168.56.20.22: Flags [.], ack 2001
IP 192.168.56.10.50002 > 192.168.56.20.9999: Flags [S], seq 3000
IP 192.168.56.20.9999 > 192.168.56.10.50002: Flags [R], seq 0, ack 3001
```

The first three lines are the three-way handshake to the open port; the last two show a SYN answered by RST for the closed port.

## Commands

| Command | Purpose | Key flags | Privileges | Expected output | Common error |
|---|---|---|---|---|---|
| `ping -c 2 192.168.56.20` | Verify own target | `-c` count | none | two replies | unreachable |
| `tcpdump -i enp0s8 -c 40 'tcp and host 192.168.56.20' -w file.pcap` | Capture own handshake | `-i`, `-c`, filter, `-w` | root | listening/count | wrong interface |
| `python tcp_checker.py 192.168.56.20` | Run checker | host arg | user (venv) | port/state table | wrong path |
| `python tcp_checker.py 8.8.8.8` | Test scope guardrail | host arg | user | refusal message | — |
| `tcpdump -r file.pcap -nn` | Read capture | `-r`, `-nn` | none | packet lines | file missing |

## Scripts

The complete `tcp_checker.py` is in Step 1. It depends only on the Python standard library (`argparse`, `logging`, `socket`, `concurrent.futures`) and requires no pip installs. It checks only hosts beginning with `192.168.56.` as a scope guard. A defensive use case is a service availability monitor that periodically checks that expected ports (SSH, HTTPS) remain open on your own systems and alerts when one closes; an attacker could misuse identical code, which is why authorisation and scope limits matter. See [[Connection-Monitoring]] and [[Network-Monitoring-Scripts]].

## Expected Output

| Port | Expected state | TCP response observed |
|---|---|---|
| 22 | open | SYN-ACK then ACK (handshake completes) |
| 80 | open (if web installed) | SYN-ACK then ACK |
| 9999 | closed | RST from target |
| 21, 23, 443, 3389 | closed (typical) | RST, unless you installed those services |

The deliverable is a port/state table plus a packet capture proving the handshake. The core insight: a full connect check is definitive for open ports (the OS completed the handshake) and distinguishes closed (RST) from filtered (no reply) states, at the cost of leaving a completed connection in logs.

## Packet-Level Explanation

TCP header fields in the captured handshake:

| Field | SYN (client) | SYN-ACK (server) | ACK (client) | RST (closed port) |
|---|---|---|---|---|
| Source port | ephemeral (e.g. 50000) | 22 | 50000 | 9999 |
| Destination port | 22 | 50000 | 22 | 50000 |
| Sequence number | random ISN c | random ISN s | c+1 | 0 |
| Acknowledgment number | 0 | c+1 | s+1 | c+1 |
| Flags | SYN | SYN, ACK | ACK | RST, ACK |
| Window | client window | server window | client window | 0 |

Normal behaviour: SYN → SYN-ACK → ACK for a listening service. Abnormal behaviour: a SYN with no reply (filtered or host down), or RST for a port you expected open (service stopped). Defenders monitor for unusual connection patterns — many SYNs from one source suggest scanning — while attackers use the same technique for reconnaissance. Because the checker completes the handshake, its activity is visible in the target's connection logs, which is one reason it is a useful (if noisy) test. See [[SYN-Flood]] for the DoS abuse of half-open handshakes and the difference from a completed connect.

## Security Analysis

A TCP connect checker is a double-edged tool. For defenders it verifies service availability and can be part of a synthetic monitor. For attackers it is basic reconnaissance. The ethical line is authorisation: checking your own lab host is fine; scanning systems you do not own may violate laws or policies. The guardrail in the script reduces accidental misuse but is not a security control against a determined user who edits the code. Operationally, full connects are noisier than SYN scans (they complete handshakes and appear in application logs), but they need no raw-socket privileges, which is why this standard-library version is approachable. Limitations: a firewall that drops SYNs looks the same as a host that is down (both time out), and a service behind a load balancer may respond differently per request.

## Verification

- [ ] The checker ran inside the venv and reported port 22 as open on your own VM.
- [ ] Port 9999 was reported closed (RST observed in capture).
- [ ] The scope guardrail refused a public target with no packets sent.
- [ ] The capture shows SYN, SYN-ACK, ACK for the open port.
- [ ] The capture shows SYN then RST for the closed port.
- [ ] No address outside 192.168.56.0/24 was contacted.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| All ports reported filtered | Wrong IP or target down | Ping target; confirm 192.168.56.20 |
| Port 22 closed unexpectedly | SSH not running on target | Start `sshd` on your target VM |
| Capture shows no packets | Wrong capture interface | Use the interface with 192.168.56.10 |
| `Permission denied` on tcpdump | Not root | Run `sudo tcpdump` |
| Script refuses lab host | IP does not start with 192.168.56. | Use the correct lab address |

## Cleanup

1. Stop the `tcpdump` capture if still running (Ctrl+C).
2. Deactivate the venv: `deactivate`. Optionally remove `tcp-handshake.pcap` if not needed; keep `tcp_checker.py`.
3. Power down lab VMs or leave them in the snapshotted state. No network configuration was changed.
4. Confirm no checker process remains: `pgrep -af tcp_checker.py` should print nothing.

## Questions

1. Why does `socket.connect()` completing mean a port is open, and what does `ConnectionRefusedError` indicate at the packet level?
2. How can you distinguish a closed port from a filtered one with this tool?
3. Why does the script refuse targets outside 192.168.56.0/24, and is that a security control or a convenience?
4. What is the trade-off between a full TCP connect check and a SYN scan?
5. How would you turn this into a service-availability monitor for your own systems?

## References

- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793) — IETF, 1981. Accessed 2026-11-23.
- [Python socket module documentation](https://docs.python.org/3/library/socket.html) — Python Software Foundation, current. Accessed 2026-11-23.
- [Python concurrent.futures documentation](https://docs.python.org/3/library/concurrent.futures.html) — Python Software Foundation, current. Accessed 2026-11-23.
- [Python logging documentation](https://docs.python.org/3/library/logging.html) — Python Software Foundation, current. Accessed 2026-11-23.
- [tcpdump(1) manual page](https://man7.org/linux/man-pages/man1/tcpdump.1.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [Nmap Reference Guide: TCP connect scan (`-sT`)](https://nmap.org/book/man-port-scanning-techniques.html) — Nmap Project, current. Accessed 2026-11-23.
