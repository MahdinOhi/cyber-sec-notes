---
title: OWASP ZAP Cheat Sheet
module: References and Resources
category: Cheat Sheets
resource_type: cheat-sheet
difficulty: Intermediate
status: ACTIVE
last_verified: 2026-11-27
tags: [cheat-sheet, web-security, proxy, zap, owasp]
url: https://www.zaproxy.org/docs/
related_modules: ["07-Web-Security", "08-Penetration-Testing", "05-Linux-and-Ethical-Hacking-Tools"]
---

# OWASP ZAP Cheat Sheet

> [!info]+ Key idea
>
> OWASP ZAP is a free, open-source web application security scanner. It combines an intercepting proxy, a spider, passive and active scanning, and a REST API. Use it only in a lab or against systems with written permission.

## 1. Topic and purpose

OWASP Zed Attack Proxy, shortened to ZAP, is maintained by the OWASP project. It is written in Java and runs on Windows, macOS, and Linux. The project is free and open source. This makes it a common first scanner for students and small teams.

ZAP has two main roles. First, it acts as a proxy between your browser and a web application. You can inspect and change requests by hand. Second, it automates discovery. The spider follows links to build a map of the site. The passive scanner checks traffic without sending new requests. The active scanner sends crafted requests to look for vulnerabilities.

ZAP also supports automation. You can run it in headless mode or through a REST API. A continuous integration pipeline can start ZAP, scan a test build, and export a report. Keep such scans inside your own environment.

## 2. Prerequisites

- A current Java runtime, or an installer that bundles Java.
- A local lab application such as OWASP Juice Shop, DVWA, or a Web Security Academy lab.
- A browser configured to use the ZAP proxy.
- Basic HTTP knowledge. See `07-Web-Security/` in this vault.
- Written authorization for any target that is not your own lab.

> [!warning]+ Legal boundary
>
> Active scanning sends many requests. It can slow an application or change data. Scan only systems you own or systems where you have explicit written permission.

## 3. Architecture and traffic flow

ZAP starts a local proxy listener. The default port is 8080. The browser sends traffic to ZAP. ZAP forwards it to the target. ZAP stores each request and response in a session. Tools such as the spider and scanners read that session.

```mermaid
flowchart TD
  A["Browser uses proxy 8080"] --> B["ZAP proxy listener"]
  B --> C["Passive scan analyses traffic"]
  C --> D["Spider discovers URLs"]
  D --> E["Active scan tests URLs"]
  E --> F["Alerts appear in the Alerts tab"]
```

The diagram shows the usual order of work. First you browse. Then ZAP analyses what it saw. Then the spider finds more pages. Then the active scanner tests those pages. Alerts collect the results.

## 4. Command and feature summary

| Command or feature | Syntax or location | Purpose |
|---|---|---|
| Start ZAP desktop | `zap.sh` or `zap.bat` | Launch the graphical interface |
| Start daemon | `zap.sh -daemon -port 8090` | Run headless with an API |
| Quick scan | `zap.sh -cmd -quickurl URL -quickout FILE` | Run a simple scan and write a report |
| Set proxy port | `zap.sh -port 8080` | Change the proxy listener port |
| Set API key | `zap.sh -apikey KEY` | Require a key for API calls |
| Spider | right-click site > Attack > Spider | Discover links and forms |
| AJAX Spider | right-click site > Attack > AJAX Spider | Find links rendered by JavaScript |
| Active Scan | right-click site > Attack > Active Scan | Test the site for vulnerabilities |
| Fuzzer | Tools > Fuzzer | Send a list of payloads at one parameter |
| Report | Report > Generate Report | Export alerts to HTML or other formats |

Some flags depend on the installed ZAP version. Check `zap.sh -help` before you use a flag in a script. Treat any flag you have not checked as `UNVERIFIED`.

## 5. Syntax and invocation

```bash
# Start the desktop interface on the default proxy port.
zap.sh

# Start ZAP as a daemon with a REST API on port 8090.
zap.sh -daemon -port 8090 -host 127.0.0.1 -apikey lab-api-key

# Run a quick scan against a local lab and write an HTML report.
zap.sh -cmd -quickurl http://lab-app.local -quickout /labs/zap-report.html

# Start only the proxy without the graphical interface.
zap.sh -daemon -port 8080
```

```text
Browser proxy address:  http://127.0.0.1:8080
ZAP API base URL:       http://127.0.0.1:8090
```

The `-daemon` flag starts ZAP without a desktop window. The `-port` flag sets the API port when used with `-daemon`. The `-host` flag limits which network interface listens. The `-apikey` flag sets a shared secret for API requests. The `-cmd` flag runs a command and then exits. The `-quickurl` flag names the target. The `-quickout` flag names the report file.

## 6. Parameters and settings explained

| Parameter | Example | Meaning |
|---|---|---|
| `-port` | `8090` | API port in daemon mode |
| `-host` | `127.0.0.1` | Bind address for the API |
| `-apikey` | `lab-api-key` | Secret required in the `X-ZAP-API-Key` header |
| `-quickurl` | `http://lab-app.local` | Target of a quick scan |
| `-quickout` | `/labs/report.html` | Output path for the report |
| `-config` | `api.key=lab-api-key` | Set a configuration value directly |
| `-dir` | `/labs/zap-home` | Session directory |

Never use a real secret as an API key in a lab. Store the key in an environment variable in automation. A key on the command line is visible in the process list.

## 7. Practical examples in an authorized lab

### Example A: manual proxy session

