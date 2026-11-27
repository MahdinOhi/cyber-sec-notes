---
title: Real-Time Phishing Proxies and MFA Relay
module: Identity and Access Management
category: Security
difficulty: Advanced
tags:
  - mfa
  - phishing
  - adversary-in-the-middle
  - relay
  - webauthn
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Real-Time Phishing Proxies and MFA Relay

> [!info]+ Key idea
>
> A real-time phishing proxy relays a victim's credentials and one-time code to the real service, then steals the session cookie. Manual-entry MFA cannot stop it. Origin-bound public-key authentication can.

## Introduction

Traditional phishing steals a password and uses it later. A real-time phishing proxy, often called an adversary-in-the-middle attack, sits between the victim's browser and the legitimate service. It forwards each request and response, so the victim sees a convincing copy of the real site while the attacker controls the connection. When the legitimate service asks for a second factor, the proxy displays the request to the victim and relays the answer.

This attack defeats every method that relies on a value the user types or approves without cryptographic binding. SMS codes, TOTP codes, HOTP codes, and push approvals all fail. The verifier receives correct factors from a session that the attacker controls.

NIST SP 800-63B states that authenticators involving manual entry of an authenticator output, including out-of-band and OTP authenticators, shall not be considered phishing-resistant because manual entry does not bind the output to the session being authenticated. An impostor verifier can relay the output and authenticate successfully.

This note explains the architecture at a conceptual level, the session theft that follows, detection opportunities, and defences. [[05-Phishing-Resistance]] explains the protocol property, and [[30-Phishing-and-AiTM]] in the Authentication domain covers the general attack class.

> [!warning+] Authorized scope
>
> This note describes the attack mechanism for defensive understanding. Do not build or operate a proxy against systems you do not own or have written permission to test. All examples use synthetic identities.

## Conceptual Architecture

The attack has four logical parts. A lure directs the victim to a domain controlled by the attacker. A relay component forwards HTTP requests to the real service. A session capture component records the authenticated cookie. A relay of responses returns the real site's pages to the victim.

The legitimate service sees a normal browser session originating from the proxy. It cannot tell that a human on a different device is driving the interaction.

```mermaid
sequenceDiagram
  participant V as Victim browser
  participant P as Attacker proxy
  participant S as Real service
  V->>P: Request to fake domain
  P->>S: Forward request
  S-->>P: Login page
  P-->>V: Display login page
  V->>P: Submit username and password
  P->>S: Forward credentials
  S-->>P: Request second factor
  P-->>V: Display second factor request
  V->>P: Submit code or approval
  P->>S: Forward second factor
  S-->>P: Authenticated session cookie
  P->>V: Store cookie and show an error or redirect
```

The final step is important. The proxy keeps the cookie and may show the victim a failed login or a redirect. The victim often does not notice that anything was stolen.

## Why Manual-Entry MFA Fails

A one-time code proves knowledge of a value generated from a shared secret. It does not prove that the code was entered on the legitimate origin. The attacker can ask the real service for a code challenge, display the same challenge on the fake page, and forward the answer.

Push approval with number matching improves the situation by forcing the user to move a value between channels. But a proxy can display the same value on the fake page, so the user still completes the correct interaction. The approval is bound to the login session, and the login session is the attacker's session.

SMS has the same weakness plus the SIM swap risk described in [[21-SIM-Swapping-and-OTP-Interception]].

> [!important]+ The binding question
>
> Ask what the authenticator output is bound to. A code is bound to a secret and a time or counter. A WebAuthn assertion is bound to a relying party identifier. Only the latter stops a relay to a different origin.

## What WebAuthn Changes

During registration, the authenticator stores a credential scoped to a relying party identifier. During authentication, the browser supplies the caller's origin. If the origin does not match, the authenticator produces no signature.

