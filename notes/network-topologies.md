# Network Topologies

## 1. What is a network topology?

A network topology describes how devices and connections are arranged in a network.

- **Physical topology** describes the real-world layout of cables, devices and wireless links.
- **Logical topology** describes how data flows and how devices communicate.

The physical and logical topology do not always look the same.

## 2. Common topologies

### Star

All devices connect to a central device, commonly a switch or wireless access point.

**Advantages:** Easy to expand and troubleshoot; a single endpoint cable failure usually affects only that endpoint.

**Disadvantages:** The central device is an important dependency. If it fails, connected devices may lose connectivity.

### Mesh

Devices or network nodes have multiple interconnections. A full mesh connects every node to every other node; a partial mesh provides selected redundant links.

**Advantages:** Multiple paths can improve resilience.

**Disadvantages:** More links can increase cost and design complexity.

### Bus

Devices share a common communication backbone.

**Advantages:** Simple and uses less cable in some older designs.

**Disadvantages:** A backbone fault can affect many devices; performance and troubleshooting become harder as the network grows. This is uncommon in modern switched Ethernet LANs.

### Ring

Each node connects to neighboring nodes to form a ring.

**Advantages:** Some ring technologies can provide predictable access and alternate paths.

**Disadvantages:** A failure can disrupt communication unless the design includes protection or redundancy.

### Tree / hierarchical

Multiple star networks are connected in a hierarchy, often with access, distribution and core layers.

**Advantages:** Scales well and supports structured administration.

**Disadvantages:** Failures or poor design in upper layers can affect many downstream devices.

### Hybrid

A network combines two or more topology patterns. Most modern enterprise networks are hybrid.

## 3. Choosing a topology

The right design depends on requirements such as:

- Number and location of devices
- Availability and redundancy needs
- Cost and cabling constraints
- Performance requirements
- Ease of management and future growth

## 4. Key takeaways

- Physical topology describes the physical layout; logical topology describes communication paths.
- Star, mesh, bus, ring and tree are common topology patterns.
- Modern LANs commonly use switched star and hierarchical designs.
- Redundancy can improve resilience but adds cost and complexity.