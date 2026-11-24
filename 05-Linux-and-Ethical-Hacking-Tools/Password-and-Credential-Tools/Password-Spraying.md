---
title: Password Spraying
aliases:
  - Password Spray Attack
  - Low-and-Slow Guessing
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

# Password Spraying

> [!info]+ Key idea
>
> Password spraying tries a small set of common passwords against many accounts, keeping the attempt count per account low to avoid lockout. It trades breadth for depth and is especially effective where a few weak passwords are widely used.

> [!warning]+ Authorized environments only
>
> All accounts and passwords here are dummy values on a local service you control. Never spray a third-party login endpoint, even slowly. Slow attacks are still unauthorised access attempts.

## Introduction

A conventional online guessing attack tries many passwords against one account. Account lockout and rate limiting stop it after a few failures. Password spraying inverts the pattern: the attacker picks one likely password and tries it against a long list of usernames, then moves to the next password. Each account sees only one or two failures, so per-account lockout is not triggered.

The technique is old but remains effective, particularly against large organisations where some users will have chosen a seasonal password, a default password, or a password based on the company name. It is often used in the early stages of an intrusion to find a foothold, after which the attacker moves laterally.

Spraying is distinct from credential stuffing. Stuffing uses many different pairs, each tied to a specific account from a breach. Spraying uses a tiny set of passwords applied broadly. The two have different telemetry and slightly different defences, though both are online attacks.

MITRE ATT&CK categorises spraying under brute force. Defensive guidance emphasises multi-factor authentication, smart lockout rather than simple thresholds, and monitoring for failures spread across accounts.

## Fundamentals

The attack has three parameters: the username list, the password list, and the delay between attempts.

The username list may come from a directory, an email pattern, a public staff page, or an earlier reconnaissance step. In a lab, you create it yourself from dummy names. In an authorised engagement, it comes from the agreed scope.

The password list is deliberately small. Common choices include a season and year, the organisation name with a digit, and the classic weak passwords that appear at the top of breach lists. A list of five to twenty passwords is typical; a list of thousands would look like a conventional brute-force attack and trigger alarms.

The delay controls how many attempts are made per unit time. A slow spray may take hours or days, which helps it blend into normal traffic. An attacker may spread requests across source addresses to further dilute per-IP signals.

The success condition is any successful login. Because the password list is small, a single success is enough to continue the intrusion. Attackers often stop spraying as soon as one account is compromised.

The following diagram contrasts spraying with per-account brute force.

```mermaid
flowchart TD
    SUB["Small password list"] --> U1["Try password one at user one"]
    U1 --> U2["Try password one at user two"]
    U2 --> U3["Try password one at user three"]
    U3 --> DONE{"More passwords"}
    DONE -->|"Yes"| NEXT["Move to next password"]
    NEXT --> U1
    DONE -->|"No"| END["Stop"]
    U1 --> HIT["Any success ends the spray"]
    U2 --> HIT
    U3 --> HIT
```

## Technical internals

From the server's point of view, each request is a normal login with a wrong password. The pattern emerges only when logs are aggregated by password, source, and time. A naive lockout that counts failures per account will not fire because each account sees one failure. A naive per-IP rate limit may be avoided by distributing requests.

Advanced spraying tools can pause between passwords, vary user agents, and respect lockout responses. Some target protocols that expose authentication without an interactive form, such as remote access services, because those endpoints may have weaker monitoring. The same principle applies anywhere a login endpoint exists.

Detection features include the number of distinct accounts with failures from one source or related sources in a window, the reuse of the same failing password across accounts where the server can observe it, the ratio of nonexistent-account attempts, and a source that attempts logins across many services in the organisation. Logging the attempted password is sensitive; if it is done, access to those logs must be tightly controlled and retention short.

Smart lockout differs from simple lockout. Instead of locking after a fixed number of failures, it considers risk signals: an unusual source, a known-bad password, a mismatch with historical behaviour. This raises the cost of spraying without making it easy to deny service to legitimate users.

## Practical lab demonstration

Use a local service you own with dummy accounts. The following Python example tries two dummy passwords against three dummy usernames with a short delay. It is a safe, small-scale illustration.

```python
import requests
import time

BASE = "http://192.168.56.20/login"
usernames = ["alice", "bob", "carol"]
passwords = ["lab-only-dummy-1", "bravo2026"]

for password in passwords:
    for username in usernames:
        response = requests.post(
            BASE,
            data={"username": username, "password": password},
            timeout=5,
            allow_redirects=False,
        )
        print(username, password, response.status_code)
        time.sleep(1)
```

