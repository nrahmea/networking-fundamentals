# Network Troubleshooting Fundamentals

## 1. A structured troubleshooting process

A consistent process makes network problems easier to diagnose.

1. **Identify the problem:** Ask what is failing, when it started and which devices or users are affected.
2. **Gather information:** Record error messages, recent changes, network details and the scope of the problem.
3. **Form a theory:** Consider likely causes, such as a disconnected cable, incorrect IP settings, DNS failure or routing issue.
4. **Test the theory:** Use an appropriate command or controlled check.
5. **Apply a solution:** Make one change at a time where practical.
6. **Verify functionality:** Confirm that the original problem is resolved and that related services still work.
7. **Document:** Record the symptoms, tests, cause, fix and any follow-up work.

Follow the organization's change, access and escalation procedures. Only test systems and networks you are authorized to administer.

## 2. Start with the basics

Check:

- Power, link lights, cables and Wi-Fi connection.
- Whether the device has the expected IP address and subnet mask or prefix.
- Whether the default gateway and DNS servers are configured correctly.
- Whether the destination is local or remote.
- Whether the issue affects one device, several devices or an entire network.

## 3. Useful commands

| Command | Purpose |
|---|---|
| \`ipconfig /all\` (Windows) | Shows detailed Windows IP configuration |
| \`ip addr\` (Linux) | Shows interface addresses |
| \`ip route\` (Linux) | Shows the Linux routing table |
| \`ping\` | Tests IP reachability and round-trip response using ICMP where permitted |
| \`tracert\` (Windows) / \`traceroute\` (Linux) | Shows the route path as observed by the tool |
| \`nslookup\` / \`dig\` | Queries DNS |
| \`arp -a\` (Windows) | Displays the IPv4 ARP cache |
| \`ip neigh\` (Linux) | Displays the neighbor table |

A failed ping does not always prove a destination is down. Firewalls and network policies may block ICMP while allowing other traffic.

## 4. A simple troubleshooting sequence

For a device that cannot reach a website:

1. Check that the device is connected to Ethernet or Wi-Fi.
2. Check its IP configuration.
3. Test the local TCP/IP stack using \`ping 127.0.0.1\` on IPv4.
4. Test the local gateway address.
5. Test a known reachable IP address outside the local network, if permitted.
6. Query the website's domain with \`nslookup\` or \`dig\`.
7. Compare access by IP and by domain name, remembering that HTTPS websites may rely on hostnames and certificates.
8. Check firewall, proxy, VPN and routing settings if necessary.

This sequence is a guide, not a guarantee: network designs and security policies differ.

## 5. Packet analysis

Wireshark can capture and inspect network traffic. It helps show protocols, addresses, ports, timing and packet exchanges.

Only capture traffic on networks and devices where you have permission. Captures can contain sensitive information, so store and share them carefully.

## 6. Documentation

A useful troubleshooting record includes:

- Date and time
- Affected device or service
- Symptoms and scope
- Relevant IP configuration
- Commands and tests performed
- Results and timestamps
- Changes made
- Resolution or escalation details

## 7. Key takeaways

- Work methodically instead of changing many settings at once.
- Check physical connectivity and IP configuration early.
- Use ping, route tracing and DNS tools to narrow down the problem.
- A failed ICMP test does not always mean a service is unavailable.
- Document findings and follow authorization and change procedures.