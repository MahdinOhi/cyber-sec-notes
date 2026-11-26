---
title: Brute-Force Attacks on the Web
aliases:
  - Web Brute Force
  - Password Guessing
tags:
  - web-security
  - authentication
  - rate-limiting
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Brute-Force Attacks on the Web

> [!info]+ Key idea
>
> A web brute-force attack tries many passwords against one account until one works. It succeeds when a login endpoint allows unlimited or fast guesses. Rate limiting, progressive delay, account lockout, and strong hashing turn a fast online guess into an impractical one.

## 1. Definition and purpose

Brute force means trying candidate answers until the correct one appears. On the web, it usually means submitting many passwords for one known username. The attacker keeps the username fixed and changes the password each time.

The purpose is to discover a password without any other clue about it. This differs from [[Credential-Stuffing]], which uses pairs already known to be real, and from [[Password-Spraying]], which uses one password across many accounts.

> [!note]+ Online versus offline guessing
>
>Online brute force sends guesses over the network. Each guess is slow and visible to the defender. Offline guessing happens after an attacker steals the password database. It is fast and invisible until the breach is found. This note covers online guessing. Offline guessing is defended by slow hashing, covered in `04-Cryptography/`.

### Where brute force appears

Brute force is not limited to login forms. It also targets one-time code fields, password reset tokens, application programming interface (API) keys, and any other secret with a limited number of possible values. The same defences apply wherever a secret is checked.

## 2. Fundamentals: how a guess is checked

A login check follows a fixed path.

1. The browser sends a username and password over Transport Layer Security (TLS).
2. The server finds the account record.
3. The server computes a hash of the supplied password with the stored salt.
4. The server compares that hash with the stored hash.
5. On a match, the server creates a session. Otherwise it returns an error.

A brute-force tool repeats steps one through four thousands of times. Each repetition costs one hash computation on the server. If the hash is fast, the server can answer quickly and the attacker can guess quickly. If the hash is slow, the server spends more time and the attacker slows down, even without a rate limit. This is one reason slow hashing helps online attacks too.

```mermaid
flowchart TD
  A["Attacker fixes username"] --> B["Pick next password candidate"]
  B --> C["Submit login request"]
  C --> D["Server computes hash"]
  D --> E{"Hash matches?"}
  E -->|No| F["Return failure"]
  F --> G{"Budget left?"}
  G -->|Yes| B
  G -->|No| H["Stop"]
  E -->|Yes| I["Session created"]
```

The loop is the core of the attack. Every defence either limits the number of iterations or adds cost to each one.

## 3. Technical internals: candidate generation

An attacker does not usually try every possible string. They use ordered lists.

- A dictionary of common passwords, sorted by popularity.
- A list of words related to the victim, such as a team name or a pet.
- A rule set that mutates words: capitalising, appending digits, or substituting symbols.
- A Markov model that learns patterns from leaked passwords and generates likely strings.

Ordering matters. A good list finds common passwords in the first few hundred tries. A password such as `PurpleFrog2026!` looks complex but follows a pattern that rule-based generators guess early.

### Response signals

The attacker needs to know when a guess succeeds. Signals include a `200` status, a redirect to a dashboard, a new session cookie, or a response body that differs from failures. Uniform error messages remove some signals but not all. A session cookie or a redirect still reveals success. Defenders accept this and focus on limiting attempts.

### Concurrency

A brute-force tool sends many requests in parallel. Without throttling, a single machine can send hundreds of requests per second. Attackers also spread traffic across IP addresses to evade simple per-IP limits. Effective defences combine per-account and per-IP counters with device or behavioural signals.

## 4. Root cause and affected components

The root cause is that the application treats each login attempt as independent. It does not remember that the same client has failed twenty times. It therefore grants each guess the same cost and the same chance.

Affected components:

- Login endpoint: no counter for failed attempts.
- Session layer: creates a session immediately on a correct password, with no second factor.
- Password storage: a fast hash makes each server-side check cheap.
- Monitoring: no alert on repeated failures for one account.
- API gateway: no shared rate limit across application instances.

A distributed deployment makes this worse. If each of ten application instances keeps its own in-memory counter, an attacker can spread requests and stay under each limit. A shared store such as Redis is needed for a global counter.

## 5. Prerequisites and impact

The attacker needs a valid username or email address. They may get it from a public profile, a breach, or the [[Account-Enumeration]] technique. They need network access to the login endpoint and a tool to send requests.

