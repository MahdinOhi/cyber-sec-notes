---
title: "RFC 6749 — The OAuth 2.0 Authorization Framework"
module: References and Resources
category: Documentation
resource_type: rfc
difficulty: intermediate
status: ACTIVE
last_verified: 2026-11-27
tags:
  - rfc
  - oauth
  - authorization
  - web
  - proposed-standard
url: https://www.rfc-editor.org/rfc/rfc6749
related_modules:
  - 07-Web-Security
  - 11-Identity-and-Access-Management
---

# RFC 6749 — The OAuth 2.0 Authorization Framework

> [!info]+ Key idea
>
> RFC 6749 defines OAuth 2.0, a framework that lets a third-party application obtain limited access to an HTTP service using an access token instead of the resource owner's credentials. It defines four roles, four grant types, and two authorization server endpoints.

## Verified identification

Metadata was verified from the RFC Editor info page and the RFC text on 2026-11-27.

| Field | Verified value |
|---|---|
| RFC number | 6749 |
| Exact title | The OAuth 2.0 Authorization Framework |
| Publication date | October 2012 |
| Editor | D. Hardt |
| Standardization status | Proposed Standard |
| Obsoletes | RFC 5849, the OAuth 1.0 protocol |
| Updated by | RFC 8252, RFC 8996, RFC 9700 |
| Official text | https://www.rfc-editor.org/rfc/rfc6749 |
| Official info page | https://www.rfc-editor.org/info/rfc6749 |

> [!important]+ Security advice has moved
>
> The RFC Editor lists RFC 9700 as updating this document. RFC 9700 is the OAuth 2.0 Security Best Current Practice and deprecates some modes of operation described here. Never present the implicit grant or the resource owner password credentials grant as recommended practice without that context.

## Why OAuth exists

The traditional client-server model requires the client to authenticate with the resource owner's credentials. When a third-party application needs access, the owner must share those credentials. RFC 6749 lists the resulting problems: applications store passwords in clear text, servers must support password authentication, third parties gain overly broad access, access cannot be revoked for one party without changing a password, and a compromise of one application exposes every protected resource.

OAuth introduces an authorization layer and separates the client role from the resource owner role. The client obtains an access token with a specific scope and lifetime. The token is issued by an authorization server with the resource owner's approval and is presented to the resource server.

The document states that it is designed for HTTP and that other protocols are out of scope. OAuth 1.0 was an informational ad hoc community effort and is not backward compatible with OAuth 2.0.

## The four roles

- Resource owner: an entity capable of granting access to a protected resource. When it is a person, it is called the end-user.
- Resource server: the server hosting protected resources and accepting access tokens.
- Client: an application making protected resource requests on behalf of the resource owner.
- Authorization server: the server issuing access tokens after authenticating the resource owner and obtaining authorization.

The authorization server and resource server may be the same system or separate systems. One authorization server may issue tokens accepted by several resource servers.

```mermaid
flowchart TD
  A["Client requests authorization from resource owner"] --> B["Client receives authorization grant"]
  B --> C["Client authenticates at authorization server and presents grant"]
  C --> D["Authorization server issues access token"]
  D --> E["Client presents token to resource server"]
  E --> F["Resource server validates token and serves resource"]
```

The diagram matches the abstract protocol flow in the RFC. Note that the resource owner's credentials are never given to the client in the recommended flow.

## Clients and registration

Clients are classified by their ability to keep credentials confidential:

- Confidential clients can maintain credential confidentiality, for example a server-side web application.
- Public clients cannot, for example a native application or a browser-based application.

Before initiating the protocol, a client registers with the authorization server. Registration normally involves specifying the client type, providing redirection URIs, and supplying any other required information. The authorization server issues a client identifier, which is not a secret.

Confidential clients use a client authentication method. The simplest is HTTP Basic with the client identifier and password. Clients may also include credentials in the request body, but the RFC does not recommend that approach. The authorization server must require TLS for password-based authentication and must protect the endpoint against brute force.

## Endpoints

OAuth uses two authorization server endpoints and one client endpoint:

- Authorization endpoint: used to obtain authorization from the resource owner via user-agent redirection.
- Token endpoint: used to exchange an authorization grant for an access token, typically with client authentication.
- Redirection endpoint: the client endpoint where the authorization server returns credentials through the user agent.

The authorization endpoint must require TLS because it transmits clear-text credentials. It must support HTTP GET and may support POST. The endpoint URI must not contain a fragment. The authorization server must ignore unrecognized request parameters and must not include a parameter more than once.

The redirection URI must be absolute and must not contain a fragment. Public clients and confidential clients using the implicit grant must register it. If several redirection URIs are registered, the client must send a redirect_uri parameter, and the server must compare it against the registered values using exact string comparison. Weak matching can turn the endpoint into an open redirector.

## Grant types

The document defines four grant types:

| Grant | How it works | Current guidance |
|---|---|---|
| Authorization code | Client receives a code and exchanges it at the token endpoint. | Preferred flow. Use PKCE from [[RFC-7636-PKCE]]. |
| Implicit | Access token is returned directly in the authorization response. | Deprecated by RFC 9700. |
| Resource owner password credentials | User gives username and password directly to the client. | Must not be used per RFC 9700. |
| Client credentials | Client acts on its own behalf. | Appropriate for machine-to-machine access. |

The authorization code grant is the most important. It lets the authorization server authenticate the resource owner without sharing credentials with the client, and it delivers the access token directly to the client rather than through the user agent.

Tokens may be bearer tokens, defined in a companion RFC, or other types defined by extensions. A refresh token lets the client obtain a new access token when the current one expires. Refresh tokens are intended only for authorization servers and must never be sent to resource servers.

## Security considerations in RFC 6749

