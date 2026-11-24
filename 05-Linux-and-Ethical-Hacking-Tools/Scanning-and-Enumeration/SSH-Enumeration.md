---
title: SSH Enumeration
aliases:
  - Secure Shell Enumeration
  - SSH Scanning
tags:
  - scanning
  - enumeration
  - ssh
  - authentication
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# SSH Enumeration

> [!info]+ Key idea
>
> SSH enumeration reads the protocol banner and host key, then determines which authentication methods and algorithms a server accepts. It reveals the implementation and policy of a secure shell service without attempting a login, and it shows how a protocol designed for confidentiality still exposes a useful fingerprint.

## Introduction and purpose

Secure Shell, abbreviated SSH, provides encrypted remote login and command execution. Because the connection is encrypted, many testers assume little can be learned without credentials. That is not correct. Before encryption is established, SSH sends an identification string, and the algorithm negotiation happens in plain text. A tester can read the software version, the host key type and fingerprint, and the list of supported ciphers, key exchange methods, and authentication methods.

The purpose is to assess exposure and policy. An old OpenSSH version may have a known weakness. A server that still allows password authentication when key-only authentication is intended is a policy gap. A host key shared with another machine suggests cloned keys. These facts guide both further testing and remediation.

SSH enumeration in this domain stays read-only. It does not guess passwords or attempt logins. Password auditing with generated test hashes belongs in `05-Linux-and-Ethical-Hacking-Tools/Password-and-Credential-Tools/`, and SSH hardening details belong in `05-Linux-and-Ethical-Hacking-Tools/Linux-Fundamentals/`. This note covers what the service reveals during a scan.

## Protocol background and history

SSH was designed by Tatu Ylönen in 1995 to replace plaintext remote login tools such as Telnet and rlogin. SSH version 1 had weaknesses and is obsolete. SSH version 2, specified across RFC 4251 through RFC 4254, is the current protocol and is what the `SSH-2.0` banner refers to.

The connection begins with a version exchange: each side sends a line beginning with `SSH-` followed by the protocol version, a hyphen, and a software comment. RFC 4253 permits the comment field to contain arbitrary text, which is why it reveals a product and often an operating system. After this exchange, the sides negotiate algorithms using a binary packet format, establish a key exchange, and then authenticate.

A host key is a long-lived key pair that identifies the server. The client records the host key on first use to detect later changes. Reading the key type and fingerprint is possible without authentication because the key is presented during the handshake. This is useful in a lab because it lets you compare two machines and spot duplicate keys.

## Technical internals: what is visible before authentication

An SSH server exposes several layers of information during a scan.

The version banner is the first line, such as `SSH-2.0-OpenSSH_9.6p1 Ubuntu-4ubuntu0.1`. It names the implementation and often the distribution. It is configurable, so treat it as a clue.

The key exchange initially proposes a list of algorithms: key exchange methods, server host key algorithms, encryption ciphers, message authentication codes, and compression. A client can send a deliberately limited proposal and observe whether the server rejects it, which reveals the server's supported set. Nmap's `ssh2-enum-algos` script does this by listing algorithms the server advertises.

Authentication methods are reported when a client makes an authentication request without valid credentials. The server replies with a list of allowed methods, such as `publickey,password,keyboard-interactive`. Nmap's `ssh-auth-methods` script uses this behaviour and notes whether password authentication is enabled.

Host key information includes the algorithm, such as `ssh-ed25519` or `rsa-sha2-256`, and the key fingerprint, a short hash of the public key. The fingerprint can be compared across hosts. A server that answers with a 1024-bit RSA key is a finding because that key size is too small by current guidance.

```mermaid
flowchart TD
    A["TCP port 22 open"] --> B["Read SSH version banner"]
    B --> C["Receive host key and algorithm list"]
    C --> D["Probe authentication methods with empty request"]
    D --> E{"Methods reported?"}
    E -->|"Yes"| F["Record password and key policy"]
    E -->|"No"| G["Record methods unknown"]
    F --> H["Compare version and key to policy"]
    G --> H
    H --> I["Report evidence"]
```

