---
title: Kerberos on Windows
aliases:
  - Windows Kerberos
tags:
  - operating-system-security
  - windows-security
  - authentication
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Kerberos on Windows

> [!info]+ Key idea
> Kerberos is the default domain authentication protocol on Windows. It uses tickets issued by a domain controller so that a user proves identity to a service without sending a reusable password to that service.

## 1. Fundamentals

Kerberos is a network authentication protocol developed at MIT and standardized by the IETF. Windows adopted it as the default protocol for domain authentication starting with Windows 2000. It replaced NTLM in domain environments because it provides mutual authentication, stronger key management and support for delegation.

The protocol uses a trusted third party called the Key Distribution Center, shortened to KDC. In Windows the KDC runs on each domain controller. The KDC has two logical services: the Authentication Service and the Ticket-Granting Service.

A user first authenticates to the Authentication Service and receives a ticket-granting ticket, often shortened to TGT. When the user wants to use a service, they ask the Ticket-Granting Service for a service ticket. The service ticket is encrypted for the service account so that only the service can read it. The user presents it to the service, which validates it without contacting the KDC each time.

Time synchronization matters. Kerberos tickets have lifetimes and include timestamps to prevent replay. Domain members normally synchronize with the domain controller through the Windows Time service. A clock difference beyond the allowed skew causes authentication failures.

> [!note+] Key idea
> The user never sends a password to the application server. Only the KDC sees the long-term key derived from the password. The service sees a ticket that proves the KDC authenticated the user.

## 2. Technical Internals

Kerberos uses symmetric-key cryptography in its classic form. Each principal shares a long-term key with the KDC. For a user, that key is derived from the password. For a service, it is derived from the service account password. Windows supports AES encryption types in modern domains and still supports older RC4 types for compatibility.

The initial exchange has two messages. The client sends an Authentication Service Request containing the user name and a timestamp encrypted with the user's key. The KDC looks up the user in Active Directory, decrypts the timestamp, and replies with a ticket-granting ticket encrypted for the KDC itself and a session key encrypted for the user. The user can decrypt the session key but not the ticket.

For a service request, the client sends a Ticket-Granting Service Request containing the ticket-granting ticket and an authenticator encrypted with the session key. The KDC validates it and issues a service ticket encrypted with the service account key. The client sends that ticket and a fresh authenticator to the service. The service decrypts the ticket, validates the authenticator and grants access.

Windows adds a Privileged Attribute Certificate, shortened to PAC, inside tickets. The PAC contains the user's security identifiers and group membership. The service reads the PAC to build an impersonation token without contacting the KDC. This is efficient but creates a target: an attacker who can forge a PAC may gain arbitrary group membership.

Service Principal Names, shortened to SPNs, identify services. A service ticket is requested for a specific SPN, such as HTTP/webserver.example.com. If an SPN is registered on an account that an attacker controls, the attacker can request a ticket encrypted for that account and attempt offline cracking. This is the basis of Kerberoasting.

Delegation allows a service to act as the user on a backend service. Classic unconstrained delegation is dangerous because it gives the service a copy of the user's ticket. Constrained delegation limits which services may be targeted. Resource-based constrained delegation moves the decision to the resource owner. See `11-Identity-and-Access-Management/` for identity governance detail.

```mermaid
flowchart TD
    A["User logs on to domain"] --> B["Client requests TGT from KDC"]
    B --> C["KDC verifies user key in Active Directory"]
    C --> D["KDC issues TGT and session key"]
    D --> E["Client requests service ticket for SPN"]
    E --> F["KDC issues service ticket with PAC"]
    F --> G["Client presents ticket to service"]
    G --> H["Service validates ticket and PAC"]
    H --> I["Service builds impersonation token"]
    I --> J["Access checks use that token"]
```

The diagram shows the central role of the KDC. Every service ticket originates there, so compromising a domain controller undermines the whole protocol.

## 3. Security Analysis

Kerberos is stronger than NTLM because it provides mutual authentication and does not expose a password-derived response to the service. It also supports modern encryption types and smart-card logon through certificate-based preauthentication.