The original document has a long security section covering client authentication, impersonation, token protection, redirection URI manipulation, request confidentiality, credential guessing, phishing, cross-site request forgery, clickjacking, code injection, and open redirectors. Many of these concerns were addressed more prescriptively later.

RFC 9700 adds requirements such as exact string matching for redirection URIs, mandatory PKCE support, sender-constraining of access tokens, and prohibiting the password grant. When studying `07-Web-Security/`, treat RFC 6749 as the framework and RFC 9700 as the security baseline.

## Tokens, scope, and errors

An access token is a string with specific scope and duration. It is usually opaque to the client and may be an identifier that retrieves authorization information or a self-contained value with a signature. Token format is out of scope for RFC 6749; companion specifications such as [[RFC-7519-JWT]] define formats.

Scope is a space-delimited set of strings that expresses the permissions requested. The authorization server may issue a token with a narrower scope than requested. Scope is the main mechanism for least privilege in OAuth, and modern guidance recommends restricting tokens by audience and action as well.

Error responses use structured parameters. The authorization endpoint can return errors such as invalid_request, unauthorized_client, access_denied, unsupported_response_type, invalid_scope, and server_error, together with state so the client can bind the error to its original request. The token endpoint returns errors such as invalid_request, invalid_client, invalid_grant, unauthorized_client, unsupported_grant_type, and invalid_scope.

## Native and browser-based clients

Section 9 discusses native applications. Because dynamically issued credentials can receive some protection, native applications should use the authorization code grant with a redirection URI under their control. Embedding a client secret in a distributed binary is not secure.

Browser-based applications are public clients. The document acknowledges that credentials in a browser are accessible to the resource owner. Later guidance in RFC 8252 and RFC 9700 tightened these recommendations, including requiring PKCE with S256 and loopback redirection for native applications.

## Study path

Read Section 1.1 through Section 1.5 for roles and grants, Section 3 for endpoints, Section 4 for the grant flows, and Section 10 for security. Then read [[RFC-9700-OAuth-Security]], which changes several of the original recommendations. A useful exercise is to draw the authorization code flow with every parameter and then mark which parameters must be bound to the user agent session.

## Practical observation

```bash
# Start a local authorization server lab with a mock provider
docker run --rm -p 9000:9000 -e CLIENT_ID=lab auth-server-lab

# Inspect a token response with curl against the local lab
curl -sS -X POST http://127.0.0.1:9000/token \
  -d 'grant_type=authorization_code&code=LABCODE&redirect_uri=http://127.0.0.1/cb'
```

This example assumes a local lab image and synthetic credentials. Never send real credentials to a command line or a log. In Wireshark, filter on `http.request.uri.query contains "code="` only in a lab where TLS is terminated locally.

## Relationship to other RFCs

RFC 6749 obsoletes RFC 5849 and is updated by RFC 8252, RFC 8996, and RFC 9700. It relies on TLS, described in [[RFC-9846-TLS-1-3]], and on HTTP semantics in [[RFC-9110-HTTP-Semantics]]. PKCE is specified in [[RFC-7636-PKCE]], JWT in [[RFC-7519-JWT]], and the security baseline in [[RFC-9700-OAuth-Security]]. Metadata can be reproduced with [[Parse-RFC-Metadata]].

## Authorization code flow in detail

The authorization code grant uses two separate channels. The front channel carries the resource owner's user agent to the authorization endpoint and back to the client's redirection endpoint. The back channel is a direct client-to-server request at the token endpoint. separating these channels is what keeps the access token away from the user agent.

The authorization request carries response_type set to code, client_id, an optional redirect_uri, an optional scope, and a state value. The server authenticates the resource owner and obtains authorization, then redirects with a code and the unmodified state. The client must verify state before using the code. The token request carries grant_type set to authorization_code, the code, the redirect_uri used in the original request, and client authentication for confidential clients.

The code must be short-lived and single-use. RFC 6749 recommends that a server revoke tokens previously issued from a code if a second exchange is attempted. The redirect_uri in the token request must match the one in the authorization request, which prevents an attacker from swapping the redirection target between steps.

## Extension points

RFC 6749 defines extension mechanisms for access token types, endpoint parameters, authorization grant types, endpoint response types, and error codes. This is why the OAuth ecosystem contains many specifications that still build on this base document. An extension must register new values with IANA and define its security properties.

The document acknowledges that a rich framework with many optional parts tends to produce non-interoperable implementations. It expected later work to define prescriptive profiles. That prediction was correct: native application guidance, PKCE, dynamic registration, and metadata documents all narrow the choices. Treat RFC 6749 as a framework to be profiled, not as a complete deployment recipe.

## Limitations and common misconceptions

- OAuth 2.0 is an authorization framework, not an authentication protocol. OpenID Connect adds identity on top.
- The document leaves client registration and endpoint discovery largely undefined.
- It is a Proposed Standard.
- Some grants described in it are now deprecated. Check RFC 9700 before recommending a flow.

## Related vault notes

- `07-Web-Security/`: redirects, CSRF, token storage, and authorization code attacks.
- `11-Identity-and-Access-Management/`: delegated access and identity providers.
- `15-References-and-Resources/Cheat-Sheets/OAuth2-Cheat-Sheet.md`: practical reference.

When citing this framework in a lab report, name the grant type and the security document together. That habit prevents a reader from assuming that every flow in the original text is still recommended.

## References

- [RFC 6749: The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749) — RFC Editor, October 2012. Accessed 2026-11-27.
- [RFC 6749 info page](https://www.rfc-editor.org/info/rfc6749) — RFC Editor, status and update relationships. Accessed 2026-11-27.
- [RFC Editor home](https://www.rfc-editor.org/) — IETF. Accessed 2026-11-27.
