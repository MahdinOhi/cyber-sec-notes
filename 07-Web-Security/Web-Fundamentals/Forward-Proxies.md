---
title: Forward Proxies
aliases:
  - Forward Proxy
  - Client-Side Proxy
tags:
  - web-security
  - web-fundamentals
  - architecture
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Forward Proxies

> [!info]+ Key idea
>
> A forward proxy acts on behalf of clients. The browser sends requests to the proxy, and the proxy fetches resources from the Internet. This gives operators control over outbound traffic, caching, and anonymity, but it also makes the proxy a point where requests can be logged, filtered, or changed.

## What a Forward Proxy Is

A forward proxy is a server that receives requests from a client and forwards them to other servers. The client is configured to use the proxy. Instead of connecting directly to a website, the client connects to the proxy and asks it to fetch the resource. The proxy makes the request and returns the response.

This direction is called forward because the proxy represents clients going out to the Internet. It contrasts with a reverse proxy, which represents servers receiving requests from the Internet. See [[Reverse-Proxies]].

Forward proxies are common in organizations. A company may require all employee web traffic to pass through a proxy so it can enforce browsing policy, cache content, and log usage. Schools and public networks use similar setups. Proxy software includes Squid, tinyproxy, and commercial secure web gateways. Burp Suite Community, used in authorized testing, is also a forward proxy because the browser sends traffic through it for inspection.

> [!note]+ Transparent proxy
>
> A transparent proxy intercepts traffic without client configuration, often at a network gateway. The client may not know it exists. This is common in cafes and mobile networks. Transparent proxies complicate TLS because they cannot simply decrypt HTTPS without a trusted certificate.

## History and Evolution

Forward proxies were originally used for caching. In the early Internet, bandwidth was expensive. A proxy could store a copy of a popular page so that the next user in the same organization received it without a new external request. This reduced cost and improved speed.

The role broadened to access control. Organizations used proxies to block categories of sites and to log traffic. Later, secure web gateways combined proxies with malware scanning, data loss prevention, and authentication. In security testing, intercepting proxies such as Burp and OWASP ZAP became essential tools for viewing and modifying HTTP messages during authorized assessments.

Today, forward proxies remain relevant even though content delivery networks and encrypted traffic have changed the landscape. They also appear in privacy systems. The Tor network, for example, uses a chain of relays that act like proxies to hide a client's address.

## Architecture and Request Flow

The diagram shows a client sending a request through a forward proxy to a website.

```mermaid
flowchart TD
    B["Browser configured with proxy address"] --> P["Forward proxy"]
    P --> C["Policy check and authentication"]
    C --> A{"Allowed?"}
    A -->|No| D["Block page or error"]
    A -->|Yes| W["Origin website on the Internet"]
    W --> R["Response through proxy"]
    R --> P2["Cache store and scanner"]
    P2 --> B
```

The browser sends the full request to the proxy. For plain HTTP, the request line contains an absolute URL, such as `GET http://example.test/page HTTP/1.1`, rather than just a path. This is a key difference from direct requests. The proxy checks policy and authentication, then fetches the resource. The response may be cached and scanned before it is returned.

### Absolute Form Request Target

When a client talks to a forward proxy over plain HTTP, it uses the absolute form of the request target. This tells the proxy which server to contact. In a direct request, the target is only the path because the connection already identifies the server.

```http
GET http://example.test/index.html HTTP/1.1
Host: example.test
Proxy-Connection: keep-alive
```

```http
HTTP/1.1 200 OK
Content-Type: text/html

<!doctype html><html><body>Lab page</body></html>
```

These values are illustrative, not captured traffic. The `Proxy-Connection` header is a historical non-standard header; modern clients use `Connection` and HTTP/2 rules. The `Host` header is still present and names the target site.

