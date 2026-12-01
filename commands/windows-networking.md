# Windows Networking Commands

This page is a quick reference for common Windows networking commands.

Run commands in Command Prompt or PowerShell. Some commands may require administrator privileges.

| Command | Purpose |
|---|---|
| \`ipconfig\` | Shows basic IP configuration |
| \`ipconfig /all\` | Shows detailed adapter configuration, including DNS and DHCP information |
| \`ipconfig /release\` | Releases a DHCP IPv4 lease |
| \`ipconfig /renew\` | Requests a DHCP IPv4 lease |
| \`ipconfig /flushdns\` | Clears the local DNS resolver cache |
| \`ping 192.168.1.1\` | Tests ICMP reachability to an address |
| \`tracert example.com\` | Shows the route path toward a destination |
| \`nslookup example.com\` | Queries DNS |
| \`arp -a\` | Displays the IPv4 ARP cache |
| \`route print\` | Displays the IP routing table |
| \`netstat -ano\` | Shows network connections and listening ports, with process IDs |

## Example workflow

To inspect a computer's network configuration:

\`\`\`powershell
ipconfig /all
route print
arp -a
\`\`\`

To test a DNS name and a route:

\`\`\`powershell
nslookup example.com
ping example.com
tracert example.com
\`\`\`

## Important notes

- A failed ping may be caused by ICMP filtering and does not always mean the service is down.
- Do not release or renew a DHCP lease on a device where doing so could interrupt an important connection without permission.
- Command output can contain internal addresses and other details. Review it before sharing publicly.