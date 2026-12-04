# 1. Installing Proxmox VE

**Goal:** turn a small form factor PC into a dedicated hypervisor that runs without a monitor and that I manage from a browser.

## Hardware

- Small form factor PC: 6-core Intel CPU with integrated graphics, 16 GB RAM, NVMe boot drive
- Wired Ethernet. Servers should not depend on Wi-Fi.

## BIOS preparation

| Setting | Value | Why |
| --- | --- | --- |
| SATA operation | **AHCI** (not RAID On) | The Linux installer can't see the NVMe drive in RAID mode |
| Virtualization / VT-d | **Enabled** | Needed for VMs and for passing devices through |
| AC recovery | **Power On** | The server restarts on its own after a power outage |

## Installer USB

1. Download the latest **Proxmox VE ISO installer** for **x86-64**, not ARM64.
2. Check the download against the published SHA-256 checksum:
   ```powershell
   Get-FileHash .\proxmox-ve_<version>.iso -Algorithm SHA256
   ```
3. Write it to an 8 GB+ USB stick with balenaEtcher, or with Rufus in **DD image mode**.

## Install

- Boot from the USB using the one-time boot menu, and pick the **graphical** installer. Use the terminal UI if the screen goes black.
- Target disk: the NVMe drive, ext4.
- Management network: the wired NIC, a **static IP outside the router's DHCP range**, and a hostname in `host.domain` form.

## First login and updates

From another machine, open `https://<proxmox-ip>:8006` and log in as `root` with the Linux PAM realm.

The enterprise repository needs a paid subscription, so I switched to the free one:

1. **Node → Updates → Repositories**: disable both `enterprise` entries.
2. **Add → No-Subscription**.
3. Update over SSH:
   ```bash
   apt update && apt -y full-upgrade
   reboot
   ```

## Result

Proxmox now runs headless, and I manage everything through the web UI or SSH.
