---
title: Origin Binding and Phishing Resistance
aliases:
  - Phishing Resistant Authentication
  - Origin Bound Credentials
tags:
  - web-security
  - authentication
  - phishing
  - webauthn
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Origin Binding and Phishing Resistance

> [!info]+ Key idea
>
> Origin binding ties a credential to the website where it was created. The browser refuses to use the credential on any other origin, so a fake site cannot obtain a usable login. This is what makes WebAuthn credentials phishing resistant.

## 1. Fundamentals

### 1.1 What phishing means in authentication

Phishing is an attack where a user is tricked into entering credentials on a fake website that looks like a real one. If the credential is a password, the attacker can replay it at the real site. If the credential is a one-time code, the attacker can relay it in real time. Both work because the credential is not tied to the site where it is used.

### 1.2 Definition of origin binding

Origin binding is a property of a credential where the authenticator and browser associate it with a specific relying party identifier. A credential created for one site cannot be used by another site. The browser enforces this by checking the origin of the page that requests the credential against the relying party identifier recorded with it.

The origin of a web page is the combination of scheme, host, and port. For example, `https://app.example.local:443` has scheme `https`, host `app.example.local`, and port `443`. A page on a different host or scheme has a different origin.

### 1.3 Definition of phishing resistance

A phishing-resistant authentication method is one where a fake site cannot obtain a credential that works at the real site. The FIDO Alliance and NIST use this concept to distinguish strong methods from those that only add steps. Passwords, SMS codes, and push approvals are not phishing resistant. WebAuthn credentials with correct relying party binding are.

### 1.4 Simple example

A user has a passkey for `bank.example.local`. An attacker sends a link to `bank.example.evil`. The fake page looks identical and asks the user to sign in. The browser sees that the relying party does not match the stored credential and does not offer it. The user may approve other actions on the fake page, but no usable signature is produced for the real bank.

### 1.5 Methods compared

| Method | Phishing resistant | Why |
|---|---|---|
| Password | No | Replayable anywhere |
| SMS or email code | No | User can be tricked into entering it |
| TOTP code | No | Code is valid for a time window and can be relayed |
| Push approval | No | User can be tricked into approving |
| WebAuthn credential | Yes | Browser enforces origin binding |

## 2. Architecture and Technical Internals

### 2.1 Where binding happens

```mermaid
flowchart LR
  RP["Credential Registered at app.localhost"] --> A["Authenticator Stores Credential with RP ID"]
  P["Fake Page at app.evil.local"] --> B["Browser Checks Origin"]
  B -->|"Origin does not match"| C["No Credential Offered"]
  A --> D["Real Page Requests Signature"]
  D --> E["Browser Confirms Match and Signs"]
```

The check happens in the browser before the authenticator is asked to sign. The relying party later validates the relying party hash in authenticator data. Both sides reinforce the same property.

### 2.2 Relying party identifier

The relying party identifier is a string that names the site. WebAuthn allows an exact host or a registrable parent domain. An exact host gives the strongest binding. A parent domain lets subdomains share credentials, which is useful but widens the scope.

The browser computes SHA-256 of the relying party identifier and places the digest at the start of authenticator data. The relying party recomputes the hash and compares. A mismatch means the assertion was produced for another identifier.

### 2.3 Client data origin

The browser writes the page origin into client data. The relying party compares it with the expected origin using exact string equality. In WebAuthn Level 2, a `crossOrigin` flag indicates whether the call came from a cross-origin iframe. A relying party should reject cross-origin calls unless it deliberately supports them.

### 2.4 The role of user verification

Origin binding stops a fake site from obtaining a signature for the real site. User verification stops a person with physical access to an unlocked device from authenticating. The two controls are complementary. A phishing-resistant method should include both.

### 2.5 Token binding history

An earlier proposal called Token Binding aimed to bind HTTP tokens to TLS connections. It was deprecated and is not widely deployed. WebAuthn achieved origin binding through the browser instead. Readers may see old documents mentioning token binding; treat them as historical.

## 3. Security Analysis

