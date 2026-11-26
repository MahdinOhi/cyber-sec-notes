---
title: Multi-Factor Authentication
aliases:
  - MFA
  - Two-Factor Authentication
  - 2FA
tags:
  - web-security
  - authentication
  - mfa
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Multi-Factor Authentication

> [!info]+ Key idea
>
> Multi-factor authentication requires a claimant to present evidence from two or more independent categories before access is granted. It reduces the chance that a single stolen password leads to account takeover.

> [!important]+ Terminology
>
> Multi-factor authentication is often shortened to MFA. Two-factor authentication, shortened to 2FA, is the special case with exactly two factors. A single factor used twice is not MFA. The categories are defined in [[Authentication-Factors]].

## 1. Fundamentals

Multi-factor authentication is a security process that requires two or more distinct categories of evidence to prove identity. The categories are something you know, something you have, and something you are. The design goal is independence. If an attacker steals one category, they still cannot pass the second check.

Consider a local test account. The user enters a password, which is something they know. The application then asks for a six-digit code from an authenticator app on a phone, which is something they have. Only after both checks succeed does the server create a session. If an attacker guesses or steals the password, the code still blocks them. If an attacker steals the phone, the password still blocks them.

MFA solves a real and common problem. Passwords leak through data breaches, phishing, and reuse. A leaked password from one site is routinely tested against other sites in a credential stuffing attack. MFA breaks that chain because the leaked password alone is not enough. For this reason, MFA is treated as one of the highest-value controls an organization can deploy. The OWASP Authentication Cheat Sheet recommends MFA for all applications that handle sensitive data.

The strength of MFA is not uniform. It depends on which factors are combined and how they are delivered. A password plus an SMS code is MFA, but SMS has known weaknesses. A password plus a hardware security key is also MFA, and it resists phishing far better. Users and designers should think in terms of a spectrum rather than a simple yes or no.

Three common patterns appear in practice. In sequential MFA, the user supplies the first factor and then the second in a later step. This is the most common web pattern. In risk-based MFA, the second factor is requested only when the context looks unusual. In step-up MFA, the second factor is requested only before a sensitive action, even inside an existing session. All three are valid when implemented correctly.

MFA has costs. It adds steps to login, it complicates recovery, and it can lock out users who lose a device. A good design registers at least two second factors up front and documents a recovery path. The recovery path must be as strong as the login path, otherwise attackers simply use it instead.

The adoption curve is worth understanding. Users often resist MFA until they experience a breach or a mandatory rollout. Phased enrollment works better than a sudden mandate. Start with administrators and users who handle sensitive data. Provide clear instructions, support lost devices, and measure completion rates. A rollout that ignores support load tends to fail even when the technology is sound.

It also helps to separate authentication from session duration. MFA proves identity at a point in time. A long-lived session may outlive the relevance of that proof. Sensitive applications shorten sessions and require step-up for critical actions. A session that never expires turns one successful MFA event into permanent access, which defeats the purpose of rechecking identity.

Another practical point is the difference between enrollment and assertion. Enrollment binds a factor to an account and is the most sensitive operation in the system. An assertion is the routine use of an already-bound factor. Treat enrollment as a privileged action: require an authenticated session, a fresh first factor, and an audit record. Routine assertions can be cheaper, but they still need rate limits and replay protection.

> [!warning]+ MFA is not a complete defense
>
> MFA protects against credential compromise. It does not fix broken sessions, missing authorization checks, or an insecure password reset flow. A system that issues a session cookie before the second factor succeeds has no useful MFA at all.

## 2. Architecture and Technical Internals

A correct MFA flow separates partial authentication from full authentication. The following diagram shows the states.

```mermaid
flowchart TD
  A["Request arrives"] --> B["Check first factor"]
  B --> C{"First factor valid"}
  C -->|No| D["Generic failure and count attempt"]
  C -->|Yes| E["Create pending state in session"]
  E --> F["Request second factor"]
  F --> G{"Second factor valid"}
  G -->|No| H["Generic failure and count attempt"]
  G -->|Yes| I["Rotate session identifier"]
  I --> J["Set authenticated marker"]
  J --> K["Grant access"]
```

The important detail is the pending state. After the first factor succeeds, the server stores a short-lived marker in the session. This marker allows only one action: submitting the second factor. It does not grant access to application data. Only after the second factor succeeds does the server rotate the session identifier and set the authenticated marker. Rotation prevents session fixation, which is covered in [[Session-Creation-and-Renewal]].

