---
title: Weak MFA Implementation
aliases:
  - Weak Multi-Factor Authentication
  - MFA Bypass
tags:
  - web-security
  - authentication
  - mfa
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Weak MFA Implementation

> [!info]+ Key idea
>
> Multi-factor authentication only helps when the second factor is bound to the login, hard to phish, and checked on every sensitive action. Common failures include codes not tied to a session, SMS interception, fallback paths that skip MFA, and verification that never marks the session as strong.

## 1. Definition and purpose

Multi-factor authentication (MFA) requires two or more proofs of identity from different categories: something the user knows (a password), something the user has (a phone or security key), or something the user is (a fingerprint). The purpose is to stop an attacker who has only one category, such as a stolen password.

A weak MFA implementation fails to deliver that benefit. The attacker can bypass the second factor, intercept it, or reuse it elsewhere. The application then trusts a login that was not really protected.

> [!note]+ Terms
>
>One-time password (OTP) is a code valid for a short time. Time-based one-time password (TOTP) is a code generated from a shared secret and the current time, usually every 30 seconds. WebAuthn is a web standard for public-key authentication with security keys or passkeys. Phishing-resistant means the authentication is bound to the real site origin, so a fake site cannot reuse it.

### Why MFA fails in practice

MFA rarely fails because the mathematics is wrong. It fails at the edges. A fallback path lets the user answer a security question instead. A code is accepted from a different browser session. A session created after the password check is already marked as fully authenticated before the code arrives. These are design mistakes, not cryptographic weaknesses.

## 2. Fundamentals: the factors and their strength

Not all factors are equal.

| Factor | Example | Strength | Main weakness |
|---|---|---|---|
| Knowledge | Password, PIN | Moderate | Phishable, reusable |
| Possession | SMS code, TOTP app, security key | Varies | SMS interception, phishing for codes |
| Inherence | Fingerprint, face | Moderate | Presentation attacks, device bound |

SMS codes are the weakest common possession factor. They can be intercepted through SIM swapping (an attacker convinces a carrier to move the number to their device), malware, or SS7 (a signalling protocol used between mobile networks) weaknesses. TOTP apps remove the carrier from the path but still produce a code that a phishing site can relay in real time. WebAuthn binds the credential to the site origin, so a fake domain cannot trigger it.

## 3. Technical internals: TOTP verification

TOTP uses a shared secret and the current time. Both the server and the authenticator app compute a code from the secret and a time step, commonly 30 seconds. The server accepts codes within a small window to handle clock drift.

Illustrative server-side check in Python:

```python
# Illustrative only. Use a maintained library in production.
import pyotp

secret = user.totp_secret            # stored encrypted at rest
totp = pyotp.TOTP(secret)
valid = totp.verify(submitted_code, valid_window=1)
```

`valid_window=1` accepts one step before and after the current step. A larger window makes guessing easier. A six-digit code has one million possibilities; with a window of five steps a brute-force attack has better odds. Rate limit verification attempts.

The shared secret must be generated with a secure random source and stored encrypted. If the secret leaks, an attacker can generate valid codes forever.

```mermaid
flowchart TD
  A["Password accepted"] --> B["Create pending MFA state"]
  B --> C["Request OTP or WebAuthn assertion"]
  C --> D{"Verification succeeds?"}
  D -->|No| E["Increment failure counter"]
  D -->|Yes| F["Rotate session identifier"]
  F --> G["Mark session as strong"]
  G --> H["Allow sensitive actions"]
  E --> I{"Too many failures?"}
  I -->|Yes| J["Lock pending state"]
  I -->|No| C
```

The diagram shows two controls often missing: the session is only fully authenticated after the factor passes, and the identifier rotates at that point.

## 4. Root cause and affected components

The root cause is treating MFA as a prompt rather than a state transition. The application asks for a code but fails to bind that code to the login attempt, to rate limit it, or to mark the resulting session as strong.

Affected components:

- Login handler: creates a full session after the password, before MFA.
- MFA verification endpoint: accepts codes without a pending state.
- Code generator: uses weak randomness or a long validity window.
- Session model: has no field recording authentication strength or time.
- Fallback flow: lets the user skip MFA through email or security questions.
- Step-up logic: does not require a recent strong authentication for sensitive actions.
- Recovery flow: allows MFA reset with only a password. See [[Insecure-Password-Reset]].

## 5. Prerequisites and impact

The attacker usually holds the victim's password from a breach or phishing. They need a way around the second factor. That may be a fallback path, a relayed code from a phishing site, a weak recovery flow, or a misconfigured verification endpoint.

