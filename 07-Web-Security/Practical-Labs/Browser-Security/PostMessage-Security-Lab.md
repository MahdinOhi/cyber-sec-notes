---
title: PostMessage Security Lab
aliases:
  - Window PostMessage Laboratory
  - Cross Origin Messaging Lab
tags:
  - web-security
  - browser-security
  - postmessage
  - lab
type: lab
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# PostMessage Security Lab

> [!info]+ Key idea
>
> The `postMessage` interface lets two windows exchange data across origins. That is useful, but it creates a trust boundary inside the browser. A receiver that ignores `event.origin` accepts instructions from any site, and a sender that uses a wildcard target can leak data to any frame. This lab demonstrates both mistakes and their fixes.

`window.postMessage` is a browser interface that sends a message to another window. The receiving window gets a `message` event. The event carries the data, the origin of the sender, and a reference to the sender window. Read [[PostMessage-Vulnerabilities]], [[Origin-Comparison]], and [[Same-Origin-Policy]] before starting.

## Title

PostMessage Security Lab: testing sender target origins and receiver origin checks across local windows.

## Objective

You will build two local pages that exchange messages. First you will use a wildcard target origin and no receiver check, then observe data leakage and unauthorized commands. You will fix both sides with an exact target origin and a strict origin comparison.

## Difficulty

Intermediate. You need basic JavaScript event handling. The lab explains the event fields in detail.

## Learning Outcomes

After this lab you can:

1. Explain why postMessage exists despite the Same-Origin Policy.
2. Describe the arguments of `postMessage`.
3. Explain the meaning of `event.origin`, `event.source`, and `event.data`.
4. Explain why `targetOrigin` of `*` leaks data.
5. Validate the sender origin with an exact string comparison.
6. Validate the receiving window with `event.source`.
7. Explain why checking the origin is not the same as checking the source.
8. Explain how structured cloning affects the data you send.

## Prerequisites

- Python 3.11+ with FastAPI and uvicorn.
- A modern browser with developer tools.
- Basic JavaScript event listeners.
- A machine where `localhost` and `127.0.0.1` are available.

## Required Tools

| Tool | Purpose |
|---|---|
| Python 3.11+ | Serves two local origins |
| FastAPI | Returns static HTML pages |
| Browser | Executes the messaging code and enforces the rules |
| Developer tools | Shows console logs and message events |

Structured cloning is the browser algorithm that copies a value into a message. It supports many data types but not functions or DOM nodes. A DOM node is an object representing an element in the document.

## Software Versions

- Python 3.11.8 or newer.
- FastAPI 0.110 or newer.
- uvicorn 0.27 or newer.
- Chrome 120 or newer, or Firefox 121 or newer.

## Lab Architecture

A trusted page runs on `http://localhost:9200`. A second page runs on `http://127.0.0.1:9201`. The trusted page opens the second page in a window or frame and sends it a dummy secret. The second page can also send commands back.

```mermaid
flowchart LR
  A["Trusted page on localhost"] --> B["postMessage with target origin"]
  B --> C["Receiver page on 127.0.0.1"]
  C --> D{"event.origin check"}
  D -- missing --> E["Any origin command accepted"]
  D -- exact match --> F["Only trusted command accepted"]
```

The diagram shows two separate checks. The sender chooses a target origin, which controls who can read the message. The receiver checks the event origin, which controls who can send commands. Both are required.

## Environment Setup

Activate the virtual environment.

```bash
cd ~/websec-lab/rest-api
source .venv/bin/activate
pip install "fastapi>=0.110" "uvicorn>=0.27"
```

No database is needed.

## Safety Requirements

> [!warning+] Dummy messages only
>
> The secret in this lab is a dummy string. Do not send real tokens, real session identifiers, or personal data through postMessage during the test.

- Use only dummy values such as `DUMMY_SECRET_42`.
- Keep both pages on your own machine.
- Do not reuse the code as-is in production without review.
- Stop both servers after the lab.
- Take a VM snapshot first if you use one.

## Step-by-Step Procedure

1. Start both servers.
2. Open the trusted page in vulnerable mode. Observe that the dummy secret reaches the receiver.
3. Open a third attacker page that also receives the message because the target origin is a wildcard. Record the leak.
4. Send a forged command from the second page to the trusted page. Observe that it is accepted.
5. Switch the trusted page to secure mode with an exact target origin and a strict event check.
6. Repeat steps 2 to 4 and record that the leak and the forged command are gone.
7. Inspect console logs for origin values.

## Commands and Code

The trusted page follows.

