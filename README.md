# Small Office Enterprise Network

## Project Objective
Designed and implemented a secure small-office enterprise network using VLAN segmentation, InterVLAN routing, DHCP, ACLs, SSH, and NAT in Cisco Packet Tracer.

---

## Technologies Used
- VLANs
- InterVLAN Routing
- Router-on-a-Stick
- DHCP
- ACL
- SSH
- NAT/PAT
- STP
- Trunking

---

## Network Topology

![Topology](topology.png)

---

## VLAN Structure

| VLAN | Department | Network |
|------|-------------|----------|
| 10 | HR | 192.168.10.0/24 |
| 20 | Sales | 192.168.20.0/24 |
| 30 | IT | 192.168.30.0/24 |
| 40 | Servers | 192.168.40.0/24 |

---

## Features Implemented
- VLAN segmentation
- InterVLAN communication
- DHCP IP assignment
- PAT (NAT Overload)
- Access control using ACLs
- SSH remote management
- Trunking between switches
- Router-on-a-Stick configuration

---

## Security Policies
- Sales VLAN restricted from accessing Server VLAN
- SSH enabled for secure remote management
- VLAN-based traffic isolation

---

## NAT Configuration
Configured PAT (Port Address Translation) to allow multiple internal VLANs to access the simulated external network using a single public IP address.

---

## Verification
- PCs successfully received DHCP IP addresses
- InterVLAN routing verified
- ACL restrictions verified
- Trunk links operational
- NAT translations verified
- SSH connectivity successful

---

## Troubleshooting Performed

### Issue
Devices connected to SW2 were unable to obtain DHCP IP addresses.

### Root Cause
VLANs 10,20,30 were missing on SW1 causing VLAN traffic failure across trunk links.

### Resolution
Created missing VLANs on SW1 and verified VLAN propagation using:
show interfaces trunk

---

## Project Files
- Packet Tracer topology
- Device configurations
- Verification screenshots

---

## Author
Samreen Zahid Hasan Khan