---
title: Network Service Hardening
aliases:
  - Network Service Exposure
  - Bind Address Hardening
  - Listening Port Audit
tags:
  - system-security
  - hardening
  - networking
  - linux
  - windows
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Network Service Hardening

> [!info]+ Key idea
>
> A network service is hardened by limiting who can reach it: bind it to the narrowest address that works, keep the port count small, protect what remains with a host firewall, and verify the result from both local and remote perspectives. `ss`, `lsof`, and `netstat` show what is listening; firewall rules decide what is allowed.

## Why bind addresses and exposed ports matter

A service that listens on every interface can be reached from any network the host is attached to. A service that listens only on `127.0.0.1` (loopback) can be reached only by processes on the same host. This single decision often matters more than the service's own security settings.

Consider a lab host with three addresses: loopback `127.0.0.1`, a management network `192.168.56.10`, and a data network `10.0.0.10`. A database needed only by an application on the same host should bind to `127.0.0.1`. An SSH service used by administrators should bind to the management address. A web service that serves clients should bind to the data address but be restricted by firewall rules. None of these should listen on `0.0.0.0`, which means all IPv4 interfaces.

> [!note+] IPv6 matters too
>
> `0.0.0.0` covers IPv4 only. A service bound to it may still not accept IPv6 connections, while one bound to `::` may accept both. Check both address families with `ss -tulpen`. An exposed IPv6 socket is easy to miss in an IPv4-only review.

The relationship to the host firewall is important: binding addresses and firewall rules are complementary. A bind address limits where the service listens; a firewall limits which traffic is permitted. Applying both is defense in depth, described in [[Defense-in-Depth]]. Firewall mechanics belong to [[Firewall-Configuration]]; this note explains what to expose before those rules are written.

> [!warning]+ Changing a bind address or firewall can cut access
>
> Rebinding SSH to the wrong address or blocking a management port can disconnect you from a remote host. Make changes from a console session or with a tested out-of-band path, take a snapshot, and write the reverse command first. Use an isolated lab network such as `192.168.56.0/24`.

## Discovering listeners with `ss`

`ss` (socket statistics) is the modern replacement for `netstat` on Linux and comes from the `iproute2` package. It reads socket information directly from the kernel through netlink, which makes it faster than `netstat`.

```bash
# Syntax: ss [options] [FILTER]
# Purpose: list all listening sockets with process and user information.
# Privileges: root or sudo to see process names and UIDs for all sockets.
sudo ss -tulpen

# TCP listeners only, with numeric ports:
sudo ss -ltnp

# UDP listeners:
sudo ss -lunp

# Only sockets on a specific local address:
sudo ss -ltnp 'src 192.168.56.10'

# Established connections, useful for spotting unexpected traffic:
sudo ss -tnp state established
```

Flags:

- `-t` TCP, `-u` UDP, `-l` listening only, `-n` numeric, `-p` process, `-e` extended details including UID.
- `-a` shows all sockets, including established ones.
- `-s` prints summary statistics per protocol.
- `-4` and `-6` restrict to one IP version.
- Filtering with `src`, `dst`, or a port expression narrows output.

Illustrative output:

```text
# Example output on Ubuntu 24.04 (illustrative)
Netid State  Recv-Q Send-Q Local Address:Port   Peer Address:Port Process
tcp   LISTEN 0      128    0.0.0.0:22           0.0.0.0:*       users:(("sshd",pid=612,fd=3))
tcp   LISTEN 0      511    127.0.0.1:3306       0.0.0.0:*       users:(("mysqld",pid=701,fd=30))
tcp   LISTEN 0      511    192.168.56.10:8080   0.0.0.0:*       users:(("nginx",pid=880,fd=6))
tcp   LISTEN 0      128    [::]:22              [::]:*          users:(("sshd",pid=612,fd=4))
```

Interpretation: SSH listens on all IPv4 and IPv6 addresses; the database is loopback-only and therefore not remotely reachable; nginx listens only on the management address. The hardening decision would be to rebind SSH to `192.168.56.10` if administrators only connect from that network, and then firewall it to a specific source range.

