---
title: Insecure Password Reset
aliases:
  - Password Reset Vulnerabilities
  - Weak Account Recovery
tags:
  - web-security
  - authentication
  - account-recovery
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Insecure Password Reset

> [!info]+ Key idea
>
> A password reset flow is a second way to authenticate. If its token is guessable, reusable, not bound to one account, or sent to an address the attacker controls, it becomes a back door. Treat reset tokens as short-lived, single-use secrets and keep old sessions invalid.

## 1. Definition and purpose

Password reset lets a user who forgot their password regain access. The application sends a secret token to a channel the user controls, usually email or short message service (SMS). The user submits the token and chooses a new password.

An insecure password reset flow fails to protect that secret or fails to bind it to the right account. The attacker then resets the password without owning the email account or answering the security check.

> [!note]+ A second authentication path
>
>Reset bypasses the password. That means it needs the same care as login. Many teams harden login and forget recovery, which is why recovery is a frequent finding. See `Authentication-Security/Account-Recovery-and-Password-Reset.md` in this vault.

### Why it matters

A reset flaw gives account takeover without any password guessing. It may also persist: an attacker who changes the password can keep the account by changing the recovery address. This makes reset flaws high impact even when they are simple to fix.

## 2. Fundamentals: the reset contract

A safe reset flow makes five promises.

1. The token is random and unguessable.
2. The token is bound to one account and one request.
3. The token is short-lived.
4. The token works once, then expires.
5. After the password changes, all existing sessions are invalidated.

Each promise maps to a control. A token with 128 bits of randomness resists guessing. A record in the database binds the token hash to a user and a creation time. A check on use enforces expiry and single use. A session-wide delete after the change ends any attacker session that may already exist.

```mermaid
flowchart TD
  A["User requests reset"] --> B["Generate 128-bit random token"]
  B --> C["Store token hash with user and expiry"]
  C --> D["Send token by email"]
  D --> E["User submits token and new password"]
  E --> F{"Token valid and unused?"}
  F -->|No| G["Reject generically"]
  F -->|Yes| H["Mark token used"]
  H --> I["Hash new password"]
  I --> J["Invalidate all sessions"]
  J --> K["Confirm success"]
```

The diagram shows that invalidation happens after the password change. Skipping that last step is a common mistake that leaves stolen sessions alive.

## 3. Technical internals: token design

### Randomness and length

Use a cryptographically secure random generator. At least 128 bits of entropy is a good baseline. A token made from a timestamp, a user identifier, or a simple counter is predictable. A token derived from a hash of the email address is also predictable because the input is public.

### Storage

Store a hash of the token, not the token itself. If the database leaks, the attacker cannot use the stored values. This mirrors password storage, but the token is high entropy so a fast hash such as SHA-256 is acceptable for lookup.

### Binding

Record which account the token belongs to and when it was created. When the token is submitted, look up the record and confirm the account. Do not accept a token that is valid for any account in the system.

### Expiry

A typical lifetime is 15 to 60 minutes. Longer windows increase the chance that a token is found in an inbox or a log and reused. State the expiry to the user in the email.

### Single use

Mark the token as used inside the same transaction that changes the password. A race between two simultaneous uses can otherwise let the token work twice. Database transactions and unique constraints prevent this.

### Transport

Send the token in a link over HTTPS. The landing page should submit the token in a `POST` body, not expose it in a referrer header to third-party assets. Avoid putting the token in a URL fragment that scripts can read.

## 4. Root cause and affected components

The root cause is treating recovery as a convenience feature rather than an authentication boundary. Predictable tokens, missing binding, missing expiry, and leftover sessions all come from that mindset.

Affected components:

- Reset request handler: reveals whether an email is registered. See [[Account-Enumeration]].
- Token generator: uses weak randomness or a fixed format.
- Token store: keeps plain tokens, or fails to bind them to a user.
- Reset confirmation handler: does not check expiry or single use.
- Password change handler: does not invalidate existing sessions.
- Email delivery: delayed or misdirected, extending the exposure window.
- Security question flow: uses answers that are easy to research.

Security questions deserve special mention. A question such as "mother's maiden name" has answers that are often public or guessable. Modern guidance treats self-selected security answers as weak authenticators.

## 5. Prerequisites and impact

The attacker needs a way to obtain or predict a token. That may be through a weak generator, access to the victim's email, a token leaked in a log or referrer, or a security question they can answer. They also need the victim's email address, which is often easy to find.

