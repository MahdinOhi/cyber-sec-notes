---
title: TCP and UDP Sockets
aliases:
  - Sockets
  - Socket Programming
tags:
  - networking
  - network-services
  - sockets
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# TCP and UDP Sockets

Ports and IP addresses are numbers in a packet header. A socket is how a program actually uses those numbers. If you have ever wondered how a web server can talk to thousands of browsers at once, or how a program says "listen on port 443," the answer is sockets.

> [!info]+ Key idea
>
> A socket is a software endpoint for network communication, created by an operating system when a program asks it to. It combines an IP address, a transport protocol, and a port, and it is the interface through which applications send and receive data using [[TCP]] or [[UDP]].

## What a Socket Is

A socket (sometimes called a Berkeley socket, after the BSD system where the idea was popularized) is an abstraction provided by the operating system. It lets a program treat network communication much like reading from and writing to a file. The program creates a socket, configures it, and then calls functions to send and receive data. The operating system handles the packet details underneath.

A socket is defined by three things:

- An IP address, which identifies the host (and, on a multi-homed machine, which interface).
- A transport protocol, TCP or UDP.
- A port number, which identifies the application or conversation.

The combination of these three is often called a socket address or an endpoint. When a program wants to communicate, it asks the operating system to create a socket with a particular address family (IPv4 or IPv6), a socket type (stream for TCP, datagram for UDP), and a protocol.

The important insight is that a socket is not the same as a port. A listening port can have many sockets associated with it: one listening socket that accepts new connections, plus one connected socket for each active client. That is how a single server port serves many clients at once.

## Tuples: How a Conversation Is Identified

Network devices need a way to tell conversations apart. They do this with tuples, which are ordered lists of values.

The four-tuple (4-tuple) of a TCP or UDP conversation is:

1. Source IP address
2. Source port
3. Destination IP address
4. Destination port

These four values uniquely identify a connection between two endpoints for a given transport protocol. If two clients on the same machine connect to the same server, their source ports differ, so the 4-tuples differ. This is the information a stateful firewall uses to track a conversation.

The five-tuple (5-tuple) adds the transport protocol as a fifth value:

1. Source IP address
2. Source port
3. Destination IP address
4. Destination port
5. Transport protocol (TCP or UDP, identified by the IP protocol number)

The 5-tuple matters because the same addresses and ports could theoretically be used by both TCP and UDP, and they are treated as separate conversations. NAT devices and load balancers frequently key their translation or forwarding decisions on these tuples, which is why the tuples appear again in [[Network-Address-Translation-Services]] and [[Load-Balancers]].

> [!note]+ Where the tuple lives
>
> The addresses are in the IP header and the ports are in the TCP or UDP header. The operating system assembles them into a tuple internally. When you look at a capture in Wireshark, the "conversation" view is essentially grouping packets by these values.

## Listening Sockets and Connections

A server and a client use sockets differently.

### Server Side

1. Create a socket. The program asks the operating system for a new socket of the right type.
2. Bind the socket to an address and port. The bind operation fixes the socket to a specific local IP address and port number. Binding to a port that is already in use by another process normally fails.
3. Listen. For TCP, the program marks the socket as a listening socket, which puts it in the LISTEN state and tells the operating system to queue incoming connection requests.
4. Accept. When a client connects, the accept operation removes one pending connection from the queue and returns a new socket dedicated to that client. The original listening socket stays behind to accept more clients.
5. Exchange data and close. The server reads from and writes to the connected socket, then closes it when the conversation ends.

### Client Side

1. Create a socket.
2. Connect to the server's address and port. For TCP, this triggers the three-way handshake described in [[TCP]], and the operating system assigns the client a temporary local (ephemeral) port if the program did not bind one.
3. Send and receive data.
4. Close the socket.

UDP is simpler because it is connectionless. There is no handshake and no accept step. A UDP server binds a socket to a port and then waits to receive datagrams. A UDP client creates a socket and sends datagrams to the server address; the server learns the client's address from each incoming datagram and can reply to it.

## Socket States

A TCP socket moves through a defined set of states as a connection opens and closes. These states are the visible surface of the TCP state machine explained in [[TCP]] and [[TCP-Three-Way-Handshake]].

