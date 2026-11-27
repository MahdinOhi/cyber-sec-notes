---
title: Integrated Windows Authentication
module: Identity and Access Management
category: SSO
difficulty: Intermediate
tags:
  - sso
  - integrated-windows-authentication
  - iwa
  - negotiate
  - ntlm
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - Microsoft Learn Windows authentication
  - RFC 4120 Kerberos V5
  - RFC 4559 SPNEGO
---

# Integrated Windows Authentication

> [!info]+ Key idea
>
> Integrated Windows Authentication lets a browser use a user's existing Windows credentials to sign into an intranet site. It negotiates Kerberos where possible and can fall back to the weaker NTLM protocol.

## Why this note exists

A user signs in to their workstation and opens an internal site. No login page appears. The site knows who they are. This behaviour is convenient and common. It is also easy to misconfigure.

This note explains what Integrated Windows Authentication, shortened to IWA, really is. It covers negotiation, Kerberos and NTLM, browser zone configuration, and the risks of silent authentication.

## Definition

Integrated Windows Authentication is a method where a browser and a web server exchange authentication information using the user's Windows credentials. No login form is shown. The credentials come from the current Windows logon session.

IWA is not a single protocol. It is a negotiation framework. Two mechanisms are common.

- Kerberos provides mutual authentication and tickets. See [[15-Kerberos-SSO]].
- NTLM is an older challenge-response protocol. It is considered legacy.

The framework is often called Negotiate. It uses a protocol called SPNEGO, the Simple and Protected GSSAPI Negotiation Mechanism, defined in RFC 4559. SPNEGO lets client and server agree on a mechanism.

> [!warning]+ Prefer Kerberos over NTLM
>
> NTLM does not provide mutual authentication and is vulnerable to relay attacks. A design should prefer Kerberos and monitor for NTLM fallback. See the Active Directory category of this domain.

## How IWA works

The flow follows a challenge-response pattern.

1. A browser requests a protected page from an intranet web server.
2. The server responds with a 401 status and a `WWW-Authenticate` header. The header advertises Negotiate and possibly NTLM.
3. The browser obtains a token from the Windows security subsystem. This may be a Kerberos AP-REQ or an NTLM response.
4. The browser sends the token in an `Authorization` header.
5. The server validates the token. For Kerberos it decrypts the service ticket. For NTLM it completes the challenge-response exchange.
6. On success the server creates an application session and returns the page.

The user sees no prompt because the browser uses the current logon session. If the server is not trusted or the mechanism fails, a prompt may appear.

## Authentication sequence diagram

The diagram below shows the IWA exchange with Kerberos.

```mermaid
sequenceDiagram
  participant B as "Browser"
  participant S as "Intranet web server"
  participant K as "Key Distribution Centre"
  B->>S: "GET protected page"
  S->>B: "401 with Negotiate challenge"
  B->>K: "Request service ticket"
  K->>B: "Service ticket"
  B->>S: "Authorization header with ticket"
  S->>S: "Validate ticket"
  S->>B: "200 with page and session cookie"
```

## Browser intranet zone

Browsers decide whether to send Windows credentials automatically based on a zone. Microsoft browsers use the Local Intranet zone. A site in the Internet zone may trigger a prompt or withhold credentials.

An administrator can configure zone membership through Group Policy. A common practice is to add internal hostnames to the intranet zone.

This configuration is a security boundary. If a public hostname is added to the intranet zone, the browser may send credentials to a site that imitates the intranet. An attacker who controls that site can capture the authentication token. The zone list should be narrow and reviewed.

## Kerberos versus NTLM in IWA

| Aspect | Kerberos | NTLM |
|---|---|---|
| Mutual authentication | Yes | No |
| Credential on the wire | Ticket | Challenge response |
| Requires KDC access | Yes | No |
| Relay resistance | Stronger | Weaker |
| Current status | Preferred | Legacy |

A server that advertises only NTLM is a risk. A server that advertises Negotiate should select Kerberos when possible.

A fallback to NTLM may happen when Kerberos fails. Common causes include a missing service principal name, a DNS issue, or clock skew. A lab should check these before accepting fallback.

## IWA and SSO

IWA provides SSO inside a Windows domain. The user authenticates once at the workstation. The browser then uses the logon session for intranet sites.

IWA does not provide web SSO across the public internet. It needs domain membership and often a direct path to a domain controller.

An IdP can bridge IWA into web SSO. The IdP accepts a validated Windows identity and issues a SAML assertion or OpenID Connect token. Applications trust the IdP. See [[08-Enterprise-and-Desktop-SSO]].

