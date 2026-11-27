---
title: OIDC Provider Setup Lab
module: Identity and Access Management
category: OpenID Connect
difficulty: intermediate
tags:
  - oidc
  - lab
  - keycloak
  - provider
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.keycloak.org/documentation
  - https://openid.net/specs/openid-connect-discovery-1_0.html
  - https://openid.net/specs/openid-connect-core-1_0.html
---

# OIDC Provider Setup Lab

> [!info]+ Key idea
>
> This lab builds an isolated local OpenID Connect provider with a synthetic realm, a registered client, two synthetic users, and a published signing key. Every later OIDC lab uses this provider, so a careful setup here prevents confusing failures later.

## Lab Title

OIDC Provider Setup Lab

## Objective

Build a local OpenID Connect provider in a container, create a synthetic realm with one confidential client, add two synthetic users, and verify that discovery and the JWK Set work. By the end, the reader can explain what each configuration item does and can fetch a valid provider configuration without using any real identity.

## Difficulty

Intermediate. The reader needs basic command line skills, familiarity with Docker, and an understanding of the roles described in [[02-OpenID-Provider-and-Relying-Party]].

## Estimated Duration

60 to 90 minutes, including container image download time.

## Prerequisites

- Docker Engine or Docker Desktop is installed and running.
- `curl` and `jq` are installed for inspecting JSON.
- A working directory with at least 2 GB of free disk space.
- The concepts in [[01-OpenID-Connect-Fundamentals]] and [[06-Discovery-and-Dynamic-Registration]] have been read.
- No production identity system is connected to the lab machine.

> [!warning]+ Scope
>
> This lab uses a development provider configuration, plain HTTP on localhost, and fictional identities. Do not reuse any value from this lab in a production system, and do not point the lab provider at a real user directory.

## Environment

The lab runs one container on the local machine. The provider listens on port 8080 of the loopback interface. A synthetic realm named `synthetic` holds the configuration. A confidential client named `synthetic-client` represents the application. Two users, `alice-test` and `bob-test`, represent test principals. All addresses use `localhost` and the reserved `.invalid` email domain.

The following diagram shows the lab layout.

```mermaid
flowchart TD
  U["Lab user browser"] --> P["Local provider container on localhost 8080"]
  P --> R["Synthetic realm"]
  R --> C["Confidential client synthetic-client"]
  R --> K["RSA signing key in JWK Set"]
  R --> I["Synthetic users alice-test and bob-test"]
  U --> D["Discovery document at well-known path"]
  D --> K
```

The browser talks only to the local provider. The realm holds the client, users, and keys. Discovery publishes the addresses that later labs will use.

## Required Tools

- Docker Engine 24 or later, or Docker Desktop current release.
- `curl` 8 or later.
- `jq` 1.6 or later.
- A text editor for the environment file.
- A password manager or a local secret store for the generated administrator password. Do not place it in a repository.

Installation is platform specific. On Debian based systems use the package manager for `curl` and `jq`. On Windows, use the official installers or a package manager such as winget. Verify each tool with `docker --version`, `curl --version`, and `jq --version` before starting.

## Setup Instructions

Create a working directory and an environment file that holds the administrator credentials. The values are generated at run time and are never written into a command line history.

```bash
mkdir -p oidc-lab
cd oidc-lab
python -c "import secrets; print(secrets.token_urlsafe(24))"
```

Copy the generated string into an environment file that is excluded from version control.

```bash
export KC_ADMIN="lab-admin"
export KC_ADMIN_PASSWORD="$(python -c 'import secrets; print(secrets.token_urlsafe(24))')"
printf 'KC_ADMIN=%s\nKC_ADMIN_PASSWORD=%s\n' "$KC_ADMIN" "$KC_ADMIN_PASSWORD" > .env
chmod 600 .env
```

Start the provider in development mode. The `start-dev` command is suitable only for an isolated lab; it disables some production hardening.

```bash
docker run -d --name oidc-lab \
  -p 8080:8080 \
  --env-file .env \
  quay.io/keycloak/keycloak:latest \
  start-dev
```

Expected output is a container identifier. Wait for the provider to become ready before continuing.

```bash
curl -fsS http://localhost:8080/realms/master/.well-known/openid-configuration \
  | jq -r '.issuer'
```

Expected output is `http://localhost:8080/realms/master`. A connection error means the container is still starting.

## Test Identities

Use only the following fictional principals.

| Principal | Username | Email | Purpose |
|---|---|---|---|
| Test user A | `alice-test` | `alice-test@example.invalid` | Primary login and token tests |
| Test user B | `bob-test` | `bob-test@example.invalid` | Cross-user and audience tests |
| Administrator | `lab-admin` | none | Local provider administration only |

The `.invalid` domain is reserved for documentation and cannot be a real address. Do not enter any real personal data into the realm.

## Step-by-Step Procedure

