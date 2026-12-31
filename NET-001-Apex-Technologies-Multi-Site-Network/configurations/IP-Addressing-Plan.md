# NET-001 | IPv4 Addressing Plan

## 1. Overview

This document provides the IPv4 addressing assignments implemented throughout the Apex Technologies multi-site corporate network.

The addressing plan establishes separate local area networks for each office location and dedicated transit networks for communication between routers.

All networks utilize private IPv4 address space and /24 subnet masks.

## 2. Addressing Summary

| Metric | Quantity |
|---|---:|
| Office LANs | 4 |
| Router Transit Networks | 7 |
| Total IPv4 Networks | 11 |
| Configured Router Interfaces | 18 |
| Configured Workstations | 20 |
| Total Assigned IPv4 Addresses | 38 |
| Subnet Prefix Length | /24 |
| Subnet Mask | 255.255.255.0 |

## 3. Addressing Design

The addressing scheme was independently developed using private IPv4 address ranges.

The design incorporates address space from the following RFC 1918 private IPv4 blocks:

- 10.0.0.0/8
- 172.16.0.0/12
- 192.168.0.0/16

Each office and router interconnection was assigned a unique /24 network to prevent overlapping subnets and establish clearly defined network boundaries.

### Addressing Conventions

- Office default gateways use the last usable address (.254).
- Workstation host addresses correspond to their assigned device numbers.
- Router transit interfaces use host addresses .1 and .2.
- All configured IPv4 networks use a /24 subnet mask.
- Network and broadcast addresses are reserved and are not assigned to devices.
- Workstation IPv4 addresses are manually configured.

## 4. Network Inventory

### Office LAN Networks

| Network ID | Location | Network Address | Usable Host Range | Broadcast Address |
|---|---|---|---|---|
| LAN-01 | Atlanta | 172.16.40.0/24 | 172.16.40.1 - 172.16.40.254 | 172.16.40.255 |
| LAN-02 | Charlotte | 192.168.75.0/24 | 192.168.75.1 - 192.168.75.254 | 192.168.75.255 |
| LAN-03 | Birmingham | 10.20.30.0/24 | 10.20.30.1 - 10.20.30.254 | 10.20.30.255 |
| LAN-04 | Nashville | 172.30.60.0/24 | 172.30.60.1 - 172.30.60.254 | 172.30.60.255 |

### Router Transit Networks

| Network ID | Router Interconnection | Network Address | Broadcast Address |
|---|---|---|---|
| TRN-01 | R1ATL - R2Char | 10.40.8.0/24 | 10.40.8.255 |
| TRN-02 | R1ATL - R5Connector | 172.20.5.0/24 | 172.20.5.255 |
| TRN-03 | R2Char - R6Connector | 10.90.16.0/24 | 10.90.16.255 |
| TRN-04 | R5Connector - R6Connector | 192.168.200.0/24 | 192.168.200.255 |
| TRN-05 | R5Connector - R3Birm | 172.25.30.0/24 | 172.25.30.255 |
| TRN-06 | R6Connector - R4Nash | 10.15.70.0/24 | 10.15.70.255 |
| TRN-07 | R3Birm - R4Nash | 192.168.85.0/24 | 192.168.85.255 |

Network IDs are documentation identifiers used to simplify network inventory and referencing.

## 5. Router Interface Addressing

### R1ATL - Atlanta Office Router

| Interface | IPv4 Address | Subnet Mask | Connected Destination |
|---|---|---|---|
| GigabitEthernet0/0 | 172.16.40.254 | 255.255.255.0 | Atlanta LAN |
| GigabitEthernet0/1 | 10.40.8.1 | 255.255.255.0 | R2Char |
| GigabitEthernet0/2 | 172.20.5.1 | 255.255.255.0 | R5Connector |

### R2Char - Charlotte Office Router

| Interface | IPv4 Address | Subnet Mask | Connected Destination |
|---|---|---|---|
| GigabitEthernet0/0 | 192.168.75.254 | 255.255.255.0 | Charlotte LAN |
| GigabitEthernet0/1 | 10.90.16.2 | 255.255.255.0 | R6Connector |
| GigabitEthernet0/2 | 10.40.8.2 | 255.255.255.0 | R1ATL |

### R3Birm - Birmingham Office Router

| Interface | IPv4 Address | Subnet Mask | Connected Destination |
|---|---|---|---|
| GigabitEthernet0/0 | 10.20.30.254 | 255.255.255.0 | Birmingham LAN |
| GigabitEthernet0/1 | 172.25.30.2 | 255.255.255.0 | R5Connector |
| GigabitEthernet0/2 | 192.168.85.1 | 255.255.255.0 | R4Nash |

