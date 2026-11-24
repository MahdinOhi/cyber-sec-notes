---
title: Boolean-Based Blind SQL Injection
aliases:
  - Boolean Blind SQLi
  - Boolean-Based-Blind
tags:
  - web-security
  - sql-injection
  - sqlmap
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Boolean-Based Blind SQL Injection

> [!info]+ Key idea
>
> Boolean-based blind injection extracts data by asking the database a sequence of true or false questions and reading a difference somewhere in the application's response. Each request yields roughly one bit, so extraction is reliable but slow.

## What "blind" means

In an in-band injection such as UNION, the query results appear directly in the page. In a blind injection, the application does not display query results and may not display database errors. The attacker can still influence the query, but the only observable output is a difference in behaviour: a page exists or does not, a row appears or does not, text changes or stays the same.

Boolean-based blind exploitation turns that single difference into a data channel. The attacker appends a condition to the original query. If the condition is true, the application behaves one way; if false, it behaves another. By choosing conditions about the data, the attacker can learn the data one bit at a time.

> [!warning]+ Authorized use only
>
> All examples here target a local intentionally vulnerable application with dummy data. Never use blind extraction against a public or third-party system. The many requests can disrupt a small application, so snapshot the lab VM first.

## The information-theoretic cost

Suppose the attacker wants to learn a character from a set of `k` possible values. A yes or no question provides at most one bit of information. With binary search, each question halves the remaining set, so the number of questions needed is at least `log2(k)`. For a printable ASCII set of about 95 characters, that is approximately seven questions per character. For a binary value it is one question.

To learn a string of `n` characters from that set, the expected number of requests is roughly `n Ã— log2(k)` plus overhead for determining the length. A 20-character value therefore costs around 140 requests. This explains why blind extraction is slow even when it works perfectly.

SQLMap automates this by generating the questions and interpreting the answers. `--charset` restricts the character set, which reduces `k` and therefore the number of requests when the value is known to be numeric or hexadecimal.

## How the condition is built

Assume a vulnerable query of the form:

```text
SELECT name FROM users WHERE id = <input>
```

If the application returns a row for an existing ID and nothing otherwise, the attacker can ask:

```text
1 AND SUBSTRING((SELECT database()),1,1) = 'a'
```

If the first character of the database name is `a`, the predicate is true and the row is returned; otherwise no row appears. Repeating with different characters and positions reconstructs the value. A more efficient form asks a range question such as `ASCII(SUBSTRING(...,1,1)) > 110`, splitting the search space in half.

The exact functions differ by DBMS: MySQL uses `SUBSTRING` and `ASCII`, PostgreSQL uses `SUBSTR` and `ASCII`, and SQL Server uses `SUBSTRING` and `UNICODE`. SQLMap selects the appropriate dialect after fingerprinting.

## Observable signals

The signal must be stable. Common choices:

Presence or absence of a row in a page that lists results.

A specific string that appears only when a row exists, configured with `--string`.

A string that appears only when no row exists, configured with `--not-string`.

An HTTP status code, configured with `--code`.

A title or textual section, configured with `--titles` or `--text-only`.

If the page contains a rotating token, a random greeting, or a timestamp, the baseline changes on every request and the comparator can be misled. Explicit markers are the remedy.

```bash
python3 sqlmap.py -r /tmp/lab-request.txt \
  --technique=B \
  --string='User found' \
  --not-string='No such user' \
  --batch
```

The strings are illustrative of the type of marker required; use text that actually appears in the lab application.

## Vulnerable and corrected code

A local lab application that produces a boolean-blind condition typically looks like this:

```python
# VULNERABLE educational example - local lab only
from flask import Flask, request
import sqlite3

app = Flask(__name__)

@app.route('/check')
def check():
    uid = request.args.get('id', '1')
    db = sqlite3.connect('lab.db')
    cur = db.cursor()
    cur.execute("SELECT name FROM users WHERE id = " + uid)
    row = cur.fetchone()
    return 'User found: ' + row[0] if row else 'No such user'
```

The response differs depending on whether the query returns a row, which is exactly the signal blind injection needs.

Corrected version:

```python
# CORRECTED version with parameter binding
@app.route('/check')
def check():
    uid = request.args.get('id', '1')
    if not uid.isdigit():
        return 'No such user'
    db = sqlite3.connect('lab.db')
    cur = db.cursor()
    cur.execute("SELECT name FROM users WHERE id = ?", (uid,))
    row = cur.fetchone()
    return 'User found: ' + row[0] if row else 'No such user'
```

