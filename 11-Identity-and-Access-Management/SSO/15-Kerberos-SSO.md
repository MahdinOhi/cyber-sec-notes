---
title: Kerberos SSO
module: Identity and Access Management
category: SSO
difficulty: Advanced
tags:
  - sso
  - kerberos
  - tickets
  - kdc
  - mutual-authentication
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - RFC 4120 Kerberos V5
  - Microsoft Learn Kerberos
  - NIST SP 800-63-4
---

# Kerberos SSO

> [!info]+ Key idea
>
> Kerberos provides single sign-on inside a network using time-limited tickets. A user authenticates once to a key distribution centre and then presents tickets to services without sending the password again.

## Why this note exists

Kerberos is the oldest SSO protocol still widely deployed. It powers Windows domain logins and many UNIX networks. A reader who understands tickets understands why desktop sign-on can be both convenient and strong.

This note explains Kerberos as an SSO mechanism. It covers the roles, the message sequence, tickets, delegation, and the security properties. It does not invent message fields beyond RFC 4120.

## Definition

Kerberos is a network authentication protocol standardised in RFC 4120. It uses symmetric cryptography and a trusted third party to authenticate clients and services.

The trusted third party is the Key Distribution Centre, shortened to KDC. In a Windows domain the KDC runs on domain controllers. The KDC holds long-term keys for users and services.

Kerberos provides mutual authentication. The client proves its identity to the service, and the service proves its identity to the client. This stops a fake server from collecting tickets.

> [!important]+ Message sequence
>
> The three exchanges are AS-REQ and AS-REP, then TGS-REQ and TGS-REP, then AP-REQ and AP-REP. Do not invent additional message fields. See RFC 4120.

## Roles

- The client is the user's machine. It wants to use a service.
- The Key Distribution Centre issues tickets. It has two logical parts: the Authentication Service and the Ticket Granting Service.
- The service is the application that accepts tickets.

A ticket is a credential issued by the KDC. It is encrypted with a key the service can read. The client cannot modify it.

## The three exchanges

The first exchange is the Authentication Service exchange. The client sends AS-REQ to the KDC. It names the user and the ticket-granting service. The KDC replies with AS-REP. The reply contains a ticket-granting ticket and a session key. The client can derive the key needed to decrypt its part because it knows the user's credential.

The second exchange is the Ticket Granting Service exchange. The client sends TGS-REQ. It presents the ticket-granting ticket and names the service it wants. The KDC replies with TGS-REP. The reply contains a service ticket encrypted for the service.

The third exchange is the Application exchange. The client sends AP-REQ to the service with the service ticket. The service decrypts the ticket and learns the client identity. It may reply with AP-REP to prove its own identity. This is mutual authentication.

The diagram below shows the sequence.

```mermaid
sequenceDiagram
  participant C as "Client workstation"
  participant K as "Key Distribution Centre"
  participant S as "Service"
  C->>K: "AS-REQ for ticket-granting ticket"
  K->>C: "AS-REP with ticket-granting ticket"
  C->>K: "TGS-REQ naming service"
  K->>C: "TGS-REP with service ticket"
  C->>S: "AP-REQ with service ticket"
  S->>C: "AP-REP proving service identity"
```

## Tickets and their lifetime

A ticket has a lifetime. A client can reuse a valid service ticket until it expires. This is what makes Kerberos feel like SSO. The user authenticates once. Tickets then open services silently.

Renewable tickets allow extension without a full new authentication. The KDC can refuse renewal if the account is disabled. This gives a revocation path.

Forwardable tickets allow delegation. A service can use the ticket to obtain another ticket for a backend service. This must be controlled.

## Clock synchronisation

Kerberos relies on time. Tickets carry timestamps. A service rejects a ticket outside the allowed clock skew. Clock drift is a common cause of unexplained login failures.

Network Time Protocol should keep clients, services, and domain controllers synchronised. A lab should check time before debugging other causes.

## Service principal names

A service principal name, shortened to SPN, identifies a service instance. A client asks for a ticket for a specific SPN. The KDC uses the SPN to find the right key.

A missing or duplicate SPN breaks ticket issuance. A service registered with the wrong name cannot obtain a valid ticket. A lab should verify SPNs before testing.

## Delegation

Delegation lets a service act on behalf of a user. Three patterns exist.

- Unconstrained delegation allows a service to obtain tickets for any service. This is powerful and dangerous.
- Constrained delegation limits the target services. This is preferred.
- Resource-based constrained delegation lets the resource owner control which services may delegate.

