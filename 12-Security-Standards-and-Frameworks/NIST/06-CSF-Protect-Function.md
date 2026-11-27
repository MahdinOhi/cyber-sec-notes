---
title: CSF Protect Function
module: Security Standards and Frameworks
category: NIST
difficulty: beginner
tags:
  - nist
  - cybersecurity-framework
  - protect
  - access-control
  - data-security
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.nist.gov/cyberframework
  - https://doi.org/10.6028/NIST.CSWP.29
---

# CSF Protect Function

> [!info]+ Key idea
>
> Protect applies safeguards before an incident occurs. In CSF 2.0 it covers identity and access management, awareness and training, data security, platform security, and technology resilience. It turns risk decisions into working controls.

## What Protect does

Identify produces understanding. Govern produces decisions. Protect implements the safeguards that follow from those decisions. It includes technical controls such as access control and encryption. It also includes People controls such as training. It includes resilience measures that keep services available when components fail.

Protect is the largest function by number of categories in version 2.0. It contains five categories. This reflects the breadth of preventive and continuity work.

A common misunderstanding is that Protect means buying tools. A tool is not a control until it is configured, operated, and measured. An unused license does not reduce risk. The function states outcomes, not products.

> [!important]+ Protect depends on Identify
>
> A safeguard applied to the wrong asset wastes effort. Use the asset inventory and risk assessment from Identify to decide where protection belongs.

## Categories in Protect

| Code | Category | Purpose in plain language |
|---|---|---|
| PR.AA | Identity and Access Management | Create identities, grant access, and manage credentials |
| PR.AT | Awareness and Training | Give people the knowledge and skills to act safely |
| PR.DS | Data Security | Protect data at rest, in transit, and in use |
| PR.PS | Platform Security | Secure hardware, software, firmware, and services |
| PR.IR | Technology Resilience | Maintain availability and restore technology services |

These five categories replace the older version 1.1 mix of Access Control, Awareness and Training, Data Security, Information Protection Processes and Procedures, Maintenance, and Protective Technology. Version 2.0 reorganizes the ideas. Some names changed. A student reading old material should map concepts rather than assume identifiers stayed the same.

## Identity and Access Management

Identity and Access Management, often shortened to IAM, answers four questions. Who is the user or service? What may they access? How do we verify them? How do we remove access when it is no longer needed?

An identity is a digital representation of a person, service, or device. Authentication proves the identity. Authorization decides what the identity may do. These are different steps. A user can authenticate successfully and still be denied access to a record.

Key practices include the following.

- Use named accounts. Shared accounts destroy accountability.
- Apply least privilege. Give only the access needed for the job.
- Use multi-factor authentication for privileged and remote access.
- Review access on a defined schedule.
- Revoke access promptly when a person changes role or leaves.
- Manage service accounts and machine credentials as carefully as human accounts.
- Log authentication and authorization decisions.

Role-based access control assigns permissions to roles, then assigns people to roles. Attribute-based access control considers properties such as department, location, and time. Both models work when ownership and review are clear.

## Awareness and Training

Training reduces risk only when it changes behaviour. A yearly slide presentation with a quiz is common but weak. Effective training is role-based, short, and relevant.

Different audiences need different content. All staff need to recognize phishing and report incidents. Developers need secure coding practices. Administrators need safe change procedures. Executives need to understand risk decisions and reporting duties.

A training program should include several elements.

- A documented audience and objective for each course.
- Delivery records that show who completed training and when.
- Practical exercises where appropriate, such as a phishing simulation.
- Measurement that goes beyond completion rates.
- Refresher training after role changes or incidents.

Training evidence supports assessment. A completion list proves that people attended. It does not prove they learned. Combine completion data with exercise results.

## Data Security

Data Security covers protection throughout the data life cycle. Data exists at rest in storage, in transit across networks, and in use during processing. Each state needs different controls.

At rest, organizations use encryption, access control, and backup protection. Encryption at rest reduces the impact of stolen storage media. It does not protect against a user who has legitimate access.

In transit, organizations use transport encryption such as TLS. Certificate validation matters. A connection that uses TLS but does not verify the peer is exposed to interception.

In use, data exists in memory and in processed results. Controls include minimizing data collection, masking sensitive fields, and limiting debug output. Logging is a common source of accidental exposure. A log line that prints a full token is a data leak.

Data minimization is a powerful control. The organization that collects less data has less to protect. Retention limits reduce exposure over time. These decisions belong in Govern and appear in Protect as implementation.

## Platform Security

Platform Security covers the technical foundation. This includes operating systems, applications, firmware, virtual machines, containers, network devices, and cloud services.

Core practices include the following.

- Establish secure baseline configurations.
- Apply patches on a defined schedule.
- Disable unnecessary services and accounts.
- Use trusted boot and firmware protection where available.
- Segment networks to limit lateral movement.
- Isolate workloads with different trust levels.
- Record configuration changes and review drift.

