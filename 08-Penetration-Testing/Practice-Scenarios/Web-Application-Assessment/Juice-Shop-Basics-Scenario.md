---
title: "Scenario: Juice Shop Basics - Web Application Assessment"
aliases:
  - Juice Shop Basics Scenario
tags:
  - penetration-testing
  - scenario
  - web-application
  - juice-shop
type: scenario
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Practice Scenarios - Web Application Assessment
difficulty: Beginner
---

# Scenario: Juice Shop Basics - Web Application Assessment

This scenario teaches the first pass of a web application assessment. You work inside an isolated lab against a local instance of OWASP Juice Shop. You practice observation, structured exploration, and evidence handling. You do not receive a step-by-step walkthrough here. The goal is to build judgment, not to memorize a sequence of clicks.

> [!info]+ Key idea
>
> A web application assessment starts with careful observation and a clear boundary. In this lab you map a deliberately vulnerable shop, record what the application reveals, and decide which observations deserve deeper validation later.

---

## Scenario Title

Juice Shop Basics - A Guided First Pass Against a Deliberately Vulnerable Web Application

---

## Difficulty Level

Beginner. You need basic familiarity with HTTP (Hypertext Transfer Protocol), a browser, and the command line. You do not need prior exploit development experience. The scenario assumes you have read [[Introduction-to-Penetration-Testing]] and [[Web-Application-Penetration-Testing]], and that you understand the authorization ideas in [[Authorization-and-Written-Permission]].

The difficulty is low because the target is designed to be explored. The challenge is discipline. You must resist the urge to jump to an exploit before you understand the application and the scope.

---

## Estimated Completion Time

Three to four hours for a first run. A careful reader who documents every step may need five hours. The time includes environment setup, exploration, note taking, and a short debrief. It does not include time spent installing tools on a new machine.

---

## Learning Objectives

By the end of this scenario you can:

1. State the purpose of an observation-first web application assessment.
2. Map visible routes and API calls from a local training shop.
3. Distinguish a recorded observation from a candidate weakness.
4. Tie each reported claim to a specific piece of evidence.
5. Keep every action inside the written lab scope.

---
## Background Story

A training organization runs a fictional internal security course. The course needs a safe web target where students can practice the early phases of an assessment. The organization deploys a local copy of OWASP Juice Shop inside a lab network. The lab is physically and logically separated from production systems.

You play the role of an authorized assessor. Your client is the fictional training organization, not a real shop. The client wants to know whether a new student can observe the application accurately and stay inside the agreed boundary. The client also wants a short list of areas that merit deeper testing in a later exercise.

This story matters. Because the target is fictional and local, every action stays inside a controlled environment. You never contact a public Juice Shop instance. You never test a real storefront. You do not collect real customer data. The whole exercise is a simulation with written permission.

---

## Lab Architecture

The lab uses two virtual machines on an isolated host-only network. The first machine is the attacker workstation. It runs a browser, a command-line terminal, and an intercepting proxy. The second machine is the target. It runs OWASP Juice Shop inside a container.

OWASP Juice Shop is an open source, deliberately vulnerable web application written in JavaScript (Node.js). The OWASP (Open Web Application Security Project) community maintains it as a flagship project. It models a small online store with a front end, an application programming interface (API), and a database. It includes many documented weaknesses across the OWASP Top 10. Because the weaknesses are intentional, the application is a teaching tool rather than a production product.

Licensing and availability note. Juice Shop is published as open source under a permissive license, and container images are distributed through public registries. Terms, image tags, and project ownership can change over time. Verify the current license text and the current image name from the official project repository before you rely on them. This scenario flags that point instead of asserting a fact that may drift. The same caution applies to every third-party tool named in this vault.

You can run the target from a container image or from a source checkout. The container route is simpler for beginners. Use a pre-built image from the official project registry, or build from the official repository after reviewing its license. Keep the container on the lab network only. Do not publish its ports to the internet.

The attacker workstation uses a standard Linux distribution in a virtual machine. You can also use a host operating system if it is on the same isolated network. Use a dedicated browser profile for lab work. A separate profile keeps lab cookies and history away from your daily browsing.

---

## Required Software

Install and verify the following items before you begin.

