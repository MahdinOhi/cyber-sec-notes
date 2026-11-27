---
title: Session Hijacking
module: Identity and Access Management
category: Privileged Access Management
difficulty: advanced
tags:
  - privileged-access-management
  - session-hijacking
  - token-theft
  - attack
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - MITRE ATT&CK
  - IETF RFC 6750
  - Microsoft Learn
---

# Session Hijacking

> [!info]+ Key idea
>
> Session hijacking takes over an already-authenticated session by stealing its token, cookie, or connection. The attacker does not break authentication; they ride an existing proof of identity, so the activity looks like the original user.

> [!warning]+ Authorized practice only
>
> This note is written for detection and defense using isolated lab applications and synthetic identities. Do not intercept sessions or replay tokens on systems you do not own or have written permission to test.

## Introduction

Authentication creates a session. The session is a server-side record that says a particular identity has been verified. The browser or client holds a reference to that session, usually a cookie or a token. Anyone who holds that reference can act as the identity until the session ends.

Session hijacking exploits this design. Instead of guessing a password or defeating multi-factor authentication, the attacker steals the session reference. This is why it is often called "pass the cookie" or "pass the token". It is a form of Use Alternate Authentication Material in MITRE ATT&CK: web session cookie is T1550.004 and application access token is T1550.001.

The technique matters for privileged access management because administrative consoles and jump hosts are web applications. If an attacker steals an administrator's session cookie, they inherit administrative rights without ever touching a privileged credential. Session protection is therefore part of PAM, not just web security.

## How Sessions Work

### Server-Side Sessions

A common design stores session state on the server and gives the client an opaque session identifier in a cookie. The browser sends the cookie with each request. The server looks up the session and reads the identity. The cookie is a bearer credential: possession is enough.

### Token-Based Sessions

Many applications use self-contained tokens such as JSON Web Tokens (JWT). The token carries claims and is signed by the issuer. The client presents it to the resource server. OAuth 2.0 access tokens are typically bearer tokens, defined in RFC 6750.

> [!important]+ Never treat decoding as validation
>
> Decoding a JWT only reveals its contents. It does not prove the token is authentic. Validation requires checking the signature, issuer, audience, expiry, and context. This is a fundamental rule from the OpenID Connect and OAuth material in this vault.

### Session Identifiers and Cookies

Cookie attributes shape the risk:

- The `HttpOnly` attribute prevents JavaScript from reading the cookie, which limits theft through cross-site scripting.
- The `Secure` attribute limits transmission to HTTPS.
- The `SameSite` attribute restricts when the browser sends the cookie with cross-site requests.
- Scope and path limit where the cookie is sent.

## Attack Prerequisites

- A victim with an active authenticated session.
- A way to observe or steal the session reference. Common sources are adversary-in-the-middle proxies, cross-site scripting, malware on the endpoint, insecure logs, or shared machines.
- The ability to replay the reference before it expires.
- For some attacks, the attacker must bypass binding controls such as device fingerprinting or client certificates.

## Attack Mechanisms

### Network Interception

If traffic is not encrypted, or if a TLS connection is intercepted through a trusted proxy, an attacker can read session cookies in transit. This is the classic session hijacking scenario. Modern HTTPS with certificate validation makes this harder, but adversary-in-the-middle phishing proxies can still relay a live session.

### Cross-Site Scripting

A script injected into a page can read cookies that are not marked `HttpOnly` and send them to an attacker. It can also make requests using the victim's session. The `HttpOnly` attribute is a direct defense against cookie theft through script.

### Endpoint Compromise

Malware on a workstation can read browser cookie stores or memory. This is similar to credential theft from [[28-Credential-Theft|Credential Theft]], but the target is a session rather than a password.

### Session Fixation

The attacker sets or learns a session identifier before the victim logs in, then uses it after login. The defense is to regenerate the session identifier at authentication time.

### Token Replay in APIs

A bearer token captured from logs, a proxy, or a request can be replayed directly. Because bearer tokens need no proof of possession, the resource server accepts them. Sender-constrained tokens such as DPoP (RFC 9449) and mutual TLS-bound tokens (RFC 8705) address this.

