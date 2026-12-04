# Troubleshooting log

Real problems from building this lab, written up the way I'd write a help desk ticket: **symptom → cause → fix**.

---

### Installer USB wouldn't write

- **Symptom:** Rufus looped at 0%, and switching to a brand-new USB stick didn't help.
- **Cause:** The tool, not the stick. Rufus kept failing on that PC, and the first download had been the wrong build for the CPU.
- **Fix:** Used balenaEtcher, run as administrator, with the x86-64 ISO, and verified the ISO's SHA-256 hash before flashing.

### Screen went black in the installer

- **Symptom:** The monitor went black after picking the graphical installer.
- **Cause:** The graphics mode switch on a large monitor.
- **Fix:** Use the terminal UI installer, or add `nomodeset` to the boot line.

### PC kept booting the old OS instead of the USB

- **Symptom:** Windows loaded every time.
- **Cause:** The one-time boot menu key was never caught. My compact keyboard has no dedicated F-keys, and wireless mode doesn't work before the OS loads.
- **Fix:** Connected the keyboard by cable and used Fn + the key combo for F12.

### Container wouldn't start: wrong CPU architecture

- **Symptom:** A new LXC container failed to start.
- **Cause:** The Debian template I downloaded was the **arm64** build, which can't run on an x86 CPU. Both builds look the same in the list.
- **Fix:** Deleted the container and the template, then downloaded the one ending in `_amd64`. Container **Options** now shows `Architecture: amd64`.

### Jellyfin: `/dev/dri/renderD128: no such file or directory`

- **Symptom:** `docker compose up` failed when adding the GPU device.
- **Cause:** The device passthrough had been lost when I recreated the container.
- **Fix:** Re-added it from the host with `pct set <ctid> -dev0 /dev/dri/renderD128`, rebooted the container, and confirmed with `ls -l /dev/dri` inside it.

### `no configuration file provided`

- **Symptom:** `docker compose up -d` couldn't find anything to run.
- **Cause:** I ran it from the wrong directory.
- **Fix:** `cd` into the folder with `docker-compose.yml` first.

### Couldn't SSH into the Pi as root

- **Symptom:** "Permission denied" even with the correct password.
- **Cause:** Raspberry Pi OS blocks password SSH logins for `root`.
- **Fix:** Reflashed with a normal user that has sudo. Cleared the old host key with `ssh-keygen -R <host>` to get past the "host identification has changed" warning.

### Pi-hole not blocking: IPv6 DNS bypass

- **Symptom:** `nslookup doubleclick.net` returned real addresses, and the server shown was the ISP router's IPv6 address.
- **Cause:** Windows prefers IPv6, and the router hands out its own IPv6 DNS server, so queries skipped Pi-hole.
- **Fix:** Set Pi-hole as both the IPv4 **and** IPv6 DNS server on the client, then `ipconfig /flushdns`.

### Pi's SD card full, screen stayed white

- **Symptom:** Editing a boot config file failed with "No space left on device", and the SPI screen stayed white.
- **Fix:** Freed space, corrected the boot configuration, and reseated the screen on the GPIO header. It came up after a reboot.
