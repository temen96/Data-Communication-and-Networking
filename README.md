# Data Communication and Computer Network Project
## VLAN-Based Enterprise Network with Centralized DHCP

---

## 📌 Project Overview

This project focuses on designing and configuring a reliable, scalable, and secure enterprise network for a company with three geographically separated office locations.  
The network is implemented using Cisco Packet Tracer and demonstrates practical application of VLANs, trunking, inter-VLAN routing, and DHCP.

A single router is used to:
- Perform inter-VLAN routing
- Act as a centralized DHCP server

Each office is logically separated using VLAN technology, ensuring better security, performance, and easier network management.

---

## 🎯 Project Objectives

- Design an enterprise-level network topology
- Segment the network using VLANs
- Configure inter-VLAN communication
- Implement centralized DHCP for all clients
- Automatically assign IP addresses to end devices
- Ensure reliable communication between offices

---

## 🏗️ Network Topology

### Topology Type
Router-on-a-Stick

### Explanation
- One physical router interface is divided into multiple sub-interfaces
- Each sub-interface corresponds to a VLAN
- Switches use trunk links to carry traffic for multiple VLANs
- End devices connect through access ports

---

## 🧰 Devices and Tools Used

### Network Devices
- 1 × Router (DHCP Server + Inter-VLAN Routing)
- 3 × Switches (One per office)
- 9 × PCs (Clients)

### Software
- Cisco Packet Tracer

---

## 🧩 VLAN Configuration

| Office Location | VLAN ID | Network Address | Subnet Mask | Default Gateway |
|----------------|--------|----------------|------------|----------------|
| Office 1 | VLAN 50 | 192.168.50.0/24 | 255.255.255.0 | 192.168.50.1 |
| Office 2 | VLAN 60 | 192.168.60.0/24 | 255.255.255.0 | 192.168.60.1 |
| Office 3 | VLAN 70 | 192.168.70.0/24 | 255.255.255.0 | 192.168.70.1 |

---

## 🔧 Configuration Summary

### Switch Configuration
- VLANs 50, 60, and 70 are created on all switches
- Access ports are assigned based on office VLAN
- Trunk ports are configured for:
  - Switch-to-switch links
  - Switch-to-router links

### Router Configuration
- Router interface is enabled
- Sub-interfaces are created for each VLAN
- IEEE 802.1Q encapsulation is used
- IP addresses are assigned as default gateways

### DHCP Configuration
- Router acts as a centralized DHCP server
- Separate DHCP pools are created for each VLAN
- Gateway and DNS server are provided automatically
- IP addresses are dynamically assigned to all PCs

---

## 🖥️ Client Configuration

All client PCs are configured to obtain IP addresses automatically:
- Desktop → IP Configuration → DHCP

Each client receives:
- IP Address
- Subnet Mask
- Default Gateway
- DNS Server

---

## ✅ Testing and Verification

### Connectivity Tests
- Ping from PC to its default gateway
- Ping between PCs in different VLANs

### Expected Results
- Successful DHCP address assignment
- Successful inter-VLAN communication
- No IP conflicts
- Stable network connectivity

---

## 🔐 Network Advantages

- Improved Security – VLAN separation limits broadcast traffic
- Scalability – Easy to add new VLANs or offices
- Centralized Management – DHCP simplifies IP administration
- Efficient Traffic Handling – Reduced broadcast domains

---

## 📂 Project Structure
📁 Data-Communication-Network-Project
│── README.md
│── Network_Topology.pkt
│── Project_Report.pdf
---

## 🚀 How to Run the Project

1. Open Cisco Packet Tracer
2. Load the .pkt file
3. Ensure all devices are powered on
4. Set all PCs to DHCP mode
5. Use ping to test connectivity

---

## 📘 Learning Outcomes

- Practical understanding of VLANs
- Hands-on experience with Router-on-a-Stick
- DHCP server configuration
- Enterprise network design principles
- Troubleshooting and testing techniques

---

## 👤 Author

Name: Temen Alemayehu  
Course: Data Communication and Computer Network  
Tool Used: Cisco Packet Tracer  

---

## 📌 Future Improvements

- Add Access Control Lists (ACLs)
- Implement network security policies
- Introduce redundancy using multiple routers
- Configure server-based services (Web, FTP, DNS)

---

⭐ *This project demonstrates a strong foundation in enterprise network design and configuration.*
