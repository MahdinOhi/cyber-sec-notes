---
title: SQLMap Tamper Scripts
aliases:
  - SQLMap Tamper Scripts
  - Tamper-Scripts
tags:
  - web-security
  - sqlmap
  - evasion
type: tool
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# SQLMap Tamper Scripts

> [!info]+ Key idea
>
> Tamper scripts transform SQLMap payloads before they are sent, for example by encoding characters or changing whitespace. They exist because applications and filters alter input in ways that otherwise break the crafted syntax. A tamper script changes the encoding of a payload, not the underlying injection.

## Why payloads need transformation

SQLMap generates payloads for a particular DBMS dialect. The application may then change those payloads on the way to the database: a filter may remove spaces, a framework may URL encode characters twice, a validation layer may uppercase keywords, or a custom rule may block a specific function name. The payload that leaves SQLMap is not the payload that reaches the query.

Tamper scripts address this by modifying the payload just before sending. `--tamper` names a script from SQLMap's bundled collection, and the option can be repeated to chain several. `--list-tampers` prints the available scripts.

> [!warning]+ Authorized use only
>
> Tamper scripts are used here only against local intentionally vulnerable applications to study how filters change input. Do not use them to bypass protections on systems you do not own or are not authorised to test.

## Listing and selecting scripts

```bash
# List bundled tamper scripts
python3 sqlmap.py --list-tampers

# Apply one script to a local lab target
python3 sqlmap.py -r /tmp/lab-request.txt \
  --tamper=space2comment \
  --batch

# Chain two scripts
python3 sqlmap.py -r /tmp/lab-request.txt \
  --tamper=space2comment,between \
  --batch
```

The script names above are illustrative of the bundled collection; confirm exact names with `--list-tampers` in the installed release. Chained scripts run in order, so the combined transformation can be hard to predict. Verify the result with verbose output.

## What tamper scripts change

Common transformations include:

Replacing spaces with comments or other whitespace so a filter that strips spaces does not break the syntax.

Changing case of keywords where a filter matches only one case.

Encoding characters in hexadecimal, URL encoding, or double URL encoding.

Inserting inline comments inside keywords.

Replacing comparison operators with equivalent constructs such as `BETWEEN` or `GREATEST`.

Appending or removing null bytes where a parser treats them specially.

Each transformation assumes something about how the target processes input. A script that helps one application can break another, which is why blind application of many scripts is bad practice.

## Vulnerable and corrected code with a filter

A local lab application might try to block spaces:

```python
# VULNERABLE educational example - local lab only
def get_item(request):
    value = request.args.get('id', '1')
    value = value.replace(' ', '')
    cur.execute("SELECT name FROM items WHERE id = " + value)
    return str(cur.fetchone())
```

Filtering spaces does not prevent injection because SQL accepts comments as separators. A tamper script that replaces spaces with comments can restore the payload syntax.

Corrected version:

```python
# CORRECTED version
def get_item(request):
    value = request.args.get('id', '1')
    if not value.isdigit():
        return 'invalid', 400
    cur.execute("SELECT name FROM items WHERE id = ?", (value,))
    return str(cur.fetchone())
```

The parameter placeholder makes the filter irrelevant: no transformation of the input can change the query structure. This is the key lesson: tamper scripts demonstrate that filters are unreliable, not that filters are strong.

## When tampering is needed

Typical signals:

SQLMap reports that the parameter is not injectable but manual probing with a simple payload through a proxy shows an error that suggests a filter.

The application removes or encodes specific characters, visible in the request history.

A web application firewall in the lab returns a block page for obvious payloads.

The application applies double URL decoding, so a standard payload arrives altered.

In each case, use a proxy to compare the payload sent by SQLMap with the value that reaches the application logic where observable.

## When tampering is harmful

Applying a tamper script unnecessarily can break a working payload and create a false negative. Chaining scripts can produce syntax the DBMS rejects. A script designed for one DBMS may use functions or comment styles another does not support. Always start without tampering, then add one script at a time and verify.

## Writing a custom tamper script

Bundled scripts are Python files with a documented interface that receives a payload and returns a modified payload. The project's source repository is the authoritative example source. In a lab, a learner can copy a simple bundled script, change one transformation, and confirm the effect with `-v 3` and a proxy capture.

Custom scripts are executable code loaded by SQLMap. Use only scripts you wrote or obtained from the official repository. Review third-party scripts before running them.

## False positives and negatives

