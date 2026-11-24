---
title: NSE Practical
aliases:
  - Nmap Scripting Engine Lab
  - Practical NSE Scripts
  - Nmap -sC Workflow
tags:
  - nmap
  - nse
  - scripting
  - enumeration
  - practical
type: command-reference
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# NSE Practical

> [!info]+ Key idea
>
> The Nmap Scripting Engine runs small Lua programs against discovered services. In the lab you start with safe and discovery scripts, read exactly what each one printed, and parse the structured results from XML instead of treating a script title as a finding.

> [!warning]+ Authorized use only
>
> Run scripts only against `192.168.56.20` and the private `192.168.56.0/24` network. Use `safe`, `default`, and `discovery` categories only. Do not run `intrusive`, `exploit`, `dos`, `fuzzer`, or `vuln` scripts in this path. Never supply real credentials; use dummy values in `--script-args`. Snapshot before and after.

## Relationship to the theory path

The Lua engine, script lifecycle, category definitions, and argument system are explained in `Reconnaissance-Tools/Nmap/NSE.md` and `Reconnaissance-Tools/Nmap/NSE-Script-Categories.md`. This note covers the hands-on layer: listing scripts, choosing categories safely, passing arguments, reading script output, and parsing it. The shared lab setup is in [[Nmap-Practical-Overview]], and service context is in [[Service-Detection-Practical]].

> [!note]+ Version basis and verification
>
> Commands are written for Nmap 7.9x syntax from the official Reference Guide and were not executed while this note was written. Installed script collections differ by distribution and version, so verify names with `nmap --script-help` in your lab. Illustrative output is labelled and is not captured from a live scan.

## Inspect the local script collection

NSE scripts are Lua files installed with Nmap. List them locally before using any script name:

```bash
ls /usr/share/nmap/scripts | head -n 20
nmap --script-help http-title
```

`ls /usr/share/nmap/scripts` shows the installed script directory on Debian and Ubuntu systems; `head -n 20` limits the display. `nmap --script-help http-title` prints the description, categories, and supported arguments for one script. Reading `--script-help` is the habit that prevents using a script whose effect you do not understand.

If the script database is out of date after a package upgrade, refresh it from the installed files:

```bash
sudo nmap --script-updatedb
```

`--script-updatedb` rebuilds the script database from the local script directory. It does not download new scripts. Install updates only from your distribution's official packages.

## Choosing scripts safely

| Category | Effect | Use in this lab |
|---|---|---|
| `default` | Standard scripts run with `-sC` | Yes, with known services |
| `safe` | Non-intrusive, unlikely to disrupt | Yes, preferred starting point |
| `discovery` | Gathers more information about services | Yes, with dummy credentials where needed |
| `version` | Enhances version detection | Yes, with `-sV` |
| `vuln` | Checks for specific vulnerabilities | No, not in this path |
| `auth` | Attempts authentication checks | No, requires credentials |
| `intrusive` | May disrupt the target | No |
| `exploit`, `dos`, `fuzzer` | Aggressive or destabilising | No |
| `external`, `malware`, `broadcast` | May contact third parties or flood | No |

The safety rule is simple: if the category could affect availability, send data to an external service, or try credentials, it stays out of this lab path.

```mermaid
flowchart TD
    A["List installed scripts"] --> B["Read --script-help"]
    B --> C{"Category safe?"}
    C -->|"no"| D["Do not run"]
    C -->|"yes"| E["Run with -sV and short port list"]
    E --> F["Read script output"]
    F --> G["Parse script elements from XML"]
    G --> H["Report script name and evidence"]
```

The decision node is deliberate. A script name that sounds harmless can still be intrusive, so category and help text come first.

## Exercise 1: default scripts

```bash
nmap -sC -p 22,80,8080 192.168.56.20 -oA nmap/nse-default
```

`-sC` runs the scripts in the `default` category. `-p 22,80,8080` limits scripts to ports you started yourself. `-oA nmap/nse-default` saves text, XML, and grepable output. Note that `-sC` does not enable version detection; add `-sV` when scripts benefit from product information.

