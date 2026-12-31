# NET-001 | Static Routing Plan

## 1. Overview

Static routing was implemented throughout the Apex Technologies multi-site corporate network to establish communication between four geographically separated office LANs.

The routing infrastructure consists of six Cisco routers connected through seven dedicated IPv4 transit networks.

Each router was manually configured with the static routes necessary to reach remote office networks.

## 2. Routing Infrastructure Summary

| Metric | Quantity |
|---|---:|
| Total Routers | 6 |
| Office Routers | 4 |
| Transit Routers | 2 |
| Office LAN Networks | 4 |
| Router Transit Networks | 7 |
| Configured Static Routes | 20 |
| Directly Connected Route Entries | 18 |
| Local Route Entries | 18 |
| Total Route Entries Across All Routers | 56 |

## 3. Routing Design Objectives

- Establish connectivity between all four office networks.
- Configure appropriate next-hop addresses for remote destinations.
- Utilize directly connected router interconnections.
- Establish functional forward and return routing paths.
- Prevent routing loops and unreachable office networks.
- Verify routing functionality through routing table inspection.
- Validate routing paths through end-to-end connectivity testing.

## 4. Destination Network Reference

| Office | Destination Network | Subnet Mask |
|---|---|---|
| Atlanta | 172.16.40.0 | 255.255.255.0 |
| Charlotte | 192.168.75.0 | 255.255.255.0 |
| Birmingham | 10.20.30.0 | 255.255.255.0 |
| Nashville | 172.30.60.0 | 255.255.255.0 |

All office networks utilize a /24 subnet prefix.

## 5. Static Routing Configuration

Static routes were configured using the following Cisco IOS command structure:

```cisco
ip route <destination-network> <subnet-mask> <next-hop-address>
```

- Destination network identifies the remote IPv4 network.
- Subnet mask identifies the network portion of the destination address.
- Next-hop address identifies the neighboring router responsible for forwarding traffic toward the destination.

Office routers require three static routes because their respective office LANs are directly connected.

Transit routers require four static routes because none of the office LANs are directly connected to them.

## 6. Router Static Route Assignments

### R1ATL - Atlanta Office Router

Directly connected networks:

- 172.16.40.0/24
- 10.40.8.0/24
- 172.20.5.0/24

| Destination | Destination Network | Next-Hop Address | Next-Hop Router |
|---|---|---|---|
| Charlotte | 192.168.75.0/24 | 10.40.8.2 | R2Char |
| Birmingham | 10.20.30.0/24 | 172.20.5.2 | R5Connector |
| Nashville | 172.30.60.0/24 | 172.20.5.2 | R5Connector |

Static route configuration:

```cisco
ip route 192.168.75.0 255.255.255.0 10.40.8.2
ip route 10.20.30.0 255.255.255.0 172.20.5.2
ip route 172.30.60.0 255.255.255.0 172.20.5.2
```

Total static routes: 3

### R2Char - Charlotte Office Router

Directly connected networks:

- 192.168.75.0/24
- 10.40.8.0/24
- 10.90.16.0/24

| Destination | Destination Network | Next-Hop Address | Next-Hop Router |
|---|---|---|---|
| Atlanta | 172.16.40.0/24 | 10.40.8.1 | R1ATL |
| Birmingham | 10.20.30.0/24 | 10.90.16.1 | R6Connector |
| Nashville | 172.30.60.0/24 | 10.90.16.1 | R6Connector |

Static route configuration:

```cisco
ip route 172.16.40.0 255.255.255.0 10.40.8.1
ip route 10.20.30.0 255.255.255.0 10.90.16.1
ip route 172.30.60.0 255.255.255.0 10.90.16.1
```

Total static routes: 3

### R3Birm - Birmingham Office Router

Directly connected networks:

- 10.20.30.0/24
- 172.25.30.0/24
- 192.168.85.0/24

| Destination | Destination Network | Next-Hop Address | Next-Hop Router |
|---|---|---|---|
| Atlanta | 172.16.40.0/24 | 172.25.30.1 | R5Connector |
| Charlotte | 192.168.75.0/24 | 172.25.30.1 | R5Connector |
| Nashville | 172.30.60.0/24 | 192.168.85.2 | R4Nash |

Static route configuration:

```cisco
ip route 172.16.40.0 255.255.255.0 172.25.30.1
ip route 192.168.75.0 255.255.255.0 172.25.30.1
ip route 172.30.60.0 255.255.255.0 192.168.85.2
```

Total static routes: 3

### R4Nash - Nashville Office Router

Directly connected networks:

- 172.30.60.0/24
- 10.15.70.0/24
- 192.168.85.0/24

| Destination | Destination Network | Next-Hop Address | Next-Hop Router |
|---|---|---|---|
| Atlanta | 172.16.40.0/24 | 10.15.70.1 | R6Connector |
| Charlotte | 192.168.75.0/24 | 10.15.70.1 | R6Connector |
| Birmingham | 10.20.30.0/24 | 192.168.85.1 | R3Birm |

Static route configuration:

