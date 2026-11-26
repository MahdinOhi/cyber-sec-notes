---
title: Clickjacking Protection Lab
aliases:
  - UI Redressing Laboratory
  - Frame Ancestors Defence Lab
tags:
  - web-security
  - browser-security
  - clickjacking
  - lab
type: lab
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Clickjacking Protection Lab

> [!info]+ Key idea
>
> Clickjacking tricks a user into clicking an invisible control on a page loaded inside a frame. JavaScript frame busting can be bypassed, so browsers provide stronger header-based controls. In this lab you build a harmless local demo and compare frame busting with X-Frame-Options and CSP frame-ancestors.

Clickjacking is also called UI redressing. An attacker page places a target page in a transparent iframe and overlays a decoy interface. The user believes they click the decoy, but the browser delivers the click to the hidden page. Read [[Clickjacking]] and [[Clickjacking-Defenses]] before starting.

## Title

Clickjacking Protection Lab: testing frame busting, X-Frame-Options, and frame-ancestors on local pages.

## Objective

You will create a victim page with a dummy action button and an attacker page that frames it. You will test three defences in turn and record which ones stop the frame from loading. You will then explain why the header-based controls are stronger than script-based ones.

## Difficulty

Intermediate. You need basic HTML and CSS. The lab explains each layer of the demo.

## Learning Outcomes

After this lab you can:

1. Describe the mechanism of a clickjacking attack.
2. Explain why a transparent iframe is central to the attack.
3. Write a basic frame-busting script.
4. Explain how the sandbox attribute can defeat simple frame busting.
5. Use X-Frame-Options with DENY and SAMEORIGIN.
6. Use CSP frame-ancestors with a source list.
7. Explain why frame-ancestors is preferred in modern browsers.
8. Identify which defences survive a sandbox bypass.

## Prerequisites

- Python 3.11+ with FastAPI and uvicorn.
- A modern browser with developer tools.
- Basic understanding of HTML elements and CSS positioning.
- Reading of [[Security-Headers-Enforcement-Lab]] is helpful.
- A local machine with port 9100 free.

## Required Tools

| Tool | Purpose |
|---|---|
| Python 3.11+ | Serves local victim and attacker pages |
| FastAPI | Sets framing headers precisely |
| Browser | Enforces framing restrictions |
| Developer tools | Inspects the frame and console errors |

An iframe, short for inline frame, is an HTML element that embeds one document inside another. CSS, or Cascading Style Sheets, controls how elements are positioned and displayed.

## Software Versions

- Python 3.11.8 or newer.
- FastAPI 0.110 or newer.
- uvicorn 0.27 or newer.
- Chrome 120 or newer, or Firefox 121 or newer.

Header precedence differs across old browsers. Use a current browser and note its version.

## Lab Architecture

One service serves a victim page at three paths, each with a different defence. An attacker page frames one path at a time. A dummy button on the victim page records a click in the browser console, but no real action occurs.

```mermaid
flowchart LR
  A["Attacker page"] --> B["iframe of victim page"]
  B --> C{"Framing defence"}
  C -- none --> D["Victim loads and click can be hijacked"]
  C -- "frame busting script" --> E["May be bypassed with sandbox"]
  C -- "headers" --> F["Browser blocks the frame"]
```

The diagram shows that only a browser-enforced header reliably prevents the frame from loading. A script that tries to escape a frame depends on executing in the victim document, which the sandbox attribute can prevent.

## Environment Setup

Activate the virtual environment.

```bash
cd ~/websec-lab/rest-api
source .venv/bin/activate
pip install "fastapi>=0.110" "uvicorn>=0.27"
```

No database is needed.

## Safety Requirements

> [!warning+] Harmless local demo only
>
> The victim button only writes to the console. It performs no transfer, no settings change, and no network action. Do not build a clickjacking demo against any page you do not own.

- Use dummy labels and dummy values.
- Keep all pages on `127.0.0.1:9100`.
- Do not publish the demo page.
- Stop the server after the lab.
- Take a VM snapshot first if you use one.

