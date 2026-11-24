---
title: Virtual Host Discovery
aliases:
  - Virtual Host Enumeration
  - VHost Discovery
tags:
  - scanning
  - enumeration
  - http
  - gobuster
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Virtual Host Discovery

> [!info]+ Key idea
>
> Virtual host discovery finds additional websites hosted on one IP address by sending requests with guessed `Host` header values and comparing the responses. It reveals sites that are not linked from the main application and is distinct from both directory enumeration and DNS subdomain discovery.

## Introduction and purpose

A single web server can host many websites. The server chooses which site to serve using the `Host` header in the HTTP request. If you connect to an IP address and ask for `www.example.com`, you may get a different application than if you ask for `admin.example.com`, even though both resolve to the same address. This arrangement is called name-based virtual hosting.

Virtual host discovery guesses those host names and observes whether the server returns a distinct response. A discovered virtual host may be a development site, an administrative panel, or an old application left running. These sites often have weaker controls than the public one, which makes them valuable targets in an authorized test.

The purpose is to map all applications on a known IP address. [[Directory-Enumeration]] changes the path; DNS enumeration changes the name being resolved; virtual host discovery changes the `Host` header while keeping the IP and path fixed. The three techniques complement each other because they probe different parts of the request.

## How virtual hosting works technically

When a client connects to a web server, the HTTP/1.1 request includes a `Host` header naming the logical destination. RFC 9110 requires this header. The server uses it to select a virtual host configuration, which determines the document root, TLS certificate, and application. If no virtual host matches, the server typically returns the default site.

This default behaviour is the source of false positives. If every guessed host name returns the same default page, a naive tool would report every name as valid. Gobuster addresses this by first sending a request with an obviously invalid host name to establish a baseline response, then comparing later responses against it. Differences in status code, body size, or content indicate a real virtual host.

TLS adds a second signal. When a client connects with Server Name Indication, abbreviated SNI, the server can choose a certificate based on the requested name. A certificate with a different subject name is evidence of a distinct virtual host. Gobuster's vhost mode sends the Host header, and on HTTPS it also uses the name for SNI unless configured otherwise. Note that `Host` and SNI are separate mechanisms: Host is in the HTTP layer, and SNI is in the TLS handshake.

```mermaid
flowchart TD
    A["IP address with web service"] --> B["Send baseline request with invalid Host"]
    B --> C["Record default status and size"]
    C --> D["Send request for each candidate host"]
    D --> E["Read status code and body size"]
    E --> F{"Differs from baseline?"}
    F -->|"Yes"| G["Record candidate virtual host"]
    F -->|"No"| H["Discard"]
    G --> I["Verify with explicit Host header"]
```

The diagram shows that the baseline comparison is the core of the technique. Without it, the default site would be reported for every guess.

## Practical: virtual host discovery in the lab

The following uses a web server at 192.168.56.10 on a private range hosting `www.lab.local` and an unlinked `dev.lab.local`. Gobuster 3.x and curl are assumed. Output is illustrative and not a recording of a specific machine.

Run Gobuster in vhost mode. Modern versions require `--append-domain` so that each word is joined to the target domain:

```bash
gobuster vhost -u http://192.168.56.10 -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt --append-domain -t 20
```

Illustrative output:

```text
===============================================================
Gobuster v3.x
===============================================================
[+] Url: http://192.168.56.10
[+] Threads: 20
[+] Wordlist: subdomains-top1million-5000.txt
---------------------------------------------------------------
Found: dev.lab.local (Status: 200) [Size: 2130]
Found: www.lab.local (Status: 200) [Size: 1450]
---------------------------------------------------------------
```

This is illustrative and not a recording of a specific run. The size difference between the two responses suggests different applications.

Verify a candidate by sending an explicit Host header:

```bash
curl -i -s -H 'Host: dev.lab.local' http://192.168.56.10/ | head -n 20
```

Compare with the default site:

```bash
curl -i -s -H 'Host: not-a-real-host.lab.local' http://192.168.56.10/ | head -n 20
```

If the two responses differ, the virtual host is real. If they are identical, the first result was a default-site false positive.

For HTTPS targets, connect with TLS and set both the Host header and SNI:

```bash
curl -k -i -s -H 'Host: dev.lab.local' --resolve dev.lab.local:443:192.168.56.10 https://dev.lab.local/ | head -n 20
```

The `-k` flag skips certificate verification, which is acceptable for a self-signed lab certificate but must not be used to hide errors on an authorized engagement. `--resolve` maps the name to the lab IP without changing DNS.

Inspect certificate names as an additional source:

```bash
openssl s_client -connect 192.168.56.10:443 -servername dev.lab.local </dev/null 2>/dev/null | openssl x509 -noout -subject -ext subjectAltName
```

