---
title: Physical Layer
aliases:
  - OSI Layer 1
  - Physical Layer of the OSI Model
tags:
  - networking
  - network-models
  - osi
  - layer-1
  - security
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Physical Layer

> [!info]+ Key idea
>
> The physical layer turns the bits it receives from the data link layer into electrical voltages, light pulses, or radio waves, sends them across a medium, and turns them back into bits at the other end. It knows nothing about addresses, packets, or meaning; it only moves symbols from one place to another.

## What the layer actually does

Layer 1 is the only layer that physically touches the network. Its job has four parts:

- Serialization: take the bits handed down by the data link layer and send them one after another, in a defined order and at an agreed rate.
- Signaling: convert each bit or group of bits into a physical quantity that the medium can carry, such as a voltage level or a pulse of light.
- Transmission: put that signal onto copper, fiber, or free space, and manage the details of the interface such as connectors and impedance.
- Reception: detect the incoming signal, recover the timing, and reconstruct the bits for the data link layer above.

Because it deals with raw bits, this layer has no concept of a frame, an address, or an error-correcting code. If a voltage is misread as the wrong bit, the data link layer is responsible for detecting the damaged frame. The physical layer's concern is faithfully reproducing a stream of symbols, not understanding them.

## The signal path

The diagram below follows one stream of data from an application on Host A to the data link layer on Host B. Notice that the same information appears in different forms at each step.

```mermaid
flowchart LR
    A["Data Link hands down bits"] --> B["NIC serializes the bits"]
    B --> C["Encoder maps bits to symbols"]
    C --> D["Transmitter creates a signal"]
    D --> R["Repeater regenerates the signal"]
    R --> E["Medium: copper, fiber, or radio"]
    E --> F["Receiver senses the signal"]
    F --> G["Decoder recovers symbols and timing"]
    G --> H["Data Link receives the bits"]
```

A repeater appears in the middle because weak signals cannot travel forever. A repeater receives a degraded signal, cleans it up, and retransmits a fresh copy. This is different from a switch or a router, which understand frames and packets; a repeater only knows "signal in, stronger signal out." A hub is simply a repeater with several ports. See [[Repeater]] and [[Hub]].

## Encoding and signaling

Encoding (also called line coding when used on a wire) is the rules for representing bits as physical signals. The receiver must be able to tell where one bit ends and the next begins, so good encodings help with timing recovery (extracting the clock from the signal itself).

- Non-return-to-zero (NRZ): a simple scheme where one voltage level means 1 and another means 0. It is easy to generate, but a long run of identical bits produces no transitions, so the receiver can lose track of the clock.
- Manchester encoding: every bit contains a transition in the middle, and the direction of that transition carries the bit value. The exact convention differs between standards, so the important point is the guaranteed transition, which makes clock recovery reliable. Ethernet's original 10 Mbit/s designs used this approach.
- Block codes such as 4B/5B: groups of data bits are mapped to longer code groups chosen to avoid long runs of identical signals and to guarantee enough transitions.
- Multilevel signaling and modulation: instead of two levels, a system may use many distinct signal states. Each state can represent several bits, which raises the data rate without increasing the symbol rate. Wi-Fi and modern Ethernet use sophisticated modulation schemes of this kind.

A related distinction matters here. Baseband signaling sends digital signals directly over the medium, while passband (or modulated) signaling shifts information onto a carrier frequency so it can occupy a band of the spectrum, as radio and cable systems do.

## Baud versus bit rate

These two rates are frequently confused.

Baud is the symbol rate: the number of distinct signal changes, or symbols, transmitted per second. Bit rate is the number of bits transmitted per second. They are equal only when each symbol carries exactly one bit.

If a system has M possible signal states, each symbol carries log2(M) bits, so:

```text
bit rate = baud rate x log2(M)

Example:
  symbol rate        = 1000 symbols per second (1000 baud)
  modulation alphabet = 16 distinct signal states (16-QAM)
  bits per symbol    = log2(16) = 4
  bit rate           = 1000 x 4 = 4000 bit/s = 4 kbit/s

Simple binary signal:
  2 states -> 1 bit per symbol -> baud rate equals bit rate
```

This is why a "9600 baud" modem operating with one bit per symbol delivers 9600 bit/s, while a modern system can transmit billions of bit/s using high-order modulation and multiple parallel channels. Always state which rate you mean.

## Transmission media

The medium is the physical path between transmitter and receiver.

