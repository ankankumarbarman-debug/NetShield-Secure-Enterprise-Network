\# NetShield — Secure Enterprise Network Design



\*\*A Multi-Department Enterprise Network with VLAN Segmentation, Dynamic Routing, and Access Control\*\*



\## 1. Project Overview



NetShield is a secure enterprise network design and simulation project developed using Cisco Packet Tracer. It demonstrates how a multi-department Head Office and a Branch Office can communicate through a routed network while maintaining departmental segmentation and controlled access to critical server resources.



The project combines Layer 2 switching, inter-VLAN routing, dynamic routing with EIGRP, and Extended Access Control Lists (ACLs). SSH is also configured for secure remote management of a network router.



The primary goal is to demonstrate practical networking knowledge, enterprise network design principles, connectivity verification, and basic network security implementation.



\## 2. Project Objectives



\- Design a structured enterprise network connecting Head Office and Branch Office networks.

\- Segment departments into separate VLANs to organize network traffic.

\- Configure 802.1Q trunk links between supported network devices.

\- Implement inter-VLAN routing using Router-on-a-Stick.

\- Establish dynamic routing using EIGRP (Autonomous System 100).

\- Apply Extended ACLs to restrict selected traffic to the Server VLAN.

\- Configure SSH for secure remote command-line management of a network router.

\- Verify connectivity, routing, and access-control behavior through testing.



\## 3. Technologies and Protocols



| Technology | Purpose |

|---|---|

| Cisco Packet Tracer | Network design, simulation, and testing |

| VLANs | Logical departmental segmentation |

| IEEE 802.1Q | VLAN tagging over trunk links |

| Router-on-a-Stick | Communication between VLANs |

| EIGRP (AS 100) | Dynamic route exchange |

| Extended ACLs | Traffic filtering based on configured rules |

| SSH | Secure remote router management |

| IPv4 / CIDR | Network addressing and subnetting |



\## 4. Network Architecture



The simulated topology represents an enterprise network with multiple departmental networks, a dedicated server network, and a Branch Office.



\### Network Components



\- \*\*Head Office:\*\* Contains departmental networks, including HR, IT, Sales, and server resources.

\- \*\*Branch Office:\*\* Contains Branch Users and Branch HR networks.

\- \*\*Core and Edge Routing:\*\* Routers interconnect network segments and provide paths between different IP networks.

\- \*\*Access Switching:\*\* Switches connect end devices and assign them to the appropriate VLANs.

\- \*\*Server Network:\*\* A dedicated VLAN provides a separate network segment for server resources.



\### Logical Network Flow



End Devices → Access Switches → VLAN / Trunk Links → Routing Layer → Destination Network



Traffic between different IP networks is routed through the configured routers. Extended ACLs control selected traffic directed toward the Server VLAN.



\## 5. VLAN and IP Addressing Plan



The following table documents the departmental IPv4 addressing plan.



| Department / Network | VLAN ID | Network Address | Default Gateway |

|---|---:|---|---|

| Head Office HR | 10 | `192.168.10.0/24` | `192.168.10.1` |

| Branch Users | 20 | `192.168.20.0/24` | `192.168.20.1` |

| Head Office IT | 30 | `192.168.30.0/24` | `192.168.30.1` |

| Server Network | 40 | `192.168.40.0/24` | `192.168.40.1` |

| Sales | 100 | `192.168.100.0/24` | `192.168.100.1` |

| Branch HR | 110 | `192.168.110.0/24` | `192.168.110.1` |



\*\*Subnet Mask:\*\* `255.255.255.0` (`/24`)



Each listed network has its own IP subnet and default gateway. The gateway addresses are used by end devices to communicate with destinations outside their local subnet.



\## 6. Network Configuration and Implementation



\### 6.1 VLAN Segmentation



VLANs are used to logically separate departmental devices. This helps organize the enterprise network and allows traffic policies to be applied between network segments.



\### 6.2 Trunking



IEEE 802.1Q trunk links carry traffic for multiple VLANs across supported switch connections. The allowed VLANs and port assignments are configured according to the topology.



\### 6.3 Inter-VLAN Routing



Router-on-a-Stick is implemented using router subinterfaces and VLAN tagging. Each configured subinterface provides a Layer 3 gateway for its associated VLAN.



This enables communication between different departmental networks when routing and security policies permit it.



\### 6.4 Dynamic Routing with EIGRP



EIGRP is configured using Autonomous System number 100 to exchange routes between participating routers.



