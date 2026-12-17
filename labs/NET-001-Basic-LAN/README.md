# NET-001 - Basic LAN Design and Configuration

## Lab Information

- **Lab ID:** NET-001
- **Environment:** Cisco Packet Tracer
- **Date:** December 16, 2026
- **Status:** Complete

## Lab Overview

The purpose of doing this lab was to design and configure my first network environment using a Cisco 2960 switch and four workstations. I built this network using a star topology design, where all four workstations were connected to a central switch and configured within the same IPv4 subnet. I created this lab to serve as a foundation for building more complex networks in the future.

## Lab Objectives

- To design and configure a local area network (LAN) using a Cisco switch and four workstations.
- Configure static IPv4 addresses and subnet masks on each individual workstation.
- Configure the switch hostname and interface descriptions using the Cisco IOS CLI.
- Verify network connectivity between workstations using ICMP ping tests in CMD.
- Learn about and examine ARP and MAC address tables to better understand how devices communicate within a network.
- Analyze simulated network traffic to understand Ethernet frames, IPv4 packets, and ICMP messages.

## Tools and Technologies

- Cisco Packet Tracer
- Cisco 2960-24TT Switch
- Cisco IOS CLI
- IPv4
- Ethernet
- ARP (Address Resolution Protocol)
- ICMP (Internet Control Message Protocol)

## Network Topology

The network contained one Cisco 2960-24TT switch and four workstations. Each workstation was connected directly to the switch using an Ethernet cable through its FastEthernet interface.

| Workstation | Workstation Interface | Switch Interface |
|---|---|---|
| PC0 | FastEthernet0 | FastEthernet0/1 |
| PC1 | FastEthernet0 | FastEthernet0/2 |
| PC2 | FastEthernet0 | FastEthernet0/3 |
| PC3 | FastEthernet0 | FastEthernet0/4 |

All four workstations belong to the same subnet, which I learned means they can communicate with one another without needing a default gateway.

### Network Screenshot
![Network Topology](screenshots/01-network-topology.png)

## IP Addressing Scheme

I configured each workstation with static private IPv4 address and a /24 subnet mask. 

| Device | IPv4 Address | Subnet Mask | Default Gateway |
|---|---|---|---|
| PC0 | 192.168.1.10 | 255.255.255.0 | N/A |
| PC1 | 192.168.1.11 | 255.255.255.0 | N/A |
| PC2 | 192.168.1.12 | 255.255.255.0 | N/A |
| PC3 | 192.168.1.13 | 255.255.255.0 | N/A |

### Network Information

- **Network Address:** 192.168.1.0
- **CIDR Notation:** /24
- **Broadcast Address:** 192.168.1.255
- **Usable Host Range:** 192.168.1.1 - 192.168.1.254
- **Total Usable Host Addresses:** 254

### IPv4 Configuration Screenshot

![IPv4 Configuration](screenshots/02-PC0-IPv4-Configuration.png)

## Device Configurations

I used the Cisco IOS CLI to change the switch hostname and interface descriptions; I did this because it makes it so much easier to identify the network devices and switch ports. 

I verified that all four connected interfaces were up and running and reviewed the running configuration to ensure that my changes were actually working correctly. After confirming it worked I saved the running configuration to the startup configuration to prevent the changes from being lost after a reboot.

### Switch Information

- **Model:** Cisco 2960-24TT
- **Hostname:** SW-01
- **Switch Type:** Layer 2
- **VLAN:** VLAN 1 (Default)

### Interface Descriptions

| Interface | Description |
|---|---|
| FastEthernet0/1 | Connected-to-PC0 |
| FastEthernet0/2 | Connected-to-PC1 |
| FastEthernet0/3 | Connected-to-PC2 |
| FastEthernet0/4 | Connected-to-PC3 |

### Commands Used

| Command | Purpose |
|---|---|
| `enable` | Enter Privileged EXEC mode |
| `configure terminal` | Enter Global Configuration mode |
| `hostname SW-01` | Change the switch hostname |
| `interface FastEthernet0/1` | Select a switch interface |
| `description Connected-to-PC0` | Assign an interface description |
| `exit` | Return to the previous configuration mode |
| `end` | Return to Privileged EXEC mode |
| `show ip interface brief` | Verify interface status |
| `show running-config` | Review the active configuration |
| `copy running-config startup-config` | Save the configuration |

### Switch Interface Verification

![Switch Interface Verification](screenshots/03-Switch-Interface-Verification.png)

### Switch Running Configuration

![Switch Running Configuration](screenshots/04-Switch-Running-Configuration.png)

## Connectivity Testing

I verified connectivity between the four workstations by running ping commands through the command prompt using the Internet Control Message Protocol (ICMP).

After resolving an incorrect IPv4 configuration on PC1, I successfully verified connectivity between every pair of workstations.