For HTTPS through a forward proxy, the client first sends a `CONNECT` method with the target host and port. The proxy opens a TCP connection to that host and then relays an encrypted tunnel. The proxy cannot read the HTTP messages inside unless it performs TLS interception with a certificate the client trusts. See [[HTTP-Methods]] and [[HTTP-Proxy-Behavior]].

### Functions of a Forward Proxy

- Caching: store responses to repeated requests.
- Access control: allow or deny destinations based on policy.
- Authentication: require users to log in before outbound access.
- Logging and auditing: record which users visited which sites.
- Content scanning: check downloads for malware.
- Anonymity: hide the client's address from the destination site.
- Protocol translation: bridge between different network types.

## Security Analysis

A forward proxy has a privileged view of client traffic. That creates both defensive value and risk.

Threats and root causes:

- Traffic interception. A malicious or compromised proxy can read and modify plain HTTP, and can intercept HTTPS if it controls a trusted certificate. This is a man-in-the-middle position.
- Credential theft. Proxies that require authentication see user credentials. Weak protection of proxy logs or credentials exposes them.
- Log leakage. URLs often contain sensitive data such as reset tokens or search terms. Proxy logs may store these in plain text.
- Cache poisoning. A proxy may serve a stored response to the wrong user if the cache key ignores identity or session.
- Bypass through CONNECT abuse. If a proxy allows `CONNECT` to arbitrary ports, an attacker can use it to reach internal services or relay other protocols.
- Open proxy abuse. A misconfigured proxy reachable from the Internet can be used by anyone to hide their origin or attack third parties.

Prerequisites for exploitation vary. Reading plain HTTP needs only a position on the path. HTTPS interception needs a trusted certificate. CONNECT abuse needs a permissive proxy configuration.

Impact includes loss of confidentiality, credential compromise, unauthorized network access, and reputational damage when an open proxy is abused.

Detection includes reviewing proxy logs for unusual destination ports, repeated CONNECT requests to internal addresses, and access from unexpected source addresses. Alert on proxy configuration changes and on new certificate authorities added to client trust stores.

Prevention and mitigation:

- Restrict proxy access to authorized users and authenticated devices.
- Limit `CONNECT` to approved ports, usually 443, and block private address ranges unless explicitly required.
- Enforce TLS and avoid intercepting sensitive categories where possible.
- Protect and rotate proxy logs, redacting query strings and tokens.
- Use correct cache keys and avoid caching authenticated responses.
- Patch proxy software and run it with minimal privileges.
- Never expose an open proxy to the Internet.

> [!warning]+ Interception changes the trust model
>
> When a proxy intercepts TLS, the proxy becomes a certificate authority for the client. If that CA is compromised, an attacker can impersonate any site. Keep interception scopes narrow and protect the CA key carefully. See [[Certificate-Authorities-and-Chains]].

Limitations include encrypted transports that resist inspection, such as QUIC used by HTTP/3. Proxies must either block these protocols or allow them without deep inspection. This is a real trade-off between visibility and performance; see [[HTTP-3]].

## Practical Examples

The examples use a lab proxy on localhost and curl. Do not aim a proxy at third-party systems.

### Example 1: Start a local proxy with tinyproxy

```yaml
Port 8888
Bind 127.0.0.1
Allow 127.0.0.1
Timeout 60
```

Purpose: this is a minimal tinyproxy configuration. `Port` sets the listening port. `Bind 127.0.0.1` restricts the listener to localhost. `Allow 127.0.0.1` permits only local clients. `Timeout` closes idle connections.

Prerequisites: tinyproxy installed in a lab container or VM. Place the configuration in the appropriate file and start the service.

Expected output is illustrative: the proxy listens on port 8888 and logs startup messages.

Security implications: removing the `Allow` restriction creates an open proxy. Always bind to localhost in a lab.

Common errors: a connection refused error means the service is not running. Check the service status and logs.

Verification: run the curl command in Example 2.

### Example 2: Sending a request through the proxy with curl

```bash
curl -x http://127.0.0.1:8888 \
  -H "X-Lab-Header: demo" \
  -i http://127.0.0.1:8000/
```

