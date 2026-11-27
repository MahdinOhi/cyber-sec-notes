---
title: Cloud SSO
module: Identity and Access Management
category: SSO
difficulty: Intermediate
tags:
  - sso
  - cloud
  - saas
  - identity-provider
  - hybrid
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - NIST SP 800-63-4
  - OpenID Connect Core 1.0
  - OASIS SAML 2.0
---

# Cloud SSO

> [!info]+ Key idea
>
> Cloud SSO moves the identity provider into a cloud service that many applications trust. The organisation keeps control of users and policy, but the authentication service runs outside its own data centre.

## Why this note exists

Cloud applications changed SSO. An application may run in a different country, on infrastructure the organisation does not own, and behind a vendor's login page. Local Kerberos cannot reach it. SAML and OpenID Connect can.

This note explains cloud SSO. It covers the models, the trust relationship, hybrid identity, provisioning, and the security issues that appear when the IdP is a hosted service.

## Definition

Cloud SSO is an SSO arrangement where the identity provider is a cloud-hosted service. It authenticates users and issues signed proof to cloud applications and sometimes to on-premise applications.

The identity provider may be operated by the same vendor as the applications, or by a separate identity vendor. In the first case the cloud suite provides both identity and applications. In the second case a dedicated IdP serves many vendors.

The key property is that authentication happens outside the organisation's network. The organisation still decides who exists and what policy applies. The service decides how to enforce it.

## Deployment models

Four models appear in practice.

- Cloud-native IdP. Users and credentials live only in the cloud. The IdP is the authoritative source.
- Hybrid IdP. An on-premise directory synchronises to a cloud IdP. Both are authoritative for different things. See [[05-SSO-vs-Password-Synchronization]].
- Broker model. A cloud broker connects several IdPs to several applications. See [[11-Identity-Broker]].
- Bring-your-own-identity. A service provider lets a customer use their own IdP through federation. See [[02-Identity-Federation]].

Each model shifts where credentials live and who owns policy.

## Architecture

The diagram below shows a hybrid cloud SSO architecture. An on-premise directory synchronises to a cloud IdP. Cloud applications trust the IdP. An on-premise application also trusts it.

```mermaid
flowchart TD
  DC["On-premise directory"] -->|"sync"| IDP["Cloud identity provider"]
  U["User"] -->|"authenticate"| IDP
  IDP -->|"SAML assertion"| SAAS1["Cloud application A"]
  IDP -->|"OIDC token"| SAAS2["Cloud application B"]
  IDP -->|"signed proof"| ONPREM["On-premise application"]
  IDP -->|"audit events"| SIEM["Monitoring system"]
```

The cloud IdP becomes the centre of trust for all three applications. Its availability and security are critical.

## The trust relationship

An organisation that uses a cloud IdP trusts the provider with identity data. That trust has several parts.

- The provider operates the login service and enforces policy.
- The provider holds credential verifiers or redirects to another IdP.
- The provider signs tokens and publishes public keys.
- The provider records audit events.

The organisation must decide what data to send. A cloud IdP may need names, email-style addresses, group memberships, and manager information. Each attribute is a disclosure. Data minimisation applies.

The provider must publish clear security documents. A responsible organisation reviews them before onboarding. The review covers key management, data residency, logging, and incident notification.

## Session boundary in cloud SSO

The cloud IdP holds a session cookie for its own domain. Each application holds a session cookie for its domain. The browser keeps them separate.

```mermaid
flowchart LR
  B["Browser"] -->|"IdP cookie"| CI["Cloud IdP session"]
  B -->|"App A cookie"| A["Cloud application A session"]
  B -->|"App B cookie"| C["Cloud application B session"]
  CI -->|"proof at login"| A
  CI -->|"proof at login"| C
```

Cloud SSO makes the session boundary more visible. A user may sign out of one cloud application and still be signed into the IdP. They may then sign into a second application without a prompt. This is expected. A complete logout must end the IdP session and notify every application. See [[23-Logout-Propagation]].

## Provisioning

Cloud SSO needs two separate flows. Authentication tells an application who the user is. Provisioning creates the account in the application.

The SCIM protocol, the System for Cross-domain Identity Management, is commonly used for provisioning. It defines a standard way to create, update, and delete users and groups. Just-in-time provisioning creates an account on first login using attributes from the assertion or token.

A design must choose. Just-in-time provisioning is simple and works for many SaaS applications. SCIM gives more control and supports deprovisioning when a user never logs in. Security teams prefer SCIM for critical applications.

A stale account is a risk. If a leaver's account remains in a cloud application, the application may still accept a local login. SSO does not remove that account automatically. A reconciliation process should compare the IdP user list with each application and report differences.

## Conditional access

Cloud IdPs often support conditional access. This means the authentication decision considers context such as user, device, location, and application sensitivity.

Examples include requiring MFA for an administrator, blocking sign-in from an unusual country, or allowing a managed device to use a longer session. The policy engine uses signals from the IdP and from device management.

Conditional access is useful but must be tested. A rule that blocks all access can cause an outage. A rule with an exception for a break-glass account is safer. The decision should be logged with the signals that produced it.

## Multi-factor authentication in the cloud

Cloud IdPs provide MFA as a service. Methods include push notification, TOTP, SMS, and security keys. Phishing-resistant methods such as security keys are strongest. See [[05-SSO-vs-Password-Synchronization]] and the MFA category of this domain.

MFA policy should follow the user's role and the application's sensitivity. A low-risk application may require one factor. An administrative portal should require a phishing-resistant factor.

Registration of MFA methods needs care. An attacker who can enrol a new method can bypass the existing one. Enrolment should require a strong existing factor and should be logged. Recovery processes are a common weak point.

## Security analysis

Cloud SSO increases reliance on the provider. A STRIDE review follows.

Spoofing: an attacker uses stolen credentials or a stolen IdP session. MFA and device signals reduce this.

Tampering: an attacker changes a token or a client registration. Signatures and admin controls defend.

Repudiation: an audit event is missing. The organisation should export logs to its own system.

Information disclosure: excessive attributes are released to an application. Review each application's attribute mapping.

Denial of service: the IdP is unavailable. Applications should keep existing sessions alive and cache keys.

Elevation of privilege: an application trusts a token from the wrong tenant. Validate issuer and audience strictly. See [[31-Cross-Tenant-Identity-Errors]].

Residual risk includes provider compromise and provider outages. A contract should define notification times and support paths.

## Practical example: reviewing an application registration

A cloud tenant administrator should regularly review registered applications. The following JSON represents a synthetic registration record.

```json
{
  "client_id": "synthetic-cloud-app-17",
  "redirect_uris": ["https://app17.lab.example/callback"],
  "grant_types": ["authorization_code"],
  "required_claims": ["iss", "sub", "aud", "exp", "nonce"],
  "token_endpoint_auth_method": "client_secret_basic"
}
```

Purpose: the record describes what a cloud application is allowed to do. Prerequisites: a lab tenant with a test application. Dependencies: none. No secret is stored in the file.

A script can check that no wildcard redirect address exists and that the expected grant type is present.

```python
import json
import os

with open(os.environ["LAB_APP_REGISTRATION"], encoding="utf-8") as handle:
    app = json.load(handle)

problems = []
for uri in app["redirect_uris"]:
    if "*" in uri:
        problems.append("wildcard redirect: " + uri)
if "implicit" in app["grant_types"]:
    problems.append("implicit grant present")
if "client_secret" not in app["token_endpoint_auth_method"]:
    problems.append("unexpected client authentication")

print("problems:", problems if problems else "none")
```

Expected output for the sample is `problems: none`. A wildcard redirect produces a warning. The implicit grant produces a warning because current guidance says it should not be used. Security considerations: the script checks only basic hygiene. Limitations: it does not verify that the redirect address belongs to the organisation.

> [!note]+ Code validation status
>
> The script is marked NOT_TESTED because it was not executed here. Output is illustrative.

## Common mistakes

- Assuming cloud SSO also provisions accounts.
- Sending every directory attribute to every application.
- Leaving an old federation link active after an application is retired.
- Using SMS as the only MFA method for administrators.
- Depending on the provider's logs without exporting them.
- Allowing a local password login to bypass the IdP.

## Advanced considerations

Large organisations use several cloud IdPs at once. A broker may unify them. Conditional access policies must be consistent across each IdP. An audit system should join events from all of them.

Data residency may require that identity data stay in a region. A cloud IdP with regional instances can help. The issuer value differs by region, so applications must be configured carefully.

In a Zero Trust design, cloud SSO provides identity and authentication context. Device health and network signals come from other systems. The IdP is one input to the decision.

## Identity lifecycle in a cloud tenant

A cloud IdP needs a clear identity lifecycle. The stages are familiar from the IAM Fundamentals category, but the cloud context changes the tools.

Join. An account is created either directly in the cloud tenant or through provisioning from an on-premise directory. Attributes are set at this stage. Group membership is assigned. MFA methods may be enrolled later.

Move. A user changes department or role. Group membership changes. An access review may adjust application assignments. Conditional access rules that depend on role take effect at the next login.

Leave. The account is disabled or deleted. This must reach the IdP and every application. SSO stops new logins. Provisioning removes local accounts. Session revocation ends active sessions.

Reconcile. The organisation compares the IdP user list with each application. Differences are investigated. Orphaned accounts are removed.

A common failure is to treat the cloud IdP as the only place where accounts exist. Many SaaS applications keep their own user records. SSO authenticates them but does not delete them. A leaver may still hold a local account that accepts a password. The reconciliation step catches this.

## Federation with cloud applications

Cloud SSO often uses federation. The cloud application trusts the corporate IdP. Two protocols dominate.

SAML 2.0 is common in enterprise SaaS. The application imports metadata that contains the IdP's signing certificate and endpoints. The IdP imports metadata that names the application and its assertion consumer address. At login the browser carries a signed assertion.

OpenID Connect is common in newer services. The application discovers the IdP configuration and registers as a client. At login the browser carries a code. The application exchanges it for tokens at the token endpoint.

Both require exact configuration. A wrong issuer, audience, or redirect address causes a failure. A safe rollout tests each application in a lab tenant before production.

## Real-world scenario: migrating a legacy application

A company has a legacy application that stores its own passwords. The company adopts a cloud IdP. The migration follows four steps.

First, the application is configured as a SAML relying party. The IdP issues signed assertions. The application validates them and creates a local session.

Second, local password login is disabled for new users. Existing users are forced to enrol in the IdP.

Third, provisioning is configured so accounts are created in the application from the IdP. This removes manual account creation.

Fourth, the application's local verifier store is retired. A final check confirms that no account can authenticate with a local password.

After each step the company audits login methods. A login that still uses the local password is a signal that the migration is incomplete.

## Detailed STRIDE review

Spoofing threats include stolen credentials, stolen IdP cookies, and misuse of a federated assertion. Mitigations include phishing-resistant MFA, cookie flags, and strict validation.

Tampering threats target claims and client registrations. Signatures protect claims. Change control protects registrations.

Repudiation threats arise when logs stay only at the provider. Export them to a system the organisation controls.

Information disclosure threats include attribute release and logs that contain tokens. Review mappings and filter logs.

Denial of service threats target the hosted login endpoint. The provider usually handles this, but the organisation should understand its service level agreement.

Elevation of privilege threats include a token accepted by the wrong tenant. Always validate issuer and audience.

Residual risk is dependence on a provider outside direct control. This is a business decision as much as a technical one.

## Key takeaways

Four rules are worth remembering. Cloud SSO centralises authentication outside the network. Provisioning is a separate problem from authentication. Attributes are disclosures and should be minimised. Logs should be exported and retained.

## Application onboarding checklist

A cloud SSO project succeeds or fails at application onboarding. A repeatable checklist helps.

1. Confirm that the application supports SAML 2.0 or OpenID Connect. Record the protocol version.
2. Register the application at the IdP with an exact redirect or assertion consumer address.
3. Configure the application with the IdP issuer and signing keys.
4. Decide which attributes are released. Remove anything not required.
5. Decide the provisioning method. Just-in-time or SCIM.
6. Decide the session lifetime and logout behaviour.
7. Test a first login with a synthetic account.
8. Test logout and confirm that the application session ends.
9. Test a leaver scenario and confirm that access stops.
10. Document the configuration and assign an owner.

Skipping steps eight and nine is common. Both only show up during an incident.

## Conditional access in detail

Conditional access evaluates signals before it allows a login. The signals may include the user's group membership, the device registration state, the source address, the application, and the authentication method.

A policy combines conditions with a decision. A typical policy says that administrators must use a phishing-resistant factor, or that sign-ins from an unmanaged device must complete MFA.

Policies should be ordered and tested. A policy that denies all access to a group can cause a support incident. Many platforms provide a report-only mode. Use it first.

The decision should be logged with the signals that produced it. An investigator needs to know why a login was blocked. A record that says only `denied` is not enough.

## Multi-tenant considerations

A cloud IdP may host several tenants. A tenant is an isolated organisation. Each tenant has its own users, applications, policies, and issuer.

Tenant isolation is a hard boundary. A user from one tenant must never obtain proof for an application in another. Each token must carry an issuer that identifies the correct tenant. Applications must validate the issuer against a configured value.

A common error is to use a shared issuer value for all tenants. Then an application cannot tell which tenant issued a token. See [[31-Cross-Tenant-Identity-Errors]].

Another error is a query that omits a tenant filter. A user lookup may return an account from another tenant. A subject identifier from that account may then be trusted. Tests should include a cross-tenant negative case.

## Audit export design

An organisation should not rely solely on the provider's portal for logs. A cloud identity system should export events to a security monitoring platform.

A useful export includes timestamp, event type, issuer, tenant, subject, application, authentication method, result, source address, and correlation identifier. It must not include tokens, passwords, or MFA secrets.

Retention should follow policy. Authentication logs are often needed for investigations months later. A short retention window destroys evidence.

Alerts should be tuned. A failed login from a new location may be normal for a travelling user. A hundred failures in one minute is not normal. A baseline helps.

## Cloud SSO and zero trust

Zero Trust describes an approach where no request is trusted because of its network location. Cloud SSO fits well because identity becomes the primary control.

The IdP provides an authenticated subject and authentication context. A policy engine combines that with device health and resource sensitivity. Access is granted per request rather than per network.

SSO alone does not achieve Zero Trust. A long-lived application session can outlive the conditions that allowed it. A design should include short sessions, step-up authentication, and continuous evaluation where the platform supports it. See the Integration category of this domain.

## Hybrid operation details

A hybrid design connects an on-premise directory to a cloud IdP. Synchronisation moves user and group objects. Password verifiers may or may not be copied. Authentication may happen on either side.

The design should state which side is authoritative for each decision. Typical answers are that the directory is authoritative for account existence, the cloud IdP is authoritative for authentication, and the application is authoritative for local authorization.

A failure in synchronisation creates drift. An account disabled on-premise may remain active in the cloud until the next sync. A short sync interval limits the window. An emergency disablement path should exist for leavers with privileged access.

Password hash synchronisation is a fallback in some designs. It stores a derived verifier in the cloud. This is not SSO. It is a credential copy that should be justified and tracked. See [[05-SSO-vs-Password-Synchronization]].

## Certificate and key handling

A cloud IdP signs tokens with managed keys. The organisation cannot touch private keys. It can still control how keys are consumed.

Applications should pin the issuer and fetch public keys from the published address. They should refresh on an unknown key identifier. They should not fetch on every request. A bounded cache with a retry on failure is the standard pattern.

Key rotation at the provider should be announced. An organisation should have a contact path and a test procedure. A lab tenant lets the team exercise rotation before a production change.

## Common mistakes revisited

- Treating SSO as provisioning.
- Allowing a local password login to bypass the cloud IdP.
- Synchronising more attributes than necessary.
- Leaving an old tenant or application registration active.
- Ignoring session revocation after a leaver event.
- Relying on provider logs without an export.

## Closing perspective

Cloud SSO is the dominant model for modern applications. It gives broad coverage and central policy. It also moves critical identity functions outside the organisation. Good design treats the cloud IdP as a core service with contracts, logs, tests, and an exit plan. The next note examines how trust extends across organisational boundaries in a federated model. Both build on the same session and proof ideas but add new trust relationships to manage, review, and test regularly in a lab.

## Vendor evaluation questions

Before adopting a cloud IdP, an organisation should ask concrete questions.

- Which protocols are supported, and at which versions?
- How are signing keys stored and rotated?
- Can logs be exported, and for how long are they retained?
- What is the incident notification time?
- Where is identity data stored, and can a region be chosen?
- How are administrators authenticated, and is phishing-resistant MFA available?
- How does the service handle a provider outage?
- What is the process for terminating the contract and removing data?

The answers belong in the architecture record. Vague answers are a risk signal. A vendor that cannot describe key handling should not hold production identities.

## Testing checklist

A lab should verify the following before production onboarding.

1. First login with a synthetic account succeeds.
2. Second login to another application is silent.
3. Application logout ends only the application session.
4. IdP logout ends the IdP session and notifies applications.
5. A disabled account cannot start a new session.
6. A token for application A is rejected by application B.
7. A token from tenant A is rejected by tenant B.
8. Key rotation succeeds without a login outage.

Each test has a pass or fail result. A failed test blocks onboarding. The results belong in the application record so a future reviewer can see what was verified.

## Operational ownership

A cloud IdP needs named owners. One team owns identity policy. Another owns application integrations. A third owns monitoring. Without clear ownership, configuration drifts and stale registrations remain.

A change calendar helps. Key rotations, policy changes, and application onboarding should be scheduled and reviewed. Emergency changes need a path that still records the actor and reason.

Cost also matters. Cloud identity services often price by user and by feature. A design that uses premium features for every user may be expensive. Policy should be applied where it adds value. A review each quarter keeps both security and spend under control.

## Additional depth

The theme of cloud SSO and hybrid identity benefits from a closer look at how the pieces fit together. This section consolidates the practical lessons and common pitfalls.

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

Cloud SSO puts the IdP in a hosted service. It supports many applications through SAML and OpenID Connect. Hybrid designs connect an on-premise directory. The model gives broad coverage but adds dependence on the provider and new data-sharing risks.

## References

- [NIST Special Publication 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) - NIST. July 2025. Accessed 2026-11-27.
- [OpenID Connect Core 1.0 incorporating errata set 2](https://openid.net/specs/openid-connect-core-1_0.html) - OpenID Foundation. 15 December 2023. Accessed 2026-11-27.
- [Security Assertion Markup Language (SAML) 2.0](https://docs.oasis-open.org/security/saml/v2.0/) - OASIS. March 2005. Accessed 2026-11-27.
- [System for Cross-domain Identity Management: Protocol, RFC 7644](https://www.rfc-editor.org/rfc/rfc7644) - IETF. September 2015. Accessed 2026-11-27.
- [OAuth 2.0 Security Best Current Practice, RFC 9700](https://www.rfc-editor.org/rfc/rfc9700) - IETF. January 2025. Accessed 2026-11-27.
- [Microsoft Learn: Hybrid identity](https://learn.microsoft.com/azure/active-directory/hybrid/whatis-hybrid-identity) - Microsoft. Accessed 2026-11-27.
- [Microsoft Learn: Conditional access](https://learn.microsoft.com/azure/active-directory/conditional-access/overview) - Microsoft. Accessed 2026-11-27.