A compromised front-end service with unconstrained delegation can impersonate users broadly. A design should use the narrowest form that works.

## Kerberos and web SSO

Kerberos works well inside a domain. It does not naturally reach a public web application. A bridge is needed.

A web server inside the domain can accept Kerberos tickets through Integrated Windows Authentication. See [[16-Integrated-Windows-Authentication]].

An IdP can accept a validated Windows identity and issue a SAML assertion or OpenID Connect token to a web application. The IdP translates desktop SSO into web SSO. See [[08-Enterprise-and-Desktop-SSO]].

## Security analysis

Spoofing: an attacker uses a stolen ticket or a password-derived key. Short lifetimes and encryption limit reuse. Pass-the-hash attacks use derived credentials. See the Active Directory category of this domain.

Tampering: tickets are encrypted and signed by the KDC. A change breaks them.

Repudiation: domain controller logs record ticket requests. Ship logs to a central system.

Information disclosure: a key is extracted from memory by an attacker with local admin rights. Protected users and credential guards reduce this.

Denial of service: an attacker floods the KDC. Use multiple domain controllers.

Elevation of privilege: excessive delegation. Use constrained delegation and review service accounts.

Residual risk includes a compromised KDC. An attacker controlling the KDC can issue tickets for any service. Protect domain controllers as tier-zero assets.

## Practical example: checking a ticket

On a domain-joined Windows host, the `klist` command shows cached tickets. The following PowerShell command displays them without exposing keys.

```powershell
klist
```

Purpose: the command lists cached Kerberos tickets on the local machine. Prerequisites: a domain-joined Windows host with a user logged on. Dependencies: none.

Expected output is a table with service targets, encryption types, and expiry times. If no tickets are cached, the command reports that. Security considerations: the command shows ticket metadata, not secret keys. Limitations: it does not validate ticket contents.

A Linux host with MIT Kerberos can use a similar command.

```bash
klist -f
```

The `-f` flag shows ticket flags such as forwardable and renewable. Expected output lists cached tickets with flags. If the cache is empty, nothing is shown.

> [!note]+ Code validation status
>
> The commands are marked NOT_TESTED because they were not executed here. Output is illustrative.

## Common mistakes

- Ignoring clock skew before deeper debugging.
- Registering duplicate service principal names.
- Granting unconstrained delegation by default.
- Allowing NTLM fallback without monitoring.
- Treating a desktop logoff as a web logout.
- Using weak service account passwords that allow offline guessing.

## Encryption types

Kerberos supports several encryption types. A modern deployment prefers strong types such as AES. Older types such as DES and RC4 are deprecated because they are weak.

A mismatch in supported encryption types causes ticket failures. A domain with old accounts may still issue tickets using weak types. An attacker can exploit a weak type to guess a password offline from a captured ticket. A lab should inventory encryption types and plan removal of weak ones.

## Ticket-granting ticket and the login session

The ticket-granting ticket, shortened to TGT, is obtained at login. It represents the user's authenticated session with the KDC. The workstation stores it and uses it to request service tickets.

The TGT has a lifetime. When it expires, the user must authenticate again or renew it. A long TGT lifetime means a stolen TGT is useful longer. A short one means more prompts. A typical domain balances these.

The TGT is the closest Kerberos equivalent to an IdP session. It is separate from any application session. A service ticket creates a session at the service. Logging out of the service does not destroy the TGT. See [[04-Authentication-and-Application-Session]].

## AS-REQ details without invention

The AS-REQ starts authentication. It includes a principal name and a requested service. The KDC uses this to look up the account. RFC 4120 defines the fields. This note does not enumerate them beyond the sequence.

A failed AS-REQ may mean a wrong password, a locked account, or a client that cannot reach the KDC. An administrator should distinguish these causes using logs.

## Pre-authentication

Kerberos uses pre-authentication to reduce offline guessing. The client proves knowledge of a key before the KDC sends a ticket. Without it, an attacker could request a ticket for any user and guess offline.

Modern deployments require pre-authentication. An account configured without it is a risk. An audit should find such accounts.

## Real-world scenario: file server access

A user signs in to a workstation in the morning. The workstation obtains a TGT. When the user opens a shared folder, the workstation requests a service ticket for the file server. It presents the ticket to the server. The server validates it and grants access. No password prompt appears.

