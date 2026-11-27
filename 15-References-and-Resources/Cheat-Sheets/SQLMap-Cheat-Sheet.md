---
title: SQLMap Cheat Sheet
module: References and Resources
category: Cheat Sheets
resource_type: cheat-sheet
difficulty: Advanced
status: ACTIVE
last_verified: 2026-11-27
tags: [cheat-sheet, sql-injection, web-security, sqlmap, lab-only]
url: https://github.com/sqlmapproject/sqlmap/wiki/Usage
related_modules: ["07-Web-Security", "08-Penetration-Testing"]
---

# SQLMap Cheat Sheet

> [!info]+ Key idea
>
> SQLMap is an open-source tool that automates the detection and exploitation of SQL injection. It tests parameters and can read database structure. Use it only against a lab or a target with written permission.

## 1. Topic and purpose

SQL injection is a vulnerability where untrusted input becomes part of a database query. An attacker can change the query structure. This can expose data or bypass a login. SQLMap automates the process of finding such input and confirming it.

SQLMap is written in Python and maintained by the sqlmap project. It supports several database systems. It can enumerate databases, tables, and columns. It can also dump rows when authorized. The tool is powerful, so it must be used carefully.

The learning goal is to understand the test, not to extract real data. In a lab, you control the application and the database. You can compare what SQLMap reports with the code you wrote. That comparison builds real understanding.

> [!warning]+ Authorized use only
>
> SQLMap sends crafted requests and may modify data. Never run it on a system you do not own. Use a disposable lab database. Do not point it at production, shared hosting, or third-party sites.

## 2. Prerequisites

- Python 3 and SQLMap installed from the official repository.
- A lab application with a known SQL injection flaw, such as DVWA or a local test page.
- A parameter to test, such as `id` in a query string.
- Understanding of SQL syntax and HTTP requests. See `07-Web-Security/` and `11-Identity-and-Access-Management/`.
- Written permission for any non-lab target.

## 3. How SQLMap works

SQLMap sends a request with a modified parameter. It compares the response with a baseline. Differences can indicate that the input reached the database. SQLMap then uses a series of tests to identify the database type and the injection technique.

```mermaid
flowchart TD
  A["Baseline request"] --> B["Send modified parameter"]
  B --> C{"Response differs"}
  C -->|Yes| D["Confirm injection"]
  C -->|No| E["Try next technique"]
  D --> F["Identify database type"]
  F --> G["Enumerate databases"]
```

The diagram shows the discovery sequence. Confirmation comes before enumeration. Do not skip it. A parameter that changes a response is not always injectable.

## 4. Command and flag summary

| Flag | Syntax | Purpose |
|---|---|---|
| Target URL | `-u URL` | Address with a testable parameter |
| POST data | `--data=STRING` | Body parameters to test |
| Cookie | `--cookie=STRING` | Send a session cookie |
| Test parameter | `-p NAME` | Limit testing to one parameter |
| Batch mode | `--batch` | Accept default answers without prompts |
| List databases | `--dbs` | Enumerate database names |
| Select database | `-D NAME` | Choose a database |
| List tables | `--tables` | Enumerate tables |
| Select table | `-T NAME` | Choose a table |
| List columns | `--columns` | Enumerate columns |
| Dump rows | `--dump` | Read table data |
| Risk level | `--risk=N` | Set test aggressiveness (1 to 3) |
| Test level | `--level=N` | Set test depth (1 to 5) |
| Threads | `--threads=N` | Parallel requests |
| Output directory | `--output-dir=PATH` | Set where results are stored |
| Clear session | `--flush-session` | Discard cached results |
| Verbosity | `-v=N` | Set output detail (0 to 6) |

## 5. Syntax and examples

```bash
# Test one query-string parameter in a local lab.
sqlmap -u "http://lab-app.local/item?id=1" --batch

# Test a POST form parameter with a lab session cookie.
sqlmap -u "http://lab-app.local/login" \
  --data="user=guest&pass=test" \
  --cookie="session=labtoken" -p user --batch

# Enumerate databases, then tables, then dump one lab table.
sqlmap -u "http://lab-app.local/item?id=1" --dbs --batch
sqlmap -u "http://lab-app.local/item?id=1" -D labdb --tables --batch
sqlmap -u "http://lab-app.local/item?id=1" -D labdb -T users --dump --batch
```

```text
Generic form:
sqlmap -u TARGET [--data=BODY] [-p PARAMETER] [--LEVELS] [--batch]
```

Flags and defaults can change between releases. Confirm them with `sqlmap --help` and check the official usage page. Any flag you have not checked is `UNVERIFIED` for your version.

## 6. Parameters explained

The `-u` flag names the target. Quote the URL so the shell does not split it. The `--data` flag supplies POST parameters. The `--cookie` flag sends a session cookie. The `-p` flag restricts testing to one parameter and reduces request volume.

