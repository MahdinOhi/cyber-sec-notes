---
title: Analyzing DHCP
aliases:
  - DHCP Lab
  - DORA Exchange in Wireshark
  - Observing DHCP in Wireshark
tags:
  - networking
  - wireshark
  - lab
  - dhcp
  - udp
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Analyzing DHCP

> [!info]+ Key idea
>
> DHCP gives a device its IP address, subnet mask, gateway, and DNS servers through four messages called DORA: Discover, Offer, Request, Acknowledge. Capturing a renewal lets you read every one of those values in the DHCP options.

## Objective

By the end of this lab you will capture a DHCP exchange, identify the four DORA messages, and explain how option fields deliver the address configuration to a client.

## Prerequisites

Read these theory notes first:

- [[DHCP]] — the full protocol explanation, including the DORA exchange and options.
- [[DHCP-Services]] — how DHCP is deployed as a service.
- [[Static-and-Dynamic-IP-Addressing]] — why automatic addressing is useful.
- [[UDP]] — DHCP uses UDP ports 67 and 68.
- [[Default-Gateway]] — one of the settings DHCP supplies.

You should also be able to start a capture from [[Capturing-Network-Traffic]].

## Lab Environment

Use a personal VM on a network where you control the DHCP service, or your own home network where you are comfortable renewing your own address. The lab only releases and renews your own lease.

> [!warning]+ Authorized use only
>
> Capture only on networks you own or administer. Releasing and renewing an address on a corporate or shared network can interrupt your connection and may be against policy, so do not do this there. Never run a DHCP server on a network you do not control.

## Step-by-Step Procedure

1. Check your current address so you can compare it later. On Windows run `ipconfig /all`. On Linux run `ip addr show` and `ip route`.
2. In Wireshark, open Capture → Options, set the capture filter to `port 67 or port 68`, and click Start.
3. Release your lease. On Windows run `ipconfig /release` in Command Prompt. On Linux run `sudo dhclient -r` (the exact command varies by distribution). This is a lab-only action on your own machine.
4. Renew the lease. On Windows run `ipconfig /renew`. On Linux run `sudo dhclient`.
5. Wait a few seconds, then stop the capture.
6. Type `dhcp` in the display filter bar and press Enter.
7. Find the four main messages in order: Discover, Offer, Request, and Acknowledge. Note their Info column text.
8. Select the Offer. In the packet details pane expand "Dynamic Host Configuration Protocol" and then "Options".
9. Locate Option 53 (DHCP Message Type) and confirm it says `Offer (2)`.
10. Read Option 1 (Subnet Mask), Option 3 (Router), Option 6 (Domain Name Server), Option 51 (IP Address Lease Time), and Option 54 (Server Identifier).
11. Compare the "Your (client) IP address" field in the DHCP header with the address your machine actually received in step 1 or step 4.
12. Save the capture as `dhcp-lab.pcapng`.

The four-message exchange is shown below.

```mermaid
sequenceDiagram
    participant C as Client (your machine)
    participant S as DHCP server (192.168.1.1)
    C->>S: DHCP Discover, broadcast 255.255.255.255:67<br/>src 0.0.0.0:68
    S->>C: DHCP Offer, offers 192.168.1.50<br/>includes mask, router, DNS, lease time
    C->>S: DHCP Request, broadcast<br/>I accept 192.168.1.50
    S->>C: DHCP ACK, confirms the lease<br/>client now configures the interface
```

The broadcast destination on the first and third messages is needed because the client does not yet have a usable IP address.

## Commands and Filters

Lab-only commands on your own machine:

```bash
# Windows Command Prompt
ipconfig /release          # give up the current DHCP lease
ipconfig /renew            # request a new lease
ipconfig /all              # show the resulting configuration

# Linux (dhclient based systems)
sudo dhclient -r           # release the lease
sudo dhclient              # request a new lease
ip addr show               # show the resulting address
```

These commands change only your own interface. Do not run them on a machine that provides a critical service without planning a maintenance window.

Capture filters in BPF syntax:

```text
port 67 or port 68                    # record DHCP traffic in both directions
udp port 67 or udp port 68            # same, restricted to UDP
udp and port 68                       # record traffic to the client port
broadcast                             # record all broadcast frames, including Discover
```

Display filters in Wireshark syntax:

