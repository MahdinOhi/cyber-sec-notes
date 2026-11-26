---
title: Brute Force Protection Testing
aliases:
  - Rate Limit Testing
  - Lockout Testing
tags:
  - web-security
  - authentication
  - testing
  - rate-limiting
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Brute Force Protection Testing

> [!info]+ Key idea
>
> Brute force protection testing verifies that an application slows or blocks repeated login attempts. Tests measure rate limits, lockout rules, timing differences, and error messages using a local application only.

## 1. Fundamentals

### 1.1 What is being tested

A login endpoint must resist repeated guessing. Protection mechanisms include per-account rate limits, per-source rate limits, progressive delays, temporary lockout, and CAPTCHA challenges. Testing checks that these controls exist and behave as intended.

A tester also checks that the endpoint does not leak information. Error messages should be uniform. Response times should not reveal whether an account exists or whether a password was almost correct.

### 1.2 Why testing matters

Rate limits are often misconfigured. A limit may apply per session instead of per source, allowing an attacker to start new sessions. A lockout may be global, allowing an attacker to deny service to all users. A delay may be applied only after a successful lookup. These problems are visible only through testing.

### 1.3 Simple example

A tester sends ten wrong passwords for one local test account. The first five return a generic error quickly. After the fifth, the application returns 429 Too Many Requests. After a one-minute window, login works again. That is a passing result.

### 1.4 Terminology

- Rate limit: a cap on request frequency.
- Lockout: temporary denial of login for an account.
- Progressive delay: increasing wait time after failures.
- Account enumeration: learning which accounts exist through response differences.
- Distributed guessing: spreading attempts across many source addresses.

### 1.5 Safety boundary

All tests run against a local application on `127.0.0.1`. Use a test account and a disposable database. Do not send traffic to any external service.

## 2. Architecture and Technical Internals

### 2.1 Where controls live

```mermaid
flowchart LR
  A["Login Request"] --> B["Edge Rate Limit"]
  B --> C["Application Rate Limit"]
  C --> D["Account Lockout State"]
  D --> E["Credential Check"]
  E --> F["Uniform Response"]
```

Strong deployments apply limits at multiple layers. The edge handles volume. The application handles per-account logic. The credential check runs only after both pass.

### 2.2 Limit dimensions

Effective limits consider several dimensions.

- Per account: caps attempts against one user.
- Per source address: caps attempts from one network location.
- Per client or device: caps attempts from one application instance.
- Global: caps total login traffic.

Using only one dimension leaves a gap. Per-account limits allow distributed guessing. Per-source limits allow an attacker to spread across addresses.

### 2.3 Lockout design

A lockout should be temporary and bounded. A permanent lockout enables denial of service. A good policy uses a short delay that grows with failures, then a temporary block. Notify the user when their account is locked and provide a recovery path.

### 2.4 Uniform responses

The application should return the same message for an unknown account and a wrong password. It should also take a similar amount of time. A missing user may skip the password hash computation, which creates a timing difference. A constant dummy hash computation removes that signal.

### 2.5 Observability

Log failed attempts with a source identifier and an account identifier. Do not log passwords. Alert on bursts that cross thresholds. These logs also support testing because the tester can confirm that the control fired.

## 3. Security Analysis

### 3.1 Root causes of weak protection

Weak protection usually comes from a limit applied too late, a limit that an attacker can reset, or a limit that harms legitimate users. A session-based counter can be reset by starting a new session. A global counter can be exhausted by one attacker.

### 3.2 Impact

Without protection, an attacker can guess passwords at high speed. With a poorly designed lockout, an attacker can lock many accounts and deny service. Both outcomes are failures.

### 3.3 Detection during testing

A tester watches status codes, response bodies, response times, and headers such as `Retry-After`. A sudden change after a threshold indicates a control. A lack of change indicates a gap.

### 3.4 Prevention

Apply layered limits. Use uniform responses. Make lockouts temporary. Monitor and alert. Combine with strong password hashing and credential stuffing detection.

### 3.5 Limitations

