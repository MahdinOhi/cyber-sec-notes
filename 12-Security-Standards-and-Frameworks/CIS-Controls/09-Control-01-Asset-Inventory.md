---
title: CIS Control 1 — Inventory and Control of Enterprise Assets
module: Security Standards and Frameworks
category: CIS Controls
difficulty: Intermediate
tags:
  - cis-control-01
  - asset-inventory
  - asset-discovery
  - hardware
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.cisecurity.org/controls/cis-controls-list
  - https://www.cisecurity.org/controls/v8-1
---

# CIS Control 1: Inventory and Control of Enterprise Assets

> [!info]+ Key idea
>
> You cannot protect what you cannot see. CIS Control 1 asks an organization to actively manage a complete inventory of enterprise assets and to find and remediate unauthorized devices.

## Purpose and scope

CIS Control 1 is officially named Inventory and Control of Enterprise Assets. It is the first Control in version 8.1. The reason for its position is dependency. Nearly every later Control needs a reliable list of devices.

The official description asks the organization to actively manage enterprise assets. Actively manage means inventory, track, and correct. The assets include end-user devices, portable and mobile devices, network devices, non-computing or Internet of Things devices, and servers. The scope covers assets connected physically, virtually, and remotely, plus assets in cloud environments.

The Control has two goals. The first is to know the full set of assets that need monitoring and protection. The second is to identify unauthorized or unmanaged assets so they can be removed or remediated.

### What counts as an enterprise asset

An enterprise asset is any device that belongs to or supports the organization. Examples include the following.

- Desktop and laptop computers.
- Mobile phones and tablets.
- Servers, physical and virtual.
- Cloud instances and containers.
- Switches, routers, firewalls, and wireless access points.
- Printers, cameras, and badge readers.
- Industrial and Internet of Things devices.

The list changes over time. A device that leaves the company is still part of history. Keep disposition records so an assessor can trace it.

## Threat scenarios

An incomplete inventory enables several attack paths.

1. An attacker plugs an unauthorized device into a network port. The device scans the network and steals credentials. No asset record exists, so no alert points to it.
2. A department buys a cloud instance with a corporate card. The instance runs an old image and is exposed to the internet. The security team never receives an alert.
3. A laptop is lost. The organization cannot tell whether it held sensitive data because the asset record lacks a data classification field.
4. A contractor leaves a wireless access point in an office. It creates a backdoor into the internal network.
5. A legacy server is forgotten during a patch campaign. It becomes the entry point for ransomware.

In each case, the root problem is visibility. Control 1 reduces the chance that an unknown asset becomes a safe haven for an attacker.

## Technical requirements

The official Control contains several safeguards. This note groups them into themes in original words.

| Theme | Requirement in original words | Typical evidence |
|---|---|---|
| Establish | Maintain a detailed inventory of enterprise assets | Inventory export with timestamp |
| Discover | Use active detection to find unmanaged devices | Discovery scan report |
| Track | Record ownership, location, and status | Asset register fields |
| Protect | Protect inventory data from tampering | Access control on inventory store |
| Correct | Remove or remediate unauthorized assets | Change ticket and closure note |
| Renew | Update the inventory on a schedule | Monthly delta report |

The official document gives numeric identifiers to these safeguards. This note does not reproduce those identifiers. Download the official v8.1 document for exact wording.

### Inventory data fields

A useful inventory record contains more than a hostname. Recommended fields include the following.

- Unique identifier and asset tag.
- Hostname and network addresses.
- Device type and operating system.
- Physical or cloud location.
- Owner and business unit.
- Status: active, retired, or quarantine.
- Data classification handled.
- Discovery source and last seen time.
- Encryption and endpoint agent status.

These fields support other Controls. For example, the operating system field supports vulnerability management, and the owner field supports access review.

## Architecture and workflow

The diagram shows how discovery feeds the inventory and how exceptions flow to remediation.

```mermaid
flowchart TD
  A["Discovery sources"] --> B["Normalize and deduplicate"]
  B --> C["Authoritative asset register"]
  C --> D["Compare with authorized baseline"]
  D --> E{"Unauthorized or stale?"}
  E -->|"yes"| F["Open remediation ticket"]
  E -->|"no"| G["Keep record current"]
  F --> H["Remove or approve exception"]
  H --> C
  G --> C
```

The loop keeps the register current. Discovery sources include network scans, endpoint agents, cloud APIs, procurement records, and identity systems. A single source is rarely enough. Cloud assets appear in provider APIs, not in a physical port scan.

## Implementation steps