```mermaid
flowchart TD
  A["Victim authenticates"] --> B["Server issues session cookie or token"]
  B --> C["Attacker steals reference"]
  C --> D["Attacker replays reference"]
  D --> E["Server accepts as victim"]
  E --> F["Attacker gains victim privileges"]
  B --> G["Defenses: HttpOnly, Secure, short lifetime, binding"]
  G["Defenses: HttpOnly, Secure, short lifetime, binding"] --> C["Attacker steals reference"]
```

The diagram shows that the theft point is the focus of defense. Once the reference is replayed and accepted, the attacker has the victim's privileges. Short lifetimes and binding reduce the window and the value of a stolen reference.

## Security Impact

- Account takeover without triggering password or MFA alerts.
- Privilege escalation when the hijacked session belongs to an administrator.
- Bypass of network controls if the application is reachable from elsewhere.
- Data exposure and action execution under the victim's identity.
- Detection difficulty, because logs show the legitimate identity.

The impact is especially severe for privileged consoles. An attacker with an administrative session can create accounts, change permissions, and disable controls. This is why session management belongs in the PAM architecture described in [[07-Privileged-Session-and-Credential-Vault|Privileged Session and Credential Vault]] and [[24-Session-Isolation|Session Isolation]].

## Indicators of Compromise

- The same session identifier used from two different IP addresses or devices in a short time.
- A session that changes user agent or geographic location suddenly.
- Requests to sensitive endpoints from a session whose behavior differs from its baseline.
- A privileged session originating from an unexpected workstation or network.
- A session that remains active after the user reports logging out.
- Session tokens appearing in logs, error messages, or referral headers.
- Repeated 401 or 403 responses followed by a successful request with the same identity.
- A surge in session creation for one account.

> [!note]+ Impossible travel is an indicator, not proof
>
> A location change can be caused by a VPN, a mobile network, or a corporate proxy. Treat it as a signal to investigate, not as proof of hijacking.

## Detection Sources

| Data source | What it reveals |
|---|---|
| Web application logs | Session identifier, IP, user agent, timestamps |
| Identity provider logs | Sign-ins, token issuance, and session lifetime |
| Reverse proxy and WAF logs | Request patterns and headers |
| Browser telemetry | Cookie access and unusual script behavior |
| EDR telemetry | Endpoint processes reading browser stores |
| SIEM correlation | Session reuse across locations or devices |

### Example: Detecting Session Reuse

This pseudo-query illustrates the logic for finding one session identifier used from multiple addresses. It is not tied to a specific product and uses no real data.

```text
web_logs
| stats dc(client_ip) as ip_count, dc(user_agent) as ua_count by session_id
| where ip_count > 1 OR ua_count > 1
| join account_id on session_id
| where account_privilege == "admin"
```

Explanation: the search counts distinct addresses and user agents per session. It flags sessions with more than one of either, then focuses on administrative accounts. Expected output is a short list of suspicious sessions. Limitations: VPNs and browsers that update user agents create false positives; baseline per environment. Code validation: `NOT_TESTED`.

### Example: Reviewing Cookie Attributes Locally

This Python snippet inspects the `Set-Cookie` headers returned by a lab application and reports missing security attributes. It is a defensive check, not an attack.

```python
# Purpose: check Set-Cookie headers for security attributes.
# Prerequisites: a lab URL you own; Python 3.11+; requests installed.
# Dependencies: pip install requests
# Security: sends a normal GET request to an owned lab service only.
import os
import requests

lab_url = os.environ.get("LAB_APP_URL")
if not lab_url:
    raise SystemExit("Set LAB_APP_URL to an owned lab application")

response = requests.get(lab_url, timeout=5)
for header in response.headers.getlist("Set-Cookie"):
    parts = [p.strip() for p in header.split(";")]
    flags = {p.lower() for p in parts[1:]}
    name = parts[0].split("=")[0]
    print(
        name,
        "HttpOnly" if "httponly" in flags else "MISSING HttpOnly",
        "Secure" if "secure" in flags else "MISSING Secure",
        "SameSite" if any(p.lower().startswith("samesite") for p in parts[1:])
        else "MISSING SameSite",
    )
```