Possible errors: without `sudo` the `users:(("sshd"...))` column may be hidden; `ss: command not found` means install `iproute2`. Verification: after a bind change, re-run `ss` and confirm the old address is gone.

## `lsof` as a complementary tool

`lsof` (list open files) maps files, including sockets, to processes and users. In Unix-like systems a network socket appears as a file descriptor, so the same tool handles both.

```bash
# Purpose: show which process holds a given TCP port.
# Syntax: lsof [options]
# Privileges: root for full detail on other users' processes.
sudo lsof -iTCP:22 -sTCP:LISTEN

# All listening sockets:
sudo lsof -i -P -n | grep LISTEN

# All sockets opened by a specific process:
sudo lsof -a -p 612 -i
```

Flags: `-i` selects network files, `-iTCP:22` narrows to a protocol and port, `-sTCP:LISTEN` selects listening sockets, `-P` disables port-name resolution, `-n` disables hostname resolution, and `-a` combines conditions with AND rather than OR.

Illustrative output:

```text
# Example output on Ubuntu 24.04 (illustrative)
COMMAND PID USER FD   TYPE DEVICE SIZE/OFF NODE NAME
sshd    612 root 3u  IPv4  23456      0t0  TCP *:22 (LISTEN)
sshd    612 root 4u  IPv6  23457      0t0  TCP [::]:22 (LISTEN)
```

Possible errors: `lsof: command not found` means install the `lsof` package; without root some process details are missing. Security implication: `lsof` can also show which files a suspicious process has open, which is useful during incident investigation.

## `netstat`: the older tool

`netstat` is deprecated on many Linux distributions but still present and widely used on Windows. On Linux it comes from the `net-tools` package.

```bash
# Purpose: display network connections and listening ports (legacy Linux).
# Syntax: netstat [options]
netstat -tulpen
```

Flags mirror `ss`: `-t` TCP, `-u` UDP, `-l` listening, `-p` process, `-n` numeric, and `-e` extended. Output format is similar but slower and less detailed. Prefer `ss` on modern Linux, and note that some minimal images no longer install `netstat` at all.

On Windows, `netstat` remains fully supported:

```cmd
:: Purpose: show listening ports and owning process IDs on Windows.
:: Privileges: none to list; administrator for full process names.
netstat -ano | findstr LISTENING
```

`-a` shows all connections and listening ports, `-n` uses numeric addresses and ports, and `-o` includes the owning process ID. Combine with `tasklist /FI "PID eq 612"` or `Get-Process -Id 612` in PowerShell to name the process.

## Windows discovery with PowerShell

`Get-NetTCPConnection` is the modern PowerShell equivalent:

```powershell
# Purpose: list listening TCP ports with process IDs.
# Syntax: Get-NetTCPConnection [-State Listen]
# Privileges: none for basic listing; administrator for full detail.
Get-NetTCPConnection -State Listen |
    Select-Object LocalAddress, LocalPort, State, OwningProcess

# Resolve each process ID to a process name:
Get-NetTCPConnection -State Listen | ForEach-Object {
    $p = Get-Process -Id $_.OwningProcess -ErrorAction SilentlyContinue
    [PSCustomObject]@{
        Address = $_.LocalAddress
        Port    = $_.LocalPort
        Process = $p.ProcessName
    }
}
```

Illustrative output:

```text
# Example output on Windows Server 2022 (illustrative)
LocalAddress    LocalPort State  OwningProcess
------------    --------- -----  -------------
0.0.0.0                22 Listen          3108
127.0.0.1            3306 Listen          4216
192.168.56.10        3389 Listen          1840
```

The same interpretation applies: `0.0.0.0` is every interface, `127.0.0.1` is loopback only. For UDP, use `Get-NetUDPEndpoint`.

## Changing bind addresses

The way to change a bind address depends on the service. Common examples:

```ini
# SSH: /etc/ssh/sshd_config (conceptual; full config detail in Module 3's SSH-Configuration)
ListenAddress 192.168.56.10
```