## Step-by-Step Procedure

1. Start the service.
2. Open the attacker page with the unprotected victim. Confirm the frame loads and the overlaid decoy is visible.
3. Click the decoy and observe which handler runs.
4. Switch to the frame-busting victim. First open it directly, then inside a sandboxed iframe. Record the difference.
5. Switch to the header-protected victim. Confirm the frame is blocked.
6. Inspect response headers for each path.
7. Explain which defence is reliable and why.

## Commands and Code

The service follows.

```python
# clickjacking_lab.py - victim pages with three defences and an attacker page
from fastapi import FastAPI
from fastapi.responses import HTMLResponse

app = FastAPI()

VICTIM = """<!doctype html>
<html lang="en"><head><meta charset="utf-8"><title>Victim</title></head>
<body style="margin:0">
  <h2>Victim page</h2>
  <button id="action" onclick="console.log('VICTIM ACTION CLICKED')">
    Confirm dummy action
  </button>
  {busting}
</body></html>"""

BUSTING = """<script>
  // FLAW: script-based defence can be blocked by the sandbox attribute
  if (window.top !== window.self) {
    window.top.location = window.self.location;
  }
</script>"""

@app.get("/victim/none", response_class=HTMLResponse)
def victim_none():
    # FLAW: no framing protection at all
    return HTMLResponse(VICTIM.format(busting=""))

@app.get("/victim/script", response_class=HTMLResponse)
def victim_script():
    return HTMLResponse(VICTIM.format(busting=BUSTING))

@app.get("/victim/headers", response_class=HTMLResponse)
def victim_headers():
    # FIX: header-based protection enforced by the browser
    headers = {
        "X-Frame-Options": "DENY",
        "Content-Security-Policy": "frame-ancestors 'none'",
    }
    return HTMLResponse(VICTIM.format(busting=""), headers=headers)

@app.get("/victim/sameorigin", response_class=HTMLResponse)
def victim_sameorigin():
    headers = {
        "X-Frame-Options": "SAMEORIGIN",
        "Content-Security-Policy": "frame-ancestors 'self'",
    }
    return HTMLResponse(VICTIM.format(busting=""), headers=headers)

ATTACKER = """<!doctype html>
<html lang="en"><head><meta charset="utf-8"><title>Attacker</title>
<style>
  #wrap { position: relative; width: 420px; height: 220px; }
  #victim {
    position: absolute; top: 0; left: 0;
    width: 420px; height: 220px;
    opacity: 0.5; border: 1px dashed #888;
  }
  #decoy {
    position: absolute; top: 40px; left: 10px;
    z-index: 2; background: #fff; padding: 8px;
  }
</style></head>
<body>
  <h1>Attacker page</h1>
  <div id="wrap">
    <iframe id="victim" src="http://127.0.0.1:9100/victim/{mode}"></iframe>
    <button id="decoy" onclick="console.log('DECOY CLICKED')">Claim free dummy prize</button>
  </div>
  <p><a href="/attack/script">Sandboxed variant</a></p>
</body></html>"""

@app.get("/attack/{mode}", response_class=HTMLResponse)
def attacker(mode: str):
    return HTMLResponse(ATTACKER.format(mode=mode))

SANDBOX = """<!doctype html>
<html lang="en"><head><meta charset="utf-8"><title>Sandbox attack</title></head>
<body>
  <h1>Sandboxed attacker page</h1>
  <iframe src="http://127.0.0.1:9100/victim/script"
          sandbox="allow-scripts" width="420" height="220"></iframe>
</body></html>"""

@app.get("/attack/script", response_class=HTMLResponse)
def sandbox_attack():
    # sandbox allows scripts but not top navigation, so frame busting fails
    return HTMLResponse(SANDBOX)
```

The attacker page uses absolute positioning to place a decoy button over the victim frame. The victim frame is set to half opacity so you can see both layers during the lab. In a real attack the frame would be fully transparent.

