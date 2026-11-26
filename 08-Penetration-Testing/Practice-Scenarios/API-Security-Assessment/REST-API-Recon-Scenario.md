---
title: "Scenario: REST API Recon - Documenting an Application Programming Interface"
aliases:
  - REST API Recon Scenario
tags:
  - penetration-testing
  - scenario
  - api-security
  - reconnaissance
type: scenario
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Practice Scenarios - API Security Assessment
difficulty: Beginner
---

# Scenario: REST API Recon - Documenting an Application Programming Interface

This scenario teaches the first phase of an API (application programming interface) assessment. You work against a local, deliberately vulnerable REST (representational state transfer) service inside an isolated lab. You learn to discover documentation, map endpoints, and record parameters without attacking anything. A separate Solutions note holds the detailed walkthrough.

> [!info]+ Key idea
>
> An API assessment begins with a precise map of what the service exposes. In this lab you find the service documentation, list its resources and methods, and build a request inventory that later validation can use.

---

## Scenario Title

REST API Recon - Building an Endpoint and Parameter Inventory in a Local Lab

---

## Difficulty Level

Beginner. You should understand HTTP methods, status codes, and JSON (JavaScript Object Notation). Read [[API-Penetration-Testing]] and [[Introduction-to-Reconnaissance]] before you start. Those notes explain why reconnaissance comes before validation.

The main skill is careful reading. API documentation is often available, and a beginner can collect a complete map by combining documentation with observed traffic.

---

## Estimated Completion Time

Three to four hours. This includes setup, documentation discovery, endpoint mapping, and writing a short inventory report. Allow extra time if you are new to JSON or to intercepting proxies.

---

## Learning Objectives

By the end of this scenario you can:

1. Discover API documentation on an authorized local target.
2. Build an endpoint and parameter inventory from documentation and responses.
3. Explain what a status code does and does not prove.
4. Identify observations that need a separate validation exercise.
5. Keep all reconnaissance requests read-only and inside scope.

---
## Background Story

A fictional company is launching a partner portal backed by a REST API. Before launch, the company asks you to inventory what the API exposes. The company worries that documentation may reveal more than intended and that old endpoints may still be reachable.

You are the authorized assessor. You receive one lab address and permission to perform read-only reconnaissance. You do not have credentials. You must work from public-facing documentation and unauthenticated responses. The target is a local training service, not a real company system.

The story is fictional. You never enumerate a public API without permission. You never send traffic to a real partner portal. Everything stays inside the lab network.

---

## Lab Architecture

The lab uses two virtual machines on an isolated network. The target runs a deliberately vulnerable API service. The attacker workstation runs a browser, `curl`, and an intercepting proxy. You can use a local vulnerable application bundle, a small Node.js or Python service written for training, or an intentionally vulnerable container from a trusted project.

Licensing and availability note. If you use a third-party vulnerable API image, verify its current license, image name, and maintenance status from the official repository before you rely on it. Container images and sample applications change. If you write a tiny training service yourself, keep it local and simple. In both cases, keep the service on the isolated network and never publish its port to the internet. Treat any version-specific tutorial as a snapshot to confirm.

A REST API exposes resources through URLs and uses HTTP methods to act on them. Common methods are GET (read), POST (create), PUT (replace), PATCH (modify), and DELETE (remove). Many APIs publish a machine-readable description, often in OpenAPI format. OpenAPI is a specification for describing API endpoints, parameters, and responses. A service may expose that description at a documented path. Finding it is a legitimate reconnaissance step when the target is in scope.

The target should include at least one documentation path and one undocumented endpoint. That combination teaches you to compare what the service says with what it actually answers.

---

## Required Software

Prepare the following items.

- A virtualization platform with host-only or internal networking. Check license terms for your use case.
- A target virtual machine running the vulnerable API service.
- A Linux attacker workstation with a browser and terminal.
- `curl` for direct requests.
- `jq` for reading JSON responses. It is optional but useful. Install it from your distribution package manager.
- Burp Suite Community edition or OWASP ZAP for request inspection. Both have free learning editions. Check current terms before use.
- A text editor for the inventory.

Confirm that `curl` is available.

```bash
curl --version | head -n 2
```

Purpose and explanation. This command prints the `curl` version and build information. You use it to confirm that the tool is installed before you depend on it. If the command is missing, install `curl` from your package manager. Known errors include a command-not-found message, which means installation is needed.

