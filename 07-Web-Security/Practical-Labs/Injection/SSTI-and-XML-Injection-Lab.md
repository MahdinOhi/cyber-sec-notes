---
title: SSTI and XML Injection Lab
aliases:
  - Template and XML Injection Lab
tags:
  - web-security
  - practical-lab
  - injection
type: lab
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# SSTI and XML Injection Lab

> [!info]+ Key idea
>
> Server-side template injection turns user text into template code. XML injection can add entities or change document structure. In this lab both flaws run locally with dummy data, and each has a secure alternative.

## Title

SSTI and XML Injection Lab. Local study of template expression evaluation and unsafe XML parsing.

## Objective

You will build a local Flask app that renders a template string from user input. You will see how an expression is evaluated and then switch to fixed templates with data passed as context. You will also parse a local XML string with a deliberately unsafe parser setting and then disable entity resolution. All data is dummy and no public service is contacted.

## Difficulty

Advanced. Python, Flask, and basic XML are required.

## Learning Outcomes

After finishing this lab, you can:

1. Explain how a template engine distinguishes code from data.
2. Demonstrate expression evaluation in a local Jinja2 template.
3. Rewrite the app to use fixed templates and context variables.
4. Explain XML external entity processing and its risk.
5. Disable entity resolution in a local parser.
6. Describe detection and mitigation for both classes.

## Prerequisites

- Python 3.11 or newer.
- Flask 3.x and Jinja2 in a virtual environment.
- `curl` 8 or newer.
- Basic XML knowledge.

## Required Tools

| Tool | Purpose |
|---|---|
| Python 3.11+ | Runs the local app. |
| Flask 3.x and Jinja2 | Template rendering. |
| `curl` | Sends test strings. |
| Text editor | Edits the app. |

## Software Versions

Use Python 3.11, Flask 3.x, and `curl` 8.x.

```bash
python --version
python -c "import flask, jinja2; print(flask.__version__, jinja2.__version__)"
curl --version
```

These commands print versions. Template syntax differs between engines, so record the engine version.

## Lab Architecture

A local Flask app exposes two vulnerable routes and two secure routes. One pair uses Jinja2 templates. The other pair parses XML strings.

```mermaid
flowchart LR
  C["curl with dummy text"] --> F["Local Flask app 127.0.0.1 8103"]
  F --> V1["Vulnerable template render"]
  F --> S1["Secure fixed template"]
  F --> V2["Unsafe XML parser"]
  F --> S2["Safe parser config"]
  V1 --> O["Observed evaluation"]
  V2 --> O
  S1 --> OS["Literal data output"]
  S2 --> OS
```

The diagram shows four routes in one app. Comparing each vulnerable route with its secure pair is the main exercise.

## Environment Setup

```bash
python -m venv .venv
.venv\Scripts\activate
pip install "flask==3.*" "jinja2==3.*"
```

This creates a virtual environment and installs Flask and Jinja2. On Linux or macOS, use `source .venv/bin/activate`.

```python
# ssti_xml_lab.py - local lab on 127.0.0.1:8103.
from flask import Flask, request, render_template_string
import xml.etree.ElementTree as ET
from defusedxml import ElementTree as SafeET

app = Flask(__name__)

@app.route("/ssti/vuln")
def ssti_vuln():
    name = request.args.get("name", "guest")
    # Vulnerable: user text becomes part of the template source.
    return render_template_string("Hello " + name + "!")

@app.route("/ssti/safe")
def ssti_safe():
    name = request.args.get("name", "guest")
    # Secure: the template is fixed and data is passed as context.
    return render_template_string("Hello {{ name }}!", name=name)

@app.route("/xml/vuln")
def xml_vuln():
    value = request.args.get("value", "dummy")
    doc = "<root><item>" + value + "</item></root>"
    try:
        node = ET.fromstring(doc)
        return {"text": node.findtext("item")}
    except Exception as exc:
        return {"error": type(exc).__name__}

@app.route("/xml/safe")
def xml_safe():
    value = request.args.get("value", "dummy")
    doc = "<root><item>" + value + "</item></root>"
    try:
        node = SafeET.fromstring(doc)
        return {"text": node.findtext("item")}
    except Exception as exc:
        return {"error": type(exc).__name__}

app.run(host="127.0.0.1", port=8103)
```

