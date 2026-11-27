---
title: Isolated Domain Setup Lab
module: Identity and Access Management
category: Active Directory - Labs
difficulty: Beginner
tags:
  - active-directory
  - lab
  - virtualization
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - Microsoft evaluation media
---

# Isolated Domain Setup Lab

> [!info]+ Key idea
>
> Build a private Windows domain in virtual machines so you can practise Active Directory safely. Keep the lab on an internal virtual switch with synthetic identities and no route to production.

## Lab Title

Isolated Domain Setup Lab: create a one-domain Windows Server forest with a domain controller, a member server, and a client workstation inside a host-only virtual network.

## Objective

By the end of this lab you can build an isolated Active Directory domain, promote a server to a domain controller, join a member server and a client, create synthetic test identities, and verify that the lab has no path to a production network. You will also understand the licensing and safety rules that apply to lab images.

## Difficulty

Beginner. You need basic Windows navigation and familiarity with virtualization concepts. No prior Active Directory administration experience is assumed.

## Estimated Duration

Four to six hours for the first build, including downloads and operating system installation. A rebuild from saved checkpoints takes about thirty minutes.

## Prerequisites

- A host computer with enough memory and disk space for three or four virtual machines. Aim for at least sixteen gigabytes of memory and one hundred gigabytes of free disk space.
- A hypervisor such as Hyper-V, VMware Workstation, or VirtualBox installed on the host.
- Official Windows Server evaluation media and a Windows client evaluation image obtained from Microsoft.
- A written note that this lab is isolated and that only synthetic identities will be used.
- Permission from the owner of the host hardware to run virtual machines.

## Environment

The lab uses a private virtual switch with no bridge to a physical network. The domain uses a reserved test suffix that you do not own and do not route on any production network. Use a name such as `lab.local` only inside the isolated environment.

```mermaid
flowchart TD
    H["Physical host with hypervisor"] --> S["Internal virtual switch"]
    S --> DC["VM: lab domain controller"]
    S --> MS["VM: lab member server"]
    S --> C["VM: lab client"]
    S --> A["VM: optional attacker workstation"]
    X["No bridge to production network"] -.-> S
```

The diagram shows the lab topology. All virtual machines connect only to the internal switch. The dashed node states the most important rule: there is no bridge to production. Explain to a learner that DNS for the lab points to the lab domain controller, not to an external resolver.

## Required Tools

- Hyper-V Manager, VMware Workstation, or VirtualBox.
- Microsoft Windows Server evaluation ISO from the official Microsoft Evaluation Center.
- Microsoft Windows client evaluation virtual machine image from the official Microsoft Edge developer site or Evaluation Center.
- Windows PowerShell with the `ADDSDeployment` and `ActiveDirectory` modules.
- Sysinternals AD Explorer for browsing the directory if desired.
- A plain text editor for writing lab notes.

## Setup Instructions

### Licensing and Safety of Lab Images

Use only official evaluation media from Microsoft. A Windows Server evaluation ISO generally permits a trial period, commonly 180 days, after which the system requires reinstallation or a licensed product key. Verify the current terms on the download page at the time you obtain the image. Windows client evaluation virtual machines also carry time limits. These images are intended for testing and learning, not for production use.

Do not download Windows images from unofficial sites. Unofficial images may contain malware, may be modified, and may violate licensing terms. Do not use images copied from an employer or a production environment, because they may contain real identities or configuration.

BloodHound Community Edition is available under its own license from the project. In this lab you do not need it yet, but remember that any collected identity data is sensitive and must stay inside the lab.

> [!warning]+ Isolate the lab
>
> Set the virtual switch to internal or host-only. Do not bridge it to a network that reaches production. A bridged lab can leak broadcasts, poison name resolution, or expose synthetic accounts to systems you do not own.

### Create the Virtual Switch

In Hyper-V, create an internal virtual switch. In VirtualBox, create a host-only adapter. Confirm the host has no route from the lab subnet to production.

```powershell
New-VMSwitch -Name 'LAB-Internal' -SwitchType Internal
Get-VMSwitch -Name 'LAB-Internal' | Select-Object Name, SwitchType
```

Purpose: create and confirm an internal virtual switch on a Hyper-V host. Prerequisites: Hyper-V installed and administrative rights on the host. Expected output: a switch named `LAB-Internal` with type `Internal`. Error handling: if the command fails, check that the Hyper-V role is enabled. Limitation: commands differ for other hypervisors; use the equivalent graphical option there.

