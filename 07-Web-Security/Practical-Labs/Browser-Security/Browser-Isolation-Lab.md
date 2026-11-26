---
title: Browser Isolation Lab
aliases:
  - Site Isolation Laboratory
  - Cross Origin Isolation Lab
tags:
  - web-security
  - browser-security
  - isolation
  - lab
type: lab
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Browser Isolation Lab

> [!info]+ Key idea
>
> Modern browsers separate sites into different processes so that one compromised page cannot easily read another. Web developers can strengthen that boundary with COOP, COEP, and CORP headers. In this lab you measure cross-origin isolation on local pages and see why a high-resolution timer and SharedArrayBuffer depend on it.

Site isolation is a browser architecture where pages from different sites run in separate renderer processes. A renderer process is the component that parses and executes page content. Cross-origin isolation is a document state that the browser grants when specific headers are set. Read [[Site-Isolation]], [[Browser-Processes]], and [[Spectre-and-Browser-Isolation]] first.

## Title

Browser Isolation Lab: enabling and verifying cross-origin isolation with COOP, COEP, and CORP on local pages.

## Objective

You will serve a local page first without isolation headers, then with a correct COOP and COEP combination. You will read the `crossOriginIsolated` value, embed a cross-origin resource, and observe when `SharedArrayBuffer` becomes available. You will explain the relationship to speculative execution attacks.

## Difficulty

Advanced. You need basic JavaScript and an interest in browser internals. The lab explains the memory and timing concepts it uses.

## Learning Outcomes

After this lab you can:

1. Explain why browsers use multiple renderer processes.
2. Describe what a renderer sandbox does.
3. Explain what site isolation protects against.
4. Define COOP, COEP, and CORP and state what each controls.
5. Explain the `crossOriginIsolated` property.
6. Explain why `SharedArrayBuffer` requires isolation.
7. Explain the link between timers and speculative execution leaks.
8. Diagnose a broken isolation setup from console messages.

## Prerequisites

- Python 3.11+ with FastAPI and uvicorn.
- A modern Chromium-based browser such as Chrome or Edge.
- Basic JavaScript and familiarity with response headers.
- Reading of [[Cross-Origin-Opener-Policy]] and [[Cross-Origin-Embedder-Policy]] is helpful.
- A local machine with ports 9300 and 9301 free.

## Required Tools

| Tool | Purpose |
|---|---|
| Python 3.11+ | Serves two local origins |
| FastAPI | Sets isolation headers precisely |
| Browser | Applies isolation and reports the document state |
| Developer tools | Shows console errors and process information |
| `curl` | Inspects raw headers |

SharedArrayBuffer is a JavaScript object that lets multiple threads share memory. Spectre is a class of speculative execution attacks that can read data across protection boundaries by measuring tiny timing differences.

## Software Versions

- Python 3.11.8 or newer.
- FastAPI 0.110 or newer.
- uvicorn 0.27 or newer.
- Chrome 120 or newer or Edge 120 or newer.
- curl 8.5 or newer.

Firefox has different support for some isolation features. Use Chromium for consistent results.

## Lab Architecture

A main page runs on `http://localhost:9300`. It embeds an image and an iframe from `http://127.0.0.1:9301`. The main page is served in two modes. The weak mode has no isolation headers. The isolated mode sets COOP to `same-origin` and COEP to `require-corp`, while the embedded resource sets CORP to `cross-origin`.

```mermaid
flowchart LR
  A["Main page on localhost"] --> B["COOP same-origin"]
  A --> C["COEP require-corp"]
  B --> D["Dedicated context group"]
  C --> E{"Embedded resource has CORP"}
  E -- yes --> F["Resource loads and isolation is true"]
  E -- no --> G["Resource blocked and isolation is false"]
```

The diagram shows that both headers are needed. COOP separates the window from other origins. COEP requires every subresource to opt in. Without CORP on the subresource, COEP blocks it.

## Environment Setup

Activate the virtual environment.

```bash
cd ~/websec-lab/rest-api
source .venv/bin/activate
pip install "fastapi>=0.110" "uvicorn>=0.27"
```

