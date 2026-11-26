---
title: OS Command Injection
aliases:
  - Command Injection
  - Shell Injection
tags:
  - web-security
  - injection
  - command-injection
  - owasp-a05
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# OS Command Injection

> [!info]+ Key idea
>
> OS command injection happens when untrusted input becomes part of a command that the server runs. A shell then interprets the attacker's text as arguments or commands. The fix is to avoid the shell, pass arguments as a list, and use an allowlist.

## 1. Fundamentals

OS command injection is a vulnerability that lets an attacker run commands on the server's operating system. The application passes user input to a shell command. A shell is a program that interprets text as commands and arguments. If the input contains shell syntax, the attacker can add a second command or change the arguments.

This is one of the most serious web flaws. It can lead to full control of the server process. It is different from [[SQL-Injection]], which targets a database. Command injection targets the operating system.

### 1.1 A simple example

Imagine a web page that pings a host for a network test. The application takes a hostname from a form and runs a ping utility. If it joins the hostname into a command string, a user can add a separator and another command. The shell runs both. The second command is chosen by the attacker.

The danger comes from the shell's grammar. Characters such as `;`, `|`, `&`, and backticks have meaning. A quoted string can be ended early. A wildcard can expand to many files. The developer thinks they are passing data. The shell sees instructions.

### 1.2 A short history

Command injection is as old as web applications that call system utilities. Early scripts used shell commands for tasks such as sending email, converting files, and checking hosts. Developers joined form values into command strings. Attackers quickly learned to add separators. The pattern still appears in modern code, especially in small utilities and administrative panels.

### 1.3 Comparison with other injection types

It helps to place command injection beside its relatives.

| Property | SQL injection | Command injection |
|---|---|---|
| Target | Database engine | Operating system shell |
| Input form | Query text | Command text |
| Interpreter | SQL parser | Shell parser |
| Worst case | Data theft from database | Code execution on the host |
| Primary fix | Bound parameters | Direct execution with argument lists |

The table shows why command injection is often rated more severe. A database compromise is bounded by the database. A shell compromise reaches the whole process environment.

### 1.4 Common use cases that create risk

Risk appears wherever a web application delegates work to an operating system tool. Image thumbnails, document conversion, virus scanning, and network diagnostics are typical. Administrative panels often expose such tools to logged-in users. A flaw there can be reached by any user with a session. Treat every utility call as a security boundary.

> [!warning]+ Lab scope only
>
> All examples here use a localhost lab with dummy data. Never run these tests against a system you do not own or have written permission to test.

## 2. Technical internals

### 2.1 How a shell interprets a command

When an application calls a shell, the shell reads a string. It splits the string into words. It expands variables and wildcards. It resolves pipes and redirections. It then runs one or more programs. Any character with special meaning can change the result.

A safe approach avoids the shell entirely. The application starts a program directly and passes each argument as a separate item. There is no string to parse. Special characters in an argument stay inside that argument. This is the central defence.

### 2.2 Shell metacharacters

The table below lists common characters that have meaning to a shell. Understanding them explains why string building is unsafe.

| Character | Meaning to the shell |
|---|---|
| Semicolon | Ends one command and starts another |
| Pipe | Sends output of one command to another |
| Ampersand | Runs a command in the background |
| Double ampersand | Runs the next command only on success |
| Backtick | Executes the enclosed text |
| Dollar and parentheses | Executes the enclosed text |
| Vertical bar of alternatives | Separates shell glob patterns |
| Greater-than and less-than | Redirects input or output |
| Newline | Ends a command |

Each of these can be harmless in a quoted argument. Each becomes dangerous in a command string built from input.

Quoting is not a reliable defence. A developer may wrap a value in quotes, but an attacker can include a quote in the value. Different shells handle nested quotes differently. Environment variables add another layer. The only robust approach is to remove the string-building step. When arguments are passed as a list, the operating system receives them as separate values. No character is special because nothing is parsed as syntax.

The shell also expands glob patterns. A value such as an asterisk can expand to a list of files. This can leak filenames or change which file an argument refers to. Wildcards are another reason to avoid shell interpretation.