A tamper script can create a false positive if the transformed payload changes the application's behaviour for reasons unrelated to SQL, such as triggering a different route. A false negative is more common: the wrong script produces malformed SQL and the tool concludes the parameter is not injectable.

Verification steps: run with `-v 3` to see the final payload, capture the request through a proxy, replay it manually, and confirm the transformation is what you intended.

## Detection and defence

Server logs show encoded and comment-heavy variants of SQL keywords. A defender can alert on these patterns, but the lesson of tamper scripts is precisely that filters and signature blocking are bypassable. Parameterised queries remove the vulnerability regardless of how the input is encoded.

## Summary

Tamper scripts transform payloads to survive input processing between SQLMap and the database. List them with `--list-tampers`, apply one at a time, verify with verbose output and a proxy, and remember that they do not fix or create the underlying vulnerability. Parameterisation makes encoding tricks irrelevant.

## Where tampering fits in the pipeline

The tamper layer sits after payload generation and before the HTTP request is sent. It receives a payload string and returns a modified string. Everything downstream, including the comparator, sees the transformed payload. This position is important: a tamper script can change what the application receives, but it cannot change what SQLMap expects to observe. If the transformation breaks the payload's logic, detection fails.

The official collection can be listed with `--list-tampers`. Scripts are Python files in the tamper directory of the official repository. They are loaded by name with `--tamper`, and several can be chained. The order is the order given, so transformations compose and can interact unexpectedly.

## A methodical approach to choosing a script

Do not choose tamper scripts at random. Follow this sequence:

First, confirm detection fails without tampering on a page known to be vulnerable. If it succeeds, no script is needed.

Second, capture a generated payload with verbosity 3 and replay it manually through a proxy. Observe what the application or an intermediary does to it. A removed space, an uppercased keyword, or a blocked function name each points to a specific transformation.

Third, select one script that addresses the observed change. Apply it and verify the final payload with verbosity 3.

Fourth, rerun detection. If it still fails, add a second script only if the new evidence justifies it.

This discipline prevents the common bad habit of chaining five scripts and hoping one works.

## Examples of transformations and their intent

A space-to-comment script replaces spaces with SQL comments, which helps when a filter strips spaces. A case-changing script helps when a filter matches only one case. An encoding script converts characters to their encoded forms so a decoder in the application reconstructs the original payload. A keyword-replacement script substitutes an equivalent construct, such as a comparison form, for a blocked keyword.

Each script assumes a specific transformation in the target. The same script on a different application can break a working payload. Always verify the final text.

## Custom scripts in a lab

A learner can copy a simple bundled script and modify one transformation. The interface is small: a function takes a payload and returns a modified payload, with an optional dependencies list. After editing, run `--list-tampers` to confirm the script is discovered, then test with verbosity 3 against the local application.

Only write scripts yourself or use ones from the official repository. A tamper script is executable Python loaded into the SQLMap process and can read local files or send arbitrary requests. Treat third-party scripts as untrusted code.

## Interaction with DBMS and fingerprinting

A script may use syntax specific to one DBMS. If fingerprinting failed and a wrong database was assumed, the transformation may produce invalid SQL. Verify the database locally and force a correct `--dbms` before blaming the script.

## False results and verification

A false positive can occur if the transformation changes the request path or triggers a different application branch rather than a database behaviour. A false negative is more common: the wrong script produces malformed SQL and the comparator sees no difference.

Verification checklist: view the final payload at verbosity 3, capture the request through a proxy, replay it manually, confirm the expected transformation, and confirm a database-computed result appears when detection succeeds.

## Defensive lesson

The entire existence of tamper scripts demonstrates that character filtering and signature blocking are unreliable. An equivalent payload can usually be expressed in another way. The durable fix in the application is parameterisation, which makes transformation irrelevant because input never becomes syntax. See [[Remediation-SQLMap]].

## Cleanup and ethics

Use scripts only on local authorised targets. Do not distribute custom scripts that target third-party protection devices. Delete custom scripts and traffic logs at cleanup if they contain lab-specific values.

## A closer look at a lab filter

To understand why tampering is ever needed, build a local application with a simple filter that removes spaces from the parameter before concatenating it into SQL. First, demonstrate that a normal UNION payload fails because the missing spaces break the syntax. Then replay the same payload with the spaces replaced by SQL comments and observe that the injection succeeds.

The lesson is not that the filter was clever. It is that a finite transformation on input cannot reliably prevent a grammar-level attack. SQL has many ways to separate tokens, and encoding layers add more. This experiment is the practical proof of why parameterisation is the only complete fix.

