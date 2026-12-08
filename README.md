# Smart Campus Innovation Centre – Network Design and Implementation

## Project Overview

This project demonstrates the design and implementation of a Smart Campus network infrastructure using Cisco Packet Tracer.

The network was developed to support multiple departments across a three-floor building, providing secure, scalable and reliable connectivity.

## Technologies and Concepts

- Cisco Packet Tracer
- VLANs and network segmentation
- IPv4 addressing and VLSM
- Inter-VLAN routing
- DHCP and DHCP relay
- Wireless networking
- IoT connectivity
- Access Control Lists (ACLs)
- Cisco ASA firewall and NAT
- Spanning Tree Protocol (STP)
- Port security
- SSH remote administration

## Network Architecture

The network uses a hierarchical architecture consisting of:

- Core layer: MUL-S1 multilayer switch
- Distribution layer: MUL-S2 and MUL-S3
- Access layer: Seven departmental access switches
- Security: Cisco ASA firewall
- WAN connectivity: Router and simulated external network
- Server infrastructure: Dedicated Server VLAN

## Departmental VLANs

| VLAN | Department |
|---|---|
| 10 | Reception |
| 20 | Student Services |
| 30 | Innovation Lab |
| 40 | Academic Staff |
| 50 | Research Offices |
| 60 | Development Team |
| 70 | Server Room |
| 80 | Management |
| 90 | Guest Network |

## Key Features

- Departmental network segmentation
- Dynamic IP allocation for client devices
- Static IP addressing for servers
- Inter-VLAN communication
- Restricted Reception network access
- Shared Ground Floor printer access
- Firewall-based Internet connectivity
- Wireless and IoT support
- Port security and SSH administration
- Layer 2 redundancy using STP

## Testing and Validation

The prototype was tested using connectivity tests, DHCP verification, ACL testing, Internet access, SSH authentication, port-security verification and STP inspection.

## Project Files

The repository contains the Cisco Packet Tracer prototype, network documentation, configuration evidence and testing screenshots.

## Future Improvements

- Redundant core and firewall infrastructure
- Stronger authentication and centralised AAA
- Network monitoring and logging
- Advanced wireless security
- Automated configuration management
