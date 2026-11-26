---
title: Password Policies
aliases:
  - Password Policy
  - Password Strength Rules
tags:
  - web-security
  - authentication
  - passwords
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Password Policies

> [!info]+ Key idea
>
> A password policy shapes which secrets users may choose. Current guidance favors long passwords, screening against known breached values, and no arbitrary character rules or scheduled rotation.

> [!important]+ Standards note
>
> NIST SP 800-63B-4 is the current guideline, released as final in July 2025. It discourages composition rules and periodic rotation and favors length plus breached-password screening. This replaced the older guidance that many tutorials still quote.

## 1. Fundamentals

A password policy is a set of rules that governs password creation and change. The rules can include minimum length, maximum length, character requirements, breach checks, and rotation schedules. The goal is to raise the difficulty of guessing while keeping passwords usable. A good policy improves the input to the hash; a bad policy pushes users toward predictable choices.

Password policy changed substantially in the last decade. Older guidance required a mix of uppercase letters, lowercase letters, digits, and symbols, with forced changes every 90 days. Research showed that these rules produce predictable behavior. Users choose `Summer2026!` in summer and increment the digit each quarter. Attackers encode these patterns in cracking dictionaries. NIST SP 800-63B-4 and the OWASP Authentication Cheat Sheet now recommend length and breach screening instead.

Length is the most useful single measure. Each additional character multiplies the search space. A password of 16 random characters is far stronger than a short password with symbols. A passphrase of several uncommon words can be both long and memorable. Minimum length should be at least 12 characters, and longer is better. Maximum length should be generous, at least 64 characters, so passphrases and password managers work.

Breach screening checks a proposed password against known leaked values. If the value appears in a large corpus of real breaches, the application rejects it. This is far more effective than symbol rules because it targets the passwords attackers try first. The check can use a local list or a privacy-preserving online service. [[Password-Based-Authentication]] mentions the k-anonymity model used by the Pwned Passwords service.

Rotation policy deserves special attention. Periodic forced changes were once standard. Current guidance says to change a password only when there is evidence of compromise or when the user requests it. Forced rotation leads to small, predictable changes that attackers anticipate. Incident response may still force a reset after a breach; that is different from a calendar rule.

Composition rules have similar problems. Requiring an uppercase letter, a digit, and a symbol does not add much entropy because users follow the same pattern. It also excludes memorable passphrases that contain only lowercase words. A better rule is to measure length and check against a breach list.

Password policy is only one control. A strong policy cannot compensate for weak hashing, missing rate limits, or a broken reset flow. It works together with [[Password-Hashing]], [[Account-Lockout-and-Rate-Limiting]], and [[Multi-Factor-Authentication]].

## 2. Architecture and Technical Internals

A policy check happens at password creation and change. The following diagram shows the flow.

```mermaid
flowchart TD
  A["New password submitted"] --> B["Check length limits"]
  B --> C{"Within limits"}
  C -->|No| D["Return specific error"]
  C -->|Yes| E["Check breach list"]
  E --> F{"Found in breach corpus"}
  F -->|Yes| G["Reject with guidance"]
  F -->|No| H["Hash with current KDF"]
  H --> I["Store encoded verifier"]
```

The application validates length first, then checks the breach list, then hashes. Each rejection returns a clear message that helps the user choose a better value. The error must not reveal whether an account exists, because creation flows are often public. For password change, the error can be specific because the user is authenticated.

Length limits have two sides. A minimum prevents trivial values. A maximum protects the KDF from extremely long inputs that could be used to waste memory. Set the minimum to at least 12 characters and the maximum to at least 64. If the system uses bcrypt, the 72-byte boundary requires either a lower maximum or a documented pre-hashing pattern. [[bcrypt-and-scrypt-and-PBKDF2]] explains the limit.

Breach checking can be local or remote. A local list requires storage and regular updates. A remote k-anonymity service receives only the first few characters of a hash of the password and returns matching suffixes. The full password never leaves the server. The trade-off is a network dependency and a small leak of hashed prefix data. Cache results where possible and handle service failure deliberately: decide in advance whether creation proceeds or fails.

