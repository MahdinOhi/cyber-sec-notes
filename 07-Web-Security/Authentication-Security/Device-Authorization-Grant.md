---
title: Device Authorization Grant
aliases:
  - Device Code Flow
  - OAuth Device Flow
tags:
  - web-security
  - authentication
  - oauth
  - device-flow
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Device Authorization Grant

> [!info]+ Key idea
>
> The Device Authorization Grant lets a device with no keyboard or browser ask a user to authorize it from a second device. The device polls a token endpoint while the user enters a short code on a phone or computer. It is defined in RFC 8628 and is designed for smart TVs, consoles, and command-line tools.

## 1. Fundamentals

### 1.1 The problem

Many devices cannot run a normal browser login. A smart TV has a remote but no keyboard. A command-line tool has a terminal but no easy way to display a web page. A game console has a limited browser. These devices still need delegated access to a user's data.

Asking the user to type a password on the device is unsafe and awkward. The Device Authorization Grant solves this by moving the login to a device the user already trusts, such as a phone or laptop. The limited device displays a short code and a URL. The user visits the URL on the second device, logs in, and enters the code. Meanwhile the limited device polls the authorization server until approval is complete.

### 1.2 Definition and standard

RFC 8628, published in August 2019, defines the Device Authorization Grant. The specification calls the limited device the client and the second device the user agent. The short string the user types is the user code. The longer value the device uses to poll is the device code.

### 1.3 Simple example

A media app on a television wants to read a user's photo library. The app contacts the authorization server and receives a URL such as `https://activate.localhost/device` and a code such as `ABCD-EFGH`. The app displays them. The user opens the URL on a phone, signs in, and types `ABCD-EFGH`. The television polls the token endpoint. Once the user approves, the poll returns an access token and the app can read photos.

### 1.4 When to use it

Use the device grant when the client has limited input or no browser. Use Authorization Code with PKCE for normal apps. Do not use the device grant merely because it seems simpler; it adds a polling step and a code entry step that increase user surface area.

## 2. Architecture and Technical Internals

### 2.1 Participants and flow

The flow has two separate interactions: one between the device and the authorization server, and one between the user's second device and the authorization server. The following diagram shows both.

```mermaid
sequenceDiagram
  participant D as Limited Device Client
  participant AS as Authorization Server
  participant U as User with Second Device
  D->>AS: POST device authorization with client_id and scope
  AS->>D: device_code, user_code, verification_uri, interval, expires_in
  D->>U: Display user_code and verification_uri
  U->>AS: Open verification URI and authenticate
  U->>AS: Enter user_code and approve
  loop Poll until approval or expiry
    D->>AS: POST token with device_code and grant_type
    AS->>D: authorization_pending or slow_down or access token
  end
```

The diagram shows the polling loop. The device must respect the interval supplied by the server and must slow down when told. Once the user approves, the poll returns a token.

### 2.2 Device authorization request

The device makes a back-channel request to a dedicated device authorization endpoint.

```http
POST /device_authorization HTTP/1.1
Host: auth.localhost
Content-Type: application/x-www-form-urlencoded

client_id=tv-client&
scope=read%3Aphotos
```

The response contains the values the device needs.

```json
{
  "device_code": "EXAMPLE-DEVICE-CODE-LONG-RANDOM-VALUE",
  "user_code": "ABCD-EFGH",
  "verification_uri": "http://127.0.0.1:9000/device",
  "verification_uri_complete": "http://127.0.0.1:9000/device?user_code=ABCD-EFGH",
  "expires_in": 600,
  "interval": 5
}
```

Field meanings:

- `device_code` is a long random secret the device uses when polling.
- `user_code` is a short human-friendly string the user types.
- `verification_uri` is where the user goes to approve.
- `verification_uri_complete` optionally pre-fills the code, useful for QR codes.
- `expires_in` limits how long the code is valid.
- `interval` is the minimum seconds between polls.

### 2.3 Token polling request

The device polls the token endpoint with the device code.