Impact is account takeover. After the reset, the attacker controls the account and can change recovery details to keep it. For administrative accounts, this can mean full application compromise.

## 6. Request and response flow

Illustrative vulnerable token from a lab:

```text
reset_token = md5("alice@example.test" + "2026-11-26")
```

This is predictable because both inputs are guessable. An illustrative secure token:

```text
reset_token = secrets.token_urlsafe(32)
```

This produces about 256 bits from a secure source. These values are illustrative, not captured output.

Illustrative reset submission:

```http
POST /reset/confirm HTTP/1.1
Host: 127.0.0.1:8000
Content-Type: application/x-www-form-urlencoded

token=random-looking-value&new_password=a-long-unique-passphrase
```

The server must look up the token, confirm it is unused and unexpired, confirm the account, hash the new password, mark the token used, and delete all sessions for that user.

## 7. Detection

Testing in an authorized lab:

1. Request two resets and compare the tokens. They must be unrelated.
2. Inspect the token length and character set. Confirm high entropy.
3. Try the same token twice. The second attempt must fail.
4. Wait past the expiry and try again. It must fail.
5. Change the account identifier in the request while keeping the token. It must fail.
6. After a successful reset, replay an old session cookie. It must be rejected.
7. Request a reset for an unknown email and compare the response with a known email. They must match.

Illustrive Python check of token properties:

```python
# Illustrative only. Local lab.
import requests, re
body = {"email": "labuser@example.test"}
requests.post("http://127.0.0.1:8000/reset/request", data=body)
# Read the token from the lab mail capture, then test it twice.
first = requests.post("http://127.0.0.1:8000/reset/confirm",
                      data={"token": TOKEN, "new_password": "new-long-passphrase"})
second = requests.post("http://127.0.0.1:8000/reset/confirm",
                       data={"token": TOKEN, "new_password": "another-passphrase"})
print(first.status_code, second.status_code)
```

A secure flow returns success then failure. Replace `TOKEN` with a value from the lab mail tool. Never capture real user tokens.

## 8. Prevention and mitigation

### Prevention

- Generate tokens with a secure random source of at least 128 bits.
- Store only a hash of the token with user identifier and expiry.
- Enforce short expiry and single use in one transaction.
- Bind the token to one account and one request.
- Keep responses uniform to avoid enumeration.
- Invalidate all sessions after the password changes.
- Send notifications to the user when a reset is requested and completed.
- Avoid weak security questions; prefer email or authenticator-based recovery.
- Rate limit reset requests to prevent email flooding and abuse.

### Mitigation

On discovery, invalidate all outstanding reset tokens, reset affected passwords, invalidate sessions, and notify users. Review logs for reset requests that came from unexpected sources.

## 9. Practical implementation

### Vulnerable Django reset flow

```python
# VULNERABLE - lab demonstration only.
import hashlib, datetime
from django.http import HttpResponse

def request_reset(request):
    email = request.POST["email"]
    token = hashlib.md5((email + "secret").encode()).hexdigest()
    save_token(email, token)
    send_mail(email, token)
    return HttpResponse("Sent")

def confirm_reset(request):
    token = request.POST["token"]
    email = find_email_for_token(token)      # not bound to one request
    if email:
        set_password(email, request.POST["password"])
        return HttpResponse("Changed")
    return HttpResponse("Bad token")
```

Flaws: the token is derived from public data with a fixed secret, no expiry is checked, the token can be reused, and sessions are not invalidated.

### Corrected Django reset flow

```python
# CORRECTED - random, hashed, bound, short-lived, single-use.
import secrets, hashlib
from django.contrib.auth import get_user_model
from django.contrib.auth.hashers import make_password
from django.utils import timezone
from django.db import transaction
from datetime import timedelta

User = get_user_model()

def request_reset(request):
    email = request.POST.get("email", "")
    user = User.objects.filter(email__iexact=email).first()
    if user:
        token = secrets.token_urlsafe(32)
        ResetToken.objects.create(
            user=user,
            token_hash=hashlib.sha256(token.encode()).hexdigest(),
            expires_at=timezone.now() + timedelta(minutes=30),
        )
        send_reset_mail(user.email, token)
    return HttpResponse("If registered, a link is on its way")

@transaction.atomic
def confirm_reset(request):
    token = request.POST.get("token", "")
    digest = hashlib.sha256(token.encode()).hexdigest()
    record = ResetToken.objects.select_for_update().get(
        token_hash=digest, used=False, expires_at__gt=timezone.now()
    )
    record.used = True
    record.save(update_fields=["used"])
    record.user.password = make_password(request.POST["password"])
    record.user.save(update_fields=["password"])
    delete_all_sessions(record.user)
    return HttpResponse("Password changed")
```

