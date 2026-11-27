---
title: CIS Control 2 — Inventory and Control of Software Assets
module: Security Standards and Frameworks
category: CIS Controls
difficulty: Intermediate
tags:
  - cis-control-02
  - software-inventory
  - allowlisting
  - patch-management
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.cisecurity.org/controls/cis-controls-list
  - https://www.cisecurity.org/controls/v8-1
---

# CIS Control 2: Inventory and Control of Software Assets

> [!info]+ Key idea
>
> CIS Control 2 asks an organization to know every operating system and application it runs, to allow only authorized software, and to find and prevent unauthorized software from installing or executing.

## Purpose and scope

CIS Control 2 is officially named Inventory and Control of Software Assets. It follows Control 1 because software runs on the assets that Control 1 discovers. The official description asks for active management of all software on the network. Active management means inventory, track, and correct.

The Control covers two broad categories. The first is operating systems. The second is applications. Applications include locally installed programs, browser extensions, scripts, and software delivered as a service.

The desired end state has two parts. Authorized software is installed and can execute. Unauthorized and unmanaged software is found and prevented from installation or execution.

### Why software inventory is different from asset inventory

An asset has a physical or virtual identity. Software is a set of files and behavior that can appear on many assets. The same application version may exist on 500 laptops. A new version may spread unevenly. Software inventory therefore needs version-level detail and a relationship to each host.

A useful software record contains the following fields.

- Software name and publisher.
- Version and build.
- Installation source.
- Host or user association.
- Authorization status.
- Last seen time.
- Known vulnerability references.

Without version detail, a team cannot tell whether a patch applies.

## Threat scenarios

1. An attacker delivers a malicious executable through email. The organization does not allowlist applications, so the file runs.
2. A user installs an unapproved remote access tool. It creates a persistent entry point that the security team never reviews.
3. A legacy application depends on an old runtime. The runtime has a known flaw. Because inventory omits it, patching misses it.
4. A browser extension exfiltrates data. The organization does not track extensions, so removal is slow.
5. A developer adds a vulnerable library to a product. No software bill of materials exists. The flaw ships to customers.

Control 2 addresses these paths by making software visible and by controlling what may run.

## Technical requirements

The official safeguards group into themes. The following table describes them in original words.

| Theme | Requirement in original words | Typical evidence |
|---|---|---|
| Establish | Maintain an inventory of authorized software | Software report with versions |
| Authorize | Define approved software and versions | Approved software list |
| Control execution | Prevent unauthorized software from running | Allowlist policy export |
| Control installation | Restrict who can install software | Group policy or endpoint policy |
| Track | Record software changes over time | Change logs |
| Remediate | Remove unapproved software | Removal ticket |
| Renew | Update the inventory on a schedule | Monthly delta report |

The official document supplies numeric identifiers. This note does not reproduce them.

### Allowlisting and denylisting

Two control strategies exist.

A denylist blocks known bad software. It is easy to start but never complete. New malicious programs appear constantly.

An allowlist permits only approved software. It is stronger but requires a accurate inventory and a request process. A poor allowlist blocks legitimate work and users find bypasses.

A mature program starts with inventory, then moves to allowlisting for high-risk systems. Servers often have a small, stable software set, so allowlisting works well there. End-user laptops change more often and need a lighter process.

## Architecture and workflow

```mermaid
flowchart TD
  A["Endpoint and cloud sources"] --> B["Collect installed software"]
  B --> C["Normalize names and versions"]
  C --> D["Software register"]
  D --> E["Compare with approved catalog"]
  E --> F{"Unauthorized?"}
  F -->|"yes"| G["Block or remove"]
  F -->|"no"| H["Track for patching"]
  G --> D
  H --> D
```

The diagram shows the loop. Collection feeds the register. The register is compared with an approved catalog. Unauthorized items are blocked or removed. Authorized items are tracked for patching, which links to Control 7.

## Implementation steps

1. Define scope. Include operating systems, applications, extensions, and scripts.
2. Select collection sources. Use endpoint agents, package managers, and cloud APIs.
3. Normalize software names. Different tools report the same product differently.
4. Build an approved catalog. Record name, publisher, version, and business owner.
5. Establish a request process. Users need a fast way to request new software.
6. Pilot allowlisting on a small group of servers.
7. Expand gradually. Review blocked items before widening the policy.
8. Connect the register to vulnerability management.
9. Remove unauthorized software through a ticket process.
10. Report gaps monthly.