Unicode and normalization matter. A user may type a password with accented characters on different keyboards. Normalize consistently before hashing, or the same apparent password may produce different verifiers. Many systems restrict passwords to ASCII to avoid the issue, but that reduces the space and harms users whose scripts are not Latin. If Unicode is allowed, apply a documented normalization form at both creation and verification.

Policy state must be centralized. A rule spread across a frontend validator, an API validator, and a database constraint will drift. Implement the policy in one server-side module and call it from every path that changes a password: registration, reset, administrative change, and self-service change. A frontend check is useful for feedback but must not be the only check.

Django provides password validators through `AUTH_PASSWORD_VALIDATORS`. A custom validator can call a breach service. Express applications typically implement a validation function in a shared module and call it from all routes. Both patterns keep the rule in one place.

> [!important]+ Do not block paste
>
> Blocking paste into password fields prevents password managers from working and pushes users toward shorter, reusable values. Support paste and standard autofill. This is a usability rule with a direct security benefit.

## 3. Security Analysis

The main threat is weak password choice. Users pick short values, dictionary words, and patterns. Breach screening addresses this directly. Length rules add a baseline. Composition rules are less useful because users follow predictable transformations.

Password reuse is a related threat. A user who reuses a breached password on a new site gives attackers an easy login. Breach screening catches known values, but a password that has not appeared in a corpus may still be reused. MFA reduces the impact of reuse. Rate limiting slows the resulting login attempts.

Predictable rotation is a policy-induced weakness. When users know a password must change every 90 days, they choose a base value and a pattern. Attackers include such patterns in dictionaries. Removing scheduled rotation removes the incentive. Rotate after a confirmed breach instead.

Enumeration through policy is possible in some designs. If a password-change endpoint reveals whether an account exists before checking the current password, an attacker can probe accounts. Authenticate first, then apply policy. For public registration, keep error messages generic enough not to disclose account existence if that is a requirement.

Availability is a concern when using a remote breach service. If the service is down and the application fails closed, users cannot register. If it fails open, weak passwords may be accepted during the outage. Decide explicitly. A local cached list avoids the dependency and is preferred for high availability.

Denial of service is possible if a breach check is expensive on the server. Apply rate limits to registration and change endpoints. Cap input length before computing any hash prefix. Cache repeated checks.

The table below compares policy approaches.

| Rule | Effect on guessing | Usability | Current guidance |
|---|---|---|---|
| Minimum length 12 or more | High | Medium | Recommended |
| Maximum length 64 or more | Neutral | High | Recommended |
| Composition rules | Low | Low | Discouraged |
| Scheduled rotation | Low | Low | Discouraged |
| Breach screening | High | Medium | Recommended |
| Password manager support | High | High | Recommended |

Detection comes from metrics. Track the distribution of password lengths at creation, the rejection rate for breached values, and the rate of password changes. A sudden drop in length after a policy change may indicate that users are circumventing the rule. Monitor support tickets about lockouts.

Impact analysis is clear. Weak passwords lead to account takeover through guessing and stuffing. A policy that pushes users toward predictable patterns increases the yield of a cracking run. A policy that supports long passphrases and managers improves resistance.

Limitations matter. Policy cannot force a user to keep a secret. It cannot stop phishing or a keylogger. It does not replace hashing, throttling, or MFA. Treat it as a way to improve the quality of the input to a strong storage system.

## 4. Practical Implementation

Examples use dummy values on localhost and call maintained libraries.

### Django

Django ships password validators that can be configured centrally.

```python
# settings.py — local lab policy
AUTH_PASSWORD_VALIDATORS = [
    {"NAME": "django.contrib.auth.password_validation.MinimumLengthValidator",
     "OPTIONS": {"min_length": 12}},
    {"NAME": "django.contrib.auth.password_validation.CommonPasswordValidator"},
    {"NAME": "django.contrib.auth.password_validation.NumericPasswordValidator"},
]
```

`MinimumLengthValidator` enforces length. `CommonPasswordValidator` compares against a bundled list of common values. `NumericPasswordValidator` rejects all-digit passwords. Dependencies are Django. Expected behavior is that `validate_password` rejects `password123` and accepts a long passphrase. A common error is adding composition rules through a custom validator without evidence of benefit. Verify locally with `python manage.py validate_password` style checks in a shell.

