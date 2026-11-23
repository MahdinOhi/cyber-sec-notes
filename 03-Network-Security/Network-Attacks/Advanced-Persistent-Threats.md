---
title: Advanced Persistent Threats
aliases:
  - APT
  - Targeted Persistent Intrusion
tags:
  - network-security
  - advanced-threats
  - threat-intelligence
  - mitre-attack
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Advanced Persistent Threats

> [!info]+ Key idea
>
> An advanced persistent threat is a well-resourced adversary that targets a specific organisation, establishes a foothold, and remains there over a long period while pursuing a strategic objective. Network detection focuses less on single dramatic events and more on weak signals over time: beaconing, unusual destinations, lateral traffic, and small exfiltration flows.

> [!note]+ Prerequisites
>
> Read `[[Network-Reconnaissance]]`, `[[Man-in-the-Middle-Attacks]]`, `[[Credential-Replay]]`, `[[Command-and-Control-Traffic]]`, and `[[Lateral-Movement]]` first. MITRE ATT&CK is the main framework used here. Identity controls belong in `11-Identity-and-Access-Management/` (path text; domain empty). Examples are simulated in an isolated lab; no real intrusion is performed.

---

## 1. Definition and Characteristics

The term advanced persistent threat originally described state-sponsored intrusion sets, but it is now used more broadly for any disciplined, targeted, long-duration adversary. Three words carry the meaning.

- Advanced refers to the capability and resources of the adversary, not to magical techniques. APT actors use custom malware, stolen credentials, social engineering, and patient manual work.
- Persistent refers to the objective of remaining inside the environment for weeks, months, or years, often with multiple independent footholds.
- Threat refers to an adversary with intent and capability, not to a piece of software.

Typical characteristics are:

- target selection before tooling, meaning the attacker researches the organisation;
- use of legitimate credentials and built-in tools to blend in, covered in `[[Living-off-the-Land-Techniques]]`;
- slow, deliberate operations that avoid noisy scanning and obvious exploits;
- multiple persistence mechanisms so that removing one does not end access;
- a strategic goal such as intelligence collection, sabotage, or financial gain.

---

## 2. The APT Lifecycle

A useful model divides an intrusion into phases. Different vendors use different names, but the underlying sequence is consistent and maps well to MITRE ATT&CK tactics.

```mermaid
flowchart TD
    A["Reconnaissance and target selection"] --> B["Initial access: phishing, stolen credentials, supply chain"]
    B --> C["Establish foothold and persistence"]
    C --> D["Privilege escalation and credential access"]
    D --> E["Internal discovery and lateral movement"]
    E --> F["Collection, command and control, exfiltration"]
    F --> G["Maintain presence and repeat"]
```

Each phase produces observable network signals.

1. Reconnaissance. The attacker maps public assets, domains, and staff. Passive reconnaissance is hard to see from inside; active scanning may appear as unusual connection attempts. See `[[Passive-Reconnaissance]]` and `[[Active-Reconnaissance]]`.
2. Initial access. Common routes are phishing with a credential harvester, exploitation of an internet-facing service, or a supply chain compromise. Network evidence includes a new external connection, a suspicious download, or a login from an unusual location.
3. Foothold and persistence. The attacker installs a beacon or creates an account. Evidence includes periodic outbound connections and new scheduled tasks or services.
4. Escalation and credential access. The attacker obtains higher privileges, often by dumping credentials or using NTLM and Kerberos attacks described in Section E. Evidence includes LSASS access and unusual authentication patterns.
5. Discovery and lateral movement. The attacker maps the internal network and moves to other hosts using legitimate remote services. Evidence is east-west traffic between hosts that do not normally talk. See `[[Lateral-Movement]]`.
6. Collection, command and control, and exfiltration. Data is staged, compressed, and sent out over a covert channel. Evidence includes beaconing, unusual DNS, and outbound volume anomalies. See `[[Command-and-Control-Traffic]]`, `[[DNS-Tunneling]]`, and `[[Data-Exfiltration]]`.
7. Maintain presence. The attacker cycles through new credentials and new footholds. This is why a single clean-up is often insufficient.

---

## 3. Mapping to MITRE ATT&CK

MITRE ATT&CK is a publicly available knowledge base of adversary tactics and techniques based on real-world observations. Its Enterprise matrix organises behaviour into tactics, which are the "why" of an action, and techniques, which are the "how".

