---
title: Privilege Elevation
module: Identity and Access Management
category: Privileged Access Management
difficulty: Intermediate
tags:
  - privileged-access-management
  - privilege-elevation
  - sudo
  - least-privilege
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - sudoers manual
  - Microsoft Learn: User Account Control
---

# Privilege Elevation

> [!info]+ Key idea
>
> Privilege elevation is the act of moving from a lower level of access to a higher one for a specific task. Secure elevation is explicit, limited in scope and time, authenticated, and recorded. The goal is to let people do privileged work without leaving them permanently privileged.

> [!warning]+ Authorized practice
>
> All accounts and commands in this note are synthetic and intended for an isolated lab. Never use real production credentials, and never paste actual elevated commands from a live environment into notes.

## Introduction

Privilege elevation happens whenever a subject gains rights it did not have a moment earlier. A user signs in as an ordinary person, then runs a tool that grants administrator rights for one command. A program starts with the rights of its caller, then requests a higher integrity level. A cloud operator assumes a role that permits changes for one hour. All of these are elevation events.

Elevation is not inherently malicious. It exists because permanent high privilege is worse. If an account is always an administrator, any compromise of that account is immediately catastrophic. If the account is ordinary most of the time and becomes powerful only for an approved task, an attacker who steals the ordinary credential gains little. Elevation therefore reduces the average privilege level of an environment while still allowing necessary work.

Two kinds of elevation are usually distinguished. Vertical elevation means moving to a higher privilege level, such as a standard user becoming an administrator. Horizontal elevation means moving sideways to a different account or system at a similar privilege level, such as using a credential on a second server. PAM primarily controls vertical elevation, but horizontal movement is what makes stolen privileged credentials so dangerous.

Elevation can also be explicit or implicit. Explicit elevation requires a deliberate action, such as typing a command or approving a prompt. Implicit elevation happens without a separate decision, for example when a program inherits a parent process's administrative token. Secure designs prefer explicit elevation because it creates a decision point that can be authenticated and logged.

## Why elevation exists and what it must achieve

Systems need elevation for ordinary operations. Installing software, changing a network setting, restarting a privileged service, and creating an account all require rights that normal users should not hold. If elevation did not exist, organizations would either give everyone full rights or block legitimate work.

A secure elevation mechanism should achieve five things. It should verify who is asking. It should decide whether the request is allowed under policy. It should grant only the rights required for the task. It should end the grant automatically. It should produce a record that survives later tampering. These five properties appear again in just-in-time access and just-enough-administration, which are the two patterns built on elevation.

> [!note]+ Relationship to other patterns
>
> Just-in-time access controls when elevation is allowed. Just-enough-administration controls how much privilege is granted. This note focuses on the act of elevation itself. See `[[05-Just-in-Time-Access]]` and `[[06-Just-Enough-Administration]]`.

## Elevation mechanisms

Different platforms offer different mechanisms. The table below compares the most common ones.

| Mechanism | Platform | Grant scope | Authentication | Typical log source |
|---|---|---|---|---|
| `sudo` | Linux and macOS | One command or a defined set | User password or MFA | sudo log or syslog |
| `su` or `runas` | Unix-like and Windows | A different user context | Target account password | Authentication log |
| User Account Control | Windows | Elevated token for a process | Consent prompt or credentials | Windows security log |
| Group membership change | Directory | Rights of the group | Administrative action | Directory change log |
| Role assumption | Cloud platforms | Role permissions for a session | Identity plus policy | Cloud audit log |
| Set-user-identifier program | Unix-like | Rights of the file owner | None at launch | Application log |
| PAM gateway session | Cross-platform | Rights defined by policy | MFA plus approval | PAM session record |

`sudo` is the most common elevation tool on Unix-like systems. It reads rules from the sudoers configuration, which defines who may run which commands as which target user. Good rules name exact commands and avoid broad wildcards. The authoritative syntax reference is the sudoers manual, listed in the references.

User Account Control, shortened to UAC, is the Windows mechanism that separates standard and elevated tokens. When a process requests elevation, the operating system asks for consent or credentials, and the user sees a prompt. A key design point is that the prompt must appear on a secure desktop so that other processes cannot simulate it. Administrator accounts still run most applications with a standard token until elevation is requested explicitly.

Role assumption in cloud platforms is an elevation mechanism for application programming interfaces. An identity requests a role, the platform evaluates a trust policy, and temporary credentials are issued. This is a strong pattern because the credentials expire automatically and every assumption is recorded in the cloud audit log.

## Architecture of a controlled elevation

The diagram below shows the decision path for a privileged request. It is a generic reference design.