The `--risk` flag controls how intrusive tests are. Level 1 is safest for a lab. Level 3 adds time-based and heavy tests. The `--level` flag controls how many payloads are tried. Level 1 is a quick check. Level 5 is slow and noisy.

The `--batch` flag accepts default answers. Use it in a lab to avoid prompts. Do not use it on a target where a wrong default could change data. The `--threads` flag speeds up requests. Keep it low in a small lab. The `--flush-session` flag discards cached results when you change the application.

## 7. Practical examples in an authorized lab

### Example A: confirm a parameter

1. Start the lab application.
2. Open `http://lab-app.local/item?id=1` in a browser.
3. Note the normal page content.
4. Run the first command in section 5.
5. Read the tool output. It names the parameter and the database type.
6. Check the application log to see the requests.

### Example B: enumerate structure

1. Run the `--dbs` command from section 5.
2. Copy one database name from the output.
3. Run the `--tables` command with that name.
4. Copy one table name.
5. Run `--columns` if you want column names.
6. Record the output in your lab notes.

### Example C: compare with source code

Open the lab source file that builds the query. Find the line that inserts the parameter. Compare it with the injection technique SQLMap reported. This step turns a tool result into understanding.

## 8. Output format and interpretation

SQLMap prints banner information, then test progress, then a final summary. A confirmed result includes the parameter name, the technique, and the database type. Techniques include boolean-based, time-based, error-based, and UNION query injection.

Enumeration output uses simple lists. Database names appear one per line. Tables appear under a database heading. Columns appear under a table heading. Dumped rows appear as a table with column names.

SQLMap stores a session directory under `output/`. It contains request logs and partial results. Delete this directory when the lab ends. It may contain data from the target.

## 9. Common errors

| Error or symptom | Likely cause | Fix |
|---|---|---|
| `all parameters are not injectable` | Parameter is not vulnerable | Try another lab page |
| `connection timed out` | Target down or firewall | Check the lab host |
| `401 Unauthorized` | Missing session cookie | Add `--cookie` |
| `CRITICAL: can't establish connection` | Wrong URL or port | Verify with `curl` |
| Empty table list | Wrong database name | Recheck the `--dbs` output |
| Very slow test | High level or time-based tests | Lower `--level` and `--risk` |
| Repeated stale results | Cached session | Use `--flush-session` |

## 10. Troubleshooting

Start by confirming the target responds. Use `curl -i` on the exact URL. If the page needs a login, log in through a browser and copy the cookie. Add it with `--cookie`. Next, reduce scope with `-p` so SQLMap tests only the intended parameter.

If a parameter seems injectable in the browser but not in SQLMap, check redirects. SQLMap may follow a redirect to a different page. Use `--follow-redirects` only when you understand the flow. If tests are too slow, reduce level and risk. Time-based tests wait for database delays and can take minutes.

## 11. Security considerations

- Use a disposable lab database with synthetic rows only.
- Keep `--risk` at 1 until you have permission to do more.
- Do not dump real user data. Even in a lab, synthetic records are safer.
- Delete the SQLMap output directory after the exercise.
- Record the command line in your notes. It is evidence of scope.
- Never automate SQLMap against a target you do not control.

## 12. Limitations

SQLMap only tests parameters you give it. It does not crawl a whole site by itself. It cannot exploit every database configuration. A patched application or a prepared statement will stop it. Results can be wrong when a catch-all page is returned. Confirmation by hand is still required. The tool also generates heavy traffic, so it is not suitable for fragile systems.

Time-based injection is the slowest technique. It waits for the database to delay its reply. A lab run with `--risk=3` can take several minutes even for one parameter. Use a small lab table and keep thread counts modest. If you compare two applications, use the same level and risk on both. Otherwise the results are not comparable.

## 13. A repeatable learning workflow

1. Write the lab scope and target URL.
2. Confirm the page loads with `curl`.
3. Run a low-level test on one parameter.
4. If confirmed, enumerate the database names.
5. Enumerate one table and its columns.
6. Compare the result with the application source.
7. Write a short report with the command and the finding.
8. Delete the session output and restore the lab snapshot.

## 14. Key terms

SQL injection is a flaw where input changes a query. A parameter is a named value in a request. Enumeration means listing databases, tables, and columns. A payload is a crafted input used in a test. A session is stored tool state. A boolean-based test changes a condition and observes the result.

A time-based test relies on a database delay. A UNION query test combines results from another query. A stored procedure is a named routine inside a database. A prepared statement separates code from data and prevents injection. Use these terms when you write a lab finding.

## 15. Study questions

Question: Why confirm injection before enumerating data? Answer: Confirmation shows that input reaches the database. Without it, any table list may be an accident or a false result. Confirm first, then enumerate.

Question: What is the difference between `--risk` and `--level`? Answer: Risk controls how aggressive and intrusive the tests are. Level controls how many tests and payloads are used. Increase level for depth. Increase risk only with permission.

