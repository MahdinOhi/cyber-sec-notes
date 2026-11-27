---
title: Python Security Testing Script
module: Security Standards and Frameworks
category: Practice and Labs
difficulty: Intermediate
tags:
  - owasp
  - python
  - automation
  - security-testing
  - verification
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://owasp.org/www-project-web-security-testing-guide/
  - https://cheatsheetseries.owasp.org/cheatsheets/HTTP_Headers_Cheat_Sheet.html
---

# Python Security Testing Script

> [!info]+ Key idea
>
> A small Python script can verify security controls repeatably. Keep it local, safe, and honest: use synthetic data, avoid destructive payloads, and report only what was actually observed.

## Introduction

Manual testing finds deep problems. Scripts find the same small problems every time. A good security testing script sits between the two: it checks a short list of controls quickly, produces structured output, and leaves the hard judgement to a human.

This note builds a script that checks an application running on localhost. It looks for security headers, cookie attributes, a harmless encoding marker, and a generic error response. It does not send exploit payloads. It does not attempt authentication. It does not touch a system outside the loopback address unless the caller explicitly changes the target, which the script warns against.

> [!warning]+ Authorized targets only
>
> Use this script against your own local application or an authorized lab. It is deliberately gentle, but sending requests to a system without permission is still unauthorized activity.

## Design Principles

The script follows five rules.

1. Default to loopback. The target must be `127.0.0.1` or `localhost` unless a flag is supplied with an explicit acknowledgement.
2. Use synthetic values only. No real credentials, tokens, or personal data.
3. Send harmless markers. The script sends a string such as `<lab-marker>`, not an exploit.
4. Record observations, not conclusions. It reports what the response contained and lets a human judge.
5. Produce structured output. JSON makes the result usable in a pipeline.

```mermaid
flowchart TD
  A["Parse arguments"] --> B["Validate target is local"]
  B --> C["Fetch home page"]
  C --> D["Check response headers"]
  D --> E["Check Set-Cookie attributes"]
  E --> F["Send harmless marker"]
  F --> G["Compare error responses"]
  G --> H["Write JSON results"]
  H --> I["Exit with status"]
```

The diagram shows the flow. Each check is independent. If one request fails, the script records the error and continues with the remaining checks.

## A Poorly Designed Script

The following script demonstrates what not to do. It contains hard-coded credentials, an aggressive payload, and unstructured output.

```python
import requests

PASSWORD = "summer2026"
r = requests.post("http://127.0.0.1:5000/login",
                  data={"username": "admin", "password": PASSWORD})
print(r.text)
r2 = requests.get("http://127.0.0.1:5000/search?term=<script>alert(1)</script>")
print(r2.text)
```

Problems with this version:

- The password is in source code. If the script is committed, the credential leaks.
- The account is an administrator account. A test should use a synthetic low-privilege account.
- The payload is an actual script. If it executes somewhere unexpected, it can cause side effects.
- The output is raw response text, which may contain tokens or personal data.
- There is no timeout, so a hung server hangs the script.
- There is no error handling and no exit status.

## The Corrected Script

Purpose: perform safe, repeatable checks against a local web application.
Prerequisites: Python 3.9 or later and a local application. Dependencies: `requests`. Installation: create a virtual environment and run `pip install requests`.
Security considerations: the script sends only harmless markers and never sends credentials.

