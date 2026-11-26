---
title: Password Spraying
aliases:
  - Password Spray Attack
tags:
  - web-security
  - authentication
  - identity
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Password Spraying

> [!info]+ Key idea
>
> Password spraying tries one or a few common passwords against many accounts, staying below per-account lockout thresholds. It evades naive lockout rules. The defence is per-account and per-IP throttling together, breached-password screening, MFA, and detection of one password spread across many users.

## 1. Definition and purpose

Password spraying is an attack that uses a small set of passwords against a large set of usernames. Instead of trying hundreds of passwords against one account, the attacker tries one password against hundreds of accounts. This keeps the failure count for any single account low, so a simple lockout rule never triggers.

The purpose is to find the accounts whose users chose a common password. In a large organisation, even a small success rate yields usable accounts.

> [!note]+ How it differs from neighbours
>
>[[Brute-Force-Web]] focuses many passwords on one account. [[Credential-Stuffing]] uses unique leaked pairs per account. Password spraying uses the same few passwords across many accounts. The three attacks need different detection logic.

### A typical scenario

An attacker knows the naming convention for email addresses at a target organisation. They build a list of usernames. They pick a few seasonally plausible passwords such as `Welcome2026` or `Company123`. They try each password against every username, with a pause between rounds. Each account sees only a few failures, so it never locks.

## 2. Fundamentals: why lockout alone fails

A per-account lockout counts failures for one account. Password spraying deliberately keeps that count low. The attacker may try one password per account per day. After a week, they have tried seven passwords against each account without locking any of them.

The defender must count in more dimensions.

- Failures per account over a long window, not just a short one.
- Failures per source IP across many accounts.
- The number of distinct usernames tried with the same password.
- The number of accounts that share a single failed password value.

The last signal is the strongest. In normal traffic, few people fail with the same password. In a spray, the same wrong password appears against many accounts in a short time.

```mermaid
flowchart TD
  A["Attacker builds username list"] --> B["Chooses one common password"]
  B --> C["Try password against user 1"]
  C --> D["Try same password against user 2"]
  D --> E["Repeat across many users"]
  E --> F{"Any success?"}
  F -->|Yes| G["Account compromised"]
  F -->|No| H["Wait and try next password"]
  H --> B
```

The diagram shows the fan-out pattern. One password flows to many accounts. Detection looks for that fan-out.

## 3. Technical internals: how the attacker operates

### Username discovery

The attacker needs valid usernames. Sources include public staff directories, email addresses found in documents, and the [[Account-Enumeration]] technique against the login endpoint. Some applications reveal whether an email is registered through a "forgot password" form.

### Password selection

The attacker picks passwords likely to succeed in the target environment. Common choices include the organisation name, the current season, a default welcome password, and common global passwords. A breached-password list is a good predictor of what users pick.

### Evasion

Spray tools pace themselves. They may send one request every few seconds, rotate source IPs, and spread the attack over days. This slow pace defeats short time windows. Defenders need long-window correlation, such as counting distinct accounts tried by one IP over a day.

### Success detection

The attacker watches for a different response: a session cookie, a redirect, or a success message. After a hit, they often stop spraying and switch to that account, where they may change contact details to keep control.

## 4. Root cause and affected components

The root cause is a rate-limit design that counts only in one dimension. Per-account lockout is necessary but insufficient. The application also fails to correlate the password value across accounts.

Affected components:

- Login endpoint: counts failures per account only.
- Password policy: allows common passwords at registration.
- Monitoring: alerts on per-account bursts but not on cross-account patterns.
- Directory exposure: public staff pages make username collection easy.
- MFA: optional or absent, so one guessed password is enough.

A large tenant with thousands of users is especially exposed because the attacker needs only a handful of successes.

## 5. Prerequisites and impact

The attacker needs a username list, a small password list, and patience. They do not need a breach of the target. They do not need to defeat TLS because they log in normally.

Impact is account takeover for any account using a sprayed password. In an enterprise, that may mean access to internal mail, documents, and single sign-on (SSO) systems. One compromised account is often a foothold for phishing colleagues from a trusted internal address.

## 6. Request and response flow

Illustrative requests to a local lab endpoint:

```http
POST /login HTTP/1.1
Host: 127.0.0.1:8000
Content-Type: application/x-www-form-urlencoded

username=alice&password=Welcome2026
```

```http
POST /login HTTP/1.1
Host: 127.0.0.1:8000
Content-Type: application/x-www-form-urlencoded

username=bob&password=Welcome2026
```

Both use the same password. A per-account counter sees one failure each. A cross-account counter sees one password tried against two accounts. This is illustrative data with a local host.

## 7. Detection

Effective detection answers four questions.

1. Is one IP trying many distinct accounts?
2. Is one password failing against many distinct accounts?
3. Is one account failing over a long window, slowly?
4. Did a spray-shaped burst end in a success?

Illustrative Python detection keyed on password value:

```python
# Illustrative only. Lab logs with username, password_attempt, result.
from collections import defaultdict

by_password = defaultdict(set)
for e in events:
    if e["result"] == "fail":
        by_password[e["password_attempt"]].add(e["username"])
        if len(by_password[e["password_attempt"]]) > 20:
            print("Alert: one password across many accounts")
```

This flags a wrong password seen against more than twenty accounts. In production, hash the attempted password before storing it in the detector so logs do not hold raw secrets. Add time windows and baselines to reduce false positives.

## 8. Prevention and mitigation

### Prevention

- Screen passwords against breached lists at creation. This removes the common passwords sprayers rely on.
- Require MFA for all users. A guessed password then fails the second step.
- Rate limit per IP and per account, with a long window for account counters.
- Add a cross-account signal that tracks repeated password values.
- Avoid publishing complete staff directories, or at least avoid email addresses in plain view.
- Use generic errors so username discovery is harder.
- Prefer passkeys or WebAuthn, which remove reusable passwords.

### Mitigation during an attack

Raise throttle thresholds, challenge suspicious logins, force resets for accounts that fell for a sprayed password, and invalidate their sessions. Notify affected users because attackers often change contact details quickly.

## 9. Practical implementation

### Vulnerable Django view with naive lockout

```python
# VULNERABLE - lab demonstration only.
from django.contrib.auth import authenticate
from django.http import HttpResponse

def login(request):
    u = request.POST["username"]
    p = request.POST["password"]
    if request.session.get("fails", 0) >= 5:
        return HttpResponse("Locked")
    user = authenticate(request, username=u, password=p)
    if user is None:
        request.session["fails"] = request.session.get("fails", 0) + 1
        return HttpResponse("Invalid", status=401)
    return HttpResponse("Welcome")
```

The counter lives in the session of the client, and it counts per client rather than per target account. More importantly, an attacker can start a fresh session for every request, so the counter never grows. This illustrates why client-side counters are ineffective.

### Corrected Django view with server-side counters

```python
# CORRECTED - shared counters and MFA gate.
from django.contrib.auth import authenticate
from django.core.cache import cache
from django.http import JsonResponse

def login(request):
    u = request.POST.get("username", "")
    p = request.POST.get("password", "")
    key = "fail:" + u.lower()
    if cache.get(key, 0) >= 5:
        return JsonResponse({"error": "try later"}, status=429)
    user = authenticate(request, username=u, password=p)
    if user is None:
        cache.set(key, cache.get(key, 0) + 1, 900)   # 15-minute window
        return JsonResponse({"error": "invalid"}, status=401)
    if user.mfa_enabled:
        request.session["pending"] = user.id
        return JsonResponse({"mfa": True})
    return JsonResponse({"ok": True})
```

`cache` should be a shared backend such as Redis so all application instances see the same counter. The key is based on the username, not the client session. MFA is checked before a full login. Add a separate per-IP counter and a cross-account password signal at the gateway.

### Express.js cross-account signal

```javascript
// CORRECTED - track one password across many accounts.
const attempts = new Map();          // use Redis in production

function recordFailure(username, passwordAttempt) {
  const key = passwordAttempt;       // hash this in production
  if (!attempts.has(key)) attempts.set(key, new Set());
  const users = attempts.get(key);
  users.add(username);
  return users.size;
}

app.post("/login", async (req, res) => {
  const { username, password } = req.body;
  const ok = await checkCredentials(username, password);
  if (!ok) {
    const distinct = recordFailure(username, password);
    if (distinct > 20) return res.status(429).send("Slow down");
    return res.status(401).send("Invalid username or password");
  }
  res.send("Welcome");
});
```

