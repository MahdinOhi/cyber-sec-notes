---
title: Authentication Logs
aliases:
  - Logon and Login Records
  - Auth Log Analysis
tags:
  - digital-forensics
  - log-analysis
  - authentication
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Log Sources
---

# Authentication Logs

> [!info]+ Key idea
>
> Authentication logs record attempts to prove an identity. They show successes, failures, lockouts, and privilege changes. They identify a session, not a person. An investigator must separate the recorded attempt from the interpretation of who attempted it.

## 1. Fundamentals

### What authentication logs are

An authentication log is a record of an identity check. The check may use a password, a key pair, a token, a certificate, or a biometric assertion. The system that performs the check writes a record. The record usually names the account, the source, the time, and the outcome.

On Linux, authentication records appear in `/var/log/auth.log` on Debian family hosts and `/var/log/secure` on Red Hat family hosts. The `sshd` daemon writes most network login records. The `sudo` tool writes privilege use. Pluggable Authentication Modules, abbreviated PAM, write session and credential messages. On Windows, authentication records appear in the Security channel. Verified identifiers include 4624 for success, 4625 for failure, and 4740 for lockout.

### Why authentication logs matter

Authentication is the gate before most other actions. An attacker who gains credentials can use legitimate tools. The authentication record may be the only early evidence. A sequence of failures followed by a success often marks a password attack. A success from a new address may mark a stolen credential. A logon with elevated privileges may mark the start of damage.

Authentication logs also bound the investigation. They show which sessions existed. An investigator can then ask which actions belong to each session. Without that map, process and file evidence floats without context.

### Terminology

Authentication is the act of proving an identity. Authorization is the act of granting access after identity is established. A session is a period of activity under one identity. A token is an in-memory object that describes a session. A logon identifier on Windows links events in one session. A security identifier, abbreviated SID, names an account or group. Multi-factor authentication, abbreviated MFA, requires more than one proof.

A logon type describes how a logon happened. Type 2 is interactive. Type 3 is network. Type 5 is a service. Type 10 is remote interactive. These values appear in Windows events 4624 and 4625.

### A simple example

A Linux authentication line reads:

```text
Nov 27 09:14:22 labhost sshd[1842]: Accepted publickey for alice from 192.0.2.55 port 51234 ssh2
```

A Windows event 4624 records a successful logon for the same user with logon type 10. Both records support narrow statements. The Linux line says that `sshd` reported a public key acceptance. The Windows event says that the Security channel received a successful logon. Neither proves that alice typed anything at that time. A stolen private key or a compromised session can produce the same records.

> [!important]+ Identity is an assumption
>
> A log record names an account. It does not prove that the account owner acted. State the account name as observed. State the person as unknown unless independent evidence supports it.

### Authentication methods and what they record

The method used changes the evidence. A password check produces a failure or success record with a status code. A public key check produces a key acceptance record and, in some configurations, a fingerprint. A certificate check produces a validation record. An MFA check produces an event at the identity provider. A token check may produce no password event at all.

| Method | Typical evidence | Attribution strength |
|---|---|---|
| Password | Success or failure event with status | Low, because passwords are shared |
| SSH public key | Key acceptance with fingerprint | Medium, if the key is protected |
| Kerberos ticket | Ticket request events on the domain controller | Medium, within the ticket lifetime |
| MFA assertion | Provider event with factor and device | Higher, but still an account claim |
| Token or session cookie | Application session record | Low without a binding to a device |

An investigator should ask which methods the organization allows. A host that accepts only keys will not show password failures. A cloud tenant that requires MFA will show provider events. The absence of a password event does not prove that no password was used somewhere else.

### Historical background

Unix systems recorded logins in `/var/log/auth.log` and in binary files such as `wtmp` and `btmp`. Windows NT introduced the Security log with logon events. Modern systems add keys, certificates, and MFA. Each method writes different fields. An investigator must know which method was in use.

## 2. Technical Internals

### Linux authentication sources

The `sshd` daemon writes lines for connection attempts, key acceptance, password failure, and session close. Its messages include the user name, source address, port, and authentication method. Failed passwords for nonexistent users appear as `invalid user`. Successful public key logons name the key fingerprint in some configurations.

The `sudo` tool records who ran a command and which command was requested. A line such as `alice : TTY=pts/0 ; PWD=/home/alice ; USER=root ; COMMAND=/usr/bin/apt install nmap` shows a privilege escalation. The command text matters. It can reveal tool installation.

PAM modules write lines for account changes, session start, and credential checks. The `cron` daemon writes authentication-related lines when jobs run as a user. Login services such as `login` and display managers write session records.