```http
POST /token HTTP/1.1
Host: auth.localhost
Content-Type: application/x-www-form-urlencoded

grant_type=urn:ietf:params:oauth:grant-type:device_code&
device_code=EXAMPLE-DEVICE-CODE-LONG-RANDOM-VALUE&
client_id=tv-client
```

The grant type is a Uniform Resource Name (URN) defined by RFC 8628. Before the user approves, the server returns an error such as `authorization_pending`. The device waits for the interval and tries again. If the device polls too fast, the server returns `slow_down` and the device must increase the interval by at least five seconds.

### 2.4 Successful response

After approval, the poll returns a normal token response.

```json
{
  "access_token": "EXAMPLE-DEVICE-ACCESS-TOKEN",
  "token_type": "Bearer",
  "expires_in": 3600,
  "refresh_token": "EXAMPLE-DEVICE-REFRESH-TOKEN",
  "scope": "read:photos"
}
```

### 2.5 User code design

The user code must be short enough to type but random enough to resist guessing. RFC 8628 suggests eight characters drawn from a restricted alphabet, often with a dash for readability. The authorization server must enforce expiry and rate limit code entry, because an attacker who guesses a code could approve their own device. The user code is not the device code; it never grants a token by itself.

## 3. Security Analysis

### 3.1 Code guessing and brute force

A short user code has limited entropy. An attacker with a script could try many codes. Mitigations include a large enough alphabet, rate limiting on the verification endpoint, account lockout after repeated failures, and a short expiry. The server must not reveal whether a code exists through timing differences.

### 3.2 Phishing of the verification page

An attacker could show a fake verification page and collect the user's login credentials. The user should navigate to a trusted URL and check that it is correct. RFC 8628 recommends that the verification URI be on a domain the user recognizes. Using `verification_uri_complete` in a QR code is convenient but can hide the destination, so clients should display the plain URL too.

### 3.3 Device code leakage

The device code is a secret. If an attacker reads it from the device or from a log, they can poll and obtain the token once the user approves. The device must protect the code in memory and never display it. Logs must redact it.

### 3.4 Polling abuse

A client that ignores the interval can overload the authorization server. The `slow_down` error exists to enforce pacing. Servers should also cap the total polling duration and apply per-client rate limits.

### 3.5 Consent accuracy

The consent screen on the second device must clearly state which client is requesting access and which scopes are requested. A vague screen lets an attacker approve broad access by tricking the user. This is the same consent principle described in [[OAuth-Scopes-and-Consent]].

### 3.6 Detection and prevention

Detect by monitoring failed code entry rates, unusual approval locations, and polling patterns that ignore the interval. Prevent with rate limits, short expiry, high-entropy user codes, clear consent, and redaction of device codes in logs.

## 4. Practical Implementation

### 4.1 Requesting a device code in Python

The following local-lab function requests a device code.

```python
import requests

def request_device_code(auth_url, client_id, scope):
    response = requests.post(
        auth_url + "/device_authorization",
        data={"client_id": client_id, "scope": scope},
        timeout=10,
    )
    response.raise_for_status()
    return response.json()
```

Explanation: the function sends the device authorization request with the client ID and scope. It uses a timeout and raises on HTTP errors. The dependency is `requests`. Expected output is a dictionary containing the device code, user code, verification URI, expiry, and interval. A common error is to send this request from the browser; it is a back-channel call from the device.

### 4.2 Polling for the token

```python
import time
import requests

GRANT_TYPE = "urn:ietf:params:oauth:grant-type:device_code"

def poll_for_token(token_url, device_code, client_id, interval):
    while True:
        response = requests.post(
            token_url,
            data={
                "grant_type": GRANT_TYPE,
                "device_code": device_code,
                "client_id": client_id,
            },
            timeout=10,
        )
        payload = response.json()
        if response.status_code == 200:
            return payload
        if payload.get("error") == "slow_down":
            interval += 5
        time.sleep(interval)
```

Explanation: the function polls until it receives a token. It handles `slow_down` by increasing the interval, as RFC 8628 requires. A real implementation must also handle `expired_token`, `access_denied`, and a maximum duration to avoid infinite loops. Expected output is a token dictionary. A common error is to poll faster than the supplied interval.