The diagram shows that the entire process stays before authentication. No password is guessed and no session is opened. This keeps SSH enumeration in the safe category for an authorized lab.

## Practical: SSH enumeration in the lab

The following uses a target at 192.168.56.10 on a private lab range with Nmap 7.9x and the standard `ssh` client. Output is illustrative and not a recording of a specific machine.

Read the banner with Netcat:

```bash
nc -nv -w 2 192.168.56.10 22
```

The version line appears immediately. Close the connection with Ctrl-C. For an explicit view, Nmap's version detection reports the same information:

```bash
sudo nmap -sV -p 22 192.168.56.10
```

Enumerate algorithms:

```bash
sudo nmap -p 22 --script ssh2-enum-algos 192.168.56.10
```

The script output lists groups of algorithms under headings such as `kex_algorithms` and `encryption_algorithms`. Look for deprecated entries such as `diffie-hellman-group1-sha1` or ciphers using 3DES; their presence indicates a permissive configuration.

Enumerate authentication methods:

```bash
sudo nmap -p 22 --script ssh-auth-methods 192.168.56.10
```

Illustrative output:

```text
PORT   STATE SERVICE
22/tcp open  ssh
| ssh-auth-methods:
|   Supported authentication methods:
|     publickey
|     password
|_    keyboard-interactive
```

This is illustrative and not a recording of a specific server. If the lab policy intended key-only authentication, the presence of `password` is a finding to verify in the server configuration.

Read the host key fingerprint:

```bash
sudo nmap -p 22 --script ssh-hostkey --script-args ssh_hostkey=full 192.168.56.10
```

The `ssh_hostkey` argument controls output format; `full` prints the key, while `sha256` prints only fingerprints. Comparing a fingerprint with another host in the lab can reveal duplicate keys from a cloned image. Verify with the client:

```bash
ssh-keyscan -t ed25519 192.168.56.10
```

`ssh-keyscan` prints the host's public key without authenticating. It is a read-only tool intended for gathering keys, which makes it appropriate for an authorized lab.

## Security analysis: exposure, detection, and mitigation

SSH exposure reveals the implementation, policy, and key identity. The attack surface includes outdated software, weak algorithms, password authentication when it should be disabled, root login over SSH, and duplicate host keys. Each is a configuration fact that can be verified and remediated.

Detection is available on both sides. A server logs connections that end before authentication, and a burst of such connections from one source is the signature of enumeration. Scripts that probe algorithms or authentication methods make more connections than a banner read, which increases visibility. A network sensor can detect the distinctive Nmap user agent in the SSH version string that NSE sends.

Mitigation is straightforward. Keep OpenSSH patched. Disable password authentication and use keys with strong passphrases. Disable root login. Remove deprecated ciphers and key exchange methods through the server configuration, after verifying client compatibility. Ensure each host has a unique key generated at first boot rather than copied from an image. Restrict SSH reachability with a firewall to management networks where possible.

> [!warning]+ Authorized use only
>
> Enumerate SSH only on local VMs, private ranges such as 192.168.56.0/24, 10.0.0.0/24, and 172.16.0.0/16, intentionally vulnerable lab hosts, or systems with written permission. Do not attempt logins, do not guess passwords, and use dummy credentials only inside the lab.

> [!tip]+ Banner is a hint, not a verdict
>
> The version comment in the SSH banner is configurable. Confirm a suspected old version with algorithm behaviour and the host key type before reporting it, and check the vendor advisory for the exact affected releases.

## Advanced: verification, automation, and detection engineering

Verification matters because an SSH banner can be altered. A server claiming OpenSSH 9.6p1 that still offers `ssh-dss` host keys is behaving like an older implementation. Cross-check the banner against the algorithm list and key type. In a lab you can deliberately change the banner and observe that the algorithm list does not change, which demonstrates why behavioural evidence is stronger.

