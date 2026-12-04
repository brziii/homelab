# Home Lab

A self-hosted lab I built to practise systems administration, virtualization, and networking outside the classroom. It runs on a single small form factor PC plus a Raspberry Pi, and it's documented here step by step, including what went wrong and how I fixed it.

> Addresses, hostnames, and credentials in these notes are placeholders such as `<proxmox-ip>`. Real values are kept out of this repository on purpose.

## What it runs

| Service | Where | Purpose |
| --- | --- | --- |
| **Proxmox VE** | Bare metal on the lab PC | Type 1 hypervisor that hosts every VM and container |
| **Docker host** | Debian LXC container on Proxmox | Runs the containerized services below |
| **Jellyfin** | Docker | Media server with Intel Quick Sync hardware transcoding (GPU passthrough) |
| **Immich** | Docker | Self-hosted photo backup and library |
| **Pi-hole** | Raspberry Pi (Raspberry Pi OS Lite, headless) | Network DNS, ad and tracker blocking, local DNS records |
| **Samba (SMB)** | Proxmox host | Network file share for moving media onto the server |
| **VPN mesh** | Lab devices | Secure remote access without opening ports on the router |

## Architecture

```mermaid
flowchart LR
    Router[Router] --> Switch[Lab switch]
    Switch --> PVE[Proxmox VE host]
    Switch --> Pi[Raspberry Pi<br/>Pi-hole DNS]
    PVE --> LXC[Debian LXC<br/>Docker host]
    LXC --> JF[Jellyfin]
    LXC --> IM[Immich]
    PVE --> DISKS[(Media / Photos /<br/>Backups drives)]
    Clients[Laptops, phones, TVs] -. DNS queries .-> Pi
    Remote[Remote devices] -. VPN .-> PVE
```

## Build notes

1. [Installing Proxmox VE](docs/01-proxmox-install.md): BIOS prep, installer USB, first login, and no-subscription updates
2. [Docker in an LXC container + Jellyfin with GPU passthrough](docs/02-docker-jellyfin.md)
3. [Storage: one job per drive](docs/03-storage.md)
4. [Pi-hole on a Raspberry Pi](docs/04-pihole.md): DNS filtering over IPv4 and IPv6
5. [Remote access and file sharing](docs/05-remote-access-and-smb.md)
6. [Troubleshooting log](docs/troubleshooting.md): real problems I hit and how I solved them

## Skills practised

- Installing and configuring a Type 1 hypervisor (Proxmox VE) and managing LXC containers
- Linux administration over SSH: packages, users, permissions, and disk mounts
- Docker and Docker Compose, including passing a host GPU device into a container
- DNS: running a filtering resolver, local DNS records, and IPv4/IPv6 behaviour on Windows clients
- Storage: wiping, partitioning, formatting (ext4), and mounting disks for different roles
- Secure remote access with a VPN mesh instead of port forwarding
- Structured troubleshooting and writing documentation others can follow

## Roadmap

- [ ] Active Directory domain controller VM with Group Policy practice
- [ ] Separate lab VLAN on a managed switch
- [ ] Uptime monitoring on a second Raspberry Pi
- [ ] Automated container backups with tested restores
- [ ] Cisco switching practice (VLANs, trunks, STP) on enterprise hardware
