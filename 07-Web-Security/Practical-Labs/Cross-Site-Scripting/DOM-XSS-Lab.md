---
title: DOM-Based Cross-Site Scripting Lab
aliases:
  - DOM XSS Lab
  - DOM-Based XSS Exercise
tags:
  - web-security
  - lab
  - xss
type: lab
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# DOM-Based Cross-Site Scripting Lab

> [!info]+ Key idea
>
> DOM-based cross-site scripting executes entirely in the browser when JavaScript writes untrusted data into a dangerous sink. The server never sees the payload. You will trace a fragment value into `innerHTML`, then replace the sink with a safe DOM API and a Trusted Types policy.

## Title

DOM-Based Cross-Site Scripting Lab. This is a hands-on lab in Chapter 7 of the Web Security course. You will build a small local application, reproduce a security flaw against it, and then apply the matching fix.

## Objective

Build a local static page whose JavaScript reads the URL fragment and writes it into the page with `innerHTML`. Trigger script execution without sending the payload to the server. Then replace the sink with `textContent`, add a Trusted Types policy, and verify that execution stops.

Use a fragment such as `#lab-user` for benign testing. The payload stays in the browser URL bar. Confirm in the server log that no payload was sent, which proves the flaw is client-side.

## Difficulty

Intermediate

## Learning Outcomes

1. Distinguish a DOM-based sink from a server-side reflection point.
2. Trace a value from `location.hash` to `innerHTML` using browser tools.
3. Trigger a harmless payload without any request to the server.
4. Replace `innerHTML` with `textContent` and explain why the sink disappears.
5. Enable a Trusted Types policy that rejects string assignment to dangerous sinks.
6. Verify the fix with console checks and a server log review.

## Prerequisites

You should be comfortable with the following before you start.

- Basic HTML, HTTP requests and responses, and the client-server model.
- Python syntax at the level of functions, dictionaries, and f-strings.
- Running commands in a terminal on Linux, macOS, or Windows.
- The idea of a trust boundary, where data moves from one component to another.

Related concepts: [[DOM-Based-XSS]], [[DOM-Sinks]], [[Dangerous-JavaScript-APIs]], [[Trusted-Types-and-Sanitization]].

You should know that the document object model is the tree of objects the browser creates from a page. JavaScript can read and change that tree. A sink is a property or method that turns a string into code or markup.

## Required Tools

Browser developer tools are essential. Use the Sources tab to set a breakpoint on the script line and watch the value change. A simple Python static server replaces Flask because the server plays no role in this flaw.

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
flowchart LR
  A["Attacker sets URL fragment"] --> B["Browser loads static page"]
  B --> C["JavaScript reads location.hash"]
  C --> D["Script assigns to innerHTML"]
  D --> E["Browser parses markup and runs script"]
```

The payload enters at the browser and never crosses the network after the page loads. Only the static HTML and JavaScript are served. The fragment, the part after the hash sign, is not included in HTTP requests. That is why the server log stays clean. The vulnerable sink is in the client script.

## Environment Setup

Create the lab folder with a static site and a simple server.

```bash
mkdir -p ~/xss-dom-lab && cd ~/xss-dom-lab
```

The compose file serves the folder through a tiny Python HTTP server bound to localhost on port 8000.

```bash
docker compose up --build -d
curl -s http://127.0.0.1:8000/ | head -20
```

Open `http://127.0.0.1:8000/#lab-user` in the browser. The page should show `lab-user` in a greeting. Change the host mapping if port 8000 is busy.

## Safety Requirements


> [!warning]+ Authorized lab only
>
> Every target in this lab runs on `127.0.0.1` or on a private Docker bridge network. All data is dummy data created by you. Do not point any command in this lab at a public website, a shared server, or a system you do not own. Do not reuse these payloads outside the isolated lab.

The lab is safe when you keep three rules. First, bind every service to localhost or to an internal Docker network. Second, use only fictional users, tokens, and secrets. Third, tear down the environment when you finish. The vulnerable code exists to teach the attack mechanism. It must never be copied into a real application.

Keep a snapshot of the lab virtual machine before you start. If you run the lab in containers only, a snapshot is not required because you can rebuild the containers from the compose file. Never attach the lab network to a real corporate network.


## Step-by-Step Procedure