---

## Network Topology

The attacker sends requests over an isolated network to one API service. The service may expose documentation and several resource paths.

```mermaid
flowchart TD
  A["Attacker virtual machine"] --> B["Browser and proxy"]
  A["Attacker virtual machine"] --> C["curl requests"]
  B["Browser and proxy"] --> D["Isolated lab network"]
  C["curl requests"] --> D["Isolated lab network"]
  D["Isolated lab network"] --> E["API service"]
  E["API service"] --> F["Documentation endpoint"]
  E["API service"] --> G["Resource endpoints"]
  E["API service"] --> H["Legacy endpoint"]
```

Read the diagram from left to right. The attacker uses two paths to the same target: a browser with a proxy and direct `curl` requests. The API service exposes documentation, normal resources, and at least one legacy path. Your inventory should cover all three.

Verify reachability before you begin. Confirm that the target address is on the lab subnet and that no other host answers at that address.

---

## Scope and Authorization

Write a scope document with the following fictional authorization.

- Authorized target. One API service at the lab address assigned by your instructor.
- Allowed activity. Reading documentation, sending GET requests to discoverable paths, inspecting responses, and recording an inventory.
- Prohibited activity. Creating, modifying, or deleting data. Testing any other host. Scanning outside the lab subnet. Attempting authentication bypass. Testing a public API.
- Test window. A recorded block of time.
- Emergency stop. Stop if the service becomes unresponsive or if you reach an address outside the lab.

This is a read-only reconnaissance scope. [[Scope-Definition]] and [[Testing-Boundaries]] explain how to frame it. If you want to validate write operations later, write a scope change first. Technical ability to send a DELETE request is not permission to do so.

> [!warning]+ Read-only boundary
>
> This scenario authorizes discovery only. Do not send write methods to the lab service. Do not point a documentation scanner at a public domain. The invitation covers one local target.

---

## Initial Conditions

Set up these conditions.

- The API service is running and reachable from the attacker workstation.
- The browser proxy is configured but you will use `curl` for most requests.
- Your notes are open with the scope summary and a timestamp.
- A snapshot exists for the target virtual machine.
- You know the lab address and port from your instructor.

Verify the service with a simple request.

```bash
curl -sS -o /dev/null -w "%{http_code}\n" http://192.168.56.30:3000/
```

Purpose and explanation. The command prints the HTTP status code for the service root. A 200 code means the service answered. A 404 code may be normal for an API without a root page. A connection error means the target is not reachable. Use your own lab address. Do not continue until you get a meaningful response.

---

## Starting Information

You receive the following brief.

- The target is a REST API for a fictional partner portal.
- The company suspects that documentation is exposed.
- No credentials are provided.
- The client wants an endpoint inventory and a note on what the documentation reveals.

This is a black-box start in terms of implementation, but you know the technology. [[Black-Box-Testing]] describes the style. Write down your assumptions. For example, assume that a documentation path may exist. You will test the assumption instead of asserting it.

---

## Reconnaissance Tasks

Reconnaissance means finding information without changing the target.

1. Request the service root and read the response. Note the status code and any links.
2. Try common documentation paths that the API framework might expose. Keep this list short and local.
3. Read any documentation you find. Note the base path, resource names, and methods.
4. Observe response headers on several requests. Note the server and content type.
5. Check whether an error response reveals framework details. Record what you see without drawing a big conclusion.

Use `curl` to probe one documentation path. Replace the path with one appropriate to your chosen target.

```bash
curl -sS -o /dev/null -w "%{http_code} %{url_effective}\n" http://192.168.56.30:3000/api-docs
```

Purpose and explanation. This command checks a guessed documentation path and prints the status code. A 200 code suggests the path exists. A 404 code suggests it does not, or that the service hides it. Do not treat a 404 as proof that no documentation exists. Frameworks use different paths. A typical successful response is a JSON document or an HTML page. Treat any sample output in external tutorials as illustrative until you capture your own.

---

## Enumeration Tasks

Turn documentation and observed responses into a structured inventory.

1. List every endpoint you find. Include the path, method, and a short description.
2. For each endpoint, list its parameters. Note whether a parameter appears in the path, the query string, a header, or the body.
3. Note which endpoints return data without authentication.
4. Record the response structure for one successful GET request. Use `jq` to format it if the response is JSON.
5. Note any endpoint that appears in documentation but returns a different status in practice.

