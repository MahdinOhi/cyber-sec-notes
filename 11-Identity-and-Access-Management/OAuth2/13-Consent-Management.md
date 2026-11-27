---
title: Consent Management
module: Identity and Access Management
category: OAuth 2.0
difficulty: Intermediate
tags:
  - oauth2
  - consent
  - grants
  - governance
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - RFC 6749
  - RFC 9700
  - RFC 7009
---

# Consent Management

> [!info]+ Key idea
>
> Consent management is the ongoing process of recording, reviewing, changing, and revoking the permissions a resource owner gave to a client. It turns a one-time click into a controlled authorization record.

> [!important]+ Revoking consent is not the same as revoking a token
>
> Removing a grant stops future token issuance. Existing access tokens may remain valid until they expire. Short access token lifetimes make revocation effective in practice.

## Introduction

Consent is often treated as a screen that appears during login. In a mature system it is much more. It is a record that can be reviewed, changed, revoked, and audited. Managing that record is a security operation.

A consent decision links a user, a client, a set of scopes, and a time. The authorization server uses it to decide whether to skip the consent screen on later requests. An administrator may use it to answer questions during an incident. A user may use a dashboard to see which applications hold access.

This note describes consent as a management process. [[05-Consent-and-Client-Registration]] introduces registration and the first consent decision. [[25-Token-Revocation]] covers token revocation endpoints.

## The consent record

A consent record should contain the following fields.

- User identifier. This is a synthetic identifier in a lab.
- Client identifier from the registration record.
- Granted scopes as a set.
- Approval timestamp.
- Approval method, such as interactive consent or administrator policy.
- Request identifier for audit correlation.
- Expiry or next review date where policy requires one.

The record must not contain tokens. Tokens are transient credentials whose storage would expand the impact of a database compromise.

A record may be specific to a single authorization server. If a client works with several servers, each server maintains its own records. Do not merge them into a global store unless the trust model is clear.

## Consent lifecycle

The diagram below shows how consent moves through its states. Node labels are quoted and no semicolons are used.

```mermaid
flowchart TD
  REQ["Client requests scopes"] -->|"no existing grant"| SCR["Show consent screen"]
  REQ -->|"existing grant covers scopes"| SKIP["Skip consent"]
  SCR -->|"user approves"| STORE["Store consent grant"]
  SCR -->|"user denies"| DENY["Deny request"]
  STORE -->|"token issuance"| ACT["Active grant"]
  SKIP -->|"token issuance"| ACT
  ACT -->|"new scope requested"| SCR
  ACT -->|"user or admin revokes"| REV["Revoked grant"]
  ACT -->|"review date reached"| REVIEW["Re-consent check"]
  REVIEW -->|"still valid"| ACT
  REVIEW -->|"expired"| SCR
  REV -->|"new request"| SCR
```

Read the diagram as a loop. A grant is created, used, possibly extended with new scopes, reviewed, and revoked. A new request after revocation starts the process again.

## The consent decision

A good consent decision requires clear information. The screen should state the client name from the registration record. It should show the signed-in account so the user can notice a mistake. It should explain each scope in plain language.

The screen should not pre-approve dangerous scopes. Microsoft and other providers changed their consent interfaces after attackers exploited pre-approved permissions. Default to denial for sensitive scopes.

The decision should be granular. Approving read access must not approve write access. When a client returns with new scopes, the authorization server should treat only the new scopes as needing approval. Existing grants should remain intact.

## Persistence and re-consent

Persistent consent avoids prompting the user on every login. A server checks the requested scopes against stored grants. If all of them are covered, it can proceed.

Persistence needs limits. A grant that never expires becomes stale. A user may have approved an application years ago and forgotten it. Policies can require re-consent after a fixed period or when a sensitive scope is used.

Triggers for re-consent include a change in the client's scope set, a change in the user's role, a security incident involving the client, and a policy change. [[20-Access-Changes-and-Temporary-Access]] discusses change triggers in the identity lifecycle domain.

## Revocation flows

A user may revoke consent through a dashboard. The dashboard lists clients and scopes. Removing a grant deletes the record and denies future token issuance.

An administrator may revoke consent for a client across all users. This is useful after a compromise. The authorization server should also revoke refresh tokens associated with the grant so that silent renewal stops immediately.

Token revocation and consent revocation have different timing. An access token remains valid until expiry unless the deployment uses a revocation list. A refresh token can be revoked at the server and will fail on the next refresh. A short access token lifetime keeps the gap small.

## Administrative policy

