---
title: IP Address Validation for SSRF
aliases:
  - IP Address Validation
  - SSRF Address Checks
tags:
  - web-security
  - ssrf
  - networking
  - input-validation
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# IP Address Validation for SSRF

> [!info]+ Key idea
>
> Blocking the text `127.0.0.1` does not stop Server-Side Request Forgery. One address has many valid textual forms, and private or link-local ranges must be checked after DNS resolution. Correct validation operates on the numeric address and applies to every address the connection may use.

## 1. Fundamentals

### Definition

IP address validation is the process of deciding whether the numeric address that a connection will use is acceptable. In the SSRF context, the goal is to reject addresses that point to the local machine, internal networks, or link-local services such as cloud metadata.

An internet protocol (IP) address is a number that identifies a network interface. IPv4 addresses are 32 bits and are usually written as four decimal groups. IPv6 addresses are 128 bits and are written in hexadecimal groups.

### Why textual blocking fails

A single IPv4 address can be written in several ways. Leading zeros, decimal integers, octal notation, and hexadecimal notation can all represent the same number. For example, the loopback address `127.0.0.1` can be expressed as a single 32-bit integer. A filter that looks for dots will miss that form.

IPv6 adds more forms. The loopback address can be written as `::1`. Compressed forms and mixed notation create additional variants. A correct validator parses the address into a number and then inspects that number.

### Ranges that matter

- Loopback: `127.0.0.0/8` in IPv4 and `::1` in IPv6. The notation `/8` means the first 8 bits are fixed.
- Private IPv4: `10.0.0.0/8`, `172.16.0.0/12`, and `192.168.0.0/16`, defined in RFC 1918.
- Link-local: `169.254.0.0/16` in IPv4 and `fe80::/10` in IPv6. Cloud metadata services often use link-local addresses.
- Unspecified: `0.0.0.0` and `::`.
- Multicast and reserved ranges that should not be reached by a general fetch feature.

Python's `ipaddress` module provides helpful properties such as `is_loopback`, `is_private`, and `is_link_local`. These classifications are based on standards registries and should be used instead of custom string matching.

### Simple example

A validator that checks `if "127.0.0.1" in url` will accept a destination written as an integer. A validator that parses the host with `ipaddress.ip_address` and rejects `is_loopback` will reject every representation of that address.

### Importance

Address validation is the control that closes the gap left by hostname allowlists. Even if an attacker controls a DNS name, the resolved address can be checked before the socket opens. This makes address validation a key layer in [[SSRF-Prevention-and-Detection]].

## 2. Technical internals

### From string to number

The safe sequence is:

1. Parse the URL into structured parts as described in [[URL-Parsing-SSRF]].
2. If the host is an IP literal, parse it with a trusted address library.
3. If the host is a name, resolve it with DNS to one or more addresses.
4. Classify every resulting address with the trusted library.
5. Reject the destination if any address is in a forbidden range.
6. Connect using the validated numeric address where possible.

Step 6 is important. If the application validates an address but then hands the original hostname back to the HTTP client, the client resolves the name again. That is the rebinding problem in [[DNS-Rebinding]].

### CIDR notation

Classless Inter-Domain Routing (CIDR) notation writes a range as an address and a prefix length, such as `10.0.0.0/8`. The prefix length is the number of leading bits that are fixed. A validator can test whether an address falls inside a network with a membership operation such as `address in network`.

### Multiple DNS answers

A DNS query can return several addresses. A secure policy checks all of them. If any answer is forbidden, the whole destination should be rejected. Checking only the first answer leaves a gap when the client selects another.

### Address reuse and connection reuse

HTTP clients may reuse connections from a pool. A connection established for an allowed host can be reused later. This is usually safe because the connection is tied to an address, but application logging must record the address actually used, not just the hostname string.

### Flow diagram

```mermaid
flowchart TD
  A["Parsed host value"] --> B{"Is it an IP literal?"}
  B -->|Yes| C["Parse with address library"]
  B -->|No| D["Resolve with DNS"]
  D --> E["Collect all returned addresses"]
  C --> F["Classify each address"]
  E --> F
  F --> G{"Any loopback private or link local?"}
  G -->|Yes| H["Reject destination"]
  G -->|No| I["Connect using validated address"]
```

The diagram emphasizes that both literals and names end at the same classification step. A validator should never treat a hostname as safe without resolving it.

### Special-purpose registries

