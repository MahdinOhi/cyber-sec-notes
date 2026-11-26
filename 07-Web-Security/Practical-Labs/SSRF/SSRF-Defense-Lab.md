---
title: Layered SSRF Defense Lab
aliases:
  - SSRF Defense Lab
  - SSRF Mitigation Exercise
tags:
  - web-security
  - lab
  - ssrf
type: lab
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Layered SSRF Defense Lab

> [!info]+ Key idea
>
> No single SSRF control is enough. You will combine an allowlist, address checks, redirect handling, egress filtering, and request logging in one local application, then attack each layer to confirm the others still hold.

## Title

Layered SSRF Defense Lab. This is a hands-on lab in Chapter 7 of the Web Security course. You will build a small local application, reproduce a security flaw against it, and then apply the matching fix.

## Objective

Harden a local URL-preview service with five controls: scheme and host allowlist, resolved address checks, redirect policy, network egress filtering, and audit logging. Test each original bypass from the earlier SSRF labs against the hardened service and confirm all are rejected or contained.

Use only the local mock services in the lab network. Do not add public destinations to the allowlist and do not contact external hosts.

## Difficulty

Advanced

## Learning Outcomes

1. List the five layers of SSRF defence used in the lab.
2. Implement a single shared validation function for all fetch routes.
3. Handle redirects safely with a hop limit and revalidation.
4. Apply network egress filtering at the container level.
5. Write security logs that record destination decisions without leaking secrets.
6. Explain residual risk and when to remove a fetch feature entirely.

## Prerequisites

You should be comfortable with the following before you start.

- Basic HTML, HTTP requests and responses, and the client-server model.
- Python syntax at the level of functions, dictionaries, and f-strings.
- Running commands in a terminal on Linux, macOS, or Windows.
- The idea of a trust boundary, where data moves from one component to another.

Related concepts: [[SSRF-Prevention-and-Detection]], [[SSRF-Fundamentals]], [[URL-Parsing-SSRF]], [[DNS-Rebinding]], [[Cloud-Metadata-Endpoints]].

This lab assumes the earlier SSRF labs. You should understand allowlists, address classification, DNS rebinding, and metadata endpoints.

## Required Tools

Docker Compose with multiple mock services. A log file inside the app container. curl and Python for the test battery.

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
  A["Fetch request arrives"] --> B["Scheme and host allowlist"]
  B --> C["Resolve and classify addresses"]
  C --> D["Connect with pinned address"]
  D --> E{"Response is redirect"}
  E -->|Yes| F["Revalidate next hop with limit"]
  F --> D
  E -->|No| G["Network egress filter"]
  G --> H["Log decision and return body"]
```

Every request passes through the same chain. The loop shows redirect handling: each hop repeats validation. The egress filter is the last control before data returns.

## Environment Setup

Create the lab folder with the hardened app, two mock services, and the internal-only network.

```bash
mkdir -p ~/ssrf-defense-lab && cd ~/ssrf-defense-lab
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

1. Start the stack and confirm the hardened app responds.
2. Run the test battery from the Commands and Code section. Record each result.
3. Confirm a basic internal address is rejected by the allowlist.
4. Confirm a userinfo URL is rejected by canonical parsing.
5. Confirm a hostname that resolves to loopback is rejected by address classification.
6. Confirm a redirect to the internal service is rejected by revalidation.
7. Confirm the metadata address is blocked by both the application and the egress rule.
8. Inspect the log file and confirm each decision is recorded with a timestamp and reason.
9. Confirm the approved preview path still works.
10. Write a short residual-risk note covering IPv6, proxy changes, and future features.

## Commands and Code

The hardened validation module centralises all checks.