The vulnerable template route concatenates input into template source. The secure route uses a fixed template with a variable. The XML routes use the standard parser and `defusedxml` for comparison.

Install `defusedxml` as well with `pip install defusedxml`. If you cannot install it, comment out the safe XML route and record that limitation.

```bash
python ssti_xml_lab.py
```

Start the app in one terminal.

## Safety Requirements

> [!warning]+ Authorized use only
>
> Send all input to `127.0.0.1:8103`. Use arithmetic expressions and tiny local XML strings only. Do not reference files, network addresses, or real documents.

- Do not read local files with template expressions in this lab.
- Do not define external entities that point to any path or URL.
- Keep the app bound to loopback.
- Stop the app when you finish.

## Step-by-Step Procedure

1. Start the app.
2. Call `/ssti/vuln` with plain text and note the greeting.
3. Call it with a harmless arithmetic expression in Jinja2 syntax and observe evaluation.
4. Call `/ssti/safe` with the same expression and observe that it is printed literally.
5. Call `/xml/vuln` with plain text and note the parsed value.
6. Call `/xml/vuln` with a small internal entity declaration and observe expansion.
7. Call `/xml/safe` with the same declaration and observe rejection.
8. Explain how each secure route separates code from data.
9. Stop the app and remove the virtual environment if no longer needed.

## Commands and Code

```bash
curl "http://127.0.0.1:8103/ssti/vuln?name=dummy"
```

This returns `Hello dummy!`. The name is treated as template source in the vulnerable route.

```bash
curl --get --data-urlencode "name={{ 7 * 6 }}" \
  http://127.0.0.1:8103/ssti/vuln
```

Jinja2 evaluates the expression and prints `42`. This proves that user text became code. Use only arithmetic here. Do not escalate the payload.

```bash
curl --get --data-urlencode "name={{ 7 * 6 }}" \
  http://127.0.0.1:8103/ssti/safe
```

The secure route prints `Hello {{ 7 * 6 }}!` as text. The template is fixed, so the input stays data.

```bash
curl --get --data-urlencode "value=dummy" \
  http://127.0.0.1:8103/xml/vuln
```

This returns the dummy text. The parser reads the XML normally.

```bash
curl --get --data-urlencode "value=< !ENTITY x 'expanded' >&x;" \
  http://127.0.0.1:8103/xml/vuln
```

Remove the space after `<` when you send the real request so the XML is well formed. A legal internal entity expands to `expanded`. This shows entity processing without touching a file or URL.

> [!note]+ Safe scope
>
> This lab never defines an external entity. External entity processing is the dangerous behavior described in [[XML-External-Entity]], but it is not reproduced here. Do not test it outside an isolated lab you control.

```bash
curl --get --data-urlencode "value=< !ENTITY x 'expanded' >&x;" \
  http://127.0.0.1:8103/xml/safe
```

The `defusedxml` parser rejects entity declarations. The response contains an error type instead of expanded text. `defusedxml` is a maintained library that configures parsers safely.

```python
# Safer XML configuration when defusedxml is unavailable.
# Avoid DTD processing entirely for simple data feeds.
def parse_simple_xml(text: str) -> str | None:
    if "<!DOCTYPE" in text or "<!ENTITY" in text:
        return None
    root = ET.fromstring(text)
    return root.findtext("item")
```

This fragment rejects documents that declare a document type or entity. It is a narrow mitigation for simple feeds. A maintained safe parser is preferred because it covers more parser features.

