# Business Network Design Using Cisco Packet Tracer 🌐

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco%20Packet%20Tracer-Network%20Simulation-blue)
![Networking](https://img.shields.io/badge/Project-Network%20Design-green)

## 📌 Project Overview

This project focuses on designing and configuring a business network using **Cisco Packet Tracer**.

The business consists of three main sections:

- 🏢 Reception
- 🎨 Design
- 🔧 Workshop

The main requirement was to create a secure network where each department is **isolated from the others**, while ensuring that all devices have access to the Internet.

The network was designed by implementing proper network segmentation, IP addressing, routing, and network hardware selection.

---

# 🎯 Project Objectives

The objectives of this project were:

- Design a complete business network topology using Cisco Packet Tracer.
- Separate departments using VLAN technology.
- Configure network devices and connections.
- Provide Internet access to all departments.
- Improve network security through isolation.
- Create a realistic hardware budget for implementation.

---

# 🖥️ Network Design

The network consists of three isolated departments.

## 🏢 Reception Department

**Purpose:**
Handles customer-related activities.

Network devices include:

- Computers
- Printer
- Network connection

---

## 🎨 Design Department

**Purpose:**
Supports creative and design-related operations.

Network devices include:

- Design workstations
- Printer
- Network resources

---

## 🔧 Workshop Department

**Purpose:**
Supports workshop operations.

Network devices include:

- Computers
- Network connections

---

# 🔐 Network Segmentation

To isolate each department, VLANs were implemented.

| Department | VLAN ID |
|------------|---------|
| Reception | VLAN 10 |
| Design | VLAN 20 |
| Workshop | VLAN 30 |

### Benefits of VLAN Implementation:

✅ Improved network security  
✅ Reduced broadcast traffic  
✅ Department isolation  
✅ Better network management  

---

# 🌍 IP Addressing Scheme

Each department was assigned a separate subnet.

| Department | Network Address | Subnet Mask |
|------------|----------------|-------------|
| Reception | 192.168.10.0 | 255.255.255.0 |
| Design | 192.168.20.0 | 255.255.255.0 |
| Workshop | 192.168.30.0 | 255.255.255.0 |

---

# 🔄 Routing Configuration

A router was configured to provide:

- Communication between network segments
- Internet connectivity
- Default gateway services

Inter-VLAN routing allows controlled communication while keeping departments logically separated.

---

# 🛠️ Network Hardware Used

The network design includes:

| Device | Purpose |
|--------|---------|
| Router | Connects internal network to the Internet |
| Managed Switches | Connect devices and support VLANs |
| Wireless Access Points | Provide wireless connectivity |
| Network Cables | Connect network devices |
| Server Equipment | Provide network services |

---

# 💻 Software Used

| Software | Purpose |
|----------|---------|
| Cisco Packet Tracer | Network simulation and configuration |
| eFundi Resources | Project requirements and instructions |

---


# 🧪 Testing Performed

The following tests were completed:

✔ Network devices successfully connected  
✔ VLAN configuration verified  
✔ IP addresses assigned correctly  
✔ Internet connectivity tested  
✔ Communication between devices confirmed using ping tests  

---

# 📂 Project Structure

```
Business-Network-Cisco-Packet-Tracer/
│
├── README.md
│
├── PacketTracer/
│   └── Business_Network.pkt
│
├── Documentation/
│   └── Network_Budget.pdf

---

# 📸 Network Topology

Add your Cisco Packet Tracer screenshot here:

```

---

# 📚 Skills Demonstrated

- Cisco Packet Tracer
- Network Design
- VLAN Configuration
- IP Addressing
- Routing
- Network Security
- Hardware Planning
- Network Documentation

---

# ✅ Conclusion

This project demonstrates the design of a secure and scalable business network.

By implementing VLAN segmentation, each department remains isolated while still maintaining Internet access through the router.

The proposed hardware budget provides a realistic estimate for implementing the network in a real-world business environment.

---

# 👨‍💻 Author

**Altofino Zunguze**

BSc Information Technology Student  
Aspiring Penetration Tester & Cybersecurity Analyst