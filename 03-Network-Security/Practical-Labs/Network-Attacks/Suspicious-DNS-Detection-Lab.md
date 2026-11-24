---
title: Suspicious DNS Detection Lab
aliases:
  - DNS Tunneling Detection Lab
  - Malicious DNS Detection Exercise
tags:
  - network-security
  - network-attacks
  - dns
  - detection
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Suspicious DNS Detection Lab

> [!info]+ Key idea
>
> DNS is often allowed through firewalls, so attackers use it for command and control (C2) and data exfiltration. In this defensive lab you generate a small number of benign suspicious-looking queries against a lab resolver, detect them with a Suricata rule and a Python log analyser, and then mitigate with resolver policy and egress filtering.

## Title

Detecting suspicious DNS in a lab: high-entropy subdomains, unusual record types, and NXDOMAIN bursts, with a Suricata rule and Python analyser.

## Objective

By the end of this lab you will be able to:

1. Explain how DNS can be abused for tunneling, beaconing, and exfiltration, and what packet-level traces it leaves.
2. Generate a controlled set of benign suspicious queries against a lab resolver only.
3. Write and test a Suricata rule that alerts on long, high-entropy query names.
4. Analyse a DNS log with Python and score queries by name length, entropy, and NXDOMAIN rate.
5. Mitigate with resolver rate limiting, egress filtering, and monitoring, and explain the limits of each.

The theory behind this exercise is in [[Suspicious-Traffic-Detection]], [[DNS-Monitoring]], [[DNS-Tunneling]], and [[DNS]].

## Difficulty

Intermediate to advanced. You should understand DNS records, be comfortable with Python, and have basic Suricata familiarity. All detection logic is explained step by step.

## Learning Outcomes

After this lab you can list the observable features of DNS abuse, compute Shannon entropy for a DNS label, write a detection rule with a threshold, build a simple scoring script, and describe a layered mitigation strategy. You will also understand why a single indicator produces false positives and why correlation reduces them.

## Prerequisites

- [[DNS]] and [[UDP]] from `01-Networking-Fundamentals/`.
- [[DNS-Spoofing-Lab]] for DNS message structure; this lab focuses on traffic patterns rather than forged answers.
- Python 3.11+ basics (functions, dictionaries, the `math` module).
- Basic Suricata concepts from [[Network-Signature-Based-Detection]], including rules and `fast.log`.
- Basic Linux command-line skills.

## Required Tools

- Three Ubuntu 24.04 LTS VMs on a host-only network: `client-vm` (`192.168.56.20`), `resolver-vm` (`192.168.56.53`) running `dnsmasq` or `unbound`, and `sensor-vm` (`192.168.56.10`) running Suricata and Zeek.
- `dnsutils` (`dig`) on the client, `suricata` 7.x and `zeek` 6.x on the sensor, Python 3.11+.
- Dummy credentials `labuser` / `Lab-Only-Password-123` on all VMs.
- Optional: a prepared DNS log if you cannot generate traffic live.

## Lab Environment

> [!warning]+ Isolation is mandatory
>
> Use only a host-only virtual network and a lab resolver you control. Take snapshots (`dns-detect-clean`) before starting. Use only `192.168.56.0/24`, the fictional `.test` domain (RFC 6761), and the dummy credentials `labuser` / `Lab-Only-Password-123`. Never send queries to a public resolver, never use real exfiltration tools against real services, never collect real credentials, and never capture third-party traffic. The "suspicious" queries here are random-looking but fictional strings.

The client sends a small, bounded set of queries to the lab resolver. The sensor observes the same host-only segment and records alerts and logs. Because virtual switches may not mirror traffic between two VMs, run Suricata on the resolver VM or on a dedicated VM that is the client's configured resolver so it sees the queries.

## Network Topology

