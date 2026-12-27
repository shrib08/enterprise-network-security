# 🌐 Enterprise Network Security & Inter-VLAN Routing

<p align="center">
  <b>A Secure Multi-Site Enterprise Network Implementation</b><br/>
  Designed and implemented using Cisco Packet Tracer 9.0
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Tool-Cisco%20Packet%20Tracer-blue"/>
  <img src="https://img.shields.io/badge/Domain-Network%20Security-purple"/>
  <img src="https://img.shields.io/badge/Course-IoT%20%26%20Sensor%20Networks-green"/>
  <img src="https://img.shields.io/badge/Status-Completed-success"/>
</p>

---

## 📌 PROJECT OVERVIEW

A multi-site enterprise network designed to improve network security through VLAN segmentation, traffic filtering, secure routing and encrypted remote administration.

<table>
<tr>
<th>Project Details</th>
<th>Information</th>
</tr>
<tr><td>Project Domain</td><td>Network Security</td></tr>
<tr><td>Tool</td><td>Cisco Packet Tracer 9.0</td></tr>
<tr><td>Course</td><td>IoT & Sensor Networks (22EC53)</td></tr>
<tr><td>Semester</td><td>V Semester B.E. ECE</td></tr>
<tr><td>Institution</td><td>BGS Institute of Technology</td></tr>
<tr><td>Project Type</td><td>Academic Activity</td></tr>
</table>

## 🎯 OBJECTIVES

- Implement department-wise VLAN segmentation.
- Control inter-department communication using Extended ACLs.
- Establish connectivity between headquarters and a remote branch.
- Configure centralized DHCP, DNS and HTTP services.
- Secure remote administration using SSHv2.

## 🛠️ TECHNOLOGIES & CONCEPTS

| Technology | Application |
|---|---|
| VLAN (802.1Q) | Network segmentation |
| Router-on-a-Stick | Inter-VLAN routing |
| Extended ACL | Traffic filtering |
| Static Routing | Branch connectivity |
| DHCP | Dynamic IP allocation |
| DNS | Domain name resolution |
| HTTP | Internal web hosting |
| SSHv2 | Secure remote access |
| Port Security | Switch protection |
| DHCP Snooping | Rogue DHCP protection |
| Dynamic ARP Inspection | ARP spoofing prevention |

## 🏗️ NETWORK ARCHITECTURE

### Network Components

- Headquarters Network
- Marketing Department – VLAN 10
- Sales Department – VLAN 20
- Server Farm – VLAN 30
- Remote Branch Network

### IP Addressing Overview

| Network Segment | Network Address |
|---|---|
| Marketing | 192.168.0.0/26 |
| Sales | 192.168.0.64/26 |
| Server Farm | 192.168.1.0/24 |
| Remote Branch | 10.0.0.0/16 |

## ⚙️ KEY IMPLEMENTATIONS

**01. VLAN Configuration & Segmentation**

Separated departments into individual broadcast domains.

**02. Inter-VLAN Routing**

Implemented Router-on-a-Stick using 802.1Q encapsulation.

**03. Extended ACL Configuration**

Restricted unauthorized communication between Marketing and Sales.

**04. Static Routing**

Established communication between headquarters and the remote branch.

**05. Centralized Network Services**

Configured DHCP, DNS and HTTP services through Server0.

**06. Layer-2 Switch Security**

Implemented Port Security, DHCP Snooping and Dynamic ARP Inspection.

**07. SSHv2 Remote Administration**

Enabled encrypted remote access and authentication.

## 🧪 TESTING & VERIFICATION

| Test Scenario | Result |
|---|---|
| Intra-VLAN Communication | ✅ PASS |
| Departmental ACL Isolation | ✅ PASS |
| Remote Branch Connectivity | ✅ PASS |
| DHCP, DNS & HTTP Services | ✅ PASS |
| SSHv2 Remote Administration | ✅ PASS |

<p align="center">
  <img src="https://img.shields.io/badge/Verification-5%2F5%20Tests%20Passed-success"/>
</p>

## 👩‍💻 INDIVIDUAL CONTRIBUTION

I independently carried out the network design, configuration, implementation and testing of this project.

## 📄 PROJECT DOCUMENTATION

The complete academic project report contains:

- Network topology
- IP addressing plan
- Implementation details
- Security configurations
- Testing screenshots
- Verification results

**[📥 View Full Project Report (PDF)](Enterprise_Network_Security_Report.pdf)**

---

<p align="center">
  <b>Electronics & Communication Engineering</b><br/>
  BGS Institute of Technology<br/>
  2026
</p>