This code flags a password value used against many accounts. The in-memory map is suitable only for a single-process lab. A production system stores the data in Redis and hashes the attempted value before use.

## 10. Testing method

1. Create ten dummy accounts in a local lab.
2. Try one common password against each account once. Confirm no account locks after the fix.
3. Confirm the endpoint throttles after the cross-account threshold is reached.
4. Confirm MFA blocks a correct password from completing the login.
5. Try the same password from two different local IPs if the environment allows it.
6. Review logs to confirm the new alert fires.

Illustrative loop against a lab host:

```bash
for user in alice bob carol dave erin; do
  curl -s -o /dev/null -w "$user %{http_code}\n" -X POST \
    http://127.0.0.1:8000/login \
    -d "username=$user&password=Welcome2026"
done
```

This sends one password to five dummy accounts and prints a status code for each. It targets only the local lab.

## 11. Advanced considerations

Enterprise identity systems add more tools. Adaptive authentication scores each login using device, location, time, and network reputation. A spray from a new device across many accounts produces a cluster of high scores. The system can challenge all of them at once.

Deception helps too. Honey accounts (fake accounts that no real person uses) can be seeded in the directory. Any login to a honey account is certain malicious activity and a strong alert.

A trade-off exists between username privacy and usability. Hiding the directory makes spraying harder but complicates collaboration. Many organisations accept the exposure and rely on MFA as the decisive control.

> [!important]+ Key takeaway
>
>Password spraying hides in low per-account failure counts. Detect it by looking sideways: one password across many accounts, one IP across many accounts, slow failures over long windows. Prevent it with breached-password screening, MFA, and multi-dimensional throttling.

## 12. Summary

Password spraying applies a few common passwords to many accounts to stay below lockout thresholds. The root cause is single-dimension rate limiting and weak password choices. Detect it with cross-account correlation and long windows. Prevent it with screening, MFA, and layered throttles. Test only in a local lab with dummy accounts.

## Background and evolution

Password spraying became popular in enterprise intrusions because it evades the most common lockout rule. Attackers learned that a single wrong password per account per day almost never triggers a lock. Across a directory of thousands of users, a few successes are enough to gain a foothold.

The technique gained attention through reports of large campaigns against cloud email and identity services. Attackers used common seasonal passwords and organisation names. They spread requests over days and used many source addresses. Defenders who watched only per-account counters saw nothing unusual.

Modern defences use correlation across accounts. A wrong password that fails against many users in a short time is a strong signal, because ordinary users rarely choose the same wrong password. Device and network reputation add more signals. Enterprise systems also use honey accounts to detect the technique with certainty.

## Worked example in a local lab

A lab directory has ten dummy users. The student writes a script that tries one common password against each user once, sleeps for a short period, then tries a second password. With a per-account lockout of five attempts, no account locks. With cross-account correlation enabled, the second password triggers a throttle because the same value has failed against many accounts.

The student records how many distinct accounts were tried and how the new alert fires. This demonstrates why looking sideways across users is necessary.

Illustrative correlation check:

```python
# Illustrative only. Lab log events.
from collections import defaultdict
seen = defaultdict(set)
for e in events:
    if e["result"] == "fail":
        seen[e["password_attempt"]].add(e["username"])
for pw, users in seen.items():
    if len(users) > 5:
        print("spray-shaped", len(users))
```

Hash attempted passwords in real detectors so the log does not hold raw secrets. This snippet uses lab data only.

## Comparison with adjacent attacks

| Attack | Password list size | Account list size | Evasion target |
|---|---|---|---|
| Brute force | Large | One | Per-account lockout |
| Spraying | Small | Large | Per-account lockout |
| Stuffing | Many real pairs | Large | No limit at all |
| Targeted guessing | Small | One | Password policy |

The key observation is that spraying and brute force are mirror images. One varies the password; the other varies the account. Detection must cover both dimensions.

## Common mistakes and misconceptions

