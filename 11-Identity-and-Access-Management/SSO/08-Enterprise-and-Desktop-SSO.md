---
title: Enterprise and Desktop SSO
module: Identity and Access Management
category: SSO
difficulty: Intermediate
tags:
  - sso
  - kerberos
  - desktop
  - integrated-windows-authentication
  - enterprise
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - RFC 4120 Kerberos
  - Microsoft Learn Windows authentication
  - NIST SP 800-63-4
---

# Enterprise and Desktop SSO

> [!info]+ Key idea
>
> Enterprise desktop SSO signs a user onto the workstation once and then uses those credentials to reach internal services. Kerberos tickets let the desktop prove identity to applications without sending the password again.

## Why this note exists

Web SSO explains the browser. A different kind of SSO happens before the browser opens. A user turns on a workstation, presses Control-Alt-Delete, and types a password. From that moment, many enterprise services recognise them without another prompt. This is desktop SSO.

This note explains how it works. It covers Kerberos tickets, Integrated Windows Authentication, domain membership, and the bridge between desktop sign-on and web applications. It also explains where this model is strong and where it breaks down.

## Definition

Enterprise desktop SSO is an arrangement where one authentication at the operating system provides access to multiple enterprise services. The operating system obtains a credential that it can present to services. The user does not retype the password.

The core mechanism in Windows domains is Kerberos, standardised in RFC 4120. Kerberos is a ticket-based protocol. A ticket is a time-limited credential issued by a trusted service. A client presents a ticket to an application, which verifies it without asking for a password.

> [!important]+ Kerberos is older than the web
>
> Kerberos was designed for networks where clients and servers share a domain and clocks are synchronised. Web SSO protocols were designed for the public internet. Both are used in modern enterprises. See [[15-Kerberos-SSO]].

## Kerberos in brief

Kerberos involves three parties.

- The client is the user's workstation.
- The Key Distribution Centre, shortened to KDC, is a trusted server that issues tickets. In Windows it runs on a domain controller.
- The service is the application that accepts tickets.

The message sequence uses three exchanges.

1. AS-REQ and AS-REP. The client asks the KDC for a ticket-granting ticket. It proves identity with a credential derived from the password. The KDC replies with a ticket-granting ticket and a session key.
2. TGS-REQ and TGS-REP. The client asks the KDC for a service ticket. It presents the ticket-granting ticket. The KDC replies with a ticket for the requested service.
3. AP-REQ and AP-REP. The client presents the service ticket to the application. The application verifies it. Optionally the application proves its identity back to the client. This is mutual authentication.

A ticket has a lifetime. A client can reuse a service ticket until it expires. This is the source of the silent login experience.

## Architecture diagram

The diagram below shows the enterprise SSO architecture. The workstation obtains tickets from the KDC and presents them to internal services.

```mermaid
flowchart TD
  U["User signs in to workstation"] -->|"AS-REQ"| KDC["Key Distribution Centre"]
  KDC -->|"AS-REP with ticket-granting ticket"| U
  U -->|"TGS-REQ"| KDC
  KDC -->|"TGS-REP with service ticket"| U
  U -->|"AP-REQ ticket"| FILE["File server"]
  U -->|"AP-REQ ticket"| WEB["Intranet web service"]
  U -->|"Silent login"| APP["Desktop application"]
  KDC -->|"directory data"| AD["Domain directory"]
```

The KDC is a high-value target. An attacker who compromises it can issue tickets for any service. This is why domain controllers receive strong protection. See the Active Directory category of this domain.

## Integrated Windows Authentication

Integrated Windows Authentication, shortened to IWA, is a method used by web browsers and servers in a Windows domain. It lets a browser use the user's current Windows credentials to authenticate to an intranet site.

IWA is not one protocol. It negotiates between mechanisms.

- Negotiate selects Kerberos when possible and falls back to NTLM.
- NTLM is an older challenge-response protocol. It lacks mutual authentication and is weaker against relay attacks.
- Kerberos provides mutual authentication and tickets.