The subject and subject alternative name fields may list host names that are not otherwise visible. This is a read-only check.

## Security analysis: exposure, detection, and mitigation

Virtual host discovery exposes applications that were intended to be hidden by obscurity. The attack surface includes development sites, staging applications, administrative panels, and legacy services on the same address. These often have weaker authentication and more verbose errors than the main site.

Detection is available in web server logs, which record the Host header for each request. A burst of requests with varied Host values from one source is a recognisable pattern. A TLS-terminating proxy can log the SNI value, giving another signal. Alerts should combine host-name diversity with request rate to avoid false positives from legitimate monitoring.

Mitigation includes removing unnecessary virtual hosts, restricting them by source address or authentication, and ensuring that the default virtual host returns a neutral response rather than a real application. Keeping a complete inventory of virtual hosts makes unexpected names easier to spot. Certificate transparency logs can reveal names for HTTPS hosts, so sensitive names should not be assumed secret.

> [!warning]+ Authorized use only
>
> Discover virtual hosts only on web servers you own in a private lab range such as 192.168.56.0/24, 10.0.0.0/24, or 172.16.0.0/16, on intentionally vulnerable local applications, or on systems with written permission. Never probe host names on third-party servers and use synthetic names only.

> [!important+] Verify against a baseline
>
> A default virtual host answers for unknown names. Always compare a candidate response with an intentionally invalid host before recording it. Size differences alone are suggestive, not conclusive.

## Advanced: accuracy, automation, and detection engineering

Accuracy depends on how the server handles unknown hosts. Some servers return 404, some return the default site, and some redirect to the default name. Gobuster's baseline request handles the common cases, but a server that varies content with time or session cookies can defeat comparison. Run the check twice and compare results to identify unstable responses.

Combining virtual host discovery with DNS enumeration improves coverage. A name that resolves in DNS is a strong candidate for a virtual host, and a virtual host found by header probing may be absent from DNS. Cross-referencing the two lists gives a more complete application inventory. Resolve each candidate and filter addresses to the authorized range before any further scanning.

Automation parses Gobuster's output into a list of candidate host names, verifies each with a scripted curl request against the baseline, and writes only confirmed hosts to a target file. A Python script using `requests` can set the `Host` header explicitly, though TLS SNI needs a lower-level library or a `--resolve` equivalent. Record the raw output with the confirmed list.

Detection engineering uses the lab web server log. Run a vhost scan, confirm the varied Host headers appear, and build an alert on the number of distinct Host values from one source within a short interval. Test against ordinary traffic to measure false positives. Repeat with a proxy in front of the server to see how header handling changes the signal.

## Common mistakes and misconceptions

Believing that virtual hosts must have DNS records is wrong; they may exist only on the server. Confusing vhost discovery with DNS subdomain brute force is common; the former sends HTTP requests to one IP, the latter sends DNS queries. Forgetting `--append-domain` on modern Gobuster produces guesses that are not full host names. Using `-k` outside a self-signed lab hides real certificate problems. Trusting a size difference without a baseline comparison is unreliable.

## Summary

Virtual host discovery guesses `Host` header values to find multiple applications on one IP address. It relies on comparing responses against a baseline obtained with an invalid host, and it differs from directory and DNS enumeration by probing the Host header specifically. Gobuster's vhost mode with `--append-domain`, curl verification, and TLS certificate inspection implement the workflow. Detection through Host-header logging is effective, so all activity must stay in authorized labs. Mitigation removes unnecessary hosts and limits default-site disclosure. See [[Virtual-Host-Enumeration]] for the complete Gobuster option reference.

## Worked example: interpreting a virtual host response

A concrete comparison makes the baseline method easier to understand than a rule. Suppose a server at 192.168.56.10 hosts two applications. Requesting the invalid host `probe-not-real.lab.local` returns status 200 with a body of 1245 bytes containing a generic welcome page. Requesting `www.lab.local` returns status 200 with a body of 1450 bytes and a link to a storefront. Requesting `dev.lab.local` returns status 200 with a body of 2130 bytes and a login form. The invalid host establishes that 1245 bytes is the default. The other two differ, so they are reported.

Now consider a different server where the invalid host returns 200 with 1245 bytes and `dev.lab.local` also returns 200 with 1245 bytes but a different page title. A size-only comparison would discard `dev.lab.local` as a default-site response even though the content differs. This is why a robust workflow compares more than size: status code, body length, a hash of a stable portion of the body, and a distinctive header such as `Set-Cookie`. Record all four fields for each candidate so that a size collision does not hide a real host.