Hardening is not a one-time task. A secure baseline decays as new services are installed. Continuous configuration management keeps the baseline true.

## Technology Resilience

Resilience accepts that failures happen. It focuses on keeping services available and restoring them. This category connects Protect to Recover.

Resilience practices include redundant components, tested backups, capacity planning, and graceful degradation. A service that loses one dependency should continue at reduced function where possible. A single point of failure should be identified and accepted or removed.

Backups deserve special care. A backup that has never been restored is an assumption, not a control. Test restores on a schedule. Protect backup storage from the same access credentials as production. Ransomware incidents often spread to poorly isolated backups.

## Framework architecture diagram

The diagram below shows how the five categories relate to one another and to the rest of the framework.

```mermaid
flowchart TD
  AA["PR.AA Identity and Access"] --> DS["PR.DS Data Security"]
  AT["PR.AT Awareness and Training"] --> AA["PR.AA Identity and Access"]
  AT["PR.AT Awareness and Training"] --> PS["PR.PS Platform Security"]
  DS["PR.DS Data Security"] --> PS["PR.PS Platform Security"]
  PS["PR.PS Platform Security"] --> IR["PR.IR Technology Resilience"]
  IR["PR.IR Technology Resilience"] --> DE["Detect"]
  AA["PR.AA Identity and Access"] --> EV["Evidence and measurement"]
  DS["PR.DS Data Security"] --> EV["Evidence and measurement"]
  PS["PR.PS Platform Security"] --> EV["Evidence and measurement"]
  IR["PR.IR Technology Resilience"] --> EV["Evidence and measurement"]
  EV["Evidence and measurement"] --> GV["Govern oversight"]
```

Read the diagram as a set of supporting relationships. Training supports good access decisions and safe platform operation. Access control supports data security. Data security and platform security support resilience. Evidence from all categories returns to Govern. Detect relies on the visibility created by good platform and access controls.

## Practical work: checking SSH settings in a lab

The example below reads an SSH daemon configuration file and reports common weak settings. It is a read-only check for a lab host.

### Purpose

The script demonstrates a configuration check. It does not change any file. It supports a discussion about platform security evidence.

### Prerequisites and dependencies

Use a Linux lab host or a local file copy. No package installation is needed for the check itself. Copy a sample `sshd_config` into the working folder when you do not want to read the system file.

### Complete code

```bash
#!/usr/bin/env bash
# Lab-only, read-only SSH configuration check.
set -u

CONFIG="${1:-./sshd_config}"

if [ ! -r "$CONFIG" ]; then
  echo "Cannot read configuration file: $CONFIG" >&2
  exit 1
fi

check_setting() {
  key="$1"
  expected="$2"
  value=$(grep -iE "^[[:space:]]*${key}[[:space:]]+" "$CONFIG" | tail -n 1 | awk '{print $2}')
  if [ -z "$value" ]; then
    echo "REVIEW  $key is not set explicitly"
  elif [ "$value" = "$expected" ]; then
    echo "OK      $key = $value"
  else
    echo "REVIEW  $key = $value (expected $expected)"
  fi
}

check_setting "PermitRootLogin" "no"
check_setting "PasswordAuthentication" "no"
check_setting "X11Forwarding" "no"
```

### Explanation of the code

`set -u` makes the script fail when an undefined variable is used. The `CONFIG` variable defaults to a local file. The `check_setting` function searches for the last matching line, because later settings often override earlier ones. The `awk` command extracts the value. The script prints OK or REVIEW for each setting.

### Execution

Save as `check_ssh.sh`. Run `chmod +x check_ssh.sh` then `./check_ssh.sh`. To check a different file, run `./check_ssh.sh /path/to/sshd_config`.

### Expected output format

Illustrative output, not tested here:

```text
OK      PermitRootLogin = no
REVIEW  PasswordAuthentication = yes (expected no)
REVIEW  X11Forwarding is not set explicitly
```

### Error handling and security considerations

The script exits with a clear message when the file cannot be read. It never edits the configuration. Do not run configuration changes on a system without authorization. Keep the check read-only in a lab. A missing setting may be acceptable if the daemon default is safe, so treat REVIEW as a prompt to check the documented default.

### Limitations and testing method

The script does not understand include files, match blocks, or daemon defaults. Real reviews need a dedicated tool or vendor guidance. To test it, create a file with the three settings and confirm the output. Change one value and confirm the REVIEW line changes. Code validation status: NOT_TESTED in this environment.

## Deep theory: layered defence

Protect rests on the idea of layered defence. No single control is perfect. Several layers reduce the chance that one failure becomes a breach.

