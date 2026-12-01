# Lab: Build a Basic LAN in Cisco Packet Tracer

## Objective

Build a small wired LAN with two PCs and a switch. Configure the PCs with IPv4 addresses in the same subnet and test connectivity.

## Topology

- 2 × PCs
- 1 × Layer 2 switch
- Copper straight-through cables (Packet Tracer may also support automatic cable selection)

## Addressing plan

| Device | IPv4 address | Subnet mask |
|---|---|---|
| PC-A | 192.168.10.10 | 255.255.255.0 |
| PC-B | 192.168.10.11 | 255.255.255.0 |

Both devices are in the network \`192.168.10.0/24\`. A default gateway is not required for communication within this same subnet.

## Steps

1. Open Cisco Packet Tracer and create a new project.
2. Place two PCs and one switch in the workspace.
3. Connect each PC's FastEthernet or GigabitEthernet interface to a switch access port.
4. Wait for the link indicators to become active.
5. Open PC-A, select **Desktop → IP Configuration**, and enter its address and subnet mask from the table.
6. Configure PC-B with its address and subnet mask.
7. On PC-A, open **Desktop → Command Prompt** and run:

   \`ping 192.168.10.11\`

8. On PC-B, test the reverse direction:

   \`ping 192.168.10.10\`

## Expected result

Both PCs should be able to ping one another after the interfaces and switch links are active. The first ping can sometimes time out while address-resolution information is learned; repeat the test if necessary.

## What to observe

- The switch learns each PC's source MAC address.
- The switch uses its MAC address table to forward frames.
- The PCs can communicate because they are in the same IP subnet and Layer 2 network.

## Troubleshooting checklist

- Check that both cables connect to the correct interfaces.
- Check link status.
- Check for typing mistakes in the IP addresses and subnet masks.
- Confirm that the two PCs are in the same subnet and do not have duplicate addresses.

## Lab record

After completing the exercise, record:

- Screenshot of the topology:
- Ping result:
- What you observed in the switch:
- Problem encountered, if any:
- What you learned:

**Status:** Lab guide created. Mark this lab completed only after you perform it and record your results.