```python
# postmessage_trusted.py - sender and command receiver
from fastapi import FastAPI
from fastapi.responses import HTMLResponse

app = FastAPI()
RECEIVER = "http://127.0.0.1:9201"

PAGE = """<!doctype html>
<html lang="en"><head><meta charset="utf-8"><title>Trusted</title></head>
<body>
  <h1>Trusted page on localhost</h1>
  <button id="send">Open receiver and send secret</button>
  <pre id="log"></pre>
  <script>
    const log = document.getElementById("log");
    const TRUSTED_SENDER = "http://localhost:9200";
    let child = null;

    document.getElementById("send").onclick = () => {
      child = window.open("{receiver}", "labReceiver");
      setTimeout(() => {{
        // {mode_code}
      }}, 300);
    };

    window.addEventListener("message", (event) => {{
      // FIX in secure mode: compare the exact origin and the source window
      {check_code}
      log.textContent += "command from " + event.origin + ": " + event.data + "\\n";
      if (event.data === "DUMMY_COMMAND") {{
        log.textContent += "COMMAND ACCEPTED\\n";
      }}
    }});
  </script>
</body></html>"""

VULN_SEND = 'child.postMessage("DUMMY_SECRET_42", "*");'
SECURE_SEND = f'child.postMessage("DUMMY_SECRET_42", "{RECEIVER}");'
VULN_CHECK = "// FLAW: no origin check at all"
SECURE_CHECK = (
    'if (event.origin !== "http://127.0.0.1:9201" || event.source !== child) { return; }'
)

@app.get("/vulnerable", response_class=HTMLResponse)
def vulnerable():
    return HTMLResponse(PAGE.format(receiver=RECEIVER, mode_code=VULN_SEND, check_code=VULN_CHECK))

@app.get("/secure", response_class=HTMLResponse)
def secure():
    return HTMLResponse(PAGE.format(receiver=RECEIVER, mode_code=SECURE_SEND, check_code=SECURE_CHECK))
```

The receiver page follows.

```python
# postmessage_receiver.py - message receiver and command sender
from fastapi import FastAPI
from fastapi.responses import HTMLResponse

app = FastAPI()

PAGE = """<!doctype html>
<html lang="en"><head><meta charset="utf-8"><title>Receiver</title></head>
<body>
  <h1>Receiver page on 127.0.0.1</h1>
  <button id="cmd">Send forged command to opener</button>
  <pre id="log"></pre>
  <script>
    const log = document.getElementById("log");
    window.addEventListener("message", (event) => {{
      // FIX here as well: check who sent the data
      if (event.origin !== "http://localhost:9200") {{
        log.textContent += "ignored message from " + event.origin + "\\n";
        return;
      }}
      log.textContent += "received " + event.data + " from " + event.origin + "\\n";
    }});
    document.getElementById("cmd").onclick = () => {{
      // In vulnerable testing change the target to "*" to see the leak
      window.opener.postMessage("DUMMY_COMMAND", "http://localhost:9200");
    }};
  </script>
</body></html>"""

@app.get("/")
def index():
    return HTMLResponse(PAGE)
```

Start both servers.

```bash
uvicorn postmessage_trusted:app --host 127.0.0.1 --port 9200
uvicorn postmessage_receiver:app --host 127.0.0.1 --port 9201
```

Open `http://localhost:9200/vulnerable` and click the send button. Allow pop-ups for localhost if the browser blocks `window.open`.

## Expected Output

The following output is illustrative. Browser behaviour depends on pop-up settings.

In vulnerable mode the receiver logs the dummy secret. The trusted page logs the forged command and prints `COMMAND ACCEPTED`. Because the sender used a wildcard target, any window that received the message could read the secret.

In secure mode the exact target origin means only the intended receiver gets the secret. The trusted page ignores messages whose origin is not `http://127.0.0.1:9201` or whose source is not the opened window. The forged command from an unrelated page no longer produces `COMMAND ACCEPTED`.

## Technical Explanation

The Same-Origin Policy normally blocks direct reads between documents from different origins. `postMessage` is a deliberate exception. It sends a message as a structured clone of the data, which means the browser copies the value safely rather than sharing a live object. Functions and document nodes cannot be cloned.

The call has two arguments. The first is the message data. The second is `targetOrigin`, a string that names the origin allowed to receive the message. A value of `*` means any origin. A specific value such as `http://127.0.0.1:9201` means the browser delivers the message only if the target window currently has that origin. If the target navigates elsewhere, delivery is skipped.

Using `*` is dangerous when the data is sensitive. An attacker who can make the target window navigate to their own page will receive the secret. A common pattern is a legitimate page that opens a child window and then sends a token after a delay. If the child navigates during that delay, wildcard delivery hands the token to the attacker.

The receiving side gets a `message` event with three important fields. `event.data` is the cloned value. `event.origin` is the origin of the document that sent it. `event.source` is a reference to the window that sent it. A receiver must check both the origin and, when it expects a specific window, the source. Checking only the origin still allows any page from that origin, which may be acceptable if the origin is fully trusted. Checking only the source is weaker because a window can navigate to another origin while keeping the same reference.

An exact string comparison is important. Do not use a suffix check or a loose match. For example, an attacker origin that ends with the trusted host string can slip past a naive comparison. Compare the full origin including scheme and port.

The `message` event also fires for same-origin messages. Code that listens globally should therefore filter carefully. Sending a message to `window.parent` from a frame is a common pattern for widgets that report height or status. Each direction needs its own check.

## Security Analysis

A postMessage flaw is a cross-origin data leak or an unauthorized command channel. In the OWASP Top 10 2025 it can appear under A01 Broken Access Control when a command is accepted from the wrong origin, and under A02 Security Misconfiguration when a wildcard is a bad default. It relates to [[Cross-Origin-Data-Leakage]].

