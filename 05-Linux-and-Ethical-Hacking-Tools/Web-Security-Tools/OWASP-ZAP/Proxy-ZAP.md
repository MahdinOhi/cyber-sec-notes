---
title: Proxying Traffic Through ZAP
aliases:
  - ZAP Proxy
  - Proxy-ZAP
tags:
  - web-security
  - zap
  - proxy
  - practical
type: tool
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Proxying Traffic Through ZAP

> [!info]+ Key idea
>
> ZAP's proxy is the entry point for all manual testing: the browser sends requests to ZAP instead of directly to the application, ZAP relays them and records every exchange, and that recorded model becomes the input for passive analysis, crawling, active scanning, and reporting.

## What an intercepting proxy does

An intercepting proxy is a program that acts as a middleman for HTTP traffic. The browser believes it is talking to the web server; the web server believes it is talking to the browser. In reality both conversations pass through ZAP, which can read, log, and optionally change the messages.

The technical trick is simple. Normally a browser resolves a hostname, opens a TCP connection to the server, and sends a request line such as `GET /index.html HTTP/1.1`. When a proxy is configured, the browser instead opens a connection to the proxy and sends an absolute URI: `GET http://example.test/index.html HTTP/1.1`. ZAP reads that URI, opens its own connection to the real destination, and forwards the request. The response comes back through the same path.

This is why proxying works for any application that speaks HTTP, regardless of the programming language on the server. It is also why a proxy sees only what crosses the wire: it does not see JavaScript variables before they are turned into requests, and it does not see server-side processing after the request arrives.

> [!warning]+ Authorized use only
>
> Configure the proxy only for browsers used against your own local vulnerable applications. A browser that sends all traffic through ZAP will also send traffic to any other site you visit, and ZAP will record it. Keep a separate browser profile for lab work and clear it when finished.

## Starting the proxy listener

By default ZAP listens on `127.0.0.1:8080`. In graphical mode the listener starts automatically. In headless mode it must be started explicitly and its address may need to be widened if the target browser runs inside a different container or virtual machine.

```bash
# Start ZAP headless with an explicit proxy listener
zaproxy -daemon -port 8090 \
  -config proxy.ip=127.0.0.1 \
  -config proxy.port=8080

# Verify a listener is present
ss -ltnp | grep -E ':(8080|8090)\b'
```

Important points:

- `-daemon` starts ZAP without a graphical interface.
- `-port 8090` sets the API port, not the proxy port. Beginners frequently confuse the two.
- `-config proxy.ip` and `-config proxy.port` control the intercepting proxy.
- `ss -ltnp` lists listening TCP sockets; `grep` filters for the two ports. Root privileges may be needed to see process names.

If the browser runs in a virtual machine on `192.168.56.0/24`, the proxy address must be reachable from that network. On a host-only network the attack machine's address might be `192.168.56.10`, so the browser proxy would be `192.168.56.10:8080` and ZAP must bind to that address. Setting `proxy.ip=0.0.0.0` works but exposes the proxy to every host on the segment; use the specific address where possible.

## Configuring the browser

Configuration varies by browser, but the principle is identical: set an HTTP proxy and an HTTPS proxy to the same host and port, then add an exception for the local proxy address so the browser does not try to proxy its own proxy traffic.

For Firefox the command-line approach is reliable in a lab:

```bash
# Create an isolated Firefox profile for lab testing
mkdir -p ~/zap-lab-profile

# Launch Firefox with proxy settings applied directly
firefox -profile ~/zap-lab-profile \
  -Px \
  -jsconsole \
  -new-window http://127.0.0.1/
```

The `-Px` flag opens the profile manager; in practice most learners configure the proxy through `Settings > Network Settings > Manual proxy configuration`. Set HTTP Proxy and HTTPS Proxy to `127.0.0.1` with port `8080`, and put `127.0.0.1, localhost` in the "No proxy for" field. The last step prevents a loop where Firefox tries to send proxy traffic through itself.

For Chrome on Linux, a dedicated user-data directory keeps lab state separate:

```bash
google-chrome \
  --user-data-dir=/tmp/zap-chrome-lab \
  --proxy-server="http://127.0.0.1:8080" \
  --proxy-bypass-list="127.0.0.1;localhost" \
  --ignore-certificate-errors \
  --no-first-run
```

The `--ignore-certificate-errors` flag is acceptable only in an isolated lab where you control the ZAP root CA. In any other context it would disable the protection that TLS is supposed to provide.

A browser configured this way can be verified immediately: open the local vulnerable application, then look at ZAP's History tab. If requests appear, the chain works. If the page loads but nothing appears, the browser is bypassing the proxy for that address. If the browser shows a proxy error, ZAP is not listening on the configured address.

