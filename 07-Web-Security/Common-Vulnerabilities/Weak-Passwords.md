---
title: Weak Passwords
aliases:
  - Weak Password Policy
  - Guessable Passwords
tags:
  - web-security
  - authentication
  - passwords
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Weak Passwords

> [!info]+ Key idea
>
> A weak password is one an attacker can guess or find in a leaked list faster than the defender can respond. Weak passwords remain common because humans reuse memorable secrets. The fix combines length, a breached-password check, slow hashing, and rate limiting.

## 1. Definition and purpose

A password is a secret string that a user supplies to prove identity. A weak password is short, predictable, or already known to attackers. Examples include `123456`, `password`, `qwerty`, a birthday, or a pet name. A password can be long and still be weak if it appears in a leaked credential list.

The purpose of a password policy is to raise the cost of guessing. A good policy makes each guess expensive for the attacker and cheap for the legitimate user. It does this through length, screening, and storage, not through confusing composition rules.

> [!note]+ Key term
>
>A credential stuffing list is a collection of username and password pairs leaked from other sites. Attackers reuse these pairs because many people use the same password everywhere. See [[Credential-Stuffing]].

### Why weak passwords persist

Humans have limited memory. A person may have dozens of accounts. Reusing one memorable password is easier than remembering dozens of unique ones. Attackers exploit this habit. They also use dictionaries (large lists of common words and variants) and rules that transform words, such as changing `a` to `@` or adding `123`.

## 2. How strength is measured

Password strength is measured in entropy (a measure of uncertainty, in bits). A password with 40 bits of entropy has about one trillion possible values. Each extra bit doubles the search space. Length contributes more than complexity for human-chosen passwords because people choose predictable patterns when forced to add symbols.

Modern guidance from the National Institute of Standards and Technology (NIST) Special Publication 800-63B changes older advice.

- Require a minimum length of at least eight characters, preferably more.
- Allow passwords up to at least 64 characters.
- Allow all printable characters, including spaces.
- Do not require composition rules such as one uppercase and one digit.
- Do not force periodic rotation unless there is evidence of compromise.
- Check new passwords against a list of known breached passwords.

Older rules forced complexity and regular changes. Research showed that users responded with predictable patterns, such as `Summer2026!` changing to `Autumn2026!`. The new approach screens against real leaked passwords instead.

### The offline guessing model

An attacker who steals a password database can guess offline. Offline guessing is limited only by hardware. This is why slow hashing matters. A fast hash such as SHA-256 allows billions of guesses per second on a graphics processing unit (GPU). A slow hash such as Argon2id with tuned memory settings slows each guess dramatically.

The number of guesses an attacker can try before success depends on three things:

1. The size of the candidate space, driven by password strength.
2. The cost per guess, driven by the hash function and its settings.
3. The time and budget the attacker is willing to spend.

A defender controls the second and third items. Hashing is covered in `04-Cryptography/` and in `Authentication-Security/Password-Hashing.md`.

```mermaid
flowchart TD
  A["User creates a password"] --> B["Length check"]
  B --> C["Breached password check"]
  C --> D{"In breach list?"}
  D -->|Yes| E["Reject and explain why"]
  D -->|No| F["Generate random salt"]
  F --> G["Hash with Argon2id"]
  G --> H["Store hash and salt"]
  H --> I["Attacker steals database"]
  I --> J["Offline guesses are slow"]
```

The diagram shows that the defender stops weak choices early and raises the cost of later guessing. The breached-password check removes known-bad passwords before storage. The salt ensures identical passwords produce different hashes.

## 3. Root cause and affected components

The root cause of weak passwords is that a human-chosen secret has low entropy and attackers share large lists of such secrets. The application inherits this weakness whenever it accepts any string without screening.

Affected components:

- Registration form: accepts a two-character password without complaint.
- Password change form: accepts a new password that differs from the old one only by one digit.
- Password storage layer: uses a fast general-purpose hash.
- Login endpoint: allows unlimited guesses.
- Support tools: let staff set a password to a fixed default such as `Welcome1`.

A default password is a special case of a weak password. If every new account starts with the same secret, an attacker who learns that secret can log in as any new user. Always force a change on first login or use a random one-time link.

## 4. Technical mechanism of common attacks

### Dictionary attack