- A virtualization platform such as VirtualBox or VMware Workstation Player. These are common in training labs. Check the current license of each product for your use case.
- A Linux virtual machine for the attacker workstation. Any current distribution with a browser and terminal works.
- Docker Engine on the target virtual machine, or a Node.js runtime if you run Juice Shop from source.
- A current web browser with developer tools. Firefox and Chromium both work.
- An intercepting proxy such as Burp Suite Community edition or OWASP ZAP. Both have free editions for learning. Check current terms before use. [[Burp-Suite-and-ZAP-for-Validation]] explains how these tools fit into the validation phase.
- A terminal emulator and a text editor for notes.
- `curl` for direct HTTP requests. It ships with most Linux distributions.

The following command pulls a Juice Shop image and starts it on the lab network. The exact image name and tag must be confirmed from the official project documentation at the time of your lab.

```bash
# Run on the target virtual machine, on the isolated lab network only.
docker pull bkimminich/juice-shop:latest
docker run -d --name juice-shop-lab --network labnet -p 3000:3000 bkimminich/juice-shop:latest
docker ps --filter name=juice-shop-lab
```

Purpose and explanation. The first command downloads the image. The second command starts a detached container named `juice-shop-lab`, attaches it to a Docker network named `labnet`, and maps container port 3000 to host port 3000. The third command confirms that the container is running. The `--network labnet` value assumes you created an isolated bridge network first. If you did not, create one with `docker network create labnet`. Do not use `--network host` on a machine that has internet access, because it can expose the service more widely than you intend.

A typical confirmation lists the container name, status, and published port. Treat any sample output you see in tutorials as illustrative. Your own output depends on your Docker version and image tag.

---

## Network Topology

The lab network is a host-only or internal network. It has no route to the public internet from the target. The attacker workstation and the target share a single subnet.

```mermaid
flowchart TD
  A["Host machine"] --> B["Attacker virtual machine"]
  A["Host machine"] --> C["Target virtual machine"]
  B["Attacker virtual machine"] --> D["Browser and proxy"]
  C["Target virtual machine"] --> E["Juice Shop container"]
  D["Browser and proxy"] --> F["Isolated lab network"]
  E["Juice Shop container"] --> F["Isolated lab network"]
  F["Isolated lab network"] --> G["No route to public internet"]
```

Read the diagram from top to bottom. The host machine runs both virtual machines. The attacker machine holds the browser and proxy. The target machine holds the container. Both virtual machines meet on the isolated lab network. The final node records the most important property: the network cannot reach the public internet from the target side. Before you start, confirm this property with a route check and a ping test. If the target can reach the internet, stop and fix the lab.

---

## Scope and Authorization

Every assessment starts with written permission. In this lab, permission is fictional but explicit. Write a short scope document before you touch the target. Include the following points.

- Authorized target. The single Juice Shop container at the lab address assigned by your instructor, for example `192.168.56.20` on port 3000. Use the address from your own lab.
- Authorized tester. You, working alone on the attacker workstation.
- Allowed activity. Passive observation, browsing, HTTP request inspection, and non-destructive functional testing inside the application.
- Prohibited activity. Scanning or testing any address outside the lab subnet. Testing public Juice Shop instances. Denial of service. Deleting the database. Modifying the host machine or other virtual machines.
- Test window. A defined block of time recorded in your notes.
- Emergency stop. A rule that ends the test immediately if the target becomes unstable or if you discover an address outside the lab.

This scope mirrors the ideas in [[Scope-Definition]] and [[Testing-Boundaries]]. Keep the document with your evidence. If you later want to test a second address, write a scope change before you do so. Technical reach is not permission.

> [!warning]+ Fictional authorization only
>
> This scenario grants permission only for the local lab address you control. It grants no permission for any public system. Never point a proxy, scanner, or script at a target that is not in your written scope.

---

## Initial Conditions

Set up the following conditions before you begin.

- The target container is running and reachable from the attacker workstation.
- The attacker browser uses a dedicated lab profile with no saved credentials from other work.
- Your intercepting proxy is installed but not yet forwarding traffic. You will enable it deliberately.
- Your note file is open with a timestamp and the scope summary pasted at the top.
- Snapshots exist for both virtual machines. A snapshot lets you restore a clean state after the exercise.
- No other person depends on the target. The lab is yours for the test window.

Check reachability with a simple request. Replace the address with your own lab address.

```bash
curl -sS -o /dev/null -w "%{http_code}\n" http://192.168.56.20:3000/
```

Purpose and explanation. The `-sS` flags keep the output quiet but still show errors. The `-o /dev/null` flag discards the response body. The `-w` flag prints the HTTP status code. A code in the 200 range means the service answered. A connection error means the container is not reachable or the address is wrong. Do not continue until you get a valid answer from your own lab target.

---

