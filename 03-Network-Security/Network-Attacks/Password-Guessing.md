---
title: Password Guessing
aliases:
  - Online Password Guessing
  - Authentication Oracle Guessing
tags:
  - network-security
  - credential-attacks
  - brute-force
  - detection
type: attack-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Password Guessing

> [!info]+ Key idea
>
> Online password guessing submits candidate passwords to a real authentication service and uses its response as an oracle: accepted or rejected. Each guess costs a network round trip and is recorded in logs, so the attack is constrained by rate limits and lockout. That constraint is also its detection opportunity.

> [!note]+ Prerequisites
>
> Read [[HTTP]], [[HTTPS]], [[TCP]], and `[[Weak-Authentication]]` first. Compare this note with `[[Brute-Force-Attacks]]` and `[[Dictionary-Attacks]]` for offline cracking, and `[[Password-Spraying]]` for the low-and-slow variant. Identity and access management controls are in `11-Identity-and-Access-Management/` (path text; domain empty).

---

## 1. What Online Guessing Is

Online password guessing is the systematic submission of candidate passwords to a live authentication endpoint. It is called online because the target service is involved in every attempt. The attacker sends a username and a candidate password, observes whether the service accepts it, and repeats.

The service acts as an oracle: a black box that answers a yes-or-no question. This is the defining difference from offline attacks. In an offline attack, described in `[[Brute-Force-Attacks]]`, the attacker has captured a hash or other verifier and tests candidates locally at high speed with no interaction and no logs. Online guessing is slow and noisy; offline cracking is fast and quiet.

Three related terms are worth separating.

- Password guessing in this note means many candidates against one or a few accounts at a rate the service will accept.
- Password spraying, covered in `[[Password-Spraying]]`, means a small number of common passwords against many accounts, deliberately staying below lockout thresholds per account.
- Credential stuffing means reusing username and password pairs known from other breaches. It is a form of guessing with a very effective candidate list. MITRE ATT&CK classifies it under T1110.004.

---

## 2. The Authentication Exchange as a Protocol

Every online guess follows the same structure, whatever the application.

1. The client opens a connection to the service, often over [[TLS]].
2. The client submits an authentication request containing an identity and a candidate secret.
3. The server validates the secret against its identity store.
4. The server returns a result: success with a session token, or failure with an error.
5. The server records the attempt in an audit log.

For HTTP form authentication, the request may look like this.

```text
POST /login HTTP/1.1
Host: lab-portal.lab.local
Content-Type: application/x-www-form-urlencoded
Content-Length: 47

username=labuser&password=Lab-Only-Password-123
```

The response on success is typically a redirect and a `Set-Cookie` header; on failure it is an error page with HTTP 200 or 401. Because the response code is not always reliable, detection should look at body content and at authentication logs rather than status codes alone.

For HTTP Basic authentication (RFC 7617) the credential is in the `Authorization` header of every request. For SSH (RFC 4252) the password is carried inside the encrypted transport, so a packet sensor cannot read it but the SSH server still logs each attempt.

### 2.1 Where the guess is checked

The validation backend matters. It may be a local database on the application server, a directory service such as Active Directory, a RADIUS server, or an identity provider using SAML or OIDC. In each case the number of attempts that can be made per second depends on the capacity of that backend. This is why online guessing can become a denial-of-service vector: a flood of guesses can exhaust application threads or lock many accounts.

---

## 3. Rate Limits and Lockout

### 3.1 Rate limiting

A rate limit caps the number of authentication attempts from a source over a period. Common dimensions are:

- per source IP address, for example 10 attempts per minute;
- per account, for example 5 attempts per 15 minutes;
- per session or device cookie;
- global, across the whole service.

Good implementations combine dimensions. A per-IP limit alone is defeated by distributing attempts across many source addresses. A per-account limit alone is defeated by spraying one password across many accounts. Progressive delay, where each failure adds a longer wait, slows an attacker without permanently denying the user access.

### 3.2 Account lockout

Lockout disables an account after a threshold of failed attempts. It has three parameters.

- Threshold: the number of failures that triggers lockout.
- Counter reset: how long without failures before the counter is cleared.
- Lockout duration: how long the account stays locked, or until an administrator unlocks it.

The interaction with guessing is direct. A low threshold stops a determined guesser quickly, but it also lets an attacker lock a user out by deliberately failing. A high threshold reduces that denial-of-service risk but gives the guesser more attempts. NIST SP 800-63B advises using a threshold around 100 or more for user accounts where the risk of denial of service matters, combined with other controls such as MFA and breached-password screening. That guidance is specifically about password-based authentication and should be read in full before a policy is changed.

> [!warning]+ Lockout is not a substitute for MFA
>
> Lockout slows guessing but does not stop a single correct guess, does not help against credential replay, and can be turned into a denial-of-service tool. MFA changes the value of a correct password guess. Treat lockout as one layer, not the control.

