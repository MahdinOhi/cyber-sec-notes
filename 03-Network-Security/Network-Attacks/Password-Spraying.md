---
title: Password Spraying
aliases:
  - Low-and-Slow Password Attack
  - Horizontal Password Guessing
tags:
  - network-security
  - credential-attacks
  - detection
  - identity
type: attack-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Password Spraying

> [!info]+ Key idea
>
> Password spraying tries one or a few common passwords against many accounts, keeping the attempt count per account below lockout thresholds. It trades depth for breadth: instead of many guesses against one user, it makes one guess against each of many users. Because each individual account looks normal, detection has to correlate across accounts.

> [!note]+ Prerequisites
>
> Read `[[Password-Guessing]]`, `[[Weak-Authentication]]`, and `[[Password-Guessing]]`'s discussion of lockout first. Compare `[[Dictionary-Attacks]]` and `[[Credential-Replay]]`. Identity and access management policy belongs in `11-Identity-and-Access-Management/` (path text; domain empty).

---

## 1. Definition and Rationale

Password spraying is an online guessing technique that tests a small set of passwords against a large set of usernames. The attacker deliberately limits attempts against any single account so that lockout is never triggered. If a lockout threshold is five failures, an attacker may try one password per account and try again only after the counter resets.

The technique exploits two facts.

- Many users choose the same small set of passwords, especially predictable seasonal values such as a company name plus the current year.
- Per-account lockout thresholds do not see a threat when each account sees only one or two failures.

The result is a low-and-slow pattern that defeats the simplest defences. It is classified by MITRE ATT&CK as T1110.003, a sub-technique of Brute Force.

---

## 2. How It Differs From Related Attacks

| Attack | Passwords per account | Accounts | Typical pace | Main obstacle |
|---|---|---|---|---|
| Password guessing | Many | One or few | Fast | Lockout and rate limits |
| Password spraying | One or a few | Many | Slow | Per-account correlation |
| Credential stuffing | One known pair | Many | Medium | Detection of reused breached pairs |
| Dictionary attack (offline) | Many | One verifier | Very fast | Hash cost and salt |
| Brute force (offline) | Exhaustive | One verifier | Very fast | Keyspace and hash cost |

Credential stuffing is close to spraying but uses pairs known to be valid elsewhere, so the success rate per attempt is higher. Spraying uses a small guess such as a default or seasonal password and assumes reuse across users.

---

## 3. Mechanism and Protocol Behaviour

### 3.1 Gathering accounts

A spraying campaign needs a list of valid usernames. Sources include:

- directory enumeration through protocols that reveal account names;
- usernames embedded in email addresses found on public pages;
- error messages that distinguish an existing user from an unknown one;
- previous reconnaissance described in `[[Active-Reconnaissance]]` and `[[Service-Enumeration]]`.

The enumeration problem is covered in `[[Password-Guessing]]` under username enumeration. A service that returns a generic "invalid credentials" message makes this step harder but not impossible.

### 3.2 Choosing candidates

Candidates are usually very common passwords, values tied to the organisation, or defaults. Because the number of attempts per account is small, quality matters more than quantity. A list of three well-chosen values can be more effective than a list of three hundred random ones.

### 3.3 Pacing and distribution

The attacker spaces attempts to stay below detection thresholds. Pacing may be:

- per account, waiting until a lockout counter resets;
- per source address, rotating through proxies or cloud IP ranges;
- per time window, using a regular interval with jitter to avoid a perfectly mechanical signature.

The attacker may also spread attempts across different authentication endpoints, such as a web portal, a VPN, and an email service, because each endpoint may keep separate counters. This is why centralised identity logs matter: they show the same account being targeted across services.

### 3.4 Message sequence

The following diagram shows one round of a lab spraying campaign against three accounts. It uses only lab accounts and a dummy password.

```mermaid
sequenceDiagram
    participant A as "Attacker lab VM 192.168.56.20"
    participant P as "Lab identity service 192.168.56.30"
    participant L as "Log collector"
    A->>P: Login labuser1 / Lab-Only-Password-123
    P->>L: Failure for labuser1, source 192.168.56.20
    P->>A: Generic failure
    A->>P: Login labuser2 / Lab-Only-Password-123
    P->>L: Failure for labuser2, source 192.168.56.20
    P->>A: Generic failure
    A->>P: Login labuser3 / Lab-Only-Password-123
    P->>L: Failure for labuser3, source 192.168.56.20
    P->>A: Generic failure
    Note over L: Single source, many accounts, identical password
    Note over A: Per-account counters stay at 1, below lockout
```

