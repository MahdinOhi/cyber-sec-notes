---
title: Server-Side Template Injection
aliases:
  - SSTI
  - Template Injection
tags:
  - web-security
  - injection
  - ssti
  - templates
  - owasp-a05
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Server-Side Template Injection

> [!info]+ Key idea
>
> Server-side template injection happens when untrusted input becomes part of a template instead of data passed to a template. The template engine then evaluates attacker expressions. The fix is to keep templates in code and pass values as data.

## 1. Fundamentals

A template is a document with placeholders. A template engine fills the placeholders with values and produces output. Web applications use templates to render HTML pages, emails, and reports. Common engines include Jinja2 for Python and EJS for Node.js.

Server-side template injection, often shortened to SSTI, occurs when user input is placed into the template source itself. The engine then parses that input as template code. Expressions inside it are evaluated on the server. In many engines, expressions can call functions and access objects. This can lead to code execution.

### 1.2 Data versus template source

The safe pattern has two parts. The developer writes the template source in a file or a string literal. The application passes a dictionary of values to the renderer. Values are inserted at placeholders. They are never parsed as template code.

The unsafe pattern builds the template source from input. For example, a greeting template might be assembled with a name from a request. If the name contains template syntax, the engine evaluates it. The attacker has crossed from data into code.

### 1.1 Comparison with other injection types

The pattern should feel familiar.

| Property | SQL injection | Template injection |
|---|---|---|
| Interpreter | Database engine | Template engine |
| Source of code | Query string | Template source |
| Attacker input becomes | SQL syntax | Template expression |
| Worst case | Database compromise | Server code execution |
| Primary fix | Bound parameters | Fixed template plus context |

The common lesson is that interpreters treat their source as code. Never let a request write that source.

### 1.3 A short history

Template engines became standard in web frameworks. Researchers found that passing user input as template source allowed expression evaluation. The severity depends on the engine. Some engines expose only simple formatting. Others expose the full language runtime. Demonstrations showed code execution in popular engines. The flaw is now a well-known part of the A05 Injection category.

> [!warning]+ Lab scope only
>
> All examples here use a localhost lab with dummy data. Do not test template behaviour on any system you do not own or have written permission to assess.

## 2. Technical internals

### 2.1 How a template engine works

A template engine reads a source string. It tokenises the text into literal parts and expressions. Expressions are compiled or interpreted. At render time, the engine evaluates each expression with a context of values. It converts results to text and combines everything into output.

If user input is part of the source, its expressions are compiled with the rest. The engine cannot tell that they came from a request. This is the same trust-boundary failure as [[SQL-Injection]], but the interpreter is the template language.

### 2.2 Expression capabilities

Expression power varies by engine. A simple engine may allow only variable substitution. A full engine may allow attribute access, method calls, arithmetic, and object construction. An attacker can use these features to reach sensitive objects. A common goal is to access configuration values or to call a function that runs a command.

Even when code execution is not possible, expression evaluation can leak data. A template may have access to the current user or application settings. An attacker can print those values. This is why the flaw is serious even in restricted engines.

### 2.3 Request and response flow

The browser sends a value. The application inserts it into template source. The engine evaluates the whole source. Output returns to the browser.

```mermaid
flowchart TD
    A["Browser sends value"] --> B["Application joins value into template source"]
    B --> C["Template engine tokenises source"]
    C --> D["Engine evaluates expressions"]
    D --> E["Rendered output returned"]
    B -. "Injection point" .-> F["Attacker text becomes template code"]
    F --> C
```

The injection point is the template source construction. Passing values through a context removes it.

### 2.4 Vulnerable and secure code in Flask and Jinja2

Jinja2 is the template engine used by Flask. The example below shows a greeting in two forms.

```python
# Label: deliberately vulnerable Flask and Jinja2 code, lab use only.
from flask import Flask, request
from jinja2 import Template

app = Flask(__name__)

@app.route("/greet-vulnerable")
def greet_vulnerable():
    name = request.args.get("name", "")
    # Mistake: user input becomes part of the template source.
    template = Template("Hello " + name + "!")
    return template.render()

# Label: secure Flask and Jinja2 code with a fixed template.
SAFE_TEMPLATE = Template("Hello {{ name }}!")

@app.route("/greet-safe")
def greet_safe():
    name = request.args.get("name", "")
    if not isinstance(name, str) or len(name) > 64:
        return {"error": "invalid name"}, 400
    return SAFE_TEMPLATE.render(name=name)
```

