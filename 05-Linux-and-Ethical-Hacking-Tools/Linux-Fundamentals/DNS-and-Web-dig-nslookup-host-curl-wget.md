---
title: DNS and Web Clients - dig, nslookup, host, curl, wget
aliases:
  - dig command
  - nslookup command
  - host command
  - curl command
  - wget command
tags:
  - linux
  - command-reference
  - dns
  - web
type: command-reference
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# DNS and Web Clients: dig, nslookup, host, curl, wget

> [!info]+ Key idea
>
> `dig`, `nslookup`, and `host` query the Domain Name System to map names to addresses and read DNS records, while `curl` and `wget` transfer data over HTTP and other protocols. They are the command-line tools for the application layer of network troubleshooting and authorized reconnaissance.

DNS (Domain Name System) is the distributed database that translates human-readable names such as `www.example.com` into IP addresses. It stores several record types: A records map a name to an IPv4 address, AAAA to IPv6, CNAME to another name, MX to a mail server, NS to a name server, TXT to arbitrary text, and PTR to a name from an IP address (reverse DNS).

HTTP (Hypertext Transfer Protocol) is the protocol used by the web. A client sends a request containing a method such as GET or POST, headers, and sometimes a body; a server replies with a status code, headers, and a body. HTTPS is HTTP over TLS (Transport Layer Security), which encrypts the exchange and authenticates the server using a certificate.

```mermaid
flowchart TD
    Q["Name or URL"] --> DNS["dig, nslookup, host - DNS records"]
    Q --> HTTP["curl, wget - HTTP requests"]
    DNS --> IP["IP address"]
    IP --> HTTP
    HTTP --> RESP["Status codes and content"]
```

The diagram shows the practical relationship: DNS resolves a name to an address, and the web client then talks to that address. When a web request fails, checking DNS first tells you whether the problem is name resolution or the service itself.

---

## dig

Purpose. `dig` (Domain Information Groper) is a flexible DNS lookup tool from the ISC BIND project. It queries DNS servers directly and prints detailed responses, including the answer, authority, and additional sections. It is the preferred DNS tool for troubleshooting and for enumeration in authorized labs.

Syntax.

```text
dig [OPTION]... NAME [TYPE] [@SERVER]
```

Important options.

- `@SERVER`: query a specific DNS server by address or hostname instead of the system resolver.
- `TYPE`: the record type to request, such as `A`, `AAAA`, `MX`, `NS`, `TXT`, `CNAME`, `SOA`, `PTR`, or `ANY`.
- `-t TYPE`: an alternative way to specify the type.
- `+short`: print only the answer, which is ideal for scripts.
- `+noall +answer`: show only the answer section without the header and statistics.
- `+trace`: perform an iterative lookup starting from the root name servers, showing each delegation.
- `+recurse` / `+norecurse`: request or disable recursion. Recursion means the server queries other servers on your behalf.
- `-x ADDRESS`: perform a reverse lookup for an IP address, equivalent to querying the PTR record of the reversed name.
- `+dnssec`: request DNSSEC validation data, which helps verify the authenticity of DNS responses.
- `+subnet=ADDRESS`: send the EDNS client subnet option, which some authoritative servers use for geo-routing.
- `-p PORT`: query a non-standard port.
- `+time=SECONDS` and `+tries=N`: control timeouts and retries.
- `-f FILE`: read a list of names to query from a file, one per line.

Arguments. A name, an optional type, and an optional server prefixed with `@`. With no arguments, `dig` queries the root name servers for the `.` NS records.

Privileges. No special privileges. DNS queries use UDP port 53 and are permitted for ordinary users.

Expected output (illustrative). A query `dig example.com A +short` prints only addresses:

```text
93.184.215.14
```

A full `dig` query includes sections such as:

```text
;; QUESTION SECTION:
;example.com.                   IN      A

;; ANSWER SECTION:
example.com.            3600    IN      A       93.184.215.14

;; Query time: 24 msec
;; SERVER: 192.168.56.1#53
```

The number 3600 is the TTL (time to live) in seconds, telling caches how long to keep the answer. The output shown is illustrative; addresses and timings vary.

Practical examples.