### Build the Virtual Machines

Create three virtual machines from official media.

1. A Windows Server VM named `LAB-DC01` with at least two gigabytes of memory.
2. A Windows Server VM named `LAB-MEM01` with at least two gigabytes of memory.
3. A Windows client VM named `LAB-CLI01` with at least two gigabytes of memory.

Attach each to the internal switch. Assign static addresses in a private range such as `192.168.56.0/24` that is not used on your physical network. Confirm there is no default gateway that leads to production.

### Install the Domain Controller Role

On `LAB-DC01`, set a static address and install the Active Directory Domain Services role.

```powershell
New-NetIPAddress -InterfaceIndex 4 -IPAddress 192.168.56.10 -PrefixLength 24
Set-DnsClientServerAddress -InterfaceIndex 4 -ServerAddresses 192.168.56.10
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools
```

Purpose: configure networking and install the directory role. Prerequisites: Windows Server evaluation installed and administrative rights. The interface index may differ in your lab; find it with `Get-NetAdapter`. Expected output: a success message from the feature installation. Error handling: an incorrect interface index applies settings to the wrong adapter. Verify with `Get-NetIPConfiguration`. Limitation: adapt addresses to your lab range.

### Promote to a Domain Controller

```powershell
Install-ADDSForest -DomainName 'lab.local' -DomainNetbiosName 'LAB' `
  -InstallDns -SafeModeAdministratorPassword (Read-Host -AsSecureString 'DSRM password')