### 4.3 Vulnerable and corrected code display

Here is a vulnerable display that exposes the device code.

```python
# Vulnerable: prints the secret device code to the screen and logs.
print("Device code: " + device_code)
```

Here is the corrected display.

```python
# Corrected: shows only the human code and the verification URL.
print("Visit " + verification_uri)
print("Enter code: " + user_code)
```

The vulnerable version lets anyone near the screen capture the polling secret. The corrected version shows only the short user code, which is not useful without access to the verification session and is rate limited.

### 4.4 Lab verification checklist

1. Confirm the device displays only the user code and URL.
2. Confirm polling respects the interval.
3. Confirm a wrong user code is rejected and rate limited.
4. Confirm the device stops after expiry.
5. Confirm the token response includes a scoped access token.

## 5. Advanced Practice and Enterprise Considerations

### 5.1 Command-line tools

Command-line tools are a major use case. A tool can print a short code and open the browser to the verification page. This avoids asking the user to paste a long token into a terminal. Tools must avoid writing the device code to shell history or debug logs.

### 5.2 Client authentication

RFC 8628 allows confidential clients to authenticate at the device authorization endpoint and the token endpoint. Public clients use only a client ID. Because the device code is long and random, PKCE is not part of this grant. The device code itself plays the binding role.

### 5.3 User experience trade-offs

The device grant adds friction: the user must switch devices and type a code. That friction is acceptable for occasional setup, such as activating an app, but poor for frequent login. For repeated use, store the refresh token securely on the device and rotate it.

### 5.4 Standards direction

RFC 8628 is stable. Implementations should follow the OAuth 2.0 Security Best Current Practice guidance on exact redirect handling where a verification URI with a query is used, and on token validation. Research into transferable credentials continues, but the device grant remains the standard answer for input-constrained devices.

## 6. Worked Examples and Deeper Analysis

### 6.1 Comparison with other grants

The device grant occupies a specific niche. It is not a general replacement for the code flow.

| Grant | Input capability | User location | Extra step |
|---|---|---|---|
| Authorization Code with PKCE | Full browser and keyboard | Same device | None beyond login |
| Device Authorization | Limited input | Second device | Enter short code |
| Client Credentials | No user | None | None |
| Device with client assertion | Limited input | Second device | Signed client proof |

Use the device grant when the client cannot display a web page or accept a password comfortably. A command-line tool often qualifies, even on a powerful computer, because it has no browser window.

### 6.2 User code entropy and design

The user code is the human-facing part of the flow. RFC 8628 recommends a short code using a limited alphabet, often eight characters with a dash. The design balances usability against guessing risk. A code that is too long is hard to type on a television remote. A code that is too short can be brute forced.

Because the entropy is limited, the server must add rate limiting and expiry. A typical policy allows a small number of failed entries per IP address per minute and expires the code within ten minutes. The server should also avoid revealing whether a code exists through response timing. A uniform error message for unknown and expired codes is better.

### 6.3 The polling loop in detail

The polling loop is where many implementations misbehave. RFC 8628 defines several error responses that the device must handle.

- `authorization_pending`: the user has not finished. Wait the interval and try again.
- `slow_down`: the device is polling too fast. Increase the interval by at least five seconds.
- `expired_token`: the code is too old. Stop polling and restart the flow.
- `access_denied`: the user refused. Stop polling and inform the user.
- Success: a token response.

A client that ignores `slow_down` can be blocked by the server. A client that polls forever after expiry wastes resources. A bounded loop with a total timeout is the correct design.

### 6.4 Case study: code guessing

An attacker writes a script that submits thousands of user codes to the verification endpoint. If the server has no rate limit, the attacker eventually guesses a valid code and can approve their own device. The victim sees no indication of the attack until tokens appear in the attacker's client. The fix is rate limiting per source, a global attempt ceiling per code, and a short expiry. Logging repeated failures with the source address helps detection.

### 6.5 Case study: device code in logs

A developer adds debug logging to the polling loop and writes the full request body to a file. The device code is a secret that can be redeemed once the user approves. Anyone who reads the log can poll with it and steal the token. The fix is to redact the `device_code` field in every log statement and to avoid logging request bodies on the token path.