```text
dhcp                                  # show all DHCP packets
dhcp.option.dhcp == 1                 # show Discover messages
dhcp.option.dhcp == 2                 # show Offer messages
dhcp.option.dhcp == 3                 # show Request messages
dhcp.option.dhcp == 5                 # show ACK messages
dhcp.option.domain_name_server        # show packets carrying the DNS server option
```

Option 53 is the DHCP message type, and its numeric values are 1 Discover, 2 Offer, 3 Request, 4 Decline, 5 ACK, and 6 NAK. In some older Wireshark releases the same field is named `bootp.option.dhcp`, so check the field name in the details pane if a filter returns no rows.

## Expected Observations

The packet list, filtered on `dhcp`, typically shows:

| No. | Time | Source | Destination | Protocol | Info |
|---|---|---|---|---|---|
| 1 | 0.000000 | 0.0.0.0 | 255.255.255.255 | DHCP | DHCP Discover - Transaction ID 0x3f2a1c |
| 2 | 0.004210 | 192.168.1.1 | 255.255.255.255 | DHCP | DHCP Offer - Transaction ID 0x3f2a1c |
| 3 | 0.004890 | 0.0.0.0 | 255.255.255.255 | DHCP | DHCP Request - Transaction ID 0x3f2a1c |
| 4 | 0.010022 | 192.168.1.1 | 255.255.255.255 | DHCP | DHCP ACK - Transaction ID 0x3f2a1c |

All four frames share the same transaction ID, which links them into one exchange. In the UDP header the source port is 68 and the destination is 67 for client-to-server messages, reversed for server-to-client messages.

In the Offer and ACK details, the DHCP header shows "Your (client) IP address" such as `192.168.1.50`. The options section shows these common entries:

| Option | Name | Example value |
|---|---|---|
| 1 | Subnet Mask | `255.255.255.0` |
| 3 | Router | `192.168.1.1` |
| 6 | Domain Name Server | `8.8.8.8` |
| 51 | IP Address Lease Time | `3600` seconds |
| 53 | DHCP Message Type | Offer or ACK |
| 54 | Server Identifier | `192.168.1.1` |

If your capture shows more than four messages, you may be seeing a renewal rather than a full release and renew, or a second DHCP server responding. A duplicate Offer from another server can indicate an unauthorized DHCP server on the network, which is a common defensive finding.

## Explanation of Results

The four frames are the DORA process described in [[DHCP]]. A client with no address sends a Discover from `0.0.0.0` because it cannot yet claim a source address. Since it does not know the server's address either, it uses the limited broadcast address `255.255.255.255` and UDP port 67. The server replies with an Offer containing a proposed address and a set of options. The client then broadcasts a Request saying which offer it accepts, which also tells any other servers that offered an address that they can reclaim it. The server finishes with an ACK, and only then does the client configure the interface.

The options are the real payload of DHCP. Option 53 identifies the message type, options 1, 3, and 6 supply the subnet mask, default gateway, and DNS servers, and option 51 sets how long the lease is valid. [[Static-and-Dynamic-IP-Addressing]] explains why leasing addresses is useful: devices can join and leave without manual configuration, and addresses are reused when leases expire.

DHCP is carried in UDP because it is a small request and reply exchange, and because the client cannot establish a TCP connection before it has an IP address. [[UDP]] explains the connectionless behaviour that makes this possible.

> [!note]+ Lease time matters
>
> A short lease means addresses are reclaimed quickly but clients renew often. A long lease reduces traffic but holds addresses longer. Wireshark shows the negotiated value in option 51, which is useful when troubleshooting why a device keeps losing its address.

## Learning Outcomes

- [ ] Captured a full DHCP exchange using a BPF capture filter.
- [ ] Identified Discover, Offer, Request, and ACK by option 53.
- [ ] Read the assigned address, mask, gateway, DNS server, and lease time from options.
- [ ] Explained why the client starts at `0.0.0.0` and uses broadcast addresses.
- [ ] Recognised the transaction ID that links the four messages.

## References

- [RFC 2131: Dynamic Host Configuration Protocol](https://www.rfc-editor.org/rfc/rfc2131) — the DHCP specification and DORA state machine.
- [RFC 2132: DHCP Options and BOOTP Vendor Extensions](https://www.rfc-editor.org/rfc/rfc2132) — the numbered options used in this lab.
- [Wireshark Wiki: DHCP](https://wiki.wireshark.org/DHCP) — display filters and example captures.
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — capture filters and protocol inspection.
- [RFC 1122: Requirements for Internet Hosts](https://www.rfc-editor.org/rfc/rfc1122) — host configuration requirements.
