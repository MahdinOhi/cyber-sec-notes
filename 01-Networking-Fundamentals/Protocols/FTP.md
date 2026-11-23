---
title: File Transfer Protocol
aliases:
  - FTP
  - FTP Protocol
tags:
  - networking
  - application-layer
  - file-transfer
  - protocol
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# File Transfer Protocol

> [!info]+ Key idea
>
> FTP is an old Layer 7 protocol for moving files between computers. It is unusual because it uses two TCP connections: a control connection on port 21 for commands and replies, and a separate data connection (port 20 in active mode) for the file contents. Credentials and data are sent in cleartext, so modern use requires FTPS or a safer replacement.

## Introduction and purpose

The File Transfer Protocol (FTP) was designed in the early days of the internet to upload and download files between hosts. It is defined in RFC 959 (1985). FTP runs at the application layer (Layer 7) on top of [[TCP]] and uses two well-known ports:

- TCP port 21 for the control connection (commands and replies).
- TCP port 20 for the data connection in active mode (the actual file bytes and directory listings).

FTP was designed for a trusting network. It sends usernames, passwords, commands, and file data as plain text. On today's internet, that is a serious weakness, which is why secure alternatives such as [[SFTP]], [[SSH]] file transfer, and FTPS are preferred. [[HTTPS]]-based uploads and object storage APIs have also replaced FTP in many systems.

## Two connections: control and data

The defining feature of FTP is that it separates commands from data. This is why it needs two connections and why firewalls often have trouble with it.

- The control connection is opened by the client to the server's port 21. It stays open for the whole session and carries commands (for example, `USER`, `PASS`, `GET`) and replies. It is like a conversation that says what to do.
- The data connection is opened separately, only when data must be transferred (a file upload, a download, or a directory listing). It carries the bytes and then closes. Each file transfer can use a new data connection.

```mermaid
flowchart LR
    subgraph Client
        C["FTP client"]
    end
    subgraph Server
        S["FTP server"]
    end
    C -- "Control connection (port 21): commands + replies, stays open" --> S
    C -- "Data connection (active: server port 20 → client port N)" --> S
    C -- "Data connection (passive: client port N → server port M)" --> S
```

The diagram shows the three connections involved in a typical session: one persistent control channel and one data channel per transfer, whose direction depends on the mode (active or passive).

## Active vs passive mode

The roles of the two sides in opening the data connection differ between modes. This exists because of history: early FTP assumed the client had a publicly reachable address.

### Active mode (PORT)

1. The client opens the control connection to the server's port 21.
2. For a transfer, the client sends a PORT command telling the server which client port it will listen on (for example, port 2000).
3. The server opens a data connection from its port 20 to the client's specified port.

Problem: the client is often behind NAT or a firewall, so the server cannot initiate a connection back to the client. Active mode frequently fails for home users.

### Passive mode (PASV)

1. The client opens the control connection to the server's port 21.
2. For a transfer, the client sends a PASV command.
3. The server replies with an IP address and a high-numbered port on which it is listening.
4. The client opens the data connection from an ephemeral port to that server port.

Passive mode works better through client-side NAT and firewalls, so it is the default in most modern clients. It does require the server to allow a range of high ports through its firewall.

```mermaid
sequenceDiagram
    participant C as FTP client
    participant S as FTP server (21)
    C->>S: TCP connect to port 21 (control)
    S->>C: 220 Service ready
    C->>S: USER alice
    S->>C: 331 Password required
    C->>S: PASS secret
    S->>C: 230 Logged in
    C->>S: PASV
    S->>C: 227 Entering passive mode (h1,h2,h3,h4,p1,p2)
    C->>S: TCP connect to data port (data connection opens)
    C->>S: RETR report.pdf (on control connection)
    S->>C: 150 Data transfer starting
    S->>C: File bytes (over data connection)
    S->>C: 226 Transfer complete (on control connection)
```

The sequence shows that commands travel on the control connection while the file travels on the separate data connection. Note that the password is visible in the cleartext exchange.

## FTP commands and replies

FTP commands are short text strings sent on the control connection. Common commands:

