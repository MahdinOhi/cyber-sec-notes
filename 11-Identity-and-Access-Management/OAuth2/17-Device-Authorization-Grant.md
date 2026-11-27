---
title: Device Authorization Grant
module: Identity and Access Management
category: OAuth 2.0
difficulty: Intermediate
tags:
  - oauth2
  - device-flow
  - rfc-8628
  - limited-input
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - RFC 8628
  - RFC 9700
  - RFC 6749
---

# Device Authorization Grant

> [!info]+ Key idea
>
> The device authorization grant lets a device with no keyboard obtain a token by displaying a short user code. The user approves on a second device. The original device polls the token endpoint until approval succeeds.

> [!important]+ Two channels, two codes
>
> The device code is a secret held by the device. The user code is short and shown to the human. Never confuse them. Only the device code is sent to the token endpoint.

## Introduction

A television application wants to access a user's photo library. The user can see the screen but cannot type a password with a remote control. A printer wants to fetch documents from a cloud service. It has a small display and no keyboard.

RFC 8628 defines the device authorization grant for this case. The device contacts a special endpoint and receives a device code, a user code, and a verification address. It displays the user code and address. The user opens the address on a phone or computer, signs in, and enters the code. Meanwhile the device polls the token endpoint. When approval is recorded, polling succeeds and a token is returned.

This note explains the flow, the endpoints, the polling behaviour, and the security considerations. [[06-Grant-and-Delegated-Authorization]] places the grant among the other grants.

## When to use it

Use the device authorization grant when the client has limited input ability or no convenient browser. Common examples include televisions, set-top boxes, printers, and command-line tools on remote machines.

Do not use it for a normal desktop or mobile application that can run a browser and handle a redirect. Authorization code with PKCE is simpler and better for those clients.

The grant still involves a resource owner. This distinguishes it from client credentials. The user approves the access on a different device.

## Terminology

The device code is a long, high-entropy value given to the device. It is used at the token endpoint. Treat it as a secret.

The user code is a short value shown to the human. It is designed to be typed. RFC 8628 does not mandate a format, but implementations commonly use a short alphanumeric code with a separator.

The verification URI is the address the user visits. Some servers also return a complete URI that includes the user code.

The interval is the number of seconds the device should wait between polling requests.

## The flow step by step

1. The client posts a `client_id` and optionally `scope` and `resource` to the device authorization endpoint.
2. The authorization server returns a `device_code`, `user_code`, `verification_uri`, `expires_in`, and `interval`.
3. The client displays the user code and verification URI to the user.
4. The client begins polling the token endpoint with `grant_type=urn:ietf:params:oauth:grant-type:device_code` and the device code.
5. Before approval, the token endpoint returns `authorization_pending`.
6. The user authenticates at the verification address and enters the user code.
7. The authorization server records the approval.
8. The next poll returns an access token and optionally a refresh token.
9. If the user denies, the endpoint returns `access_denied`. If the code expires, it returns `expired_token`. If the client polls too fast, it returns `slow_down`.

The grant type value is a Uniform Resource Name (URN) because it is an extension grant. Use the exact string defined by RFC 8628.

## Flow diagram

The diagram below shows the two paths. Node labels are quoted and no semicolons are used.

```mermaid
flowchart TD
  D["Device with limited input"] -->|"POST client id and scope"| DA["Device authorization endpoint"]
  DA -->|"device code, user code, verification URI, interval"| D
  D -->|"display user code on screen"| U["User with second device"]
  U -->|"open verification URI and sign in"| AS["Authorization server user interface"]
  AS -->|"enter user code and approve"| AP["Approval record"]
  D -->|"poll token endpoint with device code"| TE["Token endpoint"]
  TE -->|"authorization_pending before approval"| D
  TE -->|"access token after approval"| D
  TE -->|"access_denied or expired_token"| D
```

Read the diagram as two paths that meet at the approval record. The device polls. The user approves. The token endpoint connects them.

## Device authorization endpoint

RFC 8628 defines a separate endpoint. The client sends a POST request with its client identifier. A confidential client may authenticate. The request may include scopes and a resource indicator.

The response contains the device code and user code. The device code must be high entropy. The user code should be short enough to type but long enough to resist guessing. RFC 8628 requires the server to consider the trade-off.

The response also contains an expiry and an interval. The client must respect both. A client that polls more often than the interval receives `slow_down` and should increase its wait time.

