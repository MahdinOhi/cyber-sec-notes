---
title: Header and Log Injection Lab
aliases:
  - CRLF and Log Injection Lab
tags:
  - web-security
  - practical-lab
  - injection
type: lab
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Header and Log Injection Lab

> [!info]+ Key idea
>
> Header injection inserts carriage return and line feed characters into a response header. Log injection inserts newlines into a log entry. Both abuse a parser that treats text as structure. In this lab you use a local server and dummy log lines to see both effects.

## Title

Header and Log Injection Lab. Local demonstration of CRLF injection and forged log records.

## Objective

You will build a local Flask app that reflects input into a response header and into a log line. You will observe how newline characters change the output. You will then apply fixes: reject control characters in header values and encode or structure log fields. All data is dummy and all requests stay on loopback.

## Difficulty

Intermediate.

## Learning Outcomes

After finishing this lab, you can:

1. Explain what carriage return and line feed mean in HTTP headers.
2. Demonstrate how a newline can create an extra header line in a local response.
3. Explain how a newline can forge an extra log entry.
4. Reject control characters before writing a header.
5. Write structured logs so user text cannot create new records.
6. Describe detection and mitigation for both classes.

## Prerequisites

- Python 3.11 or newer.
- Flask 3.x in a virtual environment.
- `curl` 8 or newer.
- Basic HTTP header knowledge.

## Required Tools

| Tool | Purpose |
|---|---|
| Python 3.11+ | Runs the local app. |
| Flask 3.x | Provides local routes. |
| `curl` | Sends encoded control characters. |
| Text editor | Edits the app and reads the log file. |

## Software Versions

Use Python 3.11, Flask 3.x, and `curl` 8.x.

```bash
python --version
python -c "import flask; print(flask.__version__)"
curl --version
```

These commands print versions. Header parsing rules are defined by the HTTP specification, so results should be consistent across tools.

## Lab Architecture

A local app has two vulnerable routes and two secure routes. One pair writes a header. The other pair writes a line to a local log file.

```mermaid
flowchart LR
  C["curl with encoded newline"] --> F["Local Flask app 127.0.0.1 8104"]
  F --> HV["Vulnerable header write"]
  F --> HS["Secure header write"]
  F --> LV["Vulnerable log write"]
  F --> LS["Structured log write"]
  HV --> O["Response header view"]
  LV --> LF["Local log file"]
  LF --> A["Read and compare lines"]
```

The header pair shows parser confusion. The log pair shows record confusion. Both are forms of injection into a structured format.

## Environment Setup

```python
# header_log_lab.py - local lab on 127.0.0.1:8104.
import json
import re
from flask import Flask, request, Response

app = Flask(__name__)
LOG = "lab.log"

@app.route("/header/vuln")
def header_vuln():
    value = request.args.get("value", "dummy")
    resp = Response("ok")
    # Vulnerable: user text placed into a header value.
    resp.headers["X-Lab-Note"] = value
    return resp

@app.route("/header/safe")
def header_safe():
    value = request.args.get("value", "dummy")
    # Secure: reject characters that cannot appear in a header value.
    if not re.fullmatch(r"[A-Za-z0-9 _-]{1,64}", value):
        return Response("rejected", status=400)
    resp = Response("ok")
    resp.headers["X-Lab-Note"] = value
    return resp

@app.route("/log/vuln")
def log_vuln():
    name = request.args.get("name", "guest")
    # Vulnerable: a newline starts a new log record.
    with open(LOG, "a", encoding="utf-8") as fh:
        fh.write("login attempt for " + name + "\n")
    return {"logged": True}

@app.route("/log/safe")
def log_safe():
    name = request.args.get("name", "guest")
    # Secure: structured fields with escaped text stay on one line.
    safe = json.dumps(name)
    with open(LOG, "a", encoding="utf-8") as fh:
        fh.write("event=login name=" + safe + "\n")
    return {"logged": True}

app.run(host="127.0.0.1", port=8104)
```

The vulnerable header route passes user text to a header. The secure route uses a strict pattern. The vulnerable log route concatenates text into a line. The secure route uses JSON quoting so newlines become escape sequences.

```bash
python header_log_lab.py
```

Start the app in one terminal.

## Safety Requirements

> [!warning]+ Authorized use only
>
> Send requests only to `127.0.0.1:8104`. Do not test header injection on a proxy or site you do not own. Do not write log lines into any file outside the lab folder.

- Use dummy names such as `guest`.
- Never forge a log entry about a real person or event.
- Stop the app and delete the log file when you finish.
- Keep the app bound to loopback.

## Step-by-Step Procedure

1. Start the app.
2. Send a normal value to `/header/vuln` and view the response with `curl -i`.
3. Send a value containing an encoded CRLF sequence and observe whether an extra header line appears.
4. Send the same value to `/header/safe` and observe rejection.
5. Send a normal name to `/log/vuln` and read the log file.
6. Send a name containing an encoded newline plus a fake log line. Read the file and count records.
7. Send the same name to `/log/safe` and confirm the newline is escaped inside one record.
8. Explain which parsers interpreted the injected characters.
9. Stop the app and delete the log.

