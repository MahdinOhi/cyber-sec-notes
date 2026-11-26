---
title: Cloud Metadata Endpoints and SSRF
aliases:
  - Cloud Metadata Endpoints
  - Instance Metadata SSRF
tags:
  - web-security
  - ssrf
  - cloud-security
  - vulnerability
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Cloud Metadata Endpoints and SSRF

> [!info]+ Key idea
>
> Cloud platforms give each virtual machine a local metadata service that returns configuration and temporary credentials. Server-Side Request Forgery can reach that service from the application. A successful request may expose credentials, so metadata access is one of the highest-impact SSRF outcomes.

## 1. Fundamentals

### Definition

A cloud metadata endpoint is a local service provided by a cloud platform. An instance, which is a virtual machine running in the cloud, queries it to learn details such as its instance identifier, region, network configuration, and security credentials. The service is usually reachable only from the instance itself, often at a link-local address.

Link-local addresses are valid only on a single network segment. In IPv4 the range is `169.254.0.0/16`. In IPv6 it is `fe80::/10`. Metadata services commonly use an address in this range because it cannot be routed across the public internet.

### Why metadata endpoints exist

Cloud platforms need a way to give an instance information without hard-coding secrets into the machine image. The metadata service solves this. At boot time the platform attaches an identity and temporary credentials to the instance. Software on the instance asks the metadata service for them.

The credentials are temporary and are rotated by the platform. They allow the instance to call cloud application programming interfaces (APIs) with the permissions of its assigned role. That design is convenient and also dangerous if an attacker can ask the service on the instance's behalf.

### Two generations of metadata access

Major cloud providers have moved from a simple request model to a token-based model.

- The original model, often called metadata service version 1, accepts a plain GET request. Any process on the instance can read the response.
- The newer model, often called version 2 or IMDSv2, requires the caller first to obtain a session token with a PUT request and a custom header, then include that token in a later GET request.

The token requirement raises the bar for SSRF because a simple URL fetch cannot set arbitrary headers. It does not remove the risk entirely, because a sophisticated SSRF may allow header control.

### Illustrative addresses

Different providers use different addresses and paths. Common documented examples include link-local IPv4 addresses for metadata and paths such as `/latest/meta-data/` and `/computeMetadata/v1/`. Exact values vary by provider and by version. This note describes the concept and uses a lab mock service. It does not provide a payload against a real cloud environment.

### Importance

Metadata access can expose temporary credentials that grant access to storage, databases, and other cloud resources. It is therefore a priority target in SSRF testing and a priority control in cloud hardening. Related notes include [[Internal-Network-Access-SSRF]] and [[SSRF-Prevention-and-Detection]].

> [!warning]+ Authorized scope only
>
> Never query a metadata endpoint on a system you do not own or have explicit written permission to test. Use a local mock service in a lab for all exercises in this note.

## 2. Technical internals

### Request flow

```mermaid
sequenceDiagram
  participant AT as Attacker
  participant WEB as Web application
  participant META as Local metadata mock
  AT->>WEB: Supply destination URL
  WEB->>META: Outbound GET request
  META-->>WEB: Configuration or token data
  WEB-->>AT: Response body returned
```

The diagram shows that the metadata service sees a request from the web application, which is on the instance. It has no way to know that the request was induced by an outside user.

### Header requirements in token-based metadata

A token-based metadata flow usually has two steps:

1. A PUT request to a token endpoint with a header such as `X-metadata-token-ttl-seconds`.
2. A GET request to the data endpoint with a header such as `X-metadata-token`.

A plain HTTP client used by a URL preview feature typically sends only standard headers. It cannot add the required custom header, so version 2 blocks the simple case. An attacker who can inject headers through some other flaw may still succeed.

### Response content

Metadata responses are usually plain text or JSON. They may include:

- Instance identifier and region.
- Network interface details.
- Public keys.
- User data supplied at launch, which sometimes contains secrets.
- Temporary security credentials with an access key, secret key, and session token.

The last item is the most sensitive. Credentials allow the holder to act with the instance's role.

### Link-local routing

A request to a link-local address leaves the application as a normal IP packet. The operating system routes it to the local network segment. There is no internet hop. An edge firewall never sees a reason to block it. This is why network controls at the perimeter do not protect metadata endpoints.

### Container considerations

