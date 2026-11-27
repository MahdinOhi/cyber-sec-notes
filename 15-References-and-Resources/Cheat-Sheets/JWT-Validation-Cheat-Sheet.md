---
title: JWT Validation Cheat Sheet
module: References and Resources
category: Cheat Sheets
resource_type: cheat-sheet
difficulty: Advanced
status: ACTIVE
last_verified: 2026-11-27
tags: [cheat-sheet, jwt, authentication, tokens, cryptography]
url: https://www.rfc-editor.org/rfc/rfc7519
related_modules: ["11-Identity-and-Access-Management", "04-Cryptography", "07-Web-Security"]
---

# JWT Validation Cheat Sheet

> [!info]+ Key idea
>
> A JSON Web Token is a signed carrier of claims. Validation means checking the signature and the claims before trust. Never decode a token and trust its contents without verification.

## 1. Topic and purpose

JSON Web Token, shortened to JWT, is a compact format for statements. A token has three parts separated by dots. The parts are a header, a payload, and a signature. The header describes the algorithm. The payload holds claims. The signature proves that a key holder issued the token.

JWTs are common in APIs and single sign-on. A server issues a token after login. The client sends it in an Authorization header. Each service can verify it without calling the issuer.

Validation is a security boundary. A token that is only decoded can be forged. This cheat sheet lists the checks to perform and the mistakes to avoid.

## 2. Background

JWT is defined in RFC 7519. Related specifications define signing and encryption formats. RFC 8725 records current best practices. The compact form uses base64url encoding. It is designed to fit in HTTP headers and URLs.

A signed token is readable by anyone who holds it. The signature provides integrity, not confidentiality. Do not put secrets in the payload.

> [!warning]+ Decoding is not validation
>
> Base64url decoding only reveals bytes. It proves nothing about who created the token.

## 3. Prerequisites

- Python 3 with a maintained JWT library.
- A lab issuer and a lab API you control.
- Synthetic keys generated for the exercise.
- Knowledge of public key and symmetric cryptography. See `04-Cryptography/`.

## 4. Token structure

```text
header.payload.signature

Header example (decoded):
{ "alg": "RS256", "typ": "JWT", "kid": "lab-key-1" }

Payload example (decoded):
{ "iss": "https://issuer.lab.local", "sub": "lab-user", "aud": "lab-api", "exp": 1893456000 }
```

The `alg` value names the signature algorithm. RS256 means RSA with SHA-256. HS256 means HMAC with SHA-256. The `kid` value identifies which key to use. `iss` is the issuer. `sub` is the subject. `aud` is the intended audience. `exp` is the expiry time.

## 5. Validation steps

| Step | Check | Why |
|---|---|---|
| 1 | Token has three parts | Basic structure |
| 2 | Algorithm is on an allow-list | Prevent algorithm confusion |
| 3 | Signature verifies with the right key | Prove issuer |
| 4 | `iss` matches expected issuer | Prevent token from another issuer |
| 6 | `aud` matches this service | Prevent token replay on another service |
| 7 | `exp` is in the future | Prevent use of old tokens |
| 8 | `nbf` is in the past if present | Respect not-before time |
| 9 | `iat` is reasonable if checked | Reject impossible timestamps |
| 10 | `sub` and scopes match policy | Authorize the action |

## 6. Syntax and examples

```python
# Validate a lab JWT with a public key.
# Install a maintained library such as PyJWT in a lab virtual environment.
import jwt

TOKEN = "synthetic.header.payload"
PUBLIC_KEY = open("/labs/lab-public.pem", "rb").read()

claims = jwt.decode(
    TOKEN,
    PUBLIC_KEY,
    algorithms=["RS256"],
    issuer="https://issuer.lab.local",
    audience="lab-api",
    options={"require": ["exp", "iss", "aud", "sub"]},
)
print(claims)
```

```bash
# Decode the header part for inspection only. This does not validate.
printf '%s' 'HEADER_PART' | base64url_decode_placeholder
```

The `algorithms` list is an allow-list. It prevents an attacker from choosing a different algorithm. The `issuer` and `audience` arguments enforce those claims. The `require` option makes missing claims an error. Replace the placeholder token with one issued by your lab.

## 7. Parameters explained

`exp` is a numeric date in seconds since the epoch. Allow a small clock skew when systems are not perfectly synced. `nbf` marks the time before which the token is invalid. `iat` records when the token was issued. `jti` is a unique id used to detect replay.

