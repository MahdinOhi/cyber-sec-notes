---
title: Trusted Types Lab
aliases:
  - Trusted Types Lab
  - Trusted Types Browser Exercise
tags:
  - web-security
  - lab
  - xss
type: lab
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Trusted Types Lab

> [!info]+ Key idea
>
> Trusted Types makes the browser reject plain strings at dangerous DOM sinks. You will see a string pass freely into `innerHTML`, then enforce a policy that blocks every string assignment and records the violation in the console.

## Title

Trusted Types Lab. This is a hands-on lab in Chapter 7 of the Web Security course. You will build a small local application, reproduce a security flaw against it, and then apply the matching fix.

## Objective

Build a local page that writes a URL-provided value into `innerHTML`. Enable Trusted Types enforcement and observe the browser reject the assignment. Then create a policy that sanitises a string with a maintained library and returns a safe object so legitimate markup still works.

Use a benign fragment value for all tests. The sanitising library in this lab is DOMPurify, loaded from a local file inside the container. Do not load it from a public content delivery network.

## Difficulty

Advanced

## Learning Outcomes

1. Describe what a Trusted Types policy object is and how sinks consume it.
2. Enable enforcement with `require-trusted-types-for 'script'`.
3. Observe a blocked sink assignment in the browser console.
4. Write a policy that rejects all string input for a page that needs no HTML.
5. Write a policy that sanitises HTML with DOMPurify for a page that needs markup.
6. Explain how Trusted Types complements CSP and output encoding.

## Prerequisites

You should be comfortable with the following before you start.

- Basic HTML, HTTP requests and responses, and the client-server model.
- Python syntax at the level of functions, dictionaries, and f-strings.
- Running commands in a terminal on Linux, macOS, or Windows.
- The idea of a trust boundary, where data moves from one component to another.

Related concepts: [[Trusted-Types-and-Sanitization]], [[DOM-Sinks]], [[XSS-Defense-with-CSP]].

You should have completed the DOM XSS lab or understand what `innerHTML` does. You should know what a browser policy object is: an object created by the browser that a sink accepts in place of a plain string.

## Required Tools

Download the DOMPurify distribution file into the lab folder before the build. Pin its version in your notes. A current Chromium-based browser is required because enforcement support varies across browser engines.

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
  A["Script reads untrusted string"] --> B{"Trusted Types active"}
  B -->|No| C["innerHTML accepts string"]
  C --> D["Browser parses markup"]
  B -->|Yes| E["Sink demands policy object"]
  E --> F["Policy sanitises or rejects"]
  F --> G["Safe object reaches sink"]
```

Trusted Types inserts a gate between a string and a sink. Without the gate, the string flows straight into the HTML parser. With the gate, the sink accepts only an object created by a named policy. The policy decides whether to clean the string or refuse it.

## Environment Setup

Create the lab folder and place the DOMPurify file inside it.

```bash
mkdir -p ~/trusted-types-lab && cd ~/trusted-types-lab
```

The compose file serves the folder on localhost. The Python server adds the enforcement header.

```bash
docker compose up --build -d
curl -s -D - -o /dev/null 'http://127.0.0.1:8000/'
```

Open the page with `#lab-user` in a current Chromium-based browser. Confirm the page loads before you change any code.

## Safety Requirements


> [!warning]+ Authorized lab only
>
> Every target in this lab runs on `127.0.0.1` or on a private Docker bridge network. All data is dummy data created by you. Do not point any command in this lab at a public website, a shared server, or a system you do not own. Do not reuse these payloads outside the isolated lab.

The lab is safe when you keep three rules. First, bind every service to localhost or to an internal Docker network. Second, use only fictional users, tokens, and secrets. Third, tear down the environment when you finish. The vulnerable code exists to teach the attack mechanism. It must never be copied into a real application.

Keep a snapshot of the lab virtual machine before you start. If you run the lab in containers only, a snapshot is not required because you can rebuild the containers from the compose file. Never attach the lab network to a real corporate network.


## Step-by-Step Procedure