The vulnerable handler builds the source with concatenation. Any Jinja expression in `name` is evaluated. The secure handler uses a fixed source with a `{{ name }}` placeholder. The value is supplied as a keyword argument. It is inserted as text, never parsed as code.

The validation step is a supporting control. The primary control is the fixed template. Even without validation, a value passed as context stays data.

### 2.5 Django templates

Django templates are designed with a restricted language. They do not allow arbitrary Python calls by default. This reduces severity but does not make dynamic templates safe.

```python
# Label: deliberately vulnerable Django code, lab use only.
from django.template import Template, Context

def vulnerable_greet(request):
    name = request.GET.get("name", "")
    return Template("Hello " + name + "!").render(Context({}))

# Label: secure Django template with a fixed source.
def safe_greet(request):
    name = request.GET.get("name", "")
    return Template("Hello {{ name }}!").render(Context({"name": name}))
```

Keep template source in files. Do not build it from request values. Django's autoescaping then protects the output context as well.

### 2.6 Node.js with EJS

EJS uses JavaScript-style tags in templates.

```javascript
// Label: deliberately vulnerable EJS pattern, lab use only.
app.get("/greet-vulnerable", (req, res) => {
  // Mistake: the request value is part of the template source.
  const html = ejs.render("Hello " + req.query.name + "!", {});
  res.send(html);
});

// Label: secure EJS pattern with a fixed template and data.
app.get("/greet-safe", (req, res) => {
  const name = String(req.query.name || "");
  if (name.length > 64) return res.status(400).send("invalid name");
  res.send(ejs.render("Hello <%= name %>!", { name: name }));
});
```

The `<%=` tag inserts an escaped value. The source is fixed. The request value never becomes template code.

## 3. Security analysis

### 3.1 Root cause

The root cause is using untrusted input as template source. A template engine is an interpreter. Its source is code. Code must come from the developer, not from a request.

### 3.2 Affected component

The affected component is the rendering layer. Features that let users customise templates are common. Email editors, report builders, and theme editors are typical. Any feature that renders a user-supplied string deserves review.

### 3.3 Prerequisites

The attacker needs input that reaches template source. The engine must evaluate expressions in that source. The output must reveal the result. If expression results are hidden, a blind form may still work through errors or timing.

### 3.4 Impact

The impact ranges from data disclosure to remote code execution. A full-featured engine can expose configuration, secrets, and object attributes. Some engines allow calling methods that run commands. The worst case is complete server compromise. Even a restricted engine can leak values present in the render context.

A second impact is integrity. An injected expression may change a value that is written back to a database. A third impact is denial of service. An expression that performs an expensive computation can consume CPU. Since rendering happens on the server, every request pays that cost. Rate limits help but do not fix the flaw.

### 3.5 Detection

Static analysis flags template construction with variables. Code review finds render calls where the first argument is dynamic. Dynamic testing sends a harmless expression marker and checks whether it is evaluated. Runtime detection watches for unusual expression errors in logs.

> [!note]+ Illustrative output
>
> Any output shown in examples is illustrative. It was not captured from a live service.

## 4. Prevention and mitigation

### 4.1 Primary control

Keep template source fixed. Store templates in files or string constants. Pass all dynamic values through a context dictionary. Never concatenate request data into source.

### 4.2 User-defined templates

If users must provide templates, use a restricted environment. Many engines offer a sandbox that limits available functions and attributes. Use the sandbox. Validate allowed constructs. Do not give an untrusted user a full engine.

### 4.3 Secondary controls

- Validate and length-limit input.
- Keep secrets out of the render context.
- Hide template errors from users.
- Apply least privilege to the application process.
- Keep engines patched.

### 4.4 Common mistakes

A common mistake is to think that output escaping solves SSTI. Escaping protects the HTML context after rendering. It does not stop expression evaluation before rendering. Another mistake is to use a restricted engine with a dynamic source. The restriction may still allow data leakage.