1. Define scope. List locations, network segments, cloud accounts, and device classes.
2. Choose discovery sources. Combine network scanning with agent data and cloud APIs.
3. Build a canonical register. Use one record per asset with stable identifiers.
4. Normalize identities. Map MAC addresses, hostnames, and cloud instance IDs to one record.
5. Assign owners. Every record needs a person or team accountable for it.
6. Establish a baseline of authorized assets. Record who approved each asset.
7. Schedule discovery. Run continuous agent reporting and scheduled network scans.
8. Create a remediation path. Define who removes or approves an unknown device.
9. Protect the inventory. Restrict write access and log changes.
10. Report gaps. Publish a monthly delta report to the owner group.

Step 3 is the most common failure point. A team can collect data from many tools and still lack a canonical register. Invest in identity normalization before adding more scanners.

## Tools

| Tool category | Example | Role |
|---|---|---|
| Network discovery | Nmap, ARP scanning | Find devices on a segment |
| Endpoint inventory | osquery, WMI, endpoint agents | Collect local hardware and OS facts |
| Cloud inventory | Provider resource APIs and native consoles | List cloud instances and services |
| Configuration management | Ansible, Puppet, Chef | Track managed devices |
| Asset register | CMDB or a structured file | Store the canonical record |
| Mobile device management | MDM console | Track phones and tablets |

Choose tools that export structured data. A tool that only shows a web dashboard cannot feed an automated register.

## Linux implementation

The following Bash example collects local hardware facts on a Linux host. It writes a structured record for a synthetic lab. It does not scan the network.

```bash
#!/usr/bin/env bash
# Collect local asset facts on a Linux lab host.
set -euo pipefail

OUTPUT="${1:-/tmp/asset_facts.txt}"
HOSTNAME_FACT="$(hostname)"
OS_FACT="$(. /etc/os-release && printf '%s' "${PRETTY_NAME:-unknown}")"
CPU_FACT="$(awk -F: '/model name/ {print $2; exit}' /proc/cpuinfo | xargs)"
MAC_FACT="$(cat /sys/class/net/eth0/address 2>/dev/null || printf 'n/a')"

{
  printf 'hostname=%s\n' "$HOSTNAME_FACT"
  printf 'os=%s\n' "$OS_FACT"
  printf 'cpu=%s\n' "$CPU_FACT"
  printf 'mac=%s\n' "$MAC_FACT"
  printf 'collected_at=%s\n' "$(date -u +%Y-%m-%dT%H:%M:%SZ)"
} > "$OUTPUT"

printf 'wrote %s\n' "$OUTPUT"
```

Purpose. The script creates a small asset record from local system files. Prerequisites. A Linux lab host with Bash. Dependencies. Standard utilities: `hostname`, `awk`, `xargs`, `date`. Installation. Save the file and mark it executable with `chmod +x`. Explanation. `set -euo pipefail` makes the script fail on errors. `/etc/os-release` supplies the operating system name. `/proc/cpuinfo` supplies the CPU model. The `eth0` path may not exist on every system, so the script writes `n/a`. Execution. Run `./collect_assets.sh /tmp/asset_facts.txt`. Expected output. A line `wrote /tmp/asset_facts.txt` and a file with `hostname`, `os`, `cpu`, `mac`, and `collected_at` keys. Error handling. The `||` fallback prevents a missing interface from stopping the script. Security considerations. Run only on systems you own. The output contains a MAC address, which is not secret but is personally identifying in some contexts. Limitations. The script sees one host. It does not discover unknown devices. Validation. Compare the output with `hostnamectl` on the same lab host. Code status: NOT_TESTED.

## Windows implementation

PowerShell can collect equivalent facts. Use it in a lab or authorized environment.

```powershell
# Collect local asset facts on a Windows lab host.
$computer = Get-CimInstance Win32_ComputerSystem
$os = Get-CimInstance Win32_OperatingSystem
$net = Get-NetAdapter | Where-Object { $_.Status -eq 'Up' } | Select-Object -First 1

$record = [ordered]@{
    hostname    = $computer.Name
    os          = $os.Caption
    version     = $os.Version
    manufacturer = $computer.Manufacturer
    mac         = if ($net) { $net.MacAddress } else { 'n/a' }
    collectedAt = (Get-Date).ToUniversalTime().ToString('yyyy-MM-ddTHH:mm:ssZ')
}

$record | ConvertTo-Json | Out-File -FilePath .\asset_facts.json -Encoding utf8
$record | Format-List
```

The script uses CIM classes, which are available in modern Windows. It writes JSON to a file. Run it with local user rights. It does not require administrator rights for basic facts. Do not run collection scripts on systems you do not own.

## Cloud implementation

Cloud asset discovery uses provider APIs rather than network scans. A practical approach queries each account or subscription on a schedule and stores the result in the canonical register.

A synthetic inventory record in JSON might look like this.

```json
{
  "asset_id": "synthetic-vm-01",
  "type": "cloud_instance",
  "provider": "example-cloud",
  "region": "lab-region-1",
  "owner": "lab-team",
  "status": "active",
  "discovery_source": "provider_api",
  "last_seen": "2026-11-27T09:00:00Z"
}
```