1. Start with enforcement off. Open the page with a harmless `<b>` fragment and confirm bold markup appears.
2. Add the enforcement header in `server.py` and rebuild. Reload the page.
3. Confirm the console shows a Trusted Types violation and the markup is not inserted.
4. Create a rejecting policy in the page script that throws for every string. Confirm the violation message names your policy.
5. Confirm a benign text fragment still appears if you write it with `textContent`.
6. For the markup case, create a policy whose `createHTML` hook calls DOMPurify.sanitize on the string.
7. Reload with a fragment that mixes benign `<b>` tags with a script tag. Confirm the bold text survives and the script is removed.
8. Inspect the returned object in the console and confirm it is a `TrustedHTML` object, not a string.
9. Write notes on which pages in a real application should use a rejecting policy and which need a sanitising policy.

## Commands and Code

The vulnerable page writes a string to a sink.

```html
<!doctype html>
<html><body>
  <div id="output"></div>
  <script src="/purify.js"></script>
  <script>
    const value = location.hash.slice(1) || "guest";
    document.getElementById("output").innerHTML = value;
  </script>
</body></html>
```

The server adds the enforcement header.

```python
from http.server import SimpleHTTPRequestHandler, HTTPServer

class LabHandler(SimpleHTTPRequestHandler):
    def end_headers(self):
        self.send_header("Content-Security-Policy",
                         "require-trusted-types-for 'script'; default-src 'self'")
        super().end_headers()

HTTPServer(("0.0.0.0", 8000), LabHandler).serve_forever()
```

A rejecting policy stops all HTML assignment.

```javascript
TrustedTypes.createPolicy("reject-all", {
  createHTML(value) {
    throw new Error("HTML sinks are disabled in this page");
  }
});
```

A sanitising policy cleans the value and returns a policy object.

```javascript
const clean = TrustedTypes.createPolicy("sanitize-html", {
  createHTML(value) {
    return DOMPurify.sanitize(value, { ALLOWED_TAGS: ["b", "i", "em", "strong"] });
  }
});
document.getElementById("output").innerHTML = clean.createHTML(value);
```

`createHTML` must return a string from the policy callback; the browser wraps it into a `TrustedHTML` object before the sink receives it. The allowlist keeps only simple formatting tags. Script, style, and event handler attributes are removed by DOMPurify.

The container file copies the local library.

```text
FROM python:3.12-slim
WORKDIR /app
COPY index.html server.py purify.js ./
CMD ["python", "server.py"]
```

Check the header with curl before opening the browser.

```bash
curl -s -D - -o /dev/null 'http://127.0.0.1:8000/'
```

## Expected Output

The output below is illustrative and was not captured from a live run.

With enforcement on and a plain string assignment, the console shows a message like: This document requires TrustedHTML assignment. The output element stays empty.

With the rejecting policy, the console shows your error text: HTML sinks are disabled in this page.

With the sanitising policy and a fragment of `<b>lab</b><script>alert(1)</script>`, the output element contains bold `lab` text and no script element. The console reports no violation. Inspecting the value in the console shows a `TrustedHTML` object.

## Technical Explanation

Trusted Types is a browser API that changes the type expected by dangerous sinks. A sink such as `innerHTML` normally accepts a string. When enforcement is active, the sink demands an object of a matching type, such as `TrustedHTML`. A plain string is rejected before the HTML parser sees it.

A policy is a named object created with `TrustedTypes.createPolicy`. It provides hooks such as `createHTML`, `createScript`, and `createScriptURL`. Each hook receives a string and returns a string that the browser wraps into the matching trusted object. The policy is the place where sanitising or rejecting happens. Because the policy is created by application code, an attacker who can inject a script cannot easily create a permissive policy after the page has loaded.

The enforcement directive is `require-trusted-types-for 'script'`. It applies to sinks that can lead to script execution. The related `trusted-types` directive lists the policy names the page is allowed to create. A tight list prevents added scripts from defining new permissive policies. Report-only variants exist so teams can measure impact before enforcement.

