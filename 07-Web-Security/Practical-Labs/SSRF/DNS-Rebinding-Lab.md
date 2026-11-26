---
title: DNS Rebinding Lab
aliases:
  - DNS Rebinding Lab
  - SSRF DNS Rebinding Exercise
tags:
  - web-security
  - lab
  - ssrf
type: lab
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# DNS Rebinding Lab

> [!info]+ Key idea
>
> DNS rebinding defeats a check that resolves a hostname once and connects later. You will run a local mock DNS service that first returns an approved address and then a private address, then pin the validated address for the actual connection.

## Title

DNS Rebinding Lab. This is a hands-on lab in Chapter 7 of the Web Security course. You will build a small local application, reproduce a security flaw against it, and then apply the matching fix.

## Objective

Build a local DNS mock and a fetch service that validates a hostname before connecting. Observe the time-of-check to time-of-use gap when the DNS answer changes between validation and connection. Then fix the service by connecting to the validated address while keeping the original host header.

The mock DNS service runs in Docker and returns only lab addresses. Do not configure your host machine to use this DNS server. Keep it inside the container network.

## Difficulty

Advanced

## Learning Outcomes

1. Define time-of-check to time-of-use in the SSRF context.
2. Run a mock DNS service that changes its answer over time.
3. Observe a validation pass followed by a connection to a private address.
4. Pin the validated address for the outgoing connection.
5. Explain why resolving twice is unsafe.
6. Describe network egress controls as a second defence.

## Prerequisites

You should be comfortable with the following before you start.

- Basic HTML, HTTP requests and responses, and the client-server model.
- Python syntax at the level of functions, dictionaries, and f-strings.
- Running commands in a terminal on Linux, macOS, or Windows.
- The idea of a trust boundary, where data moves from one component to another.

Related concepts: [[DNS-Rebinding]], [[IP-Address-Validation]], [[SSRF-Prevention-and-Detection]], [[URL-Parsing-SSRF]].

You should know that DNS maps a hostname to an address and that the answer can be cached. A time-of-check to time-of-use gap happens when a condition is checked and then changes before the action.

## Required Tools

Use a small Python UDP DNS responder in the lab network. Configure the app container's resolver with Docker's `dns` option so only that container uses the mock.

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
sequenceDiagram
  participant F as Fetch service
  participant D as Mock DNS
  participant I as Internal mock service
  F->>D: Resolve host for validation
  D-->>F: Approved address
  F->>D: Resolve host for connection
  D-->>I: Private address returned
  F->>I: Connects to private address
```

```mermaid
flowchart TD
  A["Fetch service validates host"] --> B["Mock DNS returns approved address"]
  B --> C["Fetch service resolves again"]
  C --> D["Mock DNS returns private address"]
  D --> E["Connection reaches internal service"]
```

The same hostname produces two different answers. Validation sees the first answer. The connection uses the second. The fix removes the second resolution by reusing the address from validation.

## Environment Setup

Create the lab folder with three services: the fetch app, the mock DNS responder, and the internal mock service.

```bash
mkdir -p ~/ssrf-rebind-lab && cd ~/ssrf-rebind-lab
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

1. Start the stack. Confirm the fetch app is reachable and the internal service is not published to the host.
2. Request the debug endpoint that validates and then resolves again. Observe that validation passes.
3. Trigger the DNS answer to change using the lab control route. Confirm the second resolution now returns a private address.
4. Observe the connection reaching the internal mock service. This is the rebinding success.
5. Reset the DNS answer with the control route.
6. Change the fetch code to keep the address returned during validation and pass it to the connection function.
7. Repeat steps 2 to 4. Confirm the connection now uses the approved address and never reaches the internal service.
8. Add a short note on why TTL values and caches affect reliability of this attack.

## Commands and Code

The vulnerable pattern resolves twice.

```python
import socket, ipaddress, requests
from flask import Flask, request

app = Flask(__name__)

def validated(host):
    info = socket.getaddrinfo(host, None)[0]
    addr = ipaddress.ip_address(info[4][0])
    return not (addr.is_private or addr.is_loopback)

@app.get("/fetch")
def fetch():
    host = request.args.get("host", "lab.example")
    if not validated(host):
        return "blocked", 400
    # Second resolution. The answer may have changed.
    return requests.get(f"http://{host}:8000/internal", timeout=3).text
```

The first resolution passes because the mock DNS returns an approved address. The second resolution happens inside the HTTP library and may receive the private address.

The mock DNS responder is a small UDP service. It records a mode and returns one of two addresses.

```python
import socket, struct

state = {"mode": "first"}

def handle(data):
    # Minimal A response for one question.
    qname = data[12:-4]
    ident = data[:2]
    if state["mode"] == "first":
        ip = socket.inet_aton("203.0.113.10")
    else:
        ip = socket.inet_aton("172.18.0.3")
    answer = ident + b"\x81\x80" + b"\x00\x01\x00\x01" + b"\x00\x00\x00\x00"
    answer += qname + b"\x00\x00\x01\x00\x01"
    answer += b"\xc0\x0c\x00\x01\x00\x01\x00\x00\x00\x01\x00\x04" + ip
    return answer

sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
sock.bind(("0.0.0.0", 53))
while True:
    data, addr = sock.recvfrom(512)
    sock.sendto(handle(data), addr)
```

This responder is illustrative and handles only the single question used by the lab. It is not a general DNS server. The addresses `203.0.113.10` and `172.18.0.3` are documentation and lab ranges.

The fixed pattern pins the validated address.

