---
title: Web Server Logs
aliases:
  - HTTP Access Logs
  - Web Log Analysis
tags:
  - digital-forensics
  - log-analysis
  - web
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Log Sources
---

# Web Server Logs

> [!info]+ Key idea
>
> Web server logs record requests received by a web service. They show an address, a path, a status code, and a time. They reveal probing and data access, but they record what the server observed, not who sent the request.

## 1. Fundamentals

### What web server logs are

A web server log is a record of a Hypertext Transfer Protocol request. The server writes the record after it handles the request. The record usually contains the client address, the time, the requested method and path, the response status code, the response size, the referrer, and the user agent. Popular servers include Apache HTTP Server, Nginx, and Internet Information Services, abbreviated IIS.

The two main log types are access logs and error logs. An access log records requests. An error log records server problems such as configuration errors, missing files, and upstream failures. Both matter. An access log may show a request for a vulnerable path. An error log may show that an exploit attempt caused a crash.

### Why web logs matter

Web logs often provide the earliest evidence of an attack. A scanner sends many requests in a short time. A brute-force tool posts many login forms. A data theft tool requests many records. Each action creates request lines. The pattern of lines can reveal the tool and the goal.

Web logs also support scope decisions. If an attacker accessed only public pages, the impact differs from a case where an administrator endpoint was reached. Status codes help distinguish success from failure. A request that returned 200 succeeded. A request that returned 403 was refused. A request that returned 404 found nothing. These codes are observations. They do not prove what the attacker saw on another device.

### Terminology

A method is the action requested, such as GET or POST. A Uniform Resource Identifier, abbreviated URI, identifies the resource. A status code is a three-digit number that describes the response. A user agent is a string sent by the client that claims a browser or tool identity. A referrer is the address of a page that linked to the request. A reverse proxy is a server that forwards requests to a backend. A content delivery network, abbreviated CDN, is a distributed service that serves content from edge locations.

### Status codes in brief

Status codes fall into groups. The 2xx group means success. The 3xx group means redirection. The 4xx group means a client error. The 5xx group means a server error. Common codes include 200 for success, 301 for a permanent redirect, 403 for forbidden, 404 for not found, 405 for a method not allowed, and 500 for an internal server error.

An investigator must be careful with interpretation. A 404 response may mean the path did not exist. It may mean the server hid a real path. A 403 response may mean access control worked. It may mean the attacker lacked a cookie for a session that later succeeded. Always read the sequence, not one line.

### A simple example

A combined-format access line looks like this.

```text
192.0.2.55 - - [27/Nov/2026:09:14:22 +0000] "GET /admin HTTP/1.1" 403 1234 "https://example.com/" "Mozilla/5.0"
```

The client address is `192.0.2.55`. The request is a GET for `/admin`. The status is 403. The response size is 1234 bytes. The referrer and the user agent follow. This line supports the statement that the server returned a forbidden response to that address at that time. It does not prove that a person typed the address. A scanner, a proxy, or a compromised host may have sent it.

> [!warning]+ Address attribution
>
> The client address in a web log is the address seen by the server. A reverse proxy may replace it with its own address. A CDN may hide the original client. Check the forwarding configuration before attributing an address to a person.

### Historical background

Early web servers wrote a simple line with an address and a requested file. The Common Log Format standardized the core fields. The Combined Log Format added the referrer and user agent. IIS introduced a verbose W3C Extended format with many optional fields. Modern applications often write JSON logs. An investigator will meet all of these formats.

## 2. Technical Internals

### Common Log Format

The Common Log Format, abbreviated CLF, has seven fields separated by spaces. They are the client address, an identity field that is usually a hyphen, an authenticated user that is usually a hyphen, the timestamp in brackets, the request in quotes, the status code, and the response size. The timestamp includes a timezone offset. A hyphen means the field was not available.

```text
192.0.2.55 - alice [27/Nov/2026:09:14:22 +0000] "POST /login HTTP/1.1" 200 512
```

This line shows an authenticated user named alice. The POST request returned success with 512 bytes. The identity field remains a hyphen.

### Combined Log Format

The Combined Log Format adds two quoted fields after the size. The first is the referrer. The second is the user agent. These fields help identify crawlers and tools. A user agent that claims an old browser but sends modern headers may be a script. A referrer that points to a search result may show how a user found a page. Both fields are client-controlled and can be forged.

### W3C Extended and IIS format

