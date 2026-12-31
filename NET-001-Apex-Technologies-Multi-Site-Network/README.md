# NET-001 | Apex Technologies Multi-Site Network

## Project Overview

NET-001 is an independent enterprise network engineering project involving the design, implementation, configuration, troubleshooting, and verification of a simulated corporate network spanning four geographically separated office locations.

The project places me in the role of a Network Engineer within the IT Infrastructure Department of Apex Technologies, a fictional technology company.

I was provided with business requirements and technical objectives rather than step-by-step configuration instructions. I was responsible for independently developing and implementing a functional network solution using Cisco Packet Tracer.

| Project Information | Details |
|---|---|
| Project ID | NET-001 |
| Organization | Apex Technologies (Simulated) |
| Assigned Role | Network Engineer |
| Department | IT Infrastructure |
| Completion Date | December 31, 2026 |
| Project Status | Completed |
| Simulation Platform | Cisco Packet Tracer |

## Project Objectives

- Design a functional multi-site corporate network.
- Establish connectivity between four office locations.
- Develop an IPv4 addressing and subnetting plan.
- Configure routers, switches, and end-user workstations.
- Implement static routing between geographically separated networks.
- Apply basic network infrastructure security configurations.
- Troubleshoot and resolve network configuration issues.
- Verify network connectivity and infrastructure functionality.
- Document the completed implementation and supporting evidence.

## Business Scenario

Apex Technologies requires a corporate network infrastructure capable of supporting communication between its four office locations:

- Atlanta, Georgia
- Charlotte, North Carolina
- Birmingham, Alabama
- Nashville, Tennessee

Each office requires its own local area network to support end-user workstations. The office networks must also communicate with one another through an interconnected routing infrastructure.

The network must be properly configured, documented, and tested before receiving final project acceptance.

## Project Summary

| Metric | Result |
|---|---:|
| Office Locations | 4 |
| Routers | 6 |
| Switches | 6 |
| End-User Workstations | 20 |
| Total Devices | 32 |
| Local Area Networks | 4 |
| Router Transit Networks | 7 |
| Total IPv4 Networks | 11 |
| Static Routes | 20 |
| Final Successful Ping Tests | 22/22 |
| Successful Traceroute Tests | 6/6 |
| Final Packet Loss During Connectivity Testing | 0% |
| Supporting Screenshots Collected | 69 |

## Network Topology
![NET-001 Network Topology](Screenshots/01-Network-Topology/Screenshot%202026-12-30%20114140.png)

The network consists of four office LANs interconnected through six routers. Four routers provide connectivity for their respective office locations, while two additional routers provide transit connectivity between office networks.

The topology was organized and color-coded to visually distinguish each office location and simplify network identification, troubleshooting, and documentation.

### Infrastructure Distribution

| Location | Router | Switches | Workstations |
|---|---|---|---|
| Atlanta | R1ATL | ATLSW1, ATLSW2 | PC1-PC8 |
| Charlotte | R2Char | CharlotteSW3 | PC9-PC12 |
| Birmingham | R3Birm | BirmSW4, BirmSW5 | PC13-PC16 |
| Nashville | R4Nash | NashSW6 | PC17-PC20 |
| Transit Infrastructure | R5Connector, R6Connector | N/A | N/A |

### Router Interconnections

| Router A | Router B | Transit Network |
|---|---|---|
| R1ATL | R2Char | 10.40.8.0 |
| R1ATL | R5Connector | 172.20.5.0 |
| R2Char | R6Connector | 10.90.16.0 |
| R5Connector | R6Connector | 192.168.200.0 |
| R5Connector | R3Birm | 172.25.30.0 |
| R6Connector | R4Nash | 10.15.70.0 |
| R3Birm | R4Nash | 192.168.85.0 |

## IPv4 Addressing and Subnetting

Each office was assigned a separate IPv4 network using a /24 subnet mask.