| Medium | How data is carried | Strengths | Limits | Typical use |
|---|---|---|---|---|
| Unshielded twisted pair (UTP) | Voltage differences across twisted copper pairs | Cheap, flexible, easy to install | Sensitive to electromagnetic interference; Ethernet runs are limited to about 100 m | Office LANs |
| Shielded twisted pair (STP) | Twisted pairs with an extra metallic shield | Better resistance to interference | More expensive, thicker, needs correct grounding | Industrial and high-interference areas |
| Coaxial cable | A center conductor surrounded by a shield | Good shielding and bandwidth for its era | Bulky, mostly historical in LANs | Legacy Ethernet, cable television |
| Multimode fiber | Light pulses through a relatively wide glass core | High bandwidth, immune to electrical interference, supports longer runs than copper | Distance limited by light spreading between modes | Campus and data center links |
| Single-mode fiber | Laser light through a very narrow core | Very long distances and very high bandwidth | More expensive transceivers | Internet backbones, long-haul links |
| Wireless (radio) | Modulated electromagnetic waves through the air | Mobility, no cabling | Shared medium, interference, attenuation, easier to intercept | Wi-Fi, cellular, point-to-point links |

Fiber is attractive for security as well as performance: it does not radiate significant electromagnetic energy and is difficult to tap without disturbing the light signal. Copper carries electrical signals that can be measured nearby, and wireless signals are available to anyone within range.

## Devices at the physical layer

- Network interface card (NIC): the hardware that connects a computer to the network. It serializes outgoing bits, creates the electrical or optical signal, and performs the reverse on reception. Every NIC has a MAC address, but the MAC address is used by the data link layer; the NIC itself works with bits and symbols. See [[MAC-Addressing]].
- Repeater: receives a weak or distorted signal and retransmits a clean, amplified, retimed copy. It does not inspect frames and does not reduce the number of collisions, because it forwards everything, including noise.
- Hub: a multiport repeater. A frame arriving on one port is sent out all other ports, so all connected devices share one collision domain and one broadcast domain. Hubs are obsolete; switches replaced them. See [[Switch]].
- Modem and access point: devices that convert between digital data and the signaling used on a particular medium (telephone lines, cable systems, or radio). They sit at the boundary between Layer 1 and Layer 2.

> [!note+] Collision domains and duplex
>
> A hub creates one shared collision domain, so two devices transmitting at the same time corrupt each other's signals, and communication is half duplex. A switch gives each port its own collision domain, allowing full-duplex operation. This is a Layer 2 property with Layer 1 consequences. See [[Full-Duplex-Half-Duplex-and-Simplex]].

## Security at the physical layer

Physical security is the foundation of every other control. If an attacker can reach the medium, upper-layer protections may be bypassed or observed.

- Cable tapping: an attacker can listen to copper traffic by clipping onto a pair or using inductive pickup, and can tap fiber by bending it so some light escapes. Fiber taps often cause a measurable drop in received power, which can be monitored. Many taps require physical access, so controlled cabling routes, locked closets, and tamper detection matter.
- Interference and jamming: electrical noise can corrupt copper signals, and a transmitter can overwhelm a wireless channel. Wireless jamming is a denial-of-service technique; defenses include spread-spectrum techniques, direction finding, and wireless intrusion detection. Jamming and tapping against systems you do not own are illegal.
- Compromising emanations (often called TEMPEST after a historical government program name): electronic equipment can leak faint electromagnetic or acoustic signals that reveal what it is processing. Protecting against this uses shielding, filtered power, careful grounding, physical separation, and certified equipment in high-risk environments. For most organizations this is a specialized concern, not a routine control, but it explains why some facilities use shielded cabling or Faraday enclosures.
- Physical access and device attack: unplugging a cable, replacing a patch lead, installing a rogue device, or stealing a router are all Layer 1 attacks. Protect them with locked racks, cable locks, port seals, inventory checks, and surveillance.
- Environmental threats: heat, water, power loss, and accidental damage are physical layer availability problems. Redundant power, cooling, and diverse physical paths are the corresponding controls.

> [!warning]+ Authorized environments only
>
> Any experiment involving signal interception, jamming, or hardware modification belongs in a lab you own or a test range where you have written permission. Observing your own traffic in Wireshark on your own network is safe; targeting a neighbor's Wi-Fi or a shared cable is not. See [[Identifying-Suspicious-Network-Traffic]] for lab-based observation.

## Common misconceptions

- The physical layer does not "send packets." It sends symbols; frames and packets are constructs of higher layers.
- A faster cable does not automatically mean a faster connection. The slowest link and the end hosts set the real speed. See [[Bandwidth-Throughput-Latency-and-Jitter]].
- "Layer 1 problem" does not only mean a cut cable. Wrong cabling category, excessive length, bad connectors, and electromagnetic interference all produce physical layer faults that appear as frame errors or a link that never comes up.

## References

- [ITU-T Recommendation X.200 (07/1994): OSI Basic Reference Model](https://www.itu.int/rec/T-REC-X.200/en), definition of the physical layer as Layer 1
- [IEEE 802.3 Ethernet Working Group](https://www.ieee802.org/3/), official source for Ethernet physical layer standards
- [RFC 1122: Requirements for Internet Hosts — Communication Layers](https://www.rfc-editor.org/rfc/rfc1122), Section 2 on the link layer and its interface to the physical network
- [Cisco Learning Network: OSI Model Reference Chart](https://learningnetwork.cisco.com/s/article/osi-model-reference-chart)
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/), for observing the effects of physical layer errors in captures
