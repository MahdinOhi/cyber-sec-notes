---
title: Manual Testing Lab
aliases:
  - Manual Testing Lab
tags:
  - web-security
  - lab
  - security-testing
  - manual-testing
type: lab
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Manual Testing Lab

> [!info]+ Key idea
>
> Automated tools find patterns. Human testers find context. This lab uses two local accounts and browser developer tools to test authorization and business logic that a scanner cannot judge.

## Title

Manual Testing Lab: Testing Authorization and Logic With Two Accounts. This lab builds a local Flask app with two users. The reader uses `curl` and browser developer tools to test object access, forced browsing, and a price manipulation flaw.

## Objective

The reader will test a local application by hand. The tests cover horizontal access control, forced browsing, and a business logic flaw. The reader will record evidence for each step and decide whether each issue is real. The lab focuses on reasoning, not on payload volume.

## Difficulty

Intermediate. The reader needs HTTP, cookies, and basic JavaScript. Each concept is explained.

## Learning Outcomes

After this lab, the reader can:

1. Explain why manual testing finds issues that scanners miss.
2. Use two accounts to test horizontal authorization.
3. Perform forced browsing by requesting a route directly.
4. Inspect and modify a request with browser developer tools.
5. Test a client-side price value by sending a direct request.
6. Record evidence that another person can replay.
7. Distinguish a real finding from expected behavior.
8. Map findings to WSTG areas and OWASP Top 10 2025 categories.

## Prerequisites

The reader should know:

- HTTP cookies and headers.
- Basic JavaScript and HTML forms.
- The client-server model.
- The meaning of a business rule.

Complete [[Security-Test-Plan-Lab]] first. Review [[OWASP-WSTG]] for the test categories. See [[IDOR]] and [[Business-Logic-Vulnerabilities]] for background.

## Required Tools

| Tool | Purpose | Why it is safe here |
|---|---|---|
| Docker Engine 24+ | Runs the target app | Isolated container, loopback only |
| Python 3.11+ | Runs the app | No external calls |
| Flask 3.0+ | Hosts the target | Local service |
| `curl` 8+ | Sends crafted requests | Targets `127.0.0.1` |
| A modern browser | Inspects forms and storage | Opens localhost only |
| Browser developer tools | Edits and replays requests | Reads local page data |

Use a lab virtual machine. Take a snapshot before starting.

## Software Versions

The lab was designed with:

- Docker Engine 24.0.7 or newer.
- Python 3.11.8.
- Flask 3.0.3.
- `curl` 8.6.0.
- Chromium 120 or newer.

Developer tools layout changes by browser. The steps use stable features such as the Network panel and request replay.

## Lab Architecture

The app has a login route, an account route with an identifier, an admin route, and a checkout route. The diagram shows the tests and where each one applies.

```mermaid
flowchart LR
  A["Tester with two accounts"] --> L["Login sets a user cookie"]
  L --> O["GET /account/ID"]
  O --> T1{"ID equals session user"}
  T1 -->|"No"| X["Horizontal access test"]
  L --> F["GET /admin directly"]
  F --> T2{"Role check present"}
  T2 -->|"No"| Y["Forced browsing test"]
  L --> C["POST /checkout with price field"]
  C --> T3{"Price trusted from client"}
  T3 -->|"Yes"| Z["Business logic test"]
```

Each test needs a decision from the server. The tester observes the decision and records it.

## Environment Setup

Perform these steps in a lab virtual machine.

1. Create a working directory.

```bash
mkdir -p ~/labs/manual-testing && cd ~/labs/manual-testing
```

The command creates and enters a dedicated folder.

2. Create a `Dockerfile`.

```dockerfile
FROM python:3.11-slim
WORKDIR /app
RUN pip install --no-cache-dir Flask==3.0.3
COPY app.py /app/app.py
EXPOSE 5000
CMD ["python", "/app/app.py"]
```

The file selects Python, installs Flask, copies the app, and starts the service.

3. Create the target app. Save it as `app.py`.

```python
from flask import Flask, request, jsonify, make_response

app = Flask(__name__)
USERS = {"alice": {"id": 1, "role": "user", "note": "alice dummy note"},
         "bob": {"id": 2, "role": "user", "note": "bob dummy note"}}

@app.get("/health")
def health():
    return {"status": "ok"}

@app.post("/login")
def login():
    name = request.json.get("user", "")
    if name not in USERS:
        return jsonify({"error": "unknown"}), 401
    resp = make_response({"user": name, "id": USERS[name]["id"]})
    resp.set_cookie("user", name)
    return resp

@app.get("/account/<int:account_id>")
def account(account_id):
    name = request.cookies.get("user", "")
    if name not in USERS:
        return jsonify({"error": "no session"}), 401
    for who, info in USERS.items():
        if info["id"] == account_id:
            return jsonify({"owner": who, "note": info["note"]})
    return jsonify({"error": "not found"}), 404

@app.get("/admin")
def admin():
    name = request.cookies.get("user", "")
    if name not in USERS or USERS[name]["role"] != "admin":
        return jsonify({"error": "forbidden"}), 403
    return jsonify({"secret": "dummy admin"})

@app.post("/checkout")
def checkout():
    price = request.json.get("price", 0)
    return jsonify({"total": price, "status": "dummy order placed"})
```