### R4Nash - Nashville Office Router

| Interface | IPv4 Address | Subnet Mask | Connected Destination |
|---|---|---|---|
| GigabitEthernet0/0 | 172.30.60.254 | 255.255.255.0 | Nashville LAN |
| GigabitEthernet0/1 | 10.15.70.2 | 255.255.255.0 | R6Connector |
| GigabitEthernet0/2 | 192.168.85.2 | 255.255.255.0 | R3Birm |

### R5Connector - Transit Router

| Interface | IPv4 Address | Subnet Mask | Connected Destination |
|---|---|---|---|
| GigabitEthernet0/0 | 172.20.5.2 | 255.255.255.0 | R1ATL |
| GigabitEthernet0/1 | 172.25.30.1 | 255.255.255.0 | R3Birm |
| GigabitEthernet0/2 | 192.168.200.1 | 255.255.255.0 | R6Connector |

### R6Connector - Transit Router

| Interface | IPv4 Address | Subnet Mask | Connected Destination |
|---|---|---|---|
| GigabitEthernet0/0 | 10.90.16.1 | 255.255.255.0 | R2Char |
| GigabitEthernet0/1 | 10.15.70.1 | 255.255.255.0 | R4Nash |
| GigabitEthernet0/2 | 192.168.200.2 | 255.255.255.0 | R5Connector |

## 6. Router Transit Interface Reference

This table provides a consolidated reference for both endpoints of each router interconnection.

| Network | Router A | Interface | IPv4 Address | Router B | Interface | IPv4 Address |
|---|---|---|---|---|---|---|
| 10.40.8.0/24 | R1ATL | G0/1 | 10.40.8.1 | R2Char | G0/2 | 10.40.8.2 |
| 172.20.5.0/24 | R1ATL | G0/2 | 172.20.5.1 | R5Connector | G0/0 | 172.20.5.2 |
| 10.90.16.0/24 | R2Char | G0/1 | 10.90.16.2 | R6Connector | G0/0 | 10.90.16.1 |
| 192.168.200.0/24 | R5Connector | G0/2 | 192.168.200.1 | R6Connector | G0/2 | 192.168.200.2 |
| 172.25.30.0/24 | R5Connector | G0/1 | 172.25.30.1 | R3Birm | G0/1 | 172.25.30.2 |
| 10.15.70.0/24 | R6Connector | G0/1 | 10.15.70.1 | R4Nash | G0/1 | 10.15.70.2 |
| 192.168.85.0/24 | R3Birm | G0/2 | 192.168.85.1 | R4Nash | G0/2 | 192.168.85.2 |

## 7. Workstation IPv4 Addressing

### Atlanta Office

Network: 172.16.40.0/24

| Workstation | IPv4 Address | Subnet Mask | Default Gateway |
|---|---|---|---|
| PC1 | 172.16.40.1 | 255.255.255.0 | 172.16.40.254 |
| PC2 | 172.16.40.2 | 255.255.255.0 | 172.16.40.254 |
| PC3 | 172.16.40.3 | 255.255.255.0 | 172.16.40.254 |
| PC4 | 172.16.40.4 | 255.255.255.0 | 172.16.40.254 |
| PC5 | 172.16.40.5 | 255.255.255.0 | 172.16.40.254 |
| PC6 | 172.16.40.6 | 255.255.255.0 | 172.16.40.254 |
| PC7 | 172.16.40.7 | 255.255.255.0 | 172.16.40.254 |
| PC8 | 172.16.40.8 | 255.255.255.0 | 172.16.40.254 |

### Charlotte Office

Network: 192.168.75.0/24

| Workstation | IPv4 Address | Subnet Mask | Default Gateway |
|---|---|---|---|
| PC9 | 192.168.75.9 | 255.255.255.0 | 192.168.75.254 |
| PC10 | 192.168.75.10 | 255.255.255.0 | 192.168.75.254 |
| PC11 | 192.168.75.11 | 255.255.255.0 | 192.168.75.254 |
| PC12 | 192.168.75.12 | 255.255.255.0 | 192.168.75.254 |

### Birmingham Office

Network: 10.20.30.0/24

| Workstation | IPv4 Address | Subnet Mask | Default Gateway |
|---|---|---|---|
| PC13 | 10.20.30.13 | 255.255.255.0 | 10.20.30.254 |
| PC14 | 10.20.30.14 | 255.255.255.0 | 10.20.30.254 |
| PC15 | 10.20.30.15 | 255.255.255.0 | 10.20.30.254 |
| PC16 | 10.20.30.16 | 255.255.255.0 | 10.20.30.254 |

