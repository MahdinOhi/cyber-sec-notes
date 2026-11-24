---
title: Credential Stuffing
aliases:
  - Credential Stuffing Attack
  - Automated Reuse Attack
tags:
  - linux
  - passwords
  - attack-technique
  - authorized-lab
type: attack-technique
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Credential Stuffing

> [!info]+ Key idea
>
> Credential stuffing replays username and password pairs obtained from one service against many other services. It does not crack hashes; it exploits password reuse and weak online controls.

> [!warning]+ Authorized environments only
>
> Any demonstration here targets a local service you own with dummy credentials you created. Never submit guessed credentials to a third-party site, never use leaked pair lists, and never automate logins against systems without explicit written permission.

## Introduction

When a service is breached, attackers often obtain plaintext username and password pairs, either because the service stored passwords badly or because they captured them at login. Those pairs are then tested automatically against other sites. Because many people reuse passwords, a small percentage of attempts succeeds. The attack is called credential stuffing.

It differs from password cracking in a fundamental way. Cracking is an offline search against a verifier. Stuffing is an online sequence of normal login requests. The service sees every attempt, which means rate limiting, bot detection, and monitoring can stop it. The attacker's advantage is scale: a botnet or cloud infrastructure can generate huge numbers of requests from many addresses, making simple per-IP limits ineffective.

Credential stuffing is categorised in MITRE ATT&CK under valid accounts and credential access techniques. It is one of the most common ways accounts are taken over at scale, and it is a leading cause of account takeover fraud. Its success depends on three things: a supply of leaked pairs, password reuse, and login endpoints without strong defences.

The defensive response operates at each of those points. Reduce reuse with password managers and passkeys. Reduce the value of leaked pairs with breached-password screening. Reduce the success of automated requests with rate limiting, multi-factor authentication, and bot detection.

## Fundamentals of the attack

A stuffing campaign has several stages.

First, the attacker acquires a list of pairs. This may come from a breach, a phishing campaign, or a previous compromise. The list is normalised: whitespace is removed, usernames are lowercased where appropriate, and obvious formatting noise is cleaned.

Second, the attacker enriches and prioritises the list. Email addresses are a common username, so a breached email password may also unlock other services. Pairs associated with high-value targets are tried first.

Third, the attacker configures automation. Requests are distributed across many IP addresses to avoid rate limits, user agents are varied to look like real browsers, and delays are inserted to mimic human timing. CAPTCHA solving services may be used where a challenge appears.

Fourth, the requests are sent. The attacker watches for successful logins, which are confirmed by a redirect, a session cookie, or a change in response. Successful accounts are labelled for later use.

Fifth, the attacker exploits the access. For an email account, this may mean creating a forwarding rule and searching for financial information. For a retail account, it may mean changing a shipping address. The damage often extends beyond the immediate service.

The following diagram shows the campaign flow.

```mermaid
flowchart TD
    PAIRS["Leaked dummy pairs"] --> CLEAN["Normalise list"]
    CLEAN --> PRIORITY["Prioritise high-value targets"]
    PRIORITY --> BOT["Distribute requests across bots"]
    BOT --> LOGIN["Submit normal login requests"]
    LOGIN --> CHECK{"Success"}
    CHECK -->|"Yes"| TAKE["Take over account"]
    CHECK -->|"No"| NEXT["Next pair"]
    NEXT --> BOT
```

## Technical internals

From the defender's perspective, a stuffing request looks like an ordinary login. The HTTP method, form fields, and headers may be realistic. What gives it away is the pattern: many accounts tried in a short time, a distribution of source addresses that does not match the customer base, and a failure rate far above normal.

Infrastructure matters. Attackers often use residential proxies so that requests appear to come from ordinary home connections. This defeats simple IP reputation checks. They may rotate user agents and cookies, and they may keep a low request rate per address to stay below thresholds.

Detection therefore uses aggregate signals rather than single events. Useful features include the number of distinct accounts attempted per source over a window, the ratio of failures to successes, attempts against accounts that do not exist, the geographic distribution of sources, and the timing regularity of requests. Machine-learning systems can combine these into a risk score, but a fixed set of well-chosen rules is often a good starting point.

Rate limiting must be designed carefully. A per-account limit alone allows an attacker to try one password against each of a million accounts. A per-IP limit alone allows a botnet with a million addresses to try one each. Effective designs combine both, plus limits across related accounts and adaptive challenges.

## Practical lab demonstration

Use a local web service you control, such as an intentionally vulnerable application in an isolated virtual machine, and dummy accounts only. The following Python example sends a small number of dummy pairs to a local endpoint. It is deliberately gentle and limited to a lab address.