RFC 6890 defines registries of special-purpose addresses, including documentation ranges and benchmarking ranges. The Python `ipaddress` properties cover the most important categories. Applications with stricter policies can add explicit networks, such as the documentation range `203.0.113.0/24` used in examples.

## 3. Security analysis

### Threat model

The attacker chooses a destination string or controls a DNS name. The attacker wants the numeric address to be one that the validator should have rejected. The attacker may use alternative address notation, multiple DNS answers, or a short time-to-live (TTL) value that allows the answer to change.

### Attack surface

- Custom firewall or filter functions written with string operations.
- Validators that check only one DNS answer.
- Validators that check the hostname but not the resolved address.
- Validators that run after the client has already resolved the name.

### Root cause

The root cause is comparing textual forms instead of numeric addresses, and validating one representation while connecting with another.

### Affected components

- Validation functions.
- DNS resolvers.
- HTTP clients with their own resolvers.
- Logging systems that record only hostnames.

### Prerequisites

1. A user-controlled destination reaches a request sink.
2. The validator uses string matching or incomplete resolution.
3. The server can reach a forbidden range.

### Mechanism

The attacker expresses a forbidden address in a form that passes the string filter, or controls DNS so that the checked answer differs from the connected answer. The connection reaches a local or internal service.

### Impact

- Bypass of loopback and private-range blocks.
- Access to link-local metadata endpoints.
- Access to internal services that were assumed unreachable.

### Detection

Review validation code for string operations on addresses. Confirm the use of a standard address library. In runtime logs, record both the hostname and the resolved address. Alert when an application connects to loopback or link-local ranges from a public-facing process.

### Limitations

- Address classification changes when standards change. Keep libraries updated.
- Private address space inside a data center is itself large. An allowlist of specific services is stronger than a deny list of ranges.
- A deny list cannot protect against a target that is public but sensitive. Destination allowlists remain the stronger control.

## 4. Practical implementation

### Vulnerable Python validation

```python
# Lab only. Do not deploy.
BLOCKED = ["127.0.0.1", "localhost", "169.254.169.254"]

def is_safe_text(raw_host):
    return raw_host not in BLOCKED
```

This function compares text. It misses alternative numeric forms, IPv6 loopback, private ranges, and uppercase names.

### Corrected Python validation

```python
# Lab-safe address classification using the standard library.
import ipaddress
import socket

FORBIDDEN_NETWORKS = [
    ipaddress.ip_network("127.0.0.0/8"),
    ipaddress.ip_network("10.0.0.0/8"),
    ipaddress.ip_network("172.16.0.0/12"),
    ipaddress.ip_network("192.168.0.0/16"),
    ipaddress.ip_network("169.254.0.0/16"),
    ipaddress.ip_network("::1/128"),
    ipaddress.ip_network("fe80::/10"),
]

def address_is_forbidden(addr_text):
    address = ipaddress.ip_address(addr_text)
    if address.is_loopback or address.is_private or address.is_link_local:
        return True
    return any(address in net for net in FORBIDDEN_NETWORKS)

def host_is_safe(hostname):
    try:
        if address_is_forbidden(hostname):
            return False
    except ValueError:
        pass  # not a literal, so resolve below
    infos = socket.getaddrinfo(hostname, None)
    for info in infos:
        addr = info[4][0]
        if address_is_forbidden(addr):
            return False
    return True
```

The corrected code parses literals with `ipaddress`, uses standard properties, checks every DNS answer from `getaddrinfo`, and rejects the destination if any answer is forbidden. Dependencies are Python 3.11 or later; no third-party package is required.

### Vulnerable Django view

```python
# Lab only. Do not deploy.
from django.http import HttpResponse
import requests

def fetch(request):
    host = request.GET.get("host")
    if "127.0.0.1" in host:
        return HttpResponse("Blocked", status=400)
    r = requests.get(f"https://{host}/data", timeout=3)
    return HttpResponse(r.text)
```

### Corrected Django view

```python
# Lab-safe: validate then connect to the resolved address.
from django.http import HttpResponse, HttpResponseBadRequest
import requests
from urllib.parse import urlsplit

def fetch_safe(request):
    raw = request.GET.get("url", "")
    parts = urlsplit(raw)
    if parts.scheme != "https" or not parts.hostname:
        return HttpResponseBadRequest("Invalid URL")
    if not host_is_safe(parts.hostname):
        return HttpResponseBadRequest("Address not allowed")
    r = requests.get(raw, allow_redirects=False, timeout=3)
    return HttpResponse(r.text)
```

