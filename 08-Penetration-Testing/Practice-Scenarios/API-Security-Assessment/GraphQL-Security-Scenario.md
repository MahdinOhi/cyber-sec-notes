---
title: "Scenario: GraphQL Security - Introspection, Depth, and Authorization"
aliases:
  - GraphQL Security Scenario
tags:
  - penetration-testing
  - scenario
  - api-security
  - graphql
type: scenario
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Practice Scenarios - API Security Assessment
difficulty: Intermediate
---

# Scenario: GraphQL Security - Introspection, Depth, and Authorization

This scenario teaches the distinctive risks of GraphQL (a query language for APIs). You work against a local GraphQL service in an isolated lab. You learn how schema discovery, query complexity, and field-level authorization differ from a traditional REST API. You keep every test non-destructive.

> [!info]+ Key idea
>
> A GraphQL endpoint often accepts one URL and many different queries. In this lab you learn what the schema reveals, how a query can become too expensive, and where authorization checks must live.

---

## Scenario Title

GraphQL Security - Validating Schema Exposure, Query Complexity, and Field Authorization

---

## Difficulty Level

Intermediate. You should understand JSON and HTTP POST (a method that sends data in a request body). You should have completed [[REST-API-Recon-Scenario]] or have an equivalent inventory habit. [[API-Authorization-Scenario]] covers the authorization concepts that apply here too.

You do not need to build a GraphQL service. You do need to read a schema and reason about nested queries.

---

## Estimated Completion Time

Five to six hours. GraphQL takes longer than REST because the query language adds a layer between the request and the data. Allow time for schema reading and careful evidence capture.

---

## Learning Objectives

By the end of this scenario you can:

1. Read a GraphQL schema through a minimal introspection request.
2. Explain query complexity, depth, and why limits matter.
3. Test field and object authorization using queries only.
4. Avoid mutations and expensive queries in a read-only lab.
5. Recommend introspection controls and field-level resolver checks.

---
## Background Story

A fictional company is adding a GraphQL endpoint to its partner portal. The team expects a single endpoint to replace several REST routes. Before launch, the company asks you to check four things. First, does the endpoint publish its full schema to anyone? Second, can a query ask for deeply nested data and create an expensive operation? Third, are sensitive fields protected at the field level? Fourth, can one partner read another partner's records through a query argument?

You are the authorized assessor. You receive one lab address and two fictional accounts. The target is a local training service, not a real company system. You never test a public GraphQL endpoint.

---

## Lab Architecture

The lab has two virtual machines on an isolated network. The target runs a GraphQL service built for training. The attacker workstation runs a browser, an intercepting proxy, and `curl`. GraphQL requests usually go to a single path using POST with a JSON body. The body contains a query string that describes exactly which fields the client wants.

A schema defines the types, fields, and operations that the service accepts. Introspection is a GraphQL feature that lets a client ask the service to describe its own schema. Introspection is useful for developers and tool designers. If it is enabled in production, it can reveal the full data model to anyone who can reach the endpoint.

Licensing and availability note. Choose a GraphQL training service from a trusted project repository or write a small local service for the exercise. If you use a third-party image or a graph explorer tool, verify its current license, maintenance status, and download source before use. Keep everything on the isolated network. Do not publish the service port to the internet. Treat version-specific setup instructions as snapshots to confirm.

The service should include at least one sensitive field and one relationship between object types. That design lets you test field-level authorization and nested queries in a realistic way.

---

## Required Software

Prepare the following items.

- A virtualization platform with host-only or internal networking. Check license terms for your use case.
- A target virtual machine running the GraphQL training service.
- A Linux attacker workstation with `curl` and `jq`.
- Burp Suite Community edition or OWASP ZAP with free learning editions. Check current terms before use.
- A graph explorer tool if the service includes one. Use only the copy bundled with your local lab.
- A text editor for notes.

Confirm that `jq` is installed.

```bash
jq --version
```

Purpose and explanation. This command prints the `jq` version. You use `jq` to format JSON bodies and schema responses. If the command is missing, install it from your package manager. A version string confirms readiness. A command-not-found error means installation is needed.

---

## Network Topology

