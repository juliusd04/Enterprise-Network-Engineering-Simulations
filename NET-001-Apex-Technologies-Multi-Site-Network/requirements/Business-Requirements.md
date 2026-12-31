# NET-001 | Business Requirements

## 1. Project Information

| Field | Details |
|---|---|
| Project ID | NET-001 |
| Project Name | Multi-Site Corporate Network Deployment |
| Organization | Apex Technologies (Simulated) |
| Department | IT Infrastructure |
| Assigned Engineer | Julius Dixon |
| Project Start Date | December 28, 2026 |
| Project Completion Date | December 31, 2026 |
| Project Status | Completed and Accepted |

## 2. Business Background

Apex Technologies requires a functional corporate network connecting four geographically separated office locations.

The organization requires reliable communication between its offices, properly configured local network infrastructure, and standardized network device configurations.

The IT Infrastructure Department has assigned the Network Engineer responsibility for designing, implementing, troubleshooting, and validating the proposed network solution.

## 3. Business Objectives

- Establish network connectivity across all four office locations.
- Support communication between local and remote workstations.
- Establish an organized IPv4 addressing structure.
- Implement routing between geographically separated office networks.
- Apply consistent network infrastructure configurations.
- Implement foundational network device security.
- Provide technical documentation and verification evidence.
- Deliver a functional Cisco Packet Tracer implementation.

## 4. Office Locations

| Office | State | Required Workstations |
|---|---|---:|
| Atlanta | Georgia | 8 |
| Charlotte | North Carolina | 4 |
| Birmingham | Alabama | 4 |
| Nashville | Tennessee | 4 |
| Total | | 20 |

Each office must operate within its own IPv4 local area network while maintaining connectivity with the other office locations.

## 5. Infrastructure Requirements

| Equipment | Model | Quantity |
|---|---|---:|
| Router | Cisco 2911 | 6 |
| Switch | Cisco 2960-24TT | 6 |
| End-User Workstation | Packet Tracer PC | 20 |
| Total Devices | | 32 |

Four routers must provide connectivity for the individual office locations.

Two additional routers must provide transit connectivity within the corporate routing infrastructure.

## 6. Technical Requirements

### BR-001: Physical Network Design

- Develop a functional multi-site network topology.
- Deploy the required routers, switches, and workstations.
- Establish appropriate physical connections between network devices.
- Organize and label the topology to distinguish office locations.
- Ensure that required physical interfaces are operational.

### BR-002: IPv4 Addressing

- Implement a separate IPv4 network for each office.
- Implement dedicated IPv4 transit networks between interconnected routers.
- Utilize /24 subnet masks throughout the network.
- Assign unique IPv4 addresses to applicable interfaces and workstations.
- Configure appropriate default gateways on all workstations.
- Prevent overlapping networks and duplicate IPv4 addresses.

The completed addressing design must support four office LANs and seven router transit networks.

### BR-003: Routing

- Implement static routing throughout the corporate network.
- Configure routes required to reach remote office networks.
- Ensure that next-hop addresses correspond to reachable neighboring routers.
- Verify routing configurations using Cisco IOS routing tables.
- Establish bidirectional communication between all office locations.

Dynamic routing protocols are outside the scope of this assignment.

### BR-004: Ethernet Switching

- Provide Ethernet connectivity for all office workstations.
- Establish functional switch-to-router and switch-to-switch connections where applicable.
- Verify operational switch interfaces.
- Verify dynamic MAC address learning.
- Confirm local network communication.

### BR-005: Infrastructure Configuration

- Assign unique and descriptive hostnames to all routers and switches.
- Configure descriptions on active infrastructure interfaces.
- Enable interfaces required for network operation.
- Administratively disable unused physical interfaces.
- Save running configurations to startup configurations.

### BR-006: Basic Device Security

- Implement privileged EXEC password protection.
- Enable basic Cisco IOS password encryption.
- Restrict unnecessary physical interface availability through administrative shutdown.

Additional authentication and secure remote management capabilities are subject to the approved project scope.

### BR-007: Network Testing

Perform structured verification of the completed infrastructure, including:

- Router interface status verification.
- Workstation IPv4 configuration verification.
- Local network connectivity testing.
- Bidirectional inter-office connectivity testing.
- Routing table inspection.
- Traceroute analysis.
- Switch MAC address table inspection.
- Workstation ARP cache inspection.

Any identified configuration or connectivity issues must be investigated and resolved before final project acceptance.

### BR-008: Technical Documentation

Provide documentation covering:

- Network topology.
- IPv4 addressing assignments.
- Routing configurations.
- Infrastructure configurations.
- Troubleshooting and corrective actions.
- Network testing and verification results.
- Supporting implementation screenshots.
- Completed Cisco Packet Tracer project file.

## 7. Project Constraints

The assignment is designed to evaluate independent application of foundational networking concepts.

The Network Engineer is responsible for developing the implementation without relying on a predetermined step-by-step configuration guide.

The project must be completed within Cisco Packet Tracer using technologies appropriate to the defined assignment scope.

Advanced routing, switching, security, and infrastructure management technologies are reserved for future assignments.

## 8. Approved Requirement Changes

During project implementation, the following adjustments were approved by simulated IT Infrastructure management.

| Requirement | Approved Adjustment |
|---|---|
| GigabitEthernet Uplinks | 100 Mbps FastEthernet uplinks accepted where applicable |
| Interface Speed and Duplex | Automatic negotiation accepted |
| IPv4 Addressing Conventions | Approved addressing convention exceptions accepted |
| Switch Management IPv4 Addressing | Deferred |
| SSH and Telnet Configuration | Deferred |
| Console Authentication | Deferred |
| Stronger Password Protection | Identified as a future improvement |

These adjustments allowed the project to remain aligned with its foundational networking objectives while preserving the required network functionality.

Deferred requirements were excluded from the final acceptance criteria.

## 9. Acceptance Criteria

| Requirement | Acceptance Criteria | Final Status |
|---|---|---|
| BR-001 | Functional physical network topology | Passed |
| BR-002 | Correct IPv4 addressing and subnetting | Passed |
| BR-003 | Functional static routing between offices | Passed |
| BR-004 | Operational Ethernet switching | Passed |
| BR-005 | Standardized infrastructure configurations | Passed |
| BR-006 | Basic device security implemented | Passed |
| BR-007 | Successful network testing and verification | Passed |
| BR-008 | Technical implementation and supporting evidence collected | Passed |

## 10. Final Technical Acceptance

The completed NET-001 network was reviewed against the established business requirements and approved technical scope.

The implementation successfully established connectivity between all four office locations and satisfied the applicable infrastructure configuration, routing, switching, security, and verification requirements.

Final technical acceptance was granted on December 31, 2026.

Acceptance was based on supporting screenshots, observed verification results, and engineer confirmations.

Portfolio documentation was prepared following technical acceptance.

## Disclaimer

Apex Technologies is a fictional organization.

The business requirements, assigned engineering role, management reviews, and project acceptance process are simulated for educational and professional development purposes.
