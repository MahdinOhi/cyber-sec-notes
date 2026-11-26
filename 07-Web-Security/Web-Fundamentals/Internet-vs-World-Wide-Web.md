---
title: Internet vs World Wide Web
aliases:
  - Internet versus Web
  - Internet and Web
tags:
  - web-security
  - web-fundamentals
  - architecture
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Internet vs World Wide Web

> [!info]+ Key idea
>
> The Internet is a global network of networks that moves data packets between machines. The World Wide Web is one service that runs on top of that network, using web browsers, web servers, and the Hypertext Transfer Protocol (HTTP) to share linked documents. The Internet is the road system; the Web is one kind of traffic on it.

## Introduction and Basic Definitions

Many people use the words Internet and Web as if they mean the same thing. They do not. Understanding the difference is the first step in web security, because each layer has its own protocols, its own trust boundaries, and its own attacks.

The Internet is a worldwide system of interconnected computer networks. It uses a common set of rules called the Internet Protocol Suite, often called TCP/IP after its two main protocols: the Transmission Control Protocol (TCP) and the Internet Protocol (IP). The Internet's job is to move data from one machine to another, no matter where those machines are or what operating system they run. It does this by breaking data into small units called packets and routing each packet across many independent networks.

The World Wide Web, usually just called the Web, is a system of linked documents that are accessed over the Internet. A document on the Web is called a web page. Web pages are written in a markup language such as the HyperText Markup Language (HTML). They are connected by hyperlinks, which let a reader jump from one page to another. The Web uses HTTP as its main request and response protocol. A program called a web browser requests pages, and a program called a web server sends them.

> [!note]+ A simple way to remember it
>
> The Internet is the physical and logical network. The Web is an application that uses that network. Email, file transfer, voice calls, and online games also use the Internet but are not the Web.

## A Short History and Why the Distinction Matters

The Internet began as a research project in the United States in the late 1960s. Its early name was ARPANET, short for Advanced Research Projects Agency Network. The goal was to let researchers share computing resources across distant locations. The key idea was packet switching, a method where data is split into packets that travel independently and are reassembled at the destination. This made the network resilient, because packets could take different routes if one path failed.

The Web was invented much later, in 1989, by Tim Berners-Lee at the European Organization for Nuclear Research, known by its French name CERN. He wanted a simple way for scientists to share information. He combined hypertext, which is text with links, with the Internet. He created HTML, HTTP, and the first web browser and web server. The Web was released to the public in the early 1990s and grew rapidly.

This history matters for security. The Internet was built for connectivity, not for trust. Its core protocols assume that the machines on the network will cooperate. The Web was built for sharing documents, not for running complex applications. Many web security problems exist because we now use these systems for banking, shopping, and identity, tasks they were never designed to protect. When you study an attack such as cross-site scripting (XSS) or request smuggling, you are seeing an application-layer problem that rides on a network that trusts its own plumbing.

## How the Internet and Web Fit Together

It helps to picture the relationship as layers. Each layer uses the one below it and provides a service to the one above it. This idea is called layering, and it is central to networking.

```mermaid
flowchart TD
    U["User at a browser"] --> A["Web application layer: HTTP HTML CSS JavaScript"]
    A --> T["Transport layer: TCP or UDP"]
    T --> N["Network layer: IP and routing"]
    N --> L["Link layer: Ethernet or Wi-Fi"]
    L --> P["Physical layer: cables radio and fiber"]
    A --> S["Web server and application logic"]
    S --> D["Database and file storage"]
```

The diagram shows a request moving down from the user to the physical network and then, conceptually, reaching the server side where the web server and application logic produce a response. The application layer is where the Web lives. The transport and network layers belong to the Internet. The lower two layers are the hardware and local network that carry the signals.

Here is what each layer contributes:

- The physical layer carries raw bits over a cable, a fiber optic line, or a radio wave. It deals with voltages and frequencies, not meaning.
- The link layer moves frames between devices on the same local network. Ethernet and Wi-Fi are link-layer technologies. A media access control (MAC) address identifies a device on this layer.
- The network layer moves packets across multiple networks. The Internet Protocol (IP) is the main protocol here. An IP address identifies a machine on the Internet. Routers are devices that forward packets toward their destination.
- The transport layer provides end-to-end communication between two applications. TCP gives reliable, ordered delivery. The User Datagram Protocol (UDP) gives faster but unreliable delivery.
- The application layer is where specific services live. HTTP powers the Web. Other application-layer protocols include the Domain Name System (DNS) for name lookups, the Simple Mail Transfer Protocol (SMTP) for email, and the File Transfer Protocol (FTP).

## The Protocol Stack in Detail

To understand where security controls belong, you need to know which protocol owns which job. The table below compares the layers and names the data unit each one handles.