The attacker sends POST requests with query bodies to one GraphQL path. The service resolves fields and may reach a data store.

```mermaid
flowchart TD
  A["Attacker virtual machine"] --> B["Browser and proxy"]
  A["Attacker virtual machine"] --> C["curl POST requests"]
  B["Browser and proxy"] --> D["Isolated lab network"]
  C["curl POST requests"] --> D["Isolated lab network"]
  D["Isolated lab network"] --> E["GraphQL endpoint"]
  E["GraphQL endpoint"] --> F["Introspection schema"]
  E["GraphQL endpoint"] --> G["Field resolver"]
  E["GraphQL endpoint"] --> H["Data store"]
  G["Field resolver"] --> H["Data store"]
```

Read the diagram from left to right. Both the browser and `curl` reach one endpoint. The endpoint can return a schema through introspection, or it can resolve fields from a data store. Your tests move along those three paths. Verify reachability before you begin and confirm that the target address is inside the lab subnet.

---

## Scope and Authorization

Write a scope document with the following fictional authorization.

- Authorized target. One GraphQL service at your lab address.
- Authorized accounts. Two lab accounts with their tokens stored locally.
- Allowed activity. Sending read-only queries, inspecting the schema, measuring response behavior for small nested queries, and comparing field visibility between roles.
- Prohibited activity. Sending mutation operations that change data. Sending queries large enough to degrade the service. Using a real token. Testing any public GraphQL endpoint.
- Test window. A recorded time block.
- Emergency stop. Stop if the service slows down or becomes unresponsive.

Use [[Scope-Definition]] and [[Denial-of-Service-Restrictions]] for framing. Query complexity testing is easy to overdo, so keep every query small and stop at the first clear observation.

> [!warning]+ No expensive queries
>
> This lab does not authorize load testing. A deep or broad query can consume server resources. Test with the smallest query that shows the behavior, and never aim such a query at a system you do not own.

---

## Initial Conditions

Set up these conditions.

- The GraphQL service is running and reachable.
- Both lab tokens authenticate.
- The proxy records requests and responses.
- Your notes contain the scope summary and a timestamp.
- A snapshot exists for the target virtual machine.

Verify the endpoint with a simple query.

```bash
curl -sS -X POST http://192.168.56.32:4000/graphql \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer LAB_ORDINARY_TOKEN_PLACEHOLDER" \
  --data '{"query":"{ __typename }"}' | jq '.'
```

Purpose and explanation. This command sends a minimal GraphQL query that asks only for the response type name. The `-X POST` flag sets the method. The Content-Type header declares JSON. The Authorization header carries your lab token. The `--data` value contains the query. `jq` formats the result. A typical response is a small JSON object with a `data` field. Treat any example output as illustrative until you capture your own. If the service returns an error, check the path and token first.

---

## Starting Information

You receive the following brief.

- The target is a GraphQL service for a fictional partner portal.
- Two accounts exist. One is ordinary. One is administrative.
- The service supports queries and may support mutations.
- The client wants four answers: schema exposure, query complexity behavior, field authorization, and object authorization.

This is a gray-box start. You know the technology and the goals but not the schema. Write down your assumptions. Do not assume that introspection is enabled just because GraphQL supports it.

---

## Reconnaissance Tasks

Begin with observation.

1. Send a minimal query and confirm the endpoint responds.
2. Request the schema through introspection if the service allows it. Record whether the request succeeds.
3. If introspection succeeds, list the query types and the fields they expose.
4. Note any field name that suggests sensitive data, such as a role or a token field.
5. Inspect response headers and error messages for framework hints.

Use a short introspection request against your own lab only.

```bash
curl -sS -X POST http://192.168.56.32:4000/graphql \
  -H "Content-Type: application/json" \
  --data '{"query":"{ __schema { queryType { name } } }"}' | jq '.'
```

Purpose and explanation. This query asks the service to name its root query type. It is a small introspection request. A response with a type name means introspection is enabled. An error or a disabled message means it is not. Do not run a full schema dump; the small request is enough to answer the question. If the service is not your lab target, do not send this request.

---

## Enumeration Tasks

Build a structured map from the schema and from observed responses.