Automation parses Nmap's XML output for SSH script results. Each `script` element carries an id and a text body listing methods or algorithms. A Python script can compare the method list against a policy, for example flagging any host that offers password authentication, and write a CSV for the report. Keep the raw script output alongside the interpretation.

Detection engineering uses the lab server's authentication logs. Enable verbose logging, run the NSE scripts, and confirm the pre-authentication connections appear. Build an alert for a single source that opens several SSH connections within a short interval without completing authentication. Test the rule against normal lab activity to measure false positives.

Integration with hardening is a practical loop. Change the lab server configuration to disable password authentication, reload it, and repeat `ssh-auth-methods`. The result should no longer list `password`. Record both scans as before-and-after evidence. See `05-Linux-and-Ethical-Hacking-Tools/Linux-Fundamentals/SSH-Hardening-Linux.md` for configuration detail.

## Common mistakes and misconceptions

Believing that encryption hides everything is wrong; the banner and algorithm list are visible before the encrypted session starts. Believing that a version banner proves the software version is wrong because it is configurable. Treating a listed authentication method as proof that login is possible is too strong; it means the server offers the method. Forgetting to verify duplicate host keys is a missed finding on cloned machines.

Another mistake is attempting password guessing during enumeration. That is a different activity with different authorization requirements, and it is excluded here.

## Summary

SSH enumeration reads the version banner, host key, algorithm list, and authentication methods before any login is attempted. Nmap's `ssh2-enum-algos`, `ssh-auth-methods`, and `ssh-hostkey` scripts plus Netcat and ssh-keyscan implement the workflow. The results reveal implementation and policy, and detection is possible through connection logs and network sensors. Mitigation means patching, disabling password and root login, removing weak algorithms, and ensuring unique host keys. All enumeration must stay in authorized scope, and banners must be verified with behavioural evidence. Continue with [[FTP-Enumeration]].

## Worked example: reconciling banner and behaviour

A lab SSH server may report `SSH-2.0-OpenSSH_9.6p1 Ubuntu-4ubuntu0.1` in its banner. The `ssh2-enum-algos` script lists key exchange methods, host key algorithms, ciphers, and message authentication codes. Suppose the list includes `diffie-hellman-group14-sha256` and `ssh-ed25519` but not the obsolete `diffie-hellman-group1-sha1` or `ssh-dss`. The banner and the algorithm list agree: this looks like a modern configuration. `ssh-auth-methods` reports `publickey` and `keyboard-interactive` but not `password`, which matches a key-only policy. `ssh-hostkey` reports an ed25519 fingerprint that differs from other lab hosts, so keys appear unique.

Now suppose the banner still claims 9.6p1 but the algorithm list contains `ssh-dss` and the method list contains `password`. The behavioural evidence is stronger than the banner, which may have been edited. Report the inconsistency, verify the running configuration, and treat the banner as a hint. This is the practical method for resolving the common case of a misleading version string.

Illustrative details in this paragraph are examples, not a recording of a specific server.

## Host keys and trust

The host key is the server's long-term identity. A client records it on first connection to detect a later change. Enumeration reveals the key type and fingerprint, which has three uses. It identifies the algorithm family, so a server presenting only a 1024-bit RSA key is a finding. It reveals duplicated keys across hosts, which suggests cloned virtual machines or images that were not regenerated. It provides a value to compare with an expected inventory.

In a lab, generate keys at first boot for each machine and confirm the fingerprints differ. Clone a machine deliberately and observe that the fingerprint is identical, then regenerate the key and observe the change. This exercise makes the abstract idea of host identity concrete. Outside a lab, a host key change may indicate a man-in-the-middle situation and must be investigated rather than silently accepted.

`ssh-keyscan` retrieves keys without authenticating, which is why it is appropriate for an authorized lab. It is not a way to bypass authentication; it only reads the public key the server presents to every client.