## Starting Information

You receive only the information a real client might provide at the start.

- The application name is Juice Shop. It is a training storefront.
- The target is a single host on the lab network.
- The application has a web interface and a backing API.
- No credentials are provided. You are not told which weaknesses exist.
- The client asks for a short observation report, not for a full compromise.

This limited starting point models a gray-box assessment. You know the technology and the purpose, but you do not know the internal details. [[Gray-Box-Testing]] describes this testing style. Your first job is to turn vague information into a concrete map of the application.

Record your starting assumptions in your notes. For example, write down that port 3000 is the expected service port. Later you can confirm or correct that assumption. Assumption tracking is a professional habit that prevents quiet errors.

---

## Reconnaissance Tasks

Reconnaissance means gathering information without changing the target. In this lab you focus on active reconnaissance against the authorized host. [[Passive-vs-Active-Reconnaissance]] explains the difference. Keep every request inside the lab subnet.

Perform these tasks.

1. Confirm the service banner. Request the root page and read the response headers. Note the server header and any framework hints.
2. List the pages and endpoints you can see without logging in. Walk the visible navigation.
3. View the page source of the root page. Look for script names, framework markers, and comments.
4. Open the browser developer tools and review the network tab. Note which requests the application makes on load.
5. Identify the API base path. Many single-page applications call a JSON API. Note the path pattern you observe.

Use `curl` to inspect headers directly.

```bash
curl -sS -I http://192.168.56.20:3000/
```

Purpose and explanation. The `-I` flag sends a HEAD request and prints only response headers. You use it to learn the server type and configuration without downloading a large body. Read the headers as clues, not as facts. Frameworks can change their default headers. A header that looks informative may be configured deliberately.

Next, fetch a small part of the page source.

```bash
curl -sS http://192.168.56.20:3000/ | head -n 40
```

Purpose and explanation. This command prints the first forty lines of the home page. Look for the application title, linked scripts, and the element where the client-side framework mounts. Do not paste large portions of third-party code into your report. Summarize what you find and keep a small, relevant excerpt as evidence.

A common error is to treat the browser view as the whole application. The browser shows the rendered result. The network tab shows the underlying requests. Both views matter. Record them separately.

---

## Enumeration Tasks

Enumeration means building a structured inventory of the application. In a web assessment, you enumerate routes, parameters, API endpoints, and functions. [[HTTP-and-HTTPS-Enumeration]] and [[Service-Enumeration]] cover the underlying ideas.

Work through these tasks.

1. Create a table of every route you can reach without authentication. Include the method, the path, and a short description.
2. Record every input field you find. Note the field name and whether the request uses GET (query string) or POST (request body).
3. Inspect the JavaScript files that the page loads. Note any endpoint strings that appear there. Do not attempt to exploit anything yet.
4. Map the API calls you observed in the browser network tab. Group them by function, such as login, product listing, and basket operations.
5. Check how the application handles a missing or invalid session. Note the response status and any redirect.

The following example uses `curl` to request a route and show only the status line. The exact route is illustrative; use a route you actually observed in your lab.

```bash
curl -sS -o /dev/null -w "%{http_code} %{url_effective}\n" http://192.168.56.20:3000/api/products
```

Purpose and explanation. This command confirms whether a guessed API path answers. The status code helps you classify the response. A 200 code suggests the path exists. A 401 or 403 code suggests the path exists but requires access. A 404 code suggests the path is absent or hidden. Never assume that a 404 proves a path is safe. Applications can hide routes behind custom responses.

Keep your enumeration table in a plain text or Markdown file. A clean inventory is more useful later than a pile of screenshots.

---

## Vulnerability Analysis Tasks

Vulnerability analysis means turning observations into candidate weaknesses. A candidate is not a confirmed finding. You must validate a candidate before you report it. [[Manual-Vulnerability-Verification]] explains why a scanner result or a suspicious parameter is not proof.

In this beginner scenario, your analysis task is limited. Do the following.

1. For each input field in your table, write down what the field appears to do and what data it accepts.
2. Note places where the application includes user input in a response. These are candidate reflection points.
3. Note places where the application seems to trust client-side state, such as a value stored in the browser.
4. Note any API call that returns more data than the screen displays.
5. Assign each candidate a short label and a reason. Do not assign a severity yet.

You may use a simple note format like this.

```text
Candidate C1
  Observation: Search field value appears in the page after submit.
  Why it matters: Reflected input can indicate a script injection risk.
  Status: Candidate only, not validated.
```

