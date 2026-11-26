---
title: Cloud Exposure Assessment Scenario
aliases:
  - Cloud Exposure Lab
  - Simulated Cloud Scenario
tags:
  - penetration-testing
  - scenario
  - advanced
  - cloud
type: scenario
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Advanced-Multi-Stage
difficulty: advanced
---

# Cloud Exposure Assessment Scenario

> [!info]+ Key idea
> In this scenario the learner assesses a simulated cloud environment built from local containers and offline configuration files, focusing on misconfiguration exposure without touching any real cloud account.

> [!warning]+ Authorized labs only
> Perform every action in this note on personal virtual machines, isolated lab networks, CTF platforms, or systems with written permission. Technical reachability never equals authorization. Do not scan, exploit, or alter public systems or third-party infrastructure.

> [!note]+ Platform availability
> Verify availability, account rules, and licensing for every named tool or lab platform before use.

## Scenario Title

Cloud Exposure Assessment Scenario. This scenario simulates a cloud environment using local containers and offline configuration files. The learner assesses identity and access configuration, exposed services, container settings, and infrastructure-as-code files. No real cloud account, no public endpoint, and no provider API is contacted. The learner stays inside an isolated lab.

Cloud assessments are common in modern security work. The core skill is reading configuration and understanding trust boundaries. This lab reproduces that skill safely. The learner reviews locally stored policy documents, container definitions, and service banners to find exposure. The learner does not attempt to access any real provider service.

The deliverable is a cloud style assessment report with findings about configuration exposure and a remediation plan. The scenario contains no solution note, so the learner self-reviews against Expected Observations and quality standards.

## Difficulty Level

Advanced. The learner should understand identity and access management concepts, containers, and basic networking from earlier modules. The scenario introduces cloud specific terms such as role, policy, permission boundary, and infrastructure as code. Each is defined when first used. The learner should read [[Cloud-Penetration-Testing]] from this domain and use path text to `03-Network-Security/` for container networking background.

The technical actions are simple file reads and local requests. The difficulty is conceptual. A cloud misconfiguration often depends on which principal has which permission under which condition. The learner must reason about that without a live provider console.

## Estimated Completion Time

Four to six hours. Setup and isolation checks take forty five minutes. Configuration file review takes ninety minutes. Container and service review takes ninety minutes. Analysis and verification take one hour. Reporting takes ninety minutes. Cleanup takes thirty minutes. A learner new to identity policy language should allow extra reading time.

## Learning Objectives

After completing this scenario the learner can:

1. Describe why a simulated lab is a safe way to learn cloud assessment skills.
2. Read a local policy file and state which actions it allows.
3. Identify an overbroad permission and explain its exposure.
4. Review a container definition for risky settings read-only.
5. Observe a local service banner without contacting a public endpoint.
6. Distinguish a cloud control plane from a data plane in the simulation.
7. Rate findings with CVSS v4.0 and write cloud specific remediation.
8. State clearly that no real cloud resource was contacted.

Each objective is checked by a reviewer who inspects the evidence index and the report limitations.

## Background Story

Northwind Labs builds a fictional cloud training environment. The company exports a set of sample policy documents and container definitions into the isolated lab and runs the containers locally. The learner is asked to review these artifacts as if preparing for a cloud configuration assessment. The engagement letter names only the local files and local container addresses as in scope.

The letter explicitly prohibits contacting any real cloud provider, using any real credential, and accessing the internet. It authorizes reading local files, making HTTP requests to local container endpoints, and documenting findings. The learner must confirm that the container network cannot reach the internet before starting.

The story is fictional. The policy documents contain lab roles and fictional account names. No real secret is present. The learner should treat the artifacts as sensitive and keep them in the lab.

## Lab Architecture

The lab runs on a single host with an internal-only virtual switch. An attacker workstation at `192.168.56.10` runs a container runtime with three lab containers on a local network. A simulated management endpoint runs at `192.168.56.66` and exposes a read-only status API. A local folder contains exported policy JSON files, a container definition file, and a network diagram in text form.

The policy files describe roles such as a lab admin role and a lab read role. One file contains an overbroad allow statement. The container definition contains a privileged mode flag and a mounted host path for simulation. These are deliberate training artifacts. No real cloud service is involved.