## Security analysis

Spoofing: an attacker relays a token to a server that does not provide mutual authentication. Kerberos and extended protection reduce this.

Tampering: tokens are protected by the mechanism. TLS protects the channel.

Repudiation: log the principal and the mechanism at the server. A record that says only `authenticated` is weak.

Information disclosure: a verbose error reveals account existence. Use generic errors.

Denial of service: a server flooded with authentication requests. Rate limit at the edge.

Elevation of privilege: an attacker uses a stolen ticket. Short lifetimes and account state checks help.

Residual risk includes a malicious insider who controls a site in the intranet zone. Zone configuration must be controlled.

## Practical example: reading the authentication header

A web server log may record the authentication scheme without recording the token. The following text shows a synthetic log line shape.

```text
2026-11-27T09:15:22Z method=GET path=/dashboard auth=Negotiate result=success principal=synthetic-user-07
```

Purpose: the line records an IWA authentication without storing the token. Prerequisites: a lab web server configured to log headers safely. Dependencies: none. All values are synthetic.

A Python script can summarise the mechanism used.

```python
import os

path = os.environ["LAB_AUTH_LOG"]
with open(path, encoding="utf-8") as handle:
    lines = handle.readlines()

schemes = {}
for line in lines:
    for part in line.split():
        if part.startswith("auth="):
            scheme = part.split("=", 1)[1]
            schemes[scheme] = schemes.get(scheme, 0) + 1

print("schemes:", schemes)
```

The script counts authentication schemes in the log. Expected output is a dictionary such as `{'Negotiate': 12}`. A high count of `NTLM` should trigger investigation. Security considerations: the log must never contain full tokens. Limitations: the script assumes a simple log format.

> [!note]+ Code validation status
>
> The script is marked NOT_TESTED because it was not executed here. Output is illustrative.

## Common mistakes

- Adding broad domains to the intranet zone.
- Accepting NTLM without monitoring.
- Missing service principal names.
- Ignoring clock skew.
- Treating an IWA login as a fresh authentication for a sensitive action.
- Assuming IWA works outside the domain.

## Negotiation in detail

The Negotiate header allows more than one mechanism. The browser and server exchange tokens until one succeeds. This is the SPNEGO process.

A server sends a token that lists supported mechanisms. The browser selects one and replies with a token for it. If the mechanism fails, negotiation may continue with the next one.

A design should make the preferred mechanism explicit. A server that accepts NTLM when Kerberos should work is hiding a configuration problem. A log that records the chosen mechanism makes this visible.

## Extended protection

Extended protection for authentication binds the authentication exchange to the TLS channel. It prevents an attacker from relaying credentials to a different server. This is a defence against man-in-the-middle relay attacks.

A deployment should enable extended protection where supported. It works with integrated authentication on Windows servers. A lab should test application compatibility before enabling it in production.

## Credential guard and derived credentials

Credential Guard isolates derived credentials in a protected part of memory. This makes pass-the-hash attacks harder. It is available on modern Windows editions.

IWA relies on the current logon session. An attacker with access to that session may use its credentials. Endpoint protection is therefore part of the IWA security model.

## Real-world scenario: the intranet portal

A company hosts an intranet portal on Windows. The browser is configured to treat the portal address as a local intranet site. A user opens the portal. The browser obtains a service ticket and sends it. The server validates it and creates a session. No prompt appears.

One day the server's service principal name is duplicated on another account. Kerberos fails. The server falls back to NTLM. Users still sign in silently, but assurance drops. Logs show the change. An administrator fixes the SPN and fallback stops.

This scenario shows why monitoring the mechanism matters. Silent login does not guarantee strong authentication.

## Comparison with web SSO

| Aspect | IWA | SAML / OIDC |
|---|---|---|
| User prompt | None inside domain | IdP login page or silent session |
| Network | Internal domain | Public internet possible |
| Trust anchor | Domain and KDC | Signing keys and metadata |
| Credential at application | Windows token | Signed assertion or token |
| Revocation | Ticket and account state | Session revocation and logout |

## Operational checklist

Before go-live, confirm unique service principal names, synchronised clocks, a narrow intranet zone, Kerberos preferred over NTLM, extended protection enabled, logs recording the mechanism, and an IdP bridge if web applications are involved.

## Common mistakes revisited

- Treating silent login as strong authentication.
- Allowing fallback without an alert.
- Widening zone membership to solve a prompt problem.
- Logging full authorization headers.
- Forgetting that IWA does not reach public cloud applications.