### Nashville Office

Network: 172.30.60.0/24

| Workstation | IPv4 Address | Subnet Mask | Default Gateway |
|---|---|---|---|
| PC17 | 172.30.60.17 | 255.255.255.0 | 172.30.60.254 |
| PC18 | 172.30.60.18 | 255.255.255.0 | 172.30.60.254 |
| PC19 | 172.30.60.19 | 255.255.255.0 | 172.30.60.254 |
| PC20 | 172.30.60.20 | 255.255.255.0 | 172.30.60.254 |

## 8. Switch Management Addressing

| Switch | Location | Management IPv4 Address |
|---|---|---|
| ATLSW1 | Atlanta | Not configured |
| ATLSW2 | Atlanta | Not configured |
| CharlotteSW3 | Charlotte | Not configured |
| BirmSW4 | Birmingham | Not configured |
| BirmSW5 | Birmingham | Not configured |
| NashSW6 | Nashville | Not configured |

Switch management IPv4 addressing was deferred as an approved adjustment to the project scope.

The switches operate as Layer 2 devices and do not require management IPv4 addresses to perform Ethernet frame forwarding.

Management addressing and secure remote administration will be incorporated into future projects.

## 9. Address Allocation and Utilization

Each /24 network contains 256 total IPv4 addresses, including 254 usable host addresses.

### Office LAN Utilization

| Office | Usable Addresses | Assigned Addresses | Unassigned Addresses | Utilization |
|---|---:|---:|---:|---:|
| Atlanta | 254 | 9 | 245 | 3.54% |
| Charlotte | 254 | 5 | 249 | 1.97% |
| Birmingham | 254 | 5 | 249 | 1.97% |
| Nashville | 254 | 5 | 249 | 1.97% |
| Total | 1016 | 24 | 992 | 2.36% |

Assigned addresses include the workstations and office router default gateway.

### Transit Network Utilization

Each of the seven router transit networks contains two assigned IPv4 addresses.

| Metric | Value |
|---|---:|
| Transit Networks | 7 |
| Total Usable Addresses | 1778 |
| Assigned Addresses | 14 |
| Unassigned Addresses | 1764 |
| Address Utilization | 0.79% |

### Overall Address Utilization

| Metric | Value |
|---|---:|
| Total Networks | 11 |
| Total Usable Addresses | 2794 |
| Assigned Addresses | 38 |
| Unassigned Addresses | 2756 |
| Overall Utilization | 1.36% |

The low address utilization reflects the foundational /24 addressing approach used throughout this project.

Future implementations may incorporate smaller subnet sizes and variable length subnet masking to improve IPv4 address allocation efficiency.

## 10. Addressing Troubleshooting

During implementation, some workstations initially received automatically populated subnet masks that did not match the intended /24 addressing plan.

These configurations were manually corrected to 255.255.255.0.

Following corrective maintenance, workstation IPv4 configurations were reviewed and connectivity tests were performed to verify proper communication.

This reinforced the importance of manually validating IPv4 addresses, subnet masks, and default gateways during network deployment.

## 11. Addressing Verification

The following commands and tools were used to verify the addressing implementation.

| Command or Tool | Purpose |
|---|---|
| show ip interface brief | Verify router interface IPv4 addresses and operational status |
| show running-config | Review configured IPv4 addresses and subnet masks |
| show ip route | Verify directly connected and local routes |
| ipconfig | Verify workstation IPv4 configurations |
| ping | Validate local and remote network connectivity |
| tracert | Verify routing paths between office networks |
| arp -a | Verify local IPv4-to-MAC address resolution |
| Packet Tracer IP Configuration | Review and modify workstation addressing |

## 12. Final Addressing Status

| Verification Requirement | Status |
|---|---|
| Four Separate Office LANs | Passed |
| Seven Dedicated Transit Networks | Passed |
| Unique Router Interface Addresses | Passed |
| Unique Workstation Addresses | Passed |
| Correct Subnet Masks | Passed |
| Correct Default Gateways | Passed |
| Non-Overlapping IPv4 Networks | Passed |
| Local Network Connectivity | Passed |
| Inter-Office Connectivity | Passed |

The IPv4 addressing implementation successfully supported the completed multi-site corporate network.

## 13. Document Information

- Project: NET-001
- Document: IPv4 Addressing Plan
- Author: Julius Dixon
- Date: December 31, 2026
- Version: 1.0
- Status: Final

[Return to Project Overview](../README.md)