```cisco
ip route 172.16.40.0 255.255.255.0 10.15.70.1
ip route 192.168.75.0 255.255.255.0 10.15.70.1
ip route 10.20.30.0 255.255.255.0 192.168.85.1
```

Total static routes: 3

### R5Connector - Transit Router

Directly connected networks:

- 172.20.5.0/24
- 172.25.30.0/24
- 192.168.200.0/24

| Destination | Destination Network | Next-Hop Address | Next-Hop Router |
|---|---|---|---|
| Atlanta | 172.16.40.0/24 | 172.20.5.1 | R1ATL |
| Charlotte | 192.168.75.0/24 | 192.168.200.2 | R6Connector |
| Birmingham | 10.20.30.0/24 | 172.25.30.2 | R3Birm |
| Nashville | 172.30.60.0/24 | 192.168.200.2 | R6Connector |

Static route configuration:

```cisco
ip route 172.16.40.0 255.255.255.0 172.20.5.1
ip route 192.168.75.0 255.255.255.0 192.168.200.2
ip route 10.20.30.0 255.255.255.0 172.25.30.2
ip route 172.30.60.0 255.255.255.0 192.168.200.2
```

Total static routes: 4

### R6Connector - Transit Router

Directly connected networks:

- 10.90.16.0/24
- 10.15.70.0/24
- 192.168.200.0/24

| Destination | Destination Network | Next-Hop Address | Next-Hop Router |
|---|---|---|---|
| Atlanta | 172.16.40.0/24 | 192.168.200.1 | R5Connector |
| Charlotte | 192.168.75.0/24 | 10.90.16.2 | R2Char |
| Birmingham | 10.20.30.0/24 | 192.168.200.1 | R5Connector |
| Nashville | 172.30.60.0/24 | 10.15.70.2 | R4Nash |

Static route configuration:

```cisco
ip route 172.16.40.0 255.255.255.0 192.168.200.1
ip route 192.168.75.0 255.255.255.0 10.90.16.2
ip route 10.20.30.0 255.255.255.0 192.168.200.1
ip route 172.30.60.0 255.255.255.0 10.15.70.2
```

Total static routes: 4

Documentation note: R6Connector next-hop assignments are reconstructed from the addressing plan and routing behavior and are pending a final screenshot cross-check.

## 7. Consolidated Routing Matrix

The following matrix identifies the next-hop address used by each router to reach each office network.

| Router | Atlanta | Charlotte | Birmingham | Nashville |
|---|---|---|---|---|
| R1ATL | Directly Connected | 10.40.8.2 | 172.20.5.2 | 172.20.5.2 |
| R2Char | 10.40.8.1 | Directly Connected | 10.90.16.1 | 10.90.16.1 |
| R3Birm | 172.25.30.1 | 172.25.30.1 | Directly Connected | 192.168.85.2 |
| R4Nash | 10.15.70.1 | 10.15.70.1 | 192.168.85.1 | Directly Connected |
| R5Connector | 172.20.5.1 | 192.168.200.2 | 172.25.30.2 | 192.168.200.2 |
| R6Connector | 192.168.200.1 | 10.90.16.2 | 192.168.200.1 | 10.15.70.2 |

## 8. Routing Table Inventory

Routing tables were examined using the following command:

```cisco
show ip route
```

The routing tables contained three relevant route types.

| Route Code | Route Type | Description |
|---|---|---|
| C | Connected | Network directly connected to an operational router interface |
| L | Local | IPv4 address assigned to the router interface itself |
| S | Static | Manually configured route to a destination network |

### Route Distribution

| Router | Connected Routes | Local Routes | Static Routes | Total Entries |
|---|---:|---:|---:|---:|
| R1ATL | 3 | 3 | 3 | 9 |
| R2Char | 3 | 3 | 3 | 9 |
| R3Birm | 3 | 3 | 3 | 9 |
| R4Nash | 3 | 3 | 3 | 9 |
| R5Connector | 3 | 3 | 4 | 10 |
| R6Connector | 3 | 3 | 4 | 10 |
| Total | 18 | 18 | 20 | 56 |

These totals represent route entries across individual routing tables rather than unique IPv4 networks.

## 9. End-to-End Routing Paths

Traceroute testing was performed between representative workstations at each office location.

### Atlanta to Charlotte

Source: PC6 - 172.16.40.6

Destination: PC9 - 192.168.75.9

```text
PC6
  |
R1ATL
  |
R2Char
  |
PC9
```

| Hop | IPv4 Address | Device |
|---:|---|---|
| 1 | 172.16.40.254 | R1ATL |
| 2 | 10.40.8.2 | R2Char |
| 3 | 192.168.75.9 | PC9 |

Result: Passed

### Atlanta to Birmingham

Source: PC6 - 172.16.40.6

Destination: PC13 - 10.20.30.13

```text
PC6
  |
R1ATL
  |
R5Connector
  |
R3Birm
  |
PC13
```

| Hop | IPv4 Address | Device |
|---:|---|---|
| 1 | 172.16.40.254 | R1ATL |
| 2 | 172.20.5.2 | R5Connector |
| 3 | 172.25.30.2 | R3Birm |
| 4 | 10.20.30.13 | PC13 |