Step 4 is the bottleneck. An approved catalog that is slow to update will push users to bypass controls.

## Tools

| Tool category | Example | Role |
|---|---|---|
| Endpoint inventory | osquery, endpoint agents | Report installed packages |
| Package managers | dpkg, rpm, winget, Chocolatey | Install and query software |
| Configuration management | Ansible, SCCM, Intune | Deploy approved software |
| Application control | AppLocker, WDAC, SELinux policies | Restrict execution |
| Software bill of materials | CycloneDX, SPDX tools | Track components |
| Vulnerability feed | Vendor advisories | Link software to known flaws |

## Linux implementation

The following Bash script lists installed packages on a Debian-style lab host and writes a CSV inventory.

```bash
#!/usr/bin/env bash
# Produce a synthetic-ready software inventory on a Debian-style lab host.
set -euo pipefail

OUTPUT="${1:-/tmp/software_inventory.csv}"
printf 'host,package,version,collected_at\n' > "$OUTPUT"

HOST="$(hostname)"
STAMP="$(date -u +%Y-%m-%dT%H:%M:%SZ)"

dpkg-query -W -f='${Package},${Version}\n' 2>/dev/null |
  while IFS=',' read -r pkg ver; do
    printf '%s,%s,%s,%s\n' "$HOST" "$pkg" "$ver" "$STAMP"
  done >> "$OUTPUT"

printf 'wrote %s\n' "$OUTPUT"
```

Purpose. The script converts local package metadata into CSV for a register. Prerequisites. A Debian-based Linux lab host. Dependencies. `dpkg-query`. Installation. Save and run `chmod +x`. Explanation. `dpkg-query -W` lists installed packages. The format string emits package and version. The loop adds host and timestamp. Execution. `./software_inventory.sh /tmp/software_inventory.csv`. Expected output. A `wrote` line and a CSV file with a header and one row per package. Error handling. `2>/dev/null` hides warnings about packages without a version. Security considerations. Run only on authorized hosts. The output reveals installed software and should be stored access-controlled. Limitations. The script sees only packages known to dpkg. It omits manually copied binaries, scripts, and containers. Validation. Compare a row with `dpkg -s <package>`. Code status: NOT_TESTED.

For RPM-based systems, replace the query with `rpm -qa --qf '%{NAME},%{VERSION}-%{RELEASE}\n'`.

## Windows implementation

PowerShell can query installed software from the registry and from package managers.

```powershell
# List installed software on a Windows lab host.
$paths = @(
  'HKLM:\Software\Microsoft\Windows\CurrentVersion\Uninstall\*',
  'HKLM:\Software\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*'
)

$rows = foreach ($path in $paths) {
  Get-ItemProperty $path -ErrorAction SilentlyContinue |
    Where-Object { $_.DisplayName } |
    Select-Object @{n='name';e={$_.DisplayName}},
                  @{n='version';e={$_.DisplayVersion}},
                  @{n='publisher';e={$_.Publisher}}
}

$rows | Export-Csv -Path .\software_inventory.csv -NoTypeInformation -Encoding utf8
$rows | Select-Object -First 10 | Format-Table -AutoSize
```

The script reads uninstall registry keys, which is a common inventory source. It omits some modern app packages. Use `Get-AppxPackage` to add those. Run it with an account that can read the registry. Store the CSV access-controlled.

## Cloud implementation

Cloud software inventory includes images, container images, and managed services. Query the provider's image and instance metadata. Record the image identifier and the runtime version.

A synthetic JSON record follows.

```json
{
  "asset_id": "synthetic-vm-02",
  "software": "example-web-server",
  "version": "1.4.2",
  "publisher": "synthetic-vendor",
  "authorized": true,
  "discovery_source": "cloud_api",
  "last_seen": "2026-11-27T09:30:00Z"
}
```

Never embed cloud tokens in the file. Read them from environment variables or a secrets store at runtime.

## Verification and monitoring