## Choosing between encoding and substitution scripts

An encoding script changes how characters are represented, which helps when the application decodes input in a predictable way. A substitution script replaces one construct with an equivalent one, which helps when a specific keyword or operator is blocked. Choosing the right kind requires knowing what happens to the payload. A proxy capture or a server-side log on the lab machine reveals whether a keyword was removed, a space was stripped, or characters were transformed.

Do not apply several scripts at once on the theory that more obfuscation is better. Each transformation can break the syntax the database needs. Verify the final payload with verbosity 3 after every change.

## Built-in scripts as teaching material

The bundled tamper directory is a useful reading exercise. Each script is short and shows one transformation. Read three or four of them to understand the interface: a function receives a payload, may declare payload dependencies, and returns a modified payload. This demystifies the mechanism and makes a custom script less intimidating.

## Custom scripts and safety

A custom script is executable code loaded by SQLMap. Write it yourself, keep it in a local directory, and review it before running. Do not download scripts from untrusted sources. In a lab, a custom script that appends a harmless marker to each payload is a good first experiment because the effect is easy to see in the traffic log.

## Verification and comparison

When a script enables detection, compare the run with and without it. Record both commands and both results. Confirm by manual replay that the transformed payload reaches the application as intended and that the response contains a database-computed value. A script that produces a finding without such evidence has changed the request in a way that deserves investigation.

## When to stop

If two or three carefully chosen scripts do not help, the problem is probably elsewhere: wrong DBMS, wrong prefix or suffix, failed authentication, or a technique that cannot work on this page. Continuing to chain scripts wastes time and obscures the real cause. Return to the diagnostic order in [[Troubleshooting-SQLMap]].

## Final lab checklist

Confirm detection fails without a script, identify the transformation applied to the payload, choose one script that addresses it, verify the final payload at verbosity 3, and replay it manually. Repeat the comparison with and without the script and record both commands. Stop after two or three attempts if nothing works and return to the general diagnostic order. Use only official or self-written scripts and delete any custom script from shared directories at cleanup.

## Verification mindset for SQLMap work

Every SQLMap exercise should end with a short, explicit verification record. The first element is a positive control: a deliberately vulnerable local page that must produce the expected result with the chosen settings. If the positive control fails, the configuration is broken and every other result from that run is unreliable. The second element is a negative control: a harmless page with dynamic content that should produce no finding. If it does, the comparator markers are unsuitable for the application. The third element is a manual replay of the exact payload through a proxy, confirming that the observed signal follows the logical condition and is not produced by randomness, reflection, caching, or rate limiting.

The fourth element is session hygiene. After any change to the application, rerun with a fresh session so stored answers cannot mask the new state. The fifth is an honest coverage statement naming the parameters, places, techniques, and endpoints that were actually tested, together with those that were not. A clean result supported by these five elements is meaningful; a clean result without them is only an absence of output.

This discipline applies whether the note you are reading is about a technique family, a command option, or a troubleshooting procedure. The tool automates a pipeline of inferences, and each inference can fail silently. Verification is how a tester converts the tool's output into a claim that another person can check. Record the command, the payload, the response, the manual replay, and the conclusion, and keep the evidence in a protected local directory until the lab is cleaned up.
## Recording assumptions in the lab notebook

A SQLMap run depends on assumptions that are easy to forget: which DBMS is in use, which identity is active, which request file was captured, which settings were chosen, and which session state was present. Write these down before the run rather than reconstructing them afterwards. When a result is surprising, the notebook lets you identify which assumption changed. This is especially important in a lab where several applications or databases may be running at once and where a snapshot restore can quietly return the target to an earlier state.

A short table with columns for the command, the target, the identity, the settings, the outcome, and the verification step is enough. Keep it with the redacted evidence bundle so a reader sees the claim and the conditions under which it was made. This habit is useful far beyond SQLMap and is one of the clearest differences between structured testing and simply running tools.
## References

- [SQLMap Usage Wiki](https://github.com/sqlmapproject/sqlmap/wiki/Usage) â€” SQLMap developers, revised 2026. Accessed 2026-11-25.
- [SQLMap Source Repository Tamper Directory](https://github.com/sqlmapproject/sqlmap/tree/master/tamper) â€” SQLMap developers, current. Accessed 2026-11-25.
- [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html) â€” OWASP, current. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide: SQL Injection](https://owasp.org/www-project-web-security-testing-guide/) â€” OWASP, current. Accessed 2026-11-25.
- [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html) â€” OWASP, current. Accessed 2026-11-25.
