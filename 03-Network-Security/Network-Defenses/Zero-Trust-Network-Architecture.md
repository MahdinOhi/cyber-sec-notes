---
title: Zero Trust Network Architecture
aliases:
  - Zero Trust Architecture
  - ZTA Network Implementation
tags:
  - network-security
  - zero-trust
  - identity
  - architecture
type: defense-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Zero Trust Network Architecture

> [!info]+ Key idea
>
> Zero trust removes the idea that being inside a network makes a user or device trustworthy. Every request is authenticated, authorized, and encrypted, and access is granted per session to the specific resource needed, not to the whole network.

## What zero trust means

Traditional security used a castle-and-moat model: strong controls at the perimeter, implicit trust inside. Once a user or device crossed the boundary, it could usually reach most internal systems. That assumption fails when credentials are stolen, when attackers get in through phishing, or when applications live in multiple clouds.

Zero trust is a design philosophy formalized in NIST SP 800-207. Its core statement is that no subject (user, device, or application) is trusted merely because of its network location. Access is decided per request using identity, device state, and policy, and is monitored continuously. The concept note `Zero-Trust-Architecture.md` in Security-Fundamentals introduces the idea; this note implements it in network terms.

## The seven principles

NIST SP 800-207 lists ten tenets; the seven most relevant to network design are:

1. All data sources and computing services are considered resources, wherever they live.
2. All communication is secured regardless of network location, using encryption such as [[TLS]].
3. Access to individual resources is granted per session, not as network-wide access.
4. Policy decides access based on identity, device posture, and context, not IP address alone.
5. The system observes and logs all traffic and evaluates trust continuously.
6. Authentication and authorization happen before access, and are re-evaluated as risk changes.
7. Least privilege is applied: only the minimum access needed for the task.

These principles turn a network from a trusted highway into a set of individually guarded doors.

## The logical architecture

Zero trust is not one product. It is a set of components working together. The diagram follows the NIST model.

```mermaid
flowchart TB
    SUBJ["Subject<br/>user or device"]
    PEP["Policy Enforcement Point<br/>gateway / agent"]
    PDP["Policy Decision Point<br/>engine"]
    PIP["Policy Information Point<br/>identity, device posture, threat intel"]
    RES["Resource<br/>application or data"]
    LOG["Continuous monitoring<br/>logs and analytics"]

    SUBJ -->|"request with credentials"| PEP
    PEP -->|"authorization request"| PDP
    PDP <-->|"attributes and context"| PIP
    PDP -->|"allow / deny / revoke"| PEP
    PEP -->|"per-session access"| RES
    PEP --> LOG
    PDP --> LOG
    LOG -->|"risk signal"| PIP
```

The subject is a user or device wanting access. The policy enforcement point, or PEP, is the component that actually allows or blocks the connection, such as a gateway or a host agent. The policy decision point, or PDP, is the brain that decides; it consults a policy information point for identity records, device health, and threat information. Logs feed monitoring, which can change the context the PDP uses, for example by raising risk when a device behaves strangely.

Understanding the split between PEP and PDP is essential. In older networks, the firewall made both the decision and the enforcement locally. In zero trust, decisions are centralized and consistent while enforcement happens close to the resource.

## From concept to network controls

Zero trust maps onto the controls already in this module.

| Zero trust idea | Implementing control | Note |
|---|---|---|
| Verify explicitly | MFA, device certificates, 802.1X | [[NAC-Implementation]] |
| Least privilege | Per-application allowlists, microsegmentation | [[Microsegmentation]] |
| Assume breach | Segmentation, DMZ, east-west monitoring | [[Internal-Network-Segmentation]] |
| Encrypt everywhere | TLS, IPsec, VPN | [[TLS]] |
| Per-session access | Short-lived credentials, VPN per resource | [[Secure-Remote-Access]] |
| Continuous evaluation | Logging, anomaly detection | Monitoring section |

The important point is that zero trust does not replace segmentation or firewalls. It changes how decisions are made: identity and context become primary, and network location becomes just one input.

## A practical lab implementation

You cannot buy "zero trust" in a box, but you can model its behaviour in a lab.