In a containerized environment, the metadata address may be reachable from the container network namespace. A pod or container can often reach the node's metadata service unless the platform blocks it. Egress network policies and metadata service restrictions are therefore important in Kubernetes and similar systems.

## 3. Security analysis

### Threat model

The attacker controls a destination used by a server-side fetch. The server runs in a cloud instance with a metadata service. The attacker aims to read metadata, especially credentials. The attacker may or may not be able to control request headers.

### Attack surface

- URL preview and fetch features.
- Webhook testers.
- Document renderers that load remote resources.
- Any sink that can reach a link-local address.
- Header injection flaws that allow custom headers on the metadata request.

### Root cause

The root cause is allowing untrusted input to select an outbound destination while the server has implicit access to a local service that returns sensitive data. The metadata service trusts the instance, and the application inherits that trust.

### Affected components

- The application and its HTTP client.
- The metadata service.
- The cloud identity attached to the instance.
- Cloud resources accessible with that identity.

### Prerequisites

1. A user-influenced destination reaches a request sink.
2. The application runs on a cloud instance with a metadata service.
3. There is no block on link-local addresses.
4. For token-based metadata, the attacker can influence headers or the application already holds a token.

### Mechanism

The attacker supplies a metadata address. The server connects. The metadata service returns data because the request originates on the instance. If the response is returned to the user, disclosure is direct. If not, blind techniques may still infer content.

### Impact

- Theft of temporary cloud credentials.
- Access to storage buckets, databases, and secrets available to the instance role.
- disclosure of user data and configuration.
- Lateral movement within the cloud environment.
- Long-term compromise if credentials are not rotated quickly.

### Detection

Alert on any outbound request from a web process to link-local addresses. In cloud environments, monitor metadata service access logs where available. Review application code for fetch features that allow arbitrary destinations. Check whether IMDSv2 is enforced on every instance.

### Limitations

- Token-based metadata blocks simple SSRF but not all variants.
- Some platforms let you disable the metadata service entirely on instances that do not need it.
- Credentials may be scoped narrowly, reducing the value of disclosure. Least privilege still matters.

## 4. Practical implementation

### Vulnerable Django example against a local mock

```python
# Lab only. Never point this at a real metadata service.
from django.http import HttpResponse
import requests

def get_remote(request):
    url = request.GET.get("url", "")
    result = requests.get(url, timeout=2)
    return HttpResponse(result.text)
```

The view fetches any URL. In a lab, the destination can be a mock service that imitates a metadata endpoint and returns fixed dummy JSON. No real credential is involved.

### Safe Django example with link-local blocking

```python
# Lab-safe: reject link-local and private destinations.
from urllib.parse import urlsplit
from django.http import HttpResponse, HttpResponseBadRequest
import ipaddress
import requests

def get_remote_safe(request):
    raw = request.GET.get("url", "")
    parts = urlsplit(raw)
    if parts.scheme != "https" or not parts.hostname:
        return HttpResponseBadRequest("Invalid URL")
    try:
        address = ipaddress.ip_address(parts.hostname)
    except ValueError:
        return HttpResponseBadRequest("Only literal addresses accepted here")
    if address.is_link_local or address.is_loopback or address.is_private:
        return HttpResponseBadRequest("Destination range not allowed")
    result = requests.get(raw, allow_redirects=False, timeout=2)
    return HttpResponse(result.text)
```

This version uses `ipaddress` properties rather than string matching, so every textual form of a link-local address is rejected. It disables redirects to prevent a second hop. In a real application, hostname destinations should be resolved and every answer checked, as in [[IP-Address-Validation]].

### Vulnerable Express.js example

```javascript
// Lab only. Do not deploy.
app.get("/fetch", async (req, res) => {
  const result = await fetch(req.query.url);
  res.send(await result.text());
});
```

### Corrected Express.js example

```javascript
// Lab-safe: block link-local and private ranges before connecting.
app.get("/fetch-safe", async (req, res) => {
  let parsed;
  try {
    parsed = new URL(req.query.url);
  } catch {
    return res.status(400).send("Invalid URL");
  }
  const address = parsed.hostname.replace(/^\[|\]$/g, "");
  if (isIpLiteral(address) && !isPublicAddress(address)) {
    return res.status(400).send("Destination range not allowed");
  }
  const result = await fetch(parsed.toString(), { redirect: "manual" });
  res.send(await result.text());
});
```