```mermaid
flowchart LR
    C["Client 192.168.56.20<br/>dig random labels"] -->|"UDP/53 queries"| R["Lab resolver 192.168.56.53"]
    R --> S["Sensor / logging VM<br/>Suricata + Zeek + Python"]
    S --> A["Alerts + DNS log"]
    A --> M["Mitigation:<br/>rate limit, egress filter, monitor"]
```

Place the sensor where it can see the queries — either on the resolver itself or on a VM that receives a copy of the traffic. The diagram shows the logical flow rather than a specific virtual switch feature.

## IP Addressing Plan

| Role | Hostname | IP address | Software | Purpose |
|---|---|---|---|---|
| Client | `client-vm` | `192.168.56.20` | `dig`, Bash | Generates bounded test queries |
| Resolver | `resolver-vm` | `192.168.56.53` | `dnsmasq`/`unbound` | Answers fictional `.test` names |
| Sensor | `sensor-vm` | `192.168.56.10` | Suricata 7.x, Zeek 6.x, Python | Detects and logs |
| Fictional zone | — | n/a | `tunnel.lab.test` | Never resolves publicly |

Every address is inside `192.168.56.0/24`; `.test` is reserved for testing so nothing on the real internet is affected.

## Safety Requirements

- Keep all queries and captures inside the lab network; do not query public resolvers such as `8.8.8.8`.
- Bound the experiment: generate a handful of queries (for example 20), not a flood.
- Snapshot before installing or changing Suricata/Zeek configuration, and restore afterwards.
- Do not install or use real DNS tunneling/exfiltration tools against any external service. The generated strings are harmless random labels.
- Use only the dummy credentials `labuser` / `Lab-Only-Password-123` and never capture real user traffic. Never target a public IP address or a third-party system.
- Treat the outputs as detection practice, not as a signature to copy blindly into production.

## Initial Configuration

On the resolver, configure a local zone for the fictional domain:

```bash
# Purpose: provide a lab-only authoritative answer for the test zone.
sudo apt install -y dnsmasq
echo "address=/tunnel.lab.test/192.168.56.80" | sudo tee /etc/dnsmasq.d/lab-dns.conf
sudo systemctl restart dnsmasq
dig @192.168.56.53 tunnel.lab.test A +short
```

Expected output is `192.168.56.80`. If `dig` times out, check `sudo ss -lunp | grep :53` and that no other service owns the port.

On the sensor, install Suricata and Zeek:

```bash
# Purpose: install the detection tools and verify versions.
sudo apt install -y suricata zeek
suricata --build-info | head -20
zeek --version
```

Expected output shows Suricata 7.x and Zeek 6.x build details. Install errors usually mean the repository is missing the `universe` component; enable it and retry `apt update`.

Set the client to use the lab resolver:

```bash
# Purpose: ensure all test queries go to the lab resolver.
echo "nameserver 192.168.56.53" | sudo tee /etc/resolv.conf
```

## Step-by-Step Procedure

1. Baseline first: from the client, run three ordinary queries (`dig @192.168.56.53 tunnel.lab.test A`, `dig @192.168.56.53 lab.example.test TXT`, and a query for a nonexistent lab name). Record that Suricata produces no alerts.
2. Generate bounded suspicious-looking queries with a Bash loop (see Scripts): 10 long random-subdomain names under `tunnel.lab.test`, and 5 queries for random nonexistent names to produce NXDOMAINs.
3. Run Suricata on the sensor in live mode on the interface that sees the traffic: `sudo suricata -i enp0s8 -c /etc/suricata/suricata.yaml`. Let it run during the queries, then stop with Ctrl-C.
4. Inspect `fast.log` and `eve.json` for alerts. Confirm the custom rule fired on the long labels.
5. Run Zeek briefly (`zeek -i enp0s8 local`) and inspect `dns.log` for the same queries, noting query names, record types, and `rcode` values (NXDOMAIN is `3`).
6. Detection exercise: run the Python analyser (see Scripts) over Zeek's `dns.log` and rank queries by score. Check that random long labels and NXDOMAIN bursts score highest.
7. False-positive check: re-run the analyser including the baseline queries and confirm short legitimate names score low. Adjust the threshold if needed and document the trade-off.
8. Mitigation exercise: configure `dnsmasq` rate limiting (`--dns-forward-max`, connection limits) or `unbound` rate limiting, and add an egress ACL on the lab router that permits DNS only to the lab resolver. Explain how each control reduces the attack surface.
9. Write a short detection report: indicator, rule, alert evidence, false-positive assessment, and mitigation.

