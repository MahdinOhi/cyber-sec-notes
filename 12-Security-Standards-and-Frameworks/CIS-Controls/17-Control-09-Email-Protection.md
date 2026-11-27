---
title: CIS Control 9 — Email and Web Browser Protections
module: Security Standards and Frameworks
category: CIS Controls
difficulty: Intermediate
tags:
  - cis-control-09
  - email-security
  - browser-security
  - phishing
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.cisecurity.org/controls/cis-controls-list
  - https://www.cisecurity.org/controls/v8-1
---

# CIS Control 9: Email and Web Browser Protections

> [!info]+ Key idea
>
> CIS Control 9 asks an organization to improve protections and detections of threats from email and web vectors. These channels let attackers manipulate human behavior through direct engagement.

> [!note]+ Naming note
>
> The file name uses the shorter label "Email Protection." The official v8.1 name is Email and Web Browser Protections. This note covers both email and browser defenses.

## Purpose and scope

The official description of Control 9 asks the organization to improve protections and detections of threats from email and web vectors. The reason is stated directly in the official text: these are opportunities for attackers to manipulate human behavior through direct engagement.

Email and browsers are the main paths for phishing. A phishing message may carry a malicious attachment, a link to a fake login page, or a request to approve a payment. A browser may load a malicious script or a drive-by download.

The Control covers technical filtering, configuration, and detection. It does not replace user training, which belongs to Control 14. The two work together. Filters reduce exposure; trained users report what gets through.

## Threat scenarios

1. A message spoofing a manager asks an employee to buy gift cards. The employee complies.
2. A malicious attachment uses a macro to run code. Email filtering does not block macros.
3. A link points to a look-alike domain that harvests credentials.
4. A compromised legitimate domain sends mail that passes basic checks.
5. A browser extension reads session tokens from a web application.
6. A user visits a legitimate site that serves a malicious advertisement.

Control 9 reduces these paths through authentication checks, content filtering, browser hardening, and reporting mechanisms.

## Technical requirements

The official safeguards group into themes. The table describes them in original words.

| Theme | Requirement in original words | Typical evidence |
|---|---|---|
| Establish | Maintain email and browser protection standards | Approved policy |
| Authenticate | Use email authentication mechanisms | DNS records and mail logs |
| Filter | Block malicious attachments and links | Gateway configuration |
| Protect browser | Harden browser settings | Policy export |
| Detect | Detect and quarantine suspicious messages | Quarantine report |
| Report | Give users a report button | Report metrics |
| Update | Keep filters and browsers current | Patch records |

The official document gives numeric identifiers. This note does not reproduce them.

### Email authentication

Three mechanisms help validate sender identity.

- SPF, Sender Policy Framework, publishes which servers may send mail for a domain.
- DKIM, DomainKeys Identified Mail, adds a cryptographic signature to messages.
- DMARC, Domain-based Message Authentication Reporting and Conformance, tells receivers how to handle messages that fail SPF or DKIM.

These mechanisms reduce spoofing. They do not prove that a sender is trustworthy. A compromised legitimate account can pass all three.

A synthetic DNS record set follows.

```text
example-lab.example.  TXT  "v=spf1 include:synthetic-mail.example -all"
selector1._domainkey.example-lab.example. TXT "v=DKIM1; k=rsa; p=SYNTHETIC_PUBLIC_KEY"
_dmarc.example-lab.example. TXT "v=DMARC1; p=quarantine; rua=mailto:dmarc@synthetic-mail.example"
```

The values are synthetic. Never publish a real private key.

### Browser hardening

Useful browser controls include the following.

- Block or tightly control extensions.
- Disable automatic downloads from untrusted sites.
- Enforce safe browsing features where available.
- Keep the browser and plugins patched.
- Restrict access to internal applications from unmanaged devices.
- Use separate profiles for administrative work.

## Architecture and workflow