```mermaid
flowchart TD
  U["User requests elevated task"] --> C["Client or workstation captures request"]
  C --> P["Policy engine evaluates rules"]
  P --> A{"Is elevation allowed"}
  A -->|No| D["Deny and write decision log"]
  A -->|Yes| M["Require authentication proof"]
  M --> G["Grant minimal role for bounded window"]
  G --> E["Execute command through gateway"]
  E --> R["Record command and result"]
  R --> X["Expire grant automatically"]
```

The flow begins with a request, not with a credential. The policy engine decides before any elevated right is granted. If the answer is no, the denial is logged, which is useful for detecting probing. If the answer is yes, a fresh authentication proof is required. This prevents someone from leaving an unlocked workstation and returning later to find elevation still available. The grant is minimal and bounded, execution is mediated, and expiry is automatic. Notice that logging surrounds the whole flow: both decisions and actions are recorded.

## Practical example: a narrow sudoers rule

This example shows a synthetic sudoers rule set for a lab host. It grants one specific maintenance capability and nothing more.

Purpose: demonstrate least-privilege elevation on a Linux lab host.

Prerequisites: a Linux lab host, root access for initial configuration, and a synthetic user named `lab-op-01`. Do not apply to production.

Dependencies and installation: sudo is installed by default on most Linux distributions. Edit rules with `visudo`, which checks syntax before saving.

```text
# /etc/sudoers.d/lab-maintenance  (synthetic lab rule file)
# Never place real production rules or secrets in notes.
Defaults:lab-op-01 timestamp_timeout=5

lab-op-01 ALL=(root) /usr/bin/systemctl restart lab-web.service
lab-op-01 ALL=(root) /usr/bin/tail /var/log/lab-web/service.log
```

Explanation of the rules. The `Defaults` line sets the authentication timestamp to five minutes, so the user must re-authenticate for later commands instead of relying on a long-lived cached grant. The first rule permits exactly one command: restarting the synthetic `lab-web` service as root. The second rule permits reading one log file. There is no wildcard and no general shell access. A user who needs another command must request a rule change, which creates a review opportunity.

Execution. An authorized lab operator runs `sudo systemctl restart lab-web.service` and authenticates. To inspect effective rules, the user runs `sudo -l`.

Expected output format. `sudo -l` lists the commands the user may run and any defaults that apply. The exact text depends on the local sudo version, so no captured output is shown. This configuration is NOT_TESTED; treat displayed results as illustrative until you apply it in your own lab.

Error handling. A rule with a typo is rejected by `visudo`, which is why direct file editing is discouraged. A command outside the rule produces a denial message and, on most systems, a log entry. That denial is useful evidence of either a mistake or probing.

Security considerations. Avoid wildcards such as `/bin/*` because they often allow unintended commands. Avoid granting shell access, because a shell can run anything. Remember that a command permitted by sudo may itself have options that lead to broader access; read the documentation for each permitted binary.

Limitations. sudoers controls command execution, not all privileged actions. A user with permission to restart a service might influence that service through configuration files the user can edit. Elevation rules must be reviewed together with file permissions.

Testing. In the lab, confirm that the permitted restart command succeeds. Confirm that a similar command such as restarting a different service is denied. Confirm that after five minutes the user is prompted again.

## Security analysis

Assets. The elevation policy, the authentication proof, the granted token, and the execution record are the assets.

Threats. An attacker may reuse a cached elevation grant, trick a user into approving a prompt, exploit a wildcard rule, or race a time window. A malicious process may attempt to inject commands into an elevated session. An insider may request elevation under a false pretext.

Trust boundaries. Boundaries exist between the workstation and the policy engine, between the policy engine and the grant service, and between the elevated process and the audit store. The secure desktop used by UAC is itself a trust boundary because it separates the prompt from ordinary applications.

STRIDE summary. Spoofing is addressed by fresh authentication and phishing-resistant methods. Tampering with policy is addressed by change control and signed configuration. Repudiation is addressed by command logging tied to the individual. Information disclosure is addressed by not showing secrets in prompts or logs. Denial of service is addressed by availability planning for the policy engine. Elevation of privilege is the very function being controlled, so the central question is whether the grant is narrower than the request.

Residual risks. A user with a legitimate grant can still misuse it. A compromised privileged process can act during its window. A policy engine outage may create pressure to bypass controls. These risks are handled with monitoring, short windows, and a tested emergency path.

## Common mistakes

Mistake one: granting broad group membership instead of a narrow rule. Group membership is easy but gives the user every right of the group at all times.

Mistake two: long cached elevation timers. A cache that lasts hours turns an unlocked workstation into a privileged workstation.

Mistake three: confusing a prompt with authorization. A prompt confirms a human is present; it does not confirm the request is appropriate. Policy must decide that separately.

