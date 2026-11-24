---
title: Authentication Rate Limiting
aliases:
  - Login Rate Limiting
  - Brute-Force Throttling
tags:
  - linux
  - passwords
  - defense
  - fundamentals
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Authentication Rate Limiting

> [!info]+ Key idea
>
> Rate limiting caps how many authentication attempts are accepted in a time window. It is the primary defence against online guessing because it makes large-scale trial impossible, while account lockout handles repeated failures against a single account.

> [!note+] Scope
>
> This note focuses on the online login path. The offline cost per guess is handled by [[Password-Hashing]] and the storage design in [[Password-Storage]].

## Introduction

An online password guessing attack submits candidates through the normal login endpoint. Unlike an offline attack, every attempt is visible to the service. Rate limiting exploits that visibility: after a certain number of attempts, the service slows down, challenges, or rejects further requests.

The control seems simple but has subtle design requirements. A limit per account stops brute force against one user but not spraying across many users. A limit per source address stops a single machine but not a botnet using many addresses. A limit that is too aggressive denies service to legitimate users who mistype a password. A limit that is too loose provides little protection.

Good designs combine several dimensions and adapt to risk. They also return a clear response, usually HTTP 429 with a Retry-After header for web services, so that clients know to back off. Logging the decisions is essential for detection and tuning.

## Fundamentals of rate limiting algorithms

Several algorithms are common.

Fixed window counts requests within a calendar window, such as one minute. It is simple and cheap but has an edge effect: an attacker can send the maximum just before the window resets and the maximum just after, doubling the effective rate.

Sliding window log stores a timestamp for each request and counts those within the last interval. It is accurate but expensive in memory for high-volume services.

Sliding window counter is a compromise that weighs counts from the current and previous windows. It approximates the sliding log with much less storage.

Token bucket keeps a bucket of tokens that refills at a fixed rate. Each request consumes a token; when the bucket is empty, the request is rejected or delayed. It allows short bursts within a long-term average, which suits interactive logins.

Leaky bucket processes requests at a fixed output rate, smoothing bursts entirely. It is more appropriate for traffic shaping than for authentication, where a small burst of user retries is normal.

For authentication, a token bucket combined with sliding counters across multiple dimensions is a practical choice. The key dimensions are the account identifier, the source IP address, a subnet or ASN, and a global aggregate. Applying several limits in parallel is sometimes called a layered or defence-in-depth approach.

The following diagram shows the decision path.

```mermaid
flowchart TD
    REQ["Login request"] --> IDENT["Extract account and source"]
    IDENT --> CHK["Check counters across dimensions"]
    CHK --> ALLOW{"Under all limits"}
    ALLOW -->|"Yes"| AUTH["Proceed to verify credentials"]
    ALLOW -->|"No"| REJ["Return 429 with Retry-After"]
    AUTH --> RESULT["Success or failure"]
    RESULT --> REC["Update counters and logs"]
    REJ --> REC
```

## Technical internals

An application-level limiter needs a shared counter store when it runs on more than one server. An in-memory dictionary works for a single process but not for a cluster. A maintained store such as Redis is typically used, with atomic operations to avoid race conditions. The counter key includes the dimension and the current time bucket; the expiry is set so that old buckets are removed automatically.

Where the limiter sits in the stack matters. A reverse proxy can stop requests before they reach the application, which saves CPU and avoids expensive KDF derivations. A web application firewall can add behavioural signals. The application itself must still enforce limits, because it sees the authenticated identity and the outcome of the attempt.

At the network layer, Linux offers tools that can throttle or block repeated connections. `nftables` supports rate limiting with the `limit` expression; the older `iptables` has a similar facility. Fail2ban watches logs and updates firewall rules to block addresses with repeated failures. These tools are useful for services such as SSH but should not be the only control for a web application, because they cannot see which account was targeted.

The HTTP response should be consistent. A 429 status code with a Retry-After header tells a well-behaved client to pause. For a login form, the user-facing message should be generic and should not reveal which dimension triggered the limit. Internally, the event should be logged with the key, the limit, and the outcome.

## Practical lab configuration

The following examples assume a disposable Ubuntu 24.04 virtual machine on the private lab network. Take a snapshot first.

SSH itself does not provide a built-in request rate limit for password attempts, but PAM can add one. `pam_faillock` or `pam_tally2` on older systems counts failures and denies further attempts for a period. A typical configuration in `/etc/pam.d/common-auth` on Debian family systems adds lines similar to:

```text
auth required pam_faillock.so preauth silent deny=5 unlock_time=300
auth sufficient pam_unix.so
auth [default=die] pam_faillock.so authfail deny=5 unlock_time=300
auth optional pam_faillock.so authsucc
```

`deny=5` allows five failures before denial, and `unlock_time=300` sets a five-minute lock. The `preauth` line checks before authentication, `authfail` records a failure, and `authsucc` resets the counter on success. The exact syntax and file location vary by distribution; check the manual page and keep a root session open. This is lockout rather than smooth rate limiting, and it has the denial-of-service trade-off discussed in [[Account-Lockout]].

For a web service behind Nginx, the `limit_req` directive provides token-bucket style limiting:

```text
http {
    limit_req_zone $binary_remote_addr zone=login:10m rate=1r/s;

    server {
        location /login {
            limit_req zone=login burst=5 nodelay;
            proxy_pass http://127.0.0.1:8080;
        }
    }
}
```

This creates a shared zone keyed by client address with a rate of one request per second and a burst of five. `nodelay` rejects excess requests immediately rather than queuing them. Test with a local client and observe 429 responses when the burst is exceeded; the exact status depends on the `limit_req_status` setting, which defaults to 503 in some versions. Set it explicitly to 429 if you want that code. Because the key is only the address, this example does not stop a distributed attack; add an application-level account key.

Confirm the loaded configuration before reloading:

```bash
sudo nginx -t && sudo systemctl reload nginx
```

If the test fails, the reload does not happen, which protects the running service. Undo the change by removing the lines and reloading again when the lab is finished.

## Security analysis

### Attack surface

The limiter is itself a target. An attacker may try to poison counters, exhaust the counter store, or bypass the key by rotating addresses or usernames. A naive key based only on a header that the client controls is trivially bypassed.

### Prerequisites and mechanism

Rate limiting assumes that attempts are visible and attributable. Attackers reduce attributability with botnets and residential proxies, which is why multiple dimensions and behavioural signals are needed.

### Impact of failure

Without limits, online guessing and credential stuffing become practical. With limits that are too strict, legitimate users are locked out and support costs rise. A rate limiter that can be triggered for another user's account becomes a denial-of-service tool.

### Detection

Log every rejection with the key and dimension. A surge in 429 responses is a signal of an ongoing attack. Combine with authentication failure telemetry to distinguish an attack from a misconfigured client that is retrying aggressively.

### Mitigation

Use layered limits, shared counters, generic responses, and adaptive challenges. Pair rate limiting with multi-factor authentication so that even a correct password under a low rate still fails.

## Advanced topics

### Adaptive limits

A static limit treats all requests alike. Adaptive systems raise or lower the threshold based on risk: a known device on a familiar network gets a generous limit, while an unknown source gets a tight one. Risk can be derived from IP reputation, device fingerprint, and historical behaviour. The trade-off is complexity and the risk of unfairly penalising users on shared networks.

### Distributed counters

In a multi-region service, counters must be consistent across regions or an attacker can distribute attempts to stay under each local limit. A central store adds latency; a replicated store adds eventual consistency. Many designs use a coarse global limit plus tighter local limits as a compromise.

### Cost-based limiting

Because KDF verification is expensive, an attacker can cause resource exhaustion even with a modest request rate. Some services add a proof-of-work challenge or a CAPTCHA before the KDF runs when risk is elevated. This shifts some cost to the client and reduces server load during an attack.

### Interaction with lockout

Rate limiting and account lockout are complementary. Rate limiting throttles the overall flow; lockout stops repeated failures against one account. Both must consider denial-of-service risk. See [[Account-Lockout]] for the full discussion.

## Designing limits across dimensions

A single limit always leaves a gap. The following table shows what each dimension covers and how an attacker bypasses it.

| Dimension | What it stops | How it is bypassed |
|---|---|---|
| Account identifier | Brute force on one user | Spraying across many users |
| Source address | One machine hammering the service | Botnet or residential proxies |
| Subnet or ASN | A single hosting provider | Distribution across providers |
| Device or session | Repeated attempts from one client | New clients per attempt |
| Global aggregate | Very high overall volume | A slow campaign under the threshold |

A robust design applies all of them with different thresholds. The account limit can be tight because a legitimate user rarely needs many attempts. The global limit must be generous enough not to affect normal traffic spikes. Intermediate limits are tuned from measurement.

