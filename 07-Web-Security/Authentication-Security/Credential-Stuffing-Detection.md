---
title: Credential Stuffing Detection
aliases:
  - Credential Stuffing Monitoring
  - Stuffing Attack Detection
tags:
  - web-security
  - authentication
  - detection
  - credential-stuffing
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Credential Stuffing Detection

> [!info]+ Key idea
>
> Credential stuffing uses username and password pairs from breaches across many sites. Detection looks for velocity, distribution, and breached credential signals in login logs rather than for repeated hits on a single account.

## 1. Fundamentals

### 1.1 Definition

Credential stuffing is an automated login attack that tries leaked username and password pairs on a target service. It works because users reuse passwords. Unlike brute force, each pair is tried only once or twice, so per-account rate limits may not fire.

Detection focuses on patterns across accounts: many logins from one source, many distinct accounts tried in a short time, unusual user agents, and credentials known to appear in breaches.

### 1.2 Why it is hard to detect

A stuffing attempt looks like a normal login except for context. The password may even be correct for some accounts. A single attempt per account stays below typical thresholds. Detection therefore uses aggregate signals and threat intelligence.

### 1.3 Simple example

A local test log shows 200 login attempts in one minute from one source address, each for a different username, all with the same user agent string. That pattern is a stuffing signature. A benign user would not behave that way.

### 1.4 Terminology

- Velocity: the rate of attempts over time.
- Distribution: the spread of attempts across accounts and sources.
- Breached credential: a pair known from a public leak.
- User agent: a header describing the client software.
- Bot signature: a pattern associated with automated tools.

### 1.5 Safety boundary

All examples use synthetic local logs. Do not collect real credentials or test against external services.

## 2. Architecture and Technical Internals

### 2.1 Signals

Useful signals include the following.

- Attempts per source per minute.
- Distinct usernames per source per minute.
- Distinct sources for one account per minute.
- User agent and header consistency.
- Geographic or network novelty.
- Success rate of attempts.
- Known breached credentials.

### 2.2 Detection pipeline

```mermaid
flowchart LR
  A["Login Logs"] --> B["Normalize and Enrich"]
  B --> C["Velocity Rules"]
  B --> D["Breached Credential Check"]
  C --> E["Risk Score"]
  D --> E
  E --> F["Alert or Block"]
```

Normalization makes fields consistent. Enrichment adds geography and reputation. Rules and intelligence feed a risk score that drives a decision.

### 2.3 Logging requirements

Logs should record a timestamp, source address, username or account identifier, user agent, outcome, and a request identifier. They must not record passwords. A stable account identifier helps correlate attempts without storing raw input.

### 2.4 Breached credential checks

A service can hash the password on submission and compare the hash with a set of hashes from known breaches. This should be done without revealing whether a specific password is in the set. Use a k-anonymity style range query or a local maintained list.

### 2.5 Risk scoring

A simple score adds points for high velocity, many distinct accounts from one source, a known bot user agent, and a breached credential. Threshold crossings trigger an alert or a step-up challenge.

## 3. Security Analysis

### 3.1 Prerequisites

The attacker needs a list of leaked pairs and a target list. Both are widely available. No vulnerability in the target is required beyond weak or reused passwords.

### 3.2 Impact

Success leads to account takeover. Attackers often use compromised accounts for fraud, further phishing, or lateral movement. A single successful login among thousands of attempts is enough.

### 3.3 Detection challenges

Attackers distribute attempts across many source addresses and rotate user agents. Legitimate traffic can also produce high velocity, for example during a marketing campaign. Detection must balance false positives and false negatives.

### 3.4 Prevention

Encourage unique passwords, check against breached credential lists, require multi-factor authentication, and apply risk-based challenges. See [[Multi-Factor-Authentication]] and [[Password-Policies]].

### 3.5 Limitations

Detection is probabilistic. A slow, well-distributed campaign may evade rules. Defense in depth is essential.

## 4. Practical Implementation

### 4.1 A local velocity check