The same reasoning applies to redirects. If an invalid host returns 302 to `/default` and a candidate returns 302 to `/app/login`, the status and size may match while the `Location` header distinguishes them. Inspect headers as well as bodies. Gobuster's built-in comparison handles the common cases, but manual verification is what turns a candidate into a reliable finding.

## Virtual hosts in TLS environments

HTTPS changes the discovery problem in two ways. First, the `Host` header is encrypted inside the TLS channel, so an observer on the network cannot see it. Second, the client can send Server Name Indication, abbreviated SNI, during the TLS handshake to tell the server which certificate to present. Many servers use SNI to select the virtual host before HTTP is parsed.

A tester using curl can control both values. `--resolve name:port:address` maps a name to an address without changing DNS, and `-H 'Host: name'` sets the HTTP header. The SNI value comes from the hostname in the URL, so using `https://dev.lab.local/` with `--resolve` sets both correctly. With a self-signed lab certificate, `-k` skips verification; make sure you are using it only in the lab.

Certificate data is an independent source of names. The subject alternative name extension of a certificate often lists every host name the certificate covers. Reading it with OpenSSL gives candidates that a wordlist might miss. A wildcard certificate such as `*.lab.local` confirms that multiple hosts are expected but does not list them, so wordlist enumeration is still needed.

Multiple sites can share one certificate, so a certificate alone does not prove that each name serves a distinct application. Verify with an HTTP request for each name. Conversely, a host may serve distinct applications under separate certificates, so enumerate across all observed certificate names.

## Integrating virtual hosts with the wider enumeration workflow

Virtual host discovery is most useful when combined with the other name-based and path-based techniques. DNS enumeration tells you which names resolve. Virtual host discovery tells you which names the server answers for. Directory enumeration tells you what paths exist on a confirmed host. Running them in that order avoids wasting requests on names the server never serves.

A practical lab sequence is:

1. Enumerate DNS names for `lab.local` with the lab resolver and filter addresses to the authorized range.
2. Feed the confirmed names into a virtual host scan against the web server address.
3. For each confirmed virtual host, run directory enumeration with technology-specific wordlists.
4. Verify each discovered path manually and record the Host header used.

Recording the Host header with every subsequent result is essential. A path found under `dev.lab.local` may not exist under `www.lab.local`, and a report that omits the Host value cannot be reproduced. Keep a separate evidence directory per virtual host.

## Operational considerations and limitations

Virtual host discovery assumes the server selects sites by name. Some servers select by port, by source address, or by the path, and those designs defeat the technique. A load balancer in front of the application may normalise the Host header before it reaches the backend, which removes the signal entirely. Version 3.7 of Gobuster warns when a proxy is used with HTTP URLs in vhost mode for exactly this reason.

Wordlist quality limits results as in every brute-force technique. A generic subdomain list covers common names but misses internal conventions such as `git-lab` or `old-portal`. Custom lists generated from naming patterns seen in your lab are often more effective. See [[Wordlists]] for list construction and normalization.

Dynamic content is a persistent source of error. A page that includes a session identifier or a timestamp changes between requests, so a comparison against the baseline may mark a default page as distinct. Measure the baseline twice before trusting the results, and repeat any candidate verification at a different time.

Rate limiting and web application firewalls affect vhost scans just as they affect directory scans. If responses turn into 429 errors, lower the thread count and add a delay. A scan that completes unusually fast with no results may have been blocked rather than clean. See [[Troubleshooting-Gobuster]].

## Summary of defensive value

The defensive lesson of virtual host discovery is that obscurity is not control. A site that is not linked from the main application is not hidden from someone who knows its name. The right response is to inventory every virtual host, remove those that are no longer needed, and apply authentication and network restrictions to the rest. Monitoring Host-header diversity and SNI values gives a measurable detection signal. Recording the baseline and each confirmed host supports both the tester's report and the defender's inventory.

## References

- [RFC 9110: HTTP Semantics — Host header](https://www.rfc-editor.org/rfc/rfc9110) — IETF, 2022. Accessed 2026-11-25.
- [RFC 6066: Transport Layer Security Extensions — Server Name Indication](https://www.rfc-editor.org/rfc/rfc6066) — IETF, 2011. Accessed 2026-11-25.
- [Gobuster repository and documentation](https://github.com/OJ/gobuster) — Jordan Drysdale and contributors, current. Accessed 2026-11-25.
- [Apache HTTP Server virtual host documentation](https://httpd.apache.org/docs/2.4/vhosts/) — Apache Software Foundation, current. Accessed 2026-11-25.
- [OWASP Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP, current. Accessed 2026-11-25.
- [curl documentation](https://curl.se/docs/manpage.html) — curl project, current. Accessed 2026-11-25.
