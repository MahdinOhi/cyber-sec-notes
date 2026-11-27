---
title: Privileged Account Fundamentals
module: Identity and Access Management
category: Privileged Access Management
difficulty: Beginner
tags:
  - privileged-access-management
  - privileged-account
  - least-privilege
  - identity-and-access-management
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - NIST SP 800-53 Rev. 5
  - CIS Controls v8
---

# Privileged Account Fundamentals

> [!info]+ Key idea
>
> A privileged account is an identity that holds powers ordinary users do not have, such as installing software, changing security settings, or accessing every record in a system. Privileged Access Management (PAM) is the discipline of controlling, monitoring, and limiting those powers so they can be used when needed but cannot be stolen or misused silently.

> [!warning]+ Authorized practice
>
> Every example in this note uses synthetic identities in an isolated lab. Use names such as `pam-lab-admin-01@example.invalid` and never place real passwords, tokens, keys, or production account names in notes or scripts.

## Introduction

A privileged account is an account that grants its holder powers beyond those of a normal user. These powers are called privileges. A privilege is an authorization to perform an action that the system treats as sensitive. Examples include creating other accounts, changing access control rules, shutting down a service, reading all customer records, or modifying the configuration of a security tool.

The word account matters here. An account is a record in a system that represents an actor and holds attributes, credentials, and entitlements. An actor can be a person, a program, a device, or a service. When a person signs in as an administrator, they are using a privileged account. When a backup job signs in to read every file on a server, it is also using a privileged account, even though no human is watching.

Privileged accounts exist because complex systems need delegated control. A single person cannot configure every server, database, and network device personally. Organizations therefore give selected actors the ability to administer parts of the environment. This delegation is useful, and it is also dangerous. A privileged account is a concentration of power. If an attacker takes control of one, the attacker inherits every power that account holds. This is why privileged accounts are among the most valuable targets in an intrusion.

Privileged Access Management, shortened to PAM, is the set of policies, processes, and technologies that govern these powerful accounts. PAM answers four practical questions. Which privileged accounts exist? Who may use them? Under what conditions may they be used? What happened while they were used? A mature PAM program answers all four with evidence rather than assumption.

> [!note]+ Terminology note
>
> In this vault, "identity" means the unique representation of an actor, "account" means the record that holds access rights for that actor, "principal" means the name a system uses when making an access decision, and "credential" means the secret proof used to authenticate. A longer treatment is in `11-Identity-and-Access-Management/IAM-Fundamentals/07-Identity-vs-Account-vs-Principal-vs-Credential.md`.

## Why privileged accounts matter

Ordinary accounts have a limited blast radius. If a normal user account is compromised, the attacker usually reaches only that person's files and a few shared resources. A privileged account has a large blast radius. One compromised domain administrator account can change group membership, disable logging, deploy software, and move across many machines. One compromised cloud root account can delete entire environments. One compromised database administrator account can export every table.

Attackers understand this concentration of value. Many intrusion playbooks begin with finding a privileged account, then escalating to a more powerful one, then moving laterally (moving from one system to another using stolen access). Defenders therefore treat privileged accounts as high-value assets. They apply stronger authentication, tighter approval, shorter access windows, and richer logging to these accounts than to ordinary ones.

Regulators also focus on privileged access. Frameworks such as the CIS Controls and the NIST SP 800-53 Access Control family include explicit requirements for managing privileged accounts, restricting elevation, and auditing administrative activity. An organization that cannot list its privileged accounts cannot prove it controls them. Discovery, which is covered in `[[16-Account-Discovery]]`, is therefore the first practical step in most PAM programs.

## How privileged access management evolved

Understanding the history explains why modern PAM tools look the way they do. In early computing, a single operator held complete control of a machine. There were few users, few systems, and little need to separate duties. As networks grew, administrators needed to manage many hosts from a central location. Remote administration tools appeared, and with them came the problem of protecting the credentials used for remote access.

The first generation of PAM products were essentially password safes. They stored administrative passwords in an encrypted database and released them to authorized users. This solved the problem of passwords written on paper or shared in chat messages, but it did not solve the problem of what happened after release. A password could be copied, and the vault could not see how it was used.

