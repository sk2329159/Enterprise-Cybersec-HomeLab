# 🛡️ Phase 1: Attacker Base Setup (Kali Linux)

## 📌 Overview
This document outlines the deployment, configuration, and troubleshooting of the primary attacker machine (Kali Linux) on a Type-2 Hypervisor (Oracle VirtualBox). The objective is to establish a stable, optimized, and fully updated environment for reconnaissance, exploitation, and cybersecurity lab management.

---

## 💻 Host & Hypervisor Specifications

- **Host System:** Windows OS (HP Omen)
- **Hypervisor:** Oracle VirtualBox (Latest Version)
- **Extension Pack:** Installed for enhanced hardware compatibility, USB support, and advanced virtualization features.

---

## ⚙️ Virtual Machine (VM) Configuration

- **Hostname:** `kali`
- **Operating System:** Kali Linux (Debian 64-bit)
- **CPU Allocation:** 4 Virtual Cores
- **RAM Allocation:** 4096 MB (4 GB)
- **Storage:** 60 GB VDI (Dynamically Allocated)

---

## 💿 Installation Log

1. Attached the Kali Linux AMD64 Installer ISO to the virtual machine.
2. **Crucial Step:** Explicitly bypassed VirtualBox's **"Unattended Installation"** to maintain full manual control over the installation process, packages, and environment configuration.
3. Booted into **Graphical Install**.
4. **Partitioning:** Guided → Use Entire Disk → All Files in One Partition.
5. **Environment Setup:** Selected the **XFCE Desktop Environment** (lightweight and resource-efficient) along with Kali's default offensive security toolset.
6. Installed the **GRUB Bootloader** on `/dev/sda`.
7. Successfully completed the installation and rebooted into Kali Linux.

---

## 🛠️ Troubleshooting: Display Scaling Issue

### **Issue**

After installation, the VM display failed to scale properly in full-screen mode, leaving large black borders around the desktop.

### **Root Cause**

The default **VMSVGA** graphics controller was incompatible with the XFCE desktop rendering in this VirtualBox configuration.

### **Resolution**

1. Gracefully powered off the virtual machine.
2. Opened **VirtualBox → Settings → Display**.
3. Increased **Video Memory** to **128 MB**.
4. Changed the **Graphics Controller** from **VMSVGA** to **VBoxVGA**.
5. Restarted the VM.

**Status:** Full-screen scaling restored successfully.

---

## 🩸 Post-Installation Operations

### System Update & Upgrade

Updated the system to install the latest security patches and offensive security tools.

```bash
sudo apt update && sudo apt full-upgrade -y
```

### System Cleanup

Removed unnecessary packages to optimize storage.

```bash
sudo apt autoremove -y
```

---

## 🎯 Network Validation & Reconnaissance Test (First Blood)

### Objective

Validate:

- Internet connectivity
- DNS resolution
- Internal VM networking
- Offensive tool functionality

### Execution

Performed a baseline TCP scan against Nmap's official testing server.

```bash
nmap scanme.nmap.org
```

### Results

Successfully resolved the target IP:

```
45.33.32.156
```

Open ports discovered:

- **22/tcp** – SSH
- **80/tcp** – HTTP
- **31337/tcp** – Elite (Nmap Test Service)

### Status

✅ Network routing verified.

✅ DNS resolution functioning correctly.

✅ Nmap operational.

✅ Attacker machine fully configured and ready for offensive security operations.

---

## ✅ Phase 1 Completion

The Kali Linux attacker machine has been successfully deployed, configured, optimized, and validated. The environment is now fully operational and ready for subsequent phases of the cybersecurity homelab, including reconnaissance, vulnerability assessment, exploitation, privilege escalation, and post-exploitation activities.