## Commands

| Command | Purpose | Syntax and key flags | Privileges | Expected output / errors |
|---|---|---|---|---|
| `dig @SERVER NAME TYPE` | Send a DNS query | `@` selects server; `TYPE` is `A`, `TXT`, etc. | User | ANSWER SECTION or `status: NXDOMAIN` |
| `suricata -i IFACE -c CONFIG` | Run IDS on an interface | `-i` interface, `-c` config file; `-T` tests config | `sudo` | `Info: ... rule files loaded`; `ERROR:` on bad rule syntax |
| `suricata -T -c CONFIG` | Validate configuration without sniffing | `-T` test mode | `sudo` | `configuration provided was successfully loaded` |
| `zeek -i IFACE local` | Run Zeek with the local policy | `local` loads site policies | `sudo` or user with capture rights | Creates `dns.log`, `conn.log`, etc. |
| `zeekcut` / `cat dns.log` | Read Zeek logs | `zeekcut -e ...` selects fields | User | Tab-separated DNS fields |
| `python3 dns_analyser.py FILE` | Score DNS queries | Script plus log path | User | Ranked query list |
| `tail -f /var/log/suricata/fast.log` | Watch alerts live | `-f` follows the file | User/user in `sudo` group | Alert lines as queries arrive |

Verification: the Suricata rule must fire only on long labels, the Zeek log must contain the same query names, and the Python script must rank them above the baseline.

## Scripts

Suricata rule, saved to `/etc/suricata/rules/local-suspicious-dns.rules` and referenced from `suricata.yaml`:

```text
alert dns any any -> any any (msg:"LOCAL SUSPICIOUS DNS long query label"; dns.query; content:"."; isdataat:>40,relative; classtype:attempted-recon; sid:9000001; rev:1;)
```

Explanation: `alert dns` selects DNS traffic, `dns.query` is the sticky buffer holding the query name, `isdataat:>40,relative` checks that more than 40 bytes follow the first dot (a simple proxy for a long subdomain). `sid` is the signature ID and `rev` the revision. Test with `sudo suricata -T -c /etc/suricata/suricata.yaml` before running live. This is a deliberately simple lab rule; production detection should use entropy and record-type correlation rather than length alone.

Bounded query generator `~/gen_dns.sh` on the client:

```bash
#!/usr/bin/env bash
# Purpose: generate a small, bounded set of benign suspicious-looking DNS queries.
for i in $(seq 1 10); do
  LABEL=$(head -c 24 /dev/urandom | base64 | tr -dc 'a-z0-9' | head -c 24)
  dig "@192.168.56.53" "${LABEL}.tunnel.lab.test" A +short >/dev/null
done
for i in $(seq 1 5); do
  LABEL=$(head -c 12 /dev/urandom | base64 | tr -dc 'a-z0-9' | head -c 12)
  dig "@192.168.56.53" "${LABEL}.nosuch.lab.test" A +short >/dev/null
done
echo "Generated 10 long-label queries and 5 NXDOMAIN queries."
```

`/dev/urandom` supplies randomness; `base64` and `tr` make lowercase alphanumeric labels. Each `dig` is a single query, so this is not a flood.

Python analyser `~/dns_analyser.py` on the sensor (reads a Zeek `dns.log`):

