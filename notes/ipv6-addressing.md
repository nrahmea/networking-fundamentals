# IPv6 Addressing

## 1. What is IPv6?

IPv6 (Internet Protocol version 6) is the newer version of the Internet Protocol. It uses 128-bit addresses, providing a much larger address space than IPv4, which uses 32-bit addresses.

An IPv6 address is written in hexadecimal and divided into eight groups of 16 bits, separated by colons.

Example:

\`2001:0db8:0000:0000:0000:0000:0000:0001\`

The prefix \`2001:db8::/32\` is reserved for documentation examples and should not be used as a real public network assignment.

## 2. Shortening IPv6 addresses

IPv6 provides two common shortening rules:

1. Leading zeros in a group can be omitted. For example, \`0db8\` becomes \`db8\`.
2. One consecutive sequence of zero groups can be replaced by \`::\`. This can be used only once in an address.

The example above can be shortened to:

\`2001:db8::1\`

## 3. Prefix length

IPv6 uses prefix notation, similar to CIDR in IPv4. For example, \`2001:db8:1234:1::/64\` means the first 64 bits are the network prefix.

A /64 is common for IPv6 end-user LANs, especially when using SLAAC, but not every IPv6 network uses a /64 for every purpose.

## 4. Important IPv6 address types

| Type | Example / prefix | Purpose |
|---|---|---|
| Global unicast | \`2000::/3\` | Globally routable unicast addressing |
| Link-local | \`fe80::/10\` | Communication on the local link |
| Unique local | \`fc00::/7\` | Private internal addressing |
| Loopback | \`::1/128\` | A device referring to itself |
| Unspecified | \`::/128\` | Represents the absence of an address |

A device normally creates a link-local address on an IPv6-enabled interface.

## 5. How devices get IPv6 configuration

Common methods include:

- **SLAAC:** Stateless Address Autoconfiguration lets a host form its address using information advertised by a router.
- **DHCPv6:** A DHCPv6 server can provide IPv6 configuration. It can be stateful or stateless depending on the network design.
- **Manual configuration:** An administrator configures the address and related settings.

Router Advertisements (RA) are part of IPv6 Neighbor Discovery and provide important local-link information.

## 6. Neighbor Discovery

IPv6 does not use ARP. It uses Neighbor Discovery Protocol (NDP), which is part of ICMPv6.

NDP supports functions such as discovering neighboring devices, resolving link-layer addresses, and finding routers on the local link.

IPv6 does not use broadcast. It uses multicast for functions that might otherwise rely on broadcast in IPv4.

## 7. Key takeaways

- IPv6 addresses are 128 bits long and written in hexadecimal.
- Leading zeros can be omitted and one sequence of zero groups can be shortened using \`::\`.
- Prefix lengths identify the network portion of an address.
- Link-local, global unicast and unique local addresses serve different purposes.
- IPv6 uses NDP rather than ARP.
- IPv6 uses multicast rather than broadcast.