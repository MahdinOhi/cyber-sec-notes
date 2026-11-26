---
title: "Scenario: PortSwigger XSS - Reflected, Stored, and DOM Labs"
aliases:
  - PortSwigger XSS Scenario
tags:
  - penetration-testing
  - scenario
  - web-application
  - xss
  - portswigger
type: scenario
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Practice Scenarios - Web Application Assessment
difficulty: Intermediate
---

# Scenario: PortSwigger XSS - Reflected, Stored, and DOM Labs

This scenario teaches cross-site scripting (XSS) validation in a controlled environment. You use the PortSwigger Web Security Academy labs, which are browser-based exercises. You study three families of XSS: reflected, stored, and document object model (DOM) based. You work only inside the Academy lab environment and never against a public website.

> [!info]+ Key idea
>
> XSS happens when an application places untrusted input into a page without safe handling, so a browser treats that input as code. In this lab you prove that a script runs in a test browser, then explain the root cause and the defense.

---

## Scenario Title

PortSwigger XSS - Validating Reflected, Stored, and DOM-Based Script Injection

---

## Difficulty Level

Intermediate. You should understand HTML (HyperText Markup Language), basic JavaScript, and how a browser renders a page. Read [[File-Upload-Validation]] for general web validation habits, and use `07-Web-Security/` in this vault for browser security background before you start.

You do not need to be a JavaScript developer. You do need to read the page source and the browser developer tools carefully.

---

## Estimated Completion Time

Four to six hours. This includes account setup, three lab exercises, evidence capture, and reporting. The DOM lab often takes longer because the data flow is less visible.

---

## Learning Objectives

By the end of this scenario you can:

1. Distinguish reflected, stored, and DOM-based cross-site scripting.
2. Locate the output context of a harmless marker string.
3. Validate script execution with the smallest lab payload.
4. Separate a lab observation from a real-world risk statement.
5. Recommend context-aware output encoding and a content security policy.

---
## Background Story

A fictional product team is launching a customer portal with a search feature, a comment feature, and a client-side dashboard. The team asks you to check whether untrusted text can become executable script in a browser. The team provides no source code. They give you access to a training environment that mirrors the three features.

You are the authorized assessor. The training environment is the PortSwigger Web Security Academy. The labs are dedicated practice targets provided by PortSwigger, the company behind Burp Suite. The Academy offers free labs that run in your browser. Some features may require a free account to track progress. Terms and access rules can change, so verify current conditions on the official site before you begin.

The story is fictional. You never place a script on a real website. You never send a crafted link to a real person. Every test stays inside the Academy lab domain.

---

## Lab Architecture

PortSwigger Web Security Academy is an online training platform. It hosts deliberately vulnerable lab applications on domains controlled by PortSwigger. Each lab has a distinct weakness and a defined goal, such as causing a browser dialog to appear. You access the labs through a browser and, optionally, Burp Suite.

Availability and licensing note. The Academy is widely used as a free learning resource, and PortSwigger provides Burp Suite in free and paid editions. Exact access rules, account requirements, lab availability, and product terms can change. Verify them from the official PortSwigger site on the day you run the lab. This scenario flags the point rather than asserting a fixed term. If a lab is unavailable, choose a local alternative such as DVWA or WebGoat from your own isolated network instead of hunting for a public target.

The local side of the lab is your attacker workstation. It runs a browser with developer tools and an intercepting proxy. The remote side is the Academy lab site. Although it is hosted on the internet, it is a target you are explicitly invited to test. Confine your activity to the exact lab URL assigned to your session. Do not scan the surrounding domain or reuse a lab payload on another site.

> [!warning]+ Invited target only
>
> The Academy labs are an invited target. That invitation does not extend to PortSwigger's corporate site, to other customers, or to any search result that looks similar. Open only the lab URL given to you.

---

## Required Software

Prepare the following items.

- A current browser with developer tools. Chromium-based and Firefox browsers both work.
- A dedicated browser profile for training. Do not reuse a profile with real sessions.
- Burp Suite Community edition or OWASP ZAP. Both have free learning editions. Verify current terms before use. [[Burp-Suite-and-ZAP-for-Validation]] explains how these tools support validation.
- A text editor for notes and evidence.
- A local copy of DVWA or WebGoat as a fallback if an Academy lab is unavailable. Keep it on an isolated network.

No server installation is needed for the Academy path. You do not need to run a vulnerable application locally unless you choose the fallback.

---

## Network Topology

