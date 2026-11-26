---
title: Credential Stuffing
aliases:
  - Credential Reuse Attack
  - Password Stuffing
tags:
  - web-security
  - authentication
  - automation
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Credential Stuffing

> [!info]+ Key idea
>
> Credential stuffing replays username and password pairs leaked from one site against another site. It succeeds because people reuse passwords. The defence combines breached-password screening, rate limiting, bot detection, multi-factor authentication, and fast incident response.

## 1. Definition and purpose

Credential stuffing is an automated attack that submits large lists of known username and password pairs to a login endpoint. The attacker does not guess a password from scratch. They reuse a pair that worked somewhere else. This distinction matters because the pair is already known to be a real password for a real person.

The purpose is account takeover at scale. An attacker may test thousands of pairs against one site, then sell the working accounts or use them for fraud. The attack is cheap because the credential lists are widely available from past breaches.

> [!note]+ Difference from brute force
>
>Brute force tries many passwords for one known account. Credential stuffing tries one known pair per account across many accounts. [[Brute-Force-Web]] and [[Password-Spraying]] cover the related patterns.

### Why it works

People reuse passwords. Studies of breaches repeatedly find that a large share of users employ the same password on several sites. When site A is breached, the leaked pair becomes a key that may open site B. Attackers automate the try.

## 2. Fundamentals: the attack supply chain

Credential stuffing has a supply chain with four stages.

1. Collection. Attackers gather credential pairs from breaches, phishing kits, or password-stealing malware.
2. Preparation. They clean the lists, remove duplicates, and match pairs to the format of the target site, such as an email address instead of a username.
3. Distribution. They load the pairs into automated tooling that can rotate internet protocol (IP) addresses and user agents.
4. Execution. The tool submits logins and records which pairs succeed.

Each stage offers a defence point. Collection is outside the defender's control. Preparation can be disrupted by using unique identifiers and by detecting list-shaped traffic. Distribution can be slowed by IP reputation and bot detection. Execution can be stopped by rate limits and multi-factor authentication.

```mermaid
flowchart TD
  A["Leaked credential pair"] --> B["Attacker prepares list"]
  B --> C["Bot rotates IP and user agent"]
  C --> D["Submit login to target"]
  D --> E{"Pair valid?"}
  E -->|Yes| F["Account taken over"]
  E -->|No| G["Try next pair"]
  G --> C
  F --> H["Fraud or resale"]
```

The diagram shows the loop. Each invalid pair returns to the next attempt. Without a rate limit or a second factor, the loop runs as fast as the network allows.

## 3. Technical internals: what the attacker sees

A login endpoint usually returns a success response for a valid pair and an error for an invalid pair. The attacker looks for signals.

- Status code: `200` for success, `401` for failure.
- Response body: a welcome message or an error string.
- Cookies: a session cookie appears only on success.
- Redirect location: a dashboard path instead of the login page.
- Timing: a successful login may take longer because a session is created.

A defender who makes failure responses uniform removes these signals partially. The attacker can still detect a session cookie or a redirect. This is why rate limiting and MFA matter more than response wording.

### Bot evasion techniques

Automated tools try to look human.

- Rotate IP addresses through residential proxies so requests come from many homes.
- Randomise user agent strings and request timing.
- Solve simple Captchas with cheap labour or machine learning services.
- Use headless browsers to run JavaScript and pass basic checks.

A defender must layer controls. No single check stops every bot. A risk score that combines IP reputation, device signals, velocity, and behavioural patterns works better than one hard rule.

## 4. Root cause and affected components

The root cause is password reuse combined with weak login controls. The application inherits the risk because it accepts a reused secret as sufficient proof of identity.

Affected components:

- Login endpoint: no rate limit, no bot detection.
- Password policy: no breached-password screening at registration.
- Session layer: creates a full session immediately after password check.
- Monitoring: no alert on a burst of failures followed by many successes.
- Account recovery: allows the attacker to change contact details after takeover.

The last item is important. Once inside, attackers often change the email address or phone number to keep control. Recovery flows must require strong proof before changing contact details.

## 5. Prerequisites and impact

The attacker needs a credential list, a target site, and automated tooling. They do not need to know anything special about the victim. They do not need to bypass TLS because they log in through the normal front door.

Impact includes account takeover, fraud, data theft, spam, and reputational damage. If the reused password also unlocks an email account, the attacker can reset passwords on many other services, which amplifies the damage. Business accounts may expose customer data and trigger regulatory reporting.

## 6. Request and response flow

An illustrative request from a stuffing tool:

```http
POST /login HTTP/1.1
Host: 127.0.0.1:3000
Content-Type: application/x-www-form-urlencoded
User-Agent: Mozilla/5.0

username=victim%40example.test&password=leaked-password
```

This is a normal form post. Nothing in the request marks it as malicious. The defender must infer intent from patterns across many requests.

An illustrative success response:

```http
HTTP/1.1 302 Found
Set-Cookie: sid=random-session-id; HttpOnly; Secure; SameSite=Lax
Location: /dashboard
```

The redirect and session cookie are the success signals the attacker harvests. These examples are illustrative, not captured output.

## 7. Detection

Detection focuses on patterns across time.

- Many failed logins from one IP or one subnet in a short window.
- Many different accounts tried from one IP.
- One account tried from many IPs in a short window.
- A high ratio of failures to successes across the whole site.
- Successful logins followed quickly by contact detail changes.
- Login attempts with a user agent or device fingerprint never seen for that account.

Illustrative Python detection of credential-stuffing shape:

```python
# Illustrative only. Use logs from a lab environment.
from collections import defaultdict

attempts_by_ip = defaultdict(set)
for event in login_events:                 # ip, username, result
    attempts_by_ip[event["ip"]].add(event["username"])
    if len(attempts_by_ip[event["ip"]]) > 30:
        print("Alert: many accounts from", event["ip"])
```

This code flags an IP that tries more than thirty distinct usernames. A real system adds time windows, allowlists, and correlation with success rates. Shared network address translation (NAT) can produce false positives, so combine signals.

## 8. Prevention and mitigation

### Prevention

- Screen new passwords against breached-password lists. See [[Weak-Passwords]].
- Require multi-factor authentication. A stolen password alone then fails.
- Apply rate limits per account, per IP, and per device fingerprint. Use progressive delay.
- Add bot detection that considers behaviour, not just a single Captcha.
- Use generic error messages to limit easy success detection.
- Encourage password managers so each site has a unique secret.
- Prefer passkeys or WebAuthn where possible.

### Mitigation during an attack

1. Raise rate limits and add temporary challenges for suspicious traffic.
2. Force password resets for accounts with a confirmed successful stuffing login.
3. Invalidate active sessions for those accounts.
4. Block or throttle the worst IP ranges, carefully, to avoid blocking real users.
5. Preserve logs for investigation and notify affected users when required.

## 9. Practical implementation

### Vulnerable Express.js login

```javascript
// VULNERABLE - lab demonstration only.
const express = require("express");
const app = express();
app.use(express.json());

app.post("/login", async (req, res) => {
  const { email, password } = req.body;
  const user = await db.users.findByEmail(email);
  if (user && user.passwordHash === hash(password)) {
    req.session.userId = user.id;
    return res.json({ ok: true });
  }
  res.status(401).json({ ok: false });
});
```

There is no rate limit, no bot check, no second factor, and no breached-password screening. An attacker can submit thousands of pairs per minute.

### Corrected Express.js login

```javascript
// CORRECTED - layered defences.
const rateLimit = require("express-rate-limit");
const bcrypt = require("bcryptjs");

const loginLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  max: 8,
  skipSuccessfulRequests: true,
  standardHeaders: true,
  legacyHeaders: false,
});

app.post("/login", loginLimiter, async (req, res) => {
  const { email, password } = req.body;
  const user = await db.users.findByEmail(email);
  const ok = await bcrypt.compare(
    password,
    user ? user.passwordHash : DUMMY_HASH
  );
  if (!ok) return res.status(401).json({ ok: false });
  if (user.mfaEnabled) {
    req.session.pendingUserId = user.id;
    return res.json({ ok: true, mfaRequired: true });
  }
  req.session.regenerate(() => {
    req.session.userId = user.id;
    res.json({ ok: true });
  });
});
```

Key changes: a limiter caps attempts per IP, a dummy hash equalises timing, a correct password triggers MFA before a full session, and the session is rotated. `skipSuccessfulRequests` counts only failures so normal users are not penalised. In production, add a distributed rate-limit store behind a load balancer, because an in-memory limiter is per process.

### Django rate limiting pattern

```python
# CORRECTED - Django view with throttling hook.
from django.contrib.auth import authenticate
from django.http import JsonResponse
from django.views.decorators.http import require_POST

@require_POST
def api_login(request):
    # A real project uses django-ratelimit or a gateway throttle here.
    user = authenticate(
        request,
        username=request.POST.get("email", ""),
        password=request.POST.get("password", ""),
    )
    if user is None:
        return JsonResponse({"ok": False}, status=401)
    return JsonResponse({"ok": True, "mfaRequired": user.mfa_enabled})
```

