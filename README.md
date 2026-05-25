<div align="center">

<img src="https://www.kali.org/images/kali-dragon-icon.svg" width="120" alt="Kali Linux Logo"/>

# Kali Linux Dual Boot Lab

**A complete walkthrough of my personal cybersecurity lab setup — Kali Linux as the primary OS, dual-booted alongside Windows.**

[![OS](https://img.shields.io/badge/OS-Kali%20Linux-557C94?style=for-the-badge&logo=kalilinux&logoColor=white)](https://www.kali.org/)
[![Dual Boot](https://img.shields.io/badge/Dual%20Boot-Windows-0078D4?style=for-the-badge&logo=windows&logoColor=white)](https://www.microsoft.com/windows)
[![Bootloader](https://img.shields.io/badge/Bootloader-GRUB2-E95420?style=for-the-badge&logo=gnu&logoColor=white)](https://www.gnu.org/software/grub/)
[![Status](https://img.shields.io/badge/Lab%20Status-Active-brightgreen?style=for-the-badge)](/)
[![Focus](https://img.shields.io/badge/Focus-Hardware%20%26%20IoT%20Pentesting-blueviolet?style=for-the-badge)](/)

</div>


## Overview

This repo documents how I built my personal cybersecurity lab from scratch — no VM, no shortcuts. Kali Linux is installed as the **main operating system** in a dual boot setup with Windows, giving me full hardware access and real pentesting conditions.

This lab is the foundation for my learning path in **hardware and IoT penetration testing**.



## System Specs

| Component | Details |
|-----------|---------|
| **Primary OS** | Kali Linux (Rolling) |
| **Secondary OS** | Windows |
| **Boot Type** | Dual Boot (UEFI) |
| **Bootloader** | GRUB2 |
| **Installation Media** | Bootable USB |
| **Partition Scheme** | GPT |



## Table of Contents

1. [Prerequisites](#-prerequisites)
2. [Creating the Bootable USB](#-creating-the-bootable-usb)
3. [Partitioning the Drive](#-partitioning-the-drive)
4. [Installing Kali Linux](#-installing-kali-linux)
5. [Configuring GRUB](#-configuring-grub)
6. [Post-Installation Setup](#-post-installation-setup)
7. [Lab Goals](#-lab-goals)



## Prerequisites

Before starting, make sure you have:

- A USB drive (minimum **8 GB**)
- The latest [Kali Linux ISO](https://www.kali.org/get-kali/) downloaded and verified
- At least **50 GB** of free disk space for the Kali partition
- Windows already installed (Kali will be added alongside it)
- **Secure Boot disabled** in BIOS/UEFI
- BitLocker **turned off** on Windows (if enabled)
- A backup of any important files



## Creating the Bootable USB

Used [Rufus](https://rufus.ie/) (on Windows) or `dd` to write the Kali ISO to the USB drive.

**With Rufus:**
1. Select your USB drive
2. Select the Kali ISO image
3. Set Partition Scheme to **GPT** (for UEFI systems)
4. Click **START** and wait for completion

**With `dd` (Linux/macOS):**
```bash
# Replace /dev/sdX with your USB device — verify with lsblk first!
sudo dd if=kali-linux-2024.x-amd64.iso of=/dev/sdX bs=4M status=progress oflag=sync
```

> **Double-check the target device** before running `dd` — this command will wipe the drive.



## Partitioning the Drive

Kali was installed on a dedicated partition, leaving Windows untouched.

**Partition layout (Kali side):**

| Partition | Size | Type | Purpose |
|-----------|------|------|---------|
| `/` (root) | 40 GB+ | ext4 | Main OS partition |
| `swap` | 4–8 GB | linux-swap | Virtual memory |

> The Windows EFI System Partition (ESP) was **reused** — no separate EFI partition was created for Kali. GRUB was installed to detect both operating systems automatically.

---

## Installing Kali Linux

1. Boot from the USB (hold F12 / F2 / Del on startup to access boot menu)
2. Select **Graphical Install**
3. Choose language, location, and keyboard layout
4. Set hostname, domain, and create a user account
5. On the **Partition disks** screen, select **Manual**
6. Assign the pre-allocated free space to `/` and swap
7. Install the GRUB bootloader to the **primary disk** (not the USB)
8. Complete the installation and reboot



## Configuring GRUB

After installation, GRUB was updated to detect Windows:

```bash
sudo update-grub
```

This scans all drives and automatically adds Windows to the GRUB boot menu. On reboot, you'll see a menu to choose between **Kali Linux** and **Windows**.

**To verify GRUB entries:**
```bash
cat /boot/grub/grub.cfg | grep -i windows
```

**To set GRUB timeout (optional):**
```bash
sudo nano /etc/default/grub
# Change: GRUB_TIMEOUT=10
sudo update-grub
```

---

## Post-Installation Setup

### System Update
```bash
sudo apt update && sudo apt upgrade -y
```

### Install Common Tools
```bash
# Install any missing Kali metapackages
sudo apt install kali-linux-default -y

# Useful utilities
sudo apt install net-tools curl git wget -y
```

### Verify Dual Boot
```bash
# Check that GRUB sees both OSes
sudo os-prober
```

### Check Disk Layout
```bash
lsblk
df -h
```

---

## Resources

| Resource | Link |
|----------|------|
| Kali Linux Docs | [kali.org/docs](https://www.kali.org/docs/) |
| Kali Linux Download | [kali.org/get-kali](https://www.kali.org/get-kali/) |
| Rufus (Bootable USB) | [rufus.ie](https://rufus.ie/) |
| GRUB2 Manual | [gnu.org/software/grub](https://www.gnu.org/software/grub/manual/) |

---

<div align="center">

**Built with curiosity. Documented for the community.**

![Kali](https://img.shields.io/badge/Made%20with-Kali%20Linux-557C94?style=flat-square&logo=kalilinux&logoColor=white)
![Kenya](https://img.shields.io/badge/Based%20in-Kenya-006600?style=flat-square)

</div>