### 3.1 Password phishing

An attacker tricks a user into typing a password on a fake page. The password works at the real site because it carries no origin information. Origin-bound credentials eliminate this path.

### 3.2 Real-time relay attacks

Some attacks relay one-time codes from the real site to the fake site in real time. The user enters a code, and the attacker uses it immediately. Because the code is not tied to the origin, the attack works. An origin-bound signature cannot be relayed in this way because the fake site's origin differs.

### 3.3 Reverse proxy phishing

A more advanced attacker places a reverse proxy between the user and the real site. The proxy serves the real site's content under a different domain. Passwords and codes still work through the proxy. WebAuthn blocks this because the browser sees the proxy's origin, which does not match the credential.

### 3.4 Malicious subdomain

If a relying party identifier is a parent domain, a malicious subdomain may be able to request the credential. The fix is to use the exact host where possible or to control all subdomains. This is a design decision with real security consequences.

### 3.5 Detection

Phishing attempts can be detected at the identity provider through failed assertions from unexpected origins and through user reports. A relying party should alert on origin mismatches in validation failures, which indicate an attempted attack or a configuration error.

## 4. Practical Implementation

### 4.1 Setting the relying party identifier

```python
def rp_id_for_host(host):
    return host
```

Explanation: for a site served from a single host, the relying party identifier should equal that host. The dependency is the Python standard library. Expected output is the host string. A common error is to set the identifier to a parent domain by habit, which broadens credential scope.

### 4.2 Checking client data origin

```python
EXPECTED_ORIGIN = "http://127.0.0.1:8000"

def check_origin(client_data):
    if client_data.get("origin") != EXPECTED_ORIGIN:
        return False
    if client_data.get("crossOrigin", False):
        return False
    return True
```

Explanation: the function requires exact origin equality and rejects cross-origin calls. Expected output is a boolean. A common error is to compare only the host and ignore scheme or port.

### 4.3 Vulnerable and corrected origin checks

Here is a vulnerable check.

```python
# Vulnerable: compares only the host portion of the origin.
def vulnerable_origin(client_data):
    return "app.localhost" in client_data.get("origin", "")
```

Here is the corrected check.

```python
# Corrected: exact comparison of the full origin string.
def safe_origin(client_data, expected):
    return client_data.get("origin") == expected
```

The vulnerable function accepts `https://app.localhost.evil.local` because it contains the substring. The corrected function accepts only the exact origin.

### 4.4 Lab verification checklist

1. Register a credential at an origin served from `127.0.0.1`.
2. Confirm login works at that origin.
3. Attempt login from a different port and confirm the credential is not offered.
4. Attempt login from a different host name and confirm rejection.
5. Confirm the relying party hash in authenticator data is checked.
6. Confirm a cross-origin iframe call is rejected.

## 5. Advanced Practice and Enterprise Considerations

### 5.1 Policy for phishing resistance

An organization should define which authentication methods count as phishing resistant. NIST SP 800-63B discusses this concept in its authenticator guidance. A policy might require WebAuthn for administrative access while allowing weaker methods for low-risk applications.

### 5.2 Mixed environments

Some users cannot use phishing-resistant methods on every device. Provide a fallback that is clearly documented and apply extra monitoring to it. Do not silently downgrade, because users and auditors need to know which method was used.

### 5.3 Domain migration

Changing the domain of a service can invalidate credentials bound to the old domain. Plan a migration where users register new credentials before the old domain is retired. Support both relying party identifiers during the transition.

### 5.4 Standards direction

WebAuthn Level 2 defines the `crossOrigin` field and backup flags. FIDO Alliance guidance describes phishing-resistant authentication. Readers should check current recommendations because the definition has been refined over time.

## 6. Worked Examples and Deeper Analysis

### 6.1 A phishing attempt step by step

An attacker registers `bank.example.evil` and copies the real login page. A user receives a message and clicks the link. The fake page asks the user to sign in with a passkey. The browser checks whether a credential exists for `bank.example.evil`. None exists for that relying party, so the browser does not offer the real credential. The attacker obtains nothing usable.

