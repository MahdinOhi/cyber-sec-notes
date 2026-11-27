---
title: Multi-App SSO Lab
module: Identity and Access Management
category: SSO
difficulty: Intermediate
tags:
  - sso
  - lab
  - multi-application
  - oidc
  - synthetic
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - NIST SP 800-63-4
  - OpenID Connect Core 1.0
  - OWASP Session Management Cheat Sheet
  - OAuth 2.0 Security Best Current Practice RFC 9700
  - Docker documentation
  - Microsoft Learn OIDC guidance
---

# Multi-App SSO Lab

> [!info]+ Key idea
>
> This lab uses synthetic identities in an isolated environment. It never uses a production credential or a real personal identity.

## Lab Title
Multi-App SSO Lab: one local identity provider, two local applications.

## Objective
Build an isolated SSO environment with one identity provider and two local applications. Observe silent sign-on, the session boundary, and logout propagation. Validate that each application rejects proof it did not request.

After the lab you can explain why the second application does not prompt, name the cookies for each domain, and describe what survives an application logout.

## Difficulty
Intermediate. The reader needs basic Linux commands, HTTP concepts, and a browser.

## Estimated Duration
Two to three hours for setup and observation. Add an hour for the negative tests.

## Prerequisites
- A computer with Docker and Docker Compose installed.
- A modern browser with developer tools.
- Basic understanding of OpenID Connect from [[13-OIDC-for-SSO]].
- The lab design in [[32-Multi-Application-Lab-Design]].
- No production network connection.

## Environment
An isolated Docker network with four containers.

```mermaid
flowchart TD
  U["Browser on host"] -->|"IdP cookie"| IDP["Local IdP"]
  U -->|"App A cookie"| A["Application A"]
  U -->|"App B cookie"| B["Application B"]
  IDP -->|"proof"| A
  IDP -->|"proof"| B
```

Each component uses a distinct hostname mapped in the local hosts file. All identities are synthetic.

## Required Tools
- Docker Engine and Docker Compose.
- A local OpenID Provider image.
- Two small web applications with OpenID Connect client support.
- Python 3 for helper scripts.
- A browser with cookie inspection.

## Setup Instructions
Create an isolated network and start the four containers. Use the compose file below as a template. Replace image tags with versions available in your environment.

```yaml
version: "3.9"
services:
  idp:
    image: "local-lab/oidc-provider:synthetic"
    environment:
      LAB_ISSUER: "http://idp.lab.example:8080"
    networks: ["ssolab"]
    ports: ["8080:8080"]
  app-alpha:
    image: "local-lab/oidc-client:synthetic"
    networks: ["ssolab"]
    ports: ["8081:8080"]
  app-beta:
    image: "local-lab/oidc-client:synthetic"
    networks: ["ssolab"]
    ports: ["8082:8080"]
networks:
  ssolab:
```

Purpose: the file defines an isolated network with an IdP and two applications. Prerequisites: Docker Compose. Dependencies: lab images that you build or obtain for your environment. No real secret is stored here.

Map hostnames in the local hosts file. Use entries that resolve to the lab host. Do not use a production domain.

Register two clients at the IdP. Use client identifiers `synthetic-alpha` and `synthetic-beta`. Register exact redirect addresses for each application. Do not use a wildcard.

## Test Identities
Use only synthetic accounts.

| Subject | Role | Purpose |
|---|---|---|
| synthetic-user-07 | member | Normal login and silent sign-on |
| synthetic-admin-01 | admin | Step-up and privileged tests |
| synthetic-leaver-09 | member | Revocation and leaver test |

Never store a real password in a note. Set credentials through environment variables in the lab.

## Step-by-Step Procedure
1. Start the compose stack with `docker compose up -d`. Confirm all four containers are running.
2. Open Application A at its lab address. Confirm a redirect to the IdP.
3. Authenticate as `synthetic-user-07`. Confirm Application A shows a session page.
4. Open Application B. Confirm no login prompt appears.
5. In browser developer tools, list cookies for the three hosts. Confirm each host has its own cookie.
6. Log out at Application A. Confirm Application B still works.
7. Log out at the IdP. Confirm both applications lose their sessions if back-channel logout is configured.
8. Attempt to replay a captured code. Confirm the application rejects it.
9. Change the state value in a test request. Confirm rejection.
10. Disable `synthetic-leaver-09`. Confirm new logins fail and existing sessions are revoked.

## Commands and Code
Start the stack.

```bash
cd ./sso-lab
docker compose up -d
docker compose ps
```

The first command starts the containers. The second lists their state. Expected output shows four services in a running state. If a port is in use, change the host port mapping.

Inspect cookies from a script that prints only metadata.

```python
import os
print("Lab hosts:", os.environ.get("LAB_HOSTS", "idp.lab.example,alpha.lab.example,beta.lab.example"))
```

