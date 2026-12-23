# CCNA Lab: Variable-Length Subnet Masking (VLSM) — Multi-Department Network

## Description

This lab demonstrates Variable-Length Subnet Masking (VLSM) using Cisco Packet Tracer.

A company network was divided into three department networks: HR, Finance, and IT Support. Each department received a different subnet size based on its host requirements.

The lab covers subnet calculations, network allocation, router interface configuration, static IP addressing, routing table verification, and connectivity testing.

## Objectives

- Understand Variable-Length Subnet Masking (VLSM).
- Calculate subnet masks and usable host addresses.
- Allocate subnets efficiently without overlapping.
- Configure router interfaces.
- Assign static IP addresses to PCs.
- Verify directly connected routes.
- Test communication within and between departments.

## Network Topology

The topology consists of:

- 1 Cisco 2911 Router (R1)
- 3 Cisco 2960 Switches
- 6 PCs

Each department has its own switch connected to R1.

| Department | Switch | PCs |
|---|---|---|
| HR | SW-HR | PC-HR1, PC-HR2 |
| Finance | SW-FINANCE | PC-FIN1, PC-FIN2 |
| IT Support | SW-IT | PC-IT1, PC-IT2 |

## VLSM Addressing Plan

Original network: `192.168.10.0/24`

| Department | Required Hosts | Network | Prefix | Subnet Mask | Usable Hosts |
|---|---:|---|---:|---|---:|
| HR | 60 | 192.168.10.0 | /26 | 255.255.255.192 | 62 |
| Finance | 25 | 192.168.10.64 | /27 | 255.255.255.224 | 30 |
| IT Support | 10 | 192.168.10.96 | /28 | 255.255.255.240 | 14 |

### Subnet Allocation Details

**HR — 192.168.10.0/26**
- Network Address: `192.168.10.0`
- First Usable: `192.168.10.1`
- Last Usable: `192.168.10.62`
- Broadcast: `192.168.10.63`
- Default Gateway: `192.168.10.1`

**Finance — 192.168.10.64/27**
- Network Address: `192.168.10.64`
- First Usable: `192.168.10.65`
- Last Usable: `192.168.10.94`
- Broadcast: `192.168.10.95`
- Default Gateway: `192.168.10.65`

**IT Support — 192.168.10.96/28**
- Network Address: `192.168.10.96`
- First Usable: `192.168.10.97`
- Last Usable: `192.168.10.110`
- Broadcast: `192.168.10.111`
- Default Gateway: `192.168.10.97`

## IP Address Configuration

| Device | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|
| R1 G0/0 | 192.168.10.1 | 255.255.255.192 | — |
| R1 G0/1 | 192.168.10.65 | 255.255.255.224 | — |
| R1 G0/2 | 192.168.10.97 | 255.255.255.240 | — |
| PC-HR1 | 192.168.10.2 | 255.255.255.192 | 192.168.10.1 |
| PC-HR2 | 192.168.10.3 | 255.255.255.192 | 192.168.10.1 |
| PC-FIN1 | 192.168.10.66 | 255.255.255.224 | 192.168.10.65 |
| PC-FIN2 | 192.168.10.67 | 255.255.255.224 | 192.168.10.65 |
| PC-IT1 | 192.168.10.98 | 255.255.255.240 | 192.168.10.97 |
| PC-IT2 | 192.168.10.99 | 255.255.255.240 | 192.168.10.97 |

## Router Configuration

The following configuration was applied to R1:

```cisco
enable
configure terminal

interface gigabitEthernet 0/0
ip address 192.168.10.1 255.255.255.192
no shutdown
exit

interface gigabitEthernet 0/1
ip address 192.168.10.65 255.255.255.224
no shutdown
exit

interface gigabitEthernet 0/2
ip address 192.168.10.97 255.255.255.240
no shutdown
exit

end
```

## Verification

### 1. Verify Router Interfaces

Command:

```cisco
show ip interface brief
```

All three router interfaces were verified as `up/up`.

### 2. Verify Routing Table

Command:

```cisco
show ip route
```

The routing table displayed these directly connected networks:

```text
C 192.168.10.0/26
C 192.168.10.64/27
C 192.168.10.96/28
```

The router also displayed local `/32` routes for its own interface addresses.

### 3. Connectivity Tests

| Source | Destination | Result |
|---|---|---|
| PC-HR1 | PC-HR2 | Successful |
| PC-HR1 | PC-FIN1 | Successful |
| PC-HR1 | PC-IT1 | Successful |
| PC-HR1 | PC-FIN2 | Successful |
| PC-HR1 | PC-IT2 | Successful |
| PC-IT1 | PC-HR1 | Successful |

All recorded tests received 4 out of 4 replies, with 0% packet loss.

## Step-by-Step Lab Procedure

1. Place one Cisco 2911 router, three 2960 switches, and six PCs in Packet Tracer.
2. Rename the devices according to their departments.
3. Connect the router to each switch using copper straight-through cables.
4. Connect two PCs to each department switch.
5. Calculate the required subnet sizes using VLSM.
6. Allocate the largest subnet first.
7. Configure the three router interfaces with their respective gateway addresses and subnet masks.
8. Configure the six PCs with static IP addresses.
9. Verify router interfaces using `show ip interface brief`.
10. Verify connected networks using `show ip route`.
11. Test communication within each department and between different departments using `ping`.

## Key Learnings

- VLSM allows different subnet sizes within the same original network.
- Larger subnets should be allocated before smaller subnets.
- Each subnet must have a unique, non-overlapping address range.
- Routers use their routing tables to forward packets between directly connected networks.
- The default gateway allows devices to communicate with destinations outside their local subnet.
- The `C` route code represents directly connected networks, while `L` represents local interface addresses.

## Project File

`Day-15-VLSM-Lab.pkt`

## Tools Used

- Cisco Packet Tracer
- Cisco IOS CLI
- IPv4 Subnetting
- VLSM
- Static IP Addressing
- Router Configuration