Consider a stolen password. Multi-factor authentication can stop its use. If that fails, least privilege limits what the account can reach. If access is gained, network segmentation limits movement. If data is accessed, encryption and logging limit harm and support investigation. Each layer addresses a different failure.

Layered defence requires diversity. Ten layers that all depend on the same administrator account are not diverse. An attacker who compromises that account defeats all ten. Good design checks whether layers fail independently.

Least privilege is the second principle. It applies to people, services, and processes. A build job does not need production write access. A reporting tool does not need to delete records. Granting broad access is easy; revoking it later is hard. Start narrow and expand with evidence.

Segmentation is the third principle. It divides a network or system into zones with controlled paths between them. Segmentation reduces the blast radius of a compromise. It also makes monitoring more useful because traffic between zones crosses a known boundary.

Resilience is the fourth principle. It accepts that controls will fail. Backups, redundancy, and tested recovery keep failure from becoming a disaster.

## Operational considerations for Protect

A Protect program needs an operating rhythm.

- Review privileged access monthly.
- Review user access quarterly or after role changes.
- Apply patches on a schedule tied to severity.
- Test restores quarterly.
- Refresh training content after major incidents or technology changes.
- Compare configurations with the baseline weekly.

Evidence should be collected as work happens, not at audit time. A screenshot taken during a restore test is useful. A statement written six months later is weaker. Store evidence with a date, an owner, and a scope.

Measurement should include both coverage and behaviour. Coverage asks what fraction of systems meet the baseline. Behaviour asks whether access reviews find and remove stale rights. A program with high coverage and no revoked access may still be weak.

## Evidence that supports Protect

Assessors look for proof that safeguards operate. Useful artifacts include access review records, training completion and exercise results, configuration baselines, patch reports, backup test results, and encryption settings. Each artifact should name a system, a date, and an owner.

Evidence has two dimensions. Design evidence shows that a control was planned correctly. A policy, a diagram, or a configuration template is design evidence. Operating evidence shows that the control worked over time. A log, a review record, or a restore result is operating evidence. Both are needed. A program that holds only design evidence will fail a mature assessment.

Sampling matters. An assessor cannot read every access record. The assessor selects a representative set and checks it. A team can prepare by keeping records organized and complete. Gaps in the sample weaken confidence in the whole control.

## Worked example

A fictional company deploys a new customer portal. Govern set a low tolerance for data exposure. Identify recorded the portal and its database as critical assets.

Protect begins with identity. Staff use named accounts with multi-factor authentication. The application uses a managed identity with read-only access to the database. No human account has direct database write access.

Training covers the support team. They learn how to verify a customer before reset requests. A short exercise tests the procedure.

Data security uses TLS in transit and encryption at rest. Logs mask customer identifiers. Retention is set to the period required by contract.

Platform security uses a hardened image. Unused packages are removed. Patches follow a monthly schedule with emergency changes for critical issues.

Resilience includes a daily backup and a quarterly restore test. The first test reveals that the backup credentials can modify production data. The team separates the accounts and records the fix.

Evidence from each activity supports a later assessment. The example shows that Protect is a set of habits, not a single project.

## Identity lifecycle in depth

Identity work follows a lifecycle. Each stage must be managed or access accumulates silently.

Provisioning starts when a person or service needs access. The request should name a business reason and an approver. Automatic provisioning from a human resources system reduces errors. A new account should receive only the roles needed for the job.

Modelling happens next. Roles and groups should reflect job functions rather than individuals. A role named "finance analyst" is easier to review than a set of individual grants. A role should have an owner who approves changes to its permissions.

Authentication proves the identity. Multi-factor authentication combines something the user knows with something they have or are. A password alone is weak because it can be guessed, reused, or stolen. A hardware token or an authenticator application raises the cost of attack. Recovery procedures need equal care. A weak password reset process defeats strong authentication.

Authorization decides what the identity can do. Deny by default is a useful rule. Explicit grants are easier to review than a long list of exceptions. Privileged access should be separated from daily work. An administrator should use a standard account for email and a privileged account for changes.

Review finds stale access. People change roles, projects end, and services are retired. Access that is no longer needed should be removed. A review compares current grants with current job duties. The reviewer should be able to see why each grant exists.

Deprovisioning ends the identity. Disable the account, revoke tokens, remove it from groups, and transfer any data it owned. Service accounts need the same treatment. A forgotten service account with a static password is a common target.

Service identities deserve special mention. Applications authenticate to databases, APIs, and cloud services. Short-lived credentials are better than long-lived secrets. A workload identity issued by the platform can replace a stored key. When a static secret is necessary, store it in a managed secret vault and rotate it.

## Data protection mechanisms in depth

Encryption is a necessary control, but it solves a narrow problem. It protects data when the key is not available to the attacker. If an application decrypts data for a legitimate user, encryption does not stop that user from misusing it.

