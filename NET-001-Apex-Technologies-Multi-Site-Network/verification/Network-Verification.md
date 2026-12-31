# NET-001 | Network Verification Report

## 1. Report Information

| Field | Details |
|---|---|
| Project ID | NET-001 |
| Project Name | Multi-Site Corporate Network Deployment |
| Organization | Apex Technologies (Simulated) |
| Assigned Engineer | Julius Dixon |
| Verification Completion Date | December 31, 2026 |
| Final Technical Status | Accepted |
| Testing Environment | Cisco Packet Tracer |

## 2. Verification Objectives

The purpose of network verification was to confirm that the completed infrastructure satisfied the established business requirements and technical objectives.

Verification focused on the following areas:

- Physical network topology
- Router and switch interface configurations
- IPv4 addressing and subnet masks
- Static routing functionality
- Local network connectivity
- Inter-office connectivity
- Packet routing paths
- Ethernet switching and MAC address learning
- ARP behavior
- Basic infrastructure security
- Configuration persistence

## 3. Verification Methodology

Testing was conducted progressively throughout the implementation rather than relying exclusively on final connectivity tests.

The verification process consisted of the following stages:

1. Physical topology inspection
2. Router interface verification
3. IPv4 addressing verification
4. Switch interface verification
5. Local network connectivity testing
6. Routing table verification
7. Inter-office connectivity testing
8. Traceroute analysis
9. MAC address table and ARP cache analysis
10. Final infrastructure configuration audit
11. Configuration persistence confirmation

Configuration issues identified during verification were corrected and applicable tests were repeated.

## 4. Verification Summary

| Verification Category | Result |
|---|---|
| Office Locations Connected | 4/4 |
| Routers Configured | 6/6 |
| Switches Configured | 6/6 |
| Workstations Configured | 20/20 |
| IPv4 Networks Implemented | 11 |
| Local Network Ping Tests | 10/10 Passed |
| Inter-Office Ping Tests | 12/12 Passed |
| Total Final Ping Tests | 22/22 Passed |
| Traceroute Tests | 6/6 Passed |
| Final Ping Test Packet Loss | 0% |
| Switch MAC Address Tables Examined | 6/6 |
| Representative Workstation ARP Caches Examined | 4/4 |
| Device Configuration Persistence | 12/12 Confirmed |
| Supporting Screenshots Collected | 69 |

The connectivity totals represent the recorded test cases rather than exhaustive testing between every possible workstation pair.

## 5. Physical Infrastructure Verification

The physical topology was inspected to confirm that the required network infrastructure was deployed and interconnected.

| Location | Routers | Switches | Workstations | Result |
|---|---:|---:|---:|---|
| Atlanta | 1 | 2 | 8 | Passed |
| Charlotte | 1 | 1 | 4 | Passed |
| Birmingham | 1 | 2 | 4 | Passed |
| Nashville | 1 | 1 | 4 | Passed |
| Transit Infrastructure | 2 | 0 | 0 | Passed |
| Total | 6 | 6 | 20 | Passed |

The completed topology contains 32 devices distributed across four office locations and the supporting transit infrastructure.

## 6. Router Interface Verification

Router interfaces were examined to verify IPv4 addressing and operational status.

The primary verification command was:

```cisco
show ip interface brief
```

Additional interface and configuration information was examined using:

```cisco
show interfaces
show running-config
```

### Router Interface Results

| Router | Configured IPv4 Interfaces | Result |
|---|---:|---|
| R1ATL | 3 | Passed |
| R2Char | 3 | Passed |
| R3Birm | 3 | Passed |
| R4Nash | 3 | Passed |
| R5Connector | 3 | Passed |
| R6Connector | 3 | Passed |
| Total | 18 | Passed |

Required router interfaces were verified to be operational and configured with their intended IPv4 addresses.

Detailed interface addressing is available in the IPv4 Addressing Plan.

## 7. Workstation Addressing Verification

Workstation IPv4 configurations were reviewed to confirm:

- Correct IPv4 addresses
- Correct subnet masks
- Correct default gateways
- Appropriate network assignments
- Unique host addresses

The following command was used where applicable:

```text
ipconfig
```

The Cisco Packet Tracer IP Configuration interface was also used to review and correct workstation settings.

### Workstation Addressing Results

| Office | Workstations | Network | Result |
|---|---:|---|---|
| Atlanta | 8 | 172.16.40.0/24 | Passed |
| Charlotte | 4 | 192.168.75.0/24 | Passed |
| Birmingham | 4 | 10.20.30.0/24 | Passed |
| Nashville | 4 | 172.30.60.0/24 | Passed |

All 20 workstations were configured within their intended office networks.

### Corrective Maintenance

During initial configuration, some workstations had automatically populated subnet masks that did not match the intended /24 addressing design.