```bash
dig example.com A +short
dig example.com MX +noall +answer
dig @1.1.1.1 example.com A
dig -x 192.168.56.10 +short
dig example.com ANY +noall +answer
dig +trace example.com
dig -f names.txt +short
```

The `ANY` query is often restricted by modern servers and may return a truncated or minimal answer. Use `+trace` to understand delegation and to detect DNS hijacking in a lab. Always query lab-owned domains or public domains for ordinary resolution practice; do not enumerate third-party infrastructure beyond authorized scope.

Common errors.

- `dig: command not found`: install `dnsutils` on Debian-based systems or `bind-utils` on Red Hat-based systems.
- `;; communications error to ... timed out`: the DNS server is unreachable or blocking queries. Check with `ping` and try another server with `@`.
- `SERVFAIL`: the server could not complete the query, sometimes due to DNSSEC validation failures.
- `NXDOMAIN`: the name does not exist. This is a valid answer, not a tool error.
- Empty `+short` output for `ANY`: many servers deliberately limit ANY responses; query specific types instead.
- Confusing the system resolver with an authoritative server: `@` changes which server answers, which can produce different results.

Security implications. DNS is a rich source of reconnaissance data: MX records reveal mail providers, TXT records may contain verification tokens or SPF (Sender Policy Framework) policy, NS records reveal name servers, and subdomain enumeration can expose forgotten services. Attackers also exploit DNS through cache poisoning, amplification, and tunneling. Defensively, DNSSEC validation protects integrity, and monitoring queries can reveal tunnelling or command-and-control patterns. Be aware that ordinary DNS queries are unencrypted and leak the names you look up to the resolver; DNS over HTTPS and DNS over TLS address this but change tooling. In labs, use your own zones and private ranges, and never perform enumeration against domains outside your authorization.

Verification. Cross-check an answer with `host` and `nslookup`, and query a second public resolver with `@`. For reverse DNS, confirm with `dig -x`. Use `dig +dnssec` to check for signed answers and the `ad` flag in the header. Compare with `/etc/resolv.conf` to see which resolver the system uses by default.

Related commands. `host` and `nslookup` are simpler DNS tools. `resolvectl` inspects systemd-resolved configuration. `whois` queries registration data. `nmap` can enumerate DNS servers in authorized labs. `curl` tests the web service at the resolved address.

Implementation differences. `dig` comes from ISC BIND and is available on GNU/Linux, BSD, and macOS with largely consistent syntax. The `+short`, `+trace`, and `+dnssec` options are stable across recent versions. BusyBox does not include dig; use `nslookup` or `host` on minimal systems. Older BIND versions used `+pfx` style options that are now obsolete. The exact illustrative output format varies by version, so scripts should use `+short`.

---

## nslookup

Purpose. `nslookup` is an older DNS query tool that works interactively or in one-shot mode. It is widely available, including on systems where `dig` is not installed, and remains common in documentation. It is considered less capable than `dig` because its output is harder to parse and its behaviour is less transparent, but it is still useful for quick checks.

Syntax.

```text
nslookup [OPTION]... [NAME] [SERVER]
```

Important options and interactive commands.

- No arguments: enter interactive mode, where you type names at a `>` prompt and use commands such as `server NAME`, `set type=MX`, `set q=ANY`, `exit`, and `help`.
- `NAME`: perform a lookup for the name using the default resolver.
- `NAME SERVER`: query a specific server.
- `-type=TYPE` or `-query=TYPE`: request a record type. `set type=TYPE` does the same in interactive mode.
- `-timeout=SECONDS`: set the query timeout.
- `-debug`: print detailed response information.
- `-vc`: use TCP instead of UDP for the query, useful for large responses.
- `-sil`: suppress initial header lines in some implementations.

Arguments. A name and optionally a server address.

Privileges. No special privileges.

Expected output (illustrative). A one-shot lookup prints the server used and the answer:

```text
Server:         192.168.56.1
Address:        192.168.56.1#53

Name:   example.com
Address: 93.184.215.14
```

Practical examples.

```bash
nslookup example.com
nslookup -type=MX example.com
nslookup example.com 1.1.1.1
nslookup -type=PTR 14.215.184.93.in-addr.arpa
nslookup
```