The script prints the configured hosts. Expected output is the three lab hostnames. Security considerations: the script never prints a cookie value.

## Expected Results
The following results are expected.

- The first login to Application A shows the IdP login page.
- The first login to Application B is silent.
- Three cookies exist, one per host.
- Application logout ends only Application A.
- IdP logout ends all sessions when logout is configured.
- A replayed code and a changed state are rejected.
- A disabled user cannot start a new session.

Output is illustrative and depends on your lab images. Record what you actually observe.

## Technical Explanation
The silent login happens because the IdP session cookie remains after the first authentication. The second application redirects to the IdP. The IdP sees a valid session and issues proof without a prompt.

The cookie separation comes from the same-origin policy. A cookie set by the IdP is not sent to either application. This is the session boundary described in [[04-Authentication-and-Application-Session]].

Logout at Application A ends only the local record. The IdP session remains. Logout at the IdP ends the central session and signals applications. If an application ignores the signal, its session survives until timeout. See [[23-Logout-Propagation]].

State and nonce bind a response to one request. A changed value fails the check. Exact redirect matching prevents an attacker from routing proof elsewhere. See [[27-Redirect-Misconfiguration]].

### Additional lab background

### Why two applications matter

A single application cannot show the defining property of SSO. With one application you see a login page and a session. You cannot see that the same authentication serves a second, independent system. Two applications make the central IdP visible.

The second application also exposes the session boundary. Its cookie belongs to a different domain. The browser will not send the IdP cookie to it. The only way it learns the user is through proof from the IdP.

### The authorization code flow in the lab

The lab uses the authorization code flow with PKCE. The browser carries a short-lived code. The application exchanges the code at the token endpoint from its server. This keeps the ID token out of the browser.

The state value and nonce are generated by the application before the redirect. The IdP returns them. The application compares them. A mismatch fails the login. A student should inspect these values in the authorization request in browser tools.

### What the IdP validates

The IdP checks the client identifier and the exact redirect address before it shows a login page. A request with an unregistered address must be rejected. A student can test this by changing the redirect parameter in a captured request.

### Cookie domains in detail

Three cookies exist after both logins. The IdP cookie is scoped to the IdP host. Each application cookie is scoped to its own host. A host-only cookie is not sent to subdomains. This is the safest setting.

The SameSite attribute affects the redirect chain. A Lax cookie is sent on a top-level navigation. A Strict cookie may be withheld. A student should try each value and observe the effect.

### The role of time

Proof carries time limits. The application checks expiry. If the lab host clocks drift, a valid token may be rejected. Network Time Protocol should keep all lab hosts synchronised. A small leeway is acceptable.

### Recording results

A lab report should contain the observed cookies, the presence or absence of prompts, and the log entries. It should state the issuer and audience from a decoded token. It should never include a token value.

A comparison table of observations helps.

| Step | App A prompt | App B prompt | Cookies |
|---|---|---|---|
| First login to A | Yes | n/a | IdP + A |
| First login to B | n/a | No | IdP + A + B |
| Logout at A | n/a | Still signed in | IdP + B |
| Logout at IdP | Signed out | Signed out | none |

### Safety note

Run the lab in an isolated network. Use synthetic identities. Do not connect the lab to a production directory. Do not reuse a real password or a real client registration. Clean up when finished.

### Extended procedure notes

#### Confirming the issuer and audience

After the first login, decode the ID token in a lab tool. Read the issuer and audience. Confirm the issuer matches the lab IdP configured value. Confirm the audience matches the application client identifier. These two values are the anchors of trust.

A common error is a mismatch caused by a trailing slash in the issuer. The discovery document, the token, and the application configuration must agree exactly. A mismatch produces a validation failure that looks like an outage.

#### Observing the authorization request

In browser developer tools, open the Network tab and inspect the redirect to the IdP. The request should contain a client identifier, an exact redirect address, a state value, a nonce, a PKCE challenge, and the openid scope.

Record the parameter names. A student who can recognise these parameters in a real request understands the protocol at a practical level.

#### Testing exact redirect matching

Change the redirect parameter in a captured request so that it adds a path segment. Send the request. The IdP should reject it. A design that accepts a prefix would send proof to the changed path.

This is one of the most valuable negative tests in the lab. It demonstrates the rule of exact string matching.

#### Testing the session boundary

Open Application A and Application B in separate browser tabs. In developer tools, compare the cookie lists. Each host has its own cookie. No cookie from one application appears on the other.

The IdP cookie appears only on the IdP host. This separation is enforced by the browser. It is the reason an application cannot read the IdP session.

#### Understanding the silent login

When Application B redirects to the IdP, the browser sends the IdP cookie. The IdP sees a valid session and returns proof without showing a login page. This is the single-sign-on effect.