A custom validator can call a breach service using the k-anonymity model:

```python
# validators.py — local lab example
import hashlib
import requests
from django.core.exceptions import ValidationError

class BreachValidator:
    def validate(self, password, user=None):
        digest = hashlib.sha1(password.encode("utf-8")).hexdigest().upper()
        prefix, suffix = digest[:5], digest[5:]
        resp = requests.get(f"https://api.pwnedpasswords.com/range/{prefix}", timeout=2)
        for line in resp.text.splitlines():
            if line.split(":")[0] == suffix:
                raise ValidationError("This password appears in a known breach.")

    def get_help_text(self):
        return "Choose a password that has not appeared in a breach."
```

The code sends only the first five characters of a SHA-1 digest and compares returned suffixes locally. The full password never leaves the server. Dependencies are `requests` and network access to the public service. Expected output is a validation error for a breached value. A common error is sending the plaintext password to the service. Verify locally with a dummy value known to be common, and handle network failure explicitly.

### Express.js

A shared policy function keeps the rule in one place.

```javascript
// policy.js — local lab example
const MIN = 12;
const MAX = 64;

function checkPolicy(plain) {
  if (typeof plain !== "string") return "Password must be text.";
  if (plain.length < MIN) return `Use at least ${MIN} characters.`;
  if (plain.length > MAX) return `Use at most ${MAX} characters.`;
  if (/^\d+$/.test(plain)) return "Do not use only digits.";
  return null;
}
```

This function checks length and an all-digit rule. It returns an error string or null. Dependencies are none. Expected input is a candidate password from a local form. Expected output is null for a long passphrase. A common error is implementing this only in the browser, which an attacker can bypass. Verify locally with a small Node script.

Breach checking with k-anonymity can be added:

```javascript
// breach.js — local lab example
const crypto = require("crypto");

async function checkBreach(plain, fetchImpl = fetch) {
  const digest = crypto.createHash("sha1").update(plain).digest("hex").toUpperCase();
  const prefix = digest.slice(0, 5);
  const suffix = digest.slice(5);
  const res = await fetchImpl(`https://api.pwnedpasswords.com/range/${prefix}`);
  const text = await res.text();
  return text.split("\n").some(line => line.split(":")[0] === suffix);
}
```

This function sends a five-character hash prefix and checks returned suffixes. Dependencies are Node's built-in `crypto` and a fetch implementation. Expected output is a boolean. A common error is sending the full digest or, worse, the password. Verify locally with a dummy value and confirm the request URL contains only the prefix.

The vulnerable pattern is a short composition-only rule:

```javascript
// VULNERABLE — insufficient policy
function weakPolicy(p) {
  return p.length >= 8 && /[A-Z]/.test(p) && /\d/.test(p);
}
```

This accepts `Password1` and rejects a long lowercase passphrase. The secure functions above replace it.

## 5. Advanced Topics

Policy for enterprises often includes additional rules. Organizations may prohibit password reuse across the last several values. Implementing this requires storing verifiers of old passwords, which increases the data held. Use the same KDF for history entries and restrict access to them. NIST guidance discourages heavy reuse rules because they push users toward patterns, but a short history may be acceptable in regulated contexts.

Passphrases deserve promotion. A sequence of four or five uncommon words is long and memorable. A policy that allows 64 characters supports them. Screen passphrases too, because attackers have dictionaries of common phrases. A breach check handles this if the corpus includes phrase leaks.

Password managers change the policy calculus. When users generate random 20-character values, composition rules are irrelevant and breach checks almost never fire. Support managers by allowing paste and using standard form fields. Avoid scripts that clear the field on blur or block autofill.

Risk-based policy adapts requirements to context. An administrator account may require a longer password and MFA, while a low-value account requires only a baseline. Define tiers and map accounts to them. Document the tier assignment so it can be audited.

Research on password strength has been transformative. NIST analysis showed that length and breach screening predict resistance better than composition. The conclusion shaped SP 800-63B-4 and modern OWASP guidance. When an old article conflicts with current guidance, prefer the standard. [[Password-Based-Authentication]] discusses breach-checking mechanics further.

Policy enforcement must cover every path. Registration, password change, administrative reset, and recovery all set passwords. If even one path skips validation, an attacker can use it to install a weak value. Add an integration test that attempts a weak password through each path and asserts rejection. This is a common gap in real systems.

> [!note]+ Not executed
>
> The breach-check examples were not run during writing. The Pwned Passwords API format should be confirmed against current documentation before deployment. Handle network errors explicitly in production code.

## Design Decisions and Trade-offs

Password policy is a negotiation between resistance to guessing and human behavior. The strongest theoretical rule is useless if users route around it. The history of composition rules is the clearest example. A rule that required symbols produced `Password1!`, which is long enough in character count but highly predictable. Attackers adapted within a few years. A policy that instead requires 14 characters and screens against breaches produces better real-world outcomes even though it looks less strict on paper.

Length limits illustrate another trade-off. A very high maximum allows passphrases and manager-generated values but creates a denial of service risk if the KDF processes unbounded input. Cap the length at a value that supports normal use, such as 64 or 128 characters, and cap request bodies. A very low maximum, such as 20 characters, blocks password managers and should be avoided.

Breach screening has an operational trade-off. A remote service avoids maintaining a large corpus but adds a network dependency and a small privacy disclosure. A local list avoids the dependency but requires storage and update discipline. Choose based on the availability requirement. A high-traffic service often benefits from a local snapshot refreshed on a schedule.

Unicode support is a design decision with security consequences. Restricting to ASCII simplifies normalization but excludes many users. Allowing Unicode requires a documented normalization step at both creation and verification. Whichever choice is made, apply it consistently so the same typed password always produces the same verifier.

Finally, policy messages matter. A message that says only "invalid password" frustrates users and leads to support calls. A specific message such as "use at least 12 characters" helps them succeed. Provide guidance without revealing whether an account exists in public flows. Good messages improve compliance with the policy, which improves security.

## Practical Rules

- Require at least 12 characters and allow at least 64.
- Screen against breached passwords rather than composition rules.
- Do not force scheduled rotation; rotate after suspected compromise.
- Allow paste and password manager autofill.
- Enforce policy on every path that sets a password.
- Normalize Unicode consistently if it is allowed.
- Handle breach-service failure explicitly.
- Cap input length to prevent resource abuse.

A final rule is to review the policy every year. Guidance changes as research improves. A policy that was modern five years ago may now contain a discouraged rule. Record the date of the last review and the source that justified the settings.

Two more details help in practice. First, measure the effect of a policy change before and after rollout. Track rejection rates, support tickets, and the distribution of password lengths. A rule that generates a spike in lockouts or help requests may be too aggressive even if it looks strong on paper. Second, make the policy visible at the point of entry. Show the minimum length and offer a generate button. Users who understand the rule comply more often than users who discover it through trial and error.

Policy also interacts with localization. A system used in many languages must handle passwords containing non-Latin characters without changing their meaning. Apply a documented normalization form, test with representative inputs, and avoid trimming whitespace that might be intentional. A password that works in one locale and fails in another is both a usability failure and a security risk if users respond by choosing simpler values. Test the normalization rule across every supported locale before release.

## Summary

Password policy should favor length, breach screening, and manager support. Composition rules and scheduled rotation are discouraged by current guidance. Enforce the policy on every password-setting path and review it regularly. The next note covers [[Account-Lockout-and-Rate-Limiting]].

## References

- [NIST SP 800-63B-4: Authentication and Authenticator Management](https://pages.nist.gov/800-63-4/sp800-63b.html) — National Institute of Standards and Technology, final July 2025. Accessed 2026-11-26.
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Django Password Validation Documentation](https://docs.djangoproject.com/en/stable/topics/auth/passwords/#password-validation) — Django Software Foundation. Accessed 2026-11-26.
- [Have I Been Pwned API — Pwned Passwords](https://haveibeenpwned.com/API/v3#PwnedPasswords) — Troy Hunt. Accessed 2026-11-26.
- [NIST SP 800-63B Appendix A: Memorized Secret Verifiers](https://pages.nist.gov/800-63-4/sp800-63b.html) — National Institute of Standards and Technology. Accessed 2026-11-26.