The following command formats a JSON response for reading.

```bash
curl -sS http://192.168.56.30:3000/api/partners | jq '.'
```

Purpose and explanation. The `curl` command fetches a resource. The pipe sends the body to `jq`, which formats JSON with indentation. If `jq` is not installed, install it from your package manager. A typical result is a JSON array of objects with fields such as an identifier and a name. Treat that description as illustrative; your own target defines its own fields. If the output is HTML rather than JSON, you may have requested the wrong path.

Keep the inventory in a table with one row per endpoint. Include a column for evidence file names.

---

## Vulnerability Analysis Tasks

In a reconnaissance scenario, analysis means identifying what the exposure implies.

1. Decide which documented endpoints reveal sensitive structure. For example, a user list endpoint reveals identifiers even if it returns little data.
2. Note any documentation that describes administrative operations. Exposure of an administrative path is information even when access is denied.
3. Note any mismatch between documentation and observed behavior. A documented endpoint that returns 404 may have been removed. An undocumented endpoint that returns 200 may be legacy.
4. Identify parameters that appear to select an object, such as an identifier in the path. These are candidates for later authorization testing.
5. Write a short list of questions for a later validation exercise. Do not perform that validation now.

Use a simple note format for each observation.

```text
Observation O3
  Evidence: api-docs response saved as docs.json
  Meaning: Documentation lists a partner detail path with an identifier parameter.
  Status: Observation only, no validation performed.
```

Purpose and explanation. This text block is a note template, not executable code. It separates evidence from interpretation. Keep the status line so a later reader does not mistake an observation for a validated finding. For severity work in a later exercise, use [[CVSS-v4.0]] with the current v4.0 metric names.

---

## Exploitation Validation Tasks

This is a beginner reconnaissance scenario. Do not validate exploits here. Your task is to decide which observations deserve validation in a separately authorized exercise.

For each observation, answer three questions.

1. What evidence supports it?
2. What safe validation would confirm or reject it in this lab?
3. What would count as proof?

If you want a worked example of a full reconnaissance exercise, read [[REST-API-Recon-Solution]] in the Solutions folder. Use it only after you have built your own inventory. The solution note can show execution details without weakening the practice here.

> [!note]+ No solution inline
>
> This scenario withholds the exact path list and request sequence. The learning goal is to build an inventory from documentation and observed responses. A separate Solutions note holds the walkthrough.

Keep every later validation non-destructive. Do not create or delete objects. Do not guess identifiers outside the lab. [[API-Penetration-Testing]] explains where reconnaissance ends and validation begins.

---

## Privilege Analysis Tasks

API reconnaissance often reveals how the service models identity and roles.

1. Note whether any endpoint appears to require a token or key. Record the header name but not any real value.
2. Identify endpoints that seem to act on a single object selected by an identifier. These are candidates for horizontal boundary testing later.
3. Identify endpoints that seem administrative. These are candidates for vertical boundary testing later.
4. Describe the difference between an unauthenticated endpoint and an unauthorized one. An unauthenticated endpoint needs no identity. An unauthorized endpoint is reachable but should be denied to your role.
5. Write down which role model you infer from the documentation. Mark it as an inference.

Do not attempt to obtain a token or bypass a check. That belongs to a later scenario. [[API-Authorization-Scenario]] covers authorization validation in a controlled lab.

---

## Evidence Collection Tasks

Collect the following evidence.

- The scope document with a timestamp.
- The documentation response saved as a text or JSON file.
- Response headers for at least two endpoints.
- The endpoint inventory table.
- Exact commands used, copied from your terminal history.
- A screenshot only where text capture is not possible.

Never fabricate a response. If you reformat JSON for readability, keep the raw response beside the formatted copy. Redact any key or token value before sharing evidence. [[Evidence-Collection]] gives the general standard.

Check that every row in your inventory points to an evidence file. A row without evidence is an assumption, not an observation.

---

## Reporting Tasks

Write a short reconnaissance report for the fictional client.

Include the following parts.