The response behaviour is unchanged for legitimate input, but the appended condition is now bound as a value inside the predicate. It cannot change the query structure, so the boolean channel disappears.

## Running SQLMap with boolean technique

```bash
# Boolean-only extraction against the local lab app
python3 sqlmap.py -u 'http://127.0.0.1/check?id=1' \
  --technique=B \
  --string='User found' \
  --not-string='No such user' \
  --current-db \
  --batch
```

Explanation:

- `--technique=B` restricts testing to boolean-based blind.
- The string options tell the comparator how to interpret responses.
- `--current-db` asks for the database name after injection is confirmed.
- `--batch` accepts defaults; in a teaching run, omit it to see the questions SQLMap asks.

Use `-v 3` to display the payloads. That is the best way to learn the binary search process: the log shows successive range comparisons narrowing toward the character value.

## Performance and optimisation

Because each character costs several requests, blind extraction is the slowest family. Practical controls:

Restrict the extracted range with `--start`, `--stop`, `--first`, and `--last` when only part of a value is needed.

Use `--charset` to shrink the search space for numeric or hexadecimal values.

Use `-o` and a modest `--threads` value if the lab application can handle concurrency.

Avoid extracting entire tables; one value is enough to demonstrate the technique.

Keep the session file so an interrupted run can resume.

## False positives and negatives

False positives occur when the response difference follows something other than the condition: a rotating token, a random element, session expiry, or rate limiting. Test by replaying the same condition twice and checking that the signal is stable.

False negatives occur when the page does not expose a reliable difference, when the comparator markers are wrong, when the payload syntax does not close the original expression, or when `--technique` excludes B. A parameter that returns the same page for every input cannot be exploited with this family; time-based or error-based techniques may still work.

## Verification and remediation

Verify by replaying one payload through a proxy and reading the request and response. Confirm that changing the condition changes the output in the predicted way.

Remediate with parameterised queries, as shown above. Additional defences are least-privilege database accounts and generic error handling, though neither removes the underlying parse-tree problem. After remediation, rerun the identical command with `--flush-session` so stored results do not mask the change.

## Detection in logs

Boolean-blind traffic shows many requests with logically similar conditions: repeated `AND` clauses, comparisons, substring functions, and ASCII calls. The volume is high and the parameter values change systematically. Logging and rate limiting can flag it, but a web application firewall can be bypassed. Fix the code.

## Summary

Boolean-based blind injection converts a two-state response difference into a data channel. Each request yields about one bit, so a character from a set of size `k` needs about `log2(k)` requests. SQLMap automates the questions, but the tester must supply stable true and false markers and verify the signal manually. The fix is parameterisation, which prevents input from changing the query structure.

## A step-by-step extraction example

To see the binary search clearly, imagine extracting the first character of a database name from a local lab application. The condition asks whether the ASCII value of that character is greater than a midpoint.

The tester starts with a range such as 32 to 126. The first question is whether the value is greater than 79. If the page behaves as true, the range becomes 80 to 126; otherwise it becomes 32 to 79. Each question halves the range. After about seven questions the range contains one value, which is the character.

The condition is embedded in a payload such as:

```text
1 AND ASCII(SUBSTRING((SELECT database()),1,1)) > 79
```

The application's response tells the tester which half of the range to keep. Repeating with the second character recovers the next value, and so on. The number of requests is approximately the number of characters times log base two of the character set size, plus requests to determine the length.

SQLMap performs exactly this process but chooses functions appropriate to the detected DBMS and handles the response comparison automatically. Verbosity 3 shows the successive conditions, which makes the binary search visible.

## Determining length first

Before extracting characters, the tester must know how many there are. A typical approach asks a sequence of conditions such as `LENGTH((SELECT database())) > n`, doubling n until the answer flips, then binary searching the boundary. This costs additional requests but prevents wasting effort extracting beyond the end of the value.

SQLMap does this automatically. `--start`, `--stop`, `--first`, and `--last` let the tester restrict the range when only part of a value is needed, which is a large saving on long values.

## Why the application must return a stable difference

The boolean channel exists only if true and false conditions produce different, stable responses. Four patterns work well: a row appears or does not, a status code differs, a distinctive string appears, or a title changes. Four patterns fail: rotating tokens, random content, personalised greetings, and rate-limit responses.

When a page is dynamic, explicit markers rescue the test. `--string` names text seen when true; `--not-string` names text seen when false. If no such text exists, the technique is unsuitable and time-based or error-based methods should be tried instead.

## DBMS-specific function choices