If the same user had a password, it would be typed into the fake page and sent to the attacker. If the user had a one-time code, the attacker could relay it. The difference is entirely due to origin binding.

### 6.2 Exact host versus parent domain

A site served at `app.example.local` can register a credential with an identifier of `app.example.local` or `example.local`. With the exact host, only that host can use the credential. With the parent domain, `mail.example.local` and `admin.example.local` can also use it. The parent choice is convenient when a company owns all subdomains, but dangerous if a subdomain is compromised or delegated to a third party.

### 6.3 Case study: substring origin check

A relying party checks whether the origin contains its domain name. An attacker uses `app.localhost.attacker.local`. The substring check passes. The relying party accepts an assertion produced in the wrong context. The fix is exact string comparison of the full origin.

### 6.4 Case study: credential on shared domain

A service sets the relying party identifier to a parent domain that includes a marketing subdomain hosted by a third party. The third party can request assertions using the credential. The fix is to use the exact host or to move the third party content off the parent domain.

### 6.5 Testing locally

1. Serve a relying party from `127.0.0.1:8000` and register a credential.
2. Confirm login at that origin.
3. Serve the same page from `127.0.0.1:8001` and confirm the credential is not offered.
4. Serve from `localhost:8000` and confirm the origin differs.
5. Confirm the server rejects a client data origin that does not match exactly.
6. Confirm the server rejects a cross-origin iframe request.

Record observed behavior and mark untested steps.

### 6.6 Common errors

- Using a parent domain without need. Fix: use the exact host.
- Comparing only the host part of the origin. Fix: compare the full string.
- Ignoring the cross-origin flag. Fix: reject cross-origin calls by default.
- Assuming user verification provides phishing resistance. Fix: require origin binding too.
- Keeping passwords as a silent fallback. Fix: document and monitor fallback use.

## 7. Design Review Checklist

1. Confirm the relying party identifier is chosen deliberately.
2. Confirm the page origin is served over HTTPS in production.
3. Confirm client data origin is compared exactly.
4. Confirm the relying party hash is validated.
5. Confirm cross-origin calls are rejected unless explicitly supported.
6. Confirm user verification is required for high assurance.
7. Confirm fallback methods are documented and monitored.
8. Confirm domain migrations include credential re-registration.
9. Confirm logs capture origin mismatches.
10. Test credential behavior across origins locally.

## 8. Final Notes

Phishing resistance is a protocol property, not a user training outcome. A method is phishing resistant only when the credential cannot be used at the wrong site even if the user is fully deceived. Origin binding provides that property. Any fallback that lacks it weakens the system to the level of that fallback.

## 9. Extended Discussion

### 9.1 Why user training is insufficient

Training helps users recognize suspicious messages, but attackers can produce convincing pages and urgent prompts. Even careful users make mistakes under pressure. A security design that depends on perfect judgment will fail. Origin binding removes the need for perfect judgment by making the credential useless on the wrong site.

### 9.2 What an attacker can still do

A phishing-resistant login does not stop all attacks. An attacker who controls the user's unlocked device can use the credential. An attacker who takes over the sync account may obtain synced credentials. An attacker can still trick a user into authorizing a transaction after login. Phishing resistance addresses credential theft, not every form of fraud.

### 9.3 The relationship with transaction signing

Some systems extend WebAuthn to sign transaction details, not just a challenge. The user sees the amount and recipient on a trusted device and signs them. This gives a phishing-resistant approval for sensitive actions. It requires careful interface design so the signed data matches what the user sees.

### 9.4 Enterprise deployment advice

Enterprises should register at least two credentials per user, ideally one platform credential and one roaming backup. They should document recovery and test it. They should monitor the use of any non-phishing-resistant fallback. These steps keep the system usable without giving up the main benefit.

### 9.5 Standards and research direction

The FIDO Alliance and NIST continue to refine the definition of phishing resistance. Research examines hybrid flows, synced credentials, and transaction binding. Readers should verify current guidance when making policy decisions.

## 10. Deep Dive