To see the difference, clear the IdP cookie and repeat. The IdP should now show a login page. This contrast makes the role of the IdP session clear.

#### Understanding logout behaviour

Log out at Application A. The application removes its session record and clears its cookie. The IdP session is unchanged. Application B still has its session.

Log out at the IdP. The IdP removes its session. It sends logout signals to both applications. If back-channel logout is configured, each application ends its session. If not, Application B may survive until timeout.

#### Revocation exercise

Disable the synthetic leaver account at the IdP. Attempt a new login. It should fail. If an existing session remains, end it with the revocation procedure.

Record which step stopped new access and which ended the old session. These are different effects.

#### Report structure

A good lab report contains the following.

- The components and their hostnames.
- The issuer, client identifiers, and redirect addresses.
- The parameters observed in the authorization request.
- The cookie table after each login and logout.
- The results of negative tests.
- The audit events with correlation identifiers.
- A short explanation of each observation.

Never include a token, cookie value, or password in the report.


### Further observations and exercises

#### Mapping the message sequence

The flow can be mapped as a sequence. The user requests a protected page at Application A. The application redirects to the IdP. The IdP authenticates the user. The browser returns a code. The application exchanges the code and creates a session.

The same sequence repeats for Application B, except that the IdP already holds a session. The second sequence is shorter because no login page appears.

#### The role of the nonce

The nonce is generated before the request. It is copied into the ID token. The client compares them. A token from another request fails the comparison. This prevents replay of a captured ID token.

#### The role of state

State is also generated before the request. The IdP echoes it in the response. The client compares them. A response injected by an attacker fails because the attacker does not know the state.

#### Exact redirect matching in practice

A registered redirect address must match exactly. A path added to the address must be rejected. A query parameter added to the address must be rejected. A different host must be rejected. The lab should verify all three.

#### Cookie attributes in practice

A session cookie with Secure is sent only over HTTPS. A cookie with HttpOnly is not readable by script. A cookie with SameSite=Lax is sent on top-level navigation. The lab should confirm each attribute in developer tools.

#### Clock synchronisation

Proof carries time limits. A clock that drifts causes false failures. The lab should confirm that all containers use synchronised time. A small leeway is acceptable.

#### Key rotation practice

The IdP can rotate its signing key. Applications should fetch the new key when an unknown identifier appears. The lab should rotate the key and confirm that login still works.

#### Final reflection

The exercise shows that SSO is not one session. It is a central session plus several application sessions. The central session enables silent login. The application sessions are what users actually use. Logout must reach both.


## Verification
Verify the lab with the following checks.

1. Confirm the second login produced no prompt.
2. Confirm each host has one session cookie.
3. Confirm the cookie attributes Secure, HttpOnly, and SameSite.
4. Confirm the application invalidated a replayed code.
5. Confirm a disabled account lost access.
6. Confirm audit records at the IdP and each application share a correlation identifier.

Record each result as pass or fail. A failed check points to a configuration issue.

## Troubleshooting
Common problems and fixes follow.

- If no login page appears, check the client registration and redirect address.
- If cookies are missing, check browser privacy settings and SameSite.
- If logout does not propagate, confirm the application exposes a logout endpoint.
- If a token fails validation, check issuer, audience, and clock.
- If containers cannot reach each other, check the Docker network.

## Security Considerations
- Run only on an isolated network.
- Use synthetic identities only.
- Never paste a cookie or token into a note.
- Do not expose the IdP management plane to the host network.
- Keep the lab images local and do not reuse production configuration.
- Remove test accounts during cleanup.

## Cleanup
Remove the lab when finished.

```bash
cd ./sso-lab
docker compose down -v
```

The command stops containers and removes volumes. Confirm no lab hostnames remain in the hosts file. Delete any temporary cookie jars.

## Review Questions
1. Why did Application B not show a login page?
2. Which cookie allowed silent sign-on?
3. Why did Application A remain usable after its own logout?
4. What would a missing audience check allow?
5. Which timeout ends a session that ignored a logout signal?

## References
- [NIST Special Publication 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) - NIST. July 2025. Accessed 2026-11-27.
- [OpenID Connect Core 1.0 incorporating errata set 2](https://openid.net/specs/openid-connect-core-1_0.html) - OpenID Foundation. 15 December 2023. Accessed 2026-11-27.
- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) - OWASP. Accessed 2026-11-27.
- [OAuth 2.0 Security Best Current Practice, RFC 9700](https://www.rfc-editor.org/rfc/rfc9700) - IETF. January 2025. Accessed 2026-11-27.
- [Docker documentation](https://docs.docker.com/) - Docker. Accessed 2026-11-27.
- [Microsoft Learn: OIDC logout](https://learn.microsoft.com/azure/active-directory/develop/v2-protocols-oidc) - Microsoft. Accessed 2026-11-27.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) - OWASP. Accessed 2026-11-27.