Question: Why quote the URL in a command? Answer: Shells treat characters such as `?` and `&` specially. Quoting keeps the whole URL as one argument. Without quotes, the shell may cut the URL into pieces.

Question: What does `--batch` change? Answer: It accepts default answers so the tool does not stop for input. This is convenient in a lab. It is dangerous on a target where a wrong default could change data.

Question: How do prepared statements stop SQL injection? Answer: They send SQL code and user data separately. The database treats the data as a value, not as code. The query structure cannot be changed by input. Read the prevention cheat sheet linked below.

## 16. Summary

SQLMap automates a process that you should first learn by hand. Send an input, observe a change, and form a hypothesis. The tool then scales that process across many payloads. Keep the scope to one parameter, start at low risk, and confirm the result against the application code. Enumeration is useful only after injection is confirmed. Every command in this cheat sheet belongs in a lab you own. Treat the output as a learning record and delete it when the exercise ends.

## 18. Common mistakes and how to avoid them

A learner often reads a cheat sheet too quickly. The SQLMap topic rewards slow reading. Write down what each command does before you run it. Predict the result. Then compare your prediction with the real result. That habit turns a list of steps into understanding.

- Mistake 1. Running commands without knowing the target. Write the lab scope first.
- Mistake 2. Copying a flag without reading its meaning. Look up every flag once.
- Mistake 3. Trusting tool output as proof. Verify a result with a second method.
- Mistake 4. Using real data in a practice exercise. Use synthetic values only.
- Mistake 5. Skipping the error section. Read the error before you change settings.
- Mistake 6. Forgetting to clean up. Remove lab files, containers, and sessions.
- Mistake 7. Ignoring version differences. Check the installed version before you script.
- Mistake 8. Treating the tool as the goal. The goal is to understand the underlying idea.

Each mistake has a simple fix. Slow down. Write notes. Use a lab you control. These habits apply to SQLMap and to every other tool in this vault.

## 19. Verifying your work in a lab

Use this checklist when you practise SQLMap. It keeps the exercise safe and repeatable.

1. Confirm the lab is isolated from production networks.
2. Write the scope in plain text and keep it beside you.
3. Check the tool version and record it.
4. Create synthetic input before you run a command.
5. Run the smallest useful example first.
6. Read the output line by line and explain each field.
7. Change one setting and observe the difference.
8. Force one error and read the message.
9. Record the command, the output, and your conclusion.
10. Delete temporary files and restore the lab to its starting state.

The tenth step matters as much as the first. A clean lab gives the same result next time. If you skip cleanup, a later exercise may fail for reasons you cannot see. Keep a short journal with a date, a command, and one sentence of interpretation.

## 20. Where this fits in the wider course

The SQLMap material connects to several other parts of the vault. The theory lives in `04-Cryptography/`, `07-Web-Security/`, or `11-Identity-and-Access-Management/` depending on the subject. The practical side connects to `08-Penetration-Testing/`, `09-Digital-Forensics/`, and `14-Practical-Labs-and-CTFs/`. Read the related note when a term in this cheat sheet is unclear. A cheat sheet is a quick reminder. It is not a full explanation.

Standards and reference material live in `15-References-and-Resources/Documentation/`. Use those notes when you need the exact wording of a specification. Use this cheat sheet when you need the command syntax at hand. Keeping the two roles separate makes both more useful.

## 21. Quick reference checklist

| Check | What to look for |
|---|---|
| Scope | Only lab targets are listed |
| Version | Tool version is recorded |
| Input | Synthetic data is used |
| Syntax | Flags match the installed version |
| Output | Every field is understood |
| Error | One failure case was tested |
| Cleanup | Files and sessions are removed |

Print this table or copy it into your lab journal. Tick each row before you finish a session. A missed row is usually the cause of a confusing result later.

## 22. Self-test questions

Question: What is the first thing to check before running a tool? Answer: Confirm the target is inside your lab scope.

Question: Why record the tool version? Answer: Flags and defaults change. A command from a guide may not match your installation.

Question: Why use synthetic data? Answer: It avoids exposing real credentials or personal information.

Question: What should you do with an unfamiliar flag? Answer: Read the help output and write down its meaning before using it.

Question: Why test a failure case? Answer: Error messages teach the limits of the tool and help you troubleshoot later.

Question: What makes a cheat sheet useful? Answer: It is short enough to scan and accurate enough to trust. Both come from verification.


## References

- [SQLMap Usage Wiki](https://github.com/sqlmapproject/sqlmap/wiki/Usage) — sqlmap project. Accessed 2026-11-27.
- [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.

Related vault paths: `07-Web-Security/`, `08-Penetration-Testing/`, `15-References-and-Resources/Cheat-Sheets/SQL-Injection-Prevention-Cheat-Sheet.md`.