The frame-busting script tries to navigate the top window when the page detects it is framed. The sandboxed variant gives the iframe permission to run scripts but not to navigate the top window. That makes the script throw an error and fail, while the victim page still loads. Header-based defences are checked by the browser before the document loads, so they hold in both cases.

Start the service.

```bash
uvicorn clickjacking_lab:app --host 127.0.0.1 --port 9100
```

Inspect the headers.

```bash
curl -s -I http://127.0.0.1:9100/victim/headers | grep -i "x-frame\|content-security"
```

## Expected Output

The following output is illustrative.

At `/attack/none` the frame loads and the decoy is visible over the victim button. Because the victim frame is semi-transparent, you can see the `Confirm dummy action` button underneath. Clicking the decoy may land on the victim button depending on exact alignment; inspect which console message appears.

At `/attack/script` without sandbox the frame-busting script navigates the top window, so the victim page takes over the tab. At `/attack/script` reached through the sandboxed variant, the frame stays in place and the script fails. This demonstrates the bypass.

At an attacker page that frames `/victim/headers`, the frame is empty and the console shows a refusal to frame. The raw headers show both protections.

## Technical Explanation

Clickjacking works because a browser lets one document embed another. The attacker controls the outer document and can position the iframe with CSS. Setting opacity to zero hides the victim page while leaving its controls active. When the user clicks, the browser sends the event to the document in the frame at that coordinate. The outer page can then read the outcome indirectly, for example by observing whether a later page changed.

The impact depends on what the victim page allows. A single click on an innocent button is harmless. A click on a confirm transfer, a delete account, or a grant-permission control is serious. Some attacks use several frames to guide a sequence of clicks. Others combine the frame with keyboard focus tricks.

Frame busting is a JavaScript technique that detects framing and tries to break out. A common check compares `window.top` with `window.self`. If they differ, the script navigates the top window to the victim page. This approach has two problems. The script might be blocked by the sandbox attribute, as in the lab. It might also be stripped or prevented from running. Because it relies on code inside the framed document, it is a weak control.

X-Frame-Options is a response header. `DENY` blocks all framing. `SAMEORIGIN` allows framing only by pages from the same origin. The older `ALLOW-FROM` value is deprecated and not supported in current browsers. The header is enforced by the browser before the page renders, so it cannot be bypassed by sandboxing the frame.

CSP `frame-ancestors` is the modern replacement. It takes a source list such as `'none'` or `'self'`, and it supports multiple origins. It is checked during navigation, which makes it stronger than X-Frame-Options in complex cases. When both headers are present, modern browsers give priority to `frame-ancestors`. Sending both remains useful for older clients.

A related attack called frameless clickjacking uses a popup window instead of a frame. The attacker opens the target in a small window and positions it over the page, then waits for the user to click. Framing headers do not help because there is no frame. Defences include requiring a confirmation step and checking the `Origin` on state-changing requests. Token-based Cross-Site Request Forgery defence also helps because the attacker cannot read a token from a cross-origin frame.

Variants go beyond a single click. Double clickjacking uses two rapid clicks where the first click changes the page so the second lands on a different control. Drag-and-drop attacks trick a user into dragging text into a hidden field. Cursorjacking changes the apparent position of the pointer. These variants share the same root idea: the browser delivers input to a document the user cannot see clearly.

Header precedence is worth revisiting. When a page sends both `X-Frame-Options` and a CSP with `frame-ancestors`, modern browsers apply the CSP directive and ignore the older header. That behaviour means a permissive `frame-ancestors` value can accidentally override a strict `X-Frame-Options: DENY`. Keep both values consistent. If you need to allow one partner origin, list it in `frame-ancestors` and set `X-Frame-Options` to `SAMEORIGIN`, understanding that older browsers will not allow the partner.

Testing should cover the paths users actually visit. A site may set the header on the home page but forget it on a legacy route or an error page. An attacker frames the route that lacks the header. Automated crawls that check only the root path miss this. Check every route that performs a state-changing action, and check responses after redirects because headers can be lost on a redirect chain.

