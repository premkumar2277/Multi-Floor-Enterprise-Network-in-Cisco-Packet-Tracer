# 🏢 Enterprise Multi-Floor Network Design using Cisco Packet Tracer

![Cisco](https://img.shields.io/badge/Cisco-Packet%20Tracer-blue?logo=cisco)
![Network](https://img.shields.io/badge/Project-Enterprise%20Network-success)
![License](https://img.shields.io/badge/License-MIT-green)

## 📌 Project Overview

This project demonstrates the design and implementation of a **three-floor enterprise network infrastructure** using **Cisco Packet Tracer**. The network follows a hierarchical architecture with **Core** and **Access** layers, providing a scalable, secure, and efficient enterprise network.

The organization is segmented into multiple departments using **Virtual Local Area Networks (VLANs)**. Inter-VLAN communication is achieved through **Layer 3 Switching**, while centralized network services such as **DHCP**, **DNS**, and **Email** are hosted in a dedicated server room.

This project simulates a real-world enterprise network and demonstrates industry-standard networking practices commonly used in modern organizations.

---

# 📷 Network Topology

> Add your topology screenshot here.

![Network Topology](screenshots/network-topology.png)

---

# 🏢 Network Architecture

The network consists of:

- **3 Floors**
- **2 Core Multilayer Switches (Cisco 3560)**
- **6 Access Switches (Cisco 2960)**
- Multiple End Devices
- Wireless Access Points
- Centralized Server Room

The network is designed using a **Hierarchical Network Model** consisting of:

- Core Layer
- Access Layer

---

# 🏬 Department Layout

## First Floor
- Sales & Marketing
- HR & Logistics

## Second Floor
- Finance & Accounts
- Administration

## Third Floor
- ICT Department
- Server Room

---

# 🌐 VLAN Configuration

| VLAN | Department | Network |
|------|------------|----------------|
| 10 | Sales & Marketing | 172.16.1.0/25 |
| 20 | HR & Logistics | 172.16.1.128/25 |
| 30 | Finance & Accounts | 172.16.2.0/25 |
| 40 | Administration | 172.16.2.128/25 |
| 50 | ICT Department | 172.16.3.0/25 |
| 60 | Server Room | 172.16.3.128/25 |

---

# 🖥️ Network Devices

### Core Devices
- Cisco 3560 Multilayer Switch ×2

### Access Devices
- Cisco 2960 Switches

### End Devices
- Desktop PCs
- Laptops
- Tablets
- Network Printers

### Wireless
- Access Points

### Servers
- DHCP Server
- DNS Server
- Email Server
- System Administration PC

---

# ⚙️ Features Implemented

✅ VLAN Segmentation

✅ Inter-VLAN Routing

✅ Layer 3 Switching

✅ 802.1Q Trunking

✅ DHCP Configuration

✅ DNS Configuration

✅ Email Server Configuration

✅ Wireless LAN (WLAN)

✅ Printer Connectivity

✅ Department-wise Network Isolation

✅ Hierarchical Enterprise Network Design

✅ Redundant Core Switching

---

# 🔄 Network Workflow

1. Devices connect to their departmental access switch.
2. Access switches forward traffic to the Core Multilayer Switch.
3. Inter-VLAN routing is performed by the Layer 3 Switch.
4. DHCP dynamically assigns IP addresses.
5. DNS resolves hostnames.
6. Email services enable internal communication.
7. Wireless devices connect through departmental Access Points.

---

# 🛠️ Technologies Used

- Cisco Packet Tracer 9.x
- Cisco 3560 Multilayer Switch
- Cisco 2960 Switch
- VLAN
- Inter-VLAN Routing
- DHCP
- DNS
- Email Services
- IPv4 Addressing
- Wireless Networking
- Enterprise Network Design

---

# 📁 Project Structure

```
Enterprise-Network/
│
├── company_network.pkt
├── README.md
├── screenshots/
│   └── network-topology.png
└── configurations/
    ├── core-switch.txt
    ├── access-switch.txt
    └── server-config.txt
```

---

# 🚀 How to Run

1. Install **Cisco Packet Tracer 9.x**.
2. Download or clone this repository.
3. Open **company_network.pkt**.
4. Switch to **Realtime Mode**.
5. Verify device configurations.
6. Test connectivity using **Ping**.
7. Verify DHCP, DNS, and Email services.

---

# 🧪 Testing

The following tests were performed successfully:

- PC to PC Communication
- Inter-VLAN Routing
- DHCP Address Assignment
- DNS Name Resolution
- Email Server Communication
- Printer Connectivity
- Wireless Client Connectivity

---

# 📚 Networking Concepts Demonstrated

- Enterprise Network Design
- VLAN Configuration
- VLAN Trunking
- Layer 3 Switching
- IP Addressing
- DHCP
- DNS
- Email Services
- Wireless Networking
- Network Segmentation
- Network Redundancy
- Basic Network Troubleshooting

---

# 📈 Future Improvements

- OSPF Dynamic Routing
- ACL (Access Control Lists)
- SSH Remote Management
- NAT
- Port Security
- EtherChannel
- HSRP
- SNMP Monitoring
- IPv6 Support
- Firewall Integration

---

# 🎯 Learning Outcomes

This project helped me understand:

- Enterprise network planning
- VLAN implementation
- Inter-VLAN routing
- IP subnetting
- Centralized network services
- Layer 2 & Layer 3 switching
- Wireless LAN deployment
- Network troubleshooting
- Real-world enterprise topology design

---

# 👨‍💻 Author

**Prem Kumar**

Information Science & Engineering Student

### Connect with Me

- LinkedIn: *(www.linkedin.com/in/prem-kumar-s-979600295)*
- GitHub: https://github.com/premkumar2277

---

## ⭐ Support

If you found this project helpful, please consider **starring** the repository. It helps others discover the project and motivates further improvements.