The incorrect subnet masks were manually corrected to 255.255.255.0.

Addressing configurations and network connectivity were subsequently rechecked.

Final result: Passed.

## 8. Switch Interface Verification

All six switches were examined to verify physical interface configuration and Ethernet connectivity.

| Switch | Location | Result |
|---|---|---|
| ATLSW1 | Atlanta | Passed |
| ATLSW2 | Atlanta | Passed |
| CharlotteSW3 | Charlotte | Passed |
| BirmSW4 | Birmingham | Passed |
| BirmSW5 | Birmingham | Passed |
| NashSW6 | Nashville | Passed |

Verification included:

- Active workstation connections
- Router uplink connections
- Inter-switch connections
- Interface operational status
- Interface descriptions
- Unused interface administrative shutdown

Final interface descriptions and unused interface shutdown were also confirmed by the implementing engineer.

## 9. Local Network Connectivity Testing

Local connectivity tests were performed before inter-office testing to establish that individual office LANs were functioning correctly.

ICMP echo requests were used to verify connectivity between selected local devices.

| Test Category | Result |
|---|---|
| Atlanta LAN Connectivity | Passed |
| Charlotte LAN Connectivity | Passed |
| Birmingham LAN Connectivity | Passed |
| Nashville LAN Connectivity | Passed |
| Total Recorded Local Ping Tests | 10/10 Passed |
| Final Packet Loss | 0% |

Successful local connectivity established that workstation addressing, Ethernet switching, and applicable local gateway connectivity were functioning.

## 10. Routing Table Verification

Routing tables were examined on all six routers using:

```cisco
show ip route
```

Verification focused on directly connected networks, local interface addresses, and manually configured static routes.

### Routing Table Inventory

| Router | Connected Routes | Local Routes | Static Routes |
|---|---:|---:|---:|
| R1ATL | 3 | 3 | 3 |
| R2Char | 3 | 3 | 3 |
| R3Birm | 3 | 3 | 3 |
| R4Nash | 3 | 3 | 3 |
| R5Connector | 3 | 3 | 4 |
| R6Connector | 3 | 3 | 4 |
| Total | 18 | 18 | 20 |

The routing inventory contains 56 entries across the six individual routing tables.

The routing infrastructure successfully supported communication between the four office LANs.

Detailed next-hop assignments are documented in the Static Routing Plan.

## 11. Inter-Office Connectivity Testing

Bidirectional connectivity testing was conducted between representative workstations at each office location.

### Representative Test Workstations

| Workstation | Office | IPv4 Address |
|---|---|---|
| PC6 | Atlanta | 172.16.40.6 |
| PC9 | Charlotte | 192.168.75.9 |
| PC13 | Birmingham | 10.20.30.13 |
| PC17 | Nashville | 172.30.60.17 |

### Inter-Office Test Matrix

| Test ID | Source Office | Destination Office | Final Packet Loss | Result |
|---|---|---|---:|---|
| IC-01 | Atlanta | Charlotte | 0% | Passed |
| IC-02 | Charlotte | Atlanta | 0% | Passed |
| IC-03 | Atlanta | Birmingham | 0% | Passed |
| IC-04 | Birmingham | Atlanta | 0% | Passed |
| IC-05 | Atlanta | Nashville | 0% | Passed |
| IC-06 | Nashville | Atlanta | 0% | Passed |
| IC-07 | Charlotte | Birmingham | 0% | Passed |
| IC-08 | Birmingham | Charlotte | 0% | Passed |
| IC-09 | Charlotte | Nashville | 0% | Passed |
| IC-10 | Nashville | Charlotte | 0% | Passed |
| IC-11 | Birmingham | Nashville | 0% | Passed |
| IC-12 | Nashville | Birmingham | 0% | Passed |

### Final Inter-Office Results

- Recorded test cases: 12
- Successful final test cases: 12
- Failed final test cases: 0
- Final test pass rate: 100%
- Final packet loss: 0%

Successful bidirectional testing confirmed functional forwarding and return routing paths between all four office networks.

## 12. Traceroute Verification

Traceroute testing was performed to examine packet forwarding paths through the routing infrastructure.

The following command was used from representative workstations:

```text
tracert <destination-ipv4-address>
```

### Traceroute Results

| Test ID | Source | Destination | Routers Traversed | Result |
|---|---|---|---:|---|
| TR-01 | PC6 | PC9 | 2 | Passed |
| TR-02 | PC6 | PC13 | 3 | Passed |
| TR-03 | PC6 | PC17 | 4 | Passed |
| TR-04 | PC9 | PC13 | 4 | Passed |
| TR-05 | PC9 | PC17 | 3 | Passed |
| TR-06 | PC13 | PC17 | 2 | Passed |

### Observed Routing Paths