The fake domain cannot obtain an assertion for the real RP ID, even if it relays every message. This is verifier name binding. Client-authenticated TLS provides the stronger channel binding alternative. [[10-Hardware-Security-Keys]] and [[11-Smart-Cards-and-Certificate-MFA]] cover both.

A synced passkey is also phishing resistant, because the credential is still scoped to an RP ID. Its key is exportable, so it cannot be used at AAL3, but it defeats relay. [[23-Passkeys]] in the Authentication domain explains the model.

## Session Theft After Authentication

The immediate goal of the proxy is the session cookie. Once the attacker has it, MFA no longer matters for that session. The attacker can replay the cookie in a different browser and perform actions.

Defences after authentication include the following.

Bind the session to properties that are hard to transfer, such as a device certificate or a token with proof of possession. OAuth 2.0 sender-constrained tokens serve a similar purpose for API access; RFC 9700 describes DPoP and mTLS-bound tokens.

Rotate the session identifier at login and again at privilege change. Set secure, HTTP-only, and same-site cookie attributes. Shorten session lifetime for privileged roles.

Require step-up for sensitive actions. An attacker with a stolen cookie cannot produce a fresh WebAuthn assertion.

Monitor for session reuse from a different device, address, or geography. Treat a change as a signal for step-up, not as proof.

## Detection Opportunities

Proxy attacks leave traces, though no single trace is conclusive.

TLS and certificate metadata may show a recently registered domain or a certificate issued close to the attack time. This is a network-level indicator, not available to every application.

Application logs may show a login from a new browser fingerprint followed immediately by a sensitive action. The user agent and screen properties may differ from the victim's usual device.

Impossible travel is noisy but useful. A session that appears in two distant locations within minutes deserves scrutiny.

Challenge patterns may show a request from one address and a code submission from another, if the proxy and victim use different network paths. Many proxies relay through the victim's browser, so this signal is not reliable.

Post-authentication behaviour is the strongest source. Bulk export, recovery address changes, new factor binding, and privilege changes soon after a login should trigger alerts and step-up. [[03-Step-Up-and-Adaptive-Authentication]] describes the policy layer.

## Comparison with Other Attacks

| Attack | What is stolen | MFA bypass mechanism |
|---|---|---|
| Password phishing | Password only | Reuse later |
| Real-time proxy | Password, code, and session | Live relay |
| MFA fatigue | Approval | Repetition and user exhaustion |
| SIM swap | Delivery channel | Redirect SMS |
| Recovery abuse | Control of recovery method | Reset without factors |
| Endpoint malware | Session or keys | Local access |

Phishing-resistant authentication addresses the proxy row directly and the fatigue row indirectly. It does not address endpoint malware after authentication.

## Defensive Architecture

A layered design combines several controls.

Use WebAuthn or client-certificate authentication for privileged access. Offer it to all users as the phishing-resistant option required at AAL2.

Keep sessions short for high-value roles and bind them to device signals where practical.

Require fresh proof for sensitive actions through step-up.

Monitor and alert on post-authentication anomalies.

Provide a user reporting path for suspicious login pages and unexpected prompts.

Educate users that the browser, not the URL they typed, checks the site identity for origin-bound credentials. That message is accurate and reduces blame.

## Incident Response

When a proxy attack is confirmed, revoke the affected sessions immediately. Reset the password, because the attacker holds it. Review factor binding and recovery changes during the attack window. Notify the subscriber and explain what happened without blaming them for being deceived.

Search for other accounts that used the same fake domain or source address. Proxy campaigns usually target many users. Revoke sessions in bulk where evidence supports it.

Preserve logs with timestamps, source addresses, user agents, and action names. Do not log codes or session tokens.

## Worked Scenarios with Synthetic Identities

Scenario one: `ada.lovelace@example.test` uses password plus TOTP. An attacker relays both through a proxy and steals the session. The service has no step-up, so a bulk export succeeds. The lesson is that correct factors do not guarantee a legitimate session.