An organization may decide consent for its users. An administrator can approve an application for a department so individual users are not prompted. This is efficient but concentrates trust.

Administrative approval should be logged with the approver and the scope set. It should be reviewed periodically. A sensitive scope should require a higher level of approval than a read-only scope.

A policy may also forbid certain scopes for public clients. For example, a write scope might be limited to confidential clients with strong authentication. This rule is enforced at token issuance, not only at the consent screen.

## Practical example: grant store operations

The example below models consent grants in memory. It shows the operations a consent manager performs.

```python
GRANTS = {}

def key(user, client):
    return (user, client)

def approve(user, client, scopes, method="interactive"):
    GRANTS[key(user, client)] = {
        "scopes": set(scopes),
        "method": method,
        "active": True
    }

def covers(user, client, requested):
    grant = GRANTS.get(key(user, client))
    if not grant or not grant["active"]:
        return False
    return set(requested).issubset(grant["scopes"])

def add_scopes(user, client, new_scopes):
    grant = GRANTS.setdefault(key(user, client), {"scopes": set(), "active": True})
    grant["scopes"].update(new_scopes)

def revoke(user, client):
    grant = GRANTS.get(key(user, client))
    if grant:
        grant["active"] = False
```

Purpose: demonstrate the core operations of a consent store.

Prerequisites: Python 3. Identifiers are synthetic strings.

Dependencies: none.

Explanation: `approve` creates a grant. `covers` checks whether existing consent satisfies a request. `add_scopes` implements incremental authorization. `revoke` deactivates a grant without deleting history.

Expected use: call `covers` before showing a consent screen. Call `add_scopes` after the user approves extra scopes. Call `revoke` when consent is withdrawn.

Error handling: a missing grant returns false rather than raising. That is the safe default.

Security considerations: a production store must authenticate every operation and log changes. Do not expose these functions through an unauthenticated interface.

Limitations: the in-memory store loses data on restart and has no timestamps. It was not executed while writing this note, so no output is claimed.

## Audit and review

Consent events should be logged separately from token events. Useful entries include consent granted, consent denied, scopes added, consent revoked, and administrator policy changes. Each entry should carry a user identifier, client identifier, scope set, actor, and timestamp.

A periodic review asks whether each grant is still needed. Unused grants should be removed. A grant with sensitive scopes should be confirmed by the user or an administrator. [[25-Access-Review-and-Certification]] describes the review process more generally.

Logs must not contain tokens or secrets. A request identifier lets an investigator correlate a consent decision with later token events.

## Common mistakes

A common mistake is treating consent as permanent. Another is approving all requested scopes when the user only understood some. A third is failing to revoke refresh tokens when consent is withdrawn.

A fourth mistake is showing a client name supplied in the authorization request rather than the registered name. A fifth is ignoring consent when a client returns with a larger scope set.

## Consent user experience in detail

The consent screen is a security control implemented as a user interface. Its wording determines whether the user can make a sound decision.

The screen should state the signed-in account. An attacker who starts a flow while the user is signed into the wrong account can cause confusion. Showing the account lets the user stop.

The screen should name the client using the registration record. A client-supplied display name is untrusted. Verified publisher information helps when names are similar.

The screen should describe each scope in plain language. "Read your photo titles and thumbnails" is clearer than `photos.read`. It should state the consequence of approval.

The screen should offer a clear deny action. A flow that only offers accept relies on user frustration.

Sensitive scopes deserve extra friction. A service may require re-authentication before granting a scope that allows payments or account changes. This is a form of step-up authorization.

## A consent policy engine

An authorization server can separate the decision from the screen. A policy engine takes the user, client, scopes, and context. It returns one of three outcomes: approve silently, prompt the user, or deny.

Policy inputs may include the user's role, the client's registration, the scope sensitivity, the time since last authentication, and organizational rules. A read-only scope for an approved internal application may be approved silently. A payment scope always prompts.

Keeping policy separate makes it testable. A reviewer can inspect the rules without reading the user interface code. It also supports consistent behaviour across different clients.

The final decision is still recorded as a grant. A silent approval from policy must be stored with its approval method so an auditor can distinguish it from an interactive click.

## Incident response with consent

When a client is compromised, consent records help define the blast radius. A responder queries which users granted which scopes to that client. The answer determines which accounts need review.

The responder then revokes the grants and the associated refresh tokens. Access tokens remain valid until expiry unless a revocation list is available. Users may be asked to re-consent when they next use the service.

Consent logs also help detect slow attacks. A client that gradually requests one new scope per week may avoid triggering a broad alert. A review of grant changes over a long period reveals the pattern.

## User-facing management

A consent dashboard should let a user see active grants. Each entry should show the client name, granted scopes, approval time, and approval method. A remove action should revoke the grant and its refresh tokens.

The dashboard itself is a protected resource. It must require authentication and should require recent authentication for changes. An attacker with access to an unlocked device could otherwise remove security controls or approve a malicious client.

A user who removes a grant may be surprised when the application stops working. The interface should explain that the application will ask again next time.

## Review questions

1. Which fields belong in a consent record?
2. How does revoking consent differ from revoking a token?
3. What triggers re-consent?
4. Why must the consent screen use the registered client name?
5. What should a responder do when a client is compromised?

## Consent in federated systems

When a user's identity comes from another organization, consent becomes more complex. The authorization server may not own the user record. It receives an assertion from an identity provider and must decide whether the asserted user may approve a scope.

A federated design separates authentication from consent. The identity provider authenticates the user. The authorization server records the consent decision against a subject identifier that is stable for that federation. See [[10-Identity-Providers-and-Service-Providers]] for the provider roles.

The subject identifier must be pairwise or carefully scoped. A global identifier that is shared with every client allows correlation across services. A pairwise identifier gives each client a different subject value while the authorization server still links them internally.

Consent records in a federation should name the identity provider as well as the user. An auditor may need to know which provider asserted the identity at the time of approval.

## Consent and privacy obligations

Consent records are personal data in many jurisdictions. They reveal which applications a person uses and what access they granted. A deployment should apply data minimization and retention limits.

Store only the fields needed for security and audit. Do not store more identity attributes than the authorization decision requires. Apply a retention period to consent history and delete records that are no longer needed.

A user may have a right to obtain or delete their consent records. An organization should plan for that before the store grows large. A clear data map helps. [[29-Identity-Audit-Trails]] describes audit data handling more generally.

## Consent APIs and automation

Large organizations often need to manage consent programmatically. An internal API may let an administrator list grants for a user, add a grant after an approved request, or revoke grants during offboarding.

Such an API is highly privileged. It must require strong authentication and an authorization check for the administrator. Every call must be logged with the actor and the reason. A bulk revocation tool should require approval before it runs.

Automation should not bypass the user's rights. A policy that silently approves a scope on the user's behalf should be documented and reviewable. Users should be able to see what was approved for them.

## Metrics and monitoring

Useful consent metrics include the number of active grants per client, the rate of new grants, the rate of revocations, and the number of grants with sensitive scopes. A sudden increase in grants for one client may indicate a consent phishing campaign.

A high revocation rate may indicate user confusion or a change in the consent interface. A low revocation rate is not necessarily good. Users may simply never review their grants.

Alerts should focus on anomalies rather than absolute values. A baseline per client and per department makes the signal meaningful.

## Migration and cleanup

Consent stores accumulate stale records. A cleanup campaign should identify grants for disabled clients, removed users, and scopes no longer offered. These records should be revoked and archived according to the retention policy.

When a client is re-registered with new scopes, old grants should not carry over automatically. A new registration is a new trust decision. The user should approve again.

## Review questions

1. How does federation change consent management?
2. Why are consent records considered personal data?
3. What controls should an internal consent API have?
4. Which consent metrics are useful?
5. Why should grants not carry over to a re-registered client?

## Synthetic case study: an application review

A synthetic organization reviews its consent records each quarter. The administrator opens a report that lists clients with active grants, the number of users who approved each client, and the scopes involved.

One entry stands out. A client named `legacy-importer` holds `records.write` for forty users. The application was retired six months ago. The administrator confirms with the application owner, revokes all grants, and disables the registration. Refresh tokens associated with those grants are revoked at the same time.

Another entry shows a new client with a payment scope. The scope requires administrator approval under policy. The grant was created by an interactive user consent, not by policy. The administrator treats this as a policy gap and changes the rule so the scope now requires re-authentication and administrator approval.

A third entry shows a client whose grants were approved over a year ago. Policy requires re-consent after twelve months. The system marks those grants for review and prompts users on their next authorization request.

The review produces an audit record. It lists the actor, the changes, and the reasons. No token values appear in the record.

## Security analysis with STRIDE

Spoofing. A user may be tricked into approving a malicious client. Verified client names and clear scope descriptions help.

Tampering. An administrator may modify a grant record without authorization. Require strong authentication and log every change.

Repudiation. Log consent granted, denied, changed, and revoked with actor and timestamp.

Information disclosure. A consent dashboard reveals application usage. Protect it with authentication and recent re-authentication for changes.

Denial of service. A bulk revocation tool can disrupt many users. Require approval and dry runs.

Elevation of privilege. A scope that should require policy approval must not be grantable by a plain user click. Enforce this at the authorization server.

## Operational runbook

Run a quarterly review of active grants. Look for retired clients, unused scopes, and grants older than policy allows.

Verify that sensitive scopes require the documented approval level. Test by attempting a grant with a synthetic user.

When revoking a grant, also revoke associated refresh tokens. Confirm that the client receives `invalid_grant` on the next refresh.

Keep consent logs separate from token logs. A reviewer should be able to answer who approved an application without reading token events.

## Review questions

1. Why should a retired client's grants be revoked?
2. What does a policy gap for a sensitive scope look like?
3. Why revoke refresh tokens with consent?
4. Which STRIDE category covers an unlogged grant change?
5. How often should a grant review occur?

## Consent and token issuance timing

A consent decision affects token issuance but not necessarily tokens already issued. An access token may remain valid for minutes after consent is withdrawn. A refresh token can be revoked immediately at the authorization server, stopping renewal.

A deployment that needs immediate effect for access tokens must add a revocation mechanism that resource servers consult. Without one, the only guarantee comes from short lifetimes. This is a design trade-off, not a protocol failure.

The user interface should set expectations. A dashboard that says access was removed should explain that an application may continue until its current token expires. A clear message prevents confusion and support tickets.

## Consent records in incident response

When a client is compromised, a responder needs three answers quickly. Which users granted access to it? Which scopes were granted? When were those grants created? A well-indexed consent store answers all three.

The responder then revokes grants and refresh tokens. Access tokens expire on their own. A note in the incident record should state that existing access tokens may remain valid until expiry.

After the incident, a review should ask why the client held those scopes. If a low-risk application held a sensitive scope, the registration process needs tightening. Consent management and client registration are two halves of the same control.

## Review questions

1. What happens to an access token after consent is withdrawn?
2. How can a deployment make revocation immediate for access tokens?
3. What three questions should a consent store answer during an incident?
4. Why should the user interface explain token timing?
5. What process should be reviewed after a consent-related incident?

## Consent in client offboarding

When an application is retired, consent management is part of the offboarding checklist. Disable the registration, revoke grants, revoke refresh tokens, and archive the consent history under retention policy. Leaving grants active after retirement gives an attacker a path to token issuance for a service nobody monitors.

The offboarding record should name the person who approved the retirement. This closes the audit trail.

## Consent and identity lifecycle

Identity lifecycle events should trigger consent actions. When a user leaves an organization, their grants should be revoked along with their accounts. When a user changes role, grants for scopes no longer appropriate should be reviewed. [[21-Suspension-and-Deprovisioning]] describes the lifecycle side of this process.

## Consent checklist for deployments

A deployment should confirm the following controls. Consent screens show the registered client name. Scope descriptions are plain language. Sensitive scopes require extra approval. Grants record user, client, scopes, method, and time. A user can view and revoke grants. Revocation also removes refresh tokens. Policy changes trigger re-consent. Reviews run on a schedule. Logs contain no tokens.

These controls turn consent from a click into an auditable decision. A system that has only the click but none of the records cannot support an investigation.

## The cost of poor consent management

A stale grant gives a retired application a path to tokens. A vague consent screen produces approvals the user did not understand. A grant without a recorded method cannot be audited. A revocation that leaves refresh tokens active fails to end access. Each defect weakens the meaning of consent.

The remedy is to treat consent as a record with a lifecycle. Create it with clear information. Store it with enough context. Review it. Revoke it completely. Those four steps make consent a real control.

## Summary

Consent management records, reviews, and revokes the permissions users give to clients. Store grants without tokens, require re-consent on meaningful changes, revoke refresh tokens when consent is withdrawn, and audit every change. Short access token lifetimes keep revocation effective.

## References

- [RFC 6749: The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749) — IETF. Accessed 2026-11-27.
- [RFC 9700: Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [RFC 7009: OAuth 2.0 Token Revocation](https://www.rfc-editor.org/rfc/rfc7009) — IETF. Accessed 2026-11-27.
- [RFC 7591: OAuth 2.0 Dynamic Client Registration Protocol](https://www.rfc-editor.org/rfc/rfc7591) — IETF. Accessed 2026-11-27.
- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html) — OpenID Foundation. Accessed 2026-11-27.