## Expected Output

Illustrative, not captured evidence.

```text
Hello 42!
```

For the secure route:

```text
Hello {{ 7 * 6 }}!
```

For the vulnerable XML route with an internal entity:

```json
{"text": "expanded"}
```

For the safe XML route:

```json
{"error": "EntitiesForbidden"}
```

Exact error names depend on the library version. Record what you see.

## Technical Explanation

A template engine builds output by combining a template with data. The template contains placeholders and control syntax. When application code concatenates user input into the template source, the engine parses that input as instructions. Jinja2 expressions such as `{{ 7 * 6 }}` are evaluated. Real attacks use object traversal to reach sensitive values, but this lab stops at arithmetic.

The secure pattern is to keep the template in code and pass user values as context. The engine then treats the value as data and escapes it for the output context. This is the same code-data separation used by parameterized SQL queries. See [[Server-Side-Template-Injection]].

XML parsers may support document type definitions and entities. An entity is a name that expands to a string. An external entity points to a file or URL. If a parser resolves external entities, an attacker can read local files or trigger network requests from the server. This is XML external entity processing, covered in [[XML-External-Entity]] and [[XML-Parser-Configuration]].

`defusedxml` wraps standard parsers and disables dangerous features such as entity resolution and huge tree expansion. For simple feeds, rejecting document type declarations is also effective. Prefer a maintained library to hand-written filtering.

### Extended Template Reference

Template engines differ in syntax and capability. Jinja2 uses double braces for expressions and percent blocks for statements. Twig, Smarty, Freemarker, and Handlebars have their own rules. The security principle does not change: a template is a program, and user text must not become part of that program. Fixed templates with context variables are the safe pattern across all engines.

Some engines offer a sandbox mode that restricts what expressions can access. A sandbox is a useful second layer but not a replacement for fixed templates. A sandbox can have escapes, and a template that needs powerful objects may disable restrictions. Treat it as defense in depth.

Server-side template injection is often confused with client-side template injection. The server-side form executes during response generation and can expose server data. The client-side form executes in the browser and is a variant of cross-site scripting. Both share the code-data confusion but have different impact. See [[Server-Side-Template-Injection]].

### Extended XML Reference

An XML document can declare a document type with entities. An internal entity expands to a literal string. An external entity points to a file or URL. A parser that resolves external entities can read local files or trigger network requests from the server. The classic attack targets configuration files and cloud metadata endpoints. External entity processing is described in [[XML-External-Entity]].

A second XML risk is entity expansion denial of service. A small document can define entities that reference other entities, causing exponential growth when expanded. A hardened parser limits expansion and total entity count. `defusedxml` applies these limits for Python.

A third risk is schema confusion. If a parser accepts a document that a downstream validator interprets differently, an attacker can slip data past checks. Use one parser consistently and validate against a schema after parsing.

### Hardening Checklist

- Use fixed templates and pass data as context.
- Avoid dynamic template names from user input.
- Use a parser that disables DTD processing and external entity resolution.
- Limit entity expansion and document size.
- Validate the parsed structure against a schema.
- Return generic errors and log detail internally.

### Self-Check Questions

1. Why does concatenation into a template cause evaluation? The engine parses user text as template source.
2. What does a sandbox add? It restricts expression capabilities as a second layer.
3. What is an external entity? An entity whose content comes from a file or URL.
4. What is entity expansion denial of service? Nested entities that grow exponentially.
5. Why use one parser consistently? Parser differences can create validation gaps.

### Extending the Lab

Add a fixed template that passes the name through context and confirm that HTML characters are escaped in the output. Add a local XML document with a deeply nested entity and verify that the safe parser rejects it. Keep every reference local and dummy. Record the exact exception type you observed.

## Security Analysis

SSTI:
- Root cause: user input becomes template source.
- Impact: expression evaluation, information disclosure, and in some engines code execution.
- Mitigation: fixed templates with context data, sandboxing where supported, and avoiding dynamic template names.

