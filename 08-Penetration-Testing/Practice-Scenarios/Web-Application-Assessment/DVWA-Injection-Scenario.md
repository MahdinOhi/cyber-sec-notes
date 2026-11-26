---
title: "Scenario: DVWA Injection - SQL and Command Injection Validation"
aliases:
  - DVWA Injection Scenario
tags:
  - penetration-testing
  - scenario
  - web-application
  - dvwa
  - injection
type: scenario
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Practice Scenarios - Web Application Assessment
difficulty: Beginner
---

# Scenario: DVWA Injection - SQL and Command Injection Validation

This scenario teaches controlled validation of two injection weaknesses. You work against a local DVWA (Damn Vulnerable Web Application) instance inside an isolated lab. You learn what injection is, why it happens, and how to prove it without causing damage. The exact payload sequence lives in a separate Solutions note, not here.

> [!info]+ Key idea
>
> Injection happens when an application sends untrusted input to an interpreter as part of a command or query. In this lab you confirm that two DVWA features trust user input, and you record proof inside a boundary you control.

---

## Scenario Title

DVWA Injection - Validating SQL Injection and Command Injection in a Local Lab

---

## Difficulty Level

Beginner to early intermediate. You should understand basic HTTP requests and the idea of a database query. You do not need database administration experience. Read [[SQL-Injection-Validation]] and [[Command-Injection-Validation]] before you start. Those notes explain the mechanisms in depth, so this scenario focuses on applying them in a structured exercise.

The main challenge is restraint. DVWA makes injection easy at its lowest security level. A beginner can get a dramatic result quickly. The professional skill is to stop, document the precondition, and explain why the result matters.

---

## Estimated Completion Time

Four to five hours. This includes setup, walking both vulnerability classes, recording evidence, and writing a short finding. Allow extra time if you are new to database concepts or to the intercepting proxy.

---

## Learning Objectives

By the end of this scenario you can:

1. Explain how untrusted input reaches a database or command interpreter.
2. Write a hypothesis before you send a crafted test input.
3. Validate SQL injection and command injection without destructive actions.
4. Record proof that supports each validated finding.
5. Recommend parameterized queries and avoidance of shell invocation.

---
## Background Story

A fictional company runs a training platform for new application security students. The platform includes a deliberately vulnerable PHP and MySQL application called DVWA. The company wants students to practice injection validation on a target that cannot affect real users.

You are the authorized assessor. You receive a lab address and permission to test two features. The first feature is a form that looks up a user by an identifier. The second feature is a diagnostic page that accepts a network address and runs a system command on it. The company suspects both features trust input. Your job is to confirm or reject that suspicion with evidence.

The story is fictional. The target is local. You never test a real application with these techniques. You never use a real customer identifier or a real network address outside the lab.

---

## Lab Architecture

DVWA is a small web application written in PHP (Hypertext Preprocessor) with a MySQL database. It ships with several vulnerability modules and a security level control. The levels are commonly named low, medium, high, and impossible. Each level changes how much input filtering the application applies. The impossible level demonstrates a stronger implementation. Teachers use the levels to show how defenses change behavior.

Licensing and availability note. DVWA is an open source project distributed through a public source repository. Verify the current license text, supported PHP version, and installation method from the official repository before you build the lab. Project activity and packaging can change. Treat any fixed version claim in a tutorial as a snapshot, not a permanent fact. The same caution applies to MySQL or MariaDB images and to any container image you pull.

The lab uses an attacker workstation and a target virtual machine on an isolated network. DVWA runs on the target. The attacker workstation runs a browser, an intercepting proxy, and `curl`. The proxy lets you see and modify requests before they reach the application.

Use a host-only or internal network. The target must not route to the public internet. If you run DVWA in containers, keep all published ports on the lab interface only. Take a snapshot of the target before you begin. You will change application data during the exercise.

---

## Required Software

Prepare the following items.