The workstation connects to the Academy lab over the public internet, but the target is a dedicated lab instance that you are invited to test. Treat it as a bounded environment. The proxy sits between your browser and the lab.

```mermaid
flowchart TD
  A["Attacker workstation"] --> B["Dedicated browser profile"]
  B["Dedicated browser profile"] --> C["Intercepting proxy"]
  C["Intercepting proxy"] --> D["Invited Academy lab URL"]
  D["Invited Academy lab URL"] --> E["Reflected lab feature"]
  D["Invited Academy lab URL"] --> F["Stored lab feature"]
  D["Invited Academy lab URL"] --> G["DOM lab feature"]
  E["Reflected lab feature"] --> H["Browser renders response"]
  F["Stored lab feature"] --> H["Browser renders response"]
  G["DOM lab feature"] --> H["Browser renders response"]
```

Read the diagram from top to bottom. Your browser sends requests through the proxy to one invited lab URL. The three lab features represent the three XSS families. In each case the final step is a browser rendering decision. That step is what you observe.

Before you test, confirm that the URL in your browser matches the lab assigned to your session. If you open a different lab, your evidence may describe the wrong target.

---

## Scope and Authorization

Write a scope document with the following fictional authorization.

- Authorized target. The exact Academy lab URL shown in your session. Record it in your notes.
- Authorized activity. Sending crafted input to the lab features, observing browser behavior, and capturing evidence.
- Prohibited activity. Testing any other domain. Scanning the hosting provider. Sending a crafted link to another person. Using a payload that changes lab state beyond the exercise goal. Reusing a payload on a real site.
- Test window. The time you spend in the lab session.
- Emergency stop. Close the lab and report a problem if a browser behaves unexpectedly outside the lab page or if you reach a domain you did not intend to open.

The Academy invitation is your authorization. It is narrower than general internet access. [[Authorization-and-Written-Permission]] explains why an invitation still needs clear boundaries. Keep the scope file with your evidence.

---

## Initial Conditions

Check these conditions before you begin.

- Your browser profile is dedicated to training and has no real logged-in sessions.
- The proxy is running and the browser routes traffic through it.
- The Academy lab page loads and shows the exercise goal.
- Your notes contain the lab URL and the scope summary.
- You have a local fallback target ready in case the lab is unavailable.

Verify the target in the browser rather than with a broad scanner. Read the lab instructions. Each lab defines a specific success condition, often a browser dialog with a fixed label. Use only that condition as your goal.

---

## Starting Information

You receive the following brief.

- Three lab exercises are in scope. One demonstrates reflected XSS, one stored XSS, and one DOM-based XSS.
- No source code is provided for the hosted labs.
- Each lab has a defined success condition stated on the page.
- The client wants proof that script ran, plus a short explanation of the input path.

This is a black-box start for the hosted labs. You know the goal but not the implementation. [[Black-Box-Testing]] describes this style. Write down the success condition exactly as the lab states it. Do not invent a different goal.

---

## Reconnaissance Tasks

Observe each lab before you send crafted input.

1. Read the lab description and note the success condition.
2. Identify the input point. It may be a search box, a form field, or a URL parameter.
3. Submit a harmless unique string that is unlikely to appear naturally. Note where the string appears in the response.
4. View the page source and locate the string. Note whether it appears in HTML text, inside an attribute, or inside a script block.
5. In the browser developer tools, watch console messages and the network tab.

Use `curl` with a harmless marker to inspect one reflected request. Use the exact URL from your own lab session.

```bash
curl -sS "https://lab-id.web-security-academy.net/?search=UNIQUE_MARKER_LAB" | grep -n "UNIQUE_MARKER_LAB"
```

Purpose and explanation. This command requests a page with a unique marker and prints the lines where the marker appears. The host shown is a placeholder. Replace it with your assigned lab host. The `grep` command helps you locate reflection without reading the whole page. If the marker does not appear, the input may be handled on the client side, which is a clue for a DOM lab. Do not send a script payload until you know where the marker lands.

---

## Enumeration Tasks

Build a picture of how input moves through each feature.

1. Record the parameter name and request method for each input point.
2. Note the context where the marker appears. Common contexts are element text, a quoted attribute, a JavaScript string, and a URL fragment.
3. Note any encoding you observe. Does the application change special characters in the response?
4. For the stored lab, note where a submitted value is displayed later and to whom.
5. For the DOM lab, note which client-side script reads the input. Use the sources panel of the developer tools.

Use an HTTP block to document one request shape. Values are illustrative.

