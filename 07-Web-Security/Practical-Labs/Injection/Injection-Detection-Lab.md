---
title: Injection Detection Lab
aliases:
  - Local Injection Detection Lab
tags:
  - web-security
  - practical-lab
  - detection
type: lab
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Injection Detection Lab

> [!info]+ Key idea
>
> Detection turns suspicious input, errors, and behavior into signals a team can act on. In this lab you generate harmless injection-like requests against a local app and build simple detectors from logs and response patterns. You learn that detection complements, never replaces, secure coding.

## Title

Injection Detection Lab. Local generation and detection of injection signals with dummy data.

## Objective

You will run a local app that logs requests and their query strings. You will send harmless test inputs that resemble SQL, command, and template injection. You will write a small Python detector that flags likely probes from the log. You will measure false positives with normal traffic. You will not scan or probe any system you do not own.

## Difficulty

Intermediate to advanced. Python and basic regular expressions are helpful.

## Learning Outcomes

After finishing this lab, you can:

1. Generate harmless injection-like requests on loopback.
2. Write a simple rule that detects common probe patterns.
3. Explain false positives and false negatives in a detection rule.
4. Combine input signals with error and behavioral signals.
5. Write a short detection note with scope, evidence, and limits.
6. State why detection does not replace parameterized queries and safe APIs.

## Prerequisites

- Python 3.11 or newer.
- Flask 3.x in a virtual environment.
- `curl` 8 or newer.
- Completion of at least one injection lab in this chapter is helpful.

## Required Tools

| Tool | Purpose |
|---|---|
| Python 3.11+ | Runs the app and the detector script. |
| Flask 3.x | Provides local routes and request logging. |
| `curl` | Generates harmless test requests. |
| Text editor | Edits rules and the detection note. |

## Software Versions

Use Python 3.11, Flask 3.x, and `curl` 8.x.

```bash
python --version
python -c "import flask; print(flask.__version__)"
curl --version
```

These commands print versions. Detection results depend on the exact tool versions and rules, so record them.

## Lab Architecture

A local app writes each request path and query string to a log. A detector reads the log and applies rules. Normal and suspicious traffic both appear, so you can measure false positives.

```mermaid
flowchart LR
  G["curl generator with dummy inputs"] --> A["Local Flask app 127.0.0.1 8105"]
  A --> L["Local request log"]
  L --> D["Python rule detector"]
  D --> R["Alerts and false positive list"]
  R --> N["Short detection note"]
```

The generator, app, detector, and note form a complete loop. Every component runs on the same machine with dummy data.

## Environment Setup

```python
# detect_app.py - local app on 127.0.0.1:8105.
from flask import Flask, request
from datetime import datetime, timezone

app = Flask(__name__)
LOG = "requests.log"

@app.before_request
def log_request():
    stamp = datetime.now(timezone.utc).isoformat()
    with open(LOG, "a", encoding="utf-8") as fh:
        fh.write(stamp + " " + request.full_path + "\n")

@app.route("/search")
def search():
    term = request.args.get("q", "")
    # Safe behavior: text is echoed as text, never executed.
    return {"echo": term}

@app.route("/echo")
def echo():
    return request.args.get("text", "")

app.run(host="127.0.0.1", port=8105)
```

The app logs the full request path before handling it. The routes echo input as text, so the requests are harmless. The log file is the detection data source.

```bash
python detect_app.py
```

Start the app in one terminal.

## Safety Requirements

> [!warning]+ Authorized use only
>
> Generate requests only to `127.0.0.1:8105`. Do not run a scanner against a public host or a network you do not own. Do not write detection rules that collect personal data.

- Use dummy terms such as `dummy` and harmless marker strings.
- Do not include real credentials or customer data in the log.
- Keep the app bound to loopback.
- Delete the log and notes after the lab if they contain no needed evidence.

## Step-by-Step Procedure

1. Start the app.
2. Send ten normal requests with plain dummy terms.
3. Send five harmless requests containing marker patterns such as `OR 1=1`, a shell separator, and a template expression.
4. Read the log file and confirm every request was recorded.
5. Run the detector script and read its alerts.
6. Count false positives from the normal traffic.
7. Tighten one rule and rerun. Record how the counts changed.
8. Write a short detection note describing the rule, its evidence, and its limits.
9. Stop the app and delete the log.

## Commands and Code

```bash
curl "http://127.0.0.1:8105/search?q=dummy"
curl "http://127.0.0.1:8105/echo?text=hello"
```

These are normal requests. Run them several times with different dummy words to build a baseline.

```bash
curl --get --data-urlencode "q=dummy OR 1=1" http://127.0.0.1:8105/search
curl --get --data-urlencode "text=dummy; echo second" http://127.0.0.1:8105/echo
curl --get --data-urlencode "q={{ 7 * 6 }}" http://127.0.0.1:8105/search
```

