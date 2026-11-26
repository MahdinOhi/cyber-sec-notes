---
title: Local and Remote File Inclusion
aliases:
  - Local File Inclusion
  - Remote File Inclusion
  - LFI and RFI
tags:
  - web-security
  - file-inclusion
  - php
  - vulnerability
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Local and Remote File Inclusion

> [!info]+ Key idea
>
> File inclusion happens when an application loads a file whose name or location comes from user input and then uses that file as code, configuration, or template. Local file inclusion reads a file from the server. Remote file inclusion fetches a file from another host. Both turn input into program behavior.

## 1. Fundamentals

### Definition

Local file inclusion, abbreviated LFI, is a vulnerability where an application includes a local file based on user input. The included file may be interpreted as source code, a template, or configuration. Remote file inclusion, abbreviated RFI, is the same pattern where the file is fetched from a remote location before inclusion.

The essential difference from a simple file read is interpretation. A file read returns bytes. An inclusion causes the application to treat those bytes as part of its own logic. That makes inclusion more dangerous than disclosure.

### Where inclusion appears

- Template engines that load a template name from a parameter.
- Language include directives that accept a path.
- Configuration loaders that select a file by name.
- Plugin systems that load modules by identifier.
- Theme selectors that choose a stylesheet or layout file.

Historically, PHP applications with `include` and `require` were the most common setting. The concept applies to any language that loads code or templates dynamically.

### Simple illustrative example

A lab application accepts a parameter named `page` and loads `templates/<page>.html`. A learner supplies a name with navigation segments and observes that a different template is loaded. If the engine interprets the file, behavior changes. This is illustrative and stays inside the lab.

### Terminology

- Include: load and execute or interpret a file as part of the current program.
- Template: a file with placeholders that are filled with data to produce output.
- Wrapper: a scheme-like prefix that some languages use to access streams, such as `php://` or `data://`.
- Interpretation: treating bytes as instructions rather than as plain data.

### Importance

Inclusion flaws appear in the OWASP Top 10 2025 under A01 Broken Access Control and relate to injection concerns. They connect directly to [[Path-Traversal]], [[Arbitrary-File-Read-and-Write]], and [[Server-Side-Template-Injection]].

> [!warning]+ Scope
>
> This note explains concepts and defensive code. It does not provide working inclusion payloads against real systems. All examples use local lab services and dummy files.

## 2. Technical internals

### Inclusion flow

```mermaid
flowchart TD
  A["User supplies file or page name"] --> B["Application builds include path"]
  B --> C{"Is the path from a fixed set?"}
  C -->|No| D["Load file from filesystem or remote host"]
  D --> E["Engine interprets file content"]
  E --> F["Behavior changes based on file content"]
  C -->|Yes| G["Load approved template"]
```

The diagram shows why inclusion is a code-level issue. The selected file influences program behavior, not only output data.

### Local mechanism

The application concatenates a base directory with user input. The runtime resolves the path and opens the file. If the runtime supports stream wrappers, a name may refer to a special stream rather than a normal file. This expands the attack surface beyond ordinary paths.

### Remote mechanism

If the runtime allows remote URLs in include directives, the application fetches the file over the network. The fetched content is then interpreted locally. The outcome depends on whether the server permits remote includes and whether network egress is available. This is why disabling remote include support is a strong control.

### Template engines

A template engine often has a loader that maps a name to a file. Server-side template injection is a related but distinct issue where user text is inserted into a template that is then evaluated. [[Server-Side-Template-Injection]] covers that case. Inclusion focuses on the choice of file.

### Trust boundaries

The first boundary is input validation. The second is the loader. The third is the interpreter. A safe design replaces the user-supplied name with a key that maps to a fixed file, so all three boundaries receive trusted values.

## 3. Security analysis

### Threat model

The attacker controls a file name or path. The application loads and interprets that file. The attacker wants to change program behavior or disclose file contents.

### Attack surface

- Page selection parameters.
- Theme and template selectors.
- Language include directives.
- Plugin and module loaders.
- Configuration file selectors.

### Root cause

The root cause is allowing user input to select executable or interpreted content. The application confuses data with code.

### Affected components