```http
GET /?search=UNIQUE_MARKER_LAB HTTP/1.1
Host: lab-id.web-security-academy.net
Accept: text/html
```

Purpose and explanation. This block records a request structure for your notes. It is not captured output. Replace the host with your own assigned lab host. Keep your real capture in the evidence folder.

The context matters more than the parameter name. Two parameters with the same name can behave very differently if one lands inside a quoted attribute and the other lands in raw page text.

---

## Vulnerability Analysis Tasks

Form a hypothesis for each lab before you craft a payload.

For reflected XSS, ask the following.

1. Does input appear in the response without safe encoding?
2. In which context does it appear?
3. What character or structure would change that context from data to code?

For stored XSS, ask the following.

1. Is input saved and later shown to another viewer?
2. Is it encoded on input, on output, or not at all?
3. What would prove that the stored value executes when the page is loaded later?

For DOM-based XSS, ask the following.

1. Which browser-side script reads the input source, such as a URL fragment?
2. Which sink receives that value, such as an HTML insertion method?
3. What would prove that the browser executed the value without a server round trip?

Write each hypothesis with a precondition and a predicted observation. [[Vulnerability-vs-Threat-vs-Risk]] helps you keep the observation separate from the risk claim. Do not paste a working payload into this analysis section. The point is to reason about context, then construct a minimal test that matches that context.

---

## Exploitation Validation Tasks

Validate each hypothesis with a minimal script.

Rules for validation.

- Use only the success condition defined by the lab. A browser dialog with the expected label is enough.
- Do not use a payload that exfiltrates data or contacts an external server.
- Do not place a script on a page outside the invited lab.
- Do not send a crafted link to another person.
- Record the exact input and the exact observed result.

For reflected XSS, proof means that a crafted request caused script to run when the page rendered. For stored XSS, proof means that a saved value ran when the page was loaded later, ideally in a fresh browser view. For DOM-based XSS, proof means that a value in a client-side source ran through a client-side sink without a server response containing that value.

Keep the payload minimal. A short script that calls the browser dialog function is sufficient. Larger payloads add risk and obscure the root cause. [[Exploit-Validation-Methods]] explains what counts as proof.

> [!note]+ No full walkthrough here
>
> This scenario does not include the exact payload strings. Context-based payload construction is the skill being taught. Work from your own analysis of where the marker appeared. Use an instructor-provided Solutions note if your course supplies one.

After validation, write one short statement per lab that names the input source, the context, and the observed result. If a lab does not validate, say so and explain which hypothesis failed.

---

## Privilege Analysis Tasks

XSS is often described as a client-side issue, but it interacts with privilege.

1. Note which user's browser executed the script. In these labs, it is your test browser.
2. Explain why XSS can act with the privileges of the victim's session in a real application. This is a risk statement, not something to demonstrate against a real user.
3. Contrast that with the lab, where the only affected session is your own.
4. Identify the cookie or token handling you observed. Note whether a script could read it in principle. Do not actually harvest a token.
5. Describe the difference between demonstrating execution and using that execution to expand access. [[Demonstrating-Access-vs-Impact]] covers this distinction.

Do not attempt to steal a session or pivot to another account. That is outside the scenario boundary and outside the spirit of the lab.

---

## Evidence Collection Tasks

Collect the following evidence for each lab.

- The lab URL and the stated success condition.
- The harmless marker response showing where input appeared.
- The crafted request or URL that produced the result.
- A screenshot of the browser dialog or other success indicator.
- A short note naming the input source and context.

Redact any session value from screenshots before you share them. The Academy lab session is yours, but the habit of redaction matters. [[Evidence-Collection]] gives the standard. Never claim that a payload worked if the dialog did not appear. If you could not complete a lab, write an honest limitation statement.

Keep evidence in text form where possible. A screenshot is useful for the browser dialog, but the request and response should be text.

---

## Reporting Tasks

Write three short findings, one for each XSS family.

Each finding should include the following.

1. Title naming the family and the feature.
2. Scope statement with the invited lab URL.
3. Precondition, including the browser context.
4. Reproduction steps with the exact crafted input.
5. Evidence reference.
6. Root cause. Name the context where untrusted input became code.
7. Impact written as a real-world risk statement, clearly separated from the lab result.
8. Remediation. Recommend context-aware output encoding, safe DOM sinks, and a content security policy as defense in depth.
9. Severity using [[CVSS-v4.0]]. Add business context and avoid a number-only conclusion. [[Vulnerability-Prioritization]] explains how to compare findings.