Second factors are implemented in several technical ways. Time-based one-time passwords (TOTP) use a shared secret and the current time to derive a short code. The server and the app both compute the code from the same seed and a time window. The HMAC-based one-time password (HOTP) variant uses a counter instead of time. Both are defined in RFC 6238 and RFC 4226. The code is a knowledge value presented to the server, but the seed lives on a device, so the method counts as a possession category when paired with a password.

SMS and email codes deliver a one-time value through a channel outside the application. The server generates a random code, stores a hash of it with a short expiry, and sends it to a registered number or address. The user submits the code, and the server compares a hash. Codes should be at least six digits, single-use, and expire within minutes. Because the channel itself can be intercepted or taken over, these methods are weaker than app-based or hardware methods.

Push approval systems send a prompt to a registered device. The server creates a pending challenge and waits for a signed approval from the device. Number matching improves this design: the login screen shows a number that the user must enter on the device. That step stops blind approvals caused by prompt bombing.

Hardware security keys and passkeys use public-key cryptography. The server stores a public key. During authentication it sends a random challenge and the expected origin. The device signs the challenge only if the origin matches the one registered. The server verifies the signature with the public key. Because the private key never leaves the device and the signature binds the origin, this method resists phishing and replay. [[WebAuthn]] and [[Passkeys]] develop the mechanism.

Biometric second factors are normally handled on the device. The browser or operating system matches the biometric sample locally and releases a signed assertion. The server receives the assertion, not the biometric data. This keeps sensitive templates off the server.

The session must record the assurance level achieved. A simple design stores a value such as `aal` with the session. Endpoints declare the minimum level they require. A sensitive endpoint that finds a lower level returns a challenge instead of data. This is step-up authentication inside a session.

## 3. Security Analysis

MFA failures usually come from design mistakes rather than broken cryptography. Learn the recurring patterns.

The first mistake is issuing the session too early. If the application creates a full session after the password check and merely asks for a code, an attacker with only the password already has a usable cookie. The server may hide some pages, but any endpoint that checks only the session marker is exposed. The fix is the pending state shown in the diagram.

The second mistake is weak second factors. SMS codes are vulnerable to SIM swap, where an attacker convinces a mobile carrier to move the victim's number to a new card. They are also vulnerable to interception on some networks. NIST SP 800-63B-4 treats SMS as a restricted authenticator, suitable only at lower assurance levels. Email codes inherit the security of the email account, which is often protected by a single password.

The third mistake is no rate limiting on the second factor. A six-digit code has one million possibilities. Without throttling, an attacker can try them all. The verification endpoint must enforce a per-account and per-address limit, with exponential backoff and lockout. A code must also be single-use, so a replay cannot reuse a captured value.

The fourth mistake is disclosure through error messages. If the second-factor endpoint says "no code was sent" for an unknown account and "code expired" for a known one, an attacker can enumerate accounts. Use the same generic message for all cases and keep timing similar.

The fifth mistake is weak factor binding and recovery. An attacker who controls an authenticated session may register their own authenticator. Binding must require a fresh check of an existing factor. Recovery is equivalent to binding and needs the same care.

The table below summarizes common second factors.

| Method | Category | Phishing resistance | Main risk | Guidance |
|---|---|---|---|---|
| SMS code | Have | Low | SIM swap and interception | Restricted use only |
| Email code | Have | Low | Inbox takeover | Avoid as sole second factor |
| TOTP app | Have plus know | Medium | Seed theft and relay | Acceptable baseline |
| Push approval | Have | Medium | Prompt bombing | Use number matching |
| Hardware key | Have | High | Device loss | Preferred for high value |
| Biometric assertion | Are | High when origin-bound | Template handling | Keep templates on device |

Detection should cover MFA events specifically. Log a factor registration, a factor removal, a failed second-factor attempt, a successful challenge, and a recovery that changes factors. Alert on repeated failures followed by success, on registration from a new device, and on any factor change within a short window of a password reset.

Impact analysis is straightforward. When MFA is bypassed, the attacker gains the same access as the victim. If the victim is an administrator, the impact is full compromise. The most damaging incidents often combine a bypassed second factor with weak session handling, so review both together.

Limitations deserve emphasis. MFA does not protect data that is already cached in a browser or exported by a compromised endpoint. It does not detect a malicious insider who is legitimately authenticated. It cannot compensate for missing object-level authorization. Treat MFA as one strong layer in a stack.

## 4. Practical Implementation