A web server that accepts IWA does not show a login form. The browser and server exchange authentication headers. The user appears signed in automatically.

> [!warning]+ Prefer Kerberos over NTLM
>
> NTLM is considered legacy. It does not provide mutual authentication and is vulnerable to relay attacks. A design that negotiates should prefer Kerberos and monitor for NTLM fallbacks. See [[16-Integrated-Windows-Authentication]].

## Bridging desktop and web SSO

A user may sign in at the desktop with Kerberos and then open a web application that uses SAML or OpenID Connect. These are different systems. A bridge is needed.

Several approaches exist.

- Kerberos constrained delegation lets a web service obtain a ticket for a backend service on behalf of the user. This is common in intranet designs.
- An IdP may accept a Windows integrated authentication request and then issue a SAML or OpenID Connect token to the application. The IdP translates the desktop login into a web proof.
- A certificate issued to the user may serve as the authentication factor at the IdP.

The bridge is a trust boundary. The IdP must validate the desktop authentication before issuing web proof. A misconfiguration that trusts an unverified header is a serious flaw.

## Smart cards and certificates

Desktop SSO can use a smart card or a certificate instead of a password. The user inserts a card or selects a certificate. The operating system performs a private-key operation to prove possession.

This is a phishing-resistant method because the private key never leaves the hardware. NIST SP 800-63-4 recognises hardware-backed authenticators as strong methods. See the Authentication category of this domain.

Certificate mapping is the process that connects a certificate to an account. A weak mapping rule can let an attacker choose an account. Use explicit mapping or a subject identifier that is controlled by the organisation.

## Group Policy and configuration

Windows domain administrators use Group Policy to deploy SSO settings. Common uses include browser intranet zone configuration, certificate deployment, and authentication policy.

A browser must consider a site part of the intranet zone before it will perform integrated authentication automatically. If the site is in the internet zone, the browser may withhold credentials. This is a protective measure. An administrator who widens the zone too far creates a credential leak to sites that imitate the intranet.

## Security analysis

Desktop SSO has a different threat profile from web SSO.

Spoofing: an attacker may steal a ticket or use a password-derived credential. Ticket theft is limited by short lifetimes and by encryption tied to the client. Pass-the-hash attacks use a credential derived from the password. See the Active Directory category of this domain.

Tampering: tickets are signed and encrypted by the KDC. A change breaks them.

Repudiation: domain controller logs record ticket requests. Centralised logging protects the record.

Information disclosure: a verbose error may reveal account names. NTLM fallback may expose challenge responses to an attacker who can observe traffic.

Denial of service: an attacker may flood the KDC. Multiple domain controllers and rate limits help.

Elevation of privilege: a service account with excessive delegation rights can obtain tickets for many services. Constrained delegation limits this.

Residual risk includes compromised endpoints. An attacker with code execution on a workstation may extract credentials from memory. This is why privileged access controls and endpoint protection matter.

## Practical example: checking the negotiated method

A Windows administrator can check which authentication package a service uses. The following PowerShell command reads the security settings of a local service. It uses only local, synthetic lab values and does not expose a credential.

```powershell
Get-Service -Name "LabWebService" | Select-Object Name, Status, StartType
```

Purpose: the command confirms that a lab web service is running before an authentication test. Prerequisites: Windows with a local test service installed. Dependencies: none. Expected output is a table with `LabWebService`, its status, and its start type.

To inspect whether Kerberos is available in the environment, a domain-joined host can query its domain.

```powershell
$domain = [System.DirectoryServices.ActiveDirectory.Domain]::GetCurrentDomain()
Write-Output ("Domain: " + $domain.Name)
```

The command prints the domain name of the host. If the host is not domain joined, it raises an error. Security considerations: the command reveals only a domain name. Limitations: it does not prove that a KDC is reachable.

> [!note]+ Code validation status
>
> The commands are marked NOT_TESTED because they were not executed here. Output is illustrative.

## Common mistakes