Purpose and explanation. This text block is a note template, not program code. It forces you to separate observation from interpretation. The status line prevents accidental overclaiming. Keep candidates that you cannot validate in a separate list so they do not become false findings.

For severity work later, use [[CVSS-v4.0]]. The current standard is CVSS v4.0. It uses Base, Threat, Environmental, and combined score sets. It no longer uses the old Scope metric. [[EPSS-and-Exploit-Prediction]] and [[CISA-KEV-Catalog]] add exploitation context. Do not quote a fixed KEV count because that catalog changes daily.

---

## Exploitation Validation Tasks

This is a beginner scenario. You do not receive a full exploit walkthrough here. Do not attempt to compromise the application in this first pass. Your task is to decide which candidates deserve validation in a later, separately authorized exercise.

For each candidate, answer three questions in your notes.

1. What observation supports this candidate?
2. What would a safe validation look like inside this lab?
3. What evidence would prove or disprove the candidate?

If you want a worked example of a deeper web validation, study [[DVWA-Injection-Solution]] in the Solutions folder. That note belongs to a different scenario, but it demonstrates the discipline of proving an issue inside a controlled lab. For the full web assessment workflow, see [[Web-Application-Exploitation-Workflow]].

> [!note]+ No solution inline
>
> This scenario intentionally withholds the exact payloads and click sequence. The learning goal is observation and judgment. A separate Solutions note can hold a walkthrough without weakening this exercise.

When you do validate in a later exercise, keep every action non-destructive. Do not delete records. Do not change another user's data. Do not upload files that execute on the host. [[Safe-Validation-in-Labs]] gives the general rules.

---

## Privilege Analysis Tasks

A web application assessment also looks at privilege boundaries. In this first pass, stay at the observation level.

1. Identify the roles you can infer from the interface. A store might have anonymous visitor, registered customer, and administrator.
2. Note which pages or API calls appear to require a higher role.
3. Record how the application signals identity. Look for session cookies or tokens in the network tab, but do not copy a token into your report.
4. Describe the difference between a horizontal boundary, where one user should not read another user's data, and a vertical boundary, where a customer should not reach administrator functions. [[Horizontal-vs-Vertical-Privilege-Escalation]] defines these terms in a system context.
5. Write down which boundary observations need deeper testing later.

Do not try to defeat authentication here. Recording a boundary and testing a boundary are different tasks. The client asked for an observation report in this scenario.

---

## Evidence Collection Tasks

Evidence must be accurate, minimal, and reproducible. Take only what you need to support a statement. [[Evidence-Collection]] and [[Evidence-Collection-PE]] describe the standards.

Collect the following items.

- A copy of your scope document with a timestamp.
- Your enumeration table as a text file.
- A small set of screenshots that show the application state you observed. Blur or omit any session token visible on screen.
- The exact commands you ran, copied from your terminal history into your notes.
- Response headers for the root page, saved as a text file.

Keep evidence in a dedicated folder named for the scenario and the date. Use clear file names such as `scope.txt`, `routes.md`, and `headers-root.txt`. Do not store real personal data. The lab contains only fictional data, so this is easy in practice, but the habit matters.

Never fabricate output. If you did not capture a line, do not write it as if you did. Mark any reconstructed example as illustrative. A report that mixes real and invented evidence loses trust immediately.

---

## Reporting Tasks

Write a short observation report for the fictional client. Use [[Reporting-in-Penetration-Testing]] and [[Exploitation-Documentation]] for structure. Keep the report focused on what you actually observed.

Include these parts.

1. Scope restatement. Name the single authorized address and the test window.
2. Method summary. Describe browsing, header inspection, and network tab review.
3. Application map. Summarize the routes and API groups you found.
4. Candidate list. Present candidates with observations, not conclusions.
5. Limitations. State clearly that no exploitation was performed in this pass.
6. Recommended next steps. List the candidates that merit validation in a separate exercise.

Write for two audiences. The executive summary uses plain language and avoids jargon. The technical section can name HTTP methods and status codes, but it must define them at first use. A finding that a manager cannot read is a finding that will not be fixed.

Review your report against this rule. Every claim needs a matching piece of evidence. If you cannot point to evidence, remove the claim or label it as an unverified assumption.

---

## Expected Observations

A correct first pass produces a modest but precise set of results. You should observe the following kinds of information.

- The service answers on the lab port you were given.
- The application is a single-page interface backed by a JSON API.
- Several routes are reachable without authentication.
- Some API calls return structured data that the screen does not fully display.
- The application uses client-side state for parts of the shopping flow.
- Session identity is carried in a cookie or token visible in request headers.