### 3.3 Username enumeration

A subtle weakness appears when the service reveals whether a username exists. If an unknown username returns "account not found" and a known username returns "wrong password", the attacker can enumerate valid accounts before guessing. The fix is to return an identical generic response for both cases, with similar timing and response length. Timing differences are especially easy to overlook: a server that performs an expensive password hash only for existing users will respond measurably faster for unknown users.

---

## 4. Probability and Effort

Online guessing is governed by the same keyspace ideas as offline brute force, but multiplied by network cost.

If candidates are chosen uniformly from a space of size K, the expected number of attempts before success is approximately K/2, and the probability of success after n attempts is approximately n/K. For example, if the password space being tried contains 10,000 plausible candidates, 100 attempts give roughly a one percent chance of hitting the right one, assuming uniform selection and no prior information. Real candidate lists are not uniform, which is why guessing with common passwords succeeds far more often than the uniform model suggests.

The time cost is attempts multiplied by round-trip time plus server processing. At 10 attempts per second, 10,000 attempts take about 17 minutes per account. A rate limit of one attempt per second stretches that to nearly three hours, and a lockout after 10 failures stops it after 10 seconds of attempts. These numbers are illustrative; measure your own lab.

The practical conclusion is that online guessing against a single well-protected account is usually impractical. It becomes practical when the service has no throttling, when many accounts are targeted, or when the candidate list is excellent, as in credential stuffing.

---

## 5. Normal and Abnormal Behaviour

Normal behaviour:

- a user fails one or two logins, then succeeds or stops;
- failures are spread across many accounts and sources with no common pattern;
- the service responds with a generic error regardless of whether the username exists;
- failed attempts are logged with source address, username, and timestamp.

Abnormal behaviour:

- dozens or hundreds of failures for one account from one source in a short time;
- a steady, regular interval between attempts, which is a hallmark of an automated script;
- a spike in requests to the login endpoint without a corresponding spike in successful sessions;
- many accounts locked out in a short window;
- a distributed set of source addresses sending the same candidate passwords;
- login requests whose `User-Agent` or TLS fingerprint is identical across many supposedly different clients.

---

## 6. Prerequisites, Root Cause, and Impact

Prerequisites:

- network reach to the authentication endpoint;
- a username or a list of usernames;
- a candidate password list;
- tolerance for the attempt being logged.

The root cause is an authentication endpoint that accepts unlimited or weakly limited proof attempts. The server treats every attempt as independent and does not accumulate evidence that the client is hostile.

Impact:

- account compromise if a guess succeeds;
- account lockout and denial of service for legitimate users;
- load on the identity backend, which can degrade the whole service;
- a successful guess is often the first step in lateral movement, described in `[[Lateral-Movement]]`.

---

## 7. Detection

### 7.1 Wireshark and TShark

A packet sensor sees guesses only when the authentication channel is not encrypted. On a lab HTTP endpoint, the following filter and command are useful.

```text
http.request.method == "POST" && http.request.uri contains "/login"
```

```bash
# Purpose: count login POST attempts per source IP in a lab PCAP.
tshark -r lab-capture.pcapng \
  -Y 'http.request.method == "POST" && http.request.uri contains "/login"' \
  -T fields -e ip.src | sort | uniq -c | sort -rn
```

`sort | uniq -c | sort -rn` groups identical source addresses and orders them by count. It requires only read access to your own capture. A single source with hundreds of attempts is the pattern to look for. With HTTPS the HTTP fields are not visible; use connection counts and timing instead, or rely on server logs.

### 7.2 Zeek

Zeek can track attempts to a login URI using a script with a table keyed by client address.

```zeek
@load base/protocols/http

global login_attempts: table[addr] of count &default=0 &create_expiry=5min;

event http_request(c: connection, method: string, original_URI: string,
                   unescaped_URI: string, version: string)
{
    if ( method == "POST" && /\/login/ in original_URI )
    {
        login_attempts[c$id$orig_h] += 1;
        if ( login_attempts[c$id$orig_h] == 20 )
            NOTICE([$note=Notice::ACTION_NOTE,
                    $msg=fmt("Twenty login POSTs from %s in five minutes", c$id$orig_h),
                    $conn=c]);
    }
}
```

The table counts requests per originator with a five-minute expiry. The notice fires exactly once at the twentieth request, avoiding an alert storm. Adjust the threshold to your lab's normal traffic. Verify the field names against your Zeek version; they are stable in Zeek 6.x for the `http_request` event.

### 7.3 Suricata

```suricata
alert http any any -> $HOME_NET any (msg:"LAB Repeated login POST activity"; flow:established,to_server; http.method; content:"POST"; http.uri; content:"/login"; nocase; threshold:type both, track by_src, count 20, seconds 60; sid:1000401; rev:1;)
```

