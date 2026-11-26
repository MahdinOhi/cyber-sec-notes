---
title: Cloud Metadata Endpoint Lab
aliases:
  - Cloud Metadata Lab
  - Mock Metadata SSRF Exercise
tags:
  - web-security
  - lab
  - ssrf
type: lab
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Cloud Metadata Endpoint Lab

> [!info]+ Key idea
>
> Cloud metadata services hand credentials to instances at a fixed local address. You will place a mock metadata service on the lab network, reach it through a vulnerable fetch endpoint, and block the class with an address deny list and network egress rules.

## Title

Cloud Metadata Endpoint Lab. This is a hands-on lab in Chapter 7 of the Web Security course. You will build a small local application, reproduce a security flaw against it, and then apply the matching fix.

## Objective

Build a mock cloud metadata service that returns a dummy token at a fixed internal address. Reach it through the SSRF fetch feature of a local app. Then deny link-local and private ranges, require an allowlist, and add an egress rule that prevents the app container from reaching the metadata service at all.

The token is the literal string `DUMMY-CREDENTIAL-NOT-REAL`. No real cloud account or metadata endpoint is contacted. Do not run this lab on a real cloud instance.

## Difficulty

Advanced

## Learning Outcomes

1. Explain what an instance metadata service provides and why it is sensitive.
2. Run a mock metadata service on a lab network address.
3. Reach the mock through a server-side fetch flaw.
4. Deny link-local and loopback ranges in the application.
5. Add a network egress rule as a second layer.
6. Describe the value of IMDSv2 style token requirements.

## Prerequisites

You should be comfortable with the following before you start.

- Basic HTML, HTTP requests and responses, and the client-server model.
- Python syntax at the level of functions, dictionaries, and f-strings.
- Running commands in a terminal on Linux, macOS, or Windows.
- The idea of a trust boundary, where data moves from one component to another.

Related concepts: [[Cloud-Metadata-Endpoints]], [[SSRF-Fundamentals]], [[Internal-Network-Access-SSRF]], [[SSRF-Prevention-and-Detection]].

You should know that cloud platforms give virtual machines a special address for configuration and short-lived credentials. The lab uses a fake version of that idea.

## Required Tools

Docker Compose with a fixed container address. A basic firewall rule inside the app container demonstrates egress control. Use `curl` and Python.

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
  A["User supplies metadata URL"] --> B["Fetch app parses URL"]
  B --> C["Server requests link-local address"]
  C --> D["Mock metadata service"]
  D --> E["Dummy credential returned"]
  E --> F["Response shown to user"]
```

The metadata service is reachable only from inside the lab network. The fetch app can reach it. The attacker uses the app to read it. The response is fictional, but the mechanism matches a real SSRF to a metadata endpoint.

## Environment Setup

Create the lab folder and start the stack.

```bash
mkdir -p ~/ssrf-metadata-lab && cd ~/ssrf-metadata-lab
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

1. Start the stack. Confirm the fetch app responds and the metadata service has no published host port.
2. Submit the mock metadata address through the fetch endpoint. Confirm the dummy credential is returned.
3. Inspect the metadata service log and confirm the request came from the app container.
4. Add a deny check for link-local, loopback, private, and reserved address ranges in the app.
5. Add a hostname allowlist so only approved preview hosts are fetched.
6. Repeat step 2. Confirm the request is blocked before any connection.
7. Add an egress rule inside the app container that drops traffic to the metadata address.
8. Temporarily disable the application check and confirm the network rule still blocks access. Re-enable the check.
9. Discuss how a required session token, as in IMDSv2, would reduce the value of a plain metadata read.

## Commands and Code

The vulnerable fetch app is the same simple pattern.

```python
import requests
from flask import Flask, request

app = Flask(__name__)

@app.get("/fetch")
def fetch():
    return requests.get(request.args.get("url", ""), timeout=3).text
```

The mock metadata service returns a fixed dummy token.

```python
from flask import Flask

app = Flask(__name__)

@app.get("/latest/meta-data/identity-credentials")
def credentials():
    return "DUMMY-CREDENTIAL-NOT-REAL"
```

The fixed app rejects dangerous address ranges before connecting.

```python
import ipaddress, socket
from urllib.parse import urlparse
from flask import abort

ALLOWED_HOSTS = {"mock-service"}

def safe(url):
    parts = urlparse(url)
    if parts.scheme != "http" or parts.hostname not in ALLOWED_HOSTS:
        return False
    for info in socket.getaddrinfo(parts.hostname, None):
        addr = ipaddress.ip_address(info[4][0])
        if (addr.is_private or addr.is_loopback or addr.is_link_local
                or addr.is_reserved or addr.is_multicast):
            return False
    return True

@app.get("/fetch")
def fetch():
    url = request.args.get("url", "")
    if not safe(url):
        abort(400)
    return requests.get(url, timeout=3).text
```

`is_link_local` covers addresses such as `169.254.0.0/16`, which cloud metadata services commonly use. `is_reserved` and `is_multicast` close additional ranges.

An egress rule in the app container adds a network layer. Run it at container start with a privileged entrypoint in the lab only.

```bash
iptables -A OUTPUT -d 169.254.169.254/32 -j DROP
iptables -A OUTPUT -d 172.18.0.20/32 -j DROP
```

These commands affect only the lab container. Do not run host firewall changes. In production, use a network policy or cloud security group instead of editing iptables by hand.

Test the flaw and the fix.

```bash
curl -s --get --data-urlencode   'url=http://172.18.0.20/latest/meta-data/identity-credentials'   http://127.0.0.1:5000/fetch
```