Illustrative output (lab demonstration, not captured from a live scan):

```text
PORT     STATE SERVICE
22/tcp   open  ssh
| ssh-hostkey:
|   3072 aa:bb:cc:dd:ee:ff:00:11:22:33:44:55:66:77:88:99 (RSA)
|_  256 11:22:33:44:55:66:77:88:99:aa:bb:cc:dd:ee:ff:00:11 (ED25519)
80/tcp   open  http
|_http-title: Lab test page
```

The pipe characters mark script output. Lines beginning `|` belong to one script; a line beginning `|_` is the final line of that script's output. `ssh-hostkey` reports key fingerprints, which you can compare with the target's local key files. `http-title` prints the HTML title of the lab page. Neither result is a vulnerability; both are observations produced by a named script.

## Exercise 2: name specific safe scripts

```bash
nmap -sV --script "http-title,http-headers,ssh-hostkey" -p 22,80,8080 192.168.56.20 -oA nmap/nse-named
```

`-sV` supplies service context so scripts can choose the right probes. `--script "http-title,http-headers,ssh-hostkey"` names three scripts explicitly; quotes prevent the shell from treating commas specially. `-p 22,80,8080` restricts the target ports. `-oA nmap/nse-named` saves output.

Illustrative output (lab demonstration, not captured from a live scan):

```text
PORT     STATE SERVICE
80/tcp   open  http
| http-headers:
|   HTTP/1.0 200 OK
|   Server: SimpleHTTP/0.6 Python/3.12.3
|   Content-type: text/html
|_  (Request type: GET)
|_http-title: Lab test page
```

Read the `Server` header as a banner supplied by the lab service. Compare it with `curl -sSI http://192.168.56.20:8080/` to confirm independently. The script reports what the server said; it does not verify the software version.

You can also select by category:

```bash
nmap --script "safe and discovery" -p 22,80 192.168.56.20
```

`--script "safe and discovery"` uses NSE's expression syntax: `and` selects scripts in both categories. Quoting passes the expression intact. Use `or` to widen a selection and `not` to exclude scripts you have reviewed and do not want.

## Exercise 3: script arguments

Some scripts accept arguments. Always use dummy values in the lab.

```bash
nmap -sV --script http-title --script-args "http.useragent=lab-scanner" \
  -p 8080 192.168.56.20 -oA nmap/nse-args
```

`--script http-title` selects one script. `--script-args "http.useragent=lab-scanner"` passes a script argument using dot notation; here it changes the HTTP User-Agent string sent to the lab server. The backslash at the end of the first line continues the command onto the next line. `-p 8080` limits the port and `-oA nmap/nse-args` saves the result.

Inspect supported arguments before using them:

```bash
nmap --script-help http-title
```

The help output lists categories and any `http.*` arguments the script understands. If an argument is ignored, check the spelling against this help rather than adding more arguments.

For scripts that need multiple arguments, keep them in a file:

```bash
printf 'http.useragent=lab-scanner\n' > nmap/script-args.txt
nmap -sV --script http-title --script-args-file nmap/script-args.txt \
  -p 8080 192.168.56.20
```

`printf` writes one argument per line into a local file. `--script-args-file nmap/script-args.txt` reads arguments from that file, which is easier to review than a long command line. Do not place real passwords or tokens in this file.

## Exercise 4: trace and timeout controls

```bash
nmap --script http-title --script-trace -p 8080 192.168.56.20
nmap --script "safe" --script-timeout 30s -p 22,80 192.168.56.20
```

`--script-trace` prints the packets a script sends and receives, which is the clearest way to learn what a script actually does. `--script-timeout 30s` ends a script that takes longer than 30 seconds, preventing one stalled script from blocking the whole scan. Both are useful in a teaching lab where the priority is understanding behaviour.

If a script fails, read the error text in normal output before re-running. Common causes include a service that does not speak the expected protocol, a missing argument, or a script that requires version detection to be enabled.