These requests contain patterns that resemble injection probes. The app echoes them as text, so nothing executes. The detector should flag them.

```python
# detector.py - reads requests.log and flags likely probes.
import re

RULES = {
    "sql_tautology": re.compile(r"OR\s+1\s*=\s*1", re.IGNORECASE),
    "shell_separator": re.compile(r"[;|&]"),
    "template_expression": re.compile(r"\{\{.*?\}\}"),
}

def detect(path: str) -> list[str]:
    return [name for name, pattern in RULES.items()
            if pattern.search(path)]

with open("requests.log", encoding="utf-8") as fh:
    for line in fh:
        hits = detect(line)
        if hits:
            print("ALERT", hits, line.strip())
```

This script defines three simple rules and prints a line for each match. `re.IGNORECASE` catches case variations. The shell rule is broad, so it will produce false positives on ordinary text that contains a semicolon.

```python
# Tighter shell rule: separator followed by a command-like word.
RULES["shell_separator"] = re.compile(
    r"[;|&]\s*(?:echo|cat|ls|dir|whoami)\b", re.IGNORECASE
)
```

This version reduces false positives by requiring a command word after the separator. It also increases false negatives because a real attacker may use another command. Record both effects in your note.

```python
# Combine signals: a probe plus a server error is stronger evidence.
# In a real system, join the request log with application error logs
# on a timestamp and a request identifier.
signals = {"probe_pattern": True, "error_5xx": False, "new_child_process": False}
score = sum(signals.values())
print("risk score:", score)
```

This fragment shows the idea of signal combination. It is not a complete detector. A single pattern is weak evidence. Several independent signals are stronger.

## Expected Output

Illustrative, not captured evidence.

```text
ALERT ['sql_tautology'] 2026-11-26T... /search?q=dummy+OR+1%3D1
ALERT ['shell_separator'] 2026-11-26T... /echo?text=dummy%3B+echo+second
ALERT ['template_expression'] 2026-11-26T... /search?q=%7B%7B+7+*+6+%7D%7D
```

URL encoding changes the raw text, so some rules may miss encoded probes. Decode parameters before matching in a production detector. Record whether your rule matched the encoded or decoded form.

## Technical Explanation

Detection has three common signal types.

Input signals look for characters and phrases associated with probes: quotes, comment markers, tautologies, shell separators, and template braces. They are cheap but noisy. A plain text field may legitimately contain a semicolon or a pair of braces.

Error signals look for database errors, template errors, or stack traces that appear after a suspicious request. They are stronger but depend on application logging. A well-configured application returns a generic error to users while logging detail internally.

Behavioral signals look for outcomes such as an unexpected child process, an outbound request to a new host, or a response that differs from the baseline. These require more instrumentation but produce fewer false positives.

A rule that matches too much creates alert fatigue. A rule that matches too little misses real attacks. Tuning is a normal part of detection engineering. Measure both false positives and false negatives against a labeled local dataset, as this lab does.

Detection does not fix the vulnerability. A parameterized query or a safe argument API removes the root cause. Detection helps you notice attempts, verify that fixes hold, and respond quickly. See [[OWASP-WSTG]] for testing methodology and [[A05-2025-Injection]] for category context.

### Extended Detection Engineering

A detection rule has three qualities: precision, recall, and cost. Precision is the share of alerts that are real. Recall is the share of real events that produce an alert. Cost is the analyst time and compute required. A rule with high recall and low precision floods the queue. A rule with high precision and low recall misses most attacks. Tuning adjusts the balance with local data.

Start with a labeled dataset. In this lab, the normal and probe requests form the labels. Run each candidate rule against the set and count true positives, false positives, and false negatives. Write the counts in your notes. Change one rule and recompute the counts. This is the same workflow used in production detection engineering, just on a smaller dataset.

Normalization improves precision. Decode URL encoding, lowercase where appropriate, and strip whitespace before matching. Keep the raw value for evidence. A rule that only matches encoded text will miss a payload sent in a different encoding.

### Signal Combination

A single pattern is weak. Combine signals to raise confidence. A probe pattern plus a 5xx response from the same request is stronger. A probe pattern plus a new outbound connection from the application process is stronger still. Correlate on a request identifier so the signals belong to the same event.

Weighted scoring is a simple model. Assign a score to each signal and alert above a threshold. Keep the weights documented so an analyst can explain an alert. Avoid complex models until you have enough labeled data to train and validate them.

### Privacy and Retention

Logs may contain personal data. Collect the minimum needed for detection. Mask values that are known to be secrets. Define a retention period and delete older logs. Restrict access to the detection pipeline. These controls are part of a responsible detection program, not optional extras.

### Self-Check Questions