Impact is account takeover for the targeted account. If the account has administrative rights, the attacker gains administrative access. Brute force is also used as a precursor to other attacks, such as reading private data or changing payment details.

## 6. Request and response flow

An illustrative sequence of failures and one success:

```http
POST /login HTTP/1.1
Host: 127.0.0.1:8000
Content-Type: application/x-www-form-urlencoded

username=alice&password=hockey
```

```http
HTTP/1.1 401 Unauthorized
Content-Length: 42

Invalid username or password
```

```http
HTTP/1.1 302 Found
Set-Cookie: sessionid=random-value; HttpOnly; Secure; SameSite=Lax
Location: /dashboard
```

These examples are illustrative and use a local lab host. The important observation is that only the successful guess returns a session cookie and a redirect.

## 7. Detection

- Count failures per account within a time window. Alert above a threshold.
- Count failures per source IP and per subnet.
- Track the ratio of failures to successes across the site.
- Watch for a burst of failures that ends in a success, which is the classic signature.
- Correlate with later actions such as email or password changes.

Illustrative Python logic:

```python
# Illustrative only. Lab log data.
from collections import defaultdict

fails = defaultdict(int)
for e in events:                       # e has username, result, time
    if e["result"] == "fail":
        fails[e["username"]] += 1
        if fails[e["username"]] == 10:
            print("Alert: 10 failures for", e["username"])
    else:
        fails[e["username"]] = 0       # reset after success
```

A real system uses a sliding window instead of a simple counter and accounts for legitimate users who mistype. Combine with per-IP counters to avoid missing distributed attacks.

## 8. Prevention and mitigation

### Prevention

- Apply per-account and per-IP rate limits. Use a shared store in distributed systems.
- Add progressive delay: each failure adds a short wait before the next check.
- Consider account lockout, but avoid permanent locks that an attacker can abuse for denial of service. Prefer a timed lock or a challenge.
- Use slow password hashing so each check costs real compute.
- Require multi-factor authentication. A guessed password then fails the second step.
- Screen passwords against breached lists at creation. See [[Weak-Passwords]].
- Use generic error messages.
- Place a web application firewall or bot management layer in front of the login route.

### Mitigation during an attack

Tighten limits, add challenges, notify targeted users, and force resets for accounts confirmed compromised. Preserve logs. Do not delete evidence during cleanup.

## 9. Practical implementation

### Vulnerable Python Flask endpoint

```python
# VULNERABLE - lab demonstration only.
from flask import Flask, request

app = Flask(__name__)

@app.post("/login")
def login():
    user = request.form["username"]
    password = request.form["password"]
    record = users.get(user)
    if record and record["password"] == password:
        return "Welcome", 200
    return "Invalid", 401
```

No rate limit, no hash, no MFA, and a plain comparison. An attacker can send guesses as fast as the network allows.

### Corrected Python Flask endpoint

```python
# CORRECTED - rate limit, slow hash, generic error.
from flask import Flask, request, session
from flask_limiter import Limiter
from flask_limiter.util import get_remote_address
import bcrypt

app = Flask(__name__)
limiter = Limiter(app=app, key_func=get_remote_address)

@app.post("/login")
@limiter.limit("10 per minute")
def login():
    user = request.form.get("username", "")
    password = request.form.get("password", "")
    record = users.get(user)
    stored = record["hash"] if record else DUMMY_HASH
    if not bcrypt.checkpw(password.encode(), stored):
        return "Invalid username or password", 401
    session.clear()                     # rotate identifier
    session["uid"] = user
    return "Welcome", 200
```

`flask-limiter` needs installation with `pip install flask-limiter bcrypt` inside a lab environment. The limiter caps attempts per remote address. `bcrypt.checkpw` compares against a stored hash. `session.clear()` rotates the session state. In production, configure a shared storage backend for the limiter and add per-account limits as well.

### Vulnerable Express.js endpoint

```javascript
// VULNERABLE - lab demonstration only.
app.post("/api/login", (req, res) => {
  const { u, p } = req.body;
  if (accounts[u] === p) res.json({ token: issueToken(u) });
  else res.status(401).json({ error: "no" });
});
```

### Corrected Express.js endpoint

