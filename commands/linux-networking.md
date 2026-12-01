# Linux Networking Commands

This page is a quick reference for common Linux networking commands. Some distributions may not have every optional utility installed by default.

| Command | Purpose |
|---|---|
| \`ip addr\` | Displays interface addresses |
| \`ip link\` | Displays network interfaces and link state |
| \`ip route\` | Displays the routing table |
| \`ip neigh\` | Displays the neighbor table |
| \`ping 192.168.1.1\` | Tests ICMP reachability |
| \`traceroute example.com\` | Shows the route path, if installed |
| \`tracepath example.com\` | Traces a path using available network information, if installed |
| \`getent hosts example.com\` | Looks up a hostname using the system's configured name-service sources |
| \`dig example.com\` | Queries DNS, if the utility is installed |
| \`ss -tuln\` | Lists listening TCP and UDP sockets |
| \`resolvectl status\` | Displays DNS configuration when systemd-resolved is used |

## Example workflow

Inspect interfaces, addresses and routes:

\`\`\`bash
ip link
ip addr
ip route
ip neigh
\`\`\`

Check name resolution and reachability:

\`\`\`bash
getent hosts example.com
ping -c 4 example.com
\`\`\`

Query DNS records if \`dig\` is installed:

\`\`\`bash
dig example.com A
dig example.com AAAA
\`\`\`

## Important notes

- Some commands may require installation or distribution-specific alternatives.
- \`ifconfig\` is a legacy utility on many modern distributions; the \`ip\` command is generally preferred.
- A failed ping may be caused by ICMP filtering and does not always mean the service is unavailable.
- Use administrative commands only when you understand the impact and have permission.