| Source | Destination | Result |
|---|---|---|
| PC0 | PC1 | Successful |
| PC0 | PC2 | Successful |
| PC0 | PC3 | Successful |
| PC1 | PC2 | Successful |
| PC1 | PC3 | Successful |
| PC2 | PC3 | Successful |

All of the six connectivity tests were successful, and had 0% packet loss in the final three tests from the PC0 workstation.

### Successful Connectivity Tests

![Successful Connectivity Tests](screenshots/06-Successful-Connectivity-Test.png)

## Troubleshooting - Incorrect IPv4 Configuration

| Configuration | PC0 | PC1 (Incorrect) |
|---|---|---|
| IPv4 Address | 192.168.1.10 | 192.68.1.11 |
| Subnet Mask | 255.255.255.0 | 255.255.255.0 |
| Network Address | 192.168.1.0 | 192.68.1.0 |

The only connectivity issue I encountered in this lab was during my attempt to ping PC1 from PC0. After running the command, I received no response, resulting in 100% packet loss. I immediately suspected that it was an IP misconfiguration. I returned to PC1's IP configuration settings, and lo and behold, the IP address had been entered as 192.68.1.11 instead of 192.168.1.11. This placed PC1 on a different subnet from the other workstations. After correcting the issue, I reran the command and received 0% packet loss.

### Failed Connectivity Test

![Failed Connectivity Test](screenshots/05-Failed-Connectivity-Test..png)

### Connectivity Results

| Test | Packet Loss | Result |
|---|---|---|
| Before Correction | 100% | Failed |
| After Correction | 0% | Successful |

## ARP and MAC Address Analysis

This part of the lab was completely new to me. Although I was familiar with ARP and MAC addresses beforehand, I was not familiar with either of their respective tables, how to access them, and how to interpret the contents.

I examined the workstation's ARP table and the switch's MAC address table to develop a better understanding of how devices communicate within a local area network and how switches determine where to send network traffic.

### ARP Table

The ARP table displays IPv4 addresses and their corresponding MAC addresses. This allows a workstation to identify the destination MAC address when communicating with another workstation on the same subnet.

I viewed the ARP table on PC0 using the following command:

```cmd
arp -a
```
![ARP Table](screenshots/07-ARP-Table.png)

### MAC Address Table

The switch's MAC address table displays learned MAC addresses and their associated switch ports. The switch uses this information to determine which port to forward Ethernet frames through.

I viewed the switch's MAC address table using the following Cisco IOS command:

```cisco
show mac address-table
```

### MAC Address Aging

When I initially viewed the switch's MAC address table, it was empty. After doing some research I learned that there is a default 300-second MAC address aging period, which was most likely the reason for the MAC address table being empty. To solve this issue, I pinged the workstations again and reran the command `show mac address-table`. The switch successfully learned all four workstations' MAC addresses and their associated switch ports.

![Switch MAC Address Table](screenshots/08-Switch-MAC-Address-Table.png)

## Packet Analysis

I used Cisco Packet Tracer's Simulation Mode to visualize how network traffic travels from one workstation to the switch and then to another workstation.

I generated an ICMP Echo Request from PC0 to PC1 and examined the outbound PDU details. This allowed me to view the source and destination MAC addresses, IPv4 addresses, and other protocol information.

### Observed Packet Information

| Field | Observed Value |
|---|---|
| Source IPv4 Address | 192.168.1.10 |
| Destination IPv4 Address | 192.168.1.11 |
| Source MAC Address | 000C.8564.4981 |
| Destination MAC Address | 0002.4AD9.7C3D |
| Protocol | ICMP |
| ICMP Type | 8 (Echo Request) |
| ICMP Code | 0 |
| TTL | 255 |
| EtherType | 0x0800 (IPv4) |

### ICMP Packet Analysis

![ICMP Packet Analysis](screenshots/09-ICMP-Packet-Analysis.png)

## Skills Demonstrated

- Basic LAN design and implementation.
- Star topology network design.
- Simulated Ethernet cabling, connecting workstations, a switch, and basic port configuration.
- Static IPv4 addressing and subnet mask configuration.
- Basic Cisco IOS command-line navigation.
- Switching hostname and interface description configuration.
- Running and startup configuration management.
- Network connectivity testing using ICMP.
- Network troubleshooting and root cause identification.
- ARP and MAC address table analysis.
- Ethernet frame and IPv4 packet analysis.
- Network traffic simulation using Cisco Packet Tracer.
- Technical documentation.

## Conclusion

I accomplished the objectives of the lab and gained the practical experience in designing and configuring a basic local area network. This lab was a wake-up call to how extensive networking is and how much I still have to learn. Throughout this exercise, I learned how to configure a Cisco switch using the Cisco IOS CLI, troubleshoot connectivity issues, analyze network packets, and understand the purpose of ARP and MAC address tables.

---

## Author

**Nicholas Marshall**
