---
title: Origin and Fetch Metadata Validation Lab
aliases:
  - Origin Validation Lab
  - Fetch Metadata Lab
tags:
  - web-security
  - lab
  - csrf
type: lab
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Origin and Fetch Metadata Validation Lab

> [!info]+ Key idea
>
> Browsers add headers that describe where a request came from. You will validate the `Origin` and `Sec-Fetch-Site` headers on a local state-changing endpoint, watch a forged request fail, and handle missing headers safely.

## Title

Origin and Fetch Metadata Validation Lab. This is a hands-on lab in Chapter 7 of the Web Security course. You will build a small local application, reproduce a security flaw against it, and then apply the matching fix.

## Objective

Build a local endpoint that records the `Origin`, `Referer`, and `Sec-Fetch-Site` headers for requests from the same site and from a hostile page. Add server-side validation that accepts only same-site requests with a valid origin. Test missing and spoofed headers and confirm the server fails closed.

Use the dummy action `update-profile` and the local hosts `127.0.0.1` on two ports. Do not trust a header that your own curl can set; discuss why that matters in your notes.

## Difficulty

Intermediate

## Learning Outcomes

1. Read the `Origin` header and explain when browsers send it.
2. Read `Sec-Fetch-Site` and map its values to request types.
3. Compare same-site and cross-site request headers in the lab.
4. Implement allowlist validation that rejects unknown origins.
5. Explain why `Referer` is a weaker signal than `Origin`.
6. Combine header checks with tokens for defence in depth.

## Prerequisites

You should be comfortable with the following before you start.

- Basic HTML, HTTP requests and responses, and the client-server model.
- Python syntax at the level of functions, dictionaries, and f-strings.
- Running commands in a terminal on Linux, macOS, or Windows.
- The idea of a trust boundary, where data moves from one component to another.

Related concepts: [[Origin-and-Referer-Validation]], [[CSRF-Fundamentals]], [[API-CSRF-Risks]].

You should know that request headers are name and value pairs sent before the body. Some are added by the browser and some are set by the application.

## Required Tools

Use curl to send crafted headers and the browser to generate real ones. Developer tools show exactly which headers the browser added.

| Tool | Purpose in this lab |
|---|---|
| Docker Engine 27.x | Runs the isolated vulnerable application and helper services on a private bridge network. |
| `curl` 8.x | Sends hand-built HTTP requests and shows raw headers and bodies. |
| Python 3.12 with `requests` 2.32 | Drives the application and checks responses in scripts. |
| Burp Suite Community 2025.x or OWASP ZAP 2.16 | Intercepts and replays requests through a local proxy. |
| Chromium or Firefox (current stable) | Runs the browser side of the lab and exposes developer tools. |
| A text editor | Lets you read and change the lab source files. |

Install every tool inside the lab host or a dedicated virtual machine. Do not install test tooling on a production host.

## Software Versions

| Component | Version used in this lab | Notes |
|---|---|---|
| Docker Engine | 27.x | Confirmed with `docker version --format '{{.Server.Version}}'`. |
| Docker Compose | v2.29.x | Plugin form `docker compose version`. |
| Python | 3.12.x | Confirmed with `python3 --version`. |
| `requests` | 2.32.x | Confirmed with `python3 -c "import requests; print(requests.__version__)"`. |
| curl | 8.x | Confirmed with `curl --version`. |
| Base image | `python:3.12-slim` | Pinned by digest in a real lab; a tag is fine for this local exercise. |

Version numbers are the ones this lab was written against. Newer compatible versions usually work. Record the exact versions you run in your lab report.

## Lab Architecture

```mermaid
flowchart TD
  A["State-changing request arrives"] --> B["Read Origin header"]
  B --> C["Read Sec-Fetch-Site header"]
  C --> D{"Origin in allowlist"}
  D -->|No| E["Reject 403"]
  D -->|Yes| F{"Fetch site same-origin"}
  F -->|No| E
  F -->|Yes| G["Accept request"]
```

Both headers must agree before the action proceeds. A single header can be missing or manipulated in some contexts, so the server checks two signals and rejects when either is wrong.

## Environment Setup

Create the two-site folder and start the stack.

```bash
mkdir -p ~/origin-lab/app ~/origin-lab/hostile && cd ~/origin-lab
docker compose up --build -d
curl -s http://127.0.0.1:5000/headers
```

## Safety Requirements


> [!warning]+ Authorized lab only
>
> Every target in this lab runs on `127.0.0.1` or on a private Docker bridge network. All data is dummy data created by you. Do not point any command in this lab at a public website, a shared server, or a system you do not own. Do not reuse these payloads outside the isolated lab.

The lab is safe when you keep three rules. First, bind every service to localhost or to an internal Docker network. Second, use only fictional users, tokens, and secrets. Third, tear down the environment when you finish. The vulnerable code exists to teach the attack mechanism. It must never be copied into a real application.

Keep a snapshot of the lab virtual machine before you start. If you run the lab in containers only, a snapshot is not required because you can rebuild the containers from the compose file. Never attach the lab network to a real corporate network.