```python
import requests
import time

BASE = "http://192.168.56.20/login"
dummy_pairs = [
    ("labuser", "lab-only-dummy-1"),
    ("labuser", "bravo2026"),
    ("otheruser", "lab-only-dummy-1"),
]

for username, password in dummy_pairs:
    response = requests.post(
        BASE,
        data={"username": username, "password": password},
        timeout=5,
        allow_redirects=False,
    )
    print(username, response.status_code)
    time.sleep(1)
```

Prerequisites are Python 3.11 or later, the maintained `requests` library, and a local service on the private lab address shown. Install the library with `python -m pip install requests` inside a virtual environment. `allow_redirects=False` lets you see the raw response, which is useful for judging success. The one-second delay keeps the exercise gentle; it is not a realistic attacker configuration.

A defensive rate-limit check can be written for the same lab service. For example, a simple counter in the application can reject an account after five failures in a minute. Test it by sending six wrong dummy passwords and confirming the sixth is rejected with a 429 status code. Record the exact behaviour of your own service rather than assuming this output.

Never point such a script at a public website. Even a small number of automated logins without permission can violate law and terms of service.

## Security analysis

### Attack prerequisites and mechanism

The attacker needs leaked pairs, automation infrastructure, and a target login endpoint without sufficient controls. The mechanism is ordinary authentication; nothing is broken cryptographically. Success depends on reuse and on the absence of a second factor.

### Impact

Account takeover leads to data access, fraud, and further attacks. A compromised mailbox is especially damaging because it enables password resets on other services. Organisations face regulatory notification duties and reputational harm.

### Detection

Monitor for a spike in failed logins across many accounts, a high failure ratio, attempts against nonexistent accounts, unusual source distributions, and requests with inconsistent client fingerprints. Correlate with threat intelligence about newly breached credential sets. Alert on impossible travel and on changes to account recovery settings after a suspicious login.

### Prevention and mitigation

Enable multi-factor authentication, which blocks most stuffing attempts even when the password is correct. Screen passwords against breached lists at creation and at login. Implement layered rate limits and adaptive challenges. Use bot detection that considers behaviour rather than only IP reputation. Encourage passkeys, which remove the reusable password. Monitor for session anomalies after login.

### Limitations

Multi-factor authentication can be bypassed if it relies on SMS codes and an attacker controls the victim's phone number through SIM swapping. Phishing-resistant methods are stronger. Rate limiting can affect legitimate users if thresholds are too strict. Breached-password screening only helps if the password is in a known list.

## Advanced topics

### Bot detection and behavioural signals

Modern defences examine how a request is made. Mouse movements, keystroke timing, and browser fingerprints can distinguish a scripted client from a human, though determined attackers can mimic many of these signals. The more durable approach is to bind authentication to a cryptographic authenticator, as passkeys do.

### Breach intelligence integration

When a large set of pairs is publicly reported, an organisation can check its own accounts proactively. The check should use a hashed, privacy-preserving method and should result in a forced reset for matches. Acting quickly matters because attackers often test fresh pairs within hours.

### Response workflow

A confirmed stuffing campaign calls for several actions: raise rate limits temporarily, force resets for affected accounts, revoke active sessions, review account changes made during the window, and notify users. Preserve logs for investigation. Communicate clearly so that users do not fall for follow-up phishing that references the incident.

### Relationship to password spraying

Stuffing uses many passwords against many accounts, with each pair specific to an account. Spraying uses a few common passwords against many accounts. Both are online attacks and both are stopped by similar controls, but their telemetry differs: stuffing has a high failure ratio across varied passwords, while spraying shows the same password repeated across accounts. See [[Password-Spraying]].

## Economics of a stuffing campaign

Understanding why stuffing persists helps explain the defences. The attacker's cost is low because the pairs are already available and the requests are automated. Even a success rate well below one percent can be profitable when the list contains millions of pairs and the targeted accounts have monetary value.

The defender's cost is asymmetric. Every request reaches the login endpoint, and each verification may run an expensive KDF. A campaign can therefore cause resource exhaustion even when it fails to compromise accounts. This is why rate limiting is not merely a security control but also a capacity control.

Attackers reduce their cost further by reusing infrastructure. A botnet or a pool of residential proxies is rented rather than built. Lists are shared and rechecked over time, because a password that worked once may still work later if the service did not force a reset.

The defender can shift the economics in several ways. MFA raises the attacker's cost sharply because a correct password no longer ends the attack. Breached-password screening reduces the number of pairs that will ever work. Rate limiting and challenges increase the time and infrastructure needed. Passkeys remove the reusable secret entirely. None of these is perfect alone, but together they make a campaign unattractive.

## Worked detection example