```python
#!/usr/bin/env python3
# Authorized lab use only: score DNS queries from a Zeek DNS log.
import math
import sys

def entropy(s):
    counts = {}
    for ch in s:
        counts[ch] = counts.get(ch, 0) + 1
    total = len(s)
    return -sum((n / total) * math.log2(n / total) for n in counts.values())

def main(path):
    rows = []
    with open(path, encoding="utf-8") as fh:
        for line in fh:
            if line.startswith("#"):
                continue
            fields = line.rstrip("\n").split("\t")
            if len(fields) < 10:
                continue
            query, rcode = fields[9], fields[8]
            h = entropy(query.split(".")[0])
            score = (len(query) >= 30) * 2 + (h >= 3.5) * 2 + (rcode == "3") * 2
            if score >= 2:
                rows.append((score, query, rcode, round(h, 2)))
    for score, query, rcode, h in sorted(rows, reverse=True):
        print(f"score={score} rcode={rcode} entropy={h} query={query}")
    print(f"Flagged {len(rows)} queries.")

if __name__ == "__main__":
    if len(sys.argv) != 2:
        sys.exit("usage: python3 dns_analyser.py dns.log")
    main(sys.argv[1])
```

Explanation: Shannon entropy measures randomness in the first label; random-looking tunnel labels have higher entropy than human-readable names. `rcode == "3"` means NXDOMAIN. Each condition adds two points, so a query needs at least one suspicious feature to appear. Expected output is a list of flagged queries with scores and a count such as `Flagged 14 queries.` If nothing appears, check the Zeek log field positions with `head -5 dns.log` and adjust the indices for your Zeek version.

## Expected Output

Illustrative Suricata `fast.log` entry (Suricata 7.x):

```text
11/23/2026-10:15:02.123456  [**] [1:9000001:1] LOCAL SUSPICIOUS DNS long query label [**] [Classification: Attempted Information Leak] [Priority: 2] {UDP} 192.168.56.20:53122 -> 192.168.56.53:53
```

Illustrative Zeek analyser output:

```text
score=4 rcode=3 entropy=4.12 query=a9f3c2b1e7d048a6.nosuch.lab.test
score=2 rcode=0 entropy=4.31 query=x7q2m9p4v6n8r1t3z5b0.tunnel.lab.test
Flagged 14 queries.
```

The high-entropy NXDOMAIN case scores highest because two indicators coincide. If your output shows only baseline names, the queries did not reach the sensor — check the sensor's interface and resolver setting.

## Packet-Level Explanation

DNS is defined by RFC 1035. The fields that matter for detection are shown below.

| DNS field | Size | Benign query | Suspicious indicator |
|---|---|---|---|
| Transaction ID | 2 bytes | Random, one per query | Repeating IDs with many queries |
| Flags | 2 bytes | RD set, QR=0 in query | recursion desired, standard |
| QNAME | variable | short, human-readable | long label, high entropy, base32/base64 alphabet |
| QTYPE | 2 bytes | `A`, `AAAA`, `TXT` | excessive `TXT`, `NULL`, or `CNAME` use |
| QCLASS | 2 bytes | `IN` (`1`) | `IN` |
| RCODE (in response) | 4 bits | `0` (NOERROR) | `3` (NXDOMAIN) in bursts |
| Answer TTL | 4 bytes | normal for zone | very low TTLs |
| UDP payload size | variable | small | many large responses (data exfiltration) |

Normal behaviour is a modest number of readable names, mostly `A`/`AAAA`, with few NXDOMAINs. Abnormal behaviour includes long random labels (encoded data), many NXDOMAINs (beaconing or tunneling probes), unusual record types, and a high query rate to a single authoritative domain. A single long name is not proof of abuse — content delivery networks and security products also use long labels — which is why scoring and correlation are preferred over a single rule. DNS tunneling tools encode data in the QNAME or in TXT records, so the query name length and entropy are the strongest low-cost indicators available to a network sensor.

## Security Analysis

The root cause of DNS abuse is that DNS is ubiquitous, often permitted through firewalls, and carries arbitrary labels that can hide encoded data. Prerequisites are a resolver the attacker can reach and a domain the attacker controls. Impact includes covert C2, data exfiltration, and policy bypass. In this lab the "attacker" generates only harmless random labels, so no real data leaves the lab.