Snapshots of the workstation and a saved copy of the artifact folder exist. The learner verifies that no container has a route to the internet.

## Required Software

The attacker workstation needs `curl`, a text editor, `jq` for reading JSON, and a container runtime command line for read-only inspection such as `docker inspect`. Optional tools include a local policy linter if supplied by the instructor. The learner must not install cloud provider command line tools that could contact a real service.

Illustrative read-only command:

```bash
jq '.Statement[] | {Effect, Action, Resource}' policy-lab.json
```

The `jq` filter selects the effect, action, and resource fields from a policy statement. The learner explains that reading a policy is like reading a rule book. The effect says allow or deny. The action names an operation. The resource names what the operation applies to.

The learner should read the help for each tool and confirm that no command contacts a provider endpoint. All commands run against local files or local addresses.

## Network Topology

All components are local. The diagram shows the simulated control plane and data plane and the explicit absence of an internet route.

```mermaid
flowchart TD
  A["Attacker VM 192.168.56.10"] -->|Read local files| B["Policy Artifacts Folder"]
  A -->|Local HTTP| C["Simulated Management Endpoint 192.168.56.66"]
  A -->|Runtime inspect| D["Local Containers"]
  C -->|No route| E["Real Cloud Provider"]
  D -->|No route| E
```

The learner should read the diagram as a safety guarantee. The real cloud provider is disconnected. If any tool tries to reach it, the learner stops. The simulated management endpoint is a local teaching aid, not a real control plane.

## Scope and Authorization

The letter names the artifact folder, the three local containers, and the simulated management endpoint as in-scope. It authorizes file reads, local HTTP requests, and read-only container inspection. It prohibits contacting real cloud providers, using real credentials, changing container state, and accessing the internet.

The learner writes the scope and the prohibitions at the top of the activity log. The learner verifies isolation with a routing check and records it. The learner also confirms that no environment variable contains a real provider key. If a value looks like a key, the learner does not read or record it and asks the instructor.

Data handling follows [[Data-Handling-and-Privacy]]. Policy files may contain fictional account names. The learner keeps them in the lab and does not publish them. See [[Cloud-Provider-Restrictions]] for the real world policy background.

## Initial Conditions

The container runtime is running with three lab containers. The artifact folder is present. Snapshots exist. The learner has the letter and has not run any command against a container or file.

The learner first verifies that no default route leads to the internet. The learner records the check. The learner then lists the artifact folder names without opening files. The learner records the file list in the activity log.

The learner prepares two tables. One is a policy table with columns for role, effect, action, resource, and note. The other is a container table with columns for container, image, setting, value, and note. Both tables are filled from local evidence.

## Starting Information

The learner starts with the artifact folder path, the management endpoint address, and the letter. No policy summary is provided. The learner must read the files.

The first file is a policy document in JSON. The learner uses `jq` to list the statements in readable form. The learner writes each statement as a plain English sentence. For example, a statement that allows an action on all resources becomes the sentence this role can perform that action on everything.

The learner should avoid assuming that a role name reflects its actual permissions. A role called read only might have an allow statement that is broader than the name suggests. The learner reads the statements rather than trusting names.

## Reconnaissance Tasks

The learner reviews the network diagram in text form and records the local address range. The learner confirms that the management endpoint is local with `curl -sI http://192.168.56.66/status` and records the response headers. The learner does not call any state changing endpoint.

The learner lists local containers with a read-only runtime command and records names and images. The learner compares the container list to the artifact folder. Any container without a matching definition is recorded as an observation and is not inspected deeply.

The learner reviews DNS or name resolution settings on the workstation and confirms that no external resolver is used for the lab names. The learner records the check. Reconnaissance ends with a short paragraph that states the local scope and confirms the absence of an external route.

## Enumeration Tasks

The learner enumerates policy statements from each JSON file. For each statement the learner records effect, action, and resource. The learner uses `jq` to extract fields and saves the output to an evidence file. The learner writes a plain English interpretation next to the file.

The learner enumerates container settings with `docker inspect` or the equivalent read-only command. The learner records settings such as privileged mode, host path mounts, published ports, and restart policy. The learner explains each setting in plain language. For example, privileged mode gives a container most of the host's kernel capabilities, which is risky in a real deployment.

The learner enumerates the management endpoint by reading its status response and recording the fields. The learner does not brute force routes or try other endpoints. Only the documented status route is used.