The user later opens an intranet site that accepts integrated authentication. The workstation requests a service ticket for the web service. The browser presents it. The web server validates it and creates a session.

If the user logs off the workstation, the TGT is destroyed and service tickets age out. The web session may still exist until its own timeout. This shows the session boundary again.

## Detailed STRIDE review

Spoofing: an attacker uses a stolen ticket. Short lifetimes and encryption limit this.

Tampering: a ticket is changed. Encryption by the KDC detects it.

Repudiation: ticket requests are logged at the KDC. Central logs preserve them.

Information disclosure: weak encryption permits offline guessing. Use strong types.

Denial of service: the KDC is flooded. Use several controllers.

Elevation of privilege: excessive delegation. Use constrained delegation.

Residual risk includes an attacker with local administrative rights on a workstation. No protocol defends against full endpoint compromise.

## Kerberos in a mixed operating system estate

Kerberos is not Windows only. MIT Kerberos and Heimdal provide implementations for Linux and UNIX. A Linux host can join a domain using SSSD and obtain tickets for services. This lets a mixed estate share one KDC.

A Linux client stores tickets in a credential cache. Applications use the Generic Security Services Application Programming Interface, shortened to GSSAPI, to present them. A web server can use a GSSAPI module to accept integrated authentication.

Interoperability depends on consistent encryption types and clock synchronisation. A lab with both Windows and Linux clients should test each.

## Comparing Kerberos with web SSO

| Aspect | Kerberos | SAML / OpenID Connect |
|---|---|---|
| Trust anchor | KDC and shared keys | Signing keys and metadata |
| Proof format | Encrypted ticket | Signed assertion or token |
| Browser role | Uses headers | Carries redirects |
| Network assumption | Internal domain | Public internet possible |
| Mutual authentication | Native | Depends on TLS and protocol |
| Revocation | Ticket expiry and account state | Session revocation and logout |

Both models can coexist. An IdP often bridges them. See [[17-SSO-Protocol-Comparison]].

## Operational duties

A Kerberos deployment needs regular checks.

- Monitor clock synchronisation across all hosts.
- Inventory service principal names for duplicates.
- Review delegation settings for excessive rights.
- Track encryption types and remove weak ones.
- Ship domain controller logs to a central store.
- Test ticket issuance after a password policy change.

A change to a service account can break ticket issuance. Test in a lab first.

## Common mistakes revisited

- Debugging application code before checking time and SPNs.
- Enabling unconstrained delegation because it is easier.
- Keeping legacy encryption types for compatibility without a plan.
- Assuming a service ticket proves the user is still enabled.
- Treating Kerberos as a public internet protocol.
- Forgetting that a workstation compromise can expose tickets.

## Closing perspective

Kerberos remains strong when its assumptions hold. Those assumptions are synchronised clocks, correct SPNs, strong encryption, and a protected KDC. A team that maintains these gets reliable desktop SSO with mutual authentication.

## Protocol limits

Kerberos has limits that matter in modern systems.

It needs a reachable KDC. A device outside the network cannot obtain a ticket without a VPN or federation bridge.

It needs synchronised clocks. A device with a wrong clock cannot use tickets.

It assumes shared keys. A public web service outside the organisation cannot share a key with the KDC.

It does not carry rich attribute data. Authorization attributes usually come from a directory lookup. Web SSO protocols carry attributes in tokens.

These limits explain why Kerberos covers the desktop and web protocols cover the internet. A bridge joins them.

## Key takeaways

Four rules are worth remembering. Authentication happens once at the KDC. Service tickets provide silent access to services. Clock and SPN hygiene are prerequisites. The KDC is a tier-zero asset.

## Lab exercise

A learner can build a lab with one domain controller, one member server, and one client. The steps are as follows.

1. Install the domain role and create a synthetic user account.
2. Join the client and the member server to the domain.
3. Register a service principal name for a test service.
4. Sign in as the synthetic user and run `klist` to observe the TGT.
5. Access the test service and observe a service ticket appear.
6. Change the client clock by several minutes and confirm that ticket use fails.
7. Restore the clock and confirm success.

Do not connect this lab to a production domain. Use synthetic identities only. Record each observation.

## Historical perspective

Kerberos was developed at MIT in the 1980s. Version 5 was standardised in RFC 4120. Microsoft adopted Kerberos as the default authentication protocol in Windows 2000. Its longevity is a sign of a sound design. It also means older configuration habits persist.

## Relationship to this category