You should not observe a full compromise. You should not have credentials you did not start with. You should not have changed the lab database. If any of those happened, stop and restore your snapshot. Then review where your actions exceeded the scope.

Different Juice Shop builds expose different details. Treat this list as a guide, not as a fixed answer. Your own lab may show more or less. The quality of your work depends on accuracy, not on matching a predicted list.

---

## Hints

Use hints only after you have tried the task yourself.

- If you cannot reach the service, check the container status and the lab address before you check anything else.
- If the browser network tab looks empty, reload the page with developer tools already open.
- If a route returns an unexpected status, record the status exactly instead of guessing why.
- If your notes grow long, split them into an inventory file and a candidate file.
- If you feel tempted to try a payload, write the candidate down first. That pause is the point of the exercise.
- If a tool output confuses you, reproduce it with a simpler command before you draw a conclusion.

---

## Common Mistakes

- Scanning addresses outside the lab subnet. This breaks the scope and can affect systems you do not own.
- Treating a 404 response as proof that an endpoint is harmless.
- Copying a session token into a report or a shared note.
- Writing a candidate as a confirmed finding without validation.
- Forgetting to record the exact command that produced an observation.
- Using a personal browser profile and leaking lab state into daily browsing.
- Skipping the snapshot and then losing track of what changed.
- Quoting a fixed vulnerability database count that changes every day.
- Presenting illustrative output as captured evidence.

---

## Cleanup Instructions

Cleanup restores the lab and removes artifacts. Do this at the end of every session.

1. Stop the intercepting proxy and close the lab browser profile.
2. Save your notes and evidence in the dedicated folder. Do not leave sensitive files on the desktop.
3. Stop and remove the target container if you created it for this session.

```bash
docker stop juice-shop-lab
docker rm juice-shop-lab
```

Purpose and explanation. The first command stops the running container. The second command removes the stopped container. Removing the container discards its writable layer, which includes any changes you made during the exercise. The container image remains available for a fresh run. If you used a source checkout instead, stop the Node.js process and restore the virtual machine snapshot.

4. Restore both virtual machine snapshots if your platform supports it. A snapshot is the cleanest way to remove subtle changes.
5. Confirm that no lab port is still published to an interface that reaches the internet.
6. Delete temporary screenshot files that contain session tokens.

Cleanup is part of the assessment, not an afterthought. [[Cleanup-and-Restoration]] explains why restoration protects both the lab and the report.

---

## Discussion Questions

1. Why does the client ask for an observation report before a validation exercise?
2. Which observation in your inventory is the strongest candidate for deeper testing, and why?
3. How does an isolated network change the risk of a mistake during practice?
4. What is the difference between a candidate weakness and a confirmed finding?
5. Why must a report separate what you saw from what you inferred?
6. How would your scope change if the client added a second application to the test?
7. Which piece of evidence would you remove first if you had to shorten the report?

---

## Further Learning Resources

- OWASP Juice Shop project documentation and source repository. Read the setup guide and the current license text before running the application.
- OWASP Web Security Testing Guide. Use it as a reference for test categories and terminology.
- [[Web-Application-Penetration-Testing]] for the place of this scenario in the wider methodology.
- [[Gray-Box-Testing]] for the meaning of partial starting knowledge.
- [[DVWA-Injection-Scenario]] for a scenario that moves from observation into controlled validation.
- [[Full-Web-App-Pentest-Scenario]] for an integrated assessment that combines these skills.
- `07-Web-Security/` in this vault for HTTP internals and the OWASP Top 10.
- `05-Linux-and-Ethical-Hacking-Tools/` for deeper tool documentation. Do not duplicate that material here.

## References
- [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/) — OWASP. Project page. Accessed 2026-11-26.
- [Juice Shop source repository](https://github.com/juice-shop/juice-shop) — OWASP Juice Shop team. Verify current license and image name. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Current release. Accessed 2026-11-26.
- [OWASP Top 10](https://owasp.org/www-project-top-ten/) — OWASP. Current edition is 2025. Accessed 2026-11-26.
- [NIST SP 800-115](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. Information Security Testing and Assessment. Accessed 2026-11-26.
- [Penetration Testing Execution Standard](http://www.pentest-standard.org/) — PTES contributors. Accessed 2026-11-26.
- [CVSS v4.0 specification](https://www.first.org/cvss/v4.0/) — FIRST. Accessed 2026-11-26.