## Reading script results in XML

Illustrative XML fragment (lab demonstration, not captured from a live scan):

```xml
<port protocol="tcp" portid="80">
  <state state="open" reason="syn-ack" reason_ttl="64"/>
  <service name="http" method="probed" conf="10"/>
  <script id="http-title" output="Lab test page"/>
  <script id="http-headers" output="Server: SimpleHTTP/0.6 Python/3.12.3"/>
</port>
```

Each `script` element has an `id` naming the script and an `output` string containing its result. Scripts that run at host level appear under `hostscript`, while pre-scan and post-scan scripts appear under `prescript` and `postscript`. A report should always name the script, because the same output line can mean different things depending on how it was produced.

## Python XML parsing: script output

This script prints every script result associated with a port, plus host-level script output.

```python
#!/usr/bin/env python3
import xml.etree.ElementTree as ET

tree = ET.parse("nmap/nse-named.xml")
root = tree.getroot()

for host in root.findall("host"):
    address = host.find("address")
    ip = address.get("addr") if address is not None else "unknown"

    hostscript = host.find("hostscript")
    if hostscript is not None:
        for script in hostscript.findall("script"):
            print(f"{ip} HOST {script.get('id')}: {script.get('output', '')}")

    ports = host.find("ports")
    if ports is None:
        continue
    for port in ports.findall("port"):
        for script in port.findall("script"):
            print(f"{ip} {port.get('portid')}/{port.get('protocol')} "
                  f"{script.get('id')}: {script.get('output', '')}")
```

`ET.parse` loads the saved XML. `host.find("hostscript")` handles host-level scripts and skips cleanly when none ran. `port.findall("script")` returns script elements attached to a port. `script.get("id")` and `script.get("output")` read the script name and its printed result. The default empty string keeps the script working when output is absent.

Expected behaviour with the illustrative scan is one `http-title` row and one `http-headers` row for port 80. If no rows appear, you parsed a scan without `--script` or `-sC`.

## Reporting NSE results

A defensible script finding contains:

- Script name and category.
- Target address, port, and protocol.
- Exact output string.
- Any arguments used.
- A plain-language interpretation that does not exceed the output.

Example wording: "Script `http-title` against 192.168.56.20 port 80 returned `Lab test page`; argument `http.useragent=lab-scanner`. This identifies the page title only." That avoids turning a benign observation into an unsupported claim.

## Security analysis

Scripts are executable code running against a target. Even safe scripts send packets that appear in logs, and a mischosen category can change a service's state.

Defensive takeaways:

- Monitor for NSE traffic by looking for repeated unusual User-Agent strings and connections from a single scanner address.
- Keep only trusted, distribution-supplied scripts installed.
- Read `--script-help` before running an unfamiliar script, especially in a shared lab.

Limitations to report: script output depends on service configuration, a failed script does not prove the absence of a condition, and a script title such as "vuln" does not establish that a vulnerability exists. This path deliberately excludes those categories.

## Common errors

| Symptom | Cause | Fix |
|---|---|---|
| Script not found | Not installed in this version | Check `ls /usr/share/nmap/scripts` |
| No script output | Wrong port or no matching service | Add `-sV` and confirm the listener |
| Shell expands comma list incorrectly | Missing quotes | Wrap the expression in double quotes |
| Script stalls | Network or service unresponsive | Add `--script-timeout 30s` |
| Python prints no script rows | Parsed a scan without scripts | Use the NSE XML file |

## Option-by-option reference

NSE options control which scripts run, what arguments they receive, and how failures are handled. Use this table before composing a command.