| Layer | Main protocols | Unit of data | Addressing | Security controls at this layer |
|---|---|---|---|---|
| Application | HTTP, DNS, SMTP | Message or document | URLs, hostnames | Input validation, authentication, output encoding, TLS at the session boundary |
| Transport | TCP, UDP | Segment or datagram | Port numbers | Firewalls, TCP guards, TLS records |
| Network | IP, ICMP | Packet | IP addresses | IP filters, network segmentation, IP Security (IPsec) |
| Link | Ethernet, Wi-Fi | Frame | MAC addresses | Wi-Fi Protected Access (WPA), switch port security |
| Physical | Electrical and optical signaling | Bits | None | Physical access control |

A URL, or Uniform Resource Locator, is the address of a resource on the Web. For example, `https://example.com:443/path` names a scheme (https), a host (example.com), a port (443), and a path (/path). The scheme tells the browser which protocol to use. The default port for HTTP is 80 and the default port for HTTPS, which is HTTP over Transport Layer Security (TLS), is 443.

Notice that TLS sits between the application and transport layers. It encrypts the HTTP messages so that a party reading the network cannot see or change them. TLS is a core topic in the HTTPS and TLS group of notes, and you will study it in [[TCP-and-TLS-Connection]] and [[HTTP-versus-HTTPS]].

## Security Analysis Across the Boundary

Because the Internet and the Web are different layers, attacks target different layers. A defender must know which layer an attack uses before choosing a control.

Threats at the network layer include IP spoofing, where an attacker forges a source address, and distributed denial of service (DDoS), where many machines flood a target with traffic. Defenses include packet filtering, rate limiting, and scrubbing services.

Threats at the transport layer include session hijacking through TCP sequence prediction and connection reset attacks. TLS reduces these risks by authenticating the server and encrypting the session. However, TLS does not hide the destination IP address or the timing of traffic.

Threats at the application layer are the focus of this vault. They include injection, XSS, cross-site request forgery (CSRF), and broken access control. The root cause is usually that the application trusts data crossing a boundary. For example, a web form value comes from a browser the server does not control. If the server places that value into a Structured Query Language (SQL) query without separation, an attacker can change the meaning of the query. That is SQL injection.

> [!warning]+ Do not blame the network for application bugs
>
> An encrypted HTTPS connection protects data in transit. It does not make the data safe once it reaches the server. If the server trusts a malicious parameter, the application can still be exploited. Encryption and input validation solve different problems.

The trust boundary is the point where data moves from a component you do not control into a component you do control. On the Web, every request crosses several trust boundaries: browser to network, network to proxy, proxy to server, server to application code, and application code to database. Later notes such as [[Browser-Request-Journey]] and [[Multi-Tier-Trust-Boundaries]] trace these crossings in detail.

## Practical Examples: Observing the Layers

The following examples use only a local lab host. They show how to observe the difference between a name, an address, a connection, and a web resource. Run them inside a lab virtual machine (VM) or container. Never scan or probe systems you do not own.

### Example 1: Resolving a name with curl

This command asks the Domain Name System to resolve a public hostname and then shows which address curl would connect to. It does not transfer any web page.

```bash
curl -v --resolve example.com:443:93.184.215.14 https://example.com/ -o /dev/null
```

Purpose: the `--resolve` flag maps a hostname and port to a fixed IP address, bypassing DNS for this one request. The `-v` flag prints verbose detail about the connection. The `-o /dev/null` flag discards the downloaded body so only the connection detail is shown. The IP address shown is an illustrative example value, not a guaranteed live address.

Prerequisites: curl version 7.0 or later. Install it with your package manager, for example `sudo apt install curl` on Debian-based systems.

Expected output is illustrative, not captured. You will see lines that mention "Trying 93.184.215.14:443", a "Connected to example.com" line, and a "TLSv1.3" line if the lab host supports modern TLS.

Security implications: the `--resolve` flag can hide DNS tampering in normal use, so it is only a lab tool. Attackers use similar tricks to pin connections to attacker-controlled addresses.

Common errors: if the port does not match the scheme, curl refuses to connect. Use port 443 with https and port 80 with http.

Verification: add `--write-out '%{remote_ip}\n'` to print the exact address that was used.

### Example 2: Fetching a page with Python requests

This script performs a plain HTTP GET against a local service and prints the status code and response length. It uses the trusted `requests` library rather than writing a socket by hand.

```python
import requests

url = "http://127.0.0.1:8000/"
response = requests.get(url, timeout=5)

print("Status:", response.status_code)
print("Length:", len(response.content))
print("Server header:", response.headers.get("Server"))
```

Purpose: `requests.get` sends an HTTP GET request. The `timeout` value prevents the script from waiting forever, which is important in automation. `response.status_code` is the three-digit result such as 200. `response.headers` is a dictionary of response headers.

Prerequisites: Python 3.11 or later and the requests package, installed with `python -m pip install requests`. A local web service must be listening on port 8000.

Expected output is illustrative: `Status: 200`, `Length: 1234`, and a server name. Your values will differ.

Security implications: printing the `Server` header can reveal software versions, a practice attackers use during reconnaissance. In production, remove or genericize version banners.