## Security Analysis

Clickjacking is an interface confusion attack. In the OWASP Top 10 2025 it often appears under A01 Broken Access Control because the attacker causes an action the user did not authorize. It can also involve A02 Security Misconfiguration when the missing header comes from a weak default.

The threat actor must convince a victim to visit a page they control. The prerequisite is that the victim is authenticated on the target site and that the target allows framing. The mechanism is a transparent overlay. The impact is an unintended action with the victim's privileges.

Detection starts with header review. Fetch a page and check for `X-Frame-Options` or `frame-ancestors`. Manual testing places the page in a frame on a local attacker page, as you did here. Automated scanners can check the header but may not test sandbox interactions.

Prevention is to send `Content-Security-Policy: frame-ancestors 'none'` on any page that should never be framed, with `X-Frame-Options: DENY` for compatibility. Use `'self'` only when your application genuinely needs framing. Add a confirmation step for sensitive actions. Combine with Cross-Site Request Forgery tokens.

Limitations: no header helps if the attacker can open the target in a top-level window and the user is already logged in. Defences also do not stop a user who is tricked into performing an action knowingly through social engineering. The lab demo uses opacity for visibility; a real attack would hide the frame completely.

## Verification

1. Confirm `/attack/none` loads the victim in a frame.
2. Confirm the sandboxed script variant fails to break out.
3. Confirm `/victim/headers` cannot be framed.
4. Assert the headers in code.

```python
# verify_clickjacking.py - confirms framing headers
import httpx

for path, expected in [("/victim/headers", "DENY"), ("/victim/sameorigin", "SAMEORIGIN")]:
    r = httpx.get(f"http://127.0.0.1:9100{path}")
    assert r.headers.get("x-frame-options") == expected
    assert "frame-ancestors" in r.headers.get("content-security-policy", "")

n = httpx.get("http://127.0.0.1:9100/victim/none")
assert "x-frame-options" not in n.headers
print("All clickjacking header assertions passed")
```

Run `python3 verify_clickjacking.py`. The expected line is `All clickjacking header assertions passed`. The actual frame-blocking behaviour must be checked in the browser.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Frame appears empty everywhere | Browser cached headers | Disable cache and reload |
| Frame busting still works in sandbox | Sandbox lacks `allow-scripts` check | Confirm the iframe uses `sandbox="allow-scripts"` |
| Headers not shown | Wrong path | Use `/victim/headers` exactly |
| Decoy does not overlap | Browser zoom or font size | Adjust the CSS top and left values |
| Console message missing | Console filter hides logs | Show all levels in developer tools |

## Cleanup

Stop uvicorn with Ctrl+C. Deactivate the virtual environment. Clear the browser cache for localhost. Restore your VM snapshot if you used one.

## Review Questions

1. Why is an iframe central to clickjacking?
2. What does a frame-busting script try to do?
3. How does the sandbox attribute defeat simple frame busting?
4. What are the two values of X-Frame-Options covered here?
5. Why is frame-ancestors preferred?
6. Which header wins when both framing headers are present?
7. Name one action that would make clickjacking impact serious.

## References

- [OWASP Clickjacking Defense Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Clickjacking_Defense_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [MDN Web Docs: X-Frame-Options](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/X-Frame-Options) — Mozilla. Accessed 2026-11-26.
- [MDN Web Docs: CSP frame-ancestors](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy/frame-ancestors) — Mozilla. Accessed 2026-11-26.
- [W3C: Content Security Policy Level 3](https://www.w3.org/TR/CSP3/) — W3C. Accessed 2026-11-26.
- [PortSwigger Web Security Academy: Clickjacking](https://portswigger.net/web-security/clickjacking) — PortSwigger. Accessed 2026-11-26.
- [FastAPI Documentation: Response Headers](https://fastapi.tiangolo.com/advanced/response-headers/) — FastAPI project. Accessed 2026-11-26.