### Windows authentication sources

The Security channel holds the core events. Event 4624 records a successful logon on the computer where the session was created. Event 4625 records a failed logon on the computer where the attempt was made. Event 4740 records a lockout and names the caller computer. Event 4672 is commonly used to identify special privileges assigned to a new logon. Verify that identifier against the provider documentation for the case version before reporting it.

Domain controllers add Kerberos events. Event 4768 is widely used for a Kerberos ticket granting ticket request. Event 4769 is widely used for a service ticket request. Event 4776 records credential validation. Verify these numbers against current Microsoft documentation for the target version.

Remote Desktop adds events. Logon type 10 in event 4624 indicates a remote interactive session. The RemoteConnectionManager operational channel holds session events. An investigator should collect it with the Security channel.

### Verified event identifiers

| Identifier | Meaning | Verified source |
|---|---|---|
| 4624 | An account was successfully logged on | Microsoft event documentation |
| 4625 | An account failed to log on | Microsoft event documentation |
| 4740 | A user account was locked out | Microsoft event documentation |

Event 4625 carries status and substatus codes. Microsoft documents `0xC0000064` as a bad user account and `0xC000006A` as a bad password. The code `0xC0000234` means the account is locked out. A run of bad-user codes suggests enumeration. A run of bad-password codes against one account suggests guessing.

### Logon types

| Type | Name | Meaning |
|---|---|---|
| 2 | Interactive | A user logged on at the console |
| 3 | Network | A logon over the network |
| 4 | Batch | A scheduled job |
| 5 | Service | A service started by the service manager |
| 7 | Unlock | A workstation was unlocked |
| 8 | NetworkCleartext | Network logon with cleartext credentials passed to the package |
| 9 | NewCredentials | A cloned token with different outbound credentials |
| 10 | RemoteInteractive | Remote Desktop or Terminal Services |
| 11 | CachedInteractive | Logon with cached credentials |

### The authentication flow

```mermaid
flowchart TD
  U["User or tool supplies proof"] --> C["Authentication service"]
  C --> V{"Proof valid"}
  V -->|No| F["Failure event 4625 or sshd failure line"]
  V -->|Yes| S["Success event 4624 or sshd accepted line"]
  S --> T["Token or session created"]
  T --> P["Privilege event such as 4672"]
  F --> L["Lockout event 4740 after threshold"]
```

The diagram shows one proof check with two outcomes. Failure and success are separate records. A lockout appears only after enough failures. A privilege event follows success when the account has elevated rights. An investigator reads the whole sequence.

### SSH key evidence

OpenSSH records the authentication method in its messages. A line that says `Accepted publickey` names the user and the source. When logging is configured to show the key fingerprint, the investigator can compare it with known keys. A new fingerprint for a known user may indicate a new device or a stolen key.

The `authorized_keys` file on the server lists accepted keys. Its modification time may show when a key was added. An attacker who gains access may add a key for persistence. Check that file with the same care as any other artifact. See `06-Operating-System-Security/` for key management concepts.

### Kerberos flow

Kerberos uses tickets. A client requests a ticket granting ticket from a domain controller. The controller issues it. The client then requests a service ticket. The service validates it. Each step can write a security event on the controller. The events carry a client address and a user name. A burst of ticket requests for many users suggests enumeration. A ticket request from a new address suggests a stolen credential.

Ticket lifetime matters. A ticket obtained before the incident window may be replayed later. An authentication event during the window may not have a corresponding password check. State the ticket lifetime in the case notes.

### Sudo and privilege evidence

The `sudo` tool records the requesting user, the target user, the working directory, the terminal, and the command. That command text is valuable. It can reveal tool installation, file editing, or privilege escalation. A command that uses a shell to run a script may hide the real action. Follow the script.

A gap in sudo records does not prove that no privileged command ran. A user with a root shell does not need sudo. An attacker with a root session may edit the sudo log. Compare with shell history and process events.

### Correlating a session

On Windows, the logon identifier joins events. Event 4624 supplies it. Event 4688 process creation may carry the same identifier. On Linux, the process identifier and the source address serve as weaker keys. Sysmon adds a process GUID on Windows. See `[[Sysmon]]`.

## 3. Forensic Analysis

### Observable evidence

The investigator observes attempts and outcomes. Important patterns include many failures from one address, failures across many user names, a success after failures, a success from a new address, a logon outside working hours, and a privilege event soon after logon.

Each pattern has a narrow observation and a separate interpretation. The observation is a set of records with times and fields. The interpretation is a hypothesis about an attacker or a user. Keep them in different paragraphs.