Trusted Types works best as part of a layered design. Output encoding on the server prevents a payload from entering the page. CSP limits what injected script can do. Trusted Types makes the common DOM sinks refuse raw strings, so a future coding mistake fails loudly. None of the three replaces the others.

DOMPurify is a maintained sanitising library. It parses markup and rebuilds it from an allowlist, removing script elements, event handler attributes, and dangerous URLs. Using a library is safer than a hand-written regular expression because HTML has many edge cases. Pin the version you test because sanitiser bugs are sometimes published as advisories.

## Security Analysis

The root cause addressed here is that DOM sinks accept arbitrary strings as code or markup. Trusted Types moves the decision from the sink to an explicit policy in application code.

Prerequisites for the control are browser support, an enforcement header, and an application audit of every dangerous sink. Pages that rely on string assignment to `innerHTML` will break until they are updated to use a policy or a safe API.

Impact is strong against DOM XSS. An injected payload that reaches `innerHTML` as a string is rejected. The violation is logged, which also improves detection. The control does not help if application code creates a policy that returns its input unchanged. That pattern defeats the mechanism and should be treated as a defect.

Detection uses console violations and report-only mode. Add `trusted-types` report directives and watch which sinks are still receiving strings. Each report points to a code location that needs migration.

Prevention guidance has four parts. Use `textContent` and other safe DOM APIs whenever markup is not needed. Where markup is needed, create one narrow policy that sanitises with a maintained library. Enforce `require-trusted-types-for 'script'` and restrict allowed policy names. Keep CSP and server-side encoding in place.

Limitations include browser coverage, because not every engine enforces Trusted Types. A page that loads a large set of third-party scripts may see many violations. A sanitiser allowlist must match the application's real needs; too wide and it permits dangerous markup, too narrow and it breaks features. Sanitising cannot make every string safe, so a rejecting policy is preferred wherever possible.

## Verification

Verify the baseline by loading the page with enforcement off and confirming markup appears. Then verify enforcement by confirming the console rejection and empty output.

Verify the rejecting policy by checking that the error message names your policy. That proves the policy ran rather than the browser blocking the string for another reason.

Verify the sanitising policy with a mixed payload. Confirm the allowed tag renders and the script tag is absent from the Elements tab. Confirm the assigned value is a `TrustedHTML` object in the console, not a plain string.

Check that a benign text value still works when written with `textContent`. Check the response header with curl and confirm both directives are present. Finally, confirm the DOMPurify file was loaded from the local container and not from an external host by inspecting the Network tab.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| No enforcement in browser | Browser engine does not support Trusted Types. | Use a current Chromium-based browser for this lab. |
| Policy not found error | The name in the page differs from the header list. | Match the names exactly. |
| Sanitiser removes allowed tags | The allowlist is too narrow. | Add the specific tags you need, not a broad wildcard. |
| `purify.js` fails to load | File missing from the image. | Confirm it was copied in the Dockerfile and rebuild. |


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

1. What type does `innerHTML` expect when Trusted Types enforcement is active?
2. What is the role of the `createHTML` hook in a policy?
3. Why is a rejecting policy safer than a policy that returns the input string?
4. Which two headers work together to enforce and name allowed policies?
5. Give one reason to keep server-side encoding even with Trusted Types enabled.

## References

- [OWASP Cross Site Scripting Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Cross-site scripting (XSS)](https://owasp.org/www-community/attacks/xss/) — OWASP. Accessed 2026-11-26.
- [Cross-site scripting](https://developer.mozilla.org/en-US/docs/Web/Security/Attacks/XSS) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [Content Security Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [Content Security Policy Level 3](https://www.w3.org/TR/CSP3/) — World Wide Web Consortium. Accessed 2026-11-26.
- [DOM based XSS](https://owasp.org/www-community/attacks/DOM_Based_XSS) — OWASP. Accessed 2026-11-26.
- [Trusted Types](https://web.dev/articles/trusted-types) — Google Chrome Developers. Accessed 2026-11-26.
- [Cross-site scripting](https://portswigger.net/web-security/cross-site-scripting) — PortSwigger. Accessed 2026-11-26.