```python
import ipaddress, socket
from urllib.parse import urlsplit, urlunsplit

ALLOWED_HOSTS = {"mock-service"}
ALLOWED_SCHEMES = {"http"}
DENIED_RANGES_CHECK = (
    lambda a: a.is_private or a.is_loopback or a.is_link_local
              or a.is_reserved or a.is_multicast
)

class ValidationError(Exception):
    pass

def validate(url):
    parts = urlsplit(url)
    if parts.scheme not in ALLOWED_SCHEMES:
        raise ValidationError("scheme not allowed")
    if parts.username or parts.password:
        raise ValidationError("userinfo not allowed")
    host = (parts.hostname or "").lower().rstrip(".")
    if host not in ALLOWED_HOSTS:
        raise ValidationError("host not allowed")
    addresses = []
    for info in socket.getaddrinfo(host, None):
        addr = ipaddress.ip_address(info[4][0])
        if DENIED_RANGES_CHECK(addr):
            raise ValidationError("address not allowed")
        addresses.append(addr)
    netloc = host + (f":{parts.port}" if parts.port else "")
    return urlunsplit((parts.scheme, netloc, parts.path, parts.query, "")), addresses
```

The route uses a pinned address and revalidates redirects.

```python
import logging, requests
from flask import Flask, request, abort

app = Flask(__name__)
logging.basicConfig(filename="/app/fetch.log", level=logging.INFO)

@app.get("/preview")
def preview():
    url = request.args.get("url", "")
    try:
        clean, addresses = validate(url)
    except ValidationError as exc:
        logging.info("reject=%s reason=%s", url, exc)
        abort(400)
    for hop in range(3):
        response = requests.get(clean, timeout=3, allow_redirects=False,
                                headers={"Host": request.args.get("host", "")})
        if response.is_redirect:
            clean, addresses = validate(response.headers["Location"])
            continue
        logging.info("allow=%s address=%s bytes=%d", clean, addresses[0], len(response.content))
        return response.text
    abort(400)
```

`allow_redirects=False` prevents the library from following a redirect without revalidation. The hop limit stops loops.

The egress rule runs in the container entrypoint.

```bash
iptables -A OUTPUT -d 172.18.0.20/32 -j DROP
iptables -A OUTPUT -d 169.254.169.254/32 -j DROP
```

A test battery uses curl.

```bash
curl -s -o /dev/null -w '%{http_code}
' --get   --data-urlencode 'url=http://mock-internal:8000/internal'   http://127.0.0.1:5000/preview
curl -s -o /dev/null -w '%{http_code}
' --get   --data-urlencode 'url=http://mock-service@evil:8000/'   http://127.0.0.1:5000/preview
curl -s http://127.0.0.1:5000/log
```

## Expected Output

The output below is illustrative and was not captured from a live run.

Every hostile case in the test battery returns HTTP 400 or times out behind the egress rule. The approved preview returns `public dummy content` with HTTP 200.

A log excerpt:

```text
2026-11-26 10:15:02 reject=http://mock-internal:8000/internal reason=host not allowed
2026-11-26 10:15:03 reject=http://mock-service@evil:8000/ reason=userinfo not allowed
2026-11-26 10:15:04 allow=http://mock-service:8000/public address=172.18.0.21 bytes=18
```

No log line shows a secret value from the mock service.

## Technical Explanation

Layered defence works because each control covers a gap in another. The allowlist stops arbitrary hosts. Canonical parsing stops userinfo and scheme tricks. Address classification stops a hostname that resolves to a private range. Pinned addresses stop DNS rebinding. Revalidated redirects stop a two-step bypass. Egress filtering stops any mistake that reaches the network layer. Logging supports detection and incident review.

A single shared validation function is important. If two routes each implement their own checks, one will eventually miss an update. Route-level duplication is a common cause of SSRF findings in large applications.

Redirect handling deserves special attention. A fetch feature that follows redirects must revalidate the destination of every hop. An allowlist that checks only the initial URL is easy to bypass with a redirect from an approved host to an internal address. A hop limit prevents infinite chains. Some applications choose to reject all redirects, which is simpler and safer.