Common errors: a `ConnectionError` means no service is listening. A `ReadTimeout` means the service did not answer within five seconds.

Verification: run `curl -i http://127.0.0.1:8000/` and compare the status line and headers with the script output.

## Advanced Topics and Trade-offs

At scale, the simple browser-to-server picture becomes a chain of intermediaries. A content delivery network (CDN) caches content near users. A reverse proxy terminates TLS and forwards requests to application servers. A load balancer spreads traffic across many servers. Each intermediary can read or modify HTTP messages unless TLS is ended and restarted at that point. This is why TLS termination points are security-sensitive; see [[Reverse-Proxies]] and [[Content-Delivery-Networks]].

Another advanced topic is the separation of the Web from the Internet in restricted environments. An intranet is a private network that uses web technologies but is not reachable from the public Internet. A dark net is an overlay network that uses special software and is not indexed by ordinary browsers. Both still use the same layered model, which shows that the Web is a service, not a physical network.

Researchers also study protocol ossification, the difficulty of changing core Internet protocols once many devices depend on them. HTTP/2 and HTTP/3 had to be designed to work through existing middleboxes such as proxies and firewalls. This constraint shapes modern protocol design and is discussed in [[HTTP-2]] and [[HTTP-3]].

> [!important]+ Key trade-off
>
> Layering gives flexibility and reuse, but it also hides information. A web application cannot easily know whether a request passed through a proxy or a CDN unless headers such as `Via` and `Forwarded` are present. Attackers exploit this lack of visibility.

## Common Misconceptions

- Misconception: the Internet is the Web. Correction: the Web is one application that runs on the Internet.
- Misconception: HTTPS means a site is safe. Correction: HTTPS only protects the transport. The application can still be vulnerable.
- Misconception: an IP address identifies one person. Correction: it identifies a network interface, often shared through network address translation (NAT).
- Misconception: DNS is part of the Web. Correction: DNS is a separate application-layer service that the Web depends on. See [[DNS-Resolution]].

## Worked Scenario: Following One Request Down the Layers

Imagine a student on a lab network opening `http://192.168.1.10:8000/notes.html`. The browser constructs an HTTP GET request for the path `/notes.html`. That request is the application-layer message. The browser hands it to the operating system, which uses TCP to open a connection to port 8000 on the destination address. TCP breaks the message into segments, adds sequence numbers, and asks the network layer to deliver them. IP adds source and destination addresses and hands each packet to the link layer. The link layer wraps the packet in an Ethernet frame addressed to the next router, and the physical layer sends the bits as electrical signals over a cable.

At each router, only the lower two layers are inspected. The router reads the destination IP address and forwards the packet. It does not care that the payload is HTTP. When the packet arrives at the lab server, the layers unwrap in reverse. Ethernet is removed, IP is removed, TCP reassembles the byte stream, and the web server reads a complete GET request. The server then reverses the process to return the HTML file.

Now change one detail. If the URL uses `https`, a TLS layer appears between HTTP and TCP. The application message is encrypted before TCP segments it. The router still sees the same IP addresses, but it can no longer read the request line. This single change shows why the layering model matters for security. A network defender sees addresses and timing, while the application sees method, path, and headers. Each layer answers a different question, and a control placed at the wrong layer solves the wrong problem.

## Summary

The Internet is the global packet network built on TCP/IP. The Web is a service on that network built on HTTP, HTML, and browsers. Layering separates concerns but also creates many trust boundaries. Security work requires knowing which layer an attack uses and which control belongs there. The rest of this chapter follows a request from a browser through DNS, TCP, TLS, proxies, servers, and back, then examines HTTP in depth.

## References

- [Internet Protocol Suite](https://www.rfc-editor.org/rfc/rfc1122) — R. Braden, Editor, RFC 1122 — Internet Engineering Task Force (IETF). Accessed 2026-11-26.
- [The World Wide Web: A Proposal](https://info.cern.ch/hypertext/WWW/TheProject.html) — Tim Berners-Lee, CERN. Accessed 2026-11-26.
- [Hypertext Transfer Protocol — HTTP/1.1](https://www.rfc-editor.org/rfc/rfc9112) — R. Fielding et al., RFC 9112 — RFC Editor. Accessed 2026-11-26.
- [Domain Names — Concepts and Facilities](https://www.rfc-editor.org/rfc/rfc1034) — P. Mockapetris, RFC 1034 — RFC Editor. Accessed 2026-11-26.
- [MDN Web Docs: How the Web works](https://developer.mozilla.org/en-US/docs/Learn_web_development/Howto/Web_mechanics/How_does_the_Internet_work) — Mozilla. Accessed 2026-11-26.
- [Computer Networks](https://www.pearson.com/en-us/subject-catalog/p/computer-networks/P200000003338) — Andrew S. Tanenbaum and David J. Wetherall, Pearson, 6th edition. Accessed 2026-11-26.
- [OSI Model Reference](https://www.iso.org/standard/20269.html) — International Organization for Standardization, ISO/IEC 7498-1. Accessed 2026-11-26.
