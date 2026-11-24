---
title: Ncat
aliases:
  - Nmap Ncat
  - ncat Command Reference
tags:
  - ncat
  - netcat
  - tls
  - command-reference
type: command-reference
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Ncat

> [!info]+ Key idea
>
> Ncat is the Nmap Project's modern replacement for classic Netcat. It keeps the connect-and-listen model and adds TLS, access control, connection limits, proxies, command execution, and IPv6, making it the safer choice when a lab connection needs more than a raw socket.

## Introduction and purpose

Ncat is written by the Nmap Project and ships with Nmap. The reference guide describes it as a feature-packed networking utility that reads and writes data across networks from the command line. It is designed as a reliable back-end tool for giving network connectivity to other applications and users. Ncat is not built on the original Netcat code but is based on the same spirit and functionality.

The purpose in this domain is to provide a Netcat-like interface with the security controls that plain Netcat lacks. [[Secure-Alternatives]] explains why those controls matter; this note is the command reference. All examples use local lab hosts and self-signed lab certificates.

The reference guide used for this note documents Ncat 7.99SVN. Check your installed version:

```bash
ncat --version
```

## Installation

Ncat is included with Nmap:

```bash
sudo apt update
sudo apt install nmap
ncat --version
ncat --help
```

No separate package is normally needed on Kali Linux or Ubuntu 24.04. Verify that the binary is present with `which ncat`.

## Connect and listen modes

Ncat has two primary modes. In connect mode it acts as a client and connects to a hostname and port. In listen mode it binds and waits for connections.

Connect mode:

```bash
ncat -nv 192.168.56.10 80
```

Listen mode:

```bash
ncat -lv 4444
```

If no port is supplied in connect mode, Ncat defaults to 31337. In listen mode, omitting the hostname binds all available IPv4 and IPv6 addresses. Using `-n` disables name resolution, and `-v` adds verbosity; repeat `-v` for more detail.

## Option groups

Ncat's options are organised into groups. The most relevant to this domain are:

Protocol options: `-4` and `-6` force an IP version, `-u` selects UDP, `--sctp` selects SCTP, and `-U` uses Unix domain sockets. `--vsock` supports AF_VSOCK on Linux.

Connect mode options: `-p` or `--source-port` sets the source port, and `-s` or `--source` sets the source address.

Listen mode options: `-l` listens, `-m` or `--max-conns` limits simultaneous connections (default 100, or 60 on Windows), and `-k` or `--keep-open` accepts multiple connections. In connect mode, `-k` has a different meaning: it keeps Ncat running after the remote side shuts down its half of the connection.

Timing: `-w` or `--wait` sets connect timeout, `-d` or `--delay` delays between line writes, `-i` or `--idle-timeout` closes idle connections, and `-q` waits after standard input EOF before quitting. Time values default to seconds and accept `ms`, `s`, `m`, or `h` suffixes.

Output: `-o` saves session data to a file, `-x` saves a hex dump, and `--append-output` appends instead of overwriting.

Miscellaneous: `-n` disables DNS, `-C` converts LF to CRLF, `--recv-only` and `--send-only` restrict direction, and `--no-shutdown` preserves half-duplex behaviour after stdin EOF.

## SSL options

- `--ssl` encrypts the connection. In connect mode it negotiates TLS; in listen mode it accepts TLS connections. In UDP mode it enables DTLS.
- `--ssl-verify` verifies the server certificate in connect mode, using Ncat's bundled trust store or `--ssl-trustfile`.
- `--ssl-cert` and `--ssl-key` provide the certificate and private key for a TLS listener.
- `--ssl-trustfile` sets a custom PEM file of trusted certificates.
- `--ssl-ciphers` sets the cipher list, with a default of `ALL:!aNULL:!eNULL:!LOW:!EXP:!RC4:!MD5:@STRENGTH`.
- `--ssl-servername` sets the TLS SNI value.
- `--ssl-alpn` sends an ALPN protocol list.

Ncat does not check certificate revocation, which is a limitation to record in a real engagement.

## Access control options

- `--allow HOST[,HOST...]` permits only listed hosts to connect.
- `--allowfile FILE` reads allowed hosts from a newline-delimited file.
- `--deny HOST[,HOST...]` refuses listed hosts.
- `--denyfile FILE` reads denied hosts from a file.

Host specifications follow Nmap syntax, so a range such as `192.168.56.0/24` is valid. When `--allow` and `--deny` conflict, `--allow` takes precedence.

## Command execution options

- `-e` or `--exec COMMAND` executes a command, which must be given as a full pathname. Standard input and output are connected to the socket.
- `-c` or `--sh-exec COMMAND` runs the command through `/bin/sh`, so shell features are available and a full path is not required.
- `--lua-exec FILE` runs a Lua script.

Exec options add environment variables including `NCAT_REMOTE_ADDR`, `NCAT_REMOTE_PORT`, `NCAT_LOCAL_ADDR`, `NCAT_LOCAL_PORT`, and `NCAT_PROTO`.

