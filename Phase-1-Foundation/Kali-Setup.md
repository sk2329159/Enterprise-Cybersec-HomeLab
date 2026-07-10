# 🛡️ Phase 1 – Attacker Base Setup (Kali Linux)

A complete documentation of the deployment and configuration of the **Kali Linux attacker machine** used for the Cybersecurity Homelab. This machine serves as the primary offensive workstation for reconnaissance, enumeration, exploitation, privilege escalation, and post-exploitation activities.

---

## 📋 Project Information

| Item | Details |
|------|---------|
| Operating System | Kali Linux (Latest) |
| Host Machine | HP Omen (Windows) |
| Hypervisor | Oracle VirtualBox |
| VM Role | Primary Attacker Machine |
| Desktop Environment | XFCE |
| Status | ✅ Fully Operational |

---

# 🖥️ Host Environment

- **Host OS:** Windows
- **Laptop:** HP Omen
- **Hypervisor:** Oracle VirtualBox (Latest)
- **Extension Pack:** Installed

The VirtualBox Extension Pack was installed to enable advanced virtualization features including improved hardware compatibility, USB support, and enhanced VM functionality.

---

# ⚙️ Virtual Machine Configuration

| Component | Configuration |
|-----------|---------------|
| Hostname | kali |
| Operating System | Kali Linux (Debian 64-bit) |
| CPU | 4 Virtual Cores |
| RAM | 4096 MB |
| Storage | 60 GB Dynamic VDI |
| Network | VirtualBox Adapter |

The VM resources were chosen to provide a balance between offensive tool performance and efficient host resource utilization.

---

# 💿 Installation Process

The Kali Linux AMD64 Installer ISO was attached to the virtual machine.

During setup, VirtualBox prompted for an **Unattended Installation**.

This option was intentionally skipped to retain complete control over:

- User configuration
- Installed packages
- Desktop environment
- Offensive toolkit
- System configuration

Installation steps included:

1. Booted from Kali Installer ISO
2. Selected **Graphical Install**
3. Configured language and keyboard
4. Created local user account
5. Selected:

   - XFCE Desktop
   - Default Kali Toolset

6. Partitioned disk

```
Guided
Use Entire Disk
Single Partition
```

7. Installed GRUB Bootloader on:

```
/dev/sda
```

Installation completed successfully.

---

# 🛠️ Post Installation

Immediately after installation, the system was updated to ensure the latest security patches and offensive tools were available.

## Update Packages

```bash
sudo apt update
```

## Upgrade System

```bash
sudo apt full-upgrade -y
```

## Remove Unused Packages

```bash
sudo apt autoremove -y
```

This ensured the attacker machine was fully updated and optimized before beginning offensive operations.

---

# 🩸 Display Scaling Issue

## Problem

After installation, VirtualBox failed to display Kali Linux in full-screen mode.

Symptoms included:

- Large black borders
- Improper screen scaling
- Reduced workspace

---

## Root Cause

The issue originated from the default VirtualBox graphics controller (**VMSVGA**) being incompatible with the XFCE desktop rendering in this environment.

---

## Resolution

The VM was powered off.

The following changes were made:

```
VirtualBox
    → Settings
        → Display
```

Configuration:

| Setting | Value |
|---------|-------|
| Video Memory | 128 MB |
| Graphics Controller | VBoxVGA |

After rebooting:

- Full-screen mode worked correctly
- Display scaling was restored
- XFCE rendered properly

---

# 🌐 Network Validation

Before beginning penetration testing, the networking stack was validated.

The objective was to verify:

- Internet connectivity
- DNS resolution
- Nmap functionality
- Routing

---

## Test Command

```bash
nmap scanme.nmap.org
```

---

## Results

The scan successfully resolved:

```
45.33.32.156
```

Detected open ports:

| Port | Service |
|------|---------|
| 22/tcp | SSH |
| 80/tcp | HTTP |
| 31337/tcp | Elite (Nmap Test Service) |

The successful scan confirmed:

- DNS functioning correctly
- Network routing operational
- Nmap installed and functioning
- Internet access available

---

# ✅ Current Status

| Component | Status |
|-----------|--------|
| Kali Installation | ✅ Complete |
| XFCE Desktop | ✅ Working |
| Full Screen Display | ✅ Fixed |
| VirtualBox Configuration | ✅ Optimized |
| System Updates | ✅ Complete |
| Offensive Toolset | ✅ Installed |
| Network Connectivity | ✅ Verified |
| Nmap Validation | ✅ Successful |

---

# 🎯 Purpose

This attacker machine will be used throughout the homelab for:

- Information Gathering
- Reconnaissance
- Enumeration
- Vulnerability Assessment
- Exploitation
- Privilege Escalation
- Web Application Testing
- Password Attacks
- Wireless Security Testing
- Active Directory Labs
- Capture The Flag (CTF) Challenges
- Malware Analysis
- Post Exploitation
- Red Team Simulations

---

# 📚 Repository Structure

```
Phase-1-Attacker-Setup/
│
├── README.md
├── screenshots/
│   ├── vm-settings.png
│   ├── kali-desktop.png
│   ├── system-update.png
│   ├── fullscreen-fix.png
│   └── nmap-scan.png
│
└── notes/
    └── setup-notes.md
```

---

## 🏁 Conclusion

The Kali Linux attacker workstation has been successfully deployed, configured, updated, and validated. The environment is now fully operational and ready for future cybersecurity lab exercises, penetration testing, and offensive security workflows.

---
**Author:** Swarnim Kumar  
**Project:** Cybersecurity Homelab Documentation  
**Phase:** 1 – Attacker Base Setup (Kali Linux)
