Enterprise Network Infrastructure 
Advanced Routing, Switching, and Security Simulations

📌 Overview
This repository serves as a technical showcase of my networking competencies, focusing on the design, configuration, and troubleshooting of enterprise-grade network topologies using Cisco Packet Tracer. It bridges the gap between theoretical CCNA concepts and practical implementation.

🚀 Key Implementations

1. Multi-Area OSPF Enterprise Network
  Scenario: A multi-department office requiring scalable dynamic routing.
  Technical Highlights:
    * Configured OSPFv2 with Area 0 (Backbone) and multiple non-backbone areas to reduce SPF overhead.
    * Implemented Inter-VLAN Routing using Router-on-a-Stick and Layer 3 Switching.
    * Redundancy: Configured HSRP for gateway redundancy and Spanning Tree Protocol (STP) to prevent loops.

2. Network Security & Perimeter Hardening
  Scenario: Securing a corporate network against unauthorized access and common threats.
  Technical Highlights:
    * ACLs: Standard and Extended Access Control Lists to permit/deny traffic based on IP and Port.
    * Port Security: Restricted switch ports to specific MAC addresses with 'sticky' learning and 'shutdown' violation modes.
    * VPN: Established a Site-to-Site VPN (IPsec) to encrypt traffic between a simulated HQ and Branch Office.

🛠 Tech & Protocols Used
( Category | Protocols / Technologies )
( Routing | OSPF, EIGRP, Static Routing, Default Routes |
( Switching | VLANs, VTP, STP/RSTP, EtherChannel (LACP/PAgP) |
( Security | ACLs, Port Security, SSH, DHCP Snooping, Site-to-Site VPN |
( Infrastructure | DHCP, NAT (Static/Dynamic/PAT), DNS, SNMP, Syslog |

📸 Network Topologies
> Note to Recruiter: Since .pkt files require Cisco Packet Tracer, I have included visual exports of the logical topologies below.

https://drive.google.com/drive/folders/1z95bm6oaVJrzwhJOamgJkp-GNYYbRhef?usp=drive_link

📂 Project Structure
* `/Routing_Protocols`: .pkt files focusing on OSPF, EIGRP, and BGP basics.
* `/Security_Labs`: Configurations for Firewalls, ACLs, and VPNs.
* `/Full_Enterprise_Simulation`: Comprehensive labs combining all technologies.
