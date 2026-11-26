---
title: URL Validation and Parsing Lab
aliases:
  - URL Validation Lab
  - SSRF URL Parsing Exercise
tags:
  - web-security
  - lab
  - ssrf
type: lab
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# URL Validation and Parsing Lab

> [!info]+ Key idea
>
> Different URL parsers can disagree about the host. You will use confusing URL forms against a local fetch service, then enforce a canonical parse with an explicit scheme and host allowlist.

## Title

URL Validation and Parsing Lab. This is a hands-on lab in Chapter 7 of the Web Security course. You will build a small local application, reproduce a security flaw against it, and then apply the matching fix.

## Objective

Test a local URL-fetch endpoint with tricky URLs such as userinfo tricks, mixed case hosts, alternate encodings, and backslashes. Record which parser sees which host. Then require a canonical form with an exact scheme, an exact host, no userinfo, and no credentials before the server makes any request.

All hosts are dummy names inside the lab network. Do not use these URL tricks against any real service.

## Difficulty

Advanced

## Learning Outcomes

1. Explain what the authority and userinfo parts of a URL are.
2. Show how two parsers can extract different hosts from one string.
3. Reject URLs that contain userinfo or credentials.
4. Normalise hostnames to lowercase and strip trailing dots.
5. Block uncommon schemes before any network call.
6. Explain parser-differential bypasses and how to avoid them.

## Prerequisites

You should be comfortable with the following before you start.

- Basic HTML, HTTP requests and responses, and the client-server model.
- Python syntax at the level of functions, dictionaries, and f-strings.
- Running commands in a terminal on Linux, macOS, or Windows.
- The idea of a trust boundary, where data moves from one component to another.

Related concepts: [[URL-Parsing-SSRF]], [[IP-Address-Validation]], [[SSRF-Fundamentals]], [[SSRF-Prevention-and-Detection]].

You should know that a URL has parts: scheme, host, port, path, and query. The lab prints those parts so you can see them.

## Required Tools

Use Python with both `urllib.parse` and the `requests` library. Comparing their view of the same URL is the point of the lab.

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
  A["Untrusted URL string"] --> B["Client library parse"]
  A --> C["Validation parse"]
  B --> D["Requests sent to host B"]
  C --> E["Allowlist checks host C"]
  E --> F{"Hosts identical"}
  F -->|No| G["Reject before connection"]
  F -->|Yes| H["Allow request"]
```

The server makes two decisions from the same string. If the library and the validator disagree, the allowlist checks one host while the connection goes to another. The fix removes the disagreement by reusing the parsed result for the actual request.

## Environment Setup

Create the lab folder with the fetch app and the same mock service.

```bash
mkdir -p ~/ssrf-url-lab && cd ~/ssrf-url-lab
docker compose up --build -d
curl -s http://127.0.0.1:5000/parse?url=http://mock-service:8000/public
```

## Safety Requirements


> [!warning]+ Authorized lab only
>
> Every target in this lab runs on `127.0.0.1` or on a private Docker bridge network. All data is dummy data created by you. Do not point any command in this lab at a public website, a shared server, or a system you do not own. Do not reuse these payloads outside the isolated lab.

The lab is safe when you keep three rules. First, bind every service to localhost or to an internal Docker network. Second, use only fictional users, tokens, and secrets. Third, tear down the environment when you finish. The vulnerable code exists to teach the attack mechanism. It must never be copied into a real application.

Keep a snapshot of the lab virtual machine before you start. If you run the lab in containers only, a snapshot is not required because you can rebuild the containers from the compose file. Never attach the lab network to a real corporate network.


## Step-by-Step Procedure

1. Start the stack and use `/parse` to print how Python splits a normal URL.
2. Submit a URL with userinfo such as `http://mock-service@evil-dummy:8000/`. Record the host each parser reports.
3. Submit a URL with a trailing dot in the host. Record whether it matches the allowlist.
4. Submit a URL with a backslash in place of a slash. Record the two interpretations.
5. Submit a URL with an uncommon scheme such as `file:///etc/hostname`. Confirm the vulnerable fetcher attempts a non-HTTP scheme.
6. Add a canonical parse step. Reject any URL with userinfo, require `http`, lowercase the host, remove a trailing dot, and build the outbound request from the parsed host rather than the raw string.
7. Repeat steps 2 to 5 and confirm each is rejected.
8. Confirm the normal URL still works.
9. Explain in your notes why reusing the parsed value matters more than the check itself.

## Commands and Code

The vulnerable fetcher passes the raw string to the HTTP library.

```python
import requests
from flask import Flask, request

app = Flask(__name__)

@app.get("/fetch")
def fetch():
    url = request.args.get("url", "")
    return requests.get(url, timeout=3).text

@app.get("/parse")
def parse():
    from urllib.parse import urlsplit
    url = request.args.get("url", "")
    parts = urlsplit(url)
    return {"scheme": parts.scheme, "hostname": parts.hostname,
            "username": parts.username, "path": parts.path}
```

The debug route shows what `urlsplit` believes. The fetch route uses a different parser inside `requests`. Differences between them are the bug.

The fixed fetcher builds a clean URL from validated parts.

```python
from urllib.parse import urlsplit, urlunsplit
from flask import abort

ALLOWED = {"mock-service"}

def canonical(url):
    parts = urlsplit(url)
    if parts.scheme != "http":
        return None
    if parts.username is not None or parts.password is not None:
        return None
    host = parts.hostname
    if not host:
        return None
    host = host.rstrip(".").lower()
    if host not in ALLOWED:
        return None
    netloc = host
    if parts.port:
        netloc += ":" + str(parts.port)
    return urlunsplit(("http", netloc, parts.path, parts.query, ""))

@app.get("/fetch")
def fetch():
    clean = canonical(request.args.get("url", ""))
    if clean is None:
        abort(400)
    return requests.get(clean, timeout=3).text
```

`urlsplit` exposes `username` and `hostname` separately. The check rejects credentials. `rstrip(".")` removes a trailing dot that some resolvers ignore. `urlunsplit` rebuilds the URL so the library receives exactly the string that was validated.

A useful comparison command:

```bash
curl -s --get --data-urlencode 'url=http://mock-service@evil-dummy:8000/'   http://127.0.0.1:5000/parse
```

The returned JSON shows the host as `evil-dummy`, while some HTTP clients treat `mock-service` as the destination because of the userinfo. This is the parser-differential effect.

## Expected Output

The output below is illustrative and was not captured from a live run.

Normal URL parse result:

```json
{"scheme": "http", "hostname": "mock-service", "username": null, "path": "/public"}
```

Userinfo URL parse result:

```json
{"scheme": "http", "hostname": "evil-dummy", "username": "mock-service", "path": "/"}
```

After the fix, the userinfo URL returns HTTP 400. The trailing dot URL is normalised to `mock-service` and succeeds if that host is allowed. The `file` scheme returns HTTP 400. The normal URL still returns `public dummy content`.

## Technical Explanation

A URL is more complex than it looks. The authority component can contain userinfo before an at sign, a host, and a port. Some parsers treat everything before the last at sign as userinfo. Others stop at the first at sign. When a validator and a network client use different rules, the host that was checked may differ from the host that is contacted.

Backslashes are another source of disagreement. Some clients treat a backslash as a slash, while a strict parser treats it as part of the path. An address such as `http://allowed\@internal` can be read differently by two libraries. Percent encoding adds another layer because decoding can happen before or after parsing.

The safest pattern is to parse once, validate the parsed fields, and rebuild the request from those fields. Never pass the original user string to the network client after validation. This removes the gap between check and use.

Scheme validation must be an exact comparison against an allowlist of schemes. HTTP and HTTPS are usually the only valid schemes for a fetch feature. A denylist that merely excludes `file` and `gopher` misses less common schemes that libraries support.

Host normalisation should lowercase the name and remove a trailing dot. DNS names are case-insensitive. A trailing dot means the absolute root and is treated as equivalent by many resolvers but as a different string by simple equality checks. Reject userinfo entirely because a fetch feature rarely needs credentials embedded in a URL.

Address validation from the previous lab still applies. A parsed hostname may resolve to a private address. Check both the string form and the resolved addresses. Apply checks again after every redirect, or disable redirects.

OWASP recommends avoiding server-side fetch features where possible. When they are required, an allowlist of destinations with no user-controlled host is the strongest design. A proxy that resolves and connects on behalf of the application can centralise these checks.

One more practical rule is useful. Never build the outbound URL by string concatenation after validation. Concatenation can reintroduce an at sign or a slash that the parser did not see. Always serialise the validated parts back into a URL with a standard library function. Then log that exact serialised value so operators can compare the decision with the connection. This log line is often the fastest way to diagnose a bypass report, because it shows whether the check and the request used the same string.

## Security Analysis

The root cause is a mismatch between the parser used for validation and the parser used for the request.

Prerequisites are a URL passed from user input and a library that interprets it more loosely than the validator.

Impact includes reaching an internal host that was not approved, bypassing an allowlist, and using non-HTTP schemes to read local files or call other protocols.

Detection involves sending a set of known tricky URL forms and comparing the host reported by each parser in your stack. Log the final address that the network layer connected to. A difference is a defect.

Prevention has four parts. Parse once and reuse the parsed fields. Reject userinfo, uncommon schemes, and malformed hosts. Normalise case and trailing dots. Validate resolved addresses and revalidate redirects.

Limitations include library updates that change parsing behaviour. Pin dependency versions and retest after upgrades. Internationalised domain names can introduce Unicode characters that normalise to ASCII, so apply Internationalised Domain Name processing before comparison. A well-formed URL can still point to a private address, which is why string checks alone are insufficient.

## Verification

Compare the `/parse` output with the address reached by the vulnerable fetcher for each tricky URL. Record the differences as evidence.

After the fix, confirm every tricky URL returns HTTP 400 or is normalised to the exact allowed host. Confirm the final request uses the rebuilt URL by logging it inside the container.

Confirm the address check still rejects a hostname that resolves to loopback. Confirm redirects are disabled or revalidated. Confirm the normal URL still works.

Finally, pin the library versions in your notes. Repository-level validation cannot prove behaviour you did not test in your own environment, so record the exact versions you used.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `username` is null when you expected a value | The URL uses an encoding your parser decodes later. | Decode consistently before parsing and compare raw forms. |
| Trailing dot host rejected | Normalisation runs after the allowlist check. | Normalise before comparison. |
| `file` scheme still reads a file | Validation happens in a different route from the fetch. | Centralise validation in one shared function. |
| Redirect reaches internal host | Only the first URL was checked. | Disable redirects or revalidate each hop. |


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

1. What is userinfo in a URL and why should a fetch feature reject it?
2. How can two parsers disagree about the host of one string?
3. Why do you rebuild the URL after validation instead of reusing the input?
4. Why must a trailing dot be removed before an allowlist comparison?
5. Why are string checks insufficient without resolved address checks?

## References

- [OWASP Server Side Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Server Side Request Forgery](https://owasp.org/www-community/attacks/Server_Side_Request_Forgery) — OWASP. Accessed 2026-11-26.
- [A01 Broken Access Control, OWASP Top 10 2025](https://owasp.org/Top10/2025/A01_2025-Broken_Access_Control/) — OWASP. Accessed 2026-11-26.
- [Server-side request forgery](https://portswigger.net/web-security/ssrf) — PortSwigger. Accessed 2026-11-26.
- [RFC 3986: Uniform Resource Identifier Generic Syntax](https://www.rfc-editor.org/rfc/rfc3986) — IETF. Accessed 2026-11-26.
- [RFC 1918: Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918) — IETF. Accessed 2026-11-26.
- [Testing for Server-Side Request Forgery](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/07-Input_Validation_Testing/06-Testing_for_Server_Side_Request_Forgery) — OWASP Web Security Testing Guide. Accessed 2026-11-26.
- [Configure the instance metadata service](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-instance-metadata-service.html) — Amazon Web Services. Accessed 2026-11-26.
