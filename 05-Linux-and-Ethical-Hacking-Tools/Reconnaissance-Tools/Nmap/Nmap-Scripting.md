---
title: Writing Nmap NSE Scripts
aliases:
  - Nmap Scripting
  - Writing NSE Scripts
tags:
  - nmap
  - nse
  - lua
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Writing Nmap NSE Scripts

> [!info]+ Key idea
>
> An NSE script is a small Lua program with metadata, a rule that decides when it runs, and an action that performs the work. Understanding that structure makes shipped scripts readable and lets a tester write simple, safe lab scripts.

> [!warning]+ Authorized use only
>
> All examples run against `192.168.56.10` in the private lab range. Custom scripts should be tested only on systems you own, with dummy data and no real credentials.

## Introduction

The Nmap Scripting Engine is written in Lua, and its scripts are plain text files. A script declares what it does, which category it belongs to, when it should run, and what it returns. Nmap's engine supplies libraries for sockets, HTTP, formatting, and access to scan results.

Writing a script is a useful way to understand the engine because it forces the tester to think about rule selection, input validation, and output format. Even a tester who never writes a production script benefits from reading a few, because the structure explains why scripts appear or do not appear in a scan.

This note describes the script structure, the rule functions, the most useful libraries, and a minimal educational example. The example is clearly labelled as a teaching reimplementation, not a production script.

## Script Structure

A typical script has the following parts in order.

- `description`: a text explanation of what the script does.
- `categories`: a table of category names.
- `author` and `license`: metadata.
- `dependencies`: libraries the script needs.
- A rule function: `prerule`, `postrule`, `hostrule`, or `portrule`.
- An `action` function that returns a string or a table.

The engine calls the rule for each candidate and runs the action when the rule returns true.

```mermaid
flowchart TD
    A["Load script and dependencies"] --> B["Evaluate rule"]
    B -- "false" --> C["Skip script"]
    B -- "true" --> D["Call action with host or port"]
    D --> E["Return string or table"]
    E --> F["Store in scan results"]
```

The diagram shows the small number of steps in a script's life. Most bugs come from rules that never match or actions that assume missing data.

## Rule Functions

A `portrule` receives host and port tables. It returns true when the script should run for that port. The `shortport` library provides helpers such as `port_is` and `service_is` that make common rules short.

A `hostrule` receives a host table and returns true based on host properties. A `prerule` takes no arguments and runs before scanning. A `postrule` runs after all hosts are scanned and can correlate results.

Choosing the right rule is the first design decision. A script that queries a web service should use a portrule. A script that summarises the whole scan should use a postrule.

## Useful Libraries

- `nmap`: core functions such as `new_socket` and access to scan state.
- `shortport`: helpers for port-based rules.
- `stdnse`: formatting, output helpers, and argument parsing.
- `http`: HTTP request and response handling.
- `sslcert`: TLS certificate parsing.
- `table`, `string`, `math`: standard Lua libraries.

A script declares dependencies with a `dependencies` table. The engine loads them before the script runs.

## A Minimal Educational Script

The following script is a teaching example only. It reads a saved banner from an open port and returns it. It does not send custom traffic and is not a replacement for any shipped script.

```lua
-- Educational example only, not for production use
description = [[
  Reads whatever a service sends on connection and returns the first line.
]]
categories = {"safe", "discovery"}
author = "Lab example"

local shortport = require "shortport"
local stdnse = require "stdnse"

dependencies = {"shortport"}

portrule = shortport.port_or_service({22, 80, 443}, {"ssh", "http", "https"})

action = function(host, port)
  local socket = nmap.new_socket()
  local status, err = socket:connect(host.ip, port.number)
  if not status then
    return stdnse.format_output(false, "Connection failed: " .. err)
  end
  socket:set_timeout(2000)
  local ok, data = socket:receive_lines(1)
  socket:close()
  if not ok then
    return "No banner received"
  end
  return data
end
```

The script uses a portrule that matches a few ports and services. The action opens a socket, waits briefly for one line, and returns it. The `set_timeout` call bounds the wait. Error handling returns a clear message rather than failing silently.

> [!note] Educational reimplementation
>
> This script is written to demonstrate structure. Real scripts use more robust parsing and should be preferred in any practical task.

## Installing and Running a Script