Use a maintained CIDR library for `isPublicAddress` rather than hand-written prefixes, especially for IPv6. Dependencies are Node.js 20 or later and Express.

### Cloud configuration example

The platform-level control is as important as code. The following conceptual command enforces the token-based metadata model on a lab instance. Exact syntax depends on the provider and current tooling, so verify against official documentation before use.

```bash
# Illustrative provider CLI syntax. Verify against current docs.
cloudcli compute instances modify \
  --instance lab-web-01 \
  --metadata-http-token-requirement required \
  --metadata-hop-limit 1
```

The first option requires a session token. The second option limits how many network hops may reach the metadata service. This reduces exposure from containers and routers. The command is illustrative and was not executed.

### Testing method

1. Create a local mock service that returns fixed dummy JSON resembling metadata.
2. Start it on a loopback or link-local-style address inside the lab only.
3. Send a request through the vulnerable endpoint and confirm the dummy response is returned.
4. Send the same request through the corrected endpoint and confirm rejection.
5. Label all outputs as illustrative. Never test a real cloud metadata service.

## 5. Advanced topics

### Defense in depth

Strong protection combines several layers: enforce token-based metadata, set a hop limit of one, block link-local addresses in the application, add an egress firewall rule, and attach a least-privilege identity to the instance. No single layer is sufficient in every scenario.

### Credential rotation

If metadata credentials may have been exposed, rotate them immediately and review cloud audit logs for use from unexpected locations. Short-lived credentials reduce the window but do not remove the need to respond.

### Container and orchestration policy

Network policies can deny egress to the metadata address from application pods. Some platforms provide a dedicated mechanism to disable metadata access for specific workloads. Apply these policies by default and grant exceptions only to components that need cloud APIs.

### Research and trade-offs

Cloud providers moved to token-based metadata because SSRF was a known and repeated attack path. The trade-off was extra complexity for legitimate clients. This illustrates a broader pattern: security improvements often shift cost from defenders to application authors.

> [!note]+ Related notes
>
> Fundamentals in [[SSRF-Fundamentals]], internal targets in [[Internal-Network-Access-SSRF]], address checks in [[IP-Address-Validation]], and defense layering in [[SSRF-Prevention-and-Detection]].

### Worked lab trace with a mock metadata service (illustrative)

The following trace uses a local mock service that returns fixed dummy values. No real credential is involved and no cloud endpoint is contacted.

```http
GET /fetch?url=http://169.254.169.254/latest/meta-data/role HTTP/1.1
Host: lab.example.local
```

The mock service receives the request from the application, not from the browser. It sees a source address on the local segment and answers as it would for a legitimate instance request.

```http
HTTP/1.1 200 OK
Content-Type: text/plain

dummy-role-for-lab
```

The application returns the body. In a real environment this response could contain a role name. A second call would request temporary credentials. This note does not show that path. The important point is that the trust decision is made by the metadata service based on source address, and SSRF supplies that source.

A token-based mock requires a preliminary request with a custom header. A plain fetch feature cannot set that header, so the mock rejects the simple request. This demonstrates why the platform change reduced risk.

### What credentials enable

Temporary credentials are more dangerous than a static secret because they may inherit a broad role. If an instance role can read object storage, write to a database, or call management APIs, then disclosure of metadata credentials can lead to a much larger compromise. The incident response steps are to revoke the exposed credentials, review cloud audit logs for their use, and reduce the role's permissions.

Least privilege limits the blast radius. An instance that only needs to read one configuration object should not have permission to list all buckets. Review role policies as part of SSRF remediation, because even a successful disclosure should not become a full environment compromise.

### Platform hardening checklist

1. Enforce the token-based metadata model on every instance where it is supported.
2. Set the metadata hop limit to one so that routed traffic cannot reach the service.
3. Disable the metadata service entirely on instances that do not need cloud APIs.
4. Block link-local addresses in application fetch logic with a standard address library.
5. Add an egress firewall rule denying link-local destinations.
6. Apply network policies that prevent containers from reaching the node metadata address.
7. Attach a least-privilege identity to each instance.
8. Rotate credentials and review audit logs if exposure is suspected.

These steps span application, host, and platform layers. No single step is sufficient in every environment.

### Common mistakes

- Assuming link-local addresses are not routable from a container. They often are.
- Blocking one exact metadata address while other link-local services remain reachable.
- Believing token-based metadata removes all risk. Header control can still defeat it in some configurations.
- Logging the hostname but not the resolved address.
- Leaving a broad instance role attached after a metadata exposure.
- Testing a real metadata service from a lab without authorization.