IIS writes a header line that begins with `#Fields:` and lists the field names. Subsequent lines contain values in the same order. Common fields include date, time, client IP, method, URI stem, URI query, status, substatus, bytes sent, bytes received, user agent, and referrer. IIS splits status into a main code and a substatus. A status of 401 with substatus 2 means authentication failed because of bad credentials.

The header line is essential. Without it, a parser cannot know the column order. Preserve the header when collecting logs. A log file without its header is harder to interpret.

### JSON and structured formats

Some servers write JSON Lines. Each line is a JSON object with named fields. This removes ambiguity about column order. Nested objects can carry request headers and response timing. JSON logs are easy to load into analysis tools. They are also larger than CLF lines.

The table below compares the four common formats. It shows what an investigator gains and loses with each.

| Format | Fields | Timestamp style | Parser difficulty | Notes |
|---|---|---|---|---|
| Common Log Format | Address, user, time, request, status, size | Day/month/year with offset | Low | No referrer or agent |
| Combined Log Format | CLF plus referrer and agent | Day/month/year with offset | Medium | Quoted fields need care |
| W3C Extended | Configurable columns | Date and time often separate | Medium | Header line is essential |
| JSON Lines | Named fields, often nested | Usually ISO 8601 | Low | Larger files, richer data |

A forensic examiner should keep the raw line alongside parsed fields. Parsing can lose detail. A user agent with an odd character may be important. A query string with encoded data may reveal an attack. Keep the original text in the timeline.

### Query strings and encoded paths

The request field contains a path and often a query string. A query string starts with a question mark and holds parameters. An attacker may place commands or identifiers there. A path may contain percent-encoded characters. Decoding them can reveal traversal attempts or hidden resources.

Preserve both forms. Store the raw path and a decoded version. A decoder can change meaning, so the raw text remains the evidence. When a request contains a long encoded string, note its length. Long strings often indicate an attempt to overflow a parser.

### Request lifecycle and logging point

A request passes through several stages. The server accepts a connection. It parses headers. It applies routing rules. It may forward the request to an application. It receives a response. It writes a log line. The line is written near the end of the process. If the server crashes before writing, no line appears. If a proxy handles the request, the backend may write a different line with the proxy address.

```mermaid
flowchart TD
  C["Client sends request"] --> P["Reverse proxy or CDN"]
  P --> S["Web server accepts request"]
  S --> A["Application processes request"]
  A --> R["Server builds response"]
  R --> L["Access log line written"]
  R --> E["Error log on failure"]
  L --> W["Rotated and compressed file"]
  E --> W2["Error log file"]
```

The diagram shows that one request may produce records at several layers. The proxy log, the access log, and the error log may all describe the same request. An investigator should collect all three. Differences between them reveal routing and failures.

### Storage paths and rotation

