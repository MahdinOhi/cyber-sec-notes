---
title: Privileged Access Gateway
module: Identity and Access Management
category: Privileged Access Management
difficulty: Advanced
tags:
  - privileged-access-management
  - gateway
  - bastion
  - network-security
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - Microsoft Learn: Just-in-time VM access
  - NIST SP 800-207
---

# Privileged Access Gateway

> [!info]+ Key idea
>
> A privileged access gateway is the controlled entry point for administrative connections. It authenticates the user, enforces network and identity policy, and relays only approved sessions to target systems. Without a gateway, privileged access depends on direct connections that are hard to govern and hard to observe.

> [!warning]+ Authorized practice
>
> All addresses, accounts, and targets in this note are synthetic, such as `lab-gateway-01.example.invalid` and `lab-db-01.example.invalid`. Never connect to real systems from these examples and never include production credentials.

## Introduction

A privileged access gateway sits at the boundary between administrators and the systems they manage. Its job is to make the gateway the only practical path to privileged targets. When an administrator wants to reach a server, the connection terminates at the gateway, which authenticates the user and evaluates policy. If allowed, the gateway opens a new connection to the target. The user never connects directly.

This position gives the gateway unique power. It can enforce network rules, such as allowing only specific source addresses. It can integrate with identity policy, such as requiring a just-in-time grant. It can hand off to a session manager for recording. It can deny a connection before the target ever sees it. Because it is on the critical path, it must be highly available and carefully hardened.

The term gateway is used in several ways. In networking, a gateway connects two networks. In PAM, a privileged access gateway is an application-aware entry point for administrative protocols. This module distinguishes the gateway, which controls entry, from the session manager, which mediates and records the session. Products often combine both roles. See `[[10-Session-Manager]]`.

## Background: bastions and network boundaries

The gateway concept grew from the bastion host. A bastion is a specially hardened server placed at a network boundary, with all administrative traffic routed through it. Early bastions ran a standard operating system with strong hardening and strict firewall rules. They provided a single place to enforce authentication and logging, which was better than allowing administrators to connect from anywhere.

Bastions had two weaknesses. First, they often held local credentials, so a compromise exposed many targets. Second, they gave users a shell on the bastion, which let users bypass the intended path. Modern gateways address these by fetching short-lived credentials from a vault and by exposing only approved protocols rather than a general shell.

Cloud computing added a new variant. Managed bastion services provide brokered access without a persistent virtual machine, integrating with platform identity and just-in-time port access. The underlying idea is unchanged: the user reaches a broker, and the broker reaches the target.

Zero Trust architecture, described in NIST SP 800-207, treats network location as insufficient for trust. A gateway fits this model by making each connection an explicit decision based on identity, device, and context.

## Gateway responsibilities

| Responsibility | Description | Failure consequence |
|---|---|---|
| Entry control | Accept connections only on approved interfaces | Unauthorized access path |
| Authentication | Verify the user and, where needed, the device | Impersonation |
| Authorization | Evaluate target, time, grant, and role policy | Over-broad access |
| Protocol relay | Translate the client connection to a target connection | Broken or unlogged sessions |
| Network segmentation | Keep targets unreachable except through the gateway | Bypass paths |
| Credential handoff | Request credentials from a vault for the target | Exposed secrets |
| Session handoff | Pass the session to a recorder | Unrecorded activity |
| Availability | Remain reachable during incidents | Blocked administration |

Network segmentation is the most important structural control. If a target can be reached directly from an administrator's workstation, the gateway is merely a convenience. Firewalls and security groups should allow management traffic only from the gateway. This is often the hardest part of a gateway project because legacy management paths must be removed.

## Reference architecture diagram

The diagram below shows the gateway in the context of the wider PAM environment.

```mermaid
flowchart TD
  W["Administrator workstation"] --> N["Network path restricted to gateway"]
  N --> G["Privileged access gateway"]
  G --> I["Identity provider and MFA"]
  G --> P["Policy engine"]
  P --> J["JIT and approval service"]
  G --> V["Credential vault"]
  G --> S["Session manager and recorder"]
  S --> T["Target systems"]
  G --> L["Audit log"]
  S --> L
```

The network path is restricted so the workstation can reach only the gateway. The gateway consults the identity provider, the policy engine, the approval service, and the vault before allowing a connection. It then hands the session to the session manager, which reaches the target. Both the gateway and the session recorder write to the audit log.

The diagram makes an important point: the gateway is not a single-purpose firewall. It is a policy enforcement point that draws on several services. If any of those services is unavailable, the gateway must decide how to fail. For security-sensitive decisions, fail closed is the norm.

## Protocol handling

Gateways support a limited set of protocols. Secure shell is common for Unix-like systems. Remote Desktop Protocol is common for Windows. Database protocols, secure web consoles, and vendor-specific management interfaces may also be supported. Supporting fewer protocols is safer because each protocol adds parsing complexity and potential bypasses.