```bash
# Place a custom script in a personal scripts directory
mkdir -p ~/.nmap/scripts
cp ~/recon-lab/scripts/lab-banner.nse ~/.nmap/scripts/

# Refresh the script database
nmap --script-updatedb

# Run the custom script against the lab host
nmap --script lab-banner -T3 -p 22,80 192.168.56.10 \
  -oX ~/recon-lab/outputs/custom-script.xml
```

The script directory location can differ by distribution. `nmap --script-updatedb` rebuilds the index. Running with `--script-trace` shows the traffic the script generated.

## Arguments and Validation

A script can accept arguments through `stdnse.get_script_args`. A lab script should validate every argument and use only dummy values. Never pass real credentials or tokens to a script.

```lua
local path = stdnse.get_script_args("lab-banner.path") or "/"
```

The line reads an argument with a default. A production script should check the type and length of the value before using it.

## Output Formatting

An action can return a string or a Lua table. A table produces structured XML output, which is better for automation. A string produces the `output` attribute on the script element.

```python
import xml.etree.ElementTree as ET
from pathlib import Path

path = Path.home() / "recon-lab" / "outputs" / "custom-script.xml"
root = ET.parse(path).getroot()
for script in root.findall(".//script"):
    print(script.get("id"), script.get("output", ""))
```

`ET.parse` loads the XML and `.//script` selects the results. Expected output is the custom script's identifier and its returned text.

## Privileges and Timing

A script that only reads scan results needs no extra privilege. A script that opens sockets uses the privileges of the Nmap process. A script that sends raw packets needs raw privileges. `set_timeout` keeps a script from waiting indefinitely.

## Firewall and IDS Interaction

Scripts generate application traffic. A custom script that sends requests will appear in server logs. Choose harmless requests in a lab and record what the script sends so that the evidence can be explained.

## Detection and Remediation

Defenders can detect script traffic through log patterns. A custom script may be unfamiliar to detection systems, but the surrounding port scan usually provides the context needed to identify the activity.

## Limitations

Lua has a small standard library and a different error model from Python. A script that crashes can stop without a useful message. Use `--script-trace` and verbose output when debugging.

## Common Errors

One error is a rule that never matches because the service name was not detected. Another is forgetting to declare a dependency. A third is returning a value in the wrong format.

## Historical Context

NSE was designed so that the community could extend Nmap without modifying the core. The script structure reflects that goal: small, self-contained programs with clear rules and structured output.

## Advanced Considerations

A postrule script can correlate results across hosts, such as finding the same banner on several systems. That is a natural use of the engine that a single-host script cannot provide.

## Extended Discussion: Safety by Design

A well-written script has a narrow rule, bounded timeouts, and no destructive action. Those properties make it safe to run in a lab and easier to review before an authorized engagement. Reading shipped scripts with these questions in mind is good practice.

## Summary

An NSE script has metadata, a rule, and an action. Libraries provide sockets, HTTP, and formatting. Test custom scripts only in the lab and prefer maintained scripts in real work.

## Historical Context

NSE scripts were designed to be short and self-contained. The engine provides the network and formatting libraries, so a script can focus on one question. That design is why a script file is usually only a few dozen lines and why reading a few shipped scripts is an effective way to learn the engine.

## Testing a Script Safely

A new script should be tested against a lab host with a narrow port list. Use verbose output and a trace so that the request and response are visible.

```bash
# Test a custom script with a trace on one lab port
nmap --script lab-banner --script-trace -v -T3 \
  -p 80 192.168.56.10
```

The trace shows the socket operations the script performs. If the script hangs, the timeout is too long. If it returns an error, the rule may have matched a service that does not respond as expected.

## Detailed Analysis of Rules

A rule is a predicate over host or port data. It should be cheap and deterministic. A rule that opens a socket is a mistake, because rules are evaluated for every candidate. Network activity belongs in the action function.

The shortport library provides common predicates such as matching a port number, a service name, or a safe set of ports. Using it avoids writing custom logic that may behave differently from the engine's expectations.

## Security Analysis for Defenders

Custom scripts generate traffic that may be unfamiliar to detection systems, but the surrounding scan provides context. A defender can detect the port sweep and then examine the application logs for the script's requests. Testing in a lab lets the tester see exactly what those logs contain.

## Extended Discussion: Output Design

A script that returns a string is easy to read but hard to parse. A script that returns a table produces structured XML. For any script whose output will be used in automation, prefer a table.

```lua
-- Educational output pattern, not a production script
local result = {}
table.insert(result, "Host responded")
table.insert(result, "Banner captured")
return stdnse.format_output(true, result)
```