### 10.1 What counts as an origin

An origin is the triple of scheme, host, and port. Two pages share an origin only when all three match. A page on `https` and a page on `http` have different origins. A page on port 443 and a page on port 8443 have different origins. WebAuthn relies on this definition because browsers already use it for the Same-Origin Policy. See `06-Browser-Security/` in this vault.

The relying party identifier is related but not identical to an origin. WebAuthn allows a registrable parent domain so subdomains can share credentials. This is a deliberate relaxation with security consequences that must be understood.

### 10.2 How the browser performs the check

When a page calls the WebAuthn API, the browser records the page origin in client data. It compares the requested relying party identifier with the origin according to WebAuthn rules. If the credential belongs to another relying party, the browser does not offer it. The relying party later checks the client data origin and the relying party hash in authenticator data. The two checks are independent and both matter.

### 10.3 Reverse proxy attacks in detail

A reverse proxy phishing kit fetches content from the real site and serves it under an attacker domain. Passwords and codes pass through the proxy. A WebAuthn credential does not work because the browser sees the attacker domain. Even though the content looks genuine, the origin is wrong. This is the strongest practical demonstration of origin binding value.

### 10.4 Cross-origin iframes

WebAuthn Level 2 added a cross-origin flag to client data. It indicates that the call came from an iframe whose origin differs from the top-level page. A relying party should reject such calls unless it has a specific need. Accepting them widens the context in which a credential can be used.

### 10.5 Domain planning

An organization should decide its relying party identifier before deployment. An exact host is simplest to reason about. A parent domain supports multiple subdomains but extends credential scope. A migration between domains requires re-registration. Planning ahead avoids a confusing user experience.

### 10.6 Interaction with session cookies

A phishing-resistant login still produces a session cookie. If the cookie is not scoped correctly, an attacker on a sibling subdomain might read it. Use the `Domain` attribute carefully and prefer host-only cookies where possible. See [[Secure-Cookie-Attributes]]. Origin binding and cookie scoping are complementary.

### 10.7 Policy and assurance

NIST SP 800-63B describes phishing-resistant authentication as a higher assurance category. An organization can require it for privileged roles while allowing weaker methods elsewhere. Document which methods qualify and monitor use of the weaker paths.

### 10.8 Testing locally

Serve the same application from two different localhost ports and confirm the credential is available only at the registered origin. Change the scheme and confirm rejection. In the server, present client data with a mismatched origin and confirm rejection. Record observed behavior and mark untested steps.

A final design reminder: the strongest phishing resistance comes from removing the user decision entirely. Every approval prompt adds a moment that an attacker can exploit.

### 10.9 Final reflection

Origin binding is a good example of solving a human problem with a protocol property. Instead of teaching users to spot fake domains perfectly, the browser makes the credential useless on a fake domain. This pattern, moving security from human judgment to system design, appears throughout modern authentication.

### 10.10 Summary of the comparison

When explaining this topic, contrast a password with a WebAuthn credential in one sentence each. A password works anywhere it is typed. An origin-bound credential works only where it was registered. That contrast captures the entire security improvement.

## Summary

Origin binding ties a credential to the site where it was created. The browser enforces the match and the relying party validates the relying party hash and origin. This makes WebAuthn credentials resistant to phishing, including real-time relay and reverse proxy attacks. Fallback methods without origin binding weaken the overall system.

## References

- [Web Authentication Level 2](https://www.w3.org/TR/webauthn-2/) — W3C, April 2021. Accessed 2026-11-26.
- [FIDO Alliance: Phishing-Resistant Authentication](https://fidoalliance.org/passkeys/) — FIDO Alliance. Accessed 2026-11-26.
- [NIST SP 800-63B: Digital Identity Guidelines](https://pages.nist.gov/800-63-3/sp800-63b.html) — NIST, June 2017. Accessed 2026-11-26.
- [FIDO2: WebAuthn and CTAP](https://fidoalliance.org/fido2/) — FIDO Alliance. Accessed 2026-11-26.
- [OWASP Multifactor Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