```python
from collections import defaultdict
import time

def detect_velocity(events, window=60, threshold=20):
    now = time.time()
    counts = defaultdict(int)
    for event in events:
        if event["source"] and now - event["time"] <= window:
            counts[event["source"]] += 1
    return {source: count for source, count in counts.items() if count >= threshold}
```

Explanation: the function counts login attempts per source within a window and returns sources above the threshold. The dependency is the Python standard library. Expected output is a dictionary of suspicious sources. A common error is to count all events without the time window.

### 4.2 Distinct accounts per source

```python
def detect_spread(events, window=60, threshold=10):
    now = time.time()
    seen = defaultdict(set)
    for event in events:
        if now - event["time"] <= window:
            seen[event["source"]].add(event["account"])
    return {s: len(a) for s, a in seen.items() if len(a) >= threshold}
```

Explanation: the function finds sources that tried many distinct accounts. Expected output is a dictionary of source addresses and account counts. This signal distinguishes stuffing from a single user retrying a password.

### 4.3 Vulnerable and corrected logging

Here is a vulnerable log record.

```python
# Vulnerable: logs the submitted password in plain text.
log.info("login %s %s", username, password)
```

Here is the corrected record.

```python
# Corrected: logs identifiers and outcome without the secret.
log.info(
    "login account=%s source=%s outcome=%s request=%s",
    account_id, source, outcome, request_id,
)
```

The vulnerable version turns the log into a credential store. The corrected version preserves investigative value without secrets.

### 4.4 Lab verification checklist

1. Generate synthetic events with high velocity from one source.
2. Confirm the velocity rule fires.
3. Generate events across many accounts from one source.
4. Confirm the spread rule fires.
5. Confirm no password appears in logs.

## 5. Advanced Practice and Enterprise Considerations

### 5.1 Threat intelligence integration

Feeds of breached credential hashes help identify known pairs. Query them safely so the service does not reveal its full password to an external party. Store only a hash prefix in the query.

### 5.2 Behavioral analytics

Machine learning models can detect anomalous login patterns. They require careful tuning and monitoring for bias. Start with simple rules and add complexity only when the data supports it.

### 5.3 Response options

Responses include stepping up authentication, throttling, blocking a source, or forcing a password reset for affected accounts. Choose based on confidence. A false positive that blocks many users is costly.

### 5.4 Standards context

NIST SP 800-63B recommends checking memorized secrets against breached lists. OWASP guidance covers credential stuffing and authentication logging.

## 6. Worked Examples and Deeper Analysis

### 6.1 A single attempt per account

An attacker tries one pair for each of 500 accounts. Per-account limits never fire. The velocity rule sees 500 attempts from one source in a minute and alerts. This shows why aggregate signals are necessary.

### 6.2 Distributed attempts

The attacker uses many sources with five attempts each. A per-source threshold of twenty does not fire. A distributed rule that looks at total attempts across a short window is needed. Combine it with user agent consistency.

### 6.3 Case study: log with passwords

An application logs the password on every login. The log store is breached. Attackers obtain plaintext passwords for every user. The fix is to remove secrets from logs and rotate all passwords.

### 6.4 Testing locally

1. Build a synthetic event generator using local addresses.
2. Run the velocity and spread rules.
3. Confirm thresholds fire and do not fire for benign patterns.
4. Confirm logs contain no secrets.
5. Record observed outputs.

### 6.5 Common errors

- Logging passwords. Fix: log identifiers only.
- Per-account limits only. Fix: add aggregate rules.
- No time window. Fix: define windows explicitly.
- Ignoring user agent patterns. Fix: include as one signal.

## 7. Detection Checklist

1. Login logs contain timestamps, sources, accounts, outcomes, and request identifiers.
2. Logs contain no passwords or tokens.
3. Velocity rules are defined and tested.
4. Distinct-account spread rules are defined and tested.
5. Breached credential checks are used safely.
6. Alerts have clear thresholds and owners.
7. Response options are documented.
8. False positive rates are reviewed.

## 8. Final Notes

Credential stuffing succeeds because passwords are reused. Detection looks across accounts rather than within one account. Combine velocity, distribution, and breached credential signals, and never store secrets in logs.

## 9. Extended Discussion

### 9.1 Why per-account limits fail