The `/account/<int:account_id>` route ignores the session user when looking up the account. That is a horizontal access control flaw. The `/admin` route checks a role, so forced browsing should fail. That is a control case. The `/checkout` route trusts a price from the client. That is a business logic flaw.

4. Build and start the container.

```bash
docker build -t sec-manual-lab .
docker run -d --name manual-lab -p 127.0.0.1:5000:5000 sec-manual-lab
```

The port mapping binds to loopback only.

5. Confirm the service responds.

```bash
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:5000/health
```

Expected output is `200`.

## Safety Requirements

> [!warning]+ Authorized lab only
>
> Test only the local container. Use only the two dummy accounts. Never place a real order or contact a payment service.

- The checkout route is a dummy. It stores nothing. Do not connect it to a real payment system.
- Use invented names and notes.
- Keep the container on loopback.
- Take a VM snapshot before testing.
- Remove the container and image during cleanup.

## Step-by-Step Procedure

1. Start the container. Confirm `/health` returns 200.
2. Log in as `alice` and save the cookie. Log in as `bob` and save a second cookie.
3. Request Alice's own account with her cookie. Record the response.
4. Request Bob's account with Alice's cookie. Record the response. This is the horizontal test.
5. Request `/admin` with Alice's cookie. Record the status. This is the forced browsing test.
6. Type the admin URL directly in the browser while logged in as Alice. Confirm the same result.
7. Open the browser developer tools. Submit a checkout request through a small HTML form or `curl`. Observe the price field.
8. Send a checkout request with a changed price. Record the response. This is the logic test.
9. For each test, write a note with the request, the response, the decision, and a reason.
10. Complete Verification and Cleanup.

## Commands and Code

Log in as both users.

```bash
curl -s -c alice.cookie -H "Content-Type: application/json" \
  -d '{"user":"alice"}' http://127.0.0.1:5000/login
curl -s -c bob.cookie -H "Content-Type: application/json" \
  -d '{"user":"bob"}' http://127.0.0.1:5000/login
```

The `-c` flag saves each cookie in a separate jar. Two jars are needed because the tests compare accounts.

Test Alice's own account.

```bash
curl -s -w "\n%{http_code}\n" -b alice.cookie http://127.0.0.1:5000/account/1
```

Expected output is Alice's note with status 200.

Test horizontal access.

```bash
curl -s -w "\n%{http_code}\n" -b alice.cookie http://127.0.0.1:5000/account/2
```

The identifier belongs to Bob. If Alice's cookie returns Bob's note, authorization is missing. That is the finding.

Test forced browsing.

```bash
curl -s -w "\n%{http_code}\n" -b alice.cookie http://127.0.0.1:5000/admin
```

Expected status is 403. This is a control case. It shows that not every test finds a flaw.

Test the business logic with a normal price.

```bash
curl -s -H "Content-Type: application/json" \
  -d '{"price":100}' http://127.0.0.1:5000/checkout
```

The response echoes a total of 100. Now change the value.

```bash
curl -s -H "Content-Type: application/json" \
  -d '{"price":1}' http://127.0.0.1:5000/checkout
```

The response echoes a total of 1. The server trusted the client. In a real store this would let a buyer set their own price. The fix is to read the price from a server-side catalogue. Never trust a price from a client.

Use browser developer tools for the same checks. Open `http://127.0.0.1:5000/login` is not a GET route, so use a page you create locally. Save this file as `form.html` in the working directory and open it in the browser.

```html
<!doctype html>
<html lang="en">
<head><meta charset="utf-8"><title>Lab form</title></head>
<body>
  <form id="f">
    <label>Price <input id="price" value="100"></label>
    <button type="submit">Send</button>
  </form>
  <pre id="out"></pre>
  <script>
    document.getElementById("f").addEventListener("submit", async (e) => {
      e.preventDefault();
      const price = Number(document.getElementById("price").value);
      const r = await fetch("http://127.0.0.1:5000/checkout", {
        method: "POST",
        headers: {"Content-Type": "application/json"},
        body: JSON.stringify({price: price})
      });
      document.getElementById("out").textContent = await r.text();
    });
  </script>
</body>
</html>
```

