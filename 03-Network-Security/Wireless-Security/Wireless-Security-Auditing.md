---
title: Wireless Security Auditing
aliases:
  - WLAN Security Audit
  - Wireless Audit Methodology
  - Wi-Fi Security Assessment
tags:
  - wireless-security
  - defense
  - auditing
  - assessment
  - compliance
type: defense-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Wireless Security Auditing

> [!info]+ Key idea
>
> A wireless security audit is a structured, point-in-time assessment of whether a WLAN meets its security policy. It combines document review, configuration inspection, RF measurement, control testing, and reporting, with every finding backed by evidence. Unlike monitoring, it has a defined scope and an end date.

> [!warning]+ Authorization first
>
> Audit only networks, APs, spectrum, and clients you own or have written permission to assess. Keep testing inside an isolated lab or an agreed maintenance window. Never deauthenticate, jam, capture third-party traffic, or collect real user credentials during an audit.

## Purpose and types of audit

An audit answers a different question from monitoring. Monitoring asks "what is happening now?" An audit asks "does the network satisfy the policy, and what must be fixed?" [[Wireless-Monitoring]] provides continuous data; [[Wireless-Intrusion-Detection]] provides continuous detection; this note is the structured assessment that uses both as evidence.

Common audit types:

- Configuration audit: compare running AP, controller, and RADIUS settings against a hardened baseline ([[Secure-Access-Point-Configuration]], [[RADIUS-Configuration]]).
- Design audit: review segmentation, SSID strategy, trust boundaries, and failure planning ([[Enterprise-Wi-Fi-Security]], [[Wireless-Network-Segmentation]]).
- RF audit: survey coverage, channels, power, and the presence of unknown APs ([[Rogue-AP-Detection]]).
- Compliance audit: map controls to a standard such as NIST SP 800-153 or an organisational policy.
- Migration audit: measure readiness for WPA3, PMF, and 802.1X ([[WPA3-Deployment]], [[802.1X-Deployment]]).

## Audit methodology

A defensible audit follows a repeatable sequence.

### Phase 1: scope and authorisation

- Define the exact SSIDs, APs, buildings, and time window in scope.
- Name the authorised tester and the approver.
- State the rules of engagement: passive-only, no injection, no deauthentication, no credential collection, no testing against neighbouring networks.
- Identify the policy or standard being assessed against. Document any gaps in the policy itself.

### Phase 2: inventory and documentation review

Collect the authorised AP list: BSSID, SSID, channel, band, firmware version, location, and switch port. Review network diagrams, VLAN plans, RADIUS configuration, and change records. This inventory is the baseline against which RF findings are judged ([[Rogue-AP-Detection]], [[Wireless-Monitoring]]).

### Phase 3: configuration review

Inspect running configuration, not just documentation. On a Linux AP:

```bash
# Live AP configuration and station table
hostapd_cli -i wlan0 get_config
hostapd_cli -i wlan0 all_sta

# Radio state and regulatory domain
iw dev wlan0 info
iw reg get

# Bridge and VLAN state
bridge vlan show
ip -brief address
```

Check each item against the baseline:

| Check | Expected | Note reference |
|---|---|---|
| Security mode | WPA2-AES minimum; WPA3-SAE where supported | [[WPA3-Deployment]] |
| PMF | `ieee80211w=2` where clients allow | [[Protected-Management-Frames]] |
| WPS | Disabled | [[WPS-Weaknesses]] |
| Legacy ciphers | No WEP or TKIP | [[WEP]], [[WPA2]] |
| Client isolation | On for guest and IoT | [[Wireless-Client-Isolation]] |
| Guest separation | Separate VLAN and firewall policy | [[Guest-Network-Isolation]] |
| Management access | Restricted to management VLAN | [[Secure-Access-Point-Configuration]] |
| Firmware | Current, recorded version | [[Secure-Access-Point-Configuration]] |
| RADIUS secret | Unique per AP, strong | [[RADIUS-Configuration]] |

### Phase 4: RF and environment survey

Use a monitor-mode adapter and a passive tool such as [[Kismet]] to observe your own RF environment:

```bash
sudo airmon-ng check kill
sudo airmon-ng start wlan1
sudo kismet -c wlan1mon
```

Record:

- Every SSID/BSSID observed, and whether it is in the authorised inventory.
- Channels in use and whether the plan avoids overlap ([[Wireless-Channels]], [[2.4-GHz-Band]], [[5-GHz-Band]]).
- Signal coverage and dead spots by walking the site with a client and recording `iw dev wlan0 link` values.
- Evidence of WIDS alerts during the survey ([[Wireless-Intrusion-Detection]]).

> [!warning]+ Access-affecting command
>
> `airmon-ng check kill` stops network-management services and will disconnect other interfaces. Roll back with `sudo airmon-ng stop wlan1mon` and `sudo systemctl start NetworkManager`. Use only a dedicated lab adapter.

### Phase 5: control testing in the lab

Test each control with a safe, client-side action in your own lab:

- Wrong passphrase on a test client: expect association failure and a log entry ([[Strong-Wireless-Authentication]]).
- Client isolation: ping between two lab clients on the guest SSID; expect failure ([[Wireless-Client-Isolation]]).
- Guest isolation: attempt to reach the staff VLAN and AP management from a guest client; expect failure ([[Guest-Network-Isolation]]).
- PMF: confirm a client without PMF cannot associate when `ieee80211w=2` ([[Protected-Management-Frames]]).
- RADIUS: use `eapol_test` with correct and incorrect credentials and observe Access-Accept versus Access-Reject ([[RADIUS-Configuration]]).
- Roaming: move a client between two lab APs and confirm secure, fast transition ([[Secure-Roaming]]).