| Option | Role | Practical consequence |
|---|---|---|
| `-sC` | Default scripts | Runs scripts in the default category; equivalent to `--script default` |
| `--script` | Script selection | Accepts names, categories, or an expression in quotes |
| `--script-args` | Arguments | Passes key-value arguments to the selected scripts |
| `--script-args-file` | Argument file | Reads arguments from a file, easier to review |
| `--script-help` | Documentation | Prints description, categories, and supported arguments |
| `--script-trace` | Traffic diagnostics | Shows packets a script sends and receives |
| `--script-timeout` | Time limit | Ends a script that takes too long |
| `--script-updatedb` | Database refresh | Rebuilds the local script database from installed files |
| `-sV` | Version detection | Gives version-aware scripts the context they need |
| `-p` | Port specification | Limits scripts to ports you started in the lab |
| `-oA` | All formats | Saves script output in text and XML |

Category expressions are part of option syntax and must be quoted. `--script "safe and discovery"` selects scripts in both categories; `--script "safe or default"` widens the selection; `--script "safe and not broadcast"` excludes one category. Without quotes the shell may interpret parentheses or special characters before Nmap sees them.

Arguments should be treated as data, not as a place to store secrets. A value placed in `--script-args` appears in process listings and in the `args` attribute of the XML `nmaprun` element. Use dummy values in the lab and never put a real password there. `--script-args-file` keeps the values in a local file, which is easier to review but still not a secret store.

## Verification checklist

Before recording NSE output, verify the following:

1. List installed scripts with `ls /usr/share/nmap/scripts`.
2. Read `nmap --script-help http-title` for each script you plan to run, replacing the name with the script you selected.
3. Confirm the category is safe, default, discovery, or version only.
4. Confirm the target port is open in a baseline scan.
5. Run the script with `-oA` so output is saved in text and XML.
6. Confirm each output line can be attributed to a script id in XML.
7. Check any argument value for real credentials before saving the report.
8. Stop temporary services and restore snapshots.

Step 6 is particularly useful in review. A line of text without its script id is ambiguous, while an XML `script` element carries both `id` and `output`. Reports built from XML are therefore easier to audit.

## Advanced: a reviewed safe-script batch

For a final lab run, combine a reviewed category expression with version detection and a timeout.

```bash
sudo nmap -sV --script "safe and discovery" --script-timeout 30s \
  -p 22,80,8080 192.168.56.20 -oA nmap/nse-reviewed
```

`-sV` provides product context. `--script "safe and discovery"` selects only scripts in both approved categories. `--script-timeout 30s` prevents one stalled script from blocking the run. The backslash continues the command onto the next line. `-p 22,80,8080` limits the target ports and `-oA nmap/nse-reviewed` saves all output.

After the run, list the script ids present in the XML before writing the report:

```bash
grep -o '<script id="[^"]*"' nmap/nse-reviewed.xml | sort -u
```

`grep -o` prints only the matching text, `sort` orders it, and `uniq` is unnecessary here because `sort -u` removes duplicates. The resulting list is the exact set of scripts that produced evidence. Any script named in the report but missing from this list was not run, which is a common review error.

## Cleanup

Stop temporary services, remove any argument file containing dummy values, restore snapshots, and keep the XML for [[Service-Enumeration-Practical]].

## Knowledge check

1. Which three categories are allowed in this path, and why?
2. What does `-sC` run?
3. How do you pass an argument to a script without putting it on the command line?
4. Which XML element holds a script result attached to a port?
5. Why must a report name the script that produced a line of output?

## References

- [Nmap Scripting Engine Documentation](https://nmap.org/book/nse.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap Reference Guide: NSE Script Selection](https://nmap.org/book/man-nse.html) — Nmap Project, current. Accessed 2026-11-25.
- [NSE Usage and Script Categories](https://nmap.org/book/nse-usage.html#nse-categories) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap Script Help and Arguments](https://nmap.org/book/nse-usage.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap XML Output Documentation](https://nmap.org/book/output-formats-xml-output.html) — Nmap Project, current. Accessed 2026-11-25.
- [Lua Official Documentation](https://www.lua.org/docs.html) — Lua Project, current. Accessed 2026-11-25.
- [Python `xml.etree.ElementTree` Documentation](https://docs.python.org/3/library/xml.etree.elementtree.html) — Python Software Foundation, 3.11+. Accessed 2026-11-25.
