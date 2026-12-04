# 5. Remote access and file sharing

## Remote access with a VPN mesh

**Goal:** reach lab services from outside the local network **without opening any ports** on the router.

I used a WireGuard-based mesh VPN (Tailscale). Each device signs in and gets a private overlay address. Services are then reached over that address, as if the device were on the local network.

- No port forwarding, so nothing is exposed to the public internet
- Access is per device and per user, and can be revoked at any time
- Jellyfin is reached at `http://<vpn-ip>:8096` from approved devices

## SMB share for moving files

**Goal:** drag and drop media from a Windows PC onto the server, instead of copying file by file over `scp`.

On the Proxmox host:

```bash
apt -y install samba
smbpasswd -a <user>           # set an SMB password for the share user
```

Then I defined a share in `/etc/samba/smb.conf` that points at the media directory, and restarted the service with `systemctl restart smbd`.

On Windows, I mapped the share as a drive and used `robocopy` for large folders:

```powershell
net use Z: \\<server-ip>\media /user:<user>
robocopy "<source folder>" "Z:\tv\<Show Name (Year)>" /E /MT:8
```

After copying, I ran **Scan All Libraries** in Jellyfin.

## Naming convention

Jellyfin matches metadata by folder name, so I use `Title (Year)` for movies and `Show Name (Year)/Season 01/` for TV.