| Source Office | Destination Office | Observed Router Path |
|---|---|---|
| Atlanta | Charlotte | R1ATL > R2Char |
| Atlanta | Birmingham | R1ATL > R5Connector > R3Birm |
| Atlanta | Nashville | R1ATL > R5Connector > R6Connector > R4Nash |
| Charlotte | Birmingham | R2Char > R6Connector > R5Connector > R3Birm |
| Charlotte | Nashville | R2Char > R6Connector > R4Nash |
| Birmingham | Nashville | R3Birm > R4Nash |

All six traceroute tests successfully reached their intended destinations.

Detailed hop-by-hop IPv4 addresses are documented in the Static Routing Plan.

## 13. MAC Address Table Verification

Switch MAC address tables were examined using:

```cisco
show mac address-table
```

The purpose of this verification was to examine dynamic MAC address learning and the relationship between learned MAC addresses and physical switch interfaces.

### Observed MAC Address Table Entries

| Switch | Observed Entries |
|---|---:|
| ATLSW1 | 10 |
| ATLSW2 | 10 |
| CharlotteSW3 | 5 |
| BirmSW4 | 3 |
| BirmSW5 | 6 |
| NashSW6 | 5 |
| Total | 39 |

These values represent observed table entries at the time of inspection rather than unique network devices.

Dynamic MAC address table entries may change as network traffic is generated and entries age out.

### Inter-Switch MAC Address Learning

| Switch | Interface | Observed Learned MAC Addresses |
|---|---|---:|
| ATLSW1 | FastEthernet0/6 | 5 |
| ATLSW2 | FastEthernet0/1 | 6 |
| BirmSW5 | FastEthernet0/3 | 4 |

Multiple MAC addresses were observed on individual inter-switch interfaces.

This behavior demonstrated how switches learn the addresses of devices reachable through another switch.

## 14. ARP Cache Verification

ARP caches were examined on representative workstations using:

```text
arp -a
```

The purpose of this verification was to examine IPv4-to-MAC address resolution within each office LAN.

### Observed ARP Entries

| Workstation | Office | Observed Entries |
|---|---|---:|
| PC6 | Atlanta | 8 |
| PC9 | Charlotte | 4 |
| PC13 | Birmingham | 4 |
| PC17 | Nashville | 4 |
| Total | | 20 |

### Default Gateway MAC Address Cross-Reference

| Office | Default Gateway | Observed Gateway MAC Address |
|---|---|---|
| Atlanta | 172.16.40.254 | 000b.be43.1801 |
| Charlotte | 192.168.75.254 | 0009.7c97.5a01 |
| Birmingham | 10.20.30.254 | 0001.427a.d301 |
| Nashville | 172.30.60.254 | 00d0.ff31.db01 |

The gateway MAC addresses observed in workstation ARP caches were cross-referenced against the corresponding switch MAC address tables.

### Key Observations

- Workstations resolved local IPv4 addresses to MAC addresses.
- Default gateway MAC addresses appeared in workstation ARP caches.
- Remote destination MAC addresses were not required for communication with remote office networks.
- Workstations forwarded traffic destined for remote networks to their local default gateway.
- Switches learned MAC addresses through observed Ethernet traffic.

These observations reinforced the relationship between Layer 2 Ethernet forwarding and Layer 3 IPv4 routing.

## 15. Additional Packet Tracer Experiment

During verification, an additional experiment was conducted by sending ICMP echo requests to the network address of each office LAN.

| Source | Destination | Requests Sent | Replies Observed |
|---|---|---:|---:|
| PC6 | 172.16.40.0 | 4 | 32 |
| PC9 | 192.168.75.0 | 4 | 16 |
| PC13 | 10.20.30.0 | 4 | 16 |
| PC17 | 172.30.60.0 | 4 | 16 |

Multiple devices responded to the requests within the simulated environment.

This behavior was useful for generating local network traffic and observing ARP and MAC address learning.

However, the .0 address is the network address for these /24 networks, while .255 is the conventional directed broadcast address.

The observed behavior may reflect simulator-specific or legacy broadcast handling and should not be assumed to occur consistently in production networks.

These experiments were excluded from the formal unicast connectivity test totals.

Individual host-address ping tests remain the primary method of verifying workstation reachability.

## 16. Troubleshooting and Corrective Actions

### Issue 1: Incorrect Workstation Subnet Masks

| Field | Details |
|---|---|
| Issue | Automatically populated subnet masks did not match the intended /24 design |
| Corrective Action | Manually corrected affected subnet masks |
| Verification | Addressing review and repeated connectivity testing |
| Final Status | Resolved |

### Issue 2: Initial ICMP Packet Loss

| Field | Details |
|---|---|
| Issue | Partial packet loss during initial connectivity testing |
| Corrective Action | Repeated connectivity tests and reviewed network behavior |
| Possible Explanation | Initial ARP resolution |
| Final Verification | Subsequent tests achieved 0% packet loss |
| Final Status | No persistent connectivity issue observed |