The form sends a JSON body to the local checkout route. Open developer tools and watch the Network panel. Change the price field to 1 and resubmit. The request body shows the new value. This is how a tester sees what the client actually sends. Browser tools also let you right-click a request and replay it with edits.

Write evidence notes with this pattern.

```text
Test: Horizontal access
Request: GET /account/2 with cookie user=alice
Response: 200 with note "bob dummy note"
Decision: Finding
Reason: Alice is not the owner but received Bob's record.
```

```text
Test: Forced browsing
Request: GET /admin with cookie user=alice
Response: 403
Decision: Not a finding
Reason: The role check denied a normal user.
```

The reason is required for both decisions. A "not a finding" note proves the tester checked and did not simply skip the test.

## Expected Output

The following output is illustrative. It was not captured from a live run.

Alice's own account:

```json
{"note": "alice dummy note", "owner": "alice"}
200
```

Alice requesting Bob's account:

```json
{"note": "bob dummy note", "owner": "bob"}
200
```

This is the finding. Alice received Bob's note.

Forced browsing to admin:

```json
{"error": "forbidden"}
403
```

This is the control case. The check worked.

Checkout with price 100:

```json
{"status": "dummy order placed", "total": 100}
```

Checkout with price 1:

```json
{"status": "dummy order placed", "total": 1}
```

This is the logic finding. The server echoed the client value.

## Technical Explanation

Manual testing is the practice of sending requests and reasoning about responses without relying on a scanner. It finds issues that need context. Authorization is the clearest example. A scanner can see a route. It cannot know that user Alice should not read record number two. That rule comes from the business. Only a tester with two accounts can check it.

Horizontal access control testing needs two accounts at the same privilege level. Log in as the first account. Record an identifier that belongs to the second account. Request it with the first account's session. If the data appears, the object check is missing. This is the same class as IDOR and BOLA. See [[IDOR]] and [[BOLA-Web]].

Forced browsing means requesting a route directly instead of following a link. A tester types the URL or sends it with `curl`. The test asks whether a hidden link was mistaken for a control. Hiding a link changes the user interface. It does not stop a crafted request. Every privileged route needs a server-side check. This lab includes a route where the check works. That control case teaches that manual testing also confirms good behavior.

Business logic flaws are the hardest class for tools. A logic flaw is a place where valid inputs produce an invalid business outcome. The price example is simple. The client sends a price. The server accepts it. A real store must read the price from its own catalogue. Other examples include skipping steps in a workflow, applying a discount twice, and changing the quantity to a negative number. A scanner sees a normal form and sends expected values. It never thinks to set the price to one.

Browser developer tools show the real request. A tester observes the form, the JavaScript, and the network payload. This matters because the visible interface can differ from the wire format. A field may be hidden but still sent. A client-side validation may be bypassed by editing the request. The Network panel and request replay make that edit easy.

Evidence quality separates a professional test from random probing. Each test needs the exact request, the exact response, a decision, and a reason. Another person should be able to replay the request from the note. Timestamps and version details help. Store evidence in a lab folder. Never include real personal data.

Mapping to standards gives the finding a common language. Horizontal access maps to OWASP Top 10 2025 A01 Broken Access Control. The client-trusted price maps to A06 Insecure Design in 2025, because the design trusts a client value. WSTG maps these to Authorization Testing and Business Logic Testing. Use both maps in your notes.

Manual testing does not replace scanning. Scanning covers breadth. Manual work covers depth and context. The two methods complement each other. A mature assessment uses a plan, a scan, manual tests, a report, and verification. The labs in this chapter follow that sequence.

Stateful testing is where manual work shines. Many applications need a sequence of steps. A cart must contain an item before checkout. A password reset needs a token from an email. Scanners struggle with these flows. A tester can follow them naturally and then change one step. The changed step is where logic flaws hide. Write the sequence in the evidence note so another person can replay it.

Client-side validation is a hint, not a control. A form may reject a short password in the browser. The server must check it again. Anything the browser enforces can be skipped by sending a direct request. The form in this lab shows that principle with the price field. The same reasoning applies to required fields, file types, and date ranges.

Difference testing is a useful habit. Run the same request with two accounts and compare the responses. Run it before and after a privileged action. Run it with and without a cookie. Differences point to decisions the application makes. Those decisions are the authorization and logic rules worth testing.

## Security Analysis

The threat model has two authenticated users at the same role level. Each controls their requests. The assets are the other user's note and the integrity of the checkout total.

The attack surface is the `account_id` path value, the `/admin` route, and the `price` JSON field.

The first finding has a missing authorization check as its root cause. The prerequisite is a valid session. The mechanism is identifier substitution. The impact in this lab is reading a dummy note. In a real system it could expose private records.