This view reuses `host_is_safe` from the previous block. In a high-security system, pass the validated address directly into a custom connection object so that DNS is not resolved twice. That extra step addresses rebinding and is explained in [[DNS-Rebinding]].

### Corrected Express.js address check

```javascript
// Lab-safe pattern using Node's net and DNS modules.
const dns = require("node:dns").promises;
const ipaddress = require("node:net").isIP;

async function hostIsSafe(hostname) {
  if (ipaddress(hostname) === 4 || ipaddress(hostname) === 6) {
    return isAllowedAddress(hostname);
  }
  const answers = await dns.lookup(hostname, { all: true });
  return answers.every((a) => isAllowedAddress(a.address));
}

function isAllowedAddress(address) {
  if (address === "::1" || address.startsWith("127.") || address.startsWith("169.254.")) {
    return false;
  }
  if (address.startsWith("10.") || address.startsWith("192.168.")) {
    return false;
  }
  return true;
}
```

The JavaScript version checks every DNS answer. Note that this simplified function does not cover every IPv6 form. In production, use a maintained address library with CIDR support rather than a hand-written prefix list. Dependencies are Node.js 20 or later.

### Testing method

1. In a lab, run a local mock service on a loopback address.
2. Submit its address in several numeric forms to the vulnerable validator and confirm that some forms pass.
3. Submit the same forms to the corrected validator and confirm rejection.
4. Create a lab DNS name that resolves to a loopback address and confirm that the corrected validator rejects it after resolution.
5. Label all results as illustrative.

## 5. Advanced topics

### DNS rebinding interaction

Even perfect address validation can be bypassed if the client resolves the name again after the check. The defense is to connect to the validated address directly, with the original hostname used only in the `Host` header and TLS server name. This is discussed in [[DNS-Rebinding]].

### IPv6 considerations

IPv6 is often overlooked. A filter that checks only IPv4 patterns will miss `::1` and link-local IPv6 addresses. Applications should classify both families with a library that understands IPv6. The IPv6 loopback address should be treated exactly like IPv4 loopback.

### Enterprise policy

An outbound proxy can enforce address policy centrally. It resolves names once, applies the policy, and opens the connection. Applications then delegate the decision to the proxy. This reduces inconsistency between services but requires that all outbound traffic actually pass through the proxy.

### Trade-offs

Deny lists are easy to deploy but incomplete. Allow lists are strong but require maintenance. A practical design combines a small allow list of approved services with a network deny list for dangerous ranges. The allow list handles business logic; the deny list limits damage when the allow list is bypassed.

> [!note]+ Related notes
>
> URL structure in [[URL-Parsing-SSRF]], rebinding in [[DNS-Rebinding]], metadata endpoints in [[Cloud-Metadata-Endpoints]], and layered controls in [[SSRF-Prevention-and-Detection]].

### Worked classification examples (illustrative)

The following table shows how a standard address library classifies values. The values are documentation and lab addresses. No live host is contacted.

| Value | Family | Loopback | Private | Link-local | Decision |
|---|---|---|---|---|---|
| `127.0.0.1` | IPv4 | yes | no | no | Reject |
| `10.20.30.40` | IPv4 | no | yes | no | Reject |
| `192.168.1.1` | IPv4 | no | yes | no | Reject |
| `169.254.169.254` | IPv4 | no | no | yes | Reject |
| `::1` | IPv6 | yes | no | no | Reject |
| `fe80::1` | IPv6 | no | no | yes | Reject |
| `203.0.113.10` | IPv4 | no | no | no | Classified public, still subject to allowlist |

The last row is important. A public documentation address is not private, so a deny list would permit it. A strict allowlist would still reject it unless the feature genuinely needs it. Deny lists answer "is this dangerous?" while allow lists answer "is this required?" The second question is the safer one.

### Alternative notations and why parsing matters

A single 32-bit IPv4 value can be written with dots, as an integer, in octal, or in hexadecimal. Some HTTP clients accept these forms and normalize them before connecting. A validator that looks only for dotted decimal misses them. A validator that parses with a standard library and then classifies the numeric value handles all of them.

IPv6 has its own variety. Compressed notation removes leading zeros in groups. A zone identifier such as `%eth0` may appear in a literal. A bracketed form appears inside URLs. Normalize the value with a library before comparing it with anything.

A practical rule for web fetch features is to reject raw IP literals entirely. Most legitimate features use hostnames. If the feature must accept a literal, require an exact match against an approved address stored in configuration.

### Multi-answer DNS handling