Impact is account takeover despite MFA. Because users often believe MFA makes them safe, the compromise may go unnoticed longer. For administrative accounts, the impact is full application control.

## 6. Common bypass mechanisms

### No binding to the login attempt

If the verification endpoint accepts any valid code from any session, an attacker who intercepts one code can use it in their own session. Bind the code to a pending state created by the password check.

### Fallback to weaker methods

A "use another method" link that leads to email recovery defeats the second factor. Any fallback is a second authentication path and must be as strong as the primary.

### MFA reset with password only

If an attacker with the password can disable MFA, the protection disappears. Require a strong re-authentication and a notification delay before MFA changes take effect.

### Missing rate limit on codes

Without a limit, an attacker can brute force a six-digit code. Apply per-account and per-IP limits with progressive delay.

### Session strength not tracked

If the application does not record how a session was authenticated, an attacker can escalate from a weak session to a sensitive action. Track authentication time and strength, and require step-up for sensitive operations.

### Phishing-relay attacks

A real-time phishing site can relay a TOTP code from the victim to the real site. WebAuthn resists this because the browser checks the site origin before creating an assertion.

## 7. Request and response flow

An illustrative vulnerable flow:

```http
POST /login HTTP/1.1
Host: 127.0.0.1:3000

username=alice&password=stolen-password
```

```http
HTTP/1.1 200 OK
Set-Cookie: sid=full-session-cookie; HttpOnly; Secure
```

The full session is created before MFA. An attacker with only the password already has access. A corrected flow returns no full cookie and records a pending state:

```http
HTTP/1.1 200 OK
Set-Cookie: sid=pending-session-cookie; HttpOnly; Secure

{"mfaRequired": true}
```

Only after the code passes does the server rotate the identifier and mark the session strong. These examples are illustrative.

## 8. Detection

Testing in an authorized lab:

1. Log in with only the password and try to access a sensitive page. It must be blocked.
2. Try a code in a fresh browser session that never submitted the password. It must be rejected.
3. Try ten wrong codes and confirm throttling.
4. Attempt to disable MFA with only the password. It must require a strong check.
5. Follow every fallback link and confirm none bypasses the second factor.
6. After MFA, replay the pre-MFA session cookie. It must not grant strong access.

Illustrative test of a pending session:

```bash
curl -s -i -c lab-cookies.txt -X POST http://127.0.0.1:3000/login \
  -d "username=labuser&password=labpass" | head -n 15
curl -s -o /dev/null -w "%{http_code}\n" -b lab-cookies.txt \
  http://127.0.0.1:3000/admin/settings
```

The first request captures the cookie. The second probes a sensitive endpoint. A secure application blocks the second request until MFA completes.

## 9. Prevention and mitigation

### Prevention

- Create only a pending session after the password. Issue a full session after MFA.
- Bind the second factor to that pending state with a short expiry.
- Rotate the session identifier when MFA succeeds.
- Rate limit code verification and lock after repeated failures.
- Store TOTP secrets encrypted and generate them securely.
- Use WebAuthn or passkeys for phishing resistance where possible.
- Remove weak fallbacks, or make every fallback as strong as the primary.
- Require recent strong authentication for sensitive actions such as password changes or MFA changes.
- Notify users of MFA changes and add a delay before they take effect.

### Mitigation

If a bypass is found, invalidate all sessions, force re-enrolment of factors for affected accounts, close the fallback path, and review logs for logins that skipped MFA.

## 10. Practical implementation

### Vulnerable Django login with ignored MFA

```python
# VULNERABLE - lab demonstration only.
from django.contrib.auth import authenticate, login

def login_view(request):
    user = authenticate(request,
                        username=request.POST["username"],
                        password=request.POST["password"])
    if user:
        login(request, user)            # full session before MFA
        return HttpResponse("Welcome")
    return HttpResponse("Invalid", status=401)
```

The `otpVerified` flag is never checked. An attacker with the password gets a full session.

### Corrected Django login with pending state

```python
# CORRECTED - MFA gate with session rotation.
from django.contrib.auth import authenticate
from django.contrib.auth import login as django_login
from django.http import JsonResponse
from django.middleware.csrf import rotate_token

def login_view(request):
    user = authenticate(request,
                        username=request.POST.get("username", ""),
                        password=request.POST.get("password", ""))
    if user is None:
        return JsonResponse({"error": "invalid"}, status=401)
    request.session.flush()                 # clear any prior state
    request.session["pending_user"] = user.id
    request.session["mfa_passed"] = False
    return JsonResponse({"mfaRequired": True})

def verify_mfa(request):
    uid = request.session.get("pending_user")
    if uid is None:
        return JsonResponse({"error": "no pending login"}, status=400)
    if not check_totp(uid, request.POST.get("code", "")):
        return JsonResponse({"error": "invalid code"}, status=401)
    user = get_user_model().objects.get(id=uid)
    django_login(request, user)             # cycles the key
    request.session["mfa_passed"] = True
    request.session["auth_time"] = time.time()
    return JsonResponse({"ok": True})
```