Explanation of the code: the script reads the lab URL from an environment variable so no target is hardcoded. It sends a GET request and iterates over `Set-Cookie` headers. For each cookie it reports whether `HttpOnly`, `Secure`, and `SameSite` are present. Expected output is one line per cookie with the attribute status. Common errors include a missing environment variable, a connection failure, or a site that sets cookies through JavaScript rather than headers. Security considerations: point it only at an owned lab service. Limitations: it checks presence, not correctness of values, and it does not test session fixation. Code validation: `NOT_TESTED`.

## Mitigations and Defenses

### Protect the Session Reference

- Set `HttpOnly`, `Secure`, and an appropriate `SameSite` value on session cookies.
- Regenerate the session identifier at login to prevent session fixation.
- Encrypt or sign session data so it cannot be tampered with.
- Do not place session identifiers in URLs, logs, or referrer headers.

### Limit Lifetime and Scope

- Use short session lifetimes and idle timeouts, especially for administrative sessions.
- Require re-authentication for sensitive actions. This is step-up authentication.
- Invalidate sessions on logout and on privilege change.
- Use just-in-time privileged access from [[40-Temporary-Privileged-Access|Temporary Privileged Access]] so that even a hijacked session expires quickly.

### Bind the Session

- Bind tokens to a client using DPoP (RFC 9449) or mutual TLS (RFC 8705) so a stolen token cannot be replayed from another client.
- Use device posture or client certificates for administrative consoles.
- Consider IP binding for highly privileged sessions, with awareness of VPN and mobile limitations.

### Defend the Endpoint and Browser

- Patch browsers and block malicious extensions.
- Use content security policy to reduce cross-site scripting risk.
- Keep privileged browsing on a dedicated privileged access workstation, described in [[24-Session-Isolation|Session Isolation]].

### Detect and Respond

- Centralize application and identity provider logs.
- Alert on session reuse from multiple locations, especially for privileged accounts.
- Record administrative sessions as described in [[11-Session-Recording|Session Recording]] and [[41-Administrative-Session-Logging|Administrative Session Logging]].

## Incident Response

1. Identify the affected session and the identity it represents.
2. Revoke the session immediately at the identity provider and the application.
3. Determine how the reference was stolen: phishing proxy, endpoint malware, cross-site scripting, or log exposure.
4. Reset the user's password and revoke all active sessions if credential theft may also have occurred.
5. Review actions performed during the hijacked session for persistence or data access.
6. Check for created accounts, changed permissions, and new application tokens.
7. Patch the exposure, such as a missing cookie attribute or a vulnerable script.
8. Update detection rules and shorten session lifetimes for privileged roles.

> [!warning]+ Revoke everywhere
>
> Revoking a session in one application may not revoke it in others. Use the identity provider's session revocation where available, and rotate tokens that were issued.

## Advanced Considerations

### Bearer Tokens versus Sender-Constrained Tokens

A bearer token is like cash: whoever holds it can spend it. A sender-constrained token is like a cheque that names a payee. DPoP and mutual TLS provide that binding. For administrative APIs, sender-constrained tokens are a strong defense against token replay.

### OAuth and OIDC Context

Never describe OAuth 2.0 alone as an authentication protocol. It is an authorization framework. OpenID Connect adds authentication through the ID token. In both cases, access tokens authorize API calls and ID tokens prove authentication. Session hijacking against these systems targets the access token or the browser session with the identity provider. Treat token validation as mandatory: signature, issuer, audience, expiry, and nonce where applicable.

### Privileged Web Consoles

Administrative consoles are attractive targets because one session grants broad control. Place them behind a privileged access gateway, require step-up authentication, restrict source networks, and record the session. See [[12-Privileged-Access-Gateway|Privileged Access Gateway]].

### Detection Trade-offs

Session reuse detection produces false positives from VPNs and multi-device use. Focus on privileged sessions and on changes that happen immediately after the reuse, such as account creation. Behavioral context is more valuable than a single attribute change.

## Common Mistakes and Misconceptions

