# Phase 2 – Proxmox VE Infrastructure, Target Deployment & Remote Attack Chain

## 🏗️ 1. Infrastructure Architecture
* **Hypervisor:** Proxmox VE running on server "Omen" (accessed remotely via Tailscale mesh VPN).
* **Network Topology:** Standard `vmbr0` bridge configured for inter-VM and external connectivity.

## 💻 2. Virtual Machine Deployment & Configuration
* **Attacker VM (ID: 105):** Kali Linux (XFCE environment) operational for offensive orchestration.
* **Target VM (ID: 106):** Metasploitable 2 imported from `.vmdk` disk image:
  * Disk imported using Proxmox CLI (`qm importdisk 106 ...`).
  * Adjusted disk controller mapping and boot settings to resolve initial partition/initramfs errors.
  * Target IP Assigned: `192.168.29.204`
  * Default Credentials: `msfadmin` / `msfadmin`

## 🔍 3. Reconnaissance & Enumeration
Executed a full service and OS fingerprinting scan from the Kali Linux attacker VM:
```bash
nmap -sV -O 192.168.29.204
```

  * Key Findings: 23 open tcp ports detected, revealing multiple legacy and vulnerable services (vsftpd 2.3.4, OpenSSH, Telnet, Apache, Samba, etc.).

## ⚔️ 4. Remote Exploitation & Attack Chain
  * Target Vector: vsftpd 2.3.4 running on Port 21 (known backdoor vulnerability CVE-2011-2523).

  * Framework: Metasploit Framework (msfconsole) via module exploit/unix/ftp/vsftpd_234_backdoor.

  * Execution: Triggered the backdoor payload, successfully bypassing authentication.

## 🚩 5. Verification & Post-Exploitation Commands
   * whoami $\rightarrow$ root
   * hostname $\rightarrow$ metasploitable
   * ifconfig $\rightarrow$ 192.168.29.204

Access Acquired: Remote Root Shell (uid=0) from Bhubaneswar to Faridabad infrastructure.