A third mistake is to load a template from a file path built from a request. A path traversal flaw can then load an unintended template. Keep template paths in a fixed directory and map user choices to an allowlist. A fourth mistake is to pass too much data into the render context. Every extra object is a potential target for an injected expression.

## 5. Practical implementation in the lab

### 5.1 Environment

Create a Flask app on `127.0.0.1` with Jinja2. Use a dummy name and dummy context values. Record the Python and Jinja versions.

```python
# Label: local lab demonstration calls.
print(greet_vulnerable(name="world"))
print(greet_safe(name="world"))
```

Expected illustrative output:

```text
Hello world!
Hello world!
```

Both produce the same text for normal input. The difference appears only when the input contains template syntax.

### 5.2 Testing the expression boundary

In your own lab, pass a harmless arithmetic expression as the name to both handlers. Compare the output. If the vulnerable handler evaluates it, the source is injectable. Record both outputs. Use only dummy values.

### 5.3 Testing the secure route

Pass the same value to the secure handler. It should print the expression as text. Confirm the output contains the literal characters. Confirm the source string in the code contains only the placeholder.

### 5.4 Verification checklist

1. Confirm no render call has a dynamic first argument.
2. Confirm values are passed through a context.
3. Confirm user-defined templates use a sandbox.
4. Confirm errors are generic.
5. Confirm secrets are not in the render context.

### 5.5 Documenting the lab result

Record the engine name and version. List the input you sent and the output from both handlers. State clearly that the output is illustrative if you did not capture it. Note any error messages from the server log. A short, precise record is more useful than a long narrative.

### 5.6 Troubleshooting the lab

- If both handlers evaluate the expression, check the secure source string.
- If the secure handler escapes too much, check the output encoding step.
- If the app errors, confirm the Jinja version.
- If validation rejects normal names, adjust the pattern.

## 6. Advanced topics

### 6.1 Sandbox limitations

Sandboxes restrict attribute access and function calls. They are not perfect. Researchers have found escapes in many sandbox implementations. Treat a sandbox as a mitigation, not a fix. Prefer not to render user-supplied templates at all.

### 6.2 Template injection in emails and reports

Email templates often include user data such as names and addresses. If the email subject or body is built from template source, injection can occur. Report generators have the same risk. Keep those templates fixed and pass data through a context.

### 6.3 Relationship to XSS

SSTI happens on the server before output. [[XSS-Overview]] happens in the browser after output. An SSTI flaw can produce XSS if the rendered output is inserted into a page without escaping. Fix both layers. Use fixed templates and context-aware output encoding.

### 6.4 Secure development practices

Add a lint rule for dynamic template source. Keep all templates in a dedicated directory. Write tests that pass expression-looking values to render endpoints. Review any feature that lets a user edit a template.

### 6.5 Defense in depth summary

Keep source fixed as the primary control. Add sandboxes, validation, and least privilege. Only the fixed source removes the root cause.

SSTI belongs to the A05 Injection category in the OWASP Top 10 2025. Read [[A05-2025-Injection]] for the category context. Output-side risks are covered in [[XSS-Overview]] and [[Context-Sensitive-Output-Encoding]].

### 6.6 Template engine internals in detail

Most engines follow the same pipeline. The source is tokenised into text tokens and expression tokens. Expression tokens are compiled into an intermediate form. At render time, the engine builds a context from the values you pass. It evaluates each expression against that context. The result is converted to a string and appended to the output.

The important detail is that the context is separate from the source. A value in the context is never tokenised. This is why a fixed source with a placeholder is safe. The attacker's text arrives after tokenisation and compilation. It cannot create a new expression.

Some engines can cache compiled templates. A fixed source works well with caching because the compiled form is reused. A dynamic source defeats the cache and creates a new compiled template for every request. This is both a security problem and a performance problem. A fixed source is better on both counts.

### 6.7 Sandbox design and escape risks

A sandbox limits what an expression can do. It may hide built-in functions. It may block access to attributes that start with an underscore. It may restrict object traversal. These controls reduce risk. They are not a guarantee. Security researchers have published sandbox escapes for popular engines. An escape usually involves reaching an object that the developer did not expect to be visible.