```mermaid
stateDiagram-v2
    [*] --> CLOSED
    CLOSED --> LISTEN: bind + listen (server)
    CLOSED --> SYN_SENT: connect (client)
    LISTEN --> SYN_RCVD: receive SYN
    SYN_RCVD --> ESTABLISHED: receive ACK
    SYN_SENT --> ESTABLISHED: receive SYN-ACK + ACK
    ESTABLISHED --> FIN_WAIT_1: local close
    ESTABLISHED --> CLOSE_WAIT: remote close
    FIN_WAIT_1 --> FIN_WAIT_2: receive ACK
    FIN_WAIT_2 --> TIME_WAIT: receive FIN
    CLOSE_WAIT --> LAST_ACK: local close
    LAST_ACK --> CLOSED: receive ACK
    TIME_WAIT --> CLOSED: timeout
    [*] --> CLOSED
```

The diagram shows the two paths into an established connection. A server begins in LISTEN and moves through SYN_RCVD after receiving a synchronizing packet. A client begins with connect, enters SYN_SENT, and reaches ESTABLISHED after the handshake completes. Closing a connection involves a four-way exchange that produces states such as FIN_WAIT, CLOSE_WAIT, LAST_ACK, and TIME_WAIT.

TIME_WAIT is worth knowing about. After a socket closes actively, it remains in TIME_WAIT for a period (commonly about 60 seconds on many systems) before the operating system fully releases it. This ensures that late packets from the old connection are not mistaken for a new one. Under heavy connection churn, many sockets can accumulate in TIME_WAIT, which is one reason port exhaustion happens (see below).

UDP sockets do not have this state machine. A UDP socket is effectively either bound or unbound; there is no connection state to track.

## A Small Python Example

Python's standard `socket` module exposes the operating system socket interface directly. The examples below are complete and runnable with Python 3. They are intended for a local lab (for example, two terminals on your own machine), not for use on networks you do not control.

### TCP Server and Client

```python
import socket

server = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
server.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
server.bind(("0.0.0.0", 5000))
server.listen(5)

while True:
    conn, addr = server.accept()
    with conn:
        data = conn.recv(1024)
        conn.sendall(b"Echo: " + data)
```

Line by line:

- `import socket` loads the standard library module that provides socket functions and constants.
- `socket.socket(socket.AF_INET, socket.SOCK_STREAM)` creates the socket. `AF_INET` selects IPv4 addressing. `SOCK_STREAM` selects a stream socket, which means TCP.
- `setsockopt(...)` sets the `SO_REUSEADDR` option to 1 (true). This lets the program restart quickly after a previous run left the port in TIME_WAIT, avoiding an "address already in use" error during lab testing. It is a convenience for development.
- `bind(("0.0.0.0", 5000))` attaches the socket to every local IPv4 interface (`0.0.0.0`) on port 5000. The double parentheses are a tuple: an address and a port.
- `listen(5)` marks the socket as a listening TCP socket. The argument 5 is the backlog, the maximum number of pending connections the operating system will queue before refusing new ones.
- `while True:` loops forever, handling one client after another.
- `conn, addr = server.accept()` blocks until a client connects, then returns a new connected socket `conn` and the client's address `addr`. The listening socket remains available for more clients.
- `with conn:` ensures the connected socket is closed automatically when the block ends.
- `data = conn.recv(1024)` reads up to 1024 bytes from the client. It blocks until data arrives or the connection closes.
- `conn.sendall(b"Echo: " + data)` sends the data back with a prefix. The `b` prefix makes a bytes literal, because sockets transmit bytes rather than text. `sendall` keeps sending until all bytes are delivered, unlike `send`, which may send only part.

The matching client:

```python
import socket

client = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
client.connect(("127.0.0.1", 5000))
client.sendall(b"Hello")
response = client.recv(1024)
print(response.decode())
client.close()
```

- `connect(("127.0.0.1", 5000))` contacts the server on the loopback address 127.0.0.1 and triggers the TCP handshake. The operating system assigns the client a free ephemeral source port.
- `sendall(b"Hello")` transmits the bytes.
- `recv(1024)` waits for the server's reply.
- `print(response.decode())` converts the returned bytes into readable text and prints `Echo: Hello`.
- `client.close()` closes the socket and starts the TCP shutdown sequence.