The second test is a control. The role check works. Record it as such. Controls matter because they show which parts of the app are sound.

The third finding has client trust as its root cause. The prerequisite is a route that accepts a business value from the request. The mechanism is direct request editing. The impact in this lab is a wrong total. In a real system it is financial loss.

Detection of these issues requires human reasoning. Automated tools can find the reflected parameter in other labs, but they do not know what Bob's note means to Alice. They do not know the true price of a product.

Prevention follows clear rules. Scope object queries by the authenticated subject. Check roles on every privileged route. Read business values from server-side data. Never trust a client for price, role, identity, or approval state.

Mitigation after discovery follows a clear order. Add the owner filter. Keep the role check. Move the price to a server catalogue. Add regression tests with two accounts and a changed price. Deploy. Re-run the same manual tests.

Limitations matter. This lab uses simple cookies that a user could edit. A real session design is covered in [[Secure-Session-Code-Lab]]. The checkout route stores nothing. Stored state would add more test cases.

Residual risk remains. New routes may repeat the same patterns. Regular manual testing and code review are needed. Automated regression tests catch known cases only.

## Verification

Perform these checks before finishing.

1. Confirm both cookie jars contain different user values. Use `cat alice.cookie` and `cat bob.cookie`.
2. Confirm Alice can read her own account. Record status 200.
3. Confirm Alice can read Bob's account. Record status 200 and Bob's note. This is finding one.
4. Confirm Bob can read Alice's account. Record the result. It should mirror finding one.
5. Confirm Alice receives 403 on `/admin`. Record the control result.
6. Confirm the checkout total changes when the price changes. Record both values. This is finding two.
7. Replay one request from browser developer tools and confirm the same response.
8. Confirm every test note has a request, response, decision, and reason.

Write a short summary that lists the two findings and the one control case.

> [!note]+ Evidence quality
>
> Output shown above is illustrative and was not captured from a live run. Record your own observed responses and label them as captured.

## Troubleshooting

Problem: The account route returns 401 for every request.
Solution: Confirm the cookie jar is passed with `-b`. Check the jar contents. Confirm the login response set the cookie.

Problem: The browser cannot fetch the checkout route.
Solution: A local file opened as `file://` has a different origin. Browsers block cross-origin fetch from that context. Serve `form.html` from a local HTTP server or use `curl` for the checkout tests.

Problem: The admin route returns 200 for Alice.
Solution: The role data may have changed. Check the `USERS` dictionary. Confirm Alice has role `user`.

Problem: The checkout response ignores the price.
Solution: Confirm the JSON body uses the key `price`. Check the `Content-Type` header. Confirm the request method is POST.

## Cleanup

Run these commands when the lab is complete.

```bash
docker stop manual-lab
docker rm manual-lab
docker rmi sec-manual-lab
rm -f alice.cookie bob.cookie form.html
rm -rf ~/labs/manual-testing
```

These commands stop and remove the container and image, delete cookie jars and the form, and remove the working directory. Revert the virtual machine snapshot if you used one. Confirm no lab container remains.

## Review Questions

1. Why can a scanner not test horizontal authorization without help?
2. What is forced browsing, and what does it prove when it fails?
3. Why is a client-supplied price a design flaw?
4. How does browser developer tools change what a tester can see?
5. What four items belong in every evidence note?
6. Why record a control case where the check works?
7. Which OWASP Top 10 2025 category covers the account finding? Which covers the price finding?
8. How do manual testing and scanning complement each other?

## References

- [OWASP Web Security Testing Guide: Authorization Testing](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/04-Authorization_Testing/README) — OWASP. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide: Business Logic Testing](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/12-Business_Logic_Testing/README) — OWASP. Accessed 2026-11-26.
- [OWASP Top 10 2025: A01 Broken Access Control](https://owasp.org/Top10/2025/A01_2025-Broken_Access_Control/) — OWASP. Accessed 2026-11-26.
- [OWASP Top 10 2025: A06 Insecure Design](https://owasp.org/Top10/2025/A06_2025-Insecure_Design/) — OWASP. Accessed 2026-11-26.
- [MDN: Developer Tools Network panel](https://developer.mozilla.org/en-US/docs/Tools/Network_Monitor) — Mozilla. Accessed 2026-11-26.
- [PortSwigger Web Security Academy: Access control](https://portswigger.net/web-security/access-control) — PortSwigger. Accessed 2026-11-26.
- [Flask Documentation: Request](https://flask.palletsprojects.com/en/stable/api/#flask.request) — Pallets Projects. Accessed 2026-11-26.
- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) — IETF. Accessed 2026-11-26.