XML injection:
- Root cause: a parser resolves structure or entities supplied by an untrusted document.
- Impact: local file disclosure, server-side request forgery, and denial of service through entity expansion.
- Mitigation: disable DTD and entity processing, use a hardened parser, and validate against a schema.

Detection includes reviewing template construction calls, searching for `render_template_string` with user input, and checking parser configurations. Automated scanners can find obvious cases on authorized targets. Both classes sit under A05 Injection in the 2025 OWASP Top 10, with SSRF consequences folded into A01:2025 when they reach internal services.

### Further Practice

Add a fixed template that renders user text inside an HTML attribute and confirm the engine quotes it correctly. Add a template that uses a conditional and pass a boolean from context rather than from template source. Add a local XML document with a deeply nested entity and confirm that the safe parser rejects it. Record the exact exception name you saw. These exercises show that context matters for both engines.

### Reviews That Catch These Flaws

Search code for template rendering calls whose first argument is built from a variable. Search for names such as `render_template_string`, `Template(`, or `compile(` with user input. Search for XML parsers created without hardening configuration. Review any code that accepts a template from storage or from a request. A template is code, so it belongs under the same change control as application source.

### Limitations of This Lab

The template used Jinja2. Other engines have other syntax, and a payload that works in one will not work in another. The XML parser was Python's ElementTree with defusedxml. Other languages have other parsers with different defaults. Record the exact versions in your notes and do not generalize a specific payload beyond them. The learning goal is the pattern, not the payload.

### Self-Check

State why concatenating input into a template is dangerous. State what context variables change. State what an external entity can do. State which library hardened the parser here. State one thing CSP does not fix in this class. Keep the answers with the observed output.

## Verification

You completed the lab when:

1. Plain text renders normally on both routes.
2. An arithmetic expression evaluates on `/ssti/vuln`.
3. The same expression is literal text on `/ssti/safe`.
4. An internal entity expands on `/xml/vuln`.
5. The safe parser rejects the entity document.
6. No external entity or file path was used.
7. The app was stopped and the environment cleaned.

## Troubleshooting

| Problem | Likely cause | Fix |
|---|---|---|
| `defusedxml` import fails | Package not installed | Run `pip install defusedxml` in the venv. |
| XML is not well formed | Space or missing semicolon in entity text | Use a valid internal entity declaration. |
| Expression shows literally | Wrong route called | Use `/ssti/vuln` for the demonstration. |
| No error from safe parser | Raw parser used by mistake | Confirm the import alias points to `defusedxml`. |
| Port in use | Another listener on 8103 | Change the port and update URLs. |

## Cleanup

1. Stop Flask with Ctrl+C.
2. Delete the virtual environment and any generated files.
3. Confirm no listener remains on port 8103.
4. Remove any XML test strings from shell history if desired.
5. Keep the secure route snippets in your notes.

## Review Questions

1. Why does concatenating input into a template cause evaluation?
2. How does passing context data fix SSTI?
3. What is an XML external entity?
4. Why is `defusedxml` safer than a default parser?
5. Which OWASP Top 10 2025 category covers these flaws?
6. Why did this lab avoid external entities?
7. What is the code-data separation lesson shared by both flaws?

## References

- [Server Side Template Injection](https://portswigger.net/web-security/server-side-template-injection) — PortSwigger. Accessed 2026-11-26.
- [XML External Entity Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/XML_External_Entity_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [defusedxml documentation](https://defusedxml.readthedocs.io/) — defusedxml project. Accessed 2026-11-26.
- [Jinja2 documentation](https://jinja.palletsprojects.com/) — Pallets. Accessed 2026-11-26.
- [CWE-1336: Improper Neutralization of Special Elements Used in a Template Engine](https://cwe.mitre.org/data/definitions/1336.html) — MITRE. Accessed 2026-11-26.
