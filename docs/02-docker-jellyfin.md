# 2. Docker in an LXC container + Jellyfin with GPU passthrough

**Goal:** run containerized services efficiently, and let Jellyfin use the CPU's integrated GPU (Intel Quick Sync) to transcode video instead of burning CPU.

## Why an LXC container instead of a VM

An LXC container shares the host kernel, so it uses far less RAM than a full VM. With 16 GB in the host, that leaves room for lab VMs later.

## Create the container

1. **local → CT Templates → Templates**: download the Debian standard template. Check that the architecture is **amd64** (see the [troubleshooting log](troubleshooting.md#container-wont-start-wrong-cpu-architecture)).
2. **Create CT** with these settings: unprivileged, **nesting enabled** (required for Docker), 4 cores, 6 GB RAM, 64 GB disk, DHCP.
3. Pass the GPU render device through from the Proxmox host:
   ```bash
   ls -l /dev/dri                          # confirm renderD128 exists on the host
   pct set <ctid> -dev0 /dev/dri/renderD128
   pct reboot <ctid>
   ```
4. Install Docker inside the container:
   ```bash
   pct enter <ctid>
   curl -fsSL https://get.docker.com | sh
   ```

## Jellyfin

The compose file is in [`compose/jellyfin/docker-compose.yml`](../compose/jellyfin/docker-compose.yml).

```bash
mkdir -p /opt/jellyfin && cd /opt/jellyfin
# copy docker-compose.yml here
docker compose up -d
docker ps          # jellyfin should show "Up"
```

Then in **Dashboard → Playback → Transcoding**, set hardware acceleration to **Intel QuickSync (QSV)**.

## Verifying hardware transcoding

1. Play a 1080p H.264 test video and force the quality down to 720p in the player.
2. **Dashboard → Active devices** should show *Transcoding*, and the info panel should list the hardware (QSV) codec.

## Result

Jellyfin transcodes on the integrated GPU, and each user has their own account with separate watch history.