1. Scope restatement. Name the single authorized target and the read-only boundary.
2. Method summary. Describe documentation discovery, header inspection, and GET requests.
3. Endpoint inventory summary. Give counts by method and note the most revealing endpoints.
4. Documentation exposure note. State what the documentation reveals about the service.
5. Observations that need validation. Present them as questions, not findings.
6. Limitations. State clearly that no write methods were used and no authentication was attempted.
7. Recommended next steps. List the endpoints that merit a separate authorization test.

Use [[Reporting-in-Penetration-Testing]] for structure. Write an executive summary in plain language. A manager should understand that the API describes itself in detail and that several endpoints deserve a closer look. Keep technical detail in the body.

Review the rule that every claim needs evidence. Remove any claim you cannot support.

---

## Expected Observations

A correct first pass should produce the following kinds of information.

- The service answers on the lab port.
- A documentation endpoint is reachable, either as JSON or as an HTML page.
- The documentation lists several resources and methods.
- At least one resource returns data without authentication.
- At least one parameter selects a specific object.
- At least one endpoint behaves differently from its documentation.

You should not have created, changed, or deleted any object. You should not have obtained a token you were not given. If either happened, stop and restore the snapshot.

Different training services expose different details. Treat this list as a guide. Accuracy matters more than matching a predicted answer.

---

## Hints

- If the root returns 404, that may be normal for an API. Try the documented base path instead.
- If a documentation path returns 404, check the framework used by your training service and try its standard path.
- If JSON output is hard to read, install and use `jq`.
- If an endpoint returns HTML instead of JSON, confirm the path and the accept header.
- If your inventory grows long, split it into one file per resource group.
- Keep a column for evidence file names in the inventory from the start.
- Open [[REST-API-Recon-Solution]] only after your own inventory is complete.

---

## Common Mistakes

- Sending write methods during a read-only reconnaissance task.
- Treating a 404 as proof that an endpoint is absent.
- Guessing identifiers outside the lab.
- Copying a real API key into notes or evidence.
- Reporting an exposure as a validated vulnerability.
- Forgetting to record the exact path that produced a response.
- Scanning a public API because a lab path did not work.
- Quoting a fixed vulnerability database count in a report.

---

## Cleanup Instructions

Clean up at the end of the session.

1. Stop the proxy and close the lab browser profile.
2. Save notes, inventory, and evidence in the dedicated folder.
3. Restore the target snapshot if your build supports it.
4. Remove the container if you created one for this session.

```bash
docker stop api-lab
docker rm api-lab
```

Purpose and explanation. The first command stops the API container. The second removes it and discards its writable layer. The image remains for a fresh run. If you wrote a small training service directly on a virtual machine, stop the process and restore the snapshot. Confirm that no port remains published to a public interface. Delete any shared file that contains a real key. [[Cleanup-and-Restoration]] explains the professional reason for cleanup.

---

## Discussion Questions

1. Why does an assessment start with an inventory instead of a payload?
2. How can documentation be both helpful and risky for a service owner?
3. What is the difference between an undocumented endpoint and a hidden one?
4. Why is a 404 response not proof that a path is harmless?
5. Which observation in your inventory is the best candidate for authorization testing?
6. How would you explain an API inventory to a non-technical manager?
7. What would you add to the scope if the client allowed write methods?

---

## Further Learning Resources

- [[REST-API-Recon-Solution]] for the complete walkthrough and reasoning.
- [[API-Penetration-Testing]] for methodology context.
- [[API-Authorization-Scenario]] for the next step after reconnaissance.
- [[GraphQL-Security-Scenario]] for a different API style.
- [[DNS-Reconnaissance]] and [[Attack-Surface-Mapping]] for related discovery habits.
- `07-Web-Security/` in this vault for HTTP and JSON background.
- Official OpenAPI specification documentation. Verify current version and tooling before use.

## References
- [OpenAPI Specification](https://spec.openapis.org/oas/latest.html) — OpenAPI Initiative. Current version. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023](https://owasp.org/API-Security/editions/2023/en/0x11-t10/) — OWASP. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
- [NIST SP 800-115](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. Accessed 2026-11-26.
- [RFC 9110 HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) — RFC Editor. Accessed 2026-11-26.
- [curl documentation](https://curl.se/docs/) — curl project. Accessed 2026-11-26.
- [CVSS v4.0 specification](https://www.first.org/cvss/v4.0/) — FIRST. Accessed 2026-11-26.