The attacker tries words from a list, often sorted by popularity. A short list of the most common passwords cracks a surprising share of accounts because people pick the same secrets.

### Rule-based attack

The attacker applies transformations to a base word. Adding a capital letter, a digit, or a symbol barely increases real entropy because attackers guess those patterns first. This is why composition rules give a false sense of safety.

### Credential reuse

The attacker takes pairs from a breach of site A and tries them on site B. This works when users reuse passwords. The defence is unique passwords managed by a password manager, plus breached-password screening on the defender side.

### Targeted guessing

The attacker learns facts about the victim, such as a pet name or a sports team, and tries variants. This is why passwords should not contain personal information.

> [!warning]+ Authorized use only
>
>Testing password strength belongs on accounts you own or in a lab. Guessing passwords on a system without permission is illegal in most jurisdictions and is outside the scope of this vault.

## 5. Prerequisites and impact

An attacker needs a target username and a way to submit guesses. If the site has no rate limit, that is enough. If the site has a rate limit, the attacker may slow down, use many IP addresses, or steal the database for offline guessing.

Impact includes account takeover, privacy loss, fraud, and lateral movement. Because people reuse passwords, one weak password can open several unrelated systems. A weak password on an administrator account can compromise an entire application.

## 6. Detection

Detection works at three points.

1. At creation time: screen against a breached-password list. Reject weak choices with a clear message.
2. At login time: count failures per account and per IP. Alert on bursts.
3. At audit time: hash a copy of candidate passwords and compare them with stored hashes using the same slow hasher. This identifies accounts that still use weak secrets.

Illustrative screening code in Python:

```python
# Illustrative only. Uses a local breached-password file in a lab.
from pathlib import Path

BREACHED = set(Path("top-passwords.txt").read_text().splitlines())

def password_is_acceptable(password: str) -> bool:
    if len(password) < 12:
        return False
    if password.lower() in BREACHED:
        return False
    return True
```

This code rejects short passwords and any password found in a local list. In production, use the Have I Been Pwned k-anonymity application programming interface (API) or a maintained local list. Never send a raw password to a third party without a privacy review; the k-anonymity protocol sends only the first five characters of a hash.

## 7. Prevention and mitigation

### Prevention

- Enforce a minimum length of 12 characters for important accounts.
- Screen against breached passwords at creation and change.
- Allow paste and password managers. Blocking paste hurts security.
- Store passwords with Argon2id, bcrypt, scrypt, or PBKDF2. Tune parameters to the hardware.
- Add rate limiting and progressive delay to the login endpoint.
- Offer multi-factor authentication, preferably WebAuthn.
- Remove default passwords. Force a random secret or a one-time setup link.

### Mitigation after a weakness is found

Force a reset for affected accounts. Invalidate active sessions. Add a temporary stricter rate limit. Communicate clearly so users do not fall for follow-up phishing.

## 8. Practical implementation

### Vulnerable Django form

```python
# VULNERABLE - lab demonstration only.
from django import forms

class SignupForm(forms.Form):
    username = forms.CharField(max_length=30)
    password = forms.CharField(max_length=8, widget=forms.PasswordInput)

    def clean_password(self):
        value = self.cleaned_data["password"]
        if not any(c.isdigit() for c in value):
            raise forms.ValidationError("Add a digit")
        return value
```

This form caps length at eight characters, a severe flaw. It uses a composition rule instead of a breach check. Users respond with `Passw0rd`, which is both short and common.

### Corrected Django form

```python
# CORRECTED - screening plus length.
from django import forms
from django.contrib.auth.password_validation import validate_password
from django.core.exceptions import ValidationError

class SignupForm(forms.Form):
    username = forms.CharField(max_length=150)
    password = forms.CharField(widget=forms.PasswordInput)

    def clean_password(self):
        value = self.cleaned_data["password"]
        try:
            validate_password(value)   # uses configured validators
        except ValidationError as exc:
            raise forms.ValidationError(exc.messages)
        return value
```

`validate_password` runs the validators listed in Django settings. Add a breached-password validator there and remove any low maximum length. Django creates users with `create_user`, which hashes the password with the configured hasher.

### Vulnerable Express.js registration

```javascript
// VULNERABLE - lab demonstration only.
app.post("/register", (req, res) => {
  const { username, password } = req.body;
  if (password.length < 4) return res.status(400).send("Too short");
  db.save(username, password); // plain text storage
  res.send("Created");
});
```