The last command enters interactive mode, where you can run several queries without restarting the tool. In interactive mode, type `set type=NS` followed by a domain name.

Common errors.

- `nslookup: command not found`: install `dnsutils` or `bind-utils`.
- `** server can't find NAME: NXDOMAIN`: the name does not exist, which is a valid DNS answer.
- `;; connection timed out; no servers could be reached`: the resolver is unreachable. Check connectivity and resolver configuration.
- Confusing the `Server:` line with the queried name: the first line shows the resolver that answered, not the name you asked about.
- Parsing the default output in scripts: use `dig +short` instead where available.

Security implications. nslookup reveals the same information as dig and is used similarly for reconnaissance of lab zones. Its interactive mode has historically been used to probe servers, and its output is less predictable, which makes automated misuse easier to spot but also makes auditing harder. Because it may silently use the system resolver, results can differ between machines; specify a server explicitly for reproducibility. Use it only on authorized domains and lab infrastructure.

Verification. Confirm answers with `dig` and `host` against the same server. Check `/etc/resolv.conf` or `resolvectl status` to see the default resolver. Use `-debug` when you need to see the raw response flags.

Related commands. `dig` is the more capable alternative. `host` is a simpler one-shot tool. `resolvectl` manages resolver configuration. `/etc/resolv.conf` lists name servers. `whois` for registration data.

Implementation differences. The classic `nslookup` comes from ISC BIND, but a different implementation exists in BusyBox and another in Windows. Option spelling differs: Windows uses `-type=MX`, while some Unix versions also accept `-query=MX`. Interactive commands are broadly similar. BSD systems generally ship BIND's nslookup. For scripts, prefer `dig +short` because nslookup output is not standardised.

---

## host

Purpose. `host` is a simple DNS lookup utility that converts names to addresses and addresses to names. It is designed for quick one-shot queries with concise output, making it a good choice for scripts and for beginners who do not need dig's detail.

Syntax.

```text
host [OPTION]... NAME [SERVER]
```

Important options.

- `-t TYPE`: request a specific record type, such as `MX`, `NS`, `TXT`, `SOA`, or `ANY`.
- `-a` / `-v`: equivalent to `-t ANY`, showing all common records. Many servers now restrict ANY, so results may be partial.
- `-l`: list all hosts in a zone, which requires permission from the authoritative server and is usually refused for security reasons.
- `-C`: compare the zone across all authoritative name servers, useful for spotting inconsistent delegation.
- `-W SECONDS`: set the wait time for a reply.
- `-R NUMBER`: set the number of retries.
- `-4` / `-6`: use IPv4 or IPv6 transport for the query.
- `-v`: verbose output in some versions.

Arguments. A name or an IP address, and optionally a server to query.

Privileges. No special privileges.

Expected output (illustrative). A forward lookup prints the name and address:

```text
example.com has address 93.184.215.14
example.com mail is handled by 10 mail.example.com.
```

A reverse lookup of an address prints the hostname. NXDOMAIN is reported as `Host NAME not found: 3(NXDOMAIN)`.

Practical examples.

```bash
host example.com
host -t MX example.com
host -t TXT example.com
host 192.168.56.10
host -t NS example.com 1.1.1.1
host -a example.com
```

The mail exchange example lists the servers responsible for email, which is routine during authorized reconnaissance. Treat TXT output carefully because it may contain sensitive verification tokens for domains you own.

Common errors.

- `host: command not found`: install `dnsutils` or `bind-utils`.
- `Host NAME not found: 3(NXDOMAIN)`: the name does not exist, a normal DNS result.
- `;; connection timed out`: the resolver is unreachable.
- Empty results for `-a`: the server restricts ANY queries. Use specific types.
- `-l` refused: zone transfers are restricted; this is expected and correct behaviour for well-configured servers.

Security implications. `host` exposes the same DNS data as dig, including mail servers and text records that can inform phishing or social engineering if misused. The `-l` option performs an AXFR zone transfer attempt; unauthorized zone transfers are a common misconfiguration finding, but attempting them against zones you do not own is outside authorized scope. Defensively, verify that your own zones restrict transfers to approved secondary servers. DNS data is unauthenticated unless DNSSEC is used, so treat host results as untrusted input.