Scenario two: `grace.hopper@example.test` uses a device-bound WebAuthn key. The proxy relays the login page but cannot obtain a signature for the real RP ID. No session is created.

Scenario three: `alan.turing@example.test` uses a synced passkey and a stolen session from a separate malware infection. The passkey stopped the relay, but the malware acted inside the session. Step-up and authorization checks limited the damage.

## Deep Dive into Relay Mechanics and Defensive Layering

The defining feature of a real-time proxy is that the attacker does not need the secrets. They need the victim to complete a legitimate authentication while connected to the attacker. Every manual-entry method fails under that condition, because the output is valid for the attacker's session.

This is different from credential theft. A stolen password can be reused later, so organisations can detect unusual timing or location. A relayed authentication happens immediately, from a session that looks legitimate to the verifier. The only reliable defence at authentication time is a protocol that binds the output to the verifier.

NIST SP 800-63B states that manual entry of an authenticator output does not bind it to the specific session being authenticated. It therefore excludes OTP and out-of-band authenticators from phishing resistance. [[05-Phishing-Resistance]] explains the two recognised binding methods.

### Layering Model

A layered defence has three rings. The authentication ring uses WebAuthn or client certificates to stop relay. The session ring uses short lifetimes, secure cookie attributes, and device binding to limit stolen cookies. The action ring uses step-up, transaction signing, and authorization checks to limit damage after a session is stolen.

No ring is sufficient alone. WebAuthn does not protect a session stolen by endpoint malware. Session binding does not stop an attacker who controls the browser. Step-up with TOTP does not stop a relay. Use all three for high-value systems.

OAuth 2.0 provides a parallel. RFC 9700 requires refresh tokens for public clients to be sender-constrained or rotated. Sender-constrained tokens stop an attacker who steals only the token string. They do not stop an attacker who phishes an authorization code with a public client. [[29-Sender-Constrained-Tokens-DPoP-mTLS]] in the OAuth 2.0 domain covers the mechanism.

### Worked Scenarios with Synthetic Identities

Scenario one: `grace.hopper@example.test` uses password plus TOTP. A proxy relays both and steals the cookie. There is no step-up. The attacker exports data. The design failed at the authentication ring and had no action ring.

Scenario two: `ada.lovelace@example.test` uses a device-bound WebAuthn key. The proxy cannot obtain an assertion for the real RP ID. No session is created. The authentication ring stopped the attack.

Scenario three: `alan.turing@example.test` uses a synced passkey, which is origin bound. A separate malware infection steals the session cookie after authentication. The attacker requests a sensitive action. Step-up with a fresh WebAuthn assertion is required. The attacker cannot produce it. The action ring limited the damage.

### Detection Signals in Detail

Certificate transparency logs can reveal a newly issued certificate for a look-alike domain. This is a network-level signal and requires threat intelligence. Domain age and hosting provider reputation can help but produce false positives.

Application logs may show a user agent that differs from the user's usual browser, a session that changes IP address, or a login followed immediately by a privileged action. Correlate these signals rather than treating one as proof.

Challenge patterns are weak signals. Many proxies relay through the victim's browser, so the challenge and submission appear to come from the same address. Do not rely on that check.

Post-authentication behaviour is the strongest source. Recovery address changes, new factor bindings, bulk exports, and role changes in the first minutes after login are the attacker's objectives. Alert on them.

### Response Checklist

Revoke sessions, reset passwords, review bindings and recovery events, notify subscribers, and search across accounts for the same domain or source range. Preserve logs. Treat any new factor bound during the incident window as malicious until proven otherwise.

### Standards Mapping

NIST SP 800-63B requires a phishing-resistant option at AAL2 and phishing resistance at AAL3. WebAuthn Level 3 provides verifier name binding through the RP ID. Client-authenticated TLS provides channel binding through a signature over handshake messages. NIST considers channel binding stronger because it is not vulnerable to certificate misissuance.