- Application routing and template loaders.
- Language runtime include facilities.
- Filesystem and network access.
- Template engines.

### Prerequisites

1. A user-controlled value reaches an include call.
2. The runtime permits the chosen path or remote location.
3. The included content is interpreted with meaningful privileges.

### Mechanism

The attacker supplies a name that selects a file the developer did not intend. The runtime loads it. The interpreter processes its content. Behavior changes, or sensitive content is returned.

### Impact

- Execution of unintended code in the server process.
- Disclosure of source code and configuration.
- Access to files outside the template directory.
- In some configurations, full compromise of the application process.

### Detection

Search source code for include, require, template loader calls, and dynamic module loads whose arguments contain request data. Review configuration for remote include settings. Monitor for template names that do not match an expected set.

### Limitations

- Not every dynamic include is vulnerable. A fixed mapping from keys to files is safe.
- Remote inclusion may be disabled by default in modern runtimes.
- Inclusion risk is reduced when included files are data-only and never interpreted as code.

## 4. Practical implementation

### Vulnerable pattern in Django

```python
# Lab only. Do not deploy.
from django.http import HttpResponse
from django.template.loader import render_to_string

def show_page(request):
    name = request.GET.get("page", "home")
    return HttpResponse(render_to_string(f"pages/{name}.html"))
```

The view builds a template name from input. A name with navigation segments can select a template outside the intended folder.

### Corrected pattern in Django

```python
# Lab-safe: fixed key to template mapping.
from django.http import HttpResponse, HttpResponseBadRequest
from django.template.loader import render_to_string

PAGES = {
    "home": "pages/home.html",
    "about": "pages/about.html",
    "contact": "pages/contact.html",
}

def show_page_safe(request):
    key = request.GET.get("page", "home")
    template = PAGES.get(key)
    if template is None:
        return HttpResponseBadRequest("Unknown page")
    return HttpResponse(render_to_string(template))
```

The corrected view exposes only known keys. The user cannot influence the template path. Dependencies are Python 3.11 and Django.

### Vulnerable pattern in Express.js

```javascript
// Lab only. Do not deploy.
const express = require("express");
const path = require("node:path");

app.get("/page", (req, res) => {
  res.sendFile(path.join(__dirname, "views", req.query.page + ".html"));
});
```

The handler builds a path from a query parameter and serves the file.

### Corrected pattern in Express.js

```javascript
// Lab-safe: map keys to fixed templates.
const TEMPLATES = new Map([
  ["home", "views/home.html"],
  ["about", "views/about.html"],
]);

app.get("/page-safe", (req, res) => {
  const file = TEMPLATES.get(req.query.page);
  if (!file) return res.status(400).send("Unknown page");
  res.sendFile(path.resolve(__dirname, file));
});
```

The safe handler never builds a path from input. Dependencies are Node.js 20 or later and Express. For a real template engine such as EJS, pass a fixed template name to `res.render` and pass user data only as context values.

### Safe language configuration concept

Where a runtime supports remote includes, disable them in configuration. The following is illustrative configuration text, not a vendor command.

```text
# Illustrative runtime configuration.
allow_url_include = off
allow_url_fopen = off
```

These settings remove the remote include capability at the runtime level. Verify the exact setting names and current defaults in official documentation before applying them.

### Testing method

1. Create a lab application with the vulnerable page selector and two template files.
2. Confirm that a valid key loads the expected template.
3. Confirm that an unexpected name selects a different file in the vulnerable version.
4. Confirm that the corrected version rejects the unexpected name.
5. Label all outputs as illustrative.

## 5. Advanced topics

### Template sandboxing

Modern template engines restrict which functions a template can call. That reduces the impact of template injection but does not fix file selection. A fixed mapping remains necessary.

### Plugin systems

Plugin loaders should verify a digital signature or a checksum before loading a module. An identifier from a user should map to a signed package from a trusted store. This prevents both inclusion and supply-chain issues.

### Defense in depth

Combine fixed mappings with filesystem permissions. The web process should not be able to read files outside its application directory. Even if a path flaw appears, permissions limit what can be loaded.

### Trade-offs