### 6.6 Consent screen quality

The consent screen on the second device must answer three questions clearly: which client is asking, what permissions it wants, and for how long. A screen that shows only a code and an approve button is dangerous, because the user cannot judge the request. OIDC deployments can combine the device flow with identity, in which case the same screen also states the client's verified name. Client vetting becomes important because users tend to trust names they recognize.

### 6.7 Testing the flow locally

1. Start a local authorization server that implements the device authorization endpoint.
2. Request a device code with a client ID and scope.
3. Confirm the response contains a long device code, a short user code, a URI, an interval, and an expiry.
4. Confirm the device displays only the user code and URI.
5. Poll before approval and confirm `authorization_pending`.
6. Poll too quickly and confirm `slow_down`.
7. Approve on a second browser pointed at the local verification page.
8. Poll again and confirm a scoped token is returned.
9. Try a wrong user code repeatedly and confirm rate limiting.

Record only what was observed in the lab. Do not copy example output from documentation and label it as captured.

### 6.8 Common errors

- Displaying the device code to the user. Fix: display only the short user code.
- Polling without honoring the interval. Fix: read and respect the server value.
- Ignoring `slow_down`. Fix: increase the interval.
- No overall timeout. Fix: bound the loop by the expiry value.
- Registering a verification URI on an untrusted domain. Fix: use the provider's own domain.
- Treating the user code as a token. Fix: it is only an approval identifier.

Each error maps to a test, so a small local harness can verify correct behavior.

## 7. Design Review Checklist

A reviewer should confirm the following before deploying the device grant.

1. The client genuinely has limited input or no browser. Otherwise use Authorization Code with PKCE.
2. The device displays only the short user code and a trusted verification URL.
3. The device code is kept in memory and never logged or displayed.
4. The polling loop honors the interval and handles `slow_down`, `expired_token`, and `access_denied`.
5. The loop has a total timeout derived from `expires_in`.
6. The verification endpoint enforces rate limits on code entry.
7. The consent screen names the client and the requested scopes clearly.
8. The verification URI uses the provider's own trusted domain.
9. Logs redact the device code and do not include full polling bodies.
10. Refresh tokens on the device are stored and rotated safely.

Test each point against a local provider bound to `127.0.0.1`. Do not test a real service. Record actual behavior and mark untested steps clearly.

## 8. Final Notes

The device grant shifts part of the security burden to the user. The user must visit the correct URL and read the consent screen. Designers should make that path as clear as possible. Display the verification domain prominently and warn users to check it. Avoid shortening the URL in a way that hides the domain.

One more operational detail matters. Because the device polls repeatedly, each poll creates a log entry. High polling volume can bury other signals. Log polls at a lower level than token issuance, and alert on rate-limit events rather than on every poll. This keeps monitoring useful without overwhelming the log store.

A final design question is whether the device needs offline access. If it does, refresh tokens must be protected on a device that may be physically accessible to an attacker. Use rotation and consider binding the refresh token to the device where the platform supports it.

## Summary

The Device Authorization Grant moves login from a limited device to a full device. The limited device shows a short user code and polls with a secret device code. Security depends on rate limiting code guessing, protecting the device code, respecting the polling interval, and showing a clear consent screen. Use it only when the device cannot run a normal browser flow.

## References

- [RFC 8628: OAuth 2.0 Device Authorization Grant](https://www.rfc-editor.org/rfc/rfc8628) — IETF, August 2019. Accessed 2026-11-26.
- [RFC 6749: The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749) — IETF, October 2012. Accessed 2026-11-26.
- [RFC 6819: OAuth 2.0 Threat Model and Security Considerations](https://www.rfc-editor.org/rfc/rfc6819) — IETF, January 2013. Accessed 2026-11-26.
- [RFC 8252: OAuth 2.0 for Native Apps](https://www.rfc-editor.org/rfc/rfc8252) — IETF, October 2017. Accessed 2026-11-26.
- [OWASP OAuth 2.0 Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/OAuth_2.0_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