The learner ends with two complete tables and an evidence file for each row. The tables drive vulnerability analysis.

## Vulnerability Analysis Tasks

The learner reviews the policy table for overbroad statements. A statement that allows an action on all resources is a candidate finding. The learner states the precondition that a principal with that role exists. The learner explains the exposure in plain language. The learner does not assume the role is compromised.

The learner reviews the container table for risky settings. Privileged mode and host path mounts are candidate findings because a container escape could affect the host. The learner states that no escape was attempted and that the finding comes from configuration review.

The learner reviews the status endpoint response for information disclosure. The learner treats a local teaching endpoint as a simulation and states that a similar response on a real management service would be a finding.

The learner assigns CVSS v4.0 Base vectors with current metric names. The learner writes justifications in words. The learner records that these are configuration findings in a simulated lab and that business context would be added in a real assessment. The learner follows [[Manual-Vulnerability-Verification]] by confirming each setting from a second command or file.

## Exploitation Validation Tasks

No exploitation is performed against a real cloud service. Validation is configuration confirmation. The learner repeats the `jq` extraction for a policy finding and confirms the same statement. The learner repeats `docker inspect` for a container finding and confirms the same setting. The learner repeats the status request and confirms the same fields.

The learner does not attempt a container escape, does not mount a host path, and does not use any privileged capability. The lab may include a marker file to illustrate a host mount, but the learner only reads the configuration that references it. The learner does not open the marker file.

The learner writes a statement per finding that says what was observed by configuration review and what was not demonstrated. This separation protects the report from overstatement. See [[Safe-Validation-in-Labs]] and [[Demonstrating-Access-vs-Impact]].

The learner records that no real cloud provider endpoint was contacted. This statement is mandatory in the report.

## Privilege Analysis Tasks

The learner analyzes privilege in the policy model. A role is a collection of permissions assigned to a principal. The learner explains that an overbroad role increases the impact of a compromised principal because it allows more actions. The learner states that no principal was compromised in the lab.

The learner explains the difference between the simulated control plane and data plane. The control plane manages identity and configuration. The data plane carries application traffic. The management endpoint represents the control plane. The containers represent the data plane. A finding in one plane does not automatically prove a finding in the other.

The learner reviews container privilege read-only. A privileged container has more kernel capabilities. The learner explains that this crosses a boundary because the container shares the host kernel. No escape is attempted. The learner records the setting and the potential impact.

The learner closes by recommending least privilege for roles and removal of unnecessary privileged mode. Each recommendation has a read-only verification step.

## Evidence Collection Tasks

Evidence consists of captured command output and local files. The learner saves `jq` output, `docker inspect` output, and `curl` responses to named files. Each file has a note with command, target, timestamp, and interpretation. The learner records tool versions.

The learner checks every captured file for credential-like values. If a value looks like a key, the learner excludes the file and asks the instructor. The learner never reproduces a key value in a note. The learner follows [[Credential-Handling]] and [[Data-Handling-and-Privacy]].

The learner verifies that every finding cites an evidence file. The learner also verifies that every artifact in the folder is accounted for in the policy or container table. Unreviewed artifacts are either reviewed or listed as a limitation.

The evidence index includes a statement that all targets were local. The learner follows [[Evidence-Collection-PE]] and [[Evidence-Management-ROE]].

## Reporting Tasks

The report contains an executive summary, scope, methodology, limitations, a policy inventory, a container inventory, findings, and remediation. The learner states in the executive summary that the assessment used a simulated local cloud lab and that no real cloud resource was contacted.

Each finding includes the affected artifact, precondition, observation, impact, evidence reference, CVSS v4.0 Base vector, and remediation with verification. The learner reads [[Findings-Structure]] and [[Severity-Classification]]. The learner notes that business context would be added in a real assessment.

Findings are grouped by plane. Control plane findings concern identity and management settings. Data plane findings concern container settings and exposed services. The learner explains that this grouping helps a reader understand where a fix belongs.

The limitations section states that no provider API was used, no real credential existed, and no container escape was attempted. The learner also states that results apply to the saved artifact folder from a specific date. A peer reviewer verifies that no real provider name or endpoint appears as a tested target.

## Expected Observations

A typical lab produces illustrative output like the following.