| Command | Purpose |
|---|---|
| USER | Send username |
| PASS | Send password |
| CWD / CDUP | Change directory / change to parent |
| PWD | Print working directory |
| LIST / NLST | List directory contents |
| RETR | Download (retrieve) a file |
| STOR | Upload (store) a file |
| DELE | Delete a file |
| MKD / RMD | Make / remove a directory |
| PASV / PORT | Select passive or active mode |
| QUIT | End the session |

Replies are three-digit numbers with a text message, similar in style to [[HTTP]] status codes:

| Code range | Meaning | Examples |
|---|---|---|
| 1xx | Positive preliminary; action started, expect another reply | 150 Data transfer starting |
| 2xx | Positive completion; action succeeded | 220 Service ready, 230 Logged in, 226 Transfer complete |
| 3xx | Positive intermediate; need more information | 331 Password required |
| 4xx | Transient negative; try again later | 425 Cannot open data connection |
| 5xx | Permanent negative; request failed | 530 Not logged in, 550 File not found |

## Anonymous FTP

FTP supports a special username `anonymous`, usually with an email address as the password. It lets anyone download public files without an account, which was once a common way to distribute software.

The risks are significant: if a server is misconfigured to allow anonymous write access, anyone can upload files, which attackers have used to host malware or illegal content. Even read-only anonymous FTP reveals server information and consumes bandwidth. Best practice is to disable anonymous FTP unless there is a specific need, and never allow anonymous writes.

## FTPS is not SFTP

FTPS means FTP with TLS: it adds encryption to the classic FTP protocol, typically on port 990 (implicit TLS) or by using the `AUTH TLS` command on port 21 (explicit TLS, defined in RFC 4217). It still uses the two-connection model, which means firewalls must handle the data channel encryption as well.

[[SFTP]] is a completely different protocol: the SSH File Transfer Protocol, which runs over an [[SSH]] connection on port 22 as a single encrypted channel. The names are similar, but FTPS and SFTP are not compatible and share no code. Confusing them is a common beginner mistake.

## Security weaknesses

- Cleartext credentials: `USER` and `PASS` are sent unencrypted, so anyone sniffing the network can capture them (see [[HTTPS]] for the same problem on the web).
- Cleartext data: file contents and directory listings can be read and modified in transit.
- No integrity protection: an on-path attacker can alter files.
- Two-connection design: the dynamic data ports complicate firewalls, and active mode can be abused for FTP bounce attacks, where an attacker tricks a server into connecting to a third party (largely fixed in modern servers).
- Weak anonymous access and verbose banners leak information.
- Brute-force attacks against FTP logins are common because FTP is often exposed without rate limiting.

### Safer alternatives

- [[SFTP]] over [[SSH]] (port 22) — single encrypted connection, strong authentication with keys.
- SCP, also over SSH, for simple copies.
- FTPS when legacy FTP compatibility is required.
- [[HTTPS]]-based file upload/download through a web application or object storage API.
- rsync over SSH for efficient synchronization.

> [!warning]+ Lab boundary
>
> Run an FTP server only in an isolated lab. Capturing your own FTP login in Wireshark is a good exercise; sniffing or attacking someone else's FTP service is not.

## Inspecting FTP in Wireshark

```text
ftp
ftp.request.command == "PASS"
ftp.response.code == 230
tcp.port == 21
tcp.port == 20
```

The `ftp` filter shows commands and replies on the control connection, including the plaintext username and password. Right-click and choose "Follow > TCP Stream" to see the whole conversation. The data connection (port 20 in active mode, or the negotiated high port in passive mode) carries the file bytes, which Wireshark may label as FTP-DATA. Note that with FTPS, the control connection is encrypted and the classic `ftp` filter will not show the commands. See [[TCP-vs-UDP]] for why FTP needs reliable TCP connections.

## Real-world use cases

FTP still appears in legacy systems: automated transfers with mainframes, some web hosting control panels, scientific data exchange, and embedded devices. New deployments should prefer the secure alternatives above.

## References

- [RFC 959: File Transfer Protocol](https://www.rfc-editor.org/rfc/rfc959)
- [RFC 4217: Securing FTP with TLS](https://www.rfc-editor.org/rfc/rfc4217)
- [RFC 2228: FTP Security Extensions](https://www.rfc-editor.org/rfc/rfc2228)
- [Wireshark: FTP display filters](https://www.wireshark.org/docs/dfref/f/ftp.html)
- [IANA: Service Name and Transport Protocol Port Number Registry](https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xhtml)
