# Ethernet and Switching

## 1. What is Ethernet?

Ethernet is a family of wired networking technologies commonly used in local area networks (LANs). It defines frame formats and how devices communicate over Ethernet links.

Ethernet is standardized mainly by the IEEE 802.3 family of standards.

## 2. Ethernet frames

An Ethernet frame carries data across a local Ethernet link. Important fields include:

| Field | Purpose |
|---|---|
| Destination MAC | Identifies the intended link-layer recipient |
| Source MAC | Identifies the sending interface |
| Type / Length | Identifies the encapsulated protocol or payload length, depending on the frame format |
| Payload | Carries data from a higher-layer protocol |
| FCS | Frame Check Sequence used for error detection |

A typical Ethernet header contains destination and source MAC addresses. The FCS helps a receiver detect frame corruption; it does not correct the error.

## 3. MAC addresses

A conventional Ethernet MAC address is 48 bits and is commonly written as six hexadecimal pairs, for example \`00:1A:2B:3C:4D:5E\`.

A MAC address identifies a network interface on a local link. It is not the same as an IP address, which provides logical addressing for communication across networks.

## 4. What does a Layer 2 switch do?

A Layer 2 Ethernet switch forwards frames within a LAN or VLAN. It learns which MAC addresses are reachable through which switch ports.

### MAC address learning

1. A frame arrives on a switch port.
2. The switch reads the source MAC address.
3. It records the source MAC address and incoming port in its MAC address table, associated with the relevant VLAN.
4. It checks the destination MAC address to decide where to forward the frame.

### Frame forwarding

- **Known unicast:** If the destination MAC is in the table, the switch forwards the frame through the associated port.
- **Unknown unicast:** If the destination is not in the table, the switch floods the frame out eligible ports in the same VLAN, except the incoming port.
- **Broadcast:** A broadcast frame is flooded within the same VLAN, except the incoming port.
- **Same incoming and outgoing port:** A switch does not normally send the frame back out the port on which it arrived.

A switch's MAC table entries can age out after a period without being refreshed.

## 5. Switches and collision domains

Each switch port creates a separate collision domain. With modern full-duplex Ethernet, collisions do not occur on the link in the traditional half-duplex sense.

A VLAN is a separate Layer 2 broadcast domain. A switch can support multiple VLANs.

## 6. Ethernet speed examples

| Standard | Common name | Nominal data rate |
|---|---|---:|
| 10BASE-T | Ethernet | 10 Mbps |
| 100BASE-TX | Fast Ethernet | 100 Mbps |
| 1000BASE-T | Gigabit Ethernet | 1 Gbps |
| 10GBASE-T | 10 Gigabit Ethernet | 10 Gbps |

Actual throughput is affected by protocol overhead, equipment, link quality and network conditions.

## 7. Key takeaways

- Ethernet is widely used for wired LAN communication.
- Ethernet frames contain source and destination MAC addresses.
- Switches learn source MAC addresses and incoming ports.
- Known unicast frames are forwarded to the learned port.
- Unknown unicast and broadcast frames are flooded within the VLAN, excluding the incoming port.
- Routers are used to forward traffic between IP networks or VLANs.