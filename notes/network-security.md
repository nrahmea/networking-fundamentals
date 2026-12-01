# Network Security Fundamentals

## 1. Why is network security important?

Network security protects devices, services and data from unauthorized access, disruption and misuse.

Security is a combination of technology, configuration, policies, monitoring and user awareness.

## 2. The CIA triad

The CIA triad describes three core security goals.

| Principle | Meaning | Example |
|---|---|---|
| Confidentiality | Only authorized people or systems can access information | Encryption and access controls |
| Integrity | Information remains accurate and is not changed without authorization | Hashes, digital signatures and change controls |
| Availability | Systems and information remain accessible when needed | Backups, redundancy and recovery planning |

## 3. Authentication, authorization and accounting

AAA describes three related security functions:

- **Authentication:** Confirms an identity.
- **Authorization:** Determines what an authenticated identity is allowed to do.
- **Accounting:** Records relevant activity for auditing and administration.

Multi-factor authentication (MFA) uses two or more different factor types, such as something you know, something you have or something you are.

## 4. Firewalls and network segmentation

A firewall applies rules to network traffic. Depending on its type and configuration, it can filter traffic based on addresses, ports, protocols, connection state or application information.

Network segmentation separates systems into different network areas, such as staff, guests, servers and management. VLANs can provide Layer 2 segmentation; routers, firewalls and access-control rules can control communication between segments.

Segmentation should follow a documented security policy. A VLAN alone does not guarantee that traffic is secure.

## 5. Encryption and secure protocols

Encryption helps protect information from being read by unauthorized parties.

Examples include:

- HTTPS, which protects HTTP communication using TLS.
- SSH, which provides encrypted remote terminal access.
- VPN technologies, which can create protected tunnels across untrusted networks.
- WPA2 and WPA3, which protect Wi-Fi networks.

Certificates and public-key cryptography help establish identities and secure connections. Users and administrators should verify certificates and keep systems up to date.

## 6. Common threats

| Threat | General description |
|---|---|
| Phishing | Deceptive messages that try to trick users into revealing information or taking unsafe actions |
| Malware | Malicious software that can damage systems, steal data or disrupt operations |
| Denial of Service (DoS) | Attempts to make a service unavailable by exhausting resources or exploiting weaknesses |
| Unauthorized access | Access to systems or data without permission |
| Misconfiguration | Incorrect settings that expose systems or cause unintended access |

## 7. Good security practices

- Use unique passwords and a trusted password manager.
- Enable MFA where available.
- Apply security updates in a timely and tested manner.
- Use least-privilege access.
- Back up important data and test recovery.
- Use secure protocols and protect management interfaces.
- Document network changes and review firewall rules.
- Treat unexpected links and attachments carefully.

## 8. Key takeaways

- The CIA triad means confidentiality, integrity and availability.
- AAA covers authentication, authorization and accounting.
- MFA adds protection beyond a password alone.
- Firewalls filter traffic according to configured rules.
- Segmentation helps limit unnecessary communication.
- Security requires people, processes and technology working together.