```python
import requests
from flask import abort

@app.get("/fetch")
def fetch():
    host = request.args.get("host", "lab.example")
    info = socket.getaddrinfo(host, None)[0]
    addr = info[4][0]
    if ipaddress.ip_address(addr).is_private:
        abort(400)
    url = f"http://{addr}:8000/internal"
    return requests.get(url, headers={"Host": host}, timeout=3).text
```

The connection uses the numeric address that was checked. A `Host` header preserves the original name for the target service. In production, use a HTTP client that accepts a pre-resolved address or a connection pool configured with that address.

The compose file points only the app container at the mock resolver.

```yaml
services:
  app:
    build: ./app
    dns: 172.18.0.53
    ports:
      - "127.0.0.1:5000:5000"
    networks:
      labnet:
        ipv4_address: 172.18.0.10
```

## Expected Output

The output below is illustrative and was not captured from a live run.

Before the fix, after the DNS mode changes, the fetch response contains:

```text
DUMMY-INTERNAL-DATA
```

The debug log shows validation passed against `203.0.113.10` and the connection went to `172.18.0.3`.

After the fix, the response is HTTP 400 when the first answer is private, or the connection goes to the validated `203.0.113.10` address and never reaches the internal service. The internal service log shows no request from the app container.

## Technical Explanation

DNS rebinding is a time-of-check to time-of-use problem. The check is a resolution that returns an approved address. The use is a second resolution performed later by the network library. If the attacker controls DNS for that name, the two answers can differ.

The attacker sets a short time to live so the answer is not cached. The first lookup returns an address that passes the allowlist. The second returns a private address. The application believes it validated the destination, but the connection goes elsewhere.

There are two robust defences. The first is to pin the validated address. Resolve once, check the result, and force the HTTP client to connect to that address. The original hostname can still be sent in the `Host` header. The second is to perform validation inside the network layer. A proxy or egress firewall can enforce destination policy at connection time, after resolution, so a rebinding answer cannot escape.

Caching makes the attack timing-sensitive. Resolvers and operating systems may cache answers despite a short time to live. A lab uses a controlled resolver to make the behaviour repeatable. A real attack requires more patience and often uses two names or alternating answers.

Certificate validation is a related concern. If the client connects to an address but validates a certificate against the original hostname, a mismatch occurs. For HTTPS fetch features, certificate checking must still use the intended name while the connection uses the pinned address. This adds complexity and is another reason to prefer a fixed allowlist of complete URLs.

The lab uses a mock DNS responder on the container network. Your host resolver is unchanged. That isolation is essential for safety.

## Security Analysis

The root cause is validating a name and then letting a separate resolution decide the connection target.

Prerequisites are attacker influence over DNS for the fetched name, a short time to live, and an application that resolves more than once.

Impact is the same as other SSRF: access to internal services, metadata endpoints, and non-public resources.

Detection uses two resolutions and compares answers. Log the address used for validation and the address actually connected. A difference is a finding. Controlled local DNS makes this test repeatable.

Prevention has four parts. Resolve once and pin the address. Validate every resolved address, including all answers. Disable redirects or revalidate each hop. Enforce egress rules at the network layer so a bad resolution cannot reach internal ranges.

Limitations include libraries that hide resolution inside their connection logic. Some clients do not expose a way to connect to a pinned address. In that case, place a validating proxy in front of all outbound requests. Another limitation is IPv6; check both address families. A policy that filters only IPv4 private ranges misses IPv6 loopback and unique local addresses.

## Verification

Verify the vulnerable state by watching the internal service log. A request arriving there after validation passed proves the rebinding worked. Record both addresses from the debug output.

Verify the fixed state by confirming the internal service log stays empty. Confirm the connection used the numeric address from the validation step. Confirm the `Host` header still carries the original name.

Test with both address families if your container supports IPv6. Confirm the address check rejects loopback and private ranges in both.

Finally, confirm an approved internal target still works through the pinned-address path. The fix must not break legitimate fetches.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Mock DNS not used | Container resolver not pointed at the mock. | Set the `dns` option for the app service only. |
| Resolution cached | Operating system caches the first answer. | Use a fresh container for each phase and a short time to live. |
| Certificate error in a pinned HTTPS variant | Name and address mismatch. | Keep certificate validation against the original hostname. |
| IPv6 address bypasses check | Only IPv4 was inspected. | Iterate over all address families from `getaddrinfo`. |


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

1. What does time-of-check to time-of-use mean in this lab?
2. Why does a short time to live help the attacker?
3. Why is pinning the validated address safer than resolving twice?
4. What new issue appears when the fetch target uses HTTPS?
5. Why should egress filtering be applied in addition to application checks?

## References

- [OWASP Server Side Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Server Side Request Forgery](https://owasp.org/www-community/attacks/Server_Side_Request_Forgery) — OWASP. Accessed 2026-11-26.
- [A01 Broken Access Control, OWASP Top 10 2025](https://owasp.org/Top10/2025/A01_2025-Broken_Access_Control/) — OWASP. Accessed 2026-11-26.
- [Server-side request forgery](https://portswigger.net/web-security/ssrf) — PortSwigger. Accessed 2026-11-26.
- [RFC 3986: Uniform Resource Identifier Generic Syntax](https://www.rfc-editor.org/rfc/rfc3986) — IETF. Accessed 2026-11-26.
- [RFC 1918: Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918) — IETF. Accessed 2026-11-26.
- [Testing for Server-Side Request Forgery](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/07-Input_Validation_Testing/06-Testing_for_Server_Side_Request_Forgery) — OWASP Web Security Testing Guide. Accessed 2026-11-26.
- [Configure the instance metadata service](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-instance-metadata-service.html) — Amazon Web Services. Accessed 2026-11-26.