The key observation for detection is in the log collector, not in any single failed login. Each account looks normal; the correlation across accounts reveals the campaign.

---

## 4. Normal and Abnormal Behaviour

Normal behaviour:

- a user mistypes a password once or twice and then succeeds;
- failures are spread across many users, passwords, and source networks;
- a user authenticates from the same device and location over time;
- a password reset is followed by a successful login from the expected device.

Abnormal behaviour:

- many accounts fail exactly once with the same password in a short window;
- one source address or one TLS fingerprint touches many accounts without success;
- failed logins arrive at a steady, regular interval with slight jitter;
- a password that is common or seasonally relevant is used across unrelated accounts;
- attempts target low-privilege and high-privilege accounts in a similar pattern;
- a successful login follows a failure from a new source for several accounts in sequence.

---

## 5. Prerequisites, Root Cause, and Impact

Prerequisites:

- a list of usernames;
- a small set of likely passwords;
- reach to an authentication endpoint with no effective cross-account throttling;
- patience, because the pace must stay below thresholds.

Root cause is the absence of cross-account correlation. A control that only counts failures per account cannot see an attack that keeps each count low. A second root cause is password reuse across users, which makes a single candidate valuable many times.

Impact:

- compromise of one or more accounts, potentially including privileged ones;
- a foothold for lateral movement, described in `[[Lateral-Movement]]`;
- account lockouts if the attacker is careless, causing denial of service;
- difficulty of investigation, because no single account shows a dramatic spike.

---

## 6. Detection

### 6.1 Identity logs

The strongest detection is in the identity provider, not in packet capture. Useful queries include:

- count distinct usernames with a failed login from the same source in a time window;
- count distinct usernames sharing the exact same failed password value, if the system records it safely;
- detect a source that fails once against many accounts and then succeeds against one;
- detect impossible travel and new-device logins following a campaign;
- correlate attempts across VPN, web, and email endpoints.

A simple conceptual query in a log analytics language is shown below. It is illustrative and must be adapted to the fields your platform provides.

```text
signinLogs
| where Result == "Failure"
| summarize Accounts = dcount(User), Attempts = count()
      by SourceIp, bin(TimeGenerated, 15m)
| where Accounts >= 10
```

The query groups failures by source address and 15-minute window, counts distinct accounts, and keeps groups with ten or more accounts. That is the spraying shape. Note that it depends on identity telemetry rather than network packets.

### 6.2 Wireshark and TShark

If the lab endpoint uses plain HTTP, requests can be counted directly.

```bash
# Purpose: count distinct posted usernames per source in a lab capture.
tshark -r lab-capture.pcapng \
  -Y 'http.request.method == "POST" && http.request.uri contains "/login"' \
  -T fields -e ip.src -e http.file_data \
  | sort -u | cut -d: -f1 | sort | uniq -c
```

The command extracts source address and request body, removes duplicates, and counts per source. The `cut` delimiter is illustrative because form encoding uses `=` and `&`; adjust it to your data. No privileges are required to read your own capture. With HTTPS the bodies are encrypted, so use connection metadata or server logs instead.

### 6.3 Zeek

A Zeek script can count distinct login usernames per source. Zeek does not parse arbitrary form bodies by default, so in a lab you would extract the username from the URI or use an HTTP body analyser. A simplified version using a table of sets follows.

```zeek
@load base/protocols/http

global spray_seen: table[addr] of set[string] &create_expiry=5min;

event http_request(c: connection, method: string, original_URI: string,
                   unescaped_URI: string, version: string)
{
    if ( method == "POST" && /\/login/ in original_URI )
    {
        if ( c$id$orig_h !in spray_seen )
            spray_seen[c$id$orig_h] = set();
        add spray_seen[c$id$orig_h][c$id$resp_h];
        if ( |spray_seen[c$id$orig_h]| == 10 )
            NOTICE([$note=Notice::ACTION_NOTE,
                    $msg=fmt("One source touched ten login targets: %s", c$id$orig_h),
                    $conn=c]);
    }
}
```

This version counts distinct destination hosts rather than usernames, which works without body parsing. Verify field and type syntax against your Zeek version before relying on it.

### 6.4 Suricata