## HTTPS and the root CA certificate

HTTP is easy because ZAP reads plaintext directly. HTTPS is different: the browser and server establish a TLS connection whose contents a proxy cannot read unless it terminates the connection. ZAP does this by presenting its own generated certificate to the browser and creating a separate TLS connection to the server.

This works only if the browser trusts ZAP's certificate authority. The first time ZAP starts it generates a root CA certificate stored in its home directory. It can be exported from the desktop interface under `Tools > Options > Dynamic SSL Certificates` (the exact menu wording varies by release) or obtained through the API endpoint that returns the root CA certificate. The certificate must then be imported into the browser's certificate store as a trusted authority.

```bash
# ZAP's user directory contains the generated root CA by default
ls -la ~/.ZAP/dbc/ 2>/dev/null || ls -la ~/.zap/dbc/ 2>/dev/null

# Fetch the root certificate from a running daemon with an API key
curl -s 'http://127.0.0.1:8090/OTHER/rootcert/?apikey=labkey' -o zap-root-ca.pem
file zap-root-ca.pem
```

Verification is simple: after importing the certificate, visit an HTTPS page through the proxy and check that no security warning appears and that the request appears in ZAP's history with a readable URL and response. If warnings persist, the certificate was imported into the wrong browser profile or ZAP generated a new CA after the profile was reset.

Installing a proxy CA is a powerful action. It allows the holder of the corresponding private key to intercept TLS for that browser profile. Keep the ZAP home directory private, delete the lab browser profile at the end of an exercise, and never import this certificate into a browser used for personal banking or work.

## Intercept mode and manual modification

ZAP can pause each request or response so a tester can edit it before it continues. This is called intercept mode. It is turned on and off with a button in the desktop interface, or through the API component that controls breakpoints.

```bash
# Enable interception of all requests and responses through the API
curl -s 'http://127.0.0.1:8090/JSON/break/action/break/?apikey=labkey&type=1'

# Continue the paused message
curl -s 'http://127.0.0.1:8090/JSON/break/action/continue/?apikey=labkey'
```

The `type` parameter selects what is paused; the API documentation gives the exact values for request and response breakpoints in the installed version. A beginner should use the desktop button instead of guessing values.

Typical lab uses of interception:

- Change a parameter value to see whether the application validates it.
- Change a cookie to test session handling.
- Remove a hidden form field to test client-side trust.
- Add a header to observe how the server responds.

Each change should be recorded in a lab notebook with the original value, the modified value, and what happened. That record is the difference between "I clicked around" and a reproducible test.

## The History, Sites, and Request tabs

Three views matter most when learning to proxy:

The History tab lists messages in the order they were seen, with method, URL, status code, and size. It is the raw log.

The Sites tab shows the Sites Tree, a hierarchy of hosts, directories, and URLs. It is the model used by scanners.

The Request and Response tabs show the selected message in detail, with separate panes for headers, cookies, parameters, and body. They are where manual analysis happens.

A productive first exercise is to browse one page of a local application, find its request in History, and identify every parameter and cookie. That habit makes later sections on injection much easier.

## Manual request sender and replay

ZAP includes a manual request editor often called the Requestor. It can send arbitrary requests and is available through the API and the Automation Framework `requestor` job. This is useful when a parameter is not reachable by clicking, or when a specific header must be repeated exactly.

```bash
# Send a simple request through the ZAP requestor API
curl -s -G 'http://127.0.0.1:8090/JSON/requestor/action/request/?apikey=labkey' \
  --data-urlencode 'method=GET' \
  --data-urlencode 'url=http://127.0.0.1/'
```

The exact parameter names and capabilities depend on the installed version; check the API catalogue before relying on a script. The conceptual point is that a request can be created inside ZAP and therefore passes through the same model as browser traffic.

Replay is also possible from the desktop interface: right-click a message in History and choose to send it again, optionally after editing. Replaying an old request with a fresh cookie is a common way to test authorisation.

## Controlling what gets recorded

A browser generates a lot of noise: analytics endpoints, font downloads, update checks, and third-party scripts. In a lab this noise pollutes the Sites Tree and slows passive scanning. Two mechanisms help:

Scope, defined through [[Contexts]], tells ZAP which URLs matter. Enabling "scan only in scope" for passive and active scanning prevents effort being spent on irrelevant destinations.

Exclusion rules can drop specific URLs from the proxy before they enter the model. In automation, the `prune` job removes nodes from the Sites Tree after a crawl.

A clean lab browser profile also helps: disable browser telemetry, install no extensions, and visit only the local target.