Expected output in the client terminal: the line `Echo: Hello`. Prerequisites: Python 3 installed, the server started before the client, and no other program using port 5000. A common error is `ConnectionRefusedError`, which means no server was listening on that address and port.

### UDP Server and Client

```python
import socket

server = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
server.bind(("0.0.0.0", 5001))

while True:
    data, addr = server.recvfrom(1024)
    server.sendto(b"Echo: " + data, addr)
```

- `socket.SOCK_DGRAM` selects a datagram socket, which means UDP.
- `bind(("0.0.0.0", 5001))` attaches the socket to port 5001 on all interfaces. There is no `listen` or `accept` call because UDP has no connections.
- `recvfrom(1024)` returns both the received data and the sender's address. That address is what allows the server to reply.
- `sendto(..., addr)` sends a datagram back to the address that sent the request.

The client:

```python
import socket

client = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
client.sendto(b"Hello", ("127.0.0.1", 5001))
response, _ = client.recvfrom(1024)
print(response.decode())
```

- `sendto` includes the destination address because a UDP socket is not connected to a specific peer.
- `recvfrom` returns the reply and the server's address. The underscore `_` is a conventional name for a value we do not intend to use.

Notice the structural difference: TCP code creates a connected socket per client, while UDP code exchanges individual datagrams with addresses attached. This is a direct consequence of the transport behavior described in [[TCP-vs-UDP]].

## Security Context

### Bind and the Meaning of 0.0.0.0

The address you bind to controls reachability. Binding to `127.0.0.1` (the loopback address) makes the service reachable only from the local machine. Binding to a specific interface address limits it to that network. Binding to `0.0.0.0`, as in the examples, means "listen on every IPv4 interface," which includes interfaces facing untrusted networks.

> [!warning]+ Listen narrowly by default
>
> A service that only needs local access should bind to 127.0.0.1 (or `::1` for IPv6), not 0.0.0.0. An management or debugging service accidentally bound to 0.0.0.0 can become remotely reachable without any firewall change. This is a recurring finding in [[Common-Network-Service-Misconfigurations]]. The examples use 0.0.0.0 only to illustrate a general-purpose server.

### Privileged Ports

On Unix-like systems, binding to a port below 1024 traditionally requires elevated privileges (root or the `CAP_NET_BIND_SERVICE` capability). This is a legacy protection from when low ports were considered trustworthy. Services such as a web server either start as root and drop privileges after binding, or use a capability, or are reached through a port-forwarding rule. Windows does not enforce the same restriction in the same way.

### Port Exhaustion

Every outgoing TCP connection consumes an ephemeral port on the client. If a machine opens connections faster than they can be closed and recycled, it can run out of available ephemeral ports. Symptoms include connection failures and a large number of sockets in TIME_WAIT. The range of ephemeral ports and the way they are reused are discussed in [[Well-Known-Registered-and-Dynamic-Ports]]. Load generators and busy proxies are especially prone to this, and it is one reason those systems tune the ephemeral range and connection reuse.

### File Descriptors and Resource Limits

Each socket consumes a file descriptor. A process that accepts many connections without closing them can exhaust its descriptor limit, causing new accepts to fail. This can happen through a bug or through a resource-exhaustion attack. Monitoring open socket counts and setting appropriate limits is part of running a robust service.

## Summary

Sockets are the programming interface to network communication. A TCP server binds and listens, then accepts a new connected socket per client; a UDP server binds and reads datagrams with sender addresses attached. Conversations are identified by a 4-tuple or 5-tuple, and TCP sockets pass through states such as LISTEN, ESTABLISHED, and TIME_WAIT. Binding choices, privileged ports, and resource limits all carry security consequences. Next, [[Well-Known-Registered-and-Dynamic-Ports]] looks at the official port ranges that sockets draw from.

## References

- [Python Documentation: socket — low-level networking interface](https://docs.python.org/3/library/socket.html)
- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793)
- [RFC 768: User Datagram Protocol](https://www.rfc-editor.org/rfc/rfc768)
- [Linux man-pages: socket(7) - Linux socket interface](https://man7.org/linux/man-pages/man7/socket.7.html)
- [The Open Group: accept() - accept a connection on a socket](https://pubs.opengroup.org/onlinepubs/9699919799/functions/accept.html)