Kerberos is one entry in the SSO protocol family. It is strongest for desktop and internal network access. Web SSO protocols cover browsers and the public internet. An identity broker or IdP connects the two. See [[17-SSO-Protocol-Comparison]] and [[11-Identity-Broker]].

## Final note on attacks

Kerberos has a rich attack literature. Pass-the-hash, Kerberoasting, golden tickets, and silver tickets are covered in the Active Directory category of this domain. This note stays at the protocol level. A learner should read those notes before assessing a real domain.

## Closing perspective

A Kerberos deployment that is well maintained gives quiet, strong SSO. A deployment with stale SPNs, weak encryption, and unconstrained delegation gives an attacker easy paths. Maintenance is the difference.

## Authentication assurance

Kerberos can provide strong assurance when combined with strong initial authentication. A password-only login is weak against guessing. A smart card login binds the initial authentication to a private key on hardware. See the Authentication category of this domain.

The protocol does not change based on the initial method. A ticket issued after smart card login looks like a ticket issued after password login. To preserve assurance, a domain can mark the authentication method in the ticket. Applications that need strong assurance can check it.

NIST SP 800-63-4 describes authenticator assurance levels. A Kerberos login with a hardware-backed factor can meet a higher level than one with a password. A design should state the required level for each application.

## Cross-realm trust

Two Kerberos realms can establish a trust relationship. Each realm has its own KDC. A user in one realm can obtain a ticket for a service in the other. This is cross-realm authentication.

The trust is configured with shared keys between the KDCs. A transitive trust joins several realms. A shortcut trust joins two directly.

Cross-realm trust is an internal-network federation. It has the same property as web federation. The service trusts another authority to authenticate users. A compromise of the trusted realm affects the trusting realm.

## Tickets versus web tokens

A Kerberos ticket and a web token both carry identity. They differ in important ways.

A ticket is encrypted for a specific service. The client cannot read it. A web token such as a JWT is signed but readable. The client can decode it, but decoding is not validation.

A ticket relies on shared keys. A web token relies on public key signatures. A ticket needs a reachable KDC to obtain. A web token can be validated locally with cached keys.

Both are time limited. Both are bound to an audience. Both must be protected from theft.

## Common deployment variants

- A single realm with one KDC. Simple but no redundancy.
- A domain with several domain controllers. Each can act as KDC. Replication keeps data consistent.
- Multiple domains in a forest with trust links. Common in large enterprises.
- A MIT Kerberos realm that serves Linux services. Common in research environments.
- A hybrid with a cloud IdP bridging to web applications. Common in modern estates.

Each variant changes how clients find a KDC and how trust flows. A lab should start with the simplest variant.

## Final checklist

Before go-live, confirm time synchronisation, unique SPNs, strong encryption types, pre-authentication enabled, delegation reviewed, and logs shipped. Each item addresses a known failure or attack path.

## Additional depth

The theme of Kerberos tickets and delegation benefits from a closer look at how the pieces fit together. This section consolidates the practical lessons and common pitfalls.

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

Kerberos SSO uses tickets from a KDC to convert one network authentication into silent access to many services. It gives mutual authentication and good performance inside a domain. Its security depends on time, SPN hygiene, strong encryption, and a protected KDC. A disciplined deployment is strong; a neglected one becomes an attack path.

## References

- [The Kerberos Network Authentication Service (V5), RFC 4120](https://www.rfc-editor.org/rfc/rfc4120) - IETF. July 2005. Accessed 2026-11-27.
- [Microsoft Learn: Kerberos authentication](https://learn.microsoft.com/windows-server/security/kerberos/kerberos-authentication-overview) - Microsoft. Accessed 2026-11-27.
- [Microsoft Learn: Kerberos constrained delegation](https://learn.microsoft.com/windows-server/security/kerberos/kerberos-constrained-delegation-overview) - Microsoft. Accessed 2026-11-27.
- [NIST Special Publication 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) - NIST. July 2025. Accessed 2026-11-27.
- [MIT Kerberos Documentation](https://web.mit.edu/kerberos/krb5-latest/doc/) - MIT. Accessed 2026-11-27.
- [Security Assertion Markup Language (SAML) 2.0](https://docs.oasis-open.org/security/saml/v2.0/) - OASIS. March 2005. Accessed 2026-11-27.
- [Microsoft Learn: Service principal names](https://learn.microsoft.com/windows/server/api/ads/adsi-service-principal-names) - Microsoft. Accessed 2026-11-27.