The substring and ASCII functions differ across databases. MySQL and SQLite commonly use `SUBSTRING` and `ASCII`. PostgreSQL uses `SUBSTR` and `ASCII`. SQL Server uses `SUBSTRING` and `UNICODE`. Oracle uses `SUBSTR` and `ASCII`. Getting these wrong produces errors or constant responses, which the comparator interprets as failure.

This is why [[DBMS-Fingerprinting]] precedes extraction in the pipeline. If fingerprinting fails, verify the database locally and force `--dbms`. The character set option `--charset` can also help: a hexadecimal-only value needs a set of sixteen characters, so four questions per character instead of seven.

## Alternatives that reduce cost

Boolean blind extraction is reliable but slow. If the local application displays query results, UNION will retrieve the same value in one request. If it displays database errors, error-based extraction will do the same. Choose the cheapest channel that works; use boolean only when the others are unavailable.

Out-of-band extraction via a controlled DNS domain is another option when the database can make external requests. In a lab this can be simulated with a local resolver, but it adds setup complexity.

## Vulnerable and corrected code revisited

The reason boolean conditions work is visible in the application code:

```python
# VULNERABLE educational example - local lab only
cur.execute("SELECT name FROM users WHERE id = " + user_id)
row = cur.fetchone()
return 'User found' if row else 'No such user'
```

The appended condition changes which rows the query returns, which changes the returned string.

```python
# CORRECTED version
if not user_id.isdigit():
    return 'No such user'
cur.execute("SELECT name FROM users WHERE id = ?", (user_id,))
row = cur.fetchone()
return 'User found' if row else 'No such user'
```

Now the condition text is bound as a value. Because the column is numeric, a non-numeric value returns no row; it never becomes a logical condition. The two-state channel is gone.

## Verification checklist for a lab report

Record the payload that produced a true response and the one that produced a false response. Replay both through a proxy. Confirm that the difference is stable over several repetitions. Confirm that the extracted value matches what the local database actually contains. Apply the fix, rerun with `--flush-session`, and confirm the channel is gone.

## Comparing boolean and time-based approaches

Both blind families encode one bit per question, but they use different observables. Boolean needs a stable content difference; time needs a stable timing difference. When a page has both, boolean is preferred because it is faster: no deliberate delay is required. When content is constant, time becomes the only option.

A useful lab experiment is to take one vulnerable page and run it with `--technique=B` and then `--technique=T`, comparing request counts and elapsed time for the same value. The boolean run will typically use fewer seconds but a similar number of requests. This comparison makes the trade-off concrete and helps the reader choose techniques in later exercises.

## Length determination in detail

Before character extraction, the length of a value must be estimated. A common approach asks a series of threshold questions, doubling the bound until the answer flips, then narrowing the range. This adds overhead but prevents the far greater cost of searching past the end of a value. SQLMap does this automatically, and verbosity 3 shows the threshold questions as a distinct early phase of a blind run.

`--first` and `--last` can restrict extraction to a substring of a long value, which is useful when only a prefix matters for a lab demonstration.

## Character set choice

The size of the character set determines the number of questions per character. A printable set of roughly ninety-five values needs about seven binary questions. A hexadecimal set of sixteen values needs four. A decimal digit set of ten needs about four. `--charset` lets the tester exploit knowledge about the expected value. A database name is usually alphanumeric, so a smaller set than full printable ASCII is often safe.

## Stability checks before a long run

Send the true and false requests three times each. If either response varies, the channel is unstable and a long extraction will produce errors. Add explicit markers or switch technique. This check takes seconds and can save minutes of failed extraction.

## Cross-checking the result

After extracting a value, verify it against the local database on the lab VM. A mismatch may mean a comparator error, a stale session, or an encoding problem. `--hex` can avoid encoding mistakes when the value contains unusual characters. Record both the extracted value and the verified local value.

## Closing note

Boolean-based blind extraction is a patient technique. Its reliability comes from the fact that each question has a clear two-state answer, provided the page is stable and the markers are chosen well.

## References

- [SQLMap Usage Wiki](https://github.com/sqlmapproject/sqlmap/wiki/Usage) â€” SQLMap developers, revised 2026. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide: Blind SQL Injection](https://owasp.org/www-project-web-security-testing-guide/) â€” OWASP, current. Accessed 2026-11-25.
- [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html) â€” OWASP, current. Accessed 2026-11-25.
- [PortSwigger Web Security Academy: Blind SQL Injection](https://portswigger.net/web-security/sql-injection/blind) â€” PortSwigger, current. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide: SQL Injection](https://owasp.org/www-project-web-security-testing-guide/) â€” OWASP, current. Accessed 2026-11-25.