```python
"""Safe local security control checker.

Usage:
    python security_check.py --target http://127.0.0.1:5000 --out results.json
"""

import argparse
import json
import sys
from datetime import datetime, timezone

import requests

MARKER = "<lab-marker>"
REQUIRED_HEADERS = (
    "Content-Security-Policy",
    "X-Content-Type-Options",
    "Referrer-Policy",
)
COOKIE_FLAGS = ("HttpOnly", "Secure", "SameSite")


def parse_args():
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument("--target", default="http://127.0.0.1:5000")
    parser.add_argument("--out", default="security-results.json")
    parser.add_argument(
        "--allow-remote",
        action="store_true",
        help="acknowledge that the target is not loopback and is authorized",
    )
    return parser.parse_args()


def target_is_local(url):
    return "127.0.0.1" in url or "localhost" in url


def check_headers(response):
    return {
        header: response.headers.get(header) for header in REQUIRED_HEADERS
    }


def check_cookies(response):
    raw = response.headers.get("Set-Cookie", "")
    return {flag: flag.lower() in raw.lower() for flag in COOKIE_FLAGS}


def check_encoding(session, base):
    response = session.get(f"{base}/search", params={"term": MARKER}, timeout=5)
    body = response.text
    return {
        "status": response.status_code,
        "raw_marker_present": MARKER in body,
        "encoded_marker_present": "&lt;lab-marker&gt;" in body,
    }


def check_generic_errors(session, base):
    first = session.post(
        f"{base}/login",
        data={"username": "synthetic-unknown", "password": "synthetic"},
        allow_redirects=False,
        timeout=5,
    )
    second = session.post(
        f"{base}/login",
        data={"username": "synthetic-other", "password": "synthetic"},
        allow_redirects=False,
        timeout=5,
    )
    return {
        "same_status": first.status_code == second.status_code,
        "same_body": first.text == second.text,
    }


def run(target):
    results = {
        "checked_at": datetime.now(timezone.utc).isoformat(),
        "target": target,
        "checks": {},
        "errors": [],
    }
    session = requests.Session()
    try:
        home = session.get(target, timeout=5)
        results["checks"]["headers"] = check_headers(home)
        results["checks"]["cookies"] = check_cookies(home)
    except requests.RequestException as error:
        results["errors"].append(f"home request failed: {error}")

    for name, function in (
        ("encoding", check_encoding),
        ("generic_errors", check_generic_errors),
    ):
        try:
            results["checks"][name] = function(session, target)
        except requests.RequestException as error:
            results["errors"].append(f"{name} check failed: {error}")
    return results


def main():
    args = parse_args()
    if not target_is_local(args.target) and not args.allow_remote:
        print("refusing non-local target without --allow-remote", file=sys.stderr)
        return 2
    results = run(args.target)
    with open(args.out, "w", encoding="utf-8") as handle:
        json.dump(results, handle, indent=2)
    print(f"wrote {args.out}")
    return 1 if results["errors"] else 0


if __name__ == "__main__":
    sys.exit(main())
```

Explanation of the corrected script:

- `parse_args` accepts a target and an output path. The `--allow-remote` flag forces a conscious decision before scanning a non-loopback address.
- `target_is_local` performs a simple string check. This is a guard, not a security boundary; a determined caller can bypass it. It exists to prevent accidents.
- `check_headers` records the values of three headers. It does not decide whether they are correct.
- `check_cookies` looks for three cookie flags in the `Set-Cookie` header. A real parser would handle multiple cookies.
- `check_encoding` sends the harmless `<lab-marker>` string and checks whether the raw or encoded form appears.
- `check_generic_errors` sends two synthetic credentials to unknown accounts and compares responses. No real login is attempted.
- `run` catches `requests.RequestException` for each check so that one failure does not stop the others.
- `main` writes JSON and returns an exit status. Status 2 means the target guard rejected the request; status 1 means at least one check failed at the transport level.

Expected output format: a console line naming the output file and a JSON file with `checked_at`, `target`, `checks`, and `errors` fields. This note does not print results because the script was not executed. Code status: NOT_TESTED.

## Sample Output Structure

The following JSON is synthetic and shows the shape of the output. It is not a result from this script.

```json
{
  "checked_at": "2026-11-27T12:00:00+00:00",
  "target": "http://127.0.0.1:5000",
  "checks": {
    "headers": {
      "Content-Security-Policy": null,
      "X-Content-Type-Options": "nosniff",
      "Referrer-Policy": "strict-origin-when-cross-origin"
    },
    "cookies": {
      "HttpOnly": true,
      "Secure": false,
      "SameSite": true
    },
    "encoding": {
      "status": 200,
      "raw_marker_present": false,
      "encoded_marker_present": true
    },
    "generic_errors": {
      "same_status": true,
      "same_body": true
    }
  },
  "errors": []
}
```