A stuffing attack deliberately stays under per-account thresholds. One attempt per account is enough if the pair is correct. The only way to see the campaign is to look at the aggregate behavior of the source or the whole service.

### 9.2 Privacy in detection

Detection logs contain identifiers and network addresses. Treat them as sensitive data with retention limits and access controls. A security log that is kept forever becomes a privacy liability.

### 9.3 Measuring effectiveness

Track the number of alerts, the true positive rate, and the number of accounts protected. Review false positives with the operations team. Tune thresholds based on evidence rather than intuition.

### 9.4 Relationship to brute force

Brute force targets one account with many guesses. Stuffing targets many accounts with one guess each. The controls overlap but the detection signals differ. See [[Brute-Force-Protection-Testing]].

## 10. Deep Dive

### 10.1 Building a synthetic event set

To test detection rules, generate a synthetic event set with three groups. The first group is benign logins at a normal rate. The second is a brute force pattern with many failures for one account. The third is a stuffing pattern with one attempt for each of many accounts from a common source. Run the rules against the set and confirm that only the intended groups trigger.

Label every record as synthetic. This prevents a reader from mistaking generated data for captured evidence.

### 10.2 Normalization details

Source addresses may appear in different formats. User agents may vary in case and ordering. Account identifiers may be email addresses or numeric identifiers. Normalize these fields before applying rules so equivalent events group together. A rule that compares raw strings will miss variations.

### 10.3 Enrichment value

Enrichment adds geography, network reputation, and device signals. A login from a new country for an account that normally logs in locally is suspicious. Enrichment should be fast and should fail open so that a service outage does not block logins.

### 10.4 Breached credential checking safely

A service should not send a full password hash to an external service. A k-anonymity approach sends only a short prefix of the hash and receives a range of candidate suffixes. The service compares locally. This protects the user's password from the lookup provider.

### 10.5 Threshold tuning

A threshold that is too low floods the team with alerts. A threshold that is too high misses slow attacks. Start with a conservative rule and measure the alert volume. Adjust based on observed false positives and confirmed attacks. Record the reasoning.

### 10.6 Response escalation

Not every suspicious event needs a full block. A graduated response works better. Add risk points for each signal. At a low score, require an additional factor. At a high score, block the request and alert the operations team. See [[MFA-Fatigue]] for the limits of push approvals.

### 10.7 Privacy and retention

Detection logs contain account identifiers and network addresses. Keep them only as long as needed for investigation. Restrict access and audit queries. A detection system that keeps personal data forever creates a new liability.

### 10.8 Testing the rules

1. Generate a benign event set and confirm no alerts.
2. Generate a brute force set and confirm the velocity rule fires.
3. Generate a stuffing set and confirm the spread rule fires.
4. Vary user agents to confirm normalization works.
5. Confirm no password appears in any event.

Record observed results. Mark steps that cannot be performed as untested.

### 10.9 Common mistakes

- Counting only failures. A stuffing attempt with a correct password is a success but still part of the campaign.
- Ignoring distributed sources. Add a global velocity rule.
- Logging secrets. Use an allowlist of fields.
- No owner for alerts. Assign responsibility.

### 10.10 Reporting

A finding should describe the pattern observed, the rule that missed it, and the proposed change. Include synthetic event examples rather than real user data.

## 11. Extended Material

### 11.1 The difference from brute force in practice

A brute force attack targets one account with many passwords. A stuffing attack targets many accounts with one password each. Local tests should generate both patterns and confirm that different rules fire. This distinction matters because a rule tuned only for failures will miss a stuffing campaign whose password is correct for some accounts.

### 11.2 The role of success rate

A stuffing campaign usually has a low success rate, perhaps one correct pair among thousands. A high failure rate across many accounts in a short window is a strong signal. Track the ratio alongside absolute counts. A single failed login is normal; a thousand failures across a thousand accounts is not.

### 11.3 Bot detection signals

Automated clients often send consistent headers, lack browser-specific fields, and request pages in a mechanical order. These signals are useful but can be imitated. Treat them as one input to a risk score rather than a definitive test. A local lab can vary headers to confirm that normalization works.