The values are synthetic. Never place real credentials in an inventory file. Use environment variables or a secrets manager for API tokens.

## Verification and monitoring

Verification asks two questions. Is the inventory complete? Is it current?

Completeness checks compare discovery sources with the register. A device seen by two sources but absent from the register is a gap. A register entry not seen for 30 days may be stale.

Currentness checks use the `last_seen` field. A simple rule flags any active asset not seen within a defined window.

Monitoring should produce a daily delta report. The report lists new assets, removed assets, and changed fields. An analyst reviews the report and closes items.

> [!warning]+ Inventory data is sensitive
>
> An asset inventory describes the organization's attack surface. Protect it. Restrict write access, log changes, and do not publish it widely.

## Common mistakes

- Treating a spreadsheet as an authoritative register without a update process.
- Scanning only the internal network and omitting cloud assets.
- Allowing duplicate records for the same device.
- Failing to assign an owner to each asset.
- Marking unknown devices as approved without a ticket.
- Letting retired assets remain active in the register.

## Limitations

Discovery is never perfect. Devices may be offline, isolated, or transient. Cloud services have no MAC address. Internet of Things devices may not respond to scans. A mature program combines sources and states confidence explicitly.

Control 1 also does not protect an asset. It makes protection possible. A perfect inventory with weak configuration still leads to incidents.

## Related controls

Control 2 depends on this inventory for software scope. Control 4 uses it for configuration scope. Control 7 uses it for vulnerability scope. Control 8 uses it for log source coverage. Control 13 uses it for network monitoring scope. Control 17 uses it during incident scoping.

Read [[10-Control-02-Software-Inventory]], [[19-Control-11-Secure-Configuration]], [[15-Control-07-Continuous-Monitoring]], and [[13-Control-05-Access-Control-Management]] in this domain. For related practice, see `CIS-Controls/Labs/Asset-Inventory-Lab.md`.

## Advanced implementation details

### Building a canonical identifier scheme

The hardest part of an inventory is deciding when two records describe the same asset. A laptop may report a hostname, a serial number, a MAC address, a cloud instance ID, and an asset tag. Several of these change over time. A canonical identifier should be stable and unique.

A practical scheme uses an internal asset ID as the primary key. Other identifiers become attributes. When a new source reports a device, the system tries to match it by serial number first, then by asset tag, then by MAC, and finally by hostname. Hostname is the weakest signal because users rename machines.

The match result should carry a confidence level. A high-confidence match updates the existing record. A low-confidence match creates a candidate record for review. Automatic merging on weak signals creates duplicate or corrupted records.

### Discovery across environments

Different environments need different discovery methods.

- On-premises servers and laptops respond to network scans and report through agents.
- Remote devices may never touch the corporate network. They report through management agents over the internet.
- Cloud instances appear in provider APIs and may live for minutes.
- Containers are ephemeral. The host and orchestrator are the stable assets.
- Internet of Things devices often ignore scans. Procurement and physical surveys may be the only source.

A program should list its sources and state what each one covers. A gap in coverage is more useful than an unqualified claim of completeness.

### Operational cadence

Inventory is not a project with an end date. A reasonable cadence follows.

- Continuous agent reporting for managed endpoints.
- Daily cloud API collection.
- Weekly network discovery scans.
- Monthly delta review with an owner.
- Quarterly reconciliation with procurement records.
- Annual physical verification for high-value sites.

The delta review is the human step. It turns a list of changes into decisions.

### Inventory as incident data

During an incident, the inventory answers critical questions. Which assets hold the affected data? Who owns them? What operating system do they run? Are they reachable from the network segment where the attack started?

An inventory without ownership fields fails at this moment. An inventory without software relationships also fails. Include enough context that a responder can scope an incident without calling people.

### Measurement

Useful inventory metrics include the following.

- Percentage of active assets with a named owner.
- Percentage seen within the last seven days.
- Count of unauthorized devices found and remediated.
- Count of duplicate records.
- Time from discovery to owner assignment.

A falling unauthorized count may mean improved control or a broken discovery source. Check the health of the source before celebrating.

## References

- [The 18 CIS Critical Security Controls](https://www.cisecurity.org/controls/cis-controls-list) — Center for Internet Security. Accessed 2026-11-27.
- [CIS Controls Version 8.1](https://www.cisecurity.org/controls/v8-1) — Center for Internet Security. Accessed 2026-11-27.
- [Implementation Group 1](https://www.cisecurity.org/controls/implementation-groups/ig1) — Center for Internet Security. Accessed 2026-11-27.
- [Nmap Reference Guide](https://nmap.org/book/man.html) — Nmap Project. Accessed 2026-11-27.
- [osquery documentation](https://osquery.readthedocs.io/) — osquery. Accessed 2026-11-27.
- [Microsoft Win32_ComputerSystem class](https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/win32-computersystem) — Microsoft. Accessed 2026-11-27.