- A virtualization platform for the two virtual machines. Check its license for your use case.
- A target virtual machine with a web server, PHP, and MySQL or MariaDB. A container bundle is simpler if you are new to manual installation.
- DVWA from its official source repository. Review the license and setup notes first.
- A Linux attacker workstation with a browser and terminal.
- Burp Suite Community edition or OWASP ZAP for request inspection. Both have free learning editions. Check current terms before use.
- `curl` for direct requests.
- A text editor for notes.

The following example starts a DVWA-style container on the lab network. Image names and tags change, so confirm the exact name from the official project documentation before you run it.

```bash
# Run on the target virtual machine, on the isolated lab network only.
docker network create labnet
docker run -d --name dvwa-lab --network labnet -p 8080:80 vulnerable-app/dvwa:latest
docker ps --filter name=dvwa-lab
```

Purpose and explanation. The first command creates an isolated Docker bridge network. The second command starts a detached container, attaches it to that network, and maps port 8080 on the host to port 80 in the container. The third command verifies that the container is running. If your chosen image uses a different name or port, adjust the command to match the official documentation. Do not expose the port on a public interface. After the container starts, open the setup page and initialize the database as the project instructions require.

---

## Network Topology

The lab has two virtual machines on one isolated subnet. The attacker sends requests through a proxy to the target. The database sits behind the application on the target machine.

```mermaid
flowchart TD
  A["Attacker virtual machine"] --> B["Browser"]
  B["Browser"] --> C["Intercepting proxy"]
  C["Intercepting proxy"] --> D["Isolated lab network"]
  D["Isolated lab network"] --> E["DVWA web server"]
  E["DVWA web server"] --> F["MySQL database"]
  E["DVWA web server"] --> G["Host command shell"]
  F["MySQL database"] --> H["Fictional lab data only"]
  G["Host command shell"] --> H["Fictional lab data only"]
```

Read the diagram from left to right. The browser sends a request to the proxy. The proxy forwards it over the isolated network to the web server. The web server may query the database or invoke a host command. Both paths matter in this scenario. The final node reminds you that all data and commands stay inside the lab.

Confirm the topology before you test. Ping the target address from the attacker machine. Verify that the proxy receives requests. If a request bypasses the proxy, your evidence will not match your notes.

---

## Scope and Authorization

Write a short scope document before any test. Use the fictional authorization in this scenario.

- Authorized target. One DVWA instance at the lab address assigned by your instructor, on the port you configured.
- Authorized modules. The SQL injection module and the command injection module only.
- Allowed activity. Sending crafted input to those two modules, observing responses, and recording non-destructive proof.
- Prohibited activity. Testing other modules, scanning outside the lab subnet, deleting database records, running commands that change the host, and targeting any public system.
- Test window. A recorded block of time.
- Emergency stop. Stop immediately if the application becomes unresponsive or if you find yourself outside the two modules.

Use [[Scope-Definition]] and [[Testing-Boundaries]] to shape the document. Keep it with your evidence. If you want to test a third module, write a scope change first. [[Rules-of-Engagement-Template]] provides a fuller structure for real engagements.

> [!warning]+ Lab only
>
> Injection testing against a system you do not own is unauthorized access in many jurisdictions. This permission covers only your local lab target. Never reuse a payload from this exercise on a public site.

---

## Initial Conditions

Check these conditions before you begin.

- DVWA is installed and the database is initialized.
- You can log in with the lab credentials provided by your instructor.
- The security level is set to low for the first exercise. Record that setting in your notes.
- The proxy is configured in the browser and you can see requests.
- A snapshot exists for the target virtual machine.
- Your note file contains the scope summary and a timestamp.

Verify the service with a request to the login page.

```bash
curl -sS -o /dev/null -w "%{http_code}\n" http://192.168.56.21:8080/login.php
```

Purpose and explanation. The command prints the HTTP status code for the login page. A 200 code means the page answered. A 404 code suggests a wrong path or port. A connection error suggests the container is not running. Use your own lab address and port. Do not continue until the target answers as expected.

---

## Starting Information

