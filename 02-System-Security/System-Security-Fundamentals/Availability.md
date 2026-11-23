---
title: Availability
aliases:
  - System Availability
  - Uptime and Resilience
tags:
  - system-security
  - fundamentals
  - objectives
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Availability

> [!info]+ Key idea
>
> Availability means authorised users can use a system when they need it. It is an engineering property built from redundancy, capacity, and recovery — and it is also a security objective, because attackers can deny service without breaking encryption or changing a single record.

## Definition and scope

Availability is the property that a system, service, or data is accessible and usable by authorised parties when required. It includes uptime (the proportion of time a service works), performance under load, and the ability to recover after failure.

The objective is often expressed as a percentage: 99.9% uptime allows roughly 8.8 hours of downtime per year; 99.99% allows about 53 minutes. Those numbers are useful only if you define what "working" means. A server that answers slowly or returns stale data may be technically up but practically unavailable.

Availability depends on every layer in [[What-Is-a-Computer-System]]. A firmware fault can prevent boot; a full disk can stop writes; an exhausted service pool can refuse connections; a saturated network link can drop packets. Because the causes are so varied, availability work spans hardware, operating systems, applications, and operations.

## Why attackers target availability

Denial of service is attractive to attackers because it is easier than gaining unauthorised access. You do not need valid credentials, a working exploit, or knowledge of the data — only a way to consume more of a limited resource than the system has.

Motives include extortion (ransomware and denial-of-service threats), protest, competition, revenge, and distraction. Availability attacks are also used as a smokescreen: while defenders scramble to restore a service, a quieter intrusion proceeds elsewhere. In the breach scenario in [[Introduction-to-System-Security]], encryption of the file server was an availability attack with a confidentiality dimension.

> [!note]+ The resource view
>
> Every availability attack targets a finite resource: CPU time, memory, disk space, file descriptors, network bandwidth, database connections, or human attention. Identifying the limiting resource is the first step in both attacking and defending.

## Measuring availability

Several terms appear repeatedly and are often confused.

- Uptime is the time a service operates normally, usually expressed as a percentage over a period.
- Mean Time Between Failures (MTBF) estimates how long a component works before failing; Mean Time To Repair (MTTR) estimates how long recovery takes.
- A Service Level Agreement (SLA) is a commitment about availability, often with financial consequences if missed.
- Recovery Time Objective (RTO) is the maximum acceptable time to restore service after an incident.
- Recovery Point Objective (RPO) is the maximum acceptable amount of data loss, measured in time — for example, "no more than 15 minutes of transactions."

RTO and RPO are design inputs, not measurements. If a business says its payment service has an RTO of 30 minutes and an RPO of 5 minutes, the architecture must provide failover that fast and backups or replication frequent enough to lose at most five minutes of data. Those requirements drive decisions about hot spares, synchronous replication, and backup schedules. [[Backup-Security]] continues this topic in Module 2.

A simple relationship is worth remembering: availability depends on how often things fail and how quickly they recover. Redundancy reduces the effect of a failure; good monitoring and procedures reduce recovery time.

## Mechanisms for availability

### Redundancy and failover

Redundancy means having more capacity or more components than strictly needed, so one failure does not stop the service. Common forms include redundant power supplies, multiple network links, disk arrays, multiple application instances behind a load balancer, and databases with replicas.

Failover is the automatic or manual switch to a standby component when the active one fails. The diagram shows a typical web service design.

```mermaid
flowchart TD
    USER["Users"] --> LB["Load balancer with health checks"]
    LB --> A["Application instance A"]
    LB --> B["Application instance B"]
    A --> DBP["Primary database"]
    B --> DBP
    DBP -->|asynchronous replication| DBR["Standby database"]
    DBP --> BACKUP["Off-site backups"]
    HEALTH["Monitoring and alerting"] --> LB
    HEALTH --> DBP
```

Health checks let the load balancer stop sending traffic to a failed instance. Database replication provides a standby, and off-site backups cover the case where both primary and standby are lost. Monitoring closes the loop by alerting operators.

Notice that each element addresses a different failure: instance failure, database failure, site failure, and silent degradation. A design with only one of them leaves a gap.

### Capacity planning

