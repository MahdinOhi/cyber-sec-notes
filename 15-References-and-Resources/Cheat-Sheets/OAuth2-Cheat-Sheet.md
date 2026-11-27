---
title: OAuth2 Cheat Sheet
module: References and Resources
category: Cheat Sheets
resource_type: cheat-sheet
difficulty: Advanced
status: ACTIVE
last_verified: 2026-11-27
tags: [cheat-sheet, oauth2, authorization, pkce, identity]
url: https://www.rfc-editor.org/rfc/rfc6749
related_modules: ["11-Identity-and-Access-Management", "07-Web-Security", "15-References-and-Resources"]
---

# OAuth2 Cheat Sheet

> [!info]+ Key idea
>
> OAuth 2.0 is an authorization framework. It lets an application get limited access to a resource without handling the user's password. Use authorization code with PKCE and follow RFC 9700.

## 1. Topic and purpose

OAuth 2.0 separates authorization from authentication. A user grants an application access to a resource. The application receives an access token. It uses that token to call an API. The user's password is never given to the application.

The framework defines roles and flows. It does not define how tokens are built or how users authenticate. OpenID Connect adds an identity layer on top. See the OIDC cheat sheet.

OAuth is widely used for third-party login and API access. Mistakes in redirect handling can leak tokens. This cheat sheet focuses on safe patterns.

## 2. Verified standards

- RFC 6749 defines OAuth 2.0.
- RFC 7636 defines PKCE, the Proof Key for Code Exchange.
- RFC 9700, dated January 2025, is the OAuth 2.0 Security Best Current Practice. It supersedes older guidance.

> [!important]+ Current guidance
>
> RFC 9700 recommends authorization code with PKCE for most clients. It advises against the implicit flow and the resource owner password flow.

## 3. Roles and flow

| Role | Description |
|---|---|
| Resource owner | User who owns the data |
| Client | Application requesting access |
| Authorization server | Issues tokens after authorization |
| Resource server | API that accepts tokens |

```mermaid
flowchart TD
  A["Client sends user to /authorize"] --> B["User authenticates and consents"]
  B --> C["Authorization server redirects with code"]
  C --> D["Client sends code plus verifier to /token"]
  D --> E["Server returns access token"]
  E --> F["Client calls API with token"]
```

The diagram shows authorization code with PKCE. The code alone is not enough. The client must also prove it started the flow with the code verifier.

## 4. Grant types

| Grant | Use | Status |
|---|---|---|
| Authorization code with PKCE | Web and mobile apps | Recommended |
| Client credentials | Machine-to-machine | Appropriate for services |
| Refresh token | Renew access | Use with care |
| Device code | Input-limited devices | Specialised |
| Implicit | Browser-only legacy | Deprecated |
| Password | Legacy clients | Deprecated |

## 5. Syntax and parameters

```text
Authorization request:
GET /authorize?response_type=code&client_id=LAB_CLIENT&redirect_uri=https%3A%2F%2Fapp.lab.local%2Fcb&scope=read%20write&state=SYNTHETIC_STATE&code_challenge=CHALLENGE&code_challenge_method=S256
```

```bash
# Exchange a lab authorization code for an access token.
curl -sS -X POST https://auth.lab.local/token \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "grant_type=authorization_code" \
  -d "code=SYNTHETIC_CODE" \
  -d "redirect_uri=https://app.lab.local/cb" \
  -d "client_id=LAB_CLIENT" \
  -d "code_verifier=SYNTHETIC_VERIFIER"

# Call a lab API with the resulting token.
curl -sS -H "Authorization: Bearer SYNTHETIC_ACCESS_TOKEN" https://api.lab.local/data
```

```python
# Generate a PKCE verifier and challenge in Python.
import base64, hashlib, secrets

verifier = base64.urlsafe_b64encode(secrets.token_bytes(32)).rstrip(b"=").decode()
challenge = base64.urlsafe_b64encode(
    hashlib.sha256(verifier.encode()).digest()
).rstrip(b"=").decode()
print("verifier:", verifier)
print("challenge:", challenge)
```

The `state` value prevents cross-site request forgery on the callback. The `code_challenge` is derived from the verifier. S256 means SHA-256. All values shown are synthetic.

## 6. Parameters explained

`client_id` identifies the application. `redirect_uri` tells the server where to return the code. It must match a registered value exactly. `scope` lists requested permissions. `state` is an unpredictable value returned unchanged.

`code_verifier` is a random secret kept by the client. `code_challenge` is its hash. The authorization server stores the challenge. At token time it verifies the verifier.

An access token is a bearer credential. Whoever holds it can use it. Keep it out of URLs and logs. A refresh token obtains a new access token. Store it securely and rotate it.

## 7. Practical examples in an authorized lab

### Example A: build a request

1. Generate a synthetic verifier and challenge.
2. Construct the authorization URL with a registered redirect URI.
3. Open it in a lab browser.
4. Authenticate with a synthetic account.
5. Read the code in the callback URL.

### Example B: exchange the code

1. Send the token request with `curl`.
2. Confirm the response contains an access token.
3. Try again without the verifier and confirm failure.

### Example C: call the API

1. Send the token in the Authorization header.
2. Confirm the API returns synthetic data.
3. Send a token with an audience mismatch and confirm rejection.

## 8. Output format and interpretation

A token response is JSON. It contains `access_token`, `token_type`, `expires_in`, and often `refresh_token` and `scope`. `token_type` is usually `Bearer`. `expires_in` is seconds.

An error response contains `error` and `error_description`. Common values include `invalid_grant`, `invalid_client`, and `invalid_scope`. Read the value before changing code.