### 2.3 Request and response flow

The attacker sends a value. The application inserts it into a command. The shell parses the command. The operating system runs the resulting programs. The output may appear in the response.

```mermaid
flowchart TD
    A["Browser sends input value"] --> B["Framework reads value"]
    B --> C["Application builds command string"]
    C --> D["Shell parses string into commands"]
    D --> E["Operating system runs commands"]
    E --> F["Output returned to application"]
    F --> G["Response rendered"]
    C -. "Injection point" .-> H["Attacker text becomes shell syntax"]
    H --> D
```

The injection point is the command string. Removing the shell removes the entire class of parsing problems.

### 2.4 Vulnerable and secure code in Python

The Flask example below shows a hostname check in two forms. The vulnerable form uses `os.system`, which calls a shell. The secure form uses `subprocess.run` with a list and no shell.

```python
# Label: deliberately vulnerable Flask handler, lab use only.
from flask import Flask, request
import os

app = Flask(__name__)

@app.route("/check-vulnerable")
def check_vulnerable():
    host = request.args.get("host", "")
    # Mistake: the value is joined into a shell command.
    os.system("ping -c 1 " + host)
    return {"checked": host}

# Label: secure Flask handler using an argument list and no shell.
from subprocess import run, TimeoutExpired

ALLOWED_HOSTS = {"127.0.0.1", "localhost"}

@app.route("/check-safe")
def check_safe():
    host = request.args.get("host", "")
    if host not in ALLOWED_HOSTS:
        return {"error": "host not allowed"}, 400
    try:
        result = run(
            ["ping", "-c", "1", host],
            shell=False,
            capture_output=True,
            timeout=3,
        )
    except TimeoutExpired:
        return {"error": "check timed out"}, 504
    return {"checked": host, "returncode": result.returncode}
```

The secure handler has three controls. It validates the host against an allowlist. It passes arguments as a list. It sets a timeout. The `shell=False` setting is the default, but writing it makes the intent clear. A hostname that contains a semicolon cannot create a second command because it is a single argument.

Read the two handlers again and notice what did not change. Both call the same ping utility. Both return a JSON response. The difference is entirely in how the command is assembled. This is typical of injection fixes. The feature stays the same. The way data crosses the trust boundary changes.

The `capture_output=True` option collects standard output and standard error. Use it carefully. A large output can consume memory. In a production handler, limit the output or discard it. Return only the fields the client needs. The example returns the return code and does not echo command output to the user. That is a good pattern.

### 2.5 Node.js with child_process

The Express example mirrors the Python version.

```javascript
// Label: deliberately vulnerable Express handler, lab use only.
const { exec } = require("child_process");

app.get("/check-vulnerable", (req, res) => {
  exec("ping -c 1 " + req.query.host, (err, stdout) => {
    res.json({ output: stdout });
  });
});

// Label: secure Express handler using execFile and an allowlist.
const { execFile } = require("child_process");

const ALLOWED_HOSTS = new Set(["127.0.0.1", "localhost"]);

app.get("/check-safe", (req, res) => {
  const host = String(req.query.host || "");
  if (!ALLOWED_HOSTS.has(host)) {
    return res.status(400).json({ error: "host not allowed" });
  }
  execFile("ping", ["-c", "1", host], { timeout: 3000 }, (err, stdout) => {
    if (err) return res.status(500).json({ error: "check failed" });
    res.json({ returncode: 0, outputLength: stdout.length });
  });
});
```

`exec` passes a string to a shell. `execFile` starts a program directly with an argument list. That difference is the whole fix. Do not use `exec` with request data.

### 2.6 Django view example

A Django view follows the same pattern. Use `subprocess.run` with a list. Validate the value against an allowlist before the call. Never use `os.system` or `shell=True` with request data.

## 3. Security analysis

### 3.1 Root cause

The root cause is passing untrusted input to a command interpreter. The interpreter treats the input as syntax. An allowlist and direct program execution remove the interpretation step.

### 3.2 Affected component

The affected component is any code that starts an external program. This includes ping tools, file converters, archive utilities, mail senders, and image processors. It also includes wrappers that call a shell script internally.