Explanation: null header values mean the header was absent. `Secure` is false because the lab runs over plain HTTP. The encoding check shows the encoded marker and no raw marker, which is the expected safe behaviour. Generic errors match.

## Running the Script

```bash
python -m venv .venv
.\.venv\Scripts\activate
pip install requests
python security_check.py --target http://127.0.0.1:5000 --out results.json
```

Explanation: the first two lines create and activate a Windows virtual environment. On Linux or macOS, use `source .venv/bin/activate`. The third line installs the dependency. The fourth runs the script against the local lab application.

Error handling: a missing target produces a connection error recorded in the `errors` array. A non-local target without the acknowledgement flag produces status 2. Limitations: the script assumes specific paths (`/search` and `/login`) and will record errors if those paths do not exist.

Testing method: run the script against a local application with known settings. Confirm that the JSON reflects those settings. Then stop the application and confirm that the script records transport errors instead of crashing.

## Extending the Script Safely

Useful extensions follow the same pattern.

- Add a check for `Strict-Transport-Security` on HTTPS targets.
- Parse multiple cookies with `http.cookies.SimpleCookie`.
- Add a session rotation check using an anonymous cookie and a synthetic login in a disposable lab account.
- Add a rate limit check that sends a small number of synthetic requests and records status codes.
- Add a JSON schema validator for API responses.

Each extension should keep three properties: harmless inputs, structured output, and no credentials in source. If a check requires a credential, read it from an environment variable and use a synthetic account.

> [!important]+ Do not turn the script into an exploit framework
>
> The value of this script is repeatability and safety. Adding aggressive payloads turns it into a scanner that a beginner might point at the wrong target. Use [[32-ZAP]] for scanning and [[28-WSTG]] for manual procedures.

## Interpreting Results

A result is a prompt for investigation, not a final judgement.

- A missing header may be intentional. Confirm with the application owner.
- A null `Referrer-Policy` is worth fixing because it is a small change.
- A raw marker in the response indicates an encoding problem. See [[36-Input-Validation-and-Output-Encoding]].
- Matching generic errors are good, but they do not prove that rate limiting is present.
- Cookie flags depend on the transport. `Secure` is expected to be absent on plain HTTP and present on HTTPS.

Keep results over time and compare them. A control that disappears after a deployment is a regression. This is the main reason to automate checks.

## Limitations

The script checks a small set of controls. It does not test authorization, SQL injection, cross-site scripting with real payloads, business logic, or authentication strength. It does not handle JavaScript-rendered content. It does not authenticate, so protected pages are invisible to it.

The local-target guard is a convenience, not a security control. A caller can supply `--allow-remote`. Protect the process by policy and by running the script only in authorized environments.

## Check Design in Detail

Each check in the script follows the same pattern: one question, one request, one observation, one field in the output. Keeping checks small makes failures easy to interpret.

### Header Check

The header check asks whether three headers appear on the home page response. It records the values rather than judging them. This separation matters because a value such as a content security policy needs human interpretation. A script that says "policy present" is honest. A script that says "policy correct" would be making a claim it cannot support.

Run the check on more than one page. Headers applied only to the home page are a common misconfiguration. A future version of the script can accept a list of paths and repeat the check.

### Cookie Check

The cookie check looks for three flags in the `Set-Cookie` header. It is intentionally simple. A production-grade parser must handle multiple cookies, quoted values, and case differences. The simple version is enough to teach the concept and to catch the common case of a completely missing flag.

Remember that `Secure` requires HTTPS. A local HTTP lab will show it as absent. Record the transport in the result so that a reviewer does not misread the finding.

### Encoding Check

The encoding check sends `<lab-marker>` and looks for the raw or escaped form in the response. The marker is harmless. It does not execute, and it does not resemble a real attack payload. If the raw form appears, the script records that fact. A human then decides whether the context is dangerous.

### Generic Error Check

The error check sends two requests with different synthetic usernames. It compares status codes and bodies. Matching responses reduce the chance of username enumeration. The check cannot prove that the underlying accounts do not exist; it only observes the responses.