- Allowing NTLM fallback without monitoring.
- Widening the browser intranet zone to include public addresses.
- Granting unconstrained delegation to a service that does not need it.
- Assuming desktop SSO works for cloud applications without an IdP bridge.
- Ignoring clock synchronisation between clients and domain controllers.
- Using weak certificate mapping rules.

## Kerberos message details

The three exchanges in a Kerberos login deserve a closer look. The messages are described in RFC 4120. This note names the exchanges without inventing field-level detail.

In the AS exchange, the client sends an authentication service request. It states the user it claims to be and the service it wants, which is the ticket-granting service. The KDC looks up the user and returns a ticket-granting ticket encrypted for that user plus a session key. The client can decrypt its part because it derived a key from the user's credential at login.

In the TGS exchange, the client presents the ticket-granting ticket and asks for a ticket to a specific service. The KDC checks that the ticket is still valid and returns a service ticket. The service ticket is encrypted with a key shared between the KDC and the service. The client cannot read it. It can only present it.

In the AP exchange, the client sends the service ticket to the application. The application decrypts it and learns the client identity and the session key. If mutual authentication is requested, the application sends a reply that proves it decrypted the ticket. This reply stops a fake server from accepting a ticket.

The design has two important properties. The password is used only at login, not at each service. Tickets are time limited. Both properties reduce exposure and support the single sign-on experience.

## Ticket lifetimes and renewal

A Kerberos ticket has a start time and an end time. A client can reuse a ticket until it expires. A long lifetime improves convenience and extends the window in which a stolen ticket is useful. A short lifetime improves security and increases traffic to the KDC.

Renewable tickets allow a client to extend a ticket without repeating the full authentication. This is useful for long-running sessions. The KDC can refuse renewal if the account is disabled. This gives administrators a revocation path.

Forwardable tickets allow a service to use a client's identity toward another service. This is the basis of delegation. It must be tightly controlled. Constrained delegation limits which services may be reached.

## Real-world scenario: the intranet portal

A company runs an intranet portal on Windows. The browser is configured to treat the portal address as part of the local intranet zone. When the user opens the portal, the browser negotiates authentication with the server.

If Kerberos is available, the browser obtains a service ticket and sends it in an authentication header. The server validates the ticket and reads the user's identity. The application creates a session. The user sees no prompt.

If Kerberos fails, the browser may fall back to NTLM. The user may still sign in silently, but the security properties are weaker. The server logs should record which mechanism was used. A high rate of NTLM fallback is a signal to investigate service principal names, clock skew, or network issues.

## Bridge design in detail

A common design places an identity provider between the desktop world and the web world. The IdP accepts integrated authentication from browsers inside the network. After validating the Windows identity, it issues a SAML assertion or an OpenID Connect ID token to the application.

The IdP must not trust a browser-supplied identity header blindly. A header can be set by a proxy or by an attacker if the network path is not controlled. Use a mechanism that proves the authentication, such as a validated Kerberos ticket, and restrict which hosts may send the header.

The session boundary still applies. A desktop sign-in creates a Windows logon session. The IdP creates its own session. The application creates a web session. Logging out of the application does not end the Windows session. Logging off the desktop does not necessarily tell the application. See [[23-Logout-Propagation]].

## Comparing desktop and web SSO

| Aspect | Desktop SSO | Web SSO |
|---|---|---|
| Main protocol | Kerberos | SAML or OpenID Connect |
| Carrier | Tickets in protocol headers | Browser redirects and tokens |
| Trust anchor | KDC and domain membership | Signing keys and issuer metadata |
| User prompt | At workstation sign-in | At IdP login page |
| Network assumption | Internal, domain joined | Public internet possible |
| Revocation | Ticket expiry and account state | Session revocation and logout signals |
| Strength against phishing | Strong when hardware factors are used | Strong with phishing-resistant factors |

The two models are complementary. A mature enterprise uses both and connects them at the IdP.

## Detailed STRIDE review

