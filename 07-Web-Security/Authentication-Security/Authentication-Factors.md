---
title: Authentication Factors
aliases:
  - Authentication Factor Types
  - Something You Know Have Are
tags:
  - web-security
  - authentication
  - factors
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Authentication Factors

> [!info]+ Key idea
>
> An authentication factor is a category of evidence used to prove identity. The three classic categories are something you know, something you have, and something you are. Combining factors from different categories is what makes multi-factor authentication stronger than a single secret.

## 1. Fundamentals

An authentication factor is a class of proof that a claimant can present to a verifier. Security practice groups factors into three classic categories. The categories matter because an attacker usually compromises one category at a time. A stolen password affects the "know" category. A stolen phone affects the "have" category. A copied fingerprint affects the "are" category. When a system requires two different categories, the attacker must compromise both, which is typically much harder.

The first category is something you know. This is a secret held in memory, such as a password, a personal identification number (PIN), or the answer to a security question. Knowledge factors are cheap to deploy and easy to change, which explains their long history. Their weakness is that they can be guessed, phished, reused, or stored in a breached database. A password is only as strong as the process that created it and the hash that protects it.

The second category is something you have. This is a physical or logical possession, such as a smartphone, a hardware security key, a smart card, or a one-time password (OTP) generator. Possession factors resist remote phishing better than knowledge factors, because the attacker needs the physical device or a live session on it. They can still be stolen, cloned, or tricked through real-time relay attacks. The strength depends heavily on the specific technology.

The third category is something you are. This is a biometric characteristic, such as a fingerprint, a face, an iris pattern, or a voice print. Biometrics are convenient because the claimant always carries them. Their critical limitation is that they cannot be changed. If a fingerprint template leaks, the user cannot issue a new fingerprint. For that reason, biometric factors should be paired with a possession or knowledge factor and stored with strong protection.

A fourth category is sometimes listed: somewhere you are or something you do. Location, time of day, and behavior patterns are contextual signals. These are not true factors in the strict sense because they are not deliberately presented by the claimant. They are better described as risk signals. NIST SP 800-63B-4 discusses such signals as part of risk management rather than as standalone authenticators. Treat them as additions, not replacements.

Single-factor authentication uses one category, most often a password. Multi-factor authentication (MFA) uses two or more categories. Two-step verification that asks for a password and then a code from the same phone is still multi-factor only if the phone is a separate possession from the password. Entering two passwords is not multi-factor, because both belong to the same category. This rule is called factor independence.

A useful analogy is a bank vault. A knowledge factor is the combination. A possession factor is the key card. A biometric factor is the guard who recognizes your face. Requiring two different mechanisms means a thief who copies one still cannot open the vault. The analogy is imperfect, but it captures the central idea of independent categories.

Real systems illustrate the categories well. A laptop login that asks for a password uses one knowledge factor. The same laptop with Windows Hello face recognition uses one biometric factor. Adding a PIN after face recognition on a trusted device is a common step-up pattern. An online service that asks for a password and a code from an authenticator app uses two categories. A banking application that requires a password plus a hardware key uses two categories with strong phishing resistance. A service that emails a login link is a special case: the link is a possession factor delivered to an inbox, and the inbox itself is usually protected by a password.

This last example shows why factor categories can be nested. An email account may use two factors. When it delivers a login link to another service, that service effectively inherits the assurance of the email session. If the email account is protected only by a password, the login link is weak. Designers should document the assumed strength of every external channel rather than assuming it is strong.

One more distinction helps. A factor can be something the claimant knows, has, or is, but the verifier only ever observes a digital representation. A password becomes a hash comparison. A key becomes a signature. A fingerprint becomes a template match result. The verifier trusts the representation, so the security of the representation matters as much as the underlying factor. Protecting that representation is a recurring theme in this chapter.

## 2. Architecture and Technical Internals

Factor selection is a design decision that connects user experience to assurance. The following diagram shows how a verifier combines factors from different categories.

```mermaid
flowchart TD
  C["Claimant"] --> K["Knowledge factor password"]
  C --> P["Possession factor security key"]
  C --> B["Biometric factor fingerprint"]
  K --> V["Policy engine counts distinct categories"]
  P --> V
  B --> V
  V --> AAL{"Two categories present"}
  AAL -->|Yes| G["Grant with higher assurance"]
  AAL -->|No| D["Deny or request another factor"]
```

