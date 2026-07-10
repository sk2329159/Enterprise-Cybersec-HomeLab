# 🛡️ Enterprise-Grade Cybersecurity Home Lab

## 📌 Project Overview
This repository documents the architecture, deployment, and operational logs of my custom-built professional cybersecurity home lab. The objective of this project is to simulate real-world enterprise environments, practice offensive security techniques (Red Teaming), and understand defensive mechanisms and network routing.

## 🏗️ Lab Architecture (Current & Planned)

### 1. Attacker Environment (Primary Workstation)
* **Hardware:** HP Omen (24GB RAM)
* **Hypervisor:** Oracle VirtualBox (Type-2)
* **Primary Attacker OS:** Kali Linux (Debian 64-bit)
  * **Specs:** 4 CPU Cores, 4GB RAM, 60GB Storage
  * **Role:** Operations Center, Reconnaissance, Exploitation.

### 2. Server & Target Environment (Bare-Metal)
* **Hardware:** Dell G3
* **Hypervisor:** Proxmox VE (Type-1) - *[Deployment Pending]*
* **Roles:** * Hosting vulnerable target machines (Metasploitable, Active Directory labs).
  * Running pfSense firewall for internal network routing and VLAN separation.

---

## 🚀 Progress & Runbooks

### ✅ Phase 1: Foundation (Attacker VM Setup)
* Deployed optimized Kali Linux VM on the host machine.
* Configured manual XFCE environment and bypassed automated installations.
* Troubleshooted and resolved VBoxVGA display scaling issues.
* Validated network routing via Nmap reconnaissance (`scanme.nmap.org`).
* **Detailed Log:** [Link to Phase 1 Notes] *(We will link this soon)*

### ⏳ Phase 2: Proxmox & Target Server Setup
* *[Pending]* Flash Proxmox ISO to bare-metal Dell G3.
* *[Pending]* Configure internal network bridges.

## 📸 Proof of Work
*(Add your Kali Linux Desktop screenshot here)*