Spoofing threats include stolen tickets and credential theft from memory. Mitigations include short ticket lifetimes, hardware-backed credentials, and privileged access controls.

Tampering threats are limited because tickets are protected by the KDC. Configuration tampering at the service principal name is a real risk. Log changes.

Repudiation is addressed by domain controller logs and application logs that record the principal and the mechanism.

Information disclosure occurs when NTLM fallback exposes challenge responses or when an error reveals account existence. Monitor fallback and use generic errors.

Denial of service targets the KDC. Use several domain controllers and monitor request rates.

Elevation of privilege occurs through excessive delegation. Use constrained delegation and review service accounts.

Residual risk includes an attacker with local administrative rights on a workstation. No SSO protocol fully protects against a fully compromised endpoint.

## Common mistakes revisited

- Assuming silent login means strong authentication.
- Ignoring NTLM fallback in logs.
- Using unconstrained delegation where constrained delegation would work.
- Placing the web application in a zone that the browser trusts too broadly.
- Forgetting clock synchronisation.
- Treating a desktop logoff as a web logout.

## Deployment prerequisites

Desktop SSO does not work by accident. Several conditions must hold.

- The workstation must be joined to a domain and have a machine account.
- The user must sign in with a domain account, not a local account.
- Clocks on clients, domain controllers, and services must be synchronised. Kerberos rejects tickets outside the allowed time skew.
- Service principal names must be registered correctly. A service with a missing or duplicate name cannot obtain a valid ticket.
- The browser must treat the application address as an intranet site if integrated authentication is expected.
- The application must be configured to accept the chosen authentication mechanism.

A failure in any one of these produces a prompt or an error. Troubleshooting should follow the list in order. A missing service principal name is one of the most common causes of Kerberos failure in a lab.

## Provisioning and lifecycle

Desktop accounts come from the directory. The joiner-mover-leaver process controls when an account exists and whether it is enabled. A leaver's account must be disabled in the directory. The KDC will then refuse new tickets. Existing tickets remain valid until expiry, so a short maximum lifetime limits the window.

A mover who changes group membership may keep old tickets with old group information. Applications that rely on group claims from tickets must either use short lifetimes or re-evaluate authorization. This is a common source of stale access.

Machine accounts also have a lifecycle. A workstation removed from the domain should have its computer object cleaned up. A stale computer object can be reused by an attacker who joins a machine with the same name.

## Smart card deployment details

A smart card deployment needs a certificate authority, card enrolment, and pin management. The certificate contains a private key that stays on the card. The corresponding public key is recorded in the directory.

At login, the operating system asks the card to sign a challenge. The card performs the operation after the user enters a pin. The system verifies the signature and maps the certificate to an account. The user then receives Kerberos tickets as usual.

The benefits are strong. A stolen card is useless without the pin. A phishing site cannot obtain the private key. The risks are operational. Lost cards need revocation. Certificate expiry must be managed. Users need a recovery path.

## Advanced: delegation patterns

Delegation lets a service act on behalf of a user. Three patterns appear in enterprise designs.

- Unconstrained delegation allows a service to obtain tickets for any service. This is powerful and dangerous. A compromised service can impersonate users broadly.
- Constrained delegation limits the services that may be reached. This is the recommended pattern.
- Resource-based constrained delegation lets the resource owner decide which services may delegate to it. This supports cross-domain designs.

A diagram helps show the flow.

```mermaid
flowchart TD
  U["User"] -->|"service ticket for front end"| FE["Front-end service"]
  FE -->|"delegated ticket"| BE["Backend service"]
  FE -->|"requests on behalf of user"| BE
```

The trust decision is at the front end. If the front end is compromised, an attacker may misuse its delegation rights. Keep the list of allowed services narrow and monitor ticket requests.

## Operational monitoring

A domain should log authentication events at domain controllers and at applications. Useful signals include ticket request volume, failures by reason, NTLM fallback rate, and logon type. A rise in failures may indicate an attack. A rise in NTLM fallback may indicate a Kerberos configuration problem.