The claimant presents one or more factors. The policy engine counts distinct categories, not the raw number of proofs. If at least two categories are present, the system grants access at a higher assurance level. If not, the system denies access or asks for an additional factor.

Knowledge factors are implemented as verifiers stored on the server. The server never stores the plaintext value. For passwords, the verifier is a slow salted hash produced by Argon2id or a similar function. That mechanism is explained in [[Password-Hashing]]. Knowledge factors can also be derived values, such as a one-time code generated from a shared seed. Time-based one-time passwords (TOTP) fall into this group when delivered by an app, because the app holds a secret and produces a code. The code itself is a knowledge value, but the seed lives on a device.

Possession factors are implemented in several ways. A hardware security key holds a private key that never leaves the device. The server stores the matching public key. Authentication uses a challenge-response protocol: the server sends a random challenge, and the key signs it. This design resists phishing because the signature is bound to the legitimate origin. A smartphone app that receives a push notification is another possession factor. The server sends a prompt to a registered device and waits for an approval. An SMS code is technically a possession factor because the phone receives it, but the channel is weak. Mobile messaging standards have known interception and SIM-swap risks, which is why NIST SP 800-63B-4 restricts SMS as an authenticator in higher assurance levels.

Biometric factors require local matching on the client device. The browser or operating system compares the scanned characteristic with a template stored in secure hardware. The server receives only a signed assertion that a match occurred. This design keeps biometric data off the server. It matters because biometric data is sensitive and irrevocable. WebAuthn, described in [[WebAuthn]], follows exactly this pattern.

The verifier must track which factors are bound to an account and whether they are active. A typical factor record holds a factor type, a reference to the device or credential, an enrollment timestamp, and a last-used timestamp. Binding a new factor is a sensitive operation that should require an existing authenticated session and a fresh check of one factor. This rule prevents an attacker who has a stolen session from registering their own device.

Authenticator assurance levels give a formal scale. AAL1 requires one factor and allows a wide range of authenticators. AAL2 requires two factors, with at least one protected by approved cryptography against replay. AAL3 requires a hardware-backed authenticator that is verifier impersonation resistant. These definitions come from NIST SP 800-63B-4 and are useful when documenting requirements.

> [!important]+ Factor independence
>
> Two proofs from the same category do not create multi-factor authentication. A password plus a security question is two knowledge factors. A phone SMS code plus a phone push approval is one possession factor used twice. Independent categories are the whole point.

## 3. Security Analysis

Each factor category has a distinct threat profile. Understanding the profile helps you choose the right control.

Knowledge factors face guessing, phishing, reuse, and theft from databases. Guessing is limited by rate limits and password policy. Phishing is difficult to stop with a password alone, because a fake site can collect the exact secret. Reuse is addressed by breach checking and by requiring unique passwords. Database theft is addressed by slow salted hashing. None of these controls makes a password phishing-resistant, which is why high-value accounts should add a second category.

Possession factors face theft, cloning, relay, and social engineering. A stolen phone may contain the OTP app and the email client. An attacker who convinces a mobile carrier to port the victim's number can receive SMS codes. A real-time reverse-proxy phishing site can relay an OTP code from the victim to the real site before the code expires. Hardware security keys with origin binding resist this relay attack because the signature includes the legitimate domain. Cheap possession methods such as SMS should be treated as weaker than hardware keys.

Biometric factors face presentation attacks and template theft. A presentation attack uses a photo, a mask, or a synthetic sample to fool the sensor. Modern systems use liveness detection, which checks for signs of a live person. Template theft is mitigated by storing templates only in device secure hardware and by never transmitting them to the server. Because biometrics cannot be reset, a design that stores raw templates centrally creates a permanent risk.

The greatest practical weakness is often the binding stage. If an attacker can register a new factor, every other factor becomes irrelevant. Registration must occur only after a strong authenticated session, and it should require re-entry of an existing factor. Recovery paths are equivalent to binding and need the same protection. [[Account-Recovery-and-Password-Reset]] develops this point.

