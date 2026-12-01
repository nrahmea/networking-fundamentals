# Lab: Static IPv4 Configuration and Default Gateways

## Objective

Configure two LANs with static IPv4 addresses and use a router to allow communication between them.

## Topology

- 2 × PCs
- 1 × Router with two Ethernet interfaces
- 1 × Layer 2 switch for each LAN
- Ethernet cables

Connect PC-A to Switch-A, Switch-A to Router interface G0/0, Router interface G0/1 to Switch-B, and Switch-B to PC-B.

> Interface names vary by Packet Tracer router model. Select the corresponding available GigabitEthernet interfaces.

## Addressing plan

| Device / interface | IPv4 address | Subnet mask | Default gateway |
|---|---|---|---|
| Router G0/0 | 192.168.10.1 | 255.255.255.0 | — |
| PC-A | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 |
| Router G0/1 | 192.168.20.1 | 255.255.255.0 | — |
| PC-B | 192.168.20.10 | 255.255.255.0 | 192.168.20.1 |

## Steps

1. Build the topology and connect the devices.
2. Configure PC-A and PC-B using **Desktop → IP Configuration**.
3. On the router, open the CLI and enter the interface configuration below. Adjust interface names if necessary.

\`\`\`text
enable
configure terminal
interface gigabitEthernet 0/0
ip address 192.168.10.1 255.255.255.0
no shutdown
exit
interface gigabitEthernet 0/1
ip address 192.168.20.1 255.255.255.0
no shutdown
end
\`\`\`

4. Verify the router interfaces:

\`\`\`text
show ip interface brief
\`\`\`

5. From PC-A, test the local gateway:

\`\`\`text
ping 192.168.10.1
\`\`\`

6. From PC-A, test the remote PC:

\`\`\`text
ping 192.168.20.10
\`\`\`

7. From PC-B, test PC-A in the reverse direction.

## Expected result

The router should have both connected interfaces configured and operational. PC-A and PC-B should be able to communicate through the router when their IP addresses, masks and default gateways are correct.

## What to observe

- Each PC uses its default gateway to reach the other subnet.
- The router forwards IP packets between the two connected networks.
- The Ethernet frame used on one LAN is not simply carried unchanged across the router to the other LAN.

## Troubleshooting checklist

- Confirm both router interfaces have the correct addresses and are not administratively down.
- Check the cable and switch links.
- Check each PC's subnet mask and default gateway.
- Use \`show ip interface brief\` to inspect interface status.
- Test the local gateway before testing the remote PC.

## Lab record

Record the router model, interface names, command output, ping results and any corrections you made.

**Status:** Lab guide created. Mark this lab completed only after you perform it and record your results.