1. Start ZAP and accept the default session.
2. Set the browser proxy to `http://127.0.0.1:8080`.
3. Open `http://lab-app.local` in the browser.
4. Look at the Sites tree. The application appears as a node.
5. Expand the node to see requests and parameters.
6. Select a request and view the Request and Response tabs.

### Example B: spider a lab site

1. Right-click the site in the Sites tree.
2. Choose Attack, then Spider.
3. Accept the default scope.
4. Watch the spider add new URLs to the tree.
5. Stop the spider when the request count stops rising.

### Example C: run an active scan

1. Right-click the site.
2. Choose Attack, then Active Scan.
3. Start the scan.
4. Open the Alerts tab when the scan ends.
5. Click an alert to see the request and response that caused it.

### Example D: call the API

```bash
# Replace LAB_KEY with a key generated in your own ZAP instance.
curl -sS -H "X-ZAP-API-Key: LAB_KEY" \
  "http://127.0.0.1:8090/JSON/spider/action/scan/?url=http%3A%2F%2Flab-app.local"
```

The URL-encoded value is the lab address. The response returns a JSON object with a scan id. Use that id to poll the scan status. API paths and parameters change between versions. Confirm them against the official API documentation for your release.

## 8. Output format and interpretation

The Alerts tab lists findings. Each row has a name, risk level, confidence, and URL. Risk levels are Informational, Low, Medium, and High. Confidence describes how sure ZAP is about the finding. A high-risk, high-confidence alert deserves attention first.

The HTML report groups findings by risk. It includes the URL, the evidence, and a description. Read the evidence before you accept an alert. Scanners produce false positives. A reflected parameter is not proof of cross-site scripting unless the script executes.

The Sites tree shows the discovered structure. Grey nodes have been visited. Nodes with a red mark have alerts. Use the tree to spot hidden paths such as `/admin` or `/api`.

## 9. Common errors

| Error or symptom | Likely cause | Fix |
|---|---|---|
| Browser cannot load pages | Proxy address is wrong | Set browser proxy to port 8080 |
| API returns `401 Unauthorized` | Missing or wrong API key | Add the `X-ZAP-API-Key` header |
| Spider finds no links | Site requires login | Add a context and log in through the browser |
| Active scan does nothing | Target out of scope | Add the host to the current context |
| HTTPS warning in browser | ZAP CA certificate not trusted | Install the ZAP root CA in the lab browser |
| ` ERR_NAME_NOT_RESOLVED` | Target host name is wrong | Check the lab host name and DNS |
| Report file is empty | Scan produced no alerts | Confirm the target responded during the scan |

## 10. Troubleshooting

Start with the proxy. Confirm ZAP is listening and the browser uses the same port. Next, confirm traffic appears in the History tab. If it does not, the browser is bypassing the proxy. Check proxy bypass settings for localhost.

For API problems, confirm daemon mode is active. Check the API port with a simple request. Confirm the key value matches the configuration. If the response is HTML rather than JSON, you probably called the desktop port instead of the API port.

For scan problems, check the scope. ZAP will not scan a host outside the current context. Add the lab host to the context. If the application needs a login, use the browser to authenticate first. The session cookies then travel with the scan requests.

## 11. Security considerations

- Run ZAP in a dedicated browser profile. Install the ZAP CA only in that profile.
- Keep the API bound to `127.0.0.1`. A public API port exposes scan control and reports.
- Use a random API key in automation and store it in an environment variable.
- Session files contain cookies and tokens. Delete them after a lab session.
- Limit scan speed to avoid overloading a lab host.
- Do not point automated scans at third-party sites. This includes bug bounty programs unless the scope explicitly allows automated scanning.

## 12. Limitations

ZAP cannot replace manual testing. It misses logic flaws such as broken access control that needs a human decision. The AJAX Spider helps with JavaScript sites but does not cover every framework. Scans against single-page applications often need custom configuration. Active scanning may change data in forms. Use a disposable lab database.

Another limit is time. A full active scan of a large site can take hours. Break the work into sections and scan each section in turn. Record the time and the settings you used. That record makes results repeatable. When you compare two scans, keep the settings the same.

## 13. A repeatable learning workflow

1. Create a clean ZAP session.
2. Browse the lab site through the proxy.
3. Review the Sites tree and History tab.
4. Run the passive scan and read its alerts.
5. Run the spider and confirm the new URLs.
6. Run an active scan on one small section first.
7. Verify each alert by hand in Repeater or the browser.
8. Export a report and write your own short summary.

Work in this order to learn what the tool finds and why. Manual verification is the skill that matters most. The report is a record, not a conclusion.

## 14. Key terms

A spider is a tool that follows links to discover pages. A passive scan reads traffic that already exists. An active scan sends new requests to test behaviour. A context is a group of sites and settings that define a test scope. A session is the saved record of a ZAP test. An alert is a possible vulnerability reported by ZAP. A false positive is an alert that is not a real issue.

A fuzzer is a tool that replaces a parameter with many values. A payload is one value in a fuzz list. A risk level describes how serious an alert may be. Confidence describes how certain the tool is. A root certificate is a file that lets ZAP present certificates for HTTPS sites. Keep these terms clear when you write a test report.

## References

- [OWASP ZAP Documentation](https://www.zaproxy.org/docs/) — OWASP ZAP Project. Accessed 2026-11-27.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. URL not fetched during this session, marked `UNVERIFIED`.

Related vault paths: `07-Web-Security/`, `08-Penetration-Testing/`, `15-References-and-Resources/Cheat-Sheets/Burp-Suite-Cheat-Sheet.md`.