Both examples below use dummy accounts and localhost. They rely on trusted libraries and never implement hashing or signature verification from scratch.

### Django

Django with `django-otp` provides TOTP devices and a verified state. A robust login view verifies the password, sets a pending flag, and only logs the user in after the token check.

```python
# views.py — local lab example
from django.contrib.auth import authenticate, login
from django_otp import devices_for_user
from django_otp.plugins.otp_totp.models import TOTPDevice
from django.http import JsonResponse
from django.views.decorators.http import require_POST

@require_POST
def mfa_login(request):
    user = authenticate(
        request,
        username=request.POST.get("username", ""),
        password=request.POST.get("password", "")
    )
    if user is None:
        return JsonResponse({"detail": "Invalid credentials"}, status=401)
    if not any(devices_for_user(user)):
        return JsonResponse({"detail": "Invalid credentials"}, status=401)
    request.session["mfa_user"] = user.pk
    request.session["mfa_step"] = "totp"
    return JsonResponse({"detail": "second factor required"})

@require_POST
def mfa_verify(request):
    uid = request.session.get("mfa_user")
    if request.session.get("mfa_step") != "totp" or uid is None:
        return JsonResponse({"detail": "Invalid request"}, status=400)
    from django.contrib.auth import get_user_model
    user = get_user_model().objects.filter(pk=uid).first()
    device = TOTPDevice.objects.filter(user=user, confirmed=True).first()
    if user is None or device is None or not device.verify_token(request.POST.get("code", ""), tolerance=1):
        return JsonResponse({"detail": "Invalid credentials"}, status=401)
    login(request, user)
    request.session.pop("mfa_user", None)
    request.session.pop("mfa_step", None)
    return JsonResponse({"detail": "ok"})
```

This code keeps the user in a pending state until the token is valid. `verify_token` checks the code within a small time tolerance. `login` rotates the session key on success, which prevents fixation. Dependencies are Django, `django-otp`, and a local database. Expected input is form-encoded POST data. Expected output is a challenge response or a success message with a session cookie. A common error is calling `login` in the first view. Verify locally with `curl -i -X POST http://127.0.0.1:8000/mfa/login -d "username=demo&password=lab-only"`.

Rate limiting is added at the view or middleware layer with a library such as `django-ratelimit`. Apply it to both endpoints. Store the limit key by account and by source address.

### Express.js

In Express, the pending state lives in the session and the TOTP check uses `otplib`.

```javascript
// app.js — local lab example
const express = require("express");
const session = require("express-session");
const { authenticator } = require("otplib");

const app = express();
app.use(express.json());
app.use(session({
  name: "lab.sid",
  secret: process.env.SESSION_SECRET,
  resave: false,
  saveUninitialized: false,
  cookie: { secure: false, httpOnly: true, sameSite: "lax" }
}));

app.post("/mfa/login", async (req, res) => {
  const { username, password } = req.body;
  const user = await findLocalUser(username);
  const ok = user ? await verifyPassword(user.hash, password) : false;
  if (!ok || !user.totpSeed) return res.status(401).json({ detail: "Invalid credentials" });
  req.session.pendingUserId = user.id;
  req.session.mfaStage = "totp";
  return res.json({ detail: "second factor required" });
});

app.post("/mfa/verify", (req, res) => {
  if (req.session.mfaStage !== "totp") return res.status(400).json({ detail: "Invalid request" });
  const code = String(req.body.code || "");
  if (!/^\d{6}$/.test(code)) return res.status(401).json({ detail: "Invalid credentials" });
  const ok = authenticator.check(code, req.session.pendingSeed);
  if (!ok) return res.status(401).json({ detail: "Invalid credentials" });
  req.session.regenerate(() => {
    req.session.userId = req.session.pendingUserId;
    req.session.aal = 2;
    delete req.session.pendingUserId;
    delete req.session.mfaStage;
    delete req.session.pendingSeed;
    res.json({ detail: "ok" });
  });
});
```

The first endpoint verifies the password and places the user in a pending state. The second endpoint validates the code format and uses `otplib` for the time-based check. On success it regenerates the session, records an assurance level of 2, and removes pending data. Dependencies are installed with `npm install express express-session otplib`. The `secure: false` cookie setting is for local HTTP only. Expected input is JSON. Expected output is a challenge or success body. A common error is accepting codes without a format check, which allows odd input to reach the library. Verify locally with `curl -i -X POST http://127.0.0.1:3000/mfa/login -H "Content-Type: application/json" -d "{\"username\":\"demo\",\"password\":\"lab-only\"}"`.