The routing configuration allows routers to learn remote departmental networks dynamically instead of relying entirely on manually configured static routes.



\### 6.5 Extended Access Control Lists



Extended ACLs are used to filter selected traffic based on source and destination IP addresses and IP protocol or service.



The implemented policies include selected ICMP and TFTP restrictions for traffic directed toward the Server VLAN. A final permit rule is used where configured to allow other traffic not explicitly denied by the ACL.



\*\*Note:\*\* Actual access depends on ACL rule order, matching conditions, interface placement, and direction.



\### 6.6 Secure Remote Management



SSH is configured on the designated router to provide encrypted remote command-line management. Local user authentication and SSH version 2 are used as configured in the simulation.



\## 7. Security Considerations



The project demonstrates several foundational enterprise network security practices:



\- \*\*Network Segmentation:\*\* Separate VLANs organize departmental traffic.

\- \*\*Traffic Filtering:\*\* Extended ACLs restrict specified protocols and source networks.

\- \*\*Secure Management:\*\* SSH provides encrypted remote administrative access.

\- \*\*Controlled Server Access:\*\* Selected traffic toward the Server VLAN is filtered according to the configured policies.

\- \*\*Verification:\*\* Connectivity and access-control tests help confirm the intended behavior.



VLANs and ACLs provide useful foundational controls, but they do not replace a complete enterprise security architecture. Production deployments may additionally require dedicated firewalls, centralized logging, authentication services, monitoring, and hardened device configurations.



\## 8. Testing and Verification



The following checks were performed during project validation.



| Test | Verification Goal |

|---|---|

| VLAN configuration | Confirm departmental VLAN assignments |

| Trunk configuration | Verify VLAN transport across trunk links |

| Inter-VLAN connectivity | Test communication between permitted VLANs |

| EIGRP routing | Verify routes to remote networks |

| Router connectivity | Test connectivity between routing devices |

| ACL validation | Confirm configured permit and deny behavior |

| SSH access | Verify remote login to the configured router |



Testing confirmed the expected connectivity for the tested network paths and the configured ACL policies.



\## 9. Project Structure



```text

NetShield/

├── README.md

├── NetShield.pkt

└── screenshots/

&#x20;   ├── network-topology.png

&#x20;   ├── routing-verification.png

&#x20;   └── security-verification.png

```



\### File Description



\- \*\*`README.md`\*\* — Project overview, network design, configuration details, security policies, and testing documentation.

\- \*\*`NetShield.pkt`\*\* — Complete Cisco Packet Tracer network simulation file.

\- \*\*`screenshots/network-topology.png`\*\* — Overall enterprise network topology.

\- \*\*`screenshots/routing-verification.png`\*\* — EIGRP routing table and routing verification.

\- \*\*`screenshots/security-verification.png`\*\* — Extended ACL configuration and security policy testing.



\### Network Topology Preview



!\[NetShield Network Topology](screenshots/network-topology.png)



\## 10. Future Enhancements



Potential improvements for future versions include:



\- Implement a dedicated firewall and document its security policies.

\- Introduce a more granular inter-VLAN access-control policy.

\- Configure redundant links and evaluate network resilience.

\- Add centralized network monitoring and logging.

\- Document router and switch configurations separately.

\- Extend the topology with additional branch offices or a simulated cloud network.



These are proposed enhancements, not features claimed as already implemented.



\## 11. Learning Outcomes



This project provided practical experience in:



\- Enterprise network topology design.

\- IPv4 addressing and subnet planning.

\- VLAN creation and trunk configuration.

\- Inter-VLAN routing.

\- Dynamic routing with EIGRP.

\- Extended ACL configuration and verification.

\- SSH-based router administration.

\- Troubleshooting and end-to-end connectivity testing.



\## 12. Tools and Environment



\- \*\*Simulation Platform:\*\* Cisco Packet Tracer

\- \*\*Network Devices:\*\* Simulated routers, switches, end devices, and server

\- \*\*Routing Protocol:\*\* EIGRP, AS 100

\- \*\*Addressing:\*\* IPv4

\- \*\*Security Controls:\*\* Extended ACLs and SSH



\## 13. Author



\*\*Ankan Kumar Barman\*\*



\*\*Project:\*\* NetShield — Secure Enterprise Network Design



\*\*Focus Areas:\*\* Computer Networking, Network Security, Linux, and Cloud Security



\---



\*This project was developed for educational purposes to practice enterprise networking, routing, segmentation, and foundational network security concepts in a simulated environment.\*