- Believing a five-attempt lockout stops spraying. It does not, because each account sees only a few failures.
- Watching only short time windows. Slow sprays unfold over days.
- Ignoring shared password values. This is the strongest spray signal.
- Publishing a complete staff directory with email addresses. This removes the attacker's hardest step.
- Treating MFA as optional for any account. One sprayed password is enough without it.
- Forgetting to alert on contact detail changes after a successful spray login.

## Defence in depth checklist

1. Screen passwords against breached lists.
2. Require MFA for all accounts.
3. Count failures per account over long windows.
4. Count distinct accounts per source address.
5. Track one wrong password across many accounts.
6. Seed honey accounts and alert on any use.
7. Rate limit reset and directory lookups as well as login.
8. Force resets and invalidate sessions after a confirmed spray success.

## Enterprise detection and response patterns

Enterprise environments have advantages over small sites. They often run a central identity provider that sees every login across many applications. That central view makes cross-account patterns visible. A spray that would look like isolated failures in one application becomes an obvious cluster at the identity layer.

Deception is useful here. A honey account is a fake user that no real person uses. Any login attempt against it is malicious by definition. Place a few honey accounts with plausible names in the directory and alert on any authentication event for them. This produces very few false positives.

Response should be coordinated. If a spray is detected, force resets for accounts where a login succeeded, invalidate their sessions, and check whether recovery details changed. Attackers often change an email address or phone number immediately after a successful spray to keep control. A delayed change with a notification gives the real user a chance to react.

Measure the campaign shape afterwards. How many accounts were tried? Which password was used? How many source addresses appeared? The answers help tune the cross-account rule and inform user communication.

## Deployment and operational notes

A central identity provider sees logins across many applications. That view makes spray patterns visible even when each application sees only isolated failures. If an organisation has such a provider, put detection there rather than duplicating weak logic in every service.

Honey accounts are cheap and precise. Seed a few plausible fake users with no legitimate use. Any authentication event for them is malicious. Alert loudly and investigate immediately. This signal produces very few false positives.

After a confirmed spray success, check whether contact details changed. Attackers often replace the email address or phone number to keep control. A delay before such changes take effect, with a notification to the old address, gives the real user time to react.

## Trade-offs and residual risk

Slow sprays over many days defeat short windows. Use long windows for per-account counters and cross-account password correlations. Long windows increase storage and can produce false positives, so combine them with other signals.

Hiding a staff directory makes username collection harder but may hurt collaboration. Many organisations accept the exposure and rely on MFA. Make the choice deliberately and record it.

## Review checklist

1. Screen passwords against breached lists.
2. Require MFA for all accounts.
3. Count failures over long windows.
4. Track distinct accounts per source.
5. Detect one password across many accounts.
6. Seed and monitor honey accounts.
7. Force resets and invalidate sessions after a success.

## Final verification note

Rehearse the response once per quarter with a tabletop exercise. Give the team a synthetic spray scenario and ask them to decide on throttles, resets, and notifications. The exercise reveals missing owners and unclear thresholds before a real campaign does.

## Final operational reminder

Keep the cross-account signal under review. A password that fails against many accounts in a short period is the clearest spray indicator. Tune the threshold with lab data and record the reasoning. Review it whenever the user population changes substantially.

## Final note

Retest the cross-account threshold after any change to the user directory. A large increase in accounts changes the statistical shape of normal traffic and may require a new baseline.

## References

- [OWASP Password Spraying](https://owasp.org/www-community/attacks/Password_Spraying_Attack) — OWASP. Accessed 2026-11-26.
- [MITRE ATT&CK: Valid Accounts, T1078](https://attack.mitre.org/techniques/T1078/) — MITRE. Accessed 2026-11-26.
- [NIST Special Publication 800-63B](https://pages.nist.gov/800-63-3/sp800-63b.html) — National Institute of Standards and Technology. Accessed 2026-11-26.
- [Django Caching documentation](https://docs.djangoproject.com/en/5.2/topics/cache/) — Django Software Foundation. 2025. Accessed 2026-11-26.
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [express-rate-limit documentation](https://github.com/express-rate-limit/express-rate-limit) — Express.js community. Accessed 2026-11-26.
- [OWASP Top 10 2025: A07 Authentication Failures](https://owasp.org/Top10/2025/A07_2025-Authentication_Failures/) — OWASP. 2025. Accessed 2026-11-26.