The comment marks where a throttle belongs. Django's `authenticate` uses the configured hashers. Add a package such as django-ratelimit, or enforce the limit at the reverse proxy where all instances share state.

## 10. Testing method in an authorized lab

1. Stand up a local vulnerable app on `127.0.0.1` inside Docker. Use only dummy accounts you created.
2. Prepare a small file of five dummy pairs. Never use real leaked credentials.
3. Send the pairs through a local script and observe whether the app blocks after a threshold.
4. Confirm that a correct password alone does not create a full session when MFA is enabled.
5. Check that failure responses are identical for unknown and known users.
6. Review the log entries your test produced to confirm detection rules fire.

Illustrative local test command:

```bash
for i in 1 2 3 4 5 6 7 8 9 10; do
  curl -s -o /dev/null -w "%{http_code}\n" -X POST \
    http://127.0.0.1:3000/login \
    -d "email=lab@example.test&password=wrong-$i"
done
```

This sends ten failures and prints status codes. It targets only the local lab host. A rate-limited endpoint should start returning `429` after the threshold.

## 11. Advanced considerations

Credential stuffing is a business problem as much as a technical one. Large sites use risk-based scoring that combines many weak signals. A single failed login means little. Twenty failures from one device across twenty accounts is a strong signal.

Account protection features help after takeover. Let users see recent logins and active sessions. Let them revoke sessions. Send a notification when an email address or phone number changes, with a delay before the change takes effect.

Information sharing helps defenders. Services that report breached credentials let sites check whether a password is known-bad. The k-anonymity protocol protects user privacy during this check.

A trade-off exists between aggressive throttling and availability. Attackers can rotate IPs, so per-IP limits alone are weak. Per-account limits risk denial of service if an attacker locks many accounts. The balanced approach uses delays and challenges instead of hard locks, plus MFA as the decisive control.

> [!important]+ Key takeaway
>
> A password that works elsewhere works here unless the defender adds a new check. MFA is the strongest single defence. Rate limiting and breached-password screening reduce the volume and catch weak choices early.

## 12. Summary

Credential stuffing replays leaked pairs through automated logins. It works because of password reuse and weak login controls. Detect it through velocity and account-diversity patterns. Prevent it with MFA, breached-password screening, rate limits, bot detection, and session rotation. Mitigate active attacks by resetting passwords and sessions for confirmed takeovers. Test only against local lab systems with dummy data.

## Background and evolution

Credential stuffing became a major problem after several large breaches released millions of username and password pairs. Attackers discovered that a surprising share of people reuse the same password on multiple sites. A pair that worked on one site therefore worked on others. Automated tools were built to test those pairs at scale, and a criminal market grew around cleaned lists and specialised software.

The attack differs from older password guessing because the attacker starts with a high-quality candidate list. There is no need to generate guesses. Each pair has already been proven valid somewhere. This is why breached-password screening and multi-factor authentication are more effective than composition rules against this threat.

Defenders responded in layers. Rate limiting stopped naive floods. Bot detection looked for automation. Risk scoring combined device, network, and behaviour signals. Identity providers began offering breached-credential checks so sites could refuse a password known to be reused. No single layer is enough because attackers rotate sources and pace requests.

## Worked example in a local lab

A lab exercise can model the attack without any real credentials. The student creates five dummy accounts with distinct passwords, then builds a local file of ten pairs: five correct and five incorrect. A script submits each pair once. The application under test has no rate limit in the first run and a per-IP limit in the second run.

In the first run every request returns immediately and the correct pairs can be identified. In the second run the endpoint begins returning a throttling status after a small number of failures. The student records both results and explains which control caused the difference.

Illustrative local script outline:

```python
# Illustrative only. Local lab host and dummy pairs.
import requests
pairs = [("lab1@example.test", "pw1"), ("lab2@example.test", "wrong")]
for user, pw in pairs:
    r = requests.post("http://127.0.0.1:3000/login",
                      data={"email": user, "password": pw})
    print(user, r.status_code)
```

No real credential list is used. The purpose is to observe server behaviour under repeated logins.

## Comparison with adjacent attacks

| Attack | Starting knowledge | Request pattern | Best defence |
|---|---|---|---|
| Credential stuffing | Many real pairs | One pair per account | MFA and breached-password screening |
| Brute force | One known account | Many passwords per account | Per-account rate limit |
| Password spraying | Many accounts | One password per account | Cross-account correlation |
| Phishing | One victim | Victim supplies secret | Phishing-resistant authentication |