- Treating HTTPS as sufficient protection against session theft. Endpoint malware and phishing proxies bypass transport protection.
- Believing MFA protects an existing session. It protects sign-in, not replay of a token issued after sign-in.
- Logging session identifiers for debugging. This creates a new theft source.
- Using long-lived sessions for administrative consoles.
- Assuming a logout on one page ends the session everywhere.

## Relationship to Other Controls

Session hijacking is a form of credential misuse, so the broader context is [[28-Credential-Theft|Credential Theft]]. It relates to token theft in the Authentication domain note `Authentication/32-Session-Hijacking-and-Token-Theft.md` and to OAuth token handling in `OAuth2/31-Opaque-and-Bearer-Tokens.md` and `OAuth2/29-Sender-Constrained-Tokens-DPoP-mTLS.md`, referenced here as paths because they are outside this domain. Defensive implementation is in [[24-Session-Isolation|Session Isolation]], [[11-Session-Recording|Session Recording]], [[40-Temporary-Privileged-Access|Temporary Privileged Access]], and [[41-Administrative-Session-Logging|Administrative Session Logging]].

## Session Reference Anatomy

Different systems store session references in different ways. Understanding the format helps you design protection.

An opaque session identifier is a random string that maps to a server-side record. The server holds the state; the client holds only the identifier. Because the identifier is random and long, guessing it is impractical. Stealing it is the practical attack. A bearer token such as an OAuth 2.0 access token carries claims and is often a JSON Web Token. The resource server validates the signature and claims. A session cookie may be either of these, wrapped in attributes that control how the browser handles it.

The common property is that possession grants access. There is no second factor at request time. The identity was proven when the session was created, and every later request inherits that proof. This is why session lifetime matters as much as authentication strength.

## Adversary-in-the-Middle in Detail

A real-time adversary-in-the-middle proxy sits between the victim and the real service. The victim sees a convincing sign-in page. When the victim enters credentials and completes multi-factor authentication, the proxy relays each step to the real identity provider. The provider issues a session cookie or token. The proxy captures it and the victim is redirected to the real service, often unaware that anything happened.

This defeats many common MFA methods because the attacker does not need the one-time code. They need the session that was created after the code was accepted. Phishing-resistant authentication based on origin binding, such as WebAuthn, is a stronger defense because the credential will not authenticate to a fake origin.

Detection focuses on session context. A session created from an unusual address and immediately used from a different address is suspicious. A user agent that changes within a session is suspicious. A sign-in followed by immediate administrative action from a new device is suspicious. Combine these with identity provider telemetry.

## Sources of Web Session Cookie Theft

Cookies can be stolen from several places. Endpoint malware can read browser cookie stores because the browser must decrypt them to use them. Cross-site scripting can read cookies that are not marked HttpOnly. Adversary-in-the-middle proxies capture them in transit. Application logs can record them if headers are printed for debugging. Referrer headers can leak identifiers when URLs contain session data.

Each source has a direct control. Endpoint protection and privileged access workstations reduce malware exposure. HttpOnly blocks script access. HTTPS and certificate validation protect transit. Log redaction prevents accidental recording. Keeping session identifiers out of URLs prevents referrer leakage. Use several controls together because no single one covers every source.

## Secure Design Checklist

Use this checklist when reviewing an administrative web application:

1. Set HttpOnly on session cookies.
2. Set Secure so cookies travel only over HTTPS.
3. Set an appropriate SameSite value.
4. Regenerate the session identifier at authentication.
5. Set idle and absolute timeouts, short for privileged roles.
6. Invalidate the session on logout everywhere.
7. Never place session identifiers in URLs.
8. Redact cookies and tokens from logs.
9. Use sender-constrained tokens for APIs where possible.
10. Require step-up authentication for sensitive actions.
11. Bind administrative sessions to a managed device where feasible.
12. Forward session events to a central log store.

## Lab Scenario: Detecting Session Reuse

In an isolated lab application, sign in with a synthetic user and record the session identifier from the browser developer tools. Use that identifier from a second client on the same lab network. Observe how the application behaves and what appears in its logs. Then change the user agent and observe whether the application records it.