```mermaid
flowchart TD
  A["Inbound email"] --> B["SPF DKIM DMARC checks"]
  B --> C["Attachment and link analysis"]
  C --> D{"Suspicious?"}
  D -->|"yes"| E["Quarantine"]
  D -->|"no"| F["Deliver"]
  F --> G["User review"]
  G --> H["Report button"]
  H --> I["Security review"]
  I --> E
  E --> J["Purge matching messages"]
```

The diagram shows that user reporting feeds back into quarantining. A single reported message may reveal a campaign affecting many mailboxes.

## Implementation steps

1. Define accepted email authentication policy for owned domains.
2. Publish SPF, DKIM, and DMARC records.
3. Configure gateway filtering for attachments and links.
4. Enable quarantining with a release workflow.
5. Harden browsers through central policy.
6. Limit browser extensions to an approved list.
7. Deploy a user report button.
8. Create a triage process for reported messages.
9. Search and purge matching mail after a campaign is confirmed.
10. Report metrics monthly.

Step 5 is often overlooked. A strong email gateway does not protect against a malicious site reached through a browser.

## Tools

| Tool category | Example | Role |
|---|---|---|
| Secure email gateway | Gateway product | Filter messages |
| Email authentication | DNS records | Validate sender domain |
| Browser policy | Group Policy, MDM, enterprise policy | Enforce settings |
| Sandboxing | Attachment analysis service | Detonate suspicious files |
| User reporting | Report button and mailbox | Collect reports |
| Threat intelligence | Feed of malicious domains | Update filters |

## Linux implementation

The following Bash script checks whether a synthetic domain publishes the three email authentication records using `dig`. It is a lab exercise against a domain you control.

```bash
#!/usr/bin/env bash
# Check published email authentication records for a lab domain.
set -uo pipefail

DOMAIN="${1:-example-lab.example}"

for name in "$DOMAIN" "selector1._domainkey.$DOMAIN" "_dmarc.$DOMAIN"; do
  printf '\n%s\n' "$name"
  dig +short TXT "$name" 2>/dev/null || printf 'query failed\n'
done
```

Purpose. The script displays TXT records relevant to SPF, DKIM, and DMARC. Prerequisites. A Linux lab host with `dig` from the DNS utils package. Dependencies. `dnsutils` or equivalent. Installation. Install with your package manager, for example `apt-get install dnsutils` in a lab. Explanation. The loop queries three names. The first normally holds SPF, the second DKIM, and the third DMARC. Execution. Run `./check_mail_auth.sh example-lab.example`. Expected output. Three sections with TXT strings or empty results. Error handling. `||` prints a message if the query fails. Security considerations. Query only domains you are authorized to inspect. The script sends DNS queries to the configured resolver. Limitations. The script does not validate record syntax or alignment. Validation. Publish a synthetic SPF record on a lab domain and confirm it appears. Code status: NOT_TESTED.

## Windows implementation

PowerShell can check the browser version and a policy value on a lab host.

```powershell
# Check browser readiness and a synthetic policy value.
$browsers = @(
  "${env:ProgramFiles}\Google\Chrome\Application\chrome.exe",
  "${env:ProgramFiles(x86)}\Microsoft\Edge\Application\msedge.exe"
)
foreach ($path in $browsers) {
  if (Test-Path $path) {
    (Get-Item $path).VersionInfo | Select-Object FileDescription, FileVersion
  }
}
```

Run it with a normal user account. Extend with enterprise policy checks in a managed lab. Patch status matters more than the presence of a policy.

## Cloud implementation

Cloud email services provide native authentication and filtering. A synthetic policy record follows.

```json
{
  "domain": "synthetic-lab.example",
  "spf": "enforced",
  "dkim": "enforced",
  "dmarc": "quarantine",
  "attachment_filtering": true,
  "link_rewriting": true,
  "user_reporting": true
}
```

Use real provider settings for production. Keep credentials in a secrets store.

## Verification and monitoring

Verification includes a deliberate test in a lab. Send a synthetic message that fails authentication and confirm quarantine. Send a legitimate message and confirm delivery.

Monitoring should track four metrics.

- Percentage of inbound mail passing authentication.
- Number of reported phishing messages.
- Time from report to purge.
- Browser patch compliance.

A sudden drop in authentication failures may mean a filter was misconfigured rather than that attacks stopped.

> [!warning]+ Do not test real users without approval
>
> Phishing simulations need authorization, a scope, and a support plan. Run them only in an approved program.

## Common mistakes

- Publishing SPF without DMARC and expecting spoofing to stop.
- Ignoring the browser part of the Control.
- Letting users install any extension.
- Creating alerts that nobody triages.
- Treating a report button as a replacement for filtering.

## Limitations

Technical controls cannot stop all social engineering. A convincing message from a compromised partner may pass every check. Control 14 trains people, and Control 17 handles incidents when prevention fails.

## Related controls

Control 2 covers browser software inventory. Control 4 hardens browser configuration. Control 10 blocks malware from attachments. Control 14 trains users. Control 16 secures web applications. Control 17 handles incidents.

Read [[10-Control-02-Software-Inventory]], [[18-Control-10-Data-Protection]], [[26-Control-18-Security-Awareness-Training]], and [[25-Control-17-Application-Security]] in this domain.

## Advanced email and browser operations

### DMARC deployment in phases

A DMARC policy can be deployed gradually. A monitoring-only policy collects reports without changing delivery. A quarantine policy sends suspicious mail to a quarantine folder. A reject policy refuses the message.

A sensible sequence follows.

1. Publish SPF and DKIM correctly.
2. Start DMARC with monitoring only.
3. Read reports and find legitimate senders that fail.
4. Fix authentication for those senders.
5. Move to quarantine.
6. Move to reject when false positives are low.

Moving too quickly blocks legitimate business mail. The report phase is not wasted time. It reveals every service that sends mail on the organization's behalf.

### Attachment and link strategy

Attachment filtering can block by file type, by reputation, or by detonation. Blocking all macros is simple but may break workflows. A safer approach blocks macros from the internet and allows them for trusted internal documents.

Link rewriting checks clicked URLs at click time. It protects against a link that was benign when delivered and turned malicious later. It also creates a useful report source.

### Browser policy management

Browser settings should be delivered centrally. Local settings drift. A managed policy can enforce extension allowlists, download restrictions, and updates.

A synthetic browser policy record follows.

```json
{
  "profile": "synthetic-workstation",
  "extension_mode": "allowlist-only",
  "download_restriction": "block-untrusted",
  "update": "automatic",
  "report_url": "internal-report-endpoint"
}
```

Use real vendor policy keys in production.

### User reporting quality

A report button is valuable only if reports reach a triage queue. Define who reviews them and within what time. Give reporters a short confirmation. A quick acknowledgement encourages future reports.

Measure the time from report to purge. A fast purge protects other users who received the same message.

## References

- [The 18 CIS Critical Security Controls](https://www.cisecurity.org/controls/cis-controls-list) — Center for Internet Security. Accessed 2026-11-27.
- [CIS Controls Version 8.1](https://www.cisecurity.org/controls/v8-1) — Center for Internet Security. Accessed 2026-11-27.
- [RFC 7208 — Sender Policy Framework](https://www.rfc-editor.org/rfc/rfc7208) — IETF. Accessed 2026-11-27.
- [RFC 6376 — DKIM](https://www.rfc-editor.org/rfc/rfc6376) — IETF. Accessed 2026-11-27.
- [RFC 7489 — DMARC](https://www.rfc-editor.org/rfc/rfc7489) — IETF. Accessed 2026-11-27.
- [dig manual](https://www.isc.org/docs/dig/) — Internet Systems Consortium. Accessed 2026-11-27.