### Office LAN Addressing

| Office | Network Address | Subnet Mask | Default Gateway |
|---|---|---|---|
| Atlanta | 172.16.40.0/24 | 255.255.255.0 | 172.16.40.254 |
| Charlotte | 192.168.75.0/24 | 255.255.255.0 | 192.168.75.254 |
| Birmingham | 10.20.30.0/24 | 255.255.255.0 | 10.20.30.254 |
| Nashville | 172.30.60.0/24 | 255.255.255.0 | 172.30.60.254 |

### Workstation Addressing

| Device | Location | IPv4 Address |
|---|---|---|
| PC1 | Atlanta | 172.16.40.1 |
| PC2 | Atlanta | 172.16.40.2 |
| PC3 | Atlanta | 172.16.40.3 |
| PC4 | Atlanta | 172.16.40.4 |
| PC5 | Atlanta | 172.16.40.5 |
| PC6 | Atlanta | 172.16.40.6 |
| PC7 | Atlanta | 172.16.40.7 |
| PC8 | Atlanta | 172.16.40.8 |
| PC9 | Charlotte | 192.168.75.9 |
| PC10 | Charlotte | 192.168.75.10 |
| PC11 | Charlotte | 192.168.75.11 |
| PC12 | Charlotte | 192.168.75.12 |
| PC13 | Birmingham | 10.20.30.13 |
| PC14 | Birmingham | 10.20.30.14 |
| PC15 | Birmingham | 10.20.30.15 |
| PC16 | Birmingham | 10.20.30.16 |
| PC17 | Nashville | 172.30.60.17 |
| PC18 | Nashville | 172.30.60.18 |
| PC19 | Nashville | 172.30.60.19 |
| PC20 | Nashville | 172.30.60.20 |

All workstations were configured with the appropriate subnet mask and default gateway for their respective office networks.

## Network Implementation

### Router Configuration

Six Cisco routers were configured to provide connectivity between the office LANs and transit networks.

Router configuration tasks included:

- Configuring device hostnames.
- Assigning IPv4 addresses and subnet masks to router interfaces.
- Enabling required physical interfaces.
- Configuring descriptive interface labels.
- Implementing static routes.
- Configuring basic privileged EXEC password protection.
- Disabling unused physical interfaces.
- Saving running configurations to startup configurations.

Router interface configurations were verified using Cisco IOS commands to confirm addressing, interface status, and operational connectivity.

### Static Routing

Static routing was implemented to establish communication between the four office networks.

A total of 20 static routes were configured and verified across the six routers.

Static routes were configured using the following Cisco IOS command structure:

```cisco
ip route <destination-network> <subnet-mask> <next-hop-address>
```

Routing decisions were based on the network topology and the next-hop router required to reach each remote office network.

Routing tables were examined to verify the presence of directly connected networks, local interface addresses, and configured static routes.

### Routing Table Verification

| Route Category | Verified Entries |
|---|---:|
| Directly Connected Routes | 18 |
| Local Routes | 18 |
| Static Routes | 20 |
| Total Routing Table Entries Across All Routers | 56 |

The routing infrastructure was successfully validated through routing table inspection, end-to-end connectivity testing, and traceroute analysis.

### Switch Configuration

Six Cisco switches were deployed to provide Ethernet connectivity between end-user workstations and their respective office routers.

Switch configuration tasks included:

- Configuring unique device hostnames.
- Verifying active physical interfaces.
- Configuring interface descriptions.
- Disabling unused physical interfaces.
- Configuring basic privileged EXEC password protection.
- Saving device configurations.
- Examining dynamically learned MAC address table entries.

Switching functionality was verified through local network connectivity testing and MAC address table analysis.

## Network Security and Infrastructure Management

Basic infrastructure security and administrative practices were implemented across the network.

