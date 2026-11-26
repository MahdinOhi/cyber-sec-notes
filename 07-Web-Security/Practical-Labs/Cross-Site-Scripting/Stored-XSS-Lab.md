---
title: Stored Cross-Site Scripting Lab
aliases:
  - Stored XSS Lab
  - Persistent XSS Exercise
tags:
  - web-security
  - lab
  - xss
type: lab
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Stored Cross-Site Scripting Lab

> [!info]+ Key idea
>
> Stored cross-site scripting stores an attacker payload on the server and shows it to every later visitor. You will post a harmless script into a local guestbook, watch it run for another user, then remove it with stored-data sanitising and safe rendering.

## Title

Stored Cross-Site Scripting Lab. This is a hands-on lab in Chapter 7 of the Web Security course. You will build a small local application, reproduce a security flaw against it, and then apply the matching fix.

## Objective

Build a local guestbook that stores messages in a small SQLite database and renders them without encoding. Store a harmless script payload and observe it when the guestbook loads. Then apply sanitising on output and safe rendering in the browser and confirm the payload is inert for all visitors.

Use only the dummy authors `lab-user` and `lab-viewer`. The database file lives inside the container and holds only your test messages. Never deploy this guestbook beyond localhost.

## Difficulty

Intermediate

## Learning Outcomes

1. Describe how stored XSS differs from reflected XSS in lifetime and reach.
2. Persist a payload in SQLite and retrieve it on a later request.
3. Show that a second user session triggers the stored payload.
4. Render stored content through a text node instead of raw HTML.
5. Add a strict content security policy as a defence layer.
6. Verify that stored legacy data is also handled safely after the fix.

## Prerequisites

You should be comfortable with the following before you start.

- Basic HTML, HTTP requests and responses, and the client-server model.
- Python syntax at the level of functions, dictionaries, and f-strings.
- Running commands in a terminal on Linux, macOS, or Windows.
- The idea of a trust boundary, where data moves from one component to another.

Related concepts: [[Stored-XSS]], [[XSS-Overview]], [[Context-Sensitive-Output-Encoding]], [[Trusted-Types-and-Sanitization]].

You should know what a database row is and that SQLite stores data in a single file. The lab creates the file for you on first start.

## Required Tools

A second browser profile or a second browser window in private mode helps you act as the victim `lab-viewer`. SQLite is used through Python only, so no separate database client is needed.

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
  A["Attacker posts message with script"] --> B["App stores message in SQLite"]
  B --> C["Victim loads guestbook page"]
  C --> D["App reads stored rows"]
  D --> E["App inserts raw message into HTML"]
  E --> F["Victim browser runs stored script"]
```

The attacker writes once and the server stores the value. Every later reader receives the payload. This makes stored XSS more serious than reflected XSS because the attacker does not need to send a link to each victim. The two browser profiles in the diagram represent two users of the same local application.

## Environment Setup

Create the lab folder.

```bash
mkdir -p ~/xss-stored-lab && cd ~/xss-stored-lab
```

The compose file mounts no host data and publishes the app on localhost only. The SQLite file is created inside the container at `/app/guestbook.db` on first start. Insert one dummy row with the author `lab-user` so you have benign test data.

Start the stack.

```bash
docker compose up --build -d
curl -s http://127.0.0.1:5000/ | head -20
```

If the port is busy, change the host mapping to `5002:5000` and use that port in later commands.

## Safety Requirements


> [!warning]+ Authorized lab only
>
> Every target in this lab runs on `127.0.0.1` or on a private Docker bridge network. All data is dummy data created by you. Do not point any command in this lab at a public website, a shared server, or a system you do not own. Do not reuse these payloads outside the isolated lab.

The lab is safe when you keep three rules. First, bind every service to localhost or to an internal Docker network. Second, use only fictional users, tokens, and secrets. Third, tear down the environment when you finish. The vulnerable code exists to teach the attack mechanism. It must never be copied into a real application.

Keep a snapshot of the lab virtual machine before you start. If you run the lab in containers only, a snapshot is not required because you can rebuild the containers from the compose file. Never attach the lab network to a real corporate network.


## Step-by-Step Procedure

1. Start the stack and open `http://127.0.0.1:5000/` in a browser window labelled attacker.
2. Post a benign message as `lab-user` and confirm it appears in the list.
3. Post a message containing a harmless `<script>` payload that calls `alert` with a fixed label.
4. Reload the page in the attacker window. Confirm the alert appears.
5. Open a second browser profile or private window as `lab-viewer`. Load the same page. Confirm the alert appears for this different user too.
6. Inspect the page source and find the stored script element in the message list.
7. Stop the container, replace the source with the fixed version, and rebuild.
8. Reload in both profiles. Confirm the payload now shows as text and no alert appears.
9. Confirm the earlier benign message still displays, so the fix did not delete data.
10. Write a short note explaining why stored XSS has a larger reach than reflected XSS.

