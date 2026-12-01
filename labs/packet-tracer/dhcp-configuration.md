# Lab: Configure DHCP for an IPv4 LAN

## Objective

Configure a router to assign IPv4 settings automatically to client PCs using DHCP.

## Topology

- 1 × Router
- 1 × Layer 2 switch
- 2 × PCs
- Ethernet cables

Connect both PCs to the switch and connect the switch to the router's LAN interface.

## Addressing plan

| Purpose | Setting |
|---|---|
| LAN network | 192.168.20.0/24 |
| Router LAN interface | 192.168.20.1/24 |
| DHCP address range | 192.168.20.50–192.168.20.200 |
| Excluded addresses | 192.168.20.1–192.168.20.49 |

The example reserves the lower range for the gateway and devices that may use static addresses.

## Steps

1. Build and cable the topology.
2. Configure the router's LAN interface. Adjust the interface name to match your router model.

\`\`\`text
enable
configure terminal
interface gigabitEthernet 0/0
ip address 192.168.20.1 255.255.255.0
no shutdown
exit
\`\`\`

3. Exclude addresses that should not be handed out dynamically and create a DHCP pool.

\`\`\`text
ip dhcp excluded-address 192.168.20.1 192.168.20.49
ip dhcp pool OFFICE-LAN
network 192.168.20.0 255.255.255.0
default-router 192.168.20.1
exit
end
\`\`\`

4. On each PC, open **Desktop → IP Configuration** and select **DHCP**.
5. Check that each PC receives an address in the configured range, the correct subnet mask and the default gateway.
6. Ping the gateway from each PC.

## Verification

On the router, use the commands supported by the Packet Tracer device:

\`\`\`text
show ip dhcp binding
show ip dhcp pool
show ip interface brief
\`\`\`

The DHCP binding table should show the addresses leased to clients.

## Optional DNS setting

If you add and configure a DNS server in the topology, you can also include its address in the DHCP pool:

\`\`\`text
configure terminal
ip dhcp pool OFFICE-LAN
dns-server 192.168.20.10
end
\`\`\`

Only use that DNS address if a DNS service is actually configured at that address.

## Expected result

Each client set to DHCP should receive a valid address in the configured subnet, along with the subnet mask and default gateway.

## Troubleshooting checklist

- Confirm the router interface is up.
- Check the DHCP pool's network and mask.
- Confirm the excluded range does not exclude the entire pool.
- Confirm the PCs are set to DHCP rather than Static.
- Check whether a DHCP binding was created.

## Lab record

Record the leases received by each PC, the router's DHCP output and any problems you resolved.

**Status:** Lab guide created. Mark this lab completed only after you perform it and record your results.