# Lab: Test Connectivity with Ping

## Objective

Use ping tests to identify where basic IPv4 connectivity is working or failing in a small Packet Tracer network.

## Topology

Use the two-LAN topology from [Static IPv4 Configuration and Default Gateways](../packet-tracer/static-ip-configuration.md).

## Baseline test

From PC-A, run these tests in order:

1. Test the local TCP/IP loopback address:

   \`ping 127.0.0.1\`

2. Test the local PC address:

   \`ping 192.168.10.10\`

3. Test the default gateway:

   \`ping 192.168.10.1\`

4. Test the remote PC:

   \`ping 192.168.20.10\`

Record the result of each test before changing any settings.

## Controlled troubleshooting exercise

After a successful baseline:

1. Change PC-A's default gateway to an incorrect address.
2. Repeat the ping to the local gateway and then to PC-B.
3. Restore the correct gateway address.
4. Change PC-A's subnet mask to an incorrect value.
5. Observe the result and explain why the device's view of its local subnet changes.
6. Restore the correct subnet mask and confirm connectivity again.

Make one change at a time so that you can identify its effect.

## How to interpret results

- A successful loopback test checks the local IPv4 stack, not the physical network connection.
- A successful ping to the local gateway confirms that the gateway responds to ICMP from the local network.
- A successful remote ping indicates that IP connectivity exists along the tested path and that ICMP replies are permitted.
- A failed ping does not always prove a device or service is unavailable. A firewall or policy may block ICMP.

## Lab record

| Test | Result | What it tells you |
|---|---|---|
| Loopback | | |
| Own IP address | | |
| Default gateway | | |
| Remote PC | | |

Write down the incorrect setting you introduced, the symptom it caused and how you fixed it.

**Status:** Lab guide created. Mark this lab completed only after you perform it and record your results.