Verification. Cross-check with `dig` and `nslookup` against the same server. For reverse DNS, use `dig -x`. Validate that the answer matches expectations from your own zone files in a lab.

Related commands. `dig` for detailed queries. `nslookup` for interactive queries. `whois` for registration data. `resolvectl` for resolver settings. `ping` to confirm the resolved address is reachable.

Implementation differences. `host` is part of ISC BIND's `dnsutils` and behaves consistently on GNU/Linux and BSD. BusyBox provides a different `host` applet with a smaller option set, often supporting `-t` but not `-C` or `-l`. Output wording differs between BIND versions, so prefer machine-readable alternatives for scripts. The `-a` behaviour changed in newer BIND releases because of ANY-query restrictions.

---

## curl

Purpose. `curl` transfers data using a URL. It supports many protocols, with HTTP and HTTPS being the most common, and is the standard command-line tool for testing web services, downloading files, inspecting headers, and sending requests with custom methods and bodies. Its name stands for "client for URLs".

Syntax.

```text
curl [OPTION]... URL...
```

Important options.

- `-i` / `--include`: include response headers in the output.
- `-I` / `--head`: send a HEAD request, fetching headers only without the body.
- `-X METHOD` / `--request METHOD`: use a specific HTTP method such as GET, POST, PUT, or DELETE.
- `-d DATA` / `--data DATA`: send data as the request body, which also implies POST unless `-X` overrides it.
- `-H HEADER` / `--header HEADER`: add or override a request header, for example `-H 'Content-Type: application/json'`.
- `-o FILE` / `--output FILE`: write the body to a file instead of standard output.
- `-O` / `--remote-name`: save using the filename from the URL.
- `-L` / `--location`: follow HTTP redirects.
- `-k` / `--insecure`: allow invalid TLS certificates. This disables verification and should only be used in a controlled lab with self-signed certificates.
- `--cacert FILE`: use a specific certificate authority bundle for verification.
- `-u USER:PASSWORD` / `--user`: supply credentials for HTTP Basic authentication. Use a prompt with `-u USER` to avoid putting a password on the command line.
- `-A STRING` / `--user-agent STRING`: set the User-Agent header.
- `-e URL` / `--referer URL`: set the Referer header.
- `-b COOKIE` / `-c FILE`: send cookies or save received cookies to a file.
- `-s` / `--silent`: suppress the progress meter. Add `-S` to still show errors.
- `-v` / `--verbose`: show detailed request and response information, useful for debugging TLS and redirects.
- `-w FORMAT` / `--write-out FORMAT`: print information after completion, such as `%{http_code}` or `%{time_total}`.
- `--connect-timeout SECONDS` and `--max-time SECONDS`: limit connection and total time.
- `--compressed`: request and decode compressed responses.

Arguments. One or more URLs. Options apply to all URLs.

Privileges. No special privileges. Writing to protected paths requires normal file permissions.

Expected output (illustrative). A headers-only request with `curl -I https://www.example.com` produces lines like:

```text
HTTP/2 200
content-type: text/html; charset=UTF-8
server: example-server
cache-control: max-age=86400
```

The status code 200 means success. Common codes are 301 and 302 for redirects, 403 for forbidden, 404 for not found, and 500 for server error.

Practical examples.

```bash
curl -I https://www.example.com
curl -s -o response.html https://www.example.com
curl -L -o page.html http://example.com
curl -X POST -d 'user=test&pass=dummy' http://192.168.56.20/login
curl -H 'Content-Type: application/json' -d '{"key":"value"}' http://192.168.56.20/api
curl -k -v https://192.168.56.20/
curl -s -o /dev/null -w '%{http_code}\n' https://www.example.com
```

The last command is a compact availability check that prints only the status code. Use dummy credentials and lab addresses such as `192.168.56.20` for any POST examples; never send real credentials to a target you are not authorized to test.

Common errors.

- `curl: (6) Could not resolve host`: DNS lookup failed. Check the name and resolver settings.
- `curl: (7) Failed to connect`: the service is down, firewalled, or listening on another address.
- `curl: (60) SSL certificate problem`: the certificate is invalid or self-signed. Use `--cacert` with the correct CA in production; `-k` is only for controlled labs.
- Getting HTML instead of expected JSON: check the URL, headers, and redirects with `-L` and `-v`.
- A POST being sent as GET because `-d` was omitted, or data being URL-encoded unexpectedly.
- Storing credentials in shell history when using `-u USER:PASSWORD` or `-d` with secrets. Use an environment variable or a prompt instead.