1. Start the static server and open the page with a benign fragment.
2. Open developer tools and select the Sources tab. Find the script line that reads `location.hash`.
3. Set a breakpoint on the assignment to `innerHTML`. Reload with the benign fragment and inspect the value.
4. Change the fragment in the URL bar to a harmless `<img src=x onerror=alert(1)>` payload and reload. Confirm the alert.
5. Check the server log with `docker compose logs`. Confirm no fragment value was received. This proves the flaw is DOM-based.
6. Replace `innerHTML` with `textContent` in the page source and reload. Confirm the payload is inert.
7. Add a Trusted Types header and a policy that rejects plain strings. Reload and inspect the console.
8. Confirm the benign fragment still greets the user.
9. Record which step removed the sink and which step added a defence layer.

## Commands and Code

The vulnerable page reads the fragment and writes it to a sink.

```html
<!doctype html>
<html>
<body>
  <div id="greeting"></div>
  <script>
    const fragment = location.hash.slice(1) || "guest";
    document.getElementById("greeting").innerHTML = "Hello " + fragment;
  </script>
</body>
</html>
```

`location.hash` returns the fragment including the hash sign, so `slice(1)` removes it. `innerHTML` parses its string as HTML. An `img` tag with an `onerror` handler runs when the broken image fails to load. This is a classic DOM sink.

The fixed page uses a text node and a Trusted Types policy.

```html
<!doctype html>
<html>
<body>
  <div id="greeting"></div>
  <script>
    if (window.TrustedTypes && TrustedTypes.createPolicy) {
      TrustedTypes.createPolicy("lab-policy", {
        createHTML: () => { throw new Error("HTML sink blocked in lab"); }
      });
    }
    const fragment = location.hash.slice(1) || "guest";
    document.getElementById("greeting").textContent = "Hello " + fragment;
  </script>
</body>
</html>
```

`textContent` creates a text node. The browser does not parse the value as markup, so no element or handler is created. The Trusted Types policy is a second layer. It blocks assignment of plain strings to sinks such as `innerHTML` when enforcement is on. The policy throws because this page has no legitimate need to assign HTML.

The server sends the enforcement header. A small Python server does this in a custom handler.

```python
from http.server import SimpleHTTPRequestHandler, HTTPServer

class LabHandler(SimpleHTTPRequestHandler):
    def end_headers(self):
        self.send_header("Content-Security-Policy",
                         "require-trusted-types-for 'script'; default-src 'self'")
        super().end_headers()

HTTPServer(("0.0.0.0", 8000), LabHandler).serve_forever()
```

`require-trusted-types-for 'script'` tells the browser to reject string values passed to script-related sinks. `default-src 'self'` blocks inline and external scripts that are not explicitly allowed. Note that the page's own inline script would be blocked by a strict CSP in production. For this lab the header is present to demonstrate the Trusted Types directive; a production page would load the script from a same-origin file.

The Dockerfile copies both the page and the server.

```text
FROM python:3.12-slim
WORKDIR /app
COPY index.html server.py ./
CMD ["python", "server.py"]
```

Use curl to confirm the header.

```bash
curl -s -D - -o /dev/null 'http://127.0.0.1:8000/'
```

## Expected Output

The output below is illustrative and was not captured from a live run.

Before the fix, with the fragment set to the `img` payload, the Elements tab shows:

```html
<div id="greeting">Hello <img src="x" onerror="alert(1)"></div>
```

An alert box appears. The server log shows only `GET /` with no fragment value.

After the fix, the Elements tab shows:

```html
<div id="greeting">Hello &lt;img src=x onerror=alert(1)&gt;</div>
```

The console shows a CSP or Trusted Types rejection if a script still tries to use `innerHTML`. No alert appears. The benign fragment `#lab-user` still shows `Hello lab-user`.

## Technical Explanation

DOM-based XSS is a client-side injection. The server response is unchanged whether or not the payload is present. The vulnerable transformation happens when browser JavaScript reads a source and writes it to a sink. A source is any browser-controlled value, such as `location.hash`, `location.search`, `document.referrer`, or a form field. A sink is any API that gives the string special meaning, such as `innerHTML`, `outerHTML`, `document.write`, `eval`, `setAttribute` for event handlers, or a URL passed to a navigation API.

`innerHTML` parses its argument with the HTML parser. That parser creates elements and attributes. An event handler attribute such as `onerror` becomes executable code. `textContent` does not use the HTML parser. It assigns a string to a text node, so angle brackets remain text. Choosing the right DOM API removes the injection at its root.

The fragment is a useful source for teaching because browsers do not send it in HTTP requests. The server therefore never has a chance to encode or reject it. A server-side fix cannot help. The fix must live in the client code.