Apache on Debian writes to `/var/log/apache2/access.log` and `error.log`. Apache on Red Hat family hosts writes to `/var/log/httpd/`. Nginx writes to `/var/log/nginx/access.log` and `error.log`. IIS writes to `%SystemDrive%\inetpub\logs\LogFiles\` with a directory per site. Each server has its own rotation policy. Apache often uses `logrotate`. IIS can rotate by time or size.

Rotation produces files such as `access.log.1` and `access.log.2.gz`. IIS uses dated directories. An investigator must collect every version. The incident window may cross a rotation boundary.

### Fields that matter most

The client address supports network correlation. The timestamp supports timeline work. The method and path reveal intent. The status reveals the outcome. The response size reveals whether data was returned. The user agent may identify a tool. The referrer may show entry point. The query string may contain parameters used by an application. Keep all of them. Do not reduce a log to only addresses and status codes.

## 3. Forensic Analysis

### Observable evidence

The investigator observes request lines and error lines. Patterns matter more than single records. A high rate of 404 responses from one address suggests scanning. A sequence of POST requests to a login path suggests credential guessing. A GET request for a large export endpoint followed by a large response size suggests data access.

Error lines may show stack traces or module names. A request that triggers a 500 error repeatedly may indicate exploit testing. A request with a strange path containing encoded characters may indicate an attempt to bypass validation.

### Artifact creation and storage

The server writes the line after handling the request. Rotation renames files. Compression changes bytes. A central logger copies lines off-host. A reverse proxy may generate its own line. Each step changes the evidence. The access log is a record by the server. It is not an independent record of the client's intent.

### Recording web log evidence

Record an identifier for each log file. Note the source path, the site name, the server software and version, the collector, the acquisition date, the timezone of the server, and the hash of the working copy. The server version matters because default formats change. Store the record with the chain-of-custody material in `02-Chain-of-Custody/`.

Also record the proxy and CDN topology. A diagram that shows which address the server sees is more useful than a paragraph. If the site uses a CDN, record the provider and the retention period. The provider's logs may be the only source of client addresses.

### Worked interpretation example

An access log shows ten requests for `/wp-login.php` from one address in five seconds. Seven return 403. Three return 200. An error log shows no entries. A firewall record shows a session from the same address during the same window. The observations support the statement that the server recorded those requests and outcomes. The interpretation is that a credential attack may have succeeded on three attempts. The assumption is that a status of 200 on that path means a valid login. That assumption needs testing. Check the application's authentication log. Check whether the session identifier changed. Ask whether the account owner recognizes the activity.

Alternative explanations exist. The requests may come from a monitoring tool. The 200 responses may be a login page that always returns success. The firewall session may belong to a different user behind the same address. State these alternatives before calling the event an intrusion.

### Recovery method

Work on a copy. Collect access logs, error logs, proxy logs, and application logs. Decompress copies of archives. Parse each format with a matching parser. Normalize timestamps to UTC. Sort by time. Group by client address. Count status codes. Look for bursts.

A parser must handle quoted fields because a user agent may contain spaces. A simple split on spaces fails. Use a regular expression that respects quotes. Validate the parser by comparing parsed line counts with total line counts. See the practical section below.

### Supported and unsupported conclusions

A log line supports a statement about a request that the server handled. A POST to `/login` with status 200 supports the statement that the server returned success for that request. It does not prove that the credentials were correct in an application sense. It does not prove that a person submitted the form. Automation can send the same request.

A log line does not prove that no other requests occurred. The server may have crashed before writing. A proxy may have absorbed a request. Rotation may have removed the file. The absence of a log event does not prove an action did not occur.

### Alternative explanations

A burst of 404 responses may be a broken link in a page. It may be a scanner. A large response may be a normal report download. It may be data theft. A strange user agent may be a privacy tool. It may be a script. Check the wider sequence and ask the site owner before concluding.

### Reliability and limitations

Web logs are reliable when logging is enabled and the server is healthy. They weaken when a reverse proxy hides the client address. They weaken further when a CDN terminates connections. In that case, the server logs the edge node, not the real client. The edge provider's logs may hold the true address. Ask for them early because provider retention is often short.

Timestamps include an offset in CLF. IIS writes date and time separately, often in local time. Record the server timezone. Normalize to UTC before joining with other sources.

### Correlation

Join web logs to firewall flows by address and time. Join to DNS logs by hostname and time. Join to authentication logs by user name when the application performs its own login. Join to `[[Application-Logs]]` for application-level detail. See `[[Event-Correlation]]` for methods.

## 4. Practical Implementation

### Command-line inspection

The following commands are read-only on working copies.

```bash
# Count requests by status code in a combined access log
awk '{print $9}' access.log | sort | uniq -c | sort -nr
```

`awk` prints the ninth field, which is the status code in CLF. `sort` groups values. `uniq -c` counts them. The final `sort -nr` orders by count. Expected output is a list of counts and codes. Interpret it as a distribution of responses, not as proof of attack.

```bash
# Find requests from one address across rotated logs
zgrep -h '192.0.2.55' /var/log/nginx/access.log* | head -n 50
```

`zgrep` handles compressed archives. The pattern matches the address anywhere in the line. `head` limits output. A large result may indicate scanning or a heavy user.

```powershell
# Select failed IIS requests from a working copy
Import-Csv -Path 'C:\work\iis.log' -Delimiter ' ' |
    Where-Object { [int]$_.sc -ge 400 } |
    Select-Object -First 25 date, time, 'c-ip', 'cs-method', 'cs-uri-stem', sc
```

`Import-Csv` reads a delimited file. The `Where-Object` clause selects status values of 400 or higher. Field names come from the IIS header. Expected output is a table of failed requests. Verify the field names against the header in the case file.

### Parsing combined logs with Python

The script below parses Combined Log Format lines. It normalizes the timestamp, extracts the address, method, path, status, size, referrer, and user agent. It writes a CSV timeline.

```python
import csv
import re
from datetime import datetime, timezone

