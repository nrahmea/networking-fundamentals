# OSI and TCP/IP Models

## 1. Why do we use network models?

Network models divide communication into layers. Each layer has defined responsibilities and interacts with the layers above and below it.

This makes networking easier to design, explain, troubleshoot and standardize. Different vendors can build compatible equipment when they follow common standards.

## 2. The OSI model

The OSI (Open Systems Interconnection) model has seven layers.

| Layer | Name | Main responsibility | Examples |
|---:|---|---|---|
| 7 | Application | Network services used by applications | HTTP, DNS, SMTP |
| 6 | Presentation | Data format, encoding, compression and encryption concepts | UTF-8, TLS-related presentation functions |
| 5 | Session | Establishing, managing and ending communication sessions | Session management |
| 4 | Transport | Application-to-application delivery, ports and transport behavior | TCP, UDP |
| 3 | Network | Logical addressing and routing between networks | IPv4, IPv6, routers |
| 2 | Data Link | Local-link framing and hardware addressing | Ethernet, MAC addresses, switches |
| 1 | Physical | Sending bits over a physical medium | Copper, fiber, radio signals |

The OSI model is a reference model. Real protocols do not always fit neatly into one layer.

## 3. The TCP/IP model

The TCP/IP model is commonly shown with four layers.

| TCP/IP layer | Responsibilities | Examples |
|---|---|---|
| Application | Application protocols and data representation | HTTP, DNS, DHCP, SSH |
| Transport | Communication between applications | TCP, UDP |
| Internet | IP addressing and routing | IPv4, IPv6, ICMP |
| Network Access / Link | Local delivery over the network medium | Ethernet, Wi-Fi |

Some learning materials use a five-layer model by separating the physical layer from the link layer. Both presentations are useful when their conventions are stated.

## 4. OSI and TCP/IP comparison

| OSI | TCP/IP |
|---|---|
| Application, Presentation, Session | Application |
| Transport | Transport |
| Network | Internet |
| Data Link, Physical | Network Access / Link |

The models describe similar networking functions using different layer groupings.

## 5. Encapsulation

When data is sent, each layer adds information needed by the corresponding layer at the receiver. This process is called encapsulation.

A simplified example:

1. An application creates data, such as an HTTP request.
2. The transport layer adds a TCP or UDP header, creating a segment or datagram.
3. The internet/network layer adds an IP header, creating a packet.
4. The link layer adds a frame header and trailer, creating a frame.
5. The physical medium carries the bits.

At the destination, the headers are processed in reverse order. This is decapsulation.

Terminology varies by protocol. For example, TCP data is commonly called a segment, UDP data a datagram, and IP data a packet.

## 6. Addressing at different layers

- Layer 2 uses link-layer addresses such as Ethernet MAC addresses for delivery on a local link.
- Layer 3 uses IP addresses to identify source and destination interfaces across networks.
- Layer 4 uses port numbers to identify communicating application endpoints.

An IP packet can travel through multiple routers. At each routed link, the frame used to carry the packet is appropriate for that link; the packet's source and destination IP addresses generally remain the same end-to-end, aside from mechanisms such as NAT.

## 7. Key takeaways

- The OSI model has seven layers; the common TCP/IP model has four.
- Models help explain responsibilities and troubleshoot network problems.
- Encapsulation adds protocol information as data moves down the stack.
- MAC addresses, IP addresses and port numbers serve different purposes.
- A router primarily forwards packets at Layer 3; a Layer 2 switch forwards frames within a LAN or VLAN.