Suppose a lab service sees a normal baseline of 200 failed logins per day spread across 150 distinct accounts, mostly from the organisation's own address ranges. An attacker begins stuffing with 5,000 pairs over two hours from a set of residential proxy addresses.

Several signals appear. The rate of failures rises by more than an order of magnitude. The number of distinct accounts with a failure climbs sharply. The geographic distribution of source addresses changes. The ratio of failures to successes is extreme. The user-agent strings may be inconsistent with the usual browser population. Each signal alone might be explainable, but together they form a clear pattern.

A practical detection rule combines them: alert when distinct failing accounts in ten minutes exceeds three times the baseline for that hour, and more than half of the sources are new. A second rule alerts when a single source produces failures across more than twenty accounts in a short window. A third rule watches for a successful login preceded by failures from the same source across many accounts, which suggests the attacker finally hit a correct pair.

Test these rules in the lab using the gentle script from earlier. Record the observed values rather than assuming them. Tune against a week of baseline traffic so that a busy Monday morning does not trigger an alert. Document the tuning so that future analysts know what was considered normal.

## Defensive checklist

A practical review of login defences can be organised as a short checklist.

Confirm that multi-factor authentication is available and required for privileged accounts, with phishing-resistant methods preferred.

Confirm that layered rate limits exist for the account identifier, source address, and global traffic, with a shared counter store for clustered deployments.

Confirm that breached-password screening runs at registration and password change using a privacy-preserving protocol.

Confirm that responses do not reveal whether an account exists or which factor failed.

Confirm that logs capture source, account, outcome, and device signals without recording passwords.

Confirm that alerting uses aggregate patterns rather than a single failed login.

Confirm that a response procedure exists for raising limits, resetting affected accounts, revoking sessions, and notifying users.

Confirm that passkeys or other phishing-resistant authenticators are offered where possible.

Walking through this list against a real system usually reveals at least one gap, which is why it is worth doing periodically.

## Common misconceptions

Stuffing is not the same as cracking. Cracking is offline and cryptographic; stuffing is online and uses known plaintext pairs. A service with excellent password hashing can still be vulnerable to stuffing.

A high failure rate is not evidence that the defence is working. If an attacker can keep trying indefinitely, the service is merely recording the attack. Effective defences cap the attempts and alert on the pattern.

Blocking a single IP address is not a sufficient response. Attackers rotate addresses, and a shared address may belong to many legitimate users. Layered limits and behavioural signals are more robust.

MFA is not a complete answer if recovery is weak. An attacker who can reset the second factor through a helpdesk process has bypassed it. Recovery must be designed and monitored as carefully as login.

## Defensive takeaways

Attack the supply, not just the requests. Breached-password screening removes pairs that would otherwise work, and passkeys remove the reusable secret entirely. These reduce the attacker's success rate even before a request reaches the login endpoint.

Layer the limits. A single dimension is always bypassable: per-account limits miss spraying, per-IP limits miss botnets, and global limits miss a slow campaign. Combine them in the application and at the edge, with a shared store so that a cluster behaves as one service.

Make MFA mandatory for anything valuable. A correct password should not be the end of the authentication decision. Prefer authenticators that check the service origin, and protect the recovery process with equal care.

Alert on patterns, not events. One failed login is noise; hundreds of accounts failing from new sources in ten minutes is a campaign. Build rules from a measured baseline, test them in the lab, and revise them as traffic changes.

## Summary

Credential stuffing automates logins with leaked username and password pairs, exploiting reuse rather than cracking hashes. It succeeds at scale when services lack layered rate limits and multi-factor authentication. Detect it with aggregate telemetry across accounts and sources, mitigate with MFA, breach screening, adaptive challenges, and passkeys, and respond with resets and session revocation. Practise only against a local lab service with dummy credentials.

## Related notes

- [[Credential-Reuse]]
- [[Password-Spraying]]
- [[Authentication-Rate-Limiting]]
- [[Account-Lockout]]
- [[Multi-Factor-Authentication]]

## References

- [OWASP Credential Stuffing Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Credential_Stuffing_Prevention_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-25.
- [MITRE ATT&CK — Brute Force: Credential Stuffing](https://attack.mitre.org/techniques/T1110/004/) — MITRE, current. Accessed 2026-11-25.
- [NIST SP 800-63B: Digital Identity Guidelines](https://pages.nist.gov/800-63-3/sp800-63b.html) — NIST, June 2017, with later updates. Accessed 2026-11-25.
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-25.
- [Have I Been Pwned: Pwned Passwords API](https://haveibeenpwned.com/API/v3#PwnedPasswords) — T. Hunt, current. Accessed 2026-11-25.
- [WebAuthn Level 2](https://www.w3.org/TR/webauthn-2/) — W3C, 2021. Accessed 2026-11-25.