Purpose: the `-x` flag tells curl to use the forward proxy. The request goes to the proxy, which fetches the localhost page. The `-H` flag adds a header and `-i` prints response headers.

Prerequisites: the proxy from Example 1 and a web server on port 8000.

Expected output is illustrative: `HTTP/1.1 200 OK` and headers. In absolute-form requests the proxy sees the full URL.

Security implications: everything in the request, including custom headers, is visible to the proxy. Never send real credentials through an untrusted proxy.

Common errors: a 403 status means the proxy's allowlist rejected the client. Check the `Allow` directive.

Verification: inspect the proxy log to confirm the request appeared.

### Example 3: Using Python requests through a proxy

```python
import requests

proxies = {
    "http": "http://127.0.0.1:8888",
    "https": "http://127.0.0.1:8888",
}

r = requests.get(
    "http://127.0.0.1:8000/",
    proxies=proxies,
    timeout=5,
)
print("Status:", r.status_code)
print("Via:", r.headers.get("Via", "not set"))
```

Purpose: the `proxies` dictionary maps schemes to proxy addresses. requests then routes traffic through the proxy. The script prints the status and any `Via` header that records the proxy.

Prerequisites: Python 3.11, requests, the lab proxy, and a local web server.

Expected output is illustrative: `Status: 200` and `Via: not set` for tinyproxy by default.

Security implications: proxy settings can be injected by environment variables. Attackers who control a machine's environment may redirect traffic to their own proxy. Pin explicit proxy settings in sensitive automation.

Common errors: a `ProxyError` means the proxy is unreachable or refused the request.

Verification: compare requests with and without the `proxies` argument and inspect proxy logs.

## Advanced Topics

Intercepting proxies for security testing require installing a certificate authority in the browser's trust store. Burp Suite and OWASP ZAP generate a per-instance CA. The browser then trusts certificates the proxy issues for each site. This lets the tester view and modify HTTPS messages. Only do this in an isolated lab browser profile, and remove the certificate afterward.

Proxy authentication can use basic authentication, where credentials are sent in an encoded header, or more robust schemes. Basic authentication over plain HTTP exposes credentials to anyone who can see the traffic. Always require TLS between client and proxy.

Chained proxies pass traffic through more than one proxy. Each hop adds risk and complexity. Tor uses layered encryption so that each relay knows only part of the path. This is a privacy design rather than a security control for web applications, and it is out of scope for application defense.

Enterprise secure web gateways now use cloud services. Traffic is redirected to a cloud proxy that applies policy. This creates new considerations around data residency and logging. The same principles apply: the proxy sees the traffic, so its security is part of your security.

## Common Misconceptions

- Misconception: an HTTPS request through a proxy cannot be seen by the proxy. Correction: a CONNECT tunnel hides content, but interception with a trusted CA exposes it.
- Misconception: a forward proxy and a reverse proxy are the same thing. Correction: a forward proxy represents clients; a reverse proxy represents servers.
- Misconception: proxy logs are harmless. Correction: URLs can contain tokens and personal data. Treat logs as sensitive.
- Misconception: blocking a site in a proxy stops all access. Correction: users may use other protocols or encrypted tunnels unless egress is controlled.

## Worked Scenario: Configuring a Lab Proxy Safely

A student sets up a forward proxy on a lab virtual machine to practice inspecting HTTP traffic. The first decision is binding. The configuration binds the listener to `127.0.0.1` and allows only localhost clients. This prevents anyone on the shared network from using the proxy. The student verifies with a connection attempt from a second machine, which is refused.

The second decision is CONNECT scope. The proxy allows CONNECT only to destination port 443. A test attempt to connect to port 22 on an internal address is rejected. The student checks the log to confirm the rejection was recorded. Without this restriction, the proxy could be used to reach services that were never meant to be exposed.