No database is needed.

## Safety Requirements

> [!warning+] Local pages only
>
> All pages and resources are on your own machine. Do not add COEP headers to a site you do not control, because it will break third-party embeds. The SharedArrayBuffer in this lab is unused and harmless.

- Use dummy images generated in code.
- Do not attempt to read another site's memory.
- Keep both servers on loopback and stop them after the lab.
- Take a VM snapshot first if you use one.

## Step-by-Step Procedure

1. Start both servers.
2. Open the weak main page. Read `crossOriginIsolated` in the console. It should be false.
3. Confirm `SharedArrayBuffer` is unavailable.
4. Open the isolated main page. Read `crossOriginIsolated` again. It should be true.
5. Confirm `SharedArrayBuffer` is now available.
6. Remove the CORP header from the resource response and reload. Observe that the resource is blocked and isolation is lost.
7. Inspect process IDs in the browser task manager if available.

## Commands and Code

The main page service follows.

```python
# isolation_main.py - main page with weak and isolated modes
from fastapi import FastAPI
from fastapi.responses import HTMLResponse

app = FastAPI()

PAGE = """<!doctype html>
<html lang="en"><head><meta charset="utf-8"><title>Isolation Lab</title></head>
<body>
  <h1>Isolation main page</h1>
  <img src="http://127.0.0.1:9301/pixel.png" width="40" height="40" alt="dummy">
  <iframe src="http://127.0.0.1:9301/frame" width="300" height="80"></iframe>
  <pre id="out"></pre>
  <script>
    let sab = "unavailable";
    try { sab = typeof new SharedArrayBuffer(8); } catch (e) { sab = "throws: " + e.name; }
    document.getElementById("out").textContent =
      "crossOriginIsolated=" + crossOriginIsolated + "\\nSharedArrayBuffer=" + sab;
    console.log("crossOriginIsolated:", crossOriginIsolated);
  </script>
</body></html>"""

@app.get("/weak", response_class=HTMLResponse)
def weak():
    # FLAW: no isolation headers, document is not isolated
    return HTMLResponse(PAGE)

@app.get("/isolated", response_class=HTMLResponse)
def isolated():
    # FIX: COOP and COEP together create an isolated document
    headers = {
        "Cross-Origin-Opener-Policy": "same-origin",
        "Cross-Origin-Embedder-Policy": "require-corp",
    }
    return HTMLResponse(PAGE, headers=headers)
```

The resource service follows.

```python
# isolation_resource.py - cross-origin resource with switchable CORP
from fastapi import FastAPI
from fastapi.responses import Response, HTMLResponse

app = FastAPI()
CORP_ON = True

PNG = bytes.fromhex(
    "89504e470d0a1a0a0000000d4948445200000001000000010806000000"
    "1f15c4890000000d4944415478da63fcffff3f0300050001ff9e0b1a"
    "0000000049454e44ae426082"
)

@app.get("/pixel.png")
def pixel():
    # FIX: CORP allows this resource to be embedded in an isolated document
    headers = {"Cross-Origin-Resource-Policy": "cross-origin"} if CORP_ON else {}
    return Response(content=PNG, media_type="image/png", headers=headers)

@app.get("/frame", response_class=HTMLResponse)
def frame():
    headers = {"Cross-Origin-Resource-Policy": "cross-origin"} if CORP_ON else {}
    return HTMLResponse("<h1>Dummy cross-origin frame</h1>", headers=headers)
```

The PNG bytes are a one-pixel dummy image generated as a constant. The image adds educational value by showing that a subresource must opt in. Change `CORP_ON` to `False` in the second part of the lab to break the setup.

Start both servers.

```bash
uvicorn isolation_main:app --host 127.0.0.1 --port 9300
uvicorn isolation_resource:app --host 127.0.0.1 --port 9301
```

Inspect headers.

```bash
curl -s -I http://127.0.0.1:9300/isolated | grep -i "cross-origin"
curl -s -I http://127.0.0.1:9301/pixel.png | grep -i "cross-origin"
```

## Expected Output

The following output is illustrative.

On `/weak` the page shows:

```text
crossOriginIsolated=false
SharedArrayBuffer=unavailable
```

On `/isolated` with CORP enabled, the image and frame load and the page shows:

```text
crossOriginIsolated=true
SharedArrayBuffer=object
```

After setting `CORP_ON = False` and restarting the resource server, the browser console shows messages about a resource blocked by COEP, the image is empty, and `crossOriginIsolated` becomes false.

## Technical Explanation

A browser uses several process types. The browser process manages the user interface, network, and storage. Each site typically gets a renderer process that parses HTML, runs JavaScript, and lays out the page. A sandbox limits what a renderer process can do at the operating system level, such as reading arbitrary files. Site isolation ensures that a renderer process is dedicated to one site, so a compromise in one site does not give access to another site's document objects in the same process.

COOP, or Cross-Origin Opener Policy, controls the browsing context group. A browsing context group is a set of windows that can reference each other through `window.opener` or frames. Setting `same-origin` puts the document in a group with only same-origin documents. Other origins can no longer keep a handle to the window. This closes a class of attacks where an opener page is manipulated after navigation.

COEP, or Cross-Origin Embedder Policy, controls which cross-origin subresources the document may load. The value `require-corp` demands that each cross-origin resource carries a CORP header or is loaded with credentialed CORS. This prevents a page from pulling in another origin's data into its own process without permission.

CORP, or Cross-Origin Resource Policy, is set by the resource owner. The value `same-origin` allows loading only from the resource's own origin. The value `cross-origin` allows any site to embed it. In the lab the resources use `cross-origin` so that COEP permits them.

When COOP and COEP are both set correctly, the browser reports `crossOriginIsolated` as true. That state unlocks APIs considered too powerful without isolation. SharedArrayBuffer is one of them. It allows shared memory between web workers, which improves performance but also provides a high-resolution timing primitive.

Timing matters because of Spectre. Speculative execution is a processor optimisation where instructions run before a branch is confirmed. If speculation touches secret data and the results are discarded, the discarded work can still change cache state. An attacker who can measure cache timing precisely might infer the secret. Cross-origin isolation reduces the amount of sensitive data that shares a process with attacker code, and gating high-resolution timers limits the measurement side.

Isolation is not the same as the Same-Origin Policy. The Same-Origin Policy governs reads between documents. Isolation governs process and context separation. Both are needed.

It helps to understand how a browser decides process boundaries. A site, in this context, is a scheme plus a registrable domain. A page from one site usually cannot share a renderer process with a page from another site. Frames from another site are often placed in an out-of-process iframe, which is a frame rendered by a different process. The browser composes the final image from those processes. The lab uses two host strings, `localhost` and `127.0.0.1`, so the browser treats them as different sites and can place them in different processes. You can observe this in the browser task manager on Chromium, which lists process identifiers for tabs and frames.

A sandbox escape is a different problem from a cross-site read. The operating system sandbox restricts what a renderer can do to the host, such as opening files or starting processes. Site isolation restricts which documents a renderer can hold in memory. A bug in the renderer might allow script to run, but isolation aims to ensure that the exposed memory contains only data from one site. The two layers are complementary.

Browsing context groups deserve a closer look. A top-level window, its frames, and windows it opens form a group when they share an origin. Without COOP, a document from another origin can open a window and keep a JavaScript reference to it through `window.opener`. That reference allows navigation and some forms of interaction. COOP with `same-origin` breaks the link so the isolated document starts in a group with only its own origin.

A practical deployment sequence reduces breakage. First inventory every third-party script, image, font, and iframe the page loads. Check whether each resource sends CORP or supports credentialed CORS. Add COOP in report-only mode, which is available as `Cross-Origin-Opener-Policy-Report-Only`, and watch for violations. Then add COEP in report-only mode and fix blocked resources. Only enforce both when the console is clean. This staged approach is the same idea as CSP report-only mode.

Record the final header values in your project documentation. A header that is added without a note is often removed later by a developer who does not understand it. Write one line for each header that states the purpose and the owner. That small habit keeps isolation from quietly disappearing during a refactor.

## Security Analysis