```

Purpose: create a new forest and promote the server in the lab. Prerequisites: the role installed and static DNS set. The command creates the forest, installs DNS, and sets the Directory Services Restore Mode password from a prompt. Expected output: a warning that the server will restart. Error handling: if the domain name conflicts with a routed suffix in your environment, choose a different test suffix. Never type a real production password into the prompt; use a synthetic lab value and record it securely in your lab notes.

### Join the Member Server and Client

On each machine, set DNS to the lab domain controller, then join the domain.

```powershell
Add-Computer -DomainName 'lab.local' -Credential (Get-Credential) -Restart
```

Purpose: join a lab machine to the new domain and restart. Prerequisites: domain controller reachable and a synthetic domain account with join rights. Expected output: a restart. Error handling: a DNS failure means the client is not pointing at the lab domain controller. Limitation: the credential prompt must use a synthetic domain account created in the lab.

## Test Identities

Use only synthetic identities with obvious lab names. The following table lists the minimum set.

| Account | Purpose | Rights |
|---|---|---|
| `LAB\labadmin` | Lab domain administration | Member of Domain Administrators in the lab only |
| `LAB\labuser1` | Ordinary user for logon tests | Domain Users |
| `LAB\labsvc1` | Service account for delegation tests | Domain Users, limited rights |
| `LAB\labhelpdesk` | Delegation test group member | Password reset on a lab OU |

Never use a real user name, a real email address, or a password that is used anywhere else. Record lab passwords in a secure local note that never leaves the lab host.

## Step-by-Step Procedure

1. Confirm the hypervisor is installed and create the internal virtual switch.
2. Download official evaluation media and verify the source of each image.
3. Create three virtual machines and attach them to the internal switch only.
4. Configure static addresses and lab DNS on each machine.
5. Install and promote the domain controller with a synthetic forest name.
6. Create the synthetic identities listed in the table.
7. Join the member server and client to the domain.
8. Verify name resolution from the client with a DNS query for the lab domain.
9. Verify domain membership with `Get-ComputerInfo` or System Properties.
10. Create a checkpoint of each virtual machine so you can rebuild quickly.
11. Document the lab range, the forest name, and the synthetic identities in a local note.

## Commands and Code

The following verification commands run on the lab client after joining.

```powershell
Resolve-DnsName lab.local
Get-ComputerInfo | Select-Object CsName, Domain, OsName
Get-ADComputer -Identity LAB-DC01 -Server lab.local
```

Purpose: confirm DNS, domain membership, and directory reachability. Prerequisites: the Active Directory module available on the client or run from a management machine. Expected output: DNS records for the lab domain, the domain name in the computer info, and the domain controller computer object. Error handling: if resolution fails, check the client DNS setting. Limitation: the AD cmdlet may require Remote Server Administration Tools on a client.

Create a baseline inventory of the lab directory.

```powershell
Get-ADUser -Filter * | Select-Object Name, SamAccountName, Enabled
Get-ADGroup -Filter * | Select-Object Name, GroupScope | Sort-Object Name
```

Purpose: record the synthetic users and groups. Prerequisites: domain read rights. Expected output: tables of users and groups. Save the output inside the lab as a baseline for later labs. Do not copy it into a shared document.

## Expected Results

You should have a forest named for your lab suffix with one domain controller, a member server, and a client. All three machines use lab-only addresses and the domain controller as DNS. Synthetic identities exist and can log on. There is no network route from the lab to production. Checkpoints exist for each machine.

Expected output format: command results that show the domain name, the domain controller object, and the synthetic accounts. If any command returns data from outside the lab range, stop and correct the network configuration.

## Technical Explanation

A domain controller is a Windows Server that holds the directory database and the Kerberos Key Distribution Center. Promotion with `Install-ADDSForest` creates a new forest, installs DNS, and configures the directory. DNS matters because clients locate domain controllers through service location records. Joining a domain establishes a secure channel between the machine and the directory.

Isolation matters because many exercises in this module involve authentication traffic, name resolution, and privileged identities. A bridged lab could interfere with real systems. Synthetic identities matter because real accounts must never be used in a learning environment.

### Extended Background on Lab Architecture

A virtual machine is a complete computer running in software on a host. The hypervisor controls how that machine accesses hardware and how it connects to other machines. In this lab the hypervisor is configured with an internal switch, which means the virtual adapters can talk to each other and to the host but not to a physical network. That single setting is what makes the exercises safe.

Evaluation media is provided by Microsoft for testing. The license typically allows a fixed trial period and prohibits production use. Verify the current terms on the download page when you obtain the image. Avoid images from unofficial sources because they may contain modified software or real data. If you need to keep a lab running beyond the trial, use a properly licensed key rather than an unofficial extension.

A domain controller promoted with Install-ADDSForest creates a new forest. The forest is the security boundary, and the domain is a partition inside it. The promotion installs DNS because clients locate domain controllers through service location records. Time synchronization also matters, because Kerberos rejects requests when the client clock differs too far from the domain controller.

### Extended Verification Practice

After building the lab, verify it from three perspectives. From the host, confirm the virtual switch is internal and that no bridge exists. From the domain controller, confirm the forest name, the domain functional level, and the synthetic accounts. From the client, confirm DNS resolution, domain membership, and the ability to query the directory.

```powershell
Get-VMSwitch | Select-Object Name, SwitchType
Get-ADForest | Select-Object Name, ForestFunctionalLevel
Resolve-DnsName lab.local | Select-Object Name, IP4Address
```

Purpose: verify isolation, directory state, and name resolution. Prerequisites: Hyper-V cmdlets on the host and the Active Directory module in the lab. Expected output: an internal switch, the lab forest name, and DNS records pointing at lab addresses. Error handling: if any value refers to a production network, stop and correct the configuration before continuing.

### Common Build Failures

Promotion fails when DNS points at an external resolver. Set the server's DNS to its own address before promotion. A client cannot join when DNS is wrong or the synthetic credential lacks rights. A virtual machine has no network when it is attached to the wrong switch. An evaluation image expires after the trial period; rebuild from official media. Each failure has a single root cause and should be fixed before the next step is attempted.

### Recovery and Snapshot Strategy

Take a checkpoint of each virtual machine after the domain is working and the synthetic accounts are created. Name the checkpoint with a date and a description of the state. If an exercise changes the directory in a way you cannot undo, revert to the checkpoint. Do not keep checkpoints longer than the project requires, because they contain a copy of the directory database. Delete them during cleanup.

### Documentation Habit

Keep a lab journal with the date, forest name, address range, virtual machine names, and synthetic account names. Record every deliberate change and its reason. This journal is the evidence that the work was done in an isolated environment with synthetic identities. It also makes it much faster to rebuild the lab after a break or a mistake.

### Choosing Address Ranges and Names

Pick an address range that is not used anywhere on the host network. A common private range such as 192.168.56.0/24 works when the physical network does not use it. Verify with the host routing table before assigning addresses. Choose a domain suffix that is reserved for testing and never routed on a production network. A suffix such as lab.local is fine inside the lab even though it resembles a real internal name, because no lab traffic leaves the virtual switch.

Name virtual machines so their role is obvious. A name like LAB-DC01 tells a future reader that this is a lab domain controller. Avoid names copied from a production naming scheme, because they can cause confusion and may leak information about a real environment. Use synthetic account names with a lab prefix so no one mistakes them for real identities.

### Understanding Promotion

Promotion with Install-ADDSForest performs several operations at once. It installs the directory service, creates the forest and the first domain, sets up DNS with service location records, and configures the machine as a domain controller. The Directory Services Restore Mode password is a separate local credential used for offline restore; it is not the same as a domain account. Record it securely in the lab journal and never reuse it anywhere else.

The server that holds the Primary Domain Controller emulator role performs special operations. In a single domain controller lab all roles are held by one machine. Later labs can add a second domain controller to explore replication and role transfer. Keep the first build simple so the fundamentals are clear.

### Time and Kerberos

Kerberos relies on time to limit the validity of authenticating messages. If the client and domain controller clocks differ by more than the configured tolerance, ticket requests fail. The domain controller that holds the PDC emulator role is normally the authoritative time source. Verify time synchronization after the build and before any authentication lab. A failure to synchronize time produces confusing errors that look like directory problems.

### Why Isolation Is a Safety Requirement

Many exercises in this module involve authentication traffic, name resolution, and privileged identities. A bridged virtual switch could send name resolution responses to real hosts, expose synthetic accounts to unexpected systems, or interfere with production authentication. The internal switch is not a convenience; it is the primary safety boundary. Verify it from the host whenever a lab session begins.

### Rebuilding Quickly

A checkpoint taken after the initial build turns a broken lab into a five minute recovery. Name checkpoints with the date and a description of the state. Do not rely on a single checkpoint forever, because it may contain an old configuration that no longer matches the notes. Take a fresh checkpoint after any major change that you want to preserve, and delete old checkpoints during cleanup.

## Verification

Confirm isolation from the lab client with a route check.

```powershell
Get-NetRoute | Select-Object DestinationPrefix, NextHop, InterfaceIndex
```

Expected output: routes that cover only the lab subnet and local interfaces. If a default route leads to a production gateway, remove it or rebuild the virtual switch configuration.

Confirm the lab domain is the only forest visible to the client.

```powershell
Get-ADForest -Server lab.local | Select-Object Name, Domains
```

Expected output: the lab forest name and its single domain. If another forest appears, the client is not isolated.

## Troubleshooting

- A client cannot join the domain: confirm DNS points to the lab domain controller and that the synthetic credential has join rights.
- Promotion fails with a DNS warning: confirm the server has a static address and that its own DNS points to itself after promotion.
- A virtual machine has no network: confirm it is attached to the internal switch and that the guest adapter is enabled.
- Evaluation period expires: rebuild from official media or apply a properly licensed key; do not extend the trial with unofficial tools.
- The lab reaches the internet: confirm the virtual switch is internal and that no NAT or bridge rule was added.

## Security Considerations

Keep the lab isolated. Use synthetic identities exclusively. Do not connect a production account to the lab even once. Store lab passwords only in a local note on the host. Treat checkpoints as sensitive because they contain the directory database; do not copy them to shared storage. When you finish a session, keep the virtual machines powered off or on the internal switch only. Explain to anyone else using the host that this environment is for learning and must not be bridged.

## Cleanup

At the end of a course or project, delete the virtual machines and their virtual hard disks. If you must keep them, keep only encrypted copies on the local host and record that they contain synthetic data. Remove any evaluation installations that have expired rather than attempting unofficial extensions. Delete the local note containing lab passwords after the project ends.

## Review Questions

1. Why must the lab switch be internal rather than bridged?
2. What role does DNS play in locating a domain controller?
3. Why do you use synthetic identities in a learning environment?
4. What is the risk of copying a checkpoint to shared storage?
5. What should you do when an evaluation period expires?

## References

- [Microsoft Evaluation Center](https://www.microsoft.com/en-us/evalcenter/) — Microsoft. Accessed 2026-11-27.
- [Microsoft: Install-ADDSForest](https://learn.microsoft.com/en-us/powershell/module/addsdeployment/install-addsforest) — Microsoft. Accessed 2026-11-27.
- [Microsoft: Active Directory Domain Services](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview) — Microsoft. Accessed 2026-11-27.
- [Microsoft: Add-Computer](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/add-computer) — Microsoft. Accessed 2026-11-27.
- [CISA: Securing Active Directory](https://www.cisa.gov/resources-tools/resources/securing-active-directory) — CISA. Accessed 2026-11-27.
- [BloodHound Community Edition](https://bloodhound.specterops.io/) — SpecterOps. Accessed 2026-11-27.