`kid` selects a key from a set. Only accept keys from a trusted key set. Do not let a token supply a URL for the key. That allows a key injection attack.

An HMAC token uses one shared secret. An RSA token uses a private key to sign and a public key to verify. An attacker may try to change RS256 to HS256 and sign with the public key as a secret. A strict algorithm allow-list stops this.

## 8. Practical examples in an authorized lab

### Example A: generate lab keys

```bash
# Generate a synthetic RSA key pair for the lab.
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out /labs/lab-private.pem
openssl pkey -in /labs/lab-private.pem -pubout -out /labs/lab-public.pem
```

Keep the private key in the lab. Do not reuse it elsewhere.

### Example B: inspect a token safely

1. Issue a token from your lab application.
2. Copy it into a local file.
3. Split on dots and decode each part for inspection.
4. Record the header fields and claim names.
5. Confirm the token is readable and avoid putting secrets in it.

### Example C: test validation failures

1. Change one character in the signature and confirm rejection.
2. Issue a token with an expired `exp` and confirm rejection.
3. Issue a token with the wrong `aud` and confirm rejection.
4. Change `alg` and confirm the allow-list blocks it.

## 9. Common errors

| Error or symptom | Likely cause | Fix |
|---|---|---|
| Signature invalid | Wrong key or altered token | Check key and encoding |
| Audience mismatch | Wrong expected audience | Set the correct value |
| Token expired | `exp` in the past | Issue a fresh token in the lab |
| Algorithm not allowed | `alg` not in allow-list | Use the expected algorithm |
| Missing claim error | Issuer omitted a claim | Fix issuance policy |
| Clock skew failure | System clocks differ | Allow a small skew |

## 10. Troubleshooting

Start by decoding the header and payload for inspection. Confirm the algorithm and claims. Then check the key. For RSA, confirm you verify with the public key. For HMAC, confirm both sides use the same secret.

If validation fails only for some tokens, compare a working and failing token. Check `iss`, `aud`, and timing claims. Check whether the issuer rotated keys. Use `kid` to find the right public key.

## 11. Security considerations

- Use an allow-list of algorithms.
- Never accept `alg: none`.
- Do not trust a key URL supplied in the token.
- Keep secrets out of payloads.
- Use short expiry times.
- Validate issuer and audience on every service.
- Use a maintained library rather than custom verification code.

## 12. Limitations

JWT validation proves the token was issued by a holder of the key. It does not prove the user still has access. Revocation needs extra state. A stolen token is usable until it expires. Encryption is a separate format. Do not assume a signed token is hidden.

## 13. A repeatable learning workflow

1. Generate lab keys.
2. Issue a synthetic token from your lab app.
3. Validate it in Python with an allow-list.
4. Tamper with the signature and observe rejection.
5. Issue expired and wrong-audience tokens.
6. Record each error message.
7. Delete keys and tokens when the lab ends.

## 14. Comparison: JWT and session cookies

A session cookie holds an identifier. The server stores the state. A JWT holds claims and is verified by the service. JWTs scale across services without shared session storage. They are harder to revoke. Cookies can be revoked by deleting the server record. Choose based on the system design.

## 15. Key terms

A claim is a statement in the payload. An issuer creates a token. An audience is the intended recipient. A signature proves integrity. Base64url is an encoding used in compact tokens. A key set is a collection of public keys.

Clock skew is a small difference between system clocks. Revocation means ending a token early. Algorithm confusion means tricking a verifier into using a different algorithm. Use these terms in an identity review.

## 16. Study questions

Question: What does a signature prove? Answer: That a holder of the key signed the token and that the bytes were not changed.

Question: Why allow-list algorithms? Answer: To stop an attacker from choosing a weaker verification method.

Question: Is a JWT payload secret? Answer: No. It is encoded, not encrypted. Anyone with the token can read it.

Question: Why check `aud`? Answer: A token for one service must not be accepted by another.

Question: How can a token be revoked? Answer: With a deny list or short expiry plus an explicit revocation record.

## 17. Summary

JWT validation is a series of checks. Verify the signature with the right key and algorithm. Then validate issuer, audience, and time claims. Use a maintained library and an algorithm allow-list. Keep secrets out of tokens. Test each failure mode in a lab with synthetic keys.

## 18. Common mistakes and how to avoid them