A hostname can resolve to several addresses. A client may try them in order or choose one at random. A validator must check all answers and reject the destination if any answer is forbidden. Checking only the first answer gives a false sense of safety.

The same logic applies to address families. A name may have both IPv4 and IPv6 answers. A filter that checks only IPv4 leaves the IPv6 path open. Use a resolver call that returns all families, such as `getaddrinfo` in Python, and classify each result.

### Operational logging and alerting

Log the requested hostname, the parsed host, every resolved address, and the address actually connected. The difference between these values is diagnostic. A hostname that resolves to a loopback address is a clear signal. A hostname that resolves to a new address shortly after a previous lookup may indicate rebinding, described in [[DNS-Rebinding]].

Alert on any outbound connection from a public-facing process to a link-local address. Cloud metadata is the common reason, but link-local traffic can also indicate a misconfigured service. Investigate rather than assuming legitimacy.

### Common mistakes

- Writing a custom prefix check for private ranges and forgetting IPv6.
- Treating the documentation ranges as private. They are reserved but not private in the library sense.
- Checking a hostname without resolving it.
- Checking one DNS answer when several are returned.
- Validating an address and then passing the hostname to a client that resolves again.
- Using a string prefix such as `startswith("10.")` which also matches `100.`.
- Forgetting that address classification can change when libraries are updated.

> [!note]+ Related notes
>
> URL structure in [[URL-Parsing-SSRF]], rebinding in [[DNS-Rebinding]], metadata targets in [[Cloud-Metadata-Endpoints]], and layered defense in [[SSRF-Prevention-and-Detection]].

### Historical background of address filtering

Private address ranges were defined to allow organisations to use internal addresses that are not routed on the public internet. Firewalls could then block traffic to those ranges at the edge. Web applications began to accept URLs, and developers tried to reproduce the firewall rule in code with string checks. Those checks failed because a single address has several textual forms and because hostname resolution happens after validation.

Standard address libraries were introduced to parse values into numbers and classify them with properties such as loopback, private, and link-local. The current guidance is to use those libraries, check every DNS answer, and connect to the validated address. Deny lists are useful as a secondary layer but allow lists remain stronger.

### Worked lab exercise for classification

A learner builds a local Python helper that classifies addresses with the standard library. A table of values includes loopback, private, link-local, and public documentation addresses. The learner confirms the classification of each. A hostname that resolves to a loopback address is rejected after resolution.

A Django view uses the helper before fetching a URL. A literal address in an alternative numeric form is parsed and rejected. The learner repeats the exercise in Express.js using a maintained CIDR library rather than hand-written prefixes. All addresses are lab or documentation values and output is labelled illustrative.

### Operational guidance

Log the requested host, the parsed value, every resolved address, and the address used for the connection. Alert on any forbidden range. Review the classification library version when it changes, because registry definitions can be updated. Keep an explicit list of additional ranges that the organisation considers forbidden.

### Trade-offs

Deny lists are easy to deploy but incomplete. Allow lists require maintenance but answer the stronger question of what the feature actually needs. A practical design uses both: a small allow list of approved services and a network deny list for dangerous ranges. The allow list handles business logic and the deny list limits damage when the allow list is bypassed.

### Residual risk and review cadence

Address registries and classification libraries change over time. Review the library version when it is upgraded and rerun the classification table. Add any new reserved range that the organisation considers forbidden to the explicit list.

Review DNS handling at the same time. Confirm that every answer is checked and that the connection uses the validated address. A change to the HTTP client can silently reintroduce a second resolution.

## References

- [RFC 1918: Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918) — IETF. Accessed 2026-11-26.
- [RFC 6890: Special-Purpose IP Address Registries](https://www.rfc-editor.org/rfc/rfc6890) — IETF. Accessed 2026-11-26.
- [RFC 4291: IP Version 6 Addressing Architecture](https://www.rfc-editor.org/rfc/rfc4291) — IETF. Accessed 2026-11-26.
- [Python ipaddress documentation](https://docs.python.org/3/library/ipaddress.html) — Python Software Foundation. Accessed 2026-11-26.
- [Node.js net documentation](https://nodejs.org/api/net.html) — Node.js contributors. Accessed 2026-11-26.
- [OWASP Server-Side Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [PortSwigger Web Security Academy: SSRF](https://portswigger.net/web-security/ssrf) — PortSwigger. Accessed 2026-11-26.
- [CWE-918: Server-Side Request Forgery](https://cwe.mitre.org/data/definitions/918.html) — MITRE. Accessed 2026-11-26.