## Step-up and sensitive actions

An IWA login happens at workstation sign-in. It may be hours old when a user reaches a sensitive action. The authentication time is not fresh.

An application that needs stronger proof should request step-up. It can redirect to an IdP that requires MFA. The IdP returns a signed context showing a fresh strong method. The application grants the sensitive action only after that.

This pattern avoids treating a stale desktop login as sufficient for every action. See the MFA category of this domain.

## Troubleshooting guide

A common set of symptoms points to specific causes.

- A login prompt appears instead of silent login. Check the browser zone and server headers.
- Kerberos fails and NTLM is used. Check service principal names, DNS, and clock skew.
- All logins fail after a password change. Check the KDC and replication.
- A user from another domain cannot sign in. Check trust and realm configuration.
- A proxy changes the host header. Check the service principal name against the actual host.

A structured checklist resolves most issues faster than trial and error.

## Key takeaways

Four rules cover IWA. It reuses the Windows logon session. It negotiates Kerberos first and NTLM second. Browser zone configuration is a security boundary. Monitoring the mechanism is essential.

## Lab exercise

A learner can build a lab with a Windows domain, a member server running IIS, and a domain-joined client. The steps are as follows.

1. Create a synthetic user and a service account.
2. Register a unique service principal name for the web service.
3. Configure IIS to accept Negotiate authentication.
4. Add the lab hostname to the browser intranet zone.
5. Sign in as the synthetic user and open the site. Confirm no prompt.
6. Inspect server logs to confirm the mechanism was Kerberos.
7. Remove the service principal name and repeat. Confirm fallback to NTLM.
8. Restore the configuration.

Do not connect this lab to a production domain. Record which log fields revealed the mechanism.

## Closing perspective

IWA is convenient because it removes a prompt. That convenience depends on a carefully managed domain. A team that monitors the chosen mechanism gets the benefit without silently losing assurance.

## Relationship to other notes

IWA is the browser face of Kerberos. See [[15-Kerberos-SSO]] for the ticket protocol and [[08-Enterprise-and-Desktop-SSO]] for the desktop context. A bridge to web applications is described in [[06-Centralized-IdP]]. Comparison with other protocols appears in [[17-SSO-Protocol-Comparison]].

## Removal of legacy mechanisms

A long-term goal is to remove NTLM where possible. Steps include fixing service principal names, moving applications to Kerberos, and monitoring until NTLM volume is negligible. Some applications cannot be migrated. Those should be isolated and monitored.

A NTLM removal project is also a discovery project. It finds applications that silently depend on weak authentication. That visibility is valuable even before removal is complete.

## Final checklist

Confirm Kerberos is preferred, NTLM is monitored, zone membership is narrow, extended protection is enabled, logs record the mechanism, and step-up exists for sensitive actions. A missing item is a risk to track.

## Final perspective

IWA is a useful tool inside a domain. It is not a general web SSO solution. Used with Kerberos and good zone hygiene, it gives strong silent login. Used with NTLM and a broad zone, it becomes a risk.

## Extended discussion

This section covers negotiation, extended protection, credential guard, and troubleshooting.

### Negotiation in detail

The Negotiate header allows more than one mechanism. The browser and server exchange tokens until one succeeds. A server that accepts NTLM when Kerberos should work is hiding a configuration problem. Log the chosen mechanism.

### Extended protection

Extended protection binds the authentication exchange to the TLS channel. It prevents credential relay. A deployment should enable it where supported and test compatibility first.

### Credential guard

Credential Guard isolates derived credentials in protected memory. This makes pass-the-hash harder. Endpoint protection is part of the IWA security model.

### Troubleshooting

A prompt instead of silent login points to zone or header configuration. Kerberos falling back to NTLM points to SPNs, DNS, or clock skew. All logins failing after a password change points to the KDC. A cross-domain failure points to trust.

### Step-up

An IWA login may be hours old. A sensitive action should require fresh proof. The application redirects to an IdP that requires MFA. The returned context is signed.

### Legacy removal

A long-term goal is removing NTLM. Fix SPNs, move applications to Kerberos, and monitor until volume is negligible. Isolation and monitoring cover what cannot be migrated.

## Additional depth

The theme of Integrated Windows Authentication benefits from a closer look at how the pieces fit together. This section consolidates the practical lessons and common pitfalls.

### Principles

Start with the trust boundary. Every SSO design has a central authority and several relying parties. The authority authenticates. The relying parties validate proof. The boundary between them is where security lives.