The table makes the distinct detection signals clear. Stuffing shows many accounts from one source. Brute force shows many attempts on one account. Spraying shows one password across many accounts.

## Common mistakes and misconceptions

- Assuming a complex password cannot be stuffed. If it was reused and leaked, complexity is irrelevant.
- Rate limiting only per account. Stuffing uses one attempt per account, so per-account limits rarely fire.
- Locking accounts permanently. Attackers can abuse this to deny service to real users.
- Relying only on a Captcha. Automated services solve simple challenges cheaply.
- Forgetting distributed deployments. In-memory rate limits are per process and can be bypassed by spreading requests.
- Ignoring successful logins that follow failures. The burst-then-success pattern is the clearest signal.

## Defence in depth checklist

1. Require MFA for every account, with a phishing-resistant option.
2. Screen passwords against breached lists at creation and change.
3. Rate limit per IP, per account, and per device fingerprint.
4. Use a shared rate-limit store across application instances.
5. Return uniform failure responses.
6. Rotate the session identifier after login and MFA.
7. Alert on many distinct accounts tried from one source.
8. Force resets and invalidate sessions for confirmed takeovers.

## Operational and organisational considerations

Credential stuffing is not solved inside one application. Large platforms share signals with identity providers, email providers, and security vendors. A credential that appears in a new breach can be added to a screening service so that every participating site refuses it. This sharing turns one discovery into a broad defence.

Product decisions matter too. A signup flow that accepts any email address can still screen the chosen password. A login flow that shows a clear multi-factor prompt trains users to expect the second step. A settings page that lists active sessions lets a user notice an unfamiliar device.

Incident response should be rehearsed. When a stuffing campaign is detected, the team must decide quickly whether to raise limits, force resets, or notify users. A written playbook with thresholds and owners avoids slow improvisation. Preserve logs before purging anything, because they show which accounts were targeted.

Finally, measure the outcome. Track the ratio of failed to successful logins, the number of accounts forced into a reset, and the number of users who adopt MFA after a campaign. These numbers show whether the controls reduce harm rather than merely generating alerts.

## Deployment and operational notes

Stuffing campaigns are best handled as an operational incident rather than a code bug alone. Prepare a playbook with thresholds, owners, and decision points. Decide in advance when to raise limits, when to force resets, and when to notify users. Preserve logs before purging anything.

A shared credential screening service lets many sites reject passwords known to be reused. The k-anonymity protocol sends only a short hash prefix, which protects user privacy. Combine this with MFA, which remains the decisive control when a reused password is correct.

Measure outcomes rather than counting blocked requests. Track how many accounts were forced into a reset, how many users adopted MFA, and whether the ratio of failures to successes returned to normal. These numbers show whether the response reduced harm.

## Trade-offs and residual risk

Aggressive throttling can block real users, especially during a campaign when attackers rotate addresses. Use challenges and delays before hard blocks. A high false-positive rate damages trust and may push users to weaker workarounds.

MFA is strong but not universal. A codes-based second factor can be relayed by a phishing site. Prefer phishing-resistant methods for high-value accounts. Reference [[Weak-MFA-Implementation]] for the details.

## Review checklist

1. Require MFA for every account.
2. Screen passwords against breached lists.
3. Rate limit per IP, account, and device.
4. Use a shared rate-limit store.
5. Return uniform failure responses.
6. Rotate sessions after login and MFA.
7. Alert on many accounts tried from one source.

## References

- [OWASP Credential Stuffing Attack description](https://owasp.org/www-community/attacks/Credential_stuffing) — OWASP. Accessed 2026-11-26.
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [NIST Special Publication 800-63B](https://pages.nist.gov/800-63-3/sp800-63b.html) — National Institute of Standards and Technology. Accessed 2026-11-26.
- [express-rate-limit documentation](https://github.com/express-rate-limit/express-rate-limit) — Express.js community. Accessed 2026-11-26.
- [Django Authentication documentation](https://docs.djangoproject.com/en/5.2/topics/auth/) — Django Software Foundation. 2025. Accessed 2026-11-26.
- [Have I Been Pwned: Pwned Passwords](https://haveibeenpwned.com/Passwords) — Troy Hunt. Accessed 2026-11-26.
- [OWASP Top 10 2025: A07 Authentication Failures](https://owasp.org/Top10/2025/A07_2025-Authentication_Failures/) — OWASP. 2025. Accessed 2026-11-26.