| Configuration | Status |
|---|---|
| Unique Router and Switch Hostnames | Completed |
| Privileged EXEC Password Protection | Completed |
| Basic Cisco IOS Password Encryption | Completed |
| Active Interface Descriptions | Completed |
| Unused Interface Shutdown | Completed |
| Startup Configuration Persistence | Completed |

The following Cisco IOS commands were used during applicable configuration tasks:

```cisco
hostname <device-name>
enable password <password>
service password-encryption
description <interface-description>
shutdown
copy running-config startup-config
```

The password encryption configuration used in this project provides basic password obfuscation through Cisco IOS Type 7 encoding. Type 7 encoding is reversible and is not considered strong password protection.

Stronger authentication and password storage mechanisms will be incorporated into future projects.

No production credentials are used in this simulated environment.

## Troubleshooting and Corrective Actions

### Issue 1: Incorrect Workstation Subnet Masks

**Problem**

Some workstations initially had subnet masks that did not match the intended /24 network design.

Certain IPv4 addresses were automatically associated with traditional classful subnet masks, resulting in incorrect workstation configurations.

**Resolution**

Workstation IPv4 configurations were reviewed, and incorrect subnet masks were manually corrected to 255.255.255.0.

**Verification**

Workstation addressing was rechecked, followed by local and remote network connectivity testing.

**Lesson Learned**

Subnet masks must be explicitly verified during device configuration rather than relying on automatically populated addressing values.

### Issue 2: Initial Packet Loss During Connectivity Testing

**Problem**

Initial connectivity tests between certain office workstations experienced partial packet loss.

The affected tests included:

- PC9 to PC13
- PC13 to PC17

**Resolution**

Connectivity tests were repeated to determine whether packet loss represented a persistent network issue.

**Verification**

Subsequent tests achieved successful replies for all transmitted ICMP echo requests, resulting in 0% packet loss.

**Lesson Learned**

Initial packet loss can occur during address resolution and other network initialization processes. Repeated testing helps distinguish temporary behavior from persistent connectivity problems.

ARP resolution was considered a possible explanation, although the exact cause was not independently confirmed through packet capture.

### Issue 3: Device Hostname Inconsistencies

**Problem**

During the final infrastructure audit, certain switches retained their default Cisco IOS hostname despite having customized display names within Cisco Packet Tracer.

**Resolution**

The affected switch hostnames were corrected through the Cisco IOS command-line interface.

**Verification**

Device configurations were reviewed again to confirm that the configured hostnames matched the intended device naming convention.

The updated configurations were saved.

**Lesson Learned**

Cisco Packet Tracer display names and Cisco IOS hostnames must be verified independently.

## Network Testing and Verification

A structured verification process was conducted to validate the functionality of the completed network.

### Local Network Connectivity

Local connectivity testing was performed to verify communication between workstations and devices within their respective office networks.

| Test Category | Result |
|---|---|
| Local Network Ping Tests | 10/10 Passed |
| Final Packet Loss | 0% |

### Inter-Office Connectivity

Connectivity between all four office locations was tested using ICMP echo requests.

Bidirectional testing was performed to confirm that traffic could successfully reach remote office networks and receive responses.

| Source Office | Destination Office | Result |
|---|---|---|
| Atlanta | Charlotte | Passed |
| Charlotte | Atlanta | Passed |
| Atlanta | Birmingham | Passed |
| Birmingham | Atlanta | Passed |
| Atlanta | Nashville | Passed |
| Nashville | Atlanta | Passed |
| Charlotte | Birmingham | Passed |
| Birmingham | Charlotte | Passed |
| Charlotte | Nashville | Passed |
| Nashville | Charlotte | Passed |
| Birmingham | Nashville | Passed |
| Nashville | Birmingham | Passed |

All 12 inter-office connectivity tests achieved 0% packet loss during final verification.

### Traceroute Analysis

Traceroute was used to examine the routing paths between office networks and verify that traffic followed the expected routing infrastructure.