Weak isolation is a defence-in-depth gap rather than a single vulnerability. It relates to A02 Security Misconfiguration in the OWASP Top 10 2025 when headers are omitted. It also connects to cross-origin data leakage, which can feed A01 Broken Access Control findings.

The threat actor runs script in a page that shares a process or context group with the victim. The prerequisite is a browser without isolation or a document that failed to enable it. The mechanism is shared memory or timing observation. The impact in a lab is conceptual because the pages hold dummy data. In a real browser, isolation reduces the risk of cross-site leaks from speculative execution and from renderer compromise.

Detection is simple. Read `crossOriginIsolated` in the browser console and inspect response headers. A false value does not mean the site is vulnerable, but it means the stronger APIs and protections are unavailable.

Prevention is to set COOP and COEP where the application can tolerate them, and to add CORP to resources you control. Audit third-party embeds before enabling COEP because they will be blocked unless they opt in. Start with a staging environment and check console errors.

Limitations: isolation does not stop logical attacks such as Cross-Site Request Forgery or Clickjacking. It also does not make a compromised renderer harmless; the operating system sandbox handles that. Browser support varies, so feature-detect rather than assume.

## Verification

1. Confirm `crossOriginIsolated` is false on `/weak`.
2. Confirm it is true on `/isolated` when CORP is enabled.
3. Confirm `SharedArrayBuffer` switches from unavailable to object.
4. Confirm the resource is blocked after removing CORP.
5. Assert the headers in code.

```python
# verify_isolation.py - confirms isolation headers are present
import httpx

main = httpx.get("http://127.0.0.1:9300/isolated")
assert main.headers.get("cross-origin-opener-policy") == "same-origin"
assert main.headers.get("cross-origin-embedder-policy") == "require-corp"
res = httpx.get("http://127.0.0.1:9301/pixel.png")
assert res.headers.get("cross-origin-resource-policy") == "cross-origin"
weak = httpx.get("http://127.0.0.1:9300/weak")
assert "cross-origin-opener-policy" not in weak.headers
print("All isolation header assertions passed")
```

Run `python3 verify_isolation.py`. The expected line is `All isolation header assertions passed`. The `crossOriginIsolated` runtime value must be read in the browser because `httpx` does not evaluate scripts.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `crossOriginIsolated` stays false | Header missing on the main document | Check `/isolated`, not `/weak` |
| Image blocked in isolated mode | CORP header absent | Set `CORP_ON = True` and restart |
| iframe blocked | Frame response lacks CORP | Add the header to `/frame` |
| SharedArrayBuffer still throws | Page not isolated | Confirm both COOP and COEP |
| Firefox shows different result | Feature support differs | Use Chromium for this lab |

## Cleanup

Stop both uvicorn processes with Ctrl+C. Deactivate the virtual environment. No database files were created. Close the browser tabs. Restore your VM snapshot if you used one.

## Review Questions

1. What is a renderer process?
2. What does a renderer sandbox restrict?
3. What does COOP control?
4. What does COEP require of subresources?
5. What does CORP allow a resource owner to declare?
6. Why does SharedArrayBuffer require cross-origin isolation?
7. Name one attack that isolation does not stop.

## References

- [MDN Web Docs: Cross-Origin-Opener-Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Cross-Origin-Opener-Policy) — Mozilla. Accessed 2026-11-26.
- [MDN Web Docs: Cross-Origin-Embedder-Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Cross-Origin-Embedder-Policy) — Mozilla. Accessed 2026-11-26.
- [MDN Web Docs: Cross-Origin-Resource-Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Cross-Origin-Resource-Policy) — Mozilla. Accessed 2026-11-26.
- [Chrome Developers: Site Isolation](https://developer.chrome.com/blog/site-isolation/) — Google Chrome Developers. Accessed 2026-11-26.
- [W3C: Cross-Origin-Opener-Policy](https://www.w3.org/TR/coop/) — W3C. Accessed 2026-11-26.
- [FastAPI Documentation: Custom Response](https://fastapi.tiangolo.com/advanced/custom-response/) — FastAPI project. Accessed 2026-11-26.