> [!warning]+ Authorized use only
>
> Command execution on a listener gives a shell to any client that can connect. Demonstrate it only on local lab machines on a private range, restrict sources with `--allow`, stop the listener immediately afterward, and verify with `ss -ltnp`. Never expose a command-executing listener on a shared or public interface.

## Proxy options

`--proxy` sets a proxy address, `--proxy-type` selects `http`, `socks4`, or `socks5`, `--proxy-auth` supplies credentials, and `--proxy-dns` controls where destination names are resolved. The environment variable `NCAT_PROXY_AUTH` can supply credentials without placing them in the process command line, which reduces exposure in process listings.

## Practical examples in the lab

### Encrypted listener with source restriction

```bash
ncat --listen 4444 --ssl --ssl-cert lab.crt --ssl-key lab.key \
  --allow 192.168.56.0/24 --max-conns 3
```

Purpose: an encrypted lab listener limited to the private range. Generate the certificate as shown in [[Secure-Alternatives]] and stop the listener with Ctrl-C afterward.

### Encrypted client with verification

```bash
ncat --ssl --ssl-verify --ssl-trustfile lab.crt 192.168.56.10 4444
```

Purpose: connect with certificate verification against the lab trust file.

### Banner read

```bash
printf 'GET / HTTP/1.0\r\nHost: 192.168.56.10\r\n\r\n' \
  | ncat -w 2 192.168.56.10 80
```

Purpose: an HTTP banner read using Ncat. Ncat's `-w` sets the wait timeout.

### Zero-I/O check

```bash
ncat -zv -w 2 192.168.56.10 22
```

Purpose: test reachability without sending data. The result appears as a connection status message.

### Save a session

```bash
ncat -o session.log -w 2 192.168.56.10 80
```

Purpose: record session data to a file for analysis. Use it only with lab data.

### Unix domain socket

```bash
ncat -lU /tmp/lab.sock
ncat -U /tmp/lab.sock
```

Purpose: demonstrate Ncat over a Unix domain socket on the local machine. The socket file persists after Ncat ends and should be removed at cleanup.

## Exit codes

Ncat uses a meaningful exit status. Zero means no error. One means a network error such as connection refused or reset. Two is reserved for other errors such as an invalid option or a missing file. A script can use this to classify results without parsing output.

## Security analysis and authorized use

Ncat adds controls but does not make an exposed listener safe. TLS encrypts content but not the existence of the listener. `--allow` restricts sources but does not identify users. Command execution still grants whatever privileges the Ncat process holds. The Ncat guide explicitly warns that Ncat should never be installed with special privileges such as setuid root, because that would create a privilege-escalation vulnerability.

> [!warning]+ Authorized use only
>
> Use Ncat only on local VMs, private lab ranges such as 192.168.56.0/24, 10.0.0.0/24, and 172.16.0.0/16, intentionally vulnerable local applications, or systems with written permission. Never point it at public services, never leave listeners running, and use dummy credentials and self-signed lab certificates.

Detection of Ncat follows the same signals as Netcat with additions: TLS handshakes on unusual ports, certificates with lab-style subjects, and processes spawned by `--exec`. Build alerts in the lab and test them. See [[Reverse-Bind-Shell-Concepts]] for detection and remediation detail.

## Common errors and troubleshooting

A certificate error means the trust file is wrong or the name does not match; in a lab verify the generated certificate rather than discarding the error. An `--allow` refusal means the source address is outside the list. An address-in-use error means another process holds the port. An `-e` option unavailable in OpenBSD netcat is a version issue; Ncat uses `--exec`. See [[Troubleshooting-Netcat]].

## Summary

Ncat is the Nmap Project's Netcat replacement with TLS, certificate verification, access control, connection limits, proxies, command execution, and multiple socket types. Its modes and option groups are documented in the reference guide, and its exit codes support scripting. The added controls change the detection surface but do not remove the need for authorized scope and cleanup. Use it on local lab hosts with self-signed certificates and dummy credentials. Continue with [[Common-Implementations]].

## Unix domain sockets and vsock

Ncat can use Unix domain sockets with `-U`. These are filesystem entries rather than network endpoints, which means they are not reachable over TCP/IP and are governed by filesystem permissions. A lab demonstration:

```bash
ncat -lU /tmp/lab.sock
ncat -U /tmp/lab.sock
```

Purpose: connect two local processes through a socket file. The file persists after Ncat ends, so remove it during cleanup. This is a safe way to learn about stream sockets without exposing a network port.

`--vsock` uses AF_VSOCK sockets available on Linux virtualization platforms, with a context identifier instead of an address. It is relevant to host-guest communication in a lab but depends on hypervisor support. Record the platform when experimenting with it.

## Connection brokering and chat modes

`--broker` enables connection brokering, where multiple parties connect to a central Ncat server and communicate with each other. `--chat` adds prefixed identifiers to messages. These modes are useful for demonstrating how a service can relay between hosts that cannot connect directly, such as hosts behind network address translation.

In a lab, start a broker on one VM and connect two others. Confirm that messages from one appear at the other. This is a clear demonstration of a relay topology. Since these modes are not encrypted by default, keep them on the isolated lab range and stop the broker afterward.

## Detailed option interactions