Prerequisites are Python 3.11 or later, the maintained `requests` library installed in a virtual environment, and a local lab service on the private address shown. The printed lines show the status code for each dummy attempt; interpret them against your own service. Do not paste an imagined status code as expected output.

A defensive check for the same lab is to count failures by source across accounts. The following pseudo-query describes the idea in plain structured text rather than a fabricated query result:

```text
GROUP authentication events by source IP over a five-minute window
COUNT distinct usernames with a failure
ALERT when the count exceeds ten and the ratio of failures to successes is high
```

Implement this in whatever log platform the lab uses. Verify by running the gentle spray above and confirming that an alert appears. Then add multi-factor authentication to one dummy account and confirm that a correct first-factor password alone no longer produces a usable session.

## Security analysis

### Prerequisites and mechanism

The attacker needs a username list, a small password list, and access to a login endpoint. The mechanism is ordinary authentication with a low per-account failure count. Success depends on at least one user having a password in the small list.

### Impact

A single successful spray can give an attacker a foothold. From there they may read email, access shared files, or reset other credentials. The impact is amplified if the compromised account has privileged roles.

### Detection

Look for one source touching many accounts with failures, repeated use of the same failing password, attempts against nonexistent accounts, and logins that succeed after a failure pattern. Correlate across services and over longer windows than a single attack, because a slow spray may span days.

### Prevention and mitigation

Multi-factor authentication is the strongest control because a correct password alone is insufficient. Smart lockout and layered rate limits raise the attacker's cost. Breached-password screening removes common choices. Removing or randomising usernames makes enumeration harder. Password managers and passkeys reduce the number of weak passwords that exist.

### Limitations

Simple lockout policies can be turned into a denial-of-service tool by an attacker who deliberately fails on many accounts. Smart lockout reduces this risk. Multi-factor authentication based on SMS can be bypassed through SIM swap or phishing, so phishing-resistant methods are preferable.

## Advanced topics

### Slow sprays and low-and-slow detection

An attacker who spaces attempts over days may stay below short alerting windows. Detection should therefore include long-window baselines, such as the number of accounts with a single failure from one source over a week. This is more expensive to compute but catches patient attackers.

### Spraying against protocols

Some protocols expose password authentication without a web form. Examples include remote access and mail protocols. These endpoints often lack the bot-detection signals available in a browser. Defences include disabling legacy authentication, enforcing modern protocols, and applying the same telemetry across all entry points.

### Interaction with lockout design

The choice between lockout and no lockout is a risk trade-off. Lockout stops spraying but enables denial of service. No lockout avoids denial of service but allows unlimited guessing. Smart lockout, progressive delays, and challenges are the middle ground. These are described in [[Account-Lockout]] and [[Authentication-Rate-Limiting]].

### Threat intelligence

Common spray passwords change with seasons and news events. Organisations can maintain a small internal list of currently likely passwords and screen against it at creation time. This is a lightweight addition to breached-password screening and can be updated from the organisation's own observed failure data without storing plaintext.

## Context and evolution

Spraying became prominent as lockout policies improved. When a service locks an account after a handful of failures, the traditional strategy of trying thousands of passwords against one user stops working. Attackers adapted by reversing the loop. Instead of many passwords against one account, they use one password against many accounts. The per-account failure count stays low, so the lockout never triggers.

The technique is especially effective in large organisations because the probability that at least one user has chosen a common password grows with the number of users. A password that only one percent of users choose still yields a foothold in an organisation of a thousand people. This is a simple application of probability: if the chance of failure per account is 0.99, the chance that all thousand accounts fail is 0.99 to the power of a thousand, which is less than one in twenty thousand.

Public reporting on intrusions frequently mentions spraying as an initial access method. It requires little sophistication: a username list, a short password list, and a script. The low cost means it is used by both opportunistic criminals and targeted actors. Defenders should assume it will be attempted against any internet-facing login endpoint.

## Spraying beyond web forms

The web login form is the most visible target, but the technique applies anywhere password authentication is exposed.

Remote access services are common targets because they often sit directly on the internet and may not have the same bot-detection signals as a web application. A legacy protocol that accepts password authentication without device registration is particularly exposed. Disabling such protocols is usually a more effective control than tuning their lockout settings.

Mail protocols can be targeted with the same approach. A successful login to a mailbox is valuable because it enables password resets on other services and provides a channel for business email compromise. Monitoring should cover these entry points with the same rigour as the web application.

