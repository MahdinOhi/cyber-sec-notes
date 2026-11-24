---
title: Data Transfer with Netcat
aliases:
  - Netcat File Transfer
  - nc Data Pipe
tags:
  - netcat
  - file-transfer
  - sockets
  - command-reference
type: command-reference
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Data Transfer with Netcat

> [!info]+ Key idea
>
> Netcat moves data by connecting standard input and output to a socket, so file transfer is a matter of redirecting a file into one end and out of the other. It is simple and useful in an isolated lab, but it provides no authentication, no encryption, and no integrity check.

## Purpose and scope

Because Netcat copies bytes without interpretation, it can carry any file. One machine listens with its output redirected to a file, and another connects with its input redirected from a file. The bytes arrive in order over TCP. This is a convenient way to move a test file between lab machines without configuring a file server.

The technique is limited. There is no user check, so any host that reaches the listener can connect or inject data. There is no encryption, so the content is visible on the path. There is no checksum built in, so verification requires a separate hash comparison. [[Secure-Alternatives]] covers tools that add these properties.

All examples use loopback or lab machines on 192.168.56.0/24 with synthetic files. Output is illustrative and not a recording of a specific session. OpenBSD netcat syntax is assumed.

## How the transfer works

A TCP connection provides an ordered, reliable byte stream. Netcat does not add a file format or a protocol. The sender reads its standard input until end of file and then closes the connection; the receiver writes everything it reads to standard output until the connection closes.

```mermaid
flowchart TD
    A["Sender file"] --> B["stdin redirect"]
    B --> C["Netcat client"]
    C --> D["TCP stream"]
    D --> E["Netcat listener"]
    E --> F["stdout redirect"]
    F --> G["Received file"]
```

The diagram shows that Netcat is only the transport. Any structure in the data must come from the files themselves.

## Practical examples in the lab

### Send a file from one terminal to another on the same machine

Receiver, terminal one:

```bash
nc -lvnp 4445 > received.txt
```

Sender, terminal two:

```bash
nc -nv 127.0.0.1 4445 < /etc/hostname
```

Verify:

```bash
diff /etc/hostname received.txt
sha256sum /etc/hostname received.txt
```

An empty diff and matching hashes confirm the transfer. The listener exits when the sender closes the connection, which happens at end of file.

### Transfer between two lab machines

On the receiving lab machine at 192.168.56.20:

```bash
nc -lvnp 4445 > received.txt
```

On the sending machine at 192.168.56.21:

```bash
nc -nv 192.168.56.20 4445 < testfile.txt
```

Use a synthetic `testfile.txt`, not real data. Verify with hashes on both machines.

### Serve a file to a requester

An alternative arrangement keeps the file on the listener side:

```bash
nc -lvnp 4446 < testfile.txt
```

The requester reads:

```bash
nc -nv 192.168.56.20 4446 > downloaded.txt
```

This is a one-file server. The listener sends the file when the client connects and exits afterward.

### Add a timeout so the session does not hang

```bash
nc -lvnp 4445 -w 5 > received.txt
```

The `-w` option bounds the wait for data. Check the installed help; some implementations apply it only to the final read.

### Compress before sending

```bash
tar -czf - labdir/ | nc -nv 127.0.0.1 4445
```

Receiver:

```bash
nc -lvnp 4445 | tar -xzf - 
```

The tar archive is streamed directly over the connection. Use this only with lab directories that contain synthetic data.

## Verification and integrity

Netcat does not confirm that the receiver got everything. Always compare hashes:

```bash
sha256sum original.txt
sha256sum received.txt
```

If the hashes differ, the transfer was incomplete or modified. Common causes include stopping the listener too early, a timeout firing before all bytes arrived, or another host connecting to the listener first. A listener that accepts multiple connections with `-k` can mix data from different senders, so avoid `-k` for file transfers.

## Security analysis and authorized use

A file-transfer listener is an open endpoint. Anyone who can reach the port can connect, and with the output redirected to a file, data from an unexpected source can overwrite it. With the input redirected from a file, any visitor can download its contents. Nothing is encrypted, so an observer on the path sees the bytes.

> [!warning]+ Authorized use only
>
> Transfer files only between local VMs, loopback interfaces, or lab machines on private ranges such as 192.168.56.0/24, 10.0.0.0/24, and 172.16.0.0/16. Never send data over Netcat across a public network, never transfer real credentials or personal data, and use synthetic files only.

> [!important+] Verify and clean up
>
> Compare hashes after every transfer and stop the listener. A leftover listener with output redirected to a file can be overwritten later by any host that connects, producing a silent integrity problem.