Key changes: only a pending state exists after the password, MFA is bound to that state, `django_login` rotates the key, and the session records strength and time. Add rate limiting around `verify_mfa`.

### Vulnerable Express.js TOTP check

```javascript
// VULNERABLE - lab demonstration only.
app.post("/mfa", (req, res) => {
  if (verifyTotp(req.body.code)) {
    req.session.trusted = true;         // no pending state, no rotation
    res.send("OK");
  } else res.status(401).send("Bad code");
});
```

### Corrected Express.js TOTP check

```javascript
// CORRECTED - pending state and rotation.
app.post("/mfa", mfaLimiter, (req, res) => {
  const { code } = req.body;
  if (!req.session.pendingUserId) {
    return res.status(400).send("No pending login");
  }
  if (!verifyTotp(req.session.pendingUserId, code)) {
    req.session.mfaFails = (req.session.mfaFails || 0) + 1;
    return res.status(401).send("Invalid code");
  }
  req.session.regenerate(() => {
    req.session.userId = req.session.pendingUserId;
    delete req.session.pendingUserId;
    req.session.mfaPassed = true;
    req.session.authTime = Date.now();
    res.send("OK");
  });
});
```

`mfaLimiter` caps code attempts. The pending state binds the code to this login. `regenerate` rotates the identifier. The session records that MFA passed and when.

## 11. Advanced considerations

Phishing-resistant authentication is the strongest practical defence. WebAuthn uses a key pair created for a specific site origin. A fake site cannot obtain an assertion because the browser will not match the origin. Passkeys extend this with sync across devices.

Adaptive MFA reduces friction by requiring a second factor only when risk is high. The risk engine uses device, location, and behaviour. This keeps strong security for suspicious logins without annoying users on every login.

Step-up authentication protects sensitive actions even after login. A user may browse with a normal session but must re-authenticate to change an email address or make a payment. Track authentication strength and time in the session and enforce it in middleware.

A trade-off exists between recovery usability and security. Strict recovery may lock out users who lose their device. A common pattern is a backup code issued at enrolment, stored as a hash, single use, and presented as a strong fallback.

> [!important]+ Key takeaway
>
>MFA is a state transition, not a prompt. Create only a pending session after the password, bind the factor to it, rotate the identifier on success, rate limit failures, and remove weak fallbacks. Prefer WebAuthn when phishing resistance matters.

## 12. Summary

Weak MFA fails at the edges: no binding to the login, weak codes, missing rate limits, fallback paths, and no tracking of session strength. The root cause is treating MFA as a dialog rather than a security boundary. Detect bypasses by testing each path in a lab. Prevent them with pending states, rotation, rate limits, encrypted secrets, strong recovery, and phishing-resistant methods. Test only on systems you own.

## Background and evolution

Multi-factor authentication entered web applications as SMS codes and later as authenticator applications. Both improved on password-only login. Real-world attacks then showed that the factor could be bypassed at the edges. Attackers used SIM swapping to intercept SMS, real-time phishing to relay one-time codes, and recovery flows that skipped the second factor entirely.

The industry response moved toward phishing-resistant authentication. WebAuthn binds a credential to the site origin, so a fake site cannot trigger a valid assertion. Passkeys make WebAuthn practical for ordinary users. Guidance from NIST recognises these methods as stronger than codes delivered by SMS or email.

Another response focused on state. A second factor must be part of the login, not a separate dialog bolted on afterwards. The session must record that the factor passed and when. Sensitive actions require recent strong authentication. These ideas turn MFA from a prompt into a measured property of a session.

## Worked example in a local lab

A lab application creates a full session immediately after the password check. A student logs in with only the password and reaches a sensitive page. After the fix, the password check creates only a pending state. The sensitive page is blocked until the code is verified. The student then tries a code in a fresh session that never submitted the password and confirms rejection.

A second experiment sends ten wrong codes. The vulnerable endpoint accepts them all without limit. The corrected endpoint throttles after a small number. Finally the student completes MFA and records the session identifier before and after, confirming rotation.

Illustrative state assertion:

```javascript
// Illustrative lab test outline.
const before = sessionId;
submitPassword();
console.log("full session before MFA:", hasFullSession());
submitCode();
console.log("rotated:", sessionId !== before);
```

A secure application reports false then true. Values are illustrative lab data.

## Phishing resistance explained

A phishing site can ask a victim for a password and a one-time code, then forward both to the real site. Because the code is valid for a short time, the attacker can complete a login. This relay attack defeats any factor that produces a shareable secret.

WebAuthn changes the protocol. The authenticator creates a key pair for a specific site origin. When the browser asks for an assertion, it passes the origin that the user is actually visiting. A fake domain receives an assertion that the real site will reject. The attacker cannot copy a credential that was never created for their domain.

This is why passkeys are recommended for high-value accounts. They also remove the password, so there is no reusable secret to stuff or phish.

## Step-up authentication

Step-up means requiring a fresh strong check before a sensitive action. A user may browse with a normal session but must re-authenticate to change an email address, add a payment method, or alter MFA settings. The application records the time of the strong authentication and checks it in middleware.

This limits the damage of a stolen session. An attacker who hijacks a session can read data but cannot perform the highest-impact actions without the second factor. Combine step-up with a notification so the real user learns about the attempt.

## Comparison with related controls

| Control | Protects against | Does not protect against |
|---|---|---|
| MFA | Stolen password | Real-time code relay |
| WebAuthn | Phishing and relay | Malware on the device |
| Rate limiting | Code brute force | Social engineering |
| Step-up | Stale session misuse | Compromise during the check |

No control is complete. Layer them according to the value of the account.

## Common mistakes and misconceptions

- Issuing a full session before MFA completes.
- Accepting a code without a pending login state.
- Treating a fallback email path as equivalent to the second factor.
- Allowing MFA to be disabled with only the password.
- Using a very large validation window for time-based codes.
- Forgetting to rate limit the code endpoint.
- Ignoring authentication strength and time in the session record.

## Defence in depth checklist

1. Create only a pending state after the password.
2. Bind the factor to that state and rotate the identifier on success.
3. Rate limit code verification.
4. Encrypt stored TOTP secrets.
5. Prefer WebAuthn or passkeys for phishing resistance.
6. Remove weak fallbacks or make them equally strong.
7. Require step-up for sensitive actions.
8. Notify users of MFA changes with a delay before activation.

## Deployment and operational notes

MFA state must be explicit. Record in the session that a factor passed and when. Sensitive actions should require a recent strong authentication. Without this record the application cannot distinguish a session that completed MFA from one that only submitted a password.

Fallback paths are the most common bypass. A "use another method" link that leads to email recovery defeats the second factor. Treat every fallback as a separate authentication path and make it as strong as the primary.

Notify users when MFA changes and delay activation. An attacker with a stolen password should not be able to disable the second factor and immediately use the account.

## Trade-offs and residual risk

Codes are convenient but phishable. A real-time relay site can forward a valid code to the real service. WebAuthn binds authentication to the origin and resists this. Keep codes as a backup for users who cannot use a security key yet.

Adaptive MFA reduces friction but adds complexity. A risk engine uses device, location, and behaviour. Tune it carefully so legitimate users are not challenged constantly.

## Review checklist

1. Create only a pending session after the password.
2. Bind the factor to that state and rotate on success.
3. Rate limit code verification.
4. Encrypt stored TOTP secrets.
5. Prefer WebAuthn or passkeys.
6. Remove weak fallbacks.
7. Require step-up for sensitive actions.
8. Notify users of MFA changes with a delay.

## References

- [OWASP Multi-Factor Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [NIST Special Publication 800-63B](https://pages.nist.gov/800-63-3/sp800-63b.html) — National Institute of Standards and Technology. Accessed 2026-11-26.
- [RFC 6238: TOTP: Time-Based One-Time Password Algorithm](https://www.rfc-editor.org/rfc/rfc6238) — IETF. Accessed 2026-11-26.
- [WebAuthn specification](https://www.w3.org/TR/webauthn-3/) — W3C. Accessed 2026-11-26.
- [pyotp documentation](https://pyauth.github.io/pyotp/) — pyotp project. Accessed 2026-11-26.
- [Django Authentication documentation](https://docs.djangoproject.com/en/5.2/topics/auth/) — Django Software Foundation. 2025. Accessed 2026-11-26.
- [OWASP Top 10 2025: A07 Authentication Failures](https://owasp.org/Top10/2025/A07_2025-Authentication_Failures/) — OWASP. 2025. Accessed 2026-11-26.
