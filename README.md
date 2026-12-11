# VLAN-Lab-with-OSPF-Rapid-STP-and-LACP-EtherChannel-Redundancy
A Cisco Packet Tracer lab that connects a branch office and a headquarters (HQ) over a /30 WAN serial link. It uses OSPF for routing, Rapid PVST+ for loop prevention, and LACP EtherChannel for redundant switch uplinks.

<img width="1920" height="1140" alt="Screenshot 2026-12-10 140026" src="https://github.com/user-attachments/assets/f730b536-214a-45b9-86b7-cb611a001f6f" />

## Skills Demonstrated

- OSPFv2 single-area routing between two sites
- Inter-VLAN routing with router-on-a-stick (802.1Q subinterfaces)
- Rapid PVST+ with deliberate root and backup root bridges
- LACP EtherChannel (Port-Channel) between switches
- Redundant switch design with multiple uplinks
- Subnetting: /26 (Office) and /23 (HQ)

## Addressing

### Office #1: 192.168.1.0/24 (4 subnets, 60 hosts each)

| VLAN | Name | Subnet |
|---|---|---|
| 10 | MGMT | 192.168.1.0/26 |
| 20 | Security Cameras | 192.168.1.64/26 |
| 30 | IT | 192.168.1.128/26 |
| 40 | Workstations | 192.168.1.192/26 |

### Headquarters: 10.0.0.0/8 (4 subnets, 500 hosts each)

| VLAN | Name | Subnet |
|---|---|---|
| 100 | MGMT | 10.0.0.0/23 |
| 200 | SECURITY | 10.0.2.0/23 |
| 300 | IT | 10.0.4.0/23 |
| 400 | WORKSTATIONS | 10.0.6.0/23 |

### WAN Link

| Device | Address |
|---|---|
| Office-RT1 | 172.16.1.1/30 |
| HQ-RT1 | 172.16.1.2/30 |

## Design

### OSPF
- Process 1, Area 0 on both routers, with manual router IDs.
- LAN subinterfaces are passive. Only the WAN link forms an adjacency.

### Spanning Tree
- Rapid PVST+ on all HQ switches.
- Each distribution switch is root for half the VLANs and backup root for the other half, which shares the load.
- PortFast and BPDU Guard on access ports.

### LACP EtherChannel
- Redundant links between the distribution switches are bundled into a Port-Channel with LACP (`mode active`).
- Access switches uplink to both distribution switches for redundancy.

## Verification

| Command | Expected result |
|---|---|
| `show ip ospf neighbor` | WAN neighbor in FULL state |
| `show ip route ospf` | Routes to the remote site's subnets |
| `show spanning-tree vlan 100` | Correct root bridge, expected forwarding/blocking ports |
| `show etherchannel summary` | Port-channel flagged `SU`, members flagged `P` |
| `ping` across sites | Replies from the remote PCs |

<img width="1270" height="838" alt="Screenshot 2026-12-10 161724" src="https://github.com/user-attachments/assets/da3cc7f3-2e52-4f58-8163-2eb0d3b0e374" />

<img width="1270" height="838" alt="Screenshot 2026-12-10 161832" src="https://github.com/user-attachments/assets/67c3938d-8c05-45c9-96c3-837f000c0dee" />

<img width="1270" height="838" alt="Screenshot 2026-12-10 162106" src="https://github.com/user-attachments/assets/f1e95d4e-bf5b-4a73-8a79-141402205984" />

<img width="1270" height="838" alt="Screenshot 2026-12-10 162211" src="https://github.com/user-attachments/assets/856efa00-64c1-4265-9e47-f06b03ab5a1e" />

<img width="1270" height="838" alt="Screenshot 2026-12-10 162253" src="https://github.com/user-attachments/assets/ba50dcf1-c1c0-4cc5-bedc-c36cb08ff800" />


## Tools

Cisco Packet Tracer 9.0, Cisco IOS