Fixed mappings require a deployment step when a new page is added. That is a small operational cost for removing a serious class of flaws. Dynamic template loading is rarely worth the risk in a public application.

> [!note]+ Related notes
>
> Path mechanics in [[Path-Traversal]], read and write impact in [[Arbitrary-File-Read-and-Write]], template evaluation in [[Server-Side-Template-Injection]], and safe file delivery in [[Secure-Upload-and-Download]].

### Worked page-selection trace (illustrative)

The following lab trace shows a page selector that loads a template by name. All names are local lab values. No external source is contacted.

```http
GET /page?view=home HTTP/1.1
Host: lab.example.local
```

The application maps `home` to a fixed template file and renders it. The response is the expected page.

```http
HTTP/1.1 200 OK
Content-Type: text/html

<h1>Lab home page</h1>
```

A value with parent segments changes which file is loaded in the vulnerable version. The engine interprets that file, so the effect is larger than a simple read. A corrected selector returns a uniform error for any key outside the fixed map.

```http
HTTP/1.1 400 Bad Request
Content-Type: text/plain

Unknown page
```

The difference between read and include is worth emphasising. A read returns bytes to the user. An include makes the application treat bytes as part of its own logic. Even when the included file is not attacker-authored, selecting an unintended file can change behaviour in surprising ways.

### Inclusion versus template injection

Inclusion selects which file is loaded. Server-side template injection inserts user text into a template that is then evaluated. They are distinct defects with different fixes. Inclusion is fixed by a fixed key-to-file map. Template injection is fixed by treating user data as context values, never as template source. A single application can have both, and fixing one does not fix the other. See [[Server-Side-Template-Injection]].

### Remote inclusion and stream wrappers

Some runtimes allow a URL or stream wrapper where a path is expected. A wrapper is a prefix that tells the runtime to use a stream rather than a normal file. This turns a local include into a network fetch. Modern runtimes often disable this by default, but configuration can re-enable it. Review configuration as part of the fix, not only application code.

If remote inclusion is disabled, a remote destination cannot be fetched through this sink. That is a strong platform-level control. Still keep the application-level allowlist, because configuration can drift during deployment.

### Framework-specific guidance

- In Django, pass fixed template names to the rendering function and pass user data only as context.
- In Express.js, pass a fixed view name to the renderer and validate any key against a map.
- Avoid computing a template name from a request parameter at all. If a set of pages is dynamic, store the mapping in a database table controlled by administrators.

### Common mistakes

- Validating the page name but then concatenating it into a path.
- Allowing any name that matches a file on disk, instead of a fixed set.
- Forgetting that a template engine may load partials or layouts from other files.
- Treating a successful render as proof that the correct file was used.
- Assuming remote inclusion is impossible without checking runtime configuration.
- Using user data as template source rather than as a context value.

### Defense summary

The strongest pattern is an indirect reference. The client sends a key; the server looks up a fixed file path; the user never supplies a path or URL. Combine this with filesystem permissions that prevent the application process from reading files outside its application directory. Review configuration to keep remote include features disabled.

> [!note]+ Related notes
>
> Path mechanics in [[Path-Traversal]], read and write impact in [[Arbitrary-File-Read-and-Write]], template evaluation in [[Server-Side-Template-Injection]], and safe delivery in [[Secure-Upload-and-Download]].

### Understanding the impact of interpretation

A file read exposes bytes. An include interprets bytes. The difference matters because an included file can change control flow, load further files, or call functions defined in the template language. Even a file that contains ordinary configuration text can alter behaviour if the loader treats it as code.

This is why a fixed key-to-file map is the correct fix. The map expresses exactly which files the feature may load. Any name outside the map is rejected. No path construction is needed, so traversal and wrapper concerns disappear.

### Dynamic page sets

A content management system may allow administrators to add pages. Store page definitions in a database rather than letting the filesystem decide. The page key maps to a record, and the record names a fixed template. Administrators choose among approved templates. A user-supplied key selects a record; it never selects a path.

### Third-party components

Plugins and themes are common sources of inclusion flaws. A plugin loader should map an identifier to a verified package. Check a signature before loading code. Keep plugins out of directories where users can upload files. A plugin that loads another plugin by name must use the same allowlist discipline.

