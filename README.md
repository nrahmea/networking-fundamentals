# Networking Fundamentals

A personal learning repository documenting my progress in computer networking, IT infrastructure and system administration.

The repository combines concise explanations, command references, diagrams and practical Cisco Packet Tracer exercises. Its purpose is to build understanding that can be applied beyond any single course.

## About This Repository

This repository is my general networking knowledge base. It covers the fundamentals behind local networks, IP addressing, network services, switching, routing, wireless networking, security and troubleshooting.

It can be used alongside Cisco Networking Academy courses. Course-specific notes for **Networking Devices and Initial Configuration** are maintained separately in that dedicated repository so that general reference material and individual course notes do not become duplicated.

## Notes

### Core networking

| Topic | File |
|---|---|
| OSI and TCP/IP models | [osi-tcp-ip-model.md](notes/osi-tcp-ip-model.md) |
| Ethernet and switching | [ethernet-switching.md](notes/ethernet-switching.md) |
| ARP and MAC addresses | [arp-mac-addresses.md](notes/arp-mac-addresses.md) |
| IPv4 addressing and subnetting | [ipv4-subnetting.md](notes/ipv4-subnetting.md) |
| IPv6 addressing | [ipv6-addressing.md](notes/ipv6-addressing.md) |
| Routing fundamentals | [routing.md](notes/routing.md) |
| VLAN fundamentals | [vlan-basics.md](notes/vlan-basics.md) |

### Network services and transport

| Topic | File |
|---|---|
| DNS and DHCP | [dns-dhcp.md](notes/dns-dhcp.md) |
| TCP, UDP and common ports | [tcp-udp-ports.md](notes/tcp-udp-ports.md) |

### Network design, access and operations

| Topic | File |
|---|---|
| Network topologies | [network-topologies.md](notes/network-topologies.md) |
| Wireless networking | [wireless-networking.md](notes/wireless-networking.md) |
| Network security | [network-security.md](notes/network-security.md) |
| Network troubleshooting | [network-troubleshooting.md](notes/network-troubleshooting.md) |

## Practical Labs

The lab guides are intended to be performed in Cisco Packet Tracer or an appropriate test environment. Each guide includes an objective, topology or setup, steps, expected checks and a place to record observations.

### Cisco Packet Tracer

| Lab | Guide |
|---|---|
| Build a basic LAN | [basic-lan.md](labs/packet-tracer/basic-lan.md) |
| Static IPv4 configuration and default gateways | [static-ip-configuration.md](labs/packet-tracer/static-ip-configuration.md) |
| Configure DHCP for an IPv4 LAN | [dhcp-configuration.md](labs/packet-tracer/dhcp-configuration.md) |

### Troubleshooting practice

| Lab | Guide |
|---|---|
| Test connectivity with ping | [ping-tests.md](labs/troubleshooting/ping-tests.md) |
| Configure and troubleshoot DNS | [dns-troubleshooting.md](labs/troubleshooting/dns-troubleshooting.md) |

**Lab status:** These are practice guides, not claims that the exercises have already been completed. Record results in each lab file after performing the exercise.

## Command References

- [Windows networking commands](commands/windows-networking.md)
- [Linux networking commands](commands/linux-networking.md)

## Diagrams

- [Network communication flow, routing and switch learning](diagrams/network-communication-flow.md)

## Suggested Learning Order

A suggested path through the material:

1. Learn the OSI and TCP/IP models.
2. Understand Ethernet, MAC addresses, ARP and switching.
3. Learn IPv4, subnetting and IPv6.
4. Understand default gateways, routing and VLANs.
5. Study DNS, DHCP, TCP, UDP and common ports.
6. Explore network topologies and wireless networking.
7. Learn security fundamentals and troubleshooting.
8. Perform the practical labs and document the results.

The order can be adapted to match the Cisco course currently being studied.

## Repository Structure

\`\`\`text
networking-fundamentals/
├── README.md
├── LICENSE
├── notes/
│   ├── osi-tcp-ip-model.md
│   ├── ethernet-switching.md
│   ├── arp-mac-addresses.md
│   ├── ipv4-subnetting.md
│   ├── ipv6-addressing.md
│   ├── routing.md
│   ├── vlan-basics.md
│   ├── dns-dhcp.md
│   ├── tcp-udp-ports.md
│   ├── network-topologies.md
│   ├── wireless-networking.md
│   ├── network-security.md
│   └── network-troubleshooting.md
├── labs/
│   ├── packet-tracer/
│   │   ├── basic-lan.md
│   │   ├── static-ip-configuration.md
│   │   └── dhcp-configuration.md
│   └── troubleshooting/
│       ├── ping-tests.md
│       └── dns-troubleshooting.md
├── commands/
│   ├── windows-networking.md
│   └── linux-networking.md
└── diagrams/
    └── network-communication-flow.md
\`\`\`

## Goals

- Develop a strong foundation in computer networking.
- Understand how devices communicate across local and remote networks.
- Gain practical experience with Cisco Packet Tracer and networking tools.
- Build confidence with Windows and Linux network troubleshooting.
- Prepare for further learning in Linux, servers, virtualization and cloud computing.
- Keep a clear record of concepts learned and practical work completed.

---

*Learning • Practising • Documenting*