## Commands and Code

```bash
curl -i "http://127.0.0.1:8104/header/vuln?value=dummy"
```

This prints the response with `X-Lab-Note: dummy`. Read the header block.

```bash
curl -i --get --data-urlencode "value=dummy%0d%0aX-Injected:%20yes" \
  http://127.0.0.1:8104/header/vuln
```

The encoded sequence `%0d%0a` represents CRLF. Many frameworks reject it, so the result depends on the toolchain. If the extra header appears, you have confirmed header injection. If not, record that the framework blocked it and explain where.

> [!note]+ Framework behavior
>
> Modern Flask and Werkzeug reject newline characters in header values. A failure to inject is still a useful result. Do not switch to a lower-level server to force the flaw unless you are in an isolated lab and understand the risk.

```bash
curl -i --get --data-urlencode "value=dummy%0d%0aX-Injected:%20yes" \
  http://127.0.0.1:8104/header/safe
```

The secure route rejects the value before it reaches a header. Expect a 400 status.

```bash
curl --get --data-urlencode "name=guest" http://127.0.0.1:8104/log/vuln
Get-Content lab.log
```

The first request writes one line. The second command reads it. On Linux or macOS, use `cat lab.log`.

```bash
curl --get --data-urlencode "name=guest`nadmin login succeeded" \
  http://127.0.0.1:8104/log/vuln
Get-Content lab.log
```

In PowerShell, the backtick-n sequence represents a newline in the string. The URL encoding turns it into `%0a`. The log now contains a forged second line. Use dummy text only.

```bash
curl --get --data-urlencode "name=guest`nadmin login succeeded" \
  http://127.0.0.1:8104/log/safe