A learner often reads a cheat sheet too quickly. The JWT Validation topic rewards slow reading. Write down what each command does before you run it. Predict the result. Then compare your prediction with the real result. That habit turns a list of steps into understanding.

- Mistake 1. Running commands without knowing the target. Write the lab scope first.
- Mistake 2. Copying a flag without reading its meaning. Look up every flag once.
- Mistake 3. Trusting tool output as proof. Verify a result with a second method.
- Mistake 4. Using real data in a practice exercise. Use synthetic values only.
- Mistake 5. Skipping the error section. Read the error before you change settings.
- Mistake 6. Forgetting to clean up. Remove lab files, containers, and sessions.
- Mistake 7. Ignoring version differences. Check the installed version before you script.
- Mistake 8. Treating the tool as the goal. The goal is to understand the underlying idea.

Each mistake has a simple fix. Slow down. Write notes. Use a lab you control. These habits apply to JWT Validation and to every other tool in this vault.

## 19. Verifying your work in a lab

Use this checklist when you practise JWT Validation. It keeps the exercise safe and repeatable.

1. Confirm the lab is isolated from production networks.
2. Write the scope in plain text and keep it beside you.
3. Check the tool version and record it.
4. Create synthetic input before you run a command.
5. Run the smallest useful example first.
6. Read the output line by line and explain each field.
7. Change one setting and observe the difference.
8. Force one error and read the message.
9. Record the command, the output, and your conclusion.
10. Delete temporary files and restore the lab to its starting state.

The tenth step matters as much as the first. A clean lab gives the same result next time. If you skip cleanup, a later exercise may fail for reasons you cannot see. Keep a short journal with a date, a command, and one sentence of interpretation.

## 20. Where this fits in the wider course

The JWT Validation material connects to several other parts of the vault. The theory lives in `04-Cryptography/`, `07-Web-Security/`, or `11-Identity-and-Access-Management/` depending on the subject. The practical side connects to `08-Penetration-Testing/`, `09-Digital-Forensics/`, and `14-Practical-Labs-and-CTFs/`. Read the related note when a term in this cheat sheet is unclear. A cheat sheet is a quick reminder. It is not a full explanation.

Standards and reference material live in `15-References-and-Resources/Documentation/`. Use those notes when you need the exact wording of a specification. Use this cheat sheet when you need the command syntax at hand. Keeping the two roles separate makes both more useful.

## 21. Quick reference checklist

| Check | What to look for |
|---|---|
| Scope | Only lab targets are listed |
| Version | Tool version is recorded |
| Input | Synthetic data is used |
| Syntax | Flags match the installed version |
| Output | Every field is understood |
| Error | One failure case was tested |
| Cleanup | Files and sessions are removed |

Print this table or copy it into your lab journal. Tick each row before you finish a session. A missed row is usually the cause of a confusing result later.

## 22. Self-test questions

Question: What is the first thing to check before running a tool? Answer: Confirm the target is inside your lab scope.

Question: Why record the tool version? Answer: Flags and defaults change. A command from a guide may not match your installation.

Question: Why use synthetic data? Answer: It avoids exposing real credentials or personal information.

Question: What should you do with an unfamiliar flag? Answer: Read the help output and write down its meaning before using it.

Question: Why test a failure case? Answer: Error messages teach the limits of the tool and help you troubleshoot later.

Question: What makes a cheat sheet useful? Answer: It is short enough to scan and accurate enough to trust. Both come from verification.


## Output format

A validation library returns a dictionary of claims when all checks pass. On failure it raises an error naming the broken check, such as an expired token or wrong audience. Record the error type in your lab notes. Never print real tokens or keys to a shared log.

## Verification note

Command syntax in this cheat sheet reflects the official documentation listed below. Library APIs and tool flags may change between releases. Recheck the installed version before you rely on a command in automation. Treat any syntax you have not checked against your own installation as `UNVERIFIED`. Output shown in examples is illustrative and uses synthetic data.

## References

- [RFC 7519: JSON Web Token](https://www.rfc-editor.org/rfc/rfc7519) — IETF. Accessed 2026-11-27.
- [RFC 8725: JWT Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725) — IETF. Accessed 2026-11-27.

Related vault paths: `11-Identity-and-Access-Management/`, `04-Cryptography/`, `15-References-and-Resources/Cheat-Sheets/OAuth2-Cheat-Sheet.md`.
