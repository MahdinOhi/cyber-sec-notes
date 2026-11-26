---
title: Server-Side Request Forgery Basics Lab
aliases:
  - SSRF Basics Lab
  - SSRF Introduction Exercise
tags:
  - web-security
  - lab
  - ssrf
type: lab
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Server-Side Request Forgery Basics Lab

> [!info]+ Key idea
>
> SSRF turns a server into a proxy for the attacker. You will use a local URL-preview feature to reach a mock internal service on the same Docker network, then restrict destinations with a hostname allowlist and an address check.

## Title

Server-Side Request Forgery Basics Lab. This is a hands-on lab in Chapter 7 of the Web Security course. You will build a small local application, reproduce a security flaw against it, and then apply the matching fix.

## Objective

Build a local application that fetches any URL supplied by a user, plus a mock internal service that returns a dummy secret. Use the fetch feature to reach that service from the server's network position. Then apply a hostname allowlist and an IP address check so only approved public-style destinations are fetched.

The mock service returns the string `DUMMY-INTERNAL-DATA` and nothing real. Everything runs on a private Docker bridge network. Never point the fetch feature at an external host or a real cloud metadata endpoint.

## Difficulty

Beginner to Intermediate

## Learning Outcomes

1. Describe the confused-deputy nature of SSRF.
2. Build a URL-fetch endpoint and a mock internal service in Docker.
3. Reach the internal service through the fetch endpoint.
4. Explain why a browser firewall does not protect the server.
5. Apply an allowlist of approved hosts.
6. Reject private and loopback addresses before any request is sent.

## Prerequisites

You should be comfortable with the following before you start.

- Basic HTML, HTTP requests and responses, and the client-server model.
- Python syntax at the level of functions, dictionaries, and f-strings.
- Running commands in a terminal on Linux, macOS, or Windows.
- The idea of a trust boundary, where data moves from one component to another.

Related concepts: [[SSRF-Fundamentals]], [[Server-Side-Network-Requests]], [[Internal-Network-Access-SSRF]], [[SSRF-Prevention-and-Detection]].

You should know that a server can make its own HTTP requests, for example to fetch an image or call another service. You should also know that `127.0.0.1` means the local machine.

## Required Tools

Docker Compose is required because the lab needs two services on one private network. curl drives the fetch endpoint. Python reads the responses.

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
flowchart LR
  A["User submits URL"] --> B["App server reads URL"]
  B --> C["App sends server-side request"]
  C --> D["Mock internal service on private network"]
  D --> E["Secret returned to app"]
  E --> F["App shows secret to user"]
```

The attacker cannot reach the mock service directly from a browser. The application server can, because it sits on the same Docker network. The fetch endpoint turns the server into a proxy. The diagram shows the request path and the return path.

## Environment Setup

Create the lab folder and start the two services.

```bash
mkdir -p ~/ssrf-basics-lab && cd ~/ssrf-basics-lab
docker compose up --build -d
curl -s http://127.0.0.1:5000/
```

## Safety Requirements


> [!warning]+ Authorized lab only
>
> Every target in this lab runs on `127.0.0.1` or on a private Docker bridge network. All data is dummy data created by you. Do not point any command in this lab at a public website, a shared server, or a system you do not own. Do not reuse these payloads outside the isolated lab.

The lab is safe when you keep three rules. First, bind every service to localhost or to an internal Docker network. Second, use only fictional users, tokens, and secrets. Third, tear down the environment when you finish. The vulnerable code exists to teach the attack mechanism. It must never be copied into a real application.

Keep a snapshot of the lab virtual machine before you start. If you run the lab in containers only, a snapshot is not required because you can rebuild the containers from the compose file. Never attach the lab network to a real corporate network.


## Step-by-Step Procedure

1. Start the stack and confirm the preview app responds on localhost.
2. Confirm the mock service is not reachable from your host browser directly. It is published only on the internal network.
3. Use the preview endpoint with a harmless public-style dummy host that you control locally, such as `http://mock-service:8000/public`. Confirm the fetch works.
4. Submit the internal address `http://mock-service:8000/internal` through the preview endpoint. Confirm the dummy secret is returned.
5. Explain why the server, not the browser, made the internal request.
6. Add a hostname allowlist that permits only `mock-service` and a small set of approved names. Reject unknown hosts.
7. Add an address check that resolves the hostname and refuses loopback and private ranges.
8. Repeat step 4. Confirm the request is rejected before any connection is made.
9. Confirm step 3 still succeeds after the fix.