Logs should be shipped to a separate system. An attacker who gains domain administrator rights may try to clear local logs. A central store preserves evidence.

Regular checks should confirm that service principal names are unique, that certificates are not near expiry, and that delegated services remain necessary. A quarterly review removes stale delegations.

## Relationship to web SSO at scale

A large organisation rarely chooses only one SSO model. It runs Kerberos for desktops and internal servers, SAML for legacy web applications, and OpenID Connect for modern services. An IdP and possibly a broker connect them.

The two-session model still applies. A Kerberos logon session is one session. An IdP session is another. An application session is a third. Logout at one layer does not automatically end the others. A complete logout design must consider all three.

This is why desktop SSO notes and web SSO notes belong in the same category. They solve the same user problem with different mechanisms, and they meet at the identity provider.

## Practical exercise

A learner can build a safe lab with a Windows domain, a member server, and a Linux client that uses SSSD. The exercise has four parts.

1. Join both machines to the lab domain and confirm that domain users can sign in.
2. Configure an intranet web service to accept integrated authentication and record which mechanism is used.
3. Configure the IdP to accept integrated authentication and issue an OpenID Connect token to a local application.
4. Sign out of the application and confirm which sessions remain.

Use only synthetic accounts. Never connect the lab to a production domain. Record observations about prompts, cookies, and log entries.

## Key takeaways

Four rules guide this topic and its troubleshooting. Kerberos gives desktop SSO through tickets. Integrated Windows Authentication negotiates Kerberos first and NTLM second. Clock synchronisation and service principal names are prerequisites. Bridging to web SSO requires an IdP that validates before it issues proof. Each rule has a matching check in a lab exercise and a log entry worth keeping for review.

## Closing perspective

Desktop SSO is the oldest form of single sign-on still in wide use. It works well inside a controlled domain. It needs a bridge to reach modern web services. That bridge is one of the main reasons identity providers exist. A team that understands both sides can design a logout and revocation path that actually works. The next notes move from the desktop to cloud and federated models. Both reuse the same trust ideas in a different setting and add new failure modes.

## Additional depth

The theme of enterprise desktop SSO and Kerberos benefits from a closer look at how the pieces fit together. This section consolidates the practical lessons and common pitfalls.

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

### Summary of lessons

The central lessons are consistent across every protocol. Trust is explicit and narrow. Proof is validated in full. Sessions are separate and revocable. Logs make the system observable. Practice makes recovery possible.


## Summary

Enterprise desktop SSO uses Kerberos tickets to turn one workstation sign-in into access to many internal services. Integrated Windows Authentication brings that model to intranet browsers. Bridging to web SSO requires careful translation and trust management.

## References

- [The Kerberos Network Authentication Service (V5), RFC 4120](https://www.rfc-editor.org/rfc/rfc4120) - IETF. July 2005. Accessed 2026-11-27.
- [Microsoft Learn: Windows authentication](https://learn.microsoft.com/windows-server/security/windows-authentication/windows-authentication-overview) - Microsoft. Accessed 2026-11-27.
- [Microsoft Learn: Kerberos constrained delegation](https://learn.microsoft.com/windows-server/security/kerberos/kerberos-constrained-delegation-overview) - Microsoft. Accessed 2026-11-27.
- [NIST Special Publication 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) - NIST. July 2025. Accessed 2026-11-27.
- [Security Assertion Markup Language (SAML) 2.0](https://docs.oasis-open.org/security/saml/v2.0/) - OASIS. March 2005. Accessed 2026-11-27.
- [OpenID Connect Core 1.0 incorporating errata set 2](https://openid.net/specs/openid-connect-core-1_0.html) - OpenID Foundation. 15 December 2023. Accessed 2026-11-27.
- [Microsoft Learn: Smart card authentication](https://learn.microsoft.com/windows-server/security/credentials-protection-and-management/smart-card-authentication) - Microsoft. Accessed 2026-11-27.
