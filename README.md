# 🛡️ Enterprise-Grade Cybersecurity Home Lab

## 📌 Project Overview
This repository documents the architecture, deployment, and operational logs of my custom-built professional cybersecurity home lab. The objective of this project is to simulate real-world enterprise environments, practice advanced offensive security techniques (Red Teaming), and understand remote infrastructure management, network routing, and vulnerability research.

---

## 🏗️ Lab Architecture & Topology
1. **Access & Control Workstation**
   * **Location:** Bhubaneswar (Local Device)
   * **Connection Protocol:** Tailscale Mesh VPN
2. **Server & Target Environment (Bare-Metal Proxmox VE)**
   * **Hypervisor:** Proxmox VE running on server "Omen" (Faridabad)
   * **Attacker Machine:** Kali Linux VM (ID: 105)
   * **Target Machine:** Metasploitable 2 VM (ID: 106, IP: `192.168.29.204`)

---

## 📁 Repository Structure
```text
Enterprise-Cybersec-HomeLab/
├── LICENSE
├── README.md
├── Phase-1-Foundation/
│   └── Kali-Setup.md
└── Phase-2-Proxmox-Server-Setup/
    └── Proxmox-Infrastructure-and-Metasploit-Attack.md
```

## 🚀 Progress & Runbooks

### ✅ Phase 1: Foundation (Attacker Setup)
* Deployed and optimized the Kali Linux attacker workstation.
* Configured manual XFCE environment, resolved display scaling issues, and verified base toolsets and Nmap routing.
* **Documentation:** `Phase-1-Foundation/Kali-Setup.md`

### ✅ Phase 2: Proxmox Server Setup & Target Exploitation
* Established remote hypervisor management on server "Omen" via Tailscale.
* Imported and configured the Metasploitable 2 target VM (.vmdk disk mapping).
* Performed deep Nmap service reconnaissance uncovering 23 open ports.
* Executed remote weaponization against vsftpd 2.3.4 (CVE-2011-2523), successfully securing a remote Root Shell across the network.
* **Documentation:** `Phase-2-Proxmox-Server-Setup/Proxmox-Infrastructure-and-Metasploit-Attack.md`

---

## 🌐 End-to-End Attack Flow
```text
Bhubaneswar (Local Workstation) 
    ↳ Tailscale Mesh VPN 
        ↳ Proxmox VE Hypervisor ("Omen" - Faridabad)
            ↳ Kali Linux VM (ID: 105) 
                ↳ Recon & Exploit (vsftpd 2.3.4) 
                    ↳ Metasploitable 2 ROOT Access (IP: 192.168.29.204)
```