## Step-by-Step Procedure

1. Start both services and open the app page in the browser. Submit its own form and observe the request headers in developer tools.
2. Request `/headers` with curl and record the headers you see when none are added.
3. Open the hostile page and submit its form. Record `Origin` and `Sec-Fetch-Site` for the forged request.
4. Send a curl request with a manually added `Origin` header that matches the app. Note that curl can set this header, which shows why a token is still required.
5. Add allowlist validation to the app. Accept only `Origin` equal to the app origin and `Sec-Fetch-Site` of `same-origin` or `same-site`.
6. Resubmit the hostile form. Confirm HTTP 403.
7. Submit a request with no headers. Confirm the server rejects it rather than accepting it.
8. Submit the legitimate form. Confirm success.
9. Keep a token in place as well and confirm both controls can coexist.

## Commands and Code

The vulnerable route accepts every request.

```python
@app.post("/update-profile")
def update_profile():
    return "profile updated"
```

The fixed route inspects browser-supplied headers.

```python
from flask import Flask, request, abort, make_response

app = Flask(__name__)
ALLOWED_ORIGIN = "http://127.0.0.1:5000"

@app.post("/update-profile")
def update_profile():
    origin = request.headers.get("Origin")
    fetch_site = request.headers.get("Sec-Fetch-Site")
    if origin != ALLOWED_ORIGIN:
        abort(403)
    if fetch_site not in ("same-origin", "same-site"):
        abort(403)
    return "profile updated"

@app.get("/headers")
def headers():
    return "\n".join(
        f"{k}: {v}" for k, v in request.headers.items()
    )
```

`Origin` includes scheme, host, and port. `Sec-Fetch-Site` reports the relationship between the initiator and the target. Values include `same-origin`, `same-site`, `cross-site`, and `none`. A browser adds these headers; a script cannot set them.

The hostile page uses a normal form.

```html
<!doctype html><html><body>
  <form id="f" method="post" action="http://127.0.0.1:5000/update-profile">
    <input type="hidden" name="display" value="lab-user">
  </form>
  <script>document.getElementById("f").submit();</script>
</body></html>
```

Test with curl, including a crafted origin.

```bash
curl -i -X POST http://127.0.0.1:5000/update-profile   -H 'Origin: http://127.0.0.1:5001'

curl -i -X POST http://127.0.0.1:5000/update-profile   -H 'Origin: http://127.0.0.1:5000'   -H 'Sec-Fetch-Site: same-origin'
```

The first request must fail. The second may pass header validation, which is exactly why a CSRF token is still required. A non-browser client can set any header it likes.

## Expected Output

The output below is illustrative and was not captured from a live run.

A legitimate browser form produces headers like:

```http
Origin: http://127.0.0.1:5000
Sec-Fetch-Site: same-origin
```

A hostile form on port 5001 produces:

```http
Origin: http://127.0.0.1:5001
Sec-Fetch-Site: cross-site
```

After the fix, the hostile request returns HTTP 403. A request with no `Origin` returns 403. A legitimate request returns `profile updated`. A curl request with a hand-set matching origin passes the header check, demonstrating that this control is not sufficient alone.

## Technical Explanation

`Origin` is added by browsers for cross-origin requests and for same-origin POST requests. It contains only scheme, host, and port, with no path or query. Its compact form makes it easier to validate than `Referer`, which includes a full URL and may be stripped by privacy settings.

`Sec-Fetch-Site` is part of Fetch Metadata. The browser derives it from the relationship between the initiator origin and the target origin. A script cannot override it. That makes it a strong signal for server-side CSRF decisions. Related headers include `Sec-Fetch-Mode`, `Sec-Fetch-Dest`, and `Sec-Fetch-User`. Together they describe the context of a request.

Validation must fail closed. If a header is missing, the server should reject the request or fall back to another strong control such as a token. Accepting a missing header because it might be an older browser creates a gap. Applications that support non-browser clients often use separate authentication for those clients instead of weakening browser checks.

`Referer` was the original header used for this purpose. It is weaker because it can be removed by referrer policy, proxies, or privacy features. It also leaks path information. `Origin` and Fetch Metadata are preferred.

Header checks are a useful second layer. They do not replace tokens because a non-browser client can set headers directly. They also do not help when a same-site attacker exists, such as a compromised subdomain or a content injection on the same site. Tokens remain the primary control.

A subtlety is worth stating clearly. A browser page cannot set `Origin` or Fetch Metadata headers through `fetch` or a form, because the browser owns them. A command-line tool such as curl can set any header. That difference is why the same request can be rejected in a browser and accepted by curl. In a threat model where the attacker controls only a browser page, header checks are strong. In a threat model that includes a direct client, they are not a secret and add no protection. Build for the browser threat but keep tokens so a header-only flaw cannot be exploited.

The allowlist must be exact. A check that accepts any origin ending in a trusted domain string can be bypassed when an attacker controls a domain that merely contains that string. Compare whole values. Where an application serves several front ends, keep an explicit list of complete origins and reject everything else. Log the rejected value so misconfiguration is visible.

For APIs, Cross-Origin Resource Sharing (CORS) is not a CSRF defence. CORS controls reading responses. A simple request such as a form POST can be sent cross-origin without a successful preflight. Origin validation and tokens are still required.

## Security Analysis

The root cause addressed is accepting requests without confirming that the browser generated them from the expected site.

Prerequisites for this control are browser-generated headers and a server that validates them strictly. The attacker cannot change these headers from a browser page.

Impact of a correct check is strong against classic browser-based CSRF. It is weak against a direct HTTP client, which is why tokens are needed.

Detection involves logging the headers of suspicious requests and looking for cross-site origin values on state-changing endpoints. Alerting on a mismatch can reveal attempted CSRF or misconfigured front ends.

Prevention guidance has four parts. Validate `Origin` against an exact allowlist. Validate `Sec-Fetch-Site` where available. Fail closed when headers are missing. Keep CSRF tokens on state-changing routes.

Limitations include non-browser clients, same-site attackers, and reverse proxies that strip headers. A proxy must preserve `Origin` and Fetch Metadata headers, or the application must use another control. `Referer` should not be the only signal. An allowlist with a wildcard suffix is dangerous because it may accept attacker-controlled subdomains.

Another limitation is partial browser coverage for some Fetch Metadata headers. Older browsers may omit `Sec-Fetch-Site` entirely. An application that requires the header will reject those clients. Decide whether that is acceptable, and document the fallback. A common design accepts the request when a valid CSRF token is present even if the header is missing. That keeps compatibility without weakening the secret-based control.

## Verification

Record the actual headers from a legitimate browser form and a hostile form. Confirm they differ in both `Origin` and `Sec-Fetch-Site`. This is the core evidence for the lab.

After the fix, confirm the hostile form returns 403. Confirm a request with no headers returns 403. Confirm a request with a hand-set matching origin passes the header check. That result is intentional and shows the limit of the control.

Confirm the legitimate form still works. If you also kept a token, confirm a request with correct headers but a wrong token is still rejected. That proves the two layers are independent.

Check your server logs for the recorded header values and keep them as evidence with the illustrative label.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Legitimate form returns 403 | Origin includes a different port or scheme. | Match the exact `scheme://host:port` string. |
| `Sec-Fetch-Site` missing | Client is curl or an older browser. | Fail closed or fall back to a token check. |
| Header lost behind proxy | Proxy strips unknown headers. | Configure the proxy to forward Origin and Sec-Fetch headers. |
| Spoofed origin passes | You relied on headers alone. | Add a per-session CSRF token. |


| Symptom | Likely cause | Fix |
|---|---|---|
| `curl: (7) Failed to connect` | The container is still starting or the port is not published. | Run `docker compose ps` and wait until the service shows `Up`. |
| Port already in use | Another process holds the host port. | Change the host port in the compose file or stop the conflicting process. |
| Empty response body | The route does not match the path or method. | Check the route table in the source and the `-X` method in your request. |
| Browser shows cached content | The browser cached an earlier response. | Hard reload with `Ctrl+F5` or clear site data in developer tools. |
| Script raises `ModuleNotFoundError` | A Python package is missing. | Install it inside the lab virtual environment with `pip install`. |

## Cleanup

Cleanup removes the containers, network, and files you created. Run it from the lab folder.

```bash
docker compose down --volumes --remove-orphans
docker network prune -f
rm -rf ./lab-artifacts
```

The `down` command with `--volumes` removes the named volumes that held dummy data. `--remove-orphans` removes containers from an older compose project with the same name. `network prune` removes unused bridge networks; run it only on a lab host. The `rm` command deletes local scratch output. Check with `docker ps -a` and `docker network ls` that no lab resource remains.

## Review Questions

1. Which information does `Origin` contain and which does it omit?
2. Why is `Sec-Fetch-Site` harder for a page script to forge than `Origin`?
3. Why is `Referer` considered a weaker signal?
4. Why does a matching `Origin` from curl not prove the request was legitimate?
5. How do header checks and CSRF tokens complement each other?

## References

- [OWASP Cross-Site Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Cross-Site Request Forgery](https://owasp.org/www-community/attacks/csrf) — OWASP. Accessed 2026-11-26.
- [SameSite cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie/SameSite) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [Cross-site request forgery](https://portswigger.net/web-security/csrf) — PortSwigger. Accessed 2026-11-26.
- [CSRF protection](https://flask-wtf.readthedocs.io/en/stable/csrf.html) — Flask-WTF documentation. Accessed 2026-11-26.
- [Sec-Fetch-Site header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Sec-Fetch-Site) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [Cookies: HTTP State Management Mechanism](https://datatracker.ietf.org/doc/draft-ietf-httpbis-rfc6265bis/) — IETF HTTP Working Group. Accessed 2026-11-26.
- [Django CSRF protection](https://docs.djangoproject.com/en/5.1/ref/csrf/) — Django Software Foundation. Accessed 2026-11-26.