The second generation added session mediation. Instead of handing a password to the user, the tool opened a remote session itself and injected the credential. The user saw a screen but never received the secret. This gave the organization a place to observe commands and record activity. Access gateways and session managers emerged from this need, and they remain central today; see `[[10-Session-Manager]]`.

The third generation added just-in-time access and approval workflows. The focus shifted from protecting a static secret to controlling a dynamic grant. Privileges became temporary, requested with a reason, and approved by a second person. This reduced standing privilege and produced a decision record for auditors. Notes `[[05-Just-in-Time-Access]]` and `[[13-Approval-Workflow]]` describe these mechanisms.

The current generation integrates PAM with identity governance, cloud platforms, and security analytics. Vaults now issue short-lived credentials rather than storing permanent ones. Discovery engines continuously find new accounts. Signals from PAM feed detection systems that look for unusual administrative behavior. The direction of travel is clear: fewer permanent secrets, narrower grants, and richer evidence.

## Categories of privileged accounts

Not all privileged accounts are the same. The right control depends on the category. The table below gives a working classification used throughout this module.

| Category | Who or what holds it | Typical power | Main risk |
|---|---|---|---|
| Human administrator | A named person | Change configuration, manage users | Credential theft, misuse of authority |
| Local administrator | A named person on one host | Full control of one machine | Lateral movement between hosts |
| Domain or directory administrator | A named person across a directory | Control many accounts and policies | Wide blast radius, credential dumping |
| Cloud root or ownership account | A person or pipeline | Full control of a cloud account | Billing abuse, data deletion |
| Service account | A program or scheduled task | Run a service, read or write data | Hardcoded secrets, over-broad rights |
| Application account | An application runtime | Connect to databases and APIs | Secret leakage from code or config |
| Break-glass account | A designated responder | Emergency access when normal paths fail | Forgotten, shared, never rotated |
| Network device account | An engineer or automation tool | Change routing and firewall rules | Network-wide disruption |
| Database administrator | A person or job | Read, alter, and drop data | Data theft and destruction |

The distinction between human and non-human privileged accounts is especially important. Human administrators can use interactive multi-factor authentication (MFA, verification that requires two or more independent proofs of identity). A service account runs without a person present, so it cannot answer a push notification. Non-human accounts need different controls, such as managed identities, short-lived certificates, or secrets drawn from a vault. Note `[[02-Administrative-Root-and-Service-Accounts]]` develops this split in detail, and `[[27-Service-Account-Governance]]` covers the governance of non-human accounts.

## Privilege, permission, right, and entitlement

These four words are often used loosely. Clear distinctions help when reading policies and tool documentation.

A permission is an approval to perform a specific operation on a specific object, such as "may restart the web service". A right is a similar concept, often used in operating system documentation. A privilege is a collection or category of permissions that the system treats as sensitive, such as "may act as an administrator". An entitlement is the complete set of permissions, roles, and group memberships that an account holds across systems.

Privilege creep describes the gradual accumulation of entitlements over time. A person moves from one team to another, keeps old group memberships, and gains new ones. After several moves, the account holds far more power than the current job requires. Privilege creep is one of the most common findings in privileged access reviews. The cure is recurrent review against a current role definition, not a one-time cleanup.

> [!important]+ Least privilege in one sentence
>
> Least privilege means giving an actor only the permissions needed to perform an authorized task, for only as long as the task requires, and no more.

Least privilege is a principle, not a product. A product can help enforce it through role definitions, approval steps, and time limits, but the organization must decide what "needed" means. Note `[[22-Least-Privilege-for-Admin]]` turns this principle into concrete administrative patterns.

## Architecture of a privileged access environment

A PAM deployment places controlled paths between people and powerful systems. The diagram below shows the common components and the direction of traffic. It is an illustrative reference architecture, not a product diagram.

```mermaid
flowchart TD
  U["Administrator at workstation"] --> G["Access gateway or bastion"]
  G --> P["PAM policy engine"]
  P --> A["Approval and JIT service"]
  P --> V["Credential vault"]
  A --> D["Directory and identity provider"]
  G --> T["Target system: server, database, or cloud"]
  V --> T
  P --> L["Audit log and session recorder"]
  G --> L
```