For password-strength assessment, capture only your own AP's handshake passively and test it offline with [[Aircrack-ng]] or [[hcxtools]] in the lab. This measures whether your chosen passphrase resists guessing; it must never be done with traffic from networks or users you do not own. A passphrase that survives a reasonable test is evidence; a passphrase that falls immediately is a finding.

### Phase 6: reporting

Each finding should contain:

- Title and severity (for example high, medium, low).
- Scope: which SSID, AP, or process is affected.
- Evidence: command output, log lines, or capture snippets, clearly labelled as illustrative or actual.
- Root cause: why the setting is wrong.
- Impact: what an attacker could do.
- Recommendation: the specific change, with a note reference.
- Verification method: how to prove it is fixed.
- Owner and target date.

Rank findings by risk, not by the order in which they were discovered. A single guest VLAN that can reach the management interface outranks dozens of cosmetic issues.

## Evidence quality

The style of evidence matters as much as its presence:

- Label illustrative output clearly, so a reader cannot mistake an example for a measurement.
- Prefer live command output or captured frames over a screenshot of a settings page, because settings pages can lie about what is running.
- Record versions: AP firmware, hostapd, wpa_supplicant, RADIUS, and client OS. Behaviour changes between versions.
- Timestamp evidence and tie it to the test that produced it.
- Keep raw captures and logs with restricted access; they may contain personal data.

## Tools mapped to audit phases

| Phase | Tools and notes |
|---|---|
| Configuration review | [[hostapd]], `hostapd_cli`, `iw`, `bridge`, [[RADIUS-Configuration]] |
| RF survey | [[Kismet]], [[Wireshark-for-Wireless]], [[Aircrack-ng]] (passive capture of own AP) |
| Client testing | [[wpa_supplicant]], `nmcli`, [[802.1X-Deployment]] |
| Offline PSK strength | [[hcxtools]], [[Aircrack-ng]] on own capture only |
| Attack simulation understanding | [[Bettercap]] concepts only, with no hostile use |
| Continuous context | [[Wireless-Monitoring]], [[Wireless-Intrusion-Detection]] |

## Common findings and how to fix them

| Finding | Risk | Fix |
|---|---|---|
| WPA2-Personal with a short passphrase | Offline guessing | Long random passphrase or migrate to WPA3-SAE |
| PMF disabled | Forged deauth/disassociation | Set `ieee80211w=1`, then `2` after client check |
| WPS enabled | PIN bypass | Disable WPS on all APs |
| Guest on staff VLAN | Full internal exposure | Separate VLAN, isolation, firewall policy ([[Guest-Network-Isolation]]) |
| Shared admin password | No accountability, hard to revoke | Named accounts and unique secrets |
| Missing RADIUS redundancy | Authentications fail if server is down | Secondary server ([[Enterprise-Wi-Fi-Security]]) |
| No rogue-AP process | Rogue bridge goes unnoticed | Baseline and correlation ([[Rogue-AP-Detection]]) |
| Firmware years old | Known vulnerabilities | Patch and record version |

## Limitations and ethics

An audit is a snapshot. A clean result today does not guarantee the network stays clean, so pair it with monitoring and change control. A passive audit also cannot prove that a control would resist a determined attacker; it can only show that the configuration and observed behaviour match policy. State this limitation in the report.

Ethically, keep the audit within the authorised scope, do not collect real user credentials or personal traffic, and stop immediately if a test affects users outside the agreed window. Any offensive tool used in an audit should be used only against your own hardware and captures, framed as a defensive measurement.

## Level 5: continuous assurance

Mature organisations move from periodic audits to continuous assurance:

- Configuration is stored as code and compared against a golden baseline on every change, generating an automatic finding on drift.
- RF survey data is collected continuously by sensors and compared to the authorised AP baseline ([[Wireless-Monitoring]]).
- Migration metrics (WPA3 and PMF adoption) are tracked as key performance indicators rather than one-off projects.
- Audit findings are fed into a remediation tracker with owners and deadlines, and re-tested automatically where possible.
- Results are mapped to standards such as NIST SP 800-153 and reported to governance.

This turns the audit from an event into a feedback loop, which is the practical meaning of the [[Network-Security-Lifecycle]] in a wireless context.

## Summary

A wireless security audit is a scoped, evidence-based assessment of policy compliance. Work through authorisation, inventory, configuration review, RF survey, safe lab control testing, and a findings report with root cause, impact, recommendation, and verification. Use passive tools on your own hardware only, label evidence clearly, and pair the point-in-time result with continuous monitoring and change control.

## References

- [NIST SP 800-153: Guidelines for Securing Wireless Local Area Networks (WLANs)](https://doi.org/10.6028/NIST.SP.800-153) — NIST, 2012. Accessed 2026-11-23.
- [NIST SP 800-115: Technical Guide to Information Security Testing and Assessment](https://doi.org/10.6028/NIST.SP.800-115) — NIST, 2008. Accessed 2026-11-23.
- [IEEE 802.11 standard information](https://standards.ieee.org/ieee/802.11/7009/) — IEEE, current. Accessed 2026-11-23.
- [Kismet documentation](https://www.kismetwireless.net/docs/) — Kismet project, current. Accessed 2026-11-23.
- [hostapd.conf example configuration file](https://w1.fi/cgit/hostap/plain/hostapd/hostapd.conf) — hostapd / Jouni Malinen, current. Accessed 2026-11-23.
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark project, current. Accessed 2026-11-23.