Protocol awareness allows the gateway to inspect the session. For secure shell, it can see the requested command. For remote desktop, it sees screen updates. A gateway that simply forwards bytes provides less control than one that understands the protocol. Product documentation should be consulted to understand which protocols are inspected and which are merely relayed.

> [!note]+ Protocol limitation
>
> If a required protocol is only relayed and not understood, recording may still be possible but command filtering will be limited. Document this gap rather than assuming full coverage.

## Practical example: a gateway allow-list

The following synthetic configuration describes which targets a gateway will reach. It contains no secrets.

Purpose: show how target scoping is expressed at the gateway.

Prerequisites: a lab directory and a YAML editor. No installation is needed.

Dependencies and installation: none. The file is plain YAML text.

```yaml
gateway_id: lab-gateway-01
listen:
  protocol: ssh
  port: 2222
authentication:
  require_mfa: true
  identity_provider: lab-idp-01
authorization:
  require_jit_grant: true
  allowed_groups:
    - lab-web-operators
    - lab-db-operators
targets:
  - name: lab-web-01.example.invalid
    groups: [lab-web-operators]
    credential_path: lab/pam/targets/web01/admin
  - name: lab-db-01.example.invalid
    groups: [lab-db-operators]
    credential_path: lab/pam/targets/db01/admin
recording:
  enabled: true
  sink: lab-central-log-01
```

Explanation of the fields. `listen` defines the client-facing protocol and port. `authentication` requires multi-factor authentication through a named lab identity provider. `authorization` requires a just-in-time grant and names two groups. Each entry in `targets` is reachable only by its listed groups and names a vault path for the credential. `recording` is enabled and points to a central log sink. No credential value appears in the file.

Execution. A lab validator can confirm that every target has a credential path and that recording is enabled.

Expected output format. A validator should print violations such as `target lab-db-01: no credential path`. No captured output is shown. This example is NOT_TESTED; treat behaviour as illustrative.

Error handling. A target without a credential path must be unreachable rather than silently using a default. Malformed YAML must be rejected.

Security considerations. The allow-list is not secret but reveals internal targets. Limit read access.

Limitations. The configuration describes policy. Enforcement depends on the gateway implementation and on network rules that prevent direct access.

Testing. Remove a credential path and confirm the validator reports it. Disable recording and confirm a second violation.

## Practical example: checking gateway reachability rules

This Python script checks a synthetic list of network rules for a bypass. It does not touch real firewalls.

Purpose: detect rules that allow administrators to reach targets directly.

Prerequisites: Python 3.10 or newer and a lab directory.

Dependencies and installation: uses only the standard library.