### 3.3 Prerequisites

The attacker needs an input that reaches a command. The application must run on a host where the command has useful effects. The attacker may not see output; a blind form still works by observing timing or errors.

### 3.4 Impact

The impact includes remote code execution under the application account. An attacker can read files, write files, open network connections, and move laterally. If the application runs as a privileged user, the damage grows. Command injection is often treated as a critical finding.

A second impact is persistence. An attacker with command execution can write a scheduled task or a startup script. This survives a process restart. A third impact is credential theft. Environment variables and configuration files often hold keys. A single command can read them. For these reasons, a command injection flaw deserves immediate remediation.

In a shared hosting environment, command execution can cross into other applications that run under the same account. Process isolation becomes important. Run each service under a separate identity and limit its file system view.

### 3.5 Detection

Static analysis flags `os.system`, `shell=True`, `exec`, and string-built command arguments. Code review finds wrappers around shell scripts. Dynamic testing sends a harmless marker and checks whether behaviour changes. Runtime detection watches for child processes that are unusual for the application. A web server spawning a shell is a strong signal.

> [!note]+ Illustrative output
>
> Any command output shown here is illustrative. It was not captured from a live system.

## 4. Prevention and mitigation

### 4.1 Primary control

Avoid the shell. Call programs directly with an argument list. In Python use `subprocess.run` with `shell=False`. In Node.js use `execFile` or `spawn`. Never join request data into a command string.

### 4.2 Allowlists

When the set of valid inputs is small, use an allowlist. A hostname check should accept only known values. A format option should accept only known formats. Allowlists are stronger than denylists because they define exactly what is safe.

### 4.3 Least privilege

Run the application under a dedicated account with minimal rights. Restrict file system access. Use container isolation where possible. If a command injection occurs, the attacker inherits only those rights.

### 4.4 Secondary controls

- Set timeouts on child processes.
- Limit output size to avoid memory exhaustion.
- Monitor process creation on web servers.
- Keep utilities patched.
- Remove unused utilities from the runtime image.

### 4.5 Common mistakes

A mistake is to escape metacharacters instead of avoiding the shell. Escaping rules vary between shells and fail with nested quoting. Another mistake is to trust that a value is numeric. Validate the type anyway. A third is to call a shell script that itself builds commands from arguments. Inspect the whole chain.

## 5. Practical implementation in the lab

### 5.1 Environment

Use a local container with Python 3.11, Flask, Node.js 20, and Express. Bind all services to `127.0.0.1`. Use dummy hostnames from the allowlist. Do not expose the container to a network.

```bash
python3 -m venv .venv
. .venv/bin/activate
python3 -m pip install flask
node --version
```

These commands create a virtual environment, install Flask, and print the Node version. Run them inside the lab container. The output of `node --version` is environment-specific and not shown here.

### 5.2 Observing the normal response

Request a check for an allowed host. Record the response.

```bash
curl -s "http://127.0.0.1:5000/check-safe?host=127.0.0.1"
```

Explain the command. The URL points at the localhost service. The `host` parameter carries an allowed value. Illustrative output:

```json
{"checked": "127.0.0.1", "returncode": 0}
```

This output is illustrative. It was not captured from a live service.

### 5.3 Testing the allowlist

In your own lab, request a host that is not in the allowlist. Confirm that the vulnerable route attempts the request while the secure route returns status 400. Do not include command syntax in a test against any host outside the lab. The goal is to confirm that validation rejects unexpected values.

### 5.4 Verifying argument separation

Send a value that contains a semicolon to the secure route. It should be rejected by the allowlist. Even without the allowlist, a list argument would keep it as one string. Review the code to confirm both protections are present.

### 5.5 Documenting the evidence

A good lab record states the handler version, the input used, and the observed behaviour. Include whether output was shown or hidden. Note the timeout setting. State that the output is illustrative if you did not capture it. This discipline makes your future assessment reports credible.

### 5.6 Verification checklist

1. Confirm no handler uses `shell=True` or `exec` with request data.
2. Confirm each command uses an argument list.
3. Confirm an allowlist restricts input.
4. Confirm a timeout is set.
5. Confirm errors return generic messages.