| ATT&CK tactic | ID | Typical network evidence |
|---|---|---|
| Reconnaissance | TA0043 | Unusual external scanning, web requests to public assets |
| Resource Development | TA0042 | Newly registered domains, infrastructure reuse |
| Initial Access | TA0001 | Suspicious login source, exploit traffic, malicious download |
| Execution | TA0002 | Process creation with network child processes |
| Persistence | TA0003 | New accounts, scheduled tasks, recurring beacon sessions |
| Privilege Escalation | TA0004 | Credential use from unexpected hosts |
| Defense Evasion | TA0005 | Encrypted traffic, protocol misuse, disabled logging |
| Credential Access | TA0006 | NTLM and Kerberos anomalies, LSASS access |
| Discovery | TA0007 | Internal scanning, directory queries |
| Lateral Movement | TA0008 | East-west RDP, SMB, WinRM, SSH traffic |
| Collection | TA0009 | Staging directories, large internal transfers |
| Command and Control | TA0011 | Beaconing, JA3 anomalies, DGA domains |
| Exfiltration | TA0010 | Outbound volume anomalies, DNS or cloud uploads |
| Impact | TA0040 | Ransomware, destruction, service disruption |

ATT&CK is a behaviour catalogue, not a detection product. Its value is that it gives defenders a shared vocabulary: an alert can be mapped to a technique, gaps can be identified, and coverage can be discussed without vendor-specific language.

---

## 4. Network Indicators

APT activity is visible mainly through patterns that deviate from a baseline.

- Beaconing: regular outbound connections to the same destination with small, uniform payloads and timing jitter. See `[[Command-and-Control-Traffic]]`.
- Rare destinations: domains or IP addresses never seen before, especially with low reputation or recent registration.
- DNS anomalies: high-entropy labels, unusual record types, excessive NXDOMAIN responses, and long query strings. See `[[DNS-Tunneling]]`.
- TLS anomalies: unusual fingerprints, self-signed certificates, rare cipher suites, or long-lived sessions to uncommon ports.
- East-west movement: connections between workstations, or from a workstation to many hosts on administrative ports.
- Volume anomalies: outbound transfers larger than usual, or many small transfers that add up over time.
- Authentication anomalies: privileged logins from new hosts, impossible travel, and use of service accounts from interactive sessions.

No single indicator proves an APT. Confidence comes from chaining several across time and hosts, which is why correlation and threat hunting matter more than isolated signatures.

---

## 5. Objectives and Adversary Goals

Different actors pursue different goals, and the goal shapes the network pattern.

- Espionage favours quiet collection and slow exfiltration over a long period. Volume anomalies are small; beaconing is the stronger signal.
- Sabotage favours access to operational systems and may end with disruptive action on a short timeline.
- Financial crime favours rapid monetisation, credential theft, and fraud, often with noisy lateral movement.
- Influence and information operations may use stolen material released later, so the intrusion and the publication are separated in time.

Understanding the objective helps defenders prioritise. An espionage actor may care more about staying hidden than about speed, so behaviour-based detection over long windows is more valuable than high-volume alerts.

---

## 6. Detection

### 6.1 Wireshark and TShark

APT detection in Wireshark usually starts from a list of suspect endpoints or domains found in logs.

```text
dns.qry.name contains "lab-c2"
tls.handshake.extensions_server_name contains "lab-c2"
ip.addr == 192.168.56.50
```

The first two filters find traffic to a fictional lab command-and-control name. The third isolates all traffic to or from a suspect lab host.

```bash
# Purpose: list unique DNS names queried by one lab host.
tshark -r lab-capture.pcapng -Y 'ip.src == 192.168.56.10 && dns.qry.name' \
  -T fields -e dns.qry.name | sort -u
```

This requires only read access to your own capture. A long tail of unique names, especially with high entropy, is a lead. Compare against a baseline from the same host on a normal day.

### 6.2 Zeek

Zeek produces `conn.log`, `dns.log`, `http.log`, and `ssl.log`, which are well suited to long-window analysis.

```zeek
@load base/protocols/conn

event new_connection(c: connection)
{
    if ( c$id$orig_h == 192.168.56.10 &&
         c$id$resp_h != 192.168.56.30 &&
         c$id$resp_h in 192.168.56.0/24 )
    {
        NOTICE([$note=Notice::ACTION_NOTE,
                $msg=fmt("Lab host made unexpected internal connection to %s", c$id$resp_h),
                $conn=c]);
    }
}
```

The script flags a lab host making internal connections to anything other than an expected server. It illustrates east-west detection. Verify the `in` subnet syntax against your Zeek version and tune the exception list.

### 6.3 Suricata