Validate everything. A signature confirms integrity but not intent. The issuer must be expected. The audience must match. The time window must be current. The request binding must be present. Each check narrows what the system accepts.

Keep sessions separate. The central session and each application session are different records with different lifetimes. Ending one does not end the others. Logout and revocation must reach every layer.

Use least privilege. Trust one issuer per application. Request only needed scopes. Release only needed attributes. Remove stale federation links and retired clients.

### Common failure patterns

Configuration errors cause most incidents. A wildcard redirect address, a wrong issuer, a missing nonce check, or a stale certificate produces either an outage or a vulnerability. A change process with review prevents many of these.

Time errors are frequent. Clock drift invalidates proof. A small bounded leeway helps but cannot hide large drift. Synchronise clocks across all participants.

Revocation is often incomplete. Disabling an account stops new logins but not existing sessions. A complete response ends sessions, revokes tokens, signals applications, and rotates keys when needed.

### Operational practice

Maintain an inventory. Record the issuer, client identifiers, redirect addresses, key sources, and logout endpoints for every application. A missing entry becomes an incident.

Export logs. An attacker who controls one component should not erase evidence. Join records with a correlation identifier. Filter tokens and secrets.

Test regularly. Exercise login, silent login, logout, revocation, and key rotation in a lab. Negative tests matter more than positive ones because they prove the boundaries work.

### Security analysis using STRIDE

Spoofing is addressed by signatures, issuer checks, and protected cookies. Tampering is addressed by signatures and exact matching. Repudiation is addressed by complete logs. Information disclosure is addressed by attribute minimisation and log filtering. Denial of service is addressed by rate limits and redundant instances. Elevation of privilege is addressed by audience checks and tenant filters.

Residual risk remains. A compromised central authority can issue valid proof. Short sessions and step-up authentication limit the damage. No protocol removes the need to protect the authority.

### Practical verification

A lab should confirm the following behaviours.

1. A valid authentication creates exactly one central session and one session per application.
2. A second application signs in silently.
3. Invalid proof is rejected and creates no session.
4. A changed issuer, audience, or request binding is rejected.
5. Logout reaches every session when configured.
6. A disabled account loses new access and its sessions end.
7. Logs contain the correlation identifier and no secrets.

Each result should be recorded. A failed check is a finding to resolve.

### Advanced considerations

At scale, automation matters. Provisioning creates accounts. Reconciliation finds orphans. Key rotation runs on a schedule. Analytics detect unusual patterns. A manual process does not scale and drifts over time.

In a Zero Trust design, SSO supplies identity and authentication context. A policy engine combines that with device and network signals. SSO is one input, not the whole decision.

Migration is gradual. Applications move one at a time. A broker can translate protocols. A recorded owner and a rollback path keep the migration safe.

### Deep reference

This section consolidates the working knowledge needed to operate and review SSO safely. It is written as a reference so a reader can return to it when configuring a system.

### Reference model

An SSO system has one authentication authority and several relying applications. The authority holds the credential and decides whether a user is genuine. It issues proof in a format the applications can verify. The applications consume the proof and create local state.

The models differ in the form of proof. A SAML assertion is a signed XML document. An OpenID Connect ID token is a signed JSON Web Token. A Kerberos ticket is encrypted for a service. Integrated Windows Authentication carries a negotiated token in HTTP headers. OAuth 2.0 access tokens authorize API calls but do not authenticate a user.

Regardless of format, proof must be validated. Validation means checking integrity with a signature or encryption, checking the issuer, checking the audience, checking the time window, and checking the request binding. A system that skips a check accepts proof it did not intend to accept.

### Session model

Authentication creates a central session. Each application creates its own session. The sessions are independent records with independent lifetimes. The browser holds cookies scoped to different domains.

The central session enables silent sign-on. When a user visits a new application, the IdP can issue proof without a prompt. This is convenient and risky. A stolen central cookie reaches many applications.

Logout and revocation must reach every session. A logout at one application ends only that session. A logout at the IdP can signal all applications. An incident requires immediate revocation at every layer.

### Cookie model

A session cookie carries an opaque identifier. It should be Secure so it travels only over HTTPS. It should be HttpOnly so scripts cannot read it. It should use a SameSite value that supports the flow without allowing cross-site abuse. It should be scoped to the exact host.

Rotation replaces the identifier at authentication and at step-up. A replayed old identifier should be rejected. Logout clears the cookie and destroys the server record.

### Timeout model