### Artifact creation and storage

The authentication service writes the record at the moment of the check. Rotation moves the line to an archive. A collector copies it off-host. On Windows, the Security channel has a size limit and may overwrite old records. Audit policy decides which events appear at all. If Audit Logon is disabled, the channel holds no logon events.

### Recording authentication evidence

Record an identifier for each authentication source. Note the path or channel, the host, the collector, the acquisition time, the timezone, and the hash of the working copy. Note whether audit policy was enabled and which subcategories were active. A record set with no failures may reflect policy rather than behavior.

### Worked interpretation example

An authentication timeline shows twenty failures for the user `backup` from `198.51.100.7` between 09:10 and 09:12 UTC. At 09:12:31 a success appears for the same user from the same address. At 09:12:35 a privileged event appears. At 09:13 a process creation event names a command line tool. The observations are five records with times and fields. The interpretation is a password attack followed by privileged activity. The assumption is that the success belongs to the same actor as the failures. Check the session identifier and ask the account owner before concluding.

Alternative explanations are possible. A password reset may have caused the failures and the success. A scheduled job may use that account. An administrator may have tested the account. List these before calling the sequence an intrusion.

### Recovery method

Collect active and rotated authentication files on Linux. Collect the Security channel and related channels on Windows. Parse and normalize times. Group by account and by source. Order events per session. Look for transitions from failure to success.

When a log is missing, check secondary sources. Application logs may record their own logins. Firewall logs may show connection attempts. VPN logs may show tunnel establishment. The absence of an authentication record does not prove that no authentication occurred.

### Supported and unsupported conclusions

A failure record supports the statement that a check failed. It does not prove that a person typed a wrong password. A success record supports the statement that a session was created. It does not prove that the account owner created it. A lockout record supports the statement that the system locked the account. It does not prove that all failures came from one source.

### Alternative explanations

A burst of failures may be a user with a changed password. A success from a new address may be a user traveling. A service logon at an odd hour may be a scheduled update. A privileged command may be planned maintenance. Ask the owner and check change records.

### Reliability and limitations

Authentication logs are strong when audit policy is complete and forwarding is active. They are weak for attribution. Credentials can be shared, stolen, or replayed. MFA improves confidence but does not identify a person with certainty. A compromised session may bypass the login screen entirely.

Timestamps need care. Linux syslog lines omit the year. Windows records UTC. Clock drift across hosts changes order. Normalize before correlation.

### Correlation

Join authentication records to process creation, network flows, and file access. A success followed by a new service suggests persistence. A success followed by a large outbound transfer suggests data theft. See `[[Event-Correlation]]` and `[[Incident-Reconstruction]]`.

## 4. Practical Implementation

### Linux commands

```bash
# Show successful and failed SSH authentication from a working copy
grep -E 'Accepted|Failed' auth.log auth.log.1 | head -n 40
```

`grep -E` enables extended regular expressions. The pattern matches both words. `head` limits output. Expected output is a set of lines with times, users, and addresses. Interpret each line as a report by `sshd`.

```bash
# List source addresses with failed passwords and their counts
grep -h 'Failed password' auth.log* | grep -oE 'from [0-9.]+' \
  | awk '{print $2}' | sort | uniq -c | sort -nr
```

The command extracts addresses with a regular expression. `awk` prints the address. `sort` and `uniq -c` count them. The result is a ranked list. A high count is a lead. It is not proof of an attack without a baseline.

### Windows commands

```powershell
# Show failed logons with status codes from a working EVTX copy
Get-WinEvent -Path 'C:\work\Security.evtx' -FilterXPath "*[System[EventID=4625]]" |
    Select-Object TimeCreated, Id, Message -First 20
```

The `Path` parameter reads a file. `FilterXPath` selects identifier 4625. `Select-Object` choose fields. Expected output is a table of failure events. Check the status codes in each message.

```powershell
# Count successes and failures by target user
Get-WinEvent -Path 'C:\work\Security.evtx' -FilterXPath "*[System[(EventID=4624 or EventID=4625)]]" |
    ForEach-Object {
        [xml]$x = $_.ToXml()
        ($x.Event.EventData.Data | Where-Object Name -eq 'TargetUserName').'#text'
    } | Group-Object | Sort-Object Count -Descending
```

The command converts each event to XML and extracts the target user name. `Group-Object` counts users. Sorting puts the busiest first. Expected output is a table of names and counts. A name with many failures needs review.

### Python parsing of Linux authentication logs

