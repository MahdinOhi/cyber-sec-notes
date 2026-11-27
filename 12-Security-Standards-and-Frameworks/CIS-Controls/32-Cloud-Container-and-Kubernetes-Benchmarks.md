---
title: Cloud Container and Kubernetes Benchmarks
module: Security Standards and Frameworks
category: CIS Controls
difficulty: Advanced
tags:
  - cloud-security
  - containers
  - kubernetes
  - cis-benchmarks
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.cisecurity.org/cis-benchmarks
  - https://www.cisecurity.org/controls/v8-1
---

# Cloud Container and Kubernetes Benchmarks

This note explains Benchmark-style hardening for cloud platforms, container runtimes, and Kubernetes. It covers architecture, control points, automation, and verification. It does not reproduce official Benchmark text.

> [!info]+ Key idea
>
> Cloud and container environments are defined in code. Hardening them means fixing templates and images, not only changing running systems. The Benchmark becomes a set of automated checks in the build pipeline.

## Why these environments differ

Traditional hardening assumes a long-lived machine. Cloud instances are short-lived. Containers are immutable and replaced rather than patched in place. Kubernetes adds a control plane that manages workloads.

These differences change the implementation approach.

- Build the correct setting into an image or template.
- Replace a non-compliant workload instead of editing it.
- Check the control plane and the workload separately.
- Scan images before deployment.

This connects to Control 4 for configuration, Control 2 for software assets, and Control 16 for the software life cycle.

## Control layers

```mermaid
flowchart TD
  A["Account and subscription"] --> B["Network and identity"]
  B --> C["Cluster control plane"]
  C --> D["Node or host"]
  D --> E["Container runtime"]
  E --> F["Image and workload"]
  F --> G["Application"]
  A --> H["Policy as code"]
  H --> C
  H --> F
```

The diagram shows layers. A setting can exist at any layer. A secure image cannot fix an exposed control plane. A strong account policy cannot fix a privileged container.

## Cloud Benchmark themes

Cloud Benchmarks usually cover the following areas.

- Identity and access management, including multi-factor authentication.
- Logging and monitoring.
- Networking and public exposure.
- Storage and encryption.
- Database configuration.
- Key and secret management.
- Resource policy and tagging.

A synthetic cloud baseline follows.

```json
{
  "profile": "synthetic-lab-account",
  "mfa_for_admin": true,
  "public_storage_blocked": true,
  "control_plane_logging": true,
  "key_rotation_days": 90,
  "owner": "lab-team"
}
```

Use real provider documents for actual configuration. Keep credentials in a secrets manager.

## Container and Kubernetes themes

Container and Kubernetes Benchmarks usually cover the following areas.

- Host and runtime configuration.
- Image content and minimal base images.
- Non-root execution.
- Read-only root filesystems where practical.
- Resource limits.
- Network policies.
- Role-based access control in the cluster.
- Secret handling.
- Audit logging of the control plane.

A synthetic pod security fragment follows.

```yaml
# Synthetic Kubernetes security context, not official Benchmark text.
apiVersion: v1
kind: Pod
metadata:
  name: synthetic-lab-pod
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 10001
  containers:
    - name: lab-app
      image: synthetic-image:1.0
      securityContext:
        readOnlyRootFilesystem: true
        allowPrivilegeEscalation: false
      resources:
        limits:
          memory: "256Mi"
          cpu: "500m"
```

The values are illustrative. Test against the actual application before adoption.

## Automation and verification

A practical pipeline follows.

1. Define baseline checks as code.
2. Scan infrastructure templates before deployment.
3. Scan container images in the build.
4. Block deployment on critical failures.
5. Check running clusters on a schedule.
6. Store results as evidence.

```bash
#!/usr/bin/env bash
# Check a synthetic Kubernetes manifest for basic safety settings.
set -euo pipefail

FILE="${1:-synthetic-pod.yaml}"
for token in 'runAsNonRoot: true' 'allowPrivilegeEscalation: false' 'readOnlyRootFilesystem: true'; do
  if grep -q -- "$token" "$FILE"; then
    printf 'PASS %s\n' "$token"
  else
    printf 'FAIL %s\n' "$token"
  fi
done
```

Purpose. The script checks a synthetic manifest for three settings. Prerequisites. A Linux lab host with `grep`. Dependencies. Coreutils. Installation. Save and mark executable. Explanation. The loop searches for exact strings. Execution. Run `./check_manifest.sh synthetic-pod.yaml`. Expected output. Three PASS or FAIL lines. Error handling. A missing file produces a grep error. Security considerations. Use synthetic files only. Limitations. Text matching ignores structure and can be fooled by comments. Use a real policy engine for production. Validation. Remove one line from the manifest and confirm a FAIL. Code status: NOT_TESTED.

For production, use policy engines that understand the object model. Text matching is a teaching aid only.

## Common mistakes

- Hardening running instances instead of templates.
- Ignoring the control plane.
- Running containers as root.
- Forgetting image provenance.
- Treating a passing image scan as runtime security.

## Limitations

Cloud services differ across providers. A Benchmark for one provider does not transfer to another. Managed services may hide settings from the customer. The shared responsibility model must be understood before assigning a safeguard.

## Related notes

Read [[27-CIS-Benchmarks-Architecture]], [[28-Level-1-and-Level-2-Recommendations]], [[24-Control-16-Secure-Account-Practices]], and [[33-Configuration-Drift-and-Exceptions]] in this domain.

## Cloud and container practice in detail

### Policy as code

A cloud baseline is best expressed as code. A policy engine checks templates before deployment and running resources afterward. The same rule can be used in both places.

A synthetic policy rule follows.

```json
{
  "rule": "block_public_storage",
  "resource_type": "object-store",
  "condition": "public_access == true",
  "action": "deny",
  "scope": "synthetic-lab-account"
}
```

Use real policy syntax for production. Keep credentials out of policy files.

### Image hardening

A container image should contain only what the application needs. A smaller image has fewer components to patch and a smaller attack surface. Build images from a trusted base. Scan them before publishing.

A synthetic image rule follows.

```text
base: synthetic-minimal-base
user: non-root
packages: application-only
secrets: none
signature: required
```

Values are illustrative. Verify signatures in the deployment pipeline.

### Runtime controls

A secure image does not guarantee a secure runtime. Set resource limits. Use a read-only root filesystem where practical. Apply network policies that restrict which workloads may communicate.

Cluster role bindings deserve careful review. A workload identity with broad permissions can bypass other controls.

### Shared responsibility

The provider secures the physical infrastructure and managed service internals. The customer secures identity, data, configuration, and workloads. A team must know where the boundary lies. A setting the customer cannot change is not a customer safeguard.

### Evidence in dynamic environments

Cloud resources change often. Evidence should be generated continuously. A daily configuration snapshot with a date and scope is better than a quarterly manual report.

## References

- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security. Accessed 2026-11-27.
- [CIS Controls Version 8.1](https://www.cisecurity.org/controls/v8-1) — Center for Internet Security. Accessed 2026-11-27.
- [Kubernetes security documentation](https://kubernetes.io/docs/concepts/security/) — Kubernetes. Accessed 2026-11-27.
- [OWASP Docker Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Docker_Security_Cheat_Sheet.html) — OWASP Foundation. Accessed 2026-11-27.
- [Cloud Security Alliance Cloud Controls Matrix](https://cloudsecurityalliance.org/research/cloud-controls-matrix/) — Cloud Security Alliance. Accessed 2026-11-27.
