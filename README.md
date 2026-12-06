# EtherChannel – Port Aggregation Protocol (PAgP)

## Project Overview

This project demonstrates the implementation of **EtherChannel using Port Aggregation Protocol (PAgP)** between two Cisco Catalyst switches (S1 and S2) in Cisco Packet Tracer.

EtherChannel combines multiple physical Ethernet links into one logical link (Port-Channel). This improves available bandwidth, provides link redundancy, and helps prevent individual physical links from being blocked by Spanning Tree Protocol.

The project also includes VLAN segmentation and trunk configuration to allow communication between devices connected to different switches.

## Project Objectives

- Understand EtherChannel and link aggregation.
- Configure EtherChannel using PAgP.
- Establish a logical Port-Channel between two switches.
- Configure VLANs for network segmentation.
- Configure trunking on the Port-Channel.
- Set Native VLAN 99.
- Verify EtherChannel operation and spanning-tree status.

## Network Topology

**Network Devices:**
- 2 × Cisco 2960 Switches (S1 and S2)
- 4 × PCs (PC1, PC2, PC3 and PC4)
- 2 × Fast Ethernet links for EtherChannel
- Copper straight-through cables for end devices

## IP Addressing Table

| Device | IPv4 Address | Subnet Mask |
|---|---|---|
| PC1 | 192.168.1.1 | 255.255.255.0 |
| PC2 | 192.168.1.2 | 255.255.255.0 |
| PC3 | 192.168.2.1 | 255.255.255.0 |
| PC4 | 192.168.2.2 | 255.255.255.0 |

## VLAN Configuration

| VLAN ID | VLAN Name | Purpose |
|---|---|---|
| 10 | IT | IT Department |
| 20 | HR | HR Department |
| 99 | Native | Native VLAN |

## Configuration Steps

### 1. Configure Switch S1

```bash
enable
configure terminal
hostname S1

interface range fa0/1-2
channel-group 1 mode desirable
exit
```

### 2. Configure Switch S2

```bash
enable
configure terminal
hostname S2

interface range fa0/1-2
channel-group 1 mode desirable
exit
```

**PAgP Mode:**
- Desirable: Actively negotiates EtherChannel formation.
- Auto: Passively waits for PAgP negotiation.

Both switches are configured in desirable mode to establish the EtherChannel.

### 3. Create VLANs on Both Switches

```bash
vlan 10
name IT

vlan 20
name HR

vlan 99
name Native
```

### 4. Configure Access Ports on S1

```bash
interface fa0/3
switchport mode access
switchport access vlan 10

interface fa0/4
switchport mode access
switchport access vlan 20
```

### 5. Configure Access Ports on S2

```bash
interface fa0/3
switchport mode access
switchport access vlan 10

interface fa0/4
switchport mode access
switchport access vlan 20
```

### 6. Configure EtherChannel Trunk

Configure the logical Port-Channel interface on both switches:

```bash
interface port-channel 1
switchport mode trunk
switchport trunk native vlan 99
```

### 7. Verify EtherChannel

Use the following commands to verify the configuration:

```bash
show etherchannel summary
show interfaces trunk
show ip interface brief
show spanning-tree interface port-channel 1
show vlan brief
```

### 8. Reset Physical Interfaces (If Required)

```bash
interface range fa0/1-2
shutdown
no shutdown
```

## Expected Results

- EtherChannel successfully forms between S1 and S2 using PAgP.
- Two physical links operate as one logical Port-Channel.
- VLAN 10 and VLAN 20 provide network segmentation.
- Port-Channel 1 operates as a trunk.
- VLAN 99 is configured as the native VLAN.
- Devices in the same VLAN and IP subnet can communicate across the switches, provided the PC connections and configurations are correct.

**Note:** Inter-VLAN communication between the 192.168.1.0/24 and 192.168.2.0/24 networks requires Layer 3 routing, which is not included in this project.

## Skills Demonstrated

- Cisco Packet Tracer
- CCNA Switching Concepts
- EtherChannel Configuration
- PAgP Protocol
- VLAN Configuration
- Trunk Port Configuration
- Native VLAN Configuration
- Spanning Tree Protocol (STP)
- Network Troubleshooting
- Cisco IOS CLI

## Learning Outcomes

Through this practical project, I gained hands-on experience configuring EtherChannel with PAgP, combining physical interfaces into a logical connection, implementing VLAN segmentation, and verifying network connectivity.

## Tools Used

- Cisco Packet Tracer
- Cisco Catalyst 2960 Switches
- Cisco IOS CLI