Result: Passed

### Atlanta to Nashville

Source: PC6 - 172.16.40.6

Destination: PC17 - 172.30.60.17

```text
PC6
  |
R1ATL
  |
R5Connector
  |
R6Connector
  |
R4Nash
  |
PC17
```

| Hop | IPv4 Address | Device |
|---:|---|---|
| 1 | 172.16.40.254 | R1ATL |
| 2 | 172.20.5.2 | R5Connector |
| 3 | 192.168.200.2 | R6Connector |
| 4 | 10.15.70.2 | R4Nash |
| 5 | 172.30.60.17 | PC17 |

Result: Passed

### Charlotte to Birmingham

Source: PC9 - 192.168.75.9

Destination: PC13 - 10.20.30.13

```text
PC9
  |
R2Char
  |
R6Connector
  |
R5Connector
  |
R3Birm
  |
PC13
```

| Hop | IPv4 Address | Device |
|---:|---|---|
| 1 | 192.168.75.254 | R2Char |
| 2 | 10.90.16.1 | R6Connector |
| 3 | 192.168.200.1 | R5Connector |
| 4 | 172.25.30.2 | R3Birm |
| 5 | 10.20.30.13 | PC13 |

Result: Passed

### Charlotte to Nashville

Source: PC9 - 192.168.75.9

Destination: PC17 - 172.30.60.17

```text
PC9
  |
R2Char
  |
R6Connector
  |
R4Nash
  |
PC17
```

| Hop | IPv4 Address | Device |
|---:|---|---|
| 1 | 192.168.75.254 | R2Char |
| 2 | 10.90.16.1 | R6Connector |
| 3 | 10.15.70.2 | R4Nash |
| 4 | 172.30.60.17 | PC17 |

Result: Passed

### Birmingham to Nashville

Source: PC13 - 10.20.30.13

Destination: PC17 - 172.30.60.17

```text
PC13
  |
R3Birm
  |
R4Nash
  |
PC17
```

| Hop | IPv4 Address | Device |
|---:|---|---|
| 1 | 10.20.30.254 | R3Birm |
| 2 | 192.168.85.2 | R4Nash |
| 3 | 172.30.60.17 | PC17 |

Result: Passed

The routing path diagrams omit Layer 2 switches because switches do not appear as routing hops during traceroute testing.

## 10. Routing Path Summary

| Source | Destination | Routers Traversed | Result |
|---|---|---:|---|
| Atlanta | Charlotte | 2 | Passed |
| Atlanta | Birmingham | 3 | Passed |
| Atlanta | Nashville | 4 | Passed |
| Charlotte | Birmingham | 4 | Passed |
| Charlotte | Nashville | 3 | Passed |
| Birmingham | Nashville | 2 | Passed |

All six traceroute tests successfully reached their intended destinations.

Bidirectional ping testing also confirmed that functional return routing paths existed between all office networks.

## 11. Routing Verification

The following verification commands were used to evaluate the routing implementation.

| Command | Purpose |
|---|---|
| show ip route | Verify installed routing table entries |
| show ip interface brief | Verify router interface addressing and operational status |
| show running-config | Review manually configured static routes |
| ping | Verify destination reachability |
| tracert | Examine routing paths between workstations |

### Final Verification Results

| Verification Requirement | Result |
|---|---|
| Static Routes Configured Across Six Routers | Passed |
| Remote Office Networks Reachable | Passed |
| Next-Hop Connectivity | Passed |
| Bidirectional Office Communication | Passed |
| Final Inter-Office Ping Tests | 12/12 Passed |
| Traceroute Tests | 6/6 Passed |
| Final Connectivity Test Packet Loss | 0% |

## 12. Routing Design Limitations

Static routing was appropriate for the size and foundational technical scope of NET-001.

However, static routing requires manual configuration and maintenance as network infrastructure changes.

The topology contains multiple physical paths between portions of the routing infrastructure, but automatic failover was not implemented or tested.

The static routes were designed primarily to provide communication between office LANs. Universal reachability of every remote transit interface was not a project requirement.

Future projects may incorporate:

- Dynamic routing protocols
- Floating static routes
- Automated routing failover
- Route summarization
- More efficient subnet allocation
- Larger and more complex routing architectures

## 13. Lessons Learned

This project reinforced the importance of understanding the relationship between directly connected networks, remote destination networks, and next-hop routers.

Successful communication between remote workstations requires functional routing decisions throughout the forwarding path, as well as a valid return path.

Routing table inspection and traceroute testing provided additional verification beyond basic ping tests by demonstrating how traffic traveled through the network infrastructure.

## 14. Document Information

- Project: NET-001
- Document: Static Routing Plan
- Author: Julius Dixon
- Date: December 31, 2026
- Version: 1.0

## Related Documentation

- [Project Overview](../README.md)
- [IPv4 Addressing Plan](IP-Addressing-Plan.md)
- [Business Requirements](../requirements/Business-Requirements.md)