## Authentication policy details

An authentication method listed by the server is an offered option, not proof that login will succeed. `publickey` means the server accepts key-based authentication; it does not say which keys are trusted. `password` means the server is willing to check a password, which is a policy finding when key-only authentication is intended. `keyboard-interactive` often wraps password checking or multi-factor prompts, so its presence needs interpretation in context.

Nmap's `ssh-auth-methods` script works by making an authentication request without valid credentials and reading the server's list. This is a read-only interaction; it does not guess values. Keep the demonstration in the lab and record the raw method list.

The remediation for password authentication is to disable it in the server configuration and reload. Verify by repeating the script. If the method list still contains password, the server has not reloaded or another configuration file overrides the change. This before-and-after check is the reliable way to confirm policy.

## Extended detection and remediation

An SSH server logs connections that end before authentication. A single banner read produces one such entry. A script that probes algorithms and methods produces several connections in quick succession from one source, which is a recognisable pattern. A defender can alert on a source that opens multiple SSH connections without completing authentication, and on connections whose version string matches known scanner defaults.

Remediation is a checklist: keep OpenSSH patched, disable password and root login, use keys with strong passphrases, restrict weak ciphers and key exchange methods, remove deprecated host key algorithms, ensure unique keys per host, and limit network reachability to management ranges. After each change, repeat the corresponding Nmap script and record the result. Configuration files are evidence of intent; live probes are evidence of effect.

A subtle limitation is that algorithm lists change between OpenSSH releases and distributions. A conservative configuration may remove an algorithm that an older lab client still needs. Test compatibility in the lab before applying a hardened configuration more widely.

## Advanced: automation and cross-domain integration

Nmap XML records NSE script output as text bodies under script elements. A Python script can extract the authentication method list and algorithm list, then flag any host that offers password authentication or deprecated algorithms. Keep the raw text beside the summary because a keyword search can miss context such as the distinction between supported and preferred algorithms.

Integration with the Linux hardening domain is direct. `05-Linux-and-Ethical-Hacking-Tools/Linux-Fundamentals/SSH-Hardening-Linux.md` covers the configuration detail. Enumeration supplies the verification step: after applying hardening, run the same script and confirm the change. Integration with the identity domain covers key management and passphrase policy.

Detection engineering uses the lab server log. Run each Nmap script separately, map it to the log entries it creates, and write an alert for pre-authentication connection bursts. Test against ordinary lab logins to measure false positives. Capture the version exchange with tcpdump to show that the banner and algorithm negotiation are visible before encryption begins.

## Common mistakes extended

Believing encryption hides the banner is wrong. Trusting a configurable version comment is risky. Treating an offered method as proof of access is too strong. Forgetting to verify unique host keys misses cloned images. Using `-k` style shortcuts in Ncat or other tools to suppress verification outside a self-signed lab hides real problems. Attempting password guessing during enumeration crosses into a different activity with different authorization.

## References

- [RFC 4251: The Secure Shell Protocol Architecture](https://www.rfc-editor.org/rfc/rfc4251) — IETF, 2006. Accessed 2026-11-25.
- [RFC 4253: The Secure Shell Transport Layer Protocol](https://www.rfc-editor.org/rfc/rfc4253) — IETF, 2006. Accessed 2026-11-25.
- [OpenSSH documentation](https://www.openssh.com/manual.html) — OpenSSH project, current. Accessed 2026-11-25.
- [Nmap Scripting Engine documentation](https://nmap.org/book/nse.html) — Nmap Project, current. Accessed 2026-11-25.
- [MITRE ATT&CK T1082: System Information Discovery](https://attack.mitre.org/techniques/T1082/) — MITRE, current. Accessed 2026-11-25.
- [Mozilla SSH cipher and algorithm guidance](https://infosec.mozilla.org/guidelines/openssh.html) — Mozilla, current. Accessed 2026-11-25.