Trusted Types changes the browser's default behaviour. When enforcement is active, dangerous sinks accept only objects created by a registered policy, not plain strings. A policy can sanitise a string and return a safe object, or it can reject all values. The lab policy rejects everything because the page needs no HTML. This turns a future mistake by a developer into a visible runtime failure instead of a vulnerability.

CSP complements Trusted Types. `require-trusted-types-for 'script'` activates enforcement. `default-src 'self'` limits where scripts can load from. A production page should move its script into a same-origin `.js` file so the strict CSP does not block the page's own logic. This lab keeps the script inline to keep the source short and uses a relaxed note for that exception.

## Security Analysis

The root cause is passing a browser-controlled source into a code-interpreting sink. There is no server-side trust boundary involved.

Prerequisites are a page that reads a source and assigns it to a sink without validation or safe encoding, plus a user who opens the crafted URL. No stored data and no server request are required after the initial page load.

Impact matches other XSS classes. Script runs with the origin of the page. It can read the DOM, call same-origin APIs, and send data out. It cannot override the Same-Origin Policy, but it can act as the user inside that origin. If the page handles sensitive actions, the script can trigger them.

Detection uses source-to-sink tracing. Search the client code for sinks and follow each argument back to its origin. Browser tools help. Set a breakpoint on the sink and observe the value while loading a crafted URL. A scanner that only inspects server responses will miss this class entirely, because the response never contains the payload.

Prevention has four parts. Replace HTML-parsing sinks with text or safe property assignment. Prefer frameworks that escape by default. Enable Trusted Types with a policy that either sanitises or rejects. Add a strict CSP that blocks inline script and restricts script origins. Input checks help but are brittle because sources are many and encoding needs vary by sink.

Limitations matter. Trusted Types support depends on the browser, though it is widely available in current Chromium-based browsers. A policy that simply returns the input string gives no protection. A CSP in report-only mode does not block anything. Sanitising with a hand-written regular expression is unsafe; use a maintained library. Finally, a safe sink can still be dangerous if the value is used later by another sink.

## Verification

Verify the vulnerable state with both the alert and the server log. The alert proves execution. The clean server log proves the payload never left the browser.

Verify the fix in three ways. First, load the crafted fragment and confirm no alert. Second, inspect the Elements tab and confirm the payload appears as text inside the greeting. Third, open the console and look for a Trusted Types or CSP message if any script still tries to use an HTML sink.

Set a breakpoint on the `textContent` line and confirm the value arriving there is the raw string. That shows the protection comes from the sink choice, not from mangling the input.

Finally, check normal behaviour with `#lab-user`. The greeting must still render. Confirm the response header includes both CSP directives with curl.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Alert fires but log shows a request with the payload | You encoded the payload in the path instead of the fragment. | Put it after the `#` sign, not after a `/`. |
| Trusted Types error appears but no fix applied | You added the header but kept `innerHTML`. | Replace the sink with `textContent`. |
| The page's own script is blocked by CSP | Script is inline while the policy lacks `'unsafe-inline'`. | Move the script to a same-origin `.js` file in a production build. |
| `location.hash` is empty | The fragment was stripped by a shell or chat client. | Type the URL directly in the browser address bar. |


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

1. Why does the server log stay empty when the DOM payload runs?
2. Name two DOM sources and two dangerous sinks from this lab.
3. Why does `textContent` stop the payload while `innerHTML` does not?
4. What does `require-trusted-types-for 'script'` require of a sink assignment?
5. Why would a scanner that only reads server responses miss this vulnerability?

## References

- [OWASP Cross Site Scripting Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Cross-site scripting (XSS)](https://owasp.org/www-community/attacks/xss/) — OWASP. Accessed 2026-11-26.
- [Cross-site scripting](https://developer.mozilla.org/en-US/docs/Web/Security/Attacks/XSS) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [Content Security Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [Content Security Policy Level 3](https://www.w3.org/TR/CSP3/) — World Wide Web Consortium. Accessed 2026-11-26.
- [DOM based XSS](https://owasp.org/www-community/attacks/DOM_Based_XSS) — OWASP. Accessed 2026-11-26.
- [Trusted Types](https://web.dev/articles/trusted-types) — Google Chrome Developers. Accessed 2026-11-26.
- [Cross-site scripting](https://portswigger.net/web-security/cross-site-scripting) — PortSwigger. Accessed 2026-11-26.