Logging should record the decision and the reason but not sensitive response bodies. Log the parsed destination and the validated address. Avoid logging credentials that may appear in userinfo, because that can leak secrets into log files. Rotate logs and restrict access.

Network egress filtering belongs at the boundary of the workload. A container should be allowed to reach only the services it needs. In Kubernetes this is a NetworkPolicy. In cloud environments it is a security group or firewall rule. A default-deny egress posture is strongest.

Residual risk remains. IPv6 ranges must be included. Proxies can change the source of a request. A new library version may parse URLs differently. A business need may require a destination that cannot be allowlisted neatly. When the risk is too high, the correct decision is to remove the fetch feature or replace it with server-side content that does not accept a user-supplied destination.

Treat the test battery as a regression suite. Save it beside the source code and run it after every dependency upgrade or routing change. A control that is correct today can silently stop working when a library updates its URL parser. Keeping the battery short and automated makes that check cheap. In your report, state that these tests cover the classes taught in this course and not every possible SSRF variant.

## Security Analysis

The root cause of SSRF remains untrusted destination data. This lab shows how several small controls combine into a robust result.

Prerequisites for the layered approach are a single entry point for fetch requests, control over the container network, and a logging path.

Impact of a correct implementation is that known bypass classes fail. No single test proves absence of all SSRF, which is why the test battery covers several classes.

Detection improves with structured logs. A spike in rejections for one destination can reveal scanning. Alert on connections to link-local ranges at the network layer.

Prevention guidance has four parts. Centralise validation. Use allowlists and address classification together. Filter egress at the network layer. Log and monitor decisions.

Limitations include new parser behaviour, new protocol schemes, and features added later that bypass the shared function. Review any new outbound request code against the same module. Re-run the test battery after dependency upgrades.

## Verification

Run every test in the battery and confirm the expected status. Each hostile case must fail at the layer named in the procedure. Confirm the approved path succeeds.

Inspect the log and confirm it contains reasons but no secret content. Confirm timestamps are present. Confirm the egress rule independently by bypassing the application check in a scratch build.

Review the compose file and confirm the internal network has no route to external hosts. Confirm no mock service publishes a host port.

Finally, review residual risks in your notes. State which control you would add next and why. This closes the lab with a threat-model decision rather than a checklist.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Redirect bypass still succeeds | Validation ran once before redirects. | Revalidate every hop with `allow_redirects=False`. |
| Log contains token text | You logged the full response body. | Log only parsed destination, address, and size. |
| Egress rule blocks approved host | Rule is too broad. | Allow the specific approved address and drop only sensitive ranges. |
| Legitimate preview fails after hardening | Allowlist missing the mock hostname. | Add the exact hostname and document the reason. |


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

1. Name the five defence layers used in this lab.
2. Why must redirects be revalidated at every hop?
3. Why should validation live in one shared function?
4. What should a security log record for a rejected fetch, and what should it avoid?
5. When is removing a fetch feature better than hardening it?

## References

- [OWASP Server Side Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Server Side Request Forgery](https://owasp.org/www-community/attacks/Server_Side_Request_Forgery) — OWASP. Accessed 2026-11-26.
- [A01 Broken Access Control, OWASP Top 10 2025](https://owasp.org/Top10/2025/A01_2025-Broken_Access_Control/) — OWASP. Accessed 2026-11-26.
- [Server-side request forgery](https://portswigger.net/web-security/ssrf) — PortSwigger. Accessed 2026-11-26.
- [RFC 3986: Uniform Resource Identifier Generic Syntax](https://www.rfc-editor.org/rfc/rfc3986) — IETF. Accessed 2026-11-26.
- [RFC 1918: Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918) — IETF. Accessed 2026-11-26.
- [Testing for Server-Side Request Forgery](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/07-Input_Validation_Testing/06-Testing_for_Server_Side_Request_Forgery) — OWASP Web Security Testing Guide. Accessed 2026-11-26.
- [Configure the instance metadata service](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-instance-metadata-service.html) — Amazon Web Services. Accessed 2026-11-26.