A step-up check can be a small middleware:

```javascript
// middleware — require higher assurance for sensitive routes
function requireAal2(req, res, next) {
  if (req.session.aal >= 2) return next();
  return res.status(403).json({ detail: "step-up required" });
}
```

This function reads the server-side assurance marker. It never trusts a client-supplied value. Attach it to sensitive routes. A common error is storing the marker in a readable cookie, which the client can alter.

## 5. Advanced Topics

MFA at enterprise scale connects to identity governance. Conditional access policies decide which factor combination is required based on device posture, network, and role. The decision is enforced by an identity provider and passed to applications through signed assertions. This centralizes policy and reduces inconsistent implementations. The federation side is described in `11-Identity-and-Access-Management/` using path text.

Step-up design needs careful mapping of assurance to actions. Define levels such as "browse", "change profile", and "move money". Assign each endpoint a required level. Keep the mapping in one place so it can be audited. A scattered set of ad hoc checks is a common source of bypasses.

Phishing-resistant MFA is the current direction of standards work. NIST SP 800-63B-4 distinguishes authenticators that resist verifier impersonation. Only certain hardware-backed methods meet the highest level. If an organization handles high-value transactions, prefer those methods over SMS and push approval.

Recovery remains the hardest problem. A recovery path that allows an email alone to reset all factors recreates the single-factor weakness. Strong designs register multiple factors, require a fresh factor for changes, and use out-of-band verification for last-resort recovery. [[Recovery-Mechanisms]] covers the patterns.

MFA fatigue attacks target human behavior rather than technology. Attackers send repeated prompts until a user approves one. Number matching and application verification codes reduce success rates. Training helps, but technical controls are more reliable than relying on attention. [[MFA-Fatigue]] develops the topic.

Research questions remain open. The usability of phishing-resistant authenticators across devices, the balance between friction and assurance, and the privacy implications of behavioral signals are all active areas. When evidence is limited, prefer the standard with a published specification over a vendor claim.

Credential management across the lifecycle deserves attention. When an employee leaves, every bound factor must be revoked, not only the password. When a phone is replaced, the old TOTP seed must be removed and a new one bound. When a hardware key is lost, the account needs a controlled way to revoke it without locking the user out. Each of these events should produce an audit record. A review of an identity system that ignores factor lifecycle is incomplete.

Another advanced topic is MFA for service accounts and machine identities. Non-human callers cannot receive push prompts. They use client certificates, API keys, or workload identity tokens instead. The same principle of independent categories can apply, but the second proof is usually a second credential store rather than a person's device. Treat these identities with at least the same rigor as human accounts, because they often hold broader permissions.

Finally, consider privacy and accessibility. Biometric options must offer an alternative for users who cannot or do not wish to use them. Recovery flows must not discriminate against users without a smartphone. A design that is secure only for the most technically equipped users fails in practice. Accessibility and security should be planned together rather than treated as competing goals.

> [!important]+ Standards anchor
>
> NIST SP 800-63B-4 defines authenticator assurance levels AAL1, AAL2, and AAL3. AAL2 and AAL3 require two factors. SMS is treated as a restricted authenticator. These definitions were checked against the final revision published in July 2025.

## Summary

MFA requires independent factor categories and works only when the session is not granted until all factors pass. Pending states, rotation, rate limits, single-use codes, and generic errors are the core implementation details. SMS and email are weak second factors; hardware keys with origin binding are the strongest. The next note moves to [[Password-Based-Authentication]].

## References

- [NIST SP 800-63B-4: Authentication and Authenticator Management](https://pages.nist.gov/800-63-4/sp800-63b.html) — National Institute of Standards and Technology, final July 2025. Accessed 2026-11-26.
- [OWASP Multifactor Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [RFC 6238: TOTP](https://www.rfc-editor.org/rfc/rfc6238) — IETF, 2011. Accessed 2026-11-26.
- [RFC 4226: HOTP](https://www.rfc-editor.org/rfc/rfc4226) — IETF, 2005. Accessed 2026-11-26.
- [WebAuthn Level 2](https://www.w3.org/TR/webauthn-2/) — W3C. Accessed 2026-11-26.
- [django-otp Documentation](https://django-otp.readthedocs.io/en/latest/) — django-otp project. Accessed 2026-11-26.
- [otplib Documentation](https://github.com/yeahoffline/otplib) — otplib project. Accessed 2026-11-26.
