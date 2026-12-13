# Enterprise Campus Network Architecture & Design (TechSavvy Inc.)

[![Architecture](https://img.shields.io/badge/Architecture-Three--Tier%20Hierarchical-0F172A?style=flat-square)]()
[![Addressing](https://img.shields.io/badge/IPv4%20Plan-10.10.0.0%2F16%20VLSM-0D9488?style=flat-square)]()
[![Status](https://img.shields.io/badge/Lab%20Implementation-In%20Progress%20(Packet%20Tracer)-D97706?style=flat-square)]()

## Overview

This repository contains the end-to-end **Enterprise Network Architecture & Engineering Design** developed for **TechSavvy Inc.**, a multi-floor software development and customer operations organization scaling from **150 current employees to 300+ future users**.

The project covers business and traffic requirement analysis, physical floor-plan device placement, a **Three-Tier Hierarchical Topology (Core, Distribution, Access)**, **VLSM IPv4 subnetting**, layered network security controls, and **NOC/NetOps** reliability and monitoring strategies.

> **Project Status:** Architectural design, capacity planning, IP addressing scheme, security framework, and monitoring blueprint are complete and documented in the technical report. Hands-on **Cisco Packet Tracer** topology simulation and CLI verification captures will be added in the next phase.

---

## Key Architectural Highlights

- **Three-Tier Hierarchical Design:** Separates high-speed backbone switching (**Core**), inter-VLAN routing and policy enforcement (**Distribution**), and PoE+ endpoint connectivity (**Access**) for modularity and fault isolation.
- **Scalable IPv4 & VLSM Addressing (`10.10.0.0/16`):** Segregates traffic across functional VLANs—including Management, Servers, Software Development, Finance, HR, Customer Support, IT, General Users, VoIP, Guest, IoT/Security Cameras, and Wireless—with `.1` gateway standards and room for 2x+ growth.
- **High Availability & Redundancy:** Incorporates dual-ISP WAN failover concepts, gateway redundancy (HSRP), link aggregation (LACP), active/passive firewall HA, and redundant fiber uplinks (10 Gbps backbone).
- **Quality of Service (QoS) & Traffic Engineering:** Prioritizes latency-sensitive VoIP (`G.711`) and HD video conferencing traffic over bulk Git/CI-CD repository transfers and background backups.
- **Defense-in-Depth Security:** Combines VLAN segmentation, Distribution-layer Access Control Lists (ACLs), Next-Generation Firewalling (IPS/DPI/VPN), `WPA3-Enterprise` wireless encryption, endpoint protection (EDR), and Multi-Factor Authentication (MFA).
- **Observability & NOC Operations:** Defines monitoring and SLA tracking using SNMP, NetFlow, packet inspection (Wireshark), wireless/VoIP health analytics, and reliability KPIs (**MTBF**, **MTTR**, and backup restore validation).

---

## Departmental VLAN & Subnet Plan (`10.10.0.0/16`)

| VLAN ID | Segment / Department | Network Address | CIDR | Usable Hosts | Primary Purpose |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **10** | Management | `10.10.10.0` | `/24` | 254 | Network infrastructure management |
| **20** | Servers | `10.10.20.0` | `/23` | 510 | Application, file, and database servers |
| **30** | Development | `10.10.30.0` | `/24` | 254 | Software engineering & testing environments |
| **40** | Finance | `10.10.40.0` | `/25` | 126 | Financial systems & compliance reporting |
| **50** | Human Resources | `10.10.50.0` | `/25` | 126 | HRIS & confidential employee records |
| **60** | Customer Support | `10.10.60.0` | `/24` | 254 | CRM, ticketing, and support workstations |
| **70** | Management Users | `10.10.70.0` | `/25` | 126 | Executive and leadership systems |
| **80** | IT Department | `10.10.80.0` | `/24` | 254 | IT administration & lab operations |
| **90** | General Users | `10.10.90.0` | `/22` | 1,022 | Standard employee workstations |
| **100** | Voice over IP (VoIP) | `10.10.100.0` | `/23` | 510 | Enterprise IP phones & PBX (QoS priority) |
| **110** | Guest Network | `10.10.110.0` | `/24` | 254 | Isolated visitor internet access |
| **120** | IoT & IP Cameras | `10.10.120.0` | `/24` | 254 | Physical security surveillance & IoT |
| **130** | Wireless | `10.10.130.0` | `/22` | 1,022 | Corporate Wi-Fi 6 client access |

---

## Repository Structure

```text
.
├── README.md                                  # Architecture summary, VLAN plan, and roadmap
├── Computer_networks_project_of_university.pdf # Complete network design & analysis report
└── lab/                                       # [Planned] Cisco Packet Tracer (.pkt) simulation & CLI logs



Project on going