RFC 9700 is the current OAuth 2.0 Security Best Current Practice. It addresses code injection, mix-up attacks, and sender-constrained tokens. These controls operate at the token layer and complement authentication hardening.

### Testing in an Authorized Lab

A lab may simulate relay by using two browser instances and manually forwarding values, all with synthetic accounts. Never automate against a system you do not own. The test should assert that TOTP fails under relay, that WebAuthn succeeds in stopping it, and that step-up protects a sensitive action after session theft.

## Additional Defensive Layering Notes

The relay attack is a session problem as much as an authentication problem. The attacker's goal is the cookie or token created after successful MFA. Short session lifetimes reduce the value. Secure cookie attributes reduce theft through scripts. Device binding raises the cost of replay. Step-up for sensitive actions limits damage when a cookie is stolen.

Bound sessions to device properties where practical. A client certificate or a token with proof of possession cannot be replayed from a different device. RFC 9700 describes sender-constrained tokens for OAuth 2.0. Those controls operate after authentication and complement origin-bound login.

Authentication intent helps but does not solve relay. A user who touches a key on a fake origin still produces no signature, because the browser enforces the origin check. A user who types a TOTP code produces a valid value that the proxy relays. The difference is binding, not intent.

Detection should emphasise post-authentication behaviour. Recovery address changes, new factor bindings, bulk exports, and role changes in the first minutes after login are high-value signals. A new browser fingerprint or an unusual source address adds context. No single signal is conclusive; combine them.

Certificate transparency and domain age can reveal look-alike domains, but they are network-level indicators and produce false positives. Use them as threat intelligence rather than as a direct access decision. NIST requires assessment of fraud indicators for efficacy and negative impact.

Response should revoke sessions, reset passwords, review bindings, and notify subscribers. Search across accounts for the same domain or source range. Treat any factor bound during the incident window as malicious until proven otherwise. Preserve logs with timestamps and user agents but without codes or tokens.

## Case Studies and Response Exercises

Exercise one uses `ada.lovelace@example.test` with password plus TOTP. A lab proxy relays both values and captures the session cookie. The attacker then performs an export. The team records that MFA was technically correct and still failed to protect the action.

Exercise two uses `grace.hopper@example.test` with a device-bound WebAuthn key. The proxy relays the page but cannot obtain an assertion for the real RP ID. No session is created. The team records that origin binding broke the relay.

Exercise three uses `alan.turing@example.test` with a synced passkey and a stolen session from endpoint malware. The passkey defeated relay but not local compromise. Step-up with a fresh assertion protected the sensitive action. The team records that different rings of the defence stopped different attacks.

All exercises use synthetic accounts and a local proxy. Do not automate against systems you do not own or have written permission to assess.

### Signal Catalogue

Catalogue the signals available to the defender. New browser fingerprint, source address change, session creation followed by recovery change, new factor binding within minutes, bulk export, and privileged role change. For each signal, state the action: alert only, require step-up, or deny. An alert-only signal is appropriate when false positives are high.

Certificate transparency, domain age, and threat intelligence about look-alike domains belong to the network layer. They are useful for blocking known campaigns but should not be the sole basis for denying a login. Combine them with application signals.

### Prevention Checklist

Require a phishing-resistant option at AAL2 and phishing resistance for privileged roles. Keep sessions short and bound to device properties where practical. Use step-up for sensitive actions. Validate WebAuthn responses fully. Never accept an assertion without checking origin, challenge, signature, flags, and RP ID.

### Residual Risk Statement

Endpoint compromise after authentication cannot be solved by WebAuthn alone. An attacker who controls the browser can act in the session after a legitimate touch. The defence shifts to transaction binding, step-up, and authorization checks. [[03-Step-Up-and-Adaptive-Authentication]] describes the policy layer.

## Additional Notes on Programme Governance

Write a threat model entry specifically for live relay. Many models list phishing as a generic risk and miss the difference between stealing a password and relaying an entire session. The controls differ. Record that manual-entry factors cannot stop relay and that only origin or channel binding can.

