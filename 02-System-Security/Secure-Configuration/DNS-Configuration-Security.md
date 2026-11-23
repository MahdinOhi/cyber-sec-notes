---
title: DNS Configuration Security
aliases:
  - Secure DNS Resolver Configuration
  - DNS Client Hardening
tags:
  - system-security
  - secure-configuration
  - dns
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# DNS Configuration Security

> [!info]+ Key idea
>
> DNS turns names into addresses, so controlling a host's resolver gives an attacker control over where the host connects. Secure DNS configuration means using trusted resolvers, validating responses where possible, preventing silent redirection, and understanding split-horizon setups that return different answers to different clients.

## Version assumptions

Assume Ubuntu 24.04 LTS with systemd-resolved and glibc 2.39, or Windows Server 2022 with PowerShell 7.4. Resolver configuration differs across distributions: Ubuntu uses `systemd-resolved` and a stub at `127.0.0.53`, while older systems used a static `/etc/resolv.conf`. Check with `resolvectl status`, `cat /etc/resolv.conf`, and `Get-DnsClientServerAddress`.

> [!warning]+ Options differ by version
>
> Directly editing `/etc/resolv.conf` on a modern Ubuntu host is often pointless because `systemd-resolved` or NetworkManager regenerates it. Use `resolvectl` or Netplan instead. DNSSEC behavior also differs between stub resolvers and full recursive resolvers.

## How a host resolves a name

A typical resolution path is:

1. An application asks the system resolver for a name.
2. The stub resolver checks local caches and files such as `/etc/hosts`.
3. The stub forwards the query to a configured recursive resolver.
4. The resolver walks the DNS hierarchy and returns an answer.
5. The result is cached for a time-to-live (TTL) period.

Each step is a trust point. A malicious entry in `/etc/hosts`, a rogue resolver address from DHCP, or a forged DNS response can redirect traffic. The diagram shows the path and the controls.

```mermaid
flowchart TD
    A["Application asks for a name"] --> B["Stub resolver checks /etc/hosts and cache"]
    B --> C["Query sent to configured resolver"]
    C --> D{"DNSSEC validation available?"}
    D -->|Yes| E["Validate signatures and chain of trust"]
    D -->|No| F["Trust response without cryptographic proof"]
    E --> G{"Valid?"}
    G -->|No| H["Reject and log"]
    G -->|Yes| I["Return address and cache"]
    F --> I
```

The important detail is that without DNSSEC, the host trusts the answer because of network position, not cryptographic proof. That is why resolver choice and validation matter.

## Linux: /etc/resolv.conf and systemd-resolved

On Ubuntu 24.04, `/etc/resolv.conf` is usually a symbolic link to a file managed by `systemd-resolved`, and it points to the local stub at `127.0.0.53`.

INSECURE example, a resolver learned from an untrusted DHCP server and no validation:

```text
# Insecure: unknown resolver from DHCP, no DNSSEC
nameserver 10.0.0.1
```

SECURE replacement using systemd-resolved:

```bash
# Set trusted DNS servers and enable DNSSEC on a lab interface
sudo resolvectl dns enp0s8 192.168.56.1 1.1.1.1
sudo resolvectl dnssec enp0s8 yes
sudo resolvectl dnsovertls enp0s8 yes
resolvectl status
resolvectl query lab.example.test
```

What changed and why:

- `resolvectl dns` sets explicit resolver addresses instead of trusting whatever DHCP supplies.
- `dnssec yes` asks systemd-resolved to validate DNSSEC signatures when the upstream resolver supports them.
- `dnsovertls yes` encrypts queries to resolvers that support DNS over TLS, protecting them from observation and tampering on the local network.
- `resolvectl status` and `query` verify the effective configuration and test resolution.

Expected result: status shows the configured servers and DNSSEC setting, and a query returns an address. Common errors: a resolver that does not support DNSSEC or DoT, causing validation failures or fallback; and querying a name that does not exist, which is not a configuration error.

> [!note+] DNSSEC support caveats
>
> DNSSEC validation requires the domain to be signed and the upstream resolver to pass through DNSSEC records. Many local forwarders do not. `resolvectl dnssec yes` sets host-side validation, but it cannot validate unsigned domains. Test with a known signed domain before relying on it.

## Windows: DNS client configuration

Windows DNS client settings are per adapter and can be set with PowerShell.

INSECURE example, an adapter using an unknown DNS server:

```powershell
# Observe current DNS servers
Get-DnsClientServerAddress -InterfaceAlias 'Ethernet' -AddressFamily IPv4
```

SECURE replacement:

```powershell
# Set trusted resolvers on a lab adapter
Set-DnsClientServerAddress -InterfaceAlias 'Ethernet' -ServerAddresses ('192.168.56.1','1.1.1.1')
Clear-DnsClientCache
Get-DnsClientServerAddress -InterfaceAlias 'Ethernet' -AddressFamily IPv4
Resolve-DnsName lab.example.test
```