You receive the following brief.

- The application is DVWA. It is a training tool.
- Two modules are in scope. One accepts an identifier for a lookup. One accepts an address for a diagnostic command.
- The security level is low for the first run.
- No database schema is provided. You must infer the query shape from behavior.
- The client wants proof that input is trusted, plus a short explanation of impact.

This is a gray-box starting point. You know the application name and the modules, but not the code. [[Gray-Box-Testing]] describes this style. Record your assumptions. For example, assume the lookup module builds a query that includes your input. You will test that assumption rather than assert it.

---

## Reconnaissance Tasks

Reconnaissance in this scenario means learning how the two modules behave before you change anything.

1. Log in and open the SQL injection module. Read the on-page instructions. DVWA modules often include teaching text.
2. Submit a normal value. Observe the full response. Note the exact text and any fields displayed.
3. Submit an empty value. Note how the application responds.
4. Open the command injection module. Submit a normal loopback address such as `127.0.0.1`. Note the output format.
5. In the proxy, capture one request from each module. Save the raw request as evidence.

Use `curl` to repeat a normal request from the command line.

```bash
curl -sS -X GET "http://192.168.56.21:8080/vulnerabilities/sqli/?id=1&Submit=Submit" \
  -H "Cookie: PHPSESSID=lab-session-value" | head -n 30
```

Purpose and explanation. This command sends a GET request with a normal identifier. The `-X GET` flag sets the method. The `-H` flag adds a session cookie copied from your own lab browser. The `head` command limits the output. Never copy a real session cookie from a system you do not own. The cookie value shown here is a fictional placeholder. A typical response contains a name and a surname drawn from the lab database. Treat any example output you see as illustrative until you capture your own.

Common errors include a missing cookie, which returns a login redirect, and a wrong path, which returns 404. Fix the request before you interpret the result.

---

## Enumeration Tasks

Build a structured picture of the two features.

1. Record the request method, parameter names, and parameter positions for each module.
2. Note which parameters appear in the URL and which appear in the request body.
3. Observe how the application reports errors. Does it show database messages, stack traces, or a generic page?
4. Count the columns displayed by the lookup module. This helps you reason about the query shape.
5. Note the command output format in the diagnostic module. Does it show raw command output or a formatted summary?

The following HTTP block shows the shape of a captured request. Values are illustrative placeholders, not captured data.

```http
GET /vulnerabilities/sqli/?id=1&Submit=Submit HTTP/1.1
Host: 192.168.56.21:8080
Cookie: PHPSESSID=lab-session-value
Accept: text/html
```

Purpose and explanation. This block documents a request structure. It helps you plan validation and reproduce it later. Replace the host and cookie with your own lab values. Never paste this block into a report as captured output unless you actually captured it yourself.

Keep an inventory table with one row per parameter. Include the module, parameter name, location, observed normal value, and response summary.

---

## Vulnerability Analysis Tasks

Now turn observations into candidate weaknesses. Read [[Vulnerability-vs-Threat-vs-Risk]] for the vocabulary.

For the lookup module, reason about how a query might include your input. Ask these questions in your notes.

1. Does the response change in a structured way when the identifier changes?
2. Does the application reveal database error text when input is unusual?
3. Does a quoted value change the response in a way that suggests the query is being altered?

For the diagnostic module, ask these questions.

1. Does the application appear to pass your input to a shell or command processor?
2. Does the output look like raw command output?
3. Does a separator character change the response in a way that suggests more than one command ran?

Do not write the actual test strings here. This is a beginner exercise and the full test sequence belongs in the Solutions note. Write down the hypothesis instead. A good hypothesis has a precondition and a predicted observation. For example: if the lookup builds a query by string concatenation, then a value that closes the current string context will change the query structure and the response.

Assign a candidate identifier to each hypothesis. Track status as candidate, validated, or disproved. This discipline keeps analysis separate from proof.

---

## Exploitation Validation Tasks