The script below parses authentication lines, extracts success and failure records, normalizes the year from case metadata, and writes a CSV.

```python
import csv
import re
from datetime import datetime, timezone

LINE_RE = re.compile(
    r'^(?P<mon>[A-Z][a-z]{2})\s+(?P<day>\d{1,2})\s+'
    r'(?P<clock>\d{2}:\d{2}:\d{2})\s+(?P<host>\S+)\s+'
    r'(?P<proc>[^\[:]+)(?:\[(?P<pid>\d+)\])?:\s+(?P<msg>.*)$'
)
IP_RE = re.compile(r'\b(?:\d{1,3}\.){3}\d{1,3}\b')
MONTHS = {m: i for i, m in enumerate(
    ['Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun',
     'Jul', 'Aug', 'Sep', 'Oct', 'Nov', 'Dec'], start=1)}


def classify(message):
    if 'Accepted' in message:
        return 'success'
    if 'Failed' in message:
        return 'failure'
    if 'Invalid user' in message or 'invalid user' in message:
        return 'invalid_user'
    return ''


def parse_auth(paths, output_path, year=2026):
    rows = []
    for path in paths:
        with open(path, 'r', encoding='utf-8', errors='replace') as handle:
            for line in handle:
                match = LINE_RE.match(line.rstrip('\n'))
                if not match:
                    continue
                parts = match.groupdict()
                kind = classify(parts['msg'])
                if not kind:
                    continue
                stamp = datetime(
                    year, MONTHS[parts['mon']], int(parts['day']),
                    *(int(x) for x in parts['clock'].split(':')),
                    tzinfo=timezone.utc)
                rows.append({
                    'time_utc': stamp.isoformat(),
                    'kind': kind,
                    'process': parts['proc'].strip(),
                    'pid': parts['pid'] or '',
                    'address': ','.join(IP_RE.findall(parts['msg'])),
                    'message': parts['msg'],
                })
    rows.sort(key=lambda r: r['time_utc'])
    with open(output_path, 'w', newline='', encoding='utf-8') as handle:
        writer = csv.DictWriter(handle, fieldnames=list(rows[0].keys()))
        writer.writeheader()
        writer.writerows(rows)
    return len(rows)


if __name__ == '__main__':
    print(f'Wrote {parse_auth(["auth.log", "auth.log.1"], "auth.csv")} rows')
```

Objective: build a sorted authentication timeline. Dependencies: Python 3 standard library. Installation: none. Structure: `LINE_RE` parses classic syslog. `classify` labels a message. `parse_auth` reads files, filters by label, normalizes time, and writes CSV. Execution: run in a working directory with copies of auth logs. Expected output: a row count. Interpretation: the `invalid_user` label marks attempts against names that do not exist. Limitations: the year is passed as a parameter because syslog lines omit it. Files that cross New Year need two passes. Validation status: NOT_TESTED.

### Searching for privilege use

```bash
# Show sudo commands from a working copy of an authentication log
grep -h ' sudo:' auth.log* | grep -oE 'COMMAND=.*' | sort | uniq -c | sort -nr
```

The pattern ` sudo:` selects sudo lines. The second pattern extracts the command text. Counting reveals repeated commands. A command that appears once may be more interesting than a common one. Interpret the result as a report by sudo. Verify the command with process evidence.

### Windows parsing with python-evtx

The function below extracts logon events from an EVTX file and writes JSON Lines. It uses `python-evtx`, licensed under Apache License 2.0. Install with `pip install python-evtx`.

```python
import json
from Evtx.Evtx import Evtx
from xml.etree import ElementTree as ET

NS = {'e': 'http://schemas.microsoft.com/win/2004/08/events/event'}
WANTED = {'4624', '4625', '4740'}


def extract_logons(evtx_path, output_path):
    count = 0
    with Evtx(evtx_path) as log, open(output_path, 'w', encoding='utf-8') as out:
        for record in log.records():
            root = ET.fromstring(record.xml())
            system = root.find('e:System', NS)
            event_id = system.findtext('e:EventID', namespaces=NS)
            if event_id not in WANTED:
                continue
            fields = {node.attrib.get('Name', ''): (node.text or '')
                      for node in root.findall('.//e:Data', NS)}
            out.write(json.dumps({
                'event_id': event_id,
                'target_user': fields.get('TargetUserName', ''),
                'logon_type': fields.get('LogonType', ''),
                'address': fields.get('IpAddress', ''),
                'status': fields.get('Status', ''),
            }, sort_keys=True) + '\n')
            count += 1
    return count
```