### Corrected Express.js registration

```javascript
// CORRECTED - bcrypt plus screening.
const bcrypt = require("bcryptjs");
const BREACHED = new Set(require("./breached-list.json"));

app.post("/register", async (req, res) => {
  const { username, password } = req.body;
  if (password.length < 12 || BREACHED.has(password.toLowerCase())) {
    return res.status(400).send("Choose a longer, less common password");
  }
  const hash = await bcrypt.hash(password, 12);
  await db.save(username, hash);
  res.send("Created");
});
```

`bcrypt.hash` applies a work factor of 12 in this example. Increase it to match the server budget. The illustrative JSON file is a small list of known-bad passwords for the lab. In production, use a maintained source and a privacy-preserving lookup.

## 9. Testing method

1. Create a local account with a two-character password. Confirm the form rejects it after the fix.
2. Try a known breached password such as `password123`. Confirm rejection.
3. Try a 64-character passphrase with spaces. Confirm acceptance, which proves paste and length support.
4. Inspect the stored record. Confirm it is a hash with a salt, not plain text.
5. Time login attempts. Confirm rate limiting slows repeated failures.

Illustrative verification command:

```bash
curl -s -X POST http://127.0.0.1:3000/register \
  -H "Content-Type: application/json" \
  -d '{"username":"labuser","password":"correct-horse-battery-staple-42"}'
```

The `-s` flag suppresses progress output. The request body is dummy data for the local lab.

## 10. Advanced considerations

Passwordless authentication removes the password entirely. WebAuthn (a web standard for public-key authentication) uses a private key stored on the user device. There is no shared secret to guess or reuse. Passkeys are the user-friendly form of WebAuthn. They are covered in `Authentication-Security/` of this vault.

Risk-based authentication adds context. A login from a known device at a usual time may need only a password. A login from a new country may trigger a second factor. This reduces friction while raising the bar for attackers.

A migration from weak passwords needs care. Forcing everyone to reset at once causes help-desk overload. A common pattern checks each password at the next login and prompts a change only when it fails screening.

> [!important]+ Key takeaway
>
>Length and screening beat composition rules. Slow hashing and rate limits make guessing expensive. Password managers make unique secrets practical. Together these controls reduce the risk that a weak password becomes an account takeover.

## 11. Summary

Weak passwords have low entropy or appear in leaked lists. Attackers guess them with dictionaries, rules, and credential reuse. The root cause is human memory and reuse, inherited by applications that accept any string. Defences are length, breached-password screening, slow salted hashing, rate limiting, and MFA. Test each control locally and never deploy a default password.

## Background and evolution of password guidance

Password advice has changed a great deal over the last two decades. Early guidance focused on composition. Users were told to mix uppercase letters, lowercase letters, digits, and symbols. They were also told to change passwords every 60 or 90 days. This advice was based on the idea that complexity increases the number of possible passwords.

Real-world data told a different story. When researchers studied leaked password databases, they found that people follow predictable patterns. A user forced to include a capital letter and a digit often chose a capital first letter and a digit at the end. A user forced to change a password every quarter often changed only the season or a trailing number. The apparent complexity did not translate into real guess resistance.

The National Institute of Standards and Technology (NIST) revised its guidance in Special Publication 800-63B. The revision removed mandatory composition rules and periodic rotation. It added a requirement to screen new passwords against lists of known breached passwords. It emphasised length, because a long passphrase of ordinary words is easier for a human to remember and harder for a machine to guess than a short string of symbols.

This history matters because older notes and older applications still enforce the outdated rules. A reader may see a maximum length of 16 characters and a composition requirement and assume the design is strong. It is usually the opposite. A maximum length caps the search space, and a composition rule steers users toward patterns that attackers guess first.

> [!note]+ Passphrases
>
>A passphrase is a password made of several ordinary words, such as a short sentence. Length gives it a large search space, and the words give the user a memory cue. Accept spaces and long values so passphrases work.

## Worked example in a local lab

Consider a lab application with a signup form that enforces only a four-character minimum. A student creates an account with a short password and stores it with a fast hash. A second script tries a small dictionary of common values against that account using only localhost requests. Because there is no rate limit and the hash is fast, guesses complete quickly and the correct value is found.