1. What is a false positive? An alert on a normal event.
2. What is a false negative? A real event that produced no alert.
3. Why normalize input before matching? Encoding variations otherwise evade rules.
4. Why combine signals? A single pattern is weak evidence.
5. Why define retention? Logs may contain personal data.

### Extending the Lab

Add ten more normal requests that contain a semicolon in ordinary text. Measure how the broad rule reacts and how the tightened rule reacts. Add a probe that uses uppercase keywords and confirm case-insensitive matching. Write the new counts in your detection note. This turns the lab into a small tuning exercise with measurable results.

## Security Analysis

- Threat model: an attacker sends crafted input to find an injection flaw.
- Detection goal: raise a signal early enough to respond.
- Root cause of missed detection: encoding, case variation, and legitimate inputs that resemble attacks.
- Impact of false positives: wasted analyst time and missed real alerts.
- Impact of false negatives: an attack proceeds unnoticed.
- Mitigation: normalize input, combine signals, tune rules with local data, and keep detection separate from enforcement.

Privacy matters. Logs may contain personal data. Minimize what you collect, restrict access, and set retention limits. This lab uses dummy values only.

### Further Practice

Add ten normal requests that contain ordinary punctuation. Recompute precision and recall for each rule. Add a probe using uppercase keywords and confirm case-insensitive matching. Add a probe with double URL encoding and observe whether your rule misses it. Write the new counts in your detection note. A rule that degrades under encoding needs normalization before matching.

### Writing the Detection Note

A useful note has five parts. State the scope, meaning which application and which routes. State the signal, meaning the exact pattern or behavior. State the evidence, meaning the local requests and log lines. State the limits, meaning what the rule misses and what it flags incorrectly. State the owner and review date. A rule without an owner is forgotten, and a rule without limits is trusted too much.

### From Lab to Production

In production, join request logs with application errors and process telemetry. Keep the detection pipeline separate from the application so a compromise cannot erase the evidence. Restrict access to detection data. Test the rule against a labeled dataset before enabling alerts. Re-test after any framework or endpoint change because request shapes change with deployments.

### Self-Check

Define precision and recall. Explain normalization. Explain why signals are combined. State a privacy control for logs. State why detection does not replace parameters. Keep the answers with your rule and counts.

### Final Review

State the detection loop in one paragraph. Requests become logs. Rules turn logs into alerts. Alerts become a note with scope, evidence, and limits. Tuning uses labeled local traffic to measure precision and recall. The loop improves with evidence and degrades when rules are copied without testing. Keep the lab dataset and the counts you measured. They are the baseline for the next tuning cycle and the proof that detection is an engineering task, not a single regex. Record the date and the tool versions with the counts, because a future rerun needs the same conditions to be comparable. Add one line naming the rule you tuned and the reason you tuned it, so a later reader understands the decision without repeating the experiment.

## Verification

You completed the lab when:

1. The log contains both normal and suspicious requests.
2. The detector flags the three marker patterns.
3. You counted false positives in the baseline traffic.
4. A tightened rule changed both false positives and false negatives.
5. You wrote a note with scope, evidence, and limits.
6. No request left `127.0.0.1:8105`.
7. The log was deleted in cleanup.

## Troubleshooting

| Problem | Likely cause | Fix |
|---|---|---|
| No alerts printed | Requests were URL encoded | Decode query values before matching. |
| Too many alerts | Shell rule is too broad | Require a command word after the separator. |
| Log file empty | App not started or wrong folder | Start the app from the lab folder. |
| Port in use | Another listener on 8105 | Change the port and update URLs. |
| Detector crashes on blank line | Empty line in log | Skip lines that are empty. |

## Cleanup

1. Stop the Flask app with Ctrl+C.
2. Delete `requests.log` and any temporary detector output.
3. Remove the virtual environment if no longer needed.
4. Confirm no listener remains on port 8105.
5. Archive only the detection note if it contains no dummy secrets.

## Review Questions

1. Name three signal types used in injection detection.
2. Why does a broad shell rule create false positives?
3. What does tightening a rule do to false negatives?
4. Why should a detector decode URL-encoded input?
5. Why is a single pattern weak evidence?
6. Why does detection not replace secure coding?
7. Which OWASP Top 10 2025 category covers injection?

## References

- [OWASP Top 10 2025 A05 Injection](https://owasp.org/Top10/2025/A05_2025-Injection/) — OWASP. Accessed 2026-11-26.
- [Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Python re module](https://docs.python.org/3/library/re.html) — Python Software Foundation. Accessed 2026-11-26.
- [Flask documentation](https://flask.palletsprojects.com/) — Pallets. Accessed 2026-11-26.
- [CWE-693: Protection Mechanism Failure](https://cwe.mitre.org/data/definitions/693.html) — MITRE. Accessed 2026-11-26.