The main risks are deployment weaknesses. If RC4 remains enabled, service tickets encrypted with RC4 are easier to crack offline. If service accounts use weak passwords, Kerberoasting becomes practical. If unconstrained delegation is enabled on a server that an attacker compromises, the attacker can collect tickets for any user that authenticates to it.

Golden ticket attacks use a stolen KDC account key to forge tickets for any user and any service. The krbtgt account key is the most sensitive secret in a domain. It must be rotated twice to invalidate stolen material after a suspected compromise. Silver ticket attacks forge a service ticket using a stolen service account key, which affects only that service but is harder to detect because the KDC is not contacted.

Credential guard reduces exposure by protecting the tickets cached in LSASS. Without it, a credential dump from a domain-joined workstation can yield tickets that enable pass-the-ticket attacks. See [[Credential-Guard]] and [[LSASS]].

> [!warning+] Compatibility weakens the protocol
> RC4 support and unconstrained delegation persist for legacy systems. Each is a practical attack path. Remove them where business requirements allow.

## 4. Practical Implementation

These commands inspect Kerberos tickets and configuration. Reading your own tickets is safe. Do not export tickets or keys.

```powershell
klist
```

The klist utility lists cached Kerberos tickets for the current logon session. It takes no parameters in this form. Output includes the client, server, ticket lifetime and encryption type. This is the clearest way to see the tickets described above.

```powershell
klist tickets
```

The tickets parameter restricts klist to ticket entries. This is read-only. Review the encryption type column to see whether AES or RC4 is in use.

```powershell
Get-Command klist -Syntax
```

Get-Command prints syntax for the klist command. It helps confirm available parameters on the installed Windows version.

```powershell
Get-CimInstance Win32_ComputerSystem | Select-Object Domain, PartOfDomain, DomainRole
```

Get-CimInstance queries domain membership. Select-Object prints the domain name, a Boolean for domain membership and the role. These facts decide whether Kerberos to a KDC is available.

```powershell
Get-WinEvent -FilterHashtable @{ LogName = 'Security'; Id = 4768 } -MaxEvents 5 |
    Select-Object TimeCreated, Id, ProviderName
```

Get-WinEvent reads the Security log. Identifier 4768 records a Kerberos authentication ticket request. MaxEvents limits output. Auditing must be enabled for entries to exist. This is a read-only query.

```powershell
Get-WinEvent -FilterHashtable @{ LogName = 'Security'; Id = 4769 } -MaxEvents 5 |
    Select-Object TimeCreated, Id, Message
```

Identifier 4769 records a Kerberos service ticket request. Reading these events helps identify unusual SPN requests. The Message property contains details that vary by version.

```powershell
Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Control\Lsa\Kerberos\Parameters' -ErrorAction SilentlyContinue | Format-List
```

Get-ItemProperty reads Kerberos parameters. ErrorAction with SilentlyContinue avoids errors when the key is absent. Format-List presents all values. Do not change these settings in production without policy approval.

> [!note]+ Illustrative tickets
> Ticket counts and encryption types depend on the environment. Report what you observe rather than expecting a specific list.

## 5. Advanced Topics

AES encryption types are preferred. Windows supports AES128 and AES256 for Kerberos in modern domains. Enabling them requires that all domain controllers and clients support the feature and that service accounts have appropriate keys. RC4 should be retired after verifying that no legacy system depends on it.

Certificate-based preauthentication, sometimes called PKINIT, allows a smart card or certificate to obtain a ticket-granting ticket without a password. This resists phishing and offline cracking because no password-derived key is transmitted. Windows Hello for Business uses a related model with a device-bound key.

Kerberos auditing deserves special attention. Events 4768 and 4769 give volume and context, while 4769 with unusual account names can reveal Kerberoasting. Event 4776 records NTLM validation and helps detect fallback. Correlation across these identifiers shows whether an environment relies on the weaker protocol.

Researchers study PAC validation and signature weaknesses. The PAC is signed by the KDC, and services validate the signature. Vulnerabilities in signature checking have enabled forged PAC attacks. Applying security updates to domain controllers and member servers is the primary mitigation.