> [!note]+ Observations are not verdicts
>
> Every field in the output describes an observation. The word "present" means the script saw a header. It does not mean the header is correctly configured.

## Sample Configuration File

A configuration file avoids editing source for each application. The following YAML describes a synthetic local target.

```yaml
target: http://127.0.0.1:5000
paths:
  home: /
  search: /search
  login: /login
required_headers:
  - Content-Security-Policy
  - X-Content-Type-Options
  - Referrer-Policy
expected_missing_headers:
  - Strict-Transport-Security
timeout_seconds: 5
output: security-results.json
```

Explanation: `paths` names the endpoints the script uses. `required_headers` lists headers that should be present. `expected_missing_headers` records a deliberate lab exception, such as the absence of HSTS on plain HTTP. `timeout_seconds` controls request timeouts.

To use this file, extend the script with `yaml.safe_load` from the PyYAML package. Install it with `pip install pyyaml`. Do not use `yaml.load` without a safe loader, because it can construct arbitrary Python objects from untrusted input.

## Comparing Two Applications

The script is most useful when run twice. Start with the vulnerable version of a local application and save the output as `before.json`. Apply fixes and save a second output as `after.json`.

| Field | Vulnerable expectation | Corrected expectation |
|---|---|---|
| Content-Security-Policy | null | policy string |
| X-Content-Type-Options | null | nosniff |
| raw marker present | true | false |
| encoded marker present | false | true |
| same error body | false | true |

A short diff of the two JSON files is a clear record of improvement. It also provides evidence for a lab report. Keep both files and the application version that produced them.

## Operational Use

A script like this belongs in two places.

1. Local development. Run it before a commit that touches response headers, templates, or login flows.
2. Continuous integration. Run it against a disposable test environment after each deployment.

In CI, treat transport errors as build failures and observation fields as warnings. A page that did not load is a test failure. A missing header is a finding for review. This distinction prevents a noisy gate.

Store results as artifacts with the date and commit identifier. Compare trends over weeks, not single runs. A control that disappears is more interesting than a control that was never present.

## Review Checklist

Before using a security testing script, check the following.

1. Does it default to a local target?
2. Does it avoid real credentials and personal data?
3. Does it avoid destructive payloads?
4. Does it set request timeouts?
5. Does it produce structured output?
6. Does it record the target and timestamp?
7. Does it handle connection failures without crashing?
8. Does a human interpret each result?

## From Script to Team Tool

A script becomes useful to a team when other people can run it without reading the source. Add a short README with the install command, the run command, a description of each output field, and a statement of what the script does not check.

Store the script in version control and review changes. A change to a check changes the meaning of historical results. Record the script version alongside each output file so that old results can be interpreted correctly.

Keep the check list short. Every additional check adds maintenance work and a new way to produce misleading output. Add a check only when you can describe the decision it supports.

## Handling Errors Honestly

Automation often fails quietly. A script that prints a success message after every request failed is worse than no script. Follow three rules.

1. Record transport failures in the output, not only on the console.
2. Exit with a non-zero status when a check could not run.
3. Never convert a missing observation into a pass.

If the home page cannot be reached, the header check has no result. It must not be reported as "all headers present". The corrected script records the failure in the `errors` array and returns status 1. This habit separates "checked and clean" from "not checked".

> [!important]+ Absence of evidence is not evidence of absence
>
> A null value in a JSON result means the script did not see a header. It may mean the header is missing, or it may mean the request failed. Keep the two cases distinct in the output.

## Extending to JSON APIs

An API returns JSON rather than HTML. The same design applies, with different checks.

- Confirm that error responses use a consistent structure.
- Confirm that a list endpoint enforces a maximum page size.
- Confirm that a forbidden object returns the same response as a missing object.
- Confirm that a state-changing endpoint rejects a request without a token when cookies are used.

When reading JSON, use `response.json()` rather than regular expressions. Handle a parsing error explicitly, because a wrong content type is itself a finding. Keep all inputs synthetic and all targets local.