> [!note]+ Related notes
>
> Fundamentals in [[SSRF-Fundamentals]], internal targets in [[Internal-Network-Access-SSRF]], address rules in [[IP-Address-Validation]], and layered defense in [[SSRF-Prevention-and-Detection]].

### Historical background of metadata services

Cloud platforms introduced metadata services to avoid baking secrets into machine images. An instance could ask a local service for its identity and temporary credentials. The original design required only a simple request, which made automation easy. It also meant that any process on the instance, including one induced by a web request, could read the response.

Public research showed that SSRF could reach the metadata address and return credentials. Providers responded with token-based access that requires a custom header and a preliminary request. They also added hop limits so that routed traffic could not reach the service. These platform changes reduced the value of simple SSRF without removing the need for application controls.

### Worked lab exercise with a mock service

A learner starts a local mock service that returns fixed dummy text. A Django endpoint fetches a URL supplied by the client. The learner confirms that the mock response is returned. A corrected endpoint rejects the link-local address with a standard address library and confirms rejection.

The learner then configures the mock to require a custom token header. A plain fetch cannot supply it, so the request fails. The learner adds a header to the outbound request in the lab and observes that the mock then responds. This illustrates why token-based metadata raises the bar but does not eliminate risk if header control is possible.

The Express.js version of the exercise repeats both cases. All values are local and output is labelled illustrative. No real cloud endpoint is contacted.

### Operational guidance

Verify the metadata configuration on every instance in an inventory. Record which instances require metadata access and which do not. Disable the service where it is not needed. Attach least-privilege roles so that credential disclosure has a limited effect. Rotate credentials immediately if an incident is suspected.

Include metadata addresses in egress deny rules and in detection logic. A connection from a web process to a link-local address is a strong signal. Correlate the connection with the application request so that responders can identify the input.

### Trade-offs

Token-based metadata adds complexity for legitimate clients and orchestration tools. Hop limits can break containerised workloads unless the platform provides a proxy. Disablement removes a useful source of instance information. Each trade-off is acceptable for the reduction in SSRF impact. Plan the rollout with application owners so that legitimate workflows keep working.

### Threat model summary

The asset is instance credentials and configuration. The attacker controls a fetch destination. The entry point is a server-side request feature. The assumption that fails is that link-local addresses are unreachable from user input.

The threat actor may be an external user who discovers a fetch endpoint. The attacker's capability is choosing a destination and reading the response. The impact is temporary credential disclosure and subsequent access to cloud resources.

The defender's controls are token-based metadata, hop limits, link-local blocking in code, egress rules, container network policies, and least-privilege identities. Rotation limits the duration of an exposure.

Verification evidence includes an inventory of instance metadata settings, a lab trace with a mock service, and a record of role permissions. Review this evidence when the cloud environment changes.

### Residual risk and review cadence

Cloud environments change. A new instance may be launched with the old metadata model or with a broad role. Include metadata settings and role permissions in the infrastructure review checklist.

Re-run the mock service lab exercise after a platform change or a major deployment. Confirm that link-local blocking in code and the egress rule are both still effective. Rotate credentials if any test exposes a value unexpectedly.

## References

- [AWS: Instance metadata and user data](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-metadata.html) — Amazon Web Services. Accessed 2026-11-26.
- [AWS: IMDSv2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-instance-metadata-service.html) — Amazon Web Services. Accessed 2026-11-26.
- [Google Cloud: Compute Engine metadata server](https://cloud.google.com/compute/docs/metadata/overview) — Google Cloud. Accessed 2026-11-26.
- [Microsoft Azure: Instance Metadata Service](https://learn.microsoft.com/en-us/azure/virtual-machines/instance-metadata-service) — Microsoft. Accessed 2026-11-26.
- [RFC 6890: Special-Purpose IP Address Registries](https://www.rfc-editor.org/rfc/rfc6890) — IETF. Accessed 2026-11-26.
- [OWASP Server-Side Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [PortSwigger Web Security Academy: SSRF](https://portswigger.net/web-security/ssrf) — PortSwigger. Accessed 2026-11-26.
- [CWE-918: Server-Side Request Forgery](https://cwe.mitre.org/data/definitions/918.html) — MITRE. Accessed 2026-11-26.
