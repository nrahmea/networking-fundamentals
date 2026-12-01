# Routing Fundamentals

## 1. What is routing?

Routing is the process of selecting a path for IP packets to travel between different networks.

A router uses a routing table to decide where to forward a packet. Routers commonly connect LANs to other networks, including the internet.

## 2. Local and remote destinations

A host uses its IP address and subnet mask (or IPv6 prefix) to determine whether a destination is on the local network.

- For a local destination, the host sends the packet directly to the destination on the local link.
- For a remote destination, the host sends the packet to its configured default gateway.

The host still needs a link-layer address for the next hop. In IPv4, ARP can resolve the gateway's IPv4 address to a MAC address. In IPv6, Neighbor Discovery performs the corresponding neighbor-resolution function.

## 3. What is a default gateway?

A default gateway is the router interface (or other Layer 3 device) a host uses when it needs to reach a destination outside its local subnet and has no more specific route.

The gateway must be reachable on the host's local link and correctly configured for the host's network.

## 4. Routing tables

A routing table contains route information, such as:

- Destination network and prefix
- Next-hop address, where applicable
- Outgoing interface
- Route source and metric or preference information

A router compares a packet's destination IP address with routes in the table. The most specific matching route is normally selected. This is called **longest-prefix match**.

A default route matches destinations that have no more specific route. It is commonly written as \`0.0.0.0/0\` for IPv4 and \`::/0\` for IPv6.

## 5. Directly connected, static and dynamic routes

- **Connected route:** Added when a Layer 3 interface is configured and operational for a network.
- **Static route:** Manually configured by an administrator.
- **Dynamic route:** Learned through a routing protocol, such as OSPF or BGP.

Static routing is often suitable for small or predictable networks. Dynamic routing helps routers exchange route information in larger or changing networks.

## 6. Routers and Layer 3 switches

A router forwards packets between IP networks. A Layer 3 switch can also perform routing, often at high speed inside an enterprise LAN.

A regular Layer 2 switch forwards frames within a VLAN and does not, by itself, route packets between separate IP networks.

## 7. TTL and hop limit

IPv4 packets contain a Time To Live (TTL) field. Routers decrease it as the packet is forwarded; a packet is discarded when the value expires.

IPv6 uses a Hop Limit field for a similar purpose. These fields help prevent packets from circulating indefinitely.

## 8. Key takeaways

- Routing moves IP packets between networks.
- Hosts use a default gateway for destinations outside their local subnet.
- Routers make forwarding decisions using routing tables.
- Longest-prefix match selects the most specific matching route.
- Routes can be connected, static or dynamically learned.
- Layer 3 switches can route between VLANs or IP networks.