Capacity planning ensures resources exceed expected demand with headroom. It uses measurements of normal and peak load, growth trends, and an understanding of how the system behaves as it approaches limits. A service that handles 1,000 requests per second at 40% CPU has roughly 2.5 times headroom at current load; if traffic doubles, it is near saturation.

Limit resources explicitly so one workload cannot consume everything. On Linux, `ulimit -a` shows per-process limits such as open files and stack size; systemd units can set `LimitNOFILE` and memory limits. On Windows, Job Objects and service settings serve a similar purpose.

### Backups and recovery

Backups protect against data loss, accidental deletion, corruption, and ransomware. Their value depends on whether restoration works, so a backup that has never been restored is a hypothesis, not a control. Test restores on a schedule, keep copies isolated from production credentials, and monitor backup jobs.

### Graceful degradation and rate limiting

Not every component must work at full capacity. A well-designed system sheds less important work under stress: it may disable recommendations, queue background jobs, or serve cached content. Rate limiting caps how many requests a client can make in a period, protecting backend resources. Timeouts and circuit breakers stop a service from waiting indefinitely on a failing dependency and cascading the failure.

## Attacks against availability

### Denial of service categories

A denial-of-service (DoS) attack makes a service unavailable to legitimate users. A distributed denial-of-service (DDoS) attack uses many sources, often a botnet (a network of compromised machines under an attacker's control), making simple blocking ineffective.

- Volumetric attacks flood the network link with more traffic than it can carry. Amplification attacks use misconfigured public services to multiply a small request into a large response directed at the victim.
- Protocol attacks consume state in network devices or hosts. A SYN flood, for example, sends many TCP connection requests without completing the handshake, filling the server's table of half-open connections.
- Application-layer attacks send requests that are expensive to process, such as complex database queries or large file exports. These use relatively little bandwidth and can be hard to distinguish from real users.

### Ransomware and destructive attacks

Ransomware encrypts files to deny access, as described in the opening scenario. Wiper malware destroys data outright. Both attack availability directly and often target backups first, because restoring is the defender's main recovery path.

### Resource exhaustion and logic flaws

Availability can fail without malware. An unbounded queue, a memory leak, a missing timeout, or a loop that never terminates all consume resources until the service stops. A single user uploading a very large file to a service without a size limit is an accidental DoS; an attacker doing it deliberately is an attack.

### Dependency and supply-chain failures

A service may depend on DNS, an identity provider, a payment gateway, or a cloud API. If a dependency fails, the service can fail even when its own hosts are healthy. Understanding these dependencies is part of [[Threat-Modeling-Fundamentals]] and [[System-Security-Architecture]].

## Observing availability on a host

The following read-only commands reveal capacity and service state. Assume Ubuntu 24.04 unless stated otherwise; illustrative output is labelled.

```bash
# Example output on Ubuntu 24.04 (illustrative)
uptime
#  08:12:33 up 14 days,  3:11,  2 users,  load average: 0.12, 0.18, 0.21
```

The three load averages cover 1, 5, and 15 minutes. They represent the number of runnable processes; compare them with the number of CPU cores from `nproc`. A load average consistently above the core count suggests saturation.

```bash
nproc
# 4

free -h
#                total        used        free      shared  buff/cache   available
# Mem:           3.8Gi       1.1Gi       220Mi        12Mi       2.5Gi       2.4Gi
# Swap:          1.0Gi          0B       1.0Gi
```

`free -h` shows memory in human-readable units. The `available` column estimates memory that can be allocated without swapping; when it approaches zero, the system may start killing processes.

```bash
df -h
# Filesystem      Size  Used Avail Use% Mounted on
# /dev/sda1        40G   26G   12G  69% /
```

`df -h` reports filesystem usage. A full disk stops logs, databases, and updates. Monitoring disk growth is a core availability task.

```bash
ss -tulpn | head -n 10
# Example output (illustrative)
# Netid  State   Recv-Q  Send-Q  Local Address:Port   Peer Address:Port
# tcp    LISTEN  0       128     0.0.0.0:22           0.0.0.0:0
```

`ss` shows sockets; `-t` selects TCP, `-u` UDP, `-l` listening sockets, `-p` the owning process, and `-n` numeric output. Knowing which services listen, and on which interfaces, is the basis for both exposure management and normal-operation baselines.

To check recent service failures:

```bash
systemctl is-failed --all
# Example output (illustrative)
# 0 loaded units listed as failed

journalctl -u ssh --since "1 hour ago" --no-pager | tail -n 20
# Example output (illustrative, abbreviated)
# Nov 23 07:58:11 lab-host sshd[812]: Accepted publickey for labuser from 192.168.56.10
```

`is-failed` lists units in a failed state; `journalctl -u` filters logs by unit and `--since` by time. Regular review of failed units catches degradations before users report them.

On Windows, `Get-Service` and `Get-Counter` provide similar information:

```powershell
# Windows 11 23H2 / Windows Server 2022 (illustrative output)
Get-Service -Name sshd | Select-Object Name, Status, StartType
# Name   Status  StartType
# ----   ------  ---------
# sshd   Running Automatic

Get-Counter '\Processor(_Total)\% Processor Time' -SampleInterval 1 -MaxSamples 3
# Example output (illustrative)
# Timestamp                 CounterSamples
# ---------                 --------------
# 11/23/2026 08:12:34       \\LABHOST\processor(_total)\% processor time : 12.4
```

`Get-Counter` samples a performance counter; the example reads total CPU utilisation three times at one-second intervals.

## Detection and response

Availability monitoring should answer two questions: is the service working from a user's perspective, and which resource is limiting it?

- Synthetic monitoring performs the same request a user makes, from outside the service, at regular intervals. It catches failures that internal health checks miss.
- Resource monitoring tracks CPU, memory, disk, connections, queue depth, and dependency latency, with alerts before limits are reached.
- Log monitoring detects error spikes and repeated authentication failures that may indicate an attack.
- Anomaly detection flags traffic volumes or request patterns far outside the baseline.

When an availability attack occurs, the response is to preserve capacity: apply rate limits, block or sinkhole malicious sources where possible, scale out if headroom exists, enable a content delivery network or scrubbing service for volumetric traffic, and protect the management plane so operators can still act. For ransomware, isolate affected hosts, protect backups from modification, and follow the recovery plan defined by RTO and RPO.

> [!warning]+ Availability work can conflict with other objectives
>
> Automatically failing over to a replica that lags behind improves availability but may serve stale data, harming integrity. Relaxing authentication under load improves throughput but weakens confidentiality. Document such trade-offs rather than hiding them.

## Advanced considerations

Cloud environments change the economics of availability. Autoscaling adds instances on demand, but it also creates new failure modes: a misconfigured scaling policy can drive up cost, and shared control planes can fail across regions. Multi-region designs improve resilience but require careful data consistency decisions.

Chaos engineering deliberately injects failures in controlled conditions to test resilience. It only makes sense once monitoring and rollback are mature; otherwise it causes outages rather than revealing them.

Capacity has a security dimension: an attacker can consume paid resources, a practice sometimes called resource hijacking or cryptojacking. Monitoring cost and usage is therefore part of availability and financial security.

## Summary

Availability keeps systems usable when needed. It is measured with uptime, RTO, and RPO, and achieved through redundancy, capacity planning, rate limiting, and tested recovery. Attacks range from volumetric floods to ransomware and simple resource exhaustion. Defences must be monitored, because an untested failover or untested backup is not a working control.

## References

- [NIST SP 800-12 Rev. 1: An Introduction to Information Security](https://doi.org/10.6028/NIST.SP.800-12r1) — National Institute of Standards and Technology, June 2017. Accessed 2026-11-23.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls for Information Systems and Organizations](https://doi.org/10.6028/NIST.SP.800-53r5) — National Institute of Standards and Technology, 2020, updated 2022. Accessed 2026-11-23.
- [NIST SP 800-34 Rev. 1: Contingency Planning Guide for Federal Information Systems](https://doi.org/10.6028/NIST.SP.800-34r1) — National Institute of Standards and Technology, May 2010. Accessed 2026-11-23.
- [RFC 4949: Internet Security Glossary, Version 2](https://www.rfc-editor.org/rfc/rfc4949) — R. Shirey, IETF, August 2007. Accessed 2026-11-23.
- [Ubuntu Server Documentation](https://documentation.ubuntu.com/server/) — Canonical, current. Accessed 2026-11-23.
- [Microsoft Learn: Windows performance monitoring](https://learn.microsoft.com/en-us/windows-server/administration/performance-tuning/) — Microsoft, current. Accessed 2026-11-23.