An idle timeout ends an abandoned session. An absolute timeout caps total lifetime. Both are needed. A background poll should not reset the idle timer. A warning may let a user extend within the absolute ceiling.

Token lifetimes are separate from session timeouts. A token bounds proof. A session bounds local state. A refresh token has its own lifetime. A design should document all timers.

### Trust model

Trust is configured, not assumed. An application pins one issuer and one audience. A federation link has an owner and a review date. A client registration lists exact redirect addresses. A key set is fetched from a known source and cached with a bounded lifetime.

Excessive trust is a common flaw. Accepting any issuer, ignoring the audience, or keeping a stale federation link widens the accepted proof. Least privilege applies to trust.

### Threat model

Use STRIDE as a checklist. Spoofing means forged proof or stolen identifiers. Tampering means changed messages. Repudiation means missing records. Information disclosure means leaked attributes or secrets. Denial of service means an unavailable authority. Elevation of privilege means proof accepted for the wrong audience or tenant.

Mitigations map to these threats. Signatures and issuer checks address spoofing. Exact matching and encryption address tampering. Complete logs address repudiation. Attribute minimisation and log filtering address disclosure. Redundancy and rate limits address denial of service. Audience checks and tenant filters address elevation.

### Detection model

A detection programme watches authentication rates, failure reasons, new client registrations, certificate changes, key use, and cross-application activity. A correlation identifier joins records across systems. Logs are exported so one compromised component cannot erase evidence.

Alerts should be tuned to a baseline. A single unusual login may be normal. A burst of failures or a new wildcard redirect is not.

### Incident model

An incident response follows a sequence. Contain the affected component. Preserve evidence. Determine whether keys were exposed. Rotate keys if needed. End sessions. Revoke tokens. Signal applications. Rebuild from a clean state. Review logs.

A team should practice rotation and revocation before an incident. A lab makes the steps familiar.

### Verification checklist

1. Confirm the issuer and audience in proof.
2. Confirm signature validation with the correct key.
3. Confirm state and nonce binding.
4. Confirm exact redirect matching.
5. Confirm cookie attributes.
6. Confirm both session timeouts.
7. Confirm logout propagation.
8. Confirm revocation reaches every layer.
9. Confirm logs contain no secrets and share a correlation identifier.
10. Confirm negative tests are rejected.

### Operational checklist

Maintain an inventory of applications, issuers, clients, redirects, keys, and logout endpoints. Review federation links quarterly. Rotate keys with overlap except during compromise. Patch the IdP. Test backup and restore. Train administrators on phishing resistance.

### Scale considerations

At scale, automate provisioning and reconciliation. Use shared session storage. Cache keys with a bounded lifetime. Use analytics for unusual patterns. A manual process drifts and fails.

In a Zero Trust design, SSO provides identity and authentication context. A policy engine adds device and network signals. SSO is one input to the decision.

### Final reflection

The protocols differ in format and message flow. The security lessons do not. Validate proof. Protect sessions. Narrow trust. Log everything relevant. Practice recovery. These rules apply to every SSO deployment.


## Summary of lessons

The central lessons are consistent across every protocol. Trust is explicit and narrow. Proof is validated in full. Sessions are separate and revocable. Logs make the system observable. Practice makes recovery possible.


## Summary

IWA is a browser authentication method that gives silent sign-on to intranet sites by reusing a Windows logon session. It negotiates Kerberos where possible and can fall back to NTLM. Its security depends on zone configuration, Kerberos health, and monitoring of fallback.

## References

- [Microsoft Learn: Integrated Windows authentication](https://learn.microsoft.com/aspnet/core/security/authentication/windowsauth) - Microsoft. Accessed 2026-11-27.
- [The Kerberos Network Authentication Service (V5), RFC 4120](https://www.rfc-editor.org/rfc/rfc4120) - IETF. July 2005. Accessed 2026-11-27.
- [SPNEGO-based Kerberos and NTLM HTTP Authentication, RFC 4559](https://www.rfc-editor.org/rfc/rfc4559) - IETF. June 2006. Accessed 2026-11-27.
- [Microsoft Learn: HTTP authentication and NTLM](https://learn.microsoft.com/windows-server/security/windows-authentication/windows-authentication-overview) - Microsoft. Accessed 2026-11-27.
- [NIST Special Publication 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) - NIST. July 2025. Accessed 2026-11-27.
- [Microsoft Learn: Extended protection for authentication](https://learn.microsoft.com/security-updates/securityadvisories/2009/973811) - Microsoft. Accessed 2026-11-27.
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) - OWASP. Accessed 2026-11-27.