For defenders, the practical priority order is: protect krbtgt, remove RC4, eliminate unconstrained delegation, use group managed service accounts with strong keys, enable Credential Guard, and monitor ticket-request events. Each step reduces a specific attack path.

## 6. Ticket Worked Example

A user logs on to a domain joined workstation. The Kerberos client sends an Authentication Service Request to a domain controller. The request contains the user name and an encrypted timestamp. The domain controller looks up the account in Active Directory, decrypts the timestamp using a key derived from the user's password, and confirms that the clock is within the allowed skew. It replies with a ticket-granting ticket encrypted for the KDC and a session key encrypted for the user. The user can decrypt the session key but cannot modify the ticket.

When the user opens a file share, the client needs a service ticket. It sends the ticket-granting ticket and an authenticator to the Ticket-Granting Service. The KDC validates both and issues a service ticket for the file server's service principal name. The service ticket is encrypted with the file server's account key and contains a Privileged Attribute Certificate listing the user's identifiers and groups.

The client sends the service ticket and a fresh authenticator to the file server. The server decrypts the ticket using its own long-term key, validates the authenticator and reads the attribute certificate. It builds an impersonation token from those identifiers and performs access checks on the requested file. The server never contacts the KDC for this particular check, which is why service tickets improve scalability.

A service principal name must be registered on the correct account. If a service principal name is registered on a user account with a weak password, an attacker can request a service ticket for it and attempt offline cracking. This is Kerberoasting. Group managed service accounts remove the problem by using long, automatically managed keys.

Delegation changes the flow. With unconstrained delegation, the service receives a copy of the user's ticket and can present it to another service. An attacker who compromises that server can collect tickets for every user that connects. Constrained delegation limits the destination services. Resource-based constrained delegation places the decision with the resource owner, which is safer in complex environments.

Golden tickets and silver tickets abuse the same structures. A golden ticket is forged with the krbtgt account key and can request any service ticket. A silver ticket is forged with a service account key and affects only that service. Rotating krbtgt twice invalidates golden tickets because the old key no longer decrypts them. Silver tickets require rotating the affected service account.

## 7. Operational Verification

Check the tickets on a lab workstation with klist. Look for the ticket-granting ticket and service tickets, and note the encryption type. AES types are preferred. If RC4 appears, identify which account still needs it and plan a migration.

Review events 4768 and 4769 for ticket requests. A high volume of service ticket requests for unusual principal names may indicate Kerberoasting. Correlate the requesting account with its normal behaviour before raising an alert.

Clock skew causes failures that look like password problems. Verify time synchronisation with w32tm /query /status on the lab machine before investigating other causes.

> [!note+] Compatibility check
> Confirm current Microsoft guidance on RC4 and NTLM deprecation before planning changes. The timeline evolves and affects which encryption types must remain enabled.

## Summary

Windows Kerberos uses tickets from a domain controller to authenticate users to services without sending passwords. The PAC carries group membership for token creation. Weak encryption types, delegation settings and stolen keys create powerful attack paths. Credential Guard and careful monitoring reduce exposure.

## Cross-Links

- [[Windows-Authentication-Architecture]] shows where Kerberos fits.
- [[NTLM]] is the fallback protocol.
- [[Credential-Guard]] protects cached tickets.
- [[Windows-Event-Log-Analysis-PS]] queries ticket events.

## References

- [Kerberos authentication overview](https://learn.microsoft.com/en-us/windows-server/security/kerberos/kerberos-authentication-overview) — Microsoft. 2026. Accessed 2026-11-25.
- [Kerberos technical supplement](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/security-best-practices/appendix-f--securing-kerberos) — Microsoft. 2026. Accessed 2026-11-25.
- [RFC 4120 Kerberos](https://www.rfc-editor.org/rfc/rfc4120) — IETF. 2005. Accessed 2026-11-25.
- [Kerberos AES support](https://learn.microsoft.com/en-us/windows-server/security/kerberos/kerberos-enhancements) — Microsoft. 2026. Accessed 2026-11-25.
- [NIST SP 800-63B](https://doi.org/10.6028/NIST.SP.800-63b) — NIST. 2025. Accessed 2026-11-25.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — CIS. 2026. Accessed 2026-11-25.
