# homelab-nas

How the NAS (`192.168.1.11`) is set up. **No secrets here:** passwords live in Bitwarden, and these
docs only name the entry.

| Doc | What it covers |
|---|---|
| [docs/backup-server.md](docs/backup-server.md) | The add-only server that stores the computers' backups |

Tower, the roadmap and everything shared between machines is in `homelab-tower`. Navid-PC is in
`navid-pc`.

## The machine

Checked on 2026-12-27 and 2026-12-28.

| Item | Value |
|---|---|
| System | Debian 13, directly on the hardware |
| Address | `192.168.1.11`. Remote console (IPMI): `192.168.1.10` |
| Main user | `nas`, with `sudo`. In the `docker` group, which equals root |
| Clock | **UTC** |
| Disks | Data disks at `/mnt/disk*`, joined into one folder, `/mnt/mergerfs` |
| Space | 92% full, 6.0 TB free |
| Disk protection | SnapRAID, two parity disks |
| UPS | CyberPower CST1500SUC on USB; the NAS runs the NUT server |
| Docker | `scrutiny-collector-nas` and `portainer_agent` (planned for removal) |

## The disk pool

One line in `/etc/fstab`:

```
/mnt/disk*  /mnt/mergerfs  fuse.mergerfs  defaults,nonempty,category.create=mfs,cache.files=off,moveonenospc=true,dropcacheonclose=true,minfreespace=200G,fsname=mergerfs  0 0
```

- `category.create=mfs`: a new file goes to the disk with the most free space.
- `minfreespace=200G`: a disk with less than 200 GB free gets no new files.

| Folder | Holds | Who can write |
|---|---|---|
| `media/` | The media library | `nas` (tower's apps) |
| `Navid/`, `Sarah/` | Personal files | `nas` |
| `backups/` | Backups of the computers | Each backup job, only in its own folder. Not `nas` |

## SnapRAID

Settings in `/etc/snapraidd.conf`, web page on port 7627.

| Setting | Value | Meaning |
|---|---|---|
| `maintenance_schedule` | `05:00` | Syncs every night at 05:00 UTC |
| `sync_threshold_deletes` | `500` | **Skips the sync if 500 or more files were deleted** |
| `sync_threshold_updates` | `0` | The same check for changed files is **off**. On the roadmap |

A skipped sync leaves everything added since the last one unprotected, media included. Look at the
page after deleting many files.

**Parity isn't a backup.** It replaces a failed disk. It doesn't bring back files that were deleted or
changed before the last sync.

## Shared folders (SMB)

NFS is off since 2026-12-27. Settings in `/etc/samba/smb.conf`.

| Share | Login | Used by | Notes |
|---|---|---|---|
| `[navid-pc]` | `navid-pc` | Navid-PC | The whole pool, acting as `nas`. Encryption required. Can't open `backups/` |
| `[mergerfs]` | `nas` | Tower | The whole pool. **Being replaced** by a media-only share; see `homelab-tower` |

Check them:

```
testparm -s 2>/dev/null | grep -E '^\['
sudo pdbedit -L
sudo smbstatus -S
```

## Not done yet

- **Tower still has `nas`'s password,** which also opens SSH and `sudo` here. Until that changes,
  someone who takes over tower could delete the backups.
- Cleaning up old backups, and a copy outside the house.
- A backup of the NAS's own settings (`/etc`).