The endpoint should be protected against abuse. An attacker could request many codes to flood a user with approval requests. Rate limiting per client and per network is appropriate.

## Polling behaviour

Polling is the defining characteristic of this grant. The device repeatedly calls the token endpoint until a terminal result arrives.

The client must wait at least the number of seconds in `interval`. If it receives `slow_down`, it must increase the wait time. A client that ignores this creates unnecessary load and may be blocked.

Terminal results are success, `access_denied`, and `expired_token`. The client should stop polling after any of them. On expiry it may start a new device authorization request.

A common implementation uses a loop with a deadline from `expires_in`. The loop sleeps between attempts and parses the error field.

## Practical example: polling loop

The example below shows the polling logic in Python. It uses only the standard library.

```python
import json
import time
import urllib.parse
import urllib.request

token_endpoint = "https://auth.synthetic.example/token"
device_code = "synthetic-device-code-value"
interval = 5
deadline = time.time() + 600

while time.time() < deadline:
    body = urllib.parse.urlencode({
        "grant_type": "urn:ietf:params:oauth:grant-type:device_code",
        "device_code": device_code,
        "client_id": "synthetic-tv-client"
    }).encode("utf-8")
    request = urllib.request.Request(token_endpoint, data=body, method="POST")
    request.add_header("Content-Type", "application/x-www-form-urlencoded")
    with urllib.request.urlopen(request, timeout=5) as response:
        result = json.load(response)
    if "access_token" in result:
        print("token received")
        break
    error = result.get("error")
    if error in ("access_denied", "expired_token"):
        print("flow ended:", error)
        break
    if error == "slow_down":
        interval += 5
    time.sleep(interval)
```

Purpose: demonstrate a compliant polling loop for a lab device client.

Prerequisites: Python 3, a device code obtained from the device authorization endpoint, and a lab authorization server.

Dependencies: none beyond the Python standard library.

Explanation: the loop builds the token request with the extension grant type. It checks for a token, then handles terminal errors. It increases the interval on `slow_down`. It sleeps between attempts.

Expected output format: one line reporting success or the terminal error.

Error handling: an HTTP error should be parsed for an OAuth error object rather than treated as a network failure only.

Security considerations: never display the device code to the user. Do not log the response body. Use HTTPS.

Limitations: error handling for HTTP status codes is simplified. The values are synthetic. It was not executed while writing this note, so no output is claimed.

## Security considerations

The user code is guessable by design. An attacker who guesses a user code cannot obtain a token because the token endpoint requires the device code. The device code never appears on the user-facing device screen.

The approval screen should show information about the client. A user should not approve a code for an unknown application. The screen should also show the signed-in account.

The grant is vulnerable to social engineering. An attacker can display a real user code from their own device and ask a victim to approve it. The victim sees a legitimate approval screen. Defences include short expiry, clear client information, and user education.

Rate limiting matters at both endpoints. The device authorization endpoint can be flooded with code requests. The token endpoint can be flooded with polls.

RFC 9700 does not single out this grant for deprecation. It remains a valid current grant when used for its intended devices.

## Use cases beyond televisions

Command-line tools on headless machines use this grant. The tool prints a verification address and code. The developer approves in a browser. The tool receives a token without handling a password.

Some enterprise deployment tools use it for device enrolment. A newly installed agent displays a code. An administrator approves it in a management console.

In each case the device and the approving user are separate. That separation is the defining property.

## Common mistakes

A frequent mistake is sending the user code to the token endpoint instead of the device code. Another is polling faster than the interval. A third is treating `authorization_pending` as an error that stops the flow.

A fourth mistake is using this grant for an application that has a browser. A fifth is giving the device code a long lifetime.

## User code design

The user code is a usability and security compromise. It must be short enough to type on a phone but long enough to resist guessing. RFC 8628 leaves the format to the implementation.

A common format uses eight characters with a hyphen separating two groups. The alphabet excludes characters that are easy to confuse, such as zero and the letter O. Case insensitivity helps users who type on a phone keyboard.

A code that is too short allows an attacker to guess valid codes by trying many values. The authorization server should rate limit code entry and expire codes quickly. A short lifetime limits the window.

The user code must not reveal the device code. They are independent values. A display that shows the device code gives an observer a usable credential.

## Verification URI and user experience

The verification URI should be easy to read and short. A device may display it as text that the user types into a browser. Some implementations print a QR code as a convenience. The text must remain available because not all users can scan a code.