Testing a single source address does not prove resistance to distributed guessing. A local lab can simulate distribution by varying a header that the application uses to identify clients, if it is safe to do so. Document what was and was not tested.

## 4. Practical Implementation

### 4.1 A local attempt script

```bash
for i in $(seq 1 10); do
  code=$(curl -s -o /dev/null -w "%{http_code}" -X POST \
    -d "username=testuser&password=wrong$i" \
    http://127.0.0.1:8000/login)
  echo "attempt $i -> $code"
done
```

Explanation: the loop sends ten wrong passwords to a local endpoint and prints the status code. Expected result is a change in status after the configured threshold. A common error is to run this against a real service. Use only a local test account.

### 4.2 Checking response uniformity

```python
import requests
import time

def measure(base, username, password):
    start = time.time()
    response = requests.post(
        base + "/login",
        json={"username": username, "password": password},
    )
    elapsed = time.time() - start
    return response.status_code, response.text[:80], round(elapsed, 3)

print(measure("http://127.0.0.1:8000", "testuser", "wrong"))
print(measure("http://127.0.0.1:8000", "unknown-user", "wrong"))
```

Explanation: the function records status, a short body prefix, and elapsed time. Expected behavior is similar status, body, and time for both cases. A common error is to compare full bodies that contain a request identifier.

### 4.3 Vulnerable and corrected rate limit

Here is a vulnerable counter.

```python
# Vulnerable: counter stored in the browser session, so a new session resets it.
def vulnerable_allowed(session):
    count = session.get("attempts", 0)
    session["attempts"] = count + 1
    return count < 5
```

Here is a corrected counter.

```python
# Corrected: counter keyed by account and source in shared storage.
def safe_allowed(store, account, source, now, window=60, limit=5):
    key = (account, source, now // window)
    count = store.get(key, 0)
    if count >= limit:
        return False
    store[key] = count + 1
    return True
```

The vulnerable version can be bypassed by deleting the session cookie. The corrected version uses server-side state keyed by account and source.

### 4.4 Lab verification checklist

1. Confirm a threshold is reached after the configured number of failures.
2. Confirm the status code changes to 429 or a similar signal.
3. Confirm a `Retry-After` header is present.
4. Confirm responses for known and unknown accounts are similar.
5. Confirm a new session does not reset the counter.
6. Confirm a successful login resets the counter only for that account.

## 5. Advanced Practice and Enterprise Considerations

### 5.1 Distributed protection

Large services use shared rate limit stores and edge controls. A tester should confirm that limits apply across application instances. In a local lab, start two instances behind a simple local proxy and confirm the limit is shared.

### 5.2 User experience

Aggressive limits lock out legitimate users who mistype passwords. A progressive delay is often a better balance than a hard block. Provide a clear message and a recovery path.

### 5.3 Interaction with MFA

A failed second factor should also count toward limits. Otherwise an attacker with a password can guess codes freely. See [[MFA-Bypass-Concepts]] and [[TOTP-and-HOTP]].

### 5.4 Standards context

OWASP ASVS includes requirements for rate limiting authentication. OWASP WSTG includes tests for brute force. The 2025 OWASP Top 10 places many authentication weaknesses under A07 Authentication Failures.

## 6. Worked Examples and Deeper Analysis

### 6.1 A passing test

The tester sends five wrong passwords. Each returns 401 with an identical body. The sixth returns 429 with `Retry-After: 60`. A correct password sent immediately also returns 429. After one minute, the correct password succeeds. The control works.

### 6.2 A failing test

The tester sends twenty wrong passwords and receives 401 every time. There is no delay and no lockout. The account has no protection. The fix is a shared counter with a threshold and a bounded window.

### 6.3 Timing enumeration

An unknown account returns in 20 milliseconds because no hash is computed. A known account returns in 150 milliseconds because a hash is computed. The tester measures the difference and learns which accounts exist. The fix is to compute a dummy hash for unknown accounts.

### 6.4 Denial of service by lockout

A service locks an account permanently after five failures. An attacker locks many accounts. The fix is a temporary lockout with a short duration and a user-notification path.