Detection combines signature rules (long labels, unusual record types), statistical scoring (entropy, NXDOMAIN rate, query volume), and threat intelligence (known bad domains). Each has false positives: long labels appear in legitimate services, and a burst of NXDOMAINs can follow a typo or a misconfigured application. Correlation — for example, a high-entropy label plus NXDOMAIN plus repeated timing — is more reliable. Mitigation includes resolver rate limiting, blocking or sinkholing known-bad domains, restricting outbound DNS to an approved resolver (egress filtering), and using encrypted, validated DNS to reduce observation and spoofing. Encryption alone is not a cure: it protects the query from observers but the resolver still sees the pattern, and an insider or compromised client can still tunnel data.

## Verification

- `sudo suricata -T -c /etc/suricata/suricata.yaml` reports a valid configuration.
- `fast.log` contains an alert with SID `9000001` after the bounded query generator runs.
- Zeek `dns.log` contains the generated query names and shows `rcode=3` for the nonexistent names.
- `python3 dns_analyser.py dns.log` flags the long and NXDOMAIN queries but not the baseline names.
- The generator printed exactly 15 queries; confirm with `wc -l` on the relevant log lines that the experiment stayed bounded.
- No query was sent to a public resolver: check `/etc/resolv.conf` on the client points only to `192.168.56.53`.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Suricata test mode rejects the rule | Wrong sticky buffer or syntax | Use `dns.query;` and check `suricata -T` output for the exact error |
| No alerts in `fast.log` | Sensor cannot see client traffic | Move Suricata to the resolver VM or use a SPAN/port mirror in the virtual switch |
| Zeek log has no queries | Interface name wrong | Confirm with `ip link show` and rerun `zeek -i <iface> local` |
| Analyser flags nothing | Log column indices differ by Zeek version | Inspect `head -5 dns.log` and adjust `fields[8]`/`fields[9]` |
| All queries flagged | Threshold too low | Raise the score threshold and document the false-negative trade-off |

## Cleanup

1. Remove the custom rule file from `/etc/suricata/rules/` and its include line from `suricata.yaml`, then run `sudo suricata -T` again to confirm a clean configuration.
2. Remove `/etc/dnsmasq.d/lab-dns.conf` and restart dnsmasq; restore the client's `/etc/resolv.conf`.
3. Delete `~/gen_dns.sh`, `~/dns_analyser.py`, and generated Zeek logs if not needed for a report.
4. Shut down all VMs and restore the `dns-detect-clean` snapshot.
5. Confirm no detection rule or resolver setting remains that could affect a network outside the lab.

## Questions

1. Why does high entropy in a DNS label suggest encoded data?
2. Why is a burst of NXDOMAINs a useful but noisy indicator?
3. What is the benefit of combining three indicators in a score?
4. Does DNS over TLS stop an attacker from tunneling data through a resolver they control? Explain.
5. Why must you test a Suricata rule with `-T` before running it live?

## References

- [RFC 1035: Domain Names — Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF, 1987. Accessed 2026-11-23.
- [RFC 6761: Special-Use Domain Names](https://www.rfc-editor.org/rfc/rfc6761) — IETF, 2013. Accessed 2026-11-23.
- [Suricata documentation: DNS keywords](https://docs.suricata.io/en/latest/rules/dns-keywords.html) — Open Information Security Foundation, current. Accessed 2026-11-23.
- [Zeek documentation: DNS log](https://docs.zeek.org/en/master/logs/dns.html) — Zeek project, current. Accessed 2026-11-23.
- [MITRE ATT&CK T1071.004: Application Layer Protocol — DNS](https://attack.mitre.org/techniques/T1071/004/) — MITRE, current. Accessed 2026-11-23.
- [NIST SP 800-94: Guide to Intrusion Detection and Prevention Systems](https://doi.org/10.6028/NIST.SP.800-94) — NIST, 2007. Accessed 2026-11-23.