## Troubleshooting proxy problems

The following table collects the failures learners encounter most often.

| Symptom | Likely cause | Check |
| --- | --- | --- |
| Page loads, History empty | Browser bypassing proxy for local addresses | Proxy bypass list and "No proxy for" setting |
| Browser shows proxy connection refused | ZAP not listening on that address or port | `ss -ltnp`, check `proxy.ip` and `proxy.port` |
| HTTPS certificate warning | ZAP root CA not trusted in this profile | Import certificate into the correct browser profile |
| Requests appear twice | Two browser profiles or a proxy chain | Check upstream proxy settings |
| API calls rejected | Wrong API key or client address filter | Check `api.key` and `api.addrs` settings |
| Localhost unreachable from VM | Proxy bound only to loopback | Bind to the host-only address instead |

Deeper diagnosis is in [[Troubleshooting-ZAP]].

## Defensive and ethical notes

From a defensive perspective, proxy traffic has signatures. A browser using ZAP sends requests with a ZAP-influenced user agent unless changed, follows a very regular pacing, and often contains unusual paths generated by spiders. Network monitoring can detect this, but detection should never be used as a substitute for fixing vulnerabilities.

The ethical rule is that proxying is observation until you start modifying requests. Observation of your own lab traffic is fine; observation of traffic you are not authorised to see is not. When in doubt, keep the browser profile, the target address, and the network segment all under your control.

## Summary

The proxy is where ZAP learning begins. Configure it carefully, verify with the History tab, handle HTTPS with an explicitly trusted lab-only certificate, and keep the session clean through scope and a dedicated browser profile. Once traffic flows reliably, passive scanning and crawling have something to work with.

## Verification and evidence for ZAP work

Every ZAP activity, from proxying a single page to running a full automation plan, should be accompanied by a short verification record. The reason is structural: ZAP's features all read from and write to one shared model, and a failure early in the flow produces a plausible-looking but empty result at the end. A scan can complete, exit with code zero, and generate a report that says nothing about the application, simply because traffic never reached the model or a context excluded every URL.

The first verification step is to confirm that messages arrived. Open the History tab, or call the core API endpoint that lists messages, and check that the requests you expected are present with the expected method, URL, and status. If they are absent, no amount of tuning will help. The second step is to confirm that the Sites Tree contains the nodes you intend to test and that those nodes are inside the defined context. A URL can be visible in the tree and still be excluded from an in-scope-only scan. The third step is to confirm the passive queue has drained before reading alerts or generating a report, because passive rules are asynchronous.

The fourth step applies when authentication is involved. Open one scanned message and check that it contains the session cookie or token and that the response shows authenticated content rather than a login form. A scan of the login page is the most common source of a misleading clean result. The fifth step is to validate alerts manually: open the underlying message, read the evidence field, replay the request with a harmless value, and decide whether the signal follows the condition or comes from page dynamics. ZAP separates risk from confidence precisely because a finding can be high impact and weakly evidenced, or trivially confirmed and unimportant.

The sixth step is to write down the settings that produced the result: the ZAP and add-on versions, the context patterns, the scan policy and thresholds, the user identity, the spiders and techniques used, and whether a fresh session was started. Without these details a result cannot be reproduced. The seventh step is to state limitations explicitly, naming the endpoints not discovered, the areas that required authentication that failed, and the checks that were not run.

These seven steps are quick once learned and they apply equally to manual browsing, passive analysis, active scanning, automation plans, and API-driven pipelines. They turn a tool that produces many alerts into an instrument whose output you can defend. They also make remediation verifiable: after a fix, repeat the identical steps with a fresh session and confirm that the specific evidence you recorded is gone.

Keep the evidence in a protected local directory. ZAP sessions and reports can contain cookies, captured request bodies, internal URLs, and error text. Redact before sharing, and delete the artefacts during lab cleanup along with any temporary browser profile that trusts the ZAP root certificate.
## References

- [ZAP Getting Started Guide](https://www.zaproxy.org/getting-started/) — ZAP Dev Team, current. Accessed 2026-11-25.
- [ZAP Desktop User Guide](https://www.zaproxy.org/docs/desktop/) — ZAP Dev Team, current. Accessed 2026-11-25.
- [ZAP API Documentation](https://www.zaproxy.org/docs/api/) — ZAP Dev Team, current. Accessed 2026-11-25.
- [ZAP Docker Documentation](https://www.zaproxy.org/docs/docker/) — ZAP Dev Team, current. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP, current. Accessed 2026-11-25.
- [Mozilla Firefox Network Settings Documentation](https://support.mozilla.org/) — Mozilla, current. Accessed 2026-11-25.