Mistake four: ignoring inherited privileges. A process may carry privileges from its parent, so elevation rules alone do not describe the real access level.

Mistake five: failing to log denials. Denials reveal probing and misconfiguration, and they should be retained like successes.

## Advanced considerations

Windows provides finer controls through privilege assignment and integrity levels. A process with medium integrity cannot write to a high-integrity object without elevation. User Account Control filters administrator tokens so that most applications start without full rights. Understanding this model helps explain why some Windows tasks prompt and others do not; Microsoft documentation is the authoritative source.

Cloud role assumption adds a policy dimension. Trust policies decide which identities may assume a role, and permission policies decide what the role can do. Both must be correct. A common error is a trust policy that allows any principal in the tenant to assume an administrative role.

Elevation also interacts with session isolation. If an administrator elevates from a workstation used for email and browsing, the elevated process shares an environment with untrusted content. A privileged access workstation removes that exposure; see `[[24-Session-Isolation]]`.

At scale, elevation decisions move into policy as code. Rules are stored in version control, reviewed like software, and deployed automatically. This reduces drift between systems and gives auditors a clear history of policy changes.

## Background: how elevation controls evolved

Elevation controls have changed significantly over time. In the earliest multi-user systems, a user who needed to perform an administrative task simply signed in as the superuser. The superuser password was shared among a small group of trusted operators. This worked when the group was small and systems were few, but it provided no way to tell which operator performed a given action.

The next step was the `su` command, which allowed a user to switch to another account after entering that account's password. This improved attribution slightly but still required sharing the target password. The introduction of `sudo` changed the model. A user authenticated with their own password, and the system decided which commands they could run as another user. This was the first widely used mechanism that combined personal authentication with a command-level policy.

Windows took a different route. Early versions gave administrator group members full rights at all times. User Account Control was introduced to split the administrator token into a standard token and an elevated token. Applications start with the standard token, and an explicit consent or credential prompt is required for elevation. The secure desktop on which the prompt appears is a deliberate defence against programs that try to imitate the prompt.

Cloud platforms added a third model. Because infrastructure is managed through application programming interfaces rather than interactive shells, elevation became a matter of assuming a role. A workload or user presents an identity, the platform evaluates a trust policy, and short-lived credentials are issued for the role. This model removes a static privileged password entirely and is now the preferred pattern for cloud administration.

Across all these generations, the direction is consistent. Controls moved from shared secrets to personal authentication, from broad rights to command or resource scopes, and from permanent grants to bounded ones. Understanding this history makes current PAM designs easier to read: every product feature is an attempt to implement one of these shifts.

## Windows elevation internals

User Account Control is often misunderstood as a simple warning prompt. It is more than that. When an administrator signs in, the operating system creates two access tokens for the session. The filtered token has standard user rights, and the full token has administrator rights. Applications launched by default receive the filtered token. When an application requests elevation, the system presents a consent prompt on a secure desktop. If consent is given, the full token is used for that process.

The secure desktop matters because it isolates the prompt from other applications. A malicious program running with standard rights cannot easily draw over the prompt or read the keystrokes entered there. This is a concrete example of session isolation applied inside the operating system; see `[[24-Session-Isolation]]` for the broader pattern.

Integrity levels add another layer. Objects and processes are assigned levels such as low, medium, high, and system. A process at medium integrity cannot write to a high-integrity object without elevation. This prevents a compromised ordinary application from modifying a protected system setting even before access control lists are considered.

A common operational issue is that some legacy software assumes it always runs with full rights. When User Account Control is enabled, such software fails. The correct response is to update the software or grant a narrow compatibility setting, not to disable User Account Control globally. Disabling it returns every administrator process to full rights and undoes the separation that the feature provides.

## Practical example: evaluating elevation rules in Python

The following example implements a small elevation policy evaluator. It checks a synthetic request against a list of allowed commands before granting a hypothetical elevated session. It grants nothing and reads no secrets.

Purpose: show how an elevation policy turns a request into an allow or deny decision.

Prerequisites: Python 3.10 or newer and a lab directory.

Dependencies and installation: uses only the standard library, so no installation step is required.