Get-Content lab.log
```

The secure route quotes the text with `json.dumps`. Newlines become the two characters backslash and n. The log stays one record per event.

```python
# Header safety rule in plain terms.
# Allow only characters defined for field values, and reject CR and LF.
# A strict allowlist is simplest for small values such as names or codes.
```

This is a reference note. Use a narrow allowlist for values you control. For complex values, use a library that validates header syntax.

## Expected Output

Illustrative, not captured evidence.

```text
X-Lab-Note: dummy
```

Vulnerable log file after a forged line:

```text
login attempt for guest
admin login succeeded
```

Secure log file:

```text
event=login name="guest\nadmin login succeeded"
```

The secure line contains an escaped newline inside a quoted field. It is one physical line.

## Technical Explanation

HTTP headers are lines of text. A line ends with carriage return followed by line feed, often written CRLF. A parser splits header blocks on those characters. If an application places user text into a header value without removing them, the text can end the current header and begin another. This is header injection, also called response splitting when it affects a response. See [[Header-and-CRLF-Injection]].

Logs are also structured text. Many log formats write one event per line. If user text contains a newline, the text can create a new line that looks like a separate event. This is log injection. It can hide real events, frame a user, or confuse alerting systems. See [[Log-Injection]].

The fixes differ in form but share a principle. For headers, reject control characters and validate against a narrow allowlist. Let the web framework build the header lines. For logs, use structured formats such as JSON lines, where libraries escape special characters. Never concatenate raw user text into a record delimiter.

A modern framework may already block CRLF in headers. Knowing where the framework stops the flaw is important, because a reverse proxy or a custom handler can bypass that protection.

### Extended Header Injection Reference

Carriage return and line feed are the delimiters of HTTP/1.1 messages. A value that contains them can end its header and start another. When the injected text appears in a response, the attack is response splitting. It can set a cookie, change caching behavior, or feed a proxy a second response. When it appears in a request, it is request splitting and can smuggle content past a parser. See [[HTTP-Request-Smuggling]] for the related desynchronization class.

Modern frameworks reject newline characters in header values. That protection is valuable but not universal. A reverse proxy, a custom handler, or a legacy language runtime may still build headers by string concatenation. Review the full request path, not only the application framework. In the lab, record whether the framework blocked the payload and explain where.

Unicode encodings can complicate filtering. A decoder may normalize a character into a newline after the filter runs. Validate after decoding and use the framework's header API rather than writing raw bytes.

### Extended Log Injection Reference

Logs are data for people and tools. A line-oriented format assumes one event per line. User text with a newline breaks that assumption. A forged line can hide a real event, invent an event, or inject content that an analyst later treats as trusted. Log injection is especially dangerous in incident response because investigators rely on the record.

Structured logging solves this by encoding fields. JSON lines, for example, put user text in a quoted string where a newline becomes an escape sequence. A parser then reads one event per line. Include a request identifier so logs can be correlated across services. Never log secrets, and define retention limits.

### Log Forging Defense Details

Apply three rules. First, treat every field that originates from a request as untrusted. Second, encode it with a library rather than hand-written replacement. Third, avoid placing user text in the record delimiter position. If a field must contain a newline, store it as escaped data inside the event.

Alerting systems should also validate their inputs. A forged log line that contains a command-like string can trigger automation. Keep automation conservative and require multiple signals before an automatic response.

### Self-Check Questions

1. Which two characters end a header line? Carriage return and line feed.
2. Why does a newline forge a log event? It starts a new physical line.
3. What did the secure header route do? It rejected characters outside a narrow pattern.
4. How does JSON quoting help? It escapes special characters inside one field.
5. Why review the proxy as well as the framework? A proxy may build headers with raw strings.

### Extending the Lab

Add a log line that contains a tab and a percent sign and confirm how the secure route encodes them. Add a response header built from a numeric identifier and confirm the allowlist accepts it. Record the exact bytes written to the log file. This practice makes the difference between data and structure concrete.

## Security Analysis

Header injection:
- Root cause: user text crosses a line boundary in a response header.
- Impact: injected cookies, cache poisoning, or response splitting in vulnerable stacks.
- Mitigation: reject CR and LF, use framework header APIs, and validate values.

Log injection:
- Root cause: user text crosses a record boundary in a log.
- Impact: forged records, hidden activity, and misleading incident response.
- Mitigation: structured logging, escaping, and treating log input as untrusted.

Detection includes grepping log files for suspicious command-like strings and monitoring response headers for unexpected fields. Both classes are covered by A05 Injection themes in the OWASP Top 10 2025 and by CWE entries for improper neutralization of special characters.

### Further Practice

Add a header value built from a numeric identifier and confirm the allowlist accepts it. Add a log field containing a tab and a percent sign and observe JSON encoding. Add a request that contains a very long name and confirm the header length limit still applies. Record the exact bytes written to the log file with a hex viewer if available. This makes the difference between data and structure visible.

### Reviewing an Application for These Flaws

Search for header assignments that use user input. Search for log statements that concatenate request parameters. Check the framework version and its header validation behavior. Check whether a proxy sits between the client and the application and whether it rebuilds headers. Check the log format and whether an analyst tool assumes one record per line. Each check can be done in minutes and often finds a hidden dependency.

### Operational Impact

A forged log line is not just noise. It can hide an intrusion, blame an innocent user, or trigger an automated response. Treat the log pipeline as part of the security boundary. Use structured formats, restrict write access, and protect log integrity. Centralized logging with append-only storage makes forgery harder.

### Self-Check

State the two characters that end a header line. State why a newline forges a record. State what the secure header route did. State how JSON quoting helps. State why a proxy matters. Keep the answers with your log file comparison.

## Verification

You completed the lab when:

1. A normal header value appears in `curl -i` output.
2. You observed whether the framework blocked CRLF injection and recorded the exact result.
3. The secure header route rejected the encoded value.
4. The vulnerable log route produced two physical lines from one request.
5. The secure log route produced one line with an escaped newline.
6. All writes stayed in the lab folder.
7. The log file was deleted in cleanup.

## Troubleshooting

| Problem | Likely cause | Fix |
|---|---|---|
| No extra header appears | Framework blocks newlines | Record the protection and move on. |
| curl sends literal percent text | Double encoding | Use one `--data-urlencode` layer. |
| PowerShell newline not encoded | Wrong escape character | Use a backtick before n in PowerShell. |
| Log file not created | Wrong working directory | Run the app from the lab folder. |
| JSON import error | Module not installed or name shadowed | Use Python 3.11 and confirm `json` resolves to the standard library. |

## Cleanup

1. Stop Flask with Ctrl+C.
2. Delete `lab.log` from the lab folder.
3. Remove the virtual environment if no longer needed.
4. Confirm no listener remains on port 8104.
5. Record which framework protections you observed.

## Review Questions

1. Which two characters end an HTTP header line?
2. Why can a newline forge a log record?
3. What did the secure header route do with control characters?
4. How does JSON quoting protect a log line?
5. Why might a modern framework block CRLF injection?
6. Name one impact of log injection.
7. What shared principle connects both fixes?

## References

- [CRLF Injection](https://owasp.org/www-community/vulnerabilities/CRLF_Injection) — OWASP. Accessed 2026-11-26.
- [Log Injection](https://owasp.org/www-community/attacks/Log_Injection) — OWASP. Accessed 2026-11-26.
- [RFC 9112: HTTP/1.1](https://www.rfc-editor.org/rfc/rfc9112) — Internet Engineering Task Force. Accessed 2026-11-26.
- [Flask response headers](https://flask.palletsprojects.com/en/stable/api/#flask.Response.headers) — Pallets. Accessed 2026-11-26.
- [CWE-93: Improper Neutralization of CRLF Sequences](https://cwe.mitre.org/data/definitions/93.html) — MITRE. Accessed 2026-11-26.
