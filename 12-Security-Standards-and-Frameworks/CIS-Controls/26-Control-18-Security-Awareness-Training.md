---
title: CIS Control 18 — Penetration Testing
module: Security Standards and Frameworks
category: CIS Controls
difficulty: Intermediate
tags:
  - cis-control-18
  - penetration-testing
  - red-team
  - validation
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.cisecurity.org/controls/cis-controls-list
  - https://www.cisecurity.org/controls/v8-1
---

# CIS Control 18: Penetration Testing

> [!info]+ Key idea
>
> CIS Control 18 asks an organization to test the effectiveness and resiliency of its assets by identifying and exploiting weaknesses in people, processes, and technology, and by simulating attacker objectives and actions.

> [!note]+ Naming note
>
> The file name uses the earlier label "Security Awareness Training." In v8.1, Control 18 is Penetration Testing. Security Awareness and Skills Training is official Control 14 and is covered in [[22-Control-14-Incident-Response]].

## Purpose and scope

The official description of Control 18 asks the organization to test effectiveness and resiliency through identifying and exploiting weaknesses in controls. The weaknesses may be in people, processes, or technology. The test simulates the objectives and actions of an attacker.

Penetration testing is different from vulnerability scanning. A scanner reports possible weaknesses. A penetration test demonstrates whether a weakness can be used to achieve an objective. It answers "so what?"

The Control sits last because it validates the others. A test can reveal that an inventory is incomplete, a configuration is weak, or a response plan fails.

> [!warning]+ Authorization is mandatory
>
> Perform penetration testing only in authorized environments with written scope, rules of engagement, and a stop condition. Never test systems you do not own without explicit permission.

## Test types

| Type | Scope | Typical goal |
|---|---|---|
| External network test | Internet-facing assets | Find entry points |
| Internal network test | Internal segments | Simulate an insider or compromised host |
| Web application test | One application | Find exploitable flaws |
| Wireless test | Wi-Fi environment | Find rogue access points and weak settings |
| Social engineering test | People and processes | Test reporting and verification |
| Physical test | Facilities | Test physical controls |
| Red team exercise | Objectives across the enterprise | Test detection and response |

Each type needs its own rules of engagement. A red team exercise is broader and should be coordinated with the blue team or deliberately run with defined blindness.

## Threat scenarios addressed

1. A scanner reports a medium-severity flaw. A tester chains it with a configuration issue and reaches a database.
2. A firewall appears correct on paper. A tester finds a path through a forgotten management network.
3. An alert rule exists but never fires during a simulated attack.
4. A user reports phishing quickly. A social engineering test confirms the process works.
5. A backup is restored during an exercise and found to be incomplete.

A test can produce uncomfortable findings. That is the point.

## Technical requirements

The official safeguards group into themes. The table describes them in original words.

| Theme | Requirement in original words | Typical evidence |
|---|---|---|
| Establish | Maintain a penetration testing program | Approved program document |
| Scope | Define scope and rules of engagement | Signed rules document |
| Authorize | Obtain written authorization | Authorization record |
| Plan | Define objectives and schedule | Test plan |
| Execute | Perform authorized testing | Test notes |
| Report | Document findings and evidence | Final report |
| Remediate | Fix confirmed weaknesses | Ticket history |
| Retest | Verify remediation | Retest report |
| Learn | Update controls from results | Change record |

The official document supplies numeric identifiers. This note does not reproduce them.

### Rules of engagement

A rules document should state the following.

- Systems and networks in scope.
- Explicitly excluded systems.
- Allowed techniques and tools.
- Prohibited techniques, such as denial of service.
- Testing windows.
- Emergency contact and stop condition.
- Data handling rules.
- Who may authorize changes during the test.

The stop condition matters. If a production system becomes unstable, testing stops immediately.

```mermaid
flowchart TD
  A["Define objective"] --> B["Write rules of engagement"]
  B --> C["Obtain authorization"]
  C --> D["Reconnaissance in scope"]
  D --> E["Exploit and validate"]
  E --> F["Document evidence"]
  F --> G["Report findings"]
  G --> H["Remediate"]
  H --> I["Retest"]
  I --> J["Update controls"]
```

The loop ends with control updates. A test that produces a report but no change has limited value.

## Implementation steps

1. Define objectives based on risk.
2. Choose the test type.
3. Write rules of engagement.
4. Obtain written authorization.
5. Assemble the test team.
6. Perform the test within scope.
7. Validate each finding carefully.
8. Write a report with evidence and impact.
9. Route findings to owners.
10. Retest after remediation.

Step 7 prevents false findings. A theoretical issue is not the same as an exploited weakness.

## Tools

| Tool category | Example | Role |
|---|---|---|
| Scanning | Nmap, OpenVAS | Map and find weaknesses |
| Web testing | OWASP ZAP | Test applications |
| Exploitation framework | Metasploit Framework | Validate exploitability |
| Password testing | Approved offline tools | Test credential strength |
| Reporting | Markdown or PDF template | Record findings |
| Evidence | Screenshots and logs | Support findings |

Use tools only inside the authorized scope. Keep versions and configurations recorded so the test can be repeated.

## Linux implementation

The following Bash script performs a safe port check against a single synthetic lab address. It demonstrates scope discipline rather than exploitation.

```bash
#!/usr/bin/env bash
# Check a single authorized lab host for open common ports.
set -euo pipefail

TARGET="${1:-192.0.2.10}"
command -v nc >/dev/null 2>&1 || { printf 'netcat not installed\n'; exit 1; }

for port in 22 80 443; do
  if nc -z -w 2 "$TARGET" "$port" 2>/dev/null; then
    printf '%s open\n' "$port"
  else
    printf '%s closed or filtered\n' "$port"
  fi
done
```

Purpose. The script checks three ports on one host. Prerequisites. A Linux lab host with `nc`. Dependencies. netcat. Installation. Install with your package manager in the lab. Explanation. `nc -z` performs a zero-I/O port check. `-w 2` sets a timeout. The loop covers common service ports. Execution. Run `./check_ports.sh 192.0.2.10` against a lab host. The address is from a documentation range. Expected output. Three lines reporting open or closed. Error handling. The script exits if netcat is missing. Security considerations. Test only authorized systems. Do not scan external addresses. Limitations. A closed result may mean a firewall rather than no service. Validation. Start a lab web server on port 80 and confirm the result changes. Code status: NOT_TESTED.

## Windows implementation

PowerShell can check a local listening port.

```powershell
# Show listening TCP ports on a Windows lab host.
Get-NetTCPConnection -State Listen |
  Select-Object LocalAddress, LocalPort, OwningProcess |
  Sort-Object LocalPort |
  Format-Table -AutoSize
```

Run it on a lab host. Use the result to understand the local attack surface. Do not probe other hosts without authorization.

## Cloud implementation

Cloud penetration testing requires provider policy compliance. Some providers require notification or prohibit certain tests. Check the current provider policy before testing. A synthetic test record follows.

```json
{
  "test_id": "synthetic-test-001",
  "scope": "synthetic-lab-account",
  "excluded": ["production-billing"],
  "window": "2026-11-27T02:00:00Z/04:00:00Z",
  "techniques": ["port-check", "configuration-review"],
  "stop_contact": "lab-owner",
  "status": "authorized"
}
```

Use real provider rules for production. Keep credentials out of the record.

## Verification and monitoring

Verification has two meanings. First, confirm findings with evidence. Second, retest after fixes.

Monitoring during a test should watch system health. If a service degrades, invoke the stop condition. After the test, compare detection logs with the test timeline. Any action that produced no alert is a detection gap.

> [!note]+ Blue team value
>
> A penetration test is also a detection test. Give the defenders the timeline afterward and ask which actions they saw.

## Common mistakes

- Testing without written authorization.
- Expanding scope during a test.
- Reporting theoretical issues as confirmed.
- Ignoring provider rules for cloud testing.
- Failing to retest after remediation.

## Limitations

A test is a sample in time. It cannot prove absence of flaws. A red team may miss a weakness that another tester would find. Treat results as evidence of what was tried, not a guarantee of security.

## Related controls

Control 7 identifies known weaknesses. Control 12 and Control 13 define network defense. Control 17 provides the response process. Control 16 supplies application context.

Read [[15-Control-07-Continuous-Monitoring]], [[20-Control-12-Boundary-Protection]], [[21-Control-13-Data-Recovery]], and [[25-Control-17-Application-Security]] in this domain.

## Advanced testing operations

### Writing rules of engagement

Rules of engagement are the most important document in a test. They prevent accidental damage and scope disputes. A good document is short enough to read under pressure.

It should name the following.

- Assets explicitly in scope.
- Assets explicitly excluded.
- Techniques allowed and prohibited.
- Testing windows.
- Emergency contacts.
- Stop conditions.
- Handling of discovered data.
- Reporting deadlines.

A test that discovers an unexpected in-scope system does not automatically expand scope. Expansion requires written approval.

### Objective-based testing

An objective-based test asks a question rather than listing targets. For example: can an external actor reach a customer record starting from an internet-facing service? The tester chooses the path. This approach better simulates an attacker.

Objective-based tests need careful rules because the tester may touch many systems. Define boundaries clearly.

### Validating findings

A finding should include evidence that a defender can understand. A screenshot, a request and response pair, or a command transcript is useful. A claim without evidence invites dispute.

Classify findings by impact, not only by severity score. A chain of two medium issues that exposes data matters more than an isolated high issue on an isolated host.

### Detection validation

Share the test timeline with the blue team after the exercise. Ask which actions were visible. Any action with no corresponding alert becomes a detection gap. Feed that gap into Control 13.

### Retesting

Retesting verifies that remediation worked. It should use the same method as the original test. A different tool or a different tester may miss the issue. Record the retest result and close the finding only after verification.

### Provider rules

Cloud providers may require notice before testing. Some prohibit certain techniques. Read the current provider policy and follow it. A test that violates provider terms can suspend the account.

## References

- [The 18 CIS Critical Security Controls](https://www.cisecurity.org/controls/cis-controls-list) — Center for Internet Security. Accessed 2026-11-27.
- [CIS Controls Version 8.1](https://www.cisecurity.org/controls/v8-1) — Center for Internet Security. Accessed 2026-11-27.
- [NIST SP 800-115](https://csrc.nist.gov/pubs/sp/800/115/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP Foundation. Accessed 2026-11-27.
- [Nmap Reference Guide](https://nmap.org/book/man.html) — Nmap Project. Accessed 2026-11-27.
- [Microsoft Get-NetTCPConnection documentation](https://learn.microsoft.com/en-us/powershell/module/nettcpip/get-nettcpconnection) — Microsoft. Accessed 2026-11-27.
