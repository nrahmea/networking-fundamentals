# Lab: Configure and Troubleshoot DNS in Packet Tracer

## Objective

Configure a simple DNS record in Packet Tracer and see how a client uses a name instead of an IP address to reach a server.

## Topology

- 1 × Switch
- 1 × Client PC
- 1 × Server configured to provide DNS
- 1 × Web server (or one server with both DNS and HTTP services enabled, if supported by your Packet Tracer version)

Connect all devices to the same switch.

## Addressing plan

| Device | IPv4 address | Subnet mask |
|---|---|---|
| Client PC | 192.168.30.100 | 255.255.255.0 |
| DNS server | 192.168.30.10 | 255.255.255.0 |
| Web server | 192.168.30.20 | 255.255.255.0 |

No default gateway is required for this same-subnet exercise.

## Steps

1. Configure each device with the static IPv4 address shown above.
2. Open the DNS server and select **Services → DNS**.
3. Turn the DNS service on.
4. Add an A record:
   - Name: \`intranet.example.test\`
   - Address: \`192.168.30.20\`
5. If using a separate web server, open it and enable its HTTP service.
6. On the client PC, set the DNS server address to \`192.168.30.10\`.
7. First test connectivity to the web server by IP address:

   \`ping 192.168.30.20\`

8. Then test name resolution:

   \`ping intranet.example.test\`

9. If the Packet Tracer PC supports its web browser, enter \`http://intranet.example.test\`.

## Troubleshooting exercise

After the successful test, temporarily change the client's DNS server setting to an incorrect address. Test the hostname again, then restore the correct DNS server address.

Observe the difference between:
- Reaching the web server by IP address.
- Resolving the domain name to an IP address.

## Expected result

The client should resolve \`intranet.example.test\` to \`192.168.30.20\`. If HTTP is enabled and supported by the client, the browser should reach the web server using the hostname.

## Notes

Packet Tracer feature support differs between device types and versions. Some endpoint command prompts do not implement every command found on a full operating system.

## Lab record

Record the DNS server address, the A record, the result of the IP test, the result of the hostname test and what changed when you entered an incorrect DNS server.

**Status:** Lab guide created. Mark this lab completed only after you perform it and record your results.