1. Sign in to the administration console at `http://localhost:8080/admin` using `lab-admin` and the generated password from `.env`.
2. Create a realm named `synthetic`. Record its exact name, because it forms part of the issuer string.
3. In the realm, create a confidential client named `synthetic-client`.
4. Set the client protocol to `openid-connect`.
5. Add `http://localhost:9000/callback` as an exact redirect address.
6. Set the post-logout redirect address to `http://localhost:9000/logged-out`.
7. Enable the `standard` full scope option or add the scopes `openid`, `profile`, and `email`.
8. Create the user `alice-test` with the synthetic email, and set a temporary password generated in the same way as the administrator password.
9. Create the user `bob-test` with its synthetic email and a separate generated password.
10. Confirm that the realm has an active RSA signing key published in its JWK Set.
11. Fetch discovery and the JWK Set with the commands in the next section.
12. Record the issuer, client identifier, redirect address, and JWK Set address in a local notes file that is excluded from version control.

## Commands and Code

Purpose: verify that discovery and key publication work after the configuration steps. Prerequisites: a running provider and a created realm. Dependencies: `curl` and `jq`. No credentials are needed for these public endpoints.

```bash
export OIDC_ISSUER="http://localhost:8080/realms/synthetic"

curl -fsS "$OIDC_ISSUER/.well-known/openid-configuration" \
  | jq '{issuer, authorization_endpoint, token_endpoint, jwks_uri,
         end_session_endpoint, id_token_signing_alg_values_supported}'

curl -fsS "$OIDC_ISSUER/protocol/openid-connect/certs" \
  | jq '[.keys[] | {kid, kty, use, alg}]'
```

The first command reads the metadata that a relying party uses to configure itself. The second reads the public keys used to verify ID tokens. Expected output format is a JSON object with endpoint addresses and a JSON array with at least one signing key whose `use` is `sig` and whose `alg` is `RS256`.

A small verification script confirms the issuer check described in [[34-OIDC-Discovery-Client]]. Prerequisites: Python 3.9 or later and `requests`. Installation: `python -m pip install requests`.

```python
import os
import requests

issuer = os.environ["OIDC_ISSUER"]
meta = requests.get(
    issuer.rstrip("/") + "/.well-known/openid-configuration", timeout=10
).json()
assert meta["issuer"] == issuer, "Issuer mismatch"
assert meta["jwks_uri"].startswith(issuer), "Unexpected key address"
print(meta["issuer"], meta["token_endpoint"])
```

Expected output is the issuer and token endpoint on one line. An assertion error means the realm name or issuer string is wrong. Security considerations: the comparison is exact and the key address is expected to belong to the same issuer. Limitations: the lab uses HTTP; in production the check must also require HTTPS.

## Expected Results

- The container runs and responds to discovery requests.
- The issuer string is exactly `http://localhost:8080/realms/synthetic`.
- Discovery lists authorization, token, UserInfo, JWK Set, and end-session endpoints.
- The JWK Set contains at least one public key with identifier, type `RSA`, use `sig`, and algorithm `RS256`.
- No private key parameters such as `d` or `p` appear in the published JWK Set.
- The two synthetic users can be listed in the administration console.
- The client has the exact redirect address and post-logout address recorded.

These results are illustrative expectations for the stated provider version. Menu labels and default algorithms can differ between releases; record the version you used.

## Technical Explanation

A realm is an isolated identity boundary. It has its own users, clients, keys, and session state. Two realms on the same provider are different issuers, which is why the issuer string includes the realm name. [[28-Issuer-and-Audience-Validation]] explains why the relying party must compare that string exactly.

A client registration tells the provider which application is allowed to request tokens. The redirect address is a security control. When the provider sends the browser back with an authorization code, it sends it only to a registered address. An exact match prevents an attacker from stealing the code through an open redirect. RFC 9700 states this requirement.

The JWK Set is the provider's public key publication point. The private signing key stays inside the provider. A relying party fetches the public keys and verifies ID token signatures. Because the keys are public, publishing them creates no confidentiality problem. [[22-JWS-and-JWE]] explains the signature mechanics.

Discovery reduces configuration work. A relying party needs only the issuer string and can learn the rest. The client still verifies that the metadata issuer matches its configured value; otherwise it would trust whatever document the network returned.

## Verification

Run the following checks and record the results.

1. The discovery issuer equals the configured value character for character.
2. The authorization and token endpoints are present.
3. The JWK Set contains no private material.
4. The client identifier appears in the provider console exactly as `synthetic-client`.
5. The redirect address is `http://localhost:9000/callback` with no trailing slash difference.
6. Both synthetic users appear in the users list.
7. A request to the JWK Set over the loopback address returns HTTP 200.

A useful command for the private material check uses `jq` to test for sensitive members.

```bash
curl -fsS "$OIDC_ISSUER/protocol/openid-connect/certs" \
  | jq '[.keys[] | (.d != null or .p != null or .q != null or .k != null)]'
```

Expected output is an array of `false` values. A `true` value is a serious finding: stop the lab and review the provider configuration.

## Troubleshooting

| Symptom | Likely cause | Action |
|---|---|---|
| Container exits immediately | Port 8080 already in use | Choose another host port and update all addresses |
| Discovery returns 404 | Realm name does not match | Confirm the realm is named `synthetic` |
| Issuer has a trailing slash difference | Wrong variable value | Copy the exact issuer from discovery |
| JWK Set is empty | No signing key generated | Create an RSA key in the realm keys settings |
| Admin console rejects login | Wrong password variable | Read the password from `.env` again |
| Client cannot save redirect address | Reserved or malformed URL | Use the exact localhost address shown above |

When a check fails, record the observed error and the provider version. Do not change several settings at once; fix one item and re-run the failing command.

## Security Considerations

This lab uses plain HTTP and a development provider mode. That is acceptable only because all traffic stays on the loopback interface and all data is synthetic. Never expose port 8080 to an untrusted network, and never place a real credential in the realm.

The administrator password is generated locally and stored in `.env` with restrictive permissions. Do not commit that file. Delete it during cleanup. The synthetic user passwords are also generated and should not be typed into a shared document.

The JWK Set contains public keys only. If a private key parameter appears, treat the provider as misconfigured and rebuild the realm. A leaked private key would let anyone mint tokens for the realm.

## Cleanup

Stop and remove the container when the lab series is complete.

```bash
docker stop oidc-lab
docker rm oidc-lab
rm -f oidc-lab/.env
```

If you created a directory for notes or token files, remove those files as well. Confirm with `docker ps -a` that no lab container remains. On Windows, use the equivalent Docker Desktop controls or PowerShell commands.

### Extended Configuration Notes

A realm is more than a folder for users. It defines the issuer, the token lifetimes, the signing keys, the login theme, and the session policy. A change to any of these affects every client that trusts the realm. Record the realm configuration in a local notes file so that later labs use consistent values.

The client type matters. A confidential client can keep a secret, which allows it to authenticate at the token endpoint. A public client cannot. This lab uses a confidential client because it exercises the full code flow with client authentication. [[12-Client-Registration]] explains the registration fields in detail.

Scopes control which claims the provider may release. The `openid` scope is required for an OIDC login. `profile` and `email` add attributes that are returned by the UserInfo endpoint or in the ID token depending on provider policy. Request only what the lab needs, so that the token stays small and the privacy impact is clear.

Token lifetimes are a security setting. A short ID token lifetime limits the value of a captured token. The default in many providers is five minutes, which is suitable for this lab. If you change it, record the value, because [[24-Expiration-and-Issued-At]] uses it in a time check exercise.

### Alternative Setup Without Docker

If Docker is unavailable, install the provider as a local application following the official documentation for your platform. The same logical steps apply: create a realm, register a client, add synthetic users, confirm discovery, and confirm the JWK Set. Use a port that does not conflict with other local services and update every address consistently.

The commands in this lab assume the provider is reachable at `http://localhost:8080`. If you use a different port, change the issuer variable and every derived address. Do not mix values from two setups in one notes file; that is a common source of confusing issuer and audience errors.

### Recording the Lab Configuration

Create a local file named `oidc-lab-config.txt` that is excluded from version control. Record the issuer, client identifier, client secret location, redirect address, post-logout address, JWK Set address, and the two synthetic usernames. Record the provider version as reported by the administration console.

Do not write the actual client secret or user passwords into that file. Write only where they are stored, such as an environment variable name or a secret manager path. This habit carries over to production work, where configuration files are often shared more widely than secrets.

Later labs read these values from environment variables. A consistent naming scheme helps. Use `OIDC_ISSUER`, `OIDC_CLIENT_ID`, `OIDC_REDIRECT_URI`, `OIDC_JWKS_URI`, and `OIDC_CLIENT_SECRET` throughout the series.

### Diagnostic Checklist

A provider setup is correct when a client can discover it, register with it, and obtain a token. Before moving to the next lab, confirm the following in order. The container is running. The realm exists with the exact name. Discovery returns the expected issuer. The JWK Set contains a signing key. The client has the registered redirect address. Both synthetic users exist. These checks are quick and prevent hours of debugging in later exercises.

If a check fails, consult the troubleshooting table before changing configuration. Most failures are caused by a mismatched realm name, a wrong port, or a trailing slash in the issuer string.

## Review Questions

1. Why does the issuer string include the realm name?
2. What security property does an exact redirect address provide?
3. Why is it safe to publish the JWK Set but not the private key?
4. What check does a relying party perform on the discovery document before using it?
5. Why must all identities in this lab be synthetic?
6. Why should the administrator password be generated at run time rather than typed into a script?
7. What is the consequence of changing the realm name after clients have been configured?

## References

- [Keycloak documentation](https://www.keycloak.org/documentation) — Red Hat. Accessed 2026-11-27.
- [OpenID Connect Discovery 1.0](https://openid.net/specs/openid-connect-discovery-1_0.html) — OpenID Foundation. Accessed 2026-11-27.
- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html) — OpenID Foundation. Accessed 2026-11-27.
- [RFC 9700: Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [RFC 8414: OAuth Authorization Server Metadata](https://www.rfc-editor.org/rfc/rfc8414) — IETF. Accessed 2026-11-27.
