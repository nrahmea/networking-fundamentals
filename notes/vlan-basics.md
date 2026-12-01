# VLAN Fundamentals

## 1. What is a VLAN?

A VLAN (Virtual Local Area Network) logically separates a switched network into multiple Layer 2 broadcast domains.

Devices in different VLANs are separated at Layer 2, even if they connect to the same physical switch. This can improve network organization and help limit broadcast traffic.

## 2. Why use VLANs?

VLANs can be used to:

- Separate departments or device groups.
- Separate guest, staff and management traffic.
- Reduce the size of individual broadcast domains.
- Apply different network policies to different groups.

VLANs are a segmentation tool, not a complete security solution. Appropriate routing, access controls and firewall policies may still be required.

## 3. Access ports

An access port normally carries traffic for one VLAN. End devices such as desktop computers and printers are commonly connected to access ports.

The switch associates untagged traffic arriving on that port with its configured access VLAN.

## 4. Trunk ports

A trunk link can carry traffic for multiple VLANs between network devices, such as switches or a switch and a router.

IEEE 802.1Q is commonly used to identify VLAN membership by adding a VLAN tag to Ethernet frames on a trunk.

The native VLAN is a trunk configuration concept for frames sent without an 802.1Q tag. Native VLAN settings should match on both ends of a trunk to avoid unexpected behavior.

## 5. Communication between VLANs

Devices in different VLANs normally need Layer 3 routing to communicate.

Inter-VLAN routing can be provided by:
- A router with separate interfaces or a trunk-based configuration.
- A Layer 3 switch with switched virtual interfaces (SVIs).

Routing and security policies determine which VLANs are allowed to communicate.

## 6. Example VLAN plan

| VLAN ID | Example name | Example purpose |
|---:|---|---|
| 10 | STAFF | Staff computers |
| 20 | GUEST | Guest devices |
| 30 | SERVERS | Internal servers |
| 99 | MANAGEMENT | Network-device management |

These VLAN IDs and names are examples only. A real network should use a documented plan that fits its requirements.

## 7. Key takeaways

- A VLAN creates a separate Layer 2 broadcast domain.
- Access ports normally carry one VLAN for end devices.
- Trunk ports can carry multiple VLANs between network devices.
- 802.1Q provides VLAN tagging on Ethernet trunks.
- Inter-VLAN communication requires Layer 3 routing.
- VLANs help with segmentation but do not replace security controls.