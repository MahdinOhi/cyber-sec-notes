---
title: Account Linking Vulnerabilities
module: Identity and Access Management
category: OpenID Connect
difficulty: advanced
tags:
  - oidc
  - account-linking
  - identity
  - attack
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://openid.net/specs/openid-connect-core-1_0.html
  - https://www.rfc-editor.org/rfc/rfc9700
  - https://pages.nist.gov/800-63-4/
---

# Account Linking Vulnerabilities

> [!info]+ Key idea
>
> Account linking connects an external identity to a local account. The link must be keyed by issuer and subject and confirmed through a trusted channel. Trusting an unverified email claim lets an attacker register at a provider they control and take over a victim's account.

## Introduction

Many applications let a user sign in with an external identity provider and connect that identity to an existing account. This is account linking. Done carefully, it is convenient and safe. Done carelessly, it creates one of the most common account takeover paths in federated identity.

The danger is that an external provider can assert values about a person, and some of those values are easy for an attacker to control. An email address in an ID token is only a claim. Unless the provider verifies ownership and the relying party checks the verification flag, the address proves nothing. A malicious provider can issue a token with any email value it likes.

This note explains the attack, the safe linking procedure, and the checks that must be present in code. It builds on [[23-Issuer-Subject-Audience]] for the issuer and subject pair and on [[27-ID-Token-Validation-Steps]] for token validation.

## What Is Being Linked

An account link is a record in the relying party's database. It connects a local account to a tuple of issuer and subject from an external provider. The tuple is the durable identifier because OpenID Connect requires the issuer to keep the subject stable and never reassigned.

The record may also store profile attributes such as email address and name. Those attributes are not identifiers. They can change, can be unverified, and may be deliberately false. Treating them as identifiers is the root cause of most linking vulnerabilities.

A link may be created automatically on first login or explicitly through an account settings page. Automatic creation is safe only when the provider is trusted and the application policy permits it. Explicit linking of an external identity to an existing account requires stronger checks, because the act of linking grants access to that account.

## The Classic Attack

The attack proceeds in several steps. The attacker registers an account at an identity provider they control, or at a public provider that does not verify email ownership. They set the email address on that account to the victim's address.

The attacker then starts a login at the target application using that provider. The application receives a valid ID token with the victim's email address. If the application looks up the local account by email and links automatically, the attacker gains access to the victim's account.

Every cryptographic check can pass in this attack. The ID token is signed by a real provider, the issuer and audience are correct, and the signature verifies. The failure is a policy error: the application treated an unverified attribute as proof of identity.

## Attack Diagram

The diagram below shows the path from a forged email claim to account takeover and the gate that stops it.

```mermaid
flowchart TD
  A["Attacker registers at provider with victim email"] --> B["Provider issues valid ID token"]
  B --> C["Application looks up local account by email"]
  C --> D["Attacker gains victim account"]
  E["Application checks issuer and subject"] --> F["Requires verified email and step-up"]
  F --> G["Attack rejected"]
```

The attacker's token is cryptographically valid, so signature verification does not help. The decisive control is the policy that decides whether a claim may be used to link accounts.

## Defensive Requirements

### Use Issuer and Subject as the Key

The primary identifier for an external identity is the pair of issuer and subject. Store both, look up by both, and enforce uniqueness on both. Two providers may use the same subject value for different people, so subject alone is not sufficient.

When a login arrives, the application looks up the link record by issuer and subject. If a record exists, the local account is identified. If none exists, the login is either a new user or an explicit linking request. Do not fall back to email lookup.

### Require Verified Email

If the application uses email for linking, it must first check the `email_verified` claim. That claim is meaningful only when the provider actually verifies ownership, which must be established as part of provider trust. A public provider that lets anybody set any address is not suitable for email based linking.

Even with a verified flag, email is an attribute, not an identifier. Prefer a flow in which the user proves control of the existing account separately, such as signing in with the current credential before linking.

### Confirm Through a Trusted Channel

The strongest linking procedure requires the user to be authenticated in the local account before a new external identity is attached. The user signs in to the local account with the existing method, opens the account settings page, and starts the linking flow. The application stores the intent in the session, completes the external login, and only then writes the link record.

An independent confirmation, such as a message sent to the existing verified address or phone number, adds another barrier. It stops an attacker who has control of the browser session but not the mailbox. Use a maintained library for any token or code generation involved in the confirmation; do not invent a scheme.

### Enforce Uniqueness and Handle Conflicts

An issuer and subject pair must not be linked to two local accounts. If a login presents a pair that is already linked elsewhere, reject it and alert. The alternative, silently moving the link, is an account takeover vector.

Similarly, an attempt to link a second external identity to an account must require an authenticated session. If the new identity is already linked to a different account, reject the request. Log the conflict with issuer and account identifiers, not with personal data.

### Provide Unlink and Recovery

Users must be able to remove a link. The unlink operation requires a fresh authentication and should invalidate any sessions created through that link. If a link was created incorrectly, the ability to remove it limits the damage.

Recovery procedures must not reintroduce the vulnerability. A password reset that relies only on an external email claim is the same weakness in another form. Follow the account recovery guidance in NIST SP 800-63-4 and require a verified channel.

## Practical Code

### Python: Safe Linking Guard

Purpose: decide whether an external login may be linked to a local account. Prerequisites: Python 3.9 or later and a dictionary representing the link database. No secrets are stored in source.

```python
TRUSTED_ISSUERS = {
    "http://localhost:8080/realms/synthetic",
}

def resolve_link(claims, links):
    issuer = claims.get("iss")
    subject = claims.get("sub")
    if issuer not in TRUSTED_ISSUERS:
        raise ValueError("Issuer not trusted for linking")
    if not subject:
        raise ValueError("Missing subject")
    key = (issuer, subject)
    if key in links:
        return links[key]
    email = claims.get("email")
    verified = claims.get("email_verified") is True
    if email and verified:
        raise ValueError("Email matches but no explicit link exists")
    return None
```

The function never looks up an account by email. It returns an existing account only when the issuer and subject pair is in the link table. If an email matches a local account but no link exists, it raises an error so that the caller must run an explicit linking flow. Expected output is a local account identifier or `None`.

Error handling: a missing issuer raises the trust error; a missing subject raises the subject error. Security considerations: the trusted issuer set is local configuration, never a value from the token. Limitations: the example does not implement the explicit linking flow; that requires an authenticated local session.

### Python: Explicit Linking Check

Purpose: confirm that a linking request was started from an authenticated local session. Prerequisites as above.

```python
def complete_link(session, claims, links):
    if not session.get("authenticated_locally"):
        raise ValueError("Local authentication required before linking")
    pending = session.get("pending_link")
    if not pending:
        raise ValueError("No pending link request")
    key = (claims["iss"], claims["sub"])
    if key in links and links[key] != pending:
        raise ValueError("External identity already linked elsewhere")
    links[key] = pending
    return pending
```

The session must record a local authentication and a pending link target. Expected output is the linked local account identifier. A `ValueError` means the flow did not follow the required sequence. Security considerations: the session record must be server-side and bound to a secure cookie. Testing: attempt linking without local authentication and confirm rejection.

### Node.js Review Pattern

Purpose: show the equivalent check in a Node.js application. Prerequisites: Node.js 18 or later.

```javascript
const key = `${payload.iss}::${payload.sub}`;
const existing = linkTable.get(key);
if (existing && existing !== session.localAccountId) {
  throw new Error("External identity belongs to another account");
}
if (!existing && !session.pendingLink) {
  throw new Error("Explicit linking flow required");
}
```

The constructed key combines issuer and subject with a separator. In production, use a structured tuple rather than string concatenation if the issuer may contain the separator. Expected behaviour is rejection of any implicit link. Testing mirrors the Python examples.

## Lab Scenario

Purpose: reproduce the classic attack with synthetic identities. Prerequisites: two synthetic realms in the local provider and two local test accounts. Use only fictional users such as `alice-test` and `attacker-test`.

Procedure. In realm `malicious-lab`, create an account whose email claim is set to `alice-test@example.invalid` and whose subject is `attacker-subject`. Register the application with both realms. Start a login from the malicious realm and observe that the ID token carries the victim's email but a different issuer and subject.

Run the safe `resolve_link` function with those claims. The expected result is a trust error because the issuer is not in the trusted set. Then add the malicious issuer to the trusted set temporarily and run the function again. The expected result is `None`, because no issuer and subject link exists. In both cases the application refuses to grant access to the victim's local account.

Expected output format is a rejection message for each run. Error handling: a missing email claim means the realm was not configured for the email scope. Security considerations: use only the `.invalid` reserved domain for synthetic addresses. Limitations: the scenario does not model a provider that truly verifies email; it shows why verification and link state both matter.

## Detection and Monitoring

Log every linking attempt with the issuer, subject, local account identifier, and outcome. Alert on attempts where an email matches a local account but the issuer and subject pair does not. That pattern is the signature of the classic attack.

Also alert on a subject already linked to a different account, a link request without an authenticated local session, and a rapid sequence of link attempts across several accounts. A burst of such events suggests automated probing.

Review link records periodically. Remove links to providers that are no longer trusted. Confirm that every record contains an issuer and subject pair rather than an email address.

## Provider Trust Assessment

Before accepting email based linking from a provider, the relying party must know whether that provider verifies the addresses it asserts. This is a policy question, not a technical setting in the token. A managed enterprise provider normally verifies addresses during enrollment. A self-service provider may allow users to set any address, especially when it supports external identities of its own.

Record the answer in configuration. Keep a set of issuers that are trusted for verified email and a separate set that are accepted only for issuer and subject login. If a provider is not in the verified set, the application must not use its email claim to find or create a local account.

The `email_verified` claim is only meaningful when the provider is in that set. A false value is an explicit statement that verification did not happen; a missing value means the provider did not make the claim. Treat both as unverified.

Provider trust also covers subject stability. A provider that reassigns subject values can cause one person's login to resolve to another person's account. Before trusting a provider for automatic account creation, confirm that it follows the OpenID Connect requirement that subjects are locally unique and never reassigned.

## Linking Flows Compared

Three designs appear in practice, with different risk levels.

The first is automatic linking on first login by email. It is the least safe design and should not be used. Any provider that can assert the victim's email can take over the account.

The second is automatic account creation from issuer and subject. The application creates a new local account the first time it sees a trusted pair. This is safe when the provider is trusted and the application accepts users from it. The account has no connection to an existing email based account until an explicit link is made.

The third is explicit linking from an authenticated session. The user signs in locally, requests a link, completes the external login, and the application writes the link record. This is the correct design when connecting an external identity to an existing account. It requires the application to store a pending link intent in the session and to check it when the external login returns.

A related design is just-in-time provisioning into an organisation. In that model the provider asserts group or role claims and the application creates an account with those attributes. The same rules apply: trust the issuer and subject pair, validate all claims, and do not grant privileges based on an unverified attribute.

## Data Model and Migrations

A sound link table stores at least the issuer, the subject, the local account identifier, and a creation timestamp. The pair of issuer and subject is the unique key. An email column may exist for display, but it must not be used for lookup.

Older applications sometimes have link tables keyed by email. Migrating them requires care. For each existing record, determine the issuer and subject of the external identity and write a new pair. Then mark the email column as non-authoritative. Until the migration is complete, disable automatic linking so that the old logic cannot create new vulnerable records.

A useful migration check is to count link records whose issuer or subject is empty. Those records cannot be validated and should be removed after confirming with the affected users. Another check is to find pairs that map to more than one local account; each such conflict needs manual review.

Session records also need attention. A pending link intent should carry the local account identifier and a short expiry. If a user abandons the flow, the intent must be discarded. Leaving pending intents indefinitely creates a window in which a later external login could complete an old link.

## Testing Checklist

A linking test suite should cover six cases. A trusted issuer and subject pair with an existing link resolves to the correct account. An unknown pair does not resolve by email. A provider with an unverified email claim cannot create a link. A link request without local authentication is rejected. A pair already linked to another account is rejected. An unlink operation removes the record and invalidates sessions created through it.

Assert the reason for each rejection. A test that only checks that no account was returned can pass because of an unrelated error. Record the provider version and the synthetic identities used, and include the results in the lab report.

## Email Verification in Depth

The `email_verified` claim is a boolean statement by the provider that it verified control of the address. It is not a proof created by the relying party. Its value is only as good as the provider's enrollment process.

A provider that verifies address ownership during registration can assert the flag with confidence. A provider that allows self-service changes without confirmation cannot. A provider that accepts external identities may mark an address verified because it was verified at another provider, which extends a chain of trust that your organisation may not accept.

When email is used in a linking decision, check three things together. The issuer must be in the trusted set for verified email. The claim must be present and true. The local account must have been identified through an authenticated session or a confirmed channel. If any of the three is missing, stop and require an explicit linking flow.

A useful extra check is to compare the returned email with the address already stored on the local account. If they differ, require confirmation before updating the profile. A silent update can be used to prepare a later takeover of a different flow.

## User Communication and Consent

Linking changes the ways a user can access an account, so the user should understand what is happening. Show a clear screen that names the provider and the local account, and explain that completing the external login will connect them. Avoid ambiguous wording that could make a user believe they are only signing in.

After linking, send a notification to the existing verified channel. The message should say which provider was linked and when, and should include a way to report an unexpected change. Use a synthetic address in the lab.

Consent for linking is not the same as OAuth consent for sharing data with a client. OAuth consent is shown by the provider and covers release of attributes to the application. Linking consent is shown by the application and covers the change to the local account. Both are needed in a careful design.

## Session and CSRF Considerations

The linking flow is a state-changing operation and must be protected like any other. The request that starts the flow should carry a unpredictable state value bound to the authenticated local session. When the external login returns, the application checks that value before writing any link record.

Cross-site request forgery is a real risk here. An attacker who can cause a logged-in user's browser to start a linking flow might attach the attacker's external identity to the victim's account. The state check stops that, because the attacker cannot read the value stored in the victim's session.

The external login itself also needs nonce and PKCE. The nonce binds the returned ID token to the request, and PKCE binds the code exchange to the client. [[35-OIDC-Login-Flow]] shows the full request construction. After the token is validated, the application checks the pending link intent and only then writes to the database.

## Common Mistakes

The first mistake is looking up accounts by email claim. The second is ignoring `email_verified`. The third is using subject alone as the key. The fourth is allowing linking without a prior local authentication.

The fifth mistake is silently moving a link when a conflict appears. The sixth is omitting an unlink function. The seventh is treating a provider that any attacker can register with as a trusted source of email addresses. The eighth is using the same verification token for password reset and account linking, which lets one weakness affect two flows.

### Auditing Link Records

A link record is a security decision made at a point in time. Keep an audit trail that records who initiated it, which provider was involved, when it happened, and whether it followed an explicit flow. Store the issuer and subject, not the email claim. The audit entry itself must not contain a token.

Review link records periodically. Look for pairs with missing issuers or subjects, multiple links to the same local account from the same provider, and links created without a corresponding local authentication event. Each pattern deserves investigation. Remove stale links to providers that are no longer trusted.

When a provider is removed from the trusted set, disable its links rather than merely hiding them. A login from that issuer must fail at the issuer check. If the provider is later restored, re-enable links only after reviewing them.

### Deprovisioning and Link Removal

A leaver process must remove external links as well as disable the local account. Otherwise a user who still controls the external identity may be able to create a fresh local account through automatic provisioning and inherit cached attributes. the JML workflow notes in `IAM-Fundamentals/` cover the wider lifecycle; the link table is part of that inventory.

After removing a link, end all sessions created through it. A session that survives link removal is still a live credential. The session store needs an index by issuer and subject so that the handler can find those records quickly.

### Provider Metadata Changes

A provider may change its issuer string during a migration. That change breaks every link keyed by the old issuer. Plan a migration that rewrites link records deliberately, with verification that the new subject values refer to the same people. Do not solve the problem by accepting both issuers indefinitely; that widens the acceptance domain.

Pairwise subjects create another migration issue. Changing the pairwise derivation changes every subject value. The provider must supply a mapping or a transitional claim that lets the application rewrite links. Without such a mapping, ask users to re-link explicitly from an authenticated session.

### User Communication

Tell users when a link is added or removed. A short notification to the existing verified channel is enough. Include the provider name and a way to report an unexpected change. This is a detection control as well as good practice, because the user may notice an link they did not request.

Avoid wording that suggests the provider now controls the account. The account remains local; the link is one way to sign in. Clear wording reduces confusion during support incidents.

### Testing Notes

All examples in this note use synthetic identities. No live provider was contacted while writing it, and code is `NOT_TESTED`. Record the provider version and the observed rejection reasons in the lab report. Do not include real personal data or token values.

## Summary

Account linking must connect an issuer and subject pair to a local account through an explicit, authenticated flow. Email addresses are attributes, not identifiers, and must never be used as the sole linking key. Require local authentication before linking, check `email_verified` when email is used, enforce uniqueness of issuer and subject, and provide a safe unlink path. Detect attempts that rely only on a matching email.

## References

- [OpenID Connect Core 1.0, Section 2 and Standard Claims](https://openid.net/specs/openid-connect-core-1_0.html) — OpenID Foundation. Accessed 2026-11-27.
- [NIST SP 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) — NIST. July 2025. Accessed 2026-11-27.
- [RFC 9700: Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [RFC 7519: JSON Web Token (JWT)](https://www.rfc-editor.org/rfc/rfc7519) — IETF. Accessed 2026-11-27.
- [OpenID Connect Discovery 1.0](https://openid.net/specs/openid-connect-discovery-1_0.html) — OpenID Foundation. Accessed 2026-11-27.