Write an executive summary that explains the three families in plain language. Reflected XSS arrives in a request and returns in the response. Stored XSS is saved and shown later. DOM-based XSS happens in browser script. A manager can understand those three sentences without knowing JavaScript.

Use [[Reporting-in-Penetration-Testing]] for the report structure and [[Exploitation-Documentation]] for the finding detail.

---

## Expected Observations

You should observe the following.

- A harmless marker appears in the response of the reflected lab.
- A crafted request causes the expected browser dialog.
- A stored value is shown on a later page view and runs at that time.
- In the DOM lab, the marker appears in a client-side source and reaches a client-side sink.

You should not observe contact with an external server, access to another account, or any effect beyond the invited lab page. If any of those occur, stop and review your payload.

Lab content changes over time. Treat this list as a guide. Your own captures are the authoritative record.

---

## Hints

- Start with a unique marker, not a payload. Find the context first.
- If the marker does not appear in the response body, suspect a client-side source.
- If a payload is escaped, look at the surrounding characters and change the context break to match.
- If a stored payload does not run, open a fresh browser view of the page that displays it.
- If a DOM lab seems to do nothing, step through the relevant script in the developer tools.
- Use the smallest script that satisfies the lab goal.
- If the Academy lab is unavailable, move to a local DVWA or WebGoat instance on an isolated network instead of searching for another public target.

---

## Common Mistakes

- Testing a domain that resembles the lab but is not the assigned URL.
- Sending a crafted link to a colleague or a real user.
- Using a payload that contacts an external host.
- Assuming all three families use the same context break.
- Reporting a risk claim as if it were a lab observation.
- Forgetting to capture the harmless marker result before crafting a payload.
- Pasting session cookies into screenshots.
- Treating an unavailable lab as a reason to test a random public site.
- Claiming a finding when the success dialog never appeared.

---

## Cleanup Instructions

Clean up at the end of the session.

1. Close the lab tab and the dedicated browser profile.
2. Stop the intercepting proxy.
3. Save notes and evidence in the dedicated folder.
4. If you used a local fallback target, stop and remove its container or restore its snapshot.

```bash
docker stop dvwa-lab
docker rm dvwa-lab
```

Purpose and explanation. These two commands apply only to the local fallback path. The first stops the container. The second removes it and discards its writable layer. If you used only the Academy labs, there is nothing to remove on your machine beyond browser state and proxy logs. Clear the dedicated browser profile data so lab cookies do not persist. Confirm that no crafted link remains in a shared chat or document. [[Cleanup-and-Restoration]] explains the professional reason for cleanup.

---

## Discussion Questions

1. Why is finding the output context more important than memorizing payload strings?
2. How does a stored XSS finding differ in impact from a reflected one?
3. Why does DOM-based XSS sometimes leave no trace in the server response?
4. What defense stops all three families, and what defense stops only one?
5. Why must a report separate the lab dialog from the real-world risk statement?
6. How would you retest a lab after a developer applies output encoding?
7. What would you do if the invited lab were unavailable on the day of the exercise?

---

## Further Learning Resources

- `07-Web-Security/` in this vault for browser security, same-origin policy, and output encoding.
- [[Burp-Suite-and-ZAP-for-Validation]] for proxy-based request handling.
- [[Web-Application-Penetration-Testing]] for methodology context.
- [[DVWA-Injection-Scenario]] for a local fallback exercise in an isolated lab.
- [[Juice-Shop-Basics-Scenario]] for the observation-first approach.
- [[Full-Web-App-Pentest-Scenario]] for an integrated assessment.
- PortSwigger Web Security Academy official documentation. Verify current lab availability, account rules, and terms before use.

## References
- [PortSwigger Web Security Academy](https://portswigger.net/web-security) — PortSwigger. Verify current access terms. Accessed 2026-11-26.
- [OWASP Cross Site Scripting Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OWASP DOM-based XSS](https://owasp.org/www-community/attacks/DOM_Based_XSS) — OWASP. Accessed 2026-11-26.
- [OWASP Top 10 2025](https://owasp.org/www-project-top-ten/) — OWASP. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
- [MDN Web Docs on XSS](https://developer.mozilla.org/en-US/docs/Glossary/Cross-site_scripting) — Mozilla. Accessed 2026-11-26.
- [NIST SP 800-115](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. Accessed 2026-11-26.
- [CVSS v4.0 specification](https://www.first.org/cvss/v4.0/) — FIRST. Accessed 2026-11-26.