```text
# MySQL/MariaDB: /etc/mysql/mysql.conf.d/mysqld.cnf (path varies)
bind-address = 127.0.0.1
```

```nginx
# nginx: listen directive
server {
    listen 192.168.56.10:8080;
}
```

The general procedure is:

1. Identify the configuration directive that controls the bind address.
2. Confirm the address exists on the host with `ip addr show` or `Get-NetIPAddress`.
3. Edit the configuration and validate it with the service's own test command where available, such as `sshd -t`.
4. Restart or reload the service using [[Service-Management]].
5. Verify locally with `ss` or `Get-NetTCPConnection`, then remotely from an allowed and a disallowed client.

> [!warning]+ Rebinding a remote management service can disconnect you
>
> If you are connected over SSH and rebind it to an address your client is not using, you will lose access when the service restarts. Make the change from a console, keep an existing session open until verification succeeds, and have a rollback command ready. Module 3's [[SSH-Configuration]] covers the full file-level procedure.

Illustrative rollback is simply restoring the original directive and reloading the service, for example removing the `ListenAddress` line and running `sudo systemctl restart ssh.service`.

## Relationship to the host firewall

Binding and filtering work together:

- A bind address decides where the socket exists.
- A host firewall decides which packets may reach that socket.
- An application-level control, such as SSH keys or a database password, decides whether an allowed connection is authenticated.

A hardened design uses all three. For example, an SSH service bound to the management address, with firewall rules allowing only the administrator subnet `192.168.56.0/24`, and key-based authentication with root login disabled. Removing any one layer weakens the result. [[Firewall-Configuration]] explains how to write the rules, including default-deny and rule ordering, and [[SSH-Hardening]] covers authentication decisions.

## Security analysis and common mistakes

Attackers scan for exposed services, so an accidental `0.0.0.0` bind on a high port is a realistic entry point. Exposed management interfaces are especially dangerous because they often have known banners and may have weak authentication.

Mistakes to avoid:

- Checking only IPv4 and missing an IPv6 listener bound to `::`.
- Assuming a loopback bind is enough when a reverse proxy or port-forward on the same host exposes the service indirectly.
- Leaving a service bound to all interfaces while relying only on a firewall that can be misconfigured or temporarily disabled.
- Forgetting that a container publishing a port creates a host-level listener outside the container's namespace.
- Not verifying from a second host, so a local test passes while remote reachability remains.
- Ignoring UDP, which is easy to miss in a TCP-only review.

## Advanced considerations

In dynamic environments, sockets appear and disappear as services scale, so point-in-time checks become less useful. Continuous inventory that records listening ports and their processes, correlated with a baseline, is more effective. Tools that collect this telemetry are covered in Module 6.

Performance-wise, `ss` is preferable to `netstat` on busy hosts because it reads kernel state directly rather than parsing `/proc/net` files. For very high connection counts, use filtered queries to keep output manageable.

## Summary

Network service hardening limits exposure at the socket layer. Use `ss -tulpen`, `lsof -i`, `netstat -ano`, or `Get-NetTCPConnection` to find listeners and their owners, interpret `0.0.0.0` and `::` as exposure on all interfaces, rebind each service to the narrowest address that works, and combine that with host firewall rules and strong authentication. Verify locally and remotely, and treat SSH or other management service changes as high risk with a console fallback.

## References

- [ss(8) manual page](https://man7.org/linux/man-pages/man8/ss.8.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [lsof(8) manual page](https://linux.die.net/man/8/lsof) — lsof documentation, current. Accessed 2026-11-23.
- [netstat(8) manual page](https://man7.org/linux/man-pages/man8/netstat.8.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [Get-NetTCPConnection (NetTCPIP)](https://learn.microsoft.com/en-us/powershell/module/nettcpip/get-nettcpconnection) — Microsoft Learn, current. Accessed 2026-11-23.
- [NIST SP 800-123: Guide to General Server Security](https://doi.org/10.6028/NIST.SP.800-123) — NIST, 2008. Accessed 2026-11-23.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security, current. Accessed 2026-11-23.