```javascript
// CORRECTED - throttle plus hash plus rotation.
const rateLimit = require("express-rate-limit");
const loginLimit = rateLimit({ windowMs: 60000, max: 10 });

app.post("/api/login", loginLimit, async (req, res) => {
  const { u, p } = req.body;
  const record = await db.findUser(u);
  const ok = await bcrypt.compare(p, record ? record.hash : DUMMY_HASH);
  if (!ok) return res.status(401).json({ error: "invalid" });
  const token = await issueShortLivedToken(record.id);
  res.json({ token });
});
```

The limiter caps attempts. A dummy hash equalises timing for missing users. A short-lived token limits the damage if one is stolen. Pair this with MFA before issuing the token in a real system.

## 10. Testing method

1. Start a local app with a dummy account on `127.0.0.1`.
2. Send fifteen wrong passwords for that account and observe the status codes.
3. Confirm that after the fix, the endpoint returns `429` or adds delay.
4. Confirm error messages are identical for unknown and known users.
5. Confirm a correct password still works after the limit window resets.
6. Test from two local IP addresses if possible to verify per-IP behaviour.

Illustrative command:

```bash
curl -s -o /dev/null -w "%{http_code}\n" -X POST \
  http://127.0.0.1:5000/login \
  -d "username=alice&password=guess"
```

The command prints one status code per request. Run it repeatedly in a loop. It targets only the lab host and uses dummy data.

## 11. Advanced considerations

Lockout is a double-edged control. An attacker who knows a victim's username can deliberately lock that account. timed lockouts and progressive delays reduce this risk. A better approach challenges the user with a puzzle or a second factor instead of a hard lock.

Distributed brute force uses many IPs and many accounts. Defenders respond with shared intelligence: IP reputation services, device fingerprints, and behavioural analytics. A device fingerprint is a set of browser and operating system attributes that tends to stay stable for a real user.

Rate limiting at the gateway protects all services uniformly. It also survives application restarts. Configure it to count per route, so a public search endpoint does not consume the login budget.

> [!important]+ Key takeaway
>
>Online brute force works only when guesses are cheap and unlimited. Make each guess costly with slow hashing, cap the count with rate limits, and add MFA so a correct password is not enough. Test the controls locally and monitor for the classic burst-then-success pattern.

## 12. Summary

Web brute force repeatedly guesses passwords for one account. The root cause is treating each attempt as independent and checking secrets cheaply. Attackers use dictionaries and mutation rules, not random strings. Defences are rate limits, progressive delay, careful lockout, slow hashing, MFA, and monitoring. Test in a local lab with dummy accounts. Never target a system you do not own.

## Background and evolution

Online guessing is one of the oldest attacks on the web. Early applications had no attempt counters at all, so an attacker could submit guesses as fast as the network allowed. Developers added account lockout, but attackers responded with slower attacks and distributed sources. The contest has continued ever since.

A major lesson from this history is that online guessing and offline guessing need different defences. Online guesses are visible and can be throttled. Offline guesses happen after a database leak and are limited only by hardware. Slow hashing helps both, but rate limiting only helps online attacks.

Another lesson is that hard lockout creates a denial-of-service opportunity. If an attacker can lock any account by guessing wrong five times, they can lock many accounts deliberately. Progressive delay and challenges are safer than permanent locks because they slow the attacker without denying the real user access forever.

## Worked example in a local lab

A lab exercise compares three configurations of the same login endpoint. The first has no protection. The second adds a per-IP limit. The third adds a slow hash and a progressive delay. A script sends fifteen wrong passwords to each configuration and records status codes and elapsed time.

The first configuration answers all fifteen quickly. The second starts throttling after the configured threshold. The third answers each request more slowly and eventually throttles. The student then sends the correct password after the window resets and confirms legitimate access still works.

Illustrative timing loop:

```python
# Illustrative only. Local lab.
import time, requests
start = time.monotonic()
for i in range(15):
    r = requests.post("http://127.0.0.1:5000/login",
                      data={"username": "alice", "password": "guess%d" % i})
    print(i, r.status_code)
print("elapsed", round(time.monotonic() - start, 2))
```

The output depends on the configuration. Label any captured values as illustrative in your notes.

## Comparison with related attacks

| Attack | Direction | Distinctive signal | Primary control |
|---|---|---|---|
| Brute force | Many passwords, one account | Repeated failures for one user | Per-account throttle |
| Password spraying | One password, many accounts | Same wrong password across users | Cross-account correlation |
| Credential stuffing | Real pairs, many accounts | Many accounts from one source | MFA and bot detection |
| Offline cracking | Database in attacker hands | No network requests | Slow salted hashing |