## Commands and Code

The vulnerable app stores raw text and concatenates it into HTML.

```python
from flask import Flask, request
import sqlite3

app = Flask(__name__)
DB = "/app/guestbook.db"

def init_db():
    con = sqlite3.connect(DB)
    con.execute("CREATE TABLE IF NOT EXISTS posts (author TEXT, body TEXT)")
    con.commit()
    con.close()

@app.get("/")
def index():
    con = sqlite3.connect(DB)
    rows = con.execute("SELECT author, body FROM posts").fetchall()
    con.close()
    items = "".join(f"<li><b>{a}</b>: {b}</li>" for a, b in rows)
    return f"<html><body><ul>{items}</ul></body></html>"

@app.post("/post")
def post():
    con = sqlite3.connect(DB)
    con.execute("INSERT INTO posts VALUES (?, ?)",
                (request.form["author"], request.form["body"]))
    con.commit()
    con.close()
    return "stored"

init_db()
```

The insert uses a parameterised query, so SQL injection is not the issue here. The flaw is the string build in `items`. A stored `body` that contains a script tag becomes a live element for every visitor.

The fixed app escapes both fields at output time and adds a CSP.

```python
from flask import Flask, request, make_response
from html import escape
import sqlite3

app = Flask(__name__)
DB = "/app/guestbook.db"

@app.get("/")
def index():
    con = sqlite3.connect(DB)
    rows = con.execute("SELECT author, body FROM posts").fetchall()
    con.close()
    items = "".join(
        f"<li><b>{escape(a)}</b>: {escape(b)}</li>" for a, b in rows
    )
    resp = make_response(f"<html><body><ul>{items}</ul></body></html>")
    resp.headers["Content-Security-Policy"] = "default-src 'self'"
    return resp
```

Both `author` and `body` are escaped because either field can carry a payload. Escaping only the body would leave the author field as a second sink.

The payload is posted with curl.

```bash
curl -s -X POST http://127.0.0.1:5000/post   -d 'author=lab-user'   --data-urlencode 'body=<script>alert("stored-xss")</script>'
```

`--data-urlencode` encodes the special characters so curl sends them safely as form data. The server stores the decoded text, which is exactly the payload string.

The Dockerfile installs Flask only.

```text
FROM python:3.12-slim
WORKDIR /app
RUN pip install --no-cache-dir flask==3.0.3
COPY app.py .
CMD ["python", "app.py"]
```

## Expected Output

The output below is illustrative and was not captured from this lab.

Before the fix, the generated list for one stored row looks like this:

```html
<ul><li><b>lab-user</b>: <script>alert("stored-xss")</script></li></ul>
```

Both browser profiles show the alert. The page source contains a real script element.

After the fix, the same row looks like this:

```html
<ul><li><b>lab-user</b>: &lt;script&gt;alert(&quot;stored-xss&quot;)&lt;/script&gt;</li></ul>
```

The text is visible, no alert fires, and the benign earlier message is unchanged.

## Technical Explanation

Stored XSS is also called persistent XSS. The payload survives across requests because it is written to a datastore such as a database, a file, a cache, or a message queue. The server later reads the value and places it into a response. Any user who loads that response receives the payload.

The lifetime of the payload is the key difference from reflected XSS. In a reflected attack the attacker must persuade each victim to send a crafted request. In a stored attack the attacker writes once and waits. Common locations include comment fields, user profiles, file names, chat messages, support tickets, and log views that are rendered in an admin panel.

The trust mistake happens at the read path. Developers often validate or encode at the write path and assume the stored value is now safe. That assumption fails for three reasons. Data can enter the store through another route, such as an import job or an administrator tool. A value may be safe in one output context but dangerous in another. A legacy row written before a fix still contains the raw payload. Encode at the moment of output, every time.