The experiment teaches two lessons. First, the password itself was the weak point. Second, the storage and the login endpoint made guessing cheap. When the student repeats the test after switching to Argon2id and adding a rate limit, the same dictionary takes far longer and eventually triggers throttling.

The corrected lab configuration uses a minimum of 12 characters, a local breached-password list, and bcrypt or Argon2id. The student records the number of attempts needed before and after each control. This turns an abstract discussion about entropy into an observation they can explain.

Illustrative verification snippet:

```python
# Illustrative lab check of accepted password lengths.
values = ["abc", "password123", "correct-horse-battery-staple-42"]
for v in values:
    ok = len(v) >= 12 and v.lower() not in BREACHED
    print(len(v), ok)
```

The first two values fail, the third passes. The code uses a local list and does not contact any external service.

## Comparison with related weaknesses

| Weakness | Main question | Main control |
|---|---|---|
| Weak password | Is the secret hard to guess? | Length and breached-password screening |
| Brute force | Can guesses be repeated? | Rate limiting and delay |
| Credential stuffing | Is the secret reused? | Unique passwords and MFA |
| Password storage | Can a stolen database be cracked? | Slow salted hashing |
| Password reset | Can identity be proven another way? | Random single-use tokens |

The table shows that these weaknesses are related but distinct. Fixing one does not fix the others. A long password stored with a fast hash is still exposed after a database leak. A strong hash does not stop unlimited online guessing.

## Common mistakes and misconceptions

- Believing that one symbol makes a short password strong. Attackers include symbol substitutions in their rules.
- Setting a low maximum length. This breaks passphrases and password managers.
- Blocking paste in a password field. This pushes users toward shorter, reused values.
- Storing a password with encryption instead of hashing. Encryption is reversible; password storage should not be.
- Using the same salt for every account. Salts must be unique so identical passwords produce different hashes.
- Forcing rotation without evidence of compromise. This encourages small predictable changes.
- Treating a password policy as a substitute for MFA. A second factor protects against a correctly guessed password.

## Defence in depth checklist

1. Set a minimum length of at least 12 characters and support long values.
2. Reject passwords found in a breached-password source.
3. Store passwords with Argon2id or another recommended slow hash.
4. Apply per-account and per-IP rate limits at login.
5. Offer MFA, preferably a phishing-resistant method.
6. Remove default passwords and force a random secret on first setup.
7. Test the policy with short, common, and long passphrase values in the lab.

## Operational considerations for a password programme

A password policy is only one part of an authentication programme. Support processes matter just as much. A help desk that resets a password after a simple verbal request undoes the strongest policy. Recovery channels must require proof that is at least as strong as the password itself. Reference `Authentication-Security/Account-Recovery-and-Password-Reset.md` in this vault for the detailed design.

Monitoring adds another layer. Track how many passwords are rejected by the breached-password screen, how many users call the help desk for resets, and how many accounts still use weak values. A rising reset rate may mean the policy is too strict for the workflow. A low rejection rate may mean the screen is not connected.

User education works best when it is short and specific. Tell users that length matters more than symbols, that a password manager is the safest way to keep unique secrets, and that the organisation will never ask for a password by email. Avoid long policy documents that users will not read.

A migration to stronger rules should be staged. Start by removing the low maximum length. Then add breached-password screening for new passwords. Finally check existing passwords at next login and prompt a change when one fails. This sequence improves security without forcing a disruptive mass reset.

## References

- [NIST Special Publication 800-63B: Digital Identity Guidelines, Authentication and Authenticator Management](https://pages.nist.gov/800-63-3/sp800-63b.html) — National Institute of Standards and Technology. Accessed 2026-11-26.
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Django Password Management documentation](https://docs.djangoproject.com/en/5.2/topics/auth/passwords/) — Django Software Foundation. 2025. Accessed 2026-11-26.
- [Have I Been Pwned: Pwned Passwords API](https://haveibeenpwned.com/API/v3) — Troy Hunt. Accessed 2026-11-26.
- [bcryptjs npm package](https://www.npmjs.com/package/bcryptjs) — npm. Accessed 2026-11-26.
- [OWASP Top 10 2025: A07 Authentication Failures](https://owasp.org/Top10/2025/A07_2025-Authentication_Failures/) — OWASP. 2025. Accessed 2026-11-26.