This is where you prove or disprove each candidate. The complete step-by-step sequence is in [[DVWA-Injection-Solution]]. Read that note only after you have formed your own hypotheses and tried to reason through the logic. Using the solution first removes the learning value.

Your validation rules are simple.

- Stay inside the two in-scope modules.
- Use only input that reads data or demonstrates command execution in a harmless way.
- Do not delete records, change configuration, or affect processes outside the lab.
- Record the exact input and the exact response for each test.
- Stop as soon as you have enough evidence to support a conclusion.

Proof of SQL injection means showing that your input changed the query result in a way the application did not intend. Proof of command injection means showing that your input caused an additional command to run in the lab host. A harmless demonstration is enough. For example, a command that prints a fixed label proves execution without changing state. Do not use destructive commands.

After validation, write two short statements. The first states what you proved for the lookup module. The second states what you proved for the diagnostic module. Each statement must name the evidence file that supports it. [[Exploit-Validation-Methods]] explains what counts as proof.

> [!note]+ Why the solution is separate
>
> This scenario teaches reasoning. The Solutions note teaches execution. Keeping them apart lets you practice both skills without giving away the answer at the moment you need to think.

---

## Privilege Analysis Tasks

Injection often changes the privilege story. Analyze that change without expanding it.

1. Identify the account that the application uses to connect to the database. You may infer this from documentation or from the lab setup, not from an unauthorized file read.
2. Describe what that account can do. Can it read only application tables, or can it change schema?
3. Identify the operating system account under which the web server runs.
4. Explain why command injection inherits the web server account's privileges rather than your browser user's privileges. [[Linux-Privilege-Model]] explains process identity on a Linux host.
5. Note the horizontal and vertical boundary implications. Reading another user's record is horizontal. Reading an administrator table or running a host command is vertical.

Do not attempt to turn command execution into a higher-privilege path in this scenario. That would exceed the scope. Record the observation and move on. [[Privilege-Escalation-Detection]] explains how defenders watch for this kind of activity.

---

## Evidence Collection Tasks

Collect minimal, accurate evidence for each validated finding.

- The raw request and response for one successful SQL injection demonstration.
- The raw request and response for one successful command injection demonstration.
- A screenshot of the application state that shows the result.
- The security level setting recorded at the time of the test.
- Your hypothesis notes, including any candidate that was disproved.

Save evidence in text files whenever possible. Text is easy to review and easy to redact. If you capture a screenshot, check it for session values before you store it. [[Evidence-Collection]] gives the general standard.

Label any example data as fictional lab data. Never claim that a response came from a real system. If you rewrite a command for clarity in your report, say that you reformatted it and keep the original in the evidence file.

---

## Reporting Tasks

Write two findings plus a short summary. Use [[Reporting-in-Penetration-Testing]] and [[Exploitation-Documentation]] for structure.

Each finding should contain the following parts.

1. Title. Name the weakness and the affected module.
2. Scope statement. Name the authorized target and module.
3. Precondition. State the security level and access required.
4. Reproduction steps. Write the exact steps at a level that another student can follow, without pasting a payload into the executive summary.
5. Evidence reference. Name the evidence file.
6. Root cause. Explain that untrusted input was included in an interpreter without adequate separation.
7. Impact. Describe what a real attacker could do if this were a production system. Keep the claim proportional to the evidence.
8. Remediation. Recommend parameterized queries for the database case and avoidance of shell invocation for the command case. See [[File-Upload-Validation]] and [[SQL-Injection-Validation]] for related defense discussion.
9. Severity. Use [[CVSS-v4.0]] with the current v4.0 metric names. Add [[EPSS-and-Exploit-Prediction]] context where it is relevant, and check [[CISA-KEV-Catalog]] for real-world exploitation status without quoting a fixed count.

Write an executive summary that avoids jargon. A manager needs to know that two features trusted user input and that the lab proof was contained. Keep the technical detail in the finding sections.

---

## Expected Observations

At the low security level, you should observe the following.