The table shows why one control cannot cover all cases. A defender needs several complementary signals.

## Common mistakes and misconceptions

- Thinking that a strong hash alone stops online guessing. It slows each guess but does not cap the count.
- Counting only per IP. Attackers use many addresses.
- Using a client-side failure counter. An attacker can start a fresh client each time.
- Forgetting that a rate limiter behind a load balancer must share state.
- Assuming a 401 status is enough. Attackers can read timing and response length as well.
- Locking accounts indefinitely. Use timed locks or challenges.

## Defence in depth checklist

1. Apply rate limits per account and per source.
2. Add progressive delay after repeated failures.
3. Use Argon2id or bcrypt for password storage.
4. Require MFA so a guessed password cannot complete login.
5. Keep failure responses uniform.
6. Place a shared throttle at the gateway for all instances.
7. Alert when a burst of failures ends in a success.
8. Test legitimate login after the throttle window resets.

## Operational trade-offs and tuning

Rate limits need tuning. A limit that is too strict frustrates real users, especially on shared networks where many people leave through one address. A limit that is too loose lets an attacker continue. Start with a moderate threshold, watch false positives, and adjust with evidence.

Progressive delay is often better than a hard lock. Each failure adds a short wait to the next attempt. A legitimate user who mistypes a password twice barely notices. An attacker who needs thousands of guesses is stopped by the growing delay. Combine this with a per-account counter that spans a longer window.

Geographic and device signals add precision. A login from a familiar device at a usual time can be treated more leniently. A login from a new country can be challenged. These signals are probabilistic and should trigger a stronger check rather than an outright denial. Reference `Authentication-Security/Session-Revocation-and-Monitoring.md` in this vault for session monitoring patterns.

Documentation matters. Record why each threshold was chosen, what data supports it, and who reviews it. When an incident occurs, the team can then tell whether the setting was reasonable or neglected.

## Deployment and operational notes

Rate limits must be tuned with real traffic. A threshold that is too low frustrates users behind shared network address translation. A threshold that is too high leaves the endpoint open. Start moderately, observe false positives, and adjust with evidence. Document the reason for each value.

A shared store is essential in a distributed deployment. An in-memory counter protects only one process. A load balancer that spreads requests across ten instances effectively multiplies the limit by ten. Place the counter at the gateway or in a shared cache.

Progressive delay is often a better control than a hard lock. Each failure adds a small wait. A legitimate user barely notices after two mistakes, while an attacker who needs thousands of guesses is stopped by the growing delay. Combine it with a long-window per-account counter.

## Trade-offs and residual risk

Hard lockout creates a denial-of-service opportunity. An attacker who knows a victim's username can lock that account deliberately. Timed locks and challenges reduce this risk. A challenge also gives a real user a way to recover without calling support.

Attackers can distribute traffic across many addresses. Per-IP limits alone will not stop them. Add device signals, account counters, and a global failure ratio. Each signal is imperfect; together they form a useful picture.

## Review checklist

1. Apply per-account and per-IP limits with a shared store.
2. Add progressive delay after failures.
3. Use a slow salted password hash.
4. Require MFA so a correct guess is not enough.
5. Keep failure responses uniform.
6. Alert when a burst of failures ends in a success.
7. Verify legitimate login after the throttle window resets.

## References

- [OWASP Brute Force Attack](https://owasp.org/www-community/attacks/Brute_force_attack) — OWASP. Accessed 2026-11-26.
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Flask-Limiter documentation](https://flask-limiter.readthedocs.io/) — Flask-Limiter project. Accessed 2026-11-26.
- [bcrypt documentation](https://github.com/pyca/bcrypt/) — Python Cryptographic Authority. Accessed 2026-11-26.
- [express-rate-limit documentation](https://github.com/express-rate-limit/express-rate-limit) — Express.js community. Accessed 2026-11-26.
- [NIST Special Publication 800-63B](https://pages.nist.gov/800-63-3/sp800-63b.html) — National Institute of Standards and Technology. Accessed 2026-11-26.
- [OWASP Top 10 2025: A07 Authentication Failures](https://owasp.org/Top10/2025/A07_2025-Authentication_Failures/) — OWASP. 2025. Accessed 2026-11-26.