1. Put resources on a server VLAN (`10.0.30.0/24`) that is not broadly routable from the user VLAN.
2. Place a gateway (a Linux VM with nftables or a pfSense VM) as the only path to that VLAN.
3. Require authentication before the gateway permits a flow; in the lab this can be a certificate or an 802.1X session from [[NAC-Implementation]].
4. Allow only the specific port the user needs, and only for the duration of the session.
5. Log every decision.

A simplified nftables rule set on the gateway might permit the management subnet to reach one application port only:

```bash
# Purpose: per-resource allowlist on a lab zero-trust gateway (Ubuntu 24.04, nftables 1.0.x)
sudo nft add table inet ztgw
sudo nft add chain inet ztgw forward '{ type filter hook forward priority 0; policy drop; }'
sudo nft add rule inet ztgw forward ct state established,related accept
sudo nft add rule inet ztgw forward ip saddr 192.168.56.0/24 ip daddr 10.0.30.20 tcp dport 443 ct state new accept log prefix "zt-allow "
```

This is not full zero trust, because the source is still identified by IP, but it demonstrates the key behaviour: one subject, one resource, one port, and a log record. A real deployment replaces the source address with an authenticated identity supplied by the PDP.

> [!warning]+ Access-affecting rule set
>
> A default-drop forward policy on the only gateway to a resource can lock out legitimate users and administrators. Keep console access, maintain a break-glass management path, snapshot the VM, and roll back with `sudo nft delete table inet ztgw`. Never remove the established/related rule, or replies to allowed sessions will be dropped.

## Comparison with perimeter security

| Aspect | Perimeter model | Zero trust model |
|---|---|---|
| Trust basis | Network location | Identity, device, context |
| Scope of access | Whole network after login | Single resource per session |
| Encryption | Edge only, internal plaintext | End-to-end or TLS everywhere |
| Lateral movement | Easy after entry | Blocked by policy and monitoring |
| Management | Device-centric rules | Central policy, distributed enforcement |
| Failure mode | Perimeter breach is catastrophic | Individual resource compromise is contained |

Zero trust is not a claim that nothing is trusted. It is a claim that trust must be earned and re-evaluated rather than assumed from location. NIST describes it as a set of principles, not a single architecture, so implementations vary.

## Attack surface and threat coverage

Zero trust directly addresses several attack patterns from Module 2.

- Stolen credentials: MFA and device posture mean a password alone is insufficient.
- Lateral movement: per-resource policy prevents scanning and access to other systems.
- Network pivoting: there is no broad network path to pivot through.
- Insider threat: least privilege and logging limit what an insider can reach.
- Compromised device: device health checks can deny access to an unhealthy endpoint.
- Tunneling and covert channels: egress policy and monitoring make unexpected destinations visible.

Its limits matter too. Zero trust cannot fix an unpatched vulnerability in an allowed application, and it depends on accurate identity and device data. A poorly implemented zero trust system can become an availability risk if the PDP is unreachable.

## Deployment considerations

A migration usually follows this path:

1. Inventory resources and identities; you cannot protect what you cannot name.
2. Introduce strong identity with MFA and certificates.
3. Move applications behind a PEP, starting with the most sensitive.
4. Add microsegmentation for east-west traffic.
5. Centralize logging and build continuous evaluation.
6. Remove implicit network-wide access as the last step.

Performance matters: if every flow requires a decision from a central PDP, latency and availability become concerns. Real systems cache decisions for short periods and place PEPs close to workloads. Plan for PDP outage behaviour, fail-open versus fail-closed, explicitly.

## Enterprise and current practice

Large organizations often combine zero trust with software-defined perimeter principles and identity-aware proxies. The trend is toward policy as code, where access rules are versioned and reviewed like software. NIST SP 800-207 and CISA guidance both emphasise that zero trust is a journey: organizations adopt capabilities incrementally, guided by risk, rather than replacing everything at once.

## Deployment models from NIST SP 800-207

NIST does not prescribe a single product layout. It describes several deployment models, and an organization may combine them.