```python
#!/usr/bin/env python3
"""Evaluate a synthetic elevation request against a command allow-list."""
import json
import os
import sys

ALLOWED = {
    "restart_service": {"lab-web", "lab-api"},
    "read_log": {"lab-web", "lab-api"},
}


def decide(request):
    """Return an allow or deny decision with a reason."""
    action = request.get("action")
    target = request.get("target")
    if action not in ALLOWED:
        return False, "action not in allow-list"
    if target not in ALLOWED[action]:
        return False, "target not permitted for this action"
    if not request.get("reason", "").strip():
        return False, "reason required"
    return True, "within policy"


def main():
    path = os.environ.get("PAM_ELEVATION_REQUEST")
    if not path:
        print("Set PAM_ELEVATION_REQUEST to a synthetic JSON path")
        return 2
    with open(path, encoding="utf-8") as handle:
        request = json.load(handle)
    allowed, reason = decide(request)
    print(f"decision: {'allow' if allowed else 'deny'}")
    print(f"reason: {reason}")
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

Explanation of the code. `ALLOWED` maps each permitted action to a set of permitted synthetic targets. `decide` checks the action, then the target, then the presence of a reason. The order matters: an unknown action is rejected before any target is considered. `main` loads a JSON request from an environment variable and prints a decision. No elevated action is actually performed.

Execution. Create a synthetic JSON file with fields `action`, `target`, and `reason`, set `PAM_ELEVATION_REQUEST`, and run `python3 elevation_decide.py`.

Expected output format. Two lines: a decision of allow or deny, and a reason string. Exact values depend on the input, so no captured output is shown. This code is NOT_TESTED; treat displayed results as illustrative.

Error handling. A missing environment variable produces a message and exit code 2. Malformed JSON raises a parser error. Unknown fields are ignored, which is acceptable for a lab evaluator but should be rejected in production to avoid smuggling.

Security considerations. A real evaluator must authenticate the requester before trusting the request body. It must also check a time window and an approval record. This example deliberately omits those checks to keep the logic visible.

Limitations. The allow-list is static and stored in code. Production systems read policy from a managed store and support parameter restrictions, not just target names.

Testing. Submit a request to restart `lab-web` with a reason and confirm allow. Submit a request to restart a target outside the set and confirm deny. Remove the reason and confirm deny.

## A synthetic incident scenario

Consider a lab operator who needs to restart a failing web service at night. The operator has a standard account with no administrator rights. They submit an elevation request naming the action, the target, and the incident number. Policy confirms that the operator is trained on this service and that the incident is open. An approver from the on-call team accepts the request. The system grants a thirty-minute window.

The operator connects through the gateway, re-authenticates, and runs the approved restart command. The command runs under a temporary privileged context. A transcript records the command and its output. The grant expires at the end of the window, and a verification job confirms removal. The next morning, a reviewer examines the transcript and the approval record together.

Now consider the same scenario with a flawed design. If the operator had permanent administrator rights, no request or approval would exist. If the grant never expired, the rights would persist into the next day. If the command rule allowed any service name, the operator could restart unrelated systems. Each design flaw removes one of the safeguards described in this note.

## Audit and compliance view

Auditors commonly ask three questions about elevation. First, who can elevate? The answer should come from a policy list, not from group membership alone. Second, what can they do after elevating? The answer should name commands, parameters, or resources. Third, how do you know it happened? The answer should be a record that ties the action to an individual and to an approved reason.

NIST SP 800-53 control AC-6 addresses least privilege, and the CIS Controls include account management requirements that support the same goals. PAM platforms map their reports to these controls. A lab exercise that produces a request, an approval, a transcript, and an expiry record demonstrates the evidence chain in a form an auditor can follow.

## Key takeaways

1. Elevation raises access for a specific task and reduces the time spent at high privilege.
2. Vertical elevation raises the level; horizontal movement reaches another system or account.
3. Secure elevation is explicit, authenticated, minimal, time-bounded, and recorded.
4. Use exact command rules and avoid wildcards and shell access.
5. UAC, sudo, and cloud role assumption are platform-specific mechanisms for the same goal.
6. Log denials as well as approvals because both reveal useful security signals.

## References

- [sudoers manual](https://www.sudo.ws/man/1.9.14/sudoers.man.html) — sudo project. Accessed 2026-11-27.
- [Microsoft Learn: User Account Control](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/user-account-control/) — Microsoft. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5: AC-6 Least Privilege](https://csrc.nist.gov/pubs/sp/800/53/r5/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [Microsoft Learn: Privileged access security](https://learn.microsoft.com/en-us/security/privileged-access-workstations/privileged-access-overview) — Microsoft. Accessed 2026-11-27.
- [CIS Controls v8: Control 5 Account Management](https://www.cisecurity.org/controls/v8) — Center for Internet Security. Accessed 2026-11-27.
- [MITRE ATT&CK: Privilege Escalation Tactic](https://attack.mitre.org/tactics/TA0004/) — MITRE. Accessed 2026-11-27.
- [HashiCorp Vault Documentation](https://developer.hashicorp.com/vault/docs) — HashiCorp. Accessed 2026-11-27.
- [Microsoft Learn: Just-in-time VM access](https://learn.microsoft.com/en-us/azure/defender-for-cloud/just-in-time-access-usage) — Microsoft. Accessed 2026-11-27.