Key management is therefore part of data security. Keys need owners, rotation schedules, access controls, and backup. A key stored next to the encrypted data provides little protection. A hardware security module or managed key service separates the key from the data.

Transport protection requires correct configuration. A server can support TLS and still offer old protocol versions. A client can connect without verifying the certificate chain. Regular testing should confirm both. Internal traffic needs protection too. A network that is considered trusted today may be segmented differently tomorrow.

Data loss prevention tools can detect some leaks, but they are not a complete answer. They work best with clear data categories and known locations. The inventory from Identify feeds them. Without that inventory, the tool cannot tell the difference between a customer list and a public brochure.

Masking and tokenization reduce exposure in secondary systems. A support dashboard does not need full payment details. A test data set should not contain production personal data. Substitution with synthetic values protects both people and the organization.

Logging may expose data. A request log that records full query strings can contain secrets. An error message that prints a stack trace can reveal internal structure. Review log content as part of data security. Apply retention rules to logs as well.

## Platform hardening and drift

A hardened baseline is a defined starting state. It may specify operating system settings, installed packages, service accounts, firewall rules, and logging configuration. The baseline should be versioned and approved.

Drift occurs when a system moves away from the baseline. Drift is not always malicious. An emergency change, a missed patch, or a new application can change a system. The risk is that nobody notices. Configuration management tools can detect and correct drift. Where such tools are absent, scheduled checks provide a partial answer.

Patch management needs a policy. The policy should state how quickly patches of different severity are applied. It should define an exception process. It should name who approves a delay. An unpatched system with a documented and accepted exception is different from an unpatched system nobody noticed.

Firmware and boot protection address a layer that operating system controls cannot reach. Secure boot checks that firmware and boot software are signed. Firmware updates fix defects below the operating system. These controls matter for laptops and servers that can be physically accessed.

Virtualization and containers add another layer. Images should come from trusted sources and be scanned. A container should not run as root when a non-root user works. Hosts should be hardened because a container escape affects the host.

## Resilience planning in depth

Resilience begins with a dependency map. List the services the system needs and the order in which they must return. A database may be needed before the application. Identity may be needed before either. Without this order, recovery teams work in the wrong sequence.

Recovery objectives come from Govern. Recovery time objective states how quickly a service must return. Recovery point objective states how much data loss is acceptable. Both are business decisions, not technical guesses. They drive backup frequency and architecture.

Backup design should include several rules. Keep at least one copy that is isolated from production credentials. Verify integrity after creation. Test restoration on a schedule. Document the restore procedure so that a person can follow it under pressure. Record the result of each test.

Redundancy removes single points of failure. It can be active, where two systems serve traffic, or passive, where a standby waits. Redundancy does not help if both systems share the same power supply, key, or configuration error. Check for shared dependencies.

Graceful degradation keeps part of a service working. A recommendation engine that fails can leave the core catalogue available. A payment timeout can queue work for later. Designing for partial failure is harder than designing for success, but it reduces impact.

## Common mistakes and misconceptions

- Treating a purchased tool as an implemented control.
- Using shared accounts for administrators.
- Measuring training by attendance only.
- Encrypting data but ignoring key access.
- Creating backups without testing restores.
- Applying a baseline once and never checking drift.
- Giving broad access because it is convenient during a project.

## Links to later notes

Control details appear in [[17-SP-800-53-Control-Families]]. Tailoring of access controls appears in [[18-SP-800-53-Baselines-and-Tailoring]]. Related safeguards in another framework are described in [[13-Control-05-Access-Control-Management]]. Incident and recovery work continues in [[08-CSF-Respond-Function]] and [[09-CSF-Recover-Function]].

## Final perspective

Protect is the function where planning becomes engineering. A student should leave this note with a practical habit. Before accepting that a safeguard exists, ask what asset it covers, who operates it, what evidence shows it works, and how drift will be detected. That habit serves both study and real work.

## Self-check questions

1. Name the five categories in the Protect function.
2. Why are authentication and authorization different steps?
3. What does least privilege mean in practice?
4. Why is an untested backup not a control?
5. How does layered defence reduce risk?

## References

- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — NIST. Accessed 2026-11-27.
- [NIST Cybersecurity Framework 2.0 document, CSWP 29](https://doi.org/10.6028/NIST.CSWP.29) — NIST. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5 with updates](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST. Accessed 2026-11-27.
- [NIST SP 800-63 Digital Identity Guidelines](https://csrc.nist.gov/publications/detail/sp/800-63/3/final) — NIST. Accessed 2026-11-27.
- [CSF 2.0 Informative References](https://www.nist.gov/cyberframework/informative-references) — NIST. Accessed 2026-11-27.
- [NIST SP 800-37 Rev. 2](https://csrc.nist.gov/pubs/sp/800/37/r2/final) — NIST. Accessed 2026-11-27.