COMBINED_RE = re.compile(
    r'^(?P<ip>\S+)\s+\S+\s+(?P<user>\S+)\s+'
    r'\[(?P<time>[^\]]+)\]\s+'
    r'"(?P<method>[A-Z]+)\s+(?P<path>\S+)(?:\s+(?P<proto>[^"]+))?"\s+'
    r'(?P<status>\d{3})\s+(?P<size>\S+)'
    r'(?:\s+"(?P<referrer>[^"]*)"\s+"(?P<agent>[^"]*)")?'
)


def parse_line(line):
    match = COMBINED_RE.match(line.rstrip('\n'))
    if not match:
        return None
    parts = match.groupdict()
    raw_time = parts['time']
    stamp = ''
    try:
        parsed = datetime.strptime(raw_time, '%d/%b/%Y:%H:%M:%S %z')
        stamp = parsed.astimezone(timezone.utc).isoformat()
    except ValueError:
        stamp = ''
    return {
        'time_utc': stamp,
        'address': parts['ip'],
        'user': parts['user'] if parts['user'] != '-' else '',
        'method': parts['method'],
        'path': parts['path'],
        'status': parts['status'],
        'size': parts['size'],
        'referrer': parts['referrer'] or '',
        'agent': parts['agent'] or '',
    }


def build_csv(paths, output_path):
    rows = []
    for path in paths:
        with open(path, 'r', encoding='utf-8', errors='replace') as handle:
            for line in handle:
                row = parse_line(line)
                if row:
                    rows.append(row)
    rows.sort(key=lambda r: r['time_utc'])
    with open(output_path, 'w', newline='', encoding='utf-8') as handle:
        writer = csv.DictWriter(handle, fieldnames=list(rows[0].keys()))
        writer.writeheader()
        writer.writerows(rows)
    return len(rows), len(rows)


if __name__ == '__main__':
    count, total = build_csv(['access.log', 'access.log.1'], 'web_timeline.csv')
    print(f'Parsed {count} of {total} input lines')
```

Objective: convert combined-format access logs into a sorted CSV. Dependencies: Python 3 standard library. Installation: none. Structure: `COMBINED_RE` uses named groups to respect quoted fields. `parse_line` converts the timestamp to UTC and builds a dictionary. `build_csv` reads several files, sorts rows, and writes CSV. Execution: place copies of the logs in a working directory and run the script. Expected output: a count of parsed lines. Interpretation: if parsed count is much lower than the total, the format differs from the pattern. Inspect rejected lines. Limitations: the regex does not handle escaped quotes inside a user agent. The size field may be a hyphen for zero bytes. Evidence integrity: input is read only. Validation status: NOT_TESTED.

### Filtering and status analysis

The functions below group rows by address and identify high error rates. They operate on the dictionaries produced above.

```python
from collections import Counter


def errors_by_address(rows):
    counts = Counter()
    for row in rows:
        if row['status'].startswith('4') or row['status'].startswith('5'):
            counts[row['address']] += 1
    return counts


def burst_addresses(rows, threshold=20):
    return [ip for ip, count in errors_by_address(rows).items()
            if count >= threshold]
```

`Counter` tallies values. `errors_by_address` counts 4xx and 5xx responses per address. `burst_addresses` returns addresses above a threshold. The threshold should come from a baseline. A fixed number is not a finding by itself. The output is a list of addresses for manual review.

### JSON output

```python
import json

def write_jsonl(rows, output_path):
    with open(output_path, 'w', encoding='utf-8') as handle:
        for row in rows:
            handle.write(json.dumps(row, sort_keys=True) + '\n')
```

Each line becomes a JSON object. A SIEM can index each line independently. Keep the output in the working directory. Record the parser version with the case notes.

### Parsing IIS logs

IIS logs begin with a header that names the columns. A parser must read that header before interpreting rows. The script below reads an IIS log that uses a single space as a delimiter. It maps values to names from the header.

```python
import csv

def parse_iis(path, output_path):
    fields = []
    rows = []
    with open(path, 'r', encoding='utf-8', errors='replace') as handle:
        for line in handle:
            line = line.rstrip('\n')
            if line.startswith('#Fields:'):
                fields = line.split(':', 1)[1].strip().split(' ')
                continue
            if line.startswith('#'):
                continue
            values = line.split(' ')
            if not fields or len(values) != len(fields):
                continue
            rows.append(dict(zip(fields, values)))
    with open(output_path, 'w', newline='', encoding='utf-8') as handle:
        writer = csv.DictWriter(handle, fieldnames=list(rows[0].keys()))
        writer.writeheader()
        writer.writerows(rows)
    return len(rows)