Some options change behaviour in subtle ways. In listen mode, `-k` accepts multiple connections and the process runs until interrupted, which means a downstream program reading from Ncat may never see end-of-file. In connect mode, `-k` has a different meaning: Ncat keeps running after the remote side closes its half of the connection. Check the mode before using the flag.

`-q` delays quitting after standard input reaches EOF. A negative value waits forever, which is useful when you want to receive data after sending a request. `-i` closes an idle connection, which prevents a stuck session from holding a port. `-w` limits connection attempts. These timing options accept suffixes such as `ms`, `s`, `m`, and `h`.

`--send-only` and `--recv-only` restrict direction. `--no-shutdown` preserves compatibility with OpenBSD netcat behaviour after standard input EOF. `-C` converts line endings, which helps when speaking line-based text protocols from a terminal.

## Exit codes in automation

Ncat's exit status is documented. Zero means no error. One means a network error such as refusal or reset. Two means another error such as an invalid option or missing file. A script can classify results without parsing output, which is a simple way to build a lab checker.

```bash
ncat -zv -w 2 192.168.56.10 22
echo "status: $?"
```

Purpose: demonstrate the status for a lab port check. Keep the target in scope. [[Port-Connectivity-Testing]] explains how to interpret the outcome.

## Evidence and reproducibility

Record the Ncat version, command, mode, addresses, TLS options, and observed result. Ncat has many options that change behaviour, so a command without its version and mode is only partially reproducible. For TLS exercises, record how the certificate was generated and where the trust file came from.

A manifest entry:

```text
tool: ncat 7.99SVN
command: ncat --listen 4444 --ssl --allow 192.168.56.0/24
mode: listen
source restriction: 192.168.56.0/24
cleanup: process stopped, ss showed no listener
```

Purpose: make a lab exercise auditable. Values are illustrative.

## Extended detection and cleanup

Ncat is observable. A TLS listener produces a handshake on an unusual port, an `--exec` listener spawns a shell process, and a proxy connection reveals a path through another host. A defender can alert on these properties. In the lab, run each mode and confirm the corresponding telemetry, then test your alert rules.

Cleanup is mandatory for every listener. Stop the process, verify with `ss -ltnp`, remove generated certificates and socket files, and record the action. An encrypted listener is no safer to leave running than a plain one. [[Reverse-Bind-Shell-Concepts]] explains the risk in detail.

## Common mistakes extended

Expecting Ncat options in OpenBSD netcat is wrong. Confusing the two meanings of `-k` is common. Ignoring certificate errors outside a lab hides real problems. Treating `--allow` as authentication is wrong. Forgetting that the protocol defaults to TCP when you need UDP is a basic error. Leaving a listener running negates every control.

## Practice sequence

A structured lab session builds familiarity with the options. First, connect to a lab service in plain mode and read a banner. Second, start a listener on loopback and connect from a second terminal. Third, run an encrypted listener with a generated certificate and connect with `--ssl-verify`. Fourth, add `--allow` and confirm that a connection from a non-allowed source is refused. Fifth, stop every listener and verify with `ss`.

Record the version, commands, addresses, certificate generation command, and cleanup verification in an evidence file. The fourth step is especially valuable because it demonstrates that an access control list changes the live result, not just a configuration file.

Finish by deleting the generated certificate and key. A leftover private key in a lab directory is a poor habit even when the value is synthetic.

## Choosing Ncat over plain Netcat

Use Ncat when the task needs TLS, source restrictions, connection limits, proxy support, or command execution with an access list. Use plain Netcat when the task is a simple banner read or file transfer on an isolated network and the extra options would obscure the basics. Both are legitimate choices; clarity about why is more important than always using the more feature-rich tool.

The Ncat guide is explicit that the tool should never be installed with special privileges such as setuid root. Running it as an ordinary lab user is both safer and sufficient. Record this in the lab rules if Ncat is provided on shared machines.

## Closing note

Ncat is best understood as Netcat with deliberate controls added. Each option group answers a specific need: TLS for confidentiality, allow and deny lists for exposure, command execution for lab shell demonstrations, and proxies for path control. Add only the controls the task requires, because every extra option changes both behaviour and the evidence a defender sees.

Record the version, mode, and options with every exercise, and stop listeners with verified cleanup. The reference guide is the authoritative source for option details, and the installed `--help` output is the authority for the exact build. [[Secure-Alternatives]] explains when to choose Ncat over plain Netcat.

## References

- [Ncat Reference Guide](https://nmap.org/ncat/man.html) — Nmap Project, Ncat 7.99SVN. Accessed 2026-11-25.
- [Ncat project page](https://nmap.org/ncat/) — Nmap Project, current. Accessed 2026-11-25.
- [OpenBSD netcat manual](https://man.openbsd.org/nc) — OpenBSD project, current. Accessed 2026-11-25.
- [RFC 8446: TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF, 2018. Accessed 2026-11-25.
- [MITRE ATT&CK T1573: Encrypted Channel](https://attack.mitre.org/techniques/T1573/) — MITRE, current. Accessed 2026-11-25.
- [ss(8) manual page](https://man7.org/linux/man-pages/man8/ss.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