```suricata
alert http any any -> $HOME_NET any (msg:"LAB Distributed login attempts from single source"; flow:established,to_server; http.method; content:"POST"; http.uri; content:"/login"; nocase; threshold:type both, track by_src, count 10, seconds 300; sid:1000701; rev:1;)
```

The threshold fires after ten login POSTs from one source in five minutes. Because spraying is slow, the window must be longer than for ordinary guessing. Test with a replayed lab capture and tune to your normal traffic.

---

## 7. Prevention and Mitigation

1. Enforce MFA everywhere, especially on remote access and privileged accounts. This is the most effective control because a correct password guess alone is not enough.
2. Apply rate limits across multiple dimensions: per account, per source IP, per device, and globally. Cross-account thresholds are what catch spraying.
3. Configure lockout carefully using NIST SP 800-63B guidance, and alert on lockout events rather than relying on them silently.
4. Screen passwords against known-compromised and organisation-specific wordlists at creation time.
5. Return generic authentication errors and keep response timing consistent to prevent username enumeration.
6. Remove or disable stale accounts that are not monitored, because they are ideal spraying targets.
7. Centralise authentication logs so cross-account and cross-service correlation is possible. See `11-Identity-and-Access-Management/` (path text).
8. Add risk-based checks such as impossible travel, new device, and known hostile source reputation.
9. Use phishing-resistant authenticators for privileged accounts to reduce the value of any guessed password.
10. Tune detection to look for breadth, not just depth: distinct accounts per source, distinct sources per account, and shared failed values.

---

## 8. Safe Lab Example

Assumed versions: Ubuntu 24.04 with a lab identity service, Windows 11 23H2 client, Suricata 7.x, Zeek 6.x, TShark 4.x. Network `10.0.0.0/24`; lab accounts `labuser1`, `labuser2`, `labuser3` with the dummy password `Lab-Only-Password-123`.

1. Snapshot the VMs and confirm the network is isolated.
2. Create three lab accounts and confirm each can log in successfully once.
3. Set a lockout threshold of five failures on the lab service.
4. From the lab attacker VM, send one failed login per account using the dummy password, then wait. Confirm that no account is locked.
5. Capture the traffic and run the TShark command in section 6.2. Confirm that one source touched three accounts.
6. Load the Suricata rule with a threshold of three rather than ten for this small lab, replay the capture, and confirm an alert.
7. Enable MFA on the lab service and repeat. Confirm that even a correct guess is insufficient.
8. Clean up: delete the accounts, restore the lockout setting, restore snapshots, and delete captures.

> [!warning]+ Scope and access
>
> Only use accounts you created in the lab. Cross-account rate limiting and lockout can affect legitimate users, so change them only on your own service and keep a break-glass account. Never test spraying against a service you do not own.

---

## 9. Limitations

- Many accounts may be targeted from many sources, which defeats a per-source threshold. Cross-account correlation on the identity side is still required.
- A service with no failed-attempt logging cannot support this detection at all.
- Lockout counters that reset too quickly make spraying easier; counters that never reset make denial of service easier.
- Stealthy spraying may be indistinguishable from ordinary user error over a short window; longer baselines help.
- If the attacker already has a valid session token, no password attempt occurs and this detection does not apply; see `[[Credential-Replay]]`.

---

## References

- [MITRE ATT&CK, Brute Force: Password Spraying, T1110.003](https://attack.mitre.org/techniques/T1110/003/) — MITRE, current. Accessed 2026-11-23.
- [NIST SP 800-63B: Digital Identity Guidelines — Authentication and Authenticator Management](https://pages.nist.gov/800-63-3/sp800-63b.html) — NIST, 2017 (revision 3, 2024). Accessed 2026-11-23.
- [Microsoft Learn, detected password spray attacks](https://learn.microsoft.com/en-us/microsoft-365/security/defender/identities/detected-password-spray-attacks) — Microsoft, current. Accessed 2026-11-23.
- [RFC 7617: The 'Basic' HTTP Authentication Scheme](https://www.rfc-editor.org/rfc/rfc7617) — IETF, September 2015. Accessed 2026-11-23.
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark, current. Accessed 2026-11-23.
- [TShark manual page](https://www.wireshark.org/docs/man-pages/tshark.html) — Wireshark, current. Accessed 2026-11-23.
- [Zeek Documentation](https://docs.zeek.org/en/master/) — Zeek, current. Accessed 2026-11-23.
- [Suricata User Guide](https://docs.suricata.io/en/latest/) — Suricata, current. Accessed 2026-11-23.