Key changes: `secrets.token_urlsafe` produces a strong token, only its hash is stored, the query enforces expiry and single use, `select_for_update` prevents a race, and all sessions are deleted. `send_reset_mail` should queue delivery asynchronously so timing does not reveal account existence.

### Vulnerable Express.js token generator

```javascript
// VULNERABLE - lab demonstration only.
const token = Date.now().toString(36) + user.email.slice(0, 3);
```

### Corrected Express.js token generator

```javascript
// CORRECTED - secure token with hashed storage.
const crypto = require("crypto");
const token = crypto.randomBytes(32).toString("base64url");
const hash = crypto.createHash("sha256").update(token).digest("hex");
await db.resetTokens.create({ userId: user.id, hash, expiresAt, used: false });
```

`randomBytes(32)` gives 256 bits from the secure random source. The plain token is sent by email; only the hash is stored. Expiry and single use are enforced on confirmation, and sessions are revoked after the password change.

## 10. Testing method

1. Run the lab app with a local mail capture tool. Use dummy accounts only.
2. Request two reset links and compare tokens.
3. Submit the first token twice and confirm the second attempt fails.
4. Edit the stored expiry in the lab database to a past time and confirm rejection.
5. Complete a reset and replay the old session cookie.
6. Request a reset for an unknown address and compare the response.

Illustrative command to inspect a captured token:

```bash
grep -o 'token=[A-Za-z0-9_-]*' lab-mail-capture.txt | head -n 2
```

This extracts token values from a lab mail capture file for comparison. It does not target a real system.

## 11. Advanced considerations

High-value accounts deserve extra recovery steps. A step-up check might require a second factor, a delay before the new password works, and a notification to all registered devices. Some systems require two of three recovery channels before allowing a reset.

Rate limiting reset requests prevents email flooding. An attacker can use reset emails to harass a victim, so cap requests per address and per IP. Keep the user experience reasonable by using a longer window.

Token storage in a shared cache such as Redis works well because tokens expire naturally. Ensure that cache keys include a user identifier to avoid collisions. Never log the plain token in application logs.

> [!important]+ Key takeaway
>
>Reset is a login by another name. Make the token random, bound, short-lived, and single use. Keep responses uniform, invalidate sessions after the change, and notify the user. Recovery is often the weakest authentication path, so test it as carefully as login.

## 12. Summary

Insecure password reset lets an attacker take over an account through the recovery flow. Flaws include weak tokens, missing expiry, missing binding, reuse, enumeration, and stale sessions. The root cause is treating recovery as a convenience rather than an authentication boundary. Defences are strong tokens, hashed storage, short expiry, single use, uniform responses, session invalidation, and notifications. Test in a local lab with captured dummy mail.

## Background and evolution

Password reset has been a recurring source of account takeover since the early web. The first implementations often used a token derived from the email address or a timestamp. These were easy to predict. Later systems used random tokens but stored them without expiry or reused them indefinitely. Each generation of fixes addressed the previous generation's mistake.

The modern design treats a reset as a second authentication path. The token is a bearer credential, so it needs the same protection as a session identifier. It is random, bound to one account, short-lived, and single use. The reset also ends all existing sessions, because an attacker may already be inside the account.

Recovery channels have also evolved. Security questions were once standard, but answers are often public or guessable. Current guidance prefers an email or an authenticator-based proof. High-value accounts may require two channels and a delay before the change takes effect.

## Worked example in a local lab

A lab application builds a reset token as a hash of the email plus a fixed string. A student requests two resets and sees that the tokens are related. After switching to a secure random generator and storing only a hash, the tokens are unrelated and the stored values cannot be used directly.

The student then tests reuse and expiry. Submitting the same token twice succeeds twice in the vulnerable version and only once in the fixed version. Editing the stored expiry to a past value causes rejection. Finally the student replays an old session cookie after the password change and confirms it is rejected.

Illustrative token properties check:

