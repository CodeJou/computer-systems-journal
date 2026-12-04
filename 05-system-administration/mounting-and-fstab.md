# Mounting & fstab

## Learning Objective

Understand how file systems are mounted in Linux, how mount points and mount options are used, and how persistent file system configurations are managed through the [`fstab`](https://github.com/CodeJou/glossary/blob/main/entries/F.md#fstab) file.

## Understanding Mounting and Unmounting

Linux organises files and directories within a unified directory structure that begins at the root directory (`/`).
[Mounting](https://github.com/CodeJou/glossary/blob/main/entries/M.md#mounting) is the process of making a file system accessible at a specific location within this directory structure.
Unmounting removes this association and makes the file system inaccessible through its previous mount point. It is particularly important to unmount removable storage devices properly before disconnecting them to prevent potential data loss.

## Understanding Mount Points and Mount Options

A [mount point](https://github.com/CodeJou/glossary/blob/main/entries/M.md#mount-point) is a directory through which the contents of a mounted file system become accessible.
Common mount points in Linux include:

| Mount Point | Purpose |
|---|---|
| `/` | Root file system |
| `/home` | User home directories |
| `/boot` | Boot-related files |
| `/mnt` | Temporary file system mounts |
| `/media` | Common location for removable media |

[Mount options](https://github.com/CodeJou/glossary/blob/main/entries/M.md#mount-options) determine how a file system is accessed and managed.

| Mount Option | Description |
|---|---|
| `ro` | Mount in read-only mode |
| `rw` | Mount in read-write mode |
| `noatime` | Disable automatic updates of file access timestamps |
| `compress=zstd` | Enable Zstandard compression on supported file systems, such as [Btrfs](https://github.com/CodeJou/glossary/blob/main/entries/B.md#btrfs) |
| `subvol=` | Select a specific Btrfs [subvolume](https://github.com/CodeJou/glossary/blob/main/entries/S.md#subvolume) |

## Understanding the fstab File

The `/etc/fstab` file is a [configuration file](https://github.com/CodeJou/glossary/blob/main/entries/C.md#configuration-file) that defines how file systems and swap areas should be made available to the operating system.

It allows the system to mount configured file systems automatically during startup, depending on their configuration.

Each entry consists of six fields.

| Field | Description |
|---|---|
| File System | Identifies the device or file system |
| Mount Point | Specifies the destination directory |
| Type | Defines the file system type |
| Options | Specifies mount options |
| Dump | Controls inclusion in traditional dump backups |
| Pass | Determines whether and in which order file system checks are performed at startup |

### Identifying File Systems

File systems can be identified using device names or persistent identifiers such as a [UUID](https://github.com/CodeJou/glossary/blob/main/entries/U.md#uuid).
Unlike device names, which may change between system boots, a file system UUID normally remains unchanged unless it is explicitly modified or the file system is recreated.
Using UUIDs in the fstab file therefore provides a more reliable method of identifying file systems.

## Managing File System Mounts

| Command | Purpose |
|---|---|
| `mount` | Mount a file system |
| `umount` | Unmount a file system |
| `findmnt` | Display mounted file systems |
| `lsblk` | Display block devices |
| `blkid` | Display block device identifiers and attributes |
| `mount -a` | Mount eligible file systems configured in fstab |
| `genfstab` | Generate fstab entries based on mounted file systems |

During an Arch Linux installation, `genfstab` can be used to generate the initial fstab configuration based on the mounted file systems of the target system.

## Practical Exploration

During my Arch Linux installation, I manually mounted the Btrfs subvolumes and the EFI System Partition within the temporary installation environment.
Each subvolume was assigned a specific mount point according to my chosen file system architecture.

| File System Component | Mount Point | Purpose |
|---|---|---|
| `@` | `/mnt` | Root file system |
| `@home` | `/mnt/home` | User data |
| `@snapshots` | `/mnt/.snapshots` | System snapshots |
| `@virtuelle_maschinen` | `/mnt/virtuelle_maschinen` | Virtual machines |
| `@swap` | `/mnt/swap` | Swapfile storage |
| EFI System Partition | `/mnt/boot` | Boot-related files |

I used mount options such as `noatime` and Zstandard compression when configuring the Btrfs file system.
After mounting the required file systems and activating the swapfile, I generated the fstab configuration using `genfstab`.
This practical experience helped me understand the relationship between storage devices, file systems, mount points and persistent system configuration.

## Key Takeaways

- Mounting integrates a file system into the Linux directory structure.
- Mount points determine where file systems become accessible.
- Mount options control file system behaviour.
- The fstab file defines persistent file system configurations.
- UUIDs provide persistent identification of file systems.
- The genfstab tool simplifies the creation of fstab entries during an Arch Linux installation.

## Sources

[Linux Manual – mount(8)](https://man7.org/linux/man-pages/man8/mount.8.html)
[Linux Manual – fstab(5)](https://man7.org/linux/man-pages/man5/fstab.5.html)
[Arch Linux Manual – genfstab(8)](https://man.archlinux.org/man/genfstab.8.en)