For that reason, design the render context deliberately. Pass only the values the template needs. Do not pass the entire application object or request object. A small context limits what an escaped expression can reach. Combine this with a sandbox if user templates are unavoidable.

### 6.8 Common vulnerable patterns to search for

Review code for these patterns.

- A render call whose first argument is built with concatenation.
- A template loaded from a path that includes a request value.
- A user setting that stores template text.
- An email subject built from template source.
- A report definition stored in a database and rendered directly.
- A help page that renders wiki-style markup with a full engine.

Each pattern deserves a closer look. The fix is usually to replace the dynamic source with a fixed template and a context.

### 6.9 Detection engineering

Log template compilation errors with the template identifier but not the full source. Alert on repeated compilation failures from one source. Alert on render calls where the source length varies unusually. Combine these with request volume. Keep logs sanitized so template expressions containing secrets are not stored.

### 6.10 Testing matrix

Use a small matrix when testing your own render endpoints.

| Input | Expected secure result |
|---|---|
| Plain text | Appears literally |
| Expression marker | Appears literally, not evaluated |
| Attribute-style text | Appears literally |
| Very long value | Rejected by length limit |
| Markup characters | Escaped for output context |

Record both the rendered output and any server errors. A secure handler never evaluates input as template code.

## 7. Summary

Server-side template injection turns input into template code. It can leak data or run commands. Keep template source in code and pass values as context. Sandbox user templates if they are unavoidable. Test only in a local lab.

> [!important]+ Key takeaway
>
> The first argument to a render call must be a constant. If it contains a request value, treat it as a defect.

## 8. Operational Notes

### 8.1 Render context hygiene

Pass only the values a template needs. Do not pass the request object or the application object. A small context limits what an injected expression can reach. Review every render call for extra values.

### 8.2 Template inventory

Keep a list of all templates and their sources. A template loaded from a path built at runtime deserves review. A user-editable template deserves a sandbox. An inventory makes review systematic.

### 8.3 Lab evidence

Record the engine name and version. Note whether the render call had a constant first argument. State that output is illustrative if you did not capture it.

## 9. Deployment Checklist

1. Confirm every render call has a constant first argument.
2. Confirm all templates live in a fixed directory with no user-controlled path.
3. Confirm every dynamic value is supplied through a context dictionary.
4. Confirm no template source is stored in a request or a database field.
5. Confirm user-editable templates use a sandbox with a narrow capability set.
6. Confirm the sandbox version is tracked and patched when fixes are published.
7. Confirm the render context contains only the values the template needs.
8. Confirm the request object and application object are not passed to templates.
9. Confirm secrets are kept out of any context visible to a template.
10. Confirm template compilation errors are logged privately and shown generically.
11. Confirm a lint rule flags dynamic template source in code review.
12. Confirm a regression test passes expression-looking values to every render route.
13. Confirm email subject and body templates are also reviewed.
14. Confirm report generators do not accept raw template text from users.
15. Confirm the lab records the engine name, the version, and the context contents.
16. Confirm a Content Security Policy exists as a secondary layer.
17. Confirm the team reviews template configuration after every framework upgrade.
18. Confirm any exception in the sandbox is documented with a reason.

## References

- [OWASP Server Side Template Injection](https://owasp.org/www-community/attacks/Server_Side_Template_Injection) — OWASP. Version: current. Accessed 2026-11-26.
- [PortSwigger Server-side template injection](https://portswigger.net/web-security/server-side-template-injection) — PortSwigger. Version: current. Accessed 2026-11-26.
- [Jinja2 documentation](https://jinja.palletsprojects.com/en/stable/) — Pallets. Version: stable. Accessed 2026-11-26.
- [Django templates documentation](https://docs.djangoproject.com/en/5.1/topics/templates/) — Django Software Foundation. Version: 5.1. Accessed 2026-11-26.
- [EJS documentation](https://ejs.co/#docs) — EJS project. Version: current. Accessed 2026-11-26.
- [OWASP A05:2025 Injection](https://owasp.org/Top10/2025/A05_2025-Injection/) — OWASP. Version: 2025. Accessed 2026-11-26.