```python
# Illustrative only. Lab values.
import secrets, hashlib
a = secrets.token_urlsafe(32)
b = secrets.token_urlsafe(32)
print(len(a), a != b, hashlib.sha256(a.encode()).hexdigest()[:8])
```

The tokens are long and unrelated. Only the hash is stored in a real system.

## Recovery channel design

Email is the most common recovery channel. It is convenient but depends on the security of the mailbox. An attacker who controls the victim's email can reset many other accounts. This is why a password reset from an email link should notify the user and why high-value systems add a second factor.

SMS codes avoid mailbox dependence but introduce SIM swapping risk. An attacker who convinces a carrier to move the number receives the codes. Authenticator applications and security keys are stronger because no carrier is involved. Passkeys remove the shared secret entirely.

A delay before a recovery change takes effect helps. If an attacker changes the recovery address, wait before allowing it to be used and notify the old address. This gives the real user a chance to react. Reference `Authentication-Security/Account-Recovery-and-Password-Reset.md` in this vault for the full design.

## Comparison with related flows

| Flow | Secret | Lifetime | Main risk |
|---|---|---|---|
| Login | Password | Until changed | Guessing and reuse |
| Reset | Random token | Minutes | Prediction and replay |
| Email verification | Random token | Hours | Abuse and enumeration |
| Remember-me | Persistent token | Days or weeks | Theft and stale access |

The table shows that all four flows carry a secret. Each needs randomness, binding, expiry, and revocation. A weakness in any one of them becomes an authentication bypass.

## Common mistakes and misconceptions

- Using a token derived from public data such as an email address.
- Storing the plain token in the database.
- Allowing a token to work more than once.
- Omitting expiry or setting it to several days.
- Accepting a token for any account rather than the one it was issued for.
- Leaving old sessions active after the password changes.
- Revealing whether an email address is registered through the reset response.
- Waiting for mail delivery only when an account exists, creating a timing leak.

## Defence in depth checklist

1. Generate tokens with a secure random source of at least 128 bits.
2. Store only a hash with user, expiry, and used state.
3. Enforce single use inside a transaction.
4. Keep the lifetime between 15 and 60 minutes.
5. Return a uniform response for known and unknown addresses.
6. Invalidate all sessions after the password changes.
7. Notify the user on request and completion.
8. Test reuse, expiry, binding, and session invalidation in the lab.

## Deployment and operational notes

Queue reset email asynchronously so a timing difference does not reveal account existence. The response shown in the browser must be identical whether or not the address is registered. The mailbox is private to the owner, so a real email in one case does not leak to the attacker.

High-value accounts deserve extra steps. Require a second channel, add a delay before the new password works, and notify all registered devices. A single email link may be enough for a low-value account but not for an administrative one.

After a reset, invalidate every existing session. An attacker who already has a session would otherwise keep access after the password changes. This step is simple and frequently forgotten.

## Trade-offs and residual risk

Security questions are convenient but weak. Answers are often public or guessable. Prefer an email or authenticator-based proof. If questions must be kept, treat them as a low-assurance factor and add another check.

Short token lifetimes reduce exposure but increase the chance a legitimate user misses the window. Fifteen to sixty minutes is typical. Offer a clear resend control with its own rate limit.

## Review checklist

1. Use secure random tokens and store only hashes.
2. Bind the token to one account and one request.
3. Enforce expiry and single use in a transaction.
4. Keep responses uniform.
5. Invalidate all sessions after the change.
6. Notify the user on request and completion.
7. Test reuse, expiry, binding, and session invalidation.

## References

- [OWASP Forgot Password Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Django Password Management documentation](https://docs.djangoproject.com/en/5.2/topics/auth/passwords/) — Django Software Foundation. 2025. Accessed 2026-11-26.
- [Node.js crypto documentation](https://nodejs.org/api/crypto.html) — Node.js project. Accessed 2026-11-26.
- [Python secrets module documentation](https://docs.python.org/3/library/secrets.html) — Python Software Foundation. Accessed 2026-11-26.
- [NIST Special Publication 800-63B](https://pages.nist.gov/800-63-3/sp800-63b.html) — National Institute of Standards and Technology. Accessed 2026-11-26.
- [OWASP Top 10 2025: A07 Authentication Failures](https://owasp.org/Top10/2025/A07_2025-Authentication_Failures/) — OWASP. 2025. Accessed 2026-11-26.