The third decision is logging. The default log records full URLs, including query strings. The student notices that a password reset link would be stored in plain text in the log. They change the configuration to strip query strings from recorded paths. They also restrict read permissions on the log directory and set a rotation policy so old logs are removed after a short period.

The fourth decision is authentication. The proxy requires a username and password before allowing outbound requests. The student confirms that a request without credentials is rejected with a proxy authentication status. Because the lab uses plain HTTP between browser and proxy, the credentials are exposed to anyone who can observe that local connection. The student therefore enables TLS on the proxy listener and installs the lab certificate only in a dedicated browser profile.

The final decision is cleanup. After the exercise, the student removes the certificate from the browser trust store, stops the proxy service, and deletes the lab logs. This prevents a test proxy from becoming a persistent weak point on the machine.

The scenario shows that a forward proxy concentrates sensitive data. It sees destinations, headers, and sometimes credentials. Each configuration choice either reduces or increases that exposure. A proxy used in security testing is especially sensitive because it is designed to inspect traffic that would otherwise be private.

## Common Mistakes and How to Avoid Them

- Binding to all interfaces. A proxy configured to listen on every address is reachable from the network. In a lab, bind to 127.0.0.1. In production, restrict access with authentication and network policy.

- Allowing arbitrary CONNECT destinations. A permissive CONNECT rule turns the proxy into a relay to internal services and unusual ports. Allow only port 443 to approved destinations, and log every CONNECT attempt.

- Logging full URLs. Query strings often contain reset tokens, search terms, and identifiers. Strip or redact them before writing logs, and limit who can read the log store.

- Reusing a personal browser profile for interception. Installing a proxy certificate authority in a daily-use browser means all traffic flows through the test tool. Use a separate isolated profile and remove the certificate after the exercise.

- Treating proxy authentication as encryption. Basic authentication sends credentials in a header that any observer can read. Require TLS between client and proxy before sending credentials.

- Forgetting cleanup. A proxy left running after a lab becomes an open service on the machine. Stop the service, remove the certificate, and delete the logs.

- Assuming HTTPS blocks the proxy. A terminating proxy has the keys and can read everything. A CONNECT tunnel hides content, but an intercepting proxy with a trusted certificate sees it again. Know which mode is in use.

Verification is straightforward. From a lab machine, attempt a connection that policy should deny and confirm the status. Send a request with a sensitive-looking query parameter and inspect the log. Check the browser certificate store before and after the exercise. These small checks prevent the most common proxy mistakes.

## Summary

A forward proxy represents clients, fetching resources on their behalf. It supports caching, access control, authentication, logging, and anonymity. Plain HTTP uses an absolute request target, while HTTPS usually uses CONNECT to build a tunnel. Because the proxy sees or can intercept traffic, it is a sensitive component. Restrict access, limit CONNECT, protect logs, and avoid open proxy configurations. The next note covers load balancers, which distribute traffic across servers.

## References

- [Hypertext Transfer Protocol — HTTP/1.1](https://www.rfc-editor.org/rfc/rfc9112) — R. Fielding et al., RFC 9112 — RFC Editor. Accessed 2026-11-26.
- [Tunneling TCP based protocols through Web proxy servers](https://www.rfc-editor.org/rfc/rfc7231#section-4.3.6) — R. Fielding et al., RFC 9110 section 9.3.6 — RFC Editor. Accessed 2026-11-26.
- [Squid documentation](http://www.squid-cache.org/Doc/) — The Squid Software Foundation. Accessed 2026-11-26.
- [tinyproxy documentation](https://tinyproxy.github.io/) — The tinyproxy project. Accessed 2026-11-26.
- [OWASP ZAP documentation](https://www.zaproxy.org/docs/) — OWASP. Accessed 2026-11-26.
- [PortSwigger Burp Suite documentation](https://portswigger.net/burp/documentation) — PortSwigger. Accessed 2026-11-26.
- [MDN Web Docs: Proxy-Authorization](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Proxy-Authorization) — Mozilla. Accessed 2026-11-26.