- The lookup module responds differently when input changes the query structure.
- The response can show more rows than a single normal identifier would return.
- The diagnostic module shows output that includes the result of an added command.
- The application does not prevent either behavior at this level.

At higher security levels, the same input should fail or produce a different response. That difference is the teaching point. Record how each level changes behavior if your instructor asks you to compare levels.

You should not observe database destruction, host changes, or access to other virtual machines. If you do, stop and restore the snapshot. Your evidence should contain only fictional lab data.

---

## Hints

- Form the hypothesis before you send a test string. Write it in one sentence.
- If a test produces no visible change, inspect the full response rather than the rendered page only.
- If the application redirects to login, your session cookie is missing or stale.
- If you cannot tell whether a command ran, use a harmless read-only command that prints a fixed label.
- Compare the low and impossible levels to understand what the defense changes.
- Open [[DVWA-Injection-Solution]] only after your notes contain at least two written hypotheses.
- If your report feels too confident, check whether every claim has an evidence file behind it.

---

## Common Mistakes

- Using a destructive command to prove command injection. A harmless label is enough.
- Deleting or modifying lab records during SQL injection validation.
- Testing a public website with a payload learned in this lab.
- Treating DVWA's low security level as representative of real applications.
- Pasting a session cookie or token into a shared document.
- Reporting a candidate as confirmed before you have response evidence.
- Forgetting to record the security level, which makes the result hard to reproduce.
- Quoting an old CVSS version name when the current standard is v4.0.
- Assuming a fixed vulnerability catalog count in a report.

---

## Cleanup Instructions

Restore the lab and remove artifacts at the end of the session.

1. Close the proxy and the lab browser profile.
2. Save notes and evidence in the dedicated folder.
3. Reset DVWA to a clean state if your build provides a reset option. Otherwise restore the target snapshot.
4. Remove the container if you created it for this session.

```bash
docker stop dvwa-lab
docker rm dvwa-lab
```

Purpose and explanation. The first command stops the container. The second command removes it, discarding the writable layer that holds any database changes. The image remains for a clean restart. If you installed DVWA directly on a virtual machine, restore the snapshot instead. Verify that no port remains published to a public interface. Delete screenshots that show session values. [[Cleanup-and-Restoration]] explains the professional reason for full restoration.

---

## Discussion Questions

1. Why is a harmless demonstration of command execution enough for a finding?
2. What is the difference between a database account's privileges and your browser user's privileges?
3. How does the security level setting change the validity of your conclusion?
4. Which defense stops the database case, and which stops the command case?
5. Why should a report keep payloads out of the executive summary?
6. What would you do differently if the client gave you written permission for a third module?
7. How would you explain injection risk to a non-technical manager in two sentences?

---

## Further Learning Resources

- [[DVWA-Injection-Solution]] for the complete walkthrough and the reasoning behind each step.
- [[SQL-Injection-Validation]] for the database mechanism in depth.
- [[Command-Injection-Validation]] for the command execution mechanism in depth.
- [[Web-Application-Penetration-Testing]] for the place of this exercise in the methodology.
- [[Juice-Shop-Basics-Scenario]] for the observation-first approach that should precede validation.
- [[Full-Web-App-Pentest-Scenario]] for an integrated assessment.
- `07-Web-Security/` in this vault for HTTP internals and injection defenses.
- Official DVWA repository and setup documentation. Verify current license, version, and installation steps before use.

## References
- [DVWA project repository](https://github.com/digininja/DVWA) — DVWA maintainers. Verify current license and setup instructions. Accessed 2026-11-26.
- [OWASP Injection](https://owasp.org/www-community/Injection_Flaws) — OWASP. Accessed 2026-11-26.
- [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
- [OWASP Top 10 2025](https://owasp.org/www-project-top-ten/) — OWASP. Accessed 2026-11-26.
- [NIST SP 800-115](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. Accessed 2026-11-26.
- [CVSS v4.0 specification](https://www.first.org/cvss/v4.0/) — FIRST. Accessed 2026-11-26.