```python
#!/usr/bin/env python3
"""Flag synthetic firewall rules that bypass the privileged gateway."""
import csv
import os
import sys

GATEWAY = "lab-gateway-01"


def review(path):
    """Return rule identifiers that allow direct administrative access."""
    findings = []
    with open(path, newline="", encoding="utf-8") as handle:
        for row in csv.DictReader(handle):
            source = row.get("source", "")
            destination = row.get("destination", "")
            port = row.get("port", "")
            if destination.startswith("lab-") and source != GATEWAY and port in {"22", "3389"}:
                findings.append(row.get("rule_id", "unknown"))
    return findings


def main():
    path = os.environ.get("PAM_FW_RULES")
    if not path:
        print("Set PAM_FW_RULES to a synthetic CSV path")
        return 2
    findings = review(path)
    print(f"Bypass rules: {len(findings)}")
    for rule_id in findings:
        print(rule_id)
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

Explanation of the code. The script looks for rules whose destination is a lab host, whose source is not the gateway, and whose port is a common administrative port. Each match is a potential bypass. Real implementations must understand the actual firewall data model rather than a simplified CSV.

Execution. Create a synthetic CSV with columns `rule_id`, `source`, `destination`, and `port`, set `PAM_FW_RULES`, and run `python3 gateway_rules.py`.

Expected output format. A count of bypass rules followed by rule identifiers. Exact counts depend on the input, so no captured output is shown. This code is NOT_TESTED.

Error handling. A missing environment variable produces a message and exit code 2. Missing columns yield empty values and no findings, which is a limitation rather than a safe default.

Security considerations. The rule file reveals network structure and must be access controlled.

Limitations. The script checks only two ports and a simple naming convention. It cannot detect indirect paths through other hosts.

Testing. Add a rule from an administrator subnet to a lab host on port 22 and confirm it is flagged. Change the source to the gateway and confirm the finding clears.

## Security analysis

Assets. The gateway host, its configuration, its identity, and the connections it relays are the assets.

Threats. An attacker may compromise the gateway host, find a network bypass, forged identity proofs, exhaust gateway capacity, or exploit a protocol parser. An insider may request access to a target outside their role.

Trust boundaries. Boundaries exist between the client network and the gateway, between the gateway and the identity provider, between the gateway and the policy engine, between the gateway and the vault, and between the gateway and the target network. The gateway is the point where these boundaries meet.

STRIDE summary. Spoofing is addressed by strong authentication and device checks. Tampering with configuration is addressed by version control and integrity monitoring. Repudiation is addressed by recording every decision. Information disclosure is addressed by restricting configuration access and never exposing credentials. Denial of service is addressed by redundancy. Elevation of privilege is addressed by target-specific group rules and JIT grants.

Residual risks. A compromised gateway is a high-impact event. Protocol gaps leave some sessions only partially observable. Bypass paths may exist outside the gateway team's visibility, which is why network rule review matters.

## Common mistakes

Mistake one: deploying a gateway without restricting direct network paths. This produces a system that can be ignored.

Mistake two: allowing a general shell on the gateway. Users then pivot from the gateway to anywhere the gateway can reach.

Mistake three: storing target credentials on the gateway. Use a vault and short-lived credentials; see `[[08-Credential-Vault-Architecture]]`.

Mistake four: no availability plan. A gateway outage can block all administration, including incident response.

Mistake five: forgetting non-interactive systems. Applications and automation also need controlled paths to privileged targets; see `[[27-Service-Account-Governance]]`.

## Advanced considerations

Gateways integrate with just-in-time network access. The gateway authenticates the user, and the platform opens the target port only for that session. This provides both identity-level and network-level control. Cloud providers document this pattern; Microsoft Learn is listed in the references.

Multi-region deployments reduce latency but complicate policy consistency. Configuration should be deployed from a single source of truth, and a drift check should confirm that all gateways enforce the same rules. Centralized logging prevents regional differences in evidence.

High availability should not be achieved by allowing a fallback direct connection. A second gateway is the correct answer. If both gateways fail, a tested emergency path applies; see `[[20-Emergency-Access]]`.

## A synthetic operational scenario

A lab engineer needs to reach a database host. The workstation can reach only the gateway because firewall rules permit management ports from the gateway alone. The engineer authenticates with multi-factor authentication. The gateway checks that the engineer belongs to the database operator group and has an active grant. It requests a short-lived credential from the vault and hands the session to the session manager.

A reviewer later checks the firewall rules and finds one legacy rule that allows a management subnet to reach the database host directly. The rule is flagged by the checker in the practical example and removed. Until it is removed, the gateway is optional for anyone on that subnet. This scenario shows why network review is part of gateway governance.

## Audit and compliance view

Auditors ask whether administrative traffic is forced through the gateway, whether the gateway enforces identity policy, and whether decisions are logged. Evidence includes the allow-list, the firewall rules, and the decision log. NIST SP 800-53 access control and audit controls, plus NIST SP 800-207 for Zero Trust, support this design.


## Evolution of the control

The development of the privileged access gateway mirrors the wider move in privileged access management from static secrets to controlled, observable actions. Early environments relied on administrators connecting directly to management ports. This was workable while systems were few and administrators were trusted, but two weaknesses became clear over time. First, any workstation could reach a management interface. Second, there was no single place to enforce identity policy. Both weaknesses made incidents hard to reconstruct and access hard to revoke.

The first generation of controls addressed the visibility problem by hardened bastion hosts at the network boundary. The second generation added identity-aware proxies that evaluated each connection, which gave defenders a decision point before privilege was used. Modern implementations combine these layers with just-in-time network access and integration with vault and policy services. The result is a control that is both preventive and evidentiary: it changes what can happen and records what did happen.

Three lessons follow from this history. First, segmentation is what makes the gateway mandatory. Second, a gateway that offers a shell becomes a pivot point. Third, availability needs redundant gateways, not bypasses. Together they explain why current guidance emphasizes controlled entry with enforced policy instead of optional review points. A reader who understands this progression can evaluate a product claim by asking which generation of control it actually implements.

A useful mental model is to separate the decision from the enforcement. The decision answers whether access is appropriate; the enforcement makes sure the answer is applied at the right place. When these are split across systems, a shared correlation identifier keeps them connected. When they are combined in one component, that component becomes a high-value target and must be hardened accordingly. Neither arrangement is automatically better, but every design should state where each function lives and how failure is handled.

## Control comparison matrix

Different environments implement similar controls in different ways. The table below compares the approaches most often encountered alongside the privileged access gateway.

| Approach | Strength | Limitation | Suitable when |
|---|---|---|---|
| Firewall rule only | Blocks unauthorized networks | Knows nothing about identity | Network segmentation |
| Bastion host | Single entry point | May hold local secrets | Legacy environments |
| PAM gateway | Identity-aware relay | Needs redundant deployment | Enterprise administration |

No single approach is sufficient in every environment. A design that relies on one row of the table inherits that row's limitation. Mature programs combine a preventive control with an evidentiary one, so that a failure of the first does not leave investigators blind. For the privileged access gateway, the most common combination is network rules that allow only the gateway plus a policy-aware relay.

A second consideration is operational cost. A control that is correct but slow will be bypassed. Measure how long the approach takes in normal work, and compare that with the time an administrator is willing to spend. Where the secure path is slower, invest in automation or a better user experience before adding more policy. A control that people avoid provides no assurance, however elegant its design.

## Worked lab scenario

The following scenario uses only synthetic identities and an isolated lab. It shows how the privileged access gateway behaves across a complete task.

1. the workstation opens a connection to the gateway only
2. the gateway authenticates the user and checks a grant
3. a vault credential is requested for the approved target
4. the session is handed to the recorder and the target
5. a legacy direct rule is found and removed after a rule review

Several details are worth noting. The first step establishes context before any privileged action occurs, which is what makes later attribution possible. The middle steps show the control doing work: a decision is made, an action is limited, and evidence is written as a byproduct of normal operation rather than as a separate task. The final step confirms that the state returns to normal, because a control that leaves privilege active after the task is only partially effective.

If any step in this scenario is removed, the design weakens in a predictable way. Removing the context step leaves actions unattributed. Removing the decision step turns the mechanism into a formality. Removing the evidence step prevents investigation. Removing the cleanup step produces standing privilege. Use this reasoning when reviewing a proposed design: identify which step is missing rather than arguing about the product in the abstract.

## Assurance and evidence

Assurance for the privileged access gateway rests on three questions. First, how do we know targets are unreachable except through the gateway Second, how do we know decisions were made before connection Third, how do we know there is no fallback direct path A control that answers only one of these is incomplete even if it is technically sound.

The evidence that answers these questions should be retained in a form that survives tampering and can be searched later. Typical artifacts include allow-lists, firewall rule exports, gateway decisions, and vault release logs. These artifacts should be correlated by a common identifier, because an investigator rarely looks at one record in isolation. A decision without the action it authorized, or an action without the decision that permitted it, leaves a gap that undermines confidence.

Auditors commonly find that a gateway was deployed but legacy direct paths were never removed. This is usually a design issue rather than a tooling issue: the organization implemented the visible part of the control but not the part that proves it worked. Official guidance from NIST SP 800-53, the CIS Controls, and the relevant platform documentation supports the full evidence chain described here. A lab program that produces the complete chain demonstrates the control in a form that can be reviewed without access to production systems.

## Operational pitfalls

Beyond the common mistakes already discussed, several operational pitfalls appear repeatedly in the privileged access gateway deployments.

- a new cloud resource is created outside the gateway allow-list
- protocol support is assumed rather than documented
- a second gateway runs a different policy version
- availability is provided by a break-glass direct login
- gateway logs are stored only locally

Each pitfall has the same underlying cause: the control is treated as a configuration task rather than as a continuing process. Systems change, people change roles, and integrations drift. A control that was correct at deployment can be wrong six months later. Schedule a periodic check that compares the deployed state with the approved design, and treat a mismatch as a finding rather than as a minor discrepancy. Keep the check small enough that it actually runs; a perfect review that nobody performs is worse than a simple review that does.

## Key takeaways

1. A gateway is the controlled entry point for privileged administrative connections.
2. Network segmentation is what makes the gateway mandatory rather than optional.
3. The gateway authenticates, authorizes, and relays; a session manager records and filters.
4. Credentials should come from a vault, never from gateway configuration.
5. Fewer supported protocols mean a smaller attack surface.
6. Availability must be achieved with redundant gateways, not direct bypasses.

## References

- [Microsoft Learn: Just-in-time VM access](https://learn.microsoft.com/en-us/azure/defender-for-cloud/just-in-time-access-usage) — Microsoft. Accessed 2026-11-27.
- [NIST SP 800-207: Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [Microsoft Learn: Privileged access security](https://learn.microsoft.com/en-us/security/privileged-access-workstations/privileged-access-overview) — Microsoft. Accessed 2026-11-27.
- [OpenSSH manual pages](https://man.openbsd.org/sshd_config) — OpenBSD project. Accessed 2026-11-27.
- [HashiCorp Vault Documentation](https://developer.hashicorp.com/vault/docs) — HashiCorp. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5: AC-2, AC-4, AC-6](https://csrc.nist.gov/pubs/sp/800/53/r5/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [CIS Controls v8: Control 12 Network Infrastructure Management](https://www.cisecurity.org/controls/v8) — Center for Internet Security. Accessed 2026-11-27.
- [MITRE ATT&CK: Remote Services T1021](https://attack.mitre.org/techniques/T1021/) — MITRE. Accessed 2026-11-27.