Include the proxy scenario in the method selection process. When a team proposes TOTP for a sensitive application, ask what happens when a proxy relays it. If the answer is step-up with TOTP, the design has not improved. The correct answer is WebAuthn with user verification.

Review session policy alongside authentication policy. Short lifetimes, secure cookie attributes, device binding, and session revocation all reduce the value of a stolen cookie. [[03-Step-Up-and-Adaptive-Authentication]] explains how to require fresh proof for sensitive actions.

Include relay in incident response training. Staff should know that a successful MFA event is not proof of a legitimate user. Ask about unexpected prompts, review the user agent, and check for immediate sensitive actions.

## Last Review Point

A relay defeats every factor whose output the user types or approves without cryptographic binding. WebAuthn and client-authenticated TLS bind the output to the verifier and stop it. Keep sessions short and bound, require step-up for sensitive actions, and monitor post-authentication behaviour. A successful MFA event is not proof of a legitimate user when a proxy is in the path.

## Additional Review Material

Consider the case where the fake site uses a valid TLS certificate. Users cannot distinguish it by looking for a lock icon. Origin-bound credentials still work because the browser compares the origin to the stored RP ID, not to the user's perception of the brand. This is why the protocol property matters more than user vigilance.

Consider the case where the attacker registers a credential first. A malicious registration during a stolen high-assurance session gives the attacker a phishing-resistant credential of their own. Registration must therefore require strong assurance, a proof of possession, and notification. [[25-TOTP-Enrollment-Flow]] describes the same principle for TOTP.

Consider the case where the application falls back to email on WebAuthn failure. An attacker who can cause the failure gains a weaker path. Policy must forbid silent fallback. Log every method change so downgrade attempts are visible.

Consider the case where the victim closes the browser after the fake login. The attacker still holds the cookie. Session revocation on suspicious signals is therefore essential. A short session lifetime reduces the window but does not remove the need for monitoring.

## Closing Summary Extension

A final point about assurance claims: a successful MFA event should be recorded with the method that produced it. If a session says only that MFA succeeded, a downstream service cannot tell whether the method was phishing resistant. Store the factor categories and the authenticator properties in the session record. Step-up decisions then have the information they need. [[04-Authentication-Assurance-Levels]] explains how assurance travels with a session.

## Final Validation Note

Before closing the review, confirm that the incident runbook treats a successful login as a possible compromise. Many runbooks start investigating only after a user reports a problem. A proxy attack often produces no immediate report. Search proactively for sessions with rapid sensitive actions and for factor bindings close to login time. [[20-MFA-Fatigue]] describes the related pattern of approval after a burst.

## Summary

Real-time phishing proxies relay credentials and one-time codes to the legitimate service and steal the resulting session. Manual-entry methods cannot stop them. WebAuthn origin binding and client-authenticated TLS channel binding do. Defend in depth with short bound sessions, step-up for sensitive actions, and monitoring of post-authentication behaviour. Continue with [[05-Phishing-Resistance]], [[30-Phishing-and-AiTM]] in the Authentication domain, and [[20-MFA-Fatigue]].

## References

- [NIST Special Publication 800-63B, Digital Identity Guidelines: Authentication and Authenticator Management](https://pages.nist.gov/800-63-4/sp800-63b.html) — NIST. 2025. Accessed 2026-11-27.
- [WebAuthn Level 3](https://www.w3.org/TR/webauthn-3/) — W3C. 25 August 2026. Accessed 2026-11-27.
- [RFC 9700: Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [CISA: Multi-Factor Authentication guidance](https://www.cisa.gov/resources-tools/resources/multi-factor-authentication) — CISA. Accessed 2026-11-27.
- [OWASP Multifactor Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
- [FIDO2: Web Authentication and Client to Authenticator Protocol](https://fidoalliance.org/fido2/) — FIDO Alliance. Accessed 2026-11-27.