```suricata
alert http $HOME_NET any -> $EXTERNAL_NET any (msg:"LAB Possible beacon to lab C2 path"; flow:established,to_server; http.uri; content:"/checkin"; nocase; threshold:type both, track by_src, count 20, seconds 600; sid:1001201; rev:1;)
```

The rule alerts after twenty check-in requests from one source in ten minutes. The threshold expresses the beaconing pattern rather than a single packet signature. Test with a replayed lab capture and adjust to normal traffic.

### 6.4 Threat intelligence and correlation

- Match destinations against threat intelligence feeds, but treat a match as a lead, not proof.
- Correlate identity logs, endpoint process logs, and network flow logs on a common timeline.
- Hunt for techniques from ATT&CK, such as unusual service ticket requests or unexpected remote service use.
- Track persistence mechanisms and verify removal across all known footholds.

---

## 7. Prevention and Mitigation

1. Reduce initial access: patch internet-facing systems, enforce MFA, and train users to report phishing. See `11-Identity-and-Access-Management/` (path text).
2. Segment the network so a foothold in one area cannot reach all assets. This limits lateral movement and exfiltration.
3. Apply egress filtering and a default-deny outbound policy where practical. Most APT operations need outbound command and control.
4. Deploy endpoint detection and network detection together; each covers blind spots of the other.
5. Centralise logs with time synchronisation and retain them long enough for long-window hunting.
6. Protect privileged accounts with tiered administration, dedicated workstations, and Credential Guard.
7. Build a traffic baseline so anomalies can be recognised; see `[[Traffic-Baselines]]` in the planned `03-Network-Defenses/` module.
8. Run regular threat hunts based on ATT&CK techniques rather than waiting for alerts.
9. Practice incident response with tabletop exercises, including eradication of multiple footholds.
10. Share indicators with trusted peers and consume reputable threat intelligence.

---

## 8. Safe Lab Example

Assumed versions: Ubuntu 24.04, Windows 11 23H2, Zeek 6.x, Suricata 7.x, Wireshark 4.x. Network `10.0.0.0/24`, host-only.

1. Snapshot the VMs and confirm isolation.
2. Generate a simulated intrusion with harmless scripts you write yourself: a periodic HTTP request to a lab server, a connection from one lab VM to another on an unusual port, and a DNS query for a fictional lab domain. No real malware is used.
3. Capture the traffic and run the Wireshark and TShark commands in section 6.1.
4. Run the Zeek script and the Suricata rule from section 6.2 and 6.3. Confirm the expected notices and alerts.
5. Map each simulated action to an ATT&CK tactic from the table in section 3.
6. Build a simple timeline and record which signal appeared first and which detection caught it.
7. Apply one mitigation, such as egress filtering to the lab C2 address, and confirm the beacon stops.
8. Clean up: delete the scripts, restore snapshots, and remove the rules if they were temporary.

> [!warning]+ Scope
>
> Simulate behaviour only. Do not deploy real malware, do not contact external command-and-control infrastructure, and do not use credentials or data from outside the lab. A simulated beacon must point to a lab server you control.

---

## 9. Limitations

- ATT&CK describes behaviour but does not assign probability or severity to an observation.
- Many APT techniques are identical to legitimate administration; context and baselines decide.
- A determined actor can avoid known signatures for long periods, so detection coverage is never complete.
- Long retention and correlation require storage and processing capacity that must be planned.
- Attribution to a specific actor is difficult and should not be attempted from network indicators alone.

---

## References

- [MITRE ATT&CK for Enterprise](https://attack.mitre.org/) — MITRE, current. Accessed 2026-11-23.
- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework) — NIST, 2024. Accessed 2026-11-23.
- [NIST SP 800-61 Rev. 2: Computer Security Incident Handling Guide](https://doi.org/10.6028/NIST.SP.800-61r2) — NIST, 2012. Accessed 2026-11-23.
- [CISA Secure by Design](https://www.cisa.gov/securebydesign) — CISA, current. Accessed 2026-11-23.
- [Mandiant APT1: Exposing One of China's Cyber Espionage Units](https://www.mandiant.com/resources/reports/apt1-exposing-one-of-chinas-cyber-espionage-units) — Mandiant, February 2013. Accessed 2026-11-23.
- [Zeek Documentation](https://docs.zeek.org/en/master/) — Zeek, current. Accessed 2026-11-23.
- [Suricata User Guide](https://docs.suricata.io/en/latest/) — Suricata, current. Accessed 2026-11-23.
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark, current. Accessed 2026-11-23.