Security implications. `curl` can send arbitrary requests, which makes it useful for testing web applications and dangerous in the wrong hands. It does not automatically escape data, so injection payloads must be constructed carefully. Certificate verification is on by default and must not be disabled in production; `-k` defeats the authentication that HTTPS provides and enables man-in-the-middle attacks. Credentials in command-line arguments are visible in process listings and shell history, so prefer interactive prompts or configuration files with restricted permissions. In web security labs, use curl to validate findings manually and only against local intentionally vulnerable applications. Cookies and tokens captured by `-c` are sensitive and should be deleted after use.

Verification. Inspect the full exchange with `-v` or with Wireshark in a lab. Confirm status codes with `-w '%{http_code}'`. Compare headers from a browser and curl to detect user-agent-dependent behaviour. Verify TLS with `openssl s_client -connect HOST:443` when debugging certificates.

Related commands. `wget` for scripted downloads. `httpie` for a friendlier HTTP client. `openssl s_client` for TLS inspection. `nc` for raw socket tests. `dig` to resolve the host first. `python requests` for automated HTTP work.

Implementation differences. `curl` is a single cross-platform project available on Linux, BSD, macOS, and Windows, so options such as `-I`, `-X`, `-d`, `-H`, `-L`, `-k`, and `-w` are consistent. The default CA bundle location varies by distribution, which can cause certificate errors on minimal systems. BusyBox does not include curl; use `wget` there. Older curl versions may use `--tlsv1.2` style options where newer ones prefer `--tls-max`. Check `curl -V` when behaviour differs.

---

## wget

Purpose. `wget` downloads files from the web non-interactively. It is designed for reliability: it retries on failure, can resume partial downloads, can mirror directories recursively, and works well in scripts and on slow links. Its name comes from "World Wide Web get".

Syntax.

```text
wget [OPTION]... [URL]...
```

Important options.

- `-O FILE` / `--output-document=FILE`: write to a specific filename. Note that this overwrites the file, unlike `-o` which names the log file.
- `-o FILE` / `--output-file=FILE`: write log messages to FILE.
- `-c` / `--continue`: resume a partially downloaded file.
- `-q` / `--quiet`: suppress output.
- `--spider`: check whether a URL exists without downloading it.
- `--tries=N` / `-t N`: set the number of retries.
- `-T SECONDS` / `--timeout=SECONDS`: set the network timeout.
- `-r` / `--recursive`: follow links and download recursively. Use with care and only on authorized sites.
- `-l N` / `--level=N`: limit recursion depth.
- `-np` / `--no-parent`: do not ascend to the parent directory when recursing.
- `--no-check-certificate`: skip TLS certificate verification. Only for controlled lab use with self-signed certificates.
- `--user=USER` and `--password=PASSWORD`: provide HTTP authentication credentials, preferably through a protected configuration file rather than the command line.
- `--limit-rate=RATE`: cap download speed, for example `500k`.
- `-i FILE` / `--input-file=FILE`: read URLs from a file.
- `--accept=PATTERN` / `--reject=PATTERN`: filter downloaded files by extension.

Arguments. One or more URLs.

Privileges. No special privileges. Writing to the destination requires normal permissions.

Expected output (illustrative). A simple download prints progress lines such as:

```text
--2026-11-25 10:05:02--  http://192.168.56.20/tools.txt
Connecting to 192.168.56.20:80... connected.
HTTP request sent, awaiting response... 200 OK
Length: 1024 (1.0K) [text/plain]
Saving to: 'tools.txt'

tools.txt            100%[===================>]   1.00K  --.-KB/s    in 0s
```

The exact formatting depends on the wget version. A `--spider` check prints only the response status.

Practical examples.

```bash
wget http://192.168.56.20/file.iso
wget -O /tmp/download.bin https://example.com/file.bin
wget -c http://192.168.56.20/large.bin
wget -q --spider http://192.168.56.20/
wget -r -l 2 -np http://192.168.56.20/docs/
wget -i urls.txt
```