The verification page should ask the user to sign in before entering the code. It should show the client name from the registration record. It should explain what access the client requests.

After approval, the page should tell the user they can return to the device. A clear confirmation reduces support requests.

## Expiry and retry policy

RFC 8628 returns an `expires_in` value with the device code. The client should stop polling at that deadline. It may start a new request if the user still wants to continue.

A client that polls after expiry receives `expired_token`. It should treat that as terminal for the current code. Repeated polling after expiry wastes resources and may trigger rate limits.

The interval may increase when the server returns `slow_down`. The client should follow the server's instruction. A fixed fast interval is a common implementation error.

## Phishing and social engineering

The grant has a specific social engineering risk. An attacker can start a device flow on their own device and show the user code to a victim. The victim visits the legitimate verification page and approves what appears to be a normal request. The attacker receives the token.

Defences are mostly user-interface measures. The verification page should show the client name and the requested scopes. It should show the signed-in account. It should warn against approving a code received from an untrusted source.

A short expiry reduces the window. Monitoring approval rates per client can reveal a campaign.

## Testing the grant

A lab test should verify the following cases with synthetic identities.

- A device obtains a code and displays the user code.
- Polling before approval returns `authorization_pending`.
- Polling too fast returns `slow_down`.
- Approval produces an access token.
- Denial produces `access_denied`.
- Polling after expiry produces `expired_token`.

Never approve a real device code for a system outside your lab.

## Review questions

1. Which code is sent to the token endpoint?
2. What does the interval control?
3. How should a user code balance length against guessability?
4. What information should the verification page show?
5. How can an attacker abuse the device flow socially?

## Synthetic case study: a conference room display

A synthetic company installs a display in each conference room. The display shows calendar events for the room. It has a remote control but no keyboard. The application registers as a public client with the device authorization grant.

When the display starts, it contacts the device authorization endpoint. It receives a device code, a user code such as `Q7K-M4P`, a verification address, an interval of five seconds, and an expiry of ten minutes. It shows the user code and address on screen.

An employee opens the address on a phone, signs in, and enters the code. The verification page shows the client name `RoomDisplay Lab` and the scope `calendar.events.read`. The employee approves. The display polls the token endpoint every five seconds. The next poll returns an access token.

The API validates the token and returns events for the room. The display refreshes using a rotated refresh token stored in device memory. When the room is decommissioned, an administrator revokes the device registration.

The design works because the device never handles a password. The employee uses a trusted device for approval. The short user code is only a matching token, not a credential.

## Security analysis with STRIDE

Spoofing. An attacker may display a real user code and ask a victim to approve it. Mitigate by showing the client name, scopes, and account on the verification page.

Tampering. An attacker may modify the polling request. TLS protects the device code in transit. The token endpoint should reject duplicate parameters.

Repudiation. Log the device code identifier, client identifier, approval time, and a request identifier. Do not log the device code itself.

Information disclosure. The user code is public by design. The device code must never be displayed or logged.

Denial of service. An attacker may request many device codes or poll rapidly. Rate limit both endpoints and enforce the interval.

Elevation of privilege. An attacker who guesses a user code cannot obtain a token without the device code. Ensure the token endpoint never accepts the user code.

## Operational runbook

Onboard a device client by registering it with the device grant and a minimal scope. Confirm that the verification page will show accurate client information.

Monitor approval rates per client. A sudden spike may indicate a social engineering campaign.

Set the device code expiry to the shortest practical value. Ten minutes is common. A shorter value reduces the attack window but may frustrate users.

Handle terminal polling results cleanly. On `expired_token`, start a new request. On `access_denied`, stop and inform the user. On `slow_down`, increase the interval.

Retire a device by disabling its registration and revoking any refresh tokens.

## Review questions

1. Why must the device code remain secret?
2. How does a short user code resist guessing?
3. What should a verification page display to the user?
4. How should a client handle `slow_down`?
5. Which STRIDE category covers social engineering against the user?

## Comparison with alternative approaches

A device with a keyboard can use authorization code with PKCE. A device with no display but a network connection may use a companion application that performs the login and passes a token locally. A device with neither display nor companion may need a pre-provisioned credential rather than an interactive grant.

The device authorization grant is the right choice when the device can show a code and an address but cannot accept text. It is not a general replacement for interactive login. It adds a polling loop and a second device, which are costs.