Next, enable a short idle timeout in the lab and wait for it to expire. Confirm that the identifier no longer works. Finally, change the session identifier at login and confirm that a pre-login identifier no longer works after authentication. Record each observation as your own lab result. Do not use any of this against a real service.

## Token Binding in Practice

Sender-constrained tokens address replay. With Demonstrating Proof of Possession, defined in RFC 9449, the client proves possession of a private key when it uses the token. A stolen token alone is not enough. Mutual TLS-bound tokens, defined in RFC 8705, bind the token to a client certificate. Both approaches change the attacker's cost from simple replay to stealing the key material as well.

These mechanisms require client and server support. Evaluate them for privileged APIs first, where the value is highest. For browser sessions that cannot use them, rely on short lifetimes, device binding, and monitoring.

## Design Review Questions

When reviewing an administrative web application, ask the following questions. Does every session cookie carry HttpOnly, Secure, and an appropriate SameSite attribute? Is the session identifier regenerated when authentication succeeds? What are the idle and absolute timeouts for a privileged session? Can a session be revoked centrally and immediately? Are cookies and tokens excluded from logs? Does the application use sender-constrained tokens for its APIs? Is step-up authentication required before sensitive actions? Can an administrative session be used from an unmanaged device?

Each question maps to a control described in this note. A "no" answer is not automatically a vulnerability, but it should be justified and documented. For privileged applications, the threshold for accepting a "no" should be high.

Consider the user experience too. Very short timeouts can push administrators to find workarounds, such as keeping a session alive with automated requests. Design re-authentication that is fast and phishing-resistant so that security does not encourage unsafe behavior. Hardware-backed authentication can make step-up both strong and quick.

Ask what happens after a hijack is detected. If the only response is to log the user out of one application, the attacker may still hold tokens for others. Central revocation at the identity provider is stronger. Document the revocation path and test it in the lab.


## Final Review Points

Session hijacking is different from credential theft in one important way. The attacker does not need to prove identity again; they reuse proof that was already accepted. This makes MFA at sign-in insufficient as a defense. Protection must act on the session itself through short lifetimes, cookie attributes, device binding, and revocation.

For administrative applications, treat the session as a privileged credential. Apply the same tiering thinking used for accounts: a privileged web session should be created from a managed device, expire quickly, and be recorded. Where the application supports sender-constrained tokens, prefer them over bearer tokens.

Detection is probabilistic. A location change or a user agent change is an indicator, not proof. Investigate with context: did the session perform sensitive actions immediately after the change, and does the source match the user's normal pattern? Combine signals rather than alerting on a single attribute.

In the lab, record the session identifier only in your own notes and never share it outside the isolated environment. Verify cookie attributes with the local check described earlier, and confirm that a session expires after the configured timeout. These two checks cover the most common failures.


## Summary

Session hijacking steals a live session reference and replays it, bypassing authentication and MFA. References include cookies and bearer tokens. Defenses set cookie attributes, bind tokens to clients, shorten lifetimes, protect endpoints, and monitor for reuse. Privileged web sessions deserve the same controls as privileged operating system sessions.

## References

- [MITRE ATT&CK: Web Session Cookie (T1550.004)](https://attack.mitre.org/techniques/T1550/004/) — The MITRE Corporation. Accessed 2026-11-27.
- [MITRE ATT&CK: Application Access Token (T1550.001)](https://attack.mitre.org/techniques/T1550/001/) — The MITRE Corporation. Accessed 2026-11-27.
- [IETF RFC 6750: The OAuth 2.0 Authorization Framework: Bearer Token Usage](https://www.rfc-editor.org/rfc/rfc6750) — IETF. Accessed 2026-11-27.
- [IETF RFC 9449: OAuth 2.0 Demonstrating Proof of Possession (DPoP)](https://www.rfc-editor.org/rfc/rfc9449) — IETF. Accessed 2026-11-27.
- [IETF RFC 8705: OAuth 2.0 Mutual-TLS Client Authentication and Certificate-Bound Access Tokens](https://www.rfc-editor.org/rfc/rfc8705) — IETF. Accessed 2026-11-27.
- [OWASP: Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
- [MDN: Set-Cookie header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie) — MDN Web Docs. Accessed 2026-11-27.