In this architecture, the administrator does not connect directly to the target system. The administrator connects to an access gateway (a controlled entry point that relays sessions). The gateway asks the policy engine whether the request is allowed. The policy engine may require an approval decision from the approval service, may check that the administrator has an active just-in-time grant, and may request a credential from the vault. Only then does the gateway open a session to the target. Throughout the session, the gateway and recorder write events to the audit log.

The important design idea is mediation. No privileged connection bypasses the policy engine. If a path exists around the gateway, the controls are optional in practice. PAM architects spend much of their effort closing bypass paths, such as direct remote desktop access, local console access, or service accounts with embedded passwords. Note `[[12-Privileged-Access-Gateway]]` explains gateway internals, and `[[08-Credential-Vault-Architecture]]` explains the vault.

## The privileged access lifecycle

A privileged account moves through a lifecycle from creation to retirement. Each stage has a control objective. The numbered flow below is the one this module uses consistently.

1. Discover. Find every privileged account across servers, directories, databases, cloud platforms, and applications. See `[[16-Account-Discovery]]` and `[[14-Discovery-Engine]]`.
2. Classify. Label each account by owner, purpose, system, risk level, and whether it is human or non-human.
3. Onboard. Move the credential into a vault, attach an owner, and define how it may be used. See `[[17-Credential-Onboarding]]`.
4. Request. An actor asks for access, giving a reason and a time window. See `[[18-Access-Request-and-Approval]]`.
5. Approve. An authorized approver grants or denies the request under defined rules. See `[[13-Approval-Workflow]]`.
6. Elevate. The system grants the minimum necessary privilege for the approved window. Just-in-time and just-enough-administration patterns apply here; see `[[05-Just-in-Time-Access]]` and `[[06-Just-Enough-Administration]]`.
7. Use. The actor performs work through a mediated session. See `[[19-Session-Establishment-and-Monitoring]]`.
8. Monitor and record. Commands and screen activity are captured for audit. See `[[11-Session-Recording]]` and `[[25-Command-Auditing]]`.
9. Rotate. Credentials change on a schedule and after high-risk events. See `[[09-Password-Rotation]]`.
10. Revoke and review. Access expires automatically, credentials are removed when no longer needed, and owners confirm entitlements periodically. See `[[21-Credential-Revocation]]`.

The lifecycle is a loop, not a straight line. Review findings often trigger reclassification, new onboarding, or tighter rotation. Emergency access is a special branch of this loop, covered in `[[20-Emergency-Access]]` and `[[03-Shared-and-Break-Glass-Accounts]]`.

## Core principles of privileged access management

Several principles recur throughout this module. Learning them once makes every later note easier.

Default deny. A request is refused unless a rule explicitly allows it. This is safer than default allow, where a forgotten rule leaves a hole.

Need-to-know. An actor sees only the data and systems required for the current task. This limits the damage of a compromised account.

Separation of duties. No single actor can complete a sensitive operation alone. For example, one person requests a change and another approves it. Note `[[23-Privileged-Account-Separation]]` applies this to administrative accounts.

Just-in-time access. Privileges exist only during an approved window. Outside that window, the account is ordinary or disabled. This reduces standing privilege (access that is always on).

Just-enough-administration. The granted privilege is the smallest set that permits the task. Instead of full administrator rights, an operator receives only the ability to restart a specific service.

Accountability. Every privileged action is attributable to a person or a named service. Shared accounts weaken accountability because several people can claim the same identity.

Session isolation. Administrative work happens in an environment separated from everyday browsing and email. See `[[24-Session-Isolation]]` and `[[10-Session-Manager]]`.

Defense in depth. Several independent controls protect the same asset, so the failure of one does not cause a breach. Strong authentication, a vault, a gateway, and recording together provide this depth.

## Practical example: a small privileged account inventory

The following example builds a basic inventory from a synthetic comma-separated values (CSV) file. It is the smallest useful version of a discovery report: it reads records, validates them, and flags accounts that lack an owner or a review date.

Purpose: demonstrate how an organization can produce a reviewable list of privileged accounts without a commercial tool.

Prerequisites: Python 3.10 or newer and a lab directory. No production data is used.

Dependencies and installation: the example uses only the Python standard library, so no installation step is required. Create a working directory in the lab and place the script there.