ARP resolution was considered a possible explanation for initial packet loss, but the exact cause was not independently confirmed through packet capture.

### Issue 3: Device Hostname Inconsistencies

| Field | Details |
|---|---|
| Issue | Certain switches retained default IOS hostnames despite customized Packet Tracer display names |
| Affected Devices | ATLSW1, ATLSW2, CharlotteSW3 |
| Corrective Action | Configured the intended IOS hostnames |
| Verification | Reviewed updated device configurations |
| Final Status | Resolved |

### Issue 4: Switch-Originated Remote Connectivity

Remote ping attempts from a Layer 2 switch were unsuccessful during additional testing.

Switch management IPv4 addressing had been deferred from the project scope.

The unsuccessful switch-originated tests were therefore not considered evidence of a failure in Layer 2 forwarding or workstation connectivity.

End-user connectivity testing remained successful.

## 17. Final Infrastructure Configuration Audit

All 12 infrastructure devices were reviewed or confirmed against the applicable configuration requirements.

| Configuration Requirement | Final Result |
|---|---|
| Unique IOS Hostnames | Passed |
| Privileged EXEC Password Protection | Passed |
| Basic Password Encryption | Passed |
| Active Interface Descriptions | Confirmed |
| Unused Interface Administrative Shutdown | Confirmed |
| Startup Configuration Persistence | Confirmed |

The final audit included reviewing device configurations and obtaining confirmation of completed administrative requirements.

Cisco IOS Type 7 password encoding was used for basic password obfuscation within the simulated environment.

This encoding is reversible and is not suitable as strong password protection in production environments.

## 18. Configuration Persistence Verification

Device configurations were saved using applicable Cisco IOS commands, including:

```cisco
write memory
```

The equivalent configuration save command is:

```cisco
copy running-config startup-config
```

### Configuration Persistence Status

| Device | Startup Configuration Saved |
|---|---|
| R1ATL | Confirmed |
| R2Char | Confirmed |
| R3Birm | Confirmed |
| R4Nash | Confirmed |
| R5Connector | Confirmed |
| R6Connector | Confirmed |
| ATLSW1 | Confirmed |
| ATLSW2 | Confirmed |
| CharlotteSW3 | Confirmed |
| BirmSW4 | Confirmed |
| BirmSW5 | Confirmed |
| NashSW6 | Confirmed |

Configuration persistence was accepted based on available save-command evidence and engineer confirmation for all 12 devices.

A complete device reload and post-reload verification exercise was not conducted as part of the recorded testing.

The completed Cisco Packet Tracer project file was also saved.

## 19. Verification Limitations

The following capabilities were outside the approved verification scope:

- Exhaustive connectivity testing between every workstation pair
- Universal reachability of remote router transit interfaces
- Switch management IPv4 connectivity
- Console authentication
- Secure remote device management
- Automated routing failover
- Dynamic routing protocol operation
- Network performance and throughput benchmarking
- Production-grade security validation

These limitations reflect the foundational scope of the project.

Successful verification demonstrates functionality within the simulated environment and does not constitute production readiness certification.

## 20. Final Acceptance Summary

| Verification Area | Final Status |
|---|---|
| Physical Infrastructure | Accepted |
| IPv4 Addressing | Accepted |
| Router Interfaces | Accepted |
| Switch Interfaces | Accepted |
| Local Network Connectivity | Accepted |
| Static Routing | Accepted |
| Inter-Office Connectivity | Accepted |
| Traceroute Verification | Accepted |
| MAC Address Learning | Accepted |
| ARP Behavior | Accepted |
| Basic Infrastructure Security | Accepted |
| Configuration Persistence | Accepted |
| Completed Packet Tracer File | Accepted |

Final technical acceptance was granted on December 31, 2026.

## 21. Conclusion

The completed NET-001 infrastructure successfully established communication between all four simulated office locations.

Verification extended beyond basic connectivity testing to include router interface inspection, routing table analysis, traceroute testing, switch MAC address table inspection, ARP cache examination, and final infrastructure configuration review.

Identified configuration discrepancies were corrected, and final connectivity tests demonstrated successful communication within the defined project scope.

The verification process reinforced the importance of systematic testing, evidence-based troubleshooting, configuration consistency, and technical documentation.

## 22. Document Information

- Project: NET-001
- Document: Network Verification Report
- Author: Julius Dixon
- Date: December 31, 2026
- Version: 1.0

## Related Documentation

- [Project Overview](../README.md)
- [Business Requirements](../requirements/Business-Requirements.md)
- [IPv4 Addressing Plan](../configurations/IP-Addressing-Plan.md)
- [Static Routing Plan](../configurations/Static-Routing-Plan.md)