## Comparing Results Over Time

A single result is a snapshot. Store results in a directory named by date and application version. After each run, compare the new result with the previous one and highlight changes.

The most useful signal is a control that disappeared. A header that was present last week and absent today points to a deployment change. A marker that was encoded last week and raw today points to a template change. These regressions are easier to fix than a long list of long-standing issues.

Keep the comparison simple. A short script that prints changed fields is enough. Avoid building a dashboard before you know which fields matter.

## A Second Check: Page Consistency

A useful extension checks that the same headers appear on several paths. A single home-page check can miss a different handler for errors or static files. The following function shows the pattern.

```python
def check_paths(session, base, paths):
    outcome = {}
    for path in paths:
        try:
            response = session.get(f"{base}{path}", timeout=5)
            outcome[path] = {
                "status": response.status_code,
                "headers": check_headers(response),
            }
        except requests.RequestException as error:
            outcome[path] = {"error": str(error)}
    return outcome
```

Explanation: the function loops over a list of paths and records headers for each. A transport error is recorded rather than raised, so one broken path does not stop the rest. Prerequisites: the `requests` dependency from earlier. Limitations: it does not follow redirects by default behaviour differences across versions; set `allow_redirects` explicitly if needed. Code status: NOT_TESTED.

Expected output format: a dictionary keyed by path. Each value contains a status and header values, or an error string.

## Handling Sensitive Output

A testing script can accidentally capture secrets. A response body may contain a session token, and a URL may contain an identifier. Apply three rules before saving output.

1. Store headers and booleans, not full response bodies.
2. Redact any value that looks like a token before writing JSON.
3. Restrict access to the output directory.

The script shown earlier avoids full bodies by recording only presence checks. Keep that discipline when adding checks. A result file that leaks credentials is worse than no result.

## Explaining the Script to Reviewers

A reviewer should be able to read the script in one sitting. Keep functions short and name them after the question they answer. Avoid a framework or a plugin system; the value of this tool is transparency.

Add a comment only where the code cannot explain itself. For example, the local-target guard needs a comment because its purpose is accident prevention, not parsing. Do not comment each line of straightforward code.

> [!tip]+ Keep the check list visible
>
> Put the list of checks in the module docstring. A reviewer can then see the scope without reading the implementation.

## Final Checklist

Before sharing a script with a team, confirm the following.

- The default target is loopback and a remote target requires acknowledgement.
- All inputs are synthetic and no credential appears in source.
- Every request has a timeout.
- Transport failures are recorded and produce a non-zero exit status.
- Output is structured and contains no full response bodies.
- The timestamp, target, and script version are recorded.
- A human interprets each field.

A script that passes this checklist is safe to run routinely. One that fails it should stay on the author's machine.

## Closing Thought

Automation is valuable because it is boring. The same checks, run the same way, produce a trend that a human can interpret. Resist the urge to make the script clever. Keep it small, keep it honest, and let manual testing from [[28-WSTG]] handle the questions a script cannot answer.

## Last Reminder

A result file is evidence of what the script observed, not a statement that the application is secure. Keep the observation and the judgement separate. That habit makes automation trustworthy.

## Closing Note

The script is a starting point. Copy it, adapt the checks to your application, and keep the output honest. A short tool that people actually run is more valuable than a long tool that nobody trusts.

## Summary

A small Python script gives repeatable evidence for basic security controls. Keep inputs harmless, store credentials outside the source, produce structured output, and let a human interpret the results.

## References

- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-27.
- [OWASP HTTP Headers Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/HTTP_Headers_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
- [OWASP Cross Site Scripting Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
- [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/) — OWASP. Accessed 2026-11-27.
- [Python requests documentation](https://requests.readthedocs.io/) — requests contributors. Accessed 2026-11-27.
- [Python argparse documentation](https://docs.python.org/3/library/argparse.html) — Python Software Foundation. Accessed 2026-11-27.
- [ZAP Baseline Scan](https://www.zaproxy.org/docs/docker/baseline-scan/) — ZAP Dev Team. Accessed 2026-11-27.