What changed and why:

- Explicit server addresses replace potentially hostile DHCP-supplied ones.
- `Clear-DnsClientCache` removes cached answers that may have come from the old resolver.
- The verification cmdlets show the new addresses and resolve a test name.

Required privileges: administrator. Expected result: the adapter lists the configured servers and resolution succeeds. Common error: on a domain-joined machine, setting an external resolver can break access to internal names; keep the internal domain resolver first.

To enable DNSSEC for the Windows DNS client where supported:

```powershell
Set-DnsClient -InterfaceAlias 'Ethernet' -ValidateDNSSEC WhenUnsignedAllow
Get-DnsClient -InterfaceAlias 'Ethernet' | Select-Object InterfaceAlias, ValidateDNSSEC
```

Availability of this parameter depends on the Windows build; verify with `Get-Command Set-DnsClient -Syntax`.

## Split-horizon DNS

Split-horizon (also called split-view) DNS returns different answers depending on the source of the query. A common example is an organisation whose internal resolver returns a private address for `app.example.com`, while the public resolver returns a public address.

This is useful but creates risk:

- Internal clients that use an external resolver get the wrong address.
- External clients that can query the internal view may learn internal addressing.
- Inconsistent views cause hard-to-diagnose connectivity problems.

INSECURE example, a split-horizon zone with no access control on the internal view:

```text
# Conceptual: internal view matches any source
view "internal" {
  match-clients { any; };
  zone "example.test" { type master; file "internal.zone"; };
};
```

SECURE replacement:

```text
# Conceptual: internal view restricted to the lab subnet
view "internal" {
  match-clients { 192.168.56.0/24; };
  zone "example.test" { type master; file "internal.zone"; };
};
view "external" {
  match-clients { any; };
  zone "example.test" { type master; file "external.zone"; };
};
```

What changed and why: limiting `match-clients` to the internal subnet prevents outside queries from learning internal records. The specific snippet is illustrative BIND-style syntax for conceptual understanding; when deploying a real resolver, consult the official documentation for your version and validate the configuration with the tool's test mode such as `named-checkconf`.

> [!note+] Hosts versus servers
>
> This note covers host resolver configuration. Running an authoritative or recursive DNS server involves additional hardening such as access control, rate limiting, and response policy zones. That belongs in the network-services domain, `03-Network-Security/`, rather than here.

## Common mistakes

- Editing `/etc/resolv.conf` manually and finding the change overwritten after reboot.
- Assuming a public resolver is trustworthy without considering privacy and local policy.
- Enabling DNSSEC without testing, causing resolution failures for unsigned or broken domains.
- Leaving split-horizon views open to any source.
- Ignoring `/etc/hosts` and local mDNS, which can override DNS on some systems.

## Verification checklist

```bash
# Linux
resolvectl status
resolvectl dnssec enp0s8
resolvectl query www.example.com
cat /etc/hosts
```

```powershell
# Windows
Get-DnsClientServerAddress -InterfaceAlias 'Ethernet' -AddressFamily IPv4
Resolve-DnsName www.example.com
Get-DnsClient -InterfaceAlias 'Ethernet' | Select-Object ValidateDNSSEC
```

## Summary

DNS configuration security is about controlling which resolver a host uses and whether responses can be trusted. On Linux, use `resolvectl` rather than editing the managed `/etc/resolv.conf`; on Windows, use `Set-DnsClientServerAddress`. DNSSEC and DNS over TLS add validation and confidentiality where supported. Split-horizon DNS must restrict which clients can see the internal view. Always verify effective settings and test name resolution after a change.

## References

- [systemd-resolved.service manual page](https://www.freedesktop.org/software/systemd/man/latest/systemd-resolved.service.html) — freedesktop.org, current. Accessed 2026-11-23.
- [Linux man-pages: resolv.conf(5)](https://man7.org/linux/man-pages/man5/resolv.conf.5.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [Microsoft Learn — Set-DnsClientServerAddress](https://learn.microsoft.com/en-us/powershell/module/dnsclient/set-dnsclientserveraddress) — Microsoft, current. Accessed 2026-11-23.
- [Microsoft Learn — DNSSEC in Windows](https://learn.microsoft.com/en-us/windows-server/networking/dns/dnssec/dnssec) — Microsoft, current. Accessed 2026-11-23.
- [RFC 4034: Resource Records for the DNS Security Extensions](https://www.rfc-editor.org/rfc/rfc4034) — IETF, 2005. Accessed 2026-11-23.
- [ISC BIND documentation — views](https://bind9.readthedocs.io/) — Internet Systems Consortium, current. Accessed 2026-11-23.
