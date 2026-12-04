# 3. Storage: one job per drive

**Goal:** keep the hypervisor's boot drive clean, and give each kind of data its own disk, so one failure can't take out both the data and its backup.

| Drive | Role |
| --- | --- |
| NVMe (boot) | Proxmox OS and container disks only |
| 500 GB internal HDD | `media`: Jellyfin library (streaming doesn't need SSD speed) |
| ~480 GB SSD (USB) | `photos`: Immich library |
| ~240 GB SSD (USB) | `backups`: container backups, kept separate from the data they protect |

## Identify the drives before wiping anything

```bash
lsblk -o NAME,SIZE,MODEL,TRAN
```

The `TRAN` column shows `sata`, `usb`, or `nvme`, which makes it obvious which disk is which. **Never touch the NVMe boot disk.**

## Prepare each disk in Proxmox

1. **Node → Disks**: select the whole disk (e.g. `/dev/sdX`, not a partition) → **Wipe Disk**.
2. **Disks → Directory → Create: Directory**: ext4, give it a name (`media`, `photos`, `backups`), and tick **Add Storage**.
3. Bind-mount the directories into the Docker container so the services can use them:
   ```bash
   pct set <ctid> -mp0 /mnt/pve/media,mp=/srv/media
   pct set <ctid> -mp1 /mnt/pve/photos,mp=/srv/photos
   ```

## Lessons

- One of the old drives had **BitLocker-encrypted** partitions from a previous Windows install. Check what's on a disk before wiping it.
- A drive that looked like an SSD turned out to be a **laptop HDD**. `lsblk` and the model number tell the truth.