Recursive downloads must only target systems you own or are authorized to test. Downloading from public sites at high volume or recursively can be abusive and may violate terms of service.

Common errors.

- `wget: unable to resolve host address`: DNS failure. Check the name and resolver.
- `ERROR 403: Forbidden`: the server denies access. Check permissions, user agent, and robots policy.
- `ERROR 404: Not Found`: the URL is wrong or the resource was removed.
- `ERROR: cannot verify ... certificate`: certificate validation failed. Use the correct CA bundle in production; `--no-check-certificate` only in a lab.
- Confusing `-O` and `-o`: `-O` names the downloaded content file, `-o` names the log file.
- A resumed download becoming corrupt if the server does not support range requests. Verify with a checksum.

Security implications. `wget` retrieves content that may be malicious; never execute a downloaded binary or script without inspecting it. Recursive mirroring can inadvertently copy sensitive pages if pointed at an authenticated area, and saved cookies or credentials may be stored in files such as `.wget-hsts` or configuration. TLS verification should remain enabled outside labs. Attackers use wget to download tools onto a compromised host, so an unexpected download command in process history can be a detection signal. In labs, verify downloads by hash and keep them in a dedicated directory.

Verification. Compare the downloaded file's checksum with the published value using `sha256sum`. Use `wget --spider -S` to inspect headers without downloading. Confirm the file type with `file` before opening. After a resume, check the final size with `stat`.

Related commands. `curl` is more flexible for API work. `aria2c` supports multi-connection downloads. `rsync` transfers files efficiently over SSH. `scp` and `sftp` copy files securely. `sha256sum` verifies integrity.

Implementation differences. GNU Wget is the standard implementation on GNU/Linux and supports the options listed. BusyBox includes a smaller `wget` applet that supports `-O`, `-q`, `-c` in some builds, and basic HTTP/HTTPS, but not recursion or many long options. BSD systems typically use GNU Wget from packages. Wget2 is a separate rewrite with different option names. Check `wget --version` before relying on advanced options.

---

## Cross-cutting notes for this group

Resolving before connecting. A web failure often starts with DNS. Check with `dig NAME +short` first, then `ping -c 2 ADDRESS`, then `curl -I` to the address with a Host header if needed. This sequence isolates name-resolution problems from service problems.

Lab-only testing. All web requests that involve POST data, custom headers, self-signed certificates, or directory enumeration must target local intentionally vulnerable applications such as DVWA or Juice Shop running in your own VM at an address like `192.168.56.20`. Use dummy credentials such as `test`/`dummy`. Never point these commands at third-party systems.

Credentials and history. Commands that embed passwords appear in shell history and process listings. Prefer interactive prompts, environment variables read from a protected file, or a tool-specific configuration with mode 600. Delete captured cookie jars after use.

## Related commands

- [[Network-ip-ss-ping-traceroute-tracepath]] for the lower-layer connectivity checks that precede DNS and web tests.
- [[Netcat-and-tcpdump-Commands]] for raw socket tests and packet capture of these exchanges.
- [[Text-Processing-grep-sed-awk]] for parsing the output of these tools in pipelines.
- [[Package-Management-APT]] for installing the DNS and web client packages from official repositories.

## References

- [ISC BIND 9 documentation: dig](https://kb.isc.org/docs/isc-bind-9-documentation) — Internet Systems Consortium, current. Accessed 2026-11-25.
- [RFC 1035: Domain Names - Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF, 1987. Accessed 2026-11-25.
- [curl documentation](https://curl.se/docs/) — curl project, current. Accessed 2026-11-25.
- [GNU Wget manual](https://www.gnu.org/software/wget/manual/wget.html) — Free Software Foundation, current. Accessed 2026-11-25.
- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) — IETF, 2022. Accessed 2026-11-25.
- [RFC 9113: HTTP/2](https://www.rfc-editor.org/rfc/rfc9113) — IETF, 2022. Accessed 2026-11-25.
- [Linux man-pages: resolv.conf(5)](https://man7.org/linux/man-pages/man5/resolv.conf.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [BusyBox command list](https://busybox.net/downloads/BusyBox.html) — BusyBox Project, current. Accessed 2026-11-25.