Every transfer exercise ends with `ss -ltnp` to confirm no listener remains and removal of temporary files from the lab machines.

## Common errors and troubleshooting

An empty received file usually means the sender connected before the listener was ready or the wrong address was used. A partial file suggests a timeout or an interrupted session. An "address already in use" error means another process holds the port. A hang after the transfer means the sender did not close standard input; press Ctrl-D. See [[Troubleshooting-Netcat]].

## Advanced: automation and detection engineering

A script can transfer a known lab file and verify hashes automatically, recording the command and result. Keep the port fixed and the listener short-lived. Use the standard library `hashlib` in Python for the comparison if a shell script becomes unwieldy.

Detection engineering uses the lab listener as a sensor. Start a transfer listener, connect from a second VM, and confirm the connection appears in `ss` and any host firewall log. Build an alert for a process listening on an unusual port with redirected file output, which is a common pattern for unauthorised data movement. Test the alert with both Netcat and Ncat to see which aspects are portable.

Integration with packet analysis is useful. Capture the transfer with tcpdump and observe that the file bytes appear in clear text in the stream. This is a concrete demonstration of why encrypted alternatives are preferred outside an isolated lab.

## Summary

Netcat transfers files by redirecting a file into the sender's standard input and the receiver's output into a file. The ordered TCP stream carries the bytes, but there is no authentication, encryption, or built-in integrity check, so hashes must be compared separately. Use loopback or private lab hosts, synthetic files, short-lived listeners, and verified cleanup. See [[Secure-Alternatives]] for encrypted options. Continue with [[Network-Debugging]].

## Transfer directions and what they mean

There are two arrangements. In the first, the sender connects and the listener writes received bytes to a file. This is the natural arrangement when one machine has a file and the other should receive it. In the second, the listener has the file and the connecting client writes received bytes to a file. This turns Netcat into a one-file server.

Both work because TCP is symmetric once established. The difference is only which side reads standard input and which side redirects standard output. Keeping the arrangements distinct in notes prevents confusion when a transfer produces an empty file.

A common mistake is starting the sender before the listener. A TCP connection requires a listening endpoint; a client that connects before the listener exists receives a refusal. Start the listener first, then the sender. In a script, add a short wait or a retry loop rather than assuming the listener is ready.

## Integrity verification in detail

Netcat has no checksum, so hash comparison is the only verification. Use the same algorithm on both sides and record both values:

```bash
sha256sum testfile.txt
sha256sum received.txt
```

A matching pair confirms the bytes arrived unchanged. A mismatch means the transfer was incomplete or altered. Causes include an interrupted session, a timeout that fired early, an unexpected client connecting to the listener, or writing to the wrong file.

For a directory, stream a tar archive and compare the extracted tree:

```bash
tar -czf - labdir/ | nc -nv 127.0.0.1 4447
nc -lvnp 4447 | tar -xzf -
diff -r labdir extracted/labdir
```

Purpose: transfer a directory and verify the tree. Use only synthetic lab data. The `diff -r` command reports any difference recursively.

## Handling partial and failed transfers

A partial file is more dangerous than an empty one because it looks valid. Always hash. If a transfer fails, delete the partial file and start again with a fresh listener. Do not append to an existing received file unless you intend to concatenate streams, which Netcat does not delimit.

A timeout that fires before the transfer completes truncates the file. Raise `-w` or remove it for a local transfer where both ends are fast. A listener with `-q` may quit before the last bytes arrive; check the implementation's behaviour and adjust.

An "address already in use" error means the port is held. Use `ss -ltnp` to identify the process. A port in TIME-WAIT from a recent session may need a short wait before reuse. Choosing a different high port avoids the delay.

## Evidence and reproducibility

Record the implementation, both commands, the addresses, the port, the file names, and the hashes. A transfer exercise is not complete without the hash comparison. A reader should be able to see that the file arrived intact.

A manifest entry:

```text
tool: nc (OpenBSD variant)
listener: nc -lvnp 4445 > received.txt
sender: nc -nv 127.0.0.1 4445 < testfile.txt
sha256 source: <hash>
sha256 received: <hash>
```

Purpose: make the transfer auditable. Values are illustrative.

## Extended detection and defensive relevance

File transfer over a raw socket is an observable pattern: a connection with a one-way stream of data and no protocol handshake. A defender can alert on a process listening on an unusual port with output redirected to a file, or on an outbound connection that carries a large stream to an unusual port. In the lab, confirm both events in logs and test the alert with a small transfer.

