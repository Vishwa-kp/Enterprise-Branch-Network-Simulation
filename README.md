# Enterprise Multi-Department Branch Network Simulation

## 📌 Project Overview
This project simulates a scalable multi-department enterprise branch network using **Cisco Packet Tracer**. It isolates departmental traffic for security and broadcast control while enabling seamless inter-departmental communication and automated IP allocation.

## 🗺️ Network Topology
![Network Topology](topology.png)

## 🛠️ Technologies & Protocols Implemented
* **Layer 2 Switching:** VLAN Segmentation (HR, Sales, IT, Management) & Access/Trunk port assignments.
* **Trunking:** IEEE 802.1Q encapsulation across switch-to-switch and switch-to-router links.
* **Inter-VLAN Routing:** Router-on-a-Stick configuration using 802.1Q sub-interfaces.
* **IP Management:** Centralized DHCP Server with IP Helper-Address (`ip helper-address`) relay configuration.
* **Diagnostics:** End-to-end connectivity and routing verification via Cisco IOS CLI.

## 📊 VLAN & IP Addressing Plan

| VLAN ID | Department | Subnet | Default Gateway |
| :--- | :--- | :--- | :--- |
| VLAN 10 | HR | 192.168.10.0/24 | 192.168.10.1 |
| VLAN 20 | Sales | 192.168.20.0/24 | 192.168.20.1 |
| VLAN 30 | IT | 192.168.30.0/24 | 192.168.30.1 |

## ✅ Verification & Testing
![Ping Verification](verification.png)

## 🚀 How to Run
1. Download `Project1_Enterprise_Branch_Network_BhtvE5.pkt` from this repository.
2. Open the file in **Cisco Packet Tracer** (v8.0 or higher).
3. Inspect the running configurations directly in the `.txt` files or via device CLI (`show vlan brief`, `show ip interface brief`).