`stdnse.format_output` produces a structured table in the XML output. A parser can then read the entries without splitting prose.

## Additional Practical Notes

A script should handle a missing response gracefully. Returning a clear message is better than raising an error, because an error stops the script for all hosts. Use timeouts and check every return value from socket operations.

## Final Note

Write scripts for the lab, prefer shipped scripts for real work, and treat every script as code that needs review before it touches a system.

## Extended Example: Reading a Shipped Script

The fastest way to learn script structure is to read one that ships with Nmap.

```bash
# Show the header and rule of a shipped script
sed -n '1,60p' /usr/share/nmap/scripts/http-headers.nse

# List the categories declared by that script
grep -n 'categories' /usr/share/nmap/scripts/http-headers.nse
```

The header shows the description, categories, author, and license. The rule usually uses shortport to match HTTP services. The action uses the http library to send a request. Reading these three parts in order explains the whole script.

## Extended Discussion: Error Handling in Actions

An action function should treat network failure as a normal outcome. A service may close the connection, respond slowly, or return unexpected data. The script should return a clear message in each case rather than raising an error that stops the engine.

```lua
-- Educational error handling pattern, not a production script
local status, err = socket:connect(host.ip, port.number)
if not status then
  return "Connection failed: " .. tostring(err)
end
```

Returning a string keeps the script running for other hosts. An uncaught error would abort processing and lose results from hosts that might have responded.

## Extended Discussion: Scope in Script Design

A script should act only on the host and port that matched its rule. It should not scan other addresses or follow links to external systems unless that behaviour is explicit in its description and category. This discipline keeps script traffic inside the intended boundary.

## Extended Example: A Postrule Script Concept

A postrule script can summarise results across hosts without sending any traffic of its own. That makes it one of the safest kinds of script to write while learning.

```lua
-- Educational concept only, not a production script
description = [[Counts hosts reported as up.]]
categories = {"safe", "discovery"}

postrule = function()
  return true
end

action = function()
  local count = 0
  for _, host in pairs(nmap.get_hosts()) do
    count = count + 1
  end
  return "Hosts seen: " .. count
end
```

The rule returns true so the action runs at the end of the scan. The action reads hosts from the engine and returns a string. No sockets are opened, so the script adds no network traffic. This is a clean way to learn rule timing without affecting the target.

## Final Notes on Quality

A good script has a narrow rule, bounded timeouts, clear error messages, and structured output. It declares its dependencies and describes its behaviour honestly. Those qualities matter more than cleverness, because a script that fails silently produces misleading evidence.

## Extended Example: Combining a Rule With Service Detection

A script that depends on a service name should be run with version detection. Without it, the rule may not match even though the port is open.

```bash
# Run a custom script with service detection enabled
nmap --script lab-banner -sV -T3 -p 22,80 192.168.56.10 \
  -oX ~/recon-lab/outputs/script-with-version.xml
```

The `-sV` option populates the service name that shortport rules often check. This is a common reason a script appears in one run and not another. Recording the full command makes the behaviour explainable.

## Final Summary

An NSE script is metadata, a rule, and an action. Libraries handle sockets, HTTP, and formatting. Test scripts only in the lab, prefer shipped scripts for real work, and treat every script as code that needs review before it touches a system.

A script is a small program, and small programs benefit from small tests. In a lab, run a new script against one host and one port, inspect the trace, and confirm the output before broadening the target list.

Reading shipped scripts is the fastest route to competence. They show how experienced authors handle rules, timeouts, and output formatting without requiring a tester to invent those patterns alone.

A small script that is easy to review is more valuable than a large script whose behaviour is hard to predict. Prefer clarity over cleverness.

Testing on one port before broadening a script run is a habit that prevents surprises.

## Knowledge Check

- What four rule types can a script define?
- Which library helps build port-based rules?
- What should an action function return?
- Why should a custom script set a socket timeout?

## References

- [NSE Scripting Documentation](https://nmap.org/book/nse-script-format.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap Scripting Engine](https://nmap.org/book/man-nse.html) — Nmap Project, current. Accessed 2026-11-25.
- [NSE Libraries](https://nmap.org/nsedoc/lib/) — Nmap Project, current. Accessed 2026-11-25.
- [Lua 5.4 Reference Manual](https://www.lua.org/manual/5.4/) — Lua.org, current. Accessed 2026-11-25.
- [Nmap XML Output](https://nmap.org/book/output-formats-xml-output.html) — Nmap Project, current. Accessed 2026-11-25.
