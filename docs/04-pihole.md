# 4. Pi-hole on a Raspberry Pi

**Goal:** network-wide DNS filtering (ads, trackers) plus friendly local names for lab services, running on a low-power device that stays up when the main server reboots.

## Why a separate device

If DNS lives on the hypervisor, every reboot of the hypervisor takes DNS down for the whole network. A Raspberry Pi on its own power supply avoids that.

## Set up the Pi headless

1. Flash **Raspberry Pi OS Lite (64-bit)** with Raspberry Pi Imager. In the customisation settings, set the hostname, a **normal (non-root) user**, Wi-Fi, and enable SSH. Click **Yes** to apply the settings.
2. Boot it, wait a few minutes, then connect:
   ```bash
   ssh <user>@<pihole-hostname>.local
   ```
3. Give it a fixed address (a DHCP reservation or a static IP).

## Install Pi-hole

```bash
curl -sSL https://install.pi-hole.net | bash
sudo pihole setpassword        # prompts for the password, so it isn't saved in shell history
```

The admin dashboard is at `http://<pihole-ip>/admin`.

## Point clients at it

On Windows: **Settings → Network & internet → (adapter) → DNS server assignment → Manual**, set both **IPv4 and IPv6** to the Pi-hole's addresses, then:

```powershell
ipconfig /flushdns
nslookup doubleclick.net
```

The test passes when the answer comes back as `0.0.0.0` / `::` and the server shown is the Pi-hole.

## Local DNS records

Under **Local DNS → DNS Records**, I added names for the lab services so I can type a name instead of an IP for the hypervisor and the media server.

## Extra: status screen

A small SPI touchscreen on the Pi's GPIO header runs **PADD**, a Pi-hole stats dashboard, so I can see query and block counts at a glance.

## Key lesson: IPv6 bypassed Pi-hole

My first test failed. Pi-hole was set for IPv4 only, but Windows **prefers IPv6** and kept using the ISP router's IPv6 DNS server. Adding Pi-hole's IPv6 address on the client fixed it. See the [troubleshooting log](troubleshooting.md#pi-hole-not-blocking-ipv6-dns-bypass).