```python
#!/usr/bin/env python3
"""Build a basic privileged-account inventory from a synthetic CSV file."""
import csv
import os
import sys
from datetime import date

REQUIRED_FIELDS = ("account", "system", "owner", "category", "review_date")


def load_accounts(path):
    """Read account records and return them as a list of dictionaries."""
    with open(path, newline="", encoding="utf-8") as handle:
        reader = csv.DictReader(handle)
        if not set(REQUIRED_FIELDS).issubset(reader.fieldnames or []):
            raise ValueError("CSV is missing required columns")
        return list(reader)


def find_issues(accounts, today):
    """Return account names that lack an owner or have an overdue review."""
    issues = []
    for account in accounts:
        name = account["account"]
        if not account["owner"].strip():
            issues.append((name, "no owner"))
            continue
        if not account["review_date"].strip():
            issues.append((name, "no review date"))
            continue
        try:
            year, month, day = map(int, account["review_date"].split("-"))
            if date(year, month, day) < today:
                issues.append((name, "review overdue"))
        except ValueError:
            issues.append((name, "malformed review date"))
    return issues


def main():
    path = os.environ.get("PAM_INVENTORY_CSV")
    if not path:
        print("Set PAM_INVENTORY_CSV to a synthetic CSV path")
        return 2
    accounts = load_accounts(path)
    issues = find_issues(accounts, date(2026, 11, 27))
    print(f"Accounts: {len(accounts)}")
    print(f"Findings: {len(issues)}")
    for name, reason in issues:
        print(f"{name}: {reason}")
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

Explanation of the code. `load_accounts` opens the file named by the `PAM_INVENTORY_CSV` environment variable and checks that the five required columns exist. `find_issues` applies three simple rules: every privileged account needs an owner, a review date, and a review that is not overdue. `main` prints a summary and one line per finding. The script never reads a password field and never prints a secret.

Execution. Set the environment variable to a synthetic file path and run the script:

```bash
export PAM_INVENTORY_CSV="./lab-inventory.csv"
python3 pam_inventory.py
```

Expected output format. The script prints a count of accounts, a count of findings, and then one line per finding in the form `account: reason`. The exact numbers depend on the synthetic input file, so no captured output is presented here. This code is NOT_TESTED in the vault; treat any output as illustrative until you run it in your own lab.

Error handling. A missing environment variable produces a short message and exit code 2. A missing column raises `ValueError`, which is appropriate for a lab script but should be replaced with structured logging in production. A malformed date is reported as a finding rather than crashing the run.

Security considerations. Keep the inventory file in an access-controlled directory. Do not place account names from a production directory in a note or a public repository. The script intentionally excludes credential fields because an inventory of rights does not need secrets.

Limitations. This script reads a static file. It cannot discover accounts on its own; a real discovery engine queries directories, hosts, databases, and cloud application programming interfaces (APIs, programmatic interfaces that allow software to talk to services). It also cannot decide whether a privilege is appropriate, only whether metadata is present.

Testing. Create a synthetic CSV with four rows: one clean account, one with no owner, one with no review date, and one with a past review date. Run the script and confirm it reports exactly three findings. Change the date to a future value and confirm the finding disappears.

## Security analysis

Assets. The assets in this domain are privileged credentials, administrative sessions, audit records, approval decisions, and the configuration of the PAM system itself. Each asset needs a defined owner and protection level.

Threats. Common threats include credential theft through phishing or malware, reuse of a password across systems, hardcoded secrets in scripts, abuse of a shared account, privilege creep, forged approvals, and tampering with audit logs. The MITRE ATT&CK framework describes many of these as techniques under Privilege Escalation and Credential Access.

Trust boundaries. A trust boundary is a place where data passes from one security domain to another. In the reference architecture, boundaries exist between the administrator workstation and the gateway, between the gateway and the policy engine, between the vault and the target, and between the recorder and the log store. Every boundary needs authentication of both sides and integrity protection for the data crossing it.

The table below uses STRIDE, a threat model mnemonic covering Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, and Elevation of privilege, to organize the main risks.

| STRIDE category | Example in privileged access | Primary mitigation |
|---|---|---|
| Spoofing | An attacker signs in as a synthetic admin | Phishing-resistant MFA, certificate authentication |
| Tampering | An attacker edits a session recording | Append-only storage and signed log entries |
| Repudiation | An actor denies running a command | Command auditing tied to an individual identity |
| Information disclosure | A vault secret appears in a log | Output filtering and redaction |
| Denial of service | The gateway is flooded with requests | Rate limits and capacity planning |
| Elevation of privilege | A user adds themselves to an admin group | Approval, JIT grants, and separation of duties |

Residual risks. Some risk remains even with strong controls. A compromised administrator workstation can capture keystrokes inside an approved session. A malicious insider with a valid approval can misuse access legitimately granted. A vault outage can block urgent work and create pressure to bypass controls. Good programs document these residual risks and prepare compensating measures, such as privileged workstations, anomaly detection, and a tested emergency path.

## Common mistakes and misconceptions

Mistake one: treating PAM as a password vault only. A vault stores secrets, but it does not by itself control where a secret is used, approve a request, or record a session. Vaults are one component; see `[[07-Privileged-Session-and-Credential-Vault]]`.

Mistake two: assuming multi-factor authentication protects a service account. Non-human accounts cannot complete an interactive challenge unless the design supports it. Use workload identity, certificates, or vault-issued short-lived credentials instead.

Mistake three: granting permanent administrator rights because "the team needs it". Permanent rights are convenient and hard to audit. Prefer JIT grants with an explicit reason and expiry.

Mistake four: forgetting local accounts. Directory accounts often receive the most attention, while local administrator accounts on individual hosts remain unmanaged. These are frequent paths for lateral movement.

Mistake five: collecting logs but never reviewing them. Recording without detection or review produces storage cost without security value. Define who reads the records and what triggers an investigation.

## Advanced considerations

At large scale, manual PAM processes fail. Organizations automate discovery, onboarding, and rotation through application programming interfaces and infrastructure-as-code pipelines. They integrate PAM with identity governance so that a change in employment automatically changes privileged entitlements. They connect PAM signals to security information and event management (SIEM) systems, which correlate a privileged grant with other events such as a risky sign-in.

In a Zero Trust architecture, which is described in NIST SP 800-207, no session is trusted because of its network location. PAM fits this model by making each privileged request explicit, authenticated, authorized, and logged. The gateway becomes a policy enforcement point, and the PAM policy engine acts as part of the policy decision point. A longer treatment of this relationship belongs in the Integration folder of this module.

Cloud platforms introduce another variation. Cloud root credentials should be stored offline or in a highly restricted vault, and daily administration should use roles with limited scope. Short-lived role credentials issued by the cloud platform are preferable to long-lived keys. This pattern is a form of just-in-time access applied to application programming interfaces rather than interactive sessions.

## Key takeaways

1. A privileged account concentrates power and therefore concentrates risk.
2. PAM manages which privileged accounts exist, who may use them, under what conditions, and with what evidence.
3. Human and non-human privileged accounts need different controls.
4. The lifecycle runs from discovery through onboarding, request, approval, elevation, use, monitoring, rotation, and revocation.
5. Least privilege, default deny, separation of duties, JIT, and JEA are the core principles.
6. Discovery is the first practical step because unmanaged accounts cannot be governed.

## References

- [NIST SP 800-53 Rev. 5: Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [CIS Controls v8](https://www.cisecurity.org/controls/v8) — Center for Internet Security. Accessed 2026-11-27.
- [NIST SP 800-207: Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [NIST SP 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) — National Institute of Standards and Technology. July 2025. Accessed 2026-11-27.
- [MITRE ATT&CK: Privilege Escalation Tactic](https://attack.mitre.org/tactics/TA0004/) — MITRE. Accessed 2026-11-27.
- [MITRE ATT&CK: Credential Access Tactic](https://attack.mitre.org/tactics/TA0006/) — MITRE. Accessed 2026-11-27.
- [Microsoft Learn: Privileged access security](https://learn.microsoft.com/en-us/security/privileged-access-workstations/privileged-access-overview) — Microsoft. Accessed 2026-11-27.
- [HashiCorp Vault Documentation](https://developer.hashicorp.com/vault/docs) — HashiCorp. Accessed 2026-11-27.