### Configuration review

Where a runtime supports remote includes, verify the setting at deployment. Add a startup check that fails if the setting is enabled. This catches configuration drift in container images. Document the expected setting in the deployment manifest so that reviewers can see it.

### Verification checklist

1. No request field is concatenated into a template or include path.
2. Every page key maps to a fixed file or record.
3. Remote include features are disabled and checked at startup.
4. Template context data is passed as values, not source.
5. Plugin loading verifies a signature.
6. A test confirms that an unexpected key is rejected.

### Common mistakes revisited

- Validating a page name with a regular expression instead of a map.
- Allowing a template to choose another template by name.
- Treating template sandboxing as a fix for file selection.
- Forgetting that a layout file is also an include.
- Assuming a modern runtime has disabled dangerous features forever.

### Historical background of include flaws

Dynamic include directives were designed to let applications reuse code and templates. A page selector could map a query parameter to a template file. That convenience became a vulnerability when the parameter could name any file. Early fixes filtered parent segments. Attackers responded with encoding and wrapper schemes. The durable fix was to stop deriving file names from user input.

Modern frameworks still face the same issue through template loaders and plugin systems. The form changed but the principle did not. Any feature that chooses which file to interpret must use a fixed mapping rather than a constructed path.

### Worked lab exercise for a page selector

A learner builds a local Django view with a page selector backed by a dictionary of approved templates. A valid key renders the expected page. A name with parent segments is rejected because it is not a key. The learner then modifies the view to concatenate the key into a path and confirms that a different file can be selected. The corrected version is restored.

The Express.js version uses a map of view names. The learner confirms that an unexpected key returns a uniform error. A third case uses a template context value that contains markup and confirms that the engine treats it as data, not template source. All templates and values are local and output is labelled illustrative.

### Operational guidance

Store page definitions in a database when administrators need to add pages. Let the database record name a fixed approved template. The user-supplied key selects a record, never a path. Review plugin systems for the same pattern and require a signature before loading a module.

Add a startup check for runtime settings that enable remote includes. Fail startup if the setting is enabled. This catches configuration drift in deployment pipelines and gives a clear signal rather than silent exposure.

### Trade-offs

A fixed map requires a deployment when a new page is added. That is a small cost for eliminating a class of file selection flaws. A database-backed catalogue adds flexibility while preserving the fixed mapping from keys to templates. Choose the simpler option unless dynamic content is a genuine requirement.

### Threat model summary

The asset is application behaviour. The attacker controls a file selector. The entry points are page parameters, theme selectors, and plugin identifiers. The assumption that fails is that a selected file is only data.

The threat actor may be any user who can influence the selector. The attacker's capability is choosing a name outside the intended set. The impact is unintended interpretation of a file or disclosure of source.

The defender's controls are fixed key-to-file maps, database-backed page catalogues, signature verification for plugins, and startup checks for remote include settings. Template context data is kept separate from template source.

Verification evidence includes tests with unexpected keys, path-like names, and markup in context values. Confirm that each is rejected or treated as data and keep the tests in the release suite.

## References

- [OWASP: File Inclusion](https://owasp.org/www-community/vulnerabilities/File_Inclusion) — OWASP. Accessed 2026-11-26.
- [CWE-98: Improper Control of Filename for Include or Require](https://cwe.mitre.org/data/definitions/98.html) — MITRE. Accessed 2026-11-26.
- [CWE-829: Inclusion of Functionality from Untrusted Control Sphere](https://cwe.mitre.org/data/definitions/829.html) — MITRE. Accessed 2026-11-26.
- [Django templates documentation](https://docs.djangoproject.com/en/stable/topics/templates/) — Django Software Foundation. Accessed 2026-11-26.
- [Express res.render documentation](https://expressjs.com/en/api.html#res.render) — Express contributors. Accessed 2026-11-26.
- [PortSwigger Web Security Academy: File Path Traversal](https://portswigger.net/web-security/file-path-traversal) — PortSwigger. Accessed 2026-11-26.
- [OWASP Cheat Sheet Series: File Upload](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Node.js path documentation](https://nodejs.org/api/path.html) — Node.js contributors. Accessed 2026-11-26.