Rendering through a text node is a stronger structural fix. When JavaScript sets `element.textContent = value`, the browser creates a text node and never parses the value as markup. This is the idea behind safe DOM APIs and Trusted Types. In server-rendered HTML, the equivalent is a template engine that escapes by default.

CSP provides a second layer. A policy without `'unsafe-inline'` blocks the injected script even if an encoding mistake slips through. CSP does not remove the payload from storage, so the sanitised output remains the primary fix.

In this lab the database insert is parameterised. That detail shows two vulnerability classes can exist side by side in one function. Parameterised queries fix SQL injection but do nothing for XSS, because the payload is not executed as SQL. It is executed as script in the browser after the row is read back.

## Security Analysis

The root cause is storing untrusted content and later rendering it as markup. The store is not the vulnerability by itself. The unsafe read path is.

Prerequisites for the attack are a writable field, a read path that renders the value, and a victim who loads that read path. No network access to the victim is needed after the write. That is why stored XSS often appears in bug bounty reports for social features.

Impact is typically larger than reflected XSS. Every visitor to the affected page runs the script. If an administrator views the content, the script runs in a privileged session and may perform administrative actions. Worms have used stored XSS to spread by posting copies of themselves from each victim's session.

Detection involves posting a unique marker into every writable field and then loading every page that displays those fields. Search the returned HTML for the marker in an unencoded form. Check both the user view and the admin view, because they often use different templates.

Prevention has four parts. Encode every stored field at output time for its exact context. Prefer templating or DOM APIs that escape by default. Sanitise rich text with a maintained library and an allowlist when markup is genuinely required. Add a strict CSP to limit script execution. Mark session cookies `HttpOnly` to reduce theft.

Limitations to remember. Sanitising on write alone leaves legacy rows dangerous. A sanitised rich text field can still carry dangerous URLs such as `javascript:` links, so URL scheme checks are separate. CSP may be weakened by a single `'unsafe-inline'` token elsewhere in the application. Logging the payload is fine, but rendering the log in an admin panel without encoding recreates the flaw.

## Verification

Verify the vulnerable state by loading the guestbook in two separate browser profiles. Both should show the alert. In the Elements tab, confirm the message body is a script element and not text.

Verify the fixed state in three checks. First, load the page in both profiles and confirm no alert appears. Second, inspect the response body with curl and confirm the payload characters appear as HTML entities. Third, confirm the benign message posted before the fix still renders correctly. That last check proves you did not fix the issue by deleting data.

Add a check for the author field. Post a benign body with a payload in the author field and confirm no alert. This catches the common mistake of escaping only one column.

Finally, check the CSP header in the Network tab of developer tools. Confirm it is present and that no inline script runs. The console should be free of script execution records.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Payload appears twice | You posted it twice before rebuilding. | Remove the test rows by deleting the database file and restarting. |
| Fix works for body but not author | Only one field is escaped. | Apply `escape` to every field inserted into HTML. |
| Old payload still runs after rebuild | SQLite file persisted in a volume. | Delete `guestbook.db` or migrate stored rows through the new encoder. |
| Alert fires in one browser only | One profile cached the old page. | Hard reload and clear site data in both profiles. |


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

1. Why does stored XSS reach more victims than reflected XSS?
2. Why is encoding at write time less reliable than encoding at output time?
3. Which two fields did you escape, and why was escaping only one insufficient?
4. How does `textContent` differ from `innerHTML` when handling untrusted strings?
5. Why can a parameterised SQL insert still produce an XSS vulnerability?

## References

- [OWASP Cross Site Scripting Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Cross-site scripting (XSS)](https://owasp.org/www-community/attacks/xss/) — OWASP. Accessed 2026-11-26.
- [Cross-site scripting](https://developer.mozilla.org/en-US/docs/Web/Security/Attacks/XSS) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [Content Security Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [Content Security Policy Level 3](https://www.w3.org/TR/CSP3/) — World Wide Web Consortium. Accessed 2026-11-26.
- [DOM based XSS](https://owasp.org/www-community/attacks/DOM_Based_XSS) — OWASP. Accessed 2026-11-26.
- [Trusted Types](https://web.dev/articles/trusted-types) — Google Chrome Developers. Accessed 2026-11-26.
- [Cross-site scripting](https://portswigger.net/web-security/cross-site-scripting) — PortSwigger. Accessed 2026-11-26.