| Source | Destination | Observed Router Path | Result |
|---|---|---|---|
| Atlanta | Charlotte | R1ATL > R2Char | Passed |
| Atlanta | Birmingham | R1ATL > R5Connector > R3Birm | Passed |
| Atlanta | Nashville | R1ATL > R5Connector > R6Connector > R4Nash | Passed |
| Charlotte | Birmingham | R2Char > R6Connector > R5Connector > R3Birm | Passed |
| Charlotte | Nashville | R2Char > R6Connector > R4Nash | Passed |
| Birmingham | Nashville | R3Birm > R4Nash | Passed |

All six traceroute tests successfully reached their intended destinations.

### MAC Address Table Analysis

MAC address tables were examined on all six switches to verify dynamic MAC address learning and Ethernet frame forwarding behavior.

| Switch | Observed MAC Address Table Entries |
|---|---:|
| ATLSW1 | 10 |
| ATLSW2 | 10 |
| CharlotteSW3 | 5 |
| BirmSW4 | 3 |
| BirmSW5 | 6 |
| NashSW6 | 5 |
| Total Observed Entries | 39 |

The analysis demonstrated how switches associate learned source MAC addresses with physical interfaces.

Inter-switch connections were observed learning multiple MAC addresses through a single physical interface, representing devices reachable through another switch.

The total represents observed table entries across all switches rather than 39 unique network devices.

### ARP Cache Analysis

ARP caches were examined on representative workstations from each office location.

| Workstation | Office | Observed ARP Entries |
|---|---|---:|
| PC6 | Atlanta | 8 |
| PC9 | Charlotte | 4 |
| PC13 | Birmingham | 4 |
| PC17 | Nashville | 4 |
| Total Observed Entries | | 20 |

Default gateway MAC addresses were cross-referenced against switch MAC address tables to verify local Layer 2 connectivity.

The analysis demonstrated that workstations use ARP to resolve local IPv4 addresses to MAC addresses.

When communicating with remote networks, workstations forward Ethernet frames to the MAC address of their default gateway rather than resolving the MAC address of the remote destination.

### Verification Commands

The following commands were used throughout the implementation and verification process.

| Command | Purpose |
|---|---|
| show ip interface brief | Verify interface addressing and status |
| show interfaces | Examine physical and operational interface information |
| show ip route | Examine router routing tables |
| show running-config | Review active device configurations |
| show mac address-table | Examine learned switch MAC addresses |
| ping | Verify network connectivity |
| tracert | Examine packet routing paths |
| arp -a | Examine workstation ARP caches |
| ipconfig | Verify workstation IPv4 configurations |
| write memory | Save active device configurations |

## Final Project Acceptance

The completed network was reviewed against the established project objectives.

| Acceptance Requirement | Result |
|---|---|
| Physical Network Topology | Passed |
| IPv4 Addressing and Subnetting | Passed |
| Router Interface Configuration | Passed |
| Static Routing | Passed |
| Local Network Connectivity | Passed |
| Inter-Office Connectivity | Passed |
| Routing Table Verification | Passed |
| Traceroute Verification | Passed |
| MAC Address Table Analysis | Passed |
| ARP Cache Analysis | Passed |
| Device Hostname Standardization | Passed |
| Basic Device Security | Passed |
| Interface Documentation | Passed |
| Unused Interface Shutdown | Passed |
| Configuration Persistence | Passed |
| Completed Packet Tracer File | Passed |

Final acceptance was based on submitted verification evidence and configuration confirmations.

## Project Limitations and Future Improvements

This project was intentionally scoped around foundational networking concepts covered during my ongoing CCNA studies.

The following capabilities were deferred or identified as opportunities for future development:

- Switch management IPv4 addressing
- Console authentication
- Stronger password protection using enable secret
- Secure remote device management
- VLAN segmentation and trunking
- Inter-VLAN routing
- Dynamic routing protocols
- Access control lists
- Network redundancy and automated failover
- DHCP services
- Centralized network monitoring and logging