## Expected Output

The output below is illustrative and was not captured from a live run.

Before the fix, the fetch response is:

```text
DUMMY-CREDENTIAL-NOT-REAL
```

After the application fix, the same request returns HTTP 400. After the egress rule, a request that bypasses the application check times out instead of returning the token. The metadata service log shows no request from the app after both controls are active.

## Technical Explanation

Instance metadata services are local endpoints that cloud platforms provide to virtual machines. They expose configuration such as instance identifiers, user data, and temporary credentials. An application running on the instance can reach them at a fixed address. That design is convenient for software but dangerous when SSRF lets an attacker make the application perform the request.

A classic SSRF against a metadata endpoint reads the credential and returns it to the attacker. The credential may allow access to storage or other cloud resources. The impact therefore extends beyond the web application into the cloud account.

The lab uses a mock service with a fixed dummy token. No real cloud metadata is contacted. The address range used by many platforms is link-local `169.254.169.254`, which is why an address deny check must include link-local space. The lab mock uses a private lab address for clarity, and the iptables rule covers both.

The application fix combines a hostname allowlist with an address classification. The allowlist rejects any host that the preview feature does not need. The address check rejects private, loopback, link-local, reserved, and multicast destinations even if a hostname slips through.

The network fix is stronger because it does not depend on application code. An egress rule that blocks the metadata address prevents a connection regardless of how the application was tricked. In cloud environments this is implemented with network security groups, firewalls, or service mesh policies. A workload identity system that delivers credentials through a local agent with its own controls is another approach.

Modern metadata services offer a session-token requirement often called IMDSv2. A caller must first obtain a token with a PUT request and then include it on reads. A simple SSRF that can only issue GET requests cannot complete the read. This raises the bar but is not a substitute for fixing SSRF, because a flexible attacker may still perform the token request.

Keep the mock realistic but harmless. Real platforms may expose several versions of the metadata path and may return user data that contains secrets of its own. An allowlist that protects only one path is not enough. Address-level blocking is more durable because it applies to every path on that endpoint. In your notes, record which platform features you simulated and which you did not, so nobody mistakes the mock for a complete cloud model.

## Security Analysis

The root cause is an application that fetches arbitrary URLs from a network position that can reach sensitive local services.

Prerequisites are a user-controlled destination and a metadata endpoint reachable from the application host or container.

Impact includes credential theft, lateral movement into cloud resources, and disclosure of instance configuration. This is one of the highest-impact SSRF outcomes.

Detection starts with local logs. Unexpected requests to metadata addresses from a web application are a strong signal. In a lab, check the mock service log. In production, alert on outbound connections to link-local ranges from application workloads.

Prevention has four parts. Remove the arbitrary fetch feature where possible. Use a strict allowlist and address classification. Apply network egress rules that block metadata addresses from application workloads. Require a session token on metadata reads where the platform supports it.

Limitations include IPv6 metadata endpoints and alternate link-local addresses. Check both address families. A proxy that resolves names outside the application can reintroduce the problem if the proxy itself can reach metadata. Container defaults sometimes allow all egress, so the rule must be explicit.

## Verification

Verify the vulnerable state by reading the dummy token through the fetch endpoint and confirming the metadata log shows the app as the source.

Verify the application fix by confirming HTTP 400 for the metadata address. Try a loopback address and a private address as well. Confirm an approved preview host still works.

Verify the network rule separately. Temporarily remove the application check, then confirm the connection to the metadata address times out. This proves the second layer works on its own.

Check that no real cloud endpoint was contacted. Review every URL used in the lab and confirm all addresses are lab-owned documentation or private ranges. Record this in your notes as scope verification.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Metadata service reachable from host | Port was accidentally published. | Remove the `ports` mapping for the mock service. |
| Egress rule has no effect | Container lacks permission to modify iptables. | Apply the rule on the host lab bridge or use a network policy. |
| Application fix blocks approved host | Address is in a private range used by the lab. | Keep the mock preview service on an approved lab address and document the exception. |
| IPv6 request succeeds | Rule covered only IPv4. | Add an IPv6 rule and classify IPv6 addresses in code. |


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

1. Why is a metadata endpoint more sensitive than an ordinary internal service?
2. Which address range should an SSRF deny check include for metadata?
3. Why is a network egress rule stronger than an application check alone?
4. How does an IMDSv2 style token requirement raise the bar for SSRF?
5. Why must both IPv4 and IPv6 be considered?

## References

- [OWASP Server Side Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Server Side Request Forgery](https://owasp.org/www-community/attacks/Server_Side_Request_Forgery) — OWASP. Accessed 2026-11-26.
- [A01 Broken Access Control, OWASP Top 10 2025](https://owasp.org/Top10/2025/A01_2025-Broken_Access_Control/) — OWASP. Accessed 2026-11-26.
- [Server-side request forgery](https://portswigger.net/web-security/ssrf) — PortSwigger. Accessed 2026-11-26.
- [RFC 3986: Uniform Resource Identifier Generic Syntax](https://www.rfc-editor.org/rfc/rfc3986) — IETF. Accessed 2026-11-26.
- [RFC 1918: Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918) — IETF. Accessed 2026-11-26.
- [Testing for Server-Side Request Forgery](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/07-Input_Validation_Testing/06-Testing_for_Server_Side_Request_Forgery) — OWASP Web Security Testing Guide. Accessed 2026-11-26.
- [Configure the instance metadata service](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-instance-metadata-service.html) — Amazon Web Services. Accessed 2026-11-26.
