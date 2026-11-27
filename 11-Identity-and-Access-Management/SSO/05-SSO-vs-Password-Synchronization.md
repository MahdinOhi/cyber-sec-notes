---
title: SSO vs Password Synchronization
module: Identity and Access Management
category: SSO
difficulty: Intermediate
tags:
  - sso
  - password-synchronization
  - hybrid-identity
  - migration
  - credential-risk
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - NIST SP 800-63-4
  - Microsoft Learn hybrid identity documentation
  - OWASP Password Storage Cheat Sheet
---

# SSO vs Password Synchronization

> [!info]+ Key idea
>
> SSO keeps one credential at the identity provider and sends signed proof to applications. Password synchronization copies password data into several systems so the same password works locally. SSO removes credential copies; password synchronization multiplies them.

## Why this note exists

When an organisation wants "one password for everything", two designs compete. The first is SSO. The second is password synchronization. Both make the user experience similar. They differ sharply in where credentials live and what an attacker gains from a breach.

This note explains both designs. It shows how password synchronization works, why teams choose it, and what risks it carries. It then contrasts it with SSO and explains a practical migration path. A reader should finish able to look at a design and say which model it really uses.

## Definition of each approach

SSO is an authentication arrangement where one authentication event at a central identity provider grants access to several applications. Applications trust signed proof. They do not receive the credential.

Password synchronization is a process that copies a changed password from one system to others. The user has one password value. A synchronization service detects a change and updates the stored verifier in each connected system. The user then signs in locally at each application with the same password.

The two approaches solve the same user problem. They solve it in opposite ways. SSO centralises authentication. Password synchronization distributes credential material.

> [!important]+ Synchronization is not authentication
>
> Copying a password to ten applications gives ten places where the password can be checked and stolen. It does not create a single authentication decision. It does not provide SSO. See [[01-SSO-Fundamentals]].

## How password synchronization works

A synchronization system has three parts.

- A source directory holds the authoritative password. Typically this is an on-premise directory such as Active Directory.
- A synchronization agent watches for changes. It captures a password change event and transforms the new password into a verifier suitable for the target system.
- A destination store receives the verifier. The destination may be a cloud directory or an application database.

Several methods exist.

Plain synchronization sends the password to each target over a protected channel. The target stores its own hash. This exposes the plaintext value to the synchronization service and to every target during the change event.

Hash synchronization sends a derived hash to the target. The source computes a hash using a specific algorithm and the target validates against it. This avoids sending the plaintext password across the cloud boundary in some designs. The derived value is still a password verifier and is still sensitive. It can be used in offline attacks if stolen.

Password-based synchronization often relies on a scheduled agent that reads change logs. A change may take minutes to propagate. During that window the old and new passwords may both work in different systems. This is confusing for users and useful to attackers.

The diagram below shows the shape of a synchronization design. Compare it with the SSO architecture in [[01-SSO-Fundamentals]].

```mermaid
flowchart TD
  U["User changes password"] -->|"new password"| SRC["Source directory"]
  SRC -->|"change event"| AG["Synchronization agent"]
  AG -->|"derived verifier"| DST1["Cloud directory verifier"]
  AG -->|"derived verifier"| DST2["Legacy application verifier"]
  U -->|"same password"| APP1["Application A local login"]
  U -->|"same password"| APP2["Application B local login"]
```

The critical observation is that the password material reaches multiple stores. Each store becomes a target. Each store has its own password policy and lockout rules.

## How SSO differs

SSO never sends the credential to applications. The identity provider authenticates the user and issues a signed assertion or token. The application validates the proof and creates a local session.

The difference is visible in four places.

1. Credential storage. SSO has one verifier store. Synchronization has many.
2. Policy. SSO applies policy at one point. Synchronization applies policy wherever a local login occurs.
3. MFA. SSO can require MFA once at the IdP. Synchronization cannot copy an MFA code into an application; each application would need its own MFA support.
4. Audit. SSO records one authentication event. Synchronization records local logins in many systems.

## Comparison table

| Aspect | SSO | Password synchronization |
|---|---|---|
| Where the credential lives | One identity provider | Source plus every target |
| What crosses the boundary | Signed proof | Password or derived verifier |
| MFA enforcement | Central and consistent | Must be implemented per application |
| Deprovisioning | Disable one account | Update or disable each target |
| Breach impact | One IdP compromise | Any one of several verifier stores |
| Offline login | Usually not available | Available because each target checks locally |
| User experience | One prompt, silent later logins | Same password, repeated prompts |
| Federation support | Native | Not provided |

The table shows why SSO is preferred. Synchronization survives in specific situations, usually where an application cannot be changed.

## Why password synchronization still exists

Synchronization is not irrational. It persists for good reasons.

Legacy applications may have no support for SAML or OpenID Connect. They can only check a local password. Synchronization lets those applications accept the corporate password.

Offline or disconnected systems may not reach an IdP. A local verifier is required.

Some cloud migration projects use synchronization as an interim step. A cloud directory holds a copy of the on-premise verifiers. Users can sign in to cloud services before a full SSO project is complete.

Regulatory or technical constraints may prevent an application from being modified. Synchronization is then the only way to align credentials.

These reasons are valid. The risk must still be understood and documented. Synchronization should be a bridge, not a permanent destination where SSO is possible.

## Security analysis

The dominant risk of synchronization is credential exposure at many points.

Consider a breach of one target application. If the target stores a verifier derived from the corporate password, an attacker can attempt offline guessing against that verifier. A weak password falls quickly. The attacker then holds a credential that works at every other synchronized system.

SSO changes the calculation. A breach of one application reveals no password verifier because the application never held one. The attacker may steal application sessions or tokens, but those are short lived and scoped to one application.

A second risk is propagation delay. During a password change window, an old verifier may remain active in a target. An attacker who knows the old password can still use it. A forced password reset after a compromise must reach every target before the incident is declared closed.

A third risk is policy drift. One target may lock accounts after five failures. Another may never lock. An attacker can guess against the weakest target and then use the recovered password everywhere.

A fourth risk is MFA bypass. If a target application accepts only a password, an attacker who steals the password does not face MFA at that target. The strong MFA policy at the source is irrelevant.

Mitigations include strict transport protection, short propagation intervals, strong password policy at every target, monitoring of all targets, and a plan to migrate each application to SSO.

Residual risk cannot be removed. A synchronized verifier remains a credential copy. Every copy is a liability.

## Practical scenario: a hybrid migration

A company runs an on-premise directory and a cloud service. Phase one synchronises password verifiers to the cloud directory. Users can sign in to the cloud service with their corporate password. Phase two configures the cloud service as an identity provider for other applications. Phase three moves each application to SAML or OpenID Connect. Phase four disables synchronization and keeps only the cloud IdP.

At each phase the risk profile changes. During phase one the organisation has two verifier stores. During phase three it has a mix of SSO and local logins. During phase four it reaches a single credential store.

A migration plan should record the phase per application. Without that record, nobody knows which systems still hold a verifier. A quarterly review should shrink the list.

## Practical example: reporting applications that still hold verifiers

A migration team keeps a simple inventory file. The script below counts applications that still use local password synchronization. All values are synthetic.

```json
{
  "applications": [
    {"name": "legacy-portal", "login_mode": "synced-password"},
    {"name": "intranet-wiki", "login_mode": "sso-oidc"},
    {"name": "billing-tool", "login_mode": "synced-password"},
    {"name": "hr-self-service", "login_mode": "sso-saml"}
  ]
}
```

Purpose: the file records the authentication mode of each application during a migration. Prerequisites: a local lab or planning environment. Dependencies: none.

```python
import json
import os

path = os.environ["LAB_APP_INVENTORY"]
with open(path, encoding="utf-8") as handle:
    data = json.load(handle)

remaining = [app["name"] for app in data["applications"]
             if app["login_mode"] == "synced-password"]
print("Applications with local verifiers:", len(remaining))
for name in remaining:
    print(" -", name)
```

The script filters applications whose login mode is `synced-password` and prints them. Expected output is two lines under the count for the sample. If a mode is spelled differently, the application is silently missed. A robust version would validate the allowed mode values.

Security considerations: the inventory contains no credentials. It is safe to store in a repository. Limitations: the file is manual and can become stale. A mature team derives it from configuration management.

> [!note]+ Code validation status
>
> The script is marked NOT_TESTED because it was not executed here. Output is illustrative.

## Common mistakes

- Calling password synchronization SSO because the password is the same everywhere.
- Allowing a target application to accept the old password after a reset.
- Synchronising to more targets than the business needs.
- Forgetting to remove a synchronization link after an application moves to SSO.
- Assuming MFA at the source protects a password-only target.
- Using a weak derived hash format that is fast to guess offline.

## Choosing between them

A simple decision rule helps. If an application can support a modern SSO protocol, use SSO. If it cannot, and the business needs a consistent password, use synchronization as a temporary measure with added monitoring. If the application holds sensitive data and cannot support SSO, consider replacing it rather than synchronising to it.

The rule favours SSO because it reduces the number of credential copies. Every synchronized system is a future incident waiting to happen.

## Advanced considerations

Large hybrid environments run synchronization and SSO in parallel for years. They need tooling to track which verifiers exist and when they were last used. A verifier store with no successful login in a quarter is a candidate for removal.

Some cloud IdPs support both hash synchronization and federation. A team may enable synchronization for resilience and federation for the main path. This reduces the chance that a user is locked out during a directory outage. The trade-off is that a credential copy remains. The design should document this explicitly.

In a Zero Trust design, password synchronization is a weakness. A Zero Trust model prefers phishing-resistant authentication and short-lived proof. A password verifier in many applications contradicts that direction.

## The credential lifecycle in each model

The difference between the two models is clearest when you follow a credential through its life.

In SSO, an account is created at the IdP. The credential is set once. MFA is enrolled at the IdP. Authentication happens at the IdP. A password change happens at the IdP. Account disablement happens at the IdP. Applications never see the credential. They only receive proof while the account is active.

In synchronization, an account is created at the source. The credential is set at the source and copied to each target. MFA may be enrolled at the source but cannot be copied. Authentication happens at each target that holds a verifier. A password change must propagate to every target. Account disablement must reach every target or the user may still sign in somewhere.

The SSO lifecycle has one write point. The synchronization lifecycle has many write points. Each write point is a chance for failure. A failed propagation leaves a stale verifier. A missed disablement leaves an orphaned account.

## Detailed comparison of MFA behaviour

MFA is the strongest practical argument for SSO. A time-based one-time password (TOTP) code or a security key response cannot be copied into an application database in a useful form. Each application would have to implement its own MFA check. Most legacy applications do not.

With SSO, MFA happens at the IdP. The IdP returns a signed statement that includes the authentication method. Applications can trust that MFA occurred because the statement is signed. A sensitive application can require that the method claim indicate a stronger factor.

With synchronization, each application sees only a password. Even if the corporate policy requires MFA, the legacy application cannot enforce it. An attacker who obtains the synchronized password can sign in there without a second factor. This is a real gap that is often overlooked in hybrid environments.

The practical rule is simple. If an application holds sensitive data and cannot support SSO, treat its password-only login as a known weakness and compensate with network controls, monitoring, and shorter password lifetimes. Do not assume the corporate MFA policy protects it.

## Federation and cloud considerations

Cloud services complicate the choice. A cloud service may offer both local accounts and federated sign-in. An administrator can choose.

If the cloud service is configured as a SAML or OpenID Connect relying party, SSO applies. The corporate IdP authenticates. The cloud service trusts signed proof. No password verifier is held by the cloud service.

If the cloud service is configured with password hash synchronization, a derived verifier is stored in the cloud. Users sign in with the corporate password. The cloud service holds credential material.

Some organisations enable both. Federation is the primary path. Synchronization is a fallback if the IdP is unreachable. This improves availability but keeps a credential copy. The decision should be explicit and recorded in the architecture document.

A third option is just-in-time provisioning. A cloud service creates an account on first federated login and then relies on the IdP thereafter. This avoids both long-term verifier copies and manual account creation.

## Incident response differences

The two models need different incident playbooks.

For an SSO incident, the primary actions are to contain the IdP, rotate its signing key, end IdP sessions, and propagate logout to applications. Applications hold no password verifier, so there is no password reset wave. The focus is on the IdP and the trust links.

For a synchronization incident, the response is broader. Every target that holds a verifier must be considered. A compromised password must be reset at the source and confirmed at each target. Stale verifiers must be found and removed. Logs from each target must be reviewed. The response takes longer because the credential exists in many places.

This difference is a strong argument for SSO. A smaller incident surface means a faster response.

## Detailed STRIDE analysis

Spoofing in a synchronized environment occurs when an attacker uses a password recovered from one target at all other targets. In SSO, the equivalent is theft of an IdP session or token. Both are serious, but a token can be short lived and sender-constrained while a password is reusable.

Tampering in synchronization occurs when a change event is altered in transit. Transport encryption and integrity checks protect it. In SSO, tampering targets assertions and tokens, which are protected by signatures.

Repudiation occurs when propagation events are not logged. An administrator cannot prove when a password changed at each target. Both models need audit, but synchronization needs it at every store.

Information disclosure is the defining risk of synchronization. A verifier is a credential copy. In SSO the only verifier is at the IdP.

Denial of service can affect the synchronization pipeline. A backlog of changes leaves accounts inconsistent. In SSO an outage affects new logins but not existing sessions.

Elevation of privilege occurs when a stale verifier or stale account state grants access after disablement. Both models need prompt revocation, but synchronization has more places to update.

The analysis shows that SSO reduces the number of places where controls must be correct. Fewer places means fewer mistakes.

## Practical example: comparing login prompts

A learner can observe the difference in a local lab. The lab has one application configured for local password login and one configured for OIDC SSO.

In the local application, the login form accepts a password. The application checks a local verifier. The user must enter the password again at every local application.

In the SSO application, the login button redirects to the IdP. After the first authentication, later applications sign in silently. The user never enters a password at the application.

The observation to record is where the password is typed. In SSO it is typed once at the IdP domain. In synchronization it is typed at many application domains. Each extra login form is another place a phishing site can imitate.

## Compliance and audit viewpoints

Auditors often ask where passwords are stored. A synchronized environment must list every store. Each store needs an owner, a policy, and a protection statement. The audit effort grows with the number of targets.

An SSO environment has one primary verifier store. The audit focuses on the IdP and on the validation performed by applications. This is easier to evidence.

Neither model removes the need for access reviews. SSO still requires checks on who has access to each application. Synchronization adds the extra burden of checking credential copies.

## Common mistakes revisited

- Describing a hash synchronization design as SSO in documentation.
- Believing MFA at the IdP protects a password-only target.
- Leaving a synchronization connector enabled after migration.
- Allowing a target verifier to accept an old password during a change window.
- Underestimating the incident response cost of many verifier stores.
- Failing to record which applications are still synchronized.

Each mistake is an argument for tracking the migration state explicitly.

## Guidelines for a safe hybrid state

A hybrid state is acceptable if it is controlled. The following guidelines keep it safe.

- Record every system that holds a verifier in a single inventory.
- Assign an owner and an expiry date to each synchronization link.
- Require transport encryption and integrity checks on every change channel.
- Verify after each password change that no old verifier remains active.
- Monitor every target for local logins that should have moved to SSO.
- Require stronger password rules at weak targets because they lack MFA.
- Review the inventory quarterly and remove one target each cycle.

The goal is to make the hybrid state shrink over time. A hybrid state that never shrinks becomes a permanent security debt.

## Key takeaways

Three ideas are worth memorising. They explain most design arguments in this area. SSO moves proof; synchronization moves credentials. A credential copy is a liability that persists until it is deleted. MFA cannot be copied into an application that does not support it. SSO also makes deprovisioning faster because one disablement covers every connected application.

## When synchronization is the only option

Some environments cannot use SSO. An embedded device may expose only a password field. A mainframe application may have no protocol for signed assertions. A disconnected site may never reach the IdP.

In these cases synchronization is a reasonable compromise. The design should compensate. Restrict network access to the application. Place it behind a gateway that adds MFA. Keep the password long and unique. Monitor local logins closely. Plan a replacement if the application supports sensitive data.

The point is not that synchronization is always wrong. The point is that it carries credential copies, and every copy must be justified.

## Final comparison note

A useful mental test is to ask where an attacker would look for a password. In an SSO design there is one answer. In a synchronized design there are many. That simple question captures the security difference more clearly than any feature list.

## Closing perspective

Identity projects often fail because teams focus on the login screen and ignore where credentials live. This note asks the harder question. The answer determines the incident surface for years to come.

## Summary

SSO centralises authentication and sends signed proof. Password synchronization copies credential material into several systems. The first reduces credential copies. The second multiplies them. Synchronization has a role for legacy and offline systems but should be a bridge toward SSO.

## References

- [NIST Special Publication 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) - NIST. July 2025. Accessed 2026-11-27.
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) - OWASP. Accessed 2026-11-27.
- [Microsoft Learn: Hybrid identity](https://learn.microsoft.com/azure/active-directory/hybrid/whatis-hybrid-identity) - Microsoft. Accessed 2026-11-27.
- [Microsoft Learn: Password hash synchronization](https://learn.microsoft.com/azure/active-directory/hybrid/how-to-connect-password-hash-synchronization) - Microsoft. Accessed 2026-11-27.
- [Security Assertion Markup Language (SAML) 2.0](https://docs.oasis-open.org/security/saml/v2.0/) - OASIS. March 2005. Accessed 2026-11-27.
- [OpenID Connect Core 1.0 incorporating errata set 2](https://openid.net/specs/openid-connect-core-1_0.html) - OpenID Foundation. 15 December 2023. Accessed 2026-11-27.
- [RFC 4510: Lightweight Directory Access Protocol Technical Specification Road Map](https://www.rfc-editor.org/rfc/rfc4510) - IETF. June 2006. Accessed 2026-11-27.