These capabilities will be incorporated into future independent network engineering projects as my technical knowledge develops.

## Key Skills Demonstrated

- Independent enterprise network design
- Business requirement interpretation
- IPv4 addressing and subnetting
- Cisco IOS configuration
- Static route implementation
- Ethernet switching
- Router and switch interface management
- Basic infrastructure security
- Network troubleshooting
- Routing table analysis
- MAC address table analysis
- ARP cache analysis
- ICMP connectivity testing
- Traceroute analysis
- Configuration management
- Technical documentation

## Lessons Learned

This project strengthened my understanding of how individual networking concepts work together within a larger infrastructure environment.

Designing and implementing the network independently required me to consider addressing, routing decisions, physical connectivity, device configurations, and verification procedures as interconnected responsibilities.

The project also reinforced the importance of systematic troubleshooting, accurate documentation, configuration consistency, and validating network functionality beyond successful connectivity tests.

## Conclusion

NET-001 successfully achieved its primary objective of establishing a functional multi-site corporate network connecting four simulated office locations.

The completed infrastructure supports communication between all four office networks through a manually configured static routing architecture.

Final connectivity testing, routing table inspection, traceroute analysis, MAC address table verification, and ARP cache examination demonstrated that the network operated as intended within the defined project scope.

This project represents the first completed assignment in my independent Enterprise Network Engineering Simulations portfolio.

## Author

**Julius Dixon**

Bachelor of Science in Cybersecurity | Kennesaw State University

Cisco Certified Network Associate (CCNA) - In Progress

[LinkedIn](https://www.linkedin.com/in/julius-dixon-260778259/) | [CCNA Networking Labs](https://github.com/juliusd04/CCNA-Networking-Labs)

## Disclaimer

Apex Technologies is a fictional organization created for educational and professional development purposes.

This project was independently implemented in Cisco Packet Tracer and does not represent a production enterprise network or professional employment.
## Supporting Technical Documentation

| Document | Description |
|---|---|
| [Business Requirements](requirements/Business-Requirements.md) | Business objectives, technical requirements, and acceptance criteria |
| [IPv4 Addressing Plan](configurations/IP-Addressing-Plan.md) | Network inventory, interface assignments, and workstation addressing |
| [Static Routing Plan](configurations/Static-Routing-Plan.md) | Static route configurations, next-hop assignments, and routing paths |
| [Network Verification Report](verification/Network-Verification.md) | Testing results, troubleshooting, and final technical acceptance |

## Implementation and Verification Evidence

A total of 69 supporting screenshots were collected throughout the implementation and evaluation process.

| Screenshot Category | Description |
|---|---|
| [Network Topology](Screenshots/01-Network-Topology/) | Physical network design and office infrastructure |
| [Interface Configuration](Screenshots/02-Interface-Configuration/) | Router and switch interface configurations |
| [IPv4 Addressing](Screenshots/03-IPv4-Addressing/) | Workstation addressing and subnet mask verification |
| [Static Routing](Screenshots/04-Static-Routing/) | Static route configurations and routing tables |
| [Connectivity Testing](Screenshots/05-Connectivity-Testing/) | Local and inter-office ping tests and traceroute results |
| [Switching and ARP](Screenshots/06-Switching-and-ARP/) | MAC address tables and ARP cache analysis |
| [Security and Final Audit](Screenshots/07-Security-and-Final-Audit/) | Device security configurations and final infrastructure review |

Password information has been redacted from the published screenshots.

## Cisco Packet Tracer Project File

The completed network implementation is available for download and independent inspection.

[Download the completed NET-001 Packet Tracer project](NET-001%20-%20Apex%20Technologies%20Multi-Site%20Network%20COMPLETED%20COMPLETED.pkt?raw=true)

Cisco Packet Tracer is required to open and interact with the project file.