1. List each query field and the type it returns.
2. Note relationships between types, especially one object pointing to another.
3. List the arguments that accept an object identifier.
4. Note which fields appear to be protected by a role.
5. Record the names of any mutation fields without calling them.

Use a text block to record a query structure in your notes.

```text
Query Q1
  Field: partner(id)
  Argument: object identifier
  Return type: Partner
  Nested field: Partner.orders
  Status: observation only
```

Purpose and explanation. This text block is a note template, not executable code. It keeps the schema structure readable. It also marks the item as an observation so a later reader does not treat it as a validated finding. Keep the real query text in your evidence file.

---

## Vulnerability Analysis Tasks

Form hypotheses for each of the four questions.

For schema exposure, write the following.

1. Introspection is a built-in GraphQL feature.
2. If it is enabled for unauthenticated callers, the full schema is available.
3. The observation that proves this is a successful introspection response.

For query complexity, write the following.

1. Nested fields can multiply the work a single query causes.
2. If the service has no depth or complexity limit, a nested query may return a large result.
3. The smallest nested query that returns multiple levels supports the observation. Stop there.

For field authorization, write the following.

1. A sensitive field was named in the schema.
2. If the resolver does not check the role, the ordinary token may read it.
3. A response containing that field with the ordinary token supports the observation.

For object authorization, write the following.

1. A query argument selects a specific object.
2. If the resolver does not check ownership, the ordinary token may read another in-scope object.
3. A response containing another object's data supports the observation.

Add one hypothesis you expect to be disproved. [[Vulnerability-vs-Threat-vs-Risk]] helps you keep hypotheses separate from findings.

---

## Exploitation Validation Tasks

Validate each hypothesis with minimal requests.

Rules for validation.

- Use only query operations. Do not call mutations in this scenario.
- Use only identifiers that appear in your own lab data.
- Keep nested queries shallow. Stop at the first clear result.
- Record the exact query text and the exact response.
- Do not attempt to read a real token or a real user's data.

Proof of schema exposure means that an unauthenticated request returned schema detail. Proof of complexity behavior means that a small nested query produced a visibly larger response without an error. Proof of a field or object authorization gap means that the ordinary token returned data it should not see.

If the service rejects a query with a complexity error, record that as a control that held. That is useful evidence. [[Exploit-Validation-Methods]] explains proof standards.

> [!note]+ No full query set here
>
> This scenario does not include the exact query strings. The learning goal is to construct a query from the schema you observed. Use an instructor-provided Solutions note only after your own hypotheses are written.

After validation, write one short statement per question. Name the query, the token used, and the evidence file.

---

## Privilege Analysis Tasks

Analyze the role model in a GraphQL context.

1. List the roles and the fields each should see.
2. Explain why a field-level check must happen in the resolver, not only in the client.
3. Explain why hiding a field from the schema does not protect it if the resolver still allows it.
4. Describe the object ownership question for a query argument. [[IDOR-Validation]] covers the general pattern.
5. Note how GraphQL can expose many objects through one query, which raises the impact of a missing ownership check.

Keep the analysis at the design level. Do not try to move from an API gap to host access. [[Privilege-Escalation-Detection]] describes how defenders watch for abnormal access patterns.

---

## Evidence Collection Tasks

Collect the following evidence.

- The scope document with a timestamp.
- The minimal introspection response or error message.
- The schema summary you wrote from introspection.
- One request and response pair for the nested query test.
- One request and response pair for each field or object authorization result.
- One request and response pair where a control held.

Redact both tokens from evidence you share. Keep full values only in local notes. Never fabricate a schema or a response. If you format JSON with `jq`, keep the raw response beside the formatted copy. [[Evidence-Collection-PE]] gives the standard for minimal evidence.

---

## Reporting Tasks

Write a short report with up to four findings and any negative results.

Each finding should include the following.

1. Title naming the GraphQL risk and the affected field or behavior.
2. Scope statement with the authorized lab target.
3. Precondition, including the token used and the operation type.
4. Reproduction steps with the exact query text.
5. Evidence reference.
6. Root cause. Name the missing check or missing limit.
7. Impact. Describe the real-world risk in plain language and keep it tied to the evidence.
8. Remediation. Recommend disabling introspection in production, adding depth and complexity limits, enforcing field-level authorization in resolvers, and checking object ownership on every argument.
9. Severity using [[CVSS-v4.0]]. Add business context. For schema exposure, explain that the risk depends on what the schema reveals.

