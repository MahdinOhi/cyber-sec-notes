---
title: Data Exfiltration
aliases:
  - Data Theft over the Network
  - Outbound Data Leakage
tags:
  - network-security
  - advanced-threats
  - dlp
  - detection
type: attack-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Data Exfiltration

> [!info]+ Key idea
>
> Data exfiltration is the unauthorised transfer of information out of a network. The transfer may use an obvious channel such as HTTPS or a subtle one such as DNS. Detection depends on knowing what normal outbound traffic looks like for each host and on controlling where data may leave.

> [!note]+ Prerequisites
>
> Read [[TCP]], [[DNS]], [[HTTPS]], and [[TLS]] from the completed networking domain, plus `[[Tunneling]]`, `[[DNS-Tunneling]]`, and `[[Covert-Channels]]`. All examples use files and destinations created inside an isolated lab.

---

## 1. Definition and Place in the Attack Chain

Exfiltration is the collection and transfer of data by an unauthorised party. MITRE ATT&CK places it in the Exfiltration tactic (TA0010), with techniques such as Exfiltration Over C2 Channel (T1041) and Exfiltration Over Alternative Protocol (T1048).

The attack chain usually has four stages.

1. Discovery: the attacker finds valuable data.
2. Collection: files are gathered, often from several systems.
3. Staging: data is collected in one place, compressed, and sometimes encrypted.
4. Transfer: data leaves the network through a channel the attacker controls.

Staging is important because it creates a detectable midpoint. A directory with many copied files, an unusual archive, or a process compressing data is a stronger signal than the final outbound flow, which may be encrypted.

---

## 2. Exfiltration Channels

| Channel | Typical port | Bandwidth | Detectability | Notes |
|---|---|---|---|---|
| HTTPS upload | 443 | High | Low | Blends with normal web traffic |
| FTP or SFTP | 21, 22 | High | Medium | Often restricted by policy |
| DNS | 53 | Low | Medium | Requires special detection, see `[[DNS-Tunneling]]` |
| SMTP or webmail | 25, 587, 443 | Medium | Low | Legitimate mail makes blocking hard |
| Cloud storage sync | 443 | High | Low | May be an approved business tool |
| ICMP | no TCP/UDP port | Low | Medium | Unusual payload sizes are a clue |
| Covert timing channel | varies | Very low | Very low | Suitable for keys, not bulk data |
| Physical media | none | High | None on network | Out of scope for network detection |

An attacker usually chooses the channel that is both available and least monitored. If HTTPS is allowed to any destination, it is the obvious choice. If egress is restricted, the attacker may fall back to DNS or to an approved cloud service.

---

## 3. Staging and Preparation

Before transfer, data is often gathered into a staging location.

- On Windows, temporary directories, user profile folders, or web server directories are common choices.
- On Linux, `/tmp`, `/var/tmp`, or a hidden directory in a user's home directory are typical.
- Files may be archived with `tar`, `zip`, or `7z` to reduce size and simplify transfer.
- Archives may be encrypted with a password the attacker knows, which defeats content inspection.

Detection of staging relies on endpoint telemetry: file creation events, processes that read many files, and archive utilities running from unusual paths. Network sensors cannot see staging.

---

## 4. Volume Baselines

A traffic baseline is a statistical description of normal behaviour, such as the typical outbound bytes per host per hour. See `[[Traffic-Baselines]]` in the planned `03-Network-Defenses/` module.

A simple baseline can be built from flow records:

1. Group outbound traffic by source host and time window.
2. Record total bytes, number of connections, and distinct destinations.
3. Compute a typical value and a deviation measure, such as the median and the interquartile range.
4. Alert when a host far exceeds its own baseline or the baseline for its host group.

A single large upload may be legitimate, such as a backup. Context matters: a workstation uploading gigabytes to an unknown destination at 02:00 is different from a backup server doing the same at 02:00 on a schedule.

Volume analysis is not enough on its own. A patient attacker can send data in small chunks over a long period, staying below per-window thresholds. Combine it with destination reputation, DLP, and endpoint evidence.

---

## 5. Normal and Abnormal Behaviour

Normal behaviour:

- a workstation sends small amounts of traffic to known services;
- a backup server transfers large volumes on a schedule to a known destination;
- a user uploads a file to an approved cloud service from a managed browser;
- outbound destinations are consistent with the host's role.

Abnormal behaviour:

- a workstation uploads a large volume to a destination never seen before;
- a host begins transferring data at an unusual time;
- a process uploads data while the user is not active;
- data leaves through a protocol the host does not normally use;
- many small outbound transfers to one destination add up to a large total;
- an archive file is created shortly before an outbound connection.

---

## 6. Detection

### 6.1 Wireshark and TShark

```text
http.request.method == "POST"
tcp contains "PK\x03\x04"
dns.qry.name.len > 50
```

The first filter finds HTTP uploads. The second looks for the ZIP file signature in TCP payloads, which can reveal an unencrypted archive transfer. The third supports DNS exfiltration detection.

```bash
# Purpose: total outbound bytes per source from a lab capture.
tshark -r lab-capture.pcapng -Y 'ip.src == 192.168.56.10' \
  -T fields -e frame.len | awk '{s+=$1} END {print s}'
```