Detection signals include a new factor registration from an unfamiliar device, repeated failed factor attempts, and a factor used from an unusual location. Log these events without logging secret values. Alert on any successful registration followed quickly by a password change and a session from a new region, since that pattern suggests takeover.

A comparison of common factors is useful when choosing a design:

| Factor | Category | Phishing resistance | Main weakness | Typical use |
|---|---|---|---|---|
| Password | Know | Low | Reuse and phishing | Baseline login |
| TOTP app | Have plus know | Medium | Seed theft and relay | Second step |
| SMS code | Have | Low | SIM swap and interception | Legacy second step |
| Push approval | Have | Medium | Prompt bombing | Consumer MFA |
| Hardware key | Have | High | Cost and loss | High assurance |
| Fingerprint | Are | High with origin binding | Irrevocable template | Device unlock |

The relay attack deserves a concrete description because it surprises many students. An attacker hosts a fake login page that looks like the real site. When the victim enters a password, the fake page forwards it to the real site in real time. The real site sends an OTP to the victim's phone. The victim types the OTP into the fake page, which forwards it to the real site before the code expires. The attacker receives a valid session. Notice that the attacker never broke either factor. They rode the victim's session through both. Origin-bound authenticators stop this because the signature is computed over the real domain name and cannot be replayed at the fake domain.

Prompt bombing is a related attack against push approval systems. The attacker repeatedly triggers login prompts on the victim's device until the victim approves one to stop the noise. Defenses include number matching, where the victim must type a number shown on the login screen, and limits on prompt frequency. Both reduce accidental approvals.

Limitations matter. MFA improves resistance to password compromise but does not fix authorization bugs, insecure sessions, or a broken reset flow. A strong second factor cannot protect an application that issues session cookies before verifying it. MFA also adds user friction and recovery complexity. Design the recovery path first, then the login path.

## 4. Practical Implementation

This section shows how to model factors in two frameworks. The examples use dummy data and localhost only. They call trusted libraries and never implement cryptographic primitives.

### Django

Django supports custom authentication backends. A backend can check a password and then verify a second factor before returning a user. A minimal pattern uses a dedicated model for factor records.

```python
# models.py — local lab example
from django.db import models
from django.contrib.auth import get_user_model

class Factor(models.Model):
    user = models.ForeignKey(get_user_model(), on_delete=models.CASCADE)
    kind = models.CharField(max_length=16)  # "totp" or "webauthn"
    label = models.CharField(max_length=64)
    active = models.BooleanField(default=True)
    created_at = models.DateTimeField(auto_now_add=True)
```

This model stores the factor type and a label. It does not store a raw secret in this simplified example. A real TOTP factor stores an encrypted seed, and a WebAuthn factor stores a public key and credential identifier. Dependencies are Django and its ORM. Expected input is an authenticated user and a factor type. Expected output is a saved row. A common error is allowing factor creation from an unauthenticated endpoint. Protect the view with `login_required` and require a fresh password check before binding.

The login flow checks the password first and then asks for the second factor:

```python
# views.py — local lab example
from django.contrib.auth import authenticate
from django_otp.plugins.otp_totp.models import TOTPDevice
from django.http import JsonResponse

def demo_login(request):
    user = authenticate(
        request,
        username=request.POST.get("username", ""),
        password=request.POST.get("password", "")
    )
    if user is None:
        return JsonResponse({"detail": "Invalid credentials"}, status=401)
    device = TOTPDevice.objects.filter(user=user, confirmed=True).first()
    if device is None:
        return JsonResponse({"detail": "Invalid credentials"}, status=401)
    request.session["pending_user"] = user.pk
    request.session["pending_device"] = device.pk
    return JsonResponse({"detail": "second factor required"})
```

The code uses the `django-otp` package for TOTP. It stores a pending user in the session rather than issuing a full login until the second factor succeeds. This prevents a partial login from granting access. Dependencies are installed with `pip install django-otp`. Expected input is a POST with username and password. Expected output is a challenge response. A common error is calling `login()` before the second factor is verified. Verify locally with `curl -i -X POST http://127.0.0.1:8000/login -d "username=demo&password=lab-only"`.

### Express.js

In Express, factor state is held in the session and verified with a library such as `otplib` for TOTP or `@simplewebauthn/server` for security keys.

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