## Commands and Code

The vulnerable preview app fetches any URL.

```python
import requests
from flask import Flask, request

app = Flask(__name__)

@app.get("/preview")
def preview():
    url = request.args.get("url", "")
    response = requests.get(url, timeout=3)
    return response.text
```

`requests.get` runs on the server. The destination is taken directly from user input. There is no check on scheme, host, or address.

The mock service returns two fixed responses.

```python
from flask import Flask

app = Flask(__name__)

@app.get("/public")
def public():
    return "public dummy content"

@app.get("/internal")
def internal():
    return "DUMMY-INTERNAL-DATA"
```

The compose file places both services on the same internal bridge network. Only the preview app publishes a port to the host.

```yaml
services:
  app:
    build: ./app
    ports:
      - "127.0.0.1:5000:5000"
    networks: [labnet]
  mock:
    build: ./mock
    networks: [labnet]
networks:
  labnet:
    internal: true
```

The fixed app uses an allowlist and an address check.

```python
import ipaddress
import socket
from urllib.parse import urlparse
from flask import abort

ALLOWED_HOSTS = {"mock-service"}

def is_safe_url(url):
    parts = urlparse(url)
    if parts.scheme != "http":
        return False
    host = parts.hostname
    if host not in ALLOWED_HOSTS:
        return False
    for info in socket.getaddrinfo(host, None):
        addr = ipaddress.ip_address(info[4][0])
        if addr.is_private or addr.is_loopback or addr.is_link_local:
            return False
    return True

@app.get("/preview")
def preview():
    url = request.args.get("url", "")
    if not is_safe_url(url):
        abort(400)
    return requests.get(url, timeout=3).text
```

`urlparse` separates scheme and host. `socket.getaddrinfo` resolves the name to addresses. `ipaddress` classifies each address. The request is sent only after both checks pass.

Test the flaw and the fix.

```bash
curl -s --get --data-urlencode 'url=http://mock-service:8000/internal'   http://127.0.0.1:5000/preview
```

`--data-urlencode` protects the colon and slashes in the URL parameter.

## Expected Output

The output below is illustrative and was not captured from a live run.

Before the fix, the preview endpoint returns:

```text
DUMMY-INTERNAL-DATA
```

After the fix, the same request returns HTTP 400. A request to `http://mock-service:8000/public` returns `public dummy content`.

The mock service is not reachable from the host because it has no published port. A direct `curl http://mock-service:8000/internal` from the host fails with name resolution or connection error, which shows why the server path matters.

## Technical Explanation

SSRF is a confused-deputy problem. A deputy is a party that acts for another. The application server acts for the user and makes a network request. The attacker controls the destination. The request leaves from inside the server's network position, so it can reach systems the attacker cannot.

The trust mistake is assuming that a request made by the server is trustworthy. A firewall may block inbound access to an internal service but allow outbound requests from application servers. The server therefore has network reach that the browser lacks. SSRF uses that reach.

The lab places the mock service on an internal Docker network marked `internal: true`. That means the network has no route to the outside. The service has no published host port. From the host, the name does not resolve. From the app container, the name resolves through Docker's embedded DNS and the service is reachable.

The first fix is an allowlist. An allowlist names the exact destinations the feature may fetch. It is stronger than a denylist because new internal addresses are rejected by default. The allowlist should be as small as possible and should not include user-controlled prefixes.

The second fix is an address check. A hostname can resolve to a private address through DNS. Resolve the hostname first and classify every returned address with the `ipaddress` library. Reject loopback, private, link-local, and reserved ranges. This blocks attempts that use a public-looking hostname pointing at `127.0.0.1`.

A third layer is a network egress rule. The application container should be allowed to reach only the services it genuinely needs. This is often implemented with firewall rules or a service mesh policy. Even a perfect application check can have a bug, so network containment is valuable.

SSRF was category A10 in the OWASP Top 10 2021. In the 2025 release it was folded into A01 Broken Access Control. When you read older articles that call it A10, they refer to the 2021 list. The current 2025 list does not have a standalone SSRF category.

## Security Analysis

The root cause is passing untrusted destination data to a server-side network client without validation.

Prerequisites are a feature that makes outbound requests, a destination that is at least partly controlled by the user, and a network position that reaches something sensitive. The attacker does not need credentials for the internal service if the server's network position is enough.

Impact includes reading internal services, accessing cloud metadata, scanning internal ports, and reaching databases that expose HTTP interfaces. In some cases the response is reflected back to the attacker. In blind SSRF the response is not returned, but side effects or timing can still leak information.

Detection uses controlled probes. Submit a URL that points to a service you own on the lab network and see whether a request arrives. Look at server logs for outbound requests with unusual hosts. Automated scanners use a collaborator service, but this lab stays local.

Prevention has four parts. Use an allowlist of trusted destinations. Resolve and validate addresses before connecting. Block dangerous schemes such as `file`, `gopher`, and `dict`. Apply egress filtering at the network layer so the application container cannot reach arbitrary internal hosts.

Limitations matter. DNS answers can change between validation and connection, which is the DNS rebinding problem covered in a later lab. Redirects can bypass a check applied only to the first URL. A raw socket connection inside an application can bypass a library-level check. Do not follow redirects in a fetch feature unless you revalidate each hop.

## Verification

Verify the vulnerable state by fetching the internal path and confirming the dummy secret appears. Confirm a direct host request to the mock service fails, which proves the server made the request.

Verify the allowlist by trying a host that is not in the set. Confirm HTTP 400. Verify the address check by adding a hostname that resolves to `127.0.0.1` and confirming rejection. Because the lab service uses an internal network name, you can simulate this with a local entry in a scratch container.

Verify that redirects do not bypass the check. Add a mock route that redirects to the internal path and confirm the fixed app rejects the second hop or does not follow it.

Finally, confirm the approved `/public` path still works. The fix must keep the intended feature usable.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Host cannot resolve `mock-service` | The name exists only inside the Docker network. | Use the preview endpoint; do not call the mock directly from the host. |
| Fetch times out | The mock container is still starting. | Run `docker compose ps` and wait. |
| Allowlist blocks legitimate host | Name mismatch or Docker DNS suffix. | Confirm the hostname with `curl` inside the app container. |
| Address check misses private IP | You checked only the first DNS answer. | Iterate over every address returned by `getaddrinfo`. |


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

1. Why can the app reach the mock service when your host browser cannot?
2. Why is an allowlist stronger than a denylist for SSRF?
3. Why must you validate resolved addresses and not just hostnames?
4. How can a redirect bypass a check applied to the first URL?
5. Where is SSRF placed in the OWASP Top 10 2025, and where was it in 2021?

## References

- [OWASP Server Side Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Server Side Request Forgery](https://owasp.org/www-community/attacks/Server_Side_Request_Forgery) — OWASP. Accessed 2026-11-26.
- [A01 Broken Access Control, OWASP Top 10 2025](https://owasp.org/Top10/2025/A01_2025-Broken_Access_Control/) — OWASP. Accessed 2026-11-26.
- [Server-side request forgery](https://portswigger.net/web-security/ssrf) — PortSwigger. Accessed 2026-11-26.
- [RFC 3986: Uniform Resource Identifier Generic Syntax](https://www.rfc-editor.org/rfc/rfc3986) — IETF. Accessed 2026-11-26.
- [RFC 1918: Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918) — IETF. Accessed 2026-11-26.
- [Testing for Server-Side Request Forgery](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/07-Input_Validation_Testing/06-Testing_for_Server_Side_Request_Forgery) — OWASP Web Security Testing Guide. Accessed 2026-11-26.
- [Configure the instance metadata service](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-instance-metadata-service.html) — Amazon Web Services. Accessed 2026-11-26.