```

`parse_iis` reads the `#Fields:` line and stores column names. It skips other comment lines. It zips names with values for each row. It writes CSV. Expected output is a count of parsed rows. Limitations: IIS may use a different delimiter, and fields may contain spaces only when quoted. Check the actual file. Validation status: NOT_TESTED.

## 5. Advanced Topics

### Automation and large-scale processing

A busy site produces millions of lines per day. Analysts use log shippers and indexes. Normalize fields at ingest. Keep the original files for reference. Track the number of lines received per site per hour. A sudden drop may mean logging stopped.

Baselines help. Learn the normal request rate and status distribution. Alert on a large change. A scanner may send thousands of 404 responses in minutes. A credential attack may spike POST requests to one path. Keep the baseline versioned with the site configuration.

### Reverse proxies and content delivery networks

A reverse proxy sits in front of a web server. The server may log the proxy address for every request. Many proxies add an `X-Forwarded-For` header with the original address. Some servers can be configured to log that header. An investigator must read the configuration to know which address appears in the log.

A CDN terminates connections at edge nodes. The origin server sees edge addresses. The provider's logs hold the client address. Request those logs early. Retention can be days rather than months. Record the request time and the provider case number.

### Anti-forensic indicators

Indicators include a gap in request times, a log level changed to reduce detail, a log path redirected, and a user agent that mimics a common browser. An attacker with host access may delete access logs. Compare with proxy logs and network flows. A request that appears in the firewall record but not in the access log deserves attention. The absence of a log event does not prove the request did not occur.

### Encoding attacks

Attackers use URL encoding to hide paths. A request for `%2e%2e/` may represent a traversal attempt. A parser that decodes paths can reveal the intent. Keep both the raw path and the decoded path in the timeline. A decoder may change meaning, so preserve the original text.

### Cloud and hybrid web logs

Cloud providers write access logs to storage buckets or monitoring services. Fields differ from on-premises logs. A provider log may include a request identifier that links to other provider events. Preserve it. See `[[Cloud-Audit-Logs]]`. Export logs to durable storage at case start.

### Error logs as a separate source

An access log records the response. An error log records why a request failed. A request that returns 500 will appear in both. The error log may name the module that failed and the file that caused it. During exploit testing, an attacker may trigger errors repeatedly. The error log can reveal which vulnerability was probed.

Collect error logs with the same care as access logs. They often contain stack traces with internal paths. Those paths help link a web attack to a file artifact on disk. They may also contain sensitive data. Restrict access to the working copy.

### Timing analysis

Response times in a log may reveal automated tools. A human browsing a site produces irregular gaps. A script produces nearly identical gaps. Compute the difference between consecutive timestamps for one address. A low variance suggests automation. This is a lead, not a finding. A monitoring tool also produces regular requests.

## Common mistakes to avoid

Do not split a combined log line on spaces. Quoted fields contain spaces and will break the parse. Do not assume the address is the client. Check proxy configuration. Do not treat a 404 response as proof that a resource was absent. Do not ignore error logs. Do not collect only the active file. Rotation archives often hold the incident window.

## Summary

Web server logs record requests with an address, a path, a status, and a time. Common formats include CLF, Combined, W3C Extended, and JSON. Parsing needs a quote-aware regular expression and UTC normalization. Correlate with proxy, firewall, DNS, and application evidence. Status codes and user agents are observations. Attribution requires independent support. Absence of a line does not prove absence of a request.

## References

- [Apache HTTP Server Log Files](https://httpd.apache.org/docs/2.4/logs.html) — Apache Software Foundation. Accessed 2026-11-27.
- [Nginx log module documentation](https://nginx.org/en/docs/http/ngx_http_log_module.html) — Nginx. Accessed 2026-11-27.
- [IIS W3C Extended Log File Format](https://learn.microsoft.com/en-us/previous-versions/windows/desktop/legacy/aa384140(v=vs.85)) — Microsoft. Accessed 2026-11-27.
- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) — IETF. June 2022. Accessed 2026-11-27.
- [NIST SP 800-92, Guide to Computer Security Log Management](https://csrc.nist.gov/pubs/sp/800/92/final) — NIST. September 2006. Accessed 2026-11-27.
- [Python re module documentation](https://docs.python.org/3/library/re.html) — Python Software Foundation. Accessed 2026-11-27.
- [OWASP Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