| Model | How enforcement works | Best fit |
|---|---|---|
| Device agent or gateway | Software on each device or a gateway mediates access | Managed endpoint fleets |
| Enclave-based | A gateway protects a group of resources; legacy assets sit behind it | Data centres with older systems |
| Resource portal | A single portal fronts applications, often with identity-aware proxying | Application-heavy environments |
| Software-defined perimeter | A controller authenticates devices and brokers connections | Distributed and cloud workloads |

In the device agent model, each endpoint has software that requests access from the control plane before connecting to a resource. In the enclave model, a gateway sits in front of a group of resources and performs the PEP role for devices that cannot run an agent. The resource portal model is common for web applications: the user authenticates to a portal and is then shown only the applications they may use, which is essentially an identity-aware proxy. The software-defined perimeter model separates the control plane from the data plane so that connections are established only after authentication and authorization, and the resource remains invisible to unauthenticated clients.

For a lab, the gateway model is the most practical: one Linux or pfSense VM acts as the PEP, with nftables rules representing policy from a PDP. The important learning outcome is not the specific product but the separation of decision from enforcement, which is what lets policy stay consistent as the network grows.

## Trust evaluation and policy representation

A zero trust system continuously evaluates trust rather than granting permanent access. A simplified evaluation uses an attribute set and a policy.

```json
{
  "subject": "labuser",
  "device": "laptop-0142",
  "device_posture": { "disk_encrypted": true, "patch_level": "current" },
  "resource": "finance-app",
  "context": { "time": "09:15", "location": "office", "risk_score": 12 },
  "policy": {
    "required_groups": ["finance"],
    "max_risk_score": 30,
    "require_encrypted_device": true,
    "session_lifetime_minutes": 60
  },
  "decision": "allow"
}
```

Each field contributes to the decision. The subject identity must be in the required group, the device posture must satisfy the encryption requirement, and the risk score must be below the threshold. If any check fails, the PDP returns deny or a restricted access level. Continuous evaluation means these attributes are re-checked during a session: if the device posture changes or the risk score rises, access can be revoked without waiting for the session to expire.

A practical trust algorithm scores signals and compares the total with a threshold. Typical signals include authentication strength, device health, location, time of day, and recent behaviour. Weights reflect organizational risk appetite. The policy must be explicit about what happens at the boundary: allow with monitoring, require step-up authentication, or deny. Ambiguous thresholds make the system unpredictable and erode user trust.

## Migration case study: a small office

Consider a small office that currently has a flat internal network and a single perimeter firewall. A migration might proceed as follows.

Phase one establishes identity. Multi-factor authentication is enabled for all administrative accounts, and a directory group structure is defined. No network changes are made yet, so risk is low and users notice little.

Phase two introduces a management VLAN and moves firewall, switch, and server administration interfaces onto it. Administrative access from the user VLAN is blocked. This is a classic segmentation step and already reduces the impact of a compromised laptop.

Phase three places the internal finance application behind a gateway. Users reach it through the gateway, which authenticates each session and permits only the finance group. The application is no longer reachable directly from the user VLAN. Traffic is logged at the gateway, giving the first per-user access records.

Phase four adds device posture checks and microsegmentation for the server VLAN. Workloads receive roles, and only required flows are permitted. The old flat allow rules are removed only after flow monitoring confirms they are unused.

At each phase the team keeps the previous path available for rollback and validates that legitimate work still functions. Trying to perform all four phases at once would create a large outage and make it impossible to identify which control caused a problem.

## Failure and recovery design

Zero trust introduces a dependency that traditional networks do not have: the control plane. If the PDP is unavailable, the PEP must decide what to do.

- Fail closed denies new access when the PDP cannot be reached. This is secure but can stop work entirely.
- Fail open permits access based on cached authorization. This preserves availability but can extend access to a revoked user or unhealthy device.
- Cached decisions with short lifetimes are a common compromise. A PEP caches a decision for minutes, not days, and refreshes it when the PDP returns.

The right choice depends on the resource. Administrative access to a firewall should fail closed; access to a low-sensitivity internal wiki might tolerate a short fail-open window. Document the decision per resource and test it by temporarily stopping the PDP in a lab.