app.post("/login", async (req, res) => {
  const { username, password } = req.body;
  const user = await findLocalUser(username);
  const ok = user ? await verifyPassword(user.hash, password) : false;
  if (!ok) return res.status(401).json({ detail: "Invalid credentials" });
  req.session.pendingUserId = user.id;
  req.session.factorStage = "totp";
  res.json({ detail: "second factor required" });
});

app.post("/verify-totp", (req, res) => {
  const secret = req.session.totpSecret; // loaded from encrypted storage
  const ok = secret ? authenticator.check(req.body.code, secret) : false;
  if (!ok) return res.status(401).json({ detail: "Invalid code" });
  req.session.regenerate(() => {
    req.session.userId = req.session.pendingUserId;
    delete req.session.pendingUserId;
    delete req.session.factorStage;
    res.json({ detail: "ok" });
  });
});
```

The first endpoint verifies the password and sets a pending state. The second endpoint checks the TOTP code with `otplib`, then regenerates the session identifier before granting access. Regeneration prevents session fixation at the moment of privilege increase. Dependencies are installed with `npm install express express-session otplib`. `secure: false` is for local HTTP only. Expected input is JSON. Expected output is a challenge or a success body. A common error is reusing the same code window without replay protection; `otplib` handles the time window but the application should still reject a code already used for that user.

> [!note]+ Dummy secrets
>
> All secrets in these examples are placeholders. Generate real secrets with the library and store them encrypted. Never commit a seed or a session secret to source control.

## 5. Advanced Topics

Enterprise deployments treat factor choice as policy. Conditional access rules select the required factor based on risk. An employee on a managed device in the corporate network may use one factor. The same employee on a personal device in a new country must use a phishing-resistant hardware key. This approach improves usability without lowering the ceiling.

Step-up authentication applies the same idea inside a session. A user may browse with one factor but must present a second factor before transferring money or changing an email address. The session carries an assurance marker that records how it was authenticated. Sensitive endpoints require a higher marker. This pattern is described in the OWASP Authentication Cheat Sheet and fits naturally with token claims discussed in [[JWT-Claims]].

Recovery of factors is harder than recovery of passwords. A lost hardware key cannot be reissued by email alone without creating a takeover path. Strong systems allow the user to register multiple factors up front, so losing one does not lock them out. They also use a trusted device or an in-person identity check for the last-resort path. [[Recovery-Mechanisms]] covers this in depth.

Phishing resistance is the frontier of factor design. A key insight from the FIDO alliance is that binding the credential to the origin defeats the classic fake-login page. A site that looks identical but lives at a different domain cannot obtain a signature that the real site accepts. This is why standards work has moved toward passkeys and WebAuthn. [[Origin-Binding-and-Phishing-Resistance]] explains the mechanism.

Research continues on behavioral and continuous factors. Keystroke dynamics and mouse movement can add signals, but accuracy varies and false positives harm usability. Privacy rules also apply because behavior is personal data. Treat these as experimental additions rather than core controls.

> [!warning]+ Do not store biometric templates centrally
>
> A central biometric database creates a permanent breach liability. Keep templates in device secure hardware and send only signed assertions to the server. This is the design used by WebAuthn.

## Summary

Authentication factors fall into three independent categories: something you know, something you have, and something you are. Multi-factor authentication requires two different categories. Each category has a distinct threat profile, and factor binding plus recovery are the most commonly attacked stages. Hardware keys with origin binding give the strongest phishing resistance. The next note builds on this with [[Multi-Factor-Authentication]].

## References

- [NIST SP 800-63B-4: Authentication and Authenticator Management](https://pages.nist.gov/800-63-4/sp800-63b.html) — National Institute of Standards and Technology, final July 2025. Accessed 2026-11-26.
- [OWASP Multifactor Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [RFC 6238: TOTP](https://www.rfc-editor.org/rfc/rfc6238) — IETF. Accessed 2026-11-26.
- [WebAuthn Level 2](https://www.w3.org/TR/webauthn-2/) — W3C. Accessed 2026-11-26.
- [django-otp Documentation](https://django-otp.readthedocs.io/en/latest/) — django-otp project. Accessed 2026-11-26.
- [otplib Documentation](https://github.com/yeahoffline/otplib) — otplib project. Accessed 2026-11-26.