Verification compares observed software with the approved catalog. A gap is any installed item that is not approved or any approved item missing from a host that requires it.

Monitoring should flag three events.

1. A new package appears on a host.
2. An approved package changes version unexpectedly.
3. A package has a published vulnerability and no remediation ticket.

Daily reporting is reasonable for servers. Weekly reporting may suit end-user devices. The frequency should match the rate of change.

> [!note]+ Link to vulnerability management
>
> Software inventory becomes far more valuable when linked to Control 7. A vulnerability feed names affected versions. The inventory says which hosts run them. Together they produce a targeted work list.

## Common mistakes

- Collecting software names without versions.
- Ignoring scripts, extensions, and containers.
- Building an allowlist before an inventory exists.
- Removing software without checking business need.
- Assuming one source covers every platform.
- Treating the approved catalog as permanent.

## Limitations

Software discovery has blind spots. Interpreted scripts may not appear in package databases. Users can run portable executables. Cloud functions have no persistent host. A mature program accepts partial visibility and states it explicitly.

## Related controls

Control 1 supplies the asset scope. Control 4 covers secure configuration of software. Control 7 uses software versions for vulnerability matching. Control 10 covers malicious code. Control 16 covers software developed in house.

Read [[09-Control-01-Asset-Inventory]], [[19-Control-11-Secure-Configuration]], [[15-Control-07-Continuous-Monitoring]], and [[25-Control-17-Application-Security]] in this domain.

## Advanced implementation details

### Normalizing software names

Software inventory tools disagree on names. One reports "Microsoft Edge", another "Edge", and a third uses a package identifier. Without normalization, the same product appears three times and the approved catalog becomes unreliable.

A practical normalization step uses three fields. The publisher identifies the vendor. The product name identifies the software. The version identifies the release. A canonical name combines publisher and product. Aliases from different sources map to the canonical name.

Version comparison is a separate problem. Version strings are not simple numbers. A naive string comparison treats version 10 as older than version 9. A program should use a version parser that understands numeric segments.

### Application allowlisting in phases

A mature allowlist program moves through phases.

1. Inventory phase. Collect installed software for several weeks.
2. Catalog phase. Approve the observed set and remove unwanted items.
3. Audit phase. Report unapproved software without blocking.
4. Enforcement phase. Block unapproved execution on selected systems.
5. Maintenance phase. Run a fast request process for additions.

Jumping straight to enforcement breaks work. The audit phase reveals what the catalog missed. The request process prevents users from seeking bypasses.

### Scripts and portable software

Package managers do not see everything. Users run scripts from home directories, download portable executables, and use browser-based tools. These items still execute code.

A program can address this with script control policies, execution logging, and browser restrictions. The goal is not to block every script. It is to know which scripts run and to apply rules to sensitive systems.

### Connecting inventory to vulnerability response

The most valuable use of a software inventory is matching versions to vulnerability advisories. An advisory names a product and an affected version range. The inventory says where that version runs.

The matching process needs three pieces of data: a canonical product name, an exact version, and a host association. Missing any one piece produces an incomplete result. This is why version-level detail matters.

### Measurement

Useful metrics include the following.

- Percentage of endpoints reporting software inventory.
- Count of unapproved software items.
- Median time from request to approval.
- Percentage of critical vulnerabilities mapped to an installed version.
- Count of software items with no known owner.

A very low unapproved count can mean a strict catalog or a broken collector. Check collector health.

## References

- [The 18 CIS Critical Security Controls](https://www.cisecurity.org/controls/cis-controls-list) — Center for Internet Security. Accessed 2026-11-27.
- [CIS Controls Version 8.1](https://www.cisecurity.org/controls/v8-1) — Center for Internet Security. Accessed 2026-11-27.
- [osquery documentation](https://osquery.readthedocs.io/) — osquery. Accessed 2026-11-27.
- [Debian dpkg-query manual](https://manpages.debian.org/stable/dpkg/dpkg-query.1.en.html) — Debian. Accessed 2026-11-27.
- [Microsoft AppLocker documentation](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-locker) — Microsoft. Accessed 2026-11-27.
- [SPDX specification](https://spdx.dev/specifications/) — SPDX. Accessed 2026-11-27.