A command-line tool is a special case. It can print a code and address, but it may also be able to open a browser. If it can open a browser, authorization code with PKCE and a loopback redirect is simpler.

## Handling results at the token endpoint

The polling loop must distinguish transient and terminal results. `authorization_pending` means the user has not finished. `slow_down` means the client should wait longer. `expired_token` and `access_denied` are terminal. A successful token response is terminal.

A client should not treat a network error as approval. It should retry after the interval while the deadline allows. A client should not display the device code in an error message.

The user code is public but the device code is not. A log entry that contains the device code is a credential leak. Log a hash or an identifier instead.

## Review questions

1. Which device shape justifies this grant?
2. What is simpler for a command-line tool that can open a browser?
3. Which polling results are terminal?
4. How should a client handle a network error during polling?
5. Why must a device code never appear in a log?

## Returning to first principles

The grant exists because the device cannot accept credentials. It moves the credential entry to a trusted device and keeps a short code as the link. The device proves it started the flow by holding the device code. The user proves consent by signing in and entering the user code.

Every design choice follows from those facts. The user code is short because a human types it. The device code is long because a machine sends it. Polling exists because the device cannot receive a callback. The interval prevents a flood of requests while the user is still typing.

When a reader understands those reasons, the protocol details become easy to remember. When a developer ignores them, common bugs appear: showing the device code, polling too fast, or treating a pending response as a failure.

## Device identity and registration

A device client should have its own registration. A shared client identifier across a fleet makes it impossible to revoke one device without affecting the others. A deployment that needs fleet-wide management can issue per-device credentials and maintain an inventory. [[04-Device-and-Application-Identity]] discusses device identity more broadly.

## Checklist for a device client

A deployment should confirm the following points. The device client has its own registration. The device code is never displayed or logged. The user code is short and easy to type. The verification page shows the client name, account, and scopes. The client respects the polling interval. The client handles all defined terminal errors. The client stops polling at expiry. Refresh tokens are stored in device memory with a suitable lifetime. A revocation procedure exists for lost devices.

A device that shows the device code by mistake gives an observer a usable credential. A device that polls too fast creates load and may be blocked. A device that ignores expiry may loop forever.

## Common questions

Can the device approve its own code? No. Approval happens on a separate device after a user signs in. That separation is the control.

Can the user code be used at the token endpoint? No. The token endpoint accepts the device code. A server that accepts the user code would be broken.

What happens if the device goes offline after approval? The approval record remains until the device code expires. If the device comes back before expiry, polling can still succeed.

Can the flow be used without a display? Not in its standard form. A device with no display needs a companion application or a pre-provisioned credential.

These answers clarify the boundaries of the grant.

## Relationship to consent screens

The approval screen on the second device serves the same purpose as a consent screen in a browser flow. It must show the client name from the registration record, the signed-in account, and the requested scopes. It must offer a clear approval and denial action.

A screen that shows only a user code invites blind approval. A user cannot know what they are authorizing. The client name and scope description convert a meaningless code into a decision. This is as important as the protocol binding between the device code and the user code.

## Reviewing a device deployment

An auditor should be able to obtain the registration record for each device client, the verification page design, the code lifetimes, the polling interval policy, and the revocation procedure. The authorization server logs should show approvals and token issuances without device codes. A deployment that cannot produce these artifacts is difficult to assess after an incident.

## Final perspective

The grant trades a keyboard for a second device and a polling loop. That trade is worthwhile for televisions, printers, and headless tools. It is not worthwhile for a client that can already open a browser. A team that keeps the purpose in mind will choose correctly and avoid forcing the flow into the wrong client.

## Summary

The device authorization grant supports clients with limited input. The device displays a short user code, the user approves on another device, and the device polls the token endpoint. Respect the interval, handle the defined errors, and keep the device code secret.

## References

- [RFC 8628: OAuth 2.0 Device Authorization Grant](https://www.rfc-editor.org/rfc/rfc8628) — IETF. Accessed 2026-11-27.
- [RFC 9700: Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [RFC 6749: The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749) — IETF. Accessed 2026-11-27.
- [RFC 8707: Resource Indicators for OAuth 2.0](https://www.rfc-editor.org/rfc/rfc8707) — IETF. Accessed 2026-11-27.
- [RFC 8252: OAuth 2.0 for Native Apps](https://www.rfc-editor.org/rfc/rfc8252) — IETF. Accessed 2026-11-27.