Keys must be derived from data the attacker cannot freely choose. An IP address is usable but can be rotated. A cookie can be discarded. A device fingerprint can be spoofed with varying success. The account identifier is stable but attacker-controlled. This is why the combination matters more than any single key.

## Implementation details worth checking

When a rate limiter runs on multiple servers, the counter store must be shared. An in-process dictionary gives each server a separate view, so an attacker who spreads requests across servers sees the limit multiplied by the number of servers. A maintained store such as Redis with atomic increment and expiry operations is the usual answer.

Counters should expire. A key that lives forever will eventually exhaust the store and turn the defence into a denial of service. Set an expiry equal to the window plus a margin, and monitor the size of the store.

The response should be uniform. A service that returns different status codes depending on which limit fired leaks information about its internal policy. A single generic response with a Retry-After header is sufficient for well-behaved clients and unhelpful to attackers mapping the system.

Verification cost should be considered. If the limiter runs after the KDF, an attacker can still force expensive derivations. Put a cheap check before the KDF wherever possible, and use a challenge when risk is high.

## Lab verification steps

Start with the Nginx configuration shown earlier. Reload with `nginx -t` first so that a syntax error does not stop the service. From a local client, send requests faster than the configured rate and observe that some are rejected. Record the actual status code from your own service rather than assuming 429; set `limit_req_status` explicitly if you want that value.

Then add an application-level key on the account identifier. Send many attempts against one account from a single address and confirm that the application limit fires even when the proxy limit does not. Send one attempt against each of many accounts and confirm that the account limit does not fire but the aggregate rule does.

Finally, check the logs. Each rejection should record the key, the limit name, and the outcome. Confirm that no password appears in the log. Clean up the configuration by removing the added lines and reloading when the lab is complete.

## Common misconceptions

A rate limiter is not a substitute for MFA. It slows guessing but a correct password within the allowed rate still succeeds. MFA is the control that makes a correct password insufficient.

Returning 429 is not enough if the client can ignore it. Attackers build retries into their tools. The limit must be enforced server-side, not requested politely.

A fixed window is not the same as a sliding window. The boundary effect allows an attacker to send two bursts around a reset. If precision matters, use a sliding counter or a token bucket.

A limiter that affects legitimate users is a security problem, not just a usability problem. Users who are blocked may resort to unsafe workarounds or contact a helpdesk that can be social-engineered. Tune from measured traffic and review the thresholds periodically.

## Relationship to denial of service

Rate limiting protects against one form of denial of service while potentially causing another. An attacker who can trigger the limit for a legitimate user effectively blocks that user. This is why account-scoped limits should be paired with MFA and smart signals rather than applied blindly.

Global limits can also be abused. If the limiter rejects requests once a threshold is crossed, an attacker can keep the service near that threshold and cause legitimate users to be rejected. A token bucket with a modest burst allowance absorbs short spikes, while adaptive thresholds based on observed traffic reduce the impact of a sustained flood.

The operational response matters as much as the algorithm. Monitor limiter rejections, distinguish an attack from a misconfigured client, and have a documented way to raise limits temporarily during an incident. Review thresholds after major traffic changes, such as a new marketing campaign or a seasonal peak, so that the control evolves with the service.

## Summary

Authentication rate limiting caps attempts across several dimensions such as account, source address, and global traffic. Token bucket and sliding window algorithms are common, and a shared counter store is required for clustered services. Apply limits at the proxy and the application, return a clear 429 response, and log decisions. Combine with account lockout, multi-factor authentication, and monitoring, and tune thresholds on real traffic to avoid denying legitimate users.

## Related notes

- [[Account-Lockout]]
- [[Credential-Stuffing]]
- [[Password-Spraying]]
- [[Multi-Factor-Authentication]]

## References

- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-25.
- [OWASP Credential Stuffing Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Credential_Stuffing_Prevention_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-25.
- [Nginx documentation — limit_req module](https://nginx.org/en/docs/http/ngx_http_limit_req_module.html) — Nginx, current. Accessed 2026-11-25.
- [pam_faillock(8) — Linux manual page](https://man7.org/linux/man-pages/man8/pam_faillock.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [RFC 6585 — Additional HTTP Status Codes, section 4](https://www.rfc-editor.org/rfc/rfc6585) — IETF, 2012. Accessed 2026-11-25.
- [MITRE ATT&CK — Brute Force](https://attack.mitre.org/techniques/T1110/) — MITRE, current. Accessed 2026-11-25.