## 9. Common errors

| Error or symptom | Likely cause | Fix |
|---|---|---|
| `invalid_grant` | Code expired or verifier wrong | Restart the flow |
| `invalid_client` | Wrong client credentials | Check client id and secret |
| Redirect mismatch | URI differs from registration | Use exact value |
| `invalid_scope` | Scope not registered | Request allowed scopes |
| Token rejected by API | Wrong audience or expiry | Check token claims |
| CSRF warning | Missing state | Add an unpredictable state |

## 10. Troubleshooting

Compare the authorization request values with the client registration. Confirm the redirect URI matches character for character. Confirm the challenge method is S256.

For token exchange, confirm the code has not been used. Confirm the verifier matches the challenge. Check that the token endpoint receives form-encoded data.

For API failures, decode the token for inspection. Check issuer, audience, expiry, and scopes. Remember that decoding does not validate. Use the API documentation to confirm the expected audience.

## 11. Security considerations

- Use authorization code with PKCE.
- Register exact redirect URIs. Avoid wildcards.
- Use an unpredictable state value.
- Keep secrets out of browser code.
- Do not put tokens in URLs.
- Use short access token lifetimes.
- Validate issuer, audience, and signature at the API.
- Follow RFC 9700 for current practice.

## 12. Limitations

OAuth 2.0 is a framework, not a single protocol. Implementations differ. It does not define user authentication. It does not define token format. It does not provide authorization policy. Those are separate design tasks.

## 13. A repeatable learning workflow

1. Register a synthetic client in a lab authorization server.
2. Generate a PKCE verifier and challenge.
3. Build the authorization request.
4. Exchange the code with `curl`.
5. Call the lab API with the token.
6. Test a missing verifier and a wrong redirect URI.
7. Record each error response.

## 14. Comparison: OAuth2 and OIDC

OAuth 2.0 answers whether an application may access a resource. OpenID Connect answers who the user is. OIDC adds an ID token with identity claims. Use OIDC when you need login. Use OAuth alone for API delegation.

## 15. Key terms

A grant is a way to obtain a token. A scope is a named permission. A token is a credential. A redirect URI is the callback address. A client is the requesting application.

PKCE binds a code to one client instance. A bearer token is usable by whoever holds it. A refresh token obtains a new access token. Use these terms in an identity design note.

## 16. Study questions

Question: Why use PKCE? Answer: It stops an attacker who steals a code from exchanging it.

Question: What does state protect against? Answer: Cross-site request forgery on the callback.

Question: Why match redirect URIs exactly? Answer: A loose match can send codes to an attacker-controlled address.

Question: Is an access token an identity proof? Answer: No. It grants access. Use OIDC for identity.

Question: Where should a client secret live? Answer: On a server. Never in browser code.

## 17. Summary

OAuth 2.0 delegates access with tokens. Use authorization code with PKCE and exact redirect URIs. Add state and validate tokens at the API. Avoid deprecated flows. Test each step in a lab with synthetic clients and tokens. Follow RFC 9700 for current security practice.

## 18. Common mistakes and how to avoid them

A learner often reads a cheat sheet too quickly. The OAuth2 topic rewards slow reading. Write down what each command does before you run it. Predict the result. Then compare your prediction with the real result. That habit turns a list of steps into understanding.

- Mistake 1. Running commands without knowing the target. Write the lab scope first.
- Mistake 2. Copying a flag without reading its meaning. Look up every flag once.
- Mistake 3. Trusting tool output as proof. Verify a result with a second method.
- Mistake 4. Using real data in a practice exercise. Use synthetic values only.
- Mistake 5. Skipping the error section. Read the error before you change settings.
- Mistake 6. Forgetting to clean up. Remove lab files, containers, and sessions.
- Mistake 7. Ignoring version differences. Check the installed version before you script.
- Mistake 8. Treating the tool as the goal. The goal is to understand the underlying idea.

Each mistake has a simple fix. Slow down. Write notes. Use a lab you control. These habits apply to OAuth2 and to every other tool in this vault.

## 19. Verifying your work in a lab

Use this checklist when you practise OAuth2. It keeps the exercise safe and repeatable.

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

The OAuth2 material connects to several other parts of the vault. The theory lives in `04-Cryptography/`, `07-Web-Security/`, or `11-Identity-and-Access-Management/` depending on the subject. The practical side connects to `08-Penetration-Testing/`, `09-Digital-Forensics/`, and `14-Practical-Labs-and-CTFs/`. Read the related note when a term in this cheat sheet is unclear. A cheat sheet is a quick reminder. It is not a full explanation.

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


## Prerequisites

Register a synthetic client with a lab authorization server. Note the client id, allowed redirect URI, and scopes. Run a local callback page to receive the code. Keep the client secret on a server and never place it in browser code.

## References

- [RFC 6749: OAuth 2.0](https://www.rfc-editor.org/rfc/rfc6749) — IETF. Accessed 2026-11-27.
- [RFC 9700: OAuth 2.0 Security Best Current Practice](https://www.rfc-editor.org/rfc/rfc9700) — IETF. Accessed 2026-11-27.
- [RFC 7636: PKCE](https://www.rfc-editor.org/rfc/rfc7636) — IETF. URL not fetched during this session, marked `UNVERIFIED`.

Related vault paths: `11-Identity-and-Access-Management/`, `15-References-and-Resources/Cheat-Sheets/OIDC-Cheat-Sheet.md`, `15-References-and-Resources/Cheat-Sheets/JWT-Validation-Cheat-Sheet.md`.