Write an executive summary that explains GraphQL in one sentence, then lists what the lab showed. Use [[Reporting-in-Penetration-Testing]] for structure and [[API-Penetration-Testing]] for methodology context.

---

## Expected Observations

In a typical training service you should observe the following.

- A minimal introspection query succeeds, or it returns an explicit disabled message.
- The schema names several query fields and at least one relationship.
- A small nested query returns multiple levels without an error.
- At least one sensitive field is visible to the ordinary token when authorization is missing.
- At least one object argument returns another in-scope object's data when ownership is missing.
- At least one control holds, such as a resolver that denies the ordinary token.

You should not observe mutations, deleted data, or a slow service. If any of those happen, stop and restore the snapshot.

Your own target is authoritative. Do not force results to match this list.

---

## Hints

- If the endpoint returns an error for POST, check the Content-Type header first.
- If introspection is disabled, record the error. That is a valid observation.
- If a nested query errors, reduce the depth rather than increasing it.
- If a field is absent from the response, check whether the query asked for it by the exact schema name.
- If both tokens return the same data, confirm that the second token is valid before you claim a gap.
- Do not call a mutation to prove a point. A query is enough for every question in this scenario.
- Read [[API-Authorization-Scenario]] if the field and object concepts feel unclear.

---

## Common Mistakes

- Sending mutations during a read-only test.
- Building a deep query that degrades the lab service.
- Assuming introspection is always enabled.
- Treating a hidden field as a protected field.
- Using an object identifier guessed from outside the lab.
- Leaving a token in a shared screenshot.
- Reporting a complexity observation as a denial of service finding without evidence of impact.
- Quoting an old API security edition when the current reference is 2023.
- Applying a lab query to a public GraphQL endpoint.

---

## Cleanup Instructions

Clean up at the end of the session.

1. Stop the proxy and close browser profiles.
2. Save notes, schema summary, and evidence in the dedicated folder.
3. Restore the target snapshot if your build supports it.
4. Remove the container if you created one for this session.

```bash
docker stop graphql-lab
docker rm graphql-lab
```

Purpose and explanation. The first command stops the GraphQL container. The second removes it and discards its writable layer. The image remains for a clean run. If you installed the service directly on a virtual machine, stop the process and restore the snapshot. Confirm that no port is published to a public interface. Delete any shared file that contains a token. [[Cleanup-and-Restoration]] explains the professional reason for cleanup.

---

## Discussion Questions

1. Why can one GraphQL endpoint be harder to inventory than many REST routes?
2. What does introspection reveal, and when might that be acceptable?
3. Why must field authorization live in the resolver?
4. How does a nested query increase the impact of a missing ownership check?
5. Why should this scenario avoid mutations entirely?
6. How would you retest after the team adds a complexity limit?
7. What would you tell a manager about GraphQL risk in two sentences?

---

## Further Learning Resources

- [[API-Authorization-Scenario]] for the authorization concepts behind field and object checks.
- [[REST-API-Recon-Scenario]] for the inventory habit that precedes GraphQL work.
- [[IDOR-Validation]] for object ownership testing.
- [[API-Penetration-Testing]] for methodology context.
- `07-Web-Security/` in this vault for HTTP and JSON background.
- Official GraphQL documentation. Verify current specification version and tooling before use.
- OWASP API Security Top 10 2023 official documentation. Verify current edition before use.

## References
- [GraphQL specification](https://spec.graphql.org/) — GraphQL Foundation. Current edition. Accessed 2026-11-26.
- [GraphQL security cheat sheet](https://cheatsheetseries.owasp.org/cheatsheets/GraphQL_Security_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023](https://owasp.org/API-Security/editions/2023/en/0x11-t10/) — OWASP. Accessed 2026-11-26.
- [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
- [NIST SP 800-115](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. Accessed 2026-11-26.
- [CVSS v4.0 specification](https://www.first.org/cvss/v4.0/) — FIRST. Accessed 2026-11-26.