### 6.5 Testing locally

1. Start a local application with rate limiting.
2. Run the curl loop and record status codes.
3. Run the uniformity check and compare times.
4. Delete the session cookie and confirm the counter remains.
5. Wait for the window and confirm login works again.

Record observed results only.

### 6.6 Common errors

- Testing without a test account. Fix: use disposable local data.
- Ignoring timing. Fix: measure response times.
- Session-based counters. Fix: use shared server-side state.
- Permanent lockout. Fix: temporary and bounded.

## 7. Test Case Checklist

1. Threshold behavior is observed.
2. Status code and headers indicate throttling.
3. Known and unknown accounts produce similar responses.
4. Response times are similar.
5. Counters survive session reset.
6. Lockouts expire.
7. Successful login resets the right counter.
8. Second-factor failures are counted.

## 8. Final Notes

Brute force protection is easy to claim and hard to get right. Test the behavior, not the documentation. Watch for reset paths and timing leaks. Favor temporary, layered limits over permanent blocks.

## 9. Extended Discussion

### 9.1 Choosing thresholds

A threshold must balance security and usability. Too low and users are blocked by mistakes. Too high and attackers get enough guesses. Five to ten failures in a short window is a common starting point. Adjust based on observed data.

### 9.2 Distributed guessing

Attackers spread attempts across many accounts and sources to stay under per-account limits. Defenses include breached credential checks and anomaly detection. See [[Credential-Stuffing-Detection]].

### 9.3 Rate limit headers

A `Retry-After` header tells a client when to try again. It improves user experience and gives testers a clear signal. Include it when throttling.

### 9.4 Logging without secrets

Log the account identifier, source, and outcome. Never log the submitted password. A log with passwords becomes a credential store.

### 9.5 Reporting

A finding states the threshold observed, the reset behavior, and any enumeration signal. Provide the reproduction commands and a suggested fix.

## 10. Deep Dive

### 10.1 Building a reliable measurement method

Response time measurement is noisy. A single request can be affected by garbage collection, network scheduling, or a cold cache. To compare known and unknown accounts, take several samples for each case and use the median. Run the tests sequentially so background load does not bias one group. In a local lab the noise is small, but the method still matters.

Record both status and body length. A difference in body length can reveal account existence even when the status matches. A tester should treat any observable difference as a possible enumeration signal.

### 10.2 Where counters should live

A counter in the browser session is useless against an attacker who discards cookies. A counter in a single application process fails in a multi-instance deployment. A shared store keyed by account and source gives consistent behavior. Use an atomic increment so concurrent requests cannot bypass the limit.

### 10.3 Reset semantics

A successful login should reset the failure counter for that account. Otherwise a user who finally succeeds may be locked out on the next mistake. A reset should not clear counters for other accounts or sources. A tester can confirm this by causing failures on two accounts and succeeding on one.

### 10.4 Distributed attempts

A local lab can simulate distribution by running several client processes or by varying a header the application uses for source identification. Test whether the limit applies across them. If the application trusts a client-supplied address header, an attacker can rotate it at will. The fix is to derive the source from the network connection at a trusted proxy.

### 10.5 Interaction with password policy

Strong password policy reduces the chance that guessing succeeds but does not remove the need for rate limits. See [[Password-Policies]]. The two controls work together. A test suite should include both a weak password attempt and a strong one to confirm that the limit applies regardless.

### 10.6 Interaction with MFA

If the first factor is correct but the second factor fails, the failure should count toward limits. Otherwise an attacker with a leaked password can guess codes without penalty. Test this by completing the password step and sending several wrong codes.

### 10.7 Alert content

An alert should include the account identifier, source, count, window, and action taken. It should not include passwords. Route alerts to a channel the team monitors. A rate limit that fires silently is less useful than one that generates a reviewable event.

### 10.8 False positives

Legitimate users trigger limits when they mistype repeatedly or when a shared network address hosts many users. Provide a clear message and a recovery path. Consider allowing a small number of failures before throttling, and use a progressive delay instead of a hard block.