The function opens an EVTX file and an output file. It iterates records, parses XML, filters identifiers, and writes JSON Lines. Expected output is a count of matching events. Interpretation: each JSON object is a derived record. Limitations: field names differ by event version. Check a sample before trusting the mapping. Validation status: NOT_TESTED.

## 5. Advanced Topics

### Automation and alerting

Alert on a rate change rather than a single event. A threshold should come from a baseline. Combine conditions, such as failures from one address followed by a success. Track alerts with timestamps and evidence identifiers. Keep the rule set versioned.

### Cross-source correlation

Join authentication with network flow records and with process creation. A Windows logon identifier connects to process events. A Linux source address connects to firewall sessions. See `[[Endpoint-Network-Correlation-Lab]]` for a lab treatment of this method.

### Anti-forensic indicators

An attacker may clear the Security log, producing event 1102. An attacker may disable audit policy. A gap in success records with intact failure records suggests selective editing. Compare with a collector copy. See `[[Log-Tampering-Indicators]]`.

### Lockout dynamics

A lockout threshold changes the picture. If the policy locks an account after five failures, a run of ten failures produces one lockout event and then silence. An attacker may switch accounts after each lockout. Look for the pattern across users. Event 4740 names the caller computer. On a domain, the event appears on the domain controller. Collect controller logs, not only member server logs.

An attacker can also use lockout as a denial of service. Many failures against one account may be intended to block the user rather than to guess a password. Ask whether the account owner reported being locked out.

### MFA and token evidence

MFA events appear in identity provider logs and in application logs. A success in Windows with no matching MFA event may indicate a bypass. A token replay may leave no password event at all. Always ask which factors were required. A number matching prompt produces a provider event with a decision. A push notification that was approved by a user produces a different event. Record both.

### Service accounts

Service accounts deserve special attention. They often have broad rights and no interactive user. A logon type 5 event for a service account is normal. A logon type 10 event for the same account is not. Check the account inventory. A service account used from an unexpected address may indicate credential theft.

### Research and validation

Read the vendor documentation for the authentication system in the case. Verify status codes against the current table. Test parsers on synthetic samples. Record the validation result. An unvalidated status mapping can turn a typo into a false finding.

### Large-scale processing

Fleet analysis needs a central index. Normalize user names and addresses. Keep the original event with the parsed record. A common error is deduplicating too aggressively. Two logons with the same user and address at different times are separate sessions.

## Common mistakes to avoid

Do not equate an account name with a person. Do not read only failures. Successes set the scope of the incident. Do not ignore logon type. A type 3 logon is not the same as a console session. Do not assume that audit policy was complete. Check it before calling a gap suspicious. Do not treat a lockout as proof of an attack. A misconfigured client can lock an account. Do not assume that the source address is a person's computer. NAT and compromised hosts change attribution.

## Summary

Authentication logs record identity checks and their outcomes. Linux stores them in auth files and the journal. Windows stores them in the Security channel with verified identifiers 4624, 4625, and 4740. Parse records, normalize time, and group by account and source. Treat the account as observed and the person as unknown. Absence of an event does not prove that no authentication occurred.

A final practical note: record the source of each authentication record in the timeline. A failure from a domain controller and a failure from a workstation answer different questions. Keep the computer field. A shared service account needs a session identifier before any attribution is attempted. State the audit policy in the report so the reader knows what the log could show.

### Reporting authentication findings

Write each finding with four labeled parts. Name the observation with its source and time. State the interpretation as a possibility. State the assumption that connects records. List at least one alternative. A reader can then see exactly where the evidence ends and reasoning begins. This habit also makes peer review faster, because a reviewer can challenge a single layer without rejecting the whole finding.

## References

- [Event 4624 — An account was successfully logged on](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4624) — Microsoft. Accessed 2026-11-27.
- [Event 4625 — An account failed to log on](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4625) — Microsoft. Accessed 2026-11-27.
- [Event 4740 — A user account was locked out](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4740) — Microsoft. Accessed 2026-11-27.
- [OpenSSH documentation](https://www.openssh.com/manual.html) — OpenBSD Project. Accessed 2026-11-27.
- [sudoers manual](https://man7.org/linux/man-pages/man5/sudoers.5.html) — Linux man-pages project. Accessed 2026-11-27.
- [NIST SP 800-92, Guide to Computer Security Log Management](https://csrc.nist.gov/pubs/sp/800/92/final) — NIST. September 2006. Accessed 2026-11-27.
- [python-evtx parser](https://github.com/williballenthin/python-evtx) — Willi Ballenthin. Apache License 2.0. Accessed 2026-11-27.