Another failure mode is stale identity data. If a user is disabled in the directory but the PDP still has a cached record, access may persist. Integrate revocation events and short-lived tokens so that changes propagate quickly. Finally, ensure that logging continues when enforcement fails; otherwise an outage becomes invisible.

## Per-session access flow

The practical difference between network-wide access and zero trust is easiest to see in a single session. The sequence below follows a user accessing one application through an identity-aware gateway.

```mermaid
sequenceDiagram
    participant U as User
    participant P as Identity-aware gateway (PEP)
    participant D as Policy engine (PDP)
    participant I as Identity store (PIP)
    participant A as Application
    participant L as Log collector

    U->>P: Request application with credentials
    P->>D: Authorization request with user, device, context
    D->>I: Fetch group membership and device posture
    I-->>D: Attributes
    D-->>P: Allow for 30 minutes to this application only
    P->>A: Forward request on behalf of user
    A-->>P: Response
    P-->>U: Response
    P->>L: Record decision and session metadata
    Note over P,A: After 30 minutes the decision expires and must be renewed
```

The gateway does not place the user on the application subnet. It forwards individual requests after a decision and records each one. When the decision expires, access stops until it is renewed. If the user tries a different application, a new decision is required, even though the network path might be the same. This is the mechanism that makes lateral movement difficult.

## Signals and telemetry

Continuous evaluation depends on signals from several sources. A zero trust design should define which signals it consumes before choosing products.

- Identity signals: group membership, role, authentication method, and MFA state.
- Device signals: encryption status, patch level, endpoint protection health, and certificate validity.
- Network signals: source address, geolocation, and whether the network is managed.
- Behavioural signals: unusual access times, abnormal data volumes, and impossible travel.
- Threat signals: indicators from IDS, endpoint detection, and external intelligence feeds.

These signals feed the policy information point. The quality of decisions depends on the freshness and accuracy of this data; a stale device posture record can grant access to an unhealthy machine. Logging is both a detection input and a compliance record, so every decision, allow or deny, should be recorded with the signals that produced it. [[Firewall-Logging]] covers log structure, and the monitoring section of this module covers correlation.

## Common implementation pitfalls

- Treating zero trust as a product purchase rather than a design change. A device with an identity feature does not create a zero trust architecture by itself.
- Leaving a broad fallback path, such as a full-network VPN, for convenience. Attackers will use the broad path.
- Granting permanent access instead of per-session access, which defeats continuous evaluation.
- Ignoring the PDP outage case, so an identity service failure becomes a network outage.
- Failing to inventory resources and identities. Policy cannot refer to things it cannot name.
- Over-restricting without monitoring, which breaks applications and pushes users to find workarounds.

Each pitfall has a design-level remedy: remove the fallback path, shorten sessions, test failure behaviour, and maintain an inventory. The migration case study above shows how to do this incrementally.

## Verification checklist

1. Confirm a user can reach only the assigned resource and not the whole subnet.
2. Revoke the session and confirm access stops.
3. Confirm an unhealthy or unknown device is denied.
4. Confirm all access decisions appear in logs.
5. Confirm the system behaves as intended when the PDP is temporarily unavailable.

## References

- [NIST SP 800-207: Zero Trust Architecture](https://doi.org/10.6028/NIST.SP.800-207) — NIST, August 2020. Accessed 2026-11-23.
- [CISA: Zero Trust Maturity Model](https://www.cisa.gov/zero-trust-maturity-model) — CISA, current. Accessed 2026-11-23.
- [NIST SP 800-41 Rev. 1: Guidelines on Firewalls and Firewall Policy](https://doi.org/10.6028/NIST.SP.800-41r1) — NIST, September 2009. Accessed 2026-11-23.
- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF, August 2018. Accessed 2026-11-23.
- [Microsoft Learn: Zero Trust Guidance](https://learn.microsoft.com/en-us/security/zero-trust/) — Microsoft, current. Accessed 2026-11-23.
- [nftables Wiki: Quick Start](https://wiki.nftables.org/wiki-nftables/index.php/Quick_start/nftables_examples) — nftables project, current. Accessed 2026-11-23.