This requires only read access to your own capture. It prints the total captured bytes for one lab host. Compare against a baseline capture from the same host. Note that captured bytes depend on where the capture point sits, so use a consistent location.

### 6.2 Zeek

Zeek's `conn.log` records `orig_bytes` and `resp_bytes` for every connection, making it ideal for volume analysis.

```zeek
@load base/protocols/conn

event connection_state_remove(c: connection)
{
    if ( c$id$orig_h == 192.168.56.10 &&
         c$orig$size > 1000000 )
    {
        NOTICE([$note=Notice::ACTION_NOTE,
                $msg=fmt("Large outbound transfer from lab host: %d bytes to %s",
                         c$orig$size, c$id$resp_h),
                $conn=c]);
    }
}
```

The event fires when a connection ends and its byte counts are final. Verify field names against your Zeek version. In production the threshold would come from a baseline, not a fixed number.

### 6.3 Suricata

```suricata
alert http $HOME_NET any -> $EXTERNAL_NET any (msg:"LAB Large HTTP POST upload candidate"; flow:established,to_server; http.method; content:"POST"; http.content_len; content:"5000000"; sid:1001901; rev:1;)
```

This rule sketches a content-length threshold for uploads. The exact `http.content_len` syntax varies by Suricata version; confirm it with `suricata -T` before use. Threshold rules like this are blunt and should be tuned with a baseline.

### 6.4 DLP and endpoint signals

- Network DLP inspects outbound content for classified data, patterns such as credit card numbers, and file fingerprints.
- Endpoint DLP watches file access, copy operations, and uploads from applications.
- Cloud access security brokers monitor uploads to approved and unapproved cloud services.
- Proxy logs show destination, user, and bytes transferred, which support baselining.

---

## 7. Prevention and Mitigation

1. Apply egress filtering with a default-deny policy, allowing only approved destinations and protocols.
2. Force outbound web traffic through a proxy that logs user, destination, and volume.
3. Classify data and apply DLP rules to sensitive categories.
4. Use endpoint controls to block unauthorised copying to removable media and cloud sync tools.
5. Monitor staging behaviour with file integrity monitoring and endpoint detection.
6. Restrict access to sensitive data so a single compromised account cannot read everything.
7. Encrypt sensitive data at rest so that stolen files are less useful without keys.
8. Build and maintain outbound volume baselines per host group.
9. Alert on the patterns in section 6 and investigate with endpoint context.
10. Include exfiltration in incident response exercises, including how to revoke cloud sessions and rotate exposed data.

---

## 8. Safe Lab Example

Assumed versions: Ubuntu 24.04 client and lab server, Windows 11 23H2 client, Zeek 6.x, Suricata 7.x, Wireshark 4.x. Network `192.168.56.0/24`, no external connectivity.

1. Snapshot the VMs and confirm isolation.
2. Create a small harmless lab file containing only a test string. Do not use real data.
3. Establish a baseline: run a normal HTTP request from the lab client for a few minutes and capture the traffic.
4. Stage the file in a temporary directory, archive it, and upload it to the lab server over HTTP. Capture the traffic.
5. Run the TShark command in section 6.1 and the Zeek script in section 6.2. Confirm the increase in outbound bytes and the notice.
6. Load the Suricata rule, replay the capture, and confirm the alert after tuning the threshold to your small lab volume.
7. Apply an egress rule on the lab client that blocks the lab server address, repeat the upload, and record the failure. Restore the rule.
8. Clean up: delete the file, archive, rules, and captures, then restore snapshots.

All data is synthetic. Nothing leaves the lab network.

---

## 9. Limitations

- Encrypted transfers hide content, so DLP must operate at an endpoint or at a TLS inspection point.
- Low-and-slow exfiltration can stay below volume thresholds for a long time.
- Legitimate backups and cloud sync create false positives; baselines and change records are essential.
- Physical exfiltration via removable media produces no network evidence.
- DLP systems need accurate data classification to work well; without it they generate noise.

---

## References

- [MITRE ATT&CK, Exfiltration, TA0010](https://attack.mitre.org/tactics/TA0010/) — MITRE, current. Accessed 2026-11-23.
- [MITRE ATT&CK, Exfiltration Over C2 Channel, T1041](https://attack.mitre.org/techniques/T1041/) — MITRE, current. Accessed 2026-11-23.
- [MITRE ATT&CK, Exfiltration Over Alternative Protocol, T1048](https://attack.mitre.org/techniques/T1048/) — MITRE, current. Accessed 2026-11-23.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls for Information Systems and Organizations](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST, 2020. Accessed 2026-11-23.
- [NIST SP 800-41 Rev. 1: Guidelines on Firewalls and Firewall Policy](https://doi.org/10.6028/NIST.SP.800-41r1) — NIST, 2009. Accessed 2026-11-23.
- [Zeek Documentation](https://docs.zeek.org/en/master/) — Zeek, current. Accessed 2026-11-23.
- [Suricata User Guide](https://docs.suricata.io/en/latest/) — Suricata, current. Accessed 2026-11-23.
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark, current. Accessed 2026-11-23.