```text
# jq output from a policy file
{
  "Effect": "Allow",
  "Action": "lab:Read",
  "Resource": "*"
}
```

The learner interprets the wildcard resource as broad scope. The finding is that the role can read all simulated resources. The learner does not claim that data was read.

```text
# docker inspect selected field
"Privileged": true
```

The learner interprets this as a container with elevated kernel capabilities. The finding is configuration exposure with a potential host impact. The learner does not attempt to use the setting.

## Hints

If `jq` returns nothing, check the JSON path and the file name. If a policy file uses nested statements, list the top level keys first. If `docker inspect` output is long, filter it with `jq` to the fields of interest. If a status request fails, confirm the local address and record the failure.

If an artifact looks like a real credential, stop and ask the instructor. Do not print it. If a finding needs a second source, use a different read-only command on the same local artifact. If the report starts to sound like a real cloud test, rewrite it to say simulated lab.

When writing remediation, assume the reader will apply the change in a real environment even though the lab is simulated. This keeps the advice useful.

## Common Mistakes

The first mistake is contacting a real cloud provider. The letter forbids it and the lab does not need it. The second mistake is recording a credential-like value in evidence. The third mistake is treating a role name as proof of its permissions.

A fourth mistake is attempting a container escape to prove a finding. A fifth mistake is confusing the simulated control plane with the data plane. A sixth mistake is omitting the statement that no real cloud resource was contacted. A seventh mistake is using an outdated OWASP category list for web components.

Learners also forget to verify that no internet route exists before starting. Finally, some learners write remediation that is too generic. The advice should name the role, the setting, or the artifact.

## Cleanup Instructions

The learner closes all local sessions and stops any read-only tool. The learner does not change container state. The learner confirms that no real cloud endpoint was contacted. The instructor stops the lab containers and restores the workstation snapshot. The learner records snapshot names and time.

The learner verifies that no credential-like value remains in the evidence folder. The learner confirms that no evidence left the lab. The virtual switch remains internal only. The cleanup note states that no provider API was used and no container setting was changed.

The learner writes the cleanup summary into the report appendix. Cleanup standards are in [[Cleanup-and-Restoration]].

## Discussion Questions

1. Why is a simulated local lab appropriate for learning cloud assessment skills?
2. How does a wildcard resource in a policy statement increase exposure?
3. What is the difference between the simulated control plane and data plane?
4. Why should a tester avoid attempting a container escape during a configuration review exercise?
5. How would business context change the priority of an overbroad role finding?
6. What must the report say about real cloud resources, and why?
7. How would the assessment change if the provider allowed a read-only API in the lab?

## Further Learning Resources

The learner should read [[Cloud-Penetration-Testing]], [[Cloud-Asset-Discovery]], [[Cloud-Service-Enumeration]], [[Cloud-Provider-Restrictions]], [[Container-Privilege-Boundaries]], [[Credential-Handling]], and [[Findings-Structure]]. For background use path text to `03-Network-Security/` for containers and `06-Operating-System-Security/` for kernel boundaries.

For standards, consult NIST SP 800-115, FIRST CVSS v4.0, OWASP Web Security Testing Guide, and official container runtime documentation. The learner should also review [[Scope-Definition]] and [[Testing-Limitations]]. Repeating the review with a different policy file is a safe practice exercise.

## Cross-References

- Cloud method: [[Cloud-Penetration-Testing]], [[Cloud-Asset-Discovery]], [[Cloud-Service-Enumeration]]
- Boundary: [[Cloud-Provider-Restrictions]], [[Container-Privilege-Boundaries]], [[Credential-Handling]]
- Reporting: [[Findings-Structure]], [[Testing-Limitations]]

## References

- [NIST Special Publication 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) - NIST. 2008. Accessed 2026-11-26.
- [CVSS v4.0 Specification](https://www.first.org/cvss/v4.0/) - FIRST. 2023. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/latest/) - OWASP. Accessed 2026-11-26.
- [Docker Documentation](https://docs.docker.com/) - Docker. Accessed 2026-11-26.
- [Kubernetes Documentation](https://kubernetes.io/docs/home/) - CNCF. Accessed 2026-11-26.
- [MITRE ATT&CK Framework](https://attack.mitre.org/) - MITRE. Accessed 2026-11-26.