### 5.7 Troubleshooting the lab

- If the ping utility is missing, install it inside the container.
- If the command times out, confirm network policy allows loopback ping.
- If validation rejects valid input, check the allowlist spelling.
- If Node returns an error, confirm `execFile` is imported.

## 6. Advanced topics

### 6.1 Blind command injection

An attacker may not see command output. They can still infer success through timing or an error. A command that sleeps for a few seconds provides a signal. This mirrors [[Time-Based-SQL-Injection]]. Defensive process monitoring still catches the unusual child process.

### 6.2 Shell scripts as hidden interpreters

Calling a shell script is not safer than calling a shell. The script may build its own commands from arguments. Audit scripts that are called from web handlers. Prefer a single program with typed arguments.

### 6.3 Container isolation and egress controls

Containers limit the blast radius but do not prevent injection. An attacker inside a container can still read its files and credentials. Restrict outbound network access from the web tier. Mount file systems read-only where possible. Use a minimal image with fewer utilities.

### 6.4 Secure development practices

Add a static analysis rule that flags shell execution APIs. Add a test that passes a metacharacter value to every handler that starts a program. Centralize external program calls in one module so reviews are easier. Keep an inventory of every utility the application calls.

### 6.5 Wrappers and library calls

Many libraries start programs internally. A wrapper around an archive tool may accept a filename from the user. If the wrapper calls a shell, injection is possible even though your code looks clean. Read the library source or documentation. Look for options that accept argument arrays. Prefer libraries that never use a shell.

When no safe API exists, consider rewriting the operation in application code. A filename check or a file copy rarely needs an external program. Removing the external call removes the attack surface entirely.

### 6.6 Defense in depth summary

Avoid the shell as the primary control. Add allowlists, timeouts, least privilege, and process monitoring. Each layer helps. Only avoiding the interpreter removes the root cause.

Command injection belongs to the A05 Injection category in the OWASP Top 10 2025. Read [[A05-2025-Injection]] for the category context. Other injection families in this chapter include [[LDAP-Injection]] and [[XPath-Injection]]. Each has its own interpreter and its own safe API.

## 7. Summary

OS command injection turns request data into shell syntax. It can lead to full server compromise. Never join input into a command string. Call programs directly with argument lists and validate values against an allowlist. Add timeouts and least privilege. Test only in a local lab.

> [!important]+ Key takeaway
>
> If you see `shell=True`, `os.system`, or `exec` with a request value, treat it as a defect. Use an argument list and an allowlist.

## 8. Operational Notes

### 8.1 Process allowlists

A web server spawning a shell is unusual. Monitoring tools can alert on child processes of the web server. A shell process, a network scanner, or an unexpected interpreter deserves investigation. Build a baseline of normal processes first.

### 8.2 Minimal runtime image

Remove utilities the application does not need. A smaller image reduces the tools available to an attacker. Use a read-only file system where possible. Keep the application user unprivileged. These controls limit damage after a flaw is found.

### 8.3 Lab evidence

Record the command called, the argument list, and the validation rule. Note whether `shell=False` was used. State that output is illustrative if you did not capture it. A short record supports code review.

## References

- [OWASP Command Injection](https://owasp.org/www-community/attacks/Command_Injection) — OWASP. Version: current. Accessed 2026-11-26.
- [OWASP A05:2025 Injection](https://owasp.org/Top10/2025/A05_2025-Injection/) — OWASP. Version: 2025. Accessed 2026-11-26.
- [Python subprocess documentation](https://docs.python.org/3/library/subprocess.html) — Python Software Foundation. Version: 3.x. Accessed 2026-11-26.
- [Node.js child_process documentation](https://nodejs.org/api/child_process.html) — Node.js contributors. Version: current. Accessed 2026-11-26.
- [PortSwigger OS command injection](https://portswigger.net/web-security/os-command-injection) — PortSwigger. Version: current. Accessed 2026-11-26.
- [CWE-78: OS Command Injection](https://cwe.mitre.org/data/definitions/78.html) — MITRE. Version: current. Accessed 2026-11-26.