### 11.4 Credential hashing checks

When checking a submitted password against a breached list, hash it locally and query with a short prefix. Never send the plaintext. Keep the local check fast so login latency is not affected. A tester can confirm that no plaintext leaves the service by inspecting local network traffic in the lab.

### 11.5 Response playbook

Define what happens when stuffing is confirmed. Options include throttling the source, requiring additional factors for affected accounts, and forcing password resets where a credential is known to be breached. The playbook should name an owner and a decision threshold.

### 11.6 Measuring false positives

A rule that blocks a shared corporate proxy may affect many legitimate users. Monitor the number of blocked legitimate logins and provide a way to appeal. Tune thresholds with real operational data, not guesses.

### 11.7 Privacy considerations

Detection systems process account identifiers and network addresses. Minimize retention, restrict access, and document the purpose. A detection log that is kept forever creates a detailed activity history that may not be justified.

### 11.8 Standards support

NIST SP 800-63B recommends checking memorized secrets against breached lists. OWASP provides a Credential Stuffing Prevention Cheat Sheet. These sources support the layered approach described here.

### 11.9 Final checklist and reflection

1. Log identifiers and outcomes, never passwords.
2. Normalize source and user agent fields before rules.
3. Apply both per-source and global velocity rules.
4. Check breached credential hashes safely.
5. Use graduated responses rather than immediate blocks.
6. Assign owners to alerts and tune thresholds with data.
7. Limit retention and restrict access to detection logs.

A final point for learners: credential stuffing is a business problem as much as a technical one. It succeeds because users reuse passwords across sites. Technical controls reduce the damage, but unique passwords and password managers address the cause. A complete defense combines user education, breached credential checks, multi-factor authentication, and detection.

### 11.10 Additional study questions

1. Why does a per-account rate limit fail against stuffing? Because each account sees only one attempt.
2. What signal distinguishes stuffing from brute force? Many distinct accounts from one source.
3. Why must breached credential lookups avoid sending full hashes? To protect the user's password from the lookup provider.
4. What is the risk of a permanent block? Denial of service against legitimate users.
5. Why minimize log retention? Detection logs contain personal data.

A student should also consider how an attacker might evade each rule. Rotating source addresses defeats per-source limits. Slow campaigns defeat short windows. Mixed user agents defeat simple bot signatures. The answer is layered signals with graduated responses rather than one clever rule.

### 11.11 Final comparison table

| Signal | Brute force | Stuffing |
|---|---|---|
| Failures per account | High | Low, often one |
| Distinct accounts per source | Low | High |
| Password correctness | Usually wrong | Sometimes correct |
| Best rule | Per-account velocity | Cross-account spread |

The two attacks need different rules. A single rule will miss one of them. A layered detection system applies both and combines them into a risk score.

### 11.12 Last reminder

Breached credential checking is prevention, not detection. It stops a known leaked pair before login succeeds. Detection catches campaigns using pairs that are not yet in any public list. Both are needed.

### 11.13 Closing thought

Stuffing attacks change slowly over time. Review rules quarterly and compare them with recent incidents. A rule that has not been revisited in a year is likely out of date.

### 11.14 Final note

A detection rule is only as good as its data quality. Missing source addresses or inconsistent account identifiers will break it. Verify the fields in your login logs before writing rules.

### 11.15 Closing remark

A successful detection program combines prevention, monitoring, and response. No single control stops stuffing. Check breached credentials at login, watch for aggregate patterns, and have a playbook ready when a campaign is confirmed.

### 11.16 Final thought

Test the rules with synthetic data before relying on them. A rule that has never fired on a controlled sample may be misconfigured.

## Summary

Credential stuffing detection uses aggregate login signals to find automated use of leaked password pairs. Log identifiers without secrets, apply velocity and spread rules, check breached credentials safely, and tune responses to avoid false positives.

## References

- [NIST SP 800-63B: Authentication and Authenticator Management](https://pages.nist.gov/800-63-3/sp800-63b.html) — NIST, June 2017. Accessed 2026-11-26.
- [OWASP Credential Stuffing Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Credential_Stuffing_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