The `threshold` keyword suppresses the alert until 20 matching requests from one source within 60 seconds, then fires once. This is the standard way to express "many attempts" in a signature. Test with a lab PCAP replay using `suricata -r lab-capture.pcapng -S local.rules` and confirm the alert appears only when the threshold is crossed.

### 7.4 Identity logs

The most reliable detection is in authentication logs, because it works with encryption.

- Count failures per account and per source over fixed windows.
- Alert on a failure-then-success sequence from a new source.
- Alert on lockout events, especially many at once.
- Correlate with successful logins to find a low-and-slow pattern that never triggers a high-volume threshold.
- Compare the username in the failure with the account's normal source networks.

---

## 8. Prevention and Mitigation

1. Enforce MFA, preferably phishing-resistant, so a correct password guess is not enough.
2. Apply rate limiting per account, per source, and per device, plus progressive delay.
3. Configure lockout with a threshold that balances guessing resistance against denial of service, following NIST SP 800-63B.
4. Return generic authentication errors and make response timing consistent to prevent username enumeration.
5. Screen new and changed passwords against lists of known-compromised values, as recommended by NIST SP 800-63B.
6. Use long, unique passwords. Length increases keyspace far more cheaply than symbol substitution.
7. Monitor authentication logs and alert on the patterns in section 5.
8. Protect the login endpoint with a web application firewall where appropriate, and place it behind a reverse proxy that can absorb load.
9. Separate privileged accounts from ordinary accounts and require stronger authentication for them.
10. Review and disable stale accounts that nobody is monitoring.

---

## 9. Safe Lab Example

Assumed versions: Ubuntu 24.04 with a lab web application, Suricata 7.x, Zeek 6.x, TShark 4.x. Network `192.168.56.0/24`, dummy credential `labuser` / `Lab-Only-Password-123`.

1. Snapshot the lab VM and confirm the application is reachable only from the lab network.
2. Create a local account with the dummy credential and log in once successfully to establish a baseline.
3. Script a small loop of incorrect guesses against your own account, stopping after 25 attempts. Keep the rate low enough not to cause a denial of service.
4. Capture the traffic and run the TShark command in section 7.1. Confirm the per-source count matches what you generated.
5. Load the Zeek script and the Suricata rule and confirm one notice and one alert.
6. Add a per-source rate limit or progressive delay to the application, repeat the loop, and record the increase in elapsed time.
7. Enable generic error messages and verify that an unknown username and a wrong password produce the same response body and similar timing.
8. Clean up: delete the account, remove the rate-limit change if desired, restore the snapshot, and delete the capture.

> [!warning]+ Access-affecting configuration
>
> Rate limits and lockout can block your own access. Use a separate break-glass account that is exempt from the policy during testing, and keep console or out-of-band access. Never test guessing against an account or service you do not own.

---

## 10. Limitations

- Encrypted authentication hides the credential from packet inspection, so network detection must rely on volume and timing rather than content.
- A determined attacker can stay below any fixed threshold by slowing down; this is the subject of `[[Password-Spraying]]`.
- Lockout counts are only useful if the service logs them centrally. Local logs on several servers are easy to miss.
- The uniform-probability model is a simplification; real password distributions are heavily skewed toward common choices.
- Credential stuffing with correct pairs from a breach is not really guessing and may bypass lockout if the account is not monitored.

---

## References

- [NIST SP 800-63B: Digital Identity Guidelines — Authentication and Authenticator Management](https://pages.nist.gov/800-63-3/sp800-63b.html) — NIST, 2017 (revision 3, 2024). Accessed 2026-11-23.
- [OWASP Cheat Sheet Series: Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-23.
- [RFC 7617: The 'Basic' HTTP Authentication Scheme](https://www.rfc-editor.org/rfc/rfc7617) — IETF, September 2015. Accessed 2026-11-23.
- [RFC 4252: The Secure Shell (SSH) Authentication Protocol](https://www.rfc-editor.org/rfc/rfc4252) — IETF, January 2006. Accessed 2026-11-23.
- [MITRE ATT&CK, Brute Force: Password Guessing, T1110.001](https://attack.mitre.org/techniques/T1110/001/) — MITRE, current. Accessed 2026-11-23.
- [MITRE ATT&CK, Brute Force: Credential Stuffing, T1110.004](https://attack.mitre.org/techniques/T1110/004/) — MITRE, current. Accessed 2026-11-23.
- [Zeek Documentation](https://docs.zeek.org/en/master/) — Zeek, current. Accessed 2026-11-23.
- [Suricata User Guide](https://docs.suricata.io/en/latest/) — Suricata, current. Accessed 2026-11-23.