This pattern is relevant beyond the lab because it resembles data exfiltration. MITRE ATT&CK maps it to T1048. Understanding it defensively is why the vault requires cleanup and detection for every transfer demonstration. Use synthetic data only and stop the listener afterward.

## Advanced alternatives and integration

Ncat can add TLS and source restrictions to a transfer, and SSH can copy files with `scp` or `sftp` with authentication and encryption. For anything beyond an isolated lab, prefer those tools. [[Secure-Alternatives]] compares them.

Automation can transfer a known lab file and verify hashes in one script, logging the result. Keep it short and validate the destination address against the lab range before running. Store the script with the evidence so the transfer is reproducible.

## Common mistakes extended

Starting the sender first produces a refusal. Omitting hash verification risks accepting a partial file. Using `-k` during a transfer can mix senders. Transferring real data violates lab rules. Leaving the listener running leaves an open endpoint. Confusing the two transfer directions leads to an empty file. Forgetting cleanup leaves synthetic files that later scans report.

## Practice sequence

A learner can build the skill in four steps on loopback. First, send a single small file and compare hashes. Second, transfer a directory with tar and compare the extracted tree. Third, reverse the direction so the listener serves a file. Fourth, deliberately stop a transfer early, observe the hash mismatch, and delete the partial file.

Write the commands and hashes into a short evidence file for each step. Record which variant was used, since options such as `-q` differ. The fourth step teaches why hash verification is not optional.

Finish by confirming with `ss` that no listener remains and deleting the temporary files. A leftover listener or file is a false finding in the next exercise.

## Why this matters beyond the lab

A raw socket transfer is one of the simplest ways to move data between hosts, which is why it appears in both legitimate troubleshooting and malicious exfiltration. MITRE ATT&CK maps the latter to T1048. Understanding the pattern helps a defender recognise it: a connection with a one-way data stream and no protocol handshake is distinctive.

The defensive response is not to ban Netcat but to monitor for unusual listeners and outbound streams, restrict unnecessary network paths, and keep sensitive data off hosts that can make arbitrary connections. In the lab, generate the pattern deliberately and confirm your telemetry sees it. [[Network-Debugging]] links the traffic to packet-level evidence.

## Final checklist

Confirm the target is a lab host, start the listener before the sender, use synthetic files, compare hashes, stop the listener, verify the port is closed, and delete temporary files. These seven steps make a transfer exercise safe and reproducible. Skipping any one leaves a gap in evidence or security.

## Closing note

A file transfer over Netcat is two decisions: which side reads a file and which side writes one, and whether the result is verified. Get the first right by starting the listener before the sender. Get the second right by comparing hashes. Everything else in this note is detail that supports those two choices.

Because the channel has no authentication or encryption, keep every transfer on loopback or a private lab network with synthetic files, and stop the listener immediately. [[Secure-Alternatives]] explains how to add those properties when a real boundary must be crossed. Record the commands and hashes so the exercise is reproducible and auditable.

## One-page recap of the method

Decide the direction, start the listener first, redirect one side from a file and the other into a file, then compare hashes and stop the listener. That is the whole technique. Everything else in this note addresses the ways it can go wrong: a sender that connects too early, a timeout that truncates the stream, a second client that mixes data, and a test file that is left behind.

Write the two commands and both hashes into the evidence directory so the transfer is reproducible. Use loopback or a private lab network, synthetic files, and a high port. If the data needs to cross a boundary you do not control, switch to an encrypted, authenticated tool. [[Secure-Alternatives]] explains that choice, and [[Ncat]] documents the encrypted variant.

## Final note

Practise the transfer twice: once from a file into a listener and once from a listener into a client. The two directions look similar in the shell but put the responsibility on opposite sides, and learners often confuse them on the first attempt. Comparing the two command pairs side by side removes that confusion. Finish by confirming the hashes and the closed port, then delete the synthetic files so the lab is clean for the next exercise.

## References

- [OpenBSD netcat manual](https://man.openbsd.org/nc) — OpenBSD project, current. Accessed 2026-11-25.
- [Ncat Reference Guide — Connect and Listen modes](https://nmap.org/ncat/man.html) — Nmap Project, current. Accessed 2026-11-25.
- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793) — IETF, 1981. Accessed 2026-11-25.
- [Python hashlib documentation](https://docs.python.org/3/library/hashlib.html) — Python Software Foundation, current. Accessed 2026-11-25.
- [ss(8) manual page](https://man7.org/linux/man-pages/man8/ss.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [MITRE ATT&CK T1048: Exfiltration Over Alternative Protocol](https://attack.mitre.org/techniques/T1048/) — MITRE, current. Accessed 2026-11-25.