### 10.9 Retesting after changes

After adjusting thresholds, rerun the full set of cases. Confirm that the new threshold is observed and that legitimate login still works. Record the exact values so the test can be reproduced by another reader.

### 10.10 Reporting structure

A finding states the number of attempts observed before throttling, whether a reset path exists, and any enumeration signal. Provide the reproduction commands. Suggest a fix at the shared counter layer and note the recommended threshold and window.

## 11. Extended Material

### 11.1 Designing the test account

Use a dedicated account with a known weak password in the local lab. The point is to observe the control, not to demonstrate a real compromise. Reset the counter between test groups so one group does not affect another. Keep the account disposable and delete it during cleanup.

### 11.2 Measuring uniformity precisely

Capture five responses for a known account and five for an unknown account. Compare status codes, body lengths, and the set of header names. If any field differs, investigate. Timing should be compared using medians rather than single samples. This method detects the common mistake of computing a hash only for existing users.

### 11.3 Testing reset paths

After a lockout, confirm how the counter is reset. A correct implementation resets on successful login, not on a new session or a page reload. A tester can confirm by deleting cookies and retrying; the lockout should remain.

### 11.4 Testing global effects

A lockout for one account should not affect another. Test by locking account A and logging in as account B. If B is also blocked, the limit is global and an attacker can deny service to everyone.

### 11.5 Interaction with IPv6 and proxies

A source address derived from a proxy header may be client controlled. Test with conflicting headers and confirm which value the application uses. The service should use the connection address at a trusted proxy and ignore client-supplied address headers.

### 11.6 Documentation of results

A test report should include the threshold observed, the window, the reset behavior, and any enumeration signal. Provide the exact commands used. State clearly that the target was a local application.

### 11.7 Standards support

OWASP ASVS includes requirements for rate limiting and protection against automated attacks. OWASP WSTG provides a brute force test method. RFC 6585 defines the 429 status code used for throttling.

### 11.8 Final checklist for learners

1. Use a disposable local account and database.
2. Send enough attempts to cross the threshold.
3. Check status, body, headers, and timing.
4. Confirm counters cannot be reset by a new session.
5. Confirm lockouts are temporary and per account.
6. Confirm second-factor failures are counted.
7. Record results without including passwords.

### 11.9 Closing reflection

Rate limiting is a control that must be measured, not assumed. A configuration file may say that limits exist while the behavior tells a different story. Testing closes that gap. The most valuable findings are usually reset paths and enumeration signals rather than a missing limit entirely.

A beginner should also learn that protection has two sides. A limit that is too weak allows guessing. A limit that is too strict enables denial of service. Good testing reports describe both. The goal is a control that slows an attacker without blocking a legitimate user who made a few mistakes.

### 11.10 Additional scenarios for study

A shared office network has many users behind one address. A per-source limit may throttle them all. A tester should confirm that the application also uses per-account counters and that legitimate users are not blocked by neighbors. The right design combines several dimensions rather than relying on one.

An attacker rotates source addresses using a botnet. Per-source limits are ineffective. Per-account limits still work if the attacker focuses on one user. A global velocity rule catches a broad campaign. A local test can simulate this with several client processes.

A user forgets their password and makes several genuine mistakes. A progressive delay gives them time to remember without a hard lockout. A tester should confirm that the delay grows predictably and that a correct password still works after a short wait.

## Summary

Brute force protection testing verifies rate limits, lockouts, uniform responses, and timing behavior. Use a local application and a test account. Look for reset paths, enumeration signals, and denial-of-service risks in lockout design.

## References

- [OWASP Web Security Testing Guide: Testing for Brute Force](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/04-Authentication_Testing/02-Testing_for_Brute_Force) — OWASP. Accessed 2026-11-26.
- [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/) — OWASP. Accessed 2026-11-26.
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [RFC 6585: Additional HTTP Status Codes](https://www.rfc-editor.org/rfc/rfc6585) — IETF, April 2012. Accessed 2026-11-26.