Application programming interfaces sometimes expose authentication endpoints that bypass the front end. If the API has weaker rate limits than the web form, an attacker will use it. A defensive review should enumerate every path that accepts credentials and confirm that the same controls apply.

Cloud identity providers are frequent targets because one successful login can grant access to many connected applications. They usually provide smart lockout and rich telemetry, but the organisation must enable and monitor it. The shared responsibility model means the provider supplies the controls and the customer must configure them.

## Worked detection example

Consider a lab identity service with five hundred dummy accounts. A normal day shows a few failed logins scattered across the population, from many different sources, with most users succeeding on the first attempt.

An attacker sprays the password `lab-only-dummy-1` against all five hundred accounts over an hour from one source. Each account records exactly one failure, so a per-account lockout threshold of five never fires. A per-source request rate limit of one request per second also does not fire if the attacker spaces requests slightly further apart.

What does fire is an aggregate rule: more than fifty distinct usernames with a failure from the same source within a ten-minute window. A second rule catches the same pattern even when sources rotate: more than one hundred accounts with a failure from sources in the same network range within an hour. A third rule looks at the password itself if the service is allowed to log a one-way fingerprint of it, and notices that the same fingerprint appears in hundreds of failures.

Implement these rules in the lab log platform, then run the gentle spray example from earlier and confirm that an alert appears. Tune the thresholds against a week of normal traffic so that legitimate patterns, such as a shared NAT address for a whole office, do not generate constant alerts. Record the tuning decisions so that future analysts understand why the thresholds are what they are.

## Common misconceptions

A lockout policy is often presented as the complete answer to guessing. spraying shows why it is not. The attacker never exceeds the threshold on any single account, so the policy does nothing. Layered rate limits and MFA are required.

A long, complex password protects the account that uses it, but spraying does not care about one account. It looks for the weakest password in a large population. The organisational defence is to ensure that weak passwords cannot exist, through screening and password managers.

Slow spraying is sometimes assumed to be undetectable because it stays below short windows. Long-window aggregation catches it, as described earlier. The cost is more computation in the log platform, which is a reasonable trade-off for a high-value identity service.

MFA fatigue is a separate risk. An attacker with a correct first factor can trigger repeated push prompts until a user approves one. Training and number-matching prompts reduce this risk; phishing-resistant authenticators remove it.

## Defensive takeaways

Design lockout around the attacker's ability to stay below a threshold. A per-account counter alone cannot see a campaign that gives each account one failure. Aggregate across accounts and sources, over both short and long windows, and treat a rise in distinct failing usernames as a first-class signal.

Make the first factor less decisive. Mandatory multi-factor authentication means that a correct password from a spray does not produce a usable session. Prefer phishing-resistant authenticators, because they also block the follow-up attempts that use a real password at a convincing fake site.

Cover every entry point. Web forms, remote access services, mail protocols, and APIs all accept credentials, and an attacker will use the weakest path. Inventory them, apply the same controls to each, and verify with a lab test that a spray against any of them produces the expected alert.

Keep the response rehearsed. A spray that finds one account can escalate quickly through password resets and lateral movement. A runbook that covers session revocation, credential reset, second-factor re-enrolment, and user notification reduces the time an attacker has.

## Summary

Password spraying tries a few common passwords across many accounts to stay below per-account lockout thresholds. It is effective where weak passwords are common and monitoring is fragmented. Detect it by aggregating failures across accounts and sources over both short and long windows, and mitigate with multi-factor authentication, smart lockout, layered rate limits, and breached-password screening. Keep every demonstration local with dummy credentials.

## Related notes

- [[Credential-Stuffing]]
- [[Credential-Reuse]]
- [[Authentication-Rate-Limiting]]
- [[Account-Lockout]]
- [[Multi-Factor-Authentication]]

## References

- [MITRE ATT&CK — Brute Force: Password Spraying](https://attack.mitre.org/techniques/T1110/003/) — MITRE, current. Accessed 2026-11-25.
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-25.
- [NIST SP 800-63B: Digital Identity Guidelines](https://pages.nist.gov/800-63-3/sp800-63b.html) — NIST, June 2017, with later updates. Accessed 2026-11-25.
- [Microsoft guidance on smart lockout](https://learn.microsoft.com/en-us/azure/active-directory/authentication/concept-sspr-lockout) — Microsoft, current. Accessed 2026-11-25.
- [OWASP Credential Stuffing Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Credential_Stuffing_Prevention_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-25.
- [CISA guidance on multi-factor authentication](https://www.cisa.gov/MFA) — CISA, current. Accessed 2026-11-25.