The threat actor controls a page that either receives a leaked message or sends a forged one. The prerequisite is that a trusted page uses postMessage without proper checks. The mechanism is the message event. The impact depends on the data or command. A leaked token can lead to account takeover. An accepted command can change application state.

Detection uses code review and browser testing. Search for every `postMessage` call and inspect its target argument. Search for every `message` listener and check for an origin comparison. Test by opening the page from an unexpected origin and sending a crafted message.

Prevention is straightforward. Always set an exact target origin. Always check `event.origin` with a full string comparison in the receiver. Check `event.source` when a specific window is expected. Validate `event.data` as untrusted input before acting on it. Avoid sending secrets through postMessage when a server-side channel will do.

Limitations include pop-up blockers, which make the lab timing sensitive. Another limitation is that an origin may host multiple applications; trusting an origin means trusting every page on it. If that is too broad, use a secret handshake or a MessageChannel with a transferred port.

A MessageChannel is a browser interface that creates two connected ports. You can send one port to another window with postMessage and then communicate privately over that channel. Even if another page learns the origin, it cannot use the channel without the port object. This is a stronger design than trusting an origin alone when several applications share a host.

The navigation race is the most important sender risk. A window can change origin after you open it. If your code waits before sending, the destination may no longer be the page you started with. An exact target origin prevents the message from being delivered to the new origin. That is why the fix in this lab changes the second argument from a wildcard to the expected string. The browser compares the current origin of the target at the moment of delivery.

Opaque origins complicate checks. A sandboxed frame without `allow-same-origin` reports its origin as the string `null`. A receiver that checks `event.origin === "null"` would grant access to any sandboxed attacker frame. Never trust that value. Treat an opaque origin as untrusted input.

Data validation is the final step. Even a message from a trusted origin should be checked before it changes state. A message might be a string where an object was expected, or a command name outside the allowed set. Validate the shape and the value with a small allowlist of commands. This is the same principle as input validation on a server, applied at a different trust boundary.

Keep a message log during development. Record the origin, the source, and a short description of each message for a test run. Unexpected origins appear quickly in such a log. Remove detailed logging before production if messages contain sensitive values, because browser consoles and telemetry can retain them.

## Verification

1. In vulnerable mode, confirm the receiver logs the dummy secret from a wildcard sender.
2. In vulnerable mode, confirm the trusted page prints `COMMAND ACCEPTED` after a forged message.
3. In secure mode, confirm unrelated messages are ignored.
4. Inspect the code for exact comparisons.

```python
# verify_postmessage.py - checks that secure pages contain the controls
import httpx

s = httpx.get("http://localhost:9200/secure").text
v = httpx.get("http://localhost:9200/vulnerable").text
assert '"*")' not in s
assert "event.origin" in s
assert "event.source" in s
assert 'postMessage("DUMMY_SECRET_42", "*")' in v
print("All postMessage source assertions passed")
```

Run `python3 verify_postmessage.py`. The expected line is `All postMessage source assertions passed`. The runtime behaviour still needs a browser check because source inspection cannot prove that the origin comparison is correct in every state.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Pop-up blocked | Browser setting | Allow pop-ups for localhost |
| No message received | Receiver opened after send | Increase the 300 ms delay temporarily |
| Origin shows `null` | Opened from a local file | Use the HTTP servers |
| Secure mode ignores everything | Origin string mismatch | Use exactly `http://127.0.0.1:9201` |
| `window.opener` is null | Opened by typing the URL | Click the sender button to open the window |

## Cleanup

Stop both uvicorn processes with Ctrl+C. Close the extra browser windows. Clear pop-up permissions for localhost if you changed them. Deactivate the virtual environment. Restore your VM snapshot if you used one.

## Review Questions

1. Why does postMessage exist alongside the Same-Origin Policy?
2. What are the two arguments of `postMessage`?
3. What do `event.origin` and `event.source` tell you?
4. Why is a wildcard target origin risky?
5. Why should an origin comparison use a full string match?
6. Why check both origin and source in the receiver?
7. What is structured cloning?

## References

- [MDN Web Docs: Window.postMessage](https://developer.mozilla.org/en-US/docs/Web/API/Window/postMessage) — Mozilla. Accessed 2026-11-26.
- [HTML Living Standard: Cross-document messaging](https://html.spec.whatwg.org/multipage/web-messaging.html) — WHATWG. Accessed 2026-11-26.
- [OWASP Cross-Origin Resource Sharing Misconfiguration Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Origin_Resource_Sharing_Misconfiguration_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [PortSwigger Web Security Academy: Cross-origin postMessage vulnerabilities](https://portswigger.net/web-security/cors/post-message) — PortSwigger. Accessed 2026-11-26.
- [FastAPI Documentation: HTMLResponse](https://fastapi.tiangolo.com/advanced/custom-response/) — FastAPI project. Accessed 2026-11-26.
- [MDN Web Docs: Structured clone algorithm](https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API/Structured_clone_algorithm) — Mozilla. Accessed